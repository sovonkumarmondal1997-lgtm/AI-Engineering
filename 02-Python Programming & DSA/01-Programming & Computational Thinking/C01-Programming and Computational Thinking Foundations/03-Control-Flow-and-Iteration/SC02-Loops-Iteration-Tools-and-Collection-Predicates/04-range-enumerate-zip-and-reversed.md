# 04 — Range, Enumerate, Zip and Reversed

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC02-Loops-Iteration-Tools-and-Collection-Predicates/`  
**Level:** Beginner → independent foundational programming  
**Estimated study time:** 3–4 hours, plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

In the previous lesson you learned to repeat instructions using `for` and `while`. A loop answers the question *how do I repeat work?* This lesson answers a more specific question: *what should the loop receive at each repetition?* Sometimes you need a sequence of integer positions, sometimes a record with its position, sometimes corresponding values from several collections, and sometimes the existing records in reverse order. Python provides built-in tools for each of these patterns. Selecting the right tool reduces manual counter management and makes the intended behavior easier to review.

Consider an ML engineer evaluating predictions against known labels. The engineer must associate each prediction with its correct label, detect missing records, report the position of a failure, and inspect recent records. A program that runs without raising an exception may nevertheless calculate a meaningless evaluation metric if the pairing is wrong. Iteration tools are therefore not just syntactic conveniences: they encode assumptions about data order, shape and completeness.

After this lesson you should independently be able to:

- Predict the integer values represented by any small `range`, including descending and empty ranges; explain its exclusive stop.
- Distinguish a reusable sequence from a consumable iterator and from a materialized list.
- Use `enumerate` to obtain a counter and a value without manually maintaining a counter.
- Pair two or more iterables with `zip`, explain its truncation behavior, and detect unequal lengths using `strict=True` on Python 3.10 and later.
- Explain when strict length checking is performed and why equal lengths do not establish semantic alignment.
- Traverse supported objects with `reversed` without changing their order; distinguish reverse traversal, in-place reversal and descending sorting.
- Choose appropriate tools for a bounded business problem, predict outputs, and test normal, empty, boundary and failure cases.
- Describe the time and memory trade-offs of iteration and materialization.

### 1.1 Prerequisite diagnostic

Review [File 03 — For and While Loops](03-for-while-loops-and-loop-control.md), Module 02's lists, tuples, indexing, integer arithmetic and mutability lessons, and the conditional guards in [File 01](../SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md). Before continuing, answer:

1. What are the valid nonnegative indices of a list of length three? (0, 1, 2.)
2. Does assigning `b = a` copy the list stored by `a`? (No.)
3. What is the difference between a loop that executes zero times and one that executes once? (The former never enters its body.)
4. What does `next(iterator, "END")` do when no more items are available? (Returns the supplied default.)
5. Why does a type check precede an integer comparison on potentially invalid data? (It avoids operations on incompatible values.)

If you cannot explain these answers, revisit the responsible prerequisite rather than memorizing the following syntax.

### 1.2 Study environment and method

Use a local disposable workspace with Python 3.12 as the reference language version. Record the actual interpreter with `python --version`, `python3 --version` or `py -3 --version`, depending on your system. Each fenced `python` example is a separate complete script; save it to its own `.py` file and execute it with your interpreter. The `text` blocks show expected output or conceptual representations, not commands. A small number of examples catch exceptions deliberately; `try` runs the operation and `except` handles only the named exception type. Detailed exception design belongs to a later module.

Use the sequence predict → trace → execute → compare → explain → independently vary. Write expected outputs before running each script. All fixtures are synthetic, small and local. No dependency installation, network, secrets, administrator privileges or paid services are needed. Never materialize an unbounded iterator or a huge range into a list merely to inspect it.

## 2. The common execution model

An iterable supplies an iterator. The iterator maintains the position of a traversal and supplies items on request. A `for` loop obtains an iterator and repeatedly requests the next item until normal exhaustion. An iterator can itself be used as an iterable, but it generally represents one traversal, not a fresh copy of the data. A list is a collection; a range is an immutable sequence; `enumerate`, `zip` and `reversed` produce iterators.

```text
Iterable / sequence
       |
      iter
       v
    Iterator -- next --> current value --> loop body
       ^                                      |
       +----------- request next item --------+
       |
       +-- exhaustion --> loop finishes
```

The diagram describes ordinary synchronous traversal. Errors other than normal exhaustion are not silently converted into successful completion. A loop may also stop early due to control transfer such as `break`.

| Tool | What the caller supplies | Item delivered | Result object |
|---|---|---|---|
| `range` | Integer start, stop, step | Integer | Immutable reusable sequence |
| `enumerate` | Iterable, optional initial count | Tuple of count and item | Iterator |
| `zip` | Zero or more iterables | Tuple with one item from each | Iterator |
| `reversed` | Object supporting reverse iteration | Item from reverse traversal | Iterator |

The following example separates the reusable object from the traversal state. The default passed to `next` is used only on normal exhaustion; it does not catch arbitrary errors. Here the string `END` cannot be one of the range's integer items.

```python
numbers = range(3)
first = iter(numbers)
second = iter(numbers)
print(next(first), next(first), next(second))
print(list(first))
print(next(first, "END"))
print(list(numbers))
```
Expected output:
```text
0 1 0
[2]
END
[0, 1, 2]
```

Notice that `list(first)` consumes the remaining element of that iterator. `list(numbers)` starts a new traversal of the range. The same principle explains why logging a preview by converting an iterator to a list can accidentally leave nothing for subsequent processing. For an iterator `it`, `iter(it)` returns that iterator itself, not a reset traversal.

## 3. `range()` — integer progressions

### 3.1 Meaning and arguments

`range` is a built-in type whose instances describe regular integer sequences. The three common constructor forms are:

| Form | Meaning | Example values |
|---|---|---|
| `range(stop)` | Start at zero, advance by one | `range(4)` → 0, 1, 2, 3 |
| `range(start, stop)` | Start at `start`, advance by one | `range(2, 5)` → 2, 3, 4 |
| `range(start, stop, step)` | Advance by the specified nonzero step | `range(1, 6, 2)` → 1, 3, 5 |

Arguments are positional integers or objects supporting integer-index conversion (`__index__`). Ordinary floats, including `3.0`, are not accepted. A step of zero is invalid. The default start is zero and default step is one. The stop is exclusive regardless of direction. The first value is included only if it satisfies the direction-dependent boundary condition.

Mathematically, the value at nonnegative position `i` is `start + i * step`. For positive steps, values must be strictly below `stop`; for negative steps they must be strictly above `stop`. This is an arithmetic progression, not a floating-point sampling function.

### 3.2 Trace the progression

Predict `list(range(1, 6, 2))` before you execute the script.

| Position | Candidate | Candidate < 6? | Result |
|---:|---:|---|---|
| 0 | 1 | Yes | Deliver 1 |
| 1 | 3 | Yes | Deliver 3 |
| 2 | 5 | Yes | Deliver 5 |
| 3 | 7 | No | Finish |

This is a conceptual trace of the sequence, not a claim about the exact machine instructions used by Python. The range object itself does not store a list of these four candidates.

```python
print(list(range(4)))
print(list(range(2, 5)))
print(list(range(1, 6, 2)))
print(list(range(6, 1, -2)))
print(list(range(5, 0, -1)))
print(list(range(0)))
print(list(range(5, 1)))
print(list(range(2, 2, -1)))
```
Expected output:
```text
[0, 1, 2, 3]
[2, 3, 4]
[1, 3, 5]
[6, 4, 2]
[5, 4, 3, 2, 1]
[]
[]
[]
```

A common mistake is using `range(5, 1)` when you intend to count down. Its step defaults to positive one, and the first candidate already violates the boundary. To include the endpoint 1 in a countdown with step -1, use `range(5, 0, -1)`. Do not blindly adjust every stop by one; first specify the direction, step and inclusion requirement.

### 3.3 Counting values without constructing them

For positive step `s` and `start < stop`, the number of values is the smallest integer greater than or equal to `(stop - start) / s`. With positive integer arithmetic this is `(stop - start + s - 1) // s`. If the direction is invalid or the endpoints are equal, there are zero values. For a negative step, let `d = -step`; if `start > stop`, the corresponding count is `(start - stop + d - 1) // d`, otherwise zero. Avoid floating-point division in this formula: very large integers could lose precision when converted to floats.

Example: `range(1, 6, 2)` has `(6 - 1 + 2 - 1) // 2 = 3` values. Its final value is `1 + (3 - 1) * 2 = 5`. An empty range has no final value. For ordinary ranges `len` directly supplies the count; extremely large ranges may have a mathematical length beyond the interpreter's supported `len` result.

### 3.4 Sequence behavior and memory

A range supports indexing, negative indices, slicing, integer membership, equality by represented sequence and repeated traversal. The object is immutable. Slicing a range produces another range. It is not a list, and `range` does not provide list mutation operations. The range stores a compact progression description, not one stored element per position. Under the usual bounded-integer model, its storage is constant with respect to the count represented. Arbitrarily large integers require more bits, so this is not an absolute byte-size guarantee.

```python
positions = range(0, 12, 3)
print(positions.start, positions.stop, positions.step)
print(len(positions), positions[0], positions[-1])
print(6 in positions, 7 in positions)
print(list(positions[1:3]))
print(range(0, 3, 2) == range(0, 4, 2))
print(list(positions), list(positions))
```
Expected output:
```text
0 12 3
4 0 9
True False
[3, 6]
True
[0, 3, 6, 9] [0, 3, 6, 9]
```

`positions[-1]` means the last value, not the integer -1. A range may be enormous even though its object is small. Iterating all elements takes time proportional to the number consumed, and `list(positions)` allocates storage for that many elements. The following demonstration touches only a few positions in a million-element range; it does not allocate a million-element collection.

```python
positions = range(1_000_000)
print(len(positions))
print(positions[0], positions[-1])
print(list(positions[:3]))
try:
    range(1, 6, 0)
except ValueError:
    print("zero step rejected")
try:
    range(3.0)
except TypeError:
    print("float rejected")
try:
    print(range(0)[0])
except IndexError:
    print("empty index rejected")
```
Expected output:
```text
1000000
0 999999
[0, 1, 2]
zero step rejected
float rejected
empty index rejected
```

### 3.5 When to use it

Use `range` when your algorithm requires integer positions, a repeat count or a fixed stride. For example, process a batch in slices of two rows. A slice excludes its end just as a range excludes its stop; a final partial batch is valid unless your contract requires full batches.

```python
records = ["A", "B", "C", "D", "E"]
chunk_size = 2
for offset in range(0, len(records), chunk_size):
    print(offset, records[offset:offset + chunk_size])
```
Expected output:
```text
0 ['A', 'B']
2 ['C', 'D']
4 ['E']
```

Each output chunk starts at a known offset and contains at most two rows. The final slice is safely shortened by the list's slicing semantics. This is an in-memory illustration, not a streaming pipeline or a network batching implementation. A configurable chunk size should be an exact positive integer within an application-specific limit. If you only need values, prefer direct iteration to `range(len(records))`; use explicit indices where indexing, neighboring positions or slicing is genuinely part of the algorithm.

## 4. `enumerate()` — count and value together

### 4.1 Meaning, signature and unpacking

`enumerate(iterable, start=0)` wraps traversal of an input iterable with a counter. It produces two-element tuples: `(count, item)`. The first counter is `start`; each subsequent counter increases by one. The start must support integer-index conversion. It can be negative, zero or positive, and it does not select a starting position in the underlying iterable. There is no `step` parameter.

A tuple can be unpacked into two names. In `for number, item in enumerate(records)`, Python obtains one tuple, assigns the first element to `number` and the second to `item`, and runs the loop body. It then requests the next tuple.

```python
statuses = ["queued", "running", "done"]
for index, status in enumerate(statuses):
    print(index, status)
print(list(enumerate(statuses, start=1)))
print(list(enumerate(statuses, start=-2)))
print(list(enumerate([], start=7)))
```
Expected output:
```text
0 queued
1 running
2 done
[(1, 'queued'), (2, 'running'), (3, 'done')]
[(-2, 'queued'), (-1, 'running'), (0, 'done')]
[]
```

| Iteration | Count with `start=1` | Value | Physical list index |
|---:|---:|---|---:|
| 1 | 1 | queued | 0 |
| 2 | 2 | running | 1 |
| 3 | 3 | done | 2 |

The count is not necessarily a physical index, persistent record ID, timestamp or database primary key. In a filtered or reversed traversal, the counter describes the current traversal. If you need source positions, attach them before filtering or reversing. If a row already has a durable identifier, preserve it separately.

### 4.2 Why it is better than an incidental manual counter

A manual counter can be appropriate when it measures a specific event rather than traversal position. However, when the purpose is only to number visited rows, manually incrementing it introduces opportunities for skipped increments, accidental reinitialization and off-by-one errors. `enumerate` associates each delivered item with its count before the loop body executes. A `continue` in the body therefore does not prevent advancement to the next count.

```python
records = ["valid", "", "valid"]
for row_number, record in enumerate(records, start=1):
    if record == "":
        continue
    print(row_number, record)
```
Expected output:
```text
1 valid
3 valid
```

The skipped row still has position 2. If you need consecutive accepted-row numbers instead, that is a different requirement: number the accepted collection after filtering, or increment a separate accepted counter. Do not silently conflate the two meanings.

### 4.3 Iterator lifetime

```python
rows = ["alpha", "beta", "gamma"]
numbered = enumerate(rows, start=10)
print(next(numbered))
print(list(numbered))
print(list(numbered))
print(list(enumerate(rows, start=10)))
try:
    enumerate(rows, start=1.5)
except TypeError:
    print("non-integer start rejected")
```
Expected output:
```text
(10, 'alpha')
[(11, 'beta'), (12, 'gamma')]
[]
[(10, 'alpha'), (11, 'beta'), (12, 'gamma')]
non-integer start rejected
```

Creating a fresh enumeration of a reusable list begins a fresh traversal. Creating a fresh enumeration of an already exhausted iterator does not restore the original items. Enumerating a dictionary directly numbers its keys in iteration order; to obtain key/value pairs, enumerate its `items()` view. A set's traversal is not a suitable business ordering contract. Do not use enumeration to generate stable IDs for externally stored data.

## 5. `zip()` — positional alignment of multiple iterables

### 5.1 Meaning and normal behavior

`zip(*iterables, strict=False)` means that you may supply any number of iterable arguments; `strict` is a keyword option. On each successful step it takes one item from each source in argument order and yields a tuple. It does not match IDs, compare values, sort data, calculate a Cartesian product or run concurrent tasks. Here parallel iteration means advancing several sources together, not parallel CPU execution.

```python
names = ["CPU", "RAM", "disk"]
values = [40, 65, 80]
units = ["percent", "percent", "percent"]
for name, value, unit in zip(names, values, units, strict=True):
    print(name, value, unit)
print(list(zip([7, 8])))
print(list(zip()))
```
Expected output:
```text
CPU 40 percent
RAM 65 percent
disk 80 percent
[(7,), (8,)]
[]
```

| Step | First source | Second source | Third source | Produced tuple |
|---:|---|---:|---|---|
| 1 | CPU | 40 | percent | `(CPU, 40, percent)` |
| 2 | RAM | 65 | percent | `(RAM, 65, percent)` |
| 3 | disk | 80 | percent | `(disk, 80, percent)` |
| 4 | Exhausted | Exhausted | Exhausted | No tuple |

For one input, each tuple contains one element, including its tuple comma when represented as Python text. With zero inputs, iteration produces no tuples. An empty source in default mode yields no pairs even if another source has items. Construction of a zip object obtains source iterators; it does not eagerly create every output tuple.

### 5.2 Unequal lengths: silent truncation

By default, zip returns complete tuples only, ending when one input cannot supply another item. This behavior is useful if the shorter input intentionally defines the work budget. It is dangerous when inputs are required to match exactly. For finite inputs of lengths `n1` and `n2`, the number of complete tuples under normal default traversal is `min(n1, n2)`; the general rule for nonempty collections of input lengths is the minimum of those lengths. This describes output count, not necessarily how many individual source items were consumed.

```python
features = [10, 20, 30]
labels = [0, 1]
print(list(zip(features, labels)))
print(list(zip([], labels)))
print(list(zip(labels, features)))
```
Expected output:
```text
[(10, 0), (20, 1)]
[]
[(0, 10), (1, 20)]
```

The third feature is missing from the output. There is no warning. If a model evaluation uses this truncated set, its reported accuracy may have a different denominator than intended. For instance, imagine predictions `[0, 1, 1]` and known labels `[0, 1]`. Two pairs agree, but it would be misleading to claim that all three predictions are correct. The correct action is to report incomplete labels or reject the batch under a completeness contract.

### 5.3 Strict mode and version compatibility

Python 3.10 introduced `strict=True`. With this option, if the inputs exhaust at different positions, iteration raises `ValueError`. Equal-length inputs produce the ordinary zipped tuples. Crucially, the check occurs during consumption; simply constructing a strict zip object does not certify the lengths. A consumer that stops early may never discover the mismatch.

```python
print(list(zip([10, 20], [0, 1], strict=True)))
for left, right in [([10, 20, 30], [0, 1]), ([10], [0, 1]), ([], [0])]:
    pairs = zip(left, right, strict=True)
    print("constructed")
    try:
        for pair in pairs:
            print(pair)
    except ValueError:
        print("length mismatch")
```
Expected output:
```text
[(10, 0), (20, 1)]
constructed
(10, 0)
(20, 1)
length mismatch
constructed
(10, 0)
length mismatch
constructed
length mismatch
```

Observe that previously yielded pairs remain yielded. Strict mode is not transactional. If the loop writes those pairs to a database or performs an irreversible external action, a later error does not undo the earlier work. In a bounded local batch, you can validate lengths in advance for stable sized collections, or stage and fully validate the combined result before publishing. Streaming input requires a separate design for commit boundaries, partial failures and recovery. These advanced engineering topics are deferred.

| Python version | `zip(a, b)` | `zip(a, b, strict=True)` |
|---|---|---|
| 3.9 and earlier | Default shortest-source behavior | Keyword unsupported (`TypeError`) |
| 3.10 and later | Same default behavior | Length mismatch detected when reached |

For a legacy interpreter and ordinary stable lists, compare `len(a)` and `len(b)` before default zip. A general iterator may have no length; do not assume that `len` works on a stream. Do not catch an unsupported keyword error and silently fall back to truncating data. This curriculum uses Python 3.12 semantics and the strict option directly.

### 5.4 Pull order, partial consumption and aliases

```python
left = iter([10, 20, 30])
right = iter(["A"])
print(list(zip(left, right)))
print(list(left))
shared = iter([1, 2, 3, 4])
print(list(zip(shared, shared, strict=True)))
partial = zip([1, 2], ["X"], strict=True)
print(next(partial))
print("one pair does not prove equal lengths")
```
Expected output:
```text
[(10, 'A')]
[30]
[(1, 2), (3, 4)]
(1, 'X')
one pair does not prove equal lengths
```

When the second iterator is exhausted, the first has already delivered 20 for the unsuccessful second tuple. That item is not restored. The shared iterator example illustrates aliasing: both zip arguments refer to the same stateful traversal, so each output consumes two successive elements from one source. Do not reuse this pattern for independent data sources. The final example intentionally stops before the mismatched tail is reached. Consuming an iterator for validation can change what subsequent code observes; obtain fresh traversals from stable sources when needed.

### 5.5 Choosing the correct length policy

| Requirement | Choice | Risk to handle |
|---|---|---|
| Stop at a deliberate shorter limit | Default `zip` | Document omitted items |
| Every item needs a partner | `zip(..., strict=True)` | Fully consume before declaring success; handle partial effects |
| Retain unpaired items as explicitly missing | `itertools.zip_longest` | Distinguish missing values from genuine data |
| Match independently ordered records by ID | Key-based matching algorithm | Validate duplicate IDs, missing keys and order separately |

`zip_longest` is a standard-library alternative, introduced here only to distinguish policies. It continues to the longest input, inserting a chosen missing-value marker where a shorter input runs out. The marker `None` is safe only when genuine data cannot be `None` or when missingness is tracked separately. A unique sentinel object can avoid collision with ordinary data. Keep all inputs bounded, particularly if a source might be infinite.

```python
from itertools import zip_longest

expected = ["A", "B", "C"]
observed = ["A", "B"]
missing = object()
for planned, actual in zip_longest(expected, observed, fillvalue=missing):
    if actual is missing:
        print(planned, "MISSING")
    else:
        print(planned, actual)
```
Expected output:
```text
A A
B B
C MISSING
```

### 5.6 Equal length is necessary, not sufficient

```python
feature_ids = ["r1", "r2", "r3"]
label_ids = ["r2", "r1", "r3"]
for row, (feature_id, label_id) in enumerate(
    zip(feature_ids, label_ids, strict=True), start=1
):
    if feature_id != label_id:
        print(row, "ID mismatch")
```
Expected output:
```text
1 ID mismatch
2 ID mismatch
```

The strict zip succeeds as a length check, while the data contract fails. In ML this can cause label misalignment, making both model training and evaluation unreliable. For ordered sources, check that IDs match position by position and that duplicates follow an explicit policy. For unordered sources, a key-based join may be necessary; its duplicate, missing and cardinality requirements are taught in later collection and data engineering lessons. Do not repair a mismatch by sorting both sources independently without proving that sorting preserves the intended record association.

## 6. `reversed()` — reverse traversal without reordering the source

### 6.1 Meaning and supported input types

`reversed(seq)` returns an iterator for reverse traversal. It accepts an object implementing `__reversed__`, or a sequence supporting `__len__` and integer-indexed `__getitem__` starting at zero. The names with double underscores are special methods: Python uses them to implement protocol behavior. Custom class design is deferred. Lists, tuples, strings and ranges are familiar supported examples. Dictionaries also support reverse iteration over their keys (Python 3.8 onward). Arbitrary iterators and sets do not automatically support this operation.

Conceptually a reverse traversal of a stable list of length `n` visits positions `n-1` down to zero. Built-in reverse iteration does not mutate those source containers. Custom implementations may behave differently; this lesson uses ordinary built-in objects.

```python
records = ["first", "second", "third"]
for record in reversed(records):
    print(record)
print(records)
print(list(reversed(range(1, 6, 2))))
print(list(reversed("abc")))
print(list(reversed({"A": 1, "B": 2})))
print(list(reversed([])))
```
Expected output:
```text
third
second
first
['first', 'second', 'third']
[5, 3, 1]
['c', 'b', 'a']
['B', 'A']
[]
```

Reverse traversal of text visits Python string elements, which are Unicode code points, not necessarily whole human-perceived characters. Avoid using this as a general user-visible text reversal algorithm.

### 6.2 Reverse iteration versus in-place reversal versus slicing

```python
values = [3, 1, 2]
reverse_view = reversed(values)
print(next(reverse_view))
print(list(reverse_view))
print(list(reverse_view))
print(values)
print(values[::-1])
print(values)
result = values.reverse()
print(result)
print(values)
```
Expected output:
```text
2
[1, 3]
[]
[3, 1, 2]
[2, 1, 3]
[3, 1, 2]
None
[2, 1, 3]
```

| Technique | Output | Mutates original list? | Appropriate purpose |
|---|---|---|---|
| `reversed(values)` | One-pass reverse iterator | No | Reverse traversal |
| `values[::-1]` | New shallow list | No | Persist a reversed copy |
| `values.reverse()` | `None` | Yes | Intentionally reorder existing list |
| `sorted(values, reverse=True)` | New sorted list | No | Descending ordering by value/key |

The word *view* in the variable name above is informal; a reverse iterator is not a reusable snapshot. Do not change a mutable source during its traversal. A reversed list `[3, 1, 2]` gives `[2, 1, 3]`, whereas descending sorting gives `[3, 2, 1]`. Sorting is taught in File 06. Both a sliced list and a list materialized from `reversed` are shallow copies: nested mutable elements can still be shared.

### 6.3 Unsupported sources and preserving original positions

```python
try:
    reversed(iter([1, 2, 3]))
except TypeError:
    print("forward-only iterator rejected")
try:
    reversed({1, 2, 3})
except TypeError:
    print("set rejected")
rows = ["A", "B", "C"]
print(list(enumerate(reversed(rows), start=1)))
numbered_rows = list(enumerate(rows, start=1))
print(list(reversed(numbered_rows)))
```
Expected output:
```text
forward-only iterator rejected
set rejected
[(1, 'C'), (2, 'B'), (3, 'A')]
[(3, 'C'), (2, 'B'), (1, 'A')]
```

The first enumeration numbers the reverse traversal. The second preserves source row numbers by attaching them before reversing. If you must reverse a bounded forward-only iterable, materialize it deliberately and reverse that collection. This consumes the source and requires storage proportional to its size. For an unbounded stream, there may be no last element and the operation may never finish. For recent log records, reverse traversal only represents newest-first if the original order is oldest-first; timestamps or ordering guarantees must establish that fact.

## 7. Selecting tools and reasoning about cost

The table uses an ordinary unit-cost model: bounded integer sizes, simple built-in collections, constant-time retrieval of an item, and no cost from the body. Let `n` be the number of visited or represented elements as applicable; `k` be the number of zipped inputs and `m` the number of complete tuples yielded. A slow upstream iterator or expensive object operation can dominate runtime. These are asymptotic reasoning estimates, not measured latency or a guarantee for all Python implementations.

| Operation | Time to consume | Extra traversal state (excluding inputs and retained results) |
|---|---|---|
| Iterate `range` | O(n) | O(1) |
| Iterate `enumerate` | O(n) | O(1) |
| Iterate finite `zip` | O(k(m+1)) upper bound for built-in simple inputs | O(k) |
| Iterate `reversed` over list or range | O(n) | O(1) |
| Materialize a one-item-per-step iterator | O(n) | O(n) retained references/items |
| Materialize zipped tuples | O(km) for produced items, plus termination checks | O(km) retained tuple entries |

For two fixed sources, zip's traversal cost is linear in the number of pairs plus a bounded amount of termination work. Strict checking may probe sources during termination. A `range` object describes values compactly, but an iteration over a billion elements is still a billion repetitions. `len` of a representable range and integer membership use compact arithmetic rather than visiting every value; the cost of arbitrary-precision arithmetic is not constant in the bit length of its operands. Reverse iteration of a custom object is subject to that object's own implementation. Materializing results or storing rows inside the loop changes the space requirement. Output, I/O and validation also count as work.

Decision rule:

- Need only each item? Use direct iteration.
- Need a count of repetitions or integer positions? Use `range`.
- Need both count and item? Use `enumerate`.
- Need items from ordered aligned inputs? Use `zip` with a deliberate length policy.
- Need reverse traversal? Use `reversed` on a supported stable source.
- Need matching by key rather than position? Define the identity contract first; do not reach for zip by habit.

## 8. Guided lab — bounded feature/label alignment and review report

### 8.1 Business problem and requirements

A data team receives a small ordered batch of synthetic feature rows and a corresponding batch of binary labels. Each feature row is a tuple `(record_id, feature_value)`; each label row is a tuple `(record_id, label)`. The goal is to generate a validated review report without exposing partial results as a successful batch. This is a deterministic data-quality exercise, not model training or a production pipeline.

The contract deliberately limits the supported input to ordinary lists containing ordinary tuples and primitive values. Both lists may contain at most 100 rows. A record ID is a nonempty string of at most 16 characters (no normalization or format restrictions beyond this); it must agree exactly across corresponding rows and be unique within the aligned batch. Feature values are exact integers in 0–100 inclusive, and labels are exact integers in `{0, 1}`. `True` and `False` are rejected as feature or label values, even though they compare equal to integers in Python.

The implementation reports the first failure encountered according to the following deterministic policy:

1. If either container is not an exact list, reject `INVALID_CONTAINER`.
2. If either list exceeds 100 rows, reject `BATCH_LIMIT` before traversal.
3. Traverse with strict zip and one-based enumeration. For each complete pair, validate in order: tuple shape; IDs; feature; label; equality of IDs; duplicate ID. Report the first failing rule and the row number. Stop on that failure.
4. If strict zip encounters unequal exhaustion before another failure is reported, reject `LENGTH_MISMATCH` with the first position that cannot be paired. A row validation failure can therefore take precedence over a later mismatch. Do not claim all defects were checked after an early exit.
5. Only if traversal finishes without failure, publish the staged rows, two-row chunk starting offsets and a reverse-order review list retaining original row numbers. Two empty lists form a valid empty batch. On any failure, publish no rows or offsets.

All publication here is assignment to local variables followed by printing. There is no database, filesystem transaction, network or external action. Never use this educational script as a guarantee of transactional safety in other environments.

### 8.2 Design before coding

```text
Two ordered local batches
          |
  Container / size checks ---- invalid ----> reject, no published rows
          |
   zip(strict=True) + enumerate(start=1)
          |
  Validate complete pair ----- invalid ----> reject, no published rows
          |
    Stage valid pair and record ID
          |
    Request next complete pair
          |                  |
   equal exhaustion     unequal exhaustion
          |                  |
      publish             reject
          |
  range for offsets; reversed for review
```

Pseudocode: initialize staged rows, seen IDs, status and error position. If preflight checks pass, request pairs in order. Test pair requirements before reading further fields; stage only valid unique rows. Catch the mismatch signaled by zip during consumption. Publish only when status is OK; create offsets and reverse review from the published data. Record the original lists as unchanged.

Dry run for the default batch below:

| Row | Feature | Label | Staged result |
|---:|---|---|---|
| 1 | A, 0 | A, 0 | `(1, 'A', 0, 0)` |
| 2 | B, 75 | B, 1 | `(2, 'B', 75, 1)` |
| 3 | C, 100 | C, 1 | `(3, 'C', 100, 1)` |
| 4 | No feature | No label | Equal exhaustion; publish |

Chunk offsets are zero-based storage offsets `[0, 2]`. Review rows appear in order 3, 2, 1 but retain their one-based source row numbers. This distinction is deliberate.

### 8.3 Complete guided implementation

Save this as `alignment_lab.py` in your disposable workspace. The first two assignments are fixtures that you will change for each independent test. No function definition is necessary at this stage; function extraction and unit-test interfaces are owned by later modules.

```python
features = [("A", 0), ("B", 75), ("C", 100)]
labels = [("A", 0), ("B", 1), ("C", 1)]

status = "OK"
error_row = None
staged = []
seen_ids = set()
last_complete_row = 0

if type(features) is not list or type(labels) is not list:
    status = "INVALID_CONTAINER"
elif len(features) > 100 or len(labels) > 100:
    status = "BATCH_LIMIT"
else:
    try:
        for row_number, (feature_row, label_row) in enumerate(
            zip(features, labels, strict=True), start=1
        ):
            last_complete_row = row_number
            if (type(feature_row) is not tuple or len(feature_row) != 2
                    or type(label_row) is not tuple or len(label_row) != 2):
                status = "INVALID_SHAPE"
            else:
                feature_id, feature_value = feature_row
                label_id, label_value = label_row
                if (type(feature_id) is not str or not 1 <= len(feature_id) <= 16
                        or type(label_id) is not str or not 1 <= len(label_id) <= 16):
                    status = "INVALID_ID"
                elif type(feature_value) is not int or not 0 <= feature_value <= 100:
                    status = "INVALID_FEATURE"
                elif type(label_value) is not int or label_value not in (0, 1):
                    status = "INVALID_LABEL"
                elif feature_id != label_id:
                    status = "ID_MISMATCH"
                elif feature_id in seen_ids:
                    status = "DUPLICATE_ID"
                else:
                    staged.append((row_number, feature_id, feature_value, label_value))
                    seen_ids.add(feature_id)
            if status != "OK":
                error_row = row_number
                break
    except ValueError:
        status = "LENGTH_MISMATCH"
        error_row = last_complete_row + 1

published = staged if status == "OK" else []
chunk_offsets = list(range(0, len(published), 2))
review = list(reversed(published))
print("status:", status)
print("error row:", error_row)
print("published:", published)
print("offsets:", chunk_offsets)
print("reverse review:", review)
```
Expected output:
```text
status: OK
error row: None
published: [(1, 'A', 0, 0), (2, 'B', 75, 1), (3, 'C', 100, 1)]
offsets: [0, 2]
reverse review: [(3, 'C', 100, 1), (2, 'B', 75, 1), (1, 'A', 0, 0)]
```

The short-circuit guards ensure that `len` is called only for the expected container types; unpacking occurs only after the row shape is checked. The `try` block is limited to this primitive-data contract. With arbitrary user-defined objects or additional operations in the block, an unrelated `ValueError` might be misclassified; exception boundaries should be refined before extending the design. `last_complete_row` starts at zero so a mismatch at the first position is reported as row 1. An invalid pair triggers `break`; in that case the strict iterator might not be fully consumed, but status is already a rejection.

A failed run can leave valid entries in the internal `staged` list. They are not published. The script does not promise to erase staging memory; it merely prevents the output from representing partial success. `published` and `staged` alias on success, and no later mutation is performed. `review` is a new shallow list of immutable tuples containing primitive values. The input lists are not modified.

### 8.4 Fixed acceptance matrix

Write expected outcomes before editing the first two assignments. In this table `F` and `L` denote the feature and label lists. For successful cases, published rows must contain the precise source count and values; offsets are the even positions strictly below the published length; review must be the exact reverse of the published rows. For every failed case all three output lists must be empty. The expected error row is `None` on success and preflight failures. The table gives fixture notation, not a runnable Python block.

| ID | F | L | Expected status | Error row |
|---|---|---|---|---:|
| T01 | `[("A",0),("B",75),("C",100)]` | `[("A",0),("B",1),("C",1)]` | OK | None |
| T02 | `[]` | `[]` | OK | None |
| T03 | `[("A",100)]` | `[("A",1)]` | OK | None |
| T04 | `[("A",0),("B",1)]` | `[("A",0)]` | LENGTH_MISMATCH | 2 |
| T05 | `[("A",0)]` | `[("A",0),("B",1)]` | LENGTH_MISMATCH | 2 |
| T06 | `[]` | `[("A",1)]` | LENGTH_MISMATCH | 1 |
| T07 | `[("A",0)]` | `[]` | LENGTH_MISMATCH | 1 |
| T08 | `[("A",0),("B",1)]` | `[("A",0),("C",1)]` | ID_MISMATCH | 2 |
| T09 | `[("A",0),("A",1)]` | `[("A",0),("A",1)]` | DUPLICATE_ID | 2 |
| T10 | `[("A",)]` | `[("A",1)]` | INVALID_SHAPE | 1 |
| T11 | `[("A",0)]` | `[["A",1]]` | INVALID_SHAPE | 1 |
| T12 | `[("",0)]` | `[("",0)]` | INVALID_ID | 1 |
| T13 | `[("A",True)]` | `[("A",0)]` | INVALID_FEATURE | 1 |
| T14 | `[("A",101)]` | `[("A",1)]` | INVALID_FEATURE | 1 |
| T15 | `[("A",0)]` | `[("A",True)]` | INVALID_LABEL | 1 |
| T16 | `[("A",0)]` | `[("A",2)]` | INVALID_LABEL | 1 |
| T17 | `[("A",-1),("B",0)]` | `[("A",0)]` | INVALID_FEATURE | 1 |
| T18 | `None` | `[]` | INVALID_CONTAINER | None |
| T19 | `[("A",0)] * 101` | `[]` | BATCH_LIMIT | None |
| T20 | `[("abcdefghijklmnop",0)]` | `[("abcdefghijklmnop",1)]` | OK | None |
| T21 | `[("abcdefghijklmnopq",0)]` | `[("abcdefghijklmnopq",1)]` | INVALID_ID | 1 |
| T22 | `[("A",0)]` | `[("A",1)] * 101` | BATCH_LIMIT | None |

For a boundary-size test, build two lists of exactly 100 rows with unique IDs such as `r0` through `r99`, feature values 0 through 99, and labels alternating 0 and 1. Expect success, 100 published rows, 50 chunk offsets, reverse review starting at original row 100 and ending at original row 1. Verify the complete result, not just its length.

For T04, a correct script must discard the earlier valid A pair from its published output. For T08, checking only length would incorrectly permit publication. For T17, the failure at row 1 comes before the mismatch at row 2, so the documented error precedence matters. T19 and T22 reject before attempting pairing; the size bound is intentional even when the other list is empty.

### 8.5 Debugging and failure injection

Copy the script into a separate disposable file, preserving the original and the acceptance matrix. Make one defect at a time and predict which test should detect it before running.

| Deliberate defect | Test expected to reveal it | Why |
|---|---|---|
| Remove `strict=True` | T04, T05 or T06 | A mismatched batch could be published as success |
| Remove the ID equality check | T08 | Equal-length but wrong identity pairs could pass |
| Change enumeration to `start=0` | T01 | The output row numbers no longer follow the contract |
| Publish `staged` unconditionally | T04 | Partial data becomes visible on failure |
| Use `isinstance(feature_value, int)` instead of the exact type check | T13 | Boolean values could pass as integers |

After each experiment restore the original implementation; do not change the expected result to accommodate the defect. Run the corresponding positive test again to detect regressions. A successful program exit is not evidence that the requirements were met. Do not rely on an assertion for validating external inputs; test assertions and explicit runtime input guards serve different purposes.

## 9. Engineering applications and limitations

| Domain | Example | Critical engineering question |
|---|---|---|
| Software engineering | Number configuration errors with `enumerate` | Is the number a display count or a durable identifier? |
| Data engineering | Align source records and checksums with strict zip | Is the input order guaranteed and are IDs validated? |
| DevOps/SRE | Inspect recent synthetic log entries with `reversed` | Does source order actually correspond to time? |
| ML engineering | Pair predictions and labels | Are all observations present and paired to the correct examples? |
| AI engineering | Pair prompts and evaluation results | Can retrying or filtering change result order or cardinality? |
| AI infrastructure | Process a fixed set of batch offsets | Are batch size and resource usage explicitly bounded? |

These examples describe transferable patterns, not claims about a deployed service. A real system must establish input ordering, identity, maximum size, authorization, schema, and failure/recovery semantics independently. `zip` is not a distributed join; `range` is not an execution scheduler; `enumerate` is not an ID generator; `reversed` is not a timestamp sort or a rollback procedure.

## 10. Independent practice — no complete solutions provided

Attempt these without an AI-generated implementation. Write the specification, pseudocode, trace and independent expected results first. Use a fresh local script for each task. The worked lab may be revisited after your first independent attempt, but you must be able to implement and explain your final solution without assistance.

### Exercise 1 — bounded maintenance schedule

Given an inclusive start minute, exclusive end minute and positive interval (exact integers; 0 ≤ start ≤ end ≤ 1440; 1 ≤ interval ≤ 60), produce the scheduled minutes using range. Reject invalid inputs before traversal and do not print any partial schedule on rejection. For `(0, 10, 3)` expect `[0, 3, 6, 9]`; for `(5, 5, 1)` expect `[]`; `(0, 10, 0)`, `(0, 10, True)` and `(10, 0, 1)` must fail. Add a boundary test with end 1440 and an independently calculated expected final minute. Explain why the end is exclusive and what changes when the interval changes.

### Exercise 2 — source row numbers versus accepted row numbers

Given a list of synthetic strings, accept only nonempty strings after stripping leading/trailing whitespace. Report each accepted row's one-based source position and stripped value; independently number the accepted rows from one. For `["alpha", " ", " beta ", ""]`, the source-position report is `[(1, 'alpha'), (3, 'beta')]`; the accepted-row numbering is `[(1, 'alpha'), (2, 'beta')]`. Assume only ordinary strings and at most 50 rows. Test empty, all rejected and all accepted inputs. Explain why filtering before enumeration changes the report.

### Exercise 3 — prediction quality gate

Given two ordered lists of at most 20 tuples `(id, binary_value)`, one predictions list and one true-label list, require nonempty matching unique string IDs and exact integers 0 or 1. Reject any mismatch or malformed row without producing a score. When both lists are empty report `NO_DATA` rather than computing accuracy. On valid nonempty input return the pair count and correct count; use those integers to explain accuracy. Example: predictions `[("a",0),("b",1),("c",1)]`, labels `[("a",0),("b",0),("c",1)]`: count 3, correct 2, accuracy `2/3` (approximately 0.667). Test unequal lengths in both directions, reversed label ID order, duplicate IDs, an invalid Boolean, and an error after one valid pair. No fabricated or silently padded labels. Do not calculate a score until the whole batch is valid.

### Exercise 4 — reverse audit without mutation

Given a list of at most 30 synthetic event strings in chronological order, show the last at most three records newest-first while preserving their original one-based positions. For `["boot", "load", "run", "stop"]` expect `[(4, 'stop'), (3, 'run'), (2, 'load')]`; for `["boot"]` expect `[(1, 'boot')]`; empty input produces no entries. The source list must remain unchanged. Compare before/after snapshots, and explain how numbering after reversal differs. Independently implement a variation that reviews the last two instead of three records, then explain its memory cost.

### Evidence template for each exercise

| Evidence field | Learner record |
|---|---|
| Requirement and input domain | |
| Pseudocode and manual trace | |
| Interpreter and command | |
| Normal, boundary and negative expected results | |
| Observed results and comparison | |
| Defect introduced and test that detected it | |
| Correction and regression result | |
| Independent variation and explanation | |

Keep actual output distinct from predicted output. If you use AI for feedback after an independent attempt, record what changed and why; rerun unchanged tests, review generated code for invented APIs, and independently implement a new variant. Do not share credentials, personal data or private source code. No learner competence is inferred from copying the guided implementation.

## 11. Knowledge assessment and mastery check

Answer these before consulting the hints. Demonstrate the corresponding concepts in code where appropriate.

1. Why does `range(1, 6, 2)` produce exactly three values?
2. How would you count down from 5 through 1? Why is stop zero useful?
3. What happens for a zero step, a float argument or an empty range index?
4. Why is `range(1_000_000)` compact while converting it to a list is not?
5. Why can `enumerate(items, start=1)` yield a count outside the valid list indices?
6. What does a second traversal of an already exhausted enumerate object yield?
7. What is the difference between an enumerated row number and a record ID?
8. What does default zip return for lengths 3 and 2? Can it consume an unmatched element?
9. When is a strict zip mismatch discovered? Can constructing it or calling `next` once certify the input lengths?
10. Why does strict zip not guarantee semantic alignment?
11. Why is a unique missing-value marker useful with `zip_longest`?
12. Which Python version introduced `strict=True`? What is a safe length check for stable legacy lists?
13. Why is a reverse iterator not the same as a reversed list copy or descending sort?
14. Why might `reversed` reject a forward-only iterator?
15. How do you preserve source row numbers while traversing backward?
16. Explain why the guided lab does not publish a partial batch, and why this does not establish real transactional guarantees.

Brief self-check anchors: 1–4 concern the exclusive bound, sign of the step, exceptions and compact representation; 5–7 distinguish counter semantics and traversal state; 8–12 concern positional pairing, deferred length validation, identity and versioning; 13–15 distinguish traversal from reordering; 16 requires a trace of staging, error handling and publication. If any explanation depends on an untested guess, construct a small example and check it independently.

Score each competency separately: 0 = cannot demonstrate; 1 = demonstrates with substantial assistance; 2 = independently explains, implements and verifies a fresh task.

| Competency | Required evidence | Learner score |
|---|---|---|
| Range semantics | Correct ascending, descending, empty and invalid-step traces | Not assessed |
| Iterator reasoning | Explain consumption and repeatability with a new example | Not assessed |
| Enumeration | Correct source and accepted counts with skipped rows | Not assessed |
| Pairing and length policy | Detect mismatch in both directions, including a partial prefix | Not assessed |
| Semantic alignment | Reject reordered IDs and duplicates without publishing success | Not assessed |
| Reverse traversal | Preserve source order and original positions | Not assessed |
| Engineering verification | All independent requirements tested; deliberate defect detected and corrected | Not assessed |

Recommended lesson-level exit criterion: all seven areas score 2, including a successful independent explanation of the length policy, failure behavior, and state trace. No score is awarded in advance. A failure requires a fresh task after remediation, not simply rerunning a memorized solution. This is a lesson-level recommendation; it does not replace the stage/module completion gate.

## 12. Curriculum handoff

This lesson reinforces the computational-thinking and control-flow foundations of the current category. The module project, Transaction Classifier and Summary, can use enumeration for source positions and range for bounded batch offsets. Later data and ML engineering work will reuse the distinction between cardinality checks and semantic alignment. Do not assume any interface of an earlier project from the roadmap filename alone.

The next scheduled lesson is [05 — Nested Loops, Break, Continue, Pass and Loop Else](05-nested-loops-break-continue-pass-and-loop-else.md). It will develop nested traversal, control transfer and search behavior in detail. File 06 owns `any`, `all` and `sorted`; File 09 owns formal loop correctness and invariants. Advanced iterator implementations, generators, streaming commits, key-based joins and production distributed processing remain downstream.
