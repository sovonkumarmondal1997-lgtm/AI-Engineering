# 12 — List Methods, Nested Lists and Shallow vs Deep Copy Basics

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC04-Lists-Tuples-and-Sequence-Operations  
**Position:** 235/309 · Module 12/29  
**Baseline:** Python 3.12; standard library only.

## 1. Purpose, prerequisites and outcomes

Imagine a model evaluation service receives a small batch of feature rows. An engineer sorts the batch, removes a faulty record and changes one feature for a controlled experiment. If the code modifies the original batch rather than an independent working copy, the baseline evaluation is no longer trustworthy. Worse, copying just the outer list may appear to fix the defect while leaving every inner row shared. This lesson teaches the operations and ownership reasoning required to prevent those failures.

Prerequisites: Module 01 input–process–output (IPO), state tracing and expressions; lesson 03 name binding; lesson 06 comparison operators; lesson 09 indexing and slicing; lesson 11 lists, mutation and aliases. You do not need to write loops, functions or exception handlers. A few standard-library calls are introduced as tools, not as a full treatment of imports or callables.

After this lesson you should be able to:

- Select and correctly use all eleven built-in list methods.
- Explain which methods mutate, which return a removed element or a search result, and which produce a new container.
- Predict insertion, deletion, sorting, reversal and duplicate handling, including failures.
- Construct and inspect rectangular and ragged nested lists without unintended shared rows.
- Draw reference graphs for assignment, shallow copying, targeted copying and deep copying.
- Explain memoization, repeated references, cycles and the limitations of deep copy at an introductory level.
- Preserve an original batch and verify a working copy against explicit ownership and data contracts.
- Explain the costs of copying, shifting and sorting without confusing complexity estimates with measured performance.

### Study and execution protocol

Use a local practice directory, Python 3.12 and UTF-8 source files. Confirm the interpreter with `python --version` (or `python3 --version`, or `py -3.12 --version` on Windows). Save each numbered example in a separate `.py` file and run `python example.py` with your configured interpreter. Do not copy the Markdown fences. Every displayed output is an expected result to compare with your own observation. Before running, write the predicted values, return values and identity relationships on paper. For deliberately failing examples, compare exception classes, not exact traceback wording. Each example starts from fresh state.

Use synthetic lists of at most 32 elements, nested depth at most 4, and at most 8 rows of at most 8 elements. One bounded self-reference demonstration is included. Do not recursively traverse it yourself, increase recursion limits, copy live resources, run arbitrary third-party copy hooks or use actual confidential records. No installation, network calls or file modification outside the practice directory are needed. Advanced iteration, function definitions, sorting algorithms, custom copy protocols and general object semantics are deferred to their designated lessons.

## 2. List methods: operations and return-value contracts

A method is an operation accessed through an object, for example `batch.append(5)`. The object before the dot is the list being operated on. Its references, length or order may change. A returned object is a separate concept: the method can return `None` while successfully modifying its receiver. Never infer that a method is non-mutating because it returns nothing useful.

| Method | Effect on receiver | Return value | Typical failure or boundary |
|---|---|---|---|
| `append(x)` | Add one reference at end | `None` | Argument required |
| `extend(iterable)` | Add references from iterable | `None` | Non-iterable: TypeError |
| `insert(i, x)` | Insert before normalized position | `None` | Non-integer index: TypeError |
| `remove(x)` | Remove first equal item | `None` | Missing item: ValueError |
| `pop(i=-1)` | Remove indexed item | Removed object | Empty/out of range: IndexError |
| `clear()` | Remove all items | `None` | Empty list is valid |
| `index(x, start, stop)` | Search only; bounds optional | First matching absolute index | Missing: ValueError |
| `count(x)` | Count equal items | Integer count | Missing gives zero |
| `sort(key=None, reverse=False)` | Reorder in place | `None` | Incomparable values: TypeError |
| `reverse()` | Reverse current order | `None` | Empty list is valid |
| `copy()` | Leave receiver alone | New shallow list | Descendants still shared |

These contracts apply to ordinary built-in lists; custom element equality, ordering and iterable behavior may raise other errors or have side effects. The notation `pop(i=-1)` describes a default, not a keyword call: use `pop()` or `pop(-1)`. Likewise `index` search bounds are positional. `sort` options are keyword-only. `del` is a statement, `len` and `sorted` are built-ins, not list methods.

## 3. Adding elements: append, extend and insert

`append` adds precisely one item, regardless of that item's type. `extend` consumes an iterable (an object that yields elements, such as a list or string) and adds the yielded items individually. Neither operation recursively flattens nested objects or copies them. Choose based on the intended data shape, not merely the desired length.

### Example 01 — Append versus extend

```python
a = [10, 20]
b = [10, 20]
print(a.append([30, 40]))
print(b.extend([30, 40]))
print(a, len(a))
print(b, len(b))
```

Expected stdout:

```text
None
None
[10, 20, [30, 40]] 3
[10, 20, 30, 40] 4
```

The first list gains a nested list as one item; the second gains two integer references. Predict the data shape before choosing a method.

### Example 02 — Extending with text

```python
labels = ['ML']
labels.extend('AI')
print(labels)
labels.append('AI')
print(labels)
```

Expected stdout:

```text
['ML', 'A', 'I']
['ML', 'A', 'I', 'AI']
```

A string yields individual Unicode code-point strings. This is usually an accidental schema change when a complete label was intended.

### Example 03 — Non-iterable extension

```python
values = [1]
values.extend(7)
```

Expected exception: `TypeError`. No standard output expected.

An integer is not an iterable. Use append for one integer, or extend with a list of integers.

### Example 04 — Insertion boundaries

```python
values = [10, 30]
values.insert(1, 20)
values.insert(-99, 0)
values.insert(99, 40)
values.insert(-1, 35)
print(values)
```

Expected stdout:

```text
[0, 10, 20, 30, 35, 40]
```

Insertion does not require an existing element at the index. Out-of-range positions clip to the ends; a negative position is interpreted relative to the length and clipped if necessary.

### Example 05 — Invalid insertion index

```python
values = [10, 20]
values.insert(1.5, 99)
```

Expected exception: `TypeError`. No standard output expected.

An insertion position needs an integer index (or an object implementing the index protocol). Do not silently round a fractional position.

### Example 06 — Extension does not clone nested elements

```python
row = [5, 6]
source = [row]
working = []
working.extend(source)
working[0][0] = 99
print(source, working)
print(source[0] is working[0])
```

Expected stdout:

```text
[[99, 6]] [[99, 6]]
True
```

The new outer list has a reference to the original row. Inserting or appending a row has the same ownership concern.

### Internal movement model

For a normal CPython list of length n, an append usually writes one reference at the end; occasionally the storage grows and existing references are relocated. Insertion before an existing item shifts the subsequent references to the right. The element objects are not cloned by that shift.

```text
Before insert(1, 20): [ref 10][ref 30][ spare ]
After:                [ref 10][ref 20][ref 30]
                               ^       moved one slot
```

Do not treat the diagram as the actual capacity allocation for a particular interpreter. A single append may require linear work; many appends have constant amortized cost per append under the usual CPython growth strategy.

## 4. Removal, extraction and clearing

Use `remove` when you know the value, `pop` when you know the position and need the removed object, `del` when you know the position or slice and do not need a returned value, and `clear` when every reference in the existing list must be removed. A removed reference does not necessarily destroy its target object: other names or containers may still refer to it.

### Example 07 — Remove one matching value

```python
ids = [7, 9, 7, 11]
result = ids.remove(7)
print(result, ids)
```

Expected stdout:

```text
None [9, 7, 11]
```

Only the first equal item is removed; this is not a remove-all operation.

### Example 08 — Missing value

```python
ids = [7, 9]
ids.remove(3)
```

Expected exception: `ValueError`. No standard output expected.

A missing value is a data condition, not an indexing error. Validate membership or handle the exception in a later lesson.

### Example 09 — Pop returns the removed object

```python
jobs = ['load', 'train', 'evaluate']
last = jobs.pop()
first = jobs.pop(0)
print(last, first)
print(jobs)
```

Expected stdout:

```text
evaluate load
['train']
```

Without an index, pop takes the final item; with index 0 it takes the first and shifts the remainder.

### Example 10 — Pop from an empty list

```python
jobs = []
jobs.pop()
```

Expected exception: `IndexError`. No standard output expected.

There is no valid position in an empty list. Production code needs an explicit empty-state policy.

### Example 11 — Pop outside the list

```python
jobs = ['load']
jobs.pop(1)
```

Expected exception: `IndexError`. No standard output expected.

Unlike insert, pop does not clip an invalid position.

### Example 12 — Clear versus rebinding

```python
a = [1, 2]
b = a
print(a.clear(), b)
a = [9]
print(a, b)
print(a is b)
```

Expected stdout:

```text
None []
[9] []
False
```

Clearing mutates the shared container. Rebinding a does not redirect b.

### Example 13 — Delete a slice

```python
values = [1, 2, 3, 4, 5]
del values[1:4:2]
print(values)
```

Expected stdout:

```text
[1, 3, 5]
```

The selected positions in the original list were 1 and 3. Slice deletion changes the original container.

### Choosing a removal strategy

Suppose a job queue contains duplicate labels. A value-based removal may remove the wrong occurrence if the label is not a unique identifier. A positional removal may remove the wrong record after a previous insertion changes the positions. When designing a data contract, specify whether identity, equality, a unique key or a known index identifies a record. Do not rely on an outdated index. For a last-in-first-out stack, append/pop at the end is appropriate. For repeated first-in-first-out removals, a list shifts its remaining references each time; a deque is normally more appropriate and will be covered later.

## 5. Searching and counting

`index` searches for the first equal element within optional half-open bounds. The result is measured from the beginning of the original list. `count` counts every equal item; `in` is appropriate when only existence matters. None of these methods returns all matching indexes. Detailed traversal belongs to the iteration module.

### Example 14 — Index with search bounds

```python
labels = ['ok', 'warn', 'ok', 'fail']
print(labels.index('ok'))
print(labels.index('ok', 1, 4))
print(labels.count('ok'), labels.count('missing'))
print('warn' in labels)
```

Expected stdout:

```text
0
2
2 0
True
```

A starting position of 1 excludes the first match. The next match has absolute index 2.

### Example 15 — Index is not string find

```python
labels = ['ok']
labels.index('missing')
```

Expected exception: `ValueError`. No standard output expected.

Unlike str.find, list.index does not return -1 for a missing value.

### Example 16 — Numeric equality surprises

```python
values = [1, True, 1.0, 2]
print(values.count(1))
values.remove(True)
print(values)
print(type(values[0]).__name__)
```

Expected stdout:

```text
3
[True, 1.0, 2]
bool
```

These three numeric values compare equal. remove(True) removes the first equal item, the integer 1, not necessarily a bool. Strict type validation belongs in the data contract.

## 6. Sorting, reversing and stable ordering

Sorting arranges elements according to their ordering relation or a derived key. Reversal simply flips the existing positions; it does not establish an ascending or descending order. `list.sort` changes the original list, and aliases observe the new order. `sorted` builds a new outer list but does not deep-copy its elements. Both sorts are stable: elements with equal keys keep their original relative order, even when descending order is requested.

A sorting key is a callable that supplies a comparison value for each item. Use the already-defined built-in `len` or `str.casefold` without parentheses as the key, because the sorting machinery calls it for each element. Defining custom callables is covered later. For ordinary successful sorting, a key is computed once for each input element; comparisons operate on those keys. A key should be deterministic and free of unexpected side effects. Do not mutate or inspect the receiver from a key during sorting; CPython documents such behavior as undefined.

### Example 17 — Sort in place versus sorted

```python
values = [7, 2, 5, 2]
alias = values
ordered = sorted(values)
print(values, ordered)
print(values is ordered)
print(values.sort(reverse=True))
print(alias)
```

Expected stdout:

```text
[7, 2, 5, 2] [2, 2, 5, 7]
False
None
[7, 5, 2, 2]
```

Only sort mutates values; alias sees the change. sorted returns a new outer list.

### Example 18 — Reverse is not descending sort

```python
values = [3, 1, 4]
print(values.reverse())
print(values)
print(sorted(values, reverse=True))
```

Expected stdout:

```text
None
[4, 1, 3]
[4, 3, 1]
```

Reverse is a positional transformation. Descending sort orders by value.

### Example 19 — Stable sorting by key

```python
labels = ['bb', 'a', 'cc', 'd']
print(sorted(labels, key=len))
print(sorted(labels, key=len, reverse=True))
print(labels)
```

Expected stdout:

```text
['a', 'd', 'bb', 'cc']
['bb', 'cc', 'a', 'd']
['bb', 'a', 'cc', 'd']
```

The two length-one labels keep their original relative order; the two length-two labels do as well.

### Example 20 — Case-insensitive sort key

```python
labels = ['zeta', 'Beta', 'alpha']
print(sorted(labels))
print(sorted(labels, key=str.casefold))
```

Expected stdout:

```text
['Beta', 'alpha', 'zeta']
['alpha', 'Beta', 'zeta']
```

The original strings are retained, but casefolded keys control the ordering. This is not a locale-sensitive collation algorithm.

### Example 21 — Incomparable types

```python
values = [3, '2']
values.sort()
```

Expected exception: `TypeError`. No standard output expected.

Python does not define a general ordering between int and str. A failed sort may leave the receiver partially changed; do not assume transactional rollback. Validate and normalize the data before sorting.

### Example 22 — Sorting result assignment bug

```python
values = [3, 1]
backup = values
values = values.sort()
print(values, backup)
values.append(2)
```

Expected exception: `AttributeError`. Expected stdout before failure:

```text
None [1, 3]
```

The list was successfully sorted, then its name was rebound to None. Use values.sort() as a standalone operation or values = sorted(values) if you want the returned list.

## 7. Nested lists and row ownership

A nested list contains other lists as elements. For a two-dimensional representation, the outer list commonly holds row references; each row holds feature references. This is not a built-in matrix abstraction: row lengths need not agree, row types need not be the same, and an index operation does not check a global shape contract.

For a row-major rectangular example, `matrix[row][column]` means first look up the row reference and then look up an element within that row. Indexing starts at zero at both levels. The shape (number of rows, number of columns) is an application convention rather than an automatic list property. An empty outer list has no first row from which to infer the column count.

### Example 23 — Nested row access and mutation

```python
matrix = [[2, 4], [6, 8], [10, 12]]
print(len(matrix), len(matrix[0]))
print(matrix[1][0], matrix[-1][-1])
row = matrix[1]
row[0] = 99
print(matrix)
```

Expected stdout:

```text
3 2
6 12
[[2, 4], [99, 8], [10, 12]]
```

row refers to an existing inner list; its mutation changes the matrix view.

### Example 24 — Ragged list boundary

```python
rows = [[1, 2], [3], []]
print(len(rows[0]), len(rows[1]), len(rows[2]))
print(rows[1][1])
```

Expected exception: `IndexError`. Expected stdout before failure:

```text
2 1 0
```

A valid outer index does not imply a valid inner index. Do not infer rectangularity from the first row alone.

### Example 25 — The repeated-row trap

```python
matrix = [[0] * 2] * 3
matrix[0][1] = 7
print(matrix)
print(matrix[0] is matrix[1], matrix[1] is matrix[2])
```

Expected stdout:

```text
[[0, 7], [0, 7], [0, 7]]
True True
```

The inner expression runs once; the outer repetition repeats the same row reference three times. No new row is constructed for the other slots.

### Example 26 — Construct distinct rows

```python
matrix = [[0] * 2, [0] * 2, [0] * 2]
matrix[0][1] = 7
print(matrix)
print(matrix[0] is matrix[1], matrix[1] is matrix[2])
```

Expected stdout:

```text
[[0, 7], [0, 0], [0, 0]]
False False
```

Each inner expression constructs a distinct row. For a variable number of rows use a fresh row per iteration when loops and comprehensions have been introduced.

### Reference diagram and state trace

```text
Bad construction: [[0] * 2] * 3
outer L1
  [0] ──┐
  [1] ──┼──> row R1 [0, 0]
  [2] ──┘

After matrix[0][1] = 7:
  R1 becomes [0, 7]; all three slots still refer to R1.

Independent construction:
outer L2
  [0] ─────> row R2 [0, 7]
  [1] ─────> row R3 [0, 0]
  [2] ─────> row R4 [0, 0]
```

The repeated immutable integer zero is harmless in this example because replacing a row slot does not mutate the integer object. The repeated mutable row is the problem. The same pitfall applies to lists containing dictionaries or other mutable objects. Test row identity, not merely equality: two independent rows may initially contain identical values.

## 8. Shallow copying, deep copying and targeted copying

A list is a node in an object-reference graph. An edge is a reference to another object. Assignment binds a name to an existing node. A shallow copy creates a new outer node with edges to the same element objects. The built-in list methods and slicing provide common shallow-copy tools. The standard-library `copy` module provides general copying operations.

| Operation on a built-in list | New outer list? | New mutable inner lists? |
|---|---|---|
| `b = a` | No | No |
| `b = a.copy()` | Yes | No |
| `b = a[:]` | Yes | No |
| `b = list(a)` | Yes | No |
| `b = copy.copy(a)` | Yes | No |
| `b = copy.deepcopy(a)` | Yes for ordinary lists | Normally yes for reachable ordinary lists |
| Copy outer and selected row | Yes | Only explicitly copied rows |

Deep copying is a graph operation, not an instruction to duplicate every memory byte or give every reference a unique object. Immutable values can be shared safely. Custom objects may customize the operation, some resource types cannot be copied, and a deep copy is not synchronization or a transactional snapshot of a concurrently modified graph.

### Example 27 — Shallow copy of [[1]]

```python
source = [[1]]
working = source.copy()
working[0].append(2)
print(source, working)
print(source is working, source[0] is working[0])
```

Expected stdout:

```text
[[1, 2]] [[1, 2]]
False True
```

The outer list is independent, but the inner row is not.

### Example 28 — Deep copy of [[1]]

```python
import copy
source = [[1]]
working = copy.deepcopy(source)
working[0].append(2)
print(source, working)
print(source is working, source[0] is working[0])
```

Expected stdout:

```text
[[1]] [[1, 2]]
False False
```

The copied ordinary inner list is independent of the original. import makes the standard-library module available; no package installation is needed.

### Example 29 — Generic shallow copy

```python
import copy
source = [[1], [2]]
working = copy.copy(source)
working[0] = [9]
working[1].append(3)
print(source, working)
```

Expected stdout:

```text
[[1], [2, 3]] [[9], [2, 3]]
```

Replacing an outer slot is isolated, but mutating a still-shared inner row is visible in both lists.

### Example 30 — Selective row copy

```python
source = [[1, 2], [3, 4]]
working = source.copy()
working[1] = source[1].copy()
working[1][0] = 30
print(source, working)
print(source[0] is working[0], source[1] is working[1])
```

Expected stdout:

```text
[[1, 2], [3, 4]] [[1, 2], [30, 4]]
True False
```

This is sufficient only when the contract permits sharing row 0 and only row 1 is modified. If row 1 contains mutable descendants, copying its outer slots is not enough to isolate them.

### Example 31 — Deepcopy preserves sharing inside the clone

```python
import copy
row = [0, 0]
source = [row, row]
working = copy.deepcopy(source)
working[0][0] = 9
print(source, working)
print(working[0] is working[1], working[0] is source[0])
```

Expected stdout:

```text
[[0, 0], [0, 0]] [[9, 0], [9, 0]]
True False
```

The cloned row is independent of the source row but still shared by both positions of the clone. Deepcopy does not repair an incorrectly constructed repeated-row matrix.

### Example 32 — One bounded cyclic list

```python
import copy
source = []
source.append(source)
working = copy.deepcopy(source)
print(len(working))
print(working is source, working[0] is working)
```

Expected stdout:

```text
1
False True
```

A list may refer to itself. Deepcopy can reproduce this ordinary list cycle without infinite descent. Do not compare distinct cyclic graphs with == or recursively print/traverse them using your own code.

### What happens internally during a deep copy?

For ordinary list graphs, imagine a work table recording which original nodes have already been visited. When a list is first encountered, allocate its corresponding empty destination list and record that association before visiting children. For each element, use the appropriate copying behavior. If the original object was already visited, reuse its recorded counterpart. Attach the resulting reference to the destination. This simplified model illustrates memoization; the actual `copy` module dispatches based on object type and supports custom behavior.

```text
Original:              Shallow:               Deep:
 L1 -> R1 [1]          L2 -> R1 [1]           L3 -> R2 [1]

Mutate shallow R1: original changes.
Mutate deep R2:    original R1 unchanged.

Repeated references:
 L4 -> R3, R3         deepcopy              L5 -> R4, R4
 R3 and R4 are distinct; two edges to R4 remain shared.
```

Memoization avoids duplicating a reachable ordinary list each time a repeated reference is encountered and handles ordinary cycles. The memo belongs to the copying pass; do not reuse it across independent snapshots unless you understand the protocol. Functions and classes are generally returned unchanged, and resources such as open files and sockets are not general deep-copy targets. Some classes deliberately share internal state through their custom copy hooks. Very deeply nested graphs can exceed recursion limits. Deep copy may copy more data than the application needs. For sensitive objects, explicitly design and validate a snapshot schema instead of assuming deep copy provides sanitization or security isolation.

## 9. Mutation failures and debugging workflow

Common mistakes are assuming an in-place method returns the updated container, treating equality as identity, using append where extend is needed, assuming pop clips invalid indexes, confusing remove with pop, and constructing repeated rows through multiplication. Mutating a collection while traversing it can cause skipped or unexpected items; detailed safe traversal belongs to the iteration module. Avoid modifying input through an alias unless the interface explicitly permits it.

Use the following diagnostic method:

1. Write the intended contract: input shape, element types, allowed mutations, output and error conditions.
2. Identify every name and every mutable container. Draw arrows before the operation.
3. Predict the receiver state and return value separately.
4. Run a tiny synthetic example. Inspect `repr`, `len`, equality and identity where safe.
5. Compare original and working states against the prediction. Include duplicate, empty and boundary cases.
6. Repair the smallest responsible operation and retest the normal and failing cases. Do not just suppress the exception.

Example failure matrix:

| Symptom | Likely cause | Verification or repair |
|---|---|---|
| Variable becomes None | Assigned result of sort/append | Inspect result and separate method call |
| Unexpected nested item | append used instead of extend | Inspect shape and intended schema |
| Multiple rows change | Repeated row reference | Compare row identities |
| Original data changes | Shallow copy shares a row | Copy targeted row or graph according to contract |
| Duplicate disappears incorrectly | Equality-based first match | Use stable identifier or documented position |
| Order changes unexpectedly | In-place sort through alias | Use sorted for a separate outer container |
| Missing item raises ValueError | remove/index on absent value | Establish missing-record policy |
| Empty list raises IndexError | pop on empty | Establish empty-state policy |

## 10. Cost models and engineering trade-offs

Let n be outer list length, k the number of items added, and V and E the number of reachable nodes and references in a bounded ordinary list graph. These are qualitative models for typical CPython built-in lists with simple element operations. Equality, ordering, iterator generation, user code, allocation and reference destruction can change real costs. No benchmark is implied.

| Operation | Typical time | Additional storage considerations |
|---|---|---|
| append | Amortized O(1), worst O(n) resize | May grow capacity |
| extend k items | O(k) amortized; resize can move n references | k new reference slots |
| insert / pop near front | O(n) | Shift references |
| pop at end | O(1) amortized | May shrink storage |
| remove / index / count | O(n) worst case | Equality costs excluded |
| reverse | O(n) | O(1) auxiliary algorithmic space |
| sort | O(n log n) worst case; adaptive on ordered runs | Up to O(n) temporary references / keys |
| sorted | Sorting cost plus new outer list | O(n) new outer references plus sort workspace |
| shallow copy | O(n) | O(n) new outer references |
| deep copy | Roughly O(V + E) for ordinary list graphs with bounded simple leaves | New mutable nodes, edges, memo and traversal stack |
| targeted row copy | O(n + row length) | New outer list and selected row |

For a rectangular matrix of r rows and c simple values per row, copying just the outer list requires r reference slots; copying all rows requires roughly r outer slots plus r × c row slots. A targeted row copy costs roughly r + c slots. Example: 4 rows of 5 values require 4 outer slots for a shallow copy, 24 total slots for all-row copies, and 9 for a single-row copy. This excludes object headers, spare capacity, memo storage and referenced scalar objects. A production engineer balances isolation and memory rather than deep-copying indiscriminately.

## 11. Guided practical — controlled ML feature-batch editing

### Problem and contract

A small synthetic evaluation batch has rows of exactly two integer features. Preserve the original and a deep-copy audit snapshot. Create a separate working batch, remove the first row by position, append a fresh feature row, sort the working rows lexicographically (first feature, then second), then update the second feature of the first sorted row. No real ML training occurs. The contract is defined for a two-row rectangular list of nonnegative integers, a new independent row of two integers, and a replacement nonnegative integer. Use only valid inputs for the normal script. It assumes the contract; it does not perform complete input validation or rollback. Control flow and exception handling are later topics.

Before coding, trace the initial rows, removed row, order after append and sort, and final mutation. Record which rows must be independent and which values are expected to remain unchanged.

### Example 33 — Working-copy report

```python
import copy
source = [[8, 2], [3, 5]]
audit = copy.deepcopy(source)
working = copy.deepcopy(source)
removed = working.pop(0)
working.append([4, 1])
working.sort()
working[0][1] = 9
print('removed:', removed)
print('source:', source)
print('audit:', audit)
print('working:', working)
print('preserved:', source == audit)
print('distinct:', source is not working, source[1] is not working[0])
```

Expected stdout:

```text
removed: [8, 2]
source: [[8, 2], [3, 5]]
audit: [[8, 2], [3, 5]]
working: [[3, 9], [4, 1]]
preserved: True
distinct: True True
```

The removed row belongs to the working graph. Sorting occurs before editing. The original source retains both rows and their values. Checking only source == audit is insufficient by itself: also compare both with the predicted original values and test identity.

### Example 34 — Reproduce the shallow-copy defect

```python
source = [[8, 2], [3, 5]]
working = source.copy()
working.pop(0)
working.append([4, 1])
working.sort()
working[0][1] = 9
print(source, working)
print(source[1] is working[0])
```

Expected stdout:

```text
[[8, 2], [3, 9]] [[3, 9], [4, 1]]
True
```

The surviving original row was shared and changed. This is a failed ownership contract even though Python executes the program successfully.

### Trace and acceptance cases

| Stage | Source | Working |
|---|---|---|
| Copy | [[8, 2], [3, 5]] | [[8, 2], [3, 5]] |
| Pop | unchanged | [[3, 5]] |
| Append | unchanged | [[3, 5], [4, 1]] |
| Sort | unchanged | [[3, 5], [4, 1]] |
| Edit | unchanged | [[3, 9], [4, 1]] |

Test these variations by modifying the input literals and the fresh row or replacement value in Example 33 (the working-copy report). Predict first; run separately. Do not execute the entire lesson as one script.

| Source | Added row | Replacement | Expected final working | Expected removed |
|---|---|---:|---|---|
| [[8, 2], [3, 5]] | [4, 1] | 9 | [[3, 9], [4, 1]] | [8, 2] |
| [[1, 2], [7, 6]] | [2, 0] | 4 | [[2, 4], [7, 6]] | [1, 2] |
| [[0, 0], [0, 0]] | [0, 0] | 1 | [[0, 1], [0, 0]] | [0, 0] |
| [[5, 5], [3, 8]] | [3, 2] | 6 | [[3, 6], [3, 8]] | [5, 5] |

In every valid case, original and audit must match the initial values, and the working outer list must not be the original. Note that the identity check in the baseline report compares source[1] to working[0]; when sorting relocates that row, it is not enough to establish all-row isolation. Test both working row identities against the surviving original row explicitly. The newly appended row is a fresh literal. Also compare the removed row identity with source[0].

Negative drills (separate runs): replace source with `[]` to observe `IndexError` at pop; use source `[[1, 2], []]` and an added row `[4, 1]` to observe `IndexError` on the first sorted empty row during element replacement; replace the surviving first feature with a string to observe `TypeError` during sorting. These are deliberate invalid-contract inputs, not supported business cases. Confirm original data remains unchanged and identify which earlier working mutations have already occurred. Do not reuse a failed working batch. A successful script output is not evidence that arbitrary inputs are supported.

Independent variation: keep the baseline source but replace the append operation with insertion of `[2, 4]` at position 0, sort ascending, and change the second feature of the first sorted row to 7. Predict the final rows, removed row and identity relations; implement and record actual results without copying a complete solution. Explain why inserting first and then sorting may change the intended order.

## 12. Independent exercises — no solution code provided

Complete these without AI-generated implementations. You may use official language documentation after the first prediction attempt. Each exercise requires a fresh script, expected outputs written before running, actual observations, one normal case, a boundary or negative case, and a brief explanation of the reference graph. Do not add loops or functions merely to shorten the exercise; fixed-size cases are intentional.

### Exercise A — Method contract inspector

**Goal:** select the correct list method and track its return value separately. Start with a list of job IDs. Append a new integer, extend by two integers, remove the first occurrence of a specified ID, pop the last item and produce a sorted independent list. Print the final working list, removed last value, sorted list, and whether the two lists are the same object. Use an initial list of up to 8 integers. The added values are fixed-size inputs. For a missing removal target, let the method raise its documented exception in an isolated run; do not invent a sentinel.

| Initial | Append | Extend | Remove | Expected final | Expected popped | Expected sorted |
|---|---:|---|---:|---|---:|---|
| [3, 1, 3] | 2 | [5, 4] | 3 | [1, 3, 2, 5] | 4 | [1, 2, 3, 5] |
| [] | 8 | [2, 9] | 8 | [2] | 9 | [2] |
| [1] | 1 | [1, 1] | 1 | [1, 1] | 1 | [1, 1] |
| [5] | 6 | [7, 8] | 0 | ValueError at remove | not reached | not reached |

Acceptance: sorted list is a distinct outer object even if equal by value; remove deletes only the first equal occurrence; pop returns an integer rather than a list. Add one case of your own where the order after sorting differs from the working order. Explain why assigning the return value of `sort` would fail the output contract.

### Exercise B — Independent row construction

**Goal:** construct a 3-by-2 grid with independent rows, set one cell, then compare it with the repeated-row construction. Use only fixed-size row literals or independent row expressions. Record the grid and all three pairwise row identity checks before and after editing. Repeat with a different row and column. A negative case must attempt an invalid inner index in its own script.

| Selected cell | Value | Expected independent grid |
|---|---:|---|
| row 0, column 1 | 7 | [[0, 7], [0, 0], [0, 0]] |
| row 2, column 0 | 4 | [[0, 0], [0, 0], [4, 0]] |
| row 1, column 1 | 0 | [[0, 0], [0, 0], [0, 0]] |
| row 0, column 2 | 1 | IndexError |

Acceptance: all pairwise row identities are different for the independent grid, even in the zero-value case. For the repeated-row grid, all row identities are the same. Explain why equal values cannot prove independent rows. Draw before/after reference graphs for one case.

### Exercise C — Nested snapshot isolation

**Goal:** start with two distinct rows of two integers each. Make a shallow copy and edit the second feature of the first row; observe and record the source mutation. Start again from fresh original values, make a deep copy, perform the same edit, and record source preservation. Finally start fresh and perform a targeted copy of only the first row. The second row must remain shared under that last contract. Use `is` and `is not` on the outer lists and both rows.

| Initial | New second feature | Expected deep working | Expected deep source |
|---|---:|---|---|
| [[1, 2], [3, 4]] | 9 | [[1, 9], [3, 4]] | [[1, 2], [3, 4]] |
| [[0, 0], [0, 0]] | 5 | [[0, 5], [0, 0]] | [[0, 0], [0, 0]] |
| [[2, 3], [4, 5]] | 3 | [[2, 3], [4, 5]] | [[2, 3], [4, 5]] |

Acceptance: shallow copy has different outer identity but shares both rows; deep copy shares neither ordinary row with the source; targeted copy shares only the untouched second row. Even when replacement equals the existing value, the identity checks must still distinguish the ownership strategies. Failure investigation: construct two slots pointing to the same row, deep-copy that graph and modify one cloned row. Record why both clone slots change while the source does not. Do not claim that deepcopy de-aliases repeated references. Additional negative case: attempt editing a nonexistent column in an isolated ragged-row input; predict `IndexError`.

## 13. Mini-project specification — audit-safe experiment batch

Design a small, fixed-size program that combines the previous exercises: preserve three synthetic two-feature rows, create a deep working copy, remove one row by a documented position, extend with two fresh rows, reverse the working order, then produce a separate ascending sorted view. Update one working feature only after explaining whether the sorted view should observe that edit. If independent snapshots are required, take a deep copy of the sorted view before mutating its descendants. Use no external libraries beyond `copy` and no real datasets.

Acceptance: original remains exactly the initial batch; all required working mutations are observed; sorted view order matches the moment of sorting; any intended shared descendants are documented; an isolated empty-pop or incomparable-sort case produces its expected exception. Provide an IPO table, a reference diagram, a manual trace, expected and actual outputs, and a short trade-off explanation of targeted versus full copying. This is a lesson-scale project, not the separate module-level project repository.

## 14. Knowledge assessment and review

Answer without running code first.

1. What is the difference between append and extend when the argument is `[2, 3]`?
2. Why does `a = a.sort()` lose the name binding to the list?
3. How do remove, pop and del differ in selection and return value?
4. What does index return if the match occurs after a nonzero start bound? What happens if it is missing?
5. Why can `remove(True)` remove an integer 1?
6. Does reverse establish descending order? Give a counterexample.
7. Define stable sorting and explain the difference between sort and sorted.
8. Why does `[[0]*2]*3` create three references to one row?
9. Explain why `matrix[1][1]` can fail even when outer index 1 exists.
10. Why can a shallow copy protect outer-slot replacement but not inner-row mutation?
11. What is the purpose of memoization during deepcopy? What happens to repeated references and cycles?
12. Why is a deep copy not a universal snapshot of an arbitrary object or concurrent system?
13. When is a targeted row copy enough, and when is it not enough?
14. Compare the cost of a front insertion and an end append. What does amortized mean?
15. How would you verify source preservation even when old and new values compare equal?

Self-check rubric: your answers must distinguish reference identity from value equality, operation side effects from returned values, value-based removal from positional extraction, stable sorting from reversal, and ordinary list-graph copying from general object-copy guarantees. Use counterexamples from your own practice rather than memorized wording.

## 15. Completion gate and evidence

Proposed lesson-level mastery gate (not a substitute for the official module gate): answer at least 12 of 15 questions correctly, and satisfy every critical practical requirement below. If any critical ownership or error-handling prediction is wrong, remediate and repeat on a different input before proceeding.

- [ ] Predict all 11 list method contracts and distinguish in-place return values.
- [ ] Explain the append/extend shape difference and demonstrate a missing-value failure.
- [ ] Demonstrate the repeated-row defect and independent row repair.
- [ ] Draw reference graphs for shallow, deep and targeted copies and verify identities.
- [ ] Explain why deepcopy preserves repeated references within a clone.
- [ ] Complete guided variation, three independent exercises and mini-project without generated solutions.
- [ ] Record normal, boundary and negative observations, including mismatches and corrective steps.
- [ ] Explain one copying cost trade-off and one limitation of the synthetic contract.

Use this evidence template per task:

```text
Task / date:
Python version / OS:
Input contract and exact input:
Predicted output / exception:
Predicted reference graph and invariants:
Actual observation:
Mismatch and root cause:
Correction and rerun evidence:
Independent variation:
What I can explain without AI:
```

AI-assisted work is optional only after an independent attempt: if you later request an explanation or review, verify every proposed change with your own small tests. Do not accept an answer that merely suppresses errors, changes expected results to match defective code or deletes a failing test. Preserve your original observations and explain any corrections. Save evidence locally; it is distinct from this lesson's expected examples.

## 16. Summary and next lesson

A list method changes state, returns a value, or both according to its contract. A shallow copy protects the outer container; a deep copy can isolate ordinary nested lists but retains repeated-reference topology. Choose the least expensive strategy that meets the explicit ownership contract, and verify identity as well as value. The next lesson, `13-tuples-and-unpacking.md`, introduces fixed-position immutable containers and unpacking. Do not advance until you can independently explain and demonstrate this lesson's critical behaviors.
