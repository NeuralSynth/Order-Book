# Architecture

How the code is organised and how the pieces fit together. For *why* each choice was made,
see [DESIGN_RATIONALE.md](DESIGN_RATIONALE.md). For measurements, see [REPORT.md](REPORT.md)
and [REPORT_DETAILS.md](REPORT_DETAILS.md).

## 1. What the system is

A limit order book **without matching**. It accepts adds, cancels and queries, and keeps
price levels up to date. Nothing ever trades, so there is no time priority and no order
queue per level. That one fact shapes every data structure below.

Public API (identical for every implementation):

| Call                                  | Result                          |
|---------------------------------------|---------------------------------|
| `add_order(id, side, price, qty)`     | `void`                          |
| `cancel_order(id)`                    | `bool` (false if unknown)       |
| `get_bbo()`                           | `BBO` (best bid and ask)        |
| `get_bids(depth)`, `get_asks(depth)`  | `vector<Level>`, best first     |
| `check_invariants()` (extra)          | `bool`, O(N) self-check, tests only |

Price bands: bids 50.00–99.99, asks 100.01–150.00, 1 tick = 0.01. 100.00 is never valid.
That gives 5,000 levels per side and 10,001 tick slots in total.

The project builds **three interchangeable implementations** (A, B, C) of this API and a
harness that verifies them against a naive oracle and benchmarks them on one shared workload.

## 2. Repository layout

```
include/
  types.h              API types (Side, Level, BBO), tick constants, price<->tick conversion, OrderInfo
  order_book_iface.h   compile-time interface check: implements_order_book<Book>()
  book_a.h             A: std::map levels + std::unordered_map orders
  book_b.h             B: sorted std::vector levels + std::map orders
  book_c.h             C: direct-indexed array + bitmap + open-addressing hash orders
src/
  workload.h/.cpp      deterministic operation stream (seeded mt19937)
  oracle.h             deliberately naive reference book (verification only)
  verify.h/.cpp        lockstep comparison of A/B/C against the oracle (`bench --verify`)
  bench.cpp            the one binary: benchmark, latency, verify, generate-only
tests/
  edge_tests.cpp       hand-written edge cases, run against the oracle and every book
scripts/
  build.sh             plain g++ build in release / perf / debug / asan modes
  run_bench.sh         every repetition in a fresh process, medians
  run_perf.sh          perf stat + perf record (Linux)
  perf_summary.sh      builds results/*/perf_summary.md from raw perf output
CMakeLists.txt         equivalent build, -O2 forced
.github/workflows/     CI: build, edge tests, verify, ASan/UBSan, CMake
results/               raw evidence (wsl/ = graded measurements, windows-dryrun/ = smoke run)
docs/                  ARCHITECTURE, DESIGN_RATIONALE, report, report_details
```

## 3. Layered view

```
            +-----------------------------+
            |  bench.cpp  (CLI, timing)   |   templates on the book type
            +--------+--------------+-----+
                     |              |
           +---------v----+   +-----v---------+
           | workload.cpp |   |  verify.cpp   |
           | Op stream    |   | lockstep diff |
           +---------+----+   +-----+---------+
                     |              |  \
                     |              |   +--> oracle.h (naive reference)
              +------v--------------v------+
              |  BookA   BookB   BookC     |   same API, different internals
              +------+--------------+------+
                     |              |
              +------v--------------v------+
              |   types.h   (ticks, API)   |
              +----------------------------+
```

Dependencies only point downward. The books depend on `types.h` and
`order_book_iface.h` and on nothing else in the repo. The oracle also stays independent of
the books so that it can catch shared bugs.

## 4. Data model shared by all implementations

* **Prices are integer ticks inside the book.** `price_to_tick` (rounds with `llround`)
  converts once at the API boundary and `tick_to_price` converts back. Every implementation
  and the harness use that one conversion for output, so equal ticks give bit-identical
  doubles.
* **A level is `{qty, count}`**: the summed quantity of live orders at that tick, and how many
  orders there are. `count == 0` means the level is empty.
* **An order is `{side, tick, qty}`** stored by id. This is all that cancel needs to find and
  update its level.

Operation flow (the same in all three, only the containers differ):

```
add_order(id, side, price, qty)
  tick = price_to_tick(price)
  orders[id] = {side, tick, qty}
  level(side, tick).qty += qty ; .count += 1     (create the level if new; update best)

cancel_order(id)
  o = orders.find(id)  -> not found: return false
  orders.erase(id)
  level(o.side, o.tick).qty -= o.qty ; .count -= 1
  if count == 0: remove the level; if it was the best, find the next best
  return true

get_bbo()            read the best level of each side
get_bids/asks(d)     walk d levels from the best outward
```

## 5. The three implementations

| | A | B | C |
|---|---|---|---|
| Order store | `unordered_map<id, OrderInfo>` (chained, node per order) | `map<id, OrderInfo>` (red-black tree) | open-addressing table, 16 B slots, 2^21 slots pre-sized |
| Level store | `map<tick, LevelData>` per side | sorted `vector<LevelEntry>` per side, best at `back()` | one 10,001-slot array indexed by `tick - 5000` |
| Best price | `begin()` | `back()` | cached index, refreshed through a two-level bitmap |
| Allocation per op | node per order, node per new level | node per order | none |

### A: baseline from standard containers
`include/book_a.h`. Two ordered maps for levels (bids use `std::greater`, so the best is
always `begin()`) and a chained hash map for orders. Nothing is reserved, on purpose.

### B: contiguous levels, tree orders
`include/book_b.h`. Levels sit in one vector per side, ordered worst to best, so the best is
at the back and depth queries are a contiguous reverse walk. A single template
`worse<Side>` defines the order for both sides, so one `std::lower_bound` serves both.
Vectors are reserved to 5,000 entries, so they never reallocate. Orders live in a
`std::map`, so each cancel does a tree descent.

### C: flat, preallocated, bit-searched
`include/book_c.h`. Three parts:

1. **Levels**: `levels_[tick - 5000]`, a plain array. Lookup is one index.
2. **Bitmap**: 157 words of 64 bits (bit set means the level is non-empty) plus 3 summary
   words (bit set means the word is non-zero). When the best level empties,
   `find_prev` / `find_next` locate the next one with at most one masked word, a scan of
   the 3 summary words, and one more word, each resolved by a single `clz` or `ctz`.
3. **Order table**: linear probing, Fibonacci hashing, backward-shift deletion, empty slot
   marked by `qty == 0`. Doubles when the load would exceed 0.5.

```
levels_  [ 0 ........................ 10000 ]    index = tick - 5000
words_   [157 x 64-bit]   bit i = levels_[i].count > 0
summary_ [  3 x 64-bit]   bit w = words_[w] != 0
best_bid_ / best_ask_     cached indices (or -1)
slots_   [ id | qty | tick ] x 2^21              16 B each, 4 per cache line
```

Bids search only downward and asks only upward from their own cached index, so the shared
bitmap never mixes the two sides. Index 5000 (price 100.00) is never set.

### Complexity

N = live orders, L = levels on a side (at most 5,000), d = min(depth, levels on that side).

| Operation     | A                                       | B                                                | C                                              |
|---------------|-----------------------------------------|--------------------------------------------------|------------------------------------------------|
| add_order     | O(log L) + O(1) avg hash insert         | O(log N) + O(log L), + O(L) shift for a new level | O(1) expected; O(N) once per table doubling    |
| cancel_order  | O(1) avg hash + O(log L) tree find      | O(log N) + O(log L), + O(L) shift if level empties | O(1) expected; bitmap search of at most 5 words |
| get_bbo       | O(1)                                    | O(1)                                             | O(1)                                           |
| get_bids/asks | O(d)                                    | O(d)                                             | O(d), one bitmap search per level              |

Caveats behind the entries:
* **A.** Hash insert is O(1) *amortised average*. A rehash makes one insert O(N), and heavy
  collisions make it O(N) worst case. Nothing is reserved, so rehashes happen during a run.
  `begin()` is O(1) because libstdc++ caches the leftmost node; the standard guarantees
  constant-time `begin()` for all containers anyway. `map::erase(iterator)` is amortised O(1).
* **B.** Adding or removing a level shifts every *better* level, so it is O(L) worst case. In
  the graded run new levels appear only during warm-up (13,845 times, all before op ~161k).
* **C.** Hash insert is expected O(1) at load at most 0.5 and O(N) worst case if ids cluster
  badly. The bitmap search is O(range / 64), a constant for the fixed 10,001-tick range.

## 6. Interface enforcement without inheritance

There is no virtual base class. `implements_order_book<Book>()` (in
`order_book_iface.h`) `static_assert`s every signature, and each book header ends with
`static_assert(implements_order_book<BookX>(), "")`. `bench.cpp`, `verify.cpp` and the
tests are templates on the book type, so every call is direct and inlineable.

## 7. Workload generator

`src/workload.cpp` builds the whole operation vector **before** any timing.

* `std::mt19937(seed)`; mix 70% add / 20% cancel / 10% BBO (graded).
* Side 50/50, qty uniform 1–100, price uniform inside the side's band.
* A cancel always targets a live order, picked uniformly from a vector of live ids using
  swap-with-last removal (O(1)). If nothing is live, an add is generated instead.
* Ids are unique and never reused: sequential for the graded run, or a bijective
  64-bit scramble (`splitmix64` finaliser) for the non-graded variant.
* Depth queries are not stored as ops. The harness issues `get_bids(10)` + `get_asks(10)` after
  every 100th op, extra to the 1M.
* `hash_workload` (FNV-1a over every field) is printed so that identical streams are visible
  across implementations and machines.

Variants: `--mix thin` (45/45/10, thin book, so levels empty constantly) and
`--ids scrambled`. Both are non-graded stress variants.

## 8. Verification architecture

```
workload ──► oracle ──┐
        └──► book X ──┴─► compare after EVERY op
                          BBO, get_bids(10), get_asks(10), cancel result
                      every 10k ops (1k thin) and at the end:
                          full depth of both sides + book.check_invariants()
```

* `OracleBook` (`src/oracle.h`) shares no technique with the real books: `std::map` of
  orders, a plain array of level totals, a linear scan for best, its own `std::round`
  conversion, and unconditional precondition aborts.
* `bench --verify` runs three passes: the graded workload for A, B, C; a thin-book workload
  with scrambled ids (200k ops, seed 43); and C again from a 16-slot table
  (`BookCSmallTable`) to force probe chains and wraparound.
* `tests/edge_tests.cpp` covers hand-written cases (empty book, level removal, best change,
  cancel unknown/twice, depth beyond levels, bitmap word and summary boundaries, a 50k-op
  random test of C from a 2-slot table).
* CI (`.github/workflows/ci.yml`) runs release build + edge tests + verify, the same under
  ASan/UBSan, and a CMake build.

## 9. Benchmark architecture

`src/bench.cpp` is one binary, templated on the book type.

Each run: a fresh book per pass (construction not timed), then

1. **Total pass**: one clock pair around the whole loop (overhead negligible). This is the
   headline number.
2. **Per-op pass**: a clock pair around each op, minus the calibrated empty-pair cost, giving
   mean ns per add, cancel and BBO. Depth queries are timed as their own category.
3. A checksum folds in every query result (prices as raw bits) and every cancel result. It
   must be identical across runs, passes and implementations, and it stops the compiler from
   discarding the work.

`scripts/run_bench.sh` runs each repetition in a fresh process and reports medians.
Optional flags: `--latency` (percentiles), `--total-only` (for perf), `--batch` (block
timing and a clock-perturbed pass), `--ids`, `--mix`, `--generate-only` (perf baseline).

## 10. Build and configuration

* Graded flags: `-std=c++17 -O2 -DNDEBUG`. CMake's default Release is `-O3`, so
  `CMakeLists.txt` overrides it.
* `scripts/build.sh` modes: `release`, `perf` (adds `-g -fno-omit-frame-pointer`), `debug`
  (`-O0`, asserts on), `asan`. Each writes a differently named binary so a non-release
  build cannot be timed by mistake.
* Tests always keep `assert()` on, even in release.
* Book C requires GCC or Clang (`__builtin_clzll` / `__builtin_ctzll`).

## 11. Preconditions and limits

* Documented preconditions (asserted in debug builds only): unique ids, prices inside the
  side's band, `qty >= 1`, `depth >= 0`; for C also `qty <= INT32_MAX`.
* C's table doubles on demand, so its capacity is not a limit. Its price range is: it is fixed
  at 10,001 ticks.
* Results come from one machine (WSL2). Hardware counters were unavailable and are reported
  as not supported, never estimated.
