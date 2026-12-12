# itertools and Iteration Recipes

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC02-Collections-Iteration-and-Functional-Utilities/`  
**File:** `07-itertools-and-iteration-recipes.md`  
**Scheduled position:** category 40/88; module 08/26  
**Baseline:** Python 3.13; standard library only.  
**Suggested study time:** 4–6 focused hours, plus independent project work as needed.

## 1. Purpose and learning progression

Suppose a monitoring program receives records from several services. You need to combine the feeds, process at most 1,000 observations, reject malformed records, divide the input into batches, and calculate summaries. You could load everything into a list, but a real source might contain millions of records or never end. You need to know not just *what* the next item is but *when* it is obtained, how much data must be retained, and which operation is responsible for stopping the pipeline.

`itertools` is a Python standard-library module providing reusable iterator building blocks. Rather than manually implementing every iteration loop, you can express common patterns with small, composable operations. These tools are valuable when they clarify the data flow and make incremental processing easier to reason about. They are not a replacement for an ordinary readable loop, a durable message queue, or a distributed processing framework.

The lesson develops the practical library-selection competency of Module 14. It builds on C01 iteration and function design, Module 07 incremental processing, and the earlier collection and timing lessons. It prepares you for the subsequent `08-operator-and-functional-composition.md`, the Module 14 file/time toolkit, stage-level streaming log processing, and later data engineering and ML input pipelines. Detailed generator lifecycle, custom iterator protocols, decorators and asynchronous iteration belong to Module 12 and the concurrency modules. Formal combinatorial proofs and algorithmic search belong to DSA. We use these concepts only as needed here.

### 1.1 Prerequisite diagnostic

| Prerequisite | Where to revise | Demonstrate before proceeding |
|---|---|---|
| Lists, tuples, references, mutation | C01 Module 02 | Explain why two names referring to one list observe the same mutation. |
| `for`, `while`, `range`, `enumerate`, `zip` | C01 Module 03 | Pair two sequences and predict what happens when their lengths differ. |
| Functions, predicates, `key=`, lambda | C01 Modules 04–05 | Write a function deciding whether a number is positive. |
| Validation and exceptions | Module 06 | Raise a `ValueError` for an invalid batch size. |
| File streaming and JSONL | Module 07 | Explain why appending every streamed record to a list still grows memory. |
| Iterator and generator basics | Module 12.01–02 (bridge if not studied) | Explain `iter`, `next`, and exhaustion; reproduce the example in §3. |
| Counters, grouping and deque | Earlier SC02 lesson 02 | Explain why grouping all equal keys differs from grouping adjacent equal keys. |
| Time and performance measurement | SC01 lesson 05 | Explain why a benchmark must consume the iterator. |

Attempt the following without AI: predict the output of `list(zip([1, 2, 3], ['a', 'b']))`; describe a way to take the first five values of a stream; explain why a list and a file iterator have different reuse behavior. If uncertain, perform the small examples in §3 and repeat the diagnostic. Do not infer mastery merely from recognizing the function names.

### 1.2 Outcomes and study method

By the end you should be able to:

- Explain the difference between an iterable, an iterator and a materialized collection, including exhaustion and shared consumption.
- Compose `chain`, `islice`, `count`, `repeat`, `cycle`, `batched`, predicates and transformations while tracking the actual source pulls.
- Use `groupby`, `zip_longest`, `pairwise`, `accumulate`, `starmap`, `tee` and combinatorial iterators with explicit assumptions.
- Calculate output cardinality, bound both input work and retained data, and identify operations that prefetch or buffer.
- Design, implement, test and independently defend a small incremental data-processing pipeline.
- Select the simplest suitable tool; recognize where a loop, list, dictionary or later framework is more appropriate.

Study each example in the following order: read the contract, predict each result, run the example, trace consumption, vary one input, test an edge case and explain the result from memory. Complete the guided lab, then the independent activities without copying their solutions. Return to missed prerequisites instead of merely progressing by elapsed study time.

## 2. Setup, terminology and execution rules

Use a private scratch directory separate from the canonical curriculum tree. Check `python --version` and `python -c "import sys; print(sys.executable)"`. Use the same interpreter for all scripts; on Windows, `py -3.13` is an alternative if configured. No packages, network requests, credentials, production logs, special permissions, or paid services are required. Each standalone Python block below is a complete script. Save it temporarily and run it with `python script.py`. The two blocks in the guided lab are saved under their specified scratch filenames. The displayed outputs are expected results; record your own actual observations independently. Delete only the temporary files you created after preserving necessary evidence.

| Term | Meaning |
|---|---|
| Iterable | An object from which an iterator can be obtained, e.g. a list or a range. |
| Iterator | A stateful object producing successive items until exhausted (or indefinitely). |
| Exhaustion | The end of an iterator's output, signaled by `StopIteration`. |
| Lazy evaluation | Deferring work until a consumer requests a result. |
| Eager evaluation | Performing work immediately, often constructing a complete result. |
| Pipeline | A sequence of stages passing results from one stage to another. |
| Source / sink | Where input originates / where output is consumed or published. |
| Batch | A finite group of consecutive items, usually subject to a size limit. |
| Predicate | A callable whose truth value determines a selection or boundary. |
| Lookahead | Reading ahead to decide what should be produced next. |
| Auxiliary storage | Additional memory needed apart from the original input and final output. |
| Cardinality | Number of elements in a collection or result stream. |
| Invariant | A condition that must remain true across valid processing steps. |

## 3. Iteration fundamentals: state, demand and consumption

### 3.1 Iterable versus iterator

A list is generally re-iterable: calling `iter(my_list)` creates a new traversal. A list iterator is not the list; it maintains its own position. `iter(iterator)` returns that same iterator. `next(iterator)` advances it; if no next element exists it raises `StopIteration`. `next(iterator, default)` substitutes the default only for exhaustion, not for arbitrary exceptions. A `for` loop obtains an iterator and repeatedly requests values until exhaustion. Other failures propagate normally.

Think of a book and a bookmark: the book can be read again with a new bookmark, but sharing one bookmark also shares the reading position. The analogy does not imply that a live stream can rewind or that a file can be reopened without changing the source.

```python
values = [10, 20, 30]
a = iter(values)
b = iter(values)
print(next(a), next(b))
print(iter(a) is a)
print(list(a))
print(list(a))
print(next(a, 'end'))
print(list(b))
```

Expected output:

```text
10 10
True
[20, 30]
[]
end
[20, 30]
```

The two iterators initially advance independently. Exhausting `a` does not exhaust `b`. Reusing `a` does not start it over. Calling `list(a)` is a consumer, not a non-destructive inspection. Do not assume any generic iterable offers repeatable access; `iter()` may return a one-shot iterator, and rerunning a source may repeat expensive work or yield different data.

### 3.2 Demand-driven execution

A generator function is a function containing `yield`. Calling it creates a generator iterator without running the body. Each subsequent request resumes execution until the next `yield`, completion, or error. This minimal preview is sufficient for this lesson; Module 12 owns generator internals and lifecycle details.

```python
from itertools import islice


def source():
    for n in range(5):
        print('read', n)
        yield n


stream = source()
result = map(lambda n: n * 10, stream)
print('constructed')
print(list(islice(result, 2)))
print(next(result))
```

Expected output:

```text
constructed
read 0
read 1
[0, 10]
read 2
20
```

Construction did not run this generator body. The first consumer requested two items, which triggered two source reads and two transformations. The next consumer continued at position 2. Not all iterator constructors behave this way: `product`, for example, collects its input pools before producing combinations.

```text
Sink requests next result
           |
           v
    transformation ---- requests input ----> source
           ^                                  |
           +--------- returns one item --------+
```

This is a pull-based mental model, not a claim of parallel processing. Calls usually occur synchronously. A single `next()` may process many source items (filtering), block waiting for I/O, or raise an exception. An iterator alone does not establish a deadline, cancellation policy, byte budget, or safe resource ownership.

### 3.3 When to choose a list or iterator

A list permits indexing, length, repeated passes, sorting and snapshots of a finite input's references. A lazy stream avoids retaining all output items if consumed incrementally. But if a consumer calls `list`, `sorted`, or stores all processed results, memory grows again. A lazy iterator may retain source references, intermediate state, and buffers. A single large input record can defeat a small item-count budget. Use the data contract to decide, not the belief that lazy always means faster or smaller.

## 4. Combining and limiting sources

### 4.1 `chain` and `chain.from_iterable`

`chain(*iterables)` traverses each supplied iterable completely in argument order. It produces individual elements, not nested lists. `chain.from_iterable(outer)` instead receives one iterable of inner iterables; it can request the next inner iterable only when needed. This is useful when shards are themselves produced lazily. A single use of either flattens one level only. Strings are iterable character-by-character; do not unintentionally flatten fields or recursively flatten arbitrary objects.

```python
from itertools import chain, islice

print(list(chain([1, 2], [], (3, 4))))
print(list(chain.from_iterable([[1, 2], [3], [4, 5]])))


def shards():
    for label in ('A', 'B', 'C'):
        print('open logical shard', label)
        yield [label + '1', label + '2']


print(list(islice(chain.from_iterable(shards()), 3)))
```

Expected output:

```text
[1, 2, 3, 4]
[1, 2, 3, 4, 5]
open logical shard A
open logical shard B
['A1', 'A2', 'B1']
```

The logical third shard is not requested. Here there are no real resources being opened. In real I/O, the caller needs a context-managed lifetime; `chain` does not promise to close arbitrary nested inputs. Avoid `chain(*outer)` for an enormous or infinite outer source because argument expansion must finish before the call. If the first inner iterable never ends, later shards are never reached. Use a different scheduling strategy if fairness is a requirement.

### 4.2 `islice`: selecting a prefix or stride

`islice(iterable, stop)` yields at most the first `stop` values. `islice(iterable, start, stop, step)` selects positions in a forward traversal. Positions start at zero. Start and stop cannot be negative; step must be positive (or `None` for the default). `stop=None` means no end limit. Skipped elements are still consumed: a generator cannot jump directly to a random position. When a finite-stop slice is fully consumed and sufficient input exists, the source advances to `max(start, stop)` regardless of step. Partial consumption may advance less.

```python
from itertools import islice, count

it = iter(range(10))
print(list(islice(it, 2, 7, 2)))
print(next(it))
print(list(islice(count(10), 3)))
try:
    list(islice(range(5), -1))
except ValueError:
    print('negative stop rejected')
```

Expected output:

```text
[2, 4, 6]
7
[10, 11, 12]
negative stop rejected
```

Trace: skip 0 and 1; yield 2; skip 3; yield 4; skip 5; yield 6; stop before index 7. The source resumes at 7. Contrast a slice on a list, which creates a new list of references and does not consume the original list. Never use negative indexing or a negative stride with `islice`; choose a suitable finite sequence when reverse access is required.

## 5. Infinite iterators and termination design

### 5.1 `count`, `repeat` and `cycle`

`count(start=0, step=1)` advances by adding the step repeatedly. It is useful for sequence IDs and bounded simulations. Negative steps are permitted. Floats can accumulate rounding error; prefer integer ticks or use multiplication by an integer index when that better fits the domain (still subject to floating-point rounding). IDs generated in one process are not globally unique or persistent across restarts.

`repeat(value, times)` emits the same object repeatedly, not independent copies. Omitting `times` permits indefinite repetition. A mutable object repeated three times creates three references to the same object. Use an explicit comprehension to create distinct mutable objects when needed.

`cycle(iterable)` traverses the source and stores references to its elements, then repeats them. An empty input finishes immediately. Cycling an endless source may retain endlessly many items while never completing the first pass. Use it with small, finite pools.

```python
from itertools import count, repeat, cycle, islice

print(list(islice(count(5, 2), 4)))
print(list(islice(count(3, -1), 4)))
print(list(repeat('ok', 3)))
print(list(islice(cycle(['east', 'west']), 5)))
print(list(cycle([])))
a, b = repeat([], 2)
a.append(1)
print(b, a is b)
print(list(map(pow, [2, 3, 4], repeat(2))))
```

Expected output:

```text
[5, 7, 9, 11]
[3, 2, 1, 0]
['ok', 'ok', 'ok']
['east', 'west', 'east', 'west', 'east']
[]
[1] True
[4, 9, 16]
```

`map` with multiple inputs stops at the shortest; finite input supplies termination here. Be careful when all inputs are infinite. A finite `repeat` can specify a maximum number of constant values. When using `cycle` for round-robin labels, the cycle itself is not a scheduler: no fairness, concurrency, load balancing, or retry guarantee is provided.

### 5.2 Bound the raw input, not merely accepted output

Consider a filtering stage that rejects most input. Taking five results *after* filtering does not necessarily limit raw reads to five. Taking a prefix *before* filtering ensures at most that many raw values are pulled, although fewer than five accepted values may be produced. An output limit cannot bound input time if a predicate never succeeds.

```python
from itertools import count, islice


def accepted(n):
    return n % 3 == 0


raw = count(1)
print(list(islice(filter(accepted, raw), 3)))
print('next raw:', next(raw))
raw = count(1)
print(list(filter(accepted, islice(raw, 3))))
print('next raw:', next(raw))
```

Expected output:

```text
[3, 6, 9]
next raw: 10
[3]
next raw: 4
```

Never run `list(count())`, `list(repeat(value))`, or `list(cycle(nonempty))`. Do not execute demonstrations that intentionally never terminate. Instead reason about the stopping condition on paper, and test with a tiny, finite or explicitly sliced input. Even bounded raw iteration assumes each source pull finishes; a hanging I/O operation requires its own timeout and cancellation policy. Count limits also do not prevent one oversized record from exhausting memory; enforce byte, field-length, nesting and source budgets at the earlier ingestion boundary.

## 6. Filtering, selection and boundary operators

The built-in `filter(predicate, iterable)` keeps items satisfying a truth test; `filter(None, iterable)` keeps truthy items, not merely non-None values. `filterfalse(predicate, iterable)` keeps items for which the predicate is false; `None` uses truth testing. For explicit validation distinguish `0`, `False`, empty strings and missing data instead of discarding them indiscriminately.

`compress(data, selectors)` pairs data with selection flags; stops when either sequence ends. It does not verify equal lengths. When both sequences must align exactly, validate length for sized inputs or use `zip(..., strict=True)` while consuming the complete input.

`takewhile(predicate, source)` emits an initial matching prefix; it consumes and discards the first failing item. `dropwhile` discards the matching prefix and yields the first failing item and everything afterward, even later matches. Neither operation performs global filtering. `dropwhile` may spend a long time before returning the first result. Predicates should be small and deterministic; exceptions and side effects occur during consumption, not necessarily at pipeline construction.

```python
from itertools import compress, filterfalse, takewhile, dropwhile

values = [2, 4, 7, 2, 9]
even = lambda n: n % 2 == 0
print(list(filter(even, values)))
print(list(filterfalse(even, values)))
print(list(compress('ABCDE', [1, 0, 1])))
it = iter(values)
print(list(takewhile(even, it)))
print(list(it))
print(list(dropwhile(even, values)))
print(list(filter(None, [0, None, '', 7])))
```

Expected output:

```text
[2, 4, 2]
[7, 9]
['A', 'C']
[2, 4]
[2, 9]
[7, 2, 9]
[7]
```

For the `takewhile` trace: pull 2, test true, emit; pull 4, test true, emit; pull 7, test false, stop without emitting 7. The underlying iterator is positioned after 7. If the boundary record must belong to a following segment, use an explicit loop that retains it or a carefully designed lookahead buffer. Do not try to recover it by calling `next` again.

## 7. Pairing and batch construction

### 7.1 `zip`, strict zip and `zip_longest`

Ordinary `zip` combines positional elements and stops when the shortest input is exhausted. Depending on input order and exhaustion, it may consume an unmatched item from another input while detecting the end. It is not a safe way to preserve unused tails. `zip(..., strict=True)` detects unequal length at iteration time. Already yielded tuples are not undone. If a job needs all-or-nothing publication, stage and verify all required output before committing, subject to a bounded storage policy.

`zip_longest(*iterables, fillvalue=None)` continues until the last input ends, replacing missing positions with the supplied fill object. When an actual value can equal the fill value, use a fresh sentinel object and compare with `is`. If any source is infinite, the result may be infinite. Bound it explicitly.

```python
from itertools import zip_longest

ids = ['a', 'b', 'c']
values = [10, None]
print(list(zip(ids, values)))
try:
    print(list(zip(ids, values, strict=True)))
except ValueError:
    print('length mismatch')
missing = object()
for key, value in zip_longest(ids, values, fillvalue=missing):
    if value is missing:
        print(key, 'missing')
    else:
        print(key, value)
```

Expected output:

```text
[('a', 10), ('b', None)]
length mismatch
a 10
b None
c missing
```

This assumes the first iterable is the longer one. In general check all padded columns, including missing IDs. The sentinel is local and not suitable for direct JSON serialization. Convert the result into an explicit missing-field policy at the boundary. A positional zip is not a join by record ID; for data that may arrive out of order, use keyed matching with explicitly bounded state or a database.

### 7.2 `batched`: non-overlapping chunks

`batched(iterable, n, *, strict=False)` groups items into tuples of length `n`, except that the last group may be shorter if strict mode is off. `n` must be at least one. Empty input yields no batches. Strict mode raises `ValueError` when a nonempty final group is short. The incomplete items are already consumed; previously yielded batches remain yielded. Strict mode is not a transaction. Python 3.12 introduced `batched`, and 3.13 added the `strict` keyword.

```python
from itertools import batched

print(list(batched(range(7), 3)))
print(list(batched([], 3)))
batches = batched(range(7), 3, strict=True)
print(next(batches))
print(next(batches))
try:
    next(batches)
except ValueError:
    print('incomplete batch rejected')
try:
    list(batched([1], 0))
except ValueError:
    print('zero batch size rejected')
```

Expected output:

```text
[(0, 1, 2), (3, 4, 5), (6,)]
[]
(0, 1, 2)
(3, 4, 5)
incomplete batch rejected
zero batch size rejected
```

The result holds up to `n` references per batch; a consumer retaining every batch still retains all records. Batching often reduces overhead for repeated downstream operations, but larger batches increase memory, time to first batch and loss/retry scope. A fixed-size batch does not ensure equal bytes or equal token counts in LLM inference. Choose count and size bounds, and define whether the final incomplete batch is allowed. If batching a stream and performing side effects after each batch, document partial completion and idempotency rather than assuming strict mode provides rollback.

### 7.3 A small compatibility recipe

If your approved runtime lacks `batched`, use a small generator recipe for ordinary short-final-batch behavior. Do not silently switch semantics when strict batching is required. This version validates a positive non-Boolean integer and assumes source iteration is well behaved. Its argument validation happens at the first pull because it is a generator function.

```python
from itertools import islice


def chunks(source, size):
    if type(size) is not int or size < 1:
        raise ValueError('size must be a positive integer')
    it = iter(source)
    while True:
        batch = tuple(islice(it, size))
        if not batch:
            return
        yield batch


print(list(chunks(iter('ABCDE'), 2)))
```

Expected output:

```text
[('A', 'B'), ('C', 'D'), ('E',)]
```

This is not a complete implementation of every documented `batched` input type or strict mode. On the 3.13 baseline prefer `batched` itself. For applications supporting multiple versions, test all promised runtimes and document compatibility. The guided lab deliberately targets 3.13.

## 8. Grouping, adjacent pairs and accumulated state

### 8.1 `groupby`: runs, not global groups

`groupby(iterable, key=None)` returns an iterator of pairs `(key, group_iterator)`. It forms a new group whenever the key changes. Without a key function, the item itself is compared with the previous key. This is run-length grouping: the sequence A, A, B, A creates three groups. If you need all As in a single group, sort by the same key first (if materializing and reordering is permitted), or aggregate in a mapping. The latter requires state proportional to the number of distinct keys, unless a stronger bound exists. Sorting may destroy meaningful arrival order.

The group iterator shares the input with the outer iterator. Consume each group before advancing the outer iterator. Keeping group objects for later does not retain their contents. When you need the group's data later, materialize the group intentionally within a size budget. If a group may be arbitrarily large, aggregate incrementally rather than using `list(group)`.

```python
from itertools import groupby

records = [('A', 2), ('A', 3), ('B', 5), ('A', 7)]
key = lambda row: row[0]
print([(k, sum(v for _, v in g)) for k, g in groupby(records, key)])
print([(k, sum(v for _, v in g))
       for k, g in groupby(sorted(records, key=key), key)])
outer = groupby('AAB')
first_key, first_group = next(outer)
second_key, second_group = next(outer)
print(first_key, list(first_group))
print(second_key, list(second_group))
```

Expected output:

```text
[('A', 5), ('B', 5), ('A', 7)]
[('A', 12), ('B', 5)]
A []
B ['B']
```

Dry run of the first line:

| Input position | Key | Action | Current group total |
|---:|---|---|---:|
| 0 | A | Start A | 2 |
| 1 | A | Extend A | 5 |
| 2 | B | Finish A, start B | 5 |
| 3 | A | Finish B, start new A | 7 |
| End | — | Finish last A | — |

A boundary may be read ahead while consuming a group. The implementation stores enough current state to coordinate the next group; do not treat group iterators as independent sources. In the third and fourth output lines, advancing `outer` to B has already consumed or skipped the first group. This is why a result like `dict(groupby(records, key=key))` is almost never a valid global grouping recipe: the earlier group iterators have expired and repeated keys overwrite earlier entries. If you need global counts rather than lists of rows, `Counter` from the previous lesson is often a better choice.

### 8.2 `pairwise` and change detection

`pairwise(iterable)` returns overlapping adjacent pairs. It retains the previous item while obtaining the next. A source of length `n` produces `max(0, n-1)` pairs. Use it for differences, adjacency checks, gap analysis, and transition counts. It does not sort input. If consecutive timestamp pairs are supposed to be chronological, validate the ordering or define an out-of-order policy. Available since Python 3.10.

```python
from itertools import pairwise

readings = [10, 13, 11, 18]
print(list(pairwise(readings)))
print([b - a for a, b in pairwise(readings)])
print(list(pairwise([42])))
print(all(a <= b for a, b in pairwise([1, 1, 3])))
print(all(a <= b for a, b in pairwise([1, 3, 2])))
```

Expected output:

```text
[(10, 13), (13, 11), (11, 18)]
[3, -2, 7]
[]
True
False
```

The difference sequence has three values, not four. `all` on empty input returns true; if a dataset requires at least one sample, check that constraint separately. `all` short-circuits at the first false result, so it may leave part of a shared source unconsumed. For a width-three sliding window, use a bounded `deque` (previous lesson) and emit only once three inputs are available. Non-overlapping batches are not sliding windows.

### 8.3 `accumulate`: every intermediate result

`accumulate(iterable, func=operator.add, *, initial=None)` emits the first element as the first state (unless a non-None initial value is supplied), then combines each later item with the previous state. The default operation is addition. With a non-None initial value, it emits that initial state first, so a source of length n gives n+1 outputs. `None` represents absence of an explicit initial value in this API. It is not a usable explicit None initial state. An empty source gives no output without initial, and exactly one output with a non-None initial value. Unlike `sum`, which produces one final result, accumulation exposes all the intermediate states. A left-to-right accumulation may be order dependent; do not assume associativity for subtraction or floating-point operations.

```python
from itertools import accumulate

print(list(accumulate([2, 3, 4])))
print(list(accumulate([2, 3, 4], initial=0)))
print(list(accumulate([5, 2, 9, 3], max)))
print(list(accumulate([20, 3, 4], lambda a, b: a - b)))
print(list(accumulate([], initial=0)))
```

Expected output:

```text
[2, 5, 9]
[0, 2, 5, 9]
[5, 5, 9, 9]
[20, 17, 13]
[0]
```

For running totals the invariant after consuming n items is that the current integer state equals their sum. A running maximum starts at the first item, not an arbitrary zero (which would be wrong for negative observations). Avoid using `accumulate` to concatenate an ever-growing list or string unless the growing state is explicitly intended. It may allocate increasingly large results, and storing all such snapshots can make total memory quadratic in n. Python integers can also grow in bit length; constant number of state objects does not imply constant bytes. For numerically sensitive floating sums, revisit `math.fsum`, Decimal and the numerical lesson; a streaming cumulative sum has different requirements from a final stable sum.

## 9. Callable composition and splitting iterators

### 9.1 `starmap` and argument unpacking

`map(f, xs)` invokes f with one argument per item from xs. Multiple iterable arguments supply multiple positional arguments. `starmap(f, rows)` instead expands each row into positional arguments, as if calling `f(*row)`. It is useful for a sequence of pre-grouped inputs. A row with the wrong arity raises an error when reached. Do not pass arbitrary unbounded sequences as a single argument bundle; validate row shape before unpacking.

```python
from itertools import starmap, repeat
from functools import partial


def scale(value, factor):
    return value * factor


print(list(starmap(scale, [(2, 10), (3, 100)])))
print(list(map(scale, [2, 3], repeat(10))))
print(list(map(partial(scale, factor=10), [2, 3])))
try:
    list(starmap(scale, [(1,)]))
except TypeError:
    print('wrong number of arguments')
```

Expected output:

```text
[20, 300]
[20, 30]
[20, 30]
wrong number of arguments
```

The partial example reuses the preceding `functools` lesson. You can also write a comprehension or a named transform function. Choose explicit functions if validation and error reporting are involved; a long chain of nested lambda expressions can make debugging harder. The next lesson introduces `operator` helpers for extracting keys and combining values.

### 9.2 `tee`: two consumers sharing one source

`tee(iterable, n=2)` returns n independent traversal positions over one upstream source. The upstream values are obtained once and buffered for lagging consumers. The branches are not independent deep copies; they observe the same object references. After splitting, avoid consuming the original iterator separately. Concurrent use of branches is not guaranteed thread-safe. If one branch reads far ahead, the buffer grows with the lag. For a finite input consumed entirely by one branch before the other starts, explicit materialization may be simpler and faster.

```python
from itertools import tee

source = iter([1, 2, 3, 4])
fast, slow = tee(source)
print(next(fast), next(fast), next(fast))
print(next(slow))
print(list(fast))
print(list(slow))
```

Expected output:

```text
1 2 3
1
[4]
[2, 3, 4]
```

After the first line, slow has not consumed any values, but fast has consumed three. The shared mechanism must retain the three values for slow. After slow consumes one, the remaining lag is two. This demonstrates why `tee` does not guarantee small memory. Do not use it as a pub/sub queue or assume it provides backpressure, delivery acknowledgment, durable replay or independent resource lifetimes. Use a combined one-pass calculation if both consumers can be expressed as state updates in the same loop.

## 10. Combinatorial utilities and growth limits

The combinatorial tools generate candidate arrangements. They can make small test matrices readable, but the number of results can grow extremely rapidly. Distinguish the size of an input pool from the number of generated results. Most of these tools retain finite input pools internally; an output prefix does not guarantee bounded input collection. Never pass an unbounded iterator into `product`, `permutations`, `combinations` or `combinations_with_replacement` expecting `islice` outside them to prevent pre-consumption.

### 10.1 Cartesian products

`product(*iterables, repeat=1)` selects one item from each input pool. For independent pools of sizes m and n, there are m × n ordered pairs. For a single finite pool of size m repeated r times, there are m^r tuples. The rightmost pool changes fastest, analogous to an odometer. Use it for a small parameter grid or test combinations. An empty pool gives no output (when that pool participates); zero pools or `repeat=0` yields one empty tuple. Repeated values in input can yield duplicate value-tuples.

### 10.2 Permutations, combinations and combinations with replacement

- `permutations(pool, r)` produces ordered selections of r distinct positions. If r is omitted it uses all positions. Count for 0 ≤ r ≤ n is n!/(n-r)!; if r > n, zero.
- `combinations(pool, r)` selects r positions without replacement and without distinguishing orders of those selected positions. Count is n!/[r!(n-r)!] for 0 ≤ r ≤ n; if r > n, zero.
- `combinations_with_replacement(pool, r)` permits repeated positions in the selection, with order determined by input positions. For n > 0 the count is C(n+r-1,r). For an empty pool and r > 0, zero; for r=0, one empty tuple even with an empty pool.

The tools distinguish positions, not unique values: equal elements can produce equal tuples from different positions. A negative r is invalid. For ordered draws with replacement, use `product(pool, repeat=r)`. These are deterministic enumerations, not random samples. Revisit SC01 lesson 13 for random sampling.

```python
from itertools import product, permutations, combinations
from itertools import combinations_with_replacement
from math import perm, comb

print(list(product(['cpu', 'gpu'], [1, 2])))
print(list(permutations('ABC', 2)))
print(list(combinations('ABC', 2)))
print(list(combinations_with_replacement('AB', 2)))
print(list(combinations('AAB', 2)))
print(list(product([], repeat=0)))
print(perm(5, 2), comb(5, 2), 5 ** 2)
```

Expected output:

```text
[('cpu', 1), ('cpu', 2), ('gpu', 1), ('gpu', 2)]
[('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')]
[('A', 'B'), ('A', 'C'), ('B', 'C')]
[('A', 'A'), ('A', 'B'), ('B', 'B')]
[('A', 'A'), ('A', 'B'), ('A', 'B')]
[()]
20 10 25
```

Worked example: choose two different services from five. If A then B is different from B then A, count 5 choices followed by 4 = 20. If order does not matter, each pair appeared twice in the ordered count, so divide by 2 to obtain 10. For ordered selections with replacement, 5 × 5 = 25. For combinations with replacement, five identical-service pairs plus ten distinct-service pairs = 15.

### 10.3 Guard before enumerating

A parameter grid with 4 models, 3 batch sizes, 5 thresholds and 2 precisions contains 4 × 3 × 5 × 2 = 120 candidates. Increasing to ten independent choices at each of six dimensions yields 10^6 = 1,000,000. A lazy result stream avoids materializing every candidate, but evaluating a million candidates still consumes substantial time and potentially money. Compute and enforce candidate limits *before* constructing an enumerator. Bound both the number of dimensions and input-pool sizes; validate small sized sequences before calling `math.prod`. Avoid multiplying arbitrarily huge integers or reading untrusted streams merely to calculate a limit.

```python
from itertools import product, islice
from math import prod

pools = [('tiny', 'small'), (1, 4), ('int8', 'fp16')]
max_candidates = 10
size = prod(len(p) for p in pools)
if size > max_candidates:
    raise ValueError('grid exceeds budget')
print('candidates:', size)
print(list(islice(product(*pools), 3)))
```

Expected output:

```text
candidates: 8
[('tiny', 1, 'int8'), ('tiny', 1, 'fp16'), ('tiny', 4, 'int8')]
```

This is a synthetic configuration demonstration, not model training or a paid evaluation run. A real experiment needs cost, wall-clock, resource, concurrency and failure budgets, plus documented sampling policy. Taking a prefix of a grid is deterministic but not necessarily representative: early candidates can all share the first model. Never report a prefix as exhaustive coverage.

## 11. Operation selection, complexity and engineering trade-offs

Let n be the number of source items actually pulled, b the batch width, g the number of distinct keys, p the number of input pools or sources, and L the maximum lag between tee branches. Assume bounded element size, constant-cost arithmetic, comparison and predicate evaluation unless noted. Costs below are useful reasoning models, not universal byte guarantees or measured execution times. External I/O and user callbacks can dominate any library overhead.

| Tool | Processing cost intuition | Additional working state (excluding retained outputs and source storage) | Main limitation |
|---|---|---|---|
| `chain`, `chain.from_iterable` | O(n + traversed sources) | Active iterator; `chain(*args)` also retains argument references | Earlier infinite source starves later sources |
| `islice` | O(n), including skipped items | Small position state | Not random access; skipping still reads |
| `count`, `repeat` | O(1) per bounded-size value | Counter or repeated object | Infinite unless bounded; integer state may grow |
| `cycle` | O(n) to emit n items | O(pool length) references after first finite pass | Buffer can grow indefinitely for infinite input |
| `filter`, `filterfalse`, `compress` | O(n) pulls/tests | Small state | May consume many inputs per result |
| `takewhile`, `dropwhile` | O(n) | Small state | Boundary consumption or long startup |
| `zip`, `zip_longest` | O(p) per output tuple, for p inputs | O(p) iterator references and tuple | Length mismatch policy; infinite inputs |
| `batched` | O(n) over traversal | O(b) references | Retaining all batches defeats streaming |
| `groupby` | O(n) key checks under simple keys | Small shared iterator state; accumulator-dependent | Adjacent groups only; lookahead |
| `pairwise` | O(n) | Previous item and current pair | No sorting or gap validation |
| `accumulate` | O(n) calls | Current state size | State may grow; float errors |
| `starmap` | O(n) calls plus unpacking | Current argument bundle | Invalid shapes fail lazily |
| `tee` | Depends on branches' pulls | Buffer related to L and branch count | Unbounded lag and shared object references |
| `product`, `permutations`, combinations | Output-sensitive; at least output count × tuple width when fully consumed | Input pools and selection/index state | Combinatorial explosion; finite pools required |
| `sorted` | O(n log n) general worst-case comparison model; adaptive | O(n) result references plus implementation workspace | Must consume finite input first |
| Global dictionary aggregation | Expected O(n) under ordinary hash assumptions | O(g) key/summary state | Distinct-key cardinality can grow |

A function returning an iterator is not automatically streaming end-to-end. Review the entire chain: input parser, each stage, the consumer, any cache or retained history, and error reporting. A list of n fixed-size inputs requires O(n) storage even if later processed lazily. A per-batch summary may have O(b) state even if it uses a generator. Memory is affected by the size of records, referenced objects, interpreter overhead, and allocator behavior, not just item count.

### 11.1 Choosing practical recipes

| Requirement | Suitable approach | Avoid |
|---|---|---|
| Concatenate ordered file shards | `chain.from_iterable`, with caller-owned resource management | Uncontrolled argument expansion |
| First N raw records | `islice` before filtering | Limiting accepted outputs only |
| Fixed-size inference batches | `batched`, plus token/byte budget | Treating count as token cost |
| Merge adjacent state changes | `groupby` or `pairwise` | Assuming globally equal keys are adjacent |
| Pair equal-length feature and label columns | Strict `zip`, with all-output verification | Default silent truncation |
| Missing-value positional alignment | `zip_longest` with explicit sentinel | Treating real None as padding |
| Track running totals | `accumulate` or a loop | Retaining every intermediate when only final sum is needed |
| Small exhaustive test grid | `product` with prevalidated cardinality | Infinite pools or paid exhaustive runs |
| Multiple metrics from same stream | Single loop updating both | Unbounded tee lag |

### 11.2 Controlled performance and memory experiment

The goal is to compare constructing a list of squares and immediately summing it with summing a generator expression. Both process the same integer data and produce the same result. Use small fixed inputs and measure the whole operation, not only the creation of the generator. `tracemalloc` reports traced Python allocations, not total process RSS, GPU memory or every native allocation. Its instrumentation can affect timing. Measure timing separately with `perf_counter_ns` (SC01 lesson 05) and treat one run as illustrative only.

```python
import tracemalloc
from time import perf_counter_ns

N = 10_000


def eager():
    return sum([n * n for n in range(N)])


def lazy():
    return sum(n * n for n in range(N))


for name, fn in [('eager', eager), ('lazy', lazy)]:
    start = perf_counter_ns()
    total = fn()
    elapsed = perf_counter_ns() - start
    tracemalloc.start()
    try:
        traced_total = fn()
        _, peak = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()
    expected = (N - 1) * N * (2 * N - 1) // 6
    print(name, 'correct:', total == traced_total == expected,
          'ns:', elapsed, 'traced peak bytes:', peak)
```

Expected properties (not exact output): two lines, both `correct: True`, nonnegative durations and positive traced peaks. On a typical CPython run the eager variant retains an entire temporary list and has a larger traced peak; do not require a fixed ratio or assume the lazy variant is faster. The arithmetic oracle uses the sum-of-squares identity for 0 through N-1. Try N=1,000 and 5,000; stop if resource constraints are reached. Do not increase without a justified budget. A real benchmark needs warmup, repetition, input distributions, workload isolation and a documented method. Module 21 owns profiling depth.

## 12. Guided practical lab — bounded event-batch reports

### 12.1 Problem, goals and contract

Difficulty: intermediate. Associated theory: §§3–11. Prerequisites: functions, tuples, exceptions, iterators, basic unit tests (Module 09 bridge). Build a local reusable function that processes a prefix from at most eight synthetic service-event sources. It should not read past its configured raw-record budget; it should not load an entire source; it must count invalid records rather than silently ignoring them. The source records are tuples `(service, units)` where `service` is exactly one of `api`, `worker`, `store`, and `units` is a non-Boolean integer from 0 through 1,000. The unit could represent a synthetic token count; no real LLM call is performed.

| Contract field | Required behavior |
|---|---|
| `sources` | Tuple containing 0–8 trusted synchronous iterables; each item must return or raise promptly. The function does not own resources opened by callers. |
| `batch_size` | Exact int from 1 to 64; reject Boolean and other types. |
| `max_records` | Exact int from 0 to 1,000; zero processes no records. |
| Ordering | Source order, then record order within each source; no sorting. |
| Raw prefix | Consume at most max_records raw items. Stop without probing beyond the limit; reaching the limit does not prove the source has more data. |
| Invalid record | Reject wrong tuple type/arity, invalid service type/value, invalid units type/range. Count rejects. Do not echo raw values. |
| Group semantics | Group adjacent accepted records *within each batch*, after dropping rejects. Groups never cross batch boundaries. Rejects do not split accepted runs. |
| Output | One dictionary per nonempty raw batch: batch number, observed, accepted, rejected, units total, tuple of `(service, accepted_count, units_total)` runs. |
| Final short batch | Allowed. Empty source yields no reports. |
| Exceptions | Invalid outer configuration (sources tuple shape and limits) raises `ValueError` before consumption, even if output is never consumed. Inner iterability is a trusted-source precondition, not eagerly verified; a non-iterable inner source fails when reached. Unexpected source exceptions propagate; earlier complete reports remain observable. No report for an incomplete batch whose source raised. |
| Safety | Synthetic local input, no real data, no network, no untrusted iterator code. Invalid records are counted without diagnostics containing their payload. |

This implementation is a learning component, not a production ingestion system. It validates values but does not enforce actual encoded record size, source timeouts or arbitrary Python object behavior. A trusted source adapter must enforce such limits *before* allocating records. Caller-owned file contexts must stay open during consumption and close on success or failure. The maximum record count is a prefix policy rather than a claim of complete processing.

### 12.2 Architecture and implementation sequence

```text
Tuple of trusted iterables (max 8)
            |
            v
    chain.from_iterable     sequential concatenation
            |
            v
          islice            cap raw input (before filtering)
            |
            v
          batched           max 64 raw records per batch
            |
            v
   validate -> count rejects -> accepted records
            |
            v
     groupby accepted service runs
            |
            v
     immutable run tuples + per-batch counts
            |
            v
         yield report        caller chooses whether to retain
```

Start by specifying the expected report for one batch on paper. Define the record validator, then combine the source adapters, then form raw batches. For each batch, build a bounded accepted list, group by service and aggregate each group once. Avoid accumulating reports inside the function. The outer function validates configuration eagerly; a nested generator performs deferred processing. This is intentional: invalid configuration must fail before returning an iterator, and valid configuration should not pull any source until the caller requests a report.

Save the following block as `event_batches.py` in a private scratch directory. All files used here are temporary learning artifacts, not new canonical curriculum entries.

```python
from itertools import batched, chain, groupby, islice

SERVICES = ('api', 'worker', 'store')


def valid_record(row):
    if type(row) is not tuple or len(row) != 2:
        return False
    service, units = row
    return (type(service) is str and service in SERVICES
            and type(units) is int and 0 <= units <= 1000)


def iter_batch_reports(sources, *, batch_size=32, max_records=1000):
    """Report a bounded raw prefix; caller owns the sources."""
    if type(sources) is not tuple or len(sources) > 8:
        raise ValueError('sources must be a tuple of at most 8 iterables')
    if type(batch_size) is not int or not 1 <= batch_size <= 64:
        raise ValueError('batch_size must be an integer from 1 to 64')
    if type(max_records) is not int or not 0 <= max_records <= 1000:
        raise ValueError('max_records must be an integer from 0 to 1000')

    def reports():
        raw_prefix = islice(chain.from_iterable(sources), max_records)
        for number, batch in enumerate(batched(raw_prefix, batch_size), 1):
            accepted = [row for row in batch if valid_record(row)]
            runs = []
            total = 0
            for service, group in groupby(accepted, key=lambda row: row[0]):
                count = subtotal = 0
                for _, units in group:
                    count += 1
                    subtotal += units
                runs.append((service, count, subtotal))
                total += subtotal
            yield {
                'batch': number,
                'observed': len(batch),
                'accepted': len(accepted),
                'rejected': len(batch) - len(accepted),
                'units': total,
                'runs': tuple(runs),
            }

    return reports()


if __name__ == '__main__':
    sources = (
        [('api', 2), ('bad', 9), ('api', 3)],
        [('worker', 4), ('api', 0), ('store', 8)],
    )
    for report in iter_batch_reports(sources, batch_size=3, max_records=5):
        print(report)
```

Expected output:

```text
{'batch': 1, 'observed': 3, 'accepted': 2, 'rejected': 1, 'units': 5, 'runs': (('api', 2, 5),)}
{'batch': 2, 'observed': 2, 'accepted': 2, 'rejected': 0, 'units': 4, 'runs': (('worker', 1, 4), ('api', 1, 0))}
```

Execution trace:

| Raw index | Record | Batch | Decision | Units contributed |
|---:|---|---:|---|---:|
| 0 | (api, 2) | 1 | Accept | 2 |
| 1 | (bad, 9) | 1 | Reject | 0 |
| 2 | (api, 3) | 1 | Accept | 3 |
| 3 | (worker, 4) | 2 | Accept | 4 |
| 4 | (api, 0) | 2 | Accept | 0 |
| 5 | (store, 8) | — | Not pulled | — |

The first two accepted API records become adjacent because the invalid record is removed. The second report has two runs even though there was a previous API run in batch one. Total observed = 5, accepted = 4, rejected = 1, units = 9. Notice that `units=0` is valid. Rejecting falsey units would introduce silent data loss. With `max_records=5`, the last store record remains unconsumed; the report does not claim whether there are further records. If the caller needs an exact completion flag, design a separate bounded protocol or use reliable source metadata. A lookahead would change the no-extra-pull contract.

### 12.3 Correctness and resource reasoning

For each report, observed = accepted + rejected; sum of run counts = accepted; sum of run totals = units; each run count is positive; consecutive runs have different service labels. All batch numbers are consecutive and all raw counts are positive and no greater than batch_size. The sum of observed counts never exceeds max_records. Every accepted input appears in exactly one run, in arrival order by service-run boundaries. Compare runs against an independent plain loop rather than just checking sums (wrong ordering can preserve totals).

If r records are pulled and b is the configured batch width, time is O(r + traversed sources), assuming bounded tuple fields, constant-time input operations and simple fixed service comparisons. Working storage is O(b) references plus one report's O(b) run state. This excludes the original source containers, caller-retained reports, record payloads, and any external buffering. The bounded integer ranges keep totals small. The source tuple holds at most eight references; the caller can still pass a large pre-materialized source, so this is not a guarantee of total process memory. Using the nested generator allows processing to pause between reports; the current batch remains retained until processing resumes or the generator is closed. If a source raises during `batched`, the incomplete batch may have consumed raw records without a report. The caller must not count those as successful; no resume guarantee is offered.

### 12.4 Unit tests

Save the next block as `test_event_batches.py` beside `event_batches.py`. Run `python -m unittest -v test_event_batches` and `python -O -m unittest -v test_event_batches`. Both modes must enforce input validation. `unittest` uses checks that remain active under optimization. The minimal test class syntax is a bridge to Module 09/10; you do not need advanced OOP to read the test methods.

```python
import unittest
from itertools import repeat
from event_batches import iter_batch_reports, valid_record


class BatchTests(unittest.TestCase):
    def test_fixture(self):
        rows = ([('api', 2), ('bad', 9), ('api', 3)],
                [('worker', 4), ('api', 0), ('store', 8)])
        result = list(iter_batch_reports(rows, batch_size=3, max_records=5))
        self.assertEqual(result, [
            {'batch': 1, 'observed': 3, 'accepted': 2, 'rejected': 1,
             'units': 5, 'runs': (('api', 2, 5),)},
            {'batch': 2, 'observed': 2, 'accepted': 2, 'rejected': 0,
             'units': 4, 'runs': (('worker', 1, 4), ('api', 1, 0))},
        ])

    def test_adjacent_not_global(self):
        rows = ([('api', 1), ('worker', 2), ('api', 3)],)
        report = next(iter_batch_reports(rows))
        self.assertEqual(report['runs'], (('api', 1, 1),
                         ('worker', 1, 2), ('api', 1, 3)))

    def test_batch_boundary(self):
        rows = ([('api', 1)] * 3,)
        reports = list(iter_batch_reports(rows, batch_size=2))
        self.assertEqual([r['runs'] for r in reports],
                         [(('api', 2, 2),), (('api', 1, 1),)])

    def test_invalid_and_boundary_records(self):
        for row in [None, (), ('api',), ('api', 1, 2), ['api', 1],
                    ('api', True), ('api', -1), ('api', 1001),
                    ('api', 2.0), ('API', 1), ([], 1)]:
            with self.subTest(row=row):
                self.assertFalse(valid_record(row))
        self.assertTrue(valid_record(('api', 0)))
        self.assertTrue(valid_record(('store', 1000)))

    def test_all_rejected(self):
        report = next(iter_batch_reports(([None, ('bad', 1)],)))
        self.assertEqual(report, {'batch': 1, 'observed': 2,
                         'accepted': 0, 'rejected': 2, 'units': 0, 'runs': ()})

    def test_configuration_eager(self):
        for options in [{'batch_size': 0}, {'batch_size': True},
                        {'batch_size': 65}, {'max_records': -1},
                        {'max_records': 1001}, {'max_records': False}]:
            with self.subTest(options=options):
                with self.assertRaises(ValueError):
                    iter_batch_reports((), **options)
        with self.assertRaises(ValueError):
            iter_batch_reports([])
        with self.assertRaises(ValueError):
            iter_batch_reports(([],) * 9)

    def test_empty_and_zero_budget(self):
        self.assertEqual(list(iter_batch_reports(())), [])
        self.assertEqual(list(iter_batch_reports(([], []))), [])
        def must_not_read():
            raise RuntimeError('unexpected pull')
            yield None
        self.assertEqual(list(iter_batch_reports((must_not_read(),),
                         max_records=0)), [])

    def test_no_extra_pulls_and_lazy_construction(self):
        pulled = []
        def source():
            for value in range(7):
                pulled.append(value)
                yield None if value < 2 else ('api', value)
        it = iter_batch_reports((source(),), batch_size=2, max_records=5)
        self.assertEqual(pulled, [])
        self.assertEqual(next(it)['rejected'], 2)
        self.assertEqual(pulled, [0, 1])
        self.assertEqual([r['observed'] for r in it], [2, 1])
        self.assertEqual(pulled, [0, 1, 2, 3, 4])

    def test_infinite_source(self):
        reports = list(iter_batch_reports((repeat(('store', 1)),),
                       batch_size=64, max_records=1000))
        self.assertEqual(len(reports), 16)
        self.assertEqual(reports[-1]['observed'], 40)
        self.assertEqual(sum(r['units'] for r in reports), 1000)

    def test_source_failure_propagates(self):
        def broken():
            yield ('api', 1)
            yield ('api', 2)
            yield ('store', 3)
            raise OSError('synthetic failure')
        reports = iter_batch_reports((broken(),), batch_size=2)
        self.assertEqual(next(reports)['units'], 3)
        with self.assertRaises(OSError):
            next(reports)

    def test_source_order(self):
        result = list(iter_batch_reports(([], [('worker', 2)], [],
                                          [('api', 1)]), batch_size=1))
        self.assertEqual([r['runs'] for r in result],
                         [(('worker', 1, 2),), (('api', 1, 1),)])


if __name__ == '__main__':
    unittest.main()
```

Expected result: eleven test methods pass in each mode. The runtime duration is variable. Review the tests before running them: `test_no_extra_pulls_and_lazy_construction` instruments the source, not just its output; `test_infinite_source` uses a finite cap and exercises the maximum permitted record count; `test_source_failure_propagates` proves prior complete reports remain available while a later failure is not suppressed. The zero-budget generator is designed to raise immediately if pulled, but is never supposed to be pulled. If this test fails, do not increase the budget to make it pass; fix the implementation.

### 12.5 Guided variations and debugging

1. Change only batch_size from 3 to 2 in the fixture. On paper predict raw groups `[api,bad]`, `[api,worker]`, `[api]`. The observed totals should be 2, 2, 1; overall accepted/rejected/units remain 4/1/9. Confirm the different run boundaries.
2. Change max_records to 0, 1, 6, and 10. Predict how many raw records are consumed and the number of reports. Test that a budget above the finite source length does not create an empty report.
3. Insert a valid zero-unit record and a Boolean unit. Explain why the first is accepted and the second is rejected. Test the boundaries independently.
4. Replace the first source with a trusted generator logging each pull. Consume exactly one report and stop; explain the source position and how the caller retains resource ownership. If using real files later, keep processing inside the owning `with` block and close the file regardless of early termination.
5. Introduce one temporary defect in a scratch copy (e.g. `groupby(sorted(accepted, key=...), ...)` or move filtering before the raw limit). Run the unchanged suite and identify which test detects it. Restore the correct code and rerun. Never run an intentionally unbounded mutation with an infinite fixture without an external timeout; prefer a finite probe or an isolated process with a timeout. Do not weaken tests or hide failures.

Deliverables: temporary scripts, interpreter and commands, fixture/output comparison, test transcript for both modes, pull trace, a written explanation of group semantics, raw cap and failure propagation. Acceptance: all eleven tests pass; reproduce one extra negative case and one independent ordering case; explain memory assumptions and why a prefix is not a completeness guarantee without AI. Cleanup: remove only scratch scripts/bytecode you own after recording evidence. No network or persistent system changes are necessary.

## 13. Independent exercises (solutions withheld)

Attempt these without AI-generated code. Use the Python 3.13 scratch environment from §2, only synthetic data and standard library. Each exercise must include a small contract, manually predicted outputs, an implementation, normal/boundary/negative tests, actual execution evidence and a teach-back. Where a failure arises, trace the source pulls before modifying the implementation. No new curriculum directories are required. The hints are deliberately graduated; attempt the problem before opening the next hint. No complete independent solutions are supplied.

### Exercise 1 — Bounded observation selection

**Level:** beginner; §4–6. **Purpose:** prove that selection does not exceed an input budget. **Prerequisites:** predicates, loops, `islice` and exception validation.

Implement `select_even(source, *, max_raw)` yielding only even exact integers from the first max_raw raw items. `max_raw` must be an exact int from 0 to 100, validated before iteration starts; reject negative and Boolean options. The source is trusted and each pull terminates; wrong-type values including bool are ignored. Retain order and duplicates. Do not materialize all source values. For `[1, 2, True, 4, 6]` and max_raw=4, output `[2, 4]`; for an infinite counter starting at 1 and max_raw=5, output `[2, 4]`. A zero budget produces no results and pulls nothing. Test a source that raises after its third value with max_raw=3 (must not encounter the failure) and max_raw=4 (must propagate). Record actual pull counts with a small instrumented generator. Complexity should scale with inspected values, with small bounded working state apart from the source and caller output.

Hints: (1) Which limit belongs before the predicate? (2) A normal function can validate and return a lazy iterator. (3) Use a traced generator rather than measuring runtime to verify consumption. Acceptance: exact outputs, no extra pull, no unbounded negative test, and explain why an output count is not an input count.

### Exercise 2 — Positional alignment without silent truncation

**Level:** intermediate; §7. **Purpose:** distinguish genuine missing values from padding. **Prerequisites:** tuples, identity, `zip_longest`, validation.

Implement `align(left, right, *, max_pairs)` returning at most max_pairs positional triples `(index, left_state, right_state)`. Use one-based indices, each state a pair `(present, value)` with Boolean present; missing uses `(False, None)`, real None uses `(True, None)`. Require exact integer max_pairs in 0–20 before iteration. Inputs are trusted bounded-value iterables. Do not read beyond the requested pair prefix. Use a private sentinel, not `None`, for padding. Do not compare unrelated data values. For `[None, 7]`, `['x']`, max_pairs=3, output `[(1,(True,None),(True,'x')), (2,(True,7),(False,None))]`. Test empty sources, left shorter, right shorter, equal lengths, actual None on either side, invalid configuration, and a bounded prefix of infinite input. The expected work is O(p) for p emitted pairs plus termination checks; working state should not grow with total input length. Source failures propagate; completed outputs remain observable. Use only synthetic values and avoid real I/O.

Hints: (1) Pairing and missing-value encoding are separate tasks. (2) An object used as a sentinel can be tested with identity. (3) Apply the cap to the paired iterator and instrument each source independently. Acceptance: no loss of genuine None, no unmatched tail beyond the prefix limit, and explanation of positional alignment versus keyed join.

### Exercise 3 — Adjacent state runs and cumulative changes

**Level:** intermediate; §8. **Purpose:** preserve transitions in event order. **Prerequisites:** `groupby`, `pairwise`, `accumulate`, bounded lists and integer arithmetic.

Implement a function that accepts a list or tuple of at most 100 synthetic states, each one of `idle`, `busy`, `failed`. Reject invalid type/state before producing any result; do not mutate input. Return a dictionary with `runs` as a tuple of `(state, count)` pairs, `transitions` as the number of adjacent state changes, and `cumulative` as the tuple of cumulative run lengths. For `['idle','idle','busy','idle']`, runs are `(('idle',2),('busy',1),('idle',1))`, transitions=2, cumulative=`(2,3,4)`. Empty input gives empty tuples and zero transitions. Include repeated nonadjacent keys, all-equal values, alternating states, wrong-type values and oversized input. Compare with a hand-written loop oracle. Time should be linear; retaining runs and cumulative outputs may be O(n). Do not claim constant memory for the returned report. All data remains local.

Hints: (1) A change in key defines a run boundary. (2) A single-pass pairwise comparison counts state changes. (3) Compute the cumulative count from completed runs. Acceptance: invariants (run lengths sum to input length, no adjacent identical runs, final cumulative equals length when nonempty) and oracle equality. Explain why sorting input would destroy the desired transitions.

### Exercise 4 — Bounded configuration-grid planner

**Level:** advanced within scope; §10. **Purpose:** prevent combinatorial work from bypassing resource limits. **Prerequisites:** finite lists, cardinality, `product`, `math.prod`, exceptions.

Implement `plan_grid(pools, *, limit)` for a tuple of at most four tuples of at most eight bounded string choices (1–20 ASCII characters each; duplicate choices rejected within each pool). Allow empty pools and zero pools, with their mathematical semantics. Limit must be an exact int in 0–100. Validate the entire small configuration before constructing `product`; compute theoretical cardinality; reject a grid whose total cardinality exceeds limit rather than silently truncating. Return a lazy iterator of configurations. For `(('cpu','gpu'),('small','large'))` and limit 4, produce four tuples in rightmost-fastest order. For the same input and limit 3, raise `ValueError` before enumeration. For `()` with limit 1, output `[()]`; for `((),('a',))` with limit 0, output `[]`. Reject wrong type, excessive dimensions, duplicate labels, oversized strings and Boolean limits. Test on tiny synthetic grids only; do not execute actual model jobs. Complexity includes validating pool elements and producing every selected tuple; explain why lazy output does not eliminate the cardinality cost.

Hints: (1) Multiplication identity is one for zero factors. (2) Check sizes before reading pool contents or enumerating. (3) Compare enumeration with nested loops for a two-pool case. Acceptance: all boundary cases pass, no work occurs for rejected configurations, and demonstrate the difference between the empty product and a product containing an empty pool.

## 14. Integrated mini-project — incremental batch audit CLI

This is a small independent project slice, not a replacement for `Projects/01-standard-library-file-and-time-toolkit.md`. Its purpose is to transfer the lesson into practical structured-data workflows. Build a local audit utility that reads a private synthetic JSONL fixture and emits one JSON object per bounded raw batch, plus a final count summary on stdout only on successful completion. Reuse the guided lab's semantics or implement an independently defended equivalent. Do not require external dependencies or a real service.

### 14.1 Requirements and architecture

- CLI options `--batch-size` (1–64) and `--max-records` (0–1000), with strict validation before opening input; `--input` names a learner-owned scratch file. Use `argparse`, `json`, and `itertools`; reuse Module 07 path, encoding and safe CLI practices.
- Synthetic file policy: UTF-8, one JSON object per line, max 64 KiB raw bytes per line, max 1 MiB logical bytes accepted for processing, and no more than 1,000 observed lines. Use bounded binary `readline` with a size limit (or equivalent controlled chunks); request at most the smaller of the remaining byte budget and the line limit, plus one byte to detect an over-limit record. That single detection byte is not accepted for processing. Check limits before decoding, and define whether final newline is optional (this project allows it). Buffered I/O may prefetch additional physical bytes; the logical line/prefix contract is not a physical disk-read guarantee. A line-size or total-byte violation is fatal because the record boundary cannot safely be accepted under this policy. A normal-sized malformed UTF-8/JSON line or schema-invalid object is a rejected raw record. Never echo contents or exception details containing raw payloads.
- Schema: exactly the two keys `service` and `units`, with the same value rules as the guided lab. Decide and document duplicate JSON object key and nonstandard numeric constant handling; prefer rejecting both explicitly before converting to tuple. Every raw line counts, including blank/invalid lines. Preserve order. No logical record after the raw prefix is requested from the reader. Do not assume the prefix is the entire file.
- Use a context-managed input handle. Keep the pipeline's consumption inside the file lifetime. The file remains unchanged. On fatal error, diagnostics go to stderr and the exit status is nonzero; earlier successfully emitted batch lines may exist, but no final successful summary is emitted. Document partial-publication semantics. No automatic retry or overwrite.
- Output batch object uses the guided lab report schema; JSON serializes run tuples as arrays. A final object distinguishes itself with `type: "summary"` and includes `observed`, `accepted`, `rejected`, `units`, `raw_limit_reached` (observed equals the configured max), and `scope: "prefix"`. This last flag does not imply that extra records exist. On successful empty input or zero cap, output only the summary. Source path errors are fatal. A positive max_records and exactly that many lines cannot distinguish true EOF from a longer source without lookahead, so do not label it complete-file coverage.

```text
CLI validates options --> open private input in context
                              |
                  bounded raw line reader + byte budget
                              |
                   decode / parse / validate or reject
                              |
                    cap raw records, batch and group
                              |
                  JSONL batch output + prefix summary
                              |
                      close input on every exit
```

Implementation order: design contract and test fixtures first, build bounded reader and parse adapter, independently test parse results, connect the batch reporter, add CLI/exit codes, then test stdout/stderr and cleanup. The guided code accepts tuple records; adapt each invalid line to a rejected sentinel such as `None`. Keep raw limit upstream of any filtering. With a generator reader, cap pulls before requesting another line; do not rely on a downstream accepted-count limit. A fatal byte-limit failure propagates rather than masquerading as a rejected record or EOF. For stdout failure, do not claim successful publication. Run only in a scratch directory; if a file is not your synthetic fixture, do not process it.

### 14.2 Fixture and acceptance cases

Create `events.jsonl` in the scratch folder (not the curriculum tree), exactly the following six lines, each with newline:

```jsonl
{"service":"api","units":2}
{"service":"bad","units":9}
{"service":"api","units":3}
{"service":"worker","units":4}
{"service":"api","units":0}
{"service":"store","units":8}
```

With batch-size 3 and max-records 5, expected batch observed counts are 3 and 2, accepted counts 2 and 2, rejected counts 1 and 0, units 5 and 4. Expected summary observed=5, accepted=4, rejected=1, units=9, raw_limit_reached=true, scope=prefix. Last record is not consumed. Design the tests before implementation. Additional cases: empty file; zero cap; malformed JSON; invalid UTF-8 from a tiny synthetic byte sequence; oversized line using a deliberately small configurable test budget; malformed schema; duplicate key; invalid config; missing file; source error inside an entered context; verify source bytes unchanged; count reconciliation; exact ordering and no extra logical line pull; parse every output line as JSON; ensure failure never emits success summary. Test `python -O` as well. Use bounded fixtures and no production logs.

Deliverables: local source and test scripts, fixture, contract, commands, expected/actual comparisons, exit statuses, cleanup evidence, and a short architectural decision record for prefix semantics and partial publication. Keep raw-line limits and result budgets explicit. For full input coverage or transactional output in future production designs, use a durable sink and an explicit completion protocol; neither is assumed here. Do not add paid APIs, databases, containers, distributed frameworks or additional infrastructure. Independent acceptance requires all tests above, a teach-back on lazy resource ownership, and a changed fixture solved without AI. Delete only your own temporary files after review. No complete implementation is provided.

## 15. Troubleshooting, safety, version compatibility and real-world transfer

### 15.1 Debugging checklist

| Symptom | Likely mechanism | Verify / correct |
|---|---|---|
| Second traversal empty | Iterator exhausted | Check identity with `iter(x) is x`; recreate only if source can be repeated. |
| Filter never produces the next result | No matching value yet or source blocked | Trace bounded raw pulls; apply raw cap before predicate; separate I/O deadline. |
| Boundary record missing | `takewhile` consumed failing item | Use explicit loop with retained boundary if required. |
| Earlier group empty | Shared `groupby` source advanced | Consume group in the outer loop; materialize only bounded groups. |
| Repeated key appears in multiple groups | Nonadjacent keys | Decide run grouping or global aggregation; never sort blindly. |
| Fewer labels than features | Default `zip` truncation | Use strict zip for equal-length contract; verify full consumption. |
| True None looks missing | Fill-value collision | Use a fresh sentinel and identity. |
| Batch error occurs at end | Strict mode encounters short final batch | Choose contract and stage side effects; prior outputs remain. |
| Memory grows even though using iterators | `tee` lag, `cycle` pool, materialized sink, growing state | Bound lag/input size; inspect each stage and source. |
| `product` never starts | Unbounded pool collection | Validate finite pool size before constructing. |
| Unexplained `ValueError` on slicing | Negative indices or zero stride | Validate start, stop, step; use sequence slicing for reverse. |
| `ImportError` for batched | Runtime below 3.12 | Verify interpreter; use authorized baseline or explicit fallback. |
| `TypeError` for strict batched keyword | Python 3.12 | Strict batching requires 3.13. |
| Source closed while consuming | Iterator escaped resource scope | Consume within owner context; don't return a lazy reader after closing file. |

Systematic procedure: reproduce with the smallest finite fixture; write the expected output and expected source-pull sequence; identify which stage consumes, buffers or filters; inspect one stage at a time without exhausting the original accidentally; check exception type and traceback; correct a minimal cause; rerun both the failing case and regression cases. A debug print can itself change timing or consume a shared iterator if it materializes it. Never print private records for diagnosis. Use counts, row positions and stable reason categories.

### 15.2 Version and environment notes

| API / behavior | Version boundary | Policy for this lesson |
|---|---|---|
| Core iterators, `chain`, `groupby`, `islice`, `product`, `tee` | Available on Python 3.13 | Use documented contracts, not private CPython layout. |
| `accumulate(initial=...)` | 3.8+ | Non-None initial emits one extra value. |
| `pairwise` | 3.10+ | Prefer directly on baseline. |
| `zip(strict=True)` | 3.10+ | Use for required equal lengths. |
| `batched` | 3.12+ | Standard short-final-batch behavior. |
| `batched(strict=True)` | 3.13+ | Use only where short tails must be rejected. |

Run all promised versions independently if distributing a library. Do not infer support from a documentation URL alone; check the executing interpreter. Do not install a similarly named third-party package to fix a missing standard-library API. Pin the supported interpreter range in future packaging modules. CPython implements many itertools types natively; exact allocation sizes and buffering internals are implementation details. The conceptual pull model describes visible behavior, not a guaranteed object layout. Timing and allocation observations vary by OS, interpreter and workload.

### 15.3 Production applications and limits

| Engineering domain | Application | Additional considerations |
|---|---|---|
| Software/backend engineering | Batch input validation; pair configuration columns | Transactional boundaries, schemas, backpressure and timeouts. |
| Data engineering | Concatenate partitions; incrementally aggregate adjacent sorted keys | Partitions may be out of order; global aggregation may require shuffle or disk-backed state. |
| DevOps/SRE | Detect transitions, calculate deltas, process bounded log windows | Event time versus arrival time, clock selection, retention and safe redaction. |
| Machine learning | Batch feature records and labels; pair feature vectors with targets | Strict alignment, leakage controls, shuffling policy, reproducible dataset versions. |
| MLOps | Create small test matrices and compare evaluation configurations | Candidate cost, validation split, hardware and measurement controls. |
| Generative AI / agents | Batch embedding requests, limit tool-result processing | Token and byte limits, authorization, retries and side-effect idempotency; a prefix is not a safe decision by itself. |
| AI infrastructure | Batch work, maintain bounded local pipeline state | Scheduling fairness, device memory, worker failure and durable queues are separate concerns. |

A model-training pipeline may need randomization, multiple epochs and high-throughput loading; itertools cannot provide all those requirements. Later frameworks are chosen because of requirements such as parallel workers, tensor collation, persistence and distributed state, not merely because a dataset is large. Start with a clear contract and verified local behavior before increasing infrastructure complexity. Use explicit loops where they better express state transitions or error recovery.

## 16. Knowledge assessment (attempt before requesting solutions)

Write concise explanations and executable probes where indicated. Do not use the guided implementation as a substitute for independently solving a new task.

1. Distinguish iterable, iterator and generator. Is every iterable re-iterable?
2. What does `iter(it) is it` tell you about a compliant iterator?
3. Explain what happens when `next(it)` encounters exhaustion and when it encounters OSError.
4. Predict two successive `list()` calls on a consumed one-shot iterator.
5. Explain why constructing a generator expression is not a complete processing benchmark.
6. Compare `chain(*sources)` and `chain.from_iterable(sources)` for a lazy outer source.
7. What happens to a second source if the first chained source is infinite?
8. Trace `list(islice(iter(range(10)), 1, 8, 3))`; how far does the source advance when fully consumed?
9. Why does an output cap after filtering not necessarily bound input work?
10. What difference does a negative step make to `count` versus `islice`?
11. Why might `repeat([])` cause shared mutation bugs?
12. Why can `cycle` require unbounded storage?
13. Compare `filter`, `filterfalse`, `compress`, `takewhile` and `dropwhile`.
14. Trace the failing boundary item of `takewhile`; can it be recovered by the next pull?
15. What does `zip(strict=True)` verify, and when does it raise?
16. Why must `zip_longest` use a sentinel when None is valid data?
17. Explain the behavior of `batched` on 0, 1, 5 and 6 items with size 3.
18. What does strict batching guarantee? What does it not guarantee about prior side effects?
19. Predict `groupby('AABAA')` group keys and sizes.
20. Why can group iterators become unavailable after advancing the parent?
21. When would a dictionary be more appropriate than `groupby`?
22. How many pairs does `pairwise` emit from n values? Test n=0 and n=1.
23. Predict `accumulate` on an empty source with and without initial=0.
24. Explain how `starmap` differs from `map` and partial application.
25. Explain how tee buffering depends on branch consumption and why it is not a durable queue.
26. Compute the cardinalities of product, permutation and combination for five positions selecting two; distinguish value duplicates.
27. Why can an output `islice` around `product` fail to bound input work?
28. Explain why O(b) batch state is not an absolute memory limit in bytes.
29. Trace the guided lab's accepted/rejected counts for a batch containing only malformed rows.
30. Modify the guided lab's tests to check a new failure at a raw-limit boundary; explain the expected result without executing first.

Self-review: choose any five questions covering different areas and answer from first principles without reading earlier sections. Explain why incorrect alternatives are incorrect. For code questions, include tests and a consumption trace. Revisit the relevant section for each failed question, then repeat with changed inputs. Solutions to independent assessment questions are intentionally withheld until you attempt them.

## 17. Mastery verification and evidence

### 17.1 Lesson gate (proposed local learning criteria)

| Required competency | Observable evidence |
|---|---|
| Iteration semantics | Explain iterator exhaustion and show a traced source with no accidental second consumption. |
| Bounded iteration | Correctly implement Exercise 1, prove the raw cap with pull counts and test zero budget. |
| Pairing and batching | Reproduce strict and non-strict mismatch behavior; pass Exercise 2 tests. |
| Group semantics | Demonstrate adjacent vs global aggregation and complete Exercise 3. |
| Candidate growth | Compute cardinality and pass Exercise 4 boundary/invalid tests before constructing product. |
| Guided program correctness | All eleven unit tests pass in normal and optimized execution, with a new independently designed test. |
| Integrated transfer | Complete the independent audit mini-project with output, failure and cleanup evidence. |
| Independent defense | Reimplement a bounded batch variant without AI, explain every line, predict source pulls and debug one injected defect. |
| Safety and resources | Explain source ownership, prefix limits, byte budgets, infinite-iterator hazards and retained state. |

Suggested local assessment: answer at least 24 of 30 knowledge questions correctly on first independent review, then remediate all misses. All critical safety/correctness requirements (raw cap, invalid-input handling, failure propagation, no false completeness, cleanup, no weakened tests) must pass regardless of score. This is an instructional gate; actual stage governance and approved templates take precedence. Neither reading nor running guided code proves mastery. Mark each item not started, in progress, blocked, or passed with observed evidence. Do not advance until you can defend the independent variant and repair failures. Repeat a short trace exercise after one day and one week.

### 17.2 Evidence template for your own work

| Field | Learner entry |
|---|---|
| Lesson and revision | |
| Python version, interpreter path and OS | |
| Dependencies (standard library only) | |
| Input fixture, schema and budget | |
| Command and execution mode | |
| Manual expected results / pull counts | |
| Actual results / test transcript | |
| Failed check and root cause | |
| Correction and regression result | |
| Resource lifetime and cleanup observation | |
| AI use and independent work completed | |
| Known limitations and follow-up | |
| Gate status with evidence | |

Use approved shared evidence, code-review, test-plan and safety templates where available. Never invent a passing result or label an unexecuted exercise as verified. Record your own results rather than copying an author's test summary. For AI-assisted coding, first write the contract and tests independently; review each proposed API and code change; compare results to an independent plain-loop oracle; preserve negative cases; reject test deletion, blanket exception swallowing, and fake performance claims. Verify actual source-pull count, not merely final output. Change an input, diagnose an unexpected result and explain it without AI. Keep real credentials, personal data and confidential logs out of all examples.

### 17.3 Handoff

This lesson completes the iteration-recipes portion of SC02. Continue to `08-operator-and-functional-composition.md` only after the applicable learning requirements have been satisfied. That topic will expand named callable transformations and extraction helpers; the current lesson already provides the iterator pipeline in which they can operate. Later Module 12 owns deeper iterator and generator implementation and cleanup; DSA owns formal combinatorial and streaming algorithm analysis; Modules 19 and 21 own concurrency and profiling. The main takeaway is that a correct lazy pipeline has an explicit input contract, consumption model, stopping condition, storage budget, failure policy and verifiable output—not simply an iterator in place of a list.
