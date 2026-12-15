# CPython Performance Idioms

**File:** `07-cpython-performance-idioms.md`  
**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Subcategory:** SC03-Runtime-Optimization-and-Native-Code-Integration  
**Scheduled position:** 30/37 category; 09/16 module (filename 07 is intentional).  
**Runtime:** conventional CPython 3.13; standard library only.  
**Suggested study time:** 5–7 hours, including independent work.

## 1. Purpose, prerequisite check and learning outcomes

Suppose a feature preprocessing worker validates 2,000 records, checks whether each record belongs to an approved category, and computes an aggregate. It runs correctly but consumes too much CPU. One engineer suggests rewriting it in Rust; another suggests using threads; a third notices that each accepted record is parsed twice and that the category list is scanned for every lookup. The third engineer has identified two avoidable operations before introducing new architecture. Whether removing them is worthwhile must still be measured.

A performance idiom is a recurring implementation approach that can reduce a particular cost while retaining readable code. It is not a language guarantee about execution speed. This lesson teaches you to choose and verify such approaches. It uses the CPU and memory methods from SC01 and SC02 rather than reteaching their tools. It prepares you for native code integration (Files 08–09) and the streaming-parser project; it is not a replacement for the project. Deep interpreter internals belong to Module 27.

| Prerequisite | Self-check | Remediation if uncertain |
|---|---|---|
| C01 / Module 05: complexity and collections | Explain the difference between searching N items once and searching them Q times. | Draw comparisons for a list of four integers. |
| C02 / Modules 07, 14, 15: structured data, tools, time, bytes | Distinguish `str` from `bytes` and time per operation from throughput. | Parse a small JSON object and measure a loop. |
| C03 / Modules 12–13: iterators and object model | Predict when a generator evaluates its expression; distinguish copying a container from copying its items. | Trace an iterator and mutate a nested list. |
| C05 / Modules 09 and 20: testing | Write an independent expected result for three records including an invalid record. | Review boundary and failure tests. |
| Module 19: workload and runtime constraints | Explain why a CPU-bound Python loop may not speed up with more threads. | Revisit 19.02 and 19.14. |
| Module 21 Files 01–03 and 10 | Explain self/cumulative time and design equivalent unprofiled benchmarks. | Repeat the deterministic profiling and timing labs. |
| Module 21 Files 04–06 and 11 | Distinguish traced peak from RSS and bounded batches from eager materialization. | Repeat a small allocation experiment. |

Do not interpret a missing py-spy or Memray installation as evidence that those skills were mastered. Neither third-party tool is required by this lab. You should be able to complete the preceding self-checks before attempting the independent exercises.

By the end, you should be able to locate the most expensive avoidable work, choose a data structure with a justified complexity and semantic contract, explain when a built-in can reduce interpreter overhead, avoid unnecessary copies and allocation, compare eager and lazy evaluation, design a bounded and invalidatable cache, reason about batching and native boundaries, and demonstrate a correctness-preserving optimization with reproducible evidence. You should also be able to reject a plausible optimization that fails a memory budget, changes semantics or does not improve the target metric.

Study in this order: understand → predict → trace → implement → test → profile → benchmark → measure memory → review trade-offs → defend independently.

## 2. Performance engineering from first principles

### 2.1 Vocabulary

| Term | Meaning in this lesson |
|---|---|
| Baseline | Correct reference implementation and its documented measurement conditions. |
| Candidate | Proposed change with the same required observable behavior. |
| Hot path | Frequently executed or expensive region whose costs matter to the objective. |
| Algorithm | Procedure for solving the problem; its cost may grow with input size. |
| Constant factor | Per-operation cost that can differ even for identical asymptotic complexity. |
| Allocation | Obtaining storage for an object or buffer; not necessarily obtaining new OS pages. |
| Materialization | Creating a concrete collection or buffer from input or a lazy sequence. |
| Cache | Retained result used to avoid later recomputation under a valid key. |
| Batch | Bounded group of items processed together to amortize fixed costs. |
| Specialization | Runtime adaptation of interpreter operations to observed types and behavior. |
| Regression | A deterioration relative to an accepted baseline under comparable conditions. |

### 2.2 What CPython actually spends time doing

Python is a language; CPython is one implementation. A Python function call may involve evaluating arguments, arranging a call frame, dispatching operations, looking up attributes, operating on objects, adjusting references, allocating results and returning to its caller. Some built-ins execute their loop in compiled code and avoid part of this per-item Python execution overhead. They still consume CPU, may invoke Python methods for user-defined objects, may allocate, and need not release the GIL. An implementation that reduces Python-level loops does not necessarily reduce algorithmic work. A native routine is not synonymous with a hardware-vectorized operation.

```text
request / input records
  -> validation and decoding
  -> algorithm and data structure operations
  -> interpreter dispatch / native-backed operations
  -> allocation and object lifetime management
  -> result and downstream effects
```

Hardware cache locality, branch patterns, OS scheduling, CPU frequency and memory bandwidth can affect the observed costs. CPU-bound and mixed workloads are different from waiting on the network. Optimizing a Python loop cannot remove remote wait time. Conventional CPython threads share a GIL for Python execution in the usual single interpreter; extensions may release it, and optional free-threaded builds change the assumptions. Do not infer thread safety or a speedup merely from changing an operation to a built-in.

The correct order is to establish a workload objective and correctness contract; identify the actual bottleneck; improve the algorithm or eliminate unnecessary work; consider allocation and I/O; then measure smaller implementation idioms. Revisit architecture only if the simpler changes cannot meet the requirements. Do not optimize a non-hot function simply because it looks inefficient.

### 2.3 A worked performance calculation (illustrative)

If a worker takes 100 ms per batch and 40 ms is spent in one transform, making that transform twice as fast reduces overall elapsed time to `60 + 40/2 = 80 ms`, under the assumption that other work remains unchanged. Local speedup is 2x; total speedup is 100/80 = 1.25x; time reduction is 20%. Removing the transform entirely would still leave 60 ms. This is the intuition of Amdahl's law, not a forecast of measured results. Concurrency, overlapping I/O and changed memory behavior can invalidate the simple additive model.

For N completed records in elapsed T seconds, throughput = N/T. A reduction from 10 ms to 8 ms is a 20% time reduction, but fixed-work throughput increases by 25%. Do not use these percentages interchangeably. If failures change the accepted record count, report both processed and successful records and validate equivalent semantics before comparing speeds.

### 2.4 Performance investigation sequence

```text
Define contract, workload and resource budget
     -> write tests and record baseline
     -> profile representative workload
     -> hypothesize avoidable work
     -> make ONE change
     -> run same tests + new edge cases
     -> benchmark without profiling
     -> trace memory in separate runs
     -> compare, accept/reject/inconclusive
     -> document decision and regression plan
```

A deterministic profile answers where instrumented time and call counts accumulate; `timeit` or wall-clock duration measurement answers how long a fixed workload takes under a particular environment; `tracemalloc` answers questions about traced Python allocations, not all resident or device memory. Use File 10 for full historical regression methodology. A profile with a high cumulative time can simply be a caller of expensive descendants. Inspect self time and call relationships before replacing it. Never compare one profiled variant against one unprofiled variant as a timing benchmark.

## 3. Algorithm and collection selection

### 3.1 List versus set for repeated membership

Consider permitted IDs `[10, 20, 30, 40]` and queries `[30, 30, 99]`. A list scan compares until a match or exhaustion: three comparisons for each 30 and four for 99 in the simple model. The answer is two successful queries. A set stores distinct hashable keys and uses hashing to locate candidate entries, then equality where required. The query order and duplicate queries still matter; replacing the query sequence itself with a set would change the answer to one.

For N allowed keys and Q queries, a list scan can take O(QN) comparisons in the worst case. Constructing a set is typically O(N) expected work, and queries are typically O(Q) expected work under well-behaved hashing. Pathological collisions or expensive `__hash__` and `__eq__` can make operations much slower. For small lists, one early successful search or expensive hashing, construction and extra storage can outweigh lookup savings. Big-O is not a stopwatch.

The cost of membership using a reusable index is approximately `T_build + Q * T_set`. List cost is `Q * T_list`. If measured mean lookup costs differ and `T_list > T_set`, an illustrative break-even is `Q > T_build / (T_list - T_set)`. Use appropriate workload distributions and include updates to the index. E.g., with a hypothetical 20 µs construction cost and lookup costs of 0.6 and 0.1 µs, more than 40 queries are needed. This model ignores allocator and cache effects. Build cost must not be hidden in the setup when construction occurs on every request.

Sets discard order and multiplicity, require hashable elements, and take additional memory when the original list remains. A mutable list element cannot simply become a set key. Converting nested objects to tuples is only valid when the tuple's equality expresses the domain's intended identity. `True == 1` and `1 == 1.0` illustrate why type validation may matter. A membership index is appropriate only when the lookup relation is preserved. For changing configuration, rebuild or invalidate the index atomically at the application boundary; do not keep a stale copy.

| Need | Candidate | Caveat |
|---|---|---|
| Indexed access, ordered sequence, duplicate values | list | Linear membership scan. |
| Repeated membership of immutable IDs | set/frozenset | Extra storage; hash/equality cost; frozenset helps express read-only ownership. |
| Retrieve values by key | dict | Key uniqueness; preserve intended missing-key behavior. |
| Count occurrences | collections.Counter | Retains state proportional to distinct keys. |
| FIFO operations at both ends | collections.deque | Middle indexing is not its strength; not a full worker queue. |
| Sorted data, search by boundary | bisect on sorted list | Search is logarithmic; insertion in a list may move O(N) elements. |
| Smallest K from a large stream | heapq | Compare O(N log K) selection with sorting; tie handling and output order matter. |

Choose the simplest collection that satisfies the actual contract. You are not required to replace every list with a set. Formal proofs and more advanced data structures are Stage 2's responsibility.

### 3.2 Removing redundant operations

Imagine parsing the same JSON record once to check its category and again to obtain its value. When parsing is deterministic and side-effect-free over an immutable input, the result of the first parse can be reused. Validation must still happen even for excluded records if that is the reference behavior. If parsing records has external side effects, timestamps or mutable state, reuse may not be equivalent. The lab explicitly limits its domain to pure bounded text inputs and an integer membership list.

A dry-run of the lab's three rows `(0,5), (2,-3), (0,-2)` with allowed IDs `[0,0]`: accepted count increments twice; total becomes 5 then 3. Rejected row must still be valid. Baseline parses five times; parse-once parses three; indexed parses three and builds one set. The invariant after processing the first i valid records is that count equals the number of accepted records so far and total equals their integer sum. When a row is invalid, the function raises without returning a partial aggregate. No external writes occur. Changing the order of failure or silently skipping malformed data is not an optimization.

If parsing cost per row is P, membership cost M and fraction accepted a, the baseline work is approximately `N * ((1+a)*P + M)`. Removing duplicate parsing saves about `a*N*P`; a set targets M. The formulas explain the hypothesis, not the exact measured speedup. Do one change at a time so the effect is easier to attribute.

## 4. Implementation idioms and semantic traps

### 4.1 Built-in reductions and short-circuit predicates

`sum(values)` can avoid the repeated Python-level addition dispatch of a hand-written accumulator for suitable data. With integers in this lab, addition is exact and the result contract is preserved. Do not extrapolate to floating-point, custom numeric types, or side-effectful iteration: summation algorithms and rounding can differ (CPython 3.12 changed float summation). If accurate floating-point summation is required, evaluate `math.fsum` against the numeric contract. `min` and `max` raise on empty iterables unless a default is provided in the iterable form. `any` and `all` short-circuit; they can skip operations and therefore change side effects relative to collecting all booleans. `all([])` is True; `any([])` is False. Use them when those semantics are desired.

`sorted` returns a new list; `list.sort` mutates the original and returns None. Both are stable; choose based on ownership, not merely memory. `Counter` can simplify counting but does not bound cardinality. `dict.get(key, default)` still evaluates the default expression before calling; it does not lazily construct a fallback. `setdefault` similarly evaluates the supplied default each time. A conditional lookup or `defaultdict` may avoid work when the contract permits it. Beware a real value of None when treating None as missing.

### 4.2 Comprehensions, generators and single-pass processing

A comprehension creates a collection immediately. A generator expression produces items incrementally when consumed (its leftmost iterable expression is evaluated at construction). For a reduction over squares, both approaches produce the same integer total if the input is deterministic and the consumer needs only the reduction. The list retains N intermediate references and objects; the generator can retain a small amount of working state. The generator still has iteration/suspension overhead and can be slower. If a sequence must be traversed repeatedly, a list may be appropriate; a consumed generator cannot be restarted. Laziness does not bound the consumer's output, key cardinality or generator's captured state. Revisit File 11 rather than assuming streaming always saves memory.

Prefer a comprehension for clear simple transformations and a loop for complex validation, multiple effects and useful error context. Do not cram nested conditionals into a one-liner solely to claim speed. `map` and `filter` are lazy in Python 3; passing a Python lambda may add call overhead, while a native-backed callable can behave differently. Benchmark the actual callable and complete consuming expression, not just creation of an iterator.

### 4.3 Strings and bytes

Strings and bytes are immutable. Repeated concatenation can repeatedly allocate and copy a growing prefix, with quadratic total copied length in an unfavorable case. CPython may optimize some in-place-looking string concatenation patterns when ownership permits; do not rely on this implementation detail or assume every loop has quadratic observed runtime. `''.join(parts)` expresses concatenation of a finite sequence of text fragments, allowing the implementation to plan result allocation. It still produces the whole final string; joining a generator may materialize references to fragments internally. Use an incremental sink if the entire result need not be held. Ensure elements are strings; `join` does not implicitly call `str` on arbitrary items. For bytes use `b''.join` with bytes-like fragments, not the text separator. Encode/decode at a defined boundary; repeated conversions cost CPU and allocate. UTF-8 byte lengths and character counts differ.

For editable binary construction, consider `bytearray.extend` rather than repeatedly creating new immutable buffers. A slice of a bytearray creates a copy; a `memoryview` slice shares the underlying buffer, and a view can keep a large backing allocation alive. Mutations are visible through a writable view. Some operations require a contiguous layout or an actual bytes object; `bytes(view)` copies data. Do not claim zero-copy throughout a pipeline merely because one boundary uses a view. Release views before resizing a bytearray or closing a resource with exported buffers. A small copy may be preferable if it allows a huge backing buffer to be freed or guarantees a stable snapshot.

The included tests verify Unicode concatenation and shared view versus copied slice. In an independent variant, change the underlying buffer while a view is alive and predict the difference. No raw pointers or native FFI are needed here.

### 4.4 Function-call and attribute-access awareness

Calling a small Python function millions of times can matter if useful work per call is tiny. Inlining a trivial operation might remove calls but may duplicate logic, reduce testability and harm maintenance. Keep stable interfaces unless a profile shows the boundary is significant. Moving a loop into a well-designed built-in may remove per-item Python-level calls; a callback into Python per item can reintroduce them.

A historical idiom is binding `append = result.append` before a loop. It may avoid repeated attribute lookup in some conditions, but modern CPython specializes common access and call patterns. Binding a method also changes semantics if it would otherwise be replaced or if attribute access has side effects. Do not recommend aliasing every global or attribute. To evaluate, define two functions returning a new list: one repeatedly calls `result.append(x)`, one binds the method outside the loop; compare identical output, include the binding cost, profile and time on your actual interpreter. This experiment is assigned independently; no measured claim is made here.

CPython 3.11 introduced adaptive specialization (PEP 659): frequently executed instructions can adapt to observed runtime types, and guards can cause fallback when assumptions fail. A stable integer loop can have different costs from a polymorphic workload. Warm-up, input distributions and interpreter patch/build therefore matter. Later releases may change specialized paths, comprehension implementation and optional execution engines. CPython 3.12 inlined many comprehensions (PEP 709); that is another reason older list-comprehension timing advice may not transfer. Treat these as runtime awareness, not a promise of opcode names or speed. Module 27 owns bytecode inspection and allocator internals.

### 4.5 Cache only with an explicit contract

A cache exchanges memory for avoided work. For a pure deterministic function `score(key, version)`, retaining an immutable integer result is safe if the arguments fully determine it. The version represents the configuration/model revision; forgetting that argument could return stale results. Do not cache side-effecting operations, iterators that are consumed, or mutable results that callers may modify, without a separately designed contract.

`functools.lru_cache(maxsize=128, typed=True)` retains recent argument/result references up to the configured entry count. It requires hashable arguments. `typed=True` distinguishes immediate argument types, not recursively nested element types. `cache_info()` exposes hits, misses, maxsize and currsize; `cache_clear()` clears stored values and statistics. `functools.cache` is unbounded and unsuitable for arbitrary high-cardinality user input unless a separate proven bound exists. Entry count is not bytes. Large keys or outputs can consume significant memory, and a cached method may keep `self` alive. Invalid inputs should be rejected; exceptions are not a successful cached result. An unhashable input to a decorated function may fail before the function body. The example uses integer keys and versions only.

The cache's internal data structure is protected for concurrent use, but simultaneous calls may both execute the wrapped function before a result has been stored. It does not provide exactly-once execution or a distributed cache. A version key helps invalidate semantically, but stale entries can still occupy memory until eviction or explicit clearing. Decide when to clear, who owns the cache, maximum key/result size, visibility scope and tenant isolation. Avoid caching confidential inputs or retaining credentials. For TTL or distributed invalidation, use an explicitly designed component rather than assuming LRU implements them.

Illustrative break-even: if computation takes 50 µs, a hit takes 2 µs, and a miss including computation takes 54 µs, expected average latency is `2*h + 54*(1-h)` µs for hit fraction h. It beats 50 µs when h exceeds 4/52, about 7.7%, before accounting for memory and concurrency. The lab compares an uncached batch, a cold cache batch with repeated keys, and a warmed batch. Cold batch does not mean every call misses; repeated keys hit after the first occurrence. Compare a high-cardinality workload with a high-hit workload before adopting a cache in production.

### 4.6 Batching and native-backed operations

Batching amortizes fixed work. If a downstream call has 100 µs setup and 10 µs per record, a batch of 10 would cost 200 µs in a simple additive model, versus 1,100 µs for ten separate calls. Per record that is 20 µs versus 110 µs. But the first record may wait for the rest of the batch, and data buffers add memory. The model is illustrative and does not describe real API billing or latency. For a local integer reduction, batching may add overhead because `sum` already consumes the whole iterable efficiently. In the lab, compare direct `sum`, batches of one and batches of 100; do not assume batch wins.

`itertools.batched(iterable, n)` produces tuples of up to n items. It was added in Python 3.12; 3.13 adds `strict`, which rejects an incomplete final batch when True. The lab deliberately permits short final batches. Batching is not an excuse to accumulate all batches; enforce record-size and batch limits, define partial failure and flush semantics, and apply backpressure if using queues. For a batch that includes network or disk effects, retries can duplicate effects if the operation is not idempotent. That belongs to earlier reliability and streaming lessons.

Standard library operations such as `sum`, `str.join`, `bytes.join` and many `itertools` operations can execute substantial work in native-backed implementations. Native-backed does not imply no Python calls, no allocation or simultaneous Python execution across threads. NumPy/vectorized numerical operations can reduce dispatch, but converting objects into contiguous typed arrays, transferring data and creating intermediate arrays can dominate small workloads. Numeric dtype, overflow and floating-point semantics must be tested. There is no dependency on NumPy in this lesson. File 08 covers controlled FFI; File 09 covers extension architecture. Do not use a native rewrite until a measured bottleneck, interface contract, compatibility and maintenance plan justify it.

## 5. Guided implementation lab — optimize a synthetic feature parser

**Difficulty:** intermediate. **Purpose:** eliminate redundant parsing and improve repeated membership without weakening validation. **Environment:** disposable local directory; CPython 3.13, no third-party installs, no network, one process, bounded synthetic workload. **Input:** at most 20,000 generated immutable JSON strings, permitted keys list up to 2,000 unique integers; lab's parser accepts text of at most 256 characters, exact object fields `key` and `value`, integers only (no bool), key 0–3999, value -100–100; duplicate object keys rejected. External arbitrary iterables or adversarial input are outside this lab: cap bytes before decoding, bound total record count and file reads (File 11). **Output:** tuple of accepted count and exact total. All rows validated, including rejected IDs; malformed data raises ValueError, no partial return. `json.loads` raises a subclass of ValueError for malformed JSON. An allowed list is a trusted bounded collection; do not supply unhashable objects or a one-shot allowed iterator. No output order is exposed, and duplicate allowed IDs are irrelevant to membership.

**Non-functional objective:** reduce median batch duration with equivalent semantics while recording traced peak and construction cost; no universal timing threshold. One change per variant. Use a 30-second outer command timeout or stop the process if it exceeds the bounded teaching budget; do not increase sizes before checking available resources. Save the following scripts only in a disposable practice directory, not as new curriculum tree entries. No administrator privileges or production inputs. Use `python --version` and the same interpreter for all commands. Run `python -m unittest -v` before measuring. If any test fails, stop and investigate before accepting an optimization.

### 5.1 Implementation — `idioms.py`

```python
"""Bounded synthetic exercises; no external data or dependencies."""
import json
from functools import lru_cache
from itertools import batched


def make_workload(n: int, k: int):
    if type(n) is not int or type(k) is not int or not 0 <= n <= 20_000 or not 1 <= k <= 2_000:
        raise ValueError('invalid workload size')
    allowed = list(range(k))
    rows = tuple(json.dumps({'key': i % (2 * k), 'value': i % 17 - 8}) for i in range(n))
    return rows, allowed


def parse(row):
    if not isinstance(row, str) or len(row) > 256:
        raise ValueError('expected bounded text')
    def unique(pairs):
        result = {}
        for key, value in pairs:
            if key in result:
                raise ValueError('duplicate key')
            result[key] = value
        return result
    obj = json.loads(row, object_pairs_hook=unique)
    if type(obj) is not dict or obj.keys() != {'key', 'value'}:
        raise ValueError('invalid fields')
    key, value = obj['key'], obj['value']
    if type(key) is not int or type(value) is not int or not 0 <= key < 4000 or not -100 <= value <= 100:
        raise ValueError('invalid integer fields')
    return key, value


def baseline(rows, allowed):
    count = total = 0
    for row in rows:
        if parse(row)[0] in allowed:
            count += 1
            total += parse(row)[1]
    return count, total


def parse_once(rows, allowed):
    count = total = 0
    for row in rows:
        key, value = parse(row)
        if key in allowed:
            count += 1
            total += value
    return count, total


def indexed(rows, allowed):
    return parse_once(rows, set(allowed))


def manual_sum(values):
    total = 0
    for value in values:
        total += value
    return total


def loop_join(parts):
    result = ''
    for part in parts:
        result += part
    return result


def score(key, version):
    # Finite synthetic CPU work; version is a semantic input.
    if type(key) is not int or not 0 <= key < 1024 or type(version) is not int or not 0 <= version < 10:
        raise ValueError('invalid score input')
    return sum((key * i + version) % 97 for i in range(128))


@lru_cache(maxsize=128, typed=True)
def cached_score(key, version):
    return score(key, version)


def reduce_batches(values, size):
    if type(size) is not int or not 1 <= size <= 1024:
        raise ValueError('invalid batch size')
    return sum(sum(batch) for batch in batched(values, size))


def membership(queries, allowed):
    return sum(q in allowed for q in queries)
```

**Walkthrough:** `make_workload` validates numeric bounds and creates deterministic rows. The key cycles through a range twice the permitted range, so lookup behavior includes hits and misses. `parse` performs type and field validation and checks duplicate JSON keys via an object-pairs hook. `baseline` intentionally calls `parse` twice for accepted rows; `parse_once` reuses the result; `indexed` builds a set once per complete workload and invokes the parse-once variant. The explicit set creation is included in end-to-end parser timing. `membership` is a standalone predicate reduction; it counts duplicate queries rather than discarding them. `score` is synthetic bounded integer work, not an ML model. `cached_score` retains results only within the configured LRU size. `reduce_batches` consumes the iterable once and accepts short final batches. These functions have no network, file or worker lifecycle responsibilities.

Before running tests, calculate the aggregate for the three-row example manually. Predict that parsing calls for N rows and A accepted rows will be N+A in baseline and N in both other implementations. Predict which operation will consume more memory when the allowed list and a set coexist. Draw the two indexes and trace one missed lookup.

### 5.2 Automated tests — `test_idioms.py`

```python
import unittest
from idioms import (make_workload, parse, baseline, parse_once, indexed,
                    manual_sum, loop_join, score, cached_score, reduce_batches, membership)


class IdiomTests(unittest.TestCase):
    def tearDown(self):
        cached_score.cache_clear()

    def test_known_output(self):
        rows = ('{"key":0,"value":5}', '{"key":2,"value":-3}', '{"key":0,"value":-2}')
        for fn in (baseline, parse_once, indexed):
            self.assertEqual(fn(iter(rows), [0, 0]), (2, 3))

    def test_generated_oracle(self):
        for n, k in ((0, 1), (100, 8), (1000, 64)):
            rows, allowed = make_workload(n, k)
            expected = (sum(i % (2*k) < k for i in range(n)),
                        sum(i % 17 - 8 for i in range(n) if i % (2*k) < k))
            for fn in (baseline, parse_once, indexed):
                self.assertEqual(fn(rows, allowed), expected)

    def test_invalid_even_if_excluded(self):
        for row in ('{}', '{', '{"key":9,"value":true}', '{"key":0,"key":1,"value":2}', 'x'*257, '{"key":4000,"value":1}'):
            for fn in (baseline, parse_once, indexed):
                with self.assertRaises(ValueError):
                    fn([row], [0])

    def test_workload_bounds(self):
        for args in ((-1, 1), (20001, 1), (1, 0), (1, 2001), (True, 1)):
            with self.assertRaises(ValueError):
                make_workload(*args)

    def test_sum_join(self):
        self.assertEqual(manual_sum([-1, 2, 3]), 4)
        self.assertEqual(manual_sum([]), 0)
        self.assertEqual(loop_join(['', 'é', '猫']), 'é猫')
        self.assertEqual(loop_join([]), '')

    def test_membership(self):
        self.assertEqual(membership([0, 0, 1, 2], [0, 0, 2]), 3)
        self.assertEqual(membership([0, 0, 1, 2], {0, 2}), 3)

    def test_cache(self):
        cached_score.cache_clear()
        self.assertEqual(cached_score(2, 0), score(2, 0))
        self.assertEqual(cached_score(2, 0), score(2, 0))
        self.assertEqual(cached_score.cache_info().hits, 1)
        self.assertEqual(cached_score(2, 1), score(2, 1))
        self.assertEqual(cached_score.cache_info().misses, 2)
        for k in range(256):
            cached_score(k, 0)
        self.assertLessEqual(cached_score.cache_info().currsize, 128)
        with self.assertRaises(ValueError):
            cached_score(True, 0)
        cached_score.cache_clear()
        self.assertEqual(cached_score.cache_info().currsize, 0)

    def test_batch(self):
        for size in (1, 2, 100):
            self.assertEqual(reduce_batches(iter([1, -2, 5]), size), 4)
            self.assertEqual(reduce_batches([], size), 0)
        for size in (0, 1025, True):
            with self.assertRaises(ValueError):
                reduce_batches([], size)

    def test_views_and_comprehensions(self):
        raw = bytearray(b'abc')
        copy = raw[:2]
        with memoryview(raw) as view:
            with view[:2] as region:
                raw[0] = ord('z')
                self.assertEqual(bytes(region), b'zb')
                self.assertEqual(copy, b'ab')
        self.assertEqual(sum([x*x for x in range(5)]), 30)
        self.assertEqual(sum(x*x for x in range(5)), 30)


if __name__ == '__main__':
    unittest.main()
```

Run `python -m unittest -v`. Expected nine test methods passing. The known-output and independently calculated oracle protect against two implementations sharing the same error; checking candidate equality alone is not enough. Tests include empty input, duplicate allowed keys and queries, negative values, invalid JSON, duplicate object fields, bool masquerading as int, invalid excluded rows, cache hit and version separation, eviction bounds, and incomplete batches. The test suite does not prove all possible JSON schemas or application concurrency. If the tests are modified, compare their diff; do not delete assertions to achieve green output.

### 5.3 Measurement harness — `measure.py`

The harness creates synthetic inputs before timing. The `measure` function warms each candidate and checks equivalent outputs before measuring. It then uses five shuffled rounds of `timeit` batches, divides batch duration by iteration count, and preserves all observations. The seed fixes order, not runtime performance. It measures traced peak in three separate calls, after explicit collection outside each traced region. Inputs, prebuilt indexes and any cache entries already allocated before tracing are excluded; traced peak is incremental memory inside the measurement, not total memory. For a memory budget that includes the index, use the build-and-query measurement or a separate trace covering the whole ownership lifecycle. Tracing has overhead; timing is not performed under tracing. The standard `timeit` GC behavior is deliberately retained for this acyclic teaching workload, not prescribed for production.

The cold cache callable clears the cache on each invocation and includes that cost. Warm calls operate on the same repeated keys after prepopulation; the 64 distinct keys fit within the 128-entry cache. Cold and warm measurements are different operational scenarios. To compare whole-process memory, prepopulate under tracing or use an OS metric separately. All comparisons include the same output calculation; no I/O is timed because this lab isolates a text-in-memory processing stage. File 10's complete-file benchmark is required for storage claims.

```python
import cProfile
import gc
import json
import platform
import pstats
import random
import sys
import sysconfig
import timeit
import tracemalloc
from idioms import *  # teaching script; explicit names in application code preferred


def measure(cases, number, reps=5):
    expected = next(iter(cases.values()))()
    for fn in cases.values():
        if fn() != expected:
            raise RuntimeError('inequivalent workload')
    samples = {name: [] for name in cases}
    rng = random.Random(7)
    for _ in range(reps):
        order = list(cases)
        rng.shuffle(order)
        for name in order:
            # timeit disables cyclic GC during each timing batch by default.
            samples[name].append(timeit.timeit(cases[name], number=number)/number)
    peaks = {name: [] for name in cases}
    for name, fn in cases.items():
        for _ in range(3):
            gc.collect()
            tracemalloc.start()
            try:
                result = fn()
                _, peak = tracemalloc.get_traced_memory()
            finally:
                tracemalloc.stop()
            if result != expected:
                raise RuntimeError('inequivalent traced result')
            peaks[name].append(peak)
    return {'number': number, 'seconds_per_call': samples, 'peak_bytes': peaks}


def profile(fn):
    p = cProfile.Profile()
    p.runcall(fn)
    stats = pstats.Stats(p)
    return [{'function': key[2], 'calls': val[1], 'self_s': val[2], 'cumulative_s': val[3]}
            for key, val in sorted(stats.stats.items(), key=lambda item: item[1][3], reverse=True)[:12]]


def main():
    if tracemalloc.is_tracing():
        raise RuntimeError('run in a fresh interpreter without tracing')
    data = {'environment': {'python': sys.version, 'platform': platform.platform(),
                            'implementation': sys.implementation.name,
                            'gil': sys._is_gil_enabled(),
                            'free_threaded_build': sysconfig.get_config_var('Py_GIL_DISABLED'),
                            'gc_enabled': gc.isenabled(), 'thresholds': gc.get_threshold()},
            'experiments': {}, 'profiles': {}}
    e = data['experiments']
    for n, k in ((200, 16), (2000, 512)):
        rows, allowed = make_workload(n, k)
        queries = tuple(i % (2*k) for i in range(n))
        prebuilt = set(allowed)
        e[f'membership_{n}'] = measure({'list': lambda: membership(queries, allowed),
                                      'prebuilt_set': lambda: membership(queries, prebuilt),
                                      'build_and_query': lambda: membership(queries, set(allowed))}, 10)
        # Standalone construction (output equality is trivial; no alternative).
        e[f'build_{n}'] = measure({'build': lambda: set(allowed)}, 100)
        e[f'pipeline_{n}'] = measure({'baseline': lambda: baseline(rows, allowed),
                                    'parse_once': lambda: parse_once(rows, allowed),
                                    'indexed': lambda: indexed(rows, allowed)}, 2)
        if n == 2000:
            for name, fn in [('baseline', baseline), ('parse_once', parse_once), ('indexed', indexed)]:
                data['profiles'][name] = profile(lambda: fn(rows, allowed))
    values = list(range(1000))
    parts = ['abcé'] * 1000
    e['sum'] = measure({'loop': lambda: manual_sum(values), 'builtin': lambda: sum(values)}, 100)
    e['join'] = measure({'concat': lambda: loop_join(parts), 'join': lambda: ''.join(parts)}, 100)
    e['comprehensions'] = measure({'list': lambda: sum([x*x for x in values]),
                                   'generator': lambda: sum(x*x for x in values)}, 100)
    e['batch'] = measure({'sum': lambda: sum(values), 'batch1': lambda: reduce_batches(values, 1),
                         'batch100': lambda: reduce_batches(values, 100)}, 100)
    keys = tuple(i % 64 for i in range(512))
    def uncached():
        return sum(score(k, 0) for k in keys)
    def cold():
        cached_score.cache_clear()
        return sum(cached_score(k, 0) for k in keys)
    def warm():
        return sum(cached_score(k, 0) for k in keys)
    # Cold includes cache_clear; warm prepopulated by cold before timing.
    cold()
    e['cache'] = measure({'uncached': uncached, 'cold_batch': cold, 'warm_batch': warm}, 2)
    cached_score.cache_clear()
    print(json.dumps(data, indent=2))


if __name__ == '__main__':
    main()
```

Run `python measure.py > results.json` in your disposable directory. In PowerShell use the same command; use your environment's process supervisor for a hard timeout if available, or interrupt an unexpectedly long run. `results.json` is a temporary local artifact; do not overwrite existing evidence (use a new filename for each rerun). `python -m json.tool results.json` checks that the output is valid JSON. The script uses the CPython 3.13 runtime GIL status function and is intentionally scoped to that baseline. If another interpreter is used, adapt the environment probe explicitly, record the change, and rerun the tests; do not label it the same runtime.

### 5.4 Reading the report and independent arithmetic

The report has `environment`, `experiments` and `profiles`. Each experiment contains the number of timed invocations per batch, five seconds-per-call observations per variant and three traced-peak observations. Profiles contain the highest cumulative-time rows, not every function; self time excludes callees, cumulative time includes descendants. The profiles are collected separately for the 2,000-record workload. Use `statistics.median` and retain the min/max of the raw vector. Convert seconds to microseconds by multiplying by 1,000,000. Convert bytes to KiB by dividing by 1024. Avoid dividing the already normalized seconds-per-call a second time.

The table below is an actual reference execution, not an expected timing assertion. Your numbers will differ; use the supplied harness to produce your own evidence. The range is the observed minimum and maximum, not a confidence interval. Five timing repeats are insufficient for production tail-latency claims. Non-overlapping ranges are descriptive local evidence, not proof of statistical significance; overlapping ranges are a reason to avoid strong claims and investigate noise. All times include Python callable wrapper overhead; absolute microbenchmarks do not directly describe application latency.

| Experiment | Variant | Median µs/call | Observed range µs | Median traced peak B |
|---|---|---:|---:|---:|
| membership_200 | list | 15.026 | 14.872–18.416 | 504 |
| membership_200 | prebuilt_set | 5.061 | 4.999–7.384 | 504 |
| membership_200 | build_and_query | 5.295 | 5.239–5.350 | 1,232 |
| build_200 | build | 0.235 | 0.228–0.247 | 776 |
| pipeline_200 | baseline | 814.872 | 778.332–838.718 | 13,201 |
| pipeline_200 | parse_once | 558.345 | 532.662–610.980 | 12,477 |
| pipeline_200 | indexed | 559.878 | 515.361–609.032 | 13,200 |
| membership_2000 | list | 4,324.654 | 4,232.569–4,415.266 | 504 |
| membership_2000 | prebuilt_set | 48.534 | 46.396–59.665 | 504 |
| membership_2000 | build_and_query | 64.109 | 53.372–75.742 | 41,224 |
| build_2000 | build | 5.320 | 4.520–5.900 | 41,224 |
| pipeline_2000 | baseline | 12,177.882 | 11,642.616–13,619.648 | 12,504 |
| pipeline_2000 | parse_once | 9,561.011 | 9,322.352–9,623.261 | 12,560 |
| pipeline_2000 | indexed | 5,055.126 | 5,030.745–5,437.012 | 45,544 |
| sum | loop | 17.335 | 16.706–19.632 | 112 |
| sum | builtin | 5.774 | 5.695–6.086 | 48 |
| join | concat | 29.572 | 28.353–32.851 | 4,105 |
| join | join | 8.217 | 6.299–8.851 | 4,057 |
| comprehensions | list | 26.001 | 24.872–29.446 | 40,360 |
| comprehensions | generator | 30.255 | 29.735–33.097 | 440 |
| batch | sum | 6.600 | 5.904–8.459 | 48 |
| batch | batch1 | 78.185 | 76.825–81.313 | 672 |
| batch | batch100 | 10.539 | 9.789–11.489 | 2,208 |
| cache | uncached | 3,371.717 | 3,333.404–3,414.041 | 1,040 |
| cache | cold_batch | 455.280 | 447.849–505.751 | 8,560 |
| cache | warm_batch | 40.466 | 39.199–48.012 | 552 |

**Reference environment:** CPython 3.13.5, conventional GIL enabled, Linux x86-64, GC initially enabled (thresholds 2000, 10, 10). Timing uses `timeit` defaults. All data are synthetic. CPU frequency, allocator state and background load not fully controlled.

| Profile variant (2,000 records) | `parse` calls |
|---|---:|
| baseline | 3,024 |
| parse_once | 2,000 |
| indexed | 2,000 |

For the larger parser workload, reference speedup baseline → indexed = 12.178/5.055 = 2.409×; time reduction = 58.49%. Parse-once alone = 1.274×. This is the entire in-memory parsing stage, not a file or service benchmark.

### 5.5 Interpreting the actual observations

**Membership:** the prebuilt set dramatically reduces repeated lookup time in the larger workload. Including construction still shows a local gain. The traced peak for the prebuilt set excludes the set itself, so equal traced peaks for list and prebuilt set do not establish equal total memory. The build-and-query variant exposes its additional allocation cost. The larger workload changes both number of queries and number of allowed keys; it illustrates scaling but is not a controlled one-variable complexity proof. Independently vary just one factor in Exercise A. A list can be a better choice for one search or a tiny collection with memory pressure.

**Complete parser stage:** duplicate parsing removal reduces calls; indexing additionally eliminates linear scans. The smaller workload shows overlap between parse-once and indexed timing ranges: reject a claim that adding the index definitely helps there. On larger input, local timing ranges separate and the set adds memory. Accept indexing only if the target resource budget allows it and deployment workload is comparable. No historical cross-revision or disk/network regression is established. Keep tests and use File 10's dedicated runner and historical reference measurements before introducing a production gate.

**Sum, join and comprehension:** built-in sum and join show lower observed local durations for these integer and text workloads. The comprehension has lower observed duration than the generator but a larger traced allocation peak. Prefer the generator where the intermediate collection is unnecessary and memory is the binding constraint; select the list when materialization is required or its measured benefit fits the budget. The observed concatenation pattern is not a proof of quadratic CPython behavior.

**Batching:** direct sum is already efficient here; grouping into tuples adds extra work and peak allocation. A downstream API with fixed cost may behave differently. Reject unnecessary batching for this pure reduction. A valid optimization can be a decision NOT to implement a candidate.

**Cache:** the repeated-key workload is intentionally cache-friendly. A cold batch includes 64 initial misses and 448 potential hits after the clear; a warmed batch can hit for all 512 calls under the single-threaded unchanged version assumption. Do not infer latency under high churn or changing versions. The warm traced peak excludes entries retained before tracing, whereas the cold traced peak includes repopulation. Cache memory must be assessed over the whole retained lifecycle. The harness clears cache state at completion; independent tests clear it between methods. A synthetic score can be faster with caching without justifying caching expensive external operations that must execute on every request.

### 5.6 Debugging guide

| Symptom | Likely hypothesis | Controlled next step |
|---|---|---|
| Candidate returns a different count | Query deduplication or stale index | Test duplicate query and configuration update independently. |
| Invalid excluded record silently disappears | Validation moved after filtering | Retain test that fails on invalid excluded input. |
| Set candidate appears slower | Small input or construction dominates | Separate construction and lookups; vary hit positions and number of queries. |
| Same profile total but lower unprofiled time | Instrumentation affects variants differently | Inspect call counts, then compare unprofiled durations. |
| Generator seems nearly free | Only creation was measured | Consume it to completion in the timed function. |
| Cache grows or serves stale outputs | Wrong key, unbounded entries or changing revision | Inspect cache_info; validate version and test high-cardinality input. |
| Traced peak small but RSS large | Input or cache outside trace, native buffers, allocator retention | Expand measurement scope; compare process memory separately. |
| Result times oscillate | CPU scheduling, frequency, input order, GC or shared host | Record environment and repeat under controlled conditions. |
| Native routine unexpectedly slow | Conversion or per-item call overhead | Include conversions; compare coarse batch vs fine-grained calls before FFI. |

If any test fails, keep the failure evidence, revert the candidate, minimize input, reproduce, explain the invariant violation, fix and rerun the full test suite. Do not suppress validation to recover performance. If benchmark variability prevents a conclusion, report inconclusive rather than moving the threshold. For cache or buffer work, release owned state in `finally` where applicable, and clear only caches you own.

## 6. Production judgment and architecture

### 6.1 Choose the target, not the trick

A latency-sensitive service needs p95/p99 under representative request load and an explicit error budget. A batch ETL job may prioritize records/sec and maximum resident memory. A feature transform might need deterministic numeric output with stable schema and missing-value behavior. A local optimization that reduces traced allocations but raises total request latency can still be valuable if the memory budget is strict; equally, it can be unacceptable under a response-time SLO. Establish a primary target, correctness and resource guardrails, plus rollback criteria. Do not assert a universal speed target for every Python application.

| Domain | Candidate idiom | Evidence and guardrail |
|---|---|---|
| Backend | Reuse an immutable membership index for route policy | Time request stage and complete endpoint; update policy without stale authorization. |
| Data engineering | Parse once, stream aggregates, batch bounded writes | Validate schema and all rejected records; measure peak and throughput; avoid unbounded grouping. |
| ML/MLOps | Cache versioned pure feature computation | Include model/data versions, memory limits, cache churn and numeric correctness. |
| GenAI/RAG | Reuse tokenization output for identical versioned input, where authorized | Validate tokenizer revision and privacy; measure preprocessing separately from provider latency; no automatic token-billing savings. |
| Agent systems | Remove redundant pure local transformations | Do not cache side-effecting tools or treat retries as safe; maintain task ownership. |
| SRE/platform | Establish performance regression checks on stable runner | Preserve comparable hardware/runtime, raw observations and failure diagnostics. |
| AI infrastructure | Batch conversion across a native boundary | Measure copying, memory and actual compute; GPU/device memory needs separate tools. |

These are representative applications, not measurements from production systems. Distributed caches, distributed coordination, GPU optimization and ABI implementation are outside this lesson. The purpose is to develop engineering judgment that transfers to them.

### 6.2 Example architecture decision record (guided)

**Context:** a single-process bounded parser consumes a fixed collection of immutable JSON records and approved integer IDs. **Decision:** first remove duplicate parsing; consider a per-configuration membership index only for large repeated workloads. **Alternatives:** keep the simple list for tiny workloads, prebuild a read-only index with explicit invalidation, or use an algorithm suited to sorted inputs. A native rewrite is deferred because the simpler candidate addresses known avoidable work. **Evidence:** the local profile shows reduced parse calls and the unprofiled larger workload shows a local duration decrease. Traced peak rises with per-batch indexing, and small-input evidence is inconclusive between parse-once and indexed. **Consequences:** extra memory for set, explicit config ownership for prebuilt index, regression suite protects validation and aggregate. **Acceptance:** all correctness tests pass; measurements on deployment-like input meet an agreed time and resource budget; no stale index or invalid-input regression. **Rollback:** retain baseline/parse-once implementation, revert change if production metrics or correctness guardrails fail. This decision is a proposal, not a deployed architecture.

### 6.3 Regression verification plan

Record commit, runtime version/build, dependency versions, OS, CPU/quota, GC policy, input distribution and size, warm/cold policy, metric boundary, repeats and all observations. Pin comparable environment. Keep correctness tests in ordinary CI; use dedicated or well-controlled performance CI for measurements. Collect historical baseline from an approved revision, not only a same-checkout pair. Calibrate tolerance from repeated unchanged-baseline runs and product budget; avoid failing CI on arbitrary single-run time differences. When memory is important, include the lifetime of inputs and retained outputs; use separate traced and RSS experiments as appropriate. A changed metric boundary invalidates direct comparison. Keep both raw and summary evidence and review threshold changes as carefully as code changes.

## 7. Independent coding exercises (no complete solutions)

Use the same CPython baseline, bounded synthetic data and disposable directory for all tasks. Do not use network services, confidential records or production profiles. Work alone first, then ask for review. For each exercise, preserve your own implementation, tests (including independent expected values), exact commands, raw timings, traced peaks where relevant, interpretation and an accept/reject/inconclusive decision. Limit each run to 30 seconds initially; stop on unexpected memory growth or errors. Keep previous evidence under new filenames. If no comparable environment is available, label measurement unavailable and complete the conceptual and correctness portions; do not invent data. Increase difficulty only after the preceding test contract is met.

### Exercise A — Find the membership-index break-even

**Level:** beginner/intermediate; prerequisites §3 and File 03. **Problem:** search the same integer keys across several workloads while distinguishing the cost of constructing the index from reusing it. **Input:** allowed sizes 8, 64, 512, 2,000; query counts 1, 10, 100, 2,000; deterministic hit positions including early, late and all misses. **Output:** matching count and a table with construction, list, prebuilt and build-inclusive median times and ranges. Validate count via a small hand-computed oracle; preserve duplicate queries, empty queries and duplicate allowed keys. Reject unhashable inputs explicitly in your contract or explain why they are not valid. Use five shuffled repeats and trace build-inclusive allocation separately. Vary one factor at a time. Hint 1: create queries outside measurement. Hint 2: measure construction on the same allowed list. Hint 3: compare build-inclusive timing at fixed N as Q increases. Accept only if all results match and your recommendation distinguishes one-time and repeated use, including an example where set construction is not justified or evidence is inconclusive.

### Exercise B — Optimize normalization and text output

**Level:** intermediate; prerequisites §§3–4. **Problem:** normalize a finite sequence of text labels (strip surrounding whitespace, lowercase using Python's `lower`, preserve order and duplicates), then emit a single newline-separated string without a trailing separator. **Input:** up to 5,000 synthetic strings, each at most 128 characters; include empty, whitespace-only, Unicode and duplicate values. **Output:** exact string including separators; invalid non-string inputs must raise TypeError with no external output. Create baseline and candidate, remove repeated transformation and compare string building alternatives, plus an incremental sink variant only if you redefine output contract separately. Include normalization and join in complete-stage measurement; a microbenchmark may isolate joining. Hint: distinguish output size (unavoidable) from intermediate copies. Verify expected text for three labels, empty input, invalid input and Unicode; compare memory/time, and explain when an incremental sink changes the API. Acceptance requires no semantic change, bounds documented and a defensible decision including readability.

### Exercise C — Cache under changing versions and skew

**Level:** intermediate/advanced; prerequisites §4.5 and File 04. **Problem:** implement a bounded cache around a pure integer computation with a version parameter. **Input:** at most 2,000 calls per run, cache capacity at most 128, fixed high-hit and high-churn distributions; two versions. **Output:** identical aggregate plus hit/miss/current-size report; cache entries must never exceed capacity. Test cold/warm behavior, version changes, invalid arguments, cache clear and eviction. Measure uncached, cold and warm separately; trace the complete retained lifecycle in an additional run. Hint: a warm trace started after population cannot measure the cache's total retained size. Use the same call order for comparable cases. Do not cache real user text or credentials. Acceptance: known results match; no stale version; bound tested; memory/time trade-off explained even if caching loses.

### Exercise D — Local aliases and interpreter sensitivity

**Level:** advanced awareness; prerequisites §4.4. **Problem:** compare direct method lookup and one local method alias in a pure list-building loop, including the binding cost. **Input:** 0, 10, 1,000, 10,000 integers; output ordered list, unchanged input. Test empty and repeated values. Record runtime/build, warm both functions, use five interleaved batches, and compare traced peak. Optionally repeat on a separately installed compatible interpreter, clearly recording a distinct environment. No installation is required. Hint: a modern interpreter may specialize the direct call; do not infer internal opcodes from timing. Add a thought experiment about a dynamically changing method; explain why aliasing can change behavior. Acceptance: equal outputs and an evidence-based accept/reject/inconclusive decision without claiming a universal idiom.

### Exercise E — Optimization review of a streaming transform

**Level:** advanced integrated practice; prerequisites Files 01–06, 10–11. **Problem:** implement a small bounded file transform for synthetic JSONL records using a shared validation contract, then identify one unnecessary pass or copy using a profile. Do not use production data. **Input:** at most 20,000 records, maximum line bytes 256 including newline, fixed UTF-8, explicit final-newline policy, valid integer schema and invalid records. **Output:** exact accepted count and sum; fail fast on malformed rows and close the file. Compare baseline, one candidate, and optional bounded batch sizes 1, 100, 1,000; include open/read/decode/validate/reduce/close. Use a temporary directory and bounded reads, then remove only files you created. Test empty, malformed UTF-8, oversized line, invalid excluded row, truncated final record, short final batch and known aggregate. Profile before and after; independently measure elapsed duration and traced peak, record throughput. Hint: avoid materializing values unless output contract needs them. If a candidate uses more memory but improves time, compare against explicit illustrative budgets and explain why the choice may reverse. Acceptance: tests pass unchanged, evidence preserved, no resource leak in controlled file-close checks, decision record includes rollback and a future historical regression plan. This is a small independent exercise, not the full module project.

## 8. Knowledge assessment — answer before looking up references

1. Explain why CPython-specific optimization behavior is not a Python language guarantee.
2. Derive expected and worst-case costs for repeated list versus set membership. What assumptions underlie the expected set cost?
3. A list search costs 0.8 µs, a set search 0.2 µs and construction 36 µs. Derive the break-even query count and state what the model ignores.
4. Explain why converting the queries to a set may change the answer while converting an allowed list may not.
5. Derive baseline parse-call count for N records with A accepted. What correctness conditions permit eliminating the duplicate call?
6. Explain why floating-point `sum` and a manual loop may not be interchangeable when exact rounding behavior is specified.
7. Compare a list comprehension and a generator expression in terms of working memory, timing and repeated iteration.
8. Why is repeated string concatenation not always observed to be quadratic on CPython? Why does join still not guarantee bounded output memory?
9. Explain how memoryview can reduce copying while extending the lifetime of a large backing allocation.
10. Why might binding a local method alias fail to improve performance or change program behavior?
11. Explain why cache size in entries is not a byte budget, and why a version key matters.
12. Distinguish cold batch, all misses and warm batch. What does the warm traced peak exclude?
13. A fixed per-call overhead is 60 µs and per-item cost 5 µs. Compare ten one-item calls with one ten-item batch. What latency/memory risks are missing?
14. A complete workload takes 20 ms before and 16 ms after optimization. Calculate speedup, time reduction and fixed-work throughput increase. Why might production results differ?
15. Describe the evidence you would require before replacing a Python operation with a native implementation, including correctness, conversion, memory and compatibility.

Do not use the examples' actual results as substitutes for reasoning. Write your own solutions, run your own experiments and defend each claim. No answer key is supplied in this lesson.

## 9. AI-assisted coding and evidence discipline

An AI-generated optimization can be syntactically correct yet remove validation, benchmark iterator creation instead of consumption, exclude index construction, use an unbounded cache, or delete a test. Before accepting generated code, independently state the contract and complexity, write an oracle, inspect the diff line by line, and run the original and new tests. Reproduce the profile and benchmark yourself. Inspect imports and commands; do not install unneeded packages or run untrusted scripts. Never feed secrets or private traces into a coding assistant. Retain original observations and explain deviations. Record the tool and assistance used if applicable; independently implement one change, debug a failing test and explain every line without AI. Do not request a complete solution to the independent assessment before attempting it.

Evidence template (copy into your own practice notes):

```text
Goal / correctness contract:
Runtime, build, GIL, OS, CPU/quota, GC, dependencies:
Dataset definition, seed, N, K, hit distribution, input boundaries:
Baseline commit / command / raw output:
Profile scope, profiler overhead caveat, call counts:
Hypothesis and exact change:
Original tests and new cases, failures and fixes:
Timing boundary, repeats, warm/cold, all samples:
Traced peak boundary, all samples, excluded inputs/retained memory:
Speedup, reduction, memory delta, uncertainty:
Acceptance or rejection and why:
Resource cleanup, rollback and historical regression plan:
Independent modification / explanation:
```

## 10. Mastery and transition

Complete all guided tests and run the measurement harness. Inspect the actual profile and independently calculate the two largest-workload speedups using your results. Explain why a prebuilt set's traced peak excludes construction and why a warm cache's peak excludes retained entries. Complete at least Exercises A, C and E, plus the remaining two for full lesson mastery; do not count reading as completion. Answer all assessment questions unaided and correct errors through prerequisite review. Independently change one optimization, introduce a deliberate validation defect in a disposable copy, demonstrate that a test catches it, revert the defect and rerun. Record evidence of equivalent output, bounded resources, a justified rejection or inconclusive finding and a deployment verification plan. If any required competency or evidence is missing, revisit the relevant subsection before moving on.

Next lesson: `08-ctypes-and-cffi-for-native-code.md` (same subcategory). You should be able to explain why profiling and simple algorithmic improvements precede native integration, and why measured boundary overhead and correctness matter. The later module project integrates these skills into a separately verified streaming parser. No native ABI implementation or production certification is implied by this lesson.
