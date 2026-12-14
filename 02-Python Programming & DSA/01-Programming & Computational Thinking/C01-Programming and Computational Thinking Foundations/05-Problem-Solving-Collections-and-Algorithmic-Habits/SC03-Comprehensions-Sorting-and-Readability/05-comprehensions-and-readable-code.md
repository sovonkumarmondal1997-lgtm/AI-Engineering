# 05 — Comprehensions and Readable Code

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 05-Problem-Solving-Collections-and-Algorithmic-Habits  
**Subcategory:** SC03-Comprehensions-Sorting-and-Readability  
**Level:** Core — foundational to intermediate  
**Suggested study budget:** 4–6 hours, including independent coding  
**Environment:** Python 3.12 language baseline; standard library; local synthetic data

## 1. Purpose and learning outcomes

Imagine a machine learning evaluation system that receives a list of model predictions. You want to extract the identifiers of predictions that require review, convert their labels to a consistent format and calculate a summary. You already know how to build such outputs with loops, conditions and functions. A comprehension lets you express a simple collection construction as an expression instead of repeatedly spelling out the mechanics of creating a container and inserting elements.

A comprehension is not a new algorithm that automatically makes every program faster. It is a Python language construct for expressing how elements of a new collection are computed. Its value is that the resulting code may communicate the intended transformation more directly. Its danger is that a short expression can hide an incorrect filter, unexpected mutation, a duplicate-key overwrite or expensive computation.

The purpose of this lesson is to move from mechanically writing loops to deliberately selecting a readable expression or ordinary loop based on the problem's requirements. This prepares you for reproducible data preparation, grouping and deduplication, sorting and later software engineering work.

By the end you should independently be able to:

- Translate a simple collection-building loop into a list, set or dictionary comprehension, and translate it back.
- Distinguish the iterable, iteration target, predicate and output expression; explain their evaluation order.
- Differentiate filtering from conditional transformation, including the different meanings and placements of `if` and `else`.
- Predict collection type, output order, multiplicity, empty results, duplicate-key behavior and scope before running code.
- Explain eager materialization, shallow object sharing and the basic contrast with generator expressions.
- Derive time and space costs under explicit assumptions, rather than equating compact code with efficient code.
- Select ordinary loops for validation, error handling, side effects, early exits, complex state changes or clearer control flow.
- Verify equivalent implementations using normal, boundary and failure cases and defend the choice without AI assistance.

## 2. Prerequisites and study procedure

| Prior knowledge | Diagnostic question |
|---|---|
| Computer Fundamentals: memory, objects and execution | Does a newly created container necessarily contain newly created objects? |
| Module 02: lists, sets, dictionaries, hashability and truthiness | What happens if two entries have equal dictionary keys? |
| Module 03: loops, predicates and conditional expressions | How is `if x > 0` different from `x if x > 0 else 0`? |
| Module 04: functions, scope and purity | Can a function return a value while also modifying an input list? |
| Module 05: search, filter, map, aggregation, deduplication | Does filtering preserve every duplicate that satisfies the condition? |
| Module 05: complexity and selection of data structures | Is a single pass always constant space? |
| Previous scheduled lesson: `06-recursion-basics.md` | Is recursion required to express a simple transformation of a flat list? |

Self-check: a new container can share its elements with the original; an equal key replaces the existing associated value; a condition controls whether a statement executes whereas a conditional expression selects a value; a function can have side effects; a list filter preserves accepted duplicates; a single pass can allocate a growing output; recursion is not required for flat iteration. Revisit the preceding lesson that owns any missing concept before continuing.

### How to study

1. Describe the input and desired output in ordinary language, including ordering and duplicates.
2. Write a loop and predict its state after each input item.
3. Translate the loop into a comprehension and predict the result before running either.
4. Compare both implementations against independently specified expected outputs.
5. Introduce a boundary case and an incorrect implementation; explain the observed difference.
6. Complete the independent exercises and the mini-project without copying a reference solution.

Create a disposable local practice directory. Run `python --version` (or `python3 --version` on a system where that is the installed command). Save each complete Python block in its own `.py` script and execute it using your interpreter. The `text` blocks are expected results, not a record of your own run. Do not execute the illustrative pseudocode. Run without `-O` so assertions execute; assertions check examples and tests, not untrusted input. No third-party packages, internet, real customer data or administrator access are required. Use small synthetic inputs throughout.

## 3. From a requirement to a comprehension

### 3.1 Core terminology

| Term | Meaning |
|---|---|
| Iterable | An object from which Python can obtain an iterator, such as a list, range or string. |
| Iterator | An object that supplies successive items and signals exhaustion. |
| Iteration target | The name or unpacking pattern bound to the current item. |
| Predicate | A condition that is evaluated for truthiness to determine whether an item is included. |
| Transformation | An expression computing a value from the current item. |
| Materialization | Building a concrete collection containing the results now. |
| Side effect | An observable action beyond computing a result, such as printing, mutating shared state or writing a file. |
| Readability | How readily a reader can understand the behavior and requirements, not how few lines are used. |

A list comprehension has this general shape (metanotation, not a runnable script):

```text
[ output_expression for target in iterable if predicate ]
```

The filter is optional. Read this as: for each item from the iterable, if the predicate passes, compute the output expression and append the result to a new list. Although the expression is written at the beginning, Python does not evaluate that expression before obtaining the item and passing the filter.

```text
Evaluate iterable → obtain iterator → next item?
                                   ├─ no → return completed list
                                   └─ yes → bind target → test predicate
                                               ├─ false → next item
                                               └─ true → compute expression
                                                          → append → next item
```

When no filter is present, every successfully obtained item reaches the transformation. If the iterable or predicate or output expression raises an exception, ordinary exception propagation applies; the comprehension does not automatically ignore bad records.

### 3.2 The required worked example: square positive numbers

Problem: given a finite sequence of integers, produce the squares of strictly positive values in encounter order. Keep duplicates. Exclude zero and negative numbers. Do not modify the source. The input is already validated for this internal helper. This contract is important: taking the square first would turn negative values into positive ones, which does not solve the specified problem.

Pseudocode:

```text
result ← empty list
for each number in numbers:
    if number > 0:
        append number × number to result
return result
```

**Example 1 — loop and comprehension**

```python
def positive_squares_loop(numbers):
    result = []
    for number in numbers:
        if number > 0:
            result.append(number * number)
    return result


def positive_squares(numbers):
    return [number * number for number in numbers if number > 0]


numbers = [-3, 2, 0, 4, 2, -1]
expected = [4, 16, 4]
assert positive_squares_loop(numbers) == expected
assert positive_squares(numbers) == expected
assert numbers == [-3, 2, 0, 4, 2, -1]
assert positive_squares([]) == []
assert positive_squares([-4, -1, 0]) == []
print(positive_squares(numbers))
print(positive_squares([]))
print(positive_squares([-4, -1, 0]))
```

Expected output:

```text
[4, 16, 4]
[]
[]
```

Trace the loop and the comprehension using the same input:

| Step | `number` | `number > 0` | Computed value | Output so far |
|---:|---:|---|---:|---|
| 0 | — | — | — | `[]` |
| 1 | -3 | False | not evaluated | `[]` |
| 2 | 2 | True | 4 | `[4]` |
| 3 | 0 | False | not evaluated | `[4]` |
| 4 | 4 | True | 16 | `[4, 16]` |
| 5 | 2 | True | 4 | `[4, 16, 4]` |
| 6 | -1 | False | not evaluated | `[4, 16, 4]` |

Correctness invariant: after processing the first `i` input values, the list contains exactly the squares of the positive values in that prefix, in their encounter order. Initially the prefix and output are empty. The next item either contributes its square once or contributes nothing. At exhaustion the prefix is the entire input. Because the source is finite and the operations terminate, the process terminates. This reasoning does not require inspecting implementation-specific bytecode.

The comprehension expresses the same collection behavior as the loop. One difference is name scope: a comprehension's iteration target does not leak into the enclosing scope; a normal `for` loop's target binding remains there if assigned. Equivalence of result values does not imply equivalence of every observable side effect or name binding.

## 4. List comprehensions: transformation and selection

A list is suitable when the results must remain in encounter order, include repeated values, or support later positional access. A comprehension creates a new list, but each item expression can return a new value or an existing object. It accepts an iterable, not just a list. A range supplies successive integers without requiring an input list; a string iterates over its characters; a dictionary iterates over its keys unless you select another view.

### 4.1 Mapping, filtering and mapping after filtering

**Example 2 — three collection contracts**

```python
values = [-2, 0, 3, 3]
transformed = [value * 10 for value in values]
selected = [value for value in values if value > 0]
selected_and_transformed = [value * 10 for value in values if value > 0]
print(transformed)
print(selected)
print(selected_and_transformed)
```

Expected output:

```text
[-20, 0, 30, 30]
[3, 3]
[30, 30]
```

The first result has one value per input; the second has one value per accepted input; the third transforms accepted inputs only. A transformation need not preserve distinctness: two different inputs can map to the same output. If a list is requested, do not accidentally change to a set and remove such values.

### 4.2 Filter versus conditional expression

There are two independent decisions: should this item appear at all, and what value should appear if it does? The filter goes after the iterable; a conditional expression is part of the value-producing expression. An `else` branch is necessary in a conditional expression but not in a filter.

**Example 3 — changing values versus discarding values**

```python
values = [-2, 0, 3, -1]
kept = [value for value in values if value >= 0]
clamped = [value if value >= 0 else 0 for value in values]
labels = ["positive" if value > 0 else "other" for value in values]
print(kept)
print(clamped)
print(labels)
```

Expected output:

```text
[0, 3]
[0, 0, 3, 0]
['other', 'other', 'positive', 'other']
```

A common incorrect attempt is `[value for value in values if value >= 0 else 0]`; that arrangement is invalid syntax. If every observation must retain a position, such as aligning labels and predictions in an ML dataset, dropping values instead of replacing them can corrupt alignment. Conversely, replacing rejected items with zero may introduce misleading observations when the requirement was to exclude them.

### 4.3 Filtering before computing protects preconditions

**Example 4 — guarded division**

```python
values = [5, 0, -2, 10]
quotients = [10 // value for value in values if value != 0]
print(quotients)
```

Expected output:

```text
[2, -5, 1]
```

The guard excludes zero before floor division is evaluated. Floor division rounds toward negative infinity; the negative example here is exact. The guard does not validate that every item is an integer. It is suitable only for the stated trusted numeric input. In a service accepting external data, validate the contract separately. A filter that silently ignores malformed values is not equivalent to a validator that rejects a batch or reports errors.

Multiple filters, such as `[x for x in values if x > 0 if x % 2 == 0]`, are evaluated from left to right. For simple conditions, `if x > 0 and x % 2 == 0` is often easier to read. Short-circuit evaluation matters if the second condition requires the first to establish a safe precondition. Prefer clear named predicates when the decision has a business meaning.

### 4.4 Iteration order and unpacking

**Example 5 — position and record fields**

```python
records = [("A", 10), ("B", 0), ("C", 7)]
positive_ids = [record_id for record_id, amount in records if amount > 0]
indexed_ids = [(index, record_id) for index, record_id in enumerate(positive_ids)]
print(positive_ids)
print(indexed_ids)
```

Expected output:

```text
['A', 'C']
[(0, 'A'), (1, 'C')]
```

The iteration target can unpack a pair; an incorrectly shaped record can cause unpacking to fail. A tuple output expression requires parentheses. `enumerate()` here numbers the filtered result, not the source positions. If you need original positions, enumerate before filtering. A comprehension preserves the order supplied by its iterable when it builds a list; it does not impose a sort order. Iterating a set therefore does not create a guaranteed order. Sorting stability and multiple keys belong to the next scheduled file.

## 5. Dictionary and set comprehensions

### 5.1 Dictionary comprehensions

Use a mapping when you need to retrieve one value per key. The general form is `{key_expression: value_expression for target in iterable if predicate}`. Python computes the key and value for each accepted item and inserts the association. Keys must be hashable. Values do not have that requirement. Since Python 3.8 the key expression is evaluated before the value expression for each accepted item.

**Example 6 — building an index and inspecting a collision**

```python
rows = [("A", 10), ("B", 20), ("A", 30)]
index = {record_id: amount for record_id, amount in rows}
loop_index = {}
for record_id, amount in rows:
    loop_index[record_id] = amount
assert index == loop_index
print(index)
print(list(index))
print({record_id: amount * 2 for record_id, amount in rows if amount >= 20})
```

Expected output:

```text
{'A': 30, 'B': 20}
['A', 'B']
{'B': 40, 'A': 60}
```

The first appearance of `A` determines its insertion position. Replacing its value does not move it to the end. The filtered comprehension first accepts `B`, then the second `A`, so its insertion order is different. Dictionary equality compares associations rather than insertion order; compare `list(index.items())` when order is part of a contract.

Duplicate equal keys are not reported automatically. Last value wins. This is not the strict conflict policy introduced in the earlier deduplication lesson. If two IDs represent incompatible order records, first validate uniqueness or use an ordinary loop with explicit conflict handling. A mapping comprehension is useful after uniqueness has been established. It is not a substitute for grouping several values per key or maintaining a conflict log.

### 5.2 Set comprehensions

Use a set when only distinct hashable results and membership matter. Its form is `{expression for target in iterable if predicate}`. Python inserts each accepted computed value; equal values collapse according to set semantics. Do not rely on set iteration order. An empty set comprehension returns a set, whereas the literal `{}` is an empty dictionary; use `set()` for an explicit empty set.

**Example 7 — normalization and uniqueness**

```python
labels = ["  CAT", "cat", " Dog ", "DOG", ""]
normalized = [label.strip().lower() for label in labels]
unique_labels = {label for label in normalized if label != ""}
assert unique_labels == {"cat", "dog"}
assert {label for label in []} == set()
print(normalized)
print(sorted(unique_labels))
```

Expected output:

```text
['cat', 'cat', 'dog', 'dog', '']
['cat', 'dog']
```

`strip()` removes leading and trailing whitespace and `lower()` returns a lowercased string. This example's policy intentionally handles simple synthetic ASCII labels, not all Unicode equivalence or case-folding requirements. The two stages give the intermediate normalized values a meaningful name and avoid repeating the normalization in both predicate and expression. `sorted()` here is only used for deterministic display; the set itself remains unordered. If the business requirement is to preserve first-seen order, a set alone is insufficient. Use the order-preserving deduplication pattern from earlier in this module.

### 5.3 Choosing the result

| Requirement | Construct | Important consequence |
|---|---|---|
| Keep order and duplicates | List comprehension | Allocates a list of accepted outputs. |
| Keep unique hashable values | Set comprehension | Does not guarantee iteration order. |
| Index one value per hashable key | Dict comprehension | Duplicate equal keys replace values. |
| Process values only as demanded | Generator expression | Single-pass iterator; no full collection by default. |
| Track failures, several outputs or state transitions | Ordinary loop | More explicit decisions and diagnostics. |

A tuple comprehension is not a separate Python construct. `(x for x in values)` creates a generator expression; `tuple(x for x in values)` consumes it and constructs a tuple. Choose the output by contract, not visual similarity of brackets.

## 6. Evaluation order, scope and the object model

### 6.1 Observe execution without confusing it with production style

**Example 8 — instrumented evaluation order**

```python
trace = []


def keep(number):
    trace.append(("test", number))
    return number > 0


def transform(number):
    trace.append(("compute", number))
    return number * 2


result = [transform(number) for number in [-1, 2, 0, 3] if keep(number)]
print(result)
print(trace)
```

Expected output:

```text
[4, 6]
[('test', -1), ('test', 2), ('compute', 2), ('test', 0), ('test', 3), ('compute', 3)]
```

The instrumentation deliberately mutates `trace` only to expose evaluation order for this controlled demonstration. Do not copy this pattern into ordinary production transformations. A predicate or transformation can have side effects; comprehension syntax does not make it pure. If code relies on such effects, an explicit loop ordinarily communicates intent better. If the transformation fails halfway, effects already performed are not automatically rolled back.

### 6.2 Scope is about binding, not storage

**Example 9 — comprehension scope versus a loop**

```python
def compare_scope():
    number = 99
    result = [number * 2 for number in [1, 2]]
    after_comprehension = number
    for number in [1, 2]:
        pass
    return result, after_comprehension, number


print(compare_scope())
```

Expected output:

```text
([2, 4], 99, 2)
```

The iteration target in a comprehension has an isolated binding. The leftmost iterable expression is evaluated in the enclosing scope. The remaining clauses and output expression use the comprehension's logical scope. Existing outer names may be read, and mutable objects reached through them can still be changed; isolation of the target is not isolation of every object. Assignment expressions (`:=`) follow special binding rules and are not recommended for this introductory refactoring exercise; revisit the earlier assignment-expression lesson if needed.

Implementation awareness: older CPython versions commonly compiled list, set and dict comprehensions into separate internal functions. CPython 3.12 introduced inlining for these comprehensions, preserving iteration-target isolation without requiring a separate comprehension function call. Consequently, do not claim that a comprehension always creates a physical call frame. Generator expressions are a different mechanism and are not covered by that inlining change. Debugger and traceback details may differ across interpreter versions. The logical execution model is the appropriate model for this lesson.

### 6.3 New container does not mean deep copy

**Example 10 — object sharing and explicit projection**

```python
records = [{"id": "A", "score": 3}, {"id": "B", "score": 0}]
selected = [record for record in records if record["score"] > 0]
projected = [dict(record) for record in records if record["score"] > 0]
print(selected is records)
print(selected[0] is records[0])
print(projected[0] is records[0])
selected[0]["score"] = 9
print(records[0]["score"], projected[0]["score"])
```

Expected output:

```text
False
True
False
9 3
```

Before mutation:

```text
records list ── [0] ──┐
                       ├── dict A {id: A, score: 3}
selected list ─ [0] ──┘
projected list ─ [0] ───── separate dict {id: A, score: 3}
```

The `dict(record)` expression creates a shallow copy of the mapping, not recursively cloned values. Here the fields are immutable strings and integers, so the demonstrated field assignment cannot affect the copy. A nested list or dict in the record would still be shared. If you need a safe independent representation, explicitly project the required fields and choose an appropriate copying strategy based on the object's structure. Do not mutate a source collection while traversing it merely because a comprehension looks functional.

## 7. Eager materialization, generator expressions and complexity

### 7.1 What is allocated, and when?

List, set and dictionary comprehensions build their result before the enclosing expression continues, assuming evaluation completes normally. A generator expression supplies values when consumed. Its leftmost iterable expression is evaluated and its iterator obtained when the generator is created; the element computations and filters run as the generator advances. Errors may therefore occur at different times. Generators are single-pass: after exhaustion they do not restart automatically. This is a foundational contrast, not a full generator lifecycle lesson.

**Example 11 — consuming a generator twice**

```python
values = [1, 2, 3]
eager = [value * 2 for value in values]
lazy = (value * 2 for value in values)
print(eager)
print(next(lazy))
print(list(lazy))
print(list(lazy))
print(sum(value * 2 for value in values))
```

Expected output:

```text
[2, 4, 6]
2
[4, 6]
[]
12
```

Use a generator when a single consuming operation needs each transformed value once, e.g. `sum(...)`. If you need multiple passes, indexing or a stable snapshot of computed scalar results, a list may be more appropriate. A generator does not remove the memory cost of already materialized source data, and its body can allocate memory of its own. It may retain references to the source and other objects until consumption ends. A generator over mutable data is not a snapshot. If the source is changed, later results can differ from a list that was computed earlier.

### 7.2 Derive cost rather than assuming speed

Let `n` be the number of input items and `k` the number passing a filter. Assume a finite flat input, bounded-size scalar items, constant-cost predicates and transformations, and ordinary list growth. Each input is visited once, each predicate is evaluated once, and the transform is evaluated `k` times. With `0 <= k <= n`, modeled work is `a*n + b*k + c` for fixed positive constants representing per-item work. Thus the total traversal cost is Theta(n) for nonempty inputs as n grows, even when k is zero. The output list contains k references; working state excluding the result is O(1) under these assumptions. Total additional logical storage including the result is O(k + 1).

| Pattern | Time under stated assumptions | Additional storage including output |
|---|---|---|
| List transform/filter | Theta(n) | O(k + 1) references plus generated payloads |
| Set comprehension, u distinct results | Expected Theta(n) | O(u + 1), subject to table allocation |
| Dict comprehension, d distinct keys | Expected Theta(n) | O(d + 1), subject to table allocation |
| `sum` over scalar generator expression | Theta(n) | O(1) scalar state, excluding input |
| Two materialized list stages | Theta(n + k) when second processes k items | Up to O(n + 1) for intermediate and output |

Expected hash-table bounds assume bounded hashing/equality cost and ordinary hash distributions, not worst-case guarantees. Large integers, long strings, expensive helper functions and hash collisions can invalidate the scalar-cost assumptions. Memory accounting concerns logical entries, not actual allocator bytes; objects and container over-allocation also matter. The output may itself be required space. A comprehension and its equivalent loop often have identical growth rates; runtime constants can differ by implementation and workload. Do not infer a measured speedup from shorter syntax or the CPython inlining optimization.

Worked calculation: for 100 validated items with 20 passing the filter, there are 100 predicate evaluations and 20 transformations. The list holds 20 output references, not 100. If all fail, there are still 100 predicate evaluations but no output elements. If the transformation performs a linear search of a second list of `m` elements for every accepted item, the worst-case model is O(n + k*m), not automatically linear in n alone.

## 8. Readability and engineering design

### 8.1 Choose a representation after understanding the contract

A concise expression is suitable when the input is well understood, one output container is being constructed, the predicate and transform have a clear meaning, and errors do not need special per-item handling. Name variables for domain meaning: `review_ids`, `normalized_labels`, `amount_paise`. The container's name should reveal what it contains. Prefer a clear predicate such as `is_eligible(record)` when it has a documented, independently testable contract. A helper function should not hide significant I/O or side effects.

For a longer but simple expression, use implicit line joining and indentation rather than compressing everything into a single line:

```python
orders = [{"id": "A", "amount_paise": 120}, {"id": "B", "amount_paise": 0}]
positive_amounts = [
    order["amount_paise"]
    for order in orders
    if order["amount_paise"] > 0
]
print(positive_amounts)
```

Expected output:

```text
[120]
```

This is a style recommendation, not a language rule about how many clauses are permitted. Follow the project's established formatting conventions. If you cannot explain the expression without mentally rebuilding multiple nested conditions or hidden state transitions, a loop or small functions will likely be easier to review.

### 8.2 Prefer loops when the processing needs explicit decisions

A loop is usually appropriate for per-record error handling, recording rejection reasons, updating multiple outputs, stopping early, making several dependent state changes, or executing actions for side effects. Comprehensions cannot contain statement-level `break`, `continue`, `try` or arbitrary assignment statements. Do not simulate these using elaborate expressions solely to remove a few lines.

For example, the expression `[print(x) for x in values]` is legal but creates an unnecessary list of `None` values and uses a collection-building expression for output effects. Prefer `for x in values: print(x)` for that task. Similarly, calling `append` on some external list inside a comprehension mutates that list and collects the method's `None` return values. Use the comprehension to construct the intended result, or use the loop for an intentional mutation, not both by accident.

A dictionary comprehension that overwrites repeated IDs can be short and incorrect. A list comprehension may drop records that should be reported as rejected. A long loop may be unnecessary if all it does is append one obvious transformed value. Readability starts with correctly preserving the contract.

## 9. Guided lab 1 — Positive-square refactoring and independent verification

**Difficulty:** beginner. **Prerequisites:** Modules 02–04, Section 3 and basic complexity. **Goal:** prove a simple loop and comprehension agree with an independent result contract, including negative and empty inputs.

### Specification

Design two internal functions accepting the same finite list of already validated bounded integers. Return a new list of squares of strictly positive values, preserve encounter order and duplicates, and do not modify the input. The exercise's input domain is a list of at most 100 integers in `[-100, 100]`; invalid types are outside this helper contract. An application boundary must reject or otherwise handle them explicitly, not silently rely on this assumption.

Before executing, fill in a trace for `[-2, 1, 3, 0, 1]`. Determine which expressions should run and when. Use Section 3's definitions as the guided reference. Create a new script containing those two functions and write the tests below independently rather than copying their outputs from a run. Compare exact results, not only lengths.

| Input | Expected output | Purpose |
|---|---|---|
| `[-2, 1, 3, 0, 1]` | `[1, 9, 1]` | mixed and repeated |
| `[]` | `[]` | empty |
| `[-3, -1]` | `[]` | negative-only |
| `[0]` | `[]` | strict boundary |
| `[3, 1, 2]` | `[9, 1, 4]` | order |
| `[100, -100, 100]` | `[10000, 10000]` | bounded endpoints |

Use the following independent expected-value checks, saved after the two definitions in your lab script:

```text
for each case in the table:
    copy the input for comparison
    check loop output equals expected output
    check comprehension output equals expected output
    check original input remains equal to the copy
    check the result is a different list object from the input
```

**Negative test:** deliberately change the condition to `>= 0` in a disposable version. Confirm that the zero-boundary case fails. Change the transform to `abs(number)` and confirm that an input such as `[3]` detects the defect. Restore the correct code and rerun all checks. The test must fail for the defective implementation, not merely pass for a correct implementation.

**Independent variation:** change the requirement to square only negative values, preserving order. Predict `[-2, 0, 3, -1, -2] → [4, 1, 4]`. Write both implementations unaided and devise an additional boundary input. Explain why the operation count stays linear. Record expected results before execution, observed outputs, any mismatch and the correction. Do not supply the variation's full solution before your attempt.

**Acceptance:** both original implementations pass every exact fixture; input preservation is tested; the two mutants are detected; your independent variation works on a fresh case; you can reproduce the logic without AI. Submit your scripts, predictions, trace, test results and short complexity explanation.

## 10. Guided lab 2 — Validate first, then project readable records

**Difficulty:** intermediate within foundational scope. **Prerequisites:** functions, dictionaries, conditionals, loop invariants, strict deduplication from File 02 and comprehensions from this lesson. **Goal:** separate error reporting and validation (ordinary loops) from simple projection (comprehension).

### 10.1 Requirements and interfaces

A local order-review report receives synthetic records. Use integer paise, not floats. A record is a tuple `(order_id, amount_paise)` of length two. The outer batch must be a plain list of no more than 100 records. `order_id` must be one to eight ASCII uppercase letters or digits; `amount_paise` must be a plain integer (Boolean values excluded) in `[0, 1000000]`. Every order ID must be unique, including repeated identical records: this lab rejects duplicates rather than deduplicating them. That is an explicit exercise-specific contract, not a replacement for the earlier order deduplication lesson's rules.

Return the ordered list of positive-amount order IDs. Validate every row before projecting, including rows that would be filtered out. Reject the entire batch on the first invalid row with a `ValueError` and a synthetic row position/reason. Do not return a partial result or mutate the source. Error message wording is not part of the contract; the failure type and reason are. An empty batch is valid. An order with zero amount is valid but excluded from the positive-amount result.

Architecture:

```text
Synthetic list of records
          │
          ▼
validate_orders: outer shape → row shape → ID → amount → uniqueness
          │                                 └── invalid → ValueError
          ▼
Validated local snapshot of immutable pairs
          │
          ▼
positive_order_ids: filter + project → list of IDs
```

Validation uses a set to detect duplicates and a local list to construct the validated snapshot. All stored components are immutable scalar values under the contract, so a shallow snapshot is sufficient here. This is synchronous local code, not a concurrent or distributed ingestion contract.

**Example 13 — reference implementation and exact tests**

```python
def validate_orders(rows):
    if type(rows) is not list or len(rows) > 100:
        raise ValueError("expected a list of at most 100 rows")
    seen = set()
    validated = []
    for index, row in enumerate(rows):
        if type(row) is not tuple or len(row) != 2:
            raise ValueError(f"row {index}: expected a pair")
        order_id, amount = row
        if (
            type(order_id) is not str
            or not 1 <= len(order_id) <= 8
            or not order_id.isascii()
            or not order_id.isalnum()
            or order_id.upper() != order_id
        ):
            raise ValueError(f"row {index}: invalid order ID")
        if type(amount) is not int or not 0 <= amount <= 1_000_000:
            raise ValueError(f"row {index}: invalid amount")
        if order_id in seen:
            raise ValueError(f"row {index}: duplicate order ID")
        seen.add(order_id)
        validated.append((order_id, amount))
    return validated


def positive_order_ids(rows):
    validated = validate_orders(rows)
    return [order_id for order_id, amount in validated if amount > 0]


batch = [("B2", 0), ("A1", 500), ("C3", 250)]
assert positive_order_ids(batch) == ["A1", "C3"]
assert batch == [("B2", 0), ("A1", 500), ("C3", 250)]
assert positive_order_ids([]) == []
assert positive_order_ids([("Z", 0)]) == []
for bad in [[("A", 0), ("A", 3)], [("A", True)], [("a", 2)], [("A", -1)]]:
    try:
        positive_order_ids(bad)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid batch was accepted")
print(positive_order_ids(batch))
print("validation checks passed")
```

Expected output:

```text
['A1', 'C3']
validation checks passed
```

### 10.2 Trace and reasoning

| Row | Record | Seen after validation | Snapshot after validation | Projected later? |
|---:|---|---|---|---|
| 0 | `('B2', 0)` | B2 | B2 | No |
| 1 | `('A1', 500)` | B2, A1 | B2, A1 | Yes |
| 2 | `('C3', 250)` | B2, A1, C3 | B2, A1, C3 | Yes |

The validation invariant is that every row processed so far is valid and unique and is present in the local snapshot in encounter order. If any check fails, the function raises rather than returning the incomplete snapshot. Only after successful validation does projection take place. This protects against a malformed or duplicated row being ignored because its amount would have been zero.

Write an equivalent loop projection without changing validation. Compare it to the same fixture expectations. Add a case where the invalid row is last, a duplicate has zero amount, a Boolean masquerades as an integer, an identifier contains non-ASCII letters, and a batch exceeds the maximum size. Include a valid 100-row boundary case. Use synthetic IDs such as `T0` through `T99`. Validate the source remains unchanged on both success and failure. Under bounded IDs and amounts, validation and projection each take expected O(n) time, with O(n) auxiliary storage for the snapshot and seen IDs, and O(k) output references. The bound of 100 is a lab safety limit, not a claim about production capacity.

**Independent variation:** return a dictionary of positive order IDs to amounts instead of a list. Keep the validation unchanged; explain why dictionary overwrite cannot occur after this validation. Design a new valid case and a duplicate-zero case before coding. If you find yourself embedding validation side effects in the comprehension, return to the separation of responsibilities.

**Acceptance:** exact expected IDs in encounter order; all invalid input classes rejected; source preserved; duplicate zero rows rejected; variation passes learner-authored tests; explain the time and storage model and why an ordinary loop is used for validation.

## 11. Debugging and refactoring workflow

When a compact expression returns a surprising result, expand it into a loop before changing its logic. First state the intended result type, then write a fixture with independently known output. Trace the current item, predicate truth value and emitted value. Check whether the expression is evaluated only for accepted items. Review input contracts before adding guards. Re-run the original and additional boundary cases after each correction. Prefer a minimal semantic correction before stylistic changes.

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| Zero unexpectedly included | `>=` rather than `>` | Test exactly zero and decide which contract is correct. |
| Wrong number of output rows | Conditional expression used instead of filter, or vice versa | Compare required cardinality and per-item decisions. |
| Duplicate IDs disappear | Dict or set collapsed equal keys/values | Validate uniqueness or use a grouping/ordered-list strategy. |
| `TypeError` during hashing | Unhashable key or set element | Determine required key representation, not just convert blindly. |
| `KeyError` during projection | Missing record field | Validate schema; do not invent a default without a policy. |
| Empty second result | Generator exhausted | Choose materialization or a fresh iterator as required. |
| Input changed | Shared object or side-effecting helper | Inspect object identity and mutation; separate validation and projection. |
| Output order changes | Iteration over unordered source | Establish an explicit ordering contract. |
| Large temporary allocation | Eager intermediate result | Use a single pass or generator only if the consumer contract permits. |

**Example 14 — a deliberate defect and a regression check**

```python
def faulty_positive_squares(numbers):
    return [number * number for number in numbers if number >= 0]


def fixed_positive_squares(numbers):
    return [number * number for number in numbers if number > 0]


fixture = [-1, 0, 2]
expected = [4]
print(faulty_positive_squares(fixture))
assert faulty_positive_squares(fixture) != expected
assert fixed_positive_squares(fixture) == expected
assert fixed_positive_squares([]) == []
print(fixed_positive_squares(fixture))
```

Expected output:

```text
[0, 4]
[4]
```

This is an intentional, contained logic error, not a reference implementation to reuse. The independent expected result detects it. A weak test that only asserts `all(x >= 0 for x in result)` would accept both the faulty and corrected output. A stronger oracle checks the exact result, multiplicity, order and unchanged input.

## 12. Independent coding exercises

Use the following assignments after completing the guided labs. Every exercise belongs to this lesson, uses only the standard library and synthetic data, and must be attempted without AI-generated solutions. Write the problem contract, pseudocode, expected results and tests first. The hints guide design rather than supply implementations. For each task record the interpreter version, actual results, at least one negative test, any corrections and an explanation of time and storage costs. Inputs are bounded to 100 items and scalar values of reasonable size unless otherwise stated; do not use unbounded iterators or external services.

### Exercise 1 — Filter and convert sensor values

**Level:** beginner. **Prerequisites:** numeric operators, lists, conditions. **Objective:** distinguish a filter from a conditional expression and preserve cardinality when required.

Implement two functions over a finite list of integer Celsius readings in `[-100, 100]`, already validated. The first converts only nonnegative readings to Fahrenheit using `C * 9 / 5 + 32`. The second returns one label per reading, either `"freezing"` for values at or below zero, or `"above"` for positive values. Use a loop first, then a comprehension. For conversion comparisons use exact expected values for the chosen fixtures; for other inputs use appropriate floating-point tolerances from Module 02.

| Input | Conversion output | Classification output |
|---|---|---|
| `[-5, 0, 10, 10]` | `[32.0, 50.0, 50.0]` | `['freezing', 'freezing', 'above', 'above']` |
| `[]` | `[]` | `[]` |
| `[-10]` | `[]` | `['freezing']` |

**Design hints:** separate eligibility from transformation; zero is accepted by the first contract and classified as freezing by the second. A second hint is to compare output lengths. **Failure tests:** detect dropping zero or using a filter in the classification. Wrong types are outside the helper domain; demonstrate why validation would be necessary before production use. **Acceptance:** exact fixture order and duplicates; correct zero handling; source unchanged; equivalent loop and comprehension; O(n) time and output-proportional storage under the scalar model. Submit source and trace for the mixed case.

### Exercise 2 — Unique normalized service tags

**Level:** beginner to intermediate. **Prerequisites:** string methods, sets, equality. **Objective:** choose uniqueness only when specified.

Given a list of validated ASCII strings of at most 32 characters each, strip surrounding whitespace, lowercase and return a set of nonempty tags. For `[' API ', 'api', '', ' Worker ', 'WORKER']`, return `{'api', 'worker'}`. For `[' ', '']` and `[]`, return `set()`. Retain internal spaces; do not silently change the normalization policy. Use a named intermediate list or a small pure helper so the normalization is not unnecessarily repeated. Compare an ordinary-loop version and a set-based version.

**Design hints:** compute normalization before deciding whether a tag is empty. Test set equality; use sorted display only for evidence. **Failure tests:** omit normalization, omit blank filtering, or return a list instead of a set. Invalid non-string or non-ASCII inputs are outside this helper contract; specify how a future boundary would reject them. **Acceptance:** exact set type and membership, no mutation, duplicate elimination, no dependence on set iteration order. Explain expected O(n) time under bounded string sizes and O(n) storage if using an intermediate list; contrast with one-pass accumulation. Submit tests and a new input containing an internal space.

### Exercise 3 — Build an explicit unique-key index

**Level:** intermediate. **Prerequisites:** dictionary keys, unpacking, scope, validation loop. **Objective:** prevent silent overwrite.

Implement a function receiving a plain list of at most 100 pairs `(model_id, status)`. Require plain tuples of length two, ASCII nonempty alphanumeric IDs of up to eight characters and status exactly `"ready"` or `"paused"` (plain string). Reject malformed or repeated IDs, even if statuses agree, with `ValueError`. Return a dictionary containing only ready IDs mapped to their statuses. Validate every row before selecting. Do not normalize IDs; case is significant. Preserve encounter order of included keys. Example: `[('M2','paused'),('M1','ready'),('M3','ready')]` yields `{'M1':'ready','M3':'ready'}`. An empty list yields `{}`. `[('M1','paused'),('M1','ready')]` must fail. Also test duplicate paused records, a missing field and a malformed ID.

**Design hints:** write a clear validation loop with a set of IDs; only then consider dictionary comprehension syntax. Use `list(result.items())` to test order. **Failure tests:** construct a duplicate key that would disappear in a direct comprehension. **Acceptance:** strict rejection, no partial return, no source mutation, correct empty mapping, exact ordered associations and fresh output. Explain expected O(n) time and O(n) additional logical storage. Submit contract, two valid fixtures, four invalid fixtures and code review notes.

### Exercise 4 — Reduce without unnecessary materialization

**Level:** intermediate. **Prerequisites:** aggregation, generator expressions and complexity. **Objective:** select eager or lazy computation based on consumer needs.

Given a validated finite list of integer token counts in `[0, 10000]`, compute the sum of counts at least 100. Write a loop, a list-based sum and a generator-based sum; all three must return the same integer. For `[50, 100, 300, 0, 100]`, expect `500`; for `[]` and `[99]`, expect `0`; for `[100]`, expect `100`. Do not modify input or use third-party libraries. Then create a separate example demonstrating generator exhaustion by consuming the same generator twice.

**Design hints:** preserve the inclusive boundary, avoid building a list if a single reduction is sufficient, and distinguish the memory of existing input from new intermediate storage. **Failure tests:** detect strict `>` instead of `>=`, and show why reuse of an exhausted generator returns no new items. **Acceptance:** exact agreement against independently computed fixtures, an explanation of Theta(n) time for all three and of additional logical storage for the intermediate list versus scalar accumulation under bounded-value assumptions. Submit predicted and actual outputs including the exhaustion case. Do not claim a measured speedup without measurement.

### Exercise 5 — Review and rewrite a misleading transformation

**Level:** intermediate. **Prerequisites:** object sharing, pure functions, filter placement and invariants. **Objective:** refactor a flawed collection transformation without changing the intended contract.

A developer receives a list of validated dictionaries with immutable `id` and integer `score` fields. Their code selects positive scores with `[record for record in records if record['score'] > 0]`, then changes the selected scores by doubling them. They claim that the original records are untouched because the comprehension creates a new list. Investigate this claim on `[{ 'id': 'A', 'score': 2 }, { 'id': 'B', 'score': 0 }]`. The intended output is `[{'id':'A','score':4}]` and the original must still contain score 2 for A. Empty input returns an empty list. Duplicates and order are preserved. Input validation is out of scope for this internal helper; document the precondition.

**Design hints:** draw the object references; distinguish new list from new dictionaries; explicitly project fields into newly constructed records. **Failure tests:** detect original mutation, omitted record identifiers and accidental retention of zero scores. **Acceptance:** exact output, independent output record objects, source unchanged, an explanation of shallow versus deep copying, and a loop alternative. Submit the original failing test and corrected passing test, plus a note on nested mutable values if the input schema were extended.

## 13. Integrated mini-project — Prepare ML evaluation-review records

**Level:** intermediate foundational integration. **Estimated practice:** 60–90 minutes within the study budget. **Prerequisites:** record modeling, functions, validation, predicates, dictionary and set selection, deduplication policy, complexity, independent testing. **Purpose:** build a small local data preparation component that makes its validation and transformation rules inspectable. It is a synthetic example of preparation for human review, not model evaluation or training, and it does not require ML libraries.

### 13.1 Problem and data contract

An evaluation team receives synthetic prediction summaries and wants a review report identifying predictions whose scores fall below a threshold. A report must not silently hide malformed or duplicated records. Scores are integer basis points in `[0,10000]` (10000 represents 100%). This avoids floating-point boundary ambiguity in the exercise. No interpretation of the score as calibrated probability is assumed.

Input: a plain list of at most 100 plain tuples `(prediction_id, label, score_bps)`; a plain integer threshold in `[0,10000]`. IDs are one to eight ASCII uppercase letters or digits, unique across the entire batch. Labels are plain ASCII strings of length 1–32 before normalization; strip surrounding whitespace and lowercase; the normalized value must be nonempty. Scores must be plain integers, excluding `bool`. Reject malformed shapes, duplicate IDs, invalid threshold or invalid field values with `ValueError`; return no partial report. Do not modify input. Synthetic only; no network, database, actual predictions or personal identifiers.

Output: a dictionary with exactly three keys:

- `review_ids`: list of IDs with `score_bps < threshold`, in encounter order (strict comparison).
- `review_labels`: set of normalized labels for those review records.
- `review_scores`: dictionary mapping reviewed IDs to their original integer scores, in encounter order.

No sorting is required except for deterministic printed evidence of the set. No inference, model invocation, automatic approval or production decision-making is in scope. Validation must include even records that would not be selected. An empty batch produces three empty containers with their stated types.

### 13.2 Representative fixtures (expected, not execution claims)

| Case | Input and threshold | Expected result |
|---|---|---|
| Mixed | `[('P2',' CAT ',4999),('P1','DOG',5000),('P3','cat',0)]`, 5000 | IDs `['P2','P3']`; labels `{'cat'}`; scores `{'P2':4999,'P3':0}` |
| Empty | `[]`, 5000 | IDs `[]`; labels `set()`; scores `{}` |
| Strict equality | `[('A','dog',5000)]`, 5000 | all three empty |
| Minimum threshold | `[('A','cat',0)]`, 0 | all three empty |
| Maximum threshold | `[('A','cat',9999),('B','dog',10000)]`, 10000 | IDs `['A']`; labels `{'cat'}`; scores `{'A':9999}` |
| Duplicate outside review | `[('A','cat',8000),('A','dog',9000)]`, 5000 | `ValueError` |
| Invalid score | `[('A','cat',True)]`, 5000 | `ValueError` |
| Invalid label | `[('A','  ',0)]`, 5000 | `ValueError` |
| Invalid threshold | `[]`, -1 | `ValueError` |

### 13.3 Design guidance, not a full implementation

Decompose into three responsibilities:

```text
validate threshold and batch → normalized, validated local records
                                      ↓
select review records (score below threshold)
                                      ↓
project IDs, distinct labels and score index → report
```

Use ordinary loops for validation and duplicate detection. After the complete batch passes, use a readable list comprehension for selection and comprehensions for the three projections. This deliberately materializes a small intermediate review list so all three projections operate on the same selected records. Explain the trade-off against a single explicit loop building several outputs. Both designs can be valid; verify equivalent results independently. Design clear function interfaces and docstrings, separating validation from transformation. Prefer simple local values with no global mutable state. Make error reasons useful without exposing raw input values in messages.

Pseudocode:

```text
validate threshold
initialize seen IDs and validated rows
for every raw row:
    validate row shape and fields
    reject repeated ID
    normalize label and reject blank label
    store validated immutable row
select validated rows requiring review
construct each requested output collection
return report
```

The validation invariant is that the accepted prefix contains one normalized valid entry per ID. The selection invariant is that reviewed rows contain exactly the prefix elements satisfying the strict predicate. The output invariants are that every review ID appears exactly once in the list and score mapping, every review label comes from a selected record, and the mapping's key order agrees with `review_ids`. A valid non-reviewed row must never appear in the report. A malformed non-reviewed row must still cause rejection.

### 13.4 Testing and acceptance

Before implementing, translate the fixture table into exact expected results. Add at least four new cases: malformed tuple, non-ASCII label, duplicate with identical values, and 101-row rejection; also test the valid 100-row boundary. Compare types as well as values, mapping order using items, and input before/after execution. Create an alternate implementation for one projection using a loop and compare it against the same fixed expected cases. Intentionally introduce and detect a threshold-boundary error and a duplicate-validation omission. Do not weaken the tests when a mutant fails.

Under bounded strings and integer scores, each of validation, selection and three projections has at most linear work; expected total time is O(n), not O(n^5) because the passes are sequential. Additional storage is O(n) for the validated rows and ID set plus O(k) for selected rows and output references; the label set may contain fewer than k entries. This is an analytical model, not measured allocator usage. The bounded synchronous design is not a high-volume production pipeline.

**Deliverables in your own disposable practice workspace:** solution script, separate tests, written contract and trace, evidence of expected versus observed results, defect-detection evidence and a short design decision note. These are learner-created practice artifacts, not additional files in the official curriculum tree. Complete the implementation yourself; no full solution is provided here. Accept only if all fixtures and independent cases pass, no rejected input yields a partial report, input is unchanged, the code is readable and you can independently explain every comprehension and validation rule.

## 14. Industry applications and scope boundaries

| Domain | Appropriate use | Engineering caution |
|---|---|---|
| Software engineering | Build DTO field projections from validated objects | Avoid leaking fields that are not part of the interface. |
| Backend engineering | Extract authorized response fields after access checks | Filtering is not a substitute for authorization. |
| Data engineering | Transform small validated batches, normalize categories | Preserve rejection reasons, grain and ordering contracts; scale using suitable pipeline tools later. |
| DevOps | Select synthetic service statuses requiring inspection | Do not perform restarts or destructive actions inside a comprehension. |
| ML engineering | Prepare small lists of labels or review IDs | Maintain alignment of samples and labels; do not hide invalid examples. |
| MLOps | Construct report indexes from unique model identifiers | Validate identity and distinguish one value per key from a group. |
| GenAI engineering | Project metadata from retrieved documents | Retain provenance and handle confidential data explicitly. |
| Agentic AI | Build a candidate action list from approved structured inputs | Authorization and execution belong to separate, auditable steps. |
| AI infrastructure | Aggregate synthetic token counts or extract request metadata | Bound memory use and avoid materializing large intermediates unnecessarily. |

These applications are illustrative mappings of foundational programming concepts. This lesson does not teach production ML pipelines, vectorized NumPy operations, distributed processing, asynchronous comprehensions, agent execution, or advanced generator management. Those require the subsequent categories and disciplines. Sorting stability and multiple keys follow in `08-sorting-stability-key-functions-and-multiple-keys.md`. Multi-clause nesting and flattening are owned by `09-nested-comprehensions-and-when-to-prefer-loops.md`; collection defect review is extended by `10-common-collection-bugs-and-readability-review.md`. Do not skip those lessons because the current examples are familiar.

## 15. Safety, reproducibility and AI-assisted coding verification

### Safe and reproducible practice

- Use bounded local synthetic data. Do not copy real logs, user records, credentials or model evaluation data into the practice folder or an AI assistant.
- Keep transforms free from unintended external writes, network calls or mutable global state. Validation can use local accumulators; separate external effects from computation.
- Check container type and length at an application boundary before materializing untrusted data; do not convert an arbitrary unbounded iterator to a list just to validate it. A small batch limit is an instructional guardrail, not a complete memory limit.
- Avoid relying on set display order or runtime-specific object identity. Compare sets by equality and explicitly test ordered outputs when needed.
- Record interpreter version and platform, script identity, fixture inputs, independently predicted results, actual output, test outcomes, any mismatch and corrective action. Record whether a check was run or merely planned. No evidence is created by copying this file's expected outputs.
- Run tests with assertions enabled. Use explicit exceptions for production input validation; assertions may be disabled. No dependencies or cloud spending are required.

### AI verification procedure

Write a manual solution and expected results before asking AI for help. If AI suggests a comprehension, expand it into a loop and independently explain the target, predicate and expression. Compare the old and proposed behavior on empty, zero, negative and duplicate cases, including order, scope and mutation. Verify any claimed speed or memory improvement against an explicit model or properly designed benchmark. Check generated tests for weak assertions, deleted boundary cases, overwritten expected outputs or merely comparing two equally defective implementations. Independently introduce a small defect and confirm the test catches it. Reject a change that only makes code shorter while removing validation or diagnostics.

For the final mastery attempt, do not use AI, autocomplete that generates solutions, or copy the reference implementation. Use local interpreter feedback and your own notes as permitted by the course's actual assessment policy. Explain an unfamiliar example, implement it independently, and debug a failing test. If you cannot do so, mark your learning evidence incomplete rather than treating generated code as proof of mastery.

## 16. Knowledge assessment and mastery gate

Answer on paper before checking your code. The following questions are independent assessment prompts; complete solutions are intentionally withheld until you have attempted them.

| No. | Question or task |
|---:|---|
| 1 | Define comprehension, iterable, predicate and transformation. |
| 2 | Trace a positive-square comprehension on `[-1,0,2,2]`. Explain each skipped expression. |
| 3 | Write a comprehension and equivalent loop returning squares of even integers, including zero. |
| 4 | Distinguish a trailing filter from a conditional output expression; give examples with different cardinalities. |
| 5 | Predict the key order and values of a dict comprehension over `[('B',1),('A',2),('B',3)]`. |
| 6 | Explain why a set comprehension can lose multiplicity and why `{}` is not an empty set. |
| 7 | Explain what happens to an enclosing variable when it is also an iteration target in a comprehension. Contrast with a loop. |
| 8 | Explain why a new list of dictionaries may still share mutable objects with the input. |
| 9 | Compare eager collection construction with a generator expression; explain the timing of the leftmost iterable evaluation and exhaustion. |
| 10 | Derive predicate and transformation counts for n inputs and k accepted values, including k=0. |
| 11 | Explain why average/expected hash-table costs do not prove worst-case constant time. |
| 12 | Refactor a side-effecting comprehension to an ordinary loop and explain the design decision. |
| 13 | Design an independent test detecting a strict-versus-inclusive filter error. |
| 14 | Explain why all rows must be validated before selecting a subset in Guided Lab 2. |
| 15 | Implement a fresh list or dict transformation without AI and supply normal, boundary and failure tests. |
| 16 | Defend the mini-project's use of a validation loop, selection and projection; propose a readable alternative and compare costs. |

**Suggested scoring:** one point per question when the answer or implementation meets its stated requirement; zero if incomplete, incorrect or not independently demonstrated. Suggested threshold is 14/16, subject to approved curriculum policy. Questions 3, 8, 13, 14, 15 and 16 are critical: a numerical score does not override an unresolved correctness, mutation or validation failure. Complete both guided labs and the independent exercises and mini-project, pass the negative tests, and demonstrate a new transformation unaided. Record evidence and any unresolved gaps. This is a lesson-level suggested gate; the designated module completion-gate file owns module-level approval.

**Remediation:** if scope or aliasing is unclear, revisit Modules 02 and 04 and trace references. If filtering or evaluation order is unclear, revisit Module 03 and expand the expression into an ordinary loop. If complexity is unclear, revisit File 03 and count operations on n and 2n. If duplicate behavior is unclear, revisit Files 02 and 04 and use explicit uniqueness tests. For a failed independent task, record the defect and repeat on a fresh case before marking it mastered.

## 17. Summary and subsequent learning

Comprehensions construct new collections from an iterable and a value-producing expression, optionally filtered by predicates. They are eager for lists, dictionaries and sets; generator expressions instead supply results on demand. The source's encounter order determines list order; dictionary keys have insertion-order semantics with replacement on duplicate equal keys; sets provide uniqueness without guaranteed iteration order. Target scope isolation does not make shared objects immutable or side-effecting functions pure. Correctness comes first: choose the right output type, validate required data, predict result and boundary cases, then choose the clearest implementation. A loop is a professional engineering choice whenever explicit state, error handling or actions make the contract easier to see.

Proceed to `08-sorting-stability-key-functions-and-multiple-keys.md` only after the relevant prerequisite and curriculum approval requirements have been satisfied.
