# Sorting Stability, Key Functions, and Multiple Keys

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Subcategory:** `SC03-Comprehensions-Sorting-and-Readability/`  
**File:** `08-sorting-stability-key-functions-and-multiple-keys.md`  
**Category sequence:** 300/309 · **Module sequence:** 07/16  
**Study budget:** 4–6 hours, adjustable after the independent exercises.  
**Environment:** Python 3.12 language baseline; standard library only; disposable local workspace.

## 1. Purpose and learning outcomes

Sorting means arranging items according to a defined ordering rule. The rule is a requirement, not an incidental property of a program. A report sorted alphabetically by customer may answer a different question from one sorted by highest order value. Both can be technically valid, yet only one may satisfy the user's requirement.

Earlier lessons taught searching, grouping, deduplication, selecting collections, complexity and comprehensions. This lesson combines those capabilities with ordering contracts. You will learn to sort without losing records, choose the correct primary and secondary keys, preserve the order of ties when required, and explicitly resolve ties when deterministic output is required across different input orders.

After completing this lesson independently, you should be able to:

- Distinguish ordering, grouping, deduplication, filtering and ranking.
- Choose `sorted()` or `list.sort()` according to mutation and ownership requirements.
- Predict numeric, string and tuple ordering and explain lexicographic comparison.
- Construct single- and multiple-key functions using `def`, `lambda` and `operator.itemgetter`.
- Explain stability and demonstrate it in both ascending and descending sorts.
- Derive a stable multi-pass sort from a prioritized ordering specification.
- Handle mixed directions, missing values, invalid types and non-finite scores according to explicit policies.
- Explain why stable output is not necessarily reproducible under changes in input order.
- Reason about time, output storage, temporary storage and key-computation costs.
- Independently design tests for sortedness, record preservation, tie ordering, mutation and invalid input.

The goal is not to implement a production sorting algorithm from scratch. Formal sorting algorithm implementation, comparison lower bounds, external merge sorting and distributed sorting belong to subsequent DSA and data engineering study. Here the focus is selecting and correctly using Python's built-in sorting interfaces.

## 2. Prerequisites and learning method

Revise Modules 02–04: integers, strings, tuples, lists, dictionaries, equality, ordering comparisons, loops, conditional logic, functions, lambda expressions and references to mutable objects. Revise Module 05 lessons 01–04 for collection operations, grouping and Big O; lesson `06-recursion-basics.md` for logical execution reasoning; and `05-comprehensions-and-readable-code.md` for extracting fields and constructing output lists.

You should be able to explain the difference between `record["amount"]` and `record.get("amount")`, why `alias = items` does not copy a list, and how `for` loops encounter elements in a sequence. If any of these are unclear, stop and practice the relevant preceding concept before proceeding.

Use this process for every example:

1. Write down the desired ordering in ordinary language.
2. Identify the comparison domain (numbers, strings, tuples of compatible values).
3. Predict the exact output, including ties and repeated records.
4. Trace at least one comparison manually.
5. Type the example into a fresh local Python script and execute it.
6. Compare the output against your prediction; explain any differences.
7. Change one input or requirement and verify the new behavior.
8. Record the Python version, expected result, observed result and any correction.

Run `python --version` (or the interpreter command appropriate to your environment). Use only the supplied synthetic values. Every runnable Python block is self-contained; run each separately. Text blocks show expected outputs, not additional Python commands. No network access, third-party packages, customer data, paid compute or administrator privileges are needed.

### Diagnostic

Before reading further, predict these results on paper: sorting `[10, 2, 2, -1]`; sorting the strings `"10"` and `"2"`; comparing `(1, 9)` and `(2, 0)`; and assigning `result = numbers.sort()`. Revisit the core data types and object-semantics lessons if you cannot justify your answers. You will encounter each mechanism below.

## 3. From business requirement to ordering contract

A sorting operation should preserve the input occurrences while changing their positions. If a list contains three identical values, the sorted list must still contain three occurrences. It does not automatically group values into containers, discard duplicates, select the top k, or assign business ranks.

Consider these synthetic orders:

| Arrival position | Customer | Order ID | Amount (paise) |
|---:|---|---:|---:|
| 0 | B | 3 | 900 |
| 1 | A | 2 | 400 |
| 2 | A | 1 | 700 |
| 3 | B | 1 | 500 |
| 4 | A | 2 | 600 |

For a customer report, the ordering contract might say: customer ascending, then order ID ascending, preserve arrival order if both fields tie. The last row and row 1 share a key, even though their amounts differ. Sorting must retain both. This teaching fixture deliberately has repeated customer/order keys to demonstrate ties; it is not a validated production order ledger. If order IDs are supposed to be unique, validation or conflict handling must occur separately.

By contrast, a risk-review queue might require severity descending, submission sequence ascending, and unique case ID ascending. A ranking output might prioritize score descending and model ID ascending. These requirements produce different key functions.

A useful specification includes:

| Decision | Question |
|---|---|
| Record grain | What is one input occurrence? |
| Primary key | Which field dominates the ordering? |
| Secondary keys | How do we order records tied on higher-priority fields? |
| Direction | Is each key ascending or descending? |
| Tie policy | Preserve arrival order, or require a canonical unique tie-breaker? |
| Invalid input | Reject, quarantine or explicitly position missing/invalid values? |
| Ownership | May we reorder the caller's list or must we preserve it? |
| Output | All records, sorted IDs, or a separate ranked projection? |
| Capacity | How many records and how much temporary memory are acceptable? |

A total order gives a consistent way to compare any two keys in the chosen domain. A partial order, such as set inclusion, may leave two values incomparable. Built-in sorting works reliably when the comparison rules are consistent; arbitrary heterogeneous objects are not automatically a suitable domain. Even with comparable types, a business policy is required: lexicographic order on customer codes is not necessarily the same as human-language collation.

## 4. Python sorting interfaces: returned versus in-place

### Example 1 — Basic ascending and descending order

```python
numbers = [10, 2, 2, -1]
print(sorted(numbers))
print(sorted(numbers, reverse=True))
print(numbers)
print(sorted(("10", "2", "1")))
print(sorted(range(3, 0, -1)))
```

Expected output:

```text
[-1, 2, 2, 10]
[10, 2, 2, -1]
[10, 2, 2, -1]
['1', '10', '2']
[1, 2, 3]
```

`sorted(iterable, key=None, reverse=False)` produces a new list from an iterable. The optional arguments must be passed by name. Numbers in the first example are ordered by value. Strings are ordered character by character using Unicode code-point ordering, so `"10"` comes before `"2"`. If strings represent numbers, validate and convert them rather than assuming textual sorting is numeric sorting.

A tuple or a range can be passed to `sorted()`; its returned value is still a list. A dictionary passed directly yields its keys, not its values or complete records. Use `.items()` to sort key-value pairs. Sorting a generator consumes it; you cannot assume the generator is reusable. Sorting is eager: even a generator input must be collected into a list before a fully sorted result can be returned.

### Example 2 — Mutability, aliasing and return values

```python
numbers = [3, 1, 2]
alias = numbers
new_order = sorted(numbers)
print(numbers, new_order, alias is numbers)
result = numbers.sort()
print(numbers, alias, result)
```

Expected output:

```text
[3, 1, 2] [1, 2, 3] True
[1, 2, 3] [1, 2, 3] None
```

Both names `numbers` and `alias` refer to the same list. Sorting the list in place changes what both names observe. `list.sort()` does not return a list: its return value is `None`. Writing `numbers = numbers.sort()` therefore loses that binding to the list (other aliases may still refer to it). Use `numbers.sort()` as a statement.

`sorted()` creates a different outer container, but it does not recursively copy its elements. If a record is a mutable dictionary, the result references that same dictionary. A caller may still change a record after sorting. The output then might no longer satisfy its ordering contract. Do not equate non-mutating reordering with deep isolation.

### Example 3 — Shared record objects

```python
rows = [{"id": "B"}, {"id": "A"}]
ordered = sorted(rows, key=lambda row: row["id"])
print([row["id"] for row in rows])
print(ordered[0] is rows[1])
ordered[0]["id"] = "Z"
print([row["id"] for row in rows])
print([row["id"] for row in ordered])
```

Expected output:

```text
['B', 'A']
True
['B', 'Z']
['Z', 'B']
```

This intentional mutation demonstrates two issues: object sharing and stale order after a key changes. For small records with immutable scalar fields, a fresh `dict(row)` for each record can isolate those fields. It is still only a shallow copy; nested mutable values require a separate ownership decision.

| Choose | When | Cost and risk |
|---|---|---|
| `sorted(items)` | Input order must remain intact, or input is another iterable | Allocates result list; element references are shared |
| `items.sort()` | Caller owns a list and explicitly allows rearrangement | Avoids a separate returned list; still can require temporary sort memory |
| `reversed(items)` | Need reverse traversal of an existing sequence | Does not sort; returns reverse iterator for supported objects |
| `items.reverse()` | Need to reverse existing list order | Mutates list; does not compare keys |

## 5. Key functions and comparison mechanics

A key function translates each input item into a value representing its position in the desired order. The item itself is returned in the output, not replaced by the key. With no key, Python compares items directly; dictionaries cannot be ordered against each other using `<`.

A key callable accepts one argument. Pass the callable itself, not the result of calling it without the record. It should be deterministic for the same record during the sort, inexpensive where possible, and free of external side effects. Computing a key by making a network request, writing to a database or altering the input is not an appropriate design for an ordinary sort.

### Example 4 — Equivalent key styles

```python
from operator import itemgetter

rows = [{"id": "A", "amount": 300},
        {"id": "B", "amount": 100},
        {"id": "C", "amount": 200}]

def amount_key(row):
    return row["amount"]

for key in (amount_key, lambda row: row["amount"], itemgetter("amount")):
    print([row["id"] for row in sorted(rows, key=key)])
```

Expected output:

```text
['B', 'C', 'A']
['B', 'C', 'A']
['B', 'C', 'A']
```

A named function is useful when the rule has a meaningful business name, needs documentation or has several steps. A short lambda is convenient when extracting a single field. `itemgetter` is a standard-library callable factory for index/key access; `itemgetter("customer", "order_id")` returns a callable producing a tuple. It does not validate data. Missing dictionary keys still raise `KeyError`.

### Example 5 — Key extraction and case normalization

```python
names = ["b", "A", "a", "B"]
calls = []

def observed_key(name):
    calls.append(name)  # Instrumentation only, not a production key.
    return name.casefold()

print(sorted(names, key=observed_key))
print(len(calls), sorted(calls) == sorted(names))
print(sorted(names, key=str.casefold, reverse=True))
```

Expected output:

```text
['A', 'a', 'b', 'B']
4 True
['b', 'B', 'A', 'a']
```

For a completed ordinary sort with a key function, Python extracts a key for each input occurrence once, then uses those keys during comparison. Repeated values are distinct input occurrences for this accounting. The demonstration records invocation count, not an implementation-dependent exact comparison sequence. `casefold()` supports caseless matching better than simple lowercase for many Unicode strings; it does not implement locale-specific collation or a complete identity-normalization policy. Distinct names may collapse to identical keys, in which case the tie rule becomes relevant.

### Internal mental model

```text
Input records
     |
     v
Extract a comparison key for each record
     |
     v
Compare keys and reorder associated record references
     |
     v
Return new list OR update owned input list
```

This is a conceptual model, not a description of exact CPython allocations. Python sorting compares using less-than ordering, so a key does not need to be a number, but it needs a coherent comparison domain. Built-in scalar and tuple comparisons are sufficient for this lesson. Custom comparator protocols are deferred.

## 6. Stability: preserve the relative order of ties

A sort is stable when items tied under its ordering relation remain in the same relative order as in the input. For our ordinary integer and string keys, this means records with equal keys retain their encounter order. Stability does not mean that every item remains in its original position; records with different keys are rearranged normally.

### Example 6 — Stability in both directions

```python
rows = [("p1", 2), ("p2", 1), ("p3", 2), ("p4", 1)]
print([name for name, score in sorted(rows, key=lambda r: r[1])])
print([name for name, score in sorted(rows, key=lambda r: r[1], reverse=True)])
print([name for name, score in reversed(sorted(rows, key=lambda r: r[1]))])
```

Expected output:

```text
['p2', 'p4', 'p1', 'p3']
['p1', 'p3', 'p2', 'p4']
['p3', 'p1', 'p4', 'p2']
```

Trace the ascending sort manually:

| Group | Arrival order | Result order within group |
|---|---|---|
| Score 1 | p2, p4 | p2, p4 |
| Score 2 | p1, p3 | p1, p3 |

Descending order places score 2 first, but still keeps p1 before p3. Reversing an ascending result is different: it reverses the tied items as well. This is why a stable descending sort uses `reverse=True`, not `list(reversed(sorted(...)))`.

### Stability is not determinism across different input permutations

Suppose p3 and p1 arrive in reverse order during the next run. A stable descending sort preserves that new order. This is correct if the requirement is arrival-order ties. It is incorrect if the report must be identical regardless of ingestion order. For the latter, add an immutable, unique and validated tie-breaker, such as an event ID. Do not generate it from the current loop position if the position itself is unstable.

A set has no guaranteed iteration order. Converting records into a set may also remove duplicate occurrences. A dictionary preserves insertion order in modern Python, but that order may depend on the source. Neither stability nor a stable sort can repair missing data, conflicting IDs, or unspecified upstream ordering.

## 7. Multiple keys: tuple ordering and stable passes

Python compares tuples lexicographically: start at the first element; when those values match, examine the next element. For tuples of different lengths that share an equal prefix, the shorter tuple precedes the longer one. Use fixed-shape keys with consistent component types to make the policy explicit.

### Example 7 — Trace tuple comparisons

```python
print(("A", 9) < ("B", 1))
print(("A", 1) < ("A", 2))
print(("A", 2) == ("A", 2))
print(("A",) < ("A", 0))
print(sorted([("B", 1), ("A", 9), ("A", 2)]))
```

Expected output:

```text
True
True
True
True
[('A', 2), ('A', 9), ('B', 1)]
```

The first comparison does not need to compare 9 against 1, because the customer code already determines ordering. This is not the same as comparing the sum of two values or concatenating strings. Concatenation can lose field boundaries: `("AB", "C")` and `("A", "BC")` would both become `"ABC"`. Tuple keys preserve field structure.

### Example 8 — Required customer/order report

```python
from operator import itemgetter

orders = [
    {"row": "r0", "customer": "B", "order_id": 3, "amount": 900},
    {"row": "r1", "customer": "A", "order_id": 2, "amount": 400},
    {"row": "r2", "customer": "A", "order_id": 1, "amount": 700},
    {"row": "r3", "customer": "B", "order_id": 1, "amount": 500},
    {"row": "r4", "customer": "A", "order_id": 2, "amount": 600},
]

def order_key(row):
    return (row["customer"], row["order_id"])

by_tuple = sorted(orders, key=order_key)
by_getter = sorted(orders, key=itemgetter("customer", "order_id"))
by_passes = sorted(sorted(orders, key=itemgetter("order_id")),
                   key=itemgetter("customer"))
wrong_passes = sorted(sorted(orders, key=itemgetter("customer")),
                      key=itemgetter("order_id"))
print([r["row"] for r in by_tuple])
print(by_tuple == by_getter == by_passes)
print([r["row"] for r in wrong_passes])
print([r["row"] for r in orders])
```

Expected output:

```text
['r2', 'r1', 'r4', 'r3', 'r0']
True
['r2', 'r3', 'r1', 'r4', 'r0']
['r0', 'r1', 'r2', 'r3', 'r4']
```

The customer code is primary; order ID is secondary. Stable passes must run from least significant to most significant key. After sorting by order ID, the subsequent stable customer sort moves each customer group together but preserves the relative order established inside that group. This yields the same order as a tuple key in this well-ordered domain. If the passes are reversed, order ID becomes the primary key instead.

| Stage | Row IDs |
|---|---|
| Arrival | r0, r1, r2, r3, r4 |
| Secondary pass: order ID | r2, r3, r1, r4, r0 |
| Primary pass: customer | r2, r1, r4, r3, r0 |

Correctness reasoning: consider two records. If their primary keys differ, the last pass determines their relative order. If their primary keys tie, the last pass preserves the earlier secondary order. If both keys tie, both stable passes preserve the original order. The argument extends to more keys by applying the same reasoning from lowest to highest priority.

### Example 9 — Mixed directions

```python
rows = [("A", 10, "q3"), ("B", 30, "q4"),
        ("A", 20, "q2"), ("A", 20, "q1")]
# Customer ascending, score descending, ID ascending.
one_pass = sorted(rows, key=lambda r: (r[0], -r[1], r[2]))
three_passes = sorted(rows, key=lambda r: r[2])
three_passes.sort(key=lambda r: r[1], reverse=True)
three_passes.sort(key=lambda r: r[0])
wrong = sorted(rows, key=lambda r: (r[0], r[1], r[2]), reverse=True)
print([r[2] for r in one_pass])
print(one_pass == three_passes)
print([r[2] for r in wrong])
```

Expected output:

```text
['q1', 'q2', 'q3', 'q4']
True
['q4', 'q2', 'q1', 'q3']
```

`reverse=True` reverses the direction of the complete key, not only one component. Negating a validated integer score reverses its direction while leaving the others ascending. Do not use this technique blindly for strings, missing values or numbers with problematic comparison behavior. Stable passes are often a clearer solution when different fields have different directions, especially when descending strings are required.

Tuple-key sorting is compact; multi-pass sorting makes the direction of each field obvious. A named function or documented sequence of passes is preferable to a clever expression that a teammate cannot verify. Neither style is universally faster: key costs, number of passes, and existing order affect performance.

## 8. Invalid and ambiguous ordering inputs

The sort algorithm is not a data-validation system. A key might be missing, hold an unexpected type, contain an invalid domain value or produce incomparable keys. A tiny dataset might not compare the problematic record at all. Validate the complete batch before sorting whenever the business contract requires it.

### Example 10 — Failures and explicit missing-last rule

```python
try:
    sorted([10, "2"])
except TypeError:
    print("mixed types rejected")

try:
    sorted([{"id": "A"}], key=lambda r: r["score"])
except KeyError:
    print("missing field rejected")

rows = [("A", None), ("B", 5), ("C", 0), ("D", None)]
# Precondition: score is None or an integer.
ordered = sorted(rows, key=lambda r: (r[1] is None,
                                      0 if r[1] is None else r[1]))
print([r[0] for r in ordered])
```

Expected output:

```text
mixed types rejected
missing field rejected
['C', 'B', 'A', 'D']
```

The first tuple component is a missing-value flag: `False` sorts before `True`. Within present values, use the actual score; for missing values, the second component is a constant placeholder. This avoids comparing `None` against an integer. Do not treat missing data as zero unless the domain explicitly says they are equivalent. To place missing values last while sorting present scores descending, use `(missing_flag, -score_or_placeholder)`, not a blanket `reverse=True`.

### Example 11 — Non-finite numeric keys and accidental Boolean scores

```python
from math import isfinite

values = [2.5, float("nan"), float("inf"), -float("inf"), 0.0]
print([isfinite(value) for value in values])
print(float("nan") < 1.0, float("nan") > 1.0, float("nan") == 1.0)
print(isinstance(True, int), type(True) is int)
```

Expected output:

```text
[True, False, False, False, True]
False False False
True False
```

NaN does not behave like an ordinary ordered real number. Infinity can be ordered mathematically, but may be invalid for a domain such as accuracy or elapsed-time measurements. A report should reject or separately handle non-finite numeric values according to policy. A strict integer field can reject Boolean values with `type(value) is int` when the contract is specifically for built-in integers. In an extensible interface, accepting subclasses may be a deliberate alternative.

Other common issues include inconsistent case normalization, numeric IDs stored as strings, timestamps with mixed formats or time zones, duplicate tie-breakers, and silent defaults via `get`. Do not silently coerce or drop records to make sorting succeed. If validation fails, report the reason with a safe row index or synthetic identifier and avoid publishing a partial report. More extensive exception handling, text parsing and date-time semantics are deferred to their designated modules.

In-place sorting should not be used as a transactional operation: comparison failure can leave the list partly rearranged. Avoid observing or modifying the list being sorted from within its key or comparison code. In CPython the list may appear empty during sorting; relying on that is unsupported. Validate first and publish a new result only after success when input preservation is required.

## 9. Complexity and engineering trade-offs

Let n be the number of input occurrences and assume finite, bounded-size scalar values. Let K be the cost of computing one key and C the cost of one key comparison. The familiar sorting estimate assumes K and C are bounded constants. Strings of arbitrary length, wide tuple keys and unbounded integers violate that simplification.

CPython's list sorting is a stable, adaptive merge-based algorithm in the Timsort family. At a high level, it detects runs of already ordered records, extends short runs where appropriate and merges ordered runs. Existing order can reduce comparison work; the exact merging policy and temporary memory layout are implementation details. Do not rely on them as language-level contracts. Implementing these algorithms is outside this lesson.

For ordinary CPython list sorting with well-behaved comparisons:

| Operation | Model | Interpretation |
|---|---|---|
| Extract keys once | O(nK) | Key computation can dominate total work |
| Compare and rearrange (worst case) | O(n log n) operations under constant-cost comparisons | Doubling n increases work by somewhat more than double |
| Already ordered keys | O(n) best-case comparison/scan behavior | Adaptive algorithm can exploit natural runs |
| Fixed p stable passes | O(p n log n) worst-case under same assumptions | O(n log n) when p is fixed; still more passes |
| `sorted()` output | O(n) references | Additional outer list, not a deep copy |
| Sorting temporary storage | O(n) worst-case auxiliary storage under bounded-size keys | Keys and merge workspace can contribute |

A more informative time bound is O(nK + n log n × (C + 1)), plus any iterable traversal/materialization costs not covered by the model. This is a planning model, not a measured latency guarantee. In-place means the original list is rearranged, not that auxiliary memory is O(1). Returned lists, copied records, key objects and retained intermediate lists all matter for peak memory. Running stable passes sequentially on an owned working list avoids keeping one output list per pass, but each pass still requires sorting workspace.

For illustration, take n = 1,024 and n = 2,048. The mathematical expression n log₂ n changes from 10,240 to 22,528, a factor of 2.2. Those numbers are illustrative growth estimates, not exact comparison counts or timings. Never present a microbenchmark or these estimates as evidence of production latency. For a top-one result, a linear scan or `min`/`max` with a key may be enough; for top-k, heap-based approaches are studied later. If the dataset does not fit memory, `sorted()` on a generator is not an external sort. Use an appropriate data system after learning its constraints.

## 10. Guided lab 1 — Stable order reports and an independent oracle

**Objective:** Build the same customer/order sort in two ways and establish its correctness using properties rather than simply comparing the two outputs.

**Input contract:** A list of bounded dictionaries with `row`, `customer`, `order_id` and `amount` fields; customer is a comparable string and order ID an integer. `row` is a unique occurrence label. This first lab assumes valid input; the second lab introduces validation. Sorting is allowed to preserve repeated customer/order keys. The original list order must remain unchanged.

**Pre-execution task:** Copy the five-row table from Section 3 to paper. Write the expected row IDs. Also predict a case with no records, one record, all tied keys and reversed input. The all-tied case should preserve encounter order even when descending. Do not derive your expected outputs from `sorted()` itself.

### Example 12 — Implement and verify

```python
from collections import Counter

def key(row):
    return (row["customer"], row["order_id"])

def by_tuple(rows):
    return sorted(rows, key=key)

def by_passes(rows):
    result = sorted(rows, key=lambda row: row["order_id"])
    result.sort(key=lambda row: row["customer"])
    return result

def verify_order(original, result):
    assert Counter(r["row"] for r in original) == Counter(r["row"] for r in result)
    assert all(key(a) <= key(b) for a, b in zip(result, result[1:]))
    positions = {r["row"]: i for i, r in enumerate(original)}
    for a, b in zip(result, result[1:]):
        if key(a) == key(b):
            assert positions[a["row"]] < positions[b["row"]]

rows = [
    {"row": "r0", "customer": "B", "order_id": 3, "amount": 900},
    {"row": "r1", "customer": "A", "order_id": 2, "amount": 400},
    {"row": "r2", "customer": "A", "order_id": 1, "amount": 700},
    {"row": "r3", "customer": "B", "order_id": 1, "amount": 500},
    {"row": "r4", "customer": "A", "order_id": 2, "amount": 600},
]
expected = ["r2", "r1", "r4", "r3", "r0"]
for implementation in (by_tuple, by_passes):
    result = implementation(rows)
    verify_order(rows, result)
    assert [r["row"] for r in result] == expected
    assert [r["row"] for r in rows] == ["r0", "r1", "r2", "r3", "r4"]
    assert implementation([]) == []
    assert implementation(rows[:1]) == rows[:1]
print("both implementations passed")
```

Expected output:

```text
both implementations passed
```

`Counter` counts occurrences of each unique row label. The comparison of adjacent keys checks global sortedness because the key ordering is transitive. Equal-key records are consecutive in a sorted list, so checking adjacent original positions in each tie group checks stability. This verifier assumes unique occurrence labels; use a separate label for each occurrence if actual records repeat. The explicit fixture provides a hand-derived oracle independent of the implementation. These checks do not alone prove payload preservation for an arbitrary implementation that mutates dictionaries; add snapshots or payload comparisons if that is part of your verification contract. Python `assert` is useful in local learning tests but is not a substitute for production input validation; it may be disabled in optimized runs.

**Independent variation:** Change the requirement to customer descending, order ID ascending, stable ties. Predict `[r3, r0, r2, r1, r4]` for the five-row fixture, then implement the two passes without copying the preceding code. Reverse the input list and check the change in order for r1/r4. Record why the tied pair changes and why it is not a defect. Finally deliberately change the pass order: confirm your tests fail, then restore the correct implementation.

## 11. Guided lab 2 — Validated, deterministic risk-review ranking

**Scenario:** A local tool prioritizes synthetic review tickets for an operator. It must sort by severity descending, queue sequence ascending, then case ID ascending. The report must be independent of input permutation for valid records. This is a toy ordering tool, not a credit-risk, eligibility, fraud or automated decision system.

**Contract:** A list of at most 100 dictionaries containing exactly `case_id`, `severity` and `sequence`. IDs contain 1–12 ASCII alphanumeric characters or hyphens, are not empty, and must be unique. Severity is a built-in integer from 0 through 5; sequence is a built-in integer from 0 through 10,000. Booleans are rejected. All values are scalar and immutable. No coercion; no silent dropping; invalid batch raises `ValueError`. A fresh output list with fresh record dictionaries is returned. The input is not mutated. Empty list is valid. The case ID is case-sensitive; case-folding is not part of this policy.

Plan before implementing:

```text
Validate outer list and length
For every record:
    Validate shape, ID, severity and sequence
    Reject duplicate ID
    Copy the valid scalar record into a private list
Sort the private list by (-severity, sequence, case_id)
Return the result only on success
```

### Example 13 — Reference implementation

```python
def rank_cases(rows):
    if type(rows) is not list or len(rows) > 100:
        raise ValueError("expected a list of at most 100 rows")
    seen = set()
    clean = []
    for index, row in enumerate(rows):
        if type(row) is not dict or set(row) != {"case_id", "severity", "sequence"}:
            raise ValueError(f"invalid row shape at {index}")
        case_id = row["case_id"]
        severity = row["severity"]
        sequence = row["sequence"]
        if (type(case_id) is not str or not 1 <= len(case_id) <= 12
                or not all(c.isascii() and (c.isalnum() or c == "-")
                           for c in case_id)):
            raise ValueError(f"invalid case ID at {index}")
        if type(severity) is not int or not 0 <= severity <= 5:
            raise ValueError(f"invalid severity at {index}")
        if type(sequence) is not int or not 0 <= sequence <= 10000:
            raise ValueError(f"invalid sequence at {index}")
        if case_id in seen:
            raise ValueError(f"duplicate case ID at {index}")
        seen.add(case_id)
        clean.append(dict(row))
    clean.sort(key=lambda row: (-row["severity"], row["sequence"], row["case_id"]))
    return clean

cases = [
    {"case_id": "C3", "severity": 4, "sequence": 2},
    {"case_id": "C2", "severity": 5, "sequence": 3},
    {"case_id": "C1", "severity": 5, "sequence": 3},
    {"case_id": "C4", "severity": 5, "sequence": 1},
]
expected = ["C4", "C1", "C2", "C3"]
result = rank_cases(cases)
assert [r["case_id"] for r in result] == expected
assert rank_cases(list(reversed(cases))) == result
assert [r["case_id"] for r in cases] == ["C3", "C2", "C1", "C4"]
assert result[0] is not cases[3]
assert rank_cases([]) == []
for invalid in ([cases[0], cases[0]], [{"case_id": "X", "severity": True, "sequence": 0}]):
    try:
        rank_cases(invalid)
    except ValueError:
        print("invalid batch rejected")
    else:
        raise AssertionError("invalid batch accepted")
print([r["case_id"] for r in result])
```

Expected output:

```text
invalid batch rejected
invalid batch rejected
['C4', 'C1', 'C2', 'C3']
```

### Trace and correctness

| Case | Key | Explanation |
|---|---|---|
| C3 | (-4, 2, C3) | Lower severity than the others |
| C2 | (-5, 3, C2) | Ties on severity and sequence with C1 |
| C1 | (-5, 3, C1) | ID resolves the tie |
| C4 | (-5, 1, C4) | Earlier sequence among severity 5 |

Unique IDs ensure the complete tuple keys are unique across records. Given fixed field values, the ordering is independent of permutation. This guarantees a canonical order under this contract, not a guarantee of real-world fairness or priority accuracy. The severity input is taken as given. A review queue needing true FIFO arrival semantics must record an authoritative sequence at ingestion; list positions assigned after ingestion are insufficient.

The validation loop examines every record, rejects duplicates, and constructs private dictionaries before sorting. For valid bounded scalar records and ordinary hash behavior, expected validation work is O(n), followed by O(n log n) worst-case sort work. Peak logical storage is O(n) including copies and the ID set; pathological hashing or unbounded field values require more careful analysis. The input contract limits record count and ID length, not the size of arbitrary Python objects before entry. Do not feed hostile custom objects or unbounded external payloads to this training function; it is not a hardened parser or public API.

### Test matrix to implement independently

| Test | Expected |
|---|---|
| Empty batch | Empty list |
| One valid case | Same field values, distinct record object |
| Severity 0 and 5 | 5 before 0 |
| Equal severity, sequence 0 and 10,000 | 0 first |
| Equal severity and sequence, IDs C2 and C1 | C1 first |
| Reversed or shuffled valid input | Identical output |
| Repeated case ID, even identical records | Reject |
| Missing or extra field | Reject |
| Severity `True`, `-1`, `6`, `"5"`, NaN | Reject |
| Sequence `False`, `-1`, `10001` | Reject |
| Empty, too-long, non-ASCII or whitespace ID | Reject |
| 101 rows | Reject |
| Mutating output scalar field | Input unchanged |
| Failed validation late in batch | Input unchanged; no partial output returned |

### Example 14 — Explicit failure detector

```python
rows = [("A", 1, "x"), ("B", 1, "y"), ("A", 2, "z")]
expected = ["x", "z", "y"]
wrong = sorted(sorted(rows, key=lambda r: r[0]), key=lambda r: r[1])
try:
    assert [r[2] for r in wrong] == expected
except AssertionError:
    print("wrong pass order detected")
correct = sorted(sorted(rows, key=lambda r: r[1]), key=lambda r: r[0])
assert [r[2] for r in correct] == expected
print("correct pass order accepted")
```

Expected output:

```text
wrong pass order detected
correct pass order accepted
```

This is an intentional defective specimen. A test that passes both the correct and wrong implementations does not distinguish the relevant behavior. A useful test contains competing key priorities; data where the primary and secondary key happen to agree can hide the defect.

## 12. Debugging and readability review

Use a four-stage investigation: reproduce the smallest counterexample; isolate the ordering policy; inspect extracted keys; then compare against an independently written expectation. Avoid printing real personal identifiers or sensitive record contents in production logs.

| Symptom | Likely cause | Correction |
|---|---|---|
| `None` instead of list | Assigned result of `.sort()` | Use the in-place method as a statement or `sorted()` |
| 10 precedes 2 | Textual ordering of numeric strings | Validate and convert numeric representation |
| `TypeError` on sort | Incompatible keys, direct dict comparison, missing values | Define and validate a coherent key domain |
| Wrong primary order | Reversed stable pass priorities | Least significant pass first |
| All fields descending | Applied `reverse=True` to mixed-direction tuple | Numeric negation or separate stable passes |
| Tied records reversed | Reversed the completed ascending list | Use stable `reverse=True` |
| Records disappear | Deduplicated using set or dict before sorting | Preserve occurrences unless explicit deduplication policy |
| Same scores, different report across runs | Missing canonical tie-breaker | Validate unique tie-breaker or document arrival-order semantics |
| Input unexpectedly changes | In-place sort on aliased list or mutable shared record | Choose correct ownership/copy contract |
| Output no longer sorted | Key fields changed after sort | Use stable snapshots or rerun after approved changes |
| Results look valid but invalid row present | Validation only inside comparisons or after filtering | Validate complete batch first |

For a confusing one-liner, extract a named key function. For a report that fails only when there are ties, construct an explicit two-record tie and a third record with a different primary key. For a memory-heavy pipeline, inspect the number of materialized lists and retained copies before optimizing. Prefer understandable code and a correct contract over speculative speedups.

## 13. Independent programming exercises

Complete these without copying a worked implementation. Write a specification, pseudocode and expected output first. Use only the standard library, and keep each input bounded to 100 records. Test empty and singleton inputs where applicable, plus one failing case per exercise. The expected results below are fixtures, not full solutions. Implement additional unseen cases yourself.

### Exercise 1 — Numeric or lexical order?

You receive numeric identifiers represented as strings. Accept only ASCII digit strings of length 1–6, preserving their original representations and occurrences. Sort by numeric value ascending; ties must retain arrival order. Do not silently strip spaces or accept negative numbers in this exercise. Validate all entries first.

- Normal input: `["10", "02", "2", "1", "0002"]`.
- Expected output: `["1", "02", "2", "0002", "10"]`.
- Boundary: `[]` returns `[]`; `["0"]` returns `["0"]`.
- Negative case: `["1", "2x"]` must be rejected; also try non-ASCII digits.

Explain why sorting strings directly and sorting a list of converted integers would each violate part of the contract. Independently change to descending numeric order while maintaining the relative order of equal numeric values.

### Exercise 2 — Stable log-event ordering

Given a list of `(service, event_id, severity)` tuples with unique event IDs and integer severity 0–5, sort by service ascending and severity descending. Retain arrival order for equal service and severity. Do not mutate the input. Use a tuple key in one solution and two stable passes in a second. The ordering of event IDs is intentionally not part of this contract.

| Service | ID | Severity |
|---|---|---:|
| api | e9 | 2 |
| worker | e1 | 5 |
| api | e3 | 5 |
| api | e2 | 5 |
| worker | e8 | 1 |

Expected IDs: `e3, e2, e9, e1, e8`. For reversed input, the first two IDs swap while other positions remain the same. Reject out-of-domain severity; decide and document the permitted service and ID format. Add one all-tied group and check stability in both directions. Explain why adding an event-ID key would change the requirement.

### Exercise 3 — Missing values without silent coercion

Sort sensor readings `(sensor_id, reading)` by numeric reading descending, with missing readings (`None`) last. Ties preserve input order. Accept integer readings only (not Booleans), or `None`; reject any other values. Given `[('S1', None), ('S2', -2), ('S3', 0), ('S4', None), ('S5', 4), ('S6', 0)]`, expect IDs `S5, S3, S6, S2, S1, S4`. Test all missing, all present, zero and invalid string values.

Explain why `reading or 0` cannot encode the missing-last policy. Implement a second version using an explicit named key; compare the two versions and justify which is easier to review.

### Exercise 4 — Inventory ordering and ownership

A local inventory report contains dictionaries with `sku`, `stock` and `warehouse`. Accept only nonempty bounded ASCII codes for SKU and warehouse, nonnegative integer stock, and a unique `(warehouse, sku)` pair. Reject malformed or conflicting records. Sort by warehouse ascending, stock ascending, SKU ascending. Return a new list of fresh dictionaries; preserve the original list and scalar values.

| SKU | Stock | Warehouse |
|---|---:|---|
| Z | 3 | W1 |
| B | 0 | W2 |
| A | 3 | W1 |
| C | 1 | W1 |

Expected `(warehouse, sku)` sequence: `(W1, C), (W1, A), (W1, Z), (W2, B)`. Test a duplicate pair, a negative stock, a Boolean stock, an empty list and two different input permutations. Modify a returned dictionary and confirm the input remains unchanged. State the limitation of shallow copying if the schema later gains nested data.

### Exercise 5 — Detect unstable and incomplete implementations

Write a test suite for a stable sort by integer score descending. The function must return every `(id, score)` occurrence exactly once per input occurrence, preserve equal-score relative order, and not mutate the input. Include duplicate tuples. For input `[('a', 3), ('b', 1), ('c', 3), ('a', 3)]`, expect `[('a', 3), ('c', 3), ('a', 3), ('b', 1)]`.

Make deliberate defective implementations: one reverses an ascending list, one removes duplicates, and one sorts the caller's list in place. Record the smallest counterexample that detects each. Verify the payload and multiplicity as well as order. Restore the correct implementation after the exercise. If identical records cannot be distinguished by their values, introduce separate occurrence labels in an additional test fixture to observe their relative order.

### Independent exercise evidence

For each exercise, retain a short text record with:

- Requirement and assumptions; input, output, error and ownership contracts.
- Pseudocode and manual trace of a tie or an invalid case.
- Implementation and Python version.
- Exact expected and observed outcomes for normal, boundary, invalid and independently chosen cases.
- A short complexity justification with stated assumptions.
- A defect you detected or a limitation that remains.

A successful example is not sufficient if you cannot explain why it works or adapt it without assistance. Do not edit the supplied reference examples to make your own solution appear correct.

## 14. Integrated mini-project — Deterministic ML evaluation report

### Problem and business context

An ML engineering team compares model-evaluation runs using synthetic scores. A reviewer needs a consistent report to investigate high-scoring and low-latency runs. Inputs may arrive in different orders. Build a small local Python function that validates records and returns a sorted report. This is an exercise in ordering, not model training, statistical model selection or a production release decision. A score alone is not proof of model quality; model evaluation requires comparable datasets, metric definitions, uncertainty and risk checks in later disciplines.

### Data and interface contract

Each record is a dictionary with exactly four fields:

| Field | Domain |
|---|---|
| `run_id` | Unique, case-sensitive 1–12 character ASCII alphanumeric/hyphen identifier |
| `model` | Nonempty 1–12 character ASCII alphanumeric/hyphen label |
| `score_bp` | Built-in integer 0–10,000 (basis points, 10,000 = 100%) |
| `latency_ms` | Built-in integer 0–60,000 (milliseconds) |

Input is a built-in list of at most 100 built-in dictionaries. Booleans are invalid integer fields. Reject missing/extra fields, duplicates and invalid domains with `ValueError`; do not coerce, silently drop or publish a partial report. Empty list is valid. Fields are immutable scalars; produce fresh dictionaries and a fresh output list. Input order and contents must not change even when validation fails.

Ordering is model ascending, score descending, latency ascending, run ID ascending. A run ID is the final unique tie-breaker, not a claim that one run is statistically better than another. Do not normalize labels implicitly. Within this defined schema, the ordering is deterministic across permutations. Output retains all records and their fields; a rank column is not required.

### Fixture

| run_id | model | score_bp | latency_ms |
|---|---|---:|---:|
| R4 | B | 9700 | 20 |
| R3 | A | 9500 | 30 |
| R2 | A | 9500 | 15 |
| R1 | A | 9500 | 15 |
| R5 | A | 9400 | 1 |
| R6 | B | 9700 | 10 |

Expected run IDs: `R1, R2, R3, R5, R6, R4`.

### Implementation milestones

1. Define `build_report(rows)` and write an input validator using a loop. Specify a bounded label helper. Do not use a sort exception as your only validation mechanism.
2. Write a named key function or a readable tuple expression. Explain the sign of each numeric component and the position of each field.
3. Implement a second version of the ordering on already validated working records using four stable passes in the correct sequence. Keep the two implementations independent enough that an accidental pass-order mistake is observable.
4. Derive expected results manually. Write tests for exact order, record multiplicity, payload equality, unchanged input, fresh dictionaries and permutation independence. Do not generate all expectations with the same key expression used by the implementation.
5. Add a failure detector for removal of the final tie-breaker. Use two runs with equal model, score and latency but reverse their arrival order. Also test an implementation that puts latency ahead of score.
6. Explain O(n log n) worst-case sorting time and O(n) logical storage under the bounded record model. Identify what changes if the report grows beyond the memory limit.

### Acceptance cases

| Case | Required outcome |
|---|---|
| Provided fixture | Exact six-ID sequence above |
| Reverse provided fixture | Same output |
| Empty input | `[]` |
| One run with score 0 and latency 0 | Retained, fresh dictionary |
| Two A runs, scores 10,000 and 0 | Highest score first even if slower |
| Duplicate run ID with different score | Reject whole batch |
| Score `True`, `-1`, `10001`, NaN or string | Reject whole batch |
| Latency `False`, `-1`, `60001` or `None` | Reject whole batch |
| Unknown field or missing model | Reject whole batch |
| 101 records | Reject whole batch |
| Modify returned `score_bp` | Original record unaffected |

All tests must pass before describing the exercise as completed. No code that publishes to a model registry, deploys a model, changes an external queue or sends data over a network is required. Your implementation remains a learner assignment. Keep it in a disposable local workspace, not a new scheduled repository or curriculum file.

### Technical defense

Explain how a stable sort differs from a canonical report. Why is a final unique ID necessary here but not in Exercise 2? Why is `(-score_bp, latency_ms)` insufficient as a global key? Why is it misleading to declare the first model best based on this report? Demonstrate changing the specification to latency ascending before score descending, and update your tests before implementation. Complete this change without AI.

## 15. Industry applications and architectural considerations

| Domain | Example ordering requirement | Engineering concern |
|---|---|---|
| Software engineering | Sort releases by validated version components | Textual ordering is not semantic version ordering |
| Data engineering | Grouped reporting by customer and transaction sequence | Input grain and duplicate policy must be explicit |
| Backend engineering | List API results by timestamp and unique ID | A complete tie-breaker is necessary but not sufficient for pagination consistency under concurrent writes |
| DevOps/SRE | Incidents by severity and recorded time | Time zone and timestamp normalization need a contract |
| ML engineering | Runs by metric and latency | Comparable evaluation inputs and reproducible tie-breakers |
| AI engineering | Retrieval candidates by score then document ID | Non-finite scores, tie handling, retrieval quality and model-specific score semantics |
| AI infrastructure | Jobs by priority and admission sequence | Starvation, concurrency, fairness and durable scheduling are separate concerns |

In a Python prototype, sorting a bounded list is often sufficient. In a larger system, ordering may belong to a database query, a search engine or a distributed data-processing system. Each layer may implement different collation, null ordering, consistency and tie behavior. Do not assume Python's ordering is automatically equivalent to that of SQL or a remote service. Define and test a shared contract at the boundary. A stable in-memory sort does not deliver durable queue semantics, solve distributed synchronization or guarantee consistent pagination while underlying records change.

This lesson establishes the conceptual tools for later modules. The stage project `01-group-and-deduplicate-order-records.md` will combine grouping and deduplication policies with deterministic presentation. This lesson's tie demonstration does not override that project's eventual uniqueness or conflict contract. Advanced DSA sorting algorithms, selection, distributed sorting, locale-aware collation, database indexes and production ranking evaluation remain in their owning curricula.

## 16. Safety, reproducibility and AI-assisted coding verification

Use synthetic records and bounded local workloads. Avoid expensive or untrusted key code. A key function is executable Python: never construct a lambda from untrusted strings using `eval`, and never accept a callable from an untrusted plugin simply to choose a sort field. If a future interface offers user-selectable sort keys, map a small allowlist of field names to known safe callables and directions. Validate authorization and resource limits separately in production systems.

Do not use the local 100-record limit as a security guarantee for arbitrary objects or raw payloads. It is a training constraint. A production interface also requires limits on serialized input size, processing time, field lengths, output size, concurrency and permitted operations. Avoid printing secrets, personal data, real transactions or sensitive model-evaluation artifacts in logs. The examples do not need external tools or access.

Record the interpreter version, platform, exact code, inputs, expected outputs and observed results. If a test fails, preserve the failing evidence before changing the implementation. If you use random shuffling for extra tests, record the seed or the explicit resulting permutation. Do not depend on unordered set iteration or on a specific hash seed as a substitute for a complete ordering rule.

### AI-assisted verification routine

First solve the two-pass exercise and ranking specification manually. If you subsequently ask an AI assistant to suggest code, preserve the initial requirement and tests unchanged. Review the generated diff line by line. Verify imports and APIs. Run your original tests plus a new independent tie fixture. A model might claim it preserved stability while returning `sorted(...)[::-1]`, or add a convenient `set` that removes occurrences. It might remove the final tie-breaker, alter the expected outputs, silently coerce invalid values or delete a failing assertion. Each is a correctness failure under the relevant contract.

Do not execute suggested shell commands, install unfamiliar packages, send real datasets to an assistant or permit external writes for these exercises. Keep independent holdout tests separate from generated implementation changes; these can be locally retained cases the assistant has not seen. Record whether each step was performed manually, AI-assisted, or independently verified. Require your own explanation and a no-AI modification before claiming mastery. More comprehensive agent permission, supply-chain and code-review controls are studied later in Roadmap 14.

## 17. Knowledge assessment and mastery gate

Answer these questions before checking the answer guide. Award one point per correct explanation (not merely a correct predicted value). The suggested passing threshold is 14/16, plus every critical item and practical gate below. This is a lesson-level proposed rubric, not a substitute for the approved module completion standard.

| No. | Question |
|---:|---|
| 1 | What are the results of `sorted([3, 1, 3])` and the original input after the call? |
| 2 | What does `list.sort()` return, and what happens to aliases? |
| 3 | Why is `sorted(["10", "2"])` different from numeric order? |
| 4 | What is a key function, and how many calls are made for n occurrences in a successful ordinary keyed sort? |
| 5 | Does `sorted()` deeply copy dictionaries? Explain a failure scenario. |
| 6 | Predict descending stable order for `[('a', 2), ('b', 1), ('c', 2)]` using the numeric key. |
| 7 | Why does reversing the result of an ascending sort not preserve stability? |
| 8 | Compare `('A', 9)` and `('B', 1)` and justify the result. |
| 9 | Which stable pass runs first for customer ascending then order ID ascending? |
| 10 | Design the key for score descending, latency ascending and ID ascending. |
| 11 | Why does `reverse=True` on the entire tuple not solve mixed directions? |
| 12 | How do you make missing values sort last without treating them as zero? |
| 13 | Why is sorting with NaN keys or mixed incomparable types risky? |
| 14 | Why is a stable sort not necessarily deterministic across input permutations? |
| 15 | Explain O(n log n) worst-case sort time and why in-place sorting need not use O(1) auxiliary space. |
| 16 | What independent test properties are needed beyond comparing two implementations? |

### Answer guide (consult after attempting)

1. Result `[1, 3, 3]`; original remains `[3, 1, 3]`.
2. Returns `None`; aliases observe the reordered shared list.
3. Strings compare by Unicode code points; first character `1` precedes `2`, not numeric magnitude.
4. A callable that extracts a comparison value from each input occurrence; n calls in a successful keyed sort.
5. No. A mutable dictionary shared between original and output can change both views and invalidate sorted order.
6. IDs `a, c, b`; the tied score-2 records retain their relative order.
7. Reversing the entire list reverses tied groups; `reverse=True` preserves their relative order.
8. `('A', 9)` comes first because the first unequal component is `A` versus `B`.
9. Order ID first, customer last; the stable final pass preserves secondary order within customer groups.
10. `(-score, latency, id)` for valid ordinary integer scores and comparable IDs.
11. It reverses all comparison priorities' directions, including fields that should remain ascending.
12. Use a missing flag first and a safe placeholder for missing values; choose a numeric direction only in the value component.
13. NaN lacks normal ordered comparisons; incomparable types may raise `TypeError`. Validate keys and establish explicit policies first.
14. Stability retains the encountered order of ties; that order may change between runs. A unique validated tie-breaker gives canonical ordering for fixed records.
15. Adaptive merge-based CPython sorting has O(n log n) worst-case comparison/rearrangement work under bounded costs; key storage and merge workspace may be O(n), even when reordering the input list.
16. Check exact fixtures, sortedness, multiplicity, payload preservation, stability or canonical ties, input ownership, boundary and invalid cases, and intentionally defective variants.

### Critical practical gate

- Correctly complete both guided labs, including the manual tuple trace and the reversed-pass counterexample.
- Pass the five exercises, with at least one independent variation per exercise and a recorded negative case.
- Implement the ML report mini-project and demonstrate its acceptance cases.
- Answer questions 2, 6, 9, 14 and 16 correctly: these are critical ownership, stability, priority, determinism and verification concepts.
- Independently change one ordering requirement and update the test oracle before changing code.
- Demonstrate at least one failed test for an intentionally wrong implementation and its corrected rerun.

If you fail a critical item, revisit the corresponding concept and construct a new small example. If you confuse tie stability and permutation independence, use two equal-score IDs in both arrival orders, first without and then with a unique tie-breaker. If you confuse pass order, trace the records on paper before running the program. If mutation is the gap, reproduce Example 2 and Example 3 and distinguish list identity from record identity. Repeat the relevant independent assessment with a fresh fixture. Do not mark the lesson mastered solely because reference examples ran successfully.

## 18. Summary and next topic

Sorting is an ordering contract. Python provides a returned list and an in-place interface; both preserve tie order for a stable sort. Key functions separate ordering from payload. Tuple keys encode primary and secondary priorities, and stable multi-pass sorts run from least to most significant key. Mixed directions require deliberate key design. Stable sorting preserves the given input order of ties, while canonical ordering requires explicit, consistent tie resolution across different inputs. Validation, ownership, resource limits and independent tests matter as much as concise syntax.

When you can explain and implement these rules independently, proceed to `09-nested-comprehensions-and-when-to-prefer-loops.md`, subject to the curriculum's applicable completion requirements. That lesson focuses on multiple iteration clauses, flattening, evaluation order and replacing overly complex comprehensions with explicit loops. Formal advanced sorting algorithms remain in the DSA stage.
