# 01 — Search, Count, Filter, Map, and Aggregate

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 05-Problem-Solving-Collections-and-Algorithmic-Habits  
**Subcategory:** SC01-Collection-Processing-Grouping-and-Deduplication  
**Level:** Core — beginner to intermediate within foundational Python  
**Study budget:** Approximately 3–5 hours, including independent practice (adjust according to mastery).  
**Environment:** Python 3.12 language baseline; standard library only; local, synthetic data.

## 1. Purpose and learning outcomes

Most useful programs do not operate on just one value. They inspect collections of transactions, events, orders, sensor readings or model predictions and turn them into decisions, records or summaries. This lesson connects your earlier knowledge of lists, dictionaries, loops, Boolean expressions and functions to five reusable problem-solving patterns.

By the end, you should independently be able to:

- Translate a question about a collection into an appropriate search, count, filter, map or aggregation operation.
- Predict outputs and trace iteration, counters, accumulators and output lists.
- Select early termination or a full traversal based on the requirement.
- Implement the five operations using explicit loops, then compare their built-in equivalents.
- Combine operations into a deterministic transformation pipeline or a single-pass summary without altering inputs.
- Handle absent matches, duplicates, zero, negative values and empty collections according to an explicit contract.
- Explain the basic time and memory trade-offs, test independently and debug incorrect results.

This lesson prepares you for grouping and deduplication in lesson 02, elementary complexity analysis in lesson 03, and the module's order-record project. It does not teach advanced search algorithms, formal DSA, sorting algorithms, regular expressions, production data pipelines or distributed computation.

## 2. Prerequisites and readiness diagnostic

| Prior knowledge | Where established | Quick readiness task |
|---|---|---|
| Sequence, selection, iteration, decomposition and trace tables | Module 01 | Describe how to inspect four values in order. |
| Lists, dictionaries, equality, truthiness, mutability, `None` | Module 02 | Predict whether `0 in [0, 2]` and `bool(0)` are true. |
| `for`, `if`, `break`, `enumerate`, loop invariants | Module 03 | Find the index of the first negative number by hand. |
| Parameters, return values, predicates, pure functions, `map` and `filter` | Module 04 | Explain the difference between returning and printing a value. |

Diagnostic answers: membership is true; `bool(0)` is false. For `[2, -1, 4, 2]`, the first negative number is at zero-based index 1. Returning passes a value to the caller; printing writes a textual representation. If you cannot explain these answers or trace a loop, revisit the corresponding module before starting. Do not memorize the final solution as a substitute.

Study sequence: read sections 3–8, predict every demonstration, trace section 9 on paper, type and run the guided programs, then attempt the independent tasks without AI or answer copying. Record failures as well as successes.

## 3. Mental model: five collection-processing operations

A **collection** holds multiple objects. An **iterable** supplies items for traversal; a list is one example. An **iterator** supplies successive items and can become exhausted. A **predicate** is a callable whose result is used as a truth test. A **transformation** produces a new value from an input. An **accumulator** retains a running result across iterations. A **reduction** combines multiple values into a summary (often a single value). A **sentinel** is a designated result used to signal a special condition, such as no match.

Use the same input throughout the initial lesson: `[2, -1, 4, 2]`.

| Operation | Question | Example result | Typical result type |
|---|---|---|---|
| Search | Where is the first `2`? | `0` | Index, item or absence marker |
| Count | How often does `2` appear? | `2` | Integer |
| Filter | Which values are strictly positive? | `[2, 4, 2]` | Collection or iterator |
| Map | What is twice each value? | `[4, -2, 8, 4]` | Collection or iterator |
| Aggregate | What is the total? | `7` | Summary value or record |

Search does not necessarily return every match. Count does not return matching items. Filter keeps selected items without transforming them. Map transforms each item rather than choosing which to keep. Aggregation collapses information: knowing a sum does not recover the original sequence. Duplicates are meaningful unless a requirement explicitly says otherwise.

```text
Input: [2, -1, 4, 2]
          |
          +-- search 2 ----> index 0
          +-- count 2 -----> 2
          +-- keep x > 0 ---> [2, 4, 2]
          +-- double x ----> [4, -2, 8, 4]
          +-- add all ------> 7
```

### 3.1 How iteration works

For a list, a `for value in values:` loop obtains an iterator and successively binds `value` to each item. The body executes once per retrieved item unless control exits early. On exhaustion, normal iteration stops. This describes Python's iteration behavior, not an exact memory layout or interpreter instruction sequence. `enumerate` supplies an index and item together; use it when position matters. For a dictionary, iterating the dictionary itself yields keys; `.values()` yields values and `.items()` yields key/value pairs.

Think of the loop as a state machine: retrieve item → evaluate condition or transform → update result → advance. Initialize result state **before** the loop. Rebinding a numeric accumulator such as `total += value` does not mutate the original integer; appending to an output list changes that output list. For mutable input elements, appending the existing element retains its reference, not a deep copy.

## 4. Search: existence, first match and all matches

Search is the process of locating something that satisfies a condition. For an unsorted collection, a sequential search is a reasonable starting point. Decide whether you need a Boolean, an index, an item or all matching positions.

### 4.1 First-match search

Contract: input is a list of integers and an integer target; return its first zero-based index or `None` if absent. Do not modify the list. The sentinel is unambiguous because valid positions are nonnegative integers.

Pseudocode:

```text
FOR each position and value in the input:
    IF value equals target:
        RETURN position
RETURN None
```

```python
# example: search

def first_index(values, target):
    for index, value in enumerate(values):
        if value == target:
            return index
    return None

values = [2, -1, 4, 2]
print(first_index(values, 2))
print(first_index(values, 9))
print(first_index([], 2))
```

Expected output:

```text
0
None
None
```

The first call inspects only index 0. Returning stops the entire function; it does not merely exit the loop. For absent targets, all items are inspected. For an empty list, no loop body executes. The final `return None` is outside the loop so an early mismatch does not incorrectly end the search.

**Invariant:** Before checking index `i`, the prefix before `i` contains no target. If `values[i] == target`, `i` is therefore the first matching position. When traversal ends without a match, the entire list has been checked. This proves the result under the stated contract.

### 4.2 Choose the appropriate interface

```python
# example: search_interfaces
values = [2, -1, 4, 2]
print(2 in values)
print(values.index(2))
print(any(value < 0 for value in values))
positions = []
for index, value in enumerate(values):
    if value == 2:
        positions.append(index)
print(positions)
```

Expected output:

```text
True
0
True
[0, 3]
```

`in` answers membership. `list.index` returns the first equal item's index and raises `ValueError` if absent; do not call it blindly on arbitrary targets. `any` stops when a truthy result is found; the expression inside it supplies predicate results lazily (generator expression syntax will be revisited later). The all-positions loop must inspect the whole list. `if index:` is incorrect for testing success because index `0` is falsy. Use `index is not None` for the first-index contract.

## 5. Count: measure occurrences or conditions

A counter begins at zero and increases when the condition is met. A full scan is required for an exact count of matches in an arbitrary list.

```python
# example: count

def count_target(values, target):
    count = 0
    for value in values:
        if value == target:
            count += 1
    return count

values = [2, -1, 4, 2]
print(count_target(values, 2))
print(values.count(2))
print(count_target([], 2))
print(sum(value > 0 for value in values))
```

Expected output:

```text
2
2
0
3
```

`list.count` measures occurrences equal to the requested value. The last example counts true comparisons because `True` and `False` participate in integer arithmetic as 1 and 0. Use an explicit loop when conditional logic needs multiple statements or diagnostics. `len(values)` counts all elements; it does not measure matches unless the input is already filtered.

Invariant: after processing `i` items, `count` equals the number of target occurrences in the first `i` items. It starts correctly at zero, each matching item adds one, and each nonmatching item leaves it unchanged. Thus it is correct at termination.

When counts for many distinct hashable values are needed, a dictionary or `collections.Counter` avoids performing a separate search for every candidate. This is a preview of the next lesson; counting occurrences is not equivalent to deduplication.

```python
# example: frequency
from collections import Counter

values = [2, -1, 4, 2]
frequencies = {}
for value in values:
    frequencies[value] = frequencies.get(value, 0) + 1
print(frequencies)
print(dict(Counter(values)))
```

Expected output (in first-insertion order):

```text
{2: 2, -1: 1, 4: 1}
{2: 2, -1: 1, 4: 1}
```

## 6. Filter: retain items that satisfy a condition

A filter is a selection operation. Here the predicate is `value > 0`: zero and negative integers are excluded, order is maintained and duplicates are retained. The result can be shorter than the input, including empty.

```python
# example: filter

def is_positive(value):
    return value > 0


def select_positive(values):
    selected = []
    for value in values:
        if is_positive(value):
            selected.append(value)
    return selected

values = [2, -1, 4, 2]
print(select_positive(values))
print(list(filter(is_positive, values)))
print(select_positive([0, -2]))
print(values)
```

Expected output:

```text
[2, 4, 2]
[2, 4, 2]
[]
[2, -1, 4, 2]
```

`filter(predicate, iterable)` produces an iterator. `list(...)` consumes it and materializes the results. Passing `None` instead of a predicate selects truthy items, which is not the same as selecting positives: negative nonzero integers are truthy. An explicit predicate communicates the actual business rule.

A new output list is not necessarily a deep copy. In the following demonstration, each retained record is a reference to the original dictionary. Use a fresh dictionary when you need independent top-level fields; nested mutable fields would still need an explicit copy policy.

```python
# example: aliasing
records = [{"units": 2}, {"units": 0}]
selected = []
for record in records:
    if record["units"] > 0:
        selected.append(record)
print(selected[0] is records[0])
selected[0]["units"] = 9
print(records[0]["units"])
```

Expected output:

```text
True
9
```

This intentional mutation demonstrates aliasing. Do not use this behavior in a supposedly nonmutating transformation.

## 7. Map: transform every item

Mapping applies a transformation to each element. Unlike filtering, the one-input mapping demonstrated here preserves cardinality: four inputs yield four outputs. It preserves traversal order but may change value types.

```python
# example: map

def double(value):
    return value * 2


def double_all(values):
    result = []
    for value in values:
        result.append(double(value))
    return result

values = [2, -1, 4, 2]
print(double_all(values))
print(list(map(double, values)))
print(double_all([]))
```

Expected output:

```text
[4, -2, 8, 4]
[4, -2, 8, 4]
[]
```

`map(function, iterable)` calls the supplied function as results are requested. Pass `double`, not `double()`. The former supplies a callable, the latter tries to execute it immediately without a required argument. Python's `map` also accepts multiple iterables and stops at the shortest in Python 3.12; multi-input mapping is not required here. Prefer side-effect-free transformations for predictable behavior.

### 7.1 Lazy versus materialized results

```python
# example: lazy

def double(value):
    return value * 2

pending = map(double, [2, -1, 4, 2])
print(next(pending))
print(list(pending))
print(list(pending))
```

Expected output:

```text
4
[-2, 8, 4]
[]
```

`next` requests one result. The second call consumes the remaining items and the third sees an exhausted iterator. Recreate the iterator or deliberately materialize a reusable list when multiple passes are needed. Iterator creation does not precompute the full result. Work and exceptions from a mapping function may occur at consumption time. Laziness reduces output buffering when consumed incrementally; it does not remove the memory occupied by an existing input list.

## 8. Aggregate: combine values into summaries

Aggregation turns a collection into information such as total quantity, minimum, maximum or mean. Choose an initial state that is correct for the operation and the allowed input domain. Addition starts at zero; multiplication starts at one. Minimum and maximum require a separate empty-input policy. A mean requires both a sum and a count.

```python
# example: aggregate

def total_of(values):
    total = 0
    for value in values:
        total += value
    return total


def mean_or_none(values):
    if not values:
        return None
    return total_of(values) / len(values)

values = [2, -1, 4, 2]
print(total_of(values))
print(sum(values))
print(min(values), max(values))
print(mean_or_none(values))
print(sum([]), min([], default=None), max([], default=None))
print(mean_or_none([]))
```

Expected output:

```text
7
7
-1 4
1.75
0 None None
None
```

Hand calculation: `2 + (-1) + 4 + 2 = 7`; `7 / 4 = 1.75`. Empty sum is zero, but empty mean is undefined by this lesson's contract and returned as `None`, not zero. `min` and `max` raise `ValueError` on an empty iterable without a default in the single-iterable form. Initializing a maximum to zero incorrectly reports zero for `[-5, -2]`; use the first valid item or an explicit sentinel. For a scalar running sum, the invariant is that `total` equals the sum of the processed prefix. Python's integers are arbitrary precision subject to resources; `/` produces a floating-point result for these integer operands, which may be rounded for other inputs. Use integer counts and amounts in minor units where appropriate, and revisit the prior numeric-precision lessons rather than assuming all floats are exact.

## 9. Guided lab A — all five operations in one traversal

**Difficulty:** Beginner/intermediate. **Prerequisite:** Sections 3–8. **Goal:** Design state before writing a loop. **Input:** A finite list of plain integers, target integer, small synthetic values. **Output:** First index of target (or `None`), target count, list of positives, list of doubled values, total sum. The input is already validated for this lab; strings, booleans, nested lists and `None` elements are outside the input contract. Boundary validation is revisited in the next category.

### 9.1 Derive expected output before coding

For `[2, -1, 4, 2]`, target `2`:

| Processed prefix | First index | Count | Positives | Doubled | Total |
|---|---:|---:|---|---|---:|
| Empty | None | 0 | [] | [] | 0 |
| `[2]` | 0 | 1 | [2] | [4] | 2 |
| `[2, -1]` | 0 | 1 | [2] | [4, -2] | 1 |
| `[2, -1, 4]` | 0 | 1 | [2, 4] | [4, -2, 8] | 5 |
| `[2, -1, 4, 2]` | 0 | 2 | [2, 4, 2] | [4, -2, 8, 4] | 7 |

### 9.2 Design the algorithm

```text
Initialize first index=None, count=0, positives=[], doubled=[], total=0
For every indexed item:
    If item equals target:
        If first index is None: remember current index
        Increment count
    If item is positive: append to positives
    Append twice the item to doubled
    Add item to total
Return all five results
```

```text
Start -> initialize state -> get next item
                               |
                    +----------+-----------+
                 exhausted               item
                    |                      |
              return summary       update all five states
                    |                      |
                   End             get next item again
```

### 9.3 Implement and execute

Save the following in a scratch file such as `collection_lab.py` outside the approved curriculum tree. Each code block labeled `example` without a `requires` note can run on its own. Keep the named prerequisite blocks in the same scratch file for blocks marked `requires`. No extra curriculum file is required.

```python
# example: guided_summary

def summarize(values, target):
    first = None
    count = 0
    positives = []
    doubled = []
    total = 0

    for index, value in enumerate(values):
        if value == target:
            if first is None:
                first = index
            count += 1
        if value > 0:
            positives.append(value)
        doubled.append(value * 2)
        total += value

    return {
        "first_index": first,
        "count": count,
        "positives": positives,
        "doubled": doubled,
        "total": total,
    }

values = [2, -1, 4, 2]
print(summarize(values, 2))
```

Expected output:

```text
{'first_index': 0, 'count': 2, 'positives': [2, 4, 2], 'doubled': [4, -2, 8, 4], 'total': 7}
```

Walkthrough: each item updates all relevant states. The two `if` statements are independent: a value can be both the target and positive. The first index changes at most once. There is no `break` because counting and aggregation require the remaining elements. The two output lists are created within the function and are independent of prior calls.

### 9.4 Compare with built-ins

Append this block to the same scratch file. The multi-pass implementation is a useful alternative for a reusable list of integers. It deliberately uses separate operations so the intent of each field is apparent.

```python
# example: builtin_summary (requires guided_summary)

def summarize_builtins(values, target):
    return {
        "first_index": values.index(target) if target in values else None,
        "count": values.count(target),
        "positives": list(filter(lambda value: value > 0, values)),
        "doubled": list(map(lambda value: value * 2, values)),
        "total": sum(values),
    }

print(summarize_builtins([2, -1, 4, 2], 2))
```

Expected output is identical to section 9.3:

```text
{'first_index': 0, 'count': 2, 'positives': [2, 4, 2], 'doubled': [4, -2, 8, 4], 'total': 7}
```

The membership guard plus `.index` may search twice. A single loop can reduce passes but combines responsibilities; it is not automatically faster or clearer. Built-ins may execute efficiently in a particular implementation. Choose after considering readability and measuring representative workloads when performance matters. Do not substitute a one-shot iterator into the multi-pass version: it expects a list and uses list methods.

### 9.5 Verify independently derived cases

Before running, reproduce these expectations manually. Append this test block to the two functions above.

```python
# example: guided_tests (requires guided_summary and builtin_summary)
CASES = [
    ([2, -1, 4, 2], 2, (0, 2, [2, 4, 2], [4, -2, 8, 4], 7)),
    ([], 2, (None, 0, [], [], 0)),
    ([0], 0, (0, 1, [], [0], 0)),
    ([-3, -1], 2, (None, 0, [], [-6, -2], -4)),
    ([1, 2, 2], 2, (1, 2, [1, 2, 2], [2, 4, 4], 5)),
    ([0, 1, 0], 0, (0, 2, [1], [0, 2, 0], 1)),
]
fields = ("first_index", "count", "positives", "doubled", "total")
for values, target, expected in CASES:
    snapshot = values.copy()
    for implementation in (summarize, summarize_builtins):
        actual = implementation(values, target)
        assert tuple(actual[field] for field in fields) == expected
        assert values == snapshot
print("All 6 cases passed for both implementations.")
```

Expected final line:

```text
All 6 cases passed for both implementations.
```

The expected values are hand-derived, not generated by the implementation under test. Assertions are appropriate in this learning test script; do not use them as production input validation, and run without `-O`, which can remove assertions. An equality check against a shallow snapshot is sufficient here because all items are immutable integers.

### 9.6 Deliberate failure and remediation

Change only `if first is None:` to `if not first:` in a scratch copy, predict which tests fail, and run the same tests. Restore the original line and rerun. The incorrect expression treats index zero like absence. Record the failing case, expected and actual result, diagnosis and corrected outcome. Do not change the test expectations to accommodate the bug. A second useful drill is to move `total = 0` inside the loop; explain why this loses the processed prefix.

**Lab acceptance:** both implementations match all six expected results; input remains unchanged; explain each invariant and the empty policy; observe a genuine negative test failure and recovery; manually change one assumption (e.g. select nonnegative values) and design a new test before modifying code. That variation is independent work, not solved here.

## 10. Guided lab B — ETL-style order processing

**Difficulty:** Intermediate. **Purpose:** Connect the patterns to business records. ETL means extract, transform, load. Here extraction is simulated by a small in-memory list, transformation by filter/map/aggregate and loading by printing a summary. No actual external system or customer data is used.

**Contract:** Input is a list of dictionaries, each with `id` (string), `status` (`paid` or `pending`), and `amount_paise` (nonnegative plain integer). Each row counts as one order for this exercise; uniqueness is assumed, and resolving duplicate IDs belongs to the next lesson. Select paid orders, transform to fresh amount records, then summarize. Keep the input unchanged. Empty paid collection means count and total zero. Reject invalid rows before producing a report; the lesson demonstrates explicit status, amount and field checks for dictionaries. No network, files, payment activity or credentials are required.

Pseudocode: validate each row → collect paid rows as new records → sum selected amounts → return count, records and total. Validation is performed even for pending records so invalid input is not silently filtered out.

```python
# example: order_pipeline

def paid_order_report(orders):
    selected = []
    for order in orders:
        if not isinstance(order, dict):
            return None
        order_id = order.get("id")
        status = order.get("status")
        amount = order.get("amount_paise")
        if not isinstance(order_id, str) or not order_id.strip():
            return None
        if status not in ("paid", "pending"):
            return None
        if type(amount) is not int or amount < 0:
            return None
        if status == "paid":
            selected.append({"id": order_id, "amount_paise": amount})

    total = 0
    for record in selected:
        total += record["amount_paise"]
    return {"count": len(selected), "total_paise": total, "records": selected}

orders = [
    {"id": "A1", "status": "paid", "amount_paise": 12500},
    {"id": "A2", "status": "pending", "amount_paise": 7000},
    {"id": "A3", "status": "paid", "amount_paise": 2500},
]
print(paid_order_report(orders))
print(paid_order_report([]))
print(paid_order_report([{"id": "A4", "status": "paid", "amount_paise": True}]))
```

Expected output:

```text
{'count': 2, 'total_paise': 15000, 'records': [{'id': 'A1', 'amount_paise': 12500}, {'id': 'A3', 'amount_paise': 2500}]}
{'count': 0, 'total_paise': 0, 'records': []}
None
```

The accepted amounts are 12500 + 2500 = 15000 paise (₹150). The pending amount is not included. The exact type check is intentional for this contract because `bool` is a subclass of `int`. Returning `None` denotes invalid input; a legitimate empty report is a dictionary, not `None`. This small teaching example does not provide detailed validation errors, enforce ID uniqueness or cap field lengths; a real boundary requires these and a size budget. The outer argument is assumed to be a finite list; do not treat this as a universal validator.

### 10.1 Lab tests and acceptance

```python
# example: order_tests (requires order_pipeline)
from copy import deepcopy

snapshot = deepcopy(orders)
report = paid_order_report(orders)
assert report == {
    "count": 2,
    "total_paise": 15000,
    "records": [{"id": "A1", "amount_paise": 12500},
                {"id": "A3", "amount_paise": 2500}],
}
assert orders == snapshot
report["records"][0]["amount_paise"] = 1
assert orders == snapshot
assert paid_order_report([]) == {"count": 0, "total_paise": 0, "records": []}
assert paid_order_report([{"id": "Z", "status": "paid", "amount_paise": 0}]) == {
    "count": 1, "total_paise": 0, "records": [{"id": "Z", "amount_paise": 0}]
}
assert paid_order_report([{"id": "Z", "status": "pending", "amount_paise": 2}]) == {
    "count": 0, "total_paise": 0, "records": []
}
for bad_row in (
    None,
    {"id": "Z", "status": "paid"},
    {"id": "Z", "status": "paid", "amount_paise": -1},
    {"id": "Z", "status": "paid", "amount_paise": True},
    {"id": "Z", "status": "pending", "amount_paise": "100"},
    {"id": "Z", "status": "unknown", "amount_paise": 1},
    {"id": " ", "status": "paid", "amount_paise": 1},
):
    assert paid_order_report([orders[0], bad_row]) is None
print("Order report checks passed.")
```

Expected final line:

```text
Order report checks passed.
```

**Deliverable:** scratch implementation, trace of all three rows, test output, one additional independently designed invalid case, and explanation of why the caller receives no partial report on invalid input. **Acceptance:** exact totals and count; fresh output dictionaries; zero distinct from missing; invalid rows rejected; input preserved. Hints for independent variation: add a minimum paid-amount threshold, clarify whether the boundary is inclusive, then design cases at threshold −1, threshold and threshold +1 before coding. Do not change the original report contract without documenting the new assumption.

## 11. Selecting iteration strategies and reasoning about resource cost

Let `n` be input length and `k` be the number selected. Assume constant-cost comparisons, predicates and arithmetic on bounded-size values, and ordinary amortized list append. Auxiliary space means working memory excluding input and, when stated, output. This is an introductory cost model, not a universal bound for arbitrary Python objects.

| Operation | Visits in typical explicit loop | Worst-case time | Extra working space | Output size |
|---|---|---|---|---|
| First match | 0 to n | O(n) | O(1) | O(1) |
| Exact count | n | O(n) | O(1) | O(1) |
| Filter to list | n | O(n) | O(1) excluding output | O(k) |
| Map to list | n | O(n) | O(1) excluding output | O(n) |
| Scalar sum | n | O(n) | O(1) | O(1) |
| Combined summary | n | O(n) | O(1) excluding output | O(n + k) = O(n) |

`O(n)` means growth is bounded above by a constant multiple of input size for sufficiently large inputs under the model. `O(1)` means bounded independently of input length. First-match best case for a nonempty list is O(1); empty input also needs only constant setup. For scalar accumulators, Python integer storage and operation cost grow with magnitude, so the bounded-value model matters. For a list length of 1,000, a full single pass visits 1,000 items; five full passes visit 5,000. Both have linear growth; actual wall-clock time depends on operation cost and implementation. This is an analytical comparison, not a benchmark.

| Requirement | Strategy |
|---|---|
| Need only existence | `in` or `any`, or stop at first match |
| Need exact count or sum | Full scan; maintain a scalar accumulator |
| Need all matches for reuse | Materialize output list |
| Need only a final summary from selected values | Process lazily or update scalars directly, avoiding an output list |
| Need several results from the same list | Consider clear separate passes, then combine if justified |
| Need many frequencies | Dictionary or `Counter`; key semantics reviewed next |

Prefer `for value in values` if no index is needed, `enumerate` if an index matters, and explicit loops if multiple states or validations must be handled. Avoid mutating the input during iteration; build a new collection. Use a one-shot iterator only when the consumer knows it cannot restart. Bound real input size; do not materialize unbounded event streams. Streaming, batching, concurrency and advanced algorithms belong to subsequent modules.

## 12. Correctness, debugging and engineering trade-offs

A correct result must satisfy the specified contract, not merely look plausible on one example. Separate boundary validation, transformation and summary responsibilities where that improves testability. A pure transformation is simpler to verify because it has no hidden external effects. Where you intentionally use a mutable object, clarify who owns it.

| Symptom | Likely cause | Diagnostic or fix |
|---|---|---|
| Search misses a later match | Return inside the loop on first mismatch | Trace absent first item followed by a match |
| First index changes from 0 to later match | Truthiness used for absence | Test `is None` |
| Count always 0 or 1 | Counter reset inside loop or early return | Inspect initialization and loop exit |
| Negative values retained | `filter(None, values)` used for positive condition | Write explicit `value > 0` |
| Filter drops zero unexpectedly | Incorrect inclusive/exclusive boundary | Test -1, 0, 1 |
| Mapping crashes before iteration | Callable invoked instead of passed | Pass function name; inspect traceback |
| Second pass unexpectedly empty | Iterator exhausted | Recreate or materialize once |
| Input changes after output edit | Mutable elements aliased | Construct fresh records with an explicit copy policy |
| Empty mean crashes | Division by zero | Specify empty policy before dividing |
| Total unexpectedly inflated | Counted duplicates or wrong input scope | Trace accepted rows; do not silently deduplicate |

Debug systematically: reproduce the smallest failing input; write expected output; inspect the actual output; trace intermediate state; identify the first divergence; change one cause; rerun the failing test and the full suite. Preserve evidence rather than removing failing tests.

### 12.1 Real-world connections

| Field | Representative use |
|---|---|
| Software/backend engineering | Locate a record, select authorized items, summarize request counts. Real authorization must be separately enforced. |
| Data engineering | Select valid rows, transform units, count rejected records and aggregate batch totals. |
| DevOps/SRE | Locate error events, count statuses, summarize latencies; accurate percentiles require additional methods. |
| ML/MLOps | Build simple features, select eligible training records, count labels, summarize evaluation outcomes; preserve train/test separation later. |
| Generative AI and agentic AI | Filter evaluation traces, map structured fields, count tool failures and aggregate usage; never interpret untrusted data as commands. |
| AI infrastructure | Aggregate request counts or token usage, compare cost summaries with underlying records; use explicit units and avoid double-counting. |

These are conceptual applications of the same local operations, not production implementations or claims about measured performance.

## 13. Independent exercises — do not consult solutions first

All exercises use a local scratch workspace, small finite synthetic lists (at most 100 records or values unless otherwise stated) and standard Python. No external dependencies, real customer data or privileged operations. Before each exercise, specify inputs/outputs, derive expected cases, write pseudocode and trace, implement manually, then test. The hints are graduated; read only if needed. Do not use generated code until your independent attempt is recorded. Each exercise requires a `.py` scratch implementation, predicted and actual outputs, at least one boundary test, and a short correctness and complexity explanation. The expected outputs below are contracts, not implementations.

### Exercise 1 — Locate the first threshold breach (beginner)

**Objective/prerequisite:** Search and early termination (sections 3–4). **Input:** list of integers, threshold integer. **Output:** first index with value greater than or equal to threshold, otherwise `None`. Preserve input. Example `[3, 7, 5, 7]`, threshold `7` → `1`; `[7]`, `7` → `0`; `[]`, `7` → `None`; `[3, 5]`, `7` → `None`. Invalid element types are outside the contract; document that assumption. **Design hints:** (1) What is your predicate? (2) You need index and value. (3) Return absence only after traversal. Trace index 0 and exact threshold cases. **Acceptance:** first match rather than last; no unnecessary scan after match; correct absence and zero index; explain worst-case visits. Diagnose any early-return or boundary bug.

### Exercise 2 — Count all categories of signed measurements (beginner)

**Objective/prerequisite:** counters, conditions, invariants (sections 5 and 9). **Input:** integer list. **Output:** dictionary with `positive`, `zero`, `negative` integer counts. Example `[2, -1, 0, 2, -4]` → `{'positive': 2, 'zero': 1, 'negative': 2}`. Empty → all counts zero. Invalid types are outside the contract. **Hints:** initialize three independent counts; classify each item once; use a mutually exclusive branch structure. Derive a trace for all-zero, all-negative and singleton inputs. **Acceptance:** counts sum to input length, duplicates count separately, all values classified exactly once, no mutation; explain constant scalar working state.

### Exercise 3 — Filter and transform temperatures (intermediate)

**Objective/prerequisite:** filter, map, numeric types (sections 6–8). **Input:** finite list of integer Celsius readings. **Output:** Fahrenheit readings for Celsius values at least 0, same order, duplicates kept. Formula: `F = C * 9 / 5 + 32`. Example `[-5, 0, 10, 10]` → `[32.0, 50.0, 50.0]`; `[-5]` and `[]` → `[]`. Restrict inputs to integers between -100 and 100 for this exercise; reject an out-of-range input using an explicitly documented failure result; do not partially return transformed data. **Hints:** separate eligibility and transformation; consider validation before filtering; compare an explicit loop and built-ins after the manual solution. Use `math.isclose` if your additional test values require approximate float comparison. **Acceptance:** inclusive zero, retained duplicates, valid conversion, invalid range distinguished from empty, input unchanged, explain output memory.

### Exercise 4 — Debug a flawed summary (intermediate)

**Objective/prerequisite:** code review and trace-based debugging (sections 8–12). **Input:** finite integer list. **Contract:** total of all positive items, zero when none. Inspect the intentionally defective code without executing it first.

```python
# exercise: intentionally incorrect, repair independently

def positive_total(values):
    total = 0
    for value in values:
        if value > 0:
            total = value
    return total
```

Expected `[2, -1, 4, 2]` → `8`; `[]` → `0`; `[-4, 0]` → `0`; `[2]` → `2`. Invalid element types are outside scope. **Hints:** (1) compare the state after the second positive; (2) does assignment retain the processed prefix? Do not edit the expected result. **Acceptance:** record original failure and root cause, correct it, demonstrate all four cases pass, add a distinct hidden-until-after-implementation case, and explain why an all-negative test alone cannot detect the defect.

### Exercise 5 — Integrated mini-project: batch prediction summary (intermediate challenge)

**Objective/prerequisite:** all five operations, validation and independent testing. **Scenario:** an ML engineer examines a synthetic batch of binary model predictions without any ML library. Each input dictionary contains `id` (nonempty string), `prediction` (plain integer 0 or 1), and `actual` (plain integer 0 or 1). IDs are assumed unique for the exercise; do not implement deduplication yet. Invalid rows must cause a documented failure result rather than being silently skipped. Limit to 100 rows, reject oversize inputs before processing. No actual inference is performed.

**Required output:** dictionary containing `first_error_index` (zero-based or `None`), `error_count`, `error_ids` in order, `agreement_flags` (1 for correct, 0 for incorrect for each row), and `accuracy` (correct count divided by row count, or `None` if empty). Example:

| ID | Prediction | Actual |
|---|---:|---:|
| P1 | 1 | 1 |
| P2 | 0 | 1 |
| P3 | 1 | 0 |
| P4 | 0 | 0 |

Expected: first error index `1`, error count `2`, error IDs `['P2', 'P3']`, flags `[1, 0, 0, 1]`, accuracy `0.5`. Empty gives no first error, zero errors, empty lists and `None` accuracy. Add cases for error at index zero, no errors, all errors, malformed rows, and boolean predictions. **Design hints:** identify the mismatch predicate; maintain first position and count separately; create flags from agreement; do not divide by zero. Draw a flowchart and choose one-pass or multi-pass design, justify your decision. **Acceptance:** outputs match expected cases, reject malformed/oversize batch, input unchanged, flags sum equals correct count, count plus correct count equals input length; defend empty policy and output memory. Deliver your requirement statement, trace, implementation, independent tests, bug log and a short no-AI explanation. This is a small lesson exercise, not a new roadmap project or a complete ML evaluation system.

## 14. Safe execution and reproducible learning evidence

Use a fresh directory you own, an installed Python 3.12 interpreter or compatible supported Python 3 interpreter, and a plain text editor. Run `python --version` (or `python3 --version` if that is the configured executable); on Windows the installed launcher may also support `py -3.12 --version`. Use the same interpreter to run `python collection_lab.py` or the corresponding command. Do not use optimized mode for assertion-based checks. No package installation, network access, secrets or administrative permissions are necessary. If Python is unavailable, revisit the interpreter setup lesson rather than running unfamiliar installation commands. Keep synthetic fixtures small. Delete only scratch files you created, using your editor or file manager if cleanup is necessary.

For each lab, retain this evidence in your existing progress/evidence system (not additional files in the approved tree):

| Evidence item | Your record |
|---|---|
| Interpreter version, OS, working directory | |
| Input contract and assumptions | |
| Hand-calculated expected outputs and trace | |
| Exact run command and actual outputs | |
| Normal, boundary, invalid cases and results | |
| Deliberate defect, observed failure and restored result | |
| Independent variation and rationale | |
| AI assistance used, if any, and verification performed | |
| Unresolved issues and next remediation | |

Use redacted, synthetic data only. An expected output is not evidence that execution occurred. Record observed output yourself, including any deviation. Do not claim performance results without a measurement protocol and data. A passing test suite demonstrates only the tested behavior.

### 14.1 AI-assisted verification and independent skill retention

Write your own contract and expected cases before asking AI for review. If an assistant suggests a solution, inspect each line, verify API behavior, compare actual results against your prewritten oracle, preserve original tests and run a new independently designed case. Reject suggestions that remove tests, silently change the empty policy, use truthiness for index absence or mutate inputs. Independently reimplement one operation without AI and explain its invariant. Do not paste private inputs or grant an agent shell/network privileges for this lesson. AI-generated code is not completion evidence by itself.

## 15. Knowledge assessment and mastery gate

Answer the following without running code initially:

1. Why is `list.index` different from `in`? What happens when the target is absent?
2. Why does a first-index search need a distinct absence marker instead of relying on truthiness?
3. Why does an exact count usually require a full traversal even after a match is found?
4. What is the distinction between mapping and filtering? How does each affect cardinality?
5. What happens when an already exhausted `map` iterator is converted to a list?
6. Why do the empty sum and empty mean use different results?
7. Explain the invariant for a running count and sum, including initialization and termination.
8. Why can appending a mutable input record create an aliasing bug?
9. Is a single traversal guaranteed to be faster than several built-in operations? Explain.
10. How would you test whether a report counts zero values correctly and avoids duplicate loss?

Suggested self-assessment (local to this lesson; does not replace the official module gate): score each area 0 (cannot demonstrate), 1 (with help), 2 (independent): terminology and operation choice; tracing and invariants; explicit-loop implementation; built-in comparison; boundary and invalid-input testing; debugging and recovery; input ownership and resource reasoning; independent explanation. Target at least 14/16 with no zero, and independently pass the guided cases, defect recovery and exercises 1–5. Any failure in correctness, input preservation, or independent implementation requires remediation regardless of score. Reattempt failed work with fresh synthetic data. Do not treat a score as mastery without evidence.

## 16. Summary and handoff

Search locates; count measures frequency; filter selects; map transforms; aggregate summarizes. An explicit contract determines which pattern and state are appropriate. Early termination is valuable only when the remaining input cannot change the required result. Build predictable functions, write expected cases first, preserve input ownership and distinguish absent, empty and zero results. Use built-ins where they communicate intent, and explicit loops when state or validation needs careful control.

Next lesson: `02-grouping-deduplication-and-sorting.md` in the same subcategory. It will extend these patterns to keyed groups, duplicate conflicts and deterministic output ordering. Proceed after you can demonstrate this lesson's mastery requirements and the curriculum file sequence permits it.
