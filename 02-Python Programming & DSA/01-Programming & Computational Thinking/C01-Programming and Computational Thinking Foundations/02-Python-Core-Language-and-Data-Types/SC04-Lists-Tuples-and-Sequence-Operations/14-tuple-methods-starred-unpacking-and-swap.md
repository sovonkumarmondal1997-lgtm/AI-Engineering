# 14 — Tuple Methods, Starred Unpacking and Swap

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC04-Lists-Tuples-and-Sequence-Operations  
**Position:** 237/309 · Module 14/29  
**Baseline:** Python 3.12; standard library only.

## 1. Purpose and learning outcomes

An AI inference service might return a record such as `('run-42', 12, 15, 18, 'ms')`: the first position identifies the run, the last specifies its units, and the middle positions contain a variable number of samples. You need to read the record without losing the unit or confusing an empty sample list with a missing field. Tuple queries and extended unpacking let you express that shape directly. Multiple assignment lets you update local state from its previous values without inadvertently using an already updated variable.

Prerequisites: Module 01 input–process–output (IPO), state modelling and expressions; lessons 03 (binding), 06 (operators), 09 (slices), 11–12 (list references and copying), 13 (tuples and fixed-arity unpacking). Review those before attempting this lesson. Functions, loops, comprehensions, custom classes, exception handling and dictionary iteration are not required; they will be taught later.

After this lesson you should be able to:

- Query tuple contents with `count()` and `index()` and explain their different contracts.
- Select a bounded search region and interpret returned indexes and missing-match failures.
- Distinguish occurrence count from position, membership, identity and numeric type.
- Predict fixed-arity and starred unpacking of finite iterables, including empty surplus lists and insufficient items.
- Explain which objects are shared after unpacking and which container is new.
- Trace simultaneous-looking assignment and swaps using original right-hand values and left-to-right target binding.
- Recognize syntax, arity, type and partial-mutation errors and design safer record contracts.
- Independently build, test and defend a variable-length telemetry record inspector.

### Study and safety protocol

Use UTF-8 files in a practice directory. Check `python --version` (or `python3 --version`, or `py -3.12 --version` on Windows). Put each numbered Python example in its own file and execute it with the selected interpreter, for example `python tuple_methods_01.py`. Do not copy the Markdown fences. The displayed outputs are expected results, not claims about your execution. For intentionally invalid examples, compare exception class, not exact traceback text. Restart with the initial data before each variation.

Before running each example, record the input shape, expected output or exception, and whether names or containers change. Use synthetic values only, at most 32 items per sequence and nesting depth at most four. Do not unpack infinite or unbounded iterables, inspect real secrets, or process live service data. No network or external packages are needed. Delete only your own temporary lab files if desired.

## 2. Tuple methods: asking questions without editing slots

A method is an operation available through an object, called with dot notation such as `samples.count(12)`. A tuple supports two public sequence-specific query methods: `count(value)` and `index(value[, start[, stop]])`. Both inspect elements rather than change the tuple's direct slots. Built-in functions such as `len()` are separate operations. A tuple has no `append`, `remove`, `sort` or `reverse` method.

| Query | Result | Missing value | Typical cost |
|---|---|---|---|
| `value in t` | Boolean membership | `False` | O(n) worst case |
| `t.count(value)` | Number of matching positions | `0` | O(n) |
| `t.index(value)` | First matching position | `ValueError` | O(n) worst case |
| `t[i]` | Object at position i | `IndexError` for invalid integer position | O(1) |

Costs describe ordinary CPython tuples with constant-cost element comparisons. Equality of complex objects may be more expensive or even raise exceptions. The methods are not recursive searches through nested records.

### 2.1 Count occurrences

Imagine a set of measured statuses stored in order. Counting the number of `OK` positions is different from finding where the first `OK` appears. Repeated values count separately, and zero is a valid result. The method does not require a hashable search value; equality matching is sufficient for ordinary built-in data. For built-in sequences matching may use identity as well as equality; custom equality behavior and non-reflexive values need care. Do not interpret the result as an exact type count.

### Example 01 — Counting status occurrences

Predict the outcome before execution.

```python
statuses = ('OK', 'RETRY', 'OK', 'FAIL', 'OK')
print(statuses.count('OK'))
print(statuses.count('UNKNOWN'))
print(statuses)
```

Expected standard output:

```text
3
0
('OK', 'RETRY', 'OK', 'FAIL', 'OK')
```

Three positions match; the original tuple is unchanged.

### Example 02 — Equality is not exact type matching

Predict the outcome before execution.

```python
values = (1, True, 1.0, '1', 2)
print(values.count(1))
print(values.count('1'))
```

Expected standard output:

```text
3
1
```

The first three numeric values compare equal. If a count must distinguish Boolean flags from integer measurements, enforce a type contract first.

### Example 03 — Empty tuple and nested values

Predict the outcome before execution.

```python
records = ([1, 2], [3], [1, 2])
print(().count(0))
print(records.count([1, 2]))
print(records.count(1))
```

Expected standard output:

```text
0
2
0
```

The search examines top-level slots, not each item inside a nested list. Equal lists can match even though lists are unhashable.

### Example 04 — Mutable descendants affect later queries

Predict the outcome before execution.

```python
row = [1]
record = (row, [1])
print(record.count([1]))
row.append(2)
print(record.count([1]))
print(record)
```

Expected standard output:

```text
2
1
([1, 2], [1])
```

The tuple slots did not change; the value of a shared descendant did. Query results are not necessarily permanent.

### 2.2 Find the first matching position

`index` searches in increasing index order. Its optional start and stop delimit the search region using slice-style boundary interpretation: negative positions are relative to length, outlying limits clip to the available region, and stop is excluded. The returned index is relative to the original tuple, not the selected region. Start and stop do not mutate the tuple and a slice need not be materialized for the search.

For `('A', 'B', 'A', 'C', 'A')`, the trace for `index('A', 1, 4)` is:

| Original index | Value | In search region? | Action |
|---|---|---|---|
| 0 | A | No | Skip |
| 1 | B | Yes | Compare; continue |
| 2 | A | Yes | Return 2 |
| 3 | C | Yes | Not reached |
| 4 | A | No | Outside stop |

If no value matches, `index` does not return `-1` (unlike string `find`). It raises `ValueError`. Treat index zero as a valid match, not as false evidence of absence.

### Example 05 — First and subsequent match

Predict the outcome before execution.

```python
labels = ('A', 'B', 'A', 'C', 'A')
print(labels.index('A'))
print(labels.index('A', 1, 4))
print(labels.index('A', 3))
```

Expected standard output:

```text
0
2
4
```

### Example 06 — Negative and clipped search boundaries

Predict the outcome before execution.

```python
labels = ('A', 'B', 'A', 'C', 'A')
print(labels.index('A', -2, 99))
print(labels.index('B', -99, 2))
```

Expected standard output:

```text
4
1
```

### Example 07 — Excluded stop boundary

Predict the outcome before execution.

```python
labels = ('A', 'B', 'A', 'C', 'A')
print(labels.index('C', 0, 3))
```

Expected standard output: none.

Expected failure: `ValueError`.

C is at position 3, outside the half-open interval [0, 3).

### Example 08 — Missing value versus missing position

Predict the outcome before execution.

```python
labels = ('A', 'B')
print('Z' in labels)
print(labels.count('Z'))
print(labels.index('Z'))
```

Expected standard output:

```text
False
0
```

Expected failure: `ValueError`.

### Example 09 — Invalid search argument

Predict the outcome before execution.

```python
labels = ('A', 'B')
print(labels.index('A', 0.5))
```

Expected standard output: none.

Expected failure: `TypeError`.

A floating-point number is not a valid integer index boundary.

### Example 10 — Tuple has no list mutation method

Predict the outcome before execution.

```python
labels = ('A', 'B')
labels.append('C')
```

Expected standard output: none.

Expected failure: `AttributeError`.

If the domain requires a growing collection, a list may be the more natural representation.

### 2.3 Choosing between membership, count and index

Use membership when you need only a yes/no answer; avoid scanning for all matches unnecessarily. Use count when multiplicity matters, such as number of retry statuses. Use index when a position is actually part of the result. If the presence of a value is not guaranteed, later control-flow and exception-handling lessons will teach guarded lookup and controlled failure. A membership check followed by index can require two scans; correctness and simplicity usually matter more than avoiding a second scan in a tiny record. Do not use `index` to look up a field by its meaning when the contract already specifies its exact position.

## 3. Fixed-arity unpacking recap

Packing places objects into a tuple in a tuple-forming context. Unpacking takes an iterable and assigns items to a target pattern. A target pattern is not an existing tuple being mutated: it describes where the objects should be assigned. For plain targets, names are bound to the supplied references rather than copied objects. Ordinary fixed-arity unpacking without a star requires an exact match between items and target positions.

### Example 11 — Fixed record with named positions

Predict the outcome before execution.

```python
record = ('run-42', 12.5, 'ms')
run_id, latency, unit = record
print(run_id, latency, unit)
print(record)
```

Expected standard output:

```text
run-42 12.5 ms
('run-42', 12.5, 'ms')
```

### Example 12 — Wrong fixed arity

Predict the outcome before execution.

```python
run_id, latency = ('run-42', 12.5, 'ms')
```

Expected standard output: none.

Expected failure: `ValueError`.

### Example 13 — List target syntax and iterable input

Predict the outcome before execution.

```python
[left, right] = 'AI'
print(left, right)
```

Expected standard output:

```text
A I
```

Square brackets here describe two assignment targets, not a list to mutate.

## 4. Extended iterable unpacking with starred targets

A starred target (`*middle`) absorbs items that are not needed by the other positions in the same target list. It always receives a list, including when there are zero remaining items. It is not a tuple slice, pointer to a source interval, numeric multiplication or a request to deep-copy objects.

For a finite input of length n, with p mandatory targets before the star and q after it:

- The first p items bind to prefix targets in order.
- The last q items bind to suffix targets in order.
- The intervening n − p − q items are collected into a new list when unpacking succeeds.
- At least p + q items are required. Fewer produces `ValueError`. With no star, the length must match exactly.

### 4.1 Required trace: first, middle and last

```text
Input tuple:   ( 1,    2, 3,    4 )
                 |      |       |
               first  *middle  last
                 |      |       |
                 1    [2, 3]    4
```

Here n=4, p=1 and q=1, so there are 2 surplus items. The middle list is freshly created, with references to the original objects. The original tuple remains intact.

### Example 14 — Starred middle

Predict the outcome before execution.

```python
source = (1, 2, 3, 4)
first, *middle, last = source
print(first, middle, last)
print(type(middle).__name__)
print(source)
```

Expected standard output:

```text
1 [2, 3] 4
list
(1, 2, 3, 4)
```

### Example 15 — Starred suffix and prefix

Predict the outcome before execution.

```python
head, *tail = (10, 20, 30)
*prefix, end = (10, 20, 30)
print(head, tail)
print(prefix, end)
```

Expected standard output:

```text
10 [20, 30]
[10, 20] 30
```

### Example 16 — Zero surplus is a valid list

Predict the outcome before execution.

```python
first, *middle, last = (1, 4)
print(first, middle, last)
print(type(middle).__name__)
```

Expected standard output:

```text
1 [] 4
list
```

An empty surplus list is a successful assignment, not a missing mandatory field.

### Example 17 — All items captured by one starred target

Predict the outcome before execution.

```python
*items, = (1, 2, 3)
*empty, = ()
print(items)
print(empty)
```

Expected standard output:

```text
[1, 2, 3]
[]
```

The comma in the target list is required here. The star alone is not a complete assignment target.

### Example 18 — Too few items

Predict the outcome before execution.

```python
first, *middle, last = (1,)
```

Expected standard output: none.

Expected failure: `ValueError`.

### Example 19 — Non-iterable right-hand value

Predict the outcome before execution.

```python
first, *middle = 42
```

Expected standard output: none.

Expected failure: `TypeError`.

### Example 20 — Two stars at the same target level

Predict the outcome before execution.

```python
*left, *right = (1, 2, 3)
```

Expected standard output: none.

Expected failure: `SyntaxError`.

This is rejected when the script is compiled. One star per target list is allowed.

### Example 21 — Lone starred target without comma

Predict the outcome before execution.

```python
*items = (1, 2, 3)
```

Expected standard output: none.

Expected failure: `SyntaxError`.

### Example 22 — Nested targets may have separate stars

Predict the outcome before execution.

```python
(first, *rest), (*prefix, last) = ((1, 2, 3), (4, 5, 6))
print(first, rest, prefix, last)
```

Expected standard output:

```text
1 [2, 3] [4, 5] 6
```

Each nested target list has its own arity and one-star restriction.

### 4.2 Iterable versus sequence

An iterable supplies items one after another. A tuple, list, string and `range` are familiar finite iterables. Some iterables are one-shot iterators rather than reusable indexed sequences. `iter()` requests an iterator and `next()` obtains its next item. These two built-ins are introduced just enough to observe consumption; iteration design is taught in Module 03. A starred target requires collecting the remaining items before the suffix can be determined. Never use extended unpacking on an infinite input or a stream of unknown size without an appropriate bound.

Strings unpack into individual Unicode code points, not words. Unpacking a tuple of measurement values does not convert the values to a common type or enforce their units. An input can have the correct shape but the wrong semantic meaning.

### Example 23 — Unpacking text and a bounded range

Predict the outcome before execution.

```python
first, *letters = 'AI'
*values, last = range(4)
print(first, letters)
print(values, last)
```

Expected standard output:

```text
A ['I']
[0, 1, 2] 3
```

### Example 24 — A finite iterator is consumed

Predict the outcome before execution.

```python
source = iter((10, 20, 30))
first, *remaining = source
print(first, remaining)
print(list(source))
```

Expected standard output:

```text
10 [20, 30]
[]
```

The same iterator is exhausted. A tuple itself would still be reusable.

### Example 25 — New list, shared descendant

Predict the outcome before execution.

```python
row = [10]
record = ('run', row, 'ms')
name, *samples, unit = record
samples[0].append(20)
samples.append([99])
print(record)
print(samples)
print(samples[0] is row)
```

Expected standard output:

```text
('run', [10, 20], 'ms')
[[10, 20], [99]]
True
```

Appending to the surplus list changes its own slots. Mutating its nested row changes the shared object.

### 4.3 Conceptual execution model and complexity

For an ordinary finite iterable, think of extended unpacking as taking the mandatory prefix, collecting the remaining items, separating the mandatory suffix, and assigning the resulting references to targets. CPython implements unpacking with interpreter operations, but the language does not require any particular opcode or allocation strategy. The surplus list can consume memory proportional to its length. With p and q fixed, time is generally O(n) and surplus storage O(n − p − q) for simple built-in input, excluding source iteration and target side effects. If all items are not actually needed, use a bounded slice on a known sequence or a later streaming technique. Slicing returns the sequence's natural slice type; starred unpacking always assigns a list. A star on the expression side can expand items, whereas a star on the target side collects them; do not confuse these directions. Function-call argument expansion is taught later.

### Example 26 — Expansion versus collection

Predict the outcome before execution.

```python
source = (2, 3)
expanded = (1, *source, 4)
first, *middle, last = expanded
print(expanded)
print(middle)
```

Expected standard output:

```text
(1, 2, 3, 4)
[2, 3]
```

### Example 27 — Slicing versus unpacking result type

Predict the outcome before execution.

```python
source = (1, 2, 3, 4)
first, *middle, last = source
print(source[1:-1])
print(middle)
print(type(source[1:-1]).__name__, type(middle).__name__)
```

Expected standard output:

```text
(2, 3)
[2, 3]
tuple list
```

## 5. Multiple assignment and swapping

The right-hand expression is evaluated before the assignment targets are updated. For simple names, `a, b = b, a` reads both original values, then binds `a` to the old `b`, and `b` to the old `a`. It exchanges references without copying the referenced objects. This semantic guarantee does not imply that an actual temporary tuple must be allocated by every implementation, nor that the entire statement is atomic or thread-safe.

### 5.1 Required swap trace

| Step | a | b | Saved right-hand references |
|---|---|---|---|
| Initial | 2 | 3 | — |
| Evaluate right side | 2 | 3 | 3, 2 |
| Bind first target | 3 | 3 | 3, 2 |
| Bind second target | 3 | 2 | 3, 2 |

For plain variable targets, the intermediate state is a conceptual trace. Avoid writing two sequential assignments that overwrite a value needed later.

### Example 28 — Swap using an explicit temporary

Predict the outcome before execution.

```python
a = 2
b = 3
temporary = a
a = b
b = temporary
print(a, b)
```

Expected standard output:

```text
3 2
```

### Example 29 — Swap using multiple assignment

Predict the outcome before execution.

```python
a, b = 2, 3
a, b = b, a
print(a, b)
```

Expected standard output:

```text
3 2
```

### Example 30 — Incorrect sequential swap

Predict the outcome before execution.

```python
a, b = 2, 3
a = b
b = a
print(a, b)
```

Expected standard output:

```text
3 3
```

The original a reference was lost when a was rebound.

### Example 31 — Rotate three positions

Predict the outcome before execution.

```python
a, b, c = 'A', 'B', 'C'
a, b, c = b, c, a
print(a, b, c)
```

Expected standard output:

```text
B C A
```

### Example 32 — Simultaneous-looking numerical state update

Predict the outcome before execution.

```python
previous, current = 2, 3
previous, current = current, previous + current
print(previous, current)
```

Expected standard output:

```text
3 5
```

Both right-hand expressions use original bindings. The result is not 3, 6.

### Example 33 — Swap references, not object contents

Predict the outcome before execution.

```python
left = [1]
right = [2]
observer = left
left, right = right, left
print(left, right, observer)
print(observer is right)
```

Expected standard output:

```text
[2] [1] [1]
True
```

### Example 34 — Swap distinct list positions

Predict the outcome before execution.

```python
values = [10, 20, 30]
values[0], values[2] = values[2], values[0]
print(values)
```

Expected standard output:

```text
[30, 20, 10]
```

The list is mutated, so any alias to it observes the change.

### 5.2 Overlapping targets and partial changes

Assignment targets are processed left to right. A later subscription can depend on a name already changed by an earlier target. Avoid patterns that are difficult to audit. When an assignment raises an exception at a later target, earlier changes can survive. Unpacking is not a database transaction and does not promise rollback. If you need all-or-nothing behavior, later lessons cover explicit validation and state-management strategies.

### Example 35 — Duplicate target name

Predict the outcome before execution.

```python
a = 0
a, a = 1, 2
print(a)
```

Expected standard output:

```text
2
```

The second binding overwrites the first. Use distinct target names for clarity.

### Example 36 — Overlapping name and list index

Predict the outcome before execution.

```python
values = [10, 20]
i = 0
i, values[i] = 1, 99
print(i, values)
```

Expected standard output:

```text
1 [10, 99]
```

When the list target is evaluated, i already equals 1. The original index was not saved as a target location.

### Example 37 — Failure after an earlier mutable target

Predict the outcome before execution.

```python
values = [0]
fixed = (0,)
values[0], fixed[0] = 7, 8
```

Expected standard output: none.

Expected failure: `TypeError`.

The first target has already updated values to [7]. The tuple item write fails. In this script the exception terminates execution; use a REPL and inspect values after the failure to observe the surviving mutation.

### Example 38 — Nested unpacking can fail after a prior binding

Predict the outcome before execution.

```python
first = 'old'
first, (x, y) = ('new', (1,))
```

Expected standard output: none.

Expected failure: `ValueError`.

The outer pattern succeeds, first is rebound to new, and the inner pattern fails. Inspect first in a REPL after the error. Do not rely on rollback.

### Example 39 — Chained assignment is a different operation

Predict the outcome before execution.

```python
a = b = []
a.append(7)
print(a, b, a is b)
x, y = [], []
x.append(7)
print(x, y, x is y)
```

Expected standard output:

```text
[7] [7] True
[7] [] False
```

Chaining binds the same resulting object to both names; separate list literals construct two different lists.

## 6. Design decisions and trade-offs

| Requirement | Suitable starting pattern | Caution |
|---|---|---|
| Exact positional shape | `run_id, latency, unit = record` | Rejects extra fields; shape is not type validation |
| Mandatory prefix/suffix with variable middle | `run_id, *samples, unit = record` | Empty samples are allowed structurally |
| Find status occurrence count | `statuses.count('OK')` | Equality is not exact type matching |
| Find first matching position | `statuses.index('FAIL')` | Missing value raises ValueError |
| Exchange local references | `a, b = b, a` | Does not clone objects or guarantee atomicity |
| Preserve all fields but edit container | Create independent list or explicit copy | Nested references may remain shared |

A fixed tuple record is convenient when small and stable. A tuple with many positional fields becomes hard to read and maintain. Named records, dictionaries and structured schemas are introduced later. Never rely on an unpacking pattern alone to authenticate a message or validate untrusted service input. Bound sizes before collecting surplus values. Keep measurement units explicit. `_` is an ordinary variable name often used by convention for ignored data; using a starred `_` still creates a list and binds the name. Do not use `_` if the ignored field is important for audit or validation.

## 7. Guided practical — bounded inference telemetry record

### Problem and input contract

A synthetic record carries a run identifier, zero or more integer latency samples, and a unit marker. The intended domain requires a nonempty identifier, one to six samples, all exact nonnegative integers, and units `ms`. For now, the runnable program assumes the middle items are already exact integers in 0–1000, with at most six samples; it reports only shape, unit and nonempty status diagnostics. Full per-item type and range validation, controlled rejection and repeated record processing belong to Module 03. Deliberately invalid samples must be recognized as a gap, not accepted as production behavior.

Input: `('run-42', 12, 15, 12, 'ms')`. Output: named fields, sample count, count of a target sample, position of a known target within the samples (not the original tuple), and basic contract diagnostics. To avoid forcing a failed index query in the baseline report, membership and count are the only mandatory search diagnostics. A separate positive index example locates the target.

IPO design: unpack → inspect shape and units → query sample positions → format output. Do not mutate the record or silently change the unit. Predict the baseline by hand: n=5, p=q=1, surplus=3; value 12 occurs twice. Position within samples is zero. Units are ms. The outer record should be unchanged.

### Example 40 — Guided telemetry report

Predict the outcome before execution.

```python
record = ('run-42', 12, 15, 12, 'ms')
run_id, *samples, unit = record
needle = 12
shape_ok = 1 <= len(samples) <= 6
unit_ok = unit == 'ms'
identifier_ok = type(run_id) is str and len(run_id) > 0
print(f'{run_id}: {len(samples)} samples [{unit}]')
print(f'count={samples.count(needle)} present={needle in samples}')
print(f'shape={shape_ok} unit={unit_ok} identifier={identifier_ok}')
print(record)
```

Expected standard output:

```text
run-42: 3 samples [ms]
count=2 present=True
shape=True unit=True identifier=True
('run-42', 12, 15, 12, 'ms')
```

The middle list is new. The baseline uses immutable integer elements. The diagnostics do not enforce the entire domain contract.

### Example 41 — Query original tuple with bounded search

Predict the outcome before execution.

```python
record = ('run-42', 12, 15, 12, 'ms')
run_id, *samples, unit = record
print(record.index(12, 1, -1))
print(samples.index(12))
```

Expected standard output:

```text
1
0
```

The tuple index is relative to the whole record; the list index is relative to samples.

### Guided test plan

Before running, replace only the record assignment in the guided script with each row. For the last row, use the separate index example and change the query to 99. Record exact output, exception class and source preservation. All test data is synthetic.

| Input record | Expected observation |
|---|---|
| `('run-1', 12, 'ms')` | One sample; count=1; present=True; all three diagnostics True |
| `('run-2', 'ms')` | Empty list; count=0; present=False; shape=False |
| `('run-3',)` | ValueError before output |
| `('run-4', 9, 's')` | Count=0; unit=False |
| `('', 12, 'ms')` | identifier=False |
| `('run-5', True, -1, 'ms')` | Shape/unit/identifier True; invalid sample domain is NOT detected |
| `('run-6', 1, 2, 3, 4, 5, 6, 7, 'ms')` | shape=False; count=0 |
| `('run-7', 0, 0, 'ms')` | Valid zero-valued samples; count=0 |
| `('run-42', 12, 15, 12, 'ms')`, query 99 | ValueError from index |

The Boolean and negative sample case intentionally documents a defect in full domain enforcement. Do not present those records to another system as validated. A correct future implementation rejects invalid input before processing or producing accepted results.

### Independent guided variation

Change the contract so that the record starts with the run identifier and model name, ends with a Boolean success flag, and has a variable-length middle containing integer token counts. Use `('r7', 'encoder', 5, 8, 5, True)` as your initial test. Report the middle list, its length, the number of 5 values and the original flag; require at least one token count. Predict the empty-middle behavior and a missing-mandatory-field exception. Do not reuse the original unit contract. Record the new input, predicted output, actual output, and justification for differences.

## 8. Independent programming exercises

Do not look up a complete solution before your first attempt. Use only prior concepts and this lesson. Each exercise must have a handwritten trace, runnable script, expected-versus-actual evidence and an explanation. A failed script is useful evidence only if you identify its cause and show the corrected behavior. No solutions are provided here.

### Exercise A — status tuple query inspector

Input is a tuple of up to eight status strings, a target status, and integer search bounds. Print global count, membership and first matching original index within the specified interval. For index failures, run a separate diagnostic script after recording count and membership. Do not convert `ValueError` into a made-up sentinel. Use `index` on the original tuple, not on a sliced copy. Preserve the original tuple.

| Tuple | Query | Bounds | Expected count, membership, index |
|---|---|---|---|
| `('OK','FAIL','OK','OK')` | OK | 1, 4 | 3, True, 2 |
| `('OK','FAIL','OK','OK')` | OK | 0, 1 | 3, True, 0 |
| `('OK','FAIL','OK','OK')` | OK | -1, 99 | 3, True, 3 |
| `('OK','FAIL')` | OK | 1, 2 | 1, True, ValueError |
| `()` | OK | 0, 1 | 0, False, ValueError |
| `('OK','FAIL')` | MISSING | 0, 2 | 0, False, ValueError |

Independent requirement: invent one boundary case in which membership is True but bounded index fails; explain how both can be correct.

### Exercise B — record shape and ownership

Unpack a record with first identifier, variable middle and last unit. Print first, middle, last and whether middle is a list. Then append a synthetic extra item to middle, and verify that the outer source tuple is unchanged. For the nested row case, also mutate that row and explain why the original observes the change. Use fresh data for each case.

| Record | Initial middle | Expected result |
|---|---|---|
| `('r1', 4, 5, 'ms')` | `[4, 5]` | Appending 9 changes middle only |
| `('r2', 'ms')` | `[]` | Appending 9 changes middle only |
| `('r3',)` | — | ValueError |
| `42` | — | TypeError |
| `('r4', [4], 'ms')` | `[[4]]` | Append 8 to inner row: source becomes `('r4', [4, 8], 'ms')` |

Independent requirement: repeat the nested row case with an appropriately chosen independent row copy from lesson 12; show that original row values remain unchanged. Explain why adding an outer list item and changing an inner list item have different ownership implications.

### Exercise C — state exchange and assignment order

Implement each case in a separate script and print final state. Do not use a loop or a function definition. For failing cases, show state in a REPL rather than assuming the failed statement has no side effects.

| Starting state | Required operation | Expected result |
|---|---|---|
| a=9, b=4 | Swap names | a=4, b=9 |
| a=2, b=2 | Swap equal values | a=2, b=2 |
| a=2, b=3, c=4 | Rotate left | a=3, b=4, c=2 |
| previous=4, current=7 | Advance pair using sum of original values | previous=7, current=11 |
| values=[1,2], i=0 | `i, values[i] = 1, 8` | i=1, values=[1,8] |
| values=[0], fixed=(0,) | `values[0], fixed[0] = 7, 8` | TypeError; values=[7] |

Independent requirement: design a clearer two-step repair of the overlapping target example that writes to the *old* index, then changes i. Predict the result and justify why saving or using the original index before rebinding matters.

## 9. Mini-project — audit-friendly experiment record inspector

Build a standalone educational script for records `(run_id, model, *token_counts, succeeded)` with the following contract: nonempty string ID and model, one to six integer token counts (0–1000 inclusive), exact Boolean final flag. For now, assume each sample is an already checked exact integer; identify explicitly that this is an assumption and not enforced in your script. No external data or secrets. Use starred unpacking to obtain the fields, count the number of token counts equal to zero, report length and success, then exchange two local label variables using a swap without mutating the original record. Use plain assignments, expressions, print and methods only. Complete controlled rejection is a later enhancement.

Acceptance cases:

| Input | Expected fields and diagnostics |
|---|---|
| `('r7','encoder',0,5,0,True)` | 3 counts; 2 zeros; success True; shape OK |
| `('r8','decoder',0,False)` | 1 count; 1 zero; success False; shape OK |
| `('r9','encoder',True)` | 0 counts; 0 zeros; shape not OK |
| `('r10','encoder')` | ValueError before report |
| `('r11','encoder',1,2,3,4,5,6,7,True)` | 7 counts; shape not OK |
| `('r12','encoder',True,-5,True)` | Explicitly document sample-domain validation gap |

Deliver your own `.py` practice file, manual trace, expected/actual test record, and a short ownership explanation. Include an independently designed holdout case not listed above. Preserve leading labels, units if used, and source data. Do not claim a production-ready interface. Do not add this local exercise file to the official curriculum tree.

## 10. Debugging checklist

| Symptom | Likely cause | Investigation |
|---|---|---|
| `ValueError` in index | No match within bounds | Verify membership, bounds and zero-based positions |
| `ValueError` during assignment | Arity mismatch | Count mandatory targets; inspect source length |
| `TypeError` | Non-iterable input or invalid target | Inspect types; trace target operations |
| `SyntaxError` | More than one star at a level or lone star target | Inspect target punctuation and nested structure |
| Middle is a list, not tuple | Starred target semantics | Use explicit conversion only if contract requires it |
| Unexpected mutation of source | Shared descendant | Draw reference graph; copy at the appropriate depth |
| Both swapped values equal unexpectedly | Sequential overwrite | Evaluate original RHS values before updating names |
| Earlier state changed despite error | Non-atomic assignment | Inspect surviving effects; redesign validation |

Debugging sequence: reproduce with smallest synthetic input → classify syntax versus execution versus logic → trace values and references → isolate the responsible expression → make one change → rerun both original and negative tests → record evidence. Do not suppress errors or change tests just to get a successful report.

## 11. Industry connections and scope

Fixed positional data appears in coordinates, simple telemetry, batch dimensions and later function returns. Starred unpacking is useful for variable-length record tails in bounded input, but not a replacement for schema validation. Query methods can help diagnose small repeated labels; indexed maps or aggregate data processing are preferable for many repeated queries over large datasets. Swapping is useful for local state transitions and later algorithm implementations, but not a synchronization primitive. Snapshot isolation requires explicit handling of nested mutable objects; a tuple alone is insufficient. More advanced data contracts, dictionaries, loops, functions and efficient array operations have their own curriculum homes.

## 12. Knowledge check and mastery gate

Answer without AI or execution first. Then verify by constructing your own small examples.

1. What are the two tuple-specific public query methods? How do their missing-value behaviors differ?
2. Why is `index` not equivalent to `find`? What does an index of zero mean?
3. For `(1, True, 1.0, '1')`, how many positions match integer 1 and why?
4. Why can a tuple query accept an unhashable list as its search value?
5. Trace `first, *middle, last = (1, 2, 3, 4)`. What is the type of middle?
6. What happens when the input has exactly two items for that pattern? One item?
7. Why is `*items, = ()` valid while `*items = ()` is invalid?
8. Can two nested target lists each contain a starred target? Can one target list contain two stars?
9. Does starred unpacking copy nested mutable objects? Explain with a diagram.
10. Why does `a, b = b, a` work while `a = b; b = a` usually fails to swap?
11. What is the outcome of `i, values[i] = 1, 99` when i initially equals 0 and values is `[10, 20]`?
12. Why can an assignment fail after changing an earlier target? Why does correct record arity not guarantee domain validity?

Proposed lesson readiness criterion: at least 10 of 12 independently correct conceptual answers, all required exercise cases (including expected failures) checked, mini-project acceptance cases documented, at least one holdout test predicted before execution, and ability to explain without AI the source-preservation and partial-mutation examples. A wrong answer on aliasing, arity or assignment ordering requires remediation even if the score is otherwise sufficient. This is a lesson-level checkpoint, not the formal module completion gate.

If you use an AI coding assistant after your independent attempt, review its suggestions line by line, predict outcomes independently, test a holdout case it has not seen, and explain why each correction is necessary. Never accept removed tests or fabricated output. Keep your own record of what you wrote and what you changed.

## 13. Summary and next lesson

`count()` measures occurrences; `index()` finds a first matching position within optional bounds. Unpacking binds references from an iterable. A starred target captures surplus items as a new list, not a recursive copy. Multiple assignment evaluates the right side before processing the left targets in order. Swapping exchanges bindings or mutable slots, not necessarily object contents; failed assignment can leave partial changes. Prefer explicit record shapes and validation contracts, and test failures as deliberately as successful inputs.

Next: `15-dictionaries-and-lookups.md` in SC05-Dictionaries-Sets-and-Membership. It introduces named key/value associations as an alternative to relying on record position. Do not advance until you can explain and independently reproduce this lesson's core behavior.
