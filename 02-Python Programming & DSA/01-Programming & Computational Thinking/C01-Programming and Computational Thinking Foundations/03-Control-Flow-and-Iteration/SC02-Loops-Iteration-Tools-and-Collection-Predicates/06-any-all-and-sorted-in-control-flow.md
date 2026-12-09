# 06 — `any()`, `all()` and `sorted()` in Control Flow

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC02-Loops-Iteration-Tools-and-Collection-Predicates/`  
**Level:** Beginner → independent foundational programming  
**Estimated study time:** 3–4 hours, plus independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

A data-processing program frequently needs to answer questions about an entire collection rather than just one element. Is at least one order invalid? Does every order contain the required fields? Is the batch nonempty? Can the same validated records be reported in a predictable order? These questions require different operations. The first two are predicates (tests with a Boolean result); the third is a separate business rule; the fourth is a transformation that produces a new collection.

Imagine a batch of three orders. Two are correct and one has a negative amount. Approving the batch because at least one order is valid would be a serious logic mistake. Conversely, rejecting a valid order because its amount is zero confuses the meaning of a business value with Python's truth-value rules. Sorting the records before validating them can introduce failures when required fields are missing or when their types cannot be compared. This lesson teaches you to keep each responsibility distinct.

By the end, you should be able to:

- Distinguish existential tests, universal tests and ordering transformations.
- Explain the arguments, return values and execution behavior of `any`, `all` and `sorted`.
- Translate an explicit search loop into a collection predicate without changing its meaning.
- Predict evaluation counts, skipped work and remaining iterator contents.
- Handle empty, missing, false, zero and invalid values according to a contract.
- Use a simple generator expression and explain the difference from an eager list of results.
- Use a sort key, descending order and stable tie handling; distinguish ordering from reversal.
- Validate a small bounded batch before producing an ordered report.
- Independently implement, trace, test and defend a variation of the guided exercise.

### 1.1 Prerequisite diagnostic

Review Module 02's values, lists, dictionaries, tuples, comparisons, truthiness and missing values. In this module revisit [File 02](../SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md), [File 03](03-for-while-loops-and-loop-control.md), [File 04](04-range-enumerate-zip-and-reversed.md) and [File 05](05-nested-loops-break-continue-pass-and-loop-else.md).

Before proceeding, write predictions for `bool(0)`, `bool("0")`, `"id" in {"id": None}`, `None is None`, and the number of iterations in `for x in []`. Check them against the interpreter: False, True, True, True and zero iterations, respectively. If you cannot explain why the third expression is True, revisit dictionary membership: membership checks keys, not the associated values.

### 1.2 Safe learning setup

Use a scratch directory, a supported Python interpreter compatible with the Python 3.12 baseline, and synthetic data only. Record your actual interpreter with `python --version` (or `python3 --version`). No external packages, network access, accounts or credentials are needed. Each complete Python block below is an independent script unless explicitly noted. Save one block at a time as `example.py` and run `python example.py`. The `text` blocks contain predicted output, not evidence from your computer. The lab's small functions are a preview used to make repeatable tests possible; systematic function design belongs to Module 04. Generator syntax and key callables are introduced only to the depth needed here.

## 2. Predicates, truthiness and quantifiers

A predicate expresses a property that can be judged true or false. For example, `amount >= 0` tests whether an amount is nonnegative. A collection predicate combines the results of a property applied to multiple elements. The existential question asks whether there is at least one satisfying element; the universal question asks whether every element satisfies the property.

| Question | Python expression | Result type |
|---|---|---|
| Is one or more amount negative? | `any(a < 0 for a in amounts)` | `bool` |
| Is every amount nonnegative? | `all(a >= 0 for a in amounts)` | `bool` |
| Are there amounts to process? | `bool(amounts)` for a list | `bool` |
| What are the amounts in increasing order? | `sorted(amounts)` | `list` |

The distinction between a predicate and a transformation is essential. A predicate discards the individual results in favor of a single answer. Sorting retains the items, but rearranges them. Neither predicate identifies the offending row, counts failures, or proves that a collection is nonempty unless its stated property implies that fact. Sorting does not validate, deduplicate or approve records.

### 2.1 Truth-value testing is not type or domain validation

Python's ordinary built-in values such as `None`, `False`, numerical zero and empty containers are falsy. Nonempty strings and containers are truthy even when their contents look false. Objects can customize truth-value testing; a truth test can raise an exception. A predicate over arbitrary objects is therefore not a substitute for a validated input contract.

```python
values = [0, 1, -1, "", "0", "False", [], [0], None, False]
for value in values:
    print(repr(value), bool(value))
```
Expected output:
```text
0 False
1 True
-1 True
'' False
'0' True
'False' True
[] False
[0] True
None False
False False
```

Zero may be a perfectly valid inventory quantity, feature value or order amount. A negative integer is truthy even though it may violate a nonnegative-value rule. Use a property that describes the domain, such as `type(amount) is int and amount >= 0`, rather than relying on the object's truthiness. The exact type check here is a deliberate restriction for a small contract: `bool` is a subclass of `int`, so an ordinary `isinstance(value, int)` test would also admit `True` and `False`. In other applications accepting subclasses may be appropriate; specify that choice.

## 3. `any()` — the existential predicate

### 3.1 Signature and conceptual execution

`any(iterable)` accepts one iterable. It returns a Boolean, not the first truthy value. It requests items in iteration order and checks their truth values. It can stop immediately once one item is truthy. If the iterable finishes before such a value appears, the result is False. No predicate argument is accepted: construct the iterable of predicate results yourself.

Conceptual pseudocode (not Python):

```text
FOR each item in the iterable:
    IF item is truthy:
        RETURN True
RETURN False
```

Compare an explicit search with the built-in version. Both use a finite list and the same domain property.

```python
amounts = [120, 0, -5, 90]
invalid_found = False
for amount in amounts:
    if amount < 0:
        invalid_found = True
        break
print(invalid_found)
print(any(amount < 0 for amount in amounts))
```
Expected output:
```text
True
True
```

Dry run: the first two predicate results are False; the third is True. The fourth comparison is not needed. The result says that a negative amount exists, not that its index is 2. If you need the offending row, use an explicit search that retains the row or index, as in File 05.

### 3.2 Evaluation trace and short-circuiting

The following uses a small helper function to expose which items were actually checked. `def` introduces a callable; its body executes only when called; `return` supplies the result. Function design is covered in the next module.

```python
def invalid(amount):
    print("Check", amount)
    return amount < 0

print("Result:", any(invalid(a) for a in [10, 0, -2, 7]))
```
Expected output:
```text
Check 10
Check 0
Check -2
Result: True
```

| Requested item | Predicate result | Continue? |
|---:|---|---|
| 10 | False | Yes |
| 0 | False | Yes |
| -2 | True | No |
| 7 | Not evaluated | — |

Notice that the call to `print("Result:", ...)` does not occur until the arguments are ready. The helper's prints happen first. When using such diagnostics in real code, avoid printing sensitive input records. Here every number is synthetic.

### 3.3 Use cases and limitations

Use `any` for early detection: at least one failed health check, at least one transaction outside a range, at least one missing feature, at least one unsupported event kind. It is a good fit when the only required result is yes or no. If a complete diagnostic report is required, a short-circuit predicate is insufficient because it deliberately skips the remaining checks. A full reporting loop should evaluate all applicable items and collect their failure reasons, after enforcing input size and safety limits.

Do not confuse `any([0, 0, 0])` with a nonempty check. A list containing three zeroes is nonempty, yet no element is truthy. Also avoid `any(amounts) > 100`: the built-in has already reduced the collection to True or False before the comparison; it cannot test each amount against 100.

## 4. `all()` — the universal predicate

### 4.1 Signature and conceptual execution

`all(iterable)` accepts one iterable and returns a Boolean. It requests successive items and stops at the first falsy item, returning False. If it reaches exhaustion without finding a falsy item, it returns True. Thus the result of `all` is True for an empty iterable.

```text
FOR each item in the iterable:
    IF item is falsy:
        RETURN False
RETURN True
```

```python
amounts = [120, 0, -5, 90]
all_valid = True
for amount in amounts:
    if amount < 0:
        all_valid = False
        break
print(all_valid)
print(all(amount >= 0 for amount in amounts))
```
Expected output:
```text
False
False
```

The result is False after examining the third element. This is a successful detection of a counterexample, not a runtime failure. If the required condition is universal, even one counterexample is sufficient to reject it.

### 4.2 Field existence versus field value

An order record is represented by a dictionary. Suppose `order_id`, `amount` and `status` are required. A key may exist with a missing or invalid value. The following three checks answer separate questions.

```python
required = ("order_id", "amount", "status")
order = {"order_id": 4, "amount": 0, "status": None}
print(all(field in order for field in required))
print(all(order[field] is not None for field in required))
print(all(order[field] for field in required))
order["status"] = "paid"
print(all(order[field] is not None for field in required))
print(all(order[field] for field in required))
```
Expected output:
```text
True
False
False
True
False
```

The first test only checks membership. The second rejects `None`, but does not validate types or ranges. The third incorrectly rejects a zero amount for the contract in this lesson. Direct indexing is safe in this example because all three keys are known to exist. In a validation pipeline, check existence first or guard access with membership, then apply field-specific rules. A `get()` call without a sentinel cannot distinguish an absent key from a key explicitly mapped to `None`; sometimes that distinction is important.

### 4.3 Universal tests across multiple records

A nested iteration can ask whether every row contains every required field. Read `all(all(field in row for field in required) for row in rows)` from the inside out. The inner predicate describes one row; the outer predicate combines results for the batch. This is equivalent to testing for the absence of a missing required field anywhere in the batch, provided both approaches examine the same data and predicates complete normally.

```python
required = ("id", "amount")
rows = [{"id": 1, "amount": 0}, {"id": 2}]
print(all(all(field in row for field in required) for row in rows))
print(any(any(field not in row for field in required) for row in rows))
```
Expected output:
```text
False
True
```

These checks assume that every row is a dictionary. If arbitrary row shapes are possible, validate them before checking membership. When nested predicates become difficult to read, use named intermediate results or explicit loops. A concise line is not automatically a clear line.

## 5. Empty inputs, negation and evaluation boundaries

### 5.1 The empty collection rules

```python
for flags in ([], [False], [True], [False, True], [True, True]):
    print(flags, any(flags), all(flags))
```
Expected output:
```text
[] False True
[False] False False
[True] True True
[False, True] True False
[True, True] True True
```

`any([])` is False because there is no witness to a true property. `all([])` is True because there is no counterexample. In logic this is called vacuous truth. It is not a Python defect. It is often a business-rule trap: an empty batch with no invalid records is not necessarily a batch that is ready for processing.

For a list, `bool(batch) and all(...)` can require nonemptiness and a universal property simultaneously. If the batch may be an arbitrary iterator, `bool(batch)` does not generally establish that it has items. A generator object is truthy even after it is exhausted. For bounded list-based inputs, use an explicit nonempty guard. For streams, define an explicit first-item or counting protocol in the later streaming lessons; do not materialize an unbounded stream just to find out whether it is empty.

```python
orders = []
print(all(amount >= 0 for amount in orders))
print(bool(orders) and all(amount >= 0 for amount in orders))
orders = [0]
print(bool(orders) and all(amount >= 0 for amount in orders))
```
Expected output:
```text
True
False
True
```

### 5.2 Negation and De Morgan's laws

For a finite collection and a normally completing Boolean property P, these statements are logically equivalent:

- No item satisfies P: `not any(P(x) for x in items)` and `all(not P(x) for x in items)`.
- Not every item satisfies P: `not all(P(x) for x in items)` and `any(not P(x) for x in items)`.

These laws concern the same values and property. Do not compare two expressions by feeding them the same already partially consumed iterator, or by using a predicate whose result changes with time or side effects. Both laws hold on the empty collection as well. Neither implies a nonempty collection.

```python
for amounts in ([], [0, 20], [0, -1], [-5]):
    no_negative = not any(a < 0 for a in amounts)
    all_nonnegative = all(a >= 0 for a in amounts)
    print(amounts, no_negative, all_nonnegative)
```
Expected output:
```text
[] True True
[0, 20] True True
[0, -1] False False
[-5] False False
```

The complementary comparisons in this example are valid for integers. Do not generalize `not (x < 0)` to `x >= 0` for all possible Python objects or floating-point special values. For example, NaN can make both comparisons false. The guided lab uses only bounded exact integers.

## 6. Generator expressions and iterable consumption

### 6.1 Eager versus lazy evaluation

A list expression such as `[amount < 0 for amount in amounts]` constructs all Boolean results before the function receives the list. A generator expression such as `(amount < 0 for amount in amounts)` supplies results on demand. When a generator expression is the sole argument of a call, its own parentheses can be omitted, as in `any(amount < 0 for amount in amounts)`. The leftmost iterable expression is evaluated when the generator expression is constructed; the body is evaluated as values are requested. Laziness does not postpone every operation in the expression.

```python
def negative(amount):
    print("Check", amount)
    return amount < 0

amounts = [4, -2, 9]
print("Eager")
print(any([negative(a) for a in amounts]))
print("Lazy")
print(any(negative(a) for a in amounts))
```
Expected output:
```text
Eager
Check 4
Check -2
Check 9
True
Lazy
Check 4
Check -2
True
```

The answer is the same, but the executed work differs. If the final predicate raises an exception, the eager version may raise while the lazy version never reaches it. Therefore, changing eager evaluation to lazy evaluation is not always behavior-preserving when side effects or exceptions matter. A good validation predicate should be predictable, cheap and free of external writes. Do not use short-circuit behavior to conceal an error in a later row when your contract requires full validation.

### 6.2 Iterator reuse is a state-management issue

```python
source = iter([0, 5, 0, 7])
print(any(source))
print(next(source))
print(all(source))
print(list(source))
```
Expected output:
```text
True
0
True
[]
```

The first call consumes 0 and 5. `next` consumes the third element (0). `all` then checks only 7 and reaches exhaustion. The final list is empty. `any` and `all` do not rewind an iterator. On a list, each separate call obtains a new iterator; on an existing iterator, each call continues from its current position. A common engineering bug is to validate a stream and then attempt to process the same stream as though validation had not consumed any records.

### 6.3 Do not test a generator object instead of its values

```python
checks = (number > 0 for number in [-1, -2])
print(bool(checks))
print(any(checks))
print(bool(checks))
print(list(checks))
```
Expected output:
```text
True
False
True
[]
```

The object itself is not a summary of its contents. This also explains why `all((a > 0 for a in row) for row in rows)` is incorrect for checking nested numeric values: the outer function sees generator objects rather than their Boolean results. Wrap the inner generator in its own predicate when that is the intended meaning. An empty row still needs its own nonempty rule if the domain requires one.

### 6.4 Termination and exceptions

An existential predicate can finish on an infinite source if a witness appears; a universal predicate can finish if a counterexample appears. If neither decisive item appears and the source never ends, the call may not return. Never deliberately run an unbounded example. Both functions propagate an encountered iteration or truth-test exception rather than converting it to False. Separate a negative answer from a failure to compute the answer. In production, a finite input budget, deadline and cancellation strategy may be needed; here we restrict the lab to a finite list of at most 100 rows.

## 7. `sorted()` — ordering is a transformation

### 7.1 Signature and return value

The call form is `sorted(iterable, /, *, key=None, reverse=False)`. The iterable is positional-only in the Python baseline; `key` and `reverse` are optional keyword-only arguments. It creates a new list containing the input items in sorted order. It accepts finite iterable inputs, not only lists. With no key, it compares items directly. A list's `.sort()` method instead changes the original list and returns `None`.

```python
amounts = [40, 10, 30, 10]
print(sorted(amounts))
print(sorted(amounts, reverse=True))
print(amounts)
print(sorted((3, 1, 2)))
print(sorted([]))
result = amounts.sort()
print(result, amounts)
```
Expected output:
```text
[10, 10, 30, 40]
[40, 30, 10, 10]
[40, 10, 30, 10]
[1, 2, 3]
[]
None [10, 10, 30, 40]
```

Duplicates are retained. The new list contains references to the original items, not recursively copied objects. For nested dictionaries, changing a dictionary through the sorted result can change the dictionary visible in the original input. The function itself does not reorder the original list; however, a custom comparison or key callable could have side effects. Use side-effect-free keys in ordinary code.

### 7.2 Sorting versus reversing versus testing

```python
values = [3, 1, 2]
print(list(reversed(values)))
print(sorted(values, reverse=True))
print(bool(sorted(values)))
print(values == sorted(values))
```
Expected output:
```text
[2, 1, 3]
[3, 2, 1]
True
False
```

Reversal follows positions in the input; descending sorting follows comparisons. `if sorted(values):` checks whether the new list is nonempty, not whether the original list is sorted. The equality comparison in the final line works for this list of ordinary integers. For simply checking monotonicity, it is more efficient to compare adjacent items and stop at the first inversion; the independent exercises ask you to implement that solution without sorting. Equality to a sorted list also requires a compatible input type and meaningful equality semantics.

### 7.3 Key functions and stable sorting

A key callable accepts one element and computes a comparison value. The original element remains in the result; the key is not the replacement element. In a successful ordinary sort, the key is computed once per input item. A key should not change during the operation. You can use an existing callable such as `str.casefold`, or a small named function. A `lambda` is a short anonymous function; detailed syntax and first-class callable design are deferred to Module 04. This lesson uses named helpers in the practical lab to make the policy visible.

```python
records = [("O3", 20), ("O1", 10), ("O2", 20), ("O4", 10)]
def amount_key(record):
    print("Key", record[0])
    return record[1]

print(sorted(records, key=amount_key))
```
Expected output:
```text
Key O3
Key O1
Key O2
Key O4
[('O1', 10), ('O4', 10), ('O3', 20), ('O2', 20)]
```

The equal-amount records retain their relative input order. This is stability. Stability is useful when the input order carries meaning (e.g., arrival order among equal-priority items). It remains guaranteed with `reverse=True`. Do not confuse stability with determinism independent of input order: changing the original order of tied items can change the sorted result. If the contract requires the same ordering for every permutation, choose a unique comparison key or an explicit tie-break rule. In the lab we reject duplicate IDs and sort by that unique ID. In later lessons you will learn multi-key sorting in greater depth.

```python
names = ["z", "A", "a", "B"]
print(sorted(names))
print(sorted(names, key=str.casefold))
print(sorted(names, key=str.casefold, reverse=True))
```
Expected output:
```text
['A', 'B', 'a', 'z']
['A', 'a', 'B', 'z']
['z', 'B', 'A', 'a']
```

Default string ordering is lexicographic by Unicode code points; it is not a guarantee of language-specific dictionary order. Case folding is useful for case-insensitive matching, but not a replacement for locale-aware collation. Also note that sorting a dictionary directly sorts its keys; to sort key-value records, explicitly use its items or a separate record list.

### 7.4 Invalid keys and mixed types

Integers, strings and missing values are not necessarily mutually orderable. A batch `[2, "10", None]` cannot be sorted using the default order in Python 3. Validate and normalize input based on its contract before sorting, rather than converting all values to strings as a workaround. Numeric text sorted as text gives lexicographic, not numeric, order. Missing values need an explicit admission or ordering policy. NaN is unordered in the usual numeric sense; reject or handle it explicitly if the domain needs total ordering.

```python
print(sorted(["10", "2", "1"]))
print(sorted(["10", "2", "1"], key=int))
print(sorted({3: "c", 1: "a", 2: "b"}))
```
Expected output:
```text
['1', '10', '2']
['1', '2', '10']
[1, 2, 3]
```

The second result is still a list of strings. `key=int` converts only comparison keys, and can fail for unparseable text. The lab avoids that risk by requiring integers at the boundary.

## 8. Complexity, internal mechanisms and engineering decisions

The conceptual implementation of each predicate obtains an iterator, requests items, performs truth tests and either returns early or continues. The built-ins implement that behavior without a Python-level loop written by you. The exact interpreter implementation is not a portable guarantee of speed. `sorted` collects input items into a list and orders them by comparisons, using the optional extracted keys. CPython uses an adaptive stable comparison sort that can exploit already ordered runs. You do not need to implement its algorithm in this module.

For a finite collection of n ordinary bounded-size items, assuming constant-time iteration, predicate and comparison operations:

| Operation | Best case | Worst case | Additional storage intuition |
|---|---|---|---|
| `any`/`all` with a lazy predicate | O(1), decisive first item | O(n) | O(1) for simple generator state and reducer, excluding source and predicate internals |
| Predicate with eager list | O(n) to build list | O(n) | O(n) for results list |
| `sorted` on CPython | O(n) for favorable ordered inputs | O(n log n) | O(n) output references and potentially linear auxiliary storage |
| Full validation report | O(n) if each record checked | O(n) | Up to O(n) diagnostics |

For empty input, predicates perform zero item tests; a successful empty sort returns a new empty list. Complexity describes growth, not an actual latency measurement. Large integers, long strings, expensive keys, I/O and custom objects change the cost model. Sorting still needs to consume the entire finite input even when it is already sorted; `sorted` is not a lazy iterator. Do not apply it to a source that may never end. When only the minimum or maximum is needed, `min`/`max` avoid a full sort (with a suitable empty-input rule). When only the existence of an item is needed, `any` avoids sorting and can stop early.

A useful decision sequence is:

```text
Need a Boolean answer about a collection?
  Yes: at least one -> any
       every item  -> all
       actual records, count or diagnostics -> explicit processing loop
  No:  need ordered output -> sorted (bounded finite input)
       need only one extremum -> min/max
       need reverse traversal -> reversed
Before publishing any result, apply required nonempty, shape and domain checks.
```

Industry application examples (illustrative, not production implementations):

- Software engineering: reject a configuration if any required endpoint is missing; use explicit type checks so a nonempty string such as `"false"` cannot masquerade as a Boolean.
- Data engineering: admit only bounded, schema-valid rows into a downstream transformation; sort a small error summary by a known identifier for reproducibility, not an unbounded raw stream.
- ML engineering: check that every feature vector has the expected dimensions and contains acceptable values; treat NaN and missingness according to the actual feature contract. A nonempty dataset with labels is a separate requirement from checking individual labels.
- AI engineering: detect any disallowed requested operation before performing side effects; verify every required approval against explicit fields, not against the truthiness of an approval object. These predicates alone are not authorization, a security boundary, or a substitute for policy enforcement.

## 9. Guided practical lab — bounded order validation and deterministic reporting

**Difficulty:** Foundational integration. **Purpose:** use `any`, `all`, explicit guard clauses and `sorted` in one complete workflow. **Prerequisites:** sections 2–8, lists, dictionaries, sets, type checks, comparisons, loop control. Use only synthetic data. No actual financial decisions, external writes or user records are involved.

### 9.1 Requirements and input/output contract

A small order-processing application must reject invalid batches before it publishes a report. This is a deliberately simple teaching policy; it does not define actual financial or enterprise requirements.

Input: a built-in list of 1–100 built-in dictionaries. Each dictionary must contain `order_id`, `amount` and `status`. Extra fields are ignored. `order_id` must be an exact integer from 1 to 9999 inclusive; `amount` is an exact integer from 0 to 100000 inclusive (synthetic minor currency units); `status` must be an exact string equal to `paid` or `pending`. IDs must be unique within the batch. Boolean values are not admitted as integers. No conversion or guessing is performed. The contract covers inert built-in synthetic values, not hostile custom Python objects or concurrent mutation.

Output: a pair `(decision, rows)`. On acceptance, the decision is `accepted` and rows are a new list of tuples `(order_id, amount, status)` ordered by increasing ID. On rejection, rows are always empty and the decision is one of the error strings below. There is no partial accepted report. Input is not mutated. The output tuple values are immutable under this bounded contract.

| Priority | Rule | Decision if violated |
|---:|---|---|
| 1 | Exact list type | `invalid_batch` |
| 2 | Nonempty | `empty_batch` |
| 3 | At most 100 rows | `batch_too_large` |
| 4 | Every row is an exact dictionary | `invalid_row` |
| 5 | Every row contains all required fields | `missing_field` |
| 6 | Every required value meets its domain rule | `invalid_value` |
| 7 | Every ID is unique | `duplicate_id` |

This precedence is global: for example, if one row has missing fields and another has an invalid value, the batch returns `missing_field` regardless of the order of these rows. This is a single-category rejection report, not a complete list of all violations. Full diagnostics would require a different output contract. Sorting does not prove that records are valid or that IDs are unique.

### 9.2 Decomposition and pseudocode

1. Reject invalid batch shape, emptiness and oversize lists before examining rows.
2. Ask whether any row has the wrong type; reject if so.
3. Ask whether all rows contain all three keys; reject otherwise.
4. Ask whether any row violates the value contract. Protect comparisons with type guards.
5. Use a set of IDs to check uniqueness. Do not deduplicate away invalid input.
6. Create ordered tuples only after every validation stage passes.

```text
START
  batch shape, size and nonempty checks
  IF any row has invalid shape: reject
  IF NOT all rows contain all required fields: reject
  IF any row has an invalid field value: reject
  IF unique ID count differs from batch length: reject
  sort validated records by unique ID
  project to report tuples
  return accepted report
END
```

For the input `[{order_id: 7, amount: 0, status: pending}, {order_id: 2, amount: 30, status: paid}]` (pseudocode notation), expect `accepted` with rows `(2, 30, "paid")`, `(7, 0, "pending")`. A zero amount is valid; neither paid nor pending status determines acceptance on its own. For an empty list expect `empty_batch`, not `accepted`. Predict each result before executing.

### 9.3 Guided reference implementation

Read the helper function as a named predicate. The Boolean operators stop before unsafe comparisons when the type guard fails. The `all` field-presence check is intentionally completed before the value-validation stage begins. The key function extracts one ID from a previously validated row.

```python
# GUIDED LAB — reusable implementation for local verification only.
REQUIRED = ("order_id", "amount", "status")
MAX_ROWS = 100


def invalid_value(row):
    return not (
        type(row["order_id"]) is int
        and 1 <= row["order_id"] <= 9999
        and type(row["amount"]) is int
        and 0 <= row["amount"] <= 100000
        and type(row["status"]) is str
        and row["status"] in ("paid", "pending")
    )


def order_key(row):
    return row["order_id"]


def validate_and_report(orders):
    if type(orders) is not list:
        return "invalid_batch", []
    if not orders:
        return "empty_batch", []
    if len(orders) > MAX_ROWS:
        return "batch_too_large", []
    if any(type(row) is not dict for row in orders):
        return "invalid_row", []
    if not all(all(field in row for field in REQUIRED) for row in orders):
        return "missing_field", []
    if any(invalid_value(row) for row in orders):
        return "invalid_value", []

    seen_ids = set()
    for row in orders:
        seen_ids.add(row["order_id"])
    if len(seen_ids) != len(orders):
        return "duplicate_id", []

    report = []
    for row in sorted(orders, key=order_key):
        report.append((row["order_id"], row["amount"], row["status"]))
    return "accepted", report


sample = [
    {"order_id": 7, "amount": 0, "status": "pending"},
    {"order_id": 2, "amount": 30, "status": "paid"},
]
print(validate_and_report(sample))
print(validate_and_report([]))
print(validate_and_report([{"order_id": 1, "amount": 10}]))
```
Expected output:
```text
('accepted', [(2, 30, 'paid'), (7, 0, 'pending')])
('empty_batch', [])
('missing_field', [])
```

### 9.4 Trace the stages before running

| Stage | Valid sample | Sample with one missing status |
|---|---|---|
| Type and size | Pass | Pass |
| Any malformed row? | False | False |
| All fields present? | True | False |
| Any invalid value? | False | Not executed |
| Unique IDs? | True | Not executed |
| Sort and publish | Accepted, IDs 2 and 7 | Rejected, empty report |

The nested universal check may stop at the first missing key. That is enough to determine the rejection category. It cannot tell us which other keys are missing. Requiring deterministic error precedence does not require evaluating every possible later error. For example, malformed row shapes have higher priority than missing fields, so the complete shape pass occurs first. Each pass performs work proportional to batch size in the worst case; the number of passes is fixed. The sorting cost dominates asymptotically on accepted batches, assuming constant-cost comparisons of bounded IDs. The seen-ID set and output list require linear storage; ordinary hash-set insertion is expected constant time, not a universal worst-case guarantee. The fixed 100-row bound limits work in this exercise.

### 9.5 Acceptance cases and repeatable checks

Use the implementation from §9.3 in a scratch script. Append the next block to the same script (it depends on `validate_and_report`). Write predictions before executing it. The helper `order` creates a new synthetic record for each call; no external data is loaded. The tests use explicit checks so running Python with optimizations does not disable them.

```python
# GUIDED LAB TESTS — append to the implementation block.
def order(i=1, a=0, s="paid"):
    return {"order_id": i, "amount": a, "status": s}


cases = [
    ("01 single zero", [order()], ("accepted", [(1, 0, "paid")])),
    ("02 sort IDs", [order(2, 8), order(1, 4)], ("accepted", [(1, 4, "paid"), (2, 8, "paid")])),
    ("03 maximums", [order(9999, 100000, "pending")], ("accepted", [(9999, 100000, "pending")])),
    ("04 extra key", [dict(order(), note="ignored")], ("accepted", [(1, 0, "paid")])),
    ("05 empty", [], ("empty_batch", [])),
    ("06 tuple", (order(),), ("invalid_batch", [])),
    ("07 None", None, ("invalid_batch", [])),
    ("08 too many", [order(i) for i in range(1, 102)], ("batch_too_large", [])),
    ("09 bad row", [order(), None], ("invalid_row", [])),
    ("10 missing id", [{"amount": 1, "status": "paid"}], ("missing_field", [])),
    ("11 missing amount", [{"order_id": 1, "status": "paid"}], ("missing_field", [])),
    ("12 missing status", [{"order_id": 1, "amount": 1}], ("missing_field", [])),
    ("13 low id", [order(0)], ("invalid_value", [])),
    ("14 high id", [order(10000)], ("invalid_value", [])),
    ("15 negative amount", [order(a=-1)], ("invalid_value", [])),
    ("16 large amount", [order(a=100001)], ("invalid_value", [])),
    ("17 bool id", [order(True)], ("invalid_value", [])),
    ("18 bool amount", [order(a=False)], ("invalid_value", [])),
    ("19 string amount", [order(a="0")], ("invalid_value", [])),
    ("20 None status", [order(s=None)], ("invalid_value", [])),
    ("21 unknown status", [order(s="PAID")], ("invalid_value", [])),
    ("22 duplicate", [order(), order(1, 5)], ("duplicate_id", [])),
    ("23 missing before value", [order(a=-1), {}], ("missing_field", [])),
    ("24 shape before missing", [{}, 5], ("invalid_row", [])),
    ("25 value before duplicate", [order(), order(1, -1)], ("invalid_value", [])),
    ("26 float amount", [order(a=0.0)], ("invalid_value", [])),
]

passed = 0
for name, batch, expected in cases:
    actual = validate_and_report(batch)
    if actual != expected:
        raise AssertionError((name, expected, actual))
    passed += 1
print("Passed:", passed)
```
Expected final line (in addition to the three implementation demo lines):
```text
Passed: 26
```

Do not stop at the printed count. Independently check that the acceptance tests cover all documented rules, including both sides of inclusive bounds and precedence. Add the maximum valid 100-row case in descending input order, compare every output tuple against an independently written expected sequence, and verify that the original batch remains unchanged. Change only the local scratch implementation to deliberately remove the empty guard; run the original tests unchanged and observe which case fails. Restore the correct version and repeat for a reversed sort. Do not edit the tests to match incorrect behavior. Keep the original reference untouched.

### 9.6 Common debugging mistakes and remediation

| Symptom | Likely cause | Investigation |
|---|---|---|
| Empty batch accepted | Relying on `all` alone | Test the empty list and write the nonempty rule separately |
| Zero amount rejected | Using truthiness instead of the amount domain | Compare zero with the inclusive bounds |
| `KeyError` during validation | Accessing fields before checking membership | Trace which stage accessed the missing key |
| Boolean amount accepted | Treating all `int` subclasses as acceptable | Re-read exact-type rule |
| Duplicate ID disappears | Sorting or deduplicating instead of rejecting | Compare the original count with unique IDs |
| Output appears out of order | Sorting by wrong key or reversing | Check complete ordered tuple sequence |
| Wrong error category on permutation | Validation is interleaved per row | Test two errors in both input orders |

Expected deliverables: your scratch source, predictions, trace table, test results, independent 100-row case, one deliberately failing test run and repaired run. Include Python version, exact command, actual output, and any mismatch. No learner mastery is established by copying the reference implementation alone. To pass the guided exercise, all 26 checks and your independent boundary case must pass, the input must remain unchanged, and you must explain why the empty guard and the membership stage are necessary.

## 10. Independent programming exercises — do not read or request complete solutions first

For each exercise: write the input/output contract and expected cases, create pseudocode, implement without AI, execute and compare, debug using trace evidence, then defend your decisions. Use bounded synthetic inputs, no network or real records. Hints are optional and should be read progressively only after an attempt. Submit scripts, expected and observed outputs, and a short complexity explanation. The cases below are specifications, not claims of execution. Use explicit failure checks. Do not alter the required outcomes after seeing your program's output.

### Exercise A — Feature batch admission (beginner)

**Objective:** distinguish empty batches from valid zero values and use `all` and `any` appropriately. Input: an exact list containing 1–20 exact integers, each from -10 to 10. Output `ready` if admitted, `empty` for an empty list, `invalid` for a wrong type, oversize list or invalid element. Check outer type before length; zero is valid. For `[0, -10, 10]` expect `ready`, `[]` → `empty`, `[True]` → `invalid`, `[11]` → `invalid`, and `(0,)` → `invalid`. Add at least six cases including exactly 20 items, 21 items and a late invalid element. First hint: separate batch-level checks. Second hint: formulate the property for one element and then quantify it over the list. Trace a late failure. Acceptance: every specified and independently designed case passes; explain why `all(batch)` is incorrect. State worst-case predicate work and why the bound matters.

### Exercise B — Short-circuit auditor (intermediate)

**Objective:** measure which predicate evaluations occur. Input: a bounded list of up to 20 exact Booleans and a mode string `any` or `all`; assume those are already validated. Output `(result, checked_count)` using a helper that records one observation per item. Implement with an explicit loop, then with a lazy generator expression plus the chosen built-in, using fresh state for each run. For `[False, True, False]` expect `(True, 2)` in `any` mode and `(False, 1)` in `all` mode. For `[]`, expect `(False, 0)` and `(True, 0)` respectively. For `[True, True]` in `all` mode expect `(True, 2)`. Use all Boolean sequences of length 0–4 (31 sequences) to compare the implementations in both modes. First hint: decide the terminating value for each mode. Second hint: increment or append at the point an item is actually examined, not when the source is constructed. Acceptance: complete result and count equality on all cases, with a trace explaining why eager evaluation may produce different counts. Avoid relying on interpreter timing.

### Exercise C — Stable priority report (intermediate)

**Objective:** sort using a key and preserve original tie order. Input: a list of 0–20 synthetic tuples `(ticket_id, priority)`; IDs are unique nonempty ASCII strings and priorities are exact integers 0–3; assume valid inputs for this exercise. Output a new list ordered by descending priority, preserving relative order of equal-priority input tickets. Example `[('B', 2), ('A', 3), ('C', 2), ('D', 0)]` → `[('A', 3), ('B', 2), ('C', 2), ('D', 0)]`. Add cases for empty, single, all equal, already ordered, reversed and maximum size. First hint: key extracts priority, not the whole tuple. Second hint: descending order need not reverse ties. Acceptance: input unchanged, no dropped tickets, correct priority ordering and stable ties. Extend the requirement on paper: what if ordering must be independent of input order? Explain what extra rule you need, without implementing advanced multi-key sorting yet.

### Exercise D — Verify monotonic ordering without sorting (intermediate integration)

**Objective:** choose a predicate instead of a transformation and handle adjacent comparisons. Input: a list of 0–100 exact integers, assumed validated. Output a Boolean that is True when the sequence is nondecreasing (equal adjacent elements allowed). By this exercise's contract, empty and single-element sequences are ordered. Do not call `sorted`, `.sort()` or `min`/`max`. Use a lazy predicate or a loop checking consecutive pairs. Expected: `[]` True; `[7]` True; `[1, 1, 2]` True; `[3, 2]` False; `[1, 4, 3]` False. Include all equal and a late inversion. Hint 1: each adjacent pair must satisfy a property. Hint 2: for n elements there are at most n−1 adjacent pairs when n ≥ 1. Acceptance: correct outcomes, unchanged list and evidence of early termination. Explain why comparing against an entire sorted copy would cost more in the general case. Then change the property to strictly increasing and show the resulting changes in boundary cases.

## 11. Knowledge assessment and mastery check

Answer without AI and before running the interpreter. These questions are independent; no full answer key is supplied here.

1. What exactly does `any` return, and how does it differ from `or` returning an operand?
2. What exactly does `all` return, and why is the empty case True?
3. Why is `bool([0])` different from `any([0])`?
4. Does `all(row.get(k) for k in required)` establish that all required fields exist and are valid? Give counterexamples.
5. Write the existential and universal meanings of checking nonnegative integers and negate each correctly.
6. Trace `any(x > 4 for x in [1, 4, 5, 6])` and count comparisons.
7. Contrast eager predicate construction with a generator expression.
8. Explain when the leftmost iterable expression in a generator expression is evaluated.
9. Why can a second predicate call on the same iterator see a different collection?
10. Does `bool(generator)` establish that the generator has values remaining?
11. Why can a finite input limit matter even for short-circuiting functions?
12. Describe the difference between a False predicate and an exception during evaluation.
13. What does `sorted` return, and how does `.sort()` differ?
14. What is a comparison key, and why is the original record retained?
15. Explain sorting stability with two equal keys in descending order.
16. Why is stable order not sufficient for permutation-independent reporting?
17. Why should type and membership checks precede sorting in a validation workflow?
18. Describe worst-case work and storage for a lazy predicate versus sorting a finite collection.

### Competency-based lesson gate

Score each area 0 (not demonstrated), 1 (guided or incomplete), or 2 (independently demonstrated). Every area must reach 2; do not average away a missing competency. A safety or evidence-integrity failure blocks completion until corrected. This is a lesson-level practice rubric, not a replacement for the approved module or stage gate.

| Area | Evidence needed for score 2 |
|---|---|
| Predicate semantics | Correct definitions and counterexamples, including empty input |
| Evaluation and state | Trace lazy versus eager work and a consumed iterator independently |
| Validation | Solve Exercise A and explain zero, missing values and exact types |
| Ordering | Solve C and D, defend stable ties and non-mutation |
| Practical implementation | Complete guided tests, independent 100-row boundary case and changed assumption |
| Debugging and verification | Complete B, preserve original tests, document failure and repair |
| Engineering judgment | Explain resource bounds, safe input policy and why predicates are not full diagnostic or authorization systems |

Record evidence in your existing learner-owned notes or progress tracker (do not add new curriculum files). Use this template:

| Item | Learner entry |
|---|---|
| Date / interpreter version / command | |
| Exercise or case ID | |
| Input contract and independently predicted output | |
| Actual output / exit status / evidence location | |
| Explanation of mismatch and correction | |
| No-AI implementation and defense evidence | |
| Remaining gaps and retest result | |

If you cannot explain a behavior without reading the example, redo the relevant section with fresh values. If the tests pass but your implementation violates the contract, improve the tests rather than treating the green result as proof. AI may explain a concept after an independent attempt, but any generated claim or code must be independently checked. Do not allow it to modify acceptance criteria, remove failing tests or fabricate execution evidence. Learner status remains unassessed until actual work is submitted.

## 12. Curriculum handoff

This lesson completes the topic files within SC02. It builds on the control-flow and iteration foundations in Files 01–05 and supports the module's later transaction-classifier-and-summary project. The guided order lab is a small preparatory exercise, not that project implementation, nor an implementation of any stage-level repository. Subsequent lessons cover structural pattern matching, assignment expressions and formal loop correctness. Module 04 will deepen function contracts, callables and key functions; Module 05 will deepen comprehensions, sorting, data structure selection and algorithmic complexity. Generator functions, streaming, advanced sorting algorithms and production-grade schema enforcement belong to later modules or disciplines.

The next scheduled topic is `../SC03-Pattern-Matching-and-Assignment-Expressions/07-structural-pattern-matching.md`. Proceed only when instructed and after addressing applicable learning gaps and curriculum gates.
