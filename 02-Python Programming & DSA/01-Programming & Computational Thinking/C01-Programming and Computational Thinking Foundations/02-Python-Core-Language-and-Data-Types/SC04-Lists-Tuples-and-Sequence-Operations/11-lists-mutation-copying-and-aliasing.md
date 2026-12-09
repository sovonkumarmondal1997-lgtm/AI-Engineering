# 11 — Lists, Mutation, Copying and Aliasing

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC04-Lists-Tuples-and-Sequence-Operations  
**Position:** 234/309 · Module 11/29  
**Baseline:** Python 3.12; standard library only.

## 1. Purpose, prerequisites and learning outcomes

An ML data preparation program receives a batch of feature values. One component needs to edit a working batch; another needs the original values for evaluation. If both components accidentally use the same mutable list, an apparently local update can silently alter the evaluation input. Understanding which objects are shared is essential for preventing this type of defect.

Prerequisites: Module 01 input–process–output (IPO), expressions and state tracing; lesson 03 name binding; lesson 06 operators; lesson 09 sequence indexing and slicing; lesson 10 string methods returning lists. Review those topics if the terms are unfamiliar. No loops, user-defined functions, external packages or exception handlers are necessary for the practical work here.

By the end you should be able to:

- Create ordered lists and explain the difference between a list, an element and an index.
- Read and replace elements and slices, including negative indexes and boundary cases.
- Distinguish rebinding a name from mutating an object.
- Draw object-reference diagrams and predict changes through aliases.
- Create an independent outer list and explain why a shallow copy does not recursively copy its elements.
- Compare assignment, slicing, `list()`, `copy()` and concatenation.
- Identify accidental mutation in data processing and select an appropriate ownership contract.
- Verify normal, empty and invalid inputs independently, using explicit expected states.

### Working method

Create a local practice directory. Save each numbered example separately as a UTF-8 `.py` file. Confirm the interpreter with `python --version` and run `python example.py` (or your configured `python3` or Windows `py -3.12`). The outputs shown below are expected results, not observations from your machine. Write your predictions before executing. Negative examples are deliberately invalid: run them separately and compare exception classes rather than exact message wording.

Use only synthetic data, lists of at most 32 elements, and small repetition counts (at most 8). Do not use customer datasets, live configurations or secrets. No network, file deletion or installation is required. The full list-method inventory and detailed nested/deep-copy mechanisms belong to lesson 12; tuple semantics to lessons 13–14; general object identity and mutability to lessons 20–21.

## 2. What a list is and why it matters

A list is a built-in mutable sequence. A sequence has an order, so position zero and position one are different locations even when their elements compare equal. Mutable means that the list can change its immediate element references and its length without necessarily becoming a different object.

Lists can be empty, contain duplicates, and hold references to objects of different types. A list does not declare a single element type or automatically enforce a data schema. In engineering, however, a homogeneous list is often easier to validate: for example, a batch of integer IDs, a collection of strings or a vector of numeric measurements. An arbitrary mixture of objects can violate the expectations of the next component even though Python accepts it.

### Example 01 — Creating lists

```python
empty = []
counts = [4, 8, 4]
record = ['run-01', 12, True, None]
print(empty, len(empty))
print(counts, len(counts))
print(record)
print(type(counts).__name__)
```

Expected stdout:

```text
[] 0
[4, 8, 4] 3
['run-01', 12, True, None]
list
```

The repeated `4` occupies two positions. `None` is an actual element, not an absent position. The empty list has length zero and does not contain `None`.

### Example 02 — Constructor and text conversion

```python
letters = list('ML')
tags = 'train,eval'.split(',')
print(list(), letters, tags)
print(type(tags).__name__)
```

Expected stdout:

```text
[] ['M', 'L'] ['train', 'eval']
list
```

`list()` makes an empty list when no argument is supplied. With an iterable argument, it consumes the items in order. A string is iterable over its code points; `list('ML')` therefore does not produce `['ML']`. Use `[text]` if you want one element containing an entire string. The general iterator protocol is a later topic.

### Example 03 — A constructor requires an iterable

```python
list(5)
```

Expected exception: `TypeError` (no stdout).

To make a one-element list, use `[5]`. To make five zero-valued slots, `[0] * 5` is suitable because integer objects are immutable.

## 3. Internal model: references, length and capacity

In the Python object model, a list contains references to other objects. A name refers to the list; each occupied list position refers to an element. A reference diagram shows logical relationships, not literal memory addresses.

```text
name: batch
     |
     v
List L1 (length 3)
+---------+---------+---------+
| slot 0  | slot 1  | slot 2  |
+----|----+----|----+----|----+
     v         v         v
  int 12    int 20    int 12
```

The two occurrences of `12` may refer to the same immutable object; no identity guarantee for independently obtained integers is needed here. Replacing slot 0 does not edit the integer itself. It changes which object that slot refers to.

**CPython implementation model.** A built-in list is backed by a resizable array of object references. The reference slots, rather than arbitrary element payloads, are laid out consecutively in the underlying array. The list object tracks its length and allocated storage. Capacity may exceed length so repeated append operations usually avoid resizing. When the array needs more space, its backing storage may move, while the list's Python identity remains the same. This description is implementation-specific; Python does not require all interpreters to use the same physical layout or growth strategy.

```text
Logical list: [12, 20, 30]
Illustrative internal capacity: 5 reference slots

  used    used    used    spare   spare
+-------+-------+-------+-------+-------+
| ref   | ref   | ref   |       |       |
+-------+-------+-------+-------+-------+
    |       |       |
    v       v       v
   12      20      30

length = 3; illustrative capacity = 5
```

Do not try to index spare storage. It is not part of the public sequence. The diagram does not specify actual allocation size or object overhead.

## 4. Reading elements and slices

The indexing rules already learned for strings also apply to lists. For a list of length `n`, ordinary valid nonnegative indexes are 0 through `n - 1`. An index from `-n` through `-1` is relative to the end. Indexing yields the referenced element itself; a slice yields a new list containing references to the selected elements.

### Example 04 — Positive and negative indexing

```python
batch = [10, 20, 30, 40]
print(batch[0], batch[2], batch[-1], batch[-4])
print(type(batch[0]).__name__)
```

Expected stdout:

```text
10 30 40 10
int
```

### Example 05 — Out-of-range indexing

```python
batch = [10, 20, 30]
print(batch[3])
```

Expected exception: `IndexError` (no stdout).

### Example 06 — Empty list indexing

```python
batch = []
print(batch[-1])
```

Expected exception: `IndexError` (no stdout).

### Example 07 — A fractional index is not a position

```python
batch = [10, 20, 30]
print(batch[1.0])
```

Expected exception: `TypeError` (no stdout).

Even though `1.0 == 1`, built-in list indexing requires an integer index or an object supporting the integer-index protocol, not an arbitrary numeric value. Booleans can act as integer indexes, but should not be accepted accidentally as index data in an interface.

### Example 08 — Slicing and clipping

```python
batch = [10, 20, 30, 40, 50]
print(batch[1:4])
print(batch[-2:])
print(batch[::2])
print(batch[::-1])
print(batch[99:])
print(batch[-99:2])
```

Expected stdout:

```text
[20, 30, 40]
[40, 50]
[10, 30, 50]
[50, 40, 30, 20, 10]
[]
[10, 20]
```

The stop position is excluded. Slice boundaries are normalized and clipped; an excessive boundary is not necessarily an error. A negative step changes direction. Omitting a boundary is not always equivalent to specifying zero or minus one, especially when stepping backwards.

```text
boundary: 0    1    2    3    4    5
          | 10 | 20 | 30 | 40 | 50 |
index:       0    1    2    3    4
               |--------------|
                [1:4] selects 20, 30, 40
```

### Example 09 — Invalid zero step

```python
batch = [10, 20]
print(batch[::0])
```

Expected exception: `ValueError` (no stdout).

### Example 10 — Element versus single-element slice

```python
batch = [10, 20, 30]
print(batch[1], type(batch[1]).__name__)
print(batch[1:2], type(batch[1:2]).__name__)
print(20 in batch, [20] in batch)
```

Expected stdout:

```text
20 int
[20] list
True False
```

Membership looks for an element, not a contiguous subsequence. The second membership test asks whether the list `[20]` is itself an element. Do not confuse it with testing whether integer `20` is present.

## 5. Mutation: replacing references in an existing list

An assignment to a name changes that name's binding. An assignment to a list position changes the contents of the existing list. The right-hand expression is evaluated before the target is assigned. A successful item replacement preserves the list's identity and length.

### Example 11 — Replace a slot without rebinding the list

```python
batch = [10, 20, 30]
saved_value = batch[1]
before = id(batch)
batch[1] = 25
print(batch, saved_value)
print(id(batch) == before, len(batch))
```

Expected stdout:

```text
[10, 25, 30] 20
True 3
```

The integer `20` has not changed. The name `saved_value` still refers to it, while slot 1 refers to `25`. `id()` is used only to compare identity while the same object remains alive. Do not save or compare raw identifier numbers across separate runs.

### Example 12 — Assignment beyond the end is invalid

```python
batch = [10, 20]
batch[2] = 30
```

Expected exception: `IndexError` (no stdout).

Use an insertion or append operation to grow the list, rather than assigning to a nonexistent position.

### Example 13 — Append and its return value

```python
batch = [10, 20]
result = batch.append(30)
print(batch, result)
```

Expected stdout:

```text
[10, 20, 30] None
```

`append()` adds one element in place. Its result is `None`, not the changed list. `batch = batch.append(30)` would mutate the original and then bind `batch` to `None`. Keep the mutation as its own statement. Full method coverage is the next lesson.

### Example 14 — Slice replacement can change length

```python
batch = [10, 20, 30, 40]
original_identity = id(batch)
batch[1:3] = [21, 22, 23]
print(batch, len(batch))
batch[1:4] = [99]
print(batch, id(batch) == original_identity)
```

Expected stdout:

```text
[10, 21, 22, 23, 40] 5
[10, 99, 40] True
```

A contiguous slice with step one can be replaced by a different number of items. This can grow or shrink the existing list. The right-hand side must be iterable. The operation replaces references rather than modifying the objects those references previously pointed to.

### Example 15 — Extended slice replacement

```python
batch = [10, 20, 30, 40]
batch[::2] = [11, 31]
print(batch)
```

Expected stdout:

```text
[11, 20, 31, 40]
```

### Example 16 — Extended slice length mismatch

```python
batch = [10, 20, 30, 40]
batch[::2] = [99]
```

Expected exception: `ValueError` (no stdout).

A slice assignment with a step other than one must provide the same number of items as the selected positions. In this example two positions are selected, so one replacement is insufficient.

### Example 17 — Insert, delete and clear using slices

```python
batch = [10, 30]
batch[1:1] = [20]
print(batch)
del batch[0]
print(batch)
batch[:] = []
print(batch)
```

Expected stdout:

```text
[10, 20, 30]
[20, 30]
[]
```

An empty contiguous slice can be used as an insertion location. `del batch[0]` removes a position; the later positions shift left. `batch[:] = []` empties the existing list. This is not the same as `batch = []`, which binds the name to a different empty list. Deletion removes a reference; it does not guarantee destruction of the former element because other references may exist.

## 6. Aliasing and the mandatory reference-tracing exercise

An alias is another reference to the same object. When two names refer to one list, mutation through either name is observable through the other. Aliasing is not inherently wrong: it is useful when a single shared state is intentional. It becomes a defect when the interface promises independent state or a preserved original.

### Example 18 — Roadmap exercise: assignment versus full slicing

Before running, draw the objects and predict each line. The three names are not three independent list objects.

```python
a = [1, 2]
b = a
c = a[:]
b.append(3)
print(a, b, c)
print(a is b, a is c)
print(a == b, a == c)
```

Expected stdout:

```text
[1, 2, 3] [1, 2, 3] [1, 2]
True False
True False
```

Execution trace:

| Step | Operation | List L1 | List L2 | Bindings |
|---|---|---|---|---|
| 1 | `a = [1, 2]` | `[1, 2]` | absent | a → L1 |
| 2 | `b = a` | `[1, 2]` | absent | a, b → L1 |
| 3 | `c = a[:]` | `[1, 2]` | `[1, 2]` | a, b → L1; c → L2 |
| 4 | `b.append(3)` | `[1, 2, 3]` | `[1, 2]` | unchanged |

```text
Before append:
 a ----+                  c
       v                  |
 b --> L1 [1, 2]          v
                        L2 [1, 2]

After b.append(3):
 a ----+
       v                  c --> L2 [1, 2]
 b --> L1 [1, 2, 3]
```

L1 and L2 contain references to the same original element objects after the copy; the diagram abbreviates them as values. The two outer lists have different identities, so appending to one does not add a slot to the other. Integers cannot be mutated, making the distinction easy to observe.

`is` asks whether two references designate the same object. `==` compares values using the types' equality semantics. A copy can initially be equal in value but still independent at the outer-list level.

### Example 19 — Rebinding does not mutate an alias

```python
source = [10, 20]
working = source
working = [99]
print(source, working, source is working)
```

Expected stdout:

```text
[10, 20] [99] False
```

The old list remains accessible through `source`. Rebinding `working` does not alter that list. In contrast, `working[0] = 99` before the rebinding would change the shared list.

### Example 20 — Separate construction versus shared initialization

```python
first = []
second = []
first.append(1)
print(first, second, first is second)
a = b = []
a.append(2)
print(a, b, a is b)
```

Expected stdout:

```text
[1] [] False
[2] [2] True
```

Each separate list display creates its own list. A chained assignment evaluates the right-hand side once and binds both names to the result.

### Example 21 — `+=` versus `+` for built-in lists

```python
source = [10, 20]
working = source
working += [30]
print(source, working, source is working)
working = working + [40]
print(source, working, source is working)
```

Expected stdout:

```text
[10, 20, 30] [10, 20, 30] True
[10, 20, 30] [10, 20, 30, 40] False
```

For a built-in list, `+=` extends in place. Concatenation with `+` creates a new list. Augmented assignment behavior depends on the object type; do not infer that all uses of `+=` mutate their operands. Both operations reuse element references, not recursively cloned elements.

### Example 22 — Clearing through an alias versus rebinding

```python
source = [10, 20]
working = source
working[:] = []
print(source, working, source is working)
working = [7]
print(source, working, source is working)
```

Expected stdout:

```text
[] [] True
[] [7] False
```

This distinction matters when one component holds a reference to a queue that another component resets. Resetting the shared queue in place is different from replacing a local name with a new queue.

## 7. Copying and ownership boundaries

A shallow copy is a new outer container whose slots refer to the original elements. It protects against changes to the copied list's own slots and length. It does not isolate mutation of shared element objects. For a flat list of immutable values, shallow copying is often sufficient for independent editing of positions.

### Example 23 — Three ways to make a shallow copy

```python
source = [10, 20]
sliced = source[:]
constructed = list(source)
copied = source.copy()
print(sliced == source, constructed == source, copied == source)
print(sliced is source, constructed is source, copied is source)
sliced[0] = 99
constructed.append(30)
copied[:] = []
print(source, sliced, constructed, copied)
```

Expected stdout:

```text
True True True
False False False
[10, 20] [99, 20] [10, 20, 30] []
```

These methods are equivalent for the ordinary built-in list and this purpose. Prefer whichever communicates the intended ownership boundary clearly. `copy.copy()` is a generic standard-library shallow-copy operation; detailed copy protocols are beyond this lesson.

### Example 24 — Shallow copy shares a mutable element

```python
row = [10, 20]
source = [row]
working = source[:]
print(source is working, source[0] is working[0])
working[0][1] = 99
print(source, working)
working[0] = [5, 6]
print(source, working)
```

Expected stdout:

```text
False True
[[10, 99]] [[10, 99]]
[[10, 99]] [[5, 6]]
```

```text
source --> outer L1 [ref R1] --+
                               +--> inner R1 [10, 20]
working -> outer L2 [ref R1] --+

After working[0][1] = 99: both paths reach R1 [10, 99].
After working[0] = [5, 6]: L2 points to a different inner list.
```

The first write follows two levels of indexing and mutates R1. The second write changes a reference in L2 itself. This is the essential limit of shallow copying. Lesson 12 will teach deep copying and repeated nested-list initialization in detail. Do not assume that a deep copy duplicates external resources or every object identity; copy behavior depends on types and protocols.

### Example 25 — Repetition copies references, not mutable elements

```python
item = [0]
repeated = [item] * 2
print(repeated[0] is repeated[1])
repeated[0][0] = 7
print(repeated)
```

Expected stdout:

```text
True
[[7], [7]]
```

Repeating a list replicates the reference slots. Repetition with immutable scalar elements is normally safe for independent slot replacement, but repeating references to mutable rows can produce unexpected coupling. For two independent empty rows use `[[], []]`. General row construction is taught later.

### Example 26 — In-place repetition affects aliases

```python
source = [1, 2]
working = source
working *= 2
print(source, working is source)
working *= 0
print(source, working is source)
```

Expected stdout:

```text
[1, 2, 1, 2] True
[] True
```

A zero or negative repeat count clears a built-in list in place when using `*=`. Ordinary `*` creates a new outer list. Never use unbounded input as a repetition count.

## 8. Choosing operations and understanding costs

| Operation (ordinary built-in list) | Changes original list? | Result or effect |
|---|---|---|
| `b = a` | No | Another binding to a |
| `b = a[:]` | No | New outer list |
| `b = list(a)` | No | New outer list |
| `b = a.copy()` | No | New outer list |
| `a[i] = x` | Yes | Replaces one reference |
| `a[i:j] = values` | Yes | Replaces a range, may resize |
| `a.append(x)` | Yes | Adds one item; returns None |
| `b = a + other` | No | New concatenated list |
| `a += other` | Yes | Extends existing list |
| `a *= n` | Yes | Repeats existing references in place |
| `del a[i]` | Yes | Removes one slot |
| `a = []` | No | Rebinds name to new list |

These effects are for built-in lists, not arbitrary user-defined classes. In-place operations may allocate temporary storage or resize backing arrays; preserving identity does not mean zero allocation.

For CPython, with `n` current items and `k` selected or added items, the following is a useful reference-slot cost model for ordinary objects, excluding custom equality methods, destructors, allocation failures and other object-specific effects. Big-O notation describes how work or storage grows with input size, not a measured duration.

| Operation | Typical asymptotic work | New reference storage |
|---|---|---|
| Name binding | O(1) | No new list |
| Index lookup / replacement | O(1) | No new outer list |
| Slice read selecting k items | O(k) | O(k) |
| Full shallow copy | O(n) | O(n) |
| Append | Amortized O(1); occasional O(n) resize | May resize |
| Insert/delete near front | O(n) shifting in worst case | May resize |
| Membership | O(n) comparisons worst case | No new outer list |
| Concatenate lists of sizes n and k | O(n + k) | O(n + k) |

Amortized means the average cost per operation over a sequence of operations, not a guarantee that every append is constant time. A fixed number of reference slots is not the total memory footprint: element objects may be shared or large. For a million references, even a shallow copy has a cost, and repeatedly copying a growing list may accumulate quadratic work. These are qualitative algorithmic models, not runtime measurements or cross-interpreter guarantees. For numerical arrays requiring fixed dtypes and vectorization, specialized array libraries may be appropriate later; a list is not a tensor.

### Practical ownership contracts

Decide who owns the mutable data before choosing an operation:

- **Borrowed read-only input:** inspect without mutating. The caller still owns it; this is a behavioral promise, not a built-in list access restriction.
- **Shared mutable state:** multiple names or components intentionally observe changes. Document who may update it and when.
- **Independent outer working list:** make a shallow copy at the boundary if only top-level slots or length will change.
- **Independent nested state:** isolate the relevant mutable descendants, using a defined copying strategy. A shallow copy alone is insufficient.

Copying does not automatically validate element types, sanitize data, ensure thread safety, produce an atomic snapshot under concurrent modification, or transfer ownership. Avoid using `id()` values as permanent record identifiers. Avoid mutation during iteration unless the algorithm is designed to account for changing positions; the iteration and safe traversal patterns belong to later modules.

## 9. Guided project — Feature-batch working snapshot

### Requirements and contract

A synthetic batch contains exactly three integer feature counts between 0 and 100 inclusive. The source list must remain unchanged. Prepare a working list with the middle value replaced by a proposed count and append one additional count. Preserve an audit snapshot of the original outer list. Counts are integers, not Boolean flags. These restrictions are a proposed learning contract, not a production schema. The runnable example assumes valid inputs; complete controlled rejection of invalid inputs requires later control flow. Test invalid inputs as diagnostic cases, not as accepted data.

Input: original `[12, 20, 8]`, replacement `25`, extra `4`.

Process: predict the reference graph; capture an audit snapshot; copy the source; replace the middle slot; append the extra; compare original and snapshot and inspect identities.

Acceptance: original and audit equal `[12, 20, 8]`; working equals `[12, 25, 8, 4]`; all three outer lists have distinct identities; source length 3, working length 4. The snapshot is sufficient here because the elements are immutable integers. Do not add a nested record without reconsidering the contract.

### Example 27 — Demonstrate the defect

```python
source = [12, 20, 8]
audit = source[:]
working = source
working[1] = 25
working.append(4)
print('Source:', source)
print('Working:', working)
print('Preserved:', source == audit)
```

Expected stdout:

```text
Source: [12, 25, 8, 4]
Working: [12, 25, 8, 4]
Preserved: False
```

The data values are reasonable but the ownership requirement fails. This is a logical defect, not a syntax error or exception. The audit snapshot reveals the change; it does not prevent it.

### Example 28 — Correct the ownership boundary

```python
source = [12, 20, 8]
audit = source[:]
working = source[:]
working[1] = 25
working.append(4)
print('Source:', source)
print('Working:', working)
print('Audit:', audit)
print('Preserved:', source == audit)
print('Independent:', source is not working and source is not audit and working is not audit)
print('Lengths:', len(source), len(working))
```

Expected stdout:

```text
Source: [12, 20, 8]
Working: [12, 25, 8, 4]
Audit: [12, 20, 8]
Preserved: True
Independent: True
Lengths: 3 4
```

### Guided variation and failure matrix

Make the changes in fresh scripts, not cumulatively in the same interpreter session. Predict the state and acceptance decision first.

| Source | Replacement | Extra | Expected working result or failure | Contract status |
|---|---:|---:|---|---|
| `[0, 0, 0]` | 0 | 0 | `[0, 0, 0, 0]` | Valid |
| `[100, 100, 100]` | 100 | 100 | `[100, 100, 100, 100]` | Valid |
| `[1, 2, 3]` | 2 | 0 | `[1, 2, 3, 0]` | Valid |
| `[]` | 25 | 4 | IndexError on replacement | Invalid |
| `[1]` | 25 | 4 | IndexError on replacement | Invalid |
| `[1, 2]` | 25 | 4 | `[1, 25, 4]` | Invalid length, not rejected |
| `[1, 2, 3]` | True | 4 | `[1, True, 3, 4]` | Invalid type, not rejected |
| `[1, 2, 3]` | 101 | 4 | `[1, 101, 3, 4]` | Invalid range, not rejected |

For every non-exception case the original must match its audit copy, but that is only one acceptance condition. A preserved source does not prove valid working data. The contract must also check original length, exact element types and ranges, and proposed replacement and extra values before modifying or publishing anything. `type(value) is int` is an exact built-in integer test; `isinstance(value, int)` would also accept bool. At this stage write the complete validation logic as pseudocode:

```text
RECEIVE source, replacement, extra
IF source is not a built-in list of exactly 3 elements: reject
IF any count is not an exact integer in 0..100: reject
IF replacement or extra violates the same count contract: reject
CREATE audit and working as independent shallow outer copies
REPLACE working position 1 with replacement
APPEND extra
VERIFY original matches audit and all outer identities differ
PUBLISH working only after all requirements pass
```

The bounded lab avoids loops and conditionals in the implementation because the next module teaches them systematically. The diagnostic matrix does not claim to be a production validation implementation.

### Independent guided variation

Change the contract: keep the source and audit unchanged, retain only the first two values in the working list, replace the first value with `9` and append `0`. Do not copy the worked implementation line for line. Draw the intended references and design your own operations. For source `[3, 4, 5]`, expected working is `[9, 4, 0]`; for `[0, 0, 0]`, expected working is `[9, 0, 0]`. For an empty source, the specified first-slot replacement fails unless you explicitly validate and reject it first. Explain the order of operations and why the original is preserved.

## 10. Independent exercises (no supplied implementation)

Complete these in separate scripts. Before using AI or running code, write expected values, identities and exception classes. Keep your first attempt and document a correction if necessary. A correct output is insufficient without an explanation of the reference graph.

### Exercise A — Alias and rebind inspector

Create a source list, an alias and a shallow snapshot. Replace the alias's first element with 9, then rebind the alias to a new list containing 7. Print the source, alias and snapshot, and the identity comparisons between source and each of the other two names, both before and after rebinding. Source must be nonempty for this exercise.

| Source input | Source after mutation | Snapshot | Alias after rebinding |
|---|---|---|---|
| `[1, 2]` | `[9, 2]` | `[1, 2]` | `[7]` |
| `[0]` | `[9]` | `[0]` | `[7]` |
| `[9, 9]` | `[9, 9]` | `[9, 9]` | `[7]` |
| `[]` | IndexError | unchanged empty list | rebinding not reached |

Before rebinding, source and alias must have the same identity, source and snapshot different identities. After rebinding, both comparisons must be false. Explain why unchanged equal values in the third case cannot detect whether mutation was attempted. Design one additional holdout input.

### Exercise B — Independent sequence window

Read a list of four integers, obtain a shallow slice of positions 1 through 2 inclusive, replace the first element of that window with 99 and append 5. Verify the original is unchanged and that the window is a separate outer list. Use fixed synthetic data, not interactive parsing.

| Input | Expected window | Expected source |
|---|---|---|
| `[10, 20, 30, 40]` | `[99, 30, 5]` | `[10, 20, 30, 40]` |
| `[0, 0, 0, 0]` | `[99, 0, 5]` | `[0, 0, 0, 0]` |
| `[4, 5, 6, 7]` | `[99, 6, 5]` | `[4, 5, 6, 7]` |
| `[1]` | IndexError | `[1]` |
| `[]` | IndexError | `[]` |

The last two violate the four-item contract. Explain why slicing itself does not fail but subsequent indexing does. Test one additional four-item list and record your expected result before running.

### Exercise C — Shared descendant investigation

Build a source outer list containing one mutable row of two integers. Make a shallow outer copy. First replace the second integer through the copied row with 8. Then replace the whole copied row with a new row `[6, 7]`. Print both outer lists after each action and the identity relationships of the outer lists and row references. Do not use `deepcopy()` in this exercise.

| Input row | Source after inner edit | Copy after inner edit | Copy after whole-row replacement |
|---|---|---|---|
| `[1, 2]` | `[[1, 8]]` | `[[1, 8]]` | `[[6, 7]]` |
| `[0, 0]` | `[[0, 8]]` | `[[0, 8]]` | `[[6, 7]]` |
| `[5, 8]` | `[[5, 8]]` | `[[5, 8]]` | `[[6, 7]]` |
| `[1]` | IndexError | No subsequent edit | Not reached |

Outer identity is different throughout; row identity is shared until the whole-row replacement. Explain why the source remains changed after replacing the copied row. Create a separate variation in which the original row is protected before any inner edit (hint: choose which individual row to copy). The source must remain equal to its initial value; a full deep-copy mechanism is not required for this one-row structure.

## 11. Systematic debugging and engineering review

When a list changes unexpectedly, locate every write and distinguish name assignments from item/slice assignments, augmented assignment and mutating method calls. Before a suspicious write, record the list contents and identity relationships. Trace the first point at which the invariant fails, rather than patching the final display. For nested containers, trace the exact object at the mutated depth. Use a minimal synthetic reproduction to avoid exposing data.

| Symptom | Likely cause | Diagnostic | Corrective direction |
|---|---|---|---|
| Original changed with working list | Aliasing | `source is working` | Copy at ownership boundary |
| Copy's row changes original row | Shared descendant | `source[0] is working[0]` | Isolate required row before editing |
| List suddenly becomes None | Assigned mutating method result | Inspect statement and type | Separate mutation from binding |
| IndexError on empty or short input | Invalid position | Check length and index | Validate preconditions |
| ValueError replacing extended slice | Wrong replacement length | Count selected positions | Match the selected length |
| Unexpected growth after `+=` | In-place extension | Inspect aliases | Use new-list concatenation if required |
| Repeated rows all change | Shared element reference | Compare row identity | Construct independent rows |

For review, ask whether the operation needs a new list or deliberately modifies shared state. Check the actual requirement, including element types, shape and whether an immutable audit copy is sufficient. Never equate a successful example with a complete production contract. When reviewing AI-generated code, verify all mutation paths, independently derive expected states, and test a counterexample that would fail if a copy were removed. Do not accept an explanation that simply says "Python passes by reference"; name binding, object identity and mutation are more precise concepts.

## 12. Knowledge assessment and mastery gate

Answer without executing code or using AI initially. Then use the interpreter to verify your own reasoning.

1. What does list mutability permit, and why does it not imply that an integer element is mutable?
2. What are the valid positive and negative indexes for a length-three list?
3. Why can `a[100:]` succeed while `a[100]` raises an exception?
4. Draw the reference graph for `b = a` and `c = a[:]`. What changes after `b.append(3)`?
5. Explain `==` versus `is` for two equal lists created separately.
6. Why does `a = []` differ from `a[:] = []` when an alias exists?
7. Compare `a += [4]` with `a = a + [4]` for ordinary lists.
8. Why does a shallow copy not protect a nested row from mutation?
9. Explain why append is amortized constant time in the usual CPython model but full copying scales with length.
10. Which ownership contract would you use for a read-only evaluation batch, and how would you test that another component has not changed it?

### Evidence template

For each exercise, record the following in your own local notes:

| Evidence field | Your record |
|---|---|
| Interpreter and operating system | |
| Input and preconditions | |
| Reference diagram before action | |
| Predicted stdout / exception | |
| Observed stdout / exception | |
| Reference diagram after action | |
| Invariant / acceptance decision | |
| Mismatch and root cause (if any) | |
| Corrective action and rerun evidence | |
| Independent holdout and rationale | |

Proposed lesson-level mastery gate: correctly explain at least eight of the ten conceptual questions, complete all three independent exercises and the independent guided variation, verify their normal and negative cases, and correctly diagnose both an aliasing defect and a shallow-copy descendant defect without AI assistance. A mistake is acceptable during practice if you independently explain and correct it; unresolved ownership or correctness defects block mastery. Do not declare completion just for running the examples.

## 13. Summary and next lesson

Lists are ordered mutable containers of references. Indexing accesses an element; slicing builds a new outer list. Assignment between names shares an object; item and slice assignment mutate it. A shallow copy isolates outer slots but not mutable descendants. Choose an ownership policy before modifying shared data, and verify both value invariants and identity relationships. Preserve original data deliberately, not accidentally.

Next: [12 — List methods, nested lists and shallow versus deep copy basics](12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md). This is a planned navigation target; its material is not required to finish the present lesson.
