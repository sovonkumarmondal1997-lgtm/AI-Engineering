# Module 14 — Standard Library Toolkit: Practice Questions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Location:** Module root · `practice-questions.md`  
**Curriculum position:** 57/88 · Module 25/26  
**Reference environment:** Python 3.13 (CPython 3.13.5; HTTPX 0.28.1 for the designated third-party client tasks)  
**Learner status:** Not started. All results and evidence fields are intentionally blank.

## 1. Purpose, prerequisites and assessment method

This bank assesses your ability to choose, explain, combine and safely verify Python library utilities independently. It is a supplement to the twenty lesson assessments, their independent exercises, the module project and the [completion gate](completion-gate.md). It is not a new theoretical lesson, an answer key, a reference implementation or a substitute for any existing required competency. Begin with the [module README](README.md) and use the [module roadmap](roadmap-Standard-Library-Toolkit.md) for the approved sequence when available. Follow the [project README](Projects/README.md) and [original project brief](Projects/01-standard-library-file-and-time-toolkit.md) for the core project; no standalone exercise here changes that brief's contract.

**Prerequisite check:** Confirm readiness using completion gate §3 before the corresponding branch: modules 06–07 for error handling, validation, paths, bytes/text and CLI; module 08 for imports/environments; module 09 for debugging and tests; modules 10, 12 and 13 as applicable to object/context/iterator reasoning; basic SQL and networking awareness for those branches. A missing prerequisite is a blocker to remediate rather than a reason to skip a competency.

### Assessment sequence

Each lesson set contains eight numbered questions. `B01–B03` are beginner-level retrieval/terminology; `I01–I03` are intermediate-level trace, independent implementation and controlled modification; `A01–A02` are advanced-in-module debugging/review and engineering defense. Start with B, move to I after you can explain the concepts, then A. Finish the cross-subcategory challenges after the corresponding lessons. These labels are question IDs, not the project tasks I01–I04 or project gates.

1. Attempt every question independently before looking at notes, earlier code, documentation answers or AI-generated explanations. Write a prediction/plan first. Do not run a trace before recording the predicted output, state or exception.
2. For a coding question, record a precise contract (input types, bounds, result, error and resource policy), a small independent oracle, pseudocode and a hand trace. Implement in a learner-owned scratch directory, not in the curriculum tree. Use explicit exceptions for runtime validation; do not depend on `assert` for untrusted input.
3. For every executable trace, explain imports, calls, state changes and result types; compare your recorded prediction with the observed run. Then create a small fresh variation and test at least one relevant failure. Do not just copy and execute the snippet.
4. For implementation and modification questions, supply meaningful tests: a normal case, empty/minimum where supported, exact boundary, plus-one or malformed case, and a resource/preservation check wherever relevant. A variation must retain the base contract except the stated change. For debugging/review, reproduce a harmless defect in a disposable fixture or use a static critique when execution would be unsafe; retain a regression test and explain the repair.
5. After independent work, consult the relevant lesson and official versioned API documentation to check assumptions. If assistance is used, record precisely what changed, verify it, then solve a new unaided case. Do not treat instructor observations as your own results.
6. Mark gaps, revisit after one day and again after one week with a fresh equivalent fixture and no answer cues. Record errors and corrective tests. A delayed revisit is a learning practice, not a guarantee of retention or an automated schedule.

### Safe assessment environment and evidence rules

- Use a private, authorized, stationary synthetic workspace; create fixtures with `TemporaryDirectory`, do not access real data or arbitrary paths, do not overwrite unrelated files, and verify actual closure and cleanup. No unknown archives, archive extraction, external network endpoints, production credentials, arbitrary shell text, or destructive testing. Any link tests must use authorized synthetic targets and capability checks; a lexical or mocked link test is not a native one.
- Use bounded input and outputs. Unless a question explicitly says otherwise, ordinary validation failure raises a clear documented exception and returns no successful partial result. Bound all raw reads and loops; cap file/response/archive sizes before parsing where possible, and do not claim complete hostile-input protection. Record platform-dependent features as blocked if unavailable. Do not simulate a native result and label it observed.
- Use explicit clock and input-unit policies. For timeouts use finite budgets, fixture-owned loopback addresses with OS-assigned ports and deterministic fake clocks for retry decisions; no change to system clocks. Stop any server and join fixture workers with a finite budget. HTTPX is external; use the lesson's dependency/setup contract. Requests is a documentation comparison unless explicitly tested. Do not install packages simply to run an unrelated task.
- Use no real keys or tokens. Public teaching keys and ephemeral synthetic values are acceptable only in these local exercises. Do not display actual secret values. Keep sanitized diagnostics and evidence. Do not run a deliberately unsafe implementation against real data or a real endpoint.
- Unless explicitly testing an injected clock, use measured timing only after verification of equivalent behavior. Describe actual units and environment; no fabricated performance observations or speedup claims. Do not equate passing a test with production security, cross-platform correctness or statistical proof.

### Recording results

Use the completion gate's evidence template and diagnostic rubric. Run implemented test modules from their learner-owned directory using:

```bash
python -m unittest discover -v
python -O -m unittest discover -v
```

Capture actual discovery counts, exit status, failures and skips. A green zero-test run does not pass. Do not weaken tests or mock away the implementation under test. Keep solutions and expected outputs in your own attempt records, not in this bank; complete solutions are intentionally withheld until you attempt the activities. No additional numeric pass threshold is introduced here: the applicable lesson and module gate, not the count of answered questions, governs completion. Suggested use: complete each set after its lesson and return to it during spaced review; this bank is additional practice, not a revised hour estimate.

## 2. Assessment navigation and question distribution

All 20 technical lesson sets follow the original subcategory order and existing completion-gate L-identifiers. Each set has 3 beginner, 3 intermediate and 2 advanced questions. The 12 integrated challenges appear after these sets, for a total of 172 numbered question groups (some include multiple subparts). These prompts do not introduce a new mandatory project or override approved governance. Relative links require the downloaded files to be placed at their original paths.

| Subcategory | Lesson IDs | Sets | Questions |
|---|---|---:|---:|
| SC01 — Time, numeric and statistical utilities | L01–L04 | 4 | 32 |
| SC02 — Collections, iteration and functional utilities | L05–L09 | 5 | 40 |
| SC03 — Filesystem, archives, processes and portability | L10–L12 | 3 | 24 |
| SC04 — Database access and transaction lifecycle | L13–L14 | 2 | 16 |
| SC05 — Security, identifiers and configuration | L15–L16 | 2 | 16 |
| SC06 — Networking and HTTP clients | L17–L18 | 2 | 16 |
| SC07 — Object copying, context and resource composition | L19–L20 | 2 | 16 |
| Cross-subcategory and project challenges | C01–C12 (local question IDs) | — | 12 |
| **Total** | | **20** | **172** |

## 3. SC01 — Time, numeric and statistical utilities

### L01 — Calendar time and timestamp normalization

Lesson: [01-datetime-timezones-and-timestamps.md](SC01-Time-Numeric-and-Statistical-Utilities/01-datetime-timezones-and-timestamps.md) · Completion gate §4, `L01`.

**Beginner — recall and explain**

**L01-B01.** Explain the distinction between `date`, naive `datetime`, aware `datetime`, a fixed UTC offset and an IANA named zone. Which information is lost when a timezone is removed?

**L01-B02.** An event arrives as `2025-03-01T00:15:00+05:30`. Describe how to obtain its UTC representation and Unix timestamp in seconds. Explain why replacing `tzinfo` is not the same operation as converting a timestamp.

**L01-B03.** Explain repeated and nonexistent local wall times, the meaning of `fold`, and the role of timezone database availability/version. Why is accepting a naive timestamp using the current computer timezone dangerous for event-time ETL?

**Intermediate — trace and implement**

**L01-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from datetime import datetime, timezone, timedelta
x = datetime.fromisoformat("2025-03-01T00:15:00+05:30")
y = datetime.fromisoformat("2025-02-28T18:45:00+00:00")
print(x == y)
print(x.astimezone(timezone.utc).isoformat())
print((y + timedelta(minutes=90)).isoformat())
```

**L01-I02. Independent implementation.** Implement `normalize_events(values)` for at most 12 strings, each at most 40 characters, using offset-aware ISO timestamps with seconds and optional microseconds. Return UTC ISO strings with explicit `+00:00`, sorted chronologically with stable ordering for equal instants. Use `["2025-03-01T00:15:00+05:30", "2025-02-28T19:00:00+00:00", "2025-02-28T18:45:00+00:00"]` as a fixture. Predict day buckets and equality by hand. Reject naive, invalid and oversized input; do not silently drop an event. Define accepted ISO grammar before coding.

**L01-I03. Controlled modification.** Extend the implementation to report Asia/Kolkata display times without changing the UTC ordering or persisted timestamps. Use a named-zone fixture such as `America/New_York` at `2025-11-02 01:30` and `2025-03-09 02:30` to demonstrate your explicit ambiguous/gap policy. Record timezone availability and label a missing zone as blocked, not UTC fallback.

**Advanced — debug and defend**

**L01-A01. Debug and review.** A colleague sets `parsed.replace(tzinfo=timezone.utc)` for every offset-bearing timestamp. Build a same-instant counterexample, explain the erroneous day aggregation, repair it and preserve a regression test. Also test naive input in normal and optimized execution.

**L01-A02. Engineering application and trade-offs.** For a feature-store event feed, choose a persistent timestamp representation, timestamp precision and display policy. Explain epoch seconds versus milliseconds, ordering equal instants, portability of named zones, and why elapsed job duration belongs in a separate field. State what would require a later data-engineering module.

*Evidence checkpoint:* Record `L01` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L02 — Numerical utilities and representation

Lesson: [04-math-decimal-fractions-and-numerical-utilities.md](SC01-Time-Numeric-and-Statistical-Utilities/04-math-decimal-fractions-and-numerical-utilities.md) · Completion gate §4, `L02`.

**Beginner — recall and explain**

**L02-B01.** Contrast binary floating-point approximation, `Decimal` context precision and exact `Fraction` arithmetic. Choose one for approximate latency, a decimal invoice and a rational allocation and defend each choice.

**L02-B02.** Explain `math.isclose` relative/absolute tolerances, `isfinite`, `fsum` and domain restrictions for `sqrt`. Why is approximate equality inappropriate for an exact financial balance?

**L02-B03.** What are precision, scale, quantization and rounding mode? Compare constructing a Decimal from a string and from a binary float; explain what `localcontext` protects.

**Intermediate — trace and implement**

**L02-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from decimal import Decimal, ROUND_HALF_EVEN, ROUND_HALF_UP, localcontext
from fractions import Fraction
from math import fsum, isclose
print(0.1 + 0.2 == 0.3, isclose(0.1 + 0.2, 0.3))
with localcontext() as ctx:
    ctx.prec = 10
    n = Decimal("2.345")
    print(n.quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN))
    print(n.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))
print(Fraction(2, 7) * 7, fsum([1e16, 1.0, -1e16]))
```

**L02-I02. Independent implementation.** Implement `decimal_total(amounts)` for at most 20 decimal strings of length <=16, each a nonnegative finite decimal with up to three fractional digits and value <=9999. Sum exactly at a sufficient documented local precision, then round the final total to cents with HALF_EVEN. Try `2.345, 1.110, 0.005` as strings; compare with rounding each item first. Reject NaN, infinity, negative input and malformed grammar; test exact ties.

**L02-I03. Controlled modification.** Add a separate function for exact rational proportions from integer numerator/positive denominator pairs (each magnitude <=100); reject Boolean values and zero denominators. Compare the total of `(1,7),(2,7),(4,7)` to an independently reduced fraction. Demonstrate a near-zero sensor comparison with an explicitly chosen absolute tolerance; keep exact and approximate contracts separate.

**Advanced — debug and defend**

**L02-A01. Debug and review.** A validator accepts every number for which `x < 0` is false. Reproduce acceptance of a nonfinite float, identify the comparison flaw, fix and test it. Show that a temporary Decimal context change does not affect caller precision after an error.

**L02-A02. Engineering application and trade-offs.** Design a numerical contract for an ML monitoring job containing cost, latency and ratio features. Specify representations, valid domains, rounding time, error policy and independent oracle. Explain why exact rational arithmetic can have growing numerator/denominator cost and why the standard library is not a vectorized ML engine.

*Evidence checkpoint:* Record `L02` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L03 — Clock selection and elapsed budgets

Lesson: [05-time-monotonic-perf-counter-and-duration-measurement.md](SC01-Time-Numeric-and-Statistical-Utilities/05-time-monotonic-perf-counter-and-duration-measurement.md) · Completion gate §4, `L03`.

**Beginner — recall and explain**

**L03-B01.** Which clock is used for elapsed time and which for calendar timestamps? Distinguish `time.time`, `monotonic`, `perf_counter`, `process_time`, and the nanosecond variants.

**L03-B02.** Explain clock resolution versus accuracy, units and unspecified clock origins. How can a wall-clock correction cause an apparently negative duration?

**L03-B03.** Distinguish a socket-operation timeout, a cooperative deadline and a hard cancellation guarantee. Explain why checking a budget before calling a blocking operation may be insufficient.

**Intermediate — trace and implement**

**L03-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
now = iter([12.0, 12.25, 12.5, 13.0])
deadline = next(now) + 0.5
for current in now:
    print(current, current < deadline, max(0.0, deadline-current))
```

**L03-I02. Independent implementation.** Implement `remaining_budget(start, budget, now)` with injected monotonic values; reject nonfinite/negative budget and backward injected time. Write a polling driver with a finite maximum attempt count and policy that a result is accepted only strictly before deadline. Simulate times 4.0, 4.125, 4.5 and 5.0 with budget 0.5. Test zero budget, exact deadline and late successful operation without actual sleeping.

**L03-I03. Controlled modification.** Change the driver so durations are integer nanoseconds and all input units are explicit. Verify equivalence for exact binary-friendly fractions of a second. Separately simulate wall time jumping backwards while the monotonic sequence advances; do not alter the system clock.

**Advanced — debug and defend**

**L03-A01. Debug and review.** A benchmark reports a single call took 0.00 ms, then claims another implementation is infinitely faster. Design a controlled repeatable comparison of two equivalent short functions, include a warm-up policy, workload, repetitions, units and variability. Observe actual measurements and explain what the clock can and cannot prove.

**L03-A02. Engineering application and trade-offs.** For a local data collector, propose how to share one elapsed budget across preparation, requests and retry delays. Trace a case where a blocking call finishes after the deadline and explain why rejecting the late result does not interrupt the call. Identify where hard cancellation belongs downstream.

*Evidence checkpoint:* Record `L03` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L04 — Reproducible randomness and statistics

Lesson: [13-random-and-statistics.md](SC01-Time-Numeric-and-Statistical-Utilities/13-random-and-statistics.md) · Completion gate §4, `L04`.

**Beginner — recall and explain**

**L04-B01.** Distinguish a seed, generator state, deterministic pseudorandom sequence and cryptographically secure random source. When should you create a local `Random` instance instead of changing global state?

**L04-B02.** Compare `sample`, `choices`, `choice` and `shuffle` with respect to replacement, mutation, return values and cardinality. Does a fixed seed promise identical output for all algorithms across versions?

**L04-B03.** Define mean, median, sample variance/standard deviation and population variance/standard deviation. Which denominator applies, and what minimum sample sizes are required?

**Intermediate — trace and implement**

**L04-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import random
from statistics import mean, median, variance, pvariance
x = [2, 4, 6]
a = random.Random(17).sample(range(8), 4)
b = random.Random(17).sample(range(8), 4)
print(a == b, len(set(a)))
print(mean(x), median(x), variance(x), pvariance(x))
print(mean(x + [28]), median(x + [28]))
```

**L04-I02. Independent implementation.** Build `sample_report(seed, population, k)` for a list of at most 50 distinct exact integers between -1000 and 1000 (not bool), exact integer seed in 0–10000 and exact integer `0 <= k <= len(population)`, with sampling without replacement. Return sampled sequence plus count, mean and median (explicit `None` when empty). Include a deterministic same-seed test, membership, unique sample, source preservation and invalid-k/type cases. Do not assert a particular unverified cross-version random sequence.

**L04-I03. Controlled modification.** Add a separate dispersion function for full population vs sample interpretation. Calculate independent expected variance for `[1,3,8]` using rational arithmetic, test singleton and empty cases, and add a large outlier. Compare mean and median without claiming that either is universally superior.

**Advanced — debug and defend**

**L04-A01. Debug and review.** A test requires two calls to an unseeded generator to give different results. Explain why it is flaky, design deterministic invariant tests instead, and reject a NaN input before computing statistics. Explain why dropping missing/nonfinite values silently changes the analysis population.

**L04-A02. Engineering application and trade-offs.** You are generating synthetic evaluation examples for an ML pipeline. Record seed, Python version, algorithm, population and sampling policy; distinguish reproducibility from statistical representativeness. Explain why none of this validates a model or makes security tokens safe.

*Evidence checkpoint:* Record `L04` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 4. SC02 — Collections, iteration and functional utilities

### L05 — Specialized collections

Lesson: [02-counter-defaultdict-and-deque.md](SC02-Collections-Iteration-and-Functional-Utilities/02-counter-defaultdict-and-deque.md) · Completion gate §4, `L05`.

**Beginner — recall and explain**

**L05-B01.** Compare `Counter`, `defaultdict(list)` and `deque` with ordinary dict/list implementations. Which access patterns and constraints justify each specialized structure?

**L05-B02.** What do missing-key indexing and `.get()` do on a `defaultdict`? Explain the factory invocation and why using one shared list for all keys is a defect.

**L05-B03.** Explain signed Counter values, `most_common`, tie ordering, bounded deque eviction and empty-pop behavior. Distinguish recent history from lifetime totals.

**Intermediate — trace and implement**

**L05-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from collections import Counter, defaultdict, deque
c = Counter(["ok", "bad", "ok"])
c.subtract(["bad", "bad"])
g = defaultdict(list)
print(c["bad"], c["new"], "new" in c)
print(g.get("x"), "x" in g)
g["x"].append(4)
q = deque([1, 2], maxlen=2)
q.append(3)
q.appendleft(0)
print(list(q), dict(g))
```

**L05-I02. Independent implementation.** Implement an event summarizer accepting at most 30 pairs `(category, event_id)` with nonempty ASCII strings of at most 24 characters. Return lifetime frequency, distinct independent ID buckets and the last three valid events. Fixture: `[("a","r1"),("b","r2"),("a","r3"),("b","r4")]`. Use a plain loop as oracle; reject malformed input before updating state and test empty input and eviction.

**L05-I03. Controlled modification.** Add a recent-window frequency report without corrupting lifetime counts. Try capacities 0, 1, 3 and a full window receiving an invalid event. State whether zero capacity is supported and why. Compare with a reference using list slicing (handle zero explicitly).

**Advanced — debug and defend**

**L05-A01. Debug and review.** A developer uses `buckets = dict.fromkeys(["a", "b"], [])` and appends an ID to bucket `a`. Draw the aliases, reproduce the unexpected result and repair it. Test that modifying one bucket does not alter another.

**L05-A02. Engineering application and trade-offs.** For inference monitoring, design bounded history and frequency aggregation for unknown categories. Explain cardinality growth even with a bounded deque, memory implications of storing IDs, and why a deque is not a durable message queue. Specify what should be measured.

*Evidence checkpoint:* Record `L05` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L06 — Caching and partial application

Lesson: [03-functools-cache-and-partial.md](SC02-Collections-Iteration-and-Functional-Utilities/03-functools-cache-and-partial.md) · Completion gate §4, `L06`.

**Beginner — recall and explain**

**L06-B01.** Define pure function, cache key, hit, miss, eviction and invalidation. Compare `cache` and bounded `lru_cache`; why is maximum entry count not a byte or time-to-live guarantee?

**L06-B02.** Explain hashability requirements and what happens if a cached function returns a mutable object. How can configuration changes make previously valid cache entries stale?

**L06-B03.** What does `partial` bind? Distinguish a returned callable from an already-computed result and explain keyword overriding.

**Intermediate — trace and implement**

**L06-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from functools import lru_cache, partial
@lru_cache(maxsize=2)
def square(n):
    return n*n
for n in [2, 3, 2, 4, 3]:
    square(n)
i = square.cache_info()
print(i.hits, i.misses, i.currsize)
print(partial(int, base=16)("2a"))
square.cache_clear()
print(square.cache_info().currsize)
```

**L06-I02. Independent implementation.** Build a validated pure integer transform `scaled(n, factor)` with bounded cache size 3. Exact integers only (not bool), `0 <= n <= 100`, `1 <= factor <= 10`; return `n*factor`. Ensure invalid calls do not change cache state. Trace keys and hit/miss/eviction for `(2,3),(2,3),(3,3),(4,3),(5,3),(2,3)` and compare to a simple reference LRU list.

**L06-I03. Controlled modification.** Bind factor 4 through `partial`; add a new default factor 5 for a new caller without altering existing semantics. Show explicit invalidation or factor-in-key strategy. Test both bound calls and direct calls and explain how wrappers expose cache statistics.

**Advanced — debug and defend**

**L06-A01. Debug and review.** A cached function reads a mutable global threshold and returns a list. Reproduce both stale-result and caller-mutation defects using harmless data. Repair by making the policy part of the key and returning a suitable immutable result or defensive copy. Verify misses and subsequent hits.

**L06-A02. Engineering application and trade-offs.** Design a bounded cache for a deterministic feature calculation. Explain cache scope, privacy, configuration/model revision, size measurement and concurrent-miss limitations. Compare cache vs no cache with repeated equal workloads; do not claim performance from hit count alone.

*Evidence checkpoint:* Record `L06` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L07 — Sorted collections and priority utilities

Lesson: [06-bisect-heapq-and-sorted-collection-utilities.md](SC02-Collections-Iteration-and-Functional-Utilities/06-bisect-heapq-and-sorted-collection-utilities.md) · Completion gate §4, `L07`.

**Beginner — recall and explain**

**L07-B01.** What invariant does `bisect` assume? Explain left/right insertion positions, and why binary search does not make list insertion logarithmic.

**L07-B02.** Explain a min-heap invariant, root, `heapify`, `heappush` and `heappop`. Is iteration over the backing list guaranteed to be sorted?

**L07-B03.** Explain stable tie-breaking with `(priority, arrival_index, payload)`. Compare maintaining a sorted list, a heap and a full sort for a small workload. Note the Python 3.13 baseline for max-heap API availability.

**Intermediate — trace and implement**

**L07-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from bisect import bisect_left, bisect_right, insort
from heapq import heapify, heappop
xs = [1, 4, 4, 7]
print(bisect_left(xs, 4), bisect_right(xs, 4))
insort(xs, 3)
print(xs)
q = [(2, 0, "a"), (1, 1, "b"), (1, 2, "c")]
heapify(q)
print([heappop(q)[2] for _ in range(3)])
```

**L07-I02. Independent implementation.** Implement `range_count(sorted_values, low, high)` for at most 100 sorted integers, inclusive endpoints, exact integer arguments. Validate sorted order and `low <= high`. Compare a linear count against results for `[0,2,2,4,8]`, intervals `[2,2]`, `[1,7]`, `[9,10]`, and empty input. Separate validation cost from query cost.

**L07-I03. Controlled modification.** Implement bounded selection of the k highest scores from at most 100 `(score, arrival_id)` records; exact integer scores, distinct arrival IDs, ties resolved by lower arrival ID. Return descending score and ascending ID. Test k=0, k=n, invalid k and duplicate scores using an independent full sort. Compare heap-based and sorting approaches without advanced DSA proofs.

**Advanced — debug and defend**

**L07-A01. Debug and review.** A priority queue stores `(priority, dict_payload)`; two equal-priority dicts cause a comparison failure. Reproduce with tiny disposable inputs, repair by adding a monotonically increasing tie-breaker, and test arrival order plus empty-pop behavior. Rebuild corrupted test heaps rather than reuse after failed insertion.

**L07-A02. Engineering application and trade-offs.** Explain which utility would suit a repeatedly queried sorted timestamp index versus streaming top-k model scores. Include worst-case insertion work, retained elements, duplicate semantics and assumptions about mutation/concurrency. Reserve formal proofs and concurrent queues for later modules.

*Evidence checkpoint:* Record `L07` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L08 — Iterator recipes and bounded consumption

Lesson: [07-itertools-and-iteration-recipes.md](SC02-Collections-Iteration-and-Functional-Utilities/07-itertools-and-iteration-recipes.md) · Completion gate §4, `L08`.

**Beginner — recall and explain**

**L08-B01.** Distinguish iterable, iterator and generator; what does single-use mean? Explain lazy `chain`, `islice`, `count`, `repeat`, `cycle`, and the difference between a finite consumer and an infinite source.

**L08-B02.** Explain `groupby` adjacent groups and why the grouped iterators share the underlying source. Contrast with global counts. Describe `batched` strict behavior and supported Python version.

**L08-B03.** Compare `accumulate`, `zip_longest`, `combinations`, `product`, and `tee`. Explain why laziness does not guarantee constant memory or bounded output.

**Intermediate — trace and implement**

**L08-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from itertools import groupby, islice, count, batched, accumulate
print(list(islice(count(5, 2), 4)))
print([(k, len(list(g))) for k,g in groupby("aabba")])
print(list(batched(range(5), 2)))
print(list(accumulate([3, -1, 2])))
```

**L08-I02. Independent implementation.** Implement a pipeline over a finite or infinite source of exact integers: inspect no more than 12 raw items (stop after 12, no extra probe), retain nonnegative values, return groups of at most 3 and their running totals. Use an instrumented iterator to count pulls. Compare to a manual loop using `[4,-1,3,0,-2,5,6]`, empty input, and an infinite source; reject malformed items before returning success.

**L08-I03. Controlled modification.** Add a strict mode requiring the final retained batch to be full. Test a partial batch and a source raising an exception on the fourth pull; no successful result on failure. Separately compute the maximum output cardinality for Cartesian product of pools of sizes 4, 3 and 2, and design a predeclared output budget before materializing.

**Advanced — debug and defend**

**L08-A01. Debug and review.** A pipeline filters negative values before applying an output cap to a potentially infinite source of negative integers. Explain why it can fail to terminate. Test only a finite counting source or a source that raises after 20 pulls; never execute the unbounded variant. Repair by bounding raw consumption before filtering.

**L08-A02. Engineering application and trade-offs.** For a streaming preprocessing job, choose when to materialize data and when to retain an iterator. Discuss adjacent grouping, buffering by tee, memory for retained batches, exception policy and why a pull cap cannot interrupt a blocking next operation.

*Evidence checkpoint:* Record `L08` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L09 — Functional transformations and key functions

Lesson: [08-operator-and-functional-composition.md](SC02-Collections-Iteration-and-Functional-Utilities/08-operator-and-functional-composition.md) · Completion gate §4, `L09`.

**Beginner — recall and explain**

**L09-B01.** Explain `operator.add`, `itemgetter`, `attrgetter`, `methodcaller` and equivalent simple lambda or named functions. What is a higher-order function?

**L09-B02.** What is a sorting key? Explain stable sorting, multi-field keys and why key functions should not mutate records.

**L09-B03.** Explain `reduce` with and without an initializer and empty input. When are sum or explicit loops clearer than a functional chain?

**Intermediate — trace and implement**

**L09-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from operator import itemgetter, methodcaller, add
from functools import reduce
rows = [{"id":"a", "n":2}, {"id":"b", "n":1}, {"id":"c", "n":2}]
print([r["id"] for r in sorted(rows, key=itemgetter("n"))])
print(methodcaller("strip")("  x  "))
print(reduce(add, [], 0))
print([r["id"] for r in rows])
```

**L09-I02. Independent implementation.** Implement a normalization/ranking function for at most 25 dictionaries with exact keys `id` (string with nonempty stripped value of length <=20), `score` (exact integer 0–100) and `group` (string with nonempty stripped value of length <=10). Return new records with stripped text, ranked descending score with stable arrival order on ties, then total score. Allow raw strings of at most 40 characters, including surrounding whitespace; use fixture `[{"id":" r2 ","score":9,"group":"x"},{"id":"r1","score":9,"group":"y"},{"id":"r3","score":2,"group":"x"}]` and permit whitespace before normalization. Reject invalid shape, bool and blank-after-strip.

**L09-I03. Controlled modification.** Change ranking to ascending group then descending score then arrival order; use a separate oracle and prove original records remain unchanged even after mutating a returned dictionary. Compare a named key and equivalent operator-based approach where appropriate.

**Advanced — debug and defend**

**L09-A01. Debug and review.** A developer writes a key that pops the score from each record, then uses `reduce(add, values)` with no initializer. Reproduce loss of source fields and empty reduction failure using fresh data. Repair both; verify source preservation, empty total and tied-key order.

**L09-A02. Engineering application and trade-offs.** Design a readable validation → normalization → ranking → aggregation chain for feature records. Explain which functions own validation and which assume normalized inputs, what exceptions cross the boundary and why clever nested expressions can complicate diagnosis.

*Evidence checkpoint:* Record `L09` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 5. SC03 — Filesystem, archives, processes and portability

### L10 — Copying, temporary files and trusted archives

Lesson: [09-shutil-tempfile-zipfile-and-tarfile.md](SC03-Filesystem-Archives-Processes-and-Portability/09-shutil-tempfile-zipfile-and-tarfile.md) · Completion gate §4, `L10`.

**Beginner — recall and explain**

**L10-B01.** Contrast copy, copy2, move, archive and compression. Which metadata may be lost, and why is cross-filesystem move not necessarily an atomic rename?

**L10-B02.** Explain temporary file and directory lifetime, private workspace ownership, and when cleanup failures must be reported instead of ignored.

**L10-B03.** Explain ZIP/TAR member metadata, declared versus observed bytes, duplicate names, path/type checks and the limits of explicit TAR `filter="data"` in Python 3.13. Why must unknown archives not be extracted in this assessment?

**Intermediate — trace and implement**

**L10-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from shutil import copy2
from zipfile import ZipFile
with TemporaryDirectory() as tmp:
    root = Path(tmp)
    a = root / "a.txt"
    a.write_bytes(b"sun")
    b = root / "b.txt"
    copy2(a,b)
    b.write_bytes(b"sky")
    with ZipFile(root/"demo.zip", "w") as z:
        z.write(a, "a.txt")
        z.write(b, "b.txt")
    with ZipFile(root/"demo.zip") as z:
        print([(i.filename,i.file_size) for i in z.infolist()])
    print(a.read_bytes() == b.read_bytes())
print(root.exists())
```

**L10-I02. Independent implementation.** Within a new TemporaryDirectory, create `a.dat` with b"ab" and `b.dat` with b"". Copy them into a new private subdirectory using `copy2`, verify bytes and hashes independently, modify only the copy and prove source preservation. Create tiny trusted ZIP and TAR archives with these fixed members and list metadata; use a cap of 4 members and 16 declared bytes, 4096 archive bytes for ZIP and 20480 for TAR (tar headers/padding differ). No unknown input, extraction or links.

**L10-I03. Controlled modification.** Extend the metadata checker to reject duplicate names, directories, unexpected names, negative sizes and declared total >16, using plain synthetic metadata records for invalid cases. Test exactly 16 versus 17, and separately demonstrate controlled read of the allowed members in the self-created archives (actual bytes <=16). If restoring contents, write only checked bytes to newly created fixed names; no generic extractall.

**Advanced — debug and defend**

**L10-A01. Debug and review.** A proposed implementation moves the only source into a temporary directory, checks a checksum, then suppresses all errors during deletion. Explain how failure could lose the source. Demonstrate safe preservation with a simulated copy/cleanup failure in a disposable directory; document remaining residue without deleting anything outside it.

**L10-A02. Engineering application and trade-offs.** Design a local artifact-bundle inspection workflow. Specify trusted fixture constraints, byte/membership limits, metadata vs content verification, output-collision policy and resource closure. Explain why a cap checked after `infolist()` does not establish parser memory safety.

*Evidence checkpoint:* Record `L10` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L11 — Safe child process execution

Lesson: [10-subprocess-and-running-external-commands-safely.md](SC03-Filesystem-Archives-Processes-and-Portability/10-subprocess-and-running-external-commands-safely.md) · Completion gate §4, `L11`.

**Beginner — recall and explain**

**L11-B01.** Define process, argument vector, exit status, stdin/stdout/stderr and `CompletedProcess`. Compare `run`, `check=True`, `capture_output` and text mode.

**L11-B02.** Why is an argument list with `shell=False` safer than shell interpolation but not equivalent to authorization? Explain fixed executable and argument allowlist, cwd/environment and Windows batch-file caveats.

**L11-B03.** Explain launch failure, nonzero child status and `TimeoutExpired`. Distinguish direct-child timeout cleanup from descendant process management and unbounded output capture.

**Intermediate — trace and implement**

**L11-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import subprocess, sys
p = subprocess.run([sys.executable, "-I", "-c", "print(9)"],
                   capture_output=True, text=True, timeout=10, check=True)
q = subprocess.run([sys.executable, "-I", "-c", "import sys; sys.exit(4)"],
                   capture_output=True, text=True, timeout=10, check=False)
print(p.returncode, repr(p.stdout), repr(p.stderr))
print(q.returncode)
```

**L11-I02. Independent implementation.** Implement an allowlisted runner for operations `show` (fixed `print(6*8)`), `fail` (fixed `sys.exit(5)`) and `slow` (fixed `time.sleep(5)`). Use only sys.executable, fixed -I/-c programs, shell=False, private cwd, finite quick timeout and 0.5-second slow timeout. Return classified outcomes and sanitized diagnostics. Verify actual status/output/timeout, no created files and unknown operation rejected before launch. Never accept program text or executable from input.

**L11-I03. Controlled modification.** Add a trusted operation emitting one known line to stdout and one to stderr; preserve output separation. Introduce an injectable launch seam for a simulated OSError, assert no success result. Record which behavior was native vs simulated; do not deliberately create huge output or child trees.

**Advanced — debug and defend**

**L11-A01. Debug and review.** Review a proposed `run(command_text, shell=True, capture_output=True)` with no timeout. Do not execute it. Identify trust, argument, output and lifetime defects; replace with your allowlisted runner and negative tests. Explain why timeout does not by itself cap startup or descendant lifetimes.

**L11-A02. Engineering application and trade-offs.** For a data-pipeline helper, compare calling a Python library directly and spawning a fixed local command. Explain overhead, error contracts, portable interpreter discovery, sanitized environment, resource limits, and why an isolated Python flag is not a security sandbox.

*Evidence checkpoint:* Record `L11` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L12 — Portable filesystem interfaces

Lesson: [17-pathlib-os-and-platform-portability-review.md](SC03-Filesystem-Archives-Processes-and-Portability/17-pathlib-os-and-platform-portability-review.md) · Completion gate §4, `L12`.

**Beginner — recall and explain**

**L12-B01.** Compare `Path`, `PurePosixPath` and `PureWindowsPath`; distinguish lexical parsing from native filesystem access and path existence.

**L12-B02.** Explain CWD, relative/absolute paths, `resolve`, `stat`, `lstat`, regular files, symbolic links, hard links and platform-specific junctions. Why is a check followed by open not race-proof?

**L12-B03.** Explain same-directory staging, replacement, output collision policy, atomic visibility versus crash durability, and case sensitivity/metadata differences across filesystems.

**Intermediate — trace and implement**

**L12-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from pathlib import PurePosixPath, PureWindowsPath
p = PurePosixPath("runs/2025/report.json")
w = PureWindowsPath(r"C:\runs\2025\report.json")
print(p.name, p.suffix, str(p.parent))
print(w.drive, w.is_absolute(), w.name)
print(PurePosixPath("a/../b").parts)
```

**L12-I02. Independent implementation.** Implement `inspect_names(root, names)` inside a trusted scratch directory, accepting at most 8 distinct names matching ASCII `[a-z][a-z0-9_]{0,15}\.txt`. Reject other names before touching them, reject links/nonregular files under the exercise policy, and return sorted `(name, byte_size)` tuples. Create `a.txt` with two bytes and `b.txt` empty. Test unknown/missing name, directory, duplicate and invalid lexical input. Test native links only when permitted; otherwise disclose capability blocker.

**L12-I03. Controlled modification.** Add private same-directory staging of a small JSON summary into a newly created owned output directory; do not overwrite earlier output. Run from two CWDs using explicit absolute scratch paths (fixed subprocess or controlled restored CWD in a single-threaded script). Inject replacement failure; prove old bytes and source remain unchanged, and record residue if cleanup fails.

**Advanced — debug and defend**

**L12-A01. Debug and review.** A function validates `str(candidate).startswith(str(root))` then opens the path. Use only pure path examples to explain sibling-prefix and traversal flaws; do not open an unauthorized file. Repair the narrow filename policy and discuss remaining time-of-check/time-of-use risk under concurrent hostile modifications.

**L12-A02. Engineering application and trade-offs.** Explain why Linux execution and PureWindowsPath calculations are different evidence. Design a portability record for CWD, separators, links, case, permissions, timestamp metadata and staging; define what must be re-tested on another OS.

*Evidence checkpoint:* Record `L12` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 6. SC04 — Database access and transaction lifecycle

### L13 — SQLite embedded storage and bound parameters

Lesson: [11-sqlite3-embedded-database.md](SC04-Database-Access-and-Transaction-Lifecycle/11-sqlite3-embedded-database.md) · Completion gate §4, `L13`.

**Beginner — recall and explain**

**L13-B01.** What is an embedded database? Define table, row, schema, primary key, constraint, connection and cursor. Compare in-memory and file-backed databases.

**L13-B02.** Explain parameter binding for values, `execute` vs `executemany`, fetch methods and explicit `ORDER BY`. Why do placeholders not bind SQL table names?

**L13-B03.** Explain insert/select/update/delete, row-count interpretation and persistence after commit. Why must a logical input contract be checked even when SQLite has column affinities and constraints?

**Intermediate — trace and implement**

**L13-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import sqlite3
from contextlib import closing
with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    with con:
        con.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY, name TEXT NOT NULL)")
        con.executemany("INSERT INTO jobs VALUES (?,?)", [(2,"O'Brien"),(1,"a")])
    with closing(con.execute("SELECT name FROM jobs WHERE id >= ? ORDER BY id", (1,))) as cur:
        print(cur.fetchall())
    with con:
        cur = con.execute("UPDATE jobs SET name=? WHERE id=?", ("x",9))
        print(cur.rowcount)
        cur.close()
```

**L13-I02. Independent implementation.** Build a small repository for `jobs(id INTEGER PRIMARY KEY, label TEXT NOT NULL, count INTEGER NOT NULL CHECK(count>=0))`. At the application boundary require exact positive integer id, nonempty <=20-character label and exact integer count 0–100. Use bound parameters for all values, fixed statements and sorted output. Insert `(2,"O'Brien",3),(1,"a",4)`, update id 2, delete id 1, compare with an independent dict, and reopen a file DB to verify committed state.

**L13-I03. Controlled modification.** Add a bounded read for inclusive id range, maximum 10 rows and explicit order, with a documented rule for more than 10 matching rows (e.g. reject, not silent truncation). Test absent id, duplicate id, quoted text and invalid Boolean count. Repeat the same CRUD test in memory and file-backed fixture.

**Advanced — debug and defend**

**L13-A01. Debug and review.** A helper interpolates a label directly into a SQL string and returns a cursor after the owner closed the connection. Use only harmless quoted text to demonstrate the broken contract; repair parameterization and ownership. Show actual closure and explain why SQL injection prevention is separate from authorization.

**L13-A02. Engineering application and trade-offs.** Explain when SQLite is a good fit for local experiment metadata and when a service database may be needed. Include transaction ownership, constraints, query bounds, persistence and what database scaling/deeper SQL topics remain downstream.

*Evidence checkpoint:* Record `L13` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L14 — Transaction boundaries and connection lifetime

Lesson: [20-database-connections-transactions-commit-rollback-and-resource-cleanup.md](SC04-Database-Access-and-Transaction-Lifecycle/20-database-connections-transactions-commit-rollback-and-resource-cleanup.md) · Completion gate §4, `L14`.

**Beginner — recall and explain**

**L14-B01.** Define transaction, commit, rollback, autocommit and `in_transaction` using Python 3.13 `autocommit=False`. Distinguish a failed statement from a failed logical unit of work.

**L14-B02.** Does a `sqlite3.Connection` with-block close the connection? Explain normal and exceptional exit, explicit close, cursor lifetime and why a helper committing unexpectedly breaks ownership.

**L14-B03.** Explain immediate versus deferred constraints, commit failure, rollback recovery, and why a database rollback cannot reverse a file write or a remote HTTP action.

**Intermediate — trace and implement**

**L14-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import sqlite3
from contextlib import closing
with closing(sqlite3.connect(":memory:", autocommit=False)) as c:
    with c:
        c.execute("CREATE TABLE t(n INTEGER UNIQUE)")
        c.execute("INSERT INTO t VALUES (1)")
    try:
        with c:
            c.execute("INSERT INTO t VALUES (2)")
            c.execute("INSERT INTO t VALUES (1)")
    except sqlite3.IntegrityError:
        print("constraint")
    print(c.execute("SELECT n FROM t ORDER BY n").fetchall())
    print(c.in_transaction)
try:
    c.execute("SELECT 1")
except sqlite3.ProgrammingError:
    print("closed")
```

**L14-I02. Independent implementation.** Implement a file-backed transfer fixture: two accounts initially 10 and 3, an audit table, exact integer transfer amount 1–10 from the first to the second account, no negative balances. Execute both updates and audit insert in one owner-controlled transaction. Compare sum and audit rows with manual expected state for transfer 4, then inject a controlled failure after first update on a fresh baseline. Reopen each DB to verify persisted state; separately verify cursors and connection closure.

**L14-I03. Controlled modification.** Add a separate deferred foreign-key commit-failure fixture: enable and verify `PRAGMA foreign_keys=ON` before starting a transaction (choose explicit transaction mode or configure while autocommit is True); create parent and child tables with `DEFERRABLE INITIALLY DEFERRED`; insert missing-parent child, observe commit failure, rollback and check recovered persisted state, then perform valid work. Document policy and test actual failure, not an invented error.

**Advanced — debug and defend**

**L14-A01. Debug and review.** A helper catches IntegrityError inside the owning `with con:` and returns success; another helper commits halfway through. Explain what happens to prior statements, reproduce each defect using disposable balances, repair transaction ownership and preserve unchanged negative tests. Do not count a thrown exception as proof of persisted rollback.

**L14-A02. Engineering application and trade-offs.** Design atomic local experiment registration with a separate filesystem artifact. Explain which invariants a transaction protects and which external side effects need their own failure policy. Discuss lock contention and bounded retry awareness without introducing distributed transactions.

*Evidence checkpoint:* Record `L14` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 7. SC05 — Security, identifiers and configuration

### L15 — Hashes, authentication, secure randomness and IDs

Lesson: [12-hashlib-hmac-secrets-and-uuid.md](SC05-Security-Identifiers-and-Configuration/12-hashlib-hmac-secrets-and-uuid.md) · Completion gate §4, `L15`.

**Beginner — recall and explain**

**L15-B01.** What does HMAC provide that a plain hash does not? Contrast integrity relative to a trusted digest, keyed authentication, encryption, authorization and replay protection.

**L15-B02.** Explain SHA-256 digest bytes versus hexadecimal text, incremental `update`, hash collisions and why plain fast hashes are unsuitable for password storage. What does `compare_digest` help with and what is outside its guarantee?

**L15-B03.** Compare `secrets` with seeded random, token byte count versus display length, UUID versions/variants and identifier collision probability. Why is a UUID not a credential?

**Intermediate — trace and implement**

**L15-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import hashlib, hmac, uuid
h = hashlib.sha256(b"a")
h.update(b"bc")
print(h.hexdigest() == hashlib.sha256(b"abc").hexdigest())
print(len(h.digest()), len(h.hexdigest()))
a = hmac.digest(b"public-test-key", b"report", "sha256")
b = hmac.digest(b"public-test-key", b"Report", "sha256")
print(hmac.compare_digest(a,b))
u = uuid.UUID("12345678-1234-4234-8234-123456789abc")
print(u.version, len(u.bytes))
```

**L15-I02. Independent implementation.** Implement bounded incremental SHA-256 for a private file of <=128 bytes, positive read requests <=16 bytes (allow one extra byte total to detect excess). Test b"abc", empty file, same-length altered bytes and exact/plus-one size. Obtain independent digests from published known fixtures or an authorized independent utility, not the candidate. Reject oversize without returning truncated digest; inspect handle closure.

**L15-I03. Controlled modification.** Use a fixed public teaching key only in tests and an ephemeral secrets-generated key for local demonstrations. Authenticate an unambiguous frame containing 16 UUID bytes, a 2-byte big-endian payload length and at most 128 payload bytes, preceded by fixed ASCII domain label b"m14-demo-v1\x00". Verify using HMAC-SHA256 and same-type tag comparison; test wrong key, changed UUID, length and payload. Require RFC variant/version 4 and canonical UUID text for parsed input. Use the published HMAC vector in the lesson as an additional test; do not publish generated keys/tokens.

**Advanced — debug and defend**

**L15-A01. Debug and review.** A manifest verifier compares only an unkeyed checksum supplied by the same untrusted producer. Explain how both values can change together. A second version accepts UUIDs as authorization and logs the key. Do not implement those policies; design corrected boundary tests and safe diagnostic fields. Explain why even a valid authenticated frame can be replayed.

**L15-A02. Engineering application and trade-offs.** For dataset lineage, distinguish identifier, integrity evidence, authenticity and access control; calculate the number of random bits in a 16-byte secret and the hex display length. State assumptions for birthday-style UUID4 collision estimates; explain why format tests do not prove randomness quality or cryptographic certification.

*Evidence checkpoint:* Record `L15` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L16 — Typed configuration and precedence

Lesson: [14-tomllib-and-configparser.md](SC05-Security-Identifiers-and-Configuration/14-tomllib-and-configparser.md) · Completion gate §4, `L16`.

**Beginner — recall and explain**

**L16-B01.** Compare TOML native types and INI string values, `tomllib.load` vs `loads`, typed getters, defaults and read-only TOML parser behavior.

**L16-B02.** Explain BasicInterpolation, ExtendedInterpolation and disabling interpolation. Why are parsed configuration values not necessarily valid or safe?

**L16-B03.** Explain defaults → file → environment → CLI precedence, provenance, immutable settings snapshot and difference between per-layer validation and cross-field validation. Why is `bool("false")` incorrect?

**Intermediate — trace and implement**

**L16-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import tomllib, configparser
x = tomllib.loads('count=4\nactive=false\nname="demo"')
p = configparser.ConfigParser(interpolation=None)
p.read_string("[job]\ncount=4\nactive=false\nname=demo\n")
print(type(x["count"]).__name__, x["active"])
print(type(p["job"]["count"]).__name__, p.getboolean("job","active"))
print(bool(p["job"]["active"]))
```

**L16-I02. Independent implementation.** Implement a loader for `batch` (exact int 1–8), `limit` (exact int 1–32) and `active` (bool), defaults 2/8/True. Support a `[job]` section/table in a TOML or INI text document of <=512 UTF-8 bytes; disable INI interpolation, reject defaults/extra sections and unknown/duplicate keys. Env and CLI are injected mappings of the same field names to strings; allow case-insensitive true/false only and ASCII unsigned integers. Validate every provided layer even if overridden; final batch <= limit. Return frozen scalar snapshot and source labels. Test file batch=4, env limit=6, CLI batch=6.

**L16-I03. Controlled modification.** Change the default active flag without modifying input mappings and compare two independent snapshots. Add an explicit provenance check when a lower-priority setting is malformed but shadowed. Test exact and plus-one file byte limits (padding with valid comments), Unicode byte-vs-character size and duplicate fields.

**Advanced — debug and defend**

**L16-A01. Debug and review.** A loader converts `true` in TOML to an integer because `isinstance(True,int)` succeeds, uses interpolation for literal percent values, and merges all layers before validating. Build isolated regression cases for each problem. Reject using deliberate exceptions rather than assert; avoid printing raw settings or secret values.

**L16-A02. Engineering application and trade-offs.** Design a startup configuration boundary for an ML batch job. Explain safe defaults, secret references versus secret content, source-specific parsing, redacted diagnostics and reload/snapshot ownership. State why an educational loader does not replace a production secret manager.

*Evidence checkpoint:* Record `L16` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 8. SC06 — Networking and HTTP clients

### L17 — TCP, urllib and local HTTP

Lesson: [15-urllib-sockets-and-http-server-basics.md](SC06-Networking-and-HTTP-Clients/15-urllib-sockets-and-http-server-basics.md) · Completion gate §4, `L17`.

**Beginner — recall and explain**

**L17-B01.** Define client/server, IP, port, socket, TCP byte stream, UDP and message framing. Why may `recv(n)` return fewer than n bytes, and what does an empty result mean on a connected TCP stream?

**L17-B02.** Explain URL scheme, authority, host, port, path, query and fragment; compare parsing, encoding and authorization. Why must redirects and proxies be considered separately?

**L17-B03.** Describe HTTP request/response fields, status classes, media type, content length, transport error vs HTTP error vs schema error. Why configure both timeouts and body limits?

**Intermediate — trace and implement**

**L17-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from urllib.parse import urlencode, urlsplit
from urllib.error import HTTPError, URLError
q = urlencode({"label":"a b", "k":2})
u = urlsplit("http://127.0.0.1:8000/report?" + q + "#local")
print(u.scheme, u.hostname, u.port, u.path)
print(u.query, u.fragment)
print(issubclass(HTTPError, URLError))
```

**L17-I02. Independent implementation.** Implement a bounded TCP receiver for a 2-byte big-endian payload length (0–32) followed by exact bytes. Use a private local loopback fixture bound to 127.0.0.1 with OS-assigned port, trusted sender using sendall, finite socket timeouts, managed thread, bounded join and cleanup. Test zero, 32, length 33 and truncated body. Use a recording fake recv for guaranteed fragmented reads because TCP segmentation is not deterministic. Actual fixture exchange and idle timeout must be recorded separately from fake behavior.

**L17-I03. Controlled modification.** Build a tiny HTTP fixture on the same loopback policy (new assigned port), fixed `/report` route, returning status 200, `application/json` and body `{"total":3}`. Use urllib with explicit proxy/redirect refusal, finite timeout, <=64 raw body bytes, exact declared length policy and strict UTF-8 JSON containing only exact integer total 0–32 (reject duplicates/constants). Test status 404, wrong type/length, oversize, late result, actual timeout and redirect denial using only fixture endpoints; close error response and server on all paths.

**Advanced — debug and defend**

**L17-A01. Debug and review.** A client uses one recv call for a whole message, catches URLError before HTTPError and accepts any body returned by a valid URL. Explain each flaw, reproduce with a recording stream and controlled loopback/mock responses, repair and retain tests. Do not send user-supplied URLs or disable TLS verification.

**L17-A02. Engineering application and trade-offs.** Design a local status-check boundary for a dataset producer. Explain trusted destination, fixed routes, bounded body and header policies, timeout vs cooperative budget, transport/HTTP/schema classifications, resource release and why http.server is a test fixture rather than a production service.

*Evidence checkpoint:* Record `L17` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L18 — Practical HTTP clients and retry policy

Lesson: [19-practical-http-clients-with-requests-or-httpx.md](SC06-Networking-and-HTTP-Clients/19-practical-http-clients-with-requests-or-httpx.md) · Completion gate §4, `L18`.

**Beginner — recall and explain**

**L18-B01.** Compare Requests Session, HTTPX Client and urllib at a conceptual level; distinguish third-party dependencies and standard library, connection pooling and connection reuse.

**L18-B02.** Define connect, read, write and pool timeouts in HTTPX; contrast Requests timeout behavior. Why is neither per-operation setting a hard overall job deadline?

**L18-B03.** Explain safe/idempotent methods, retry eligibility, attempt cap, backoff, Retry-After, response streaming and connection limits. Why are invalid data, arbitrary writes and authentication failures not blindly retried?

**Intermediate — trace and implement**

**L18-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
import httpx
def handler(request):
    print(request.method, request.url.path)
    return httpx.Response(503, json={"error":"busy"})
with httpx.Client(transport=httpx.MockTransport(handler), trust_env=False,
                  follow_redirects=False, timeout=1.0) as c:
    r = c.get("http://127.0.0.1:8000/report")
    try:
        r.raise_for_status()
    except httpx.HTTPStatusError as e:
        print(e.response.status_code)
print(c.is_closed)
```

**L18-I02. Independent implementation.** Implement a synchronous HTTPX client for a fixed local `/report` GET. Use HTTPX 0.28.1 reference version, explicit finite timeout categories, no proxies/redirects, bounded connection pool, streamed identity-encoded JSON body <=64 bytes, exact object `{"count": integer 0–32}` with no duplicate keys/constants. Mock transport for policy tests, actual loopback HTTP/1.1 fixture with Content-Length for connection reuse and actual read timeout. Record actual connection count, status and closure; do not guarantee speedup.

**L18-I03. Controlled modification.** Add a deterministic retry controller with injected clock/sleep: max 3 attempts, total budget 0.5 s, retry only GET status 503 without Retry-After and injected ReadTimeout; delays 0.125 then 0.25 s, no attempt or success at/after deadline, no sleep if it consumes remaining budget. Define failure precedence. Trace outcome sequences `[503,200]`, `[503,503,200]`, `[404,200]`, `[503 with Retry-After,200]`, and late 200 using mocked time. Keep transport timeout and simulated decisions distinct.

**Advanced — debug and defend**

**L18-A01. Debug and review.** A retry wrapper catches every Exception and repeats POST after malformed JSON, keeps response objects open, and calculates remaining budget from a fresh start on each attempt. Critique without issuing any external request. Demonstrate one regression per defect with MockTransport and a recording stream; ensure final restored suite observes real closure where applicable.

**L18-A02. Engineering application and trade-offs.** Design a reusable client policy for a local AI-service report collector. Compare Requests and HTTPX documentation and executable HTTPX behavior, dependency records, pooling limits, sanitized diagnostics, TLS verification defaults and destination authorization. Explain why native write/pool timeouts, TLS handshakes and distributed retries are outside this demonstration.

*Evidence checkpoint:* Record `L18` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 9. SC07 — Object copying, context and resource composition

### L19 — Object copying, weak ownership and context variables

Lesson: [16-weakref-contextvars-and-copy.md](SC07-Object-Copying-Context-and-Resource-Composition/16-weakref-contextvars-and-copy.md) · Completion gate §4, `L19`.

**Beginner — recall and explain**

**L19-B01.** Explain identity, equality, aliasing, strong and weak references. What is weakref not suitable for? Distinguish non-owning registry from deterministic resource ownership.

**L19-B02.** Explain shallow copy, deep copy, memoization for shared/cyclic object graphs, custom copying behavior and why copying a socket or connection is not an independent resource acquisition.

**L19-B03.** Explain ContextVar defaults and bindings, token restoration, `copy_context`, and how copied contexts can still share mutable values. Compare immutable labels with mutable defaults; note Python 3.13 token usage.

**Intermediate — trace and implement**

**L19-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from copy import copy, deepcopy
from contextvars import ContextVar, copy_context
x = [1]
a = [x,x]
b = copy(a)
c = deepcopy(a)
print(b[0] is x, c[0] is x, c[0] is c[1])
label = ContextVar("label", default="outer")
t = label.set("job")
ctx = copy_context()
label.reset(t)
print(label.get(), ctx.run(label.get))
```

**L19-I02. Independent implementation.** Implement a non-owning weak-value registry for up to 4 named template instances with explicit strong owners held by a separate list. A template contains two nested integer lists of <=8 values each; create independent job snapshots, preserve shared-child relationships within a deliberately shared graph, and reject malformed data. Test capacity, missing ID, caller mutation and reclamation after releasing all strong owners; if reclamation is delayed record it without assuming exact timing.

**L19-I03. Controlled modification.** Add a request label ContextVar with immutable default and nested scopes using set/reset in finally. Verify restoration after body failure, independent binding in a copied context, and demonstrate shared mutable value pitfall in a separate controlled example. Complete a small asyncio task-isolation preview with two fixed labels, no network or advanced cancellation requirement.

**Advanced — debug and defend**

**L19-A01. Debug and review.** A developer shallow-copies nested lists, stores the registry in a normal owning dict, and forgets to reset the token on exception. Draw the graph and context states; create separate regression tests for each defect, repair, and test a cycle in an independent deepcopy example. Avoid relying on object memory addresses or exact finalizer timing.

**L19-A02. Engineering application and trade-offs.** For feature-template reuse in a long-lived process, define owner, borrower and cache lifetime. Compare copying only mutable fields, full deepcopy and immutable data, including measured allocation limitations. Explain why context-local state is useful for diagnostics but not a complete security boundary.

*Evidence checkpoint:* Record `L19` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

### L20 — Dynamic resource composition and cleanup

Lesson: [18-contextlib-resource-composition-and-cleanup-recipes.md](SC07-Object-Copying-Context-and-Resource-Composition/18-contextlib-resource-composition-and-cleanup-recipes.md) · Completion gate §4, `L20`.

**Beginner — recall and explain**

**L20-B01.** Explain context manager enter/exit protocol, normal return versus body exception, `@contextmanager` single-yield contract and exception propagation.

**L20-B02.** Compare `closing`, `nullcontext`, narrow `suppress`, ExitStack enter_context, callback and push. Which operations can suppress exceptions and which merely register cleanup?

**L20-B03.** Explain LIFO cleanup, partial acquisition failure, `pop_all()` ownership transfer, cleanup failures and exception chaining. Why is garbage collection not a deterministic substitute?

**Intermediate — trace and implement**

**L20-I01. Predict the output and trace execution.** Record the exact printed output, explain the intermediate state and why each output is obtained. Then verify with Python 3.13 and create one fresh variation.

```python
from contextlib import ExitStack
log = []
with ExitStack() as stack:
    stack.callback(log.append, "A")
    stack.callback(log.append, "B")
    owner = stack.pop_all()
print(log)
with owner:
    owner.callback(log.append, "C")
print(log)
```

**L20-I02. Independent implementation.** Implement `read_partitions(root, names)` for 1–4 distinct fixed safe filenames (define ASCII grammar), each <=32 bytes, holding actual files open together using ExitStack. Return tuple of byte lengths after all resources close successfully. Use recording wrappers with actual `.closed` checks. Test A then B success, missing B after A opens, body exception after both open, invalid input and exact/plus-one bytes. No partial success and no suppression.

**L20-I03. Controlled modification.** Extend a separate helper to transfer ownership via `pop_all` only after complete acquisition. Demonstrate caller can use still-open files and closes transferred stack even on exception. Add safe simulated cleanup failure using a callback that raises after real closure; verify other registered cleanups run, inspect exception chain and record residual state.

**Advanced — debug and defend**

**L20-A01. Debug and review.** A helper enters file A before creating the owning stack, registers the wrong handle for file B, suppresses all exceptions and closes the transferred stack before returning. Use tiny private fixtures to isolate each failure. Repair, keep real handle-closure regressions and explain why a normal-exit test cleanup helper is not a transaction rollback test.

**L20-A02. Engineering application and trade-offs.** Compose a private temporary workspace, database connection and transaction scope, and file stream. Draw acquisition/release order, identify which exits need the body exception, and show that successful report return follows successful required cleanup. Compare simultaneous resources with sequential processing and state limits and failure policy.

*Evidence checkpoint:* Record `L20` retrieval, prediction, implementation, modification, failure/regression, defense and delayed revisit results. Compare to the full original lesson gate; this set alone does not establish mastery.

## 10. Integrated practical problems and independent transfer

These question groups are deliberately scoped to small, private fixtures. C01–C07 combine lesson capabilities; C08–C12 use the existing project contract or module defense. These are local practice IDs, not project test IDs. Do not change the original project's required fixture, tests or acceptance thresholds. Derive expected values before implementation. Where native verification is required, observe it on a permitted host or record a blocker. Where a simulated seam is requested, record its evidence class. Each question requires a written reasoning record; those asking for implementation additionally require test source and observed outputs.

### C01 — SC01 numerical and temporal decisions

**Traceability:** L01–L04 · O01 · V01/V02.

A synthetic monitoring batch contains events `(timestamp, latency_ms, charge)` with rows `("2025-01-01T00:10:00+05:30", 8, "0.125")`, `("2024-12-31T19:00:00+00:00", 4, "0.125")`, `("2025-01-01T00:00:00+00:00", 12, "0.250")`. Calculate UTC-day counts, mean and median latency, population variance, total decimal charge rounded once to cents using HALF_EVEN. Then implement a function for at most 16 rows; reject invalid timestamps, Boolean or nonfinite latency and negative/malformed charge. Bound text to 40 characters, charge to 3 decimal places and 1000 units, and latency to 0–1000. Show manually derived results, a negative case and a separate elapsed measurement. Explain why job duration is not event time.

### C02 — SC02 bounded event processing

**Traceability:** L05–L09 · O02 · V03.

An ordered source yields `(id, group, score)` rows `("a","x",4)`, `("b","y",9)`, `("c","x",9)`, `("d","x",-1)`, `("e","z",2)`. For this standalone exercise inspect at most 20 raw rows, reject malformed types or duplicate IDs in the inspected prefix, filter negative scores, count accepted groups, return the last two accepted IDs, top two scores with arrival order for ties and running total. IDs/group strings are nonempty ASCII up to 12 characters; scores are exact integers between -100 and 100. Implement and compare with a simple loop/full-sort oracle. Prove filtering does not defeat raw consumption bounds. Explain whether caching is useful when each record is processed once; do not add it merely to use an API.

### C03 — SC03 portable staging and failure analysis

**Traceability:** L10–L12 · O03 · V04 · X03/X04.

Within an isolated temporary root create two ordinary files `a.txt` and `b.txt` with bytes `b"hi"` and `b""`. Design a staged report of their sorted names, sizes and SHA-256 digests using a newly owned directory; do not overwrite previous output. Verify successful publication, an invalid name, an existing output and a simulated replace failure. Inspect actual source and prior output bytes after each case. Separately use one fixed harmless Python subprocess to print a known scalar and list a self-created ZIP archive's metadata. No unknown archive extraction or arbitrary commands. Explain which observations are native and which simulated.

### C04 — SC04 persisted transaction state

**Traceability:** L13/L14 · O04 · V05.

A file-backed experiment ledger has two rows `(1,6)` and `(2,4)`, with a nonnegative count constraint and an audit table. Write a bounded two-row operation moving 3 units from row 1 to row 2 and recording a single audit row. First commit; next, on a fresh baseline, cause a duplicate audit identifier after both updates. Independently predict the complete persisted state of both tables in both scenarios. Implement using bound values and explicit transaction ownership, reopen for verification and show separately that the original connection is closed. Explain how a commit-time error differs from a failed statement and why returning a success object inside the scope may be premature.

### C05 — SC05 trust boundary and configuration

**Traceability:** L15/L16 · O05 · V06.

A local job accepts configuration `max_items` (1–8) and `max_bytes` (1–128) as exact integers. Defaults are 4 and 32; a TOML file supplies 6 and 64; an injected env mapping supplies `max_items="3"`; an omitted CLI flag supplies nothing. Predict the resolved values and provenance; then introduce `max_items=true` in the file and a valid CLI override. Design tests for every supplied layer and immutable resolved settings. Independently authenticate an exact bounded byte representation of the settings and its artifact UUID using a disposable public test key and the L15 frame contract. Explain why the resulting tag does not authorize access or prevent replay. Never read or print real keys.

### C06 — SC06 local transport decision matrix

**Traceability:** L17/L18 · O06 · V07.

Construct a table covering connection failure, read timeout, HTTP 200 with malformed JSON, 404, 503 with Retry-After, 503 without it, a valid 200 after deadline, and an oversized body. Use L18's GET retry policy and a fake clock whose start is 10.0; show attempt count, delay budget and success/failure category for a sequence `[503, valid 200]` where response completions are 10.05 and 10.30. Then implement a separate table-driven test using MockTransport and a recording response stream. Use actual loopback only for controlled success, read timeout and connection reuse as required by the lessons. Verify closure and distinguish simulated policy checks from actual transport observations.

### C07 — SC07 ownership, mutation and exception propagation

**Traceability:** L19/L20 · O07 · V08.

A template contains two keys referencing one nested list; a caller starts a job with context label `outer`, acquires resources A then B, changes the label to `inner` and creates a deep-copied snapshot. Draw references before/after a mutation. On a fresh run B acquisition fails; on another run processing fails after both opens. Predict the acquired/released resource order and restored context. Implement minimal separate fixtures with real file handles and a weak registry with a named strong owner. Test both error paths, no source mutation and no success return on failure. Demonstrate `pop_all` ownership separately and explain why it is not garbage-collection cleanup.

### C08 — Independent project transfer — new baseline

**Traceability:** O08 · V09 · G02/G06 · E04/E05.

After implementing the core project, create a fresh authorized fixture with `gamma.txt` containing bytes `b"red"` and `delta.bin` containing `b""`. Use metadata `gamma.txt: 2025-04-01T00:10:00+05:30`, `delta.bin: 2025-03-31T19:00:00+00:00`. Keep the original project's exact schema, timestamp precision, name policy and serialization contract. Calculate every expected field before invoking the CLI, including independent digests and UTC counts. Create two fresh run names, verify byte-identical manifests, and confirm stdout duration is separate. Mutate only a fresh copied fixture's three bytes to `b"bed"`, re-derive expected changed fields and verify prior output is unchanged. This is an extra transfer fixture, not a replacement for the original baseline.

### C09 — Independent project transfer — boundary matrix

**Traceability:** O08/O09 · G03/G04 · T06–T22 · I01/I02.

Under the original project contract set `max_files=2`, `max_file_bytes=4`, `max_total_bytes=6`, `chunk_bytes=3` through permitted config inputs. Derive expected outcomes for two files of sizes 4+2, 4+3, 5+0, three empty files, no files, and two files with a missing timestamp. For every fixture supply otherwise valid metadata and filenames except the explicitly invalid case. Explain precedence between budget/metadata checks where multiple failures are possible; do not assume an order the contract does not specify. Record the read requests, ownership of handles, error category and actual filesystem after each run. Add an isolated simulated read failure; do not pretend it is a native permission failure. Follow I01/I02 for all original required checks.

### C10 — Independent project transfer — publication and CLI review

**Traceability:** O08 · G05/G06 · X01/X02/X03/X04.

Review your implementation at three injection points: before exclusive run creation, during replacement, and after successful publication during stdout reporting. For each explain what exists, who owns it, whether success stdout can be emitted and what cleanup is permitted by §§6.2–6.3 of the brief. Add tests using trusted failure seams; do not delete pre-existing output or hide cleanup errors. Use a repeat run collision and an invalid run name to verify the specified exit categories and sanitized diagnostics. Distinguish atomic visibility of a single file from crash durability.

### C11 — Independent project transfer — review and mutation evidence

**Traceability:** O09 · G07/G08 · X05/X06/X08.

Review the project test suite before any mutation. In disposable implementation copies, inject four separate safe logical defects: allow a byte-count excess, skip a required invalid field check, mishandle UTC conversion, and omit a required cleanup or preserve test coverage with an equivalent safe seam. Never mutate trusted dependencies or exercise a dangerous write/deletion. Keep the tests unchanged for each attempt, identify the actual assertion detecting the defect, restore original code and rerun. If a test fails only because of incidental setup, fix the test first. Also perform the project's required repeated elapsed measurements on equivalent fresh runs and disclose variability. Use E07/E09 and the original acceptance requirements, not these extra prompts, to decide whether G07/G08 pass.

### C12 — Final independent defense and remediation

**Traceability:** O01–O09 · V01–V09 · X01–X08 · G01–G10.

Choose two subcategories where your first attempts were weakest and derive one fresh unseen variation for each with explicit bounds, an independent oracle and a negative case. Without AI or a copied answer, implement or explain the new variation, review its code and retest. Trace the evidence back to the existing module completion gate; report each remaining missing or blocked mandatory check. Explain which library you deliberately avoided and why. A high diagnostic score, a correct manifest or a completed question bank does not by itself establish module completion.

## 11. Assessment evidence, remediation and reassessment

### 11.1 Independent attempt record

Use these fields in your evidence workspace (not as a replacement for the approved shared template). Keep an entry for each question or linked group of questions. Include the relevant completion gate IDs only when the evidence actually satisfies them.

| Field | Your entry |
|---|---|
| Question ID / linked lesson, outcome, gate and test IDs | — |
| Attempt date / reviewer / review type (self or external) | — |
| Environment, dependencies, source revision, fixture ID and evidence class | — |
| Independent first answer, contract, prediction and oracle | — |
| Source/test location and exact run command | — |
| Actual output/exception/state, exit status, test count, failures/skips | — |
| Bounds, resource cleanup, source preservation and safety findings | — |
| Defect explanation, correction, unchanged or improved regression test, retest | — |
| Assistance disclosure and fresh independent demonstration | — |
| Day-1 and day-7 planned revisit dates and observed results | — |
| Remaining gaps or blockers; next action | — |
| Status | not started |

### 11.2 Learning-gap tracker

Fill status only after observing your own evidence. Valid labels: `not started`, `in progress`, `blocked`, `passed with observed evidence`. An unanswered question remains a gap even if you can reproduce a guided example. For each row identify one mistake (or explicitly record that no mistake was observed in the attempted cases), the responsible lesson, the corrected model, and a fresh retest.

| Set | First attempt | Correction / evidence | Day 1 | Day 7 |
|---|---|---|---|---|
| L01 | not started | — | — | — |
| L02 | not started | — | — | — |
| L03 | not started | — | — | — |
| L04 | not started | — | — | — |
| L05 | not started | — | — | — |
| L06 | not started | — | — | — |
| L07 | not started | — | — | — |
| L08 | not started | — | — | — |
| L09 | not started | — | — | — |
| L10 | not started | — | — | — |
| L11 | not started | — | — | — |
| L12 | not started | — | — | — |
| L13 | not started | — | — | — |
| L14 | not started | — | — | — |
| L15 | not started | — | — | — |
| L16 | not started | — | — | — |
| L17 | not started | — | — | — |
| L18 | not started | — | — | — |
| L19 | not started | — | — | — |
| L20 | not started | — | — | — |
| C01 | not started | — | — | — |
| C02 | not started | — | — | — |
| C03 | not started | — | — | — |
| C04 | not started | — | — | — |
| C05 | not started | — | — | — |
| C06 | not started | — | — | — |
| C07 | not started | — | — | — |
| C08 | not started | — | — | — |
| C09 | not started | — | — | — |
| C10 | not started | — | — | — |
| C11 | not started | — | — | — |
| C12 | not started | — | — | — |

### 11.3 How to diagnose a failure

| Failure observed | Targeted revision | Reassessment requirement |
|---|---|---|
| Wrong concept or ambiguous terminology | Revisit the corresponding lesson's mechanism and contract. Explain it without a memorized phrase. | Solve a fresh retrieval prompt and state where the API does not apply. |
| Incorrect prediction or numerical result | Reconstruct the state table, units, types and hand calculation. | Predict a different fixture before running it and compare every relevant field. |
| Incorrect boundary or validation | Define accepted domain and invalid categories explicitly. | Include exact boundary, plus-one and malformed cases; retest normally and with `-O`. |
| Resource or security failure | Stop the unsafe workflow; isolate the smallest harmless reproducer; review ownership and trust assumptions. | Demonstrate actual closure/preservation and safe rejection; critical blockers cannot be averaged away. |
| False test confidence or assisted-only work | Review discovery, mocks, independent expectations and assistance disclosure. | Retain a meaningful negative test and complete a fresh unaided variation; do not present self-review as peer approval. |
| Missing environment capability | Record the precise native check that is blocked. | Obtain an authorized suitable environment, or follow an approved alternative; simulated policy evidence cannot satisfy a mandatory native observation by itself. |

### 11.4 Final assessment handoff

Use [completion-gate.md](completion-gate.md) for O01–O09, L01–L20, X01–X08, V01–V09 and the project G01–G10/E01–E12 registers. Preserve the core project T01–T30 cases, focused cases, I01–I04 and five sublabs as specified. Verify actual learner implementation and assessment evidence. The bank's independent exercises, delayed reviews and defense prompts support learning; they do not erase missing prerequisite, safety, correctness or approval requirements. Do not use completion of the 172 prompts as a numeric promotion rule. No solution key is included. Request feedback only after making a genuine independent attempt and retain the corrected reasoning alongside the original attempt.
