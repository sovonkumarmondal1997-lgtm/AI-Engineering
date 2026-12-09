# 13 — Tuples and Unpacking

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC04-Lists-Tuples-and-Sequence-Operations  
**Position:** 236/309 · Module 13/29  
**Baseline:** Python 3.12; standard library only.

## 1. Purpose, prerequisites and learning outcomes

Imagine an inference service reports a measurement as `(42, 12.375, True)`. The three positions mean run identifier, latency in milliseconds, and success flag. A tuple is a useful way to carry this small positional record: its length and directly stored references cannot be edited after construction. But the tuple does not enforce a schema, validate a measurement, or recursively freeze nested objects. Misunderstanding these distinctions can lead to corrupted audit records, wrong metrics or silently swapped fields.

Prerequisites: Module 01 input–process–output (IPO), state tracing and expressions; lessons 03 (binding), 05–06 (types and operators), 09 (indexing and slicing), 11–12 (lists, aliasing and copying). No learner-written loops, functions, exception handlers or classes are required. A function return is previewed conceptually only; implementation belongs to the functions module.

By the end, you should be able to:

- Construct empty, singleton, multi-item and nested tuples; distinguish grouping parentheses from tuple syntax.
- Select positions, slices and ordinary sequence operations; explain order and duplicate elements.
- Trace references, name rebinding, and mutation of a contained list without changing tuple slots.
- Explain packing and fixed-arity unpacking of iterables; predict normal and wrong-length assignments.
- Identify when a tuple is unhashable, and explain why immutability is not the same as hashability.
- Design a small fixed-position record with field names, types, units and ownership rules; check a normal and negative case.
- Choose between tuples and lists based on the data contract, not an unmeasured speed claim.

### Study protocol

Use a local practice directory and UTF-8 `.py` files. Check `python --version` (or `python3 --version`, or `py -3.12 --version` on Windows). Copy each numbered Python block into a separate file, for example `tuple_01.py`; run `python tuple_01.py` with the configured interpreter. Do not include Markdown fences. All shown outputs are expected outcomes, not claims about your own execution. Predict first, execute second, compare third, then explain any mismatch. For intentional failures, compare the exception class rather than exact traceback wording. Every example is independent.

Use synthetic inputs only: at most 32 positions, nested depth at most 4, and at most 8 small records. No network access, third-party packages or credentials are required. Do not construct unbounded iterables or huge repeated tuples. The lab avoids uncontrolled resource consumption. Remove only the practice files you created when finished, if desired.

## 2. What is a tuple?

A tuple is a built-in ordered sequence of object references. An ordered sequence has positions, from zero to length minus one. It may contain repeated values and objects of different types. Its outer structure is immutable: after a tuple exists, Python code cannot insert, delete or replace its direct element references.

A tuple is not a mathematical set (order and duplicates matter), a fixed-type hardware array (its elements may have different types), or a named record (field meaning is a convention unless a separate interface enforces it).

A useful analogy is a sealed row of labelled positions. The references in the row cannot be replaced, but one reference may point to an editable notebook. Editing that notebook is not the same as replacing a reference in the row.

### Tuple versus list versus string

| Feature | Tuple | List | String |
|---|---|---|---|
| Ordered positions | Yes | Yes | Yes |
| Duplicate elements | Yes | Yes | Yes |
| Direct slot replacement | No | Yes | No |
| Variable types of elements | Yes | Yes | No; Unicode code points |
| Typical role | Fixed positional record | Growing or changing collection | Text |
| Hashable | Only if elements are hashable | No | Yes |

These are type properties and typical design choices, not mandatory usage patterns. A tuple can hold homogeneous items, and a list can hold heterogeneous items.

## 3. Creation and packing syntax

A comma-separated expression list in a tuple-forming context produces a tuple. Parentheses clarify grouping; a single parenthesized expression without a comma is just that expression. The empty tuple has its own syntax `()`. Commas also separate function arguments and list elements, so context matters. Use explicit parentheses for records in larger expressions to avoid ambiguity.

### Example 01 — Empty, singleton and multi-item tuples

Predict the outcome before executing this standalone script.

```python
empty = ()
singleton = (5,)
record = ('run-42', 12.375, True)
print(empty, len(empty))
print(singleton, len(singleton))
print(record, type(record).__name__)
```

Expected output:

```text
() 0
(5,) 1
('run-42', 12.375, True) tuple
```

The trailing comma makes a one-item tuple. The empty pair of parentheses makes a zero-item tuple.

### Example 02 — Grouping is not packing

Predict the outcome before executing this standalone script.

```python
a = (5)
b = 5,
c = (2 + 3) * 4
print(a, type(a).__name__)
print(b, type(b).__name__)
print(c)
```

Expected output:

```text
5 int
(5,) tuple
20
```

Grouping changes expression interpretation; it does not create a container by itself.

### Example 03 — Implicit packing and explicit grouping

Predict the outcome before executing this standalone script.

```python
x = 2
y = 3
point = x, y
same_value = (x, y)
print(point)
print(point == same_value)
```

Expected output:

```text
(2, 3)
True
```

Packing collects references to evaluated objects. Equal tuples need not be the same object.

### Example 04 — Constructor from an iterable

Predict the outcome before executing this standalone script.

```python
print(tuple())
print(tuple([10, 20]))
print(tuple('ML'))
print(tuple(range(3)))
```

Expected output:

```text
()
(10, 20)
('M', 'L')
(0, 1, 2)
```

An iterable supplies elements one at a time. Here range(3) supplies 0, 1 and 2; iteration is taught later. The constructor does not recursively convert nested lists.

### Example 05 — Constructor argument is not iterable

Predict the outcome before executing this standalone script.

```python
print(tuple(5))
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

A bare integer is one value, not a sequence of values. To wrap it, use `(5,)`.

### Example 06 — Constructor can reuse an existing tuple

Predict the outcome before executing this standalone script.

```python
record = tuple([1, 2])
same = tuple(record)
print(same == record)
print(same is record)
```

Expected output:

```text
True
True
```

For an ordinary built-in tuple, the constructor returns the existing tuple. Do not use tuple(t) to request a distinct object. Avoid assuming anything about identity reuse for separately evaluated literals or slices.

## 4. Internal representation and positional access

At the language level, tuple positions contain references to objects. For CPython, a built-in tuple is a fixed-size object with indexed reference slots, rather than a resizable list with spare capacity for append operations. Its referenced values may live separately. This conceptual layout omits object headers, alignment, allocator details and implementation-specific optimizations; do not infer exact memory consumption from it.

```text
record ---> tuple T1 (length 3)
            +-----------+-----------+-----------+
  position  |     0     |     1     |     2     |
            +-----|-----+-----|-----+-----|-----+
                  v           v           v
               'run-42'    12.375        True
                str         float        bool
```

The tuple's length and direct references are fixed. Indexing selects a reference; it does not clone the selected object. The usual integer index range for length n is 0 through n-1, or -n through -1. A slice selects positions following half-open bounds and a step; it returns a tuple, and may reuse an existing immutable object when appropriate. An out-of-range single index fails; a slice can clip to available bounds.

### Example 07 — Indexing and length

Predict the outcome before executing this standalone script.

```python
record = ('run-42', 12.375, True)
print(len(record))
print(record[0], record[-3])
print(record[1], record[-2])
print(record[-1])
```

Expected output:

```text
3
run-42 run-42
12.375 12.375
True
```

Negative indexes are relative to the end. Index -3 maps to zero for a length-three tuple.

### Example 08 — Slices, reverse and clipped ranges

Predict the outcome before executing this standalone script.

```python
t = (10, 20, 30, 40)
print(t[1:3])
print(t[-2:])
print(t[::-1])
print(t[99:])
print(t[:1], type(t[:1]).__name__)
```

Expected output:

```text
(20, 30)
(30, 40)
(40, 30, 20, 10)
()
(10,) tuple
```

The stop is excluded. A one-item slice is still a tuple, whereas an index selects an element.

### Example 09 — Index outside the sequence

Predict the outcome before executing this standalone script.

```python
t = (10, 20)
print(t[2])
```

Expected output:

No standard output.

Expected exception: `IndexError`. Run separately; the interpreter stops at the failing statement.

Length two permits positions 0 and 1, not position 2.

### Example 10 — Empty tuple has no last item

Predict the outcome before executing this standalone script.

```python
empty = ()
print(empty[-1])
```

Expected output:

No standard output.

Expected exception: `IndexError`. Run separately; the interpreter stops at the failing statement.

A negative index does not make an empty sequence nonempty.

### Example 11 — A slice step cannot be zero

Predict the outcome before executing this standalone script.

```python
t = (1, 2, 3)
print(t[::0])
```

Expected output:

No standard output.

Expected exception: `ValueError`. Run separately; the interpreter stops at the failing statement.

The step must advance the selection in either direction.

### Example 12 — Invalid index type

Predict the outcome before executing this standalone script.

```python
t = (1, 2, 3)
print(t[1.0])
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

An integral-looking float is not a valid built-in tuple index.

## 5. Ordinary sequence operations

Like lists, tuples support concatenation, repetition, membership and comparisons. Concatenation and repetition compute a tuple value, not an in-place change to its existing slots. They preserve element references rather than cloning descendants. For built-in tuple concatenation both operands must be tuples. Membership checks whether an equal element is present (identity shortcuts may also apply); it is not a recursive search. Sequence equality compares length and corresponding elements; order matters. Ordering between tuples is lexicographic: the first unequal corresponding pair determines ordering, and if all shared positions match, a shorter tuple precedes its longer prefix extension. This assumes relevant element comparisons are supported.

### Example 13 — Concatenation and repetition

Predict the outcome before executing this standalone script.

```python
a = (1, 2)
b = (3,)
print(a + b)
print(b * 3)
print(a * 0)
print(a)
```

Expected output:

```text
(1, 2, 3)
(3, 3, 3)
()
(1, 2)
```

The source tuple retains its original positions.

### Example 14 — Mixed sequence concatenation fails

Predict the outcome before executing this standalone script.

```python
print((1, 2) + [3])
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

Choose a common representation explicitly, e.g. `(1, 2) + tuple([3])`.

### Example 15 — Membership, order and duplicates

Predict the outcome before executing this standalone script.

```python
ids = (42, 7, 42)
print(42 in ids, 9 in ids)
print(ids == (42, 42, 7))
print(ids == [42, 7, 42])
print((2, 100) < (3, 0))
print((2,) < (2, 0))
```

Expected output:

```text
True False
False
False
True
True
```

Tuples are ordered and may repeat values. A list and tuple do not compare equal just because their items match. Ordering uses positions, not a sum or length alone.

### Example 16 — Incompatible ordering

Predict the outcome before executing this standalone script.

```python
print((1, 'a') < (1, 2))
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

The first elements match, so Python tries to order a string and integer at the next position. Do not sort mixed records without defining meaningful comparable keys.

## 6. Immutability, rebinding and references

Immutable does not mean a variable name cannot change. A name may be rebound to another object. It also does not imply that every reachable object is immutable. The direct tuple slots are fixed, but an object stored in a slot can be mutable.

### Example 17 — Direct slot replacement is forbidden

Predict the outcome before executing this standalone script.

```python
point = (2, 3)
point[0] = 9
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

This requests a change to tuple slot 0. Use a new tuple if the coordinate record changes.

### Example 18 — Rebinding preserves the previous tuple

Predict the outcome before executing this standalone script.

```python
point = (2, 3)
saved = point
point = (9, point[1])
print(point)
print(saved)
print(point is saved)
```

Expected output:

```text
(9, 3)
(2, 3)
False
```

The name point now refers to a different tuple. saved still refers to the old one.

### Example 19 — No append method on a tuple

Predict the outcome before executing this standalone script.

```python
record = (1, 2)
record.append(3)
```

Expected output:

No standard output.

Expected exception: `AttributeError`. Run separately; the interpreter stops at the failing statement.

The method belongs to lists. Construct a replacement record or use a list if growth is part of the contract.

### Example 20 — Contained list mutation is allowed

Predict the outcome before executing this standalone script.

```python
features = [10, 20]
record = ('run-42', features)
alias = record
record[1].append(30)
print(record)
print(features)
print(alias is record)
print(record[1] is features)
```

Expected output:

```text
('run-42', [10, 20, 30])
[10, 20, 30]
True
True
```

The outer tuple still contains the same string and list references. The list has changed, so the displayed tuple contents change as well.

### Reference trace for Example 20

```text
Before                          After record[1].append(30)
record ---+                     record ---+
          +--> T1               alias ----+--> T1
alias ----+    slot0 -> text                  slot0 -> text
               slot1 --+                      slot1 --+
features --------------+-> L1   features -------------+-> L1
                         [10,20]                         [10,20,30]
```

Both tuple names still refer to T1. The list name and tuple slot still refer to L1. No tuple reference was replaced. Draw objects once and draw an arrow for each reference rather than drawing a new object every time a name is assigned.

### Example 21 — Converting a list does not freeze nested lists

Predict the outcome before executing this standalone script.

```python
row = [1, 2]
batch = [row]
snapshot = tuple(batch)
batch.append([3, 4])
row[0] = 99
print(snapshot)
print(batch)
print(snapshot[0] is row)
```

Expected output:

```text
([99, 2],)
[[99, 2], [3, 4]]
True
```

The outer tuple is unaffected by the appended row, but it shares the first row. This is not a fully independent snapshot.

### Example 22 — Explicit immutable row snapshot for simple integers

Predict the outcome before executing this standalone script.

```python
row = [1, 2]
frozen_row = tuple(row)
record = ('run-42', frozen_row)
row[0] = 99
print(record)
print(row)
```

Expected output:

```text
('run-42', (1, 2))
[99, 2]
```

This works because the row contains only immutable integers. For arbitrary nested records, explicitly design the ownership and conversion policy; tuple conversion is shallow.

### Example 23 — Repetition shares nested references

Predict the outcome before executing this standalone script.

```python
row = [0]
t = (row,) * 3
t[0].append(7)
print(t)
print(t[0] is t[2])
```

Expected output:

```text
([0, 7], [0, 7], [0, 7])
True
```

Repetition creates repeated references, not independent lists. An immutable outer container does not fix internal aliasing.

### Example 24 — A mutation can precede a failed augmented assignment

Predict the outcome before executing this standalone script.

```python
t = ([1],)
print(t)
t[0] += [2]
```

Expected output before the exception:

```text
([1],)
```

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

The list in-place addition may already have extended the inner list before Python tries and fails to store the result back into the tuple slot. To inspect this safely, use the next example in a fresh script. Do not assume failures are transactional.

### Example 25 — Observe the partial effect safely

Predict the outcome before executing this standalone script.

```python
t = ([1],)
inner = t[0]
inner += [2]
print(t)
print(inner is t[0])
```

Expected output:

```text
([1, 2],)
True
```

Here the augmented assignment target is a name, so no tuple slot write is attempted. The resulting inner mutation is the same one that can happen before the failure in Example 24. The review uses an exception handler to inspect that failure directly; learning exception handlers is deferred.

## 7. Hashability is a separate property

A hashable object supports a hash value that remains stable for its lifetime and is compatible with equality. Hashing is used by dictionary keys and sets (covered later). A built-in tuple is hashable when every element is hashable, recursively for nested tuples. A contained list prevents hashing, even if you promise never to modify it. Immutability alone is not a guarantee of hashability for arbitrary Python objects. Hashability also does not prove that arbitrary custom objects are deeply immutable.

Do not rely on concrete hash numbers; some hashes vary with interpreter process or build. Use a type or a relationship check instead.

### Example 26 — Hashable fixed coordinate

Predict the outcome before executing this standalone script.

```python
point = (2, 3)
other = tuple([2, 3])
print(type(hash(point)).__name__)
print(point == other)
print(hash(point) == hash(other))
```

Expected output:

```text
int
True
True
```

Equal hashable objects must have equal hashes. Unequal objects can still have the same hash; hash equality does not prove value equality.

### Example 27 — Tuple containing a list is unhashable

Predict the outcome before executing this standalone script.

```python
record = ('run-42', [1, 2])
print(hash(record))
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

The list does not support hashing. Adding more tuple layers around it does not remove the problem.

### Example 28 — Nested immutable coordinate

Predict the outcome before executing this standalone script.

```python
region = ((0, 1), (2, 3))
print(type(hash(region)).__name__)
print(region[1][0])
```

Expected output:

```text
int
2
```

Both nested coordinates contain hashable integers. General hashing, equality, and lookup internals are owned by later lessons.

## 8. Fixed-arity packing and unpacking

Packing combines values into a positional container. Unpacking assigns elements of an iterable to a matching pattern of assignment targets. Arity is the number of positions required by the pattern. In this lesson, all patterns have a fixed arity: one item for each target at that level, neither more nor fewer. The source need not be a tuple. A string is iterable and supplies individual code points; a list supplies its element references. The interpreter evaluates the right-hand side before assigning to the left-hand targets. Assignment is recursive for nested patterns and targets are assigned left to right. Unpacking does not clone elements.

```text
record = ('run-42', 12.375, True)
             |        |      |
             v        v      v
run_id,   latency_ms,   succeeded = record
```

For ordinary two-target unpacking of a tuple, think of checking the available positions then binding the first and second objects to the corresponding names. For general iterables, the interpreter consumes elements and checks arity; it may consume an extra element to detect excess. Do not assume arbitrary iterable unpacking is side-effect-free. Avoid infinite or huge iterables in these labs.

### Example 29 — Mandatory two-position unpacking

Predict the outcome before executing this standalone script.

```python
x, y = (2, 3)
print(x)
print(y)
print(x + y)
```

Expected output:

```text
2
3
5
```

The first integer is bound to x and the second to y; the sum is 5.

### Example 30 — Unpacking other iterables

Predict the outcome before executing this standalone script.

```python
a, b = [10, 20]
left, right = 'ML'
only, = (42,)
print(a, b)
print(left, right)
print(only, type(only).__name__)
```

Expected output:

```text
10 20
M L
42 int
```

The comma in only, makes a one-target unpacking pattern. Without it, ordinary assignment binds the entire right-hand object.

### Example 31 — Nested fixed-shape unpacking

Predict the outcome before executing this standalone script.

```python
record = ('R7', (2, 3))
run_id, (width, height) = record
print(run_id, width, height)
print(width * height)
```

Expected output:

```text
R7 2 3
6
```

The outer pattern requires two positions. Its second position is itself unpacked into two targets.

### Example 32 — Too few items

Predict the outcome before executing this standalone script.

```python
x, y = (2,)
```

Expected output:

No standard output.

Expected exception: `ValueError`. Run separately; the interpreter stops at the failing statement.

The iterable supplies one item, but the pattern requires two.

### Example 33 — Too many items

Predict the outcome before executing this standalone script.

```python
x, y = (2, 3, 4)
```

Expected output:

No standard output.

Expected exception: `ValueError`. Run separately; the interpreter stops at the failing statement.

The iterable supplies three items, but the pattern requires exactly two. Do not discard fields silently to hide a contract mismatch.

### Example 34 — Non-iterable source

Predict the outcome before executing this standalone script.

```python
x, y = 42
```

Expected output:

No standard output.

Expected exception: `TypeError`. Run separately; the interpreter stops at the failing statement.

The integer cannot supply elements. Use a two-item iterable when two target positions are required.

### Example 35 — Nested shape mismatch can leave earlier targets bound

Predict the outcome before executing this standalone script.

```python
run_id = 'old'
width = 0
height = 0
run_id, (width, height) = ('R7', (2,))
```

Expected output:

No standard output.

Expected exception: `ValueError`. Run separately; the interpreter stops at the failing statement.

The outer shape is correct, but the inner shape is not. Earlier assignments can already have happened. Avoid treating unpacking as an atomic schema validation operation. The review inspects the intermediate state after this exception.

### Example 36 — Unpacking mutable references

Predict the outcome before executing this standalone script.

```python
record = ('R7', [1, 2])
run_id, features = record
features[0] = 99
print(record)
print(features is record[1])
```

Expected output:

```text
('R7', [99, 2])
True
```

Unpacking binds the existing list object, not a new list. Use an explicit copy or conversion if independent ownership is needed.

## 9. Choosing and designing positional data

A fixed positional contract should document the field name, expected type, unit, permitted values, order and ownership. The tuple type by itself enforces none of those domain constraints. A record with the same length but fields in the wrong order can unpack without any exception. This is a semantic error, not a syntax or arity error.

A future function could compute two results (for example, a processed count and a failed count) and return a tuple. The caller could unpack those results into two descriptive names. Conceptually the contract is `input batch -> (processed_count, failed_count) -> caller names`. Function definitions and return mechanics are taught later, so do not implement a function yet. If names are more important than positional compactness, a dictionary or named record may be clearer; those abstractions are future lessons.

| Requirement | Suitable initial representation | Reason |
|---|---|---|
| Two-dimensional coordinate | `(x, y)` | Stable order and arity |
| Immutable simple configuration values | Tuple of immutable values | Prevent accidental direct slot editing |
| Growing event batch | List | Append/remove operations are expected |
| Fixed image shape | `(height, width)` | Explicit dimension convention |
| Nested mutable observations | List with ownership policy, or explicit immutable conversion | Outer tuple alone is insufficient |
| Many fields with optional names | Named representation later | Avoid positional confusion |

### Complexity and resource trade-offs

For ordinary CPython tuples and constant-cost element operations, the following are useful estimates. They are not timing benchmarks or language-wide performance guarantees.

| Operation | Typical time | Additional storage |
|---|---|---|
| Length or valid integer indexing | O(1) | O(1) |
| Membership | O(n) worst case | O(1) |
| Equality or lexicographic comparison | O(n) worst case for equal-length inputs | O(1) excluding nested comparisons |
| Slice with k selected positions | O(k) for materialized result | O(k) reference slots |
| Concatenation of lengths n and m | O(n + m) | O(n + m) |
| Unpacking n flat positions | O(n) | n target bindings; temporary storage implementation-dependent |
| Converting an ordinary n-item list to tuple | O(n) | O(n) |
| Repetition with result length k | O(k) | O(k) reference slots |

Identity reuse for some immutable operations can change these costs in special cases. Arbitrary iterables and custom element comparison, hashing and indexing can have additional costs. Repeated concatenation of growing tuples can accumulate approximately 1 + 2 + ... + n reference operations = n(n+1)/2, or O(n²), when each step materializes a larger tuple. Prefer a growing list followed by a one-time tuple conversion if that fits the contract. Do not select tuples merely because they are assumed universally faster or smaller.

## 10. Guided implementation — Fixed-shape inference measurement report

### Problem and contract

A synthetic inference report receives a tuple of exactly three fields: run ID (nonnegative built-in int, not bool), latency in milliseconds (finite built-in float, at least zero), and success (exact bool). Display a readable one-line record with three digits for the ID at minimum and two decimal places for latency. No actual production records or identifiers are used. The teaching script assumes trusted field types before formatting. Its diagnostics do not enforce controlled rejection, and its arity failure is deliberately visible. A full guard-and-reject pipeline is part of later control-flow and exception lessons.

Input: `(42, 12.375, True)`. Process: unpack the fields, compute type and value diagnostics, format the fields. Output: diagnostic booleans and formatted line. No mutation is needed. An independent contract check should validate shape and types before doing arithmetic or formatting on untrusted input.

| Position | Name | Expected type | Rule |
|---|---|---|---|
| 0 | run_id | int (exact) | 0 to 999 inclusive |
| 1 | latency_ms | float (exact) | Finite, nonnegative, at most 1000 |
| 2 | succeeded | bool (exact) | True or False |

The lab adds upper bounds to keep cases small. Display formatting does not modify the stored float. The report must retain the source tuple and its field positions. A success flag of False is valid data, not an invalid record.

### Pseudocode

```text
INPUT trusted synthetic tuple
UNPACK exactly three positions into named fields
CHECK exact types and bounded finite values
REPORT diagnostic booleans
FORMAT run id and latency and display success
CHECK original tuple still has its original values
```

In a production design the validation would precede unpacking/formatting when appropriate, and invalid records would not be emitted as valid. In this exercise we intentionally observe why diagnostics alone do not enforce a policy.

### Example 37 — Guided baseline report

Predict the outcome before executing this standalone script.

```python
import math
record = (42, 12.375, True)
run_id, latency_ms, succeeded = record
id_ok = type(run_id) is int and 0 <= run_id <= 999
latency_ok = type(latency_ms) is float and math.isfinite(latency_ms) and 0 <= latency_ms <= 1000
flag_ok = type(succeeded) is bool
print(id_ok, latency_ok, flag_ok)
print(f'run={run_id:03d} latency={latency_ms:.2f} ms success={succeeded}')
print(record)
```

Expected output:

```text
True True True
run=042 latency=12.38 ms success=True
(42, 12.375, True)
```

The positional names describe meaning. Exact int prevents accepting bool as an ID; finite checking rejects NaN and infinity. The report remains a candidate even if a diagnostic is False.

### Guided state trace

| Step | State or output |
|---|---|
| Construct | record refers to tuple `(42, 12.375, True)` |
| Unpack | run_id = 42, latency_ms = 12.375, succeeded = True |
| Diagnose | True, True, True |
| Format | `run=042 latency=12.38 ms success=True` |
| Preserve | record is still `(42, 12.375, True)` |

### Guided variations — predict, edit only the input, run, explain

| Input tuple | Expected diagnostics (ID, latency, flag) | Expected observation |
|---|---|---|
| `(0, 0.0, False)` | True, True, True | `run=000 latency=0.00 ms success=False` |
| `(999, 1000.0, True)` | True, True, True | `run=999 latency=1000.00 ms success=True` |
| `(1000, 2.0, True)` | False, True, True | Candidate line still emitted |
| `(True, 2.0, False)` | False, True, True | Candidate ID formatted as `001` |
| `(7, -1.0, True)` | True, False, True | Negative candidate still emitted |
| `(7, float('nan'), True)` | True, False, True | Candidate contains `nan` |
| `(7, float('inf'), True)` | True, False, True | Candidate contains `inf` |
| `(7, 3.0, 1)` | True, True, False | Candidate flag is `1` |
| `(7, '3.0', True)` | True, False, True | `ValueError` at numeric formatting |
| `(7, 3.0)` | No diagnostics | `ValueError` at unpacking |

No negative result is accepted as a valid measurement. A failed diagnostic should trigger rejection in the target system. In the text-valued latency case, the short-circuit type check prevents a comparison error, but the unconditional formatting still fails. This demonstrates why validation and control flow must cooperate. Do not use this script on untrusted input.

Independent guided variation: create your own valid record with ID 8, latency 9.125 and success False. Predict the complete output, then change only the field order and explain the failure or diagnostic difference. Preserve the original tuple. Document which errors are arity errors, type errors, and domain errors.

## 11. Independent practice — no generated solution

Complete each task in a fresh script. Use only tools learned so far; do not use AI to generate the first implementation. The test expectations are acceptance oracles, not starter solutions. Test each case independently, including deliberate failures; do not combine all failing cases in one script. Record actual results and explain mismatches. If you use AI afterward, inspect every suggested change, retain your independent version, and rerun all cases plus one holdout test of your own.

### Exercise A — Coordinate record inspector

A pair `(x, y)` represents a synthetic coordinate on an integer grid. Pack it, unpack it, display the two named coordinates and their sum, and verify the source tuple still has the same values. Use the exact format `x=<x> y=<y> sum=<sum>`; no validation beyond fixed-arity unpacking is required. The exercise assumes integer coordinates for valid inputs.

| Input | Expected first line or failure |
|---|---|
| `(2, 3)` | `x=2 y=3 sum=5` |
| `(0, 0)` | `x=0 y=0 sum=0` |
| `(-4, 7)` | `x=-4 y=7 sum=3` |
| `(5,)` | ValueError |
| `(1, 2, 3)` | ValueError |
| `42` | TypeError |

For successful cases print the unchanged tuple on a second line. Explain why negative coordinates are valid under this synthetic contract. Demonstrate `(5)` versus `(5,)` and explain the difference without relying on output alone.

### Exercise B — Ownership-preserving nested record

Input: a run label and a list of at most four integers. Construct two tuple records: one that intentionally shares the feature list and one that captures an independent tuple of integer features. Then replace the first value in the source list with a supplied integer. Print the shared record, protected record and source list on separate lines. For an empty source, do not attempt a normal replacement; run the specified deliberate failure separately. Do not use deepcopy: the objective is to choose the representation appropriate for simple integers.

| Label, source, replacement | Shared features | Protected features | Source after replacement |
|---|---|---|---|
| `R1`, `[1, 2]`, `9` | `[9, 2]` | `(1, 2)` | `[9, 2]` |
| `R2`, `[0]`, `-1` | `[-1]` | `(0,)` | `[-1]` |
| `R3`, `[2, 2]`, `2` | `[2, 2]` | `(2, 2)` | `[2, 2]` |
| `R4`, `[]`, `7` | Deliberate IndexError | No post-mutation output | No position to edit |

Record the `is` relationship between the shared feature list and the source. For the equal-value case, do not conclude that no sharing exists just because the printed values remain unchanged. Draw the before/after references. Extension: explain why a list of lists would invalidate this simple snapshot strategy.

### Exercise C — Nested shape and measurement contract

A record has the shape `(label, (height, width))`. For valid cases, label is nonempty text; height and width are exact positive integers. Unpack the nested record, report a Boolean for the contract, and display `label=<label> area=<area>` for valid inputs. At this stage, execute the arithmetic only for your separate valid-input scripts. For invalid cases with a correct shape, report False and stop your manual experiment before arithmetic. For wrong arity, demonstrate the exception separately. Do not claim the diagnostic script is a fully rejecting production parser.

| Input | Expected outcome |
|---|---|
| `('img', (2, 3))` | True; `label=img area=6` |
| `('tile', (1, 1))` | True; `label=tile area=1` |
| `('img', (0, 3))` | False |
| `('img', (True, 3))` | False |
| `('', (2, 3))` | False |
| `('img', (2,))` | ValueError |
| `('img', (2, 3, 4))` | ValueError |

Explain why a valid tuple shape does not imply a valid image shape. The synthetic area is just multiplication, not actual image processing. Extend the contract with your own valid upper bound, then test immediately below, at and above it. Explain the unit (pixels in each dimension; area in square pixels).

## 12. Mini-project — Audit-safe experiment summary

Build a tiny local script with two inputs: a trusted experiment identifier and a short integer feature list. Define a positional immutable record `(experiment_id, feature_snapshot)` where the snapshot contains only immutable integers. Unpack it into descriptive names, create a separate working list, change one working value, and print a report that proves the original source and snapshot remain unchanged. Use no external packages or files beyond your own script. The working list must not share its outer structure with the input list; you may reuse immutable elements. Do not write a function yet.

Acceptance cases:

| Scenario | Initial data | Operation | Expected invariant |
|---|---|---|---|
| Normal | `E1`, `[4, 8]` | Change working index 1 to 9 | Snapshot `(4, 8)`; source `[4, 8]`; work `[4, 9]` |
| Singleton | `E2`, `[5]` | Change working index 0 to 0 | Snapshot `(5,)`; source `[5]`; work `[0]` |
| Empty | `E3`, `[]` | No edit | Snapshot `()`; source and work both empty, distinct lists |
| Bad operation | `E4`, `[1]` | Edit index 1 | IndexError in separate script; source and snapshot preserved |

Test the following invariants explicitly: exact record length, correct name bindings, snapshot values and type, working-list identity distinct from source, and source values after the operation. For the failing case, use a separate run; do not claim you observed state after an uncaught exception. Your own diagnostic version may print state before the failure. Add one case with a repeated integer and one with negative values. In your evidence, separate verified behaviors from unimplemented validation. No complete solution is supplied.

## 13. Systematic debugging and engineering reasoning

| Symptom | Likely cause | Diagnostic and repair |
|---|---|---|
| `TypeError` at `tuple(5)` | Non-iterable argument | Use singleton comma syntax if one position is intended |
| `TypeError` at slot assignment | Immutable container | Construct a new tuple; preserve old aliases as needed |
| `IndexError` | Index outside length | Inspect len and intended index; do not replace with arbitrary slice |
| `ValueError` at unpacking | Wrong number of items | Inspect required arity at each nested level; reject malformed record |
| `TypeError` at unpacking | Non-iterable source | Inspect source type; fix the data contract |
| Incorrect values with no exception | Position order wrong | Name fields and compare source schema |
| Audit values changed | Mutable descendant shared | Draw reference graph; isolate the relevant descendants |
| `TypeError` at hash | Unhashable descendant | Inspect contents; select a suitable stable key later |
| Report prints an invalid record | Diagnostics do not control output | Design rejection branch in later control-flow lesson |

Debugging procedure: reproduce using the smallest synthetic case; write expected result and source invariant; classify shape, type, value or ownership failure; inspect `type`, `len`, `repr` and `is` as appropriate; fix the cause, not the symptom; rerun the original case and one new boundary case. Do not conceal wrong-arity errors by adding arbitrary placeholder fields. Do not assume all exceptions roll back earlier side effects. A tuple cannot substitute for authorization, schema validation or thread safety.

## 14. Knowledge assessment and mastery gate

Answer in your own words, without the interpreter first:

1. What is the difference between `(5)` and `(5,)`, and how is an empty tuple written?
2. Why is tuple indexing not copying? Draw a three-position tuple with a list in one slot.
3. Can a tuple contain duplicate values and heterogeneous objects? What does ordered mean?
4. Predict `('A', 'B', 'C')[1:]`, `[-1]` applied to that tuple, and an index of 3.
5. What is the difference between mutating a tuple slot and rebinding a name?
6. Why can `record[1].append(3)` succeed while `record[1] = [3]` fails?
7. Does `tuple(existing_list)` recursively freeze its nested elements? Give a counterexample.
8. Why is `(1, [2])` unhashable? Does immutability always imply hashability?
9. Explain packing versus fixed-arity unpacking. Why does `x, y = 'ML'` work?
10. Predict the error class for `x, y = (1,)`, `(1, 2, 3)` and `42` separately.
11. Can unpacking succeed when fields have the wrong semantic meaning? Demonstrate with a synthetic record.
12. Explain why repeated concatenation may be quadratic and when a list is the better builder.

### Evidence template

```text
Interpreter / platform:
Example or exercise ID:
Input:
Predicted stdout or exception class:
Predicted reference graph and invariants:
Actual observation:
Pass / fail / not executed:
Cause of any mismatch:
Correction and retest:
New independent test:
What I can explain without AI:
```

Proposed lesson-level gate (not the module completion gate): answer at least 10 of 12 knowledge questions correctly, and independently pass all stated normal and deliberate failure cases for Exercises A–C and the mini-project. The ownership, singleton, wrong-arity and hashability questions are mandatory even if the numerical threshold is met. Explain one previously unseen positional-contract error without assistance and draw a correct reference graph. If a required practical case fails, revisit its section and retest rather than advancing. This measures learner mastery separately from the reference lesson's technical quality.

## 15. Summary and next lesson

A tuple is an ordered, immutable outer sequence; its elements are references, not necessarily immutable values. Commas define packing in tuple contexts, and fixed-arity unpacking binds corresponding positions of an iterable without copying. Length, type, domain meaning and ownership are independent constraints. Use tuples for stable positional contracts when those contracts are explicit, and use lists when collection structure must evolve. Hashability depends on contents. Treat exceptions as evidence to investigate, not as transactional rollback guarantees.

Next in the original study sequence: `14-tuple-methods-starred-unpacking-and-swap.md` (tuple methods, starred targets, multiple assignment and swapping). Do not move to that lesson until you can explain and demonstrate the current concepts independently.

