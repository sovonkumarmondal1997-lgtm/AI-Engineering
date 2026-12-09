# Common Collection Bugs and Readability Review

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Subcategory:** `SC03-Comprehensions-Sorting-and-Readability/`  
**Category position:** 302/309 · **Module position:** 09/16  
**Study baseline:** Python 3.12 language semantics, standard library only. Suggested study duration: 4–6 hours, excluding remediation.

## 1. Purpose and learning outcomes

A collection-processing program can finish successfully and still produce an incorrect result. An expense report can silently omit an entry; a data pipeline can count a retransmitted order twice; an ML evaluation can lose examples with a score of zero. These failures are particularly dangerous because a plausible output is easy to mistake for a correct output.

This lesson consolidates the collection, iteration, function, sorting and complexity skills you have already developed. Instead of introducing another large set of APIs, it teaches you to recognize faulty assumptions, reproduce failures, reason about object state, make a narrowly scoped correction, and verify that the corrected program satisfies a documented contract.

By the end you should independently be able to:

- Identify indexing, iteration, mutation, aliasing, missing-key, identity, ordering and data-structure selection defects.
- Predict the state of a list when an element is removed during traversal, and explain why a filtered copy avoids skipped occurrences.
- Distinguish a new outer collection from an independent copy of its nested mutable contents.
- Preserve legitimate duplicate occurrences while identifying duplicate business identities and conflicting payloads.
- Separate required fields from optional fields, and missing values from legitimate false-valued data.
- Use deterministic ordering only when the consumer requires it; define a deliberate tie policy.
- Simplify complex transformations while retaining error handling, validation and output contracts.
- Design counterexamples, regression tests, invariants and independent expected-result checks.
- Review handwritten or AI-generated code and defend a change without AI assistance.

The lesson prepares you for parsing, the module's order-record project, and later Python engineering and DSA study. Advanced exception design, automated testing frameworks, concurrency, transactional persistence and distributed deduplication are not taught here.

## 2. Prerequisites and learning procedure

Revise Modules 02–04: list indexing and slicing, dictionary access, set membership, references and mutability, equality versus identity, loop execution, conditions, function arguments and return values. Revisit Module 05 lessons on selection and aggregation, grouping, deduplication, Big O, data structures, comprehensions, sorting and nested comprehensions.

Entry diagnostic (answer before coding):

1. What is the last valid nonnegative index of a three-element list? What about an empty list?
2. Does `copy = original` create a new list?
3. Can a dictionary store two distinct values under the same equal key at once?
4. If two records have equal sorting keys, does stable sorting invent a deterministic tie-breaker?
5. Why is a zero amount different from an absent amount?

Answers: 2 and no valid index; no; no; no; zero is a present numeric value whereas absence is a schema condition. If any answer is unclear, revisit the relevant earlier lesson before beginning the labs.

Use a disposable local directory, no external packages, no network and only synthetic records. Check `python --version`. Save each Python example in a separate script and run it without optimization flags (the verification assertions require ordinary assertion-enabled execution). Every Python block in this lesson is self-contained. Some deliberately demonstrate incorrect behavior; their output is labeled and should not be interpreted as desired behavior. For each example predict the result on paper, trace changes, run it, compare exact output, explain the cause, and modify one input independently. Record the exact command and interpreter version.

## 3. A practical model of defects and contracts

A **contract** specifies valid inputs, required outputs, allowed side effects and failure behavior. A **precondition** must be true before an operation; a **postcondition** must hold when it returns successfully. An **invariant** remains true at a specified point of repeated execution. A **defect** is a violation of a requirement, not simply a style preference. A **counterexample** is an input showing that a claim is false. A **regression test** records expected behavior so that a previously fixed defect is detected if reintroduced. A **test oracle** is the independent basis for an expected result.

For a filtering function that accepts a list of integers and returns the nonnegative occurrences, the contract might be:

- Retain every occurrence whose value is at least zero; discard every negative occurrence.
- Preserve input order and duplicate occurrences.
- Return a new outer list, even if no entries are removed.
- Never mutate the input list.
- For this introductory function, assume a list of integers; input schema checks belong at a separate boundary.

A list `[0, -2, 0, 3]` must become `[0, 0, 3]`. A set `{0, 3}` is not an acceptable replacement because it loses multiplicity. A function that returns `[0, 0, 3]` but modifies the original list also violates the contract. Notice that a successful result has multiple dimensions: values, multiplicity, order, identity and side effects.

Distinguish these failure classes:

| Failure | Example | Detection |
|---|---|---|
| Syntax error | Invalid bracket placement | Interpreter/parser |
| Runtime error | Index outside sequence | Exception and traceback |
| Logical error | Consecutive invalid items skipped | Counterexample with adjacent invalid items |
| Contract error | New list expected but input modified | Snapshot and identity checks |
| Resource problem | Repeated scans over a growing list | Count operations and inspect input bounds |
| Readability problem | Unclear combined filter and normalization | Explain code, identify hidden policy, simplify |

A runtime error can be the correct behavior when invalid input must be rejected. Do not remove an exception merely to make a program look successful. Conversely, the absence of an exception is not proof of correctness.

### Debugging workflow

```text
Write expected behavior and smallest counterexample
    -> reproduce and capture actual result
    -> isolate the failing statement or state transition
    -> explain why it violates the contract
    -> write a regression check that fails on the defective code
    -> make the smallest correct change
    -> rerun normal, boundary and negative cases
    -> review input preservation, cost and readability
    -> record evidence and residual limitations
```

Debugging is an investigation. Refactoring is improving structure while preserving intended observable behavior. A bug fix changes behavior that was incorrect; distinguish these changes in your notes. A test that merely repeats the same implementation is weak evidence. Derive expected values from the requirement, a hand trace or an independently written small oracle.

## 4. Incorrect indexing and mismatched sequences

Python sequence indices begin at zero. For length n, the valid nonnegative positions are 0 through n−1. Negative indices address elements relative to the end; `-1` selects the last element only when one exists. A slice clamps many out-of-range bounds, but direct indexing can raise `IndexError`.

### Example 1 — Off-by-one and negative-index confusion

```python
items = [10, 20, 30]
print(items[0], items[-1])
print(items[:99])
try:
    print(items[len(items)])
except IndexError:
    print("invalid index")
print(list(range(len(items))))
print(list(enumerate(items)))
```

Expected stdout:
```text
10 30
[10, 20, 30]
invalid index
[0, 1, 2]
[(0, 10), (1, 20), (2, 30)]
```

The expression `len(items)` is 3, but position 3 does not exist. Prefer `for value in items` when no index is required and `enumerate(items)` when a position is needed for reporting. A loop that uses `range(1, len(items))` is appropriate only when intentionally skipping index zero. Test an empty list and a singleton before claiming a loop covers all entries.

### Example 2 — Positional pairing and silent truncation

```python
ids = ["E1", "E2", "E3"]
scores = [80, 90]
print(list(zip(ids, scores)))
try:
    list(zip(ids, scores, strict=True))
except ValueError:
    print("length mismatch rejected")
```

Expected stdout:
```text
[('E1', 80), ('E2', 90)]
length mismatch rejected
```

Plain `zip` ends at the shortest input. This may be correct when truncation is desired, but can silently omit an evaluation example. `strict=True` (available since Python 3.10) detects unequal lengths as the iterator is consumed; merely constructing the iterator does not validate the full input. For in-memory lists, checking lengths before pairing can fail before any processing. Equal lengths alone do not prove alignment: two sequences can have different order. If pairing records by identity is necessary, validate identities and use a lookup rather than assuming positions agree.

## 5. Mutation during iteration: the central debugging case

Mutation changes an existing object. A list iterator tracks a position in the list. Removing an item shifts subsequent references to lower indices; the iterator's next position does not automatically compensate. This is why the bug appears with consecutive matching items.

### Example 3 — Reproduce, trace and fix the skipped-element defect

```python
def remove_negatives_bad(values):
    for value in values:
        if value < 0:
            values.remove(value)
    return values


def retain_nonnegative(values):
    return [value for value in values if value >= 0]


original = [-1, -2, 0, 3, -4, -5]
bad_input = original.copy()
print(remove_negatives_bad(bad_input))
print(retain_nonnegative(original))
print(original)
```

Expected stdout (first line intentionally defective):
```text
[-2, 0, 3, -5]
[0, 3]
[-1, -2, 0, 3, -4, -5]
```

Trace the faulty execution:

| Iterator index before read | Value read | List after body | Next index |
|---:|---:|---|---:|
| 0 | −1 | `[-2, 0, 3, -4, -5]` | 1 |
| 1 | 0 | unchanged | 2 |
| 2 | 3 | unchanged | 3 |
| 3 | −4 | `[-2, 0, 3, -5]` | 4 |
| 4 | no element | iteration ends | — |

`-2` shifted into index zero when `-1` was removed. The iterator continued at index one. The same pattern skipped `-5`. A test with only one negative value at the end might not expose this problem. A test with `[-1, -1]` exposes it even when values repeat. `remove(value)` removes the first equal value, not necessarily a particular occurrence identified by its index.

The corrected implementation reads every occurrence without changing the source. Its invariant after processing the first i input occurrences is that the output contains precisely the nonnegative occurrences of that prefix, in their original order. Initially the output is empty. Every next value either extends the output once or leaves it unchanged. After n visits the invariant implies the desired postcondition. It terminates for a finite list.

### Example 4 — Dictionary mutation and snapshot-based removal

```python
statuses = {"A": "expired", "B": "active", "C": "expired"}
try:
    bad = statuses.copy()
    for key in bad:
        if bad[key] == "expired":
            del bad[key]
except RuntimeError:
    print("dictionary changed during iteration")

active = {key: value for key, value in statuses.items()
          if value == "active"}
owned = statuses.copy()
for key in list(owned):
    if owned[key] == "expired":
        del owned[key]
print(active)
print(owned)
print(statuses)
```

Expected stdout:
```text
dictionary changed during iteration
{'B': 'active'}
{'B': 'active'}
{'A': 'expired', 'B': 'active', 'C': 'expired'}
```

The first block illustrates a size-change exception for this input; do not assume every possible mutation will raise immediately. Dictionary views reflect the underlying mapping, and changing its keys during traversal can fail or skip entries. The same general rule applies to modifying a set during iteration. Construct a new collection when the API promises preservation. When the API intentionally updates an owned collection, iterate over a snapshot of the keys and make that ownership contract explicit. Snapshotting the keys does not isolate nested values.

For a list, a reverse index deletion loop can be correct if you own the list and only delete the current index; already processed higher indices do not affect lower positions. However, repeated middle deletions can be costly. If external aliases must observe changes and the contract permits it, `values[:] = [v for v in values if v >= 0]` updates the same outer list after constructing a replacement. This differs from `values = ...`, which rebinds a local name. Do not choose either in-place approach for an input-preserving function.

## 6. Aliasing, shallow copies and shared mutable defaults

An object can have multiple references. Assignment creates a binding, not an automatic copy. A shallow copy creates a new outer container but retains references to nested objects. A deep copy recursively copies supported components, using memoization to handle repeated references and cycles. Deep copying is not a universal solution: it may be expensive, preserve internal sharing, copy data intended to be shared, or encounter objects with custom copying behavior.

### Example 5 — A new list does not necessarily mean independent records

```python
from copy import deepcopy

original = [{"tags": ["review"]}]
alias = original
shallow = original.copy()
independent = deepcopy(original)
shallow[0]["tags"].append("urgent")
print(alias is original, shallow is original)
print(shallow[0] is original[0])
print(original)
print(independent)
```

Expected stdout:
```text
True False
True
[{'tags': ['review', 'urgent']}]
[{'tags': ['review']}]
```

Object-reference diagram:

```text
original ----> list A ---+
 alias -------^          +---> dict X ---> tags list T
 shallow ----> list B ---+
 independent -> list C -----> dict Y ---> tags list U
```

The shallow list is independent only at its outer level. Mutating dict X or list T is visible through both A and B. With immutable integers and strings, sharing elements is usually fine. When a downstream component must edit nested values, explicitly construct the required independent fields or use a justified copy strategy. Copying the entire graph for every operation may waste memory. Avoid claiming full immutability just because a function uses `sorted()` or a comprehension.

### Example 6 — Repeated references and dictionary bucket construction

```python
bad_rows = [[]] * 3
bad_rows[0].append("x")
print(bad_rows)

good_rows = [[] for _ in range(3)]
good_rows[0].append("x")
print(good_rows)

bad_groups = dict.fromkeys(["A", "B"], [])
bad_groups["A"].append(7)
print(bad_groups)

good_groups = {key: [] for key in ("A", "B")}
good_groups["A"].append(7)
print(good_groups)
```

Expected stdout:
```text
[['x'], ['x'], ['x']]
[['x'], [], []]
{'A': [7], 'B': [7]}
{'A': [7], 'B': []}
```

List repetition repeats references. `dict.fromkeys` uses one supplied value for all keys. Here we require one independently allocated mutable list per bucket, so the comprehension constructs a separate list at each evaluation. For a dynamic grouping problem, a fresh empty list at the point a key first appears is also appropriate.

### Example 7 — Mutable function defaults persist across calls

```python
def bad_add(value, bucket=[]):
    bucket.append(value)
    return bucket


def good_add(value, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(value)
    return bucket


print(bad_add("A"))
print(bad_add("B"))
print(good_add("A"))
print(good_add("B"))
```

Expected stdout:
```text
['A']
['A', 'B']
['A']
['B']
```

Default expressions are evaluated when the function definition is executed, not on each invocation. The sentinel `None` permits a new list per omitted argument. This corrected function still mutates a caller-supplied bucket intentionally; if the function contract prohibits that, copy it or build a new result. The important question is ownership, not whether a particular idiom looks familiar.

## 7. Missing keys, false values and schema mistakes

A dictionary key can be absent, present with `None`, or present with a valid false-valued object such as `0`, `False` or `""`. These states are not interchangeable. `row[key]` raises `KeyError` for absence; `row.get(key)` returns `None` by default for absence, so it cannot distinguish absence from present `None` without a separate membership check or a distinct sentinel. A default should represent a deliberate business rule, not conceal corrupted data.

### Example 8 — Missing versus zero

```python
rows = [{"amount": 0}, {}, {"amount": None}, {"amount": 5}]
for row in rows:
    if "amount" not in row:
        print("missing")
    elif type(row["amount"]) is not int:
        print("invalid")
    else:
        print("valid", row["amount"])
print([row.get("amount") or -1 for row in rows])
```

Expected stdout (last line deliberately demonstrates a faulty fallback):
```text
valid 0
missing
invalid
valid 5
[-1, -1, -1, 5]
```

The `or` operator returns its right operand whenever its left operand is false-valued. This rewrites a legitimate zero to −1. The exact-type check is intentional for a numeric schema that accepts only ordinary integers; `isinstance(True, int)` is true because `bool` subclasses `int`. In other applications accepting subclasses can be appropriate. Do not silently convert strings, booleans or missing values into numeric data unless the contract explicitly defines the conversion and failure behavior.

A safe boundary procedure: check container type; check required fields; check each field's type and range; validate identities; only then apply business filters or aggregation. If an invalid record is filtered out before validation, data-quality violations can disappear from evidence. Decide whether the whole batch should fail or individual records should be quarantined; neither should be silently discarded. Full error-taxonomy and schema-library design belong to later modules.

## 8. Deduplication, equality and data structure selection

Occurrence means one position in an input sequence. Identity means the domain's definition of which occurrences describe the same business entity. Two orders with equal amounts are not necessarily the same order. Two occurrences with the same order ID but different amounts are not automatically equivalent retransmissions. A set of order IDs is useful for membership but does not retain the prior payload for conflict comparison. A dictionary keyed by ID retains that payload, but an unguarded assignment overwrites it.

### Example 9 — Detecting duplicate payload conflicts

```python
rows = [("A", 100), ("B", 100), ("A", 120)]
print(dict(rows))
print(len({amount for _, amount in rows}))
seen = {}
for order_id, amount in rows:
    if order_id in seen and seen[order_id] != amount:
        print("conflict", order_id)
        break
    seen[order_id] = amount
```

Expected stdout (first two lines demonstrate inappropriate policies):
```text
{'A': 120, 'B': 100}
2
conflict A
```

The first mapping silently loses A's earlier amount. The number of distinct amounts is two but is not the number of distinct orders by a valid data contract. A conflict must be handled explicitly. First-wins, last-wins, reject and version-aware reconciliation are different policies. Never choose based solely on which container is easiest to construct. For this lesson's later lab, identical retransmissions are counted and ignored, while conflicting payloads reject the entire batch.

When uniqueness and encounter order are required for ordinary hashable values, maintain a set of seen values and a list of first occurrences. A dictionary can also preserve encounter order of distinct keys (language guarantee since 3.7). Sets have no contractual encounter order; do not make an output expectation depend on their printed order. Equality and hashing also matter: `1`, `True` and `1.0` compare equal and can collapse into the same set entry or mapping key. Strict typed identity rules prevent unintended merging.

### Example 10 — Membership, ordering and multiplicity

```python
from collections import deque

values = ["B", "A", "B", "C", "A"]
seen = set()
unique = []
for value in values:
    if value not in seen:
        seen.add(value)
        unique.append(value)
print(unique)
print(sorted(seen))
print(len({1, True, 1.0}))
queue = deque(values)
print(queue.popleft(), queue.popleft())
```

Expected stdout:
```text
['B', 'A', 'C']
['A', 'B', 'C']
1
B A
```

These are three distinct requirements: first occurrence order, sorted unique reporting, and FIFO removal. Lists preserve order and duplicates; sets supply membership; dictionaries associate keys and payloads; deques provide efficient endpoint removal. Replacing a list with a set solely to optimize lookups may violate the report's ordering or multiplicity requirements. Combining a sequence with a membership index requires maintaining both consistently. A deque is useful for an in-memory FIFO queue, not a guarantee of durable or exactly-once delivery.

## 9. Sorting and iterator contract defects

### Example 11 — In-place sort, mixed values and ties

```python
scores = [90, 20, 50]
result = scores.sort()
print(result, scores)
try:
    sorted([10, "2", None])
except TypeError:
    print("mixed ordering rejected")
records = [("B", 90), ("A", 90), ("C", 10)]
print(sorted(records, key=lambda row: row[1], reverse=True))
print(sorted(records, key=lambda row: (-row[1], row[0])))
```

Expected stdout:
```text
None [20, 50, 90]
mixed ordering rejected
[('B', 90), ('A', 90), ('C', 10)]
[('A', 90), ('B', 90), ('C', 10)]
```

`list.sort()` changes the same list and returns `None`. Do not assign its result as a new list. `sorted()` returns a new list but shares element references. Mixed incompatible values cannot be made meaningful merely by `key=str`: lexicographic order of strings can place `"10"` before `"2"`, which violates numeric ranking. Validate and normalize according to the business contract before sorting. Stable sorting preserves relative order of equal keys, not a canonical order independent of input arrival. A unique tie-breaker is needed if the consumer requires the latter. Do not rely on arbitrary set traversal as an input order. Float NaN also requires a defined policy because ordinary comparisons do not establish a total ordering over it; this lesson's integer datasets avoid that issue.

### Example 12 — Exhausted iterators and misleading repeated measurements

```python
scores = (score for score in [0, 80, 90] if score >= 0)
print(sum(scores))
print(list(scores))
values = [0, 80, 90]
print(sum(values), len(values))
```

Expected stdout:
```text
170
[]
170 3
```

An iterator is consumed by iteration, including `sum`, `list` or a prior debugging print that materializes it. A reusable list can be iterated repeatedly. If two consumers need the same one-shot input, design one-pass processing, regenerate it from a repeatable source, or materialize it once within a resource budget. The right choice depends on the contract and input size. A generator reduces result allocation only when downstream consumption avoids collecting all elements again.

## 10. Readability, complexity and review criteria

Readable code makes the business rule, data ownership and failure paths obvious. Short code is not necessarily readable code. A complex comprehension that simultaneously parses, normalizes, filters, logs, deduplicates and mutates a collection is difficult to test in isolation. Prefer named helpers when they describe a domain rule. Use explicit loops when a failure needs its row number, when maintaining state or when the operation has side effects.

Review the following pseudocode (not a runnable Python program):

```text
result = a mapping made from every qualifying record
    with ID transformed in-place and value parsed inside the condition
    while catching every failure and returning an empty mapping
```

Questions: Does an ID normalization collision become a duplicate? Are malformed records skipped? Is the original record changed? Is the empty result a valid no-match result or a failure? Is a required value parsed twice? Does a repeated ID overwrite an earlier record? Rather than compressing this further, separate validation and normalization, identity resolution, selection and projection, and ordering/reporting. Name each stage and define its output. Do not create abstractions only to satisfy an imagined future requirement.

Use a code review comment that states the requirement, counterexample, impact and requested change. For example: "Filtering must preserve zero and not mutate the input. With `[-1, -1, 0]`, this loop leaves one invalid value. Build a new result and add a regression test for adjacent negatives plus an input snapshot check." This is actionable. "Use a comprehension because it is more Pythonic" is not enough.

### Cost reasoning

Let n be the input occurrences, k retained occurrences, u distinct identities, g distinct groups. Assume bounded-size scalar values, ordinary list behavior and expected-cost hashing; do not interpret these as universal runtime or byte guarantees.

| Operation | Modeled time | Additional storage |
|---|---|---|
| Filter into a new list | Θ(n + 1) | Θ(k + 1) result slots; O(1) other state |
| Repeated middle/front deletions | O(n²) worst case | O(1) loop state if no snapshot |
| Repeated membership scans of a growing list | O(n²) worst case | O(u) retained entries if storing unique values |
| Set-backed first-occurrence selection | Expected O(n + 1) | O(u) membership state and O(u) result |
| Dictionary-backed identity check | Expected O(n + 1) | O(u) stored keys/payloads |
| Sort g group keys for output | O(g log g) worst case for g ≥ 2 | O(g) additional workspace/output references |

For a front-deletion example, n−1 references may shift after removing the first item, n−2 after removing the second, and so on. The total modeled shifts are n(n−1)/2. With 100 items, that is 4,950 shifts, not a measured execution time. `remove` may also scan for the first equal item. Filtering once reads 100 occurrences and writes at most 100 output references. It may allocate more outer storage but avoids the repeated-shift pattern. A shallow list copy needs Θ(n + 1) slots for references; deep copy cost depends on the reachable object graph and custom copy behavior. Sorting and hash operations may have additional key extraction, comparison or collision costs.

Review resource constraints before trying to optimize. Define limits for bounded exercises, and test both normal and maximum admitted input. Never infer production throughput from small local examples. A simple correct solution with clear evidence is preferable to a faster-looking but incorrect one.

## 11. Guided lab 1 — Fix a destructive list filter

**Objective:** Reproduce the skipped-element bug, design a correct replacement, and preserve original data. Use the contract in §3. Do not use AI during your first implementation.

### 11.1 Derive the expected result

Take the minimal counterexample `[-1, -1]`. After deleting the first item, the second shifts into position zero. The next index is one, which is outside the shortened list. The faulty output is `[-1]`; the expected output is `[]`. This isolates a single defect without requiring a large dataset.

Write pseudocode for a new list:

```text
start an empty result
for each occurrence in input, in encounter order:
    if value is nonnegative:
        append value to result
return result
```

The condition includes zero. It does not deduplicate. No statement writes to input. The result is a fresh list even when there are no retained items. Under the precondition of a finite list of ordinary integers, the loop visits every input occurrence exactly once.

### 11.2 Test before changing implementation

| Case | Input | Expected result | Purpose |
|---|---|---|---|
| F1 | `[]` | `[]` | Empty input |
| F2 | `[-1, -1]` | `[]` | Adjacent invalid duplicates |
| F3 | `[0, -1, 0, 2]` | `[0, 0, 2]` | Zero, order and multiplicity |
| F4 | `[2, 2]` | `[2, 2]` | No removal, new outer list |
| F5 | `[-3, 1, -2, -4, 2]` | `[1, 2]` | Mixed run lengths |
| F6 | `[-1]` | `[]` | Singleton rejection |

For every case also verify `input == original_snapshot` and `result is not input`. An equality assertion alone will not catch the return of the unchanged original list in F4. A `set` comparison will not catch duplicate loss or reordering. Use exact list equality.

### Example 13 — Independent regression checks

```python
def retain_nonnegative_loop(values):
    result = []
    for value in values:
        if value >= 0:
            result.append(value)
    return result


def retain_nonnegative(values):
    return [value for value in values if value >= 0]


def remove_negatives_bad(values):
    for value in values:
        if value < 0:
            values.remove(value)
    return values


def check_filter(fn):
    cases = [([], []), ([-1, -1], []), ([0, -1, 0, 2], [0, 0, 2]),
             ([2, 2], [2, 2]), ([-3, 1, -2, -4, 2], [1, 2]),
             ([-1], [])]
    for values, expected in cases:
        original = values.copy()
        actual = fn(values)
        assert actual == expected, "incorrect output"
        assert values == original, "input changed"
        assert actual is not values, "result aliases input"


try:
    check_filter(remove_negatives_bad)
except AssertionError:
    print("defective implementation rejected")
check_filter(retain_nonnegative_loop)
check_filter(retain_nonnegative)
print("six fixtures passed for each corrected implementation")
```

Expected stdout:
```text
defective implementation rejected
six fixtures passed for each corrected implementation
```

The suite starts with an empty case, which the defective function fails because it returns the original object. The adjacent-negative case in Example 3 separately demonstrates its incorrect value behavior. For debugging, run each isolated requirement rather than stopping investigation after the first assertion. The suite verifies both corrected implementations against manually specified results, not just against one another. Agreement between two implementations is not sufficient when both can share the same incorrect rule.

**Independent change:** change the threshold from zero to a supplied integer `minimum` (inclusive). Write your own fixtures for exact threshold, values on either side, duplicates, negative threshold, and an empty list. Preserve the no-mutation contract. Explain why an input of `[2, 1, 2]` at threshold 2 must return `[2, 2]`. Do not copy the original implementation before attempting this change.

## 12. Guided lab 2 — Review a validated order report

**Objective:** Integrate collection design, data ownership, required-field validation, deduplication and deterministic aggregation into a small local reference implementation. The task is a preparation exercise for the later module project, not that project's implementation.

### 12.1 Define the contract before code

The input is an ordinary Python list containing at most 100 ordinary dictionaries. Each row must have exactly the four keys `order_id`, `customer`, `amount_paise`, and `status`. The two identifiers must be nonempty case-sensitive ASCII alphanumeric strings of at most 20 characters. Amount must be an ordinary integer from 0 to 1,000,000 inclusive (paise, not rupees), excluding Boolean values. Status must be the ordinary string `paid` or `cancelled`. Reject all missing, extra or invalid fields, even in cancelled rows. Use synthetic values only.

An order's identity is `order_id` across the entire list. Its payload is `(customer, amount_paise, status)`. The first valid occurrence establishes the payload. Every exact retransmission increments a duplicate counter and is ignored for totals. A repeated ID with a different payload is a conflict and rejects the whole batch. This includes a status change: real systems might reconcile versioned events, but this small contract does not model updates.

After validation and identity resolution, aggregate distinct paid orders by customer, including a paid zero-amount order in the count. Cancelled orders do not contribute to totals. Return a dictionary with exactly these fields:

- `unique_orders`: count of all distinct valid order IDs (paid and cancelled).
- `duplicate_rows`: count of repeated identical occurrences.
- `customers`: list of dictionaries with `customer`, `paid_orders`, and `total_paise`, sorted by ascending case-sensitive customer ID. Omit customers with no paid orders.

On any malformed input or identity conflict raise `ValueError` and do not return a partial result. Do not mutate input on success or rejection. Results contain fresh mutable containers and immutable scalar fields. This is a sequential in-memory API; it assumes stable input during the call. It has no file writes, external side effects, or persistence across batches. Bounds are instructional safety limits, not enterprise sizing guidance.

Example input:

| Position | Order ID | Customer | Amount (paise) | Status |
|---:|---|---|---:|---|
| 0 | O2 | B | 500 | paid |
| 1 | O1 | A | 0 | paid |
| 2 | O2 | B | 500 | paid |
| 3 | O3 | A | 200 | cancelled |
| 4 | O4 | B | 100 | paid |

Five occurrences contain four distinct order IDs and one retransmission. A has one paid order of zero paise. B has two paid orders totaling 600 paise. O3 is validated and counted in unique orders but excluded from paid totals. Sum across customer counts = 3; sum across customer totals = 600. The order of A and B in the report is independent of first arrival.

### 12.2 Review the defective approach

A tempting implementation first filters by status, substitutes zero for missing amounts, then constructs a dictionary by order ID and returns its values. This approach changes several business rules: malformed cancelled rows vanish, missing amounts turn into valid zero, last-wins replacement hides conflicts, duplicate evidence disappears, and the result is not grouped or ordered. A single plausible result on clean input does not validate these choices.

Decompose the implementation into stages:

```text
admit list and size
    -> validate each row and build immutable payload
    -> compare payload against prior identity
    -> reject conflict OR count retransmission OR store new identity
    -> aggregate paid distinct identities
    -> construct customer report in sorted order
    -> return complete result
```

The identity index stores immutable tuples rather than references to input dictionaries. The validation stage has no side effects beyond local state. Aggregation is performed only after successful admission of all rows. Separate functions give a reviewer meaningful checkpoints.

### Example 14 — Corrected, readable order-report implementation

```python
def valid_identifier(value):
    return (type(value) is str and 1 <= len(value) <= 20
            and value.isascii() and value.isalnum())


def validate_order(row, index):
    required = {"order_id", "customer", "amount_paise", "status"}
    if type(row) is not dict or row.keys() != required:
        raise ValueError(f"row {index}: invalid fields")
    order_id = row["order_id"]
    customer = row["customer"]
    amount = row["amount_paise"]
    status = row["status"]
    if not valid_identifier(order_id) or not valid_identifier(customer):
        raise ValueError(f"row {index}: invalid identifier")
    if type(amount) is not int or not 0 <= amount <= 1_000_000:
        raise ValueError(f"row {index}: invalid amount")
    if type(status) is not str or status not in ("paid", "cancelled"):
        raise ValueError(f"row {index}: invalid status")
    return order_id, (customer, amount, status)


def build_order_report(rows):
    if type(rows) is not list or len(rows) > 100:
        raise ValueError("invalid batch")
    by_id = {}
    duplicate_rows = 0
    for index, row in enumerate(rows):
        order_id, payload = validate_order(row, index)
        if order_id in by_id:
            if by_id[order_id] != payload:
                raise ValueError(f"row {index}: conflicting order")
            duplicate_rows += 1
            continue
        by_id[order_id] = payload

    totals = {}
    for customer, amount, status in by_id.values():
        if status != "paid":
            continue
        if customer not in totals:
            totals[customer] = {"paid_orders": 0, "total_paise": 0}
        totals[customer]["paid_orders"] += 1
        totals[customer]["total_paise"] += amount

    customers = []
    for customer in sorted(totals):
        customers.append({"customer": customer, **totals[customer]})
    return {"unique_orders": len(by_id), "duplicate_rows": duplicate_rows,
            "customers": customers}


def order(order_id, customer, amount, status="paid"):
    return {"order_id": order_id, "customer": customer,
            "amount_paise": amount, "status": status}


if __name__ == "__main__":
    from copy import deepcopy
    rows = [order("O2", "B", 500), order("O1", "A", 0),
            order("O2", "B", 500), order("O3", "A", 200, "cancelled"),
            order("O4", "B", 100)]
    snapshot = deepcopy(rows)
    result = build_order_report(rows)
    print(result)
    assert rows == snapshot
    assert result == build_order_report(list(reversed(rows)))
    result["customers"][0]["total_paise"] = 999
    assert rows == snapshot
    for invalid in ([order("X", "A", 2), order("X", "A", 3)],
                    [{"order_id": "Z", "status": "cancelled"}]):
        try:
            build_order_report(invalid)
        except ValueError:
            print("invalid batch rejected")
        else:
            raise AssertionError("invalid batch accepted")
```

Expected stdout:
```text
{'unique_orders': 4, 'duplicate_rows': 1, 'customers': [{'customer': 'A', 'paid_orders': 1, 'total_paise': 0}, {'customer': 'B', 'paid_orders': 2, 'total_paise': 600}]}
invalid batch rejected
invalid batch rejected
```

### 12.3 Walkthrough and correctness arguments

The field-set comparison requires exact keys. Short-circuit evaluation prevents evaluating `row.keys()` on a non-dictionary. Identifier length is checked before character scanning. Type checks prevent `True` from passing as a valid amount. The validator creates an immutable tuple; no input object needs to be changed. Error messages expose only row position and a controlled category rather than raw record contents.

| Processed position | Stored identities | Duplicates | Explanation |
|---:|---|---:|---|
| Before any | none | 0 | Empty index |
| 0 | O2 | 0 | New paid order |
| 1 | O2, O1 | 0 | New zero-value paid order |
| 2 | O2, O1 | 1 | Same payload, no new identity |
| 3 | O2, O1, O3 | 1 | Valid cancelled order |
| 4 | O2, O1, O3, O4 | 1 | New paid order |

For each successful prefix, the identity map contains exactly one payload per distinct ID; the duplicate counter is processed occurrences minus stored identities. If a conflicting payload appears the function terminates with a rejection before the aggregation stage. After aggregation, every distinct paid identity contributes exactly one increment and its amount exactly once. Sorting customer keys changes output order, not counts or amounts. All operations run over finite collections. These invariants explain why duplicates, zeros and cancellation are handled deliberately.

Expected time is O(1 + n + u + g log(g+1)) under bounded-field and expected hashing assumptions, where n is rows, u distinct identities, g paid customers. Since u ≤ n and g ≤ u, this is bounded by O(1 + n + g log(g+1)). Additional storage including output is O(1 + u + g); local buckets and report dictionaries are separately allocated. This is not a worst-case guarantee for arbitrary hashing or object types. The input and output are local Python objects, not database records; no crash recovery or distributed atomicity is established.

### 12.4 Regression and negative test plan

| Case | Input description | Expected behavior |
|---|---|---|
| O1 | Empty list | 0 unique, 0 duplicates, empty customers |
| O2 | One paid row with zero amount | 1 unique, 0 duplicates, count 1, total 0 |
| O3 | One cancelled row | 1 unique, 0 duplicates, no customer rows |
| O4 | Same paid order three times | 1 unique, 2 duplicates, amount counted once |
| O5 | Two different IDs, same amount and customer | 2 unique, 0 duplicates, amount counted twice |
| O6 | Same ID with different amount/customer/status | ValueError |
| O7 | Cancelled row missing amount | ValueError, not silently dropped |
| O8 | Amount `True`, `None`, negative, string or over maximum | ValueError |
| O9 | IDs empty, too long or non-ASCII | ValueError |
| O10 | Extra field or invalid status | ValueError |
| O11 | 100 identical valid rows | 1 unique, 99 duplicates |
| O12 | 101 rows | ValueError |
| O13 | Reverse arrival order of a valid batch | Equal complete report |
| O14 | Modify a returned customer dictionary | Input and a fresh report remain unchanged |

Take a deep snapshot before each call. For rejected cases, verify after catching the expected exception that the input is unchanged. Do not catch every exception indiscriminately: an unexpected `TypeError` is not evidence of the promised `ValueError`. Explicitly fail the test if invalid input is accepted. For the permutation property, compare complete output, not a dictionary/set representation that hides ordering or multiplicity.

**Independent variation:** create a fixture in which one valid cancelled order occurs twice and another distinct paid order has the same amount. Compute expected counts before running. Then change one retransmission's status to paid; the batch must reject. Explain why changing the policy to last-wins would require a versioning or sequence rule and corresponding changes to tests.

## 13. Independent programming exercises

Do these without AI first. For each, write the contract, a counterexample, a hand-computed oracle, a corrected function and regression checks. Use only bounded synthetic lists. Do not modify a fixture's expected value simply to make a test pass.

### Exercise 1 — Preserve selected occurrences

Implement `retain_at_least(values, minimum)` for ordinary integer lists with an inclusive threshold. Preserve order and duplicates; return a new list. Test `[]`, `[1, 2, 2, 3]` at 2 (expected `[2, 2, 3]`), `[-2, -1, 0]` at −1 (expected `[-1, 0]`) and `[-1, -1]` at 0 (expected `[]`). Include a test that would fail if input is mutated or the result aliases it. Compare an explicit loop and a comprehension. Explain complexity in n and k.

### Exercise 2 — Independent group ownership

Implement `make_buckets(keys)` for a list of unique ordinary strings: return a dictionary mapping each key to its own empty list. Test zero, one and three keys. Append a marker to one returned bucket; assert that no other bucket changes. Call the function twice, then show that mutation in the first call does not affect the second. Reproduce the incorrect `dict.fromkeys(keys, [])` alternative. Explain the object-reference graph.

### Exercise 3 — Missing and invalid metrics

Implement `valid_scores(rows)` for a list of dictionaries with exactly one key `score`. Accept only ordinary integers in 0–100 inclusive. Return a new list of scores in encounter order, retaining duplicates. Reject missing fields, extra fields, `None`, `True`, numeric strings and out-of-range values using `ValueError`. Valid input `[{"score":0},{"score":100},{"score":0}]` yields `[0,100,0]`. Empty input yields `[]`. Use strict validation before selection. Write rejection and input-preservation tests.

### Exercise 4 — Deterministic ranking

Implement `rank_entries(entries)` for ordinary pairs `(id, score)` with unique ASCII alphanumeric IDs, integer scores 0–100, at most 100 entries. Reject invalid or repeated IDs before sorting; do not mutate input. Return a list of pairs ordered by descending score and ascending ID for ties. Input `[('B',90),('A',90),('C',0)]` yields `[('A',90),('B',90),('C',0)]`. Test reversed input, ties, empty and singleton inputs. Show that replacing the tuple key with score alone fails the specified tie policy.

### Exercise 5 — Review and refactor a lossy pipeline

A hypothetical program loops through orders and removes cancelled records in place; it then uses a dictionary keyed by amount to remove duplicates and calls `.sort()` on the output, assigning its return value. It also uses `.get('amount_paise', 0)` for missing required data. Write a review identifying each violated requirement under the lab's contract. Build a minimal counterexample per defect. Independently implement a version that validates required fields, resolves IDs, returns a new list of unique paid order tuples `(order_id, customer, amount_paise)` sorted by `order_id`, and rejects conflicting retransmissions (including cancelled records). Unlike the report in Lab 2, the output is a list, not a summary. With the lab's five-row fixture the expected list is `[('O1','A',0),('O2','B',500),('O4','B',100)]`. Explain the separation of validation, resolution, selection and ordering; do not merge the steps merely to shorten the function.

## 14. Integrated mini-project — Review-safe ML evaluation summary

**Problem:** An ML team receives a local batch of evaluation results. Duplicate retransmissions and missing scores can distort the model quality report. Implement a small, independently testable function that catches these problems without requiring model inference or an external API.

### Scope and data contract

Implement `summarize_evaluations(rows)` in a disposable script. A row is an ordinary dictionary with exactly `case_id`, `model_id`, `score_bp`. Input is an ordinary list of at most 100 rows. Identifiers follow the same strict ASCII alphanumeric rule as Lab 2. Scores are ordinary integers from 0 to 10,000 basis points inclusive, where 10,000 represents 100%. Boolean scores are invalid. Identity is the pair `(model_id, case_id)`; the same case may legitimately be evaluated by different models. Equal identity and score means retransmission; equal identity with different score rejects the entire batch. Every row must be valid before any summary is returned. No input mutation or external effects.

Return `{"unique_results": int, "duplicate_rows": int, "models": list}`. Each model row contains `model_id`, `cases`, `sum_score_bp`, `pass_cases`. Passing means score at least 8,000, including the boundary. Include every model with a valid unique result, even when it has zero passing cases. Sort model rows by `model_id` ascending. Use integer sums and counts; do not round an average or report a percentage as a substitute for these fields. Reject malformed rows, invalid batch sizes and conflicts with `ValueError`.

### Reference data (synthetic)

| case_id | model_id | score_bp |
|---|---|---:|
| C1 | M2 | 8000 |
| C1 | M1 | 0 |
| C1 | M2 | 8000 |
| C2 | M1 | 10000 |
| C2 | M2 | 7999 |

There are four distinct model-case pairs, one duplicate. M1 has 2 cases, sum 10,000, 1 pass. M2 has 2 cases, sum 15,999, 1 pass. Expected output, shown as Python data rather than executable code:

```text
{'unique_results': 4, 'duplicate_rows': 1,
 'models': [{'model_id': 'M1', 'cases': 2, 'sum_score_bp': 10000, 'pass_cases': 1},
            {'model_id': 'M2', 'cases': 2, 'sum_score_bp': 15999, 'pass_cases': 1}]}
```

This summary is an arithmetic demonstration only. It is not evidence of actual model quality, statistical significance, fairness, or production readiness. Comparing models would require matching evaluation populations and further methodological checks in later ML modules.

### Acceptance requirements

| ID | Fixture or requirement | Expected result |
|---|---|---|
| P1 | Reference data above | Exact output shown |
| P2 | Empty list | 0 unique, 0 duplicates, empty models |
| P3 | One case/model with score 0 | 1 case, sum 0, 0 passes |
| P4 | One case/model score 8000 repeated twice | 1 case, sum 8000, 1 pass, 1 duplicate |
| P5 | Same case evaluated by M1 and M2 at 10000 | 2 unique, 2 model rows, each 1 case and 1 pass |
| P6 | Same model/case with 7999 and 8000 | ValueError |
| P7 | Missing score, `None`, `True`, string, −1 or 10001 | ValueError |
| P8 | 100 identical valid records, then 101 | 99 duplicates for first; reject second |
| P9 | Reverse or permute reference data | Exact same output |
| P10 | Input snapshot on success and rejection; modify output | Input unchanged; fresh report unaffected |
| P11 | Add a duplicate before/after other rows | Same per-model counts/sums; duplicates increment by 1 |
| P12 | Delete the pass-boundary inclusion or conflict check in a disposable copy | At least one independent test must fail |

### Implementation and deliverables

1. Write a short requirement table and pseudocode without AI. Explain why the identity is composite rather than case-only.
2. Implement a validator, identity-resolution step and report builder. Choose the simplest structure that exposes errors clearly. No external package or model service is needed.
3. Derive independent expected results for every fixture. Use ordinary assertions and explicit negative checks. Verify input equality after all calls and output ordering using exact list comparisons. Test one unseen variation before inspecting any AI suggestions.
4. Record version, command, input, expected/actual, pass/fail, and defect corrections. Keep all initial failing cases. Record what was implemented manually and what assistance was used.
5. Submit your script, test script, synthetic data and short review note in your own local practice workspace. These are learner exercise deliverables, not additions to the original curriculum tree. Do not claim successful implementation until you have actually run the tests.

Design explanation: the identity map needs payload comparison before updating. Aggregation must include legitimate zero values. Integer basis points avoid floating-point threshold ambiguity in this toy model. A result with all pass counts zero is still valid. Avoid exposing raw evaluation text or customer identifiers in error logs. No actual sensitive data is required.

## 15. Engineering applications, safety and independent verification

These habits apply throughout engineering: a backend service must preserve request identity and reject invalid fields; a data pipeline must reconcile event multiplicity rather than deduplicate by convenient values; a DevOps inventory must not skip adjacent failed hosts; ML evaluation must preserve labels, zero scores and model-case identity; a retrieval application needs reproducible tie policies; an agent workflow must not treat a queue operation as proof of exactly-once execution. The exact contracts differ. Do not generalize this in-memory duplicate policy to production payments, message delivery, databases or distributed systems without their own semantics, authorization and recovery design.

Use input limits before expensive work where possible. The lab accepts already materialized lists, so its 100-row limit does not protect allocation that occurred before the function call. Production ingestion requires upstream size limits, controlled parsing and appropriate resource isolation. Do not execute unknown code, install unneeded packages, use real customer data, or log secrets. Avoid broad exception handlers that turn failure into empty success. Use explicit exceptions for runtime validation; Python assertions can be disabled with optimization and are appropriate here for local testing, not production admission checks.

For AI-assisted code review:

- First solve and trace a minimal case manually. If AI provides a solution, read the exact code and inspect all changes, not its summary.
- Verify that it preserves input, duplicate semantics, thresholds, exception behavior and ordering; ask what happens on invalid records that would be filtered out.
- Verify the test oracle independently. A test that copies the implementation or compares only counts can miss defects.
- Protect tests from deletion or weakened assertions; keep expected outputs written before assistance. Do not let a generated patch replace your negative tests with success-only mocks.
- Introduce one intentional defect in a disposable copy and confirm a relevant test fails. Restore the reference implementation and rerun.
- Independently modify one requirement without AI and defend why your change is correct. Do not count generated code or a passing test log alone as mastery.

Evidence record template for your notes:

| Field | What to record |
|---|---|
| Requirement | Input, output, identity, side effect and failure behavior |
| Counterexample | Minimal input and expected result before execution |
| Execution | Interpreter version, exact command, actual stdout or exception |
| Correction | Root cause, changed lines, rationale, preserved behavior |
| Verification | Tests run, outcomes, failure detection, input preservation |
| Ownership | Manual work, AI assistance, independent modification and explanation |
| Limitations | Untested domains, environment differences, remaining risks |

A successful finite test suite is evidence for its cases, not a universal proof. Pair tests with loop invariants and code review. Keep performance claims separate from correctness and state whether a cost is a mathematical model or a measured runtime.

## 16. Knowledge assessment and mastery gate

Answer these questions without running Python or consulting the solutions first. Award one point per correct answer with a sound explanation; suggested target 14/16, plus the practical requirements below. This is a lesson-specific self-assessment, not a replacement for the module completion gate.

1. Why is `values[len(values)]` invalid for a list?
2. Trace the faulty removal loop for `[-1,-1]`. Which value remains and why?
3. What is the difference between rebinding a variable and changing `values[:]`?
4. Does a shallow copy of a list of dictionaries isolate nested edits? Explain.
5. Why do two buckets from `dict.fromkeys(['A','B'], [])` share state?
6. Why is a mutable default parameter persistent between omitted-argument calls?
7. What is the difference between an absent key, `None`, and zero?
8. Why might `row.get('score') or -1` be wrong for a valid zero?
9. Why is a set of amounts not an order-ID deduplication strategy?
10. What should happen if two occurrences have the same ID but different payloads under Lab 2?
11. What does `list.sort()` return, and what does it change?
12. Why does a stable descending sort alone not guarantee a canonical order across permutations?
13. What is the result of consuming the same exhausted generator again?
14. Derive the modeled shifts when removing the first item repeatedly from a list of length 5.
15. What is the difference between a counterexample, an oracle and a regression test?
16. Why must invalid cancelled rows be rejected before filtering in Lab 2?

### Answer key (consult only after attempting)

1. Valid nonnegative indices end at length minus one, and an empty list has none.
2. One −1 remains; deletion shifts the next entry backward while the iterator advances.
3. Rebinding changes a name's target; slice assignment mutates the existing list visible to aliases.
4. No; the outer references are copied but the nested dictionaries are shared.
5. The same supplied list object is bound to both keys.
6. The default expression is evaluated when the function definition executes, not per call.
7. Absence is missing schema data; `None` is a present value that can be allowed or rejected; zero is a present number.
8. Zero is false-valued, so the expression returns −1 and corrupts a valid value.
9. Distinct orders can share amounts; business identity, not amount, determines duplicate semantics.
10. Reject the entire batch with `ValueError`; do not overwrite or silently discard the conflict.
11. Returns `None` and rearranges the original list in place.
12. Equal keys preserve incoming order, which can differ; add the required unique tie-breaker.
13. No further items, unless a new independent iterator/source is constructed; exhausted generator stays exhausted.
14. 4+3+2+1+0=10 modeled reference shifts.
15. A counterexample disproves a claim; an oracle supplies expected behavior; a regression test checks that required behavior remains correct over changes.
16. Otherwise invalid rows and conflicting identities could be hidden by selection, violating the all-row admission contract.

### Practical exit requirements

- Explain Example 3's trace from memory; implement the filter and catch mutation, zero loss and duplicate loss without AI.
- Demonstrate independent bucket construction and explain aliasing with an object diagram.
- Pass your Lab 2 tests for missing keys, conflicting IDs, identical retransmissions, empty input, zero, order, capacity and input preservation on both success and rejection.
- Complete all five independent exercises and mini-project acceptance requirements, including a negative defect check and an independent change.
- Present a review comment that identifies a contract, minimal failure, impact and corrective test rather than a style preference.
- Record actual results and unresolved issues. If a critical contract fails, remediate regardless of the quiz score. Do not equate reading this file with completion.

## 17. Summary and next learning boundary

Correct collection processing depends on explicit semantics: what counts as an occurrence, what counts as identity, who owns mutable objects, what ordering matters and which values are invalid. A filtered copy avoids the central deletion bug only if its predicate, multiplicity and ownership meet the contract. A dictionary can accelerate lookup while silently overwriting data if the key policy is wrong. A stable sort can be correct yet insufficient for a deterministic report. Good code makes these choices visible and protects them with independent tests.

After completing this lesson's practical gate, the next scheduled topic is `07-basic-parsing-and-regular-expressions.md` in `SC04-Parsing-and-Regular-Expressions/`. It introduces extracting fields from text and validating text structure. Keep the same requirement-first, counterexample-driven review approach. Full schema libraries, file formats, automated testing frameworks, advanced data structures and production pipeline reliability are developed later. The module project, practice questions, completion gate and roadmap remain separate files.
