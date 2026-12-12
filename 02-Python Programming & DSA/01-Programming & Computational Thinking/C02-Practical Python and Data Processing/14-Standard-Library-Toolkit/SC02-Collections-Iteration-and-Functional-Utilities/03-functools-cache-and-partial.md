# 03 — functools: cache, lru_cache and partial

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC02-Collections-Iteration-and-Functional-Utilities/`  
**Filename:** `03-functools-cache-and-partial.md`  
**Design sequence:** Category 38/88 · Module 06/26 (not learner completion)  
**Baseline:** Python 3.13; standard library only  
**Suggested study budget:** 3–5 focused hours, plus revision if necessary

## 1. Purpose, prerequisites and learning outcomes

The previous lesson taught you how to select containers for counting, grouping and recent history. This lesson teaches you to avoid repeating an identical computation unnecessarily and to build reusable, specialized callables without duplicating functions. Both skills are particularly useful when developing Python utilities for data transformations, backend applications and AI preprocessing. Neither is a license to optimize before establishing correctness.

A function that calculates the same feature from the same input many times may benefit from caching its results. A function that always receives the same formatting option can be specialized with partial application. These are separate techniques: one saves earlier results, the other saves arguments for a later call. They can work together, but neither implies the other.

### 1.1 Prerequisites and boundaries

| Required knowledge | Revision location / diagnostic |
|---|---|
| Functions, parameters, return values, keyword arguments | C01 module 04, files 01–05: explain `f(2, scale=3)` |
| First-class functions, closures, pure functions, side effects | C01 module 04, files 08–15: pass a function without calling it |
| Lists, tuples, dictionaries, equality, hashing | C01 module 02: explain why `(1, 2)` can be a dict key and `[1, 2]` cannot |
| Control flow, loops, conditions, sorting | C01 modules 03 and 05 |
| Input validation and explicit exceptions | Module 06, especially validation and assertions |
| Imports and script execution; testing basics | Modules 08 and 09 (bridge as needed) |
| Numeric rounding and measurement | Module 14 files 04 and 05: distinguish floor from rounding and wall clock from elapsed time |
| Decorator usage | Minimal preview here; dedicated module 12 owns decorator internals, `wraps` and signatures |

You do not need recursion, classes beyond the minimal `unittest.TestCase` pattern, threads, Redis, databases, NumPy, or an ML framework to complete the core lesson. Formal algorithm analysis and dynamic programming belong to the DSA stage; profiling and concurrency implementation belong to modules 21 and 19. General public API design belongs to module 16. This lesson establishes local function-cache correctness, not distributed caching architecture.

Before proceeding, answer these diagnostic questions without AI:

1. If `def multiply(x, y): return x * y`, what does `multiply` represent and what does `multiply(2, 3)` return?
2. Why can a function reading a global variable return different values for the same input?
3. Which is suitable for a dictionary key: a tuple of integers, a list of integers, or a tuple containing a list?
4. What is the difference between `return` and printing inside a function?
5. Why should a function reject invalid external input using `raise` rather than `assert`?

Check your reasoning: the function object is callable; the result is 6. A mutable global changes the function's effective inputs. Only the tuple of integers is hashable among those three. Returning provides a value to a caller; printing is an observable side effect. Assertions can be removed by optimized execution. If any answer is unclear, revise the corresponding prerequisite and reproduce a small example before advancing.

### 1.2 Learning outcomes

By the end you should be able to:

- Explain memoization, cache keys, hits, misses, eviction, locality and invalidation.
- Choose no cache, `cache`, or a bounded `lru_cache` using correctness and resource requirements.
- Predict LRU state by hand, interpret `cache_info`, clear cached results and inspect parameters.
- Normalize explicitly validated equivalent call inputs to a stable key without losing meaningful distinctions.
- Detect stale data, hidden dependencies, mutable output aliasing, unbounded retention and duplicate concurrent computation.
- Create a callable with `partial`, explain how positional and keyword arguments combine, and distinguish binding from enforcement.
- Measure a controlled warm/cold workload, explain its limitations, and independently implement and test a bounded caching utility.

## 2. Environment and learning workflow

Use a private local scratch directory and Python 3.13. Run `python --version` and `python -c "import sys; print(sys.executable); print(sys.implementation.name)"`. If your system uses `python3` or `py -3.13`, use that consistently. No third-party installation, network service, admin rights, private data or paid API is required. Do not name a scratch script `functools.py`, `decimal.py`, `timeit.py` or `unittest.py`; that can shadow the actual library.

Each E-numbered Python block is a separate runnable demonstration. Predict its output, run it, compare against the adjacent expected output, make one modification and explain the outcome. The benchmark has deliberately variable output. All other displayed outputs are expected teaching fixtures, not claims about what has run on your machine. In the guided lab, create only the two scratch scripts specified in section 10. These are not new curriculum-tree files. Use a new directory, avoid overwriting existing data, and remove only your own scratch artifacts after recording evidence. Stop unexpectedly long runs (for these exercises, ten seconds is a conservative manual stop point); do not increase workload blindly.

Learning path: uncached functions → manual memoization → built-in caching → keys → invalidation and resource control → partial application → measurement → guided lab → independent coding → integrated project → assessment and remediation.

## 3. First principles: computing versus remembering

### 3.1 What is a cache?

A cache is a temporary store intended to make future access to something faster. In this lesson the thing stored is the returned value of a function call. **Memoization** is caching a result by the inputs that determine it so that a later equivalent call can reuse the result rather than execute the whole computation. It differs from saving a file for long-term persistence, from buffering a stream, and from a queue of pending work.

Imagine a service receives these requests for a deterministic transformation:

| Request | Input | Correct result | With initially empty cache |
|---:|---:|---:|---|
| 1 | 4 | 16 | Compute and store |
| 2 | 4 | 16 | Retrieve |
| 3 | 5 | 25 | Compute and store |
| 4 | 4 | 16 | Retrieve |

The function must be correct without a cache. A cache is an optional layer around the computation. If the cache is emptied, the correct answer must remain the same, although it may take longer to obtain it. This is a powerful test of whether an optimization preserves semantics.

Terminology:

| Term | Meaning |
|---|---|
| Key | Representation of the call inputs used for lookup |
| Value | Previously returned result stored for a key |
| Hit | A lookup reuses a stored result |
| Miss | No reusable entry for this lookup; the wrapper attempts computation |
| Capacity | Maximum number of retained entries, when bounded |
| Eviction | Removing an entry to make room for others |
| Invalidation | Deliberately making old results unavailable because they should no longer be reused |
| Locality | Tendency to reuse recently accessed keys (temporal locality) |
| Cold cache | No relevant previously stored entries |
| Warm cache | Some relevant results have already been computed |
| Hit ratio | Hits divided by hits plus misses over an observed interval, when the denominator is positive |
| Pure function | Computation whose result is determined by its explicit inputs and which does not create observable external side effects |

A pure function can still allocate objects, take time and raise documented exceptions. For memoization, the returned value must also be safe to reuse: if callers require distinct mutable objects, sharing a cached reference changes the contract.

### 3.2 E01 — Manual dictionary memoization

```python
# E01: independent script
stored = {}


def square(n):
    if n in stored:
        return "hit", stored[n]
    result = n * n
    stored[n] = result
    return "miss", result


for n in (4, 4, 5, 4):
    print(square(n))
print(stored)
```

Expected output:

```text
('miss', 16)
('hit', 16)
('miss', 25)
('hit', 16)
{4: 16, 5: 25}
```

The demonstration returns a diagnostic label so you can see the lookup path. A normal square API would return just the numeric result. `n in stored` checks membership; `if stored.get(n)` would mistake a cached zero or another false-valued result for absence. On a miss the assignment retains a reference to the computed value. The dictionary has no eviction policy or synchronization. It is intentionally small and is not a production recommendation.

Draw the dictionary after every call. Add `0, 0` to the input sequence; the second zero is a hit even though its result is false in a Boolean context. Why? Membership and truthiness answer different questions.

### 3.3 Execution model

```text
caller(arguments)
        |
        v
   cache wrapper ---- construct lookup key
        |
        +--- entry present? --- yes --> return retained value
        |
        no
        v
   execute original function
        |
        +--- raises? ----------- yes --> propagate failure
        |
        no
        v
   retain returned value (if caching enabled)
        |
   evict an older entry if needed
        |
        v
   return value
```

This diagram is a conceptual single-threaded model, not the exact order of internal locking or bookkeeping. A miss does not guarantee a successfully inserted entry: a function may raise, caching may be disabled or another thread may compute concurrently. Calls rejected before reaching the cache do not affect its metrics. Caching a successful `None` return is possible and is not the same as caching an exception.

### 3.4 The `functools` module and a minimal decorator preview

`functools` is a standard library module concerned with callables. A callable is an object that you can invoke using parentheses, such as a function. A higher-order operation accepts or produces a callable. `cache`, `lru_cache` and `partial` are examples. This module also contains tools for comparison, generic dispatch and reducing sequences; those are not the primary scope here.

Python's `@decorator` notation replaces the name of a newly defined function with the result of passing the function to the decorator. For a cache, that result is another callable with lookup behavior around the original function.

### E02 — `cache` without and with decorator syntax

```python
# E02
from functools import cache


def cube(n):
    return n ** 3


memo_cube = cache(cube)


@cache
def square(n):
    return n * n


print(memo_cube(3), memo_cube(3))
print(memo_cube.cache_info())
print(square(4), square(4))
print(square.cache_info())
```

Expected output:

```text
27 27
CacheInfo(hits=1, misses=1, maxsize=None, currsize=1)
16 16
CacheInfo(hits=1, misses=1, maxsize=None, currsize=1)
```

`memo_cube` and `cube` are distinct callables. Calling `cube` directly avoids the cache. `@cache` above `square` is equivalent in effect to defining `square` and then assigning `square = cache(square)`. The body does not run during decoration simply because a wrapper is created. The first actual call computes; the next equivalent call can reuse the result. Cache statistics belong to the wrapper, not to every call to the original function anywhere in the process.

## 4. Choosing and observing caches

### 4.1 `functools.cache`

`cache(function)` wraps a callable with no entry-count bound. It has the same caching policy as `lru_cache(maxsize=None)`. It is available from Python 3.9 onward. You should choose it only when the reachable key space and retained values are known to be sufficiently small for the entire cache lifetime, or when its lifetime is intentionally short and controlled. An arbitrary request ID, a user-provided sentence, or a timestamp as a key may cause sustained growth. Never assume that repeated calls imply repeated keys.

### 4.2 `functools.lru_cache`

A bounded least-recently-used (LRU) cache retains the most recently used keys up to its configured capacity. A successful hit makes that key recently used again. When full, inserting a new distinct result removes the least recently used entry. Recency is based on access, not frequency of all-time access, not insertion order alone, and not clock age. An entry can remain indefinitely if no eviction or invalidation occurs.

| Form | Policy | Appropriate use |
|---|---|---|
| `@lru_cache` | Default `maxsize=128`, `typed=False` | Convenient, but document why default is appropriate |
| `@lru_cache(maxsize=32)` | Retain up to 32 entries | Bounded local reuse |
| `@lru_cache(maxsize=0)` | Do not retain results | Compare with the wrapper present but no storage |
| `@lru_cache(maxsize=None)` | No eviction limit | Known small key domain |
| `@cache` | Unbounded memoization | Same policy as `maxsize=None` |

A capacity of 32 does not mean 32 bytes, 32 KB, or 32 concurrent tasks. It limits the number of stored call-result entries, not memory usage, input size, or time spent computing misses. Validate your configuration rather than relying on incidental handling of inappropriate maxsize values.

### E03 — Trace LRU order

```python
# E03
from functools import lru_cache


@lru_cache(maxsize=2)
def transform(n):
    return n * 10


for n in (1, 2, 1, 3, 2):
    value = transform(n)
    info = transform.cache_info()
    print(n, value, info.hits, info.misses, info.currsize)
```

Expected output:

```text
1 10 0 1 1
2 20 0 2 2
1 10 1 2 2
3 30 1 3 2
2 20 1 4 2
```

Manual trace (oldest/least recent on left):

| Call | Hit or miss | LRU order after call | Evicted |
|---:|---|---|---|
| 1 | Miss | 1 | — |
| 2 | Miss | 1, 2 | — |
| 1 | Hit | 2, 1 | — |
| 3 | Miss | 1, 3 | 2 |
| 2 | Miss | 3, 2 | 1 |

A FIFO cache that never updates recency on a hit would evict 1 when 3 arrives, contrary to this trace. LRU is a heuristic: for a cyclic sequence of three different keys and a capacity of two, all accesses can miss after warm-up. Increasing capacity may help; changing the access pattern or removing the cache may be better.

### 4.3 Observability and management API

| Method/attribute | Interpretation |
|---|---|
| `f.cache_info()` | Snapshot with `hits`, `misses`, `maxsize`, `currsize` |
| `f.cache_parameters()` | A new dictionary reporting `maxsize` and `typed` |
| `f.cache_clear()` | Remove retained entries and reset hit/miss statistics |
| `f.__wrapped__` | Underlying callable, useful for a direct uncached comparison |

The snapshot is not a public list of keys or their eviction order. You can infer the order in a controlled sequential experiment, but should not depend on private implementation state. There is no built-in per-key deletion method, TTL parameter or supported in-place resizing method. Changing the dictionary returned by `cache_parameters()` does not reconfigure the wrapper. To change the size, construct a new wrapper intentionally and manage its ownership and transition. A cache clear is not a security erasure mechanism and does not remove copies of previously returned data held elsewhere.

### E04 — Observe, bypass and clear

```python
# E04
from functools import lru_cache


@lru_cache(maxsize=3, typed=True)
def area(side):
    return side * side


area(2)
area(2)
print(area.cache_info())
options = area.cache_parameters()
options["maxsize"] = 99
print(area.cache_parameters())
print(area.__wrapped__(3))
print(area.cache_info())
area.cache_clear()
print(area.cache_info())
```

Expected output:

```text
CacheInfo(hits=1, misses=1, maxsize=3, currsize=1)
{'maxsize': 3, 'typed': True}
9
CacheInfo(hits=1, misses=1, maxsize=3, currsize=1)
CacheInfo(hits=0, misses=0, maxsize=3, currsize=0)
```

For the simple nonrecursive `area` function the bypass leaves statistics unchanged. For a recursive body that calls its decorated global name, bypassing the outer call may still invoke the cache during recursion; do not generalize this observation to every function. Also, bypassing a wrapper that supplies validation or authorization in a real application can be unsafe. Use the direct underlying callable only in a controlled test when its preconditions are met.

### 4.4 What happens inside?

A useful mental model for an unbounded cache is a hash table indexed by call keys. A typical bounded LRU implementation combines a lookup table with a recency structure so finding an entry, refreshing its recency and removing the oldest entry do not require scanning the entire cache. CPython's optimized wrapper uses C-level implementations; its Python fallback illustrates a dictionary and a circular doubly linked recency list. This is an implementation model, not a guarantee that all Python runtimes use that layout or that every lookup is constant-time. Equality, hashing, lock contention and key construction can be expensive. Module 27 and the DSA stage cover implementation and complexity details more deeply.

The wrapper retains references to arguments and results while an entry exists. If a function takes a large object or returns a large tuple, its retained footprint may be large even for one entry. A cached instance method also includes the instance (`self`) among the inputs, which can extend instance lifetime. Do not assume reference removal immediately releases memory to the operating system. A result may be retained by other references and runtimes differ in reclamation. Explicitly close resources; do not cache live file handles, database connections or response streams as if they were immutable results.

## 5. Keys, hashability and stable interfaces

### 5.1 Hashability does not mean correctness

A hashable object supplies a hash that stays stable over its lifetime and equality semantics consistent with that hash. Equal objects must have equal hashes; unequal objects can share a hash. A hash table resolves collisions using equality rather than treating a hash alone as identity. A tuple is hashable only if its elements are hashable; strings and integers are typical immutable keys. Lists, dictionaries and sets are not hashable. Some mutable custom instances are hashable by identity, but that does not make their internal state safe to memoize. Do not use a hash integer by itself to stand in for the actual full key.

Hashability is a mechanical requirement for a cache that stores keys. A sufficient **semantic key** must additionally include every value that can influence the returned result. For example, `(sample_tuple, threshold, rounding_policy)` may be sufficient for one calculation but insufficient if the function reads a mutable global calibration setting. Think of the function's key as a small data contract, not as a trick to silence an exception.

### E05 — Unhashable input and snapshot conversion

```python
# E05
from functools import cache


@cache
def total(values):
    return sum(values)


try:
    total([1, 2, 3])
except TypeError:
    print("list rejected")
source = [1, 2, 3]
print(total(tuple(source)))
source.append(4)
print(total(tuple(source)))
print(total((1, 2, 3)))
print(total.cache_info().currsize)
```

Expected output:

```text
list rejected
6
10
6
2
```

The list is rejected when building the lookup key, before the function body. Converting the list to a tuple takes a snapshot of its element references, not a deep copy of arbitrary objects. Here the elements are immutable integers; it is suitable. With nested mutable data, tuple conversion alone can still fail hashing or preserve references that can change. Do not sort lists, convert dictionaries to strings or discard fields merely to make them hashable; first decide what equivalence the domain requires. Sorting a token sequence would change meaning when order matters.

### 5.2 Call patterns and `typed`

The caching wrapper works on call arguments; it need not canonicalize arguments using the target function's signature. Equivalent calls according to the function's own parameter rules can occupy distinct cache entries. Keyword argument ordering and whether a default is explicitly passed can matter. For `typed=True`, immediate argument types participate in separation; types of nested elements are not recursively distinguished by that option. With `typed=False`, equal arguments of different types often share entries, but some scalar types and calling patterns can remain separate. Never use `typed=False` as a promise that all numerically equal values share entries. Never use `typed=True` as a replacement for validating data.

### E06 — Immediate argument types and call shapes

```python
# E06
from functools import lru_cache


@lru_cache(maxsize=8, typed=True)
def describe(value):
    return type(value).__name__


print(describe(1), describe(1.0), describe(True))
print(describe.cache_info().currsize)


@lru_cache(maxsize=8)
def add(a, b=2):
    return a + b


print(add(1), add(1, 2), add(a=1, b=2), add(b=2, a=1))
print(add.cache_info().currsize)
```

Expected on the CPython 3.13 teaching environment (the last number is a call-key implementation observation, not a portable requirement):

```text
int float bool
3
3 3 3 3
4
```

If one calculation depends on the type of an element inside a tuple, do not rely on `typed=True` at the outer call. Validate and encode the relevant distinctions explicitly. In general numeric equality can equate `True` and `1`, or `1` and `1.0`. If you intend only integers excluding booleans, `type(value) is int` is a simple deliberately strict contract. The wrapper can otherwise reuse an earlier result before the decorated function body reaches its validation. Put externally visible validation in the public entry point, before calling the private cached calculation.

### 5.3 E07 — Validate and canonicalize before lookup

```python
# E07
from functools import lru_cache


@lru_cache(maxsize=4)
def _scaled(value, scale):
    return value * scale


def scaled(value, scale=2):
    if type(value) is not int or type(scale) is not int:
        raise TypeError("value and scale must be integers")
    if not 0 <= value <= 100 or not 1 <= scale <= 10:
        raise ValueError("value or scale out of range")
    return _scaled(value, scale)


print(scaled(3), scaled(value=3, scale=2), scaled(3, 2))
try:
    scaled(True)
except TypeError:
    print("bool rejected")
print(_scaled.cache_info())
```

Expected output:

```text
6 6 6
bool rejected
CacheInfo(hits=2, misses=1, maxsize=4, currsize=1)
```

The public function performs argument binding and default selection through ordinary Python call semantics, validates the result, and always passes the normalized arguments in a consistent positional pattern to the internal function. The leading underscore communicates that `_scaled` is intended for internal use, not that Python makes it inaccessible. All code paths using it must respect the established preconditions. The caller's invalid value is rejected before cache lookup, even if a related numeric key already exists.

## 6. Invalidation, changing state and correctness hazards

### 6.1 When stale results appear

A cache is stale when its stored result no longer satisfies the current input/output contract. Imagine a configuration changes from multiplier 2 to multiplier 3. A cache keyed only by the original measurement cannot know that the multiplier has changed. An LRU cache may keep the old entry indefinitely; a high hit rate may be evidence of stale answers rather than success.

### E08 — Stale configuration and two remedies

```python
# E08
from functools import lru_cache

settings = {"factor": 2}


@lru_cache(maxsize=4)
def stale(value):
    return value * settings["factor"]


@lru_cache(maxsize=4)
def explicit(value, factor):
    return value * factor


print(stale(10), explicit(10, settings["factor"]))
settings["factor"] = 3
print(stale(10), explicit(10, settings["factor"]))
stale.cache_clear()
print(stale(10))
```

Expected output:

```text
20 20
20 30
30
```

The first line fills two caches. The second line is a logic bug in the first function: the required result is now 30, but it returns 20. The second function explicitly includes the factor and therefore computes a new result when the factor changes. Clearing `stale` after a known configuration update works for this controlled sequential example, but correctness now depends on every mutation path clearing the cache at the right moment. Prefer explicit immutable inputs if practical. A configuration version can be part of a key only when it reliably identifies the corresponding immutable configuration and all dependencies; a version label without a trustworthy mapping is insufficient.

Invalidation is not the same as eviction. Eviction can remove a perfectly valid result for capacity reasons. Invalidation may be necessary even in an almost empty cache. Clearing removes all entries in that wrapper and resets metrics; if you need to record historical hits and misses, take a snapshot before clearing. A concurrent computation already in progress can complicate clearing; the simple APIs do not establish an application-level generation barrier. If different requests must see distinct policy versions, use explicit versioned immutable snapshots and design the update protocol in the later concurrency/architecture modules.

### 6.2 Other reasons not to cache

| Pattern | What breaks | Better approach |
|---|---|---|
| Function writes a log, sends email or charges a payment | Hit suppresses a required side effect; a miss may repeat an effect | Keep effects outside cached computation |
| Function reads current time or random generator | Hit returns older time or repeats a draw | Use an explicit deterministic input/seed only if the specification is deterministic |
| Function reads mutable file, DB or model configuration | Hidden dependency changes | Versioned snapshot or explicit freshness/invalidation policy; often no cache |
| Function returns new list on every call | Cached reference reused by callers | Immutable representation or deliberate fresh copy after retrieval |
| Function returns generator or coroutine | Same consumable object reused; exhausted generator or invalid repeated await | Cache materialized immutable result only when bounded and correct; otherwise no cache |
| Function returns permission or account data | Stale authorization or cross-tenant exposure | Authorize each request; avoid sensitive caching by default |
| Unique request IDs used as keys | Memory growth or eviction churn | Do not cache; choose semantic key when possible |

Do not use memoization as idempotency enforcement. A correct idempotency design for externally visible operations involves durable state, a meaningful request identity, atomicity and retry semantics. Those are not provided by a function cache. Do not cache secrets, credentials, personal records, raw prompts or private model outputs in these labs. Hashing a sensitive value does not automatically anonymize it or make it safe to retain.

### E09 — Mutable result aliasing and an immutable alternative

```python
# E09
from functools import cache


@cache
def bad_tags(kind):
    return [kind, "verified"]


@cache
def immutable_tags(kind):
    return (kind, "verified")


a = bad_tags("event")
a.append("changed")
b = bad_tags("event")
print(a is b, b)
x = list(immutable_tags("event"))
x.append("changed")
print(list(immutable_tags("event")))
```

Expected output:

```text
True ['event', 'verified', 'changed']
['event', 'verified']
```

A cached value is not a factory for fresh instances. The tuple is immutable and contains only strings; callers wanting a mutable list can construct one at the boundary. A tuple containing a list would not provide this guarantee. Copying a large cached result can cancel the performance benefit; explicitly account for that cost. `copy` and weak references are covered later in module 14.

### E10 — Failures and false-valued results

```python
# E10
from functools import lru_cache


@lru_cache(maxsize=4)
def lookup(n):
    if n < 0:
        raise ValueError("negative input")
    if n == 0:
        return None
    return n * 2


for _ in range(2):
    try:
        lookup(-1)
    except ValueError:
        print("rejected")
print(lookup(0), lookup(0))
print(lookup.cache_info())
```

Expected on CPython 3.13:

```text
rejected
rejected
None None
CacheInfo(hits=1, misses=3, maxsize=4, currsize=1)
```

The failures propagate, do not create result entries and are counted as misses in this example. A normal `None` return is cached. If you catch an exception inside a cached function and return `None` to mean a temporary upstream failure, the wrapper sees a successful return and may retain it. Explicitly distinguish a genuinely reusable absence from a retryable failure. The exact internal counter behavior on all kinds of rejected calls is not a substitute for your application error counters. Never swallow unexpected exceptions to manufacture successful cache hits.

### 6.3 Concurrency and process boundaries (awareness)

The documented standard wrappers protect their cache data structures during concurrent updates. They do not promise that exactly one computation runs for a key. Consider this possible timeline:

```text
Thread A: miss(k) -------- compute(k) -------- publish
Thread B:       miss(k) ------- compute(k) -------- return
```

Both may compute because the first result was not yet available. The underlying function must tolerate repeated calls; any shared mutable state it uses needs its own correctness design. No thread scheduling assumptions are needed in this lesson. `cache_clear()` should not be treated as cancelling work or synchronizing all callers. A typical process has its own wrapper state; separate worker processes may have distinct caches even if created from the same code. A fork can initially inherit state, but subsequent changes are not automatically shared. These wrappers do not provide distributed consistency, cross-process coordination or persistence. Single-flight, async-aware caches, locks and shared services are future topics.

## 7. Partial function application

### 7.1 Why bind arguments?

Suppose a parser has two inputs: the text and the numerical base. Many places in your program parse hexadecimal values. You could repeatedly call `int(text, base=16)`, define a named wrapper, or use `partial` to create a callable with a preselected base. Partial application reduces the arguments a caller must ordinarily supply. It does not run the original function at construction, and it does not memoize results.

Conceptual signature in Python 3.13: `partial(func, /, *args, **keywords)`. It returns a callable object. When invoked, pre-bound positional arguments come first, new positional arguments follow, and new keyword arguments extend or override the stored keyword arguments. Ordinary parameter-binding rules of the underlying callable still apply. An invalid combination may be detected only when the resulting callable is invoked. `func` must itself be callable.

### E11 — The roadmap hexadecimal parser

```python
# E11
from functools import partial

hex_to_int = partial(int, base=16)
print(hex_to_int("ff"))
print(hex_to_int("10"))
print(hex_to_int("10", base=2))
print(hex_to_int.func is int)
print(hex_to_int.args)
print(hex_to_int.keywords)
```

Expected output:

```text
255
16
2
True
()
{'base': 16}
```

`ff` is 15×16 + 15 = 255. `10` in hexadecimal means 16; in binary it means 2. The overriding call demonstrates that `partial` does not enforce a fixed base. The object exposes `.func`, `.args`, `.keywords` as inspection attributes. The attributes themselves are read-only, but the stored keyword dictionary and objects referenced by bound arguments may be mutable; do not mutate them in shared application code. If a contract must forbid overriding the base, write a wrapper accepting only `text` that calls `int(text, base=16)` and validates the permitted input. A partial object is not a security control.

### E12 — Position binding, keyword override and duplicate argument error

```python
# E12
from functools import partial


def report(prefix, value, *, suffix="!"):
    return f"{prefix}{value}{suffix}"


alert = partial(report, "ALERT: ", suffix=".")
print(alert(7))
print(alert(7, suffix="?"))
try:
    alert(7, prefix="NEW: ")
except TypeError:
    print("duplicate prefix rejected")
```

Expected output:

```text
ALERT: 7.
ALERT: 7?
duplicate prefix rejected
```

`alert(7, suffix="?")` becomes the equivalent of `report("ALERT: ", 7, suffix="?")`. The attempted `prefix=` supplies a second value for a parameter already filled positionally; the resulting call raises `TypeError`. A bound keyword does not skip an earlier positional parameter. In Python 3.13 you cannot reserve arbitrary positional holes using the later `functools.Placeholder` feature (introduced in 3.14). Use keyword arguments where supported, reorder a function interface deliberately, or use a small wrapper. Avoid relying on features from later versions without checking the environment.

### E13 — Bind a rounding option safely

```python
# E13
from decimal import Decimal, Context, ROUND_HALF_UP, ROUND_HALF_EVEN
from functools import partial


def format_amount(text, *, rounding):
    amount = Decimal(text)
    context = Context(prec=20, rounding=rounding)
    return str(amount.quantize(Decimal("0.01"), context=context))


half_up = partial(format_amount, rounding=ROUND_HALF_UP)
half_even = partial(format_amount, rounding=ROUND_HALF_EVEN)
print(half_up("1.245"), half_even("1.245"))
print(half_up("1.245", rounding=ROUND_HALF_EVEN))
```

Expected output:

```text
1.25 1.24
1.24
```

This example uses the exact decimal string and explicit context introduced in file 04. The two policies intentionally differ at the tie. The example accepts controlled literal inputs only and is not a general monetary validation API. For arbitrary external decimal strings, validate size, syntax, finiteness and range before arithmetic. Partial application chooses a default rounding behavior, not a legally or operationally required policy. The context is created locally, rather than depending on a caller's ambient precision; if caching such formatting, ensure all meaningful representation details and policy inputs are part of the semantic key.

### E14 — Callable arguments and binding mutable references

```python
# E14
from functools import partial


def convert(value, *, factor):
    return value * factor


triple = partial(convert, factor=3)
print(list(map(triple, (1, 2, 3))))


def size(values):
    return len(values)


values = [1]
current_size = partial(size, values)
values.append(2)
print(current_size())
```

Expected output:

```text
[3, 6, 9]
2
```

The first example passes a callable to `map` (a lazy transformation, materialized here over three items). The second shows that partial stores references rather than freezing object state. If you need an immutable snapshot, explicitly construct and validate one before binding. The same concern applies to closures that capture mutable state.

### 7.2 Partial versus alternative function design

| Technique | Prefer when | Limitations |
|---|---|---|
| Ordinary call with explicit parameters | Only a few uses, clarity of policy at each call matters | Repetition if a policy is reused widely |
| Default argument in original function | Domain has a sensible general default | A caller can normally override; mutable defaults are hazardous |
| `partial` | A general callable is repeatedly specialized or passed to a higher-order API | Keyword override, argument-order constraints, captured references |
| Named wrapper | You need a stricter interface, documentation, validation, or nontrivial logic | More code, but often easier to review |
| Closure | A function factory captures local configuration | Captured state must remain well defined |
| `lambda` | Very short local expression | Less suitable for complex or named reusable behavior |

A partial object does not automatically get the original function's `__name__` or docstring in the same way a normal named function does. Use a named wrapper where diagnostic names and public signatures are important. `partialmethod` is a separate tool for method definitions, and `wraps` helps preserve metadata in decorators; module 12 and the object-model modules own those mechanisms. Do not write a custom decorator just to reproduce a built-in caching tool.

## 8. Performance, memory and measurement

### 8.1 A cost model, not a guarantee

Let `C` be the average cost of uncached computation, `H` the cost of a cache hit including key preparation, and `M` the additional cost on a miss including lookup and possible insertion/eviction. Let `p` be the observed hit fraction. In a simplified stationary model:

```text
uncached average cost = C
cached average cost   = p * H + (1 - p) * (C + M)
```

If C = 100 microseconds, H = 5 microseconds, M = 10 microseconds and p = 0.8, then the modeled average is 0.8×5 + 0.2×110 = 26 microseconds, not 5 microseconds. The improvement is approximately 100/26 = 3.85× in this model. With p = 0.02, average becomes 0.02×5 + 0.98×110 = 107.9 microseconds, slower than no cache. These are assumed costs for reasoning, not observed benchmark results. Real costs vary by input size, CPU, runtime, allocation, locality, contention and workload. Revisit module 14 file 05 for measurement fundamentals and module 21 for deeper profiling.

For a nonzero lookup count, `hit_ratio = hits / (hits + misses)`. If there have been no lookups, the ratio is undefined; report it as unavailable rather than 100% or a misleading zero. If metrics are sampled at two times, use differences within the same cache generation; a clear resets counters. A higher hit ratio does not prove lower latency, correct answers, or acceptable memory usage.

### 8.2 Complexity and resource bounds

For a tuple of length `k`, constructing or hashing the tuple may take O(k) work; equality can also inspect elements. For simple fixed-size keys and ordinary hash behavior, table lookup and recency maintenance are typically amortized O(1) at the data-structure level. This is not a worst-case guarantee for arbitrary keys or collisions. Miss computation has its own complexity. A bounded cache with `m` entries retains O(m) entry structures, plus reachable keys and results; if every key and result has a known bounded footprint, a rough upper-bound model is O(m×(key footprint + result footprint + metadata)). An unbounded cache may grow with the number of distinct keys, not merely the current request rate. An actual memory measurement must account for shared references, allocator behavior and process/runtime overhead.

`sys.getsizeof` reports shallow object size, not the entire retained graph. `tracemalloc` can help observe Python allocation behavior; it does not automatically measure all native or process memory. Avoid using `cache_info().currsize` as a byte measurement. For resource-sensitive services set limits on input shape, size, key cardinality and result size as well as entry count. Cache only the smallest representation needed by the caller.

### E15 — Controlled cold/warm/miss workload measurement

```python
# E15: timing values vary by machine; compare counts, not exact times
from functools import lru_cache
from timeit import repeat


def work(n):
    return sum(i * i for i in range(n))


cached = lru_cache(maxsize=8)(work)
requests = (400, 500, 400, 500) * 50


def baseline():
    return sum(work(n) for n in requests)


def cold_batch():
    cached.cache_clear()
    return sum(cached(n) for n in requests)


def warm_batch():
    return sum(cached(n) for n in requests)


expected = baseline()
print(cold_batch() == expected)
print(cached.cache_info())
print(warm_batch() == expected)
print(cached.cache_info())
for label, fn in (("uncached", baseline), ("cold batch", cold_batch),
                  ("warm batch", warm_batch)):
    timings = repeat(fn, number=3, repeat=3)
    print(label, "seconds/batch", min(timings) / 3)
```

Expected deterministic prefix:

```text
True
CacheInfo(hits=198, misses=2, maxsize=8, currsize=2)
True
CacheInfo(hits=398, misses=2, maxsize=8, currsize=2)
```

Three further lines contain the labels and nonnegative elapsed seconds per batch. The cold batch begins empty, then becomes warm within the batch. It is not an all-miss workload. The warm batch uses the two existing keys. `repeat(..., number=3, repeat=3)` collects three timings for three batch invocations each. Dividing the minimum by three estimates the best observed batch duration in this tiny controlled experiment. It includes call and aggregation overhead, and includes clearing in the cold measurement. The default timer is elapsed performance-counter time. `timeit` normally disables garbage collection during timing; this can make its measurements less representative of a real service. The fixture is deliberately small (200 requests, input n≤500); no network, disk or production infrastructure is involved.

Modify the request sequence to use 16 distinct values between 400 and 415 in cyclic order. Predict what an eight-entry cache does before executing. Compare `maxsize=0`, 8 and 16, keeping all other work the same. Record counts and actual timings; check correctness before speed. Do not assert that cached always beats uncached or invent a speed-up. If the measured cache path is slower, explain the workload and overhead rather than removing that result.

## 9. Selecting a design for real engineering work

Ask these questions in order:

1. Is the underlying function correct and its output contract well-defined? If not, repair it first.
2. Is every result-affecting input explicit and stable, including model revision, transform settings, units and rounding? If not, make the dependencies explicit or avoid caching.
3. Is it safe to reuse the returned object without repeating effects or bypassing security checks?
4. Does the expected access pattern have reusable keys? How much computation would a hit save?
5. Can the cache lifetime, key size and result size be bounded? What happens on eviction, configuration change and failure?
6. Can the cache be disabled or cleared and still produce correct outputs? Is the hit ratio, latency and retained resource footprint observable?

| Requirement | Candidate |
|---|---|
| Pure tiny operation, mostly unique calls | No cache |
| Expensive deterministic transform with repeated small keys | Bounded `lru_cache` |
| Exhaustively known small domain, short-lived utility | `cache` may be acceptable |
| Fresh external data at a fixed maximum age | Explicit freshness design; `lru_cache` alone is insufficient |
| Need separate result object for every call | No cache or cache immutable representation and copy deliberately |
| Reuse a policy in callbacks | `partial` or named wrapper |
| Cross-process caching, TTL, durable idempotency | Later architecture; not these wrappers alone |

Do not pick a third-party cache library merely because the standard library is small. If TTL, weighted eviction by estimated bytes, async coordination, or external cache sharing is a real requirement, evaluate a maintained dependency or service against the actual security, correctness and operational needs. It adds supply-chain, configuration and maintenance costs. The core lesson requires no external dependencies. Cache placement should be after validation and authorization, around a narrowly defined pure calculation, not around the entire request handler. Always prefer explicit data contracts to clever key transformations.

## 10. Guided practical lab — bounded feature-summary toolkit

### 10.1 Problem, prerequisites and acceptance contract

**Difficulty:** Intermediate. **Associated concepts:** sections 3–8. **Goal:** implement a reusable feature extractor for synthetic integer sensor readings. This is a small example of a deterministic preprocessing utility, not an ML model or production sensor service. You will normalize input, cache a pure calculation, and use partial application to select a rounding policy. The learner needs functions, tuple/list operations, strict type and range validation, integer division, and the minimal unittest bridge described in §1. Python 3.13 and the standard library suffice.

A feature is a calculated property of an input record. Here the output consists of sample count, number of readings strictly above a threshold, and a scaled arithmetic mean. Scaled integers avoid rounding ambiguity across systems and keep values small. The unit is arbitrary synthetic sensor units, not a physical measurement claim. For a nonnegative sum `s`, count `n`, integer scale `q` and policy `floor`, scaled mean = `(s*q)//n`. For `half_up`, divide `s*q` by `n` to obtain quotient and remainder; add one to the quotient if twice the remainder is at least `n`. The second formula is valid for the chosen nonnegative domain, not for every signed rounding convention.

| Input | Contract |
|---|---|
| `samples` | Exact built-in list or tuple containing 1–64 exact integers, each 0–1000 inclusive; no bool |
| `threshold` | Exact integer 0–1000 inclusive; count uses strictly greater than |
| `scale` | Exact integer in {1, 10, 100} |
| `rounding` | Exact string `floor` or `half_up` |
| Return | Immutable tuple `(count, above_threshold, scaled_mean)` of three integers |
| Cache | At most 4 entries; key contains immutable ordered sample tuple and all three policy values |
| Invalid input | `TypeError` for type violations, `ValueError` for invalid length, range or supported value; no cache changes |
| Lifecycle | Explicit clear at test/batch boundaries; no persisted or private data |

Input constraints are lesson-specific resource and semantic decisions, not universal standards. The four-entry size is chosen to make eviction easy to observe. No concurrent mutation of the input list or policy is supported; callers own the input and must not modify it during the synchronous call. A snapshot conversion protects against later changes, not concurrent unsynchronized mutation. No network, filesystem data, real sensors or external effects are needed. Restrict each experimental batch to at most 1,000 calls, use only synthetic inputs, and stop a run that exceeds the small manual time budget. Unexpected exceptions propagate; do not retry or fabricate feature values. No persistent state needs rollback; clear the cache before a new run.

Functional requirements:

- Validate external inputs before reaching the cache, including bool rejection and bounds.
- Preserve order in the sample tuple even though these particular aggregates are permutation-invariant. Canonicalization by sorting is an optional independently justified design, not assumed here.
- Use one consistent argument shape when invoking the cache; list and tuple with equal integer contents have one key under the chosen policy.
- Return the same correct mathematical output for cold, warm, cleared and evicted cases.
- Include threshold, scale and rounding in the key; expose cache metrics and a clear function without exposing mutable cache internals.
- Use a partial callable for a commonly requested configuration. Document that it is a convenience, not enforcement.

### 10.2 Architecture and decomposition

```text
synthetic readings + explicit policy
             |
             v
 public summarize(...)  -- reject invalid inputs
             |
       immutable snapshot
             |
             v
 _calculate(tuple, threshold, scale, rounding)
        bounded cache (four entries)
             |
       pure integer calculation on miss
             |
             v
        immutable feature tuple

 cache_status() -> snapshot of wrapper statistics
 reset_cache()  -> invalidate all entries and reset counters
 make_summary = partial(summarize, selected policy)
```

Keep the pure computation separate from validation and lifecycle control. Metrics are returned as a named tuple by the library; they do not contain raw sample keys. The underscore function is internal and assumes prevalidated inputs. Tests call public functions, apart from clearly identified white-box checks of configuration if needed. The caller owns the configuration, while the utility owns its local cache. This is a functional utility, not a framework requiring classes, dependency injection containers or databases.

### 10.3 G01 — Complete reference implementation

Create a new scratch script named `feature_cache.py` (not a curriculum file). Read the code first, then type it yourself. Run `python feature_cache.py`.

```python
# G01: feature_cache.py
from functools import lru_cache, partial


def _require_integer(value, name, low, high):
    if type(value) is not int:
        raise TypeError(f"{name} must be an integer")
    if not low <= value <= high:
        raise ValueError(f"{name} outside permitted range")


@lru_cache(maxsize=4)
def _calculate(samples, threshold, scale, rounding):
    count = len(samples)
    above = sum(1 for value in samples if value > threshold)
    quotient, remainder = divmod(sum(samples) * scale, count)
    if rounding == "half_up" and 2 * remainder >= count:
        quotient += 1
    return count, above, quotient


def summarize(samples, *, threshold=10, scale=1, rounding="floor"):
    """Return (count, strictly-above count, scaled mean) for validated data."""
    if type(samples) is not list and type(samples) is not tuple:
        raise TypeError("samples must be a list or tuple")
    if not 1 <= len(samples) <= 64:
        raise ValueError("samples length outside permitted range")
    _require_integer(threshold, "threshold", 0, 1000)
    _require_integer(scale, "scale", 1, 100)
    if scale not in (1, 10, 100):
        raise ValueError("unsupported scale")
    if type(rounding) is not str:
        raise TypeError("rounding must be a string")
    if rounding not in ("floor", "half_up"):
        raise ValueError("unsupported rounding")
    for value in samples:
        _require_integer(value, "sample", 0, 1000)
    return _calculate(tuple(samples), threshold, scale, rounding)


def cache_status():
    return _calculate.cache_info()


def reset_cache():
    _calculate.cache_clear()


def main():
    reset_cache()
    rounded = partial(summarize, threshold=10, scale=1, rounding="half_up")
    values = [10, 11]
    print(summarize(values))
    print(summarize(tuple(values)))
    print(rounded(values))
    print(rounded(values, threshold=11))
    print(cache_status())
    reset_cache()
    print(cache_status())


if __name__ == "__main__":
    main()
```

Expected output:

```text
(2, 1, 10)
(2, 1, 10)
(2, 1, 11)
(2, 0, 11)
CacheInfo(hits=1, misses=3, maxsize=4, currsize=3)
CacheInfo(hits=0, misses=0, maxsize=4, currsize=0)
```

### 10.4 Walkthrough and numerical trace

For `[10, 11]`, count is 2, threshold 10 yields one strictly greater reading, sum is 21. With scale 1, division gives quotient 10 and remainder 1. `floor` retains 10. `half_up` adds 1 because `2×1 >= 2`. With threshold 11 no reading is strictly above; the scaled mean remains 11. With scale 10, division of 210 by 2 gives 105 exactly. That integer represents 10.5 units at one decimal place, not 105 physical sensor units.

| Operation | Canonical key (shown symbolically) | Result | Hit/miss |
|---|---|---|---|
| `summarize([10,11])` | ((10,11),10,1,floor) | (2,1,10) | Miss |
| `summarize((10,11))` | Same | (2,1,10) | Hit |
| `rounded([10,11])` | ((10,11),10,1,half_up) | (2,1,11) | Miss |
| `rounded([10,11], threshold=11)` | ((10,11),11,1,half_up) | (2,0,11) | Miss |

`_require_integer` performs type validation before numerical comparison. This rejects booleans, floats and arbitrary custom objects rather than invoking user-defined comparisons or hashing. The samples length is checked before walking elements. The tuple conversion snapshots the current order; the cached result contains only immutable integers. The computation scans the tuple for count above threshold and for sum, so a miss is O(n) for sample length n; with the stated small integer domain those arithmetic operations have bounded operand size. Validation and key preparation on a hit still require O(n) work. For this inexpensive feature calculation the cache may be slower than computing directly; the lab demonstrates correctness and observability, not a promised optimization. For m=4, retained sample elements are at most 4×64 references in the cached tuples, plus key/result/metadata and other referenced objects. This is a structural bound, not a measured number of bytes.

Invariants (properties that should always hold): `1 <= count <= 64`, `0 <= above <= count`, `0 <= scaled_mean <= 1000*scale`, cache size at most four, invalid input does not alter cache metrics, and changing cache state cannot change the result for the same valid input and policy.

### 10.5 G02 — Automated tests

Create `test_feature_cache.py` beside the first scratch script. The test class is a minimal use of `unittest`: each `test_` method is a test case; `setUp` clears state before a case and `tearDown` clears it afterward, including ordinary test failures. The framework's `assertEqual` and `assertRaises` are test methods, not Python's optional `assert` statement. The public validation uses explicit exceptions and must work under optimization. Detailed test architecture is owned by modules 09 and 20.

```python
# G02: test_feature_cache.py
import unittest
from functools import partial
from feature_cache import summarize, cache_status, reset_cache


class FeatureCacheTests(unittest.TestCase):
    def setUp(self):
        reset_cache()

    def tearDown(self):
        reset_cache()

    def test_normal_and_canonical_key(self):
        self.assertEqual(summarize([10, 11]), (2, 1, 10))
        self.assertEqual(summarize((10, 11), threshold=10), (2, 1, 10))
        self.assertEqual((cache_status().hits, cache_status().misses,
                          cache_status().currsize), (1, 1, 1))

    def test_rounding_and_scale_are_key_parts(self):
        self.assertEqual(summarize([10, 11]), (2, 1, 10))
        self.assertEqual(summarize([10, 11], rounding="half_up"), (2, 1, 11))
        self.assertEqual(summarize([10, 11], scale=10), (2, 1, 105))
        self.assertEqual(cache_status().misses, 3)

    def test_threshold_is_key_part(self):
        self.assertEqual(summarize([10, 11], threshold=10), (2, 1, 10))
        self.assertEqual(summarize([10, 11], threshold=11), (2, 0, 10))
        self.assertEqual(cache_status().misses, 2)

    def test_boundary_values(self):
        self.assertEqual(summarize([0], threshold=0), (1, 0, 0))
        self.assertEqual(summarize([1000] * 64, threshold=999, scale=100),
                         (64, 64, 100000))
        self.assertEqual(summarize([1, 0, 0], rounding="half_up"), (3, 0, 0))
        self.assertEqual(summarize([1, 1, 0], rounding="half_up"), (3, 0, 1))

    def test_invalid_types_before_lookup(self):
        summarize([1])
        before = cache_status()
        for invalid in ([True], [1.0], [None], [[1]], "1", {1}):
            with self.subTest(value=invalid):
                with self.assertRaises(TypeError):
                    summarize(invalid)
        for kwargs in ({"threshold": True}, {"scale": 1.0}, {"rounding": 1}):
            with self.assertRaises(TypeError):
                summarize([1], **kwargs)
        self.assertEqual(cache_status(), before)

    def test_invalid_values_before_lookup(self):
        before = cache_status()
        for invalid in ([], [0] * 65, [-1], [1001]):
            with self.assertRaises(ValueError):
                summarize(invalid)
        for kwargs in ({"threshold": -1}, {"threshold": 1001}, {"scale": 2},
                       {"scale": 0}, {"scale": 101}, {"rounding": "nearest"}):
            with self.assertRaises(ValueError):
                summarize([1], **kwargs)
        self.assertEqual(cache_status(), before)

    def test_snapshot_and_immutable_result(self):
        data = [10, 11]
        result = summarize(data)
        data.append(12)
        self.assertEqual(summarize(data), (3, 2, 11))
        self.assertEqual(result, (2, 1, 10))
        self.assertEqual(summarize([10, 11]), result)
        self.assertIs(type(result), tuple)
        self.assertTrue(all(type(item) is int for item in result))

    def test_lru_eviction_and_recency(self):
        for n in (1, 2, 3, 4, 1, 5):
            self.assertEqual(summarize([n]), (1, 0, n))
        self.assertEqual((cache_status().hits, cache_status().misses,
                          cache_status().currsize), (1, 5, 4))
        summarize([1])  # Still present, refreshed before 5 arrived.
        summarize([2])  # Evicted when 5 arrived.
        self.assertEqual((cache_status().hits, cache_status().misses,
                          cache_status().currsize), (2, 6, 4))

    def test_clear_and_recompute(self):
        self.assertEqual(summarize([7]), (1, 0, 7))
        summarize([7])
        reset_cache()
        self.assertEqual(tuple(cache_status()), (0, 0, 4, 0))
        self.assertEqual(summarize([7]), (1, 0, 7))
        self.assertEqual(tuple(cache_status()), (0, 1, 4, 1))

    def test_partial_binding_and_override(self):
        rounded = partial(summarize, threshold=10, rounding="half_up")
        self.assertEqual(rounded([10, 11]), (2, 1, 11))
        self.assertEqual(rounded([10, 11], rounding="floor"), (2, 1, 10))
        self.assertEqual(rounded([10, 11], threshold=11), (2, 0, 11))


if __name__ == "__main__":
    unittest.main()
```

Execute `python -m unittest -v test_feature_cache` and `python -O -m unittest -v test_feature_cache`. Expect ten test methods to run and pass in each mode. Times, traceback paths and test formatting may differ. If a test fails, preserve the failure output; do not delete it to obtain green results. Read the first failing assertion, reproduce the smallest case, trace the normalized key and the policy, repair the code, and rerun both suites. Use test subcases to distinguish individual invalid inputs.

### 10.6 Guided tasks, acceptance and evidence

1. Reproduce the example and draw the cache trace on paper. Confirm expected metrics after each call, not just the final result.
2. Call the same valid input using different public call syntax. Explain the single canonical internal call pattern and why the list is safe only after validation and tuple conversion.
3. Change one policy at a time and hand-calculate the new expected result. Add tests for ties just below, at, and above one-half. Ensure threshold equality is excluded from the above count.
4. Fill the cache beyond four entries; explain why the most recent hit refreshes recency. Repeat after clearing and compare mathematical outputs.
5. In a separate scratch copy, deliberately change `value > threshold` to `value >= threshold`. Predict which test fails before running. Restore the original and rerun the unchanged test suite. Try a second deliberate defect by replacing `maxsize=4` with `maxsize=None`; observe why capacity and eviction tests matter.
6. Independently implement an alternative no-cache function using a simple loop and exact integer or Fraction arithmetic. Compare the outputs on a bounded set of cases. Do not copy `_calculate` or use it as the expected-value oracle. A test comparing a function with itself cannot establish independent correctness.

Hints (use in order): first draw the key and output separately; second compute quotient/remainder; third use the boundary `2*remainder >= count` for this nonnegative domain; finally compare the manual trace to the metrics. The lab implementation above is guided, but modifications and oracle are learner-owned.

**Deliverables:** two scratch scripts, recorded interpreter/version and commands, manual trace, actual stdout and test results for normal and optimized execution, at least two new tests, a record of deliberate defect detection/restoration and an independent oracle comparison. Record any failing or unavailable check as such. All original requirements must pass; no unauthorized external IO or resource consumption is acceptable. Cleanup: clear caches at the end of tests, close any evidence file you opened, preserve a redacted transcript, remove your own scratch directory only if it contains no unrelated material. If a run is interrupted, start a new interpreter for a cold cache. Mastery requires explaining the calculation, choosing a key, predicting misses and independently writing/repairing the code, not copying the reference.

## 11. Independent programming exercises (solutions withheld)

Complete the following in the order shown. The common exercise contract is Python 3.13, standard library only, synthetic inputs, local scratch scripts, no network or paid services, at most 1,000 function calls per run, and no uncontrolled allocation. Each exercise uses explicit validation before any cached call. Use exact built-in types unless otherwise specified; reject booleans wherever integers are required. Stop unexpected prolonged execution, investigate rather than increasing limits, and clear or discard each wrapper after testing. Preserve code and evidence before deleting your own temporary files. Each exercise requires a handwritten trace, normal and failure tests, observed outputs and a brief design explanation. Do not consult a complete AI-generated solution before attempting it. Hints are graduated; use only when blocked.

### Exercise A — Bounded repeated calculation

**Difficulty:** Beginner. **Purpose:** establish cache metrics and clearing. **Prerequisites:** sections 3–5, integer arithmetic and basic unittest. **Problem:** implement a function `triangle(n)` that returns the sum of integers from 1 to n inclusive for exact integer `0 <= n <= 1000`, with a bounded cache of three entries. The public function must reject wrong types with `TypeError` and out-of-range values with `ValueError` before lookup; expose a metrics snapshot and reset function. Return only an integer. Cache the result of the pure calculation, not the user's input validation.

**Fixture:** after reset, call `triangle` with 3, 5, 3, 0, 7, 5. Expected outputs: 6, 15, 6, 0, 28, 15. Expected final cache metrics: one hit, five misses, current size three. Trace the order and identify the eviction at each insertion beyond capacity. Then reset; confirm the result for 3 is still 6 but the first subsequent valid call misses.

**Decomposition:** implement the calculation and test without cache, write the input boundary, add the wrapper, inspect metrics and verify capacity. **Hints:** (1) a running sum suffices; (2) `n*(n+1)//2` provides a separate expected-value calculation; (3) use the LRU order table in section 4. **Required tests:** n=0, 1, 1000, -1, 1001, `True`, `"3"`, and a repeated zero. Invalid input must leave metrics unchanged. Add one test that detects disabled eviction. **Cost:** a loop costs O(n) per miss; an arithmetic formula is O(1) in a fixed-size-integer model (Python integers are arbitrary precision). Explain whether a real application should bother caching the closed-form formula. **Deliverables and acceptance:** working implementation, all tests, trace, evidence of reset and invalid rejection, and a defensible answer to whether this cache is useful. No external resources to close; clear the cache and scratch state when done.

### Exercise B — Explicit configuration and canonical keys

**Difficulty:** Intermediate. **Purpose:** fix a stale configuration bug and avoid duplicate keys for equivalent call syntax. **Prerequisites:** sections 5–6, string methods, dictionaries and function parameters. **Problem:** create `normalize_label(text, *, mode="lower")` for ASCII alphabetic text of length 1–32, accepting modes `lower` and `upper`. The function returns the case-converted string. Reject wrong types with `TypeError`, invalid syntax or unsupported mode with `ValueError`. Use an eight-entry cache. Different modes must have separate keys even when their results happen to be equal; identical text and mode must reuse entries regardless of public keyword ordering. Do not capture a mutable global mode inside the cached computation.

**Fixture:** call with `"Error"`, default; `"Error"`, upper; `text="Error", mode="lower"`; `mode="upper", text="Error"`. Expected values `error`, `ERROR`, `error`, `ERROR`; two hits, two misses, size two. Change the mode used by your caller configuration without changing cached state; the new output must obey the explicit policy. After eight distinct entries, verify the least recently used key is removed on the ninth.

**Decomposition:** define a pure transformation; validate exact strings and bounds; define a canonical private interface; build tests before adding caching. **Hints:** (1) Python strings expose `isascii()` and `isalpha()`; (2) put the explicit mode in the key; (3) call a private cached function positionally. **Required tests:** smallest and longest label, empty label, digit-containing and non-ASCII labels, boolean, wrong-type mode, unsupported mode; invalid input after a warm cache; equivalent public calls; a deliberately omitted mode in the key detected by a regression test. **Resource trade-off:** string key construction and case conversion are both linear in length; explain why this small transformation may not benefit from memoization even when it is correct. **Deliverables:** code, failure traces, test results and comparison of explicit key versus clear-on-change policies. Do not persist user labels or real identifiers; synthetic data only. Clear after tests.

### Exercise C — Partial application and a strict policy wrapper

**Difficulty:** Intermediate. **Purpose:** distinguish convenience from a mandatory interface. **Prerequisites:** section 7 and numeric lesson 04. **Problem:** implement `scale_value(value, *, factor, rounding)` for exact integers `0 <= value <= 1000`, factor in {2, 3, 5}, rounding in {`floor`, `half_up`}; compute `value * factor / 2` rounded to an integer under the requested policy. The type/range contract matches the guided lab style. Build a partial callable binding `factor=3`, `rounding="half_up"`, then a separate strict wrapper accepting only `value` with the same policy. Do not use a cache initially. Explain how you could combine this with a cache if the computation became expensive.

**Fixture:** for value 3 the half-up specialization returns 5, while overriding its rounding to floor returns 4. For value 4, both return 6. The strict wrapper must reject `rounding="floor"` supplied by the caller (`TypeError` due to its signature). **Decomposition:** implement arithmetic and validation, construct the partial, trace its merged call, design the strict named wrapper. **Hints:** (1) use integer quotient and remainder; (2) a partial's stored keywords can be overridden; (3) a wrapper with a single parameter has a narrower contract. **Required tests:** 0, 1, 3, 1000, out-of-range values, bool, unsupported factor and rounding, duplicate/missing arguments, override versus strict rejection. Inspect `.func`, `.args` and `.keywords` without modifying them. **Trade-off:** partial retains its bound references, so bind only small immutable options. **Deliverables:** code, expected/observed comparison, tests and explanation of why a partial is not an authorization mechanism. No resource handle or cache needs cleanup unless you choose the optional caching variant; discard callables after tests.

### Exercise D — Cache sizing with a reproducible workload

**Difficulty:** Intermediate to advanced. **Purpose:** decide whether optimization is justified by observed behavior. **Prerequisites:** sections 4 and 8, file 05 elapsed measurement and file 13 statistical summaries. **Problem:** use a deterministic computation `sum(i*i for i in range(n))`, with validated exact integers `0 <= n <= 500`, and compare wrappers with capacities 0, 2, 4, and 8 on two workloads. Use 20 repetitions of `(100, 200)` (40 calls) and 10 repetitions of `(100, 200, 300, 400)` (40 calls). Compare each result sequence against a direct uncached implementation or exact sum-of-squares formula. Clear before each workload and keep separate metric snapshots. Produce a small table of hits, misses, size, hit ratio and observed elapsed batch time; no charts or external packages required.

**Expected checkpoints:** capacity zero has 40 misses for each workload and stores nothing. For capacity two on the first workload, 2 misses and 38 hits; on the second, 40 misses and zero hits. For capacity four on the second, 4 misses and 36 hits. Predict every remaining configuration yourself. **Hints:** (1) write the key cycle; (2) count first occurrences and check whether the reuse distance exceeds capacity; (3) use `perf_counter_ns()` differences or a small `timeit.repeat` experiment with fresh-cache setup specified. **Tests:** empty workload (undefined hit ratio), single repeated key, capacity boundaries, invalid key, and clearing between batches. An invalid capacity is rejected by your experiment's own interface. Compare counts exactly; treat timings as observations and report the machine and measurement method. **Constraints:** no more than 500 function calls per measured run, no uncontrolled `autorange`, no external IO. **Deliverables:** table, code, actual timings, analysis of memory/capacity trade-offs and selection rationale. If repeated computation is inexpensive or the workload rarely repeats, justify no-cache. A claimed speedup without a valid output check is not accepted.

## 12. Integrated independent mini-project — version-aware deterministic feature transformation

This is a lesson-sized implementation challenge, not a replacement for `../Projects/01-standard-library-file-and-time-toolkit.md` and not a new curriculum repository. Do it after finishing the independent exercises. **Difficulty:** advanced within this lesson's scope. **Estimated time:** 60–90 minutes, not a deadline. **Goal:** build a reusable transform and use memoization responsibly in a small synthetic batch-processing workflow. It models the need to avoid stale feature values when preprocessing policy changes. No actual model, training data, API or deployment is required.

### 12.1 Problem and interface

Your batch receives short synthetic text tokens from two policy revisions. Policy A preserves letter case and policy B lowercases it. Each token must contain 1–24 ASCII letters; the revision is exactly `A` or `B`. The transform returns `(normalized_token, vowel_count)`, where vowel count is case-insensitive over ASCII `a,e,i,o,u`. Both tuple elements are immutable. Validate exact types and allowed values before lookup. Unknown revision is a `ValueError`; wrong type is a `TypeError`. Reuse the same key when token and revision are identical, even if public call patterns differ. Do not merge different revisions, even if a particular token's outputs are equal. Use a capacity of three entries and expose reset and metrics. Provide partial callables preselecting each policy; document keyword override and expose a strict wrapper only if the caller contract requires enforcement.

Process a bounded list of up to 100 records, each a two-element tuple `(token, revision)`. Choose a fail-fast policy: reject an invalid record or malformed batch, do not publish a completed report for that batch, and clear the cache in a documented cleanup step on failure. Valid preceding calls may have updated the cache temporarily; clearing is not a general transaction rollback, and no other side effects are permitted in this lab. Validate the outer container type and length before processing; no generator or arbitrary iterator input is required. The report may hold results in a list because the input is explicitly bounded. Include counts and final metrics before successful cleanup, but no raw cache-key introspection. The output list is caller-owned, while its result tuples are immutable.

### 12.2 Fixture and measurable acceptance

Input records in arrival order:

```text
("AI", "A")
("AI", "B")
("AI", "A")
("Data", "B")
("Edge", "A")
("AI", "B")
```

Expected outputs:

```text
("AI", 2)
("ai", 2)
("AI", 2)
("data", 2)
("Edge", 2)
("ai", 2)
```

For capacity three, starting from empty: hits=1, misses=5, currsize=3. After clearing, counts and size return to zero. Prove which key is evicted by the arrival of `("Edge", "A")`. An invalid token `"A1"` and unsupported revision `"C"` must fail with the documented error; a batch containing either must not return a misleading complete report. Add a test that inserts a wrong-type input after warming an equivalent-looking key. Include all boundary lengths, equal output across revisions, changed policy, evicted keys, and a zero-record batch (valid empty report with no lookups).

### 12.3 Design, implementation and verification steps

- Write the data contract and manual fixture first; choose public validation, pure transform, private cache, specialization and batch ownership as separate responsibilities.
- Implement the pure transform without caching; verify normalized text and case-insensitive vowel count by direct hand calculation and an independent plain-loop oracle.
- Add bounded caching and a normalized key shape. Verify all result sequences with cache disabled, cold and warm. Keep mathematical/semantic tests separate from hit-count tests.
- Add the partial callables and test overrides intentionally. Use the existing unit-testing bridge, not a full application framework.
- Define cleanup ownership. A batch run owns its temporary cache state in this exercise; clear at the start and end in a `finally` block, after collecting a successful metrics snapshot. There are no concurrent batches. Do not catch every exception and claim success.
- Add tests for eviction, policy changes, invalid input, failure cleanup and max input size. Introduce a deliberate error that ignores policy in the key or removes the entry bound in a scratch copy. Confirm tests fail and restore.
- Record expected versus actual outputs, metrics, input limits, interpreter and test commands. Document the decision to cache or not cache for a real version of this inexpensive transform. Measure no performance claim unless you actually run a comparable workload.

**Non-functional requirements:** readable functions, no third-party code, no persistent state or network access, no real user data, predictable explicit validation, bounded key and report sizes, no credentials or raw sensitive logs. Complexity: O(L) work per token for validation and normalization (L≤24), O(B×L) across B≤100 records, plus cache bookkeeping; output collection scales with B and the three-entry cache retains a bounded number of small entries. The cache is not shared across processes and does not guarantee exactly-once work. No cloud or GPU expense is justified.

**Deliverables:** learner-owned scratch implementation and tests, one-page architecture/decision note, trace, actual normal/optimized test transcript, independent oracle results, deliberate-defect evidence, and cleanup check. Acceptance requires all fixture results and metrics, all mandatory negative tests, no failure publishing a complete report, and independent explanation of keys, policy and lifecycle. This project does not establish distributed-cache, security or production-system readiness. Do not create additional permanent curriculum folders. The full module project later integrates several standard library utilities as needed.

## 13. Troubleshooting and systematic debugging

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `TypeError: unhashable type: 'list'` | Decorated function received a list | Inspect the boundary contract; validate elements and form an immutable snapshot when appropriate |
| Wrong result after policy change | Hidden global or external dependency | Reproduce with identical explicit arguments and changed state; include policy snapshot or design invalidation |
| Repeated calls unexpectedly miss | Call pattern, keyword order, distinct types, eviction, clearing | Compare normalized arguments; trace `cache_info` before/after; reduce to a fixed fixture |
| Repeated calls unexpectedly hit | Key omits semantic distinction or equal keys merge | Check explicit type and domain validation; avoid relying on `typed=False` or nested `typed=True` |
| Return list changes after another caller uses it | Shared mutable cached value | Use immutable result, deliberate copy or no cache |
| Memory keeps increasing | Unbounded distinct keys, large retained arguments/results, other references | Inspect `currsize` and allocation behavior separately; bound entries and data sizes |
| `cache_clear()` appears not to erase all data | Other references or in-flight computations remain | Clarify ownership and lifecycle; do not equate clearing with secure deletion or concurrency barrier |
| Cache reports many hits but slower execution | Lookup/validation/copy cost exceeds computation saved | Compare equal workloads and correctness; measure without caching; remove unnecessary optimization |
| `partial` unexpectedly uses another option | Later keyword overrides bound default | Trace argument merging; use strict named wrapper if policy is mandatory |
| `partial` call raises multiple-values error | Positional argument already fills a named parameter | Inspect the underlying signature; bind consistent positional prefix or use keywords |
| Import fails or behaves strangely | Scratch file shadows `functools` | Inspect `functools.__file__`, rename only your scratch file, start a fresh interpreter |
| Test passes alone but fails in suite | Warm cache leaked between cases | Reset in setup/teardown; verify tests in isolation and full suite |
| Cached generator stops yielding on second request | Same consumed iterator returned | Avoid caching the iterator; if justified, cache a bounded immutable collection instead |

Debugging workflow: write the expected mathematical result without the cache, capture a minimal input, reset wrapper state, replay a short call sequence and compare outputs plus counter deltas. Determine whether the defect lies in input binding, validation, key semantics, underlying computation, shared output state or invalidation. Do not begin by increasing `maxsize`. Repair the smallest responsible component; add a regression test before running the whole suite in normal and optimized modes. Keep evidence of the original failure and the correction. If a case depends on runtime scheduling or platform implementation, record that limitation rather than hiding it behind a fixed expected output.

## 14. Real-world engineering applications and trade-offs

| Domain | Plausible local use | Correctness and architecture boundary |
|---|---|---|
| Software/backend engineering | Pure lookup or transformation of a small stable configuration | Validate and authorize separately; do not cache request handlers with mutable effects |
| Data engineering | Repeated conversion of bounded category codes with a versioned schema | Include schema/version and preserve meaningful text distinctions; watch input cardinality |
| DevOps/SRE | Repeated conversion of static severity names into internal codes | Do not cache current health status as though static; record cache counters separately from service errors |
| ML engineering | Deterministic feature transform of a small immutable tuple | Include transform/model revision and parameters; avoid unbounded per-example caching; measure cost |
| MLOps | Stable parsing of explicit experiment configuration | Do not reuse results across different model/dataset versions; keep provenance and reproducibility |
| GenAI/LLM applications | Reusable deterministic local preprocessing rules | A token count depends on the tokenizer/model revision and input; don't retain private prompts; do not claim API-cost savings without workload measurements |
| Agent engineering | Binding a known formatting option for a tool adapter | `partial` is not a permission barrier; tool side effects must still run only under authorized control |
| AI infrastructure | Local caching of small pure computations on a hot path | Per-process memory multiplication, concurrency, invalidation, latency and throughput need dedicated measurement |

Example architecture at awareness level:

```text
request -> authentication/authorization (when needed)
        -> parse and validate input
        -> select immutable versioned policy
        -> deterministic computation (optional local bounded cache)
        -> form response / perform separately controlled side effects
```

Caching tokens, embeddings, model outputs or retrieval results across users raises additional issues of identity, access scope, freshness, retention and cost. A local `lru_cache` does not solve those issues. It is suitable only for a narrow pure computation whose result may safely be shared inside its trust boundary. A high-dimensional vector or long prompt may have substantial memory cost; an entry count does not control tensor/device memory or remote costs. Later AI infrastructure and system design lessons own those decisions. Do not call a paid LLM endpoint in this module. Use small synthetic inputs and measure locally.

Compatibility: `lru_cache` first appeared in Python 3.2; `typed` in 3.3; direct decorator use without parentheses in 3.8; `cache` and `cache_parameters` in 3.9. `partial` is supported throughout the Python 3.13 baseline; `Placeholder` is not available in the 3.13 baseline. This lesson's executable examples require no 3.14 APIs. Language/library contracts are more portable than implementation-specific call-key shapes, internal layouts and measured performance. Test supported interpreter versions and platforms before claiming compatibility. Record the exact runtime; do not assume a newly released Python version is automatically the target.

## 15. AI-assisted coding verification and independent review

If an AI tool suggests adding a cache, review it as a code change, not as proof of optimization. Before accepting it, write a contract and tests independent of the AI's implementation. Ask what values influence the result and what side effects occur. Verify each key part, maxsize policy, retained object and validation path. Check for changed function semantics, skipped effects, stale state and unauthorized data retention. A decorator added on top of an entire external boundary can silently bypass validation or authorization on hits. Inspect whether a cached result is mutable, whether the function calls a clock or random generator, and whether it reads ambient numeric context, configuration or environment variables.

Do not accept benchmark claims without actual measurements from an equivalent workload. Look for tests that were removed, expected values adjusted to match a defective implementation, excessive mocking of the actual cache, or tests only checking hit counts while ignoring output correctness. Re-run an independent oracle. Verify the unchanged tests fail for a deliberately wrong rounding policy, missing threshold distinction, unbounded capacity or incorrect recency assumption. Use a temporary copy and restore the correct code. Do not modify previously approved files or delete actual tests. Avoid loading unreviewed external repositories or running suggested shell commands that change the environment. All work here can be reproduced offline with the standard library.

No-AI defence: close the reference implementation and recreate a small cached function with explicit validation and a partial specialization. Explain every argument and result type, trace five calls, then repair a deliberately stale dependency from first principles. You should be able to explain why the cache is optional to correctness, why a cached mutable object is risky, and why your tests are sensitive to the most important defects. If you cannot, return to the relevant concept and repeat independently rather than asking AI to generate another implementation.

## 16. Knowledge assessment, mastery and remediation

Attempt these without consulting the answer text or an AI. These questions test understanding rather than memorization. No complete independent solutions are supplied. For code and calculation questions, show your reasoning and execute your own test after predicting the outcome.

| ID | Question |
|---|---|
| Q01 | Define function-result caching and memoization. What is not being cached by `partial`? |
| Q02 | Explain a cache hit, miss, eviction and invalidation using one example each. |
| Q03 | Why should a correct pure function have the same result with caching disabled? |
| Q04 | What does `@cache` do that `@lru_cache(maxsize=4)` does not? When might each be appropriate? |
| Q05 | What happens for `maxsize=0`, `maxsize=None` and default maxsize? |
| Q06 | Trace LRU state and counters for 1,2,3,1,4,2 with capacity three. Which entries leave? |
| Q07 | What are the four fields of `cache_info()`? What happens after clear? |
| Q08 | Can editing `cache_parameters()` resize the actual cache? Explain. |
| Q09 | What does `__wrapped__` refer to, and why can bypassing validation be unsafe? |
| Q10 | Which keys among `1`, `(1,2)`, `[1,2]`, `(1,[2])` are hashable? Why? |
| Q11 | Explain the difference between a hash collision and equal keys. Why not use just `hash(data)` as a key? |
| Q12 | Does `typed=True` recursively separate types within tuples? Explain the direct argument rule. |
| Q13 | Why might `f(1)`, `f(1,2)` and `f(a=1,b=2)` occupy different entries when b defaults to 2? |
| Q14 | Design a public validation boundary that rejects booleans before cache lookup. Why validate first? |
| Q15 | Given a function using a global multiplier, demonstrate stale results and two ways to address them. |
| Q16 | Why does LRU not impose a maximum age? What would a freshness requirement need? |
| Q17 | Explain the shared mutable-result problem and a suitable immutable representation. |
| Q18 | Distinguish a successful cached `None` from a raised exception. How can swallowing errors cause stale failure results? |
| Q19 | Why is a coherent thread-safe cache not a guarantee of exactly-once computation? |
| Q20 | Why are an entry-count bound and a byte bound different? Name two other sources of memory retention. |
| Q21 | With C=50, H=5, M=10 microseconds and p=0.5, compute modeled cached cost and compare to uncached. |
| Q22 | Why might a warm benchmark fail to represent a production workload? What needs controlling? |
| Q23 | Explain `partial(int, base=16)("ff")` and predict the result of a base-2 override with `"10"`. |
| Q24 | Given a prefix bound positionally and a new `prefix=` keyword, predict the result or error. |
| Q25 | Does partial binding copy a mutable list? How would you make a safe immutable snapshot of a list of integers? |
| Q26 | Compare partial, closure and a named wrapper for a mandatory rounding policy. |
| Q27 | Give a valid AI preprocessing cache key and explain versioning and privacy constraints. |
| Q28 | Design a regression test that detects an omitted rounding policy or threshold in a cached transform. |

### Mastery gate (lesson-level proposed criteria)

| Competency | Evidence required | Pass condition |
|---|---|---|
| Conceptual reasoning | Written answers to Q01–Q28 and five-minute teach-back | At least 24 correct, with all key safety questions Q10, Q12, Q14–Q20, Q25, Q26 correct after remediation |
| API usage | Fresh script demonstrating cache, lru_cache, metrics, reset and partial | All expected results and state transitions explained |
| Guided lab | Actual test transcript normal and optimized, added tests and manual trace | All required tests pass; no weakened tests; rejection leaves state unchanged |
| Independent implementation | Exercises A–D and mini-project | All required input/output, bounds, failure and cleanup criteria demonstrated |
| Independent verification | Separate oracle and deliberate defect detection | Outputs agree across tested cases; unchanged tests detect defects and pass after restoration |
| Performance literacy | Equal-workload timing and metrics table | Correct results, reproducible procedure, no unsupported universal speed claim |
| AI defence | No-AI rewrite and explanation | Can implement, trace and debug key behavior without copying |

These are lesson-design thresholds, subject to actual stage/module completion rules. Do not mark learner mastery merely because the file exists, the guided reference runs, or you have read all sections. If a safety or correctness requirement fails, the gate is not passed even if the aggregate score is high. Revisit sections 3–5 for key and eviction errors; section 6 for state/invalidation/aliasing; section 7 for call binding; section 8 for measurement; section 10 for validation and testing. Reproduce a smaller example, repair the issue and retest the original and regression cases. Attempt a fresh variant after one day and again after one week to test retention. Record unresolved competencies as pending or blocked, not passed.

### Evidence record (fill with actual observations)

| Field | Your recorded evidence |
|---|---|
| Date / interpreter / exact version / OS | Pending learner execution |
| Scratch scripts and input fixtures | Pending |
| Run and test commands | Pending |
| Expected outputs and actual outputs | Pending |
| Cache states and calculation traces | Pending |
| Normal/optimized unit tests and independent oracle | Pending |
| Deliberate defect and restoration test results | Pending |
| Performance method, units, observed timings and caveats | Pending |
| Safety checks, input limits and cleanup | Pending |
| AI assistance used and independent modifications | Pending |
| Unresolved limitations, remediation and re-test | Pending |
| Mastery status | Not assessed |

## 17. Summary and curriculum handoff

Use caching to remove repeated computation only when a result can safely be reused. The key represents all meaningful input, not only hashable syntax. Use a public validation boundary, bounded keys and values, an appropriate entry limit, explicit invalidation or versioned policy, and independent tests. `cache` has no eviction bound; `lru_cache` selects recent entries and offers metrics and clearing, not TTL, persistence, exactly-once computation or a byte limit. `partial` creates a callable with pre-bound arguments; keyword defaults can be overridden and bound references remain references. Neither caching nor partial application should obscure an application's required side effects or security checks.

Continue only after you can independently explain the design choices and complete the evidence gate. The next scheduled topic is [06-bisect-heapq-and-sorted-collection-utilities.md](06-bisect-heapq-and-sorted-collection-utilities.md), category 39/88, module 07/26; it builds on collection selection and introduces efficient ordered operations. The subsequent `itertools` and `operator` lessons extend callable and iteration composition. The dedicated modules 12, 16, 19, 21 and 27 develop decorators, library design, concurrency, profiling and runtime mechanisms. The later DSA stage owns formal heap, binary search and dynamic-programming algorithms. The module project uses caching or partial application only if its actual requirements justify them. This is curriculum navigation, not an assertion that those files have already been written or that you have completed them.
