# 12.02 — Generator Expressions and Memory Trade-offs

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C03-Object-Oriented and Advanced Python Programming  
**Module:** 12-Iterators-Generators-Decorators-and-Context-Managers  
**Subcategory:** SC01-Iteration-Generators-and-Lazy-Pipelines  
**Level:** Foundation → intermediate → applied engineering  
**Estimated study time:** 3–5 hours, including independent practice (adjust to evidence).  
**Reference environment:** Python 3.13; standard library only.

## 1. Purpose and learning outcomes

In 12.01 you learned that an iterator remembers its progress and a generator function can produce one value at a time. This lesson develops the concise expression form of a generator and the engineering reasoning required to decide whether laziness is useful. A compact expression is not automatically a faster program or a memory-efficient architecture.

Imagine a preprocessing service that receives a million numerical records and needs only the sum of their transformed values. Building another million-element list before summing is unnecessary if the service can transform one item, update a running total and discard the intermediate item. But if the application must return all transformed records, randomly index them or repeatedly inspect them, a materialized collection may be a better contract.

After completing this lesson you should be able to independently:

- Write and read generator expressions containing transformation, selection and nested iteration.
- Distinguish list comprehensions, generator expressions, generator functions and materializing consumers.
- Predict evaluation order, side-effect timing, name binding, errors and exhaustion.
- Derive time and space complexity using explicit source, intermediate, consumer and output assumptions.
- Compare full-work timing and peak traced memory for equivalent workloads at increasing input sizes.
- Detect hidden eager allocation, retained sources, unbounded consumers and buffering risks.
- Implement an incremental aggregate and a bounded batching workflow; test normal, boundary, invalid and failure cases.
- Choose and defend an eager or lazy interface for software, data and AI engineering without relying on AI-generated code.

## 2. Prerequisites, dependencies and scope

| Prior learning | Required skill | Admission diagnostic / remediation |
|---|---|---|
| M02 core types and object semantics | Lists, references, mutation, numbers | Explain why `b = a` does not copy a list; review M02.11, .20, .21. |
| M03 control flow | `for`, `range`, conditions, `any`, `all` | Trace a loop selecting even integers; review M03.03, .04, .06. |
| M04 functions and scope | Calls, return, side effects, captured names | Explain a function that prints and returns a value; review M04.06, .11, .13. |
| M05 collection processing | List comprehensions, Big-O | Translate `[x*x for x in range(5)]` into a loop and state its storage growth; review M05.03, .05. |
| M06 exceptions and resources | Specific exceptions, `try/finally`, `with` | Explain why a file should stay open while consumed; review M06.03–.05. |
| M07 streaming | Line-oriented data and bounded input | Explain why `readlines()` differs from file iteration; review M07.10. |
| M08/M09 basics | Script execution, tests | Run a script and an independent `unittest` check. |
| M11 contracts | `Iterable[T]`, `Iterator[T]`, static vs runtime validation | Explain why a typed input can still contain an invalid runtime value. |
| 12.01 | Protocol, `yield`, `next`, single-pass exhaustion | Consume one value of a generator, then predict the remainder and second traversal. |

If any diagnostic fails, revisit the owning lesson and repeat it before the associated exercise. No mastery is implied by the existence of earlier files. The Module 12 admission diagnostic also requires reading a UTF-8 file inside `with` and explaining a closure; those are used later for resource management and decorators.

**Scope boundary:** synchronous generator expressions and local memory/latency trade-offs. 12.03 owns delegation, richer generator lifecycle and multi-stage composition; 12.08 owns detailed exception propagation and deterministic generator cleanup; 12.04–.07 own decorators and context managers. M14 owns the broader `itertools` toolkit, M19 owns asynchronous and parallel processing, M21 owns formal performance engineering, and M27 owns CPython internals. This lesson uses a small bounded batching API and basic measurement tools without teaching those entire modules.

## 3. Study method, environment and safety

Predict → implement → execute → compare expected and actual results → deliberately break one assumption → test and repair → independently defend. Type the demonstrations yourself before changing them. Do the independent exercises before reading their hints.

Use a supported Python 3.13 patch release in an authorized local learning workspace. Confirm the interpreter with:

```bash
python --version
python -c "import sys; print(sys.implementation.name); print(sys.executable)"
```

Substitute `python3` or Windows `py -3.13` if needed. Use your existing isolated environment from M08. All demonstrations use the standard library; no package installation, GPU, API key, paid service, network access or administrative permission is needed. Save one fenced Python demonstration at a time as `demo.py` in a disposable learning directory, then run `python demo.py`. All Python blocks are standalone unless the text explicitly says otherwise. Use normal mode, not `-O`; assertions are checks in controlled examples, not validation of untrusted data.

**Resource limits:** synthetic integers and short strings only. The measured workloads use at most 20,000 inputs and at most 50 repetitions per timing sample (five samples per method); do not enlarge them for this lesson. The batch example uses at most 128 items per batch and at most 10,000 input records (the source-limit rejection test uses exactly one additional item). All other examples use small finite sources. Do not feed infinite iterators or production files into `list`, `sum`, `sorted` or the exercises. Use a 10-second timeout per local demonstration if your tooling supports one; otherwise interrupt an unexpectedly long run with Ctrl+C. Lower the workload if your device is constrained and record the change. Do not compare unequal workloads. Temporary synthetic files are created within an automatically cleaned temporary directory. Save only sanitized evidence, never real logs, credentials or personal data. Avoid executing unknown AI-generated commands, modifying system files or removing directories you did not create.

## 4. First principles: eager versus lazy evaluation

| Term | Meaning in this lesson |
|---|---|
| Source | The iterable supplying input values. |
| Producer | The code that supplies the next result. |
| Consumer | Code that requests or processes results. |
| Eager evaluation | Compute the result collection before returning it to the caller. |
| Lazy evaluation | Delay some work until results are requested. |
| Materialization | Construct an in-memory collection of produced values. |
| Exhaustion | The iterator has no further results; later `next` calls signal termination. |
| Buffer | Temporarily retained items waiting to be processed. |
| Peak memory | Largest simultaneous memory usage during a defined interval; define what is measured. |
| Throughput | Completed items per unit time. |
| First-result latency | Time from starting an operation until the first usable result. |
| Working set | Data/state that must remain available while processing. |

A list comprehension is like preparing an entire tray of meals before serving any. A generator expression is like preparing each meal when requested. The latter may still need a stocked refrigerator (the source) and storage for completed orders (the consumer). The whole system matters.

```text
Eager:
source -> transform all -> [result 0, result 1, ...] -> consume
                           ^ retained result collection
Lazy:
consumer -- request --> generator -- request --> source
consumer <-- value ---- generator <-- item ----- source
           (repeat only as needed)
```

Both are synchronous here. A generator is not a background worker, a thread, an asynchronous task or a cache. In ordinary single-threaded code the caller performs generator work during consumption.

## 5. Syntax and equivalent loop

A generator expression consists of an output expression followed by one or more `for` clauses and optional filters, usually enclosed in parentheses. A list comprehension uses square brackets and builds a list. The filter selects inputs; the expression transforms selected inputs.

```python
values = [2, 3, 4, 5]
eager = [x * x for x in values if x % 2 == 0]
lazy = (x * x for x in values if x % 2 == 0)
print(eager)
print(next(lazy))
print(list(lazy))
print(list(lazy))
```

Expected output:

```text
[4, 16]
4
[16]
[]
```

The list already contains both results. The generator has a cursor over the source and computes the first eligible square when asked. Calling `list(lazy)` consumes what remains; it does not restart or clone the generator.

The following generator function illustrates the same value sequence for an ordinary iterable. It is a conceptual equivalent, not a literal compiler rewrite: generator-expression construction obtains the leftmost iterator immediately, while a generator function body is deferred until consumption.

```python
from collections.abc import Iterable, Iterator


def even_squares(values: Iterable[int]) -> Iterator[int]:
    for value in values:
        if value % 2 == 0:
            yield value * value


print(list(even_squares([2, 3, 4, 5])))
print(sum(x * x for x in range(5)))
print(sum((x * x for x in range(5)), 10))
```

Expected output: `[4, 16]`, `30`, `40` on separate lines. When the generator expression is the sole argument of a call, its surrounding parentheses can be omitted. When other arguments are present, enclose it explicitly. `(1, 2)` is a tuple; `(x for x in range(2))` is a generator object, not a tuple comprehension. Use `tuple(x for x in range(2))` if you actually need a tuple.

### 5.1 Filters, conditional expressions and nested clauses

A filter can change the number of output values; a conditional output expression can preserve one result per input. Multiple `for` clauses follow ordinary nested-loop order, left to right. Later iterable expressions may depend on earlier loop variables.

```python
print(list(x for x in range(4) if x % 2 == 0))
print(list(x if x % 2 == 0 else -x for x in range(4)))
print(list((row, col) for row in range(3) for col in range(row)))
```

Expected output:

```text
[0, 2]
[0, -1, 2, -3]
[(1, 0), (2, 0), (2, 1)]
```

The nested expression first takes `row = 0` and finds no columns, then produces one pair for row 1 and two for row 2. If the same inner iterator object is reused rather than a fresh iterable per row, it may already be exhausted. Prefer a named generator function if validation, multiple branches, error handling or complicated nesting makes the expression difficult to review.

### 5.2 Selecting the right abstraction

| Abstraction | Work timing | Repeatability / random access | Typical use |
|---|---|---|---|
| List comprehension | Eager | Repeatable traversal; indexable | Small reusable transformed datasets |
| Generator expression | Deferred except initial iterable/iterator | One pass; not indexable | Concise transform/filter consumed once |
| Generator function | Body begins on first advancement | Fresh call creates a new generator, but source may itself be one-shot | Multi-step production logic |
| Ordinary loop | Executes as reached | Depends on source and output | Explicit aggregate, metrics or validation |
| `range` | Compact representation of integer progression | Repeatable; indexable | Finite arithmetic sequence |

`range` is an iterable sequence, not a generator. A list iterator and generator both satisfy the iterator contract but can retain different state. A generator expression is useful for expressing a transformation, not simply for replacing parentheses or making every interface lazy.

## 6. Evaluation timing: what really happens

The leftmost iterable expression is evaluated at generator-expression creation, and its iterator is obtained then. Other iterable expressions, filters and the output expression are evaluated as iteration advances. A call to a generator function used as the leftmost source still creates a generator without running its body; obtaining that generator's iterator does not advance it.

```python

def source() -> list[int]:
    print('source evaluated')
    return [1, 2, 3]


def keep(x: int) -> bool:
    print('filter', x)
    return x % 2 == 0


def transform(x: int) -> int:
    print('transform', x)
    return x * 10


print('create')
g = (transform(x) for x in source() if keep(x))
print('request')
print(next(g))
print('rest', list(g))
```

Expected output:

```text
create
source evaluated
request
filter 1
filter 2
transform 2
20
filter 3
rest []
```

Trace the state before execution:

| Step | Source position | Action | Output |
|---|---|---|---|
| Creation | Before first item | Call `source`, obtain iterator | No transformed result |
| First request | Item 1 | Filter rejects | None yet |
| Same request | Item 2 | Filter accepts; transform | 20; suspend |
| Consume remainder | Item 3 | Filter rejects | None |
| Source exhausted | End | Terminate | Empty remaining list |

A single request can examine many inputs. Lazy processing is not necessarily constant latency per result. A filter with no matches might consume the entire source before reporting exhaustion.

### 6.1 Immediate and deferred failures

```python
try:
    g = (x for x in None)  # Intentional invalid iterable; runtime demo.
except TypeError:
    print('creation failed')

values = (10 // x for x in [2, 0, 5])
print(next(values))
try:
    next(values)
except ZeroDivisionError:
    print('consumption failed')
print(next(values, 'END'))
```

Expected output: `creation failed`, `5`, `consumption failed`, `END` on separate lines. The first failure occurs when obtaining an iterator. The second occurs in the deferred output expression. The uncaught exception terminates that generator; catching it outside does not resume at the next element. The `None` example is intentionally invalid for a static checker and is not a passing typed fixture. Detailed error recovery and generator cleanup belong to 12.08. For production processing, specify whether failures abort or are handled per record before yielding a result.

### 6.2 Later clauses and captured names

```python

def inner(row: int) -> range:
    print('inner', row)
    return range(row)


pairs = ((row, col) for row in range(2) for col in inner(row))
print('created')
print(next(pairs))
print(list(pairs))

factor = 2
source = [1, 2]
scaled = (x * factor for x in source)
source = [99]  # Rebind name; original list iterator remains.
factor = 10    # Deferred expression uses current binding.
print(list(scaled))
```

Expected output:

```text
created
inner 0
inner 1
(1, 0)
[]
[10, 20]
```

The original source iterator is captured, not a frozen copy of the original elements. Other names referenced by the deferred expression are resolved when used. At module scope this includes global name lookup; inside a function, captured local variables may be accessed through closure bindings. The comprehension's iteration variable is scoped to the comprehension, not leaked to the enclosing scope in Python 3. Do not insert `yield` or `yield from` into the implicitly defined generator-expression scope; use a named generator function for explicit yielding. Prefer a generator function with explicit arguments when a configuration value must be stable over the iterator's lifetime. Arguments capture object references, not deep copies; mutable configuration still needs an ownership policy.

```python
from collections.abc import Iterator


def scale(values: list[int], factor: int) -> Iterator[int]:
    return (x * factor for x in values)


factor = 2
g = scale([1, 2], factor)
factor = 10
print(list(g))
```

Expected output: `[2, 4]`. The function binds its own `factor` argument before returning the expression. The caller's rebinding is independent. Do not mutate an underlying collection while traversing it unless its documented iterator behavior and your contract explicitly allow that change.

## 7. Consumers and exhaustion

An iterable interface does not promise multiple traversals, a known length, random indexing or an immutable snapshot. A consumer decides how far it will advance the source and how much it retains.

| Consumer | Consumption | Retained result/state |
|---|---|---|
| `next(it, default)` | At most one yielded result | Single result/default; upstream may scan multiple inputs |
| `any(it)` | Until truthy element or exhaustion | Boolean; short-circuit |
| `all(it)` | Until falsy element or exhaustion | Boolean; short-circuit |
| `sum(it, start)` | Full finite input normally | Running aggregate; size depends on type/value |
| `min(it, default=...)`, `max(...)` | Full finite input normally | Best candidate; default for empty iterable |
| `list(it)`, `tuple(it)` | Full finite input normally | All yielded references |
| `sorted(it)` | Full input before returning | New sorted list; sorting working memory |
| `itertools.islice(it, k)` | At most k yielded items if consumed fully | Iterator itself; caller controls retention |

Errors can interrupt any of these operations. `any([])` is false, `all([])` is true and `sum([])` is zero by default. Empty `min`/`max` without a default raises `ValueError`. Do not use `None` as an exhaustion marker if `None` is a legitimate data value; use a distinct sentinel or handle `StopIteration`.

```python

def check(x: int) -> bool:
    print('checked', x)
    return x >= 3


values = (check(x) for x in range(5))
print('found', any(values))
print('remaining', list(values))
```

Expected output:

```text
checked 0
checked 1
checked 2
checked 3
found True
checked 4
remaining [True]
```

Short-circuiting saved one predicate evaluation until the next consumer requested it. An eager `[check(x) for x in range(5)]` would evaluate all five before `any` started. A generator can make side effects happen only partially; do not rely on consuming a generator to perform mandatory actions unless full consumption and failure handling are explicitly part of the contract.

### 7.1 A two-pass bug

```python
values = (x * x for x in range(4))
print(sum(values))
print(sum(values))
# Independent fresh sources for repeatable computation:
print(sum(x * x for x in range(4)))
print(sum(x * x for x in range(4)))
```

Expected output: `14`, `0`, `14`, `14`. The second zero is not evidence of an empty original dataset. For mean, do not compute `sum(values) / len(list(values))` on a generator; use one running count and total, or deliberately materialize a bounded collection if multiple passes are essential. A source factory must actually open or construct a fresh valid source; returning the same consumed iterator is not a factory contract.

## 8. Reasoning about time and space

Let N be the number of source items, M the number that pass a filter (0 ≤ M ≤ N), K the number of source items actually examined before stopping, and B a positive batch size. Assume fixed-size input/output records, constant-cost predicate and transformation, bounded source state, a fixed number of processing stages, and constant-size accumulator state. These are modeling assumptions, not universal properties of Python objects. In particular Python integers have arbitrary precision; their representation and arithmetic can grow with value size. For the bounded integer examples the fixed-size model is a useful approximation.

For a full scan, all N inputs require a filter decision and M accepted inputs require transformation. With constant costs, full work is O(N) for either approach. Eager materialization uses O(M) additional result references and potentially O(M) new value objects; lazy generation uses O(1) intermediate state under the assumptions. Source and final output storage must be accounted for separately.

| Workload | Time | Extra working/result storage (excluding source) |
|---|---|---|
| Eager filtered list, then sum | O(N) | O(M) |
| Lazy filtered expression, then sum | O(N) | O(1), under bounded accumulator assumption |
| Lazy expression, `any` short-circuits after K examined inputs | O(K) | O(1) |
| Lazy expression, convert to list | O(N) | O(M) |
| Lazy expression, sort accepted items | O(N + M log M) worst-case under constant comparison costs | O(M) overall, including output |
| Batch processing, no retained batches | O(N) plus batch processing cost | O(B), if each item bounded |
| Nested triangular traversal, all pairs for `row in range(N)` and `col in range(row)` | O(N²) | O(1) lazy intermediate state; O(N²) if materialized |

A generator expression's construction has bounded local overhead for a simple `range` source; if the leftmost expression itself creates a huge list, construction includes that cost. First-result latency is often lower for lazy evaluation but can be as high as a full scan when the first matching item is late. If all results are consumed, generator suspension/resumption overhead may increase runtime. List comprehensions can benefit from interpreter optimizations and may be faster for some full workloads. Time, memory, latency and maintainability are different metrics.

### 8.1 A simple memory accounting model

```text
peak live application data (conceptual, not an RSS equation)
  = simultaneously live source data
  + live producer state and intermediates
  + live consumer buffers and accumulated output
  + other live application data
```

Peak is the maximum over time, not necessarily the sum of each component's separate peak. Shared objects should not be counted twice. A list holds references, not necessarily deep copies of elements. A generator holds references to its iterator and any needed state; a compact generator object can keep a large source alive.

```text
name g --> generator --> list iterator --> source list --> record objects
                                 (source may remain reachable)
consumer --> output list --> produced records (another retained collection)
```

This is a reference diagram for ordinary list-based traversal, not a guaranteed private CPython memory layout. A generator over an existing list may save a second result list, but it cannot undo memory already used to hold the source. A consumer that collects all outputs still needs storage proportional to the output size. A dictionary of unique keys can grow with cardinality, a string accumulator can grow with output length, and a batch of a few enormous records can still consume excessive memory.

### 8.2 Hidden materialization and retained state

```python
from itertools import islice

source = [x * x for x in range(1000)]
stream = (x + 1 for x in source)
print(list(islice(stream, 3)))
print(len(source))
print(len(list(stream)))
```

Expected output: `[1, 2, 5]`, `1000`, `997`. The first three results are bounded, but the source was already materialized. The final `list` materializes the rest. Contrast with `(x*x + 1 for x in range(1000))`, consumed without collecting it. `islice` limits yielded items, not necessarily underlying input scans; with a selective filter there may be substantial work before a single result. For infinite or untrusted streams a yield limit alone cannot guarantee a time limit. Define source-side limits, deadlines where appropriate, record-size constraints and resource ownership.

Other common traps: `list(...)` inside a generator function before its first yield, sorting, global deduplication sets, appending batches to a results list, and duplicating a stream via `itertools.tee` where one consumer lags behind another (buffering can grow). More detailed iterator utilities and profiling belong to M14 and M21.

## 9. Guided experiment A — measure peak traced allocations

**Purpose:** compare equivalent computations at N = 1,000, 5,000 and 20,000. Difficulty: intermediate. Prerequisites: §5–8, function calls and integer arithmetic. Use a fresh normal-mode Python 3.13 process, standard library only, with no unrelated tracing session. Do not run in a long-lived notebook with shared tracing state.

`tracemalloc.start()` begins tracing Python allocations; `get_traced_memory()` returns current and peak traced bytes; `stop()` ends tracing. This does not measure all process resident memory (RSS), native allocations, device/GPU memory or memory allocated before tracing. `sys.getsizeof` alone measures shallow object size, not the whole reachable object graph. We measure the workload from source construction through consumption and return of a scalar, with each case isolated in its own tracing interval. The helper returns a result plus peak; use `finally` to stop tracing even when a workload raises.

```python
from collections.abc import Callable
import tracemalloc


def eager_total(n: int) -> int:
    return sum([x * x for x in range(n)])


def lazy_total(n: int) -> int:
    return sum(x * x for x in range(n))


def measure_peak(work: Callable[[int], int], n: int) -> tuple[int, int]:
    if tracemalloc.is_tracing():
        raise RuntimeError('use a fresh process without active tracing')
    tracemalloc.start()
    try:
        result = work(n)
        _, peak = tracemalloc.get_traced_memory()
        return result, peak
    finally:
        tracemalloc.stop()


for n in (1000, 5000, 20000):
    expected = (n - 1) * n * (2 * n - 1) // 6
    eager, eager_peak = measure_peak(eager_total, n)
    lazy, lazy_peak = measure_peak(lazy_total, n)
    assert eager == lazy == expected
    print(f'N={n} total={expected} eager={eager_peak} B lazy={lazy_peak} B')
```

Expected invariant totals are **332833500**, **41654167500**, **2666466670000**, respectively. Byte counts vary with interpreter, platform and build; do not expect exact matches or put a machine-specific byte threshold into a portable correctness test. Typically the eager case grows substantially with N while the lazy case remains far smaller for these bounded numerical inputs. If observed measurements differ, preserve them, recheck the interval and assumptions, and investigate rather than changing results to fit theory.

Why the formula? The sum of squares from 0 through N−1 is `(N−1)N(2N−1)/6`. It is an independent mathematical oracle rather than using one implementation as the sole correctness reference. For N=3 the explicit sum is 0+1+4=5, and the formula gives 2×3×5/6=5.

**Guided workflow:** predict the trend, run, record N/result/peak bytes for both cases, repeat in a fresh process, compute the ratio of eager peak to lazy peak (only when denominator is positive), and explain the difference. Do not retain each transformed list for inspection; doing so changes the workload. Convert bytes to KiB by dividing by 1024, if desired. Do not infer actual system memory capacity from these measurements.

| N | Eager peak bytes (your observation) | Lazy peak bytes | Eager/lazy ratio | Equal result? |
|---:|---:|---:|---:|---|
| 1,000 | | | | |
| 5,000 | | | | |
| 20,000 | | | | |

**Acceptance:** all three totals equal the oracle, tracing stops on completion, scope and environment are recorded, trend is explained without claiming a universal byte count. For a failure-path variation, replace the workload with a function raising `ValueError`, catch it outside the helper and verify `tracemalloc.is_tracing()` is false afterward. Do not submit just a screenshot; include commands, raw output, and your interpretation.

## 10. Guided experiment B — challenge the memory claim

**Purpose:** demonstrate retained source and output costs using the same scalar result. Difficulty: intermediate. Prerequisites: experiment A. Use the same environment, bounds and cleanup rules. Each case transforms 10,000 integers; do not increase that value.

```python
from collections.abc import Callable
import tracemalloc


def from_range(n: int) -> int:
    return sum(x * x for x in range(n))


def retained_source(n: int) -> int:
    source = list(range(n))
    return sum(x * x for x in source)


def materialized_output(n: int) -> int:
    return sum(list(x * x for x in range(n)))


def peak(work: Callable[[int], int], n: int) -> tuple[int, int]:
    if tracemalloc.is_tracing():
        raise RuntimeError('run in a fresh process')
    tracemalloc.start()
    try:
        result = work(n)
        return result, tracemalloc.get_traced_memory()[1]
    finally:
        tracemalloc.stop()


n = 10000
expected = (n - 1) * n * (2 * n - 1) // 6
for work in (from_range, retained_source, materialized_output):
    result, used = peak(work, n)
    assert result == expected
    print(work.__name__, result, used)
```

Expected scalar for all three cases: `333283335000`. Expect the latter two to retain much more traced memory than the first in typical CPython runs. This is a prediction, not a portable fixed threshold. In the second case the list is built **after** tracing begins, so the source storage is included. If it were created before tracing, the measurement would miss its prior allocations. In the third case output materialization occurs inside the interval. No comparison should quietly exclude source construction from just one case.

**Guided activities:** draw reference diagrams for each workload; identify the point of peak retention; compare the recorded bytes, then explain why the source and output are part of the application-level memory budget. Test N=0 as a variation; all methods should return zero. Record the changed input and raw output. Acceptance: all totals equal the independent oracle, both counterexamples are explained, and no claim is made about native or GPU memory.

## 11. Guided experiment C — measure equivalent full work and first-result work

**Purpose:** distinguish speed, latency and memory. Difficulty: intermediate. Use separate timing runs from `tracemalloc` because allocation tracing changes execution overhead. The `timeit.repeat` API runs a callable `number` times for each of `repeat` samples and returns elapsed seconds for each sample. By default it temporarily disables cyclic garbage collection while timing (reference counting in CPython is a separate mechanism). Timing outcomes therefore describe this test setup, not a universal production service.

```python
from collections.abc import Callable
from statistics import median
from timeit import repeat

N = 10000
NUMBER = 50
REPEAT = 5


def eager() -> int:
    return sum([x * x for x in range(N)])


def lazy() -> int:
    return sum(x * x for x in range(N))


def eager_first() -> int:
    return [x * x for x in range(N)][0]


def lazy_first() -> int:
    return next(x * x for x in range(N))


def report(name: str, work: Callable[[], int]) -> None:
    samples = repeat(work, number=NUMBER, repeat=REPEAT)
    per_call_us = [s * 1_000_000 / NUMBER for s in samples]
    print(name, 'samples_us=', [round(s, 2) for s in per_call_us],
          'min_us=', round(min(per_call_us), 2),
          'median_us=', round(median(per_call_us), 2))


assert eager() == lazy() == 333283335000
assert eager_first() == lazy_first() == 0
for name, work in (('eager_full', eager), ('lazy_full', lazy),
                   ('eager_first', eager_first), ('lazy_first', lazy_first)):
    report(name, work)
```

Expected output format: four named lines, each with five per-call timings and minimum/median in microseconds. Actual timings are machine-dependent. Every invocation creates fresh inputs, performs the intended operation and returns the result; reusing a previously exhausted generator would yield an invalid comparison. Full-work cases return the same sum. First-result cases return the same first square, but the eager version computes all squares to do so; the extra work is intentional for a first-result comparison, not a full-work comparison.

A minimum is a useful estimate of the least observed interference; a median describes the center of this small sample. Report both and the samples rather than claiming statistical significance. Do not compare first-result timings with full-total timings as though they solve the same task. Repeat if necessary in a fresh process, avoid heavy background work and record environment and configuration. If N changes, adjust the oracle and repeat both methods with the same N. Do not infer production throughput or tail latency from a microbenchmark. For actual systems, incorporate realistic I/O, concurrency, allocation profiles and service-level objectives in M21 and later disciplines.

**Acceptance:** four correctly labeled timing groups, equivalent outputs verified, fresh inputs on each call, no tracing during timing, both best and median reported, and an explanation of why memory savings do not guarantee faster total runtime. No fixed timing threshold is required.

## 12. Guided implementation — one-pass preprocessing and aggregation

### 12.1 Requirements and contract

A synthetic ML preprocessing step receives signed integer readings. Ignore negative readings, square each nonnegative reading, and report the accepted count and sum of squared readings. This is a toy arithmetic transform, not a claim that squaring is a suitable feature-engineering method in real ML models. Inputs are finite, at most 10,000 readings, each an exact Python integer in [-1000, 1000]; reject bool and nonintegers with `TypeError`, out-of-range values with `ValueError`. A raw boundary must enforce source finiteness and size; do not accept an arbitrary infinite source. The iterator is consumed once, in order, with no mutation of the source data by this function. Failure aborts processing and returns no aggregate; the input cursor may already have advanced and is not rolled back. A caller supplying an iterator owns its lifetime. No classes or third-party dependencies are necessary.

Why not compute count and sum in separate traversals? A generator is single-pass. Why not collect all accepted squares? The result requires only two scalar aggregates. Separate validation and transformation from aggregation so each contract can be tested independently.

```text
finite source -> checked readings -> nonnegative squares -> (count, total)
                     |                     |                    |
                 errors propagate       yield one         retain two totals
```

### 12.2 Implement and trace

```python
from collections.abc import Iterable, Iterator


def checked_readings(values: Iterable[object]) -> Iterator[int]:
    for index, value in enumerate(values):
        if index >= 10000:
            raise ValueError('too many readings')
        if not isinstance(value, int) or isinstance(value, bool):
            raise TypeError('reading must be an integer, not bool')
        if type(value) is not int:
            raise TypeError('reading must be a plain int')
        if not -1000 <= value <= 1000:
            raise ValueError('reading outside allowed range')
        yield value


def squares(values: Iterable[object]) -> Iterator[int]:
    return (x * x for x in checked_readings(values) if x >= 0)


def summarize(values: Iterable[object]) -> tuple[int, int]:
    count = total = 0
    for square in squares(values):
        count += 1
        total += square
    return count, total


print(summarize(iter([2, -3, 0, 4])))
print(summarize([]))
try:
    summarize([1, True, 2])
except TypeError as error:
    print(type(error).__name__)
```

Expected output:

```text
(3, 20)
(0, 0)
TypeError
```

The first two checks explicitly distinguish runtime values from their type annotations: bool is a subclass of int, and the contract also excludes other int subclasses. The plain-int check is intentionally strict for this toy boundary, not a universal policy for numeric APIs. A simpler equivalent runtime check is `type(value) is int`; the expanded checks also allow a checker to narrow `object` to `int`. A type checker does not itself enforce range, exact type or the maximum input length. The validator rejects the 10,001st item if supplied, after requesting it; it cannot force a stalled upstream iterator to produce promptly. If an invalid input occurs after valid inputs, the function still raises, but those inputs have already been read. Retrying the same partially consumed iterator is not a rollback.

| Reading | Decision | Square emitted | Count | Total |
|---:|---|---:|---:|---:|
| 2 | accept | 4 | 1 | 4 |
| -3 | reject from output (valid input) | — | 1 | 4 |
| 0 | accept | 0 | 2 | 4 |
| 4 | accept | 16 | 3 | 20 |

Invariant: after each emitted value, `count` is exactly the number of accepted inputs consumed so far and `total` is the sum of their squared values. Initialization establishes the invariant with zeros; each iteration adds one accepted square and increments the count; exhaustion establishes the final result. Input validation occurs even on readings that will be filtered out. With the finite, fixed-size input constraints, time is O(N), auxiliary state O(1) excluding the caller's source. The count and total are bounded by the specified limits. A future change to accept huge arbitrary integers must revisit that cost model.

### 12.3 Guided verification and variation

Run the example with a list and then a fresh iterator over the same values. Compare against the hand-calculated expected tuple, not just one implementation against another. Try exactly -1000 and 1000; only 1000 should produce a square. Try -1001, `True`, a string and a float. Confirm failure type and that the caller's source was not mutated. Try a generator source that raises `OSError` after one item; the error must propagate. Do not use `except Exception: pass` to hide failure or catch exhaustion as a general validation error. In a separate copy, change `>= 0` to `> 0` and design a test that catches the loss of zero-valued readings even though the total is unchanged. Restore the original predicate and rerun the tests.

## 13. Guided implementation — bounded batches and safe file consumption

### 13.1 A bounded buffer for a consumer that needs small groups

An inference or vectorization API often takes a collection of samples rather than one item at a time. We can accumulate at most B items, hand one batch to the consumer, and continue. This is a local synchronous simulation, not an inference framework or a concurrency mechanism.

`itertools.batched(iterable, n)` returns an iterator of tuples, each of up to n items. The final batch may be shorter; the default behavior preserves that tail. It was added in Python 3.12; the optional `strict` keyword was added in 3.13. `strict=True` rejects an incomplete last batch, rather than padding it. Use the default here because every record must be processed. Broader iterator recipes belong to M14.

```python
from itertools import batched
from collections.abc import Iterable


def consume_batches(values: Iterable[int], size: int) -> tuple[int, int, int]:
    if type(size) is not int:
        raise TypeError('batch size must be a plain int')
    if not 1 <= size <= 128:
        raise ValueError('batch size must be 1..128')
    count = total = batches = 0
    transformed = (x * x for x in values)
    for batch in batched(transformed, size):
        count += len(batch)
        total += sum(batch)
        batches += 1
    return count, total, batches


print(consume_batches(range(7), 3))
print(consume_batches([], 3))
print(consume_batches(range(2), 1))
```

Expected output:

```text
(7, 91, 3)
(0, 0, 0)
(2, 1, 2)
```

Preconditions: caller provides at most 10,000 finite exact integers in [-1000, 1000]; this teaching helper validates batch size but assumes a trusted, already validated source. Use the boundary validator in §12 for raw records. Do not pass an unbounded source. For `range(7)` and B=3, batches contain squares `(0,1,4)`, `(9,16,25)`, `(36,)`; the returned counts and total confirm the final partial batch is processed exactly once. The loop retains a bounded number of tuples and their items; briefly overlapping old and new tuples is still O(B). If the consumer stores every tuple in a list, or a downstream executor queues all batches, this bound no longer holds. Real tensor allocation, model weights, device buffers and concurrent requests are separate costs. Selecting B requires measurement against throughput, latency and memory limits, not a universal default.

**Variation:** try B=0, 129 and `True` and verify explicit rejection. Try B=7 and 8 for the same seven inputs; each produces one batch. Test a boundary source that is smaller than B and one exactly divisible by B. Explain why dropping the tail would silently change the aggregate.

### 13.2 Resource scope: keep the source alive until consumption finishes

A generator expression over an open file does not automatically own that file. The caller must keep the file open during traversal and close it deterministically. This demonstration creates and removes only a synthetic temporary file. No real service log is read or changed.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'synthetic.log'
    path.write_text('INFO start\nERROR E01\nERROR E02\n', encoding='utf-8')
    with path.open(encoding='utf-8') as handle:
        errors = (line.strip() for line in handle if line.startswith('ERROR '))
        print(sum(1 for _ in errors))
    print('closed:', handle.closed)
```

Expected output: `2` and `closed: True` on separate lines. The consumer executes inside the resource scope, even if a future variant only requests one error. Returning `errors` from inside `with` and consuming it outside would leave the generator pointing at a closed file. Breaking a loop is not a general cleanup guarantee; here the `with` statement owns the handle. Full generator-owned cleanup and error propagation belong to 12.08; context-manager composition belongs to 12.06–07. For real external files, define a maximum record length, file/record budget, encoding and malformed-record policy; line iteration alone is not a byte bound if a line can be arbitrarily large.

## 14. Testing and correctness verification

Use a standalone test script (copy the complete following block). `unittest` is built in. The implementation under test uses the same functions as §12. `unittest` checks, rather than production assertions, verify results. Before running, predict each result by hand. The suite covers equivalence, exhaustion, empty input, zero, failure, input limits and delayed computation.

```python
from collections.abc import Iterable, Iterator
import unittest


def checked_readings(values: Iterable[object]) -> Iterator[int]:
    for index, value in enumerate(values):
        if index >= 10000:
            raise ValueError('too many readings')
        if not isinstance(value, int) or isinstance(value, bool):
            raise TypeError('reading must be an integer, not bool')
        if type(value) is not int:
            raise TypeError('reading must be a plain int')
        if not -1000 <= value <= 1000:
            raise ValueError('reading outside allowed range')
        yield value


def squares(values: Iterable[object]) -> Iterator[int]:
    return (x * x for x in checked_readings(values) if x >= 0)


def summarize(values: Iterable[object]) -> tuple[int, int]:
    count = total = 0
    for square in squares(values):
        count += 1
        total += square
    return count, total


class StreamingTests(unittest.TestCase):
    def test_oracle(self) -> None:
        self.assertEqual(summarize([2, -3, 0, 4]), (3, 20))

    def test_empty(self) -> None:
        self.assertEqual(summarize([]), (0, 0))

    def test_zero(self) -> None:
        self.assertEqual(summarize([0]), (1, 0))

    def test_all_negative(self) -> None:
        self.assertEqual(summarize([-1, -2]), (0, 0))

    def test_boundaries(self) -> None:
        self.assertEqual(summarize([-1000, 1000]), (1, 1000000))

    def test_invalid_types(self) -> None:
        for value in (True, '1', 1.0, None):
            with self.subTest(value=value), self.assertRaises(TypeError):
                summarize([1, value])

    def test_invalid_range(self) -> None:
        for value in (-1001, 1001):
            with self.subTest(value=value), self.assertRaises(ValueError):
                summarize([value])

    def test_source_limit(self) -> None:
        self.assertEqual(summarize(range(0, 0)), (0, 0))
        self.assertEqual(summarize(0 for _ in range(10000)), (10000, 0))
        with self.assertRaises(ValueError):
            summarize(0 for _ in range(10001))

    def test_partial_and_exhausted(self) -> None:
        stream = squares([1, 2, 3])
        self.assertEqual(next(stream), 1)
        self.assertEqual(list(stream), [4, 9])
        self.assertEqual(list(stream), [])
        with self.assertRaises(StopIteration):
            next(stream)

    def test_deferred_source(self) -> None:
        seen: list[int] = []

        def source() -> Iterator[int]:
            for x in (-1, 0, 2):
                seen.append(x)
                yield x

        stream = squares(source())
        self.assertEqual(seen, [])
        self.assertEqual(next(stream), 0)
        self.assertEqual(seen, [-1, 0])
        self.assertEqual(list(stream), [4])
        self.assertEqual(seen, [-1, 0, 2])

    def test_source_failure(self) -> None:
        def bad_source() -> Iterator[int]:
            yield 2
            raise OSError('synthetic read failure')

        with self.assertRaises(OSError):
            summarize(bad_source())

    def test_no_mutation(self) -> None:
        values = [2, -1, 0]
        self.assertEqual(summarize(values), (2, 4))
        self.assertEqual(values, [2, -1, 0])


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Expected result: 12 tests, all passing; exact timing is variable. The negative scenarios are intentional and should pass because the specified exceptions are observed. Run the suite in the disposable workspace with `python demo.py`. Now change only the predicate in `squares` from `>= 0` to `> 0`, rerun, and record failing test names. Restore the predicate and confirm the whole suite passes again. This checks that the suite detects a semantic defect, rather than merely executing code. Do not edit expected values to accommodate the defective implementation. Tests cannot establish every possible behavior; this is a small targeted suite, not proof of production readiness.

### 14.1 Static interface reasoning

Prefer `Iterable[int]` for a consumer that can accept lists, tuples or iterators. Return `Iterator[int]` for a single-pass producer. Use a `Sequence[int]` contract only if indexing or length is genuinely needed. An `Iterator[int]` is not a `list[int]`; promising a list when returning a generator would violate the interface. A function that accepts `Iterable[int]` must not assume that it can traverse it twice. An annotation describes an interface but does not validate untrusted values or ensure replayability.

If you have the approved isolated checker environment from M11, use a pinned compatible mypy or Pyright version and record it. For example, put §12.2 in `demo.py` and run `python -m mypy --strict --python-version 3.13 demo.py` in that environment. This command is conditional on mypy being installed; it is not needed for runtime examples. In a separate checker-only temporary copy, add a function annotated `-> list[int]` that returns a generator expression, and a consumer that indexes an `Iterator[int]`. Predict the return-type and indexing diagnostics; run the checker separately and record actual diagnostics and exit status. No exact diagnostic wording is promised. Keep negative fixtures outside passing runtime tests. Do not use `Any`, casts or broad ignores to silence genuine errors; change the interface or materialize deliberately only if the requirements justify it. If no checker is available, mark the checker exercise pending instead of claiming it passed.

## 15. Systematic debugging and engineering review

| Symptom | Likely cause | Investigation and corrective action |
|---|---|---|
| Second sum is zero | Iterator consumed earlier | Trace `next` calls and identify the owner; use a single-pass aggregate or a true source factory. |
| No output after creation | Lazy body not advanced | Instrument a small synthetic source; verify consumer requests. Do not consume real data just to log it. |
| Error appears at assignment | Leftmost iterable expression or iterator creation failed | Isolate the outer source expression and `iter(source)`; validate source. |
| Error appears during loop | Deferred transform/filter failed | Trace the failing synthetic record, inspect traceback and preserve the defined failure policy. |
| Memory grows with N | Source/materialization/output/buffer retains data | Measure whole comparable workload; inspect retained collections and consumers, not just generator size. |
| First result is slow | Expensive creation or selective filter | Count source advances before first result; inspect upfront allocations and input limits. |
| All values change with new config | Deferred binding or mutable references | Pass immutable configuration through explicit function arguments; define mutation/ownership policy. |
| File is closed while iterating | Resource scope ended before consumption | Consume inside caller-owned `with`; don't rely on finalization timing. |
| Tail records missing | Batch implementation dropped partial batch | Add independent tests for N < B and N % B != 0. |
| Fast benchmark returns wrong result | Exhaustion or unequal workload | Verify oracle, reconstruct fresh input per call, separate first-result and full-work measurements. |

A design review should ask: Does the caller need random access or a second pass? Are exceptions moved to a different time by this refactor? Are side effects required for every record? What data can remain live at peak? Is output order preserved? Are input counts and item sizes bounded? Who owns resources and how does early termination affect them? Are measurements taken over the same interval? Does the interface clearly communicate single-pass behavior? Can the caller independently test the contract?

A refactor from list comprehension to generator expression is safe only when relevant observable behavior is preserved or intentionally changed with a documented contract. In addition to result equality, review timing of exceptions and side effects, source mutations between creation and consumption, index/length requirements and resource lifetime. A shorter expression that hides a contract change is not a quality improvement.

## 16. Independent programming exercises (solutions intentionally withheld)

### Common exercise contract

Complete these in a disposable workspace, not as additional curriculum files. Each exercise uses Python 3.13, standard library only, normal mode and the bounds in §3. Use finite synthetic data, no network, paid services or elevated permissions. All counts and data sizes are bounded; no external resource is owned unless explicitly stated. If creating a temporary file use `TemporaryDirectory` and `with`; remove only the files you own after collecting evidence. Use meaningful names and small functions, explicit boundary checks, `Iterable`/`Iterator`/`tuple` annotations where applicable, and independently derived test oracles. No class is required unless you can justify state ownership. Use the M11 checker setup if available; otherwise document its absence. Tests must include ordinary, empty, boundary, invalid, partial-consumption and source-failure cases wherever relevant; do not silently catch unexpected exceptions. Run with the time and memory limits in §3. Save the actual script, tests, commands, output, trace, complexity explanation, one intentional defect and its failing test followed by restored passing results. The learner, not an AI tool, must be able to explain each line and implement a variation from scratch.

### E01 — Lazy bounded score conversion (foundation)

**Purpose:** practice generator expressions, filters and evaluation timing (12.02 §§5–7). Prerequisites: 12.01, list comprehensions and functions. Design `positive_squares(values: Iterable[int]) -> Iterator[int]` for already validated exact integers in [-1000,1000], at most 1,000 items. Emit squares for strictly positive inputs, in original order, lazily. Do not mutate or materialize the input. The caller owns the iterator. This is a trusted internal helper: runtime validation of element types is not required here, and out-of-contract input is not supported. In a separate boundary function of your own design, reject bool/noninteger and out-of-range values before using the helper; if validation is lazy, document when errors arise. No classes required.

Examples: `[-2,0,3,1]` → `[9,1]`; `[]` → `[]`; `[0,-1]` → `[]`; `[1000]` → `[1000000]`. For an instrumented generator yielding `[-2,3,4]`, creation must request zero records, first result must require exactly two input records, remainder must be `[16]`, and second traversal empty. If a source raises `OSError`, the consumer must observe it at the point of advancement. The boundary function must reject `True`, `'3'` and 1001 with the documented exception type. Draw the source cursor and producer state before and after first request.

Hints, only after attempting: start with a comprehension and identify which brackets imply collection; next, place validation before the selection rule; then test with a source that records every advance. Acceptance: exact output and order, lazy pull counts, exhaustion, explicit boundary contract and O(N) full time/O(1) intermediate state under fixed-size assumptions. Evidence: code, tests, trace and short explanation of why a list is unnecessary.

### E02 — Single-pass summary without accidental double traversal (intermediate)

**Purpose:** reason about aggregation and contracts (§7, §8, §12). Prerequisites: exceptions, type annotations, loop invariants. Design `summarize_nonnegative(values: Iterable[object]) -> tuple[int, int, int | None]` returning accepted count, sum of accepted raw readings and largest accepted raw reading (None if none). Source: at most 10,000 exact integers in [-1000,1000]; reject invalid types with `TypeError`, out-of-range and excessive count with `ValueError`. Validate all items, including negative ones. Accept zero, preserve source order in traversal, consume once; do not call `list`, `sorted`, `len` on the source, or duplicate it. Failure propagates, no partial aggregate returned. The function owns local counters only; it does not close caller-owned iterators. Define a state invariant for count, sum, max and empty state. No class is needed.

Examples: `[2,-1,0,5]` → `(3,7,5)`; `[-1]` and `[]` → `(0,0,None)`; `[0]` → `(1,0,0)`; `[-1000,1000]` → `(1,1000,1000)`. Check `[1,True]` and `[1,-1001]` fail; exactly 10,000 zeros succeeds and 10,001 fails. Test with a single-pass iterator and an injected source error. A failed source is not replayable unless the caller explicitly provides a fresh one.

Hints: decide the identity value for each aggregate; distinguish no accepted item from an accepted zero; update all three fields in the same loop. Acceptance: independent exact oracles, bounded state, correct empty result, failure policy, no hidden second pass. Submit trace and invariant proof, tests and complexity analysis. Mutation: deliberately mishandle zero or return zero instead of None for empty accepted input; ensure at least one test detects the change.

### E03 — Memory comparison and counterexample (intermediate)

**Purpose:** perform a reproducible local engineering experiment (§9–11). Implement two functions `eager_total(n: int) -> int` and `lazy_total(n: int) -> int` that sum cubes of integers 0 to n−1. Validate n as a plain int between 0 and 10,000 inclusive; wrong type → TypeError, out-of-range → ValueError. Use list comprehension in one and generator expression in the other. Test n=0 → 0, n=1 → 0, n=4 → 36, n=1000 → 249500250000, invalid -1, 10001 and True. Derive the independent oracle `(n*(n-1)//2)**2` and explain the fixed-size model. The transformation is identical; no I/O, mutable shared state or classes. Also implement one counterexample that uses a prebuilt list as source inside the measured interval.

Use `tracemalloc` as in §9, with N=1000, 5000 and 10000 and scalar results only. Measure a comparable full-work timing workload in a separate process (at most five samples, 50 calls per sample). Inject a failing callable into your measurement helper and verify tracing stops. Record raw observations, Python/OS versions and units. Do not infer RSS, production capacity or exact portable timing/byte counts. If the experiment is resource constrained, lower both workloads equally and record why.

Hints: check result equality before timing; compare fresh calls, not exhausted iterators; include source allocation within each measured interval. Acceptance: correctness and invalid-input tests pass, measurement intervals are fair, cleanup verified, observed memory trend interpreted with counterexample and limitations. Evidence: source, tests, table of measured peaks/timings, methodology and a short decision note. Unexpected trends are not a reason to fabricate or discard data.

### E04 — Bounded batch simulator (applied)

**Purpose:** use bounded buffers for a preprocessing consumer (§13) and prepare for Module 12 project. Design `process_batches(values: Iterable[object], size: int) -> tuple[int,int,int]` returning accepted count, sum of accepted squares, number of nonempty batches. Use the same reading validation and bounds as §12; validate size immediately at function entry: exact int 1–128, reject bool and noninteger with TypeError, range violations with ValueError. Only nonnegative readings are accepted. Preserve accepted order, never drop a partial tail, consume once and do not retain all outputs. Use `itertools.batched` or a small bounded buffer, but explain why. Consumer does not own caller resources; errors abort without rollback. Use synthetic sources only, no real model calls or GPU. No class required.

Examples: `[2,-1,0,4,5]`, B=3 → `(4,45,2)`; `[]`, B=3 → `(0,0,0)`; `[2,3]`, B=3 → `(2,13,1)`; `[0,1,2,3]`, B=2 → `(4,14,2)`; all negatives → `(0,0,0)`. Verify B=1 and B=128, invalid 0,129,True, input `True`, excessive count and source failure. With a temporary instrumented consumer in your tests, verify the actual batch sequence and maximum size, not just the total. Ensure no requests to source happen on invalid batch size. Record trace showing final short batch and invariant count. The helper should not retain all batches for evidence; use a short synthetic test only for recording batch sequences.

Hints: validate batch size first; transform lazily before batching; aggregate each batch immediately; test the tail explicitly. Acceptance: correct outputs, max batch size at most B, no missing/duplicated accepted records, failure contract, O(N) full time and O(B) additional buffer under bounded record assumptions. Submit code, tests, batch trace, decision note on memory versus throughput and no-AI defense. Mutation: drop final partial batch and detect failure with a test.

## 17. Industry applications and architectural trade-offs

| Engineering context | Application of this lesson | Decision or limitation |
|---|---|---|
| Software/backend | Transform incoming records or build a response progressively | Streaming may move validation/errors after response starts; define partial-result contract. |
| Data engineering | Incremental CSV/JSONL transformation and aggregation | Source reader must also be bounded; global sorting/deduplication may need external algorithms. |
| DevOps/SRE | Scan logs for first match or count errors | `any` can stop early; counting requires full scan; respect log privacy and record limits. |
| ML engineering | Transform examples and feed finite batches | Batch size trades off memory, throughput and latency; actual tensor shapes and model costs matter. |
| MLOps | Evaluate metrics using running count and sum | Some metrics require more retained state; reproducibility and exact metric definition matter. |
| LLM/Generative AI | Process generated text chunks as received | A local generator is not an HTTP stream or async API; cancellation, token accounting and retries are separate concerns. |
| Agent engineering | Iterate through bounded tool results or workflow events | Side effects, retry semantics, authorization and stopping conditions must be explicit. |
| AI infrastructure | Keep preprocessing memory bounded before inference | Python allocation peaks do not measure GPU memory, model weights or distributed queues. |

These are representative design uses, not production implementations. This lesson supplies the lazy-consumption skills for `Projects/01-lazy-log-stream-and-timing-decorator.md` and stage-level `08-streaming-log-processing-toolkit/`, including its benchmark and memory regression work. Earlier stage log investigation and data-quality projects can reuse incremental processing. Production deployment, network streaming, concurrent prefetch, distributed data loaders and profiling belong to later modules and disciplines.

**Decision framework:** choose a list if the caller truly needs a reusable small collection, length or indexing; choose a generator expression for a readable single-pass transformation/filter; choose a named generator function when steps, validation and error handling are complex; choose an explicit aggregate loop when multiple summaries or stateful logic are needed; choose bounded batches when a downstream interface requires groups. Document source and consumer bounds, expected failure timing and ownership, and measure before declaring an optimization. A single generator is not a solution for distributed scalability or backpressure beyond the local synchronous pull relationship.

## 18. Knowledge assessment (attempt independently)

Answer without executing code or consulting AI first. Then create a small experiment for the questions that concern runtime behavior. These are topic-level checks, not replacements for the later module practice-question file.

1. What is the difference between an iterable, an iterator, a generator function and a generator expression?
2. Why is `(x for x in range(3))` not a tuple?
3. Translate a filtered generator expression into a conceptual generator function; explain the difference in outer iterator acquisition timing.
4. What does `g = (f(x) for x in source())` evaluate at assignment, and what happens during `next(g)`?
5. Predict `list(g)` twice after advancing `g = (x*x for x in range(4))` once.
6. How does `any` affect upstream work and side effects compared with a list comprehension?
7. Why can a single `next` request scan many source records?
8. What is the full-work time and auxiliary storage cost for filtered eager and lazy aggregation under fixed-size assumptions? State what is excluded.
9. Give three cases where a generator-based pipeline still has O(N) total memory use.
10. Why is `sys.getsizeof(g)` insufficient to compare two whole pipelines?
11. What is the difference between traced allocation peak and process RSS?
12. How would you design a fair first-result versus full-work timing comparison?
13. Explain how deferred name lookup differs from rebinding the original source name after generator creation.
14. Why must a file-backed generator be consumed within its owner's resource scope?
15. How does retaining all batches change memory complexity? What tests prove a short final batch is not dropped?
16. Why is a `TypeError` during generator creation different from an error during consumption? Can an aborted generator always be resumed?
17. Design a one-pass algorithm to compute count, sum and maximum with explicit empty semantics.
18. A benchmark uses `sum(g)` in 50 iterations over the same `g`. Identify the defect, repair the experiment and explain the likely misleading result.

## 19. AI-assisted coding verification and independent engineering practice

Do E01–E04 independently before asking AI for a review. If using AI later, provide only synthetic examples and the interface contract, not credentials or private logs. Inspect every suggested change; reject hidden materialization, missing boundary checks, broad exception suppression, infinite source consumption and altered test oracles. Treat AI-generated claims about memory and speed as hypotheses, not evidence. Recompute expected values independently, rerun the unmodified tests, add adversarial cases and perform the mutation drill. Do not allow the assistant to delete tests, replace them with mocks that hide actual behavior, or silently change bounds to make the benchmark pass. Review commands before execution and run only authorized standard-library code. Explain any changed interface or resource policy yourself. Preserve the original test set as a separate reference in your disposable workspace.

**No-AI defense:** given a new finite iterable of signed integers, write a lazy filtered transform and one-pass summary from memory, trace its first two outputs, prove a loop invariant and add a test for zero and exhaustion. Explain why the memory bound depends on the consumer and source. Then sketch a fair measurement protocol. Ask for review only after recording your own answer. If you cannot explain a line or result, revisit that section rather than submitting generated code.

## 20. Evidence record and lesson completion gate

Use the stage evidence tracker and approved templates if available. The following is a local lesson evidence checklist, not a replacement for stage governance. Record date, interpreter/version, OS, actual command, file used, tool versions, synthetic input constraints, expected and actual output, test status and unexpected results. Keep expected outputs distinct from observed measurements. Record benchmark sample values, tracing interval, result oracle, memory units, sample counts, changed configuration and limitations. For tests, record the mutation, failed case names, restored code and final rerun. For checker exercises, record the actual checker version, configuration, diagnostics and status or mark unavailable. For design decisions, record the alternatives, source/consumer memory assumptions, resource ownership, reason for selection and consequences. Remove secrets and personal information before sharing.

| ID | Required evidence | Pass condition |
|---|---|---|
| L12.02-01 | Manual syntax and execution traces (§5–7) | Correct creation/consumption timing, filters, nested clauses, exhaustion and binding. |
| L12.02-02 | Complexity derivation and reference diagrams (§8) | Correct time and storage assumptions, source/output counterexamples. |
| L12.02-03 | Experiments A and B (§9–10) | Equal scalar oracle, three sizes, traced peaks, counterexample, tracing cleanup and limitations. |
| L12.02-04 | Experiment C (§11) | Equivalent full work and distinct first-result cases, fresh inputs, raw timings, no universal speed claim. |
| L12.02-05 | Guided aggregate and batch traces (§12–13) | Correct count/total, zero, empty, invalid data, final tail and resource scope. |
| L12.02-06 | Automated suite (§14) | All 12 tests pass; deliberate predicate defect fails at least one; restored suite passes. |
| L12.02-07 | E01–E04 deliverables (§16) | Every exercise-specific acceptance condition met; independent code and test evidence. |
| L12.02-08 | Static contract exercise (§14.1) | Explain type contracts; actual positive and expected-negative checker results if approved checker available; otherwise mark pending for checker verification. |
| L12.02-09 | Knowledge assessment and no-AI defense (§18–19) | Explain mechanisms and solve a new variation without AI; correct any misconception. |
| L12.02-10 | Evidence, safety and review | Complete reproducible, sanitized record and no unresolved critical correctness/resource issues. |

If a criterion fails, identify the smallest prerequisite gap, repair, rerun all affected tests and update evidence. Missing mandatory evidence remains pending, not a pass. A checker unavailable in your environment is an explicit verification limitation, not proof of a clean static run. Do not claim mastery merely because you read this file or copied its examples. The next lesson, `03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md`, builds on evaluation timing, iterator ownership and bounded state to compose generators. Proceed with the curriculum only after the applicable learning and governance requirements are satisfied.
