# Design Rationale

Each decision below is written as **Decision → Cause → Alternatives rejected → Consequence /
cost**. The *cause* is the reason the decision follows from the problem, not just a
preference. Measurements are summarised in [report.md](REPORT.md), with the supporting
evidence in [report_details.md](REPORT_DETAILS.md). Structure and complexity are described in
[ARCHITECTURE.md](ARCHITECTURE.md).

Where a claim is a hypothesis or an expectation rather than something measured, it says so.

---

## Part 1: Problem-level decisions

### D1. Store level totals, not per-order queues
* **Decision.** A level is `{qty, count}`. An order is `{side, tick, qty}`, stored by id.
* **Cause.** The book has no matching. Per-order queues exist to give time priority between
  orders at one price, and priority only matters when an order is matched. Here the only
  question a level ever answers is "what is the total quantity?" Cancel needs the order's
  own quantity and tick, both of which are in the id lookup.
* **Rejected.** A FIFO list per level (extra allocation and pointer maintenance per order, with
  no query that reads it). Storing only a tick per order (cancel would not know how much to
  subtract).
* **Consequence.** Cancel is "look up, subtract". `count` is kept so that "level is empty" is
  exact and checkable, and not inferred only from `qty == 0`.

### D2. Integer ticks internally, `double` in the public API
* **Decision.** The API keeps `double` prices as specified. Inside, everything is an
  integer tick (1 tick = 0.01), converted once per call.
* **Cause.** Floating-point keys are unsafe: `100.01 * 100` can evaluate to `10000.999…`, so
  truncating gives the wrong level and equality on doubles is unreliable. Integers give exact
  keys, exact comparison, and the array index that C needs.
* **Rejected.** Changing the API to integer prices (a deviation from the specification that
  would need defending). Using `double` as a map key (the hazard above).
* **Consequence.** Conversion uses `llround`, never a cast. Output goes through one
  `tick_to_price` for every implementation, so equal ticks give bit-identical doubles and the
  verifier can compare prices with `==`.

### D3. Three implementations that differ in every aspect
* **Decision.** A, B and C differ pairwise in order store, level store, best-price method and
  cancel path (comparison table in [ARCHITECTURE.md](ARCHITECTURE.md) §5).
* **Cause.** The point is to compare designs. If two shared a component, a result could not be
  attributed: a speed difference might come from either part. Making each component differ
  lets the profile say which choice carried the cost.
* **Consequence.** Each design is a *package* of choices, so a result says "this package is
  faster", and attributing it to one component needs the profile evidence (which the report
  gives).

### D4. Preconditions instead of release-mode validation
* **Decision.** Duplicate ids, out-of-band prices, price 100.00 and `qty < 1` are
  preconditions, asserted in debug builds only.
* **Cause.** The specification excludes them and the generator never produces them. A check
  in the timed path adds a branch to every add, identically for all three, for no benefit
  here. It would also dilute what is being compared.
* **Rejected.** Validate and return an error (the right choice for a production book).
* **Consequence.** Invalid input is undefined in release builds. The oracle checks every
  precondition in every build, so the *generator* is validated even though the books are not.

---

## Part 2: What the workload dictates

### D5. Design for a book that saturates early, and say so
* **Observation (measured by replay).** About 700k adds and 200k cancels leave ~500k live
  orders over 5,000 levels per side. All levels fill within ~16% of the run, and after that no
  level empties. The best level emptied only 6 times in 1M ops.
* **Cause of the decision.** Because level creation, level removal and "find the next best"
  almost never run, the benchmark mostly measures *lookups*: the order store and the level
  lookup. Design effort and explanation therefore concentrate there, and the report states the
  limitation instead of claiming the rare paths were exercised.
* **Evidence.** Counts from replaying the graded workload (seed 42, 1M ops) through the oracle.
  They are not timings (`bench --verify` prints them):

  | Property                          | Value                                                  |
  |-----------------------------------|--------------------------------------------------------|
  | Live orders at end                | 501,168                                                |
  | Non-empty levels at end           | 5,000 / 5,000 bid, 5,000 / 5,000 ask                   |
  | Levels created (empty → non-empty)| 13,845                                                 |
  | Levels emptied (non-empty → empty)| 3,845, all before op 160,755; none in the second half |
  | Best level emptied by a cancel    | 1 (bid), 5 (ask) in 1M ops                             |

  The first estimate (coupon-collector: every level filled after ~5000 · ln 5000 ≈ 42k adds per
  side, so an emptied level is then very rare) is confirmed, and the real run saturates even
  earlier than that suggests.
* **What the profiles say.** For cancel, the order-store lookup carries the cost in A and B
  (B: `std::map<id>::find` 32.5% of samples against under 2% for its level search; A: hash
  bucket search 10.8% against 3.4% for its level lookup). For **add in A** it does not: the two
  level-map lookups take 21.9%, more than the hash insert (7.1%). The assumption that A's add is
  allocation-bound was wrong (`malloc` + `free` ≈ 1.2%). Details are in `REPORT_DETAILS.md` §2.2.
* **Consequence for verification.** A planted bug in a rarely-run path passed the graded
  workload, so verification gained a thin-book workload that forces those paths (D23).

### D6. Never reserve A's hash table
* **Decision.** `BookA` does not call `reserve()`.
* **Cause.** A is the "plain standard containers" baseline. Per-node allocation and rehash
  spikes are part of what that design *is*, and removing them would turn A into a different
  design. They should show up in tail latency and page faults.
* **Consequence.** A's rehash is a candidate for its worst single operation (8.3 ms). That
  is plausible but untested, and it is listed as a next step in the report.

---

## Part 3: Implementation A (tree levels, chained-hash orders)

### D7. `std::map` per side, bids ordered with `std::greater`
* **Cause.** With the comparator flipped for bids, the best price is `begin()` on both
  sides, so `get_bbo` is O(1) and depth is a forward walk with no special case. A balanced
  tree gives O(log L) insert/erase at any price, so no level operation is ever slow.
* **Cost.** One heap node per level and pointer chasing on every level lookup, which are the
  accepted costs of a baseline.

### D8. `std::unordered_map` for orders
* **Cause.** Cancel is a lookup by an arbitrary id, so a hash gives O(1) average. It is the
  textbook choice and the reference point for the other two.
* **Cost.** A heap node per order and chained buckets. Chains are pointer-linked, so a lookup
  touches at least the bucket and the node.

### D9. Erase a level the instant its count reaches 0
* **Cause.** It keeps an invariant that is cheap to state and check: *no stored level is empty*.
  Then "best price = `begin()`" is correct with no skipping of empty entries, and
  `check_invariants` can assert it.

---

## Part 4: Implementation B (sorted-vector levels, tree orders)

### D10. Levels in one contiguous sorted vector
* **Cause.** Binary search over contiguous memory is cache-friendly, and a depth query is a
  linear walk. With at most 5,000 levels per side (~120 KB), the whole level array is small
  enough to live in cache.
* **Cost.** Insert and erase of a level shift every element after it: O(L). B accepts this
  because level changes are rare in the graded run (D5). In a workload where levels churn, this
  would be the weak point.

### D11. Best level at the **back**, worst at the front
* **Cause.** Insert and erase shift the elements *after* the position. Books are most active
  near the top, and keeping the best at the back means changes there move few elements. It
  also makes `back()` the O(1) best price and lets depth walk in reverse.
* **Rejected.** Best at the front (every change near the top would shift almost the whole
  vector). Hash of levels plus a heap of prices with lazy deletion (depth would need a copy
  and partial sort, and stale heap entries add complexity).

### D12. One `worse<Side>` template for both sides
* **Cause.** Bids sort ascending and asks descending. Writing that as one comparator with the
  side as a *template* parameter makes the branch compile-time, so a single `lower_bound`
  serves both sides with no runtime branch in the comparator and no duplicated code.

### D13. Reserve 5,000 entries per side
* **Cause.** A side can never hold more than 5,000 levels, so the vectors can never
  reallocate. That removes a reallocation spike and makes B's memory behaviour predictable.
  It is also a fair counterpart to A, whose growth is deliberately not hidden (D6). The
  report's page-fault analysis accounts for it.

### D14. `std::map` for orders
* **Cause.** It deliberately pairs a cache-friendly level structure with a cache-hostile order
  structure, so the two halves of B have opposite memory behaviour. The expected cost is about
  19 dependent loads per cancel at ~500k orders, and the profile confirms the order lookup
  dominates B's cancel.
* **Consequence.** B's contiguous levels only help depth queries; the order tree slows every
  cancel. This is why the report does not recommend B.

---

## Part 5: Implementation C (direct array, bitmap, open-addressing hash)

### D15. Direct-indexed level array
* **Cause.** The price range is fixed and small (10,001 ticks), so a level is found by
  `tick - 5000` with no search and no allocation. A bounded domain makes any search structure
  needless.
* **Cost.** Memory is proportional to the range, not to the number of levels. If the range
  were wide or unknown this would not work, and the report names that as the condition for
  deploying C.

### D16. Cached best price plus a two-level bitmap
* **Cause.** A cached best index makes `get_bbo` a load. The only time it must change on
  cancel is when the best level empties, and then a naive scan could cover up to 5,000 slots.
  A bitmap of "non-empty" bits bounds that to a few word operations (one masked word, at most
  3 summary words, one word), each resolved by a single `clz`/`ctz`.
* **Why it is there despite being rarely used.** In the graded run it fires about six times,
  so it does not affect the headline time. It is there for **predictable worst-case latency**:
  a deployment cares about tails, and the bitmap removes the one unbounded-looking path.
* **Details defended.** `clz(0)` and `ctz(0)` are undefined, so every call is preceded by a
  non-zero check. Bids search only downward and asks only upward, so one shared bitmap never
  mixes sides. The builtins are GCC/Clang-specific because C++17 has no portable equivalent
  (`std::countl_zero` is C++20), and a `#error` guards other compilers.

### D17. Open addressing with linear probing and backward-shift deletion
* **Cause.** A flat table avoids per-order allocation and keeps probes in adjacent memory: a
  16-byte slot means four per cache line. At a load factor of at most 0.5 (about 0.24 in the
  graded run), most lookups hit on the first slot, so a cancel is about one scattered load.
* **Why backward-shift, not tombstones.** Tombstones accumulate over a long run and lengthen
  every probe. Backward shift keeps chains short and the table clean.
* **Cost.** Deletion is the subtle part: an entry may move into the hole only if its home
  slot is *not* cyclically within `(hole, j]`; otherwise it becomes unreachable. This is the
  code most likely to hide a bug, which is why verification targets it directly (D21).
* **Rejected.** Direct indexing by id (assumes dense sequential ids). Chaining (that is A).

### D18. 16-byte slots: no side field, `qty == 0` marks empty
* **Cause.** Side is recoverable from the tick (`tick < 10000` means Buy), so storing it
  wastes space. Using `qty == 0` as the empty marker means no id value is reserved, so any
  id, including 0 and `UINT64_MAX`, is valid. Slot = id (8) + qty `int32` (4) + tick (4) = 16 B,
  an exact fit in a cache line.
* **Cost.** An extra precondition (`qty <= INT32_MAX`), asserted in debug builds and
  documented.

### D19. Fibonacci hashing
* **Cause.** Multiplying by 2^64/φ and keeping the *top* bits spreads sequential ids evenly
  with one multiply and a shift. Taking low bits of sequential ids directly would cluster.
* **Caveat to state honestly.** The graded ids are sequential, which is almost ideal for this
  hash, so collisions (and backward-shift deletion) barely run in the graded workload. The
  scrambled-id variant exists to test the other case. The same sequential ids also flatter A,
  because libstdc++'s `std::hash<uint64_t>` is the identity.

### D20. Pre-size 2^21 slots (32 MB), and grow instead of asserting
* **Cause (pre-size).** 2^21 slots at ~500k live orders is a load of ~0.24, well under 0.5, and
  allocating and zeroing the table in the constructor moves its page faults out of the timed
  region. That must be stated when analysing page faults.
* **Cause (grow).** If the load would exceed 0.5 the table doubles and rehashes. In the graded
  run this never happens. An assertion would instead make C silently wrong in a release build
  on any larger input. Growth costs a few lines and keeps the book correct for every input.
* **Cost.** Fixed 32 MB footprint regardless of use.

---

## Part 6: Verification decisions

### D21. A naive, independent oracle
* **Cause.** If A, B and C shared a bug (say in a common helper), they would agree with each
  other, and "they agree" would prove nothing. The oracle therefore shares no technique with
  them: `std::map` orders, a plain array of level totals, a linear scan on every query, and its
  own `std::round` conversion so a bug in `price_to_tick` cannot hide.
* **Consequence.** Exact equality against one oracle implies the three books are identical to
  each other.

### D22. Compare after every operation, deep-check periodically
* **Cause.** A divergence is easiest to diagnose at the operation that caused it. So BBO,
  `get_bids(10)`, `get_asks(10)` and every cancel result are compared after each op. Full-depth
  comparison and `check_invariants()` are O(N), so they run every 10k ops (1k in the thin run)
  and at the end.

### D23. A thin-book workload, scrambled ids, and a 16-slot table for C
* **Cause.** The graded workload saturates, so rare paths barely run, and sequential ids almost
  never collide in C's 2M-slot table. A planted bug (an emptied level at 150.00 never erased)
  passed the graded verify alone. So `--verify` also replays 200k ops at 45/45/10 (which keeps the
  book thin and empties levels constantly), with scrambled ids (which spread over the 64-bit
  range), and runs C again from a 16-slot table (which forces long probe chains and wraparound).
  The thin run is 200k ops (seed 43) that leave a book of a few hundred orders, with 87,749
  level emptyings and 1,513 best-level emptyings. It is verification-only, never benchmarked.
* **Evidence.** The verifier was tested with bugs planted in scratch copies (never committed).
  Every one made both `edge_tests` and `--verify` exit 1:

  | Impl | Planted bug                               | Caught by `--verify` in       |
  |------|-------------------------------------------|-------------------------------|
  | A    | emptied level at 150.00 never erased      | thin-book                     |
  | A    | cancel subtracts 1 too few when qty is 37 | graded (deep check)           |
  | A    | best bid read from second level           | graded                        |
  | B    | best level never erased                   | graded                        |
  | B    | depth walks worst-first                   | graded                        |
  | B    | `lower_bound` → `upper_bound`             | graded                        |
  | C    | next best ask skips the adjacent tick     | thin-book                     |
  | C    | summary bit never cleared                 | graded (invariants)           |
  | C    | backward shift ignores table wraparound   | thin-book, 16-slot table only |
  | C    | no backward shift at all                  | thin-book                     |
  | C    | new better bid not cached                 | graded                        |

  The wraparound bug is the case that needs the small table, and the shift-condition bugs are
  why scrambled ids matter: with sequential ids and a 2M-slot table, C's deletion code barely runs.

### D24. Edge tests, run on every book including the oracle
* **Cause.** Hand-written cases (empty book, depth above level count, cancel of unknown and
  already-cancelled ids, level re-creation, boundary prices, float rounding, large ids, bitmap
  word and summary boundaries, a 50k-op random test of C from a 2-slot table) pin down behaviour that
  random streams can miss. Running them on the oracle too checks the tests themselves.

### D25. Sanitizers and CI
* **Cause.** Open addressing and manual bit manipulation are exactly where out-of-bounds access
  and undefined shifts hide. ASan/UBSan run the full verify and tests. CI repeats the release
  build, tests, verify, the sanitizer build and the CMake build on every push, so a regression
  cannot sit unnoticed.

---

## Part 7: Harness and measurement decisions

### D26. Templates on the book type, no virtual dispatch
* **Cause.** A virtual call adds the same overhead to every implementation, blurring the
  comparison and blocking inlining. Templates keep calls direct, and compile-time
  `static_assert`s (`implements_order_book`) still enforce the interface.

### D27. Generate the workload before timing, and share it
* **Cause.** RNG and live-set bookkeeping must not appear inside the timed region, and every
  implementation must replay the identical stream. `hash_workload` prints a fingerprint so
  that identity is visible. The standard fixes `mt19937`'s output but not
  `uniform_int_distribution`, so the same stdlib (libstdc++) is needed for the same stream,
  and the hash exposes any difference.

### D28. Depth queries are extra to the 1M ops
* **Cause.** Folding them in would distort the 70/20/10 ratio and mix a heavier operation (building
  a vector of 10 levels) into the totals. They are issued after every 100th op and timed as
  their own category.

### D29. Report total time as the headline; per-op as supporting evidence
* **Cause.** One clock pair around the whole loop has negligible overhead. Per-op timing adds a
  clock read around every operation, and the measurements showed it distorts C: its per-op
  means sum to more than its total, and an extra clock read between operations slows C by
  ~71 ns/op while leaving A and B unchanged. The likely reason (untested) is that reading the
  clock serialises C's otherwise overlapping loads. C's per-op figures are therefore reported
  as upper bounds.

### D30. Every repetition in a fresh process; medians
* **Cause.** A and B allocate and free hundreds of thousands of nodes per run, so heap state could
  carry over between in-process runs. An early smoke run on Windows suggested this. It did not
  reproduce under Linux/glibc (in-process spread of 1.09–1.24×), but fresh processes remove the
  question, so the medians of fresh-process runs are the reported numbers.

### D31. Measure on WSL2 and mark missing counters `n/s`
* **Cause.** No native Linux machine was available, and WSL2 exposes software counters only.
  It does give a 12 ns clock (100 ns on Windows/MinGW), `perf record` sampling and a sanitizer
  pass. Hardware-counter rows are labelled not supported and are never estimated. Substitute
  evidence (annotated hot loops, a clock-perturbation experiment, sample profiles) is clearly
  labelled as indirect.
* **Failed attempt kept visible.** The block-timed least-squares fit gave R² ≈ 0 and is
  excluded from the reported numbers. It stays in the code and results so the attempt is
  visible, and removing it is a reasonable alternative.

### D32. `-O2 -DNDEBUG`, overridden explicitly in CMake
* **Cause.** The task fixes `-O2`, and CMake's Release default is `-O3`, so `CMakeLists.txt` sets
  it. `NDEBUG` strips debug-only invariant asserts from timed builds. Perf builds add only
  `-g -fno-omit-frame-pointer`, so call stacks can be walked without changing code generation
  materially. Each build mode writes its own binary name so a debug or sanitizer binary cannot
  be timed by mistake.

### D33. `--total-only` under perf
* **Cause.** Without it, the per-op pass would add ~2M clock calls to the counters and swamp
  what is being measured. A `--generate-only` baseline separates the generator's share of each
  counter from the book's.

### D34. Non-graded variants reported separately
* **Cause.** Scrambled ids and the thin mix test conclusions the graded workload cannot
  (hash-friendliness and rare paths), but they are not what the task specifies. They are
  reported in separate rows and files so the graded numbers stay clean, and the graded code
  path and checksum are unchanged by them.

### D35. Fold every result into a checksum
* **Decision.** The harness folds every BBO, depth result and cancel result into an FNV-style
  checksum (prices as raw bits) and exits non-zero if it differs between runs, passes or
  implementations.
* **Cause.** Without a consumer for the results the compiler could delete the work being timed.
  The checksum is also a cheap cross-check: it is identical for A, B and C on the graded
  workload (`cfa9e743f13cd8a8` with libstdc++), consistent with `--verify`.

---

## Part 8: Summary of costs we accepted

| Choice | What it costs | Where it would hurt |
|--------|---------------|---------------------|
| A: no reserve | rehash spikes, node per order | tail latency |
| B: O(L) level shifts | slow level insert/erase | workloads with level churn |
| B: tree of orders | ~19 dependent loads per cancel | every cancel at large N |
| C: fixed range array | memory tied to the range, not the level count | wide or unknown price bands |
| C: 32 MB table | fixed footprint | memory-constrained hosts |
| C: custom deletion | subtle code that needs targeted tests | future maintenance |
| Preconditions only | undefined on bad input in release | untrusted callers |
| Sequential graded ids | flatters hashes and trees | real id patterns that are not sequential |
| WSL2 measurements | no hardware counters | claims about IPC, branches, cache |

**Recommendation that follows from these causes:** deploy C if the price band is fixed and
narrow, and A with a pre-reserved hash table if it is not (see report §11.5).
