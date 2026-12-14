# Nested Comprehensions and When to Prefer Loops

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Subcategory:** `SC03-Comprehensions-Sorting-and-Readability/`  
**Category position:** 301/309 · **Module position:** 08/16  
**Study baseline:** Python 3.12 language semantics; standard library only. Suggested study time: 4–6 hours, excluding remediation.

## 1. Purpose and learning outcomes

Real engineering data is frequently nested. An order contains line items, a model evaluation contains batches of predictions, and a document contains paragraphs that contain tokens. A program may need to preserve these relationships, transform each inner item, or combine the items into a flat sequence for downstream processing. The choice depends on what the consumer needs, not on how many lines of Python the programmer can save.

A comprehension can express a simple transformation over nested data clearly. However, when a transformation also validates records, manages a capacity limit, collects diagnostics, maintains state or stops early, ordinary loops often expose the intended behavior more directly. This lesson teaches how to make that decision and verify that the resulting implementation preserves its contract.

After independently completing this lesson, you should be able to:

- Translate multiple `for` and `if` clauses into equivalent nested control-flow blocks, including dependent ranges.
- Distinguish a flat comprehension with multiple iteration clauses from a comprehension whose output expression is itself a comprehension.
- Predict encounter order, output shape, filtering, duplicate preservation and the behavior of empty and ragged collections.
- Explain how references, temporary collections, variable binding and iterator consumption affect results.
- Derive candidate counts, output size, time and auxiliary space under an explicitly stated cost model.
- Use list, set and dictionary comprehensions where their semantics match the requirement, including deliberate key-collision policies.
- Select a generator expression, `itertools.chain.from_iterable`, `zip`, a named helper or an explicit loop when appropriate.
- Implement and test a multi-step validation and transformation pipeline without hiding malformed records.
- Debug a wrong iteration order, wrong filter location, exhausted iterator or unintended loss of hierarchy.
- Independently review and refactor AI-generated nested transformations.

This is a Python collection-processing lesson, not a course in arbitrary-depth tree traversal, NumPy broadcasting, asynchronous iteration or distributed batch processing. Recursion was introduced earlier; advanced traversal and data structures are developed in subsequent DSA study. Matrix examples here are ordinary lists, not numerical array kernels.

## 2. Prerequisites and study procedure

Revise Modules 02–04: sequences, dictionaries, sets, identity and equality, mutable objects, indexing, `for`, `if`, Boolean short-circuiting, `range`, function arguments and scope. Revisit the Module 05 lessons on filtering/mapping, grouping and deduplication, Big O, collection selection, recursion, comprehensions and stable sorting. In particular, be able to explain why an ordinary loop visits list entries in order, why assignment can bind two names to one object, and why dictionary keys must be hashable.

Before reading the examples, predict the shape of the following conceptual operations: flatten two rows of lengths two and one; square the numbers but retain each row; pair each of two model IDs with three evaluation cases. If you cannot distinguish a result containing three scalars, two rows and six pairs, review basic lists and loops before proceeding.

Use a disposable local folder. Run `python --version` (or the appropriate local interpreter command), create one script per runnable example, and compare its stdout with the supplied expected output. Each Python block below is self-contained and should be run separately. Text blocks show expected outputs or pseudocode. No external packages, network, production data, GPU, administrator access or paid compute are necessary.

For every example, first write a prediction without AI, trace the bindings and conditions by hand, run the program, compare expected and observed values, change one assumption, and explain the result. Preserve your original prediction even if incorrect. Record the interpreter version and exact command. Do not regard a copied example as independent evidence of mastery.

## 3. Mental model: shape, occurrences and iteration domains

An **outer collection** contains elements that may themselves be collections. An **inner collection** is the collection obtained at one outer position. A **ragged** collection has inner lengths that differ. A **rectangular** two-dimensional collection has the same inner length for every row. A **flattening** operation removes a specified level of nesting. A **projection** selects or computes fields; a **filter** chooses which occurrences to retain.

Consider `[[1, 2], [3]]`. The outer list contains two references to inner lists. The first inner list contains two elements and the second contains one. There are three scalar occurrences, not four. The rectangular formula `rows × columns` is inappropriate unless every row has the same length.

| Requirement | Output for `[[1, 2], [3]]` | Shape |
|---|---|---|
| Flatten one level | `[1, 2, 3]` | One list, three elements |
| Square each value, preserve rows | `[[1, 4], [9]]` | Two inner lists |
| Sum each row | `[3, 3]` | One result per row |
| Keep values greater than 1, preserve rows | `[[2], [3]]` | Two inner lists |
| Keep values greater than 1, flatten | `[2, 3]` | One list |

Shape is part of the contract. If empty groups are meaningful (for example, a model received no evaluation cases), a flat output may lose that information. A row-preserving transformation can keep an empty row even if it contributes no scalar values. A flat representation that retains a group ID with every value still cannot represent a group with no values unless separate group metadata is retained.

Do not confuse flattening with deduplication. Repeated values can be legitimate repeated observations. Removing duplicates changes occurrence counts, potentially biasing downstream statistics. Do not flatten strings as if they were record collections: iterating a string produces characters, which may be valid for a character-processing requirement but not for an order-record requirement.

## 4. Multiple `for` clauses: the exact execution model

### 4.1 Flatten one level

**Example 1 — Roadmap-required flattening.** Predict the output before running it.

```python
rows = [[1, 2], [3]]

flat = [number for row in rows for number in row]

loop_result = []
for row in rows:
    for number in row:
        loop_result.append(number)

assert flat == loop_result == [1, 2, 3]
print(flat)
print(rows)
```

Expected output:

```text
[1, 2, 3]
[[1, 2], [3]]
```

The expression at the beginning describes what to emit. The clauses following it describe how to reach an emission. Read the clauses from left to right, making each subsequent clause a more deeply nested block. Evaluate the leading expression only when execution reaches the innermost accepted combination. Although `number` occurs textually first, Python does not try to evaluate that name before the iteration binds it.

Trace:

| Outer index | `row` | Inner index | `number` | Output after emission |
|---:|---|---:|---:|---|
| 0 | `[1, 2]` | 0 | 1 | `[1]` |
| 0 | `[1, 2]` | 1 | 2 | `[1, 2]` |
| 1 | `[3]` | 0 | 3 | `[1, 2, 3]` |

After the second element in the first row, the inner iterator is exhausted. The outer iteration advances and a new inner iterator is obtained from the next row. The output list accumulates across all rows. An empty row contributes nothing but the outer iteration still advances.

```text
Evaluate outer iterable
  -> obtain next row (or finish)
       -> obtain next value from this row (or advance outer row)
            -> evaluate output expression
            -> append result
            -> continue inner iteration
  -> return completed list
```

The outermost iterable expression is evaluated in the surrounding scope. Later clauses can depend on earlier iteration targets. Comprehension iteration targets do not overwrite an enclosing name with the same spelling. An equivalent ordinary loop produces the same list for these pure operations, but its loop variables can remain bound afterward. Equivalence of output is not automatically equivalence of every side effect or scope behavior.

### 4.2 Independent versus dependent iteration domains

**Example 2 — Cartesian combinations and triangular combinations.**

```python
models = ["A", "B"]
cases = [1, 2, 3]
print([(model, case) for model in models for case in cases])
print([(case, model) for case in cases for model in models])

pairs = [(i, j) for i in range(4) for j in range(i)]
print(pairs)
```

Expected output:

```text
[('A', 1), ('A', 2), ('A', 3), ('B', 1), ('B', 2), ('B', 3)]
[(1, 'A'), (1, 'B'), (2, 'A'), (2, 'B'), (3, 'A'), (3, 'B')]
[(1, 0), (2, 0), (2, 1), (3, 0), (3, 1), (3, 2)]
```

A Cartesian product pairs every occurrence from one domain with every occurrence of the other. The first two examples visit the same model/case combinations in different order and with different tuple field positions. A later iterable can instead depend on an earlier variable: `range(i)` has length i and is evaluated anew for each i. At i=0 it is empty; at i=3 it contributes three pairs. Reversing dependent clauses is not a harmless formatting change: a name may not yet be bound to its intended value.

If you need only matching positions from equally long lists, use `zip` instead of a Cartesian product. For two lists of lengths m and n, pairing by position is a different operation from producing m × n combinations. The output contract should determine which operation is correct.

### 4.3 Scope and name binding

**Example 3 — Comprehension versus loop scope.**

```python
value = "outside"
result = [value for row in [[1], [2]] for value in row]
print(result, value)

for row in [[1], [2]]:
    for value in row:
        pass
print(value)
```

Expected output:

```text
[1, 2] outside
2
```

A name is a binding, not a box that automatically owns an independent copy of a value. Use distinct names such as `batch`, `record` and `score` rather than shadowing all levels with `x`. Comprehension scope protects ordinary iteration targets from leaking; it does not prevent modifications to mutable objects or other side effects within expressions. Avoid assignment expressions and mutation tricks in nested comprehensions. Their subtle scope rules and hidden state make them poor choices for beginner batch transformations.

## 5. Nested output expressions: preserving structure

There are two commonly conflated constructions:

- `[value for row in rows for value in row]` has one output list and multiple iteration clauses.
- `[[value for value in row] for row in rows]` has an outer comprehension that constructs an inner list for each row.

**Example 4 — Preserve group boundaries and transform values.**

```python
rows = [[1, -2, 3], [], [0, 4]]
shaped = [[value * value for value in row if value > 0] for row in rows]

expanded = []
for row in rows:
    transformed = []
    for value in row:
        if value > 0:
            transformed.append(value * value)
    expanded.append(transformed)

flat = [value * value for row in rows for value in row if value > 0]
assert shaped == expanded
print(shaped)
print(flat)
print([sum(row) for row in rows])
```

Expected output:

```text
[[1, 9], [], [16]]
[1, 9, 16]
[2, 0, 4]
```

The outer comprehension emits a complete inner list per row, including the empty row. The inner list is freshly constructed each time. The flat variant emits a scalar for each accepted value and cannot preserve empty-group boundaries. The row sums are computed over the original data, including negatives, not the filtered squared data; note this distinction when defining metrics.

### 5.1 Matrix transposition: changing axes deliberately

A transpose converts row index r and column index c into column index c and row index r. For a rectangular matrix with R rows and C columns, the result has C rows and R columns. This is a structural rearrangement, not a sort and not flattening.

**Example 5 — A small rectangular matrix.**

```python
matrix = [[10, 20, 30], [40, 50, 60]]
transposed = [[row[c] for row in matrix] for c in range(3)]
via_zip = [list(column) for column in zip(*matrix, strict=True)]
assert transposed == via_zip
print(transposed)

ragged = [[1, 2], [3]]
print(list(zip(*ragged)))
try:
    list(zip(*ragged, strict=True))
except ValueError:
    print("ragged matrix rejected")
```

Expected output:

```text
[[10, 40], [20, 50], [30, 60]]
[(1, 3)]
ragged matrix rejected
```

Here `*matrix` supplies each row as a separate argument to `zip`. The default `zip` stops at the shortest iterable, so it may silently omit values from a longer row. `strict=True` checks equal lengths during consumption (introduced in Python 3.10). Converting to a list forces complete consumption in this example. The hard-coded column count 3 is safe only for this known fixture. For general inputs, validate the rectangular shape before indexing; choose explicit behavior for an empty matrix and a zero-column matrix. A plain empty list cannot independently encode both matrix dimensions. Do not invent a missing dimension.

This technique is useful for understanding tabular structure, but a production numerical workload often uses specialized array types taught later. Do not treat Python list transposition as a substitute for optimized tensor operations.

### 5.2 New containers do not guarantee independent elements

**Example 6 — References and repeated mutable rows.**

```python
record = {"score": 1}
flat = [item for row in [[record]] for item in row]
flat[0]["score"] = 2
print(record)

bad_grid = [[0] * 2] * 3
bad_grid[0][0] = 9
print(bad_grid)

good_grid = [[0 for _ in range(2)] for _ in range(3)]
good_grid[0][0] = 9
print(good_grid)
```

Expected output:

```text
{'score': 2}
[[9, 0], [9, 0], [9, 0]]
[[9, 0], [0, 0], [0, 0]]
```

Flattening constructs a new list but may retain references to the same mutable objects. Multiplying a list containing a row repeats references to that row. In contrast, the nested grid comprehension constructs three separate inner lists. This works because the elements are immutable integers. If each cell must be an independent mutable list, construct a new list per cell as well. Copy only what the interface requires; a shallow dictionary copy does not isolate nested mutable values. General aliasing and mutation hazards are reviewed in the next scheduled lesson.

## 6. Filters, transformations and evaluation order

A filter between two iteration clauses determines whether execution enters the inner iteration at all. A filter following the second clause checks each inner item. These are different business decisions: filtering disabled batches versus filtering low-scoring records inside enabled batches.

**Example 7 — Trace exactly which expressions run.** This diagnostic uses logging only to expose evaluation order; production comprehensions should avoid incidental side effects.

```python
trace = []


def enabled(batch):
    trace.append(f"batch:{batch[0]}")
    return batch[0] == "A"


def values(batch):
    trace.append(f"open:{batch[0]}")
    return batch[1]


def keep(value):
    trace.append(f"check:{value}")
    return value > 0


def transform(value):
    trace.append(f"emit:{value}")
    return value * value


batches = [("A", [-1, 2]), ("B", [3])]
result = [
    transform(value)
    for batch in batches
    if enabled(batch)
    for value in values(batch)
    if keep(value)
]
print(result)
print(" | ".join(trace))
```

Expected output:

```text
[4]
batch:A | open:A | check:-1 | check:2 | emit:2 | batch:B
```

The `enabled` predicate runs once per outer occurrence. `values` is never called for B. For A, `keep` runs once per inner occurrence; `transform` runs only for 2. If opening B were a required validation step, this would be an incorrect design. Filtering is not validation. Validation determines whether data obeys the contract; filtering selects a subset of data already admitted by the contract, or by a deliberately documented partial-admission policy.

A conditional expression in the output position, such as `value if value >= 0 else 0`, produces an output for every reached item. A trailing filter `if value >= 0` removes occurrences. Substituting one for the other can change output shape, statistics and record identity.

**Example 8 — Selection versus substitution.**

```python
rows = [[-2, 0, 4], [-1]]
selected = [v for row in rows for v in row if v >= 0]
substituted = [v if v >= 0 else 0 for row in rows for v in row]
print(selected)
print(substituted)
```

Expected output:

```text
[0, 4]
[0, 0, 4, 0]
```

Zero substitution is not inherently a valid missing-data strategy. A real ML preprocessing contract must specify whether zero is meaningful, whether a missingness indicator is required, and whether the substitution changes the target distribution. For this lesson the numbers are ordinary signed integers and the examples are simply contrasting syntax and cardinality.

## 7. Set and dictionary comprehensions over nested data

List comprehensions retain multiplicity and encounter order. A set expresses uniqueness of hashable values and has no promised iteration order suitable for a report. A dictionary represents one value per key and does not automatically detect conflicting duplicate keys. Choose the structure by semantics first, cost second.

**Example 9 — Preserve identity rather than silently overwrite.**

```python
batches = {"A": [("x", 2), ("y", 3)], "B": [("x", 9)]}
labels = {label for items in batches.values() for label, score in items}
last_wins = {label: score for items in batches.values() for label, score in items}
by_identity = {
    (batch_id, label): score
    for batch_id, items in batches.items()
    for label, score in items
}
print(sorted(labels))
print(last_wins)
print(by_identity)
```

Expected output:

```text
['x', 'y']
{'x': 9, 'y': 3}
{('A', 'x'): 2, ('A', 'y'): 3, ('B', 'x'): 9}
```

The first operation intentionally deduplicates labels; sorting merely makes the printed representation reproducible. The second overwrites x=2 with x=9. The third retains both because the composite key distinguishes batch A from B. A composite key is correct only if the contract guarantees uniqueness of the pair, or defines how conflicts are handled. Two copies of x in batch A would still collide. In that case, use an explicit validation loop or grouping rather than silently accepting the last value. A dictionary comprehension in Python 3.12 evaluates the key expression before the corresponding value expression; this ordering is not a reason to hide side effects in either expression.

## 8. Lazy traversal, reusable iterables and exhausted iterators

A list comprehension eagerly creates the result before returning control to the following statement. A generator expression produces values on demand, allowing a consumer to aggregate, search or process one item at a time. Its leftmost iterable expression is evaluated at generator construction; subsequent clauses and output expressions are deferred until iteration. The generator holds references to its iteration state and input objects, so laziness does not make existing input memory disappear.

**Example 10 — One-level lazy flattening and a one-shot inner iterator.**

```python
from itertools import chain

rows = [[1, 2], [], [3]]
stream = (v for row in rows for v in row)
print(next(stream))
print(list(stream))
print(list(stream))
print(list(chain.from_iterable(rows)))

one_shot = iter([1, 2])
print([(label, v) for label in ["A", "B"] for v in one_shot])
print([(label, v) for label in ["A", "B"] for v in [1, 2]])
```

Expected output:

```text
1
[2, 3]
[]
[1, 2, 3]
[('A', 1), ('A', 2)]
[('A', 1), ('A', 2), ('B', 1), ('B', 2)]
```

`chain.from_iterable` is a standard-library iterator that visits each inner iterable in sequence, flattening one level. It is useful for pure flattening when the input contract is already established. It does not recursively descend into arbitrary nested values and does not validate records. Wrapping it in `list` materializes the output. A list can be iterated repeatedly; a particular iterator is generally consumed as it advances. The example reuses an exhausted inner iterator for B, so B emits no records. Recreate the inner iterator from a reusable collection or intentionally materialize a small bounded input if repeated traversal is required. Do not assume that calling `iter` on an already exhausted iterator resets it.

A generator can expose part of the result before discovering a later invalid row. If a consumer performs irreversible writes for each emitted value, a later failure may leave partial effects. An all-or-nothing output requirement needs validation before publication or a suitable transaction/rollback mechanism. This lesson uses local in-memory operations only and makes no transactional guarantees about external services.

## 9. Mathematical reasoning: work and memory depend on shape

Let R be the number of outer rows; L_i the length of row i; N = L_0 + L_1 + ... + L_(R-1) the number of inner occurrences; K the number of emitted values. Assume finite built-in collections, bounded-size scalars and constant-cost predicates/transforms. If values are long strings, arbitrary precision integers or custom objects, include the relevant per-value work separately.

| Operation | Candidate work | Returned storage (logical references/containers) |
|---|---|---|
| Flatten one level | Theta(R + N) | Theta(N) for nonempty output |
| Filter then flatten | Theta(R + N), if all rows inspected | O(K + 1) |
| Shape-preserving filter | Theta(R + N) | Theta(1 + R + K) |
| Sum all scalars via generator | Theta(R + N) | Constant number of accumulator values under scalar model |
| Independent Cartesian product of m and n values | Theta(1 + m + mn) | Theta(1 + mn) for fixed-size pairs |
| Dependent pairs `j in range(i)`, i in `range(n)` | Theta(1 + n²) | Theta(1 + n(n-1)/2) |

Use Theta(1 + R + N) rather than Theta(R + N) if explicitly modeling the fixed overhead of empty inputs. Returned storage includes the constant-size empty container even for zero output. Input storage is not counted again as auxiliary storage. If the flattening result contains references to existing items, do not assume it duplicates their complete payload. New tuples, dictionaries or transformed numeric objects may add allocation per result. The table describes logical growth, not byte-exact memory or interpreter latency.

For a ragged input of 3 rows with lengths 2, 0 and 4, N=6 and R=3. A filter that accepts 2 items still inspects 6 inner candidates if no outer row is skipped. A row-preserving result has three inner lists plus two retained elements, whereas a flat result has two elements and no inner lists. Filtering reduces output size but not necessarily scanning cost.

For independent model and case domains of sizes 20 and 50, there are 20 × 50 = 1,000 possible pairs. If an approved exercise limit is 100 pairs, reject before materialization. Even an iterator may require 1,000 evaluations if consumed completely. Lazy traversal saves result allocation, not necessarily compute. For triangular pairs, the sum 0 + 1 + ... + (n-1) is n(n-1)/2: when n=4, six pairs; when n=8, 28 pairs. Doubling n does not exactly quadruple that finite count, although the dominant term is quadratic.

**Example 11 — Bounded product and short-circuit search.**

```python
def bounded_pairs(left, right, limit=100):
    # Contract: finite lists of bounded scalar values; nonnegative integer limit.
    if type(limit) is not int or limit < 0:
        raise ValueError("invalid limit")
    if len(left) * len(right) > limit:
        raise ValueError("pair budget exceeded")
    return [(a, b) for a in left for b in right]


def contains_negative(rows):
    return any(v < 0 for row in rows for v in row)


print(bounded_pairs([1, 2], [3, 4], 4))
print(bounded_pairs([], [3], 0))
try:
    bounded_pairs([1, 2], [3, 4], 3)
except ValueError as error:
    print(error)
print(contains_negative([[0], [-1, 2]]))
print(contains_negative([[], [0, 1]]))
```

Expected output:

```text
[(1, 3), (1, 4), (2, 3), (2, 4)]
[]
pair budget exceeded
True
False
```

`any` stops consuming when a truthy result is found. This can reduce work but does not validate all subsequent items. The function's precondition is finite, already validated numeric rows; for malformed or untrusted rows use a separate validation pass. The pair helper budgets only output cardinality, not total input size or payload bytes. For example, a huge left list and an empty right list would create no pairs but could still cause many outer iterations. In a real resource contract enforce separate bounds on input sizes and element payload, as done in Lab 2 for its domain.

## 10. Decision framework: when ordinary loops are better

A comprehension is a good candidate when the operation can be explained as one compact transformation of an already understood input, with no surprising side effects, few straightforward conditions and a predictable output shape. There is no language rule limiting a comprehension to two clauses or one physical line; readability is a judgment based on the domain, nesting, and maintenance needs. Line breaks can help expose simple clause structure but do not remove underlying complexity.

| Requirement | Prefer | Why |
|---|---|---|
| Flatten already validated rows | Flat comprehension or `chain.from_iterable` | Direct traversal semantics |
| Keep batches as separate lists | Nested output expression | Shape visible in result |
| Compute one summary per group | Comprehension calling a small helper | Named transformation hides only justified details |
| Aggregate without materializing output | Generator with `sum`, `any`, or explicit loop | Bounded incremental state |
| Validate all rows, identify precise failures | Explicit loops | Context, diagnostics and clear ordering |
| Reject duplicates or collect conflicting IDs | Explicit loop with `seen` state | Makes policy and state transitions visible |
| Break early, retry, compensate, log decisions | Explicit loop or appropriate helper | Explicit control flow and effects |
| Large Cartesian product or unbounded input | Preflight budget plus incremental traversal if allowed | Prevent uncontrolled allocation/work |

Do not use `[print(item) for item in items]` merely to print things. It creates a list of return values (`None` for `print`) which is unnecessary. A normal loop makes the side effect obvious. Likewise, do not squeeze validation, multiple exception cases, conditional mutation, and record publication into chained Boolean expressions. A short expression may be harder to review than a function with named intermediate states.

A useful design process is: write the contract, create a clear loop, check it against independently defined expectations, then consider converting only the pure transformation into a comprehension. If the shortened expression makes it harder to describe each clause or introduces an intermediate result with excessive size, retain the loop. Compare correctness, not just style. Do not assume a comprehension is always faster; the underlying algorithm, allocation, callable overhead and interpreter version determine actual performance. Python 3.12 is the semantics baseline; implementation details, bytecode and timing can differ across versions. No benchmark is required to choose a readable solution here.

## 11. Guided lab 1 — Shape-aware batch transformation

**Objective:** implement the required flattening and independent variations using both a comprehension and explicit loops. All inputs are finite lists of lists of integers. Empty rows and duplicate values are allowed. The output must preserve encounter order and multiplicity, and leave the input unchanged. First write expected results without executing a reference solution.

**Example 12 — Two independently structured implementations.**

```python
def flatten(rows):
    return [value for row in rows for value in row]


def flatten_loop(rows):
    result = []
    for row in rows:
        for value in row:
            result.append(value)
    return result


def positive_squares_by_row(rows):
    return [[v * v for v in row if v > 0] for row in rows]


fixtures = [
    ([], []),
    ([[]], []),
    ([[1, 2], [3]], [1, 2, 3]),
    ([[2, 2], [], [-1, 0, 2]], [2, 2, -1, 0, 2]),
]
for rows, expected in fixtures:
    before = [row.copy() for row in rows]
    assert flatten(rows) == flatten_loop(rows) == expected
    assert rows == before
print("4 flattening fixtures passed")
print(positive_squares_by_row([[2, -1], [], [0, 3, 3]]))
```

Expected output:

```text
4 flattening fixtures passed
[[4], [], [9, 9]]
```

The copies used for the input-preservation check are sufficient for these rows of immutable integers, not arbitrary nested records. The functions are intentionally small and rely on a trusted input contract. They do not reject malformed input; Lab 2 demonstrates that responsibility. Use `assert` for these local tests, not for validating external input, because Python can omit assertion statements in optimized execution.

**Correctness reasoning:** after processing the first p outer rows, the flattened result contains exactly their concatenated occurrences in order. While processing the next row, append its elements sequentially; this maintains the invariant for the processed prefix. The invariant holds initially for p=0 with an empty result. Termination follows because each row and the outer list are finite. The final result equals concatenation of all rows. The comprehension follows the same iteration order and output expression.

Independent variation: add a filter to keep only even integers while preserving order, including zero and negative even values. Use `[[2, -3, 0], [], [-4, 2]]` and predict `[2, 0, -4, 2]`. Then implement the row-preserving variant and predict `[[2, 0], [], [-4, 2]]`. Explain why comparing only sets or lengths would fail to catch wrong order and multiplicity.

Failure drill: deliberately replace `append(value)` with `append(row)` in the loop. The existing normal fixture must reject it. Then restore the correct version and rerun all fixtures. Add an independently invented fixture with empty rows in at least two positions and repeated values. Record the first mismatch and fix only the defect, never weaken the expected result to match broken code.

## 12. Guided lab 2 — Validate before projecting nested ML batches

**Scenario:** an evaluation component receives a small synthetic in-memory batch. Each batch has an ID and records with an ID and a score in basis points (0–10,000 inclusive). One basis point is 1/100 of a percentage point; a score of 9,000 represents 90%. This is an artificial data contract, not a recommendation for how all ML metrics should be represented. The consumer wants flat tuples for records meeting a threshold. A malformed record must reject the whole input, even if its score is below the threshold.

### 12.1 Contract and design

- The outer object and each `records` value must be a built-in list, not arbitrary iterables or strings. At most 20 batches and at most 100 total records.
- Each batch must be a plain dictionary with exactly `batch_id` and `records`. Each record is a plain dictionary with exactly `record_id` and `score_bp`.
- Batch IDs and record IDs must be nonempty ASCII alphanumeric strings of at most 12 characters, with case-sensitive identity. Batch IDs are globally unique; record IDs are globally unique across batches. This is deliberately stricter than a batch-local ID scheme.
- Scores and threshold must be exact integers in [0, 10000]; Boolean values are rejected. No coercion, missing-value substitution or silent deduplication.
- Empty batches and an empty input are valid. Include scores equal to the threshold. Preserve original encounter order, not sorted order. Return `(batch_id, record_id, score_bp)` tuples only; leave input unchanged.
- On any invalid value raise `ValueError` with a synthetic coordinate and reason. Do not include arbitrary raw input values in errors. No partial result escapes and no external writes are performed. The first observed error is reported; collecting all errors is a separate design.

Pseudocode:

```text
validate threshold and outer list / outer budget
initialize seen batch IDs, seen record IDs, total count
for every batch in encounter order:
    validate batch schema and ID, check batch uniqueness
    validate records container and update total count; enforce budget
    for every record in this batch:
        validate record schema, ID and score
        check global record uniqueness; remember ID
only after validation completes:
    project every record whose score meets threshold into an output tuple
return output list
```

Separating validation from projection makes it impossible for the filter to hide an invalid lower-scoring record, provided the ordinary built-in input objects are not modified between phases. The functions run synchronously on local synthetic data; concurrent mutation and external transaction isolation are outside this contract. Validation traverses input once, and projection traverses it again. This constant number of passes retains linear growth in the number of records and groups. Exact schema checks operate over the incoming key sets; under the bounded teaching model their sizes and key lengths are small. For genuinely untrusted oversized dictionaries or text, enforce a byte/field budget before this stage. This lab is not a general-purpose hostile-input parser.

**Example 13 — Complete runnable reference implementation.**

```python
def valid_id(value):
    return (
        type(value) is str
        and 1 <= len(value) <= 12
        and value.isascii()
        and value.isalnum()
    )


def validate_batches(batches, threshold):
    if type(threshold) is not int or not 0 <= threshold <= 10000:
        raise ValueError("invalid threshold")
    if type(batches) is not list or len(batches) > 20:
        raise ValueError("invalid batches or batch budget exceeded")
    batch_ids = set()
    record_ids = set()
    total = 0
    for bi, batch in enumerate(batches):
        place = f"batch[{bi}]"
        if type(batch) is not dict or batch.keys() != {"batch_id", "records"}:
            raise ValueError(f"{place}: invalid schema")
        batch_id = batch["batch_id"]
        if not valid_id(batch_id) or batch_id in batch_ids:
            raise ValueError(f"{place}: invalid or duplicate ID")
        batch_ids.add(batch_id)
        records = batch["records"]
        if type(records) is not list:
            raise ValueError(f"{place}: invalid records")
        total += len(records)
        if total > 100:
            raise ValueError("record budget exceeded")
        for ri, record in enumerate(records):
            location = f"{place}.record[{ri}]"
            if type(record) is not dict or record.keys() != {"record_id", "score_bp"}:
                raise ValueError(f"{location}: invalid schema")
            record_id = record["record_id"]
            if not valid_id(record_id) or record_id in record_ids:
                raise ValueError(f"{location}: invalid or duplicate ID")
            score = record["score_bp"]
            if type(score) is not int or not 0 <= score <= 10000:
                raise ValueError(f"{location}: invalid score")
            record_ids.add(record_id)


def select_records(batches, threshold):
    validate_batches(batches, threshold)
    return [
        (batch["batch_id"], record["record_id"], record["score_bp"])
        for batch in batches
        for record in batch["records"]
        if record["score_bp"] >= threshold
    ]


batches = [
    {"batch_id": "A", "records": [
        {"record_id": "R1", "score_bp": 8500},
        {"record_id": "R2", "score_bp": 9000},
    ]},
    {"batch_id": "B", "records": []},
    {"batch_id": "C", "records": [
        {"record_id": "R3", "score_bp": 9900},
    ]},
]
print(select_records(batches, 9000))
print(select_records([], 9000))
invalid = [
    {"batch_id": "A", "records": [
        {"record_id": "R1", "score_bp": -1},
    ]},
]
try:
    select_records(invalid, 9000)
except ValueError as error:
    print(error)
```

Expected output:

```text
[('A', 'R2', 9000), ('C', 'R3', 9900)]
[]
batch[0].record[0]: invalid score
```

### 12.2 Walkthrough and reasoning

The validation function first rejects an invalid threshold or invalid outer structure. During the outer loop, the batch schema is checked before reading required fields. `or` short-circuits the schema check if the object has the wrong type. `valid_id` similarly checks type before using string operations. A batch is admitted to `batch_ids` only after its ID is valid and not already present. The record budget is checked before iterating that batch's records. During the inner loop, each record's schema is checked, its ID checked globally, its score checked, and its ID then inserted into `record_ids`. A rejected record raises before the projection starts. On success, the validation function implicitly returns `None`; it is a guard, not a transformation.

The projection is intentionally a comprehension because it now has one responsibility: emit each qualifying record as a tuple. The filter is evaluated per record after the two iteration clauses. For A, R1 is rejected by selection (but passed validation), and R2 is selected because equality is allowed. B has no records. C emits R3. The resulting tuples contain immutable strings and integers under the stated contract; modifying the returned list cannot change the original dictionaries. The output is not a full copy of the original batches and omits empty-group information by design.

Invariant: before examining a new record, every earlier examined record has passed validation and every admitted record ID has been recorded exactly once. The total count represents the cumulative lengths of admitted batch record containers so far. On successful validation all rows have been checked, and the output comprehension cannot silently bypass a schema or duplicate failure in those rows. On failure, no result is returned by `select_records`.

Time: let B denote batch count and N record count. Under bounded IDs, field counts, scalar values and ordinary expected hash-table behavior, validation plus projection is O(B + N + 1), with an output length K ≤ N. Duplicate detection holds O(B + N) IDs in local sets during validation (they need not survive into projection); the projection allocates O(K + 1) logical output storage. Hash collisions can worsen membership cost; no unconditional worst-case constant-time guarantee is implied. Actual bytes and runtime depend on Python implementation and values. The sample limits ensure small local workloads; they are not production capacity recommendations.

### 12.3 Acceptance fixtures and failure tests

Implement these tests in a separate local script importing your own copy of Example 13's functions (remove the demonstration prints or place them under a main guard). Use an independent fixture, not output from the implementation, to define expected values. For invalid cases, assert the expected exception type; for diagnostics, additionally check an appropriate reason or coordinate where required. Verify input preservation by copying the full nested fixture (for example `copy.deepcopy` on these ordinary containers) and comparing afterward, including after rejection.

| Case | Input change | Expected |
|---|---|---|
| T1 | Example fixture, threshold 9000 | R2 and R3, in encounter order |
| T2 | Example fixture, threshold 10000 | Empty list |
| T3 | Empty outer list or valid empty batch | Empty list |
| T4 | A record score exactly 0, threshold 0 | Included |
| T5 | A record score exactly 10000, threshold 10000 | Included |
| T6 | Score -1 in a record that would be filtered out | ValueError |
| T7 | Score `True`, numeric string or 10001 | ValueError |
| T8 | Duplicate ID spanning two batches, both below threshold | ValueError |
| T9 | Duplicate batch ID, even with empty records | ValueError |
| T10 | Missing or extra record field, non-list records | ValueError |
| T11 | 20 empty uniquely named batches / 21 such batches | Accepted / rejected |
| T12 | 100 unique valid records / 101 | Accepted / rejected |
| T13 | Threshold -1, 10001, `True` or string | ValueError |
| T14 | Reorder valid batches and records | Output follows new encounter order |

**Example 14 — Minimal negative detector for filtering before validation.**

```python
def wrong_select(records, threshold):
    # Deliberately defective: removes bad low scores before validating.
    selected = [record for record in records if record["score_bp"] >= threshold]
    for record in selected:
        if not 0 <= record["score_bp"] <= 10000:
            raise ValueError("invalid score")
    return selected


def detects_hidden_invalid(select):
    fixture = [{"score_bp": -1}]
    try:
        select(fixture, 9000)
    except ValueError:
        return True
    return False


assert not detects_hidden_invalid(wrong_select)
print("defect detected: invalid low score was silently discarded")
```

Expected output:

```text
defect detected: invalid low score was silently discarded
```

This deliberately reduced faulty function is not the Lab 2 API. It isolates a single policy violation. The detector would return True for a compatible implementation that rejects negative scores before selection. To test Lab 2 itself, wrap the same invalid record in a valid batch and call `select_records`. Never change the contract to legitimize an incorrect result. A successful run of a defect specimen means the test has demonstrated the defect, not that the specimen is correct.

## 13. Systematic debugging and refactoring

When a comprehension fails, preserve the input and expected output and expand the clauses into nested loops in their textual order. Put a breakpoint or temporary print immediately after each binding and predicate to discover which candidates are visited. Use synthetic data; avoid logging raw customer data, tokens or secrets. Remove diagnostic effects when finished. Compare exact outputs rather than merely comparing the number of elements.

| Symptom | Likely cause | Corrective check |
|---|---|---|
| Result has unexpected nested lists | Output expression emits the whole row | Trace what is appended per inner iteration |
| Result is flat when rows must be retained | Multiple clauses emit scalars instead of per-row lists | Assert row count including empty rows |
| Later outer groups are missing | Reused exhausted inner iterator | Compare reusable lists with one-shot iterators |
| Output order is transposed | Reversed independent clauses or axes | Use distinct IDs and asymmetric row lengths |
| Low scores conceal invalid records | Filtering occurred before required validation | Inject malformed data that would be filtered out |
| Rows share mutations | Repeated references rather than new inner objects | Mutate one synthetic cell and check others |
| Duplicate keys disappear | Dictionary key collision | Validate identity before materialization |
| Process allocates unexpectedly large output | Cartesian product mistaken for positional pairing | Derive output cardinality before running |
| IndexError on ragged input | Assumed rectangular matrix | Check shape explicitly or define ragged behavior |

For refactoring, retain the original version as a baseline, write tests before changes, and compare both on normal, empty, repeated, ragged and invalid cases. If the original implementation violates its contract, correct the contract implementation rather than treating the old result as a trusted oracle. An independent expected fixture or mathematical property is stronger than two implementations that share the same mistaken assumption. Preserve error behavior, mutation behavior, order and output shape when these are part of the API. Changing them is a contract change, not merely a style refactor.

## 14. Independent practice — complete without AI first

For each exercise, write a problem statement, preconditions, postconditions, pseudocode, candidate/output counts and test table before writing Python. Record at least one normal, boundary and negative case where relevant. Provide a brief explanation of why you chose a comprehension, a loop or a hybrid. Do not copy Lab 2 to solve an unrelated contract.

### Exercise 1 — Ragged list filtering (foundation)

Given finite lists of lists of integers, keep only odd integers. Implement a flat and a row-preserving version, each as both comprehension and ordinary loop. Preserve order and duplicates. For `[[1, 2, 1], [], [-3, 0, 4]]`, expected flat output `[1, 1, -3]`, shaped output `[[1, 1], [], [-3]]`. Test `[]`, `[[]]`, and a row with no odds. Explain negative odd values using remainder semantics. The input contract is already trusted; separately explain what would be needed to reject a string row.

### Exercise 2 — Pairing versus combination (intermediate)

Given `models = ["A", "B"]` and `cases = ["X", "Y", "Z"]`, generate six ordered model-case pairs. Then generate pairs by corresponding position for equal-length inputs using `zip(..., strict=True)`. For `["A", "B"]` and `["X", "Y"]`, the positional output is `[("A", "X"), ("B", "Y")]`. Reject a length mismatch in the positional version. Add a configurable nonnegative pair budget to the Cartesian version; test exact limit and limit+1. Explain why a zero-product output does not imply zero scanning work.

### Exercise 3 — Rectangular transpose (intermediate)

Accept finite lists of lists of integers; reject unequal row lengths with ValueError. Return a list of columns, with `[]` for an empty outer list or a rectangular zero-column input. Use explicit validation followed by either a nested comprehension or strict zip. For `[[1, 2], [3, 4], [5, 6]]`, expect `[[1, 3, 5], [2, 4, 6]]`. For `[[1], []]`, reject. Demonstrate independent row containers. Show why double transpose preserves a nonempty rectangular matrix with at least one column, but not necessarily dimensions for zero-column cases represented by plain lists.

### Exercise 4 — Group-aware record search (intermediate)

For already validated tuples `(group_id, list_of_scores)`, return the first `(group_id, score)` meeting threshold, or `None` if none qualify. Use explicit nested loops with early return, then a generator expression consumed via `next` with a default. For `[("A", [2, 7]), ("B", [9])]` and threshold 7, expect `("A", 7)`, not the maximum score. Test empty, no match, exact threshold and ties. Record how many candidates an early return visits. Explain why early return cannot serve as complete input validation.

### Exercise 5 — Validation and identity (advanced within this lesson)

Accept a list of synthetic department dictionaries with `department` and `employees`, each employee being a dict with `id` and `active` (exact bool). Departments and employee IDs are nonempty ASCII alphanumeric strings no longer than 12 characters. Require unique departments and globally unique employee IDs; at most 10 departments and 50 employees; exact keys and built-in list/dict containers. Return `(department, id)` for active employees in encounter order. No real personal data. For D1 employees E1 active, E2 inactive, and D2 E3 active, expect `[("D1", "E1"), ("D2", "E3")]`. Duplicate inactive E2 in D2 must reject; numeric 1 is not an exact bool and must reject. Test empty departments, malformed inactive rows and capacity limits. Choose clear validation loops and a simple projection. Verify input unchanged on success and failure.

## 15. Integrated mini-project — Nested evaluation coverage report

**Problem:** An evaluation team wants a coverage report from small synthetic batches grouped by model. A report must retain models that have no cases, retain duplicate score values, reject repeated case IDs within a model and give a deterministic output ordering. This is a learner implementation task; no prewritten solution is supplied. Reuse lessons on grouping, stable sorting, comprehensions and complexity rather than introducing new frameworks.

**Input contract:** a built-in list of at most 10 model dicts, each with exactly `model_id` (unique ASCII alphanumeric string, 1–12 characters) and `cases` (built-in list). Each case is a plain dict with exactly `case_id` (same ID grammar, unique within that model) and `score_bp` (exact integer 0–10000). Total at most 100 cases across models. Same case ID across models is allowed because different models may evaluate the same case. Reject malformed rows, duplicate models, duplicate within-model IDs or invalid threshold (exact int in the score domain) with ValueError; no coercion. Inputs are local synthetic data. No external I/O.

**Output contract:** a dictionary with exactly `summaries` and `qualified`. `summaries` is a list of tuples `(model_id, total_cases, passing_cases)` sorted by model ID ascending, including empty models. `qualified` is a list of tuples `(model_id, case_id, score_bp)` sorted by model ID and then case ID ascending, containing scores at or above threshold. Return new containers of immutable fields. Preserve input. Case-sensitive ID ordering is Python string ordering, adequate for this artificial ASCII contract. Do not compute a division-based rate for an empty model; this specification deliberately reports counts only.

Fixture at threshold 8000:

```text
Model B: c2=8000, c1=7999
Model A: c1=9000, c2=9000
Model C: no cases
```

Expected:

```text
summaries = [('A', 2, 2), ('B', 2, 1), ('C', 0, 0)]
qualified = [('A', 'c1', 9000), ('A', 'c2', 9000), ('B', 'c2', 8000)]
```

Design components: `validate_models(models, threshold)`, a function generating per-model counts, a pure projection for selected cases, and `build_report(models, threshold)` coordinating validation and deterministic sorting. Use explicit loops for validation (including identity state), and either a loop or comprehension for the projection based on readability. A simple single pass per model can compute counts; a repeated full scan of all models for each model is unnecessary. Sort only after obtaining the relevant outputs, using tuple keys consistent with the earlier sorting lesson.

Acceptance criteria:

| ID | Test | Expected |
|---|---|---|
| P1 | Fixture above | Exact report above |
| P2 | Reverse model order and every case order | Identical report |
| P3 | No models | Both lists empty |
| P4 | Single empty model Z | Summary `('Z', 0, 0)`; no qualified rows |
| P5 | Threshold 10000 on the example | Three summaries with passing counts zero; no qualified rows |
| P6 | Duplicate case c1 within A even below threshold | Reject |
| P7 | Case c1 appears in A and B | Allowed (as in P1) |
| P8 | Invalid score -1, True, or string | Reject even if a filter would skip it |
| P9 | Exactly 10 models / 11 models, unique IDs | Accept / reject |
| P10 | Exactly 100 cases / 101 cases, unique within model | Accept / reject |
| P11 | Missing/extra keys, non-list case container, invalid threshold | Reject |
| P12 | Compare full input before/after success and rejection | Unchanged |

Complexity target under bounded-size fields and expected hashing: validation and counting O(B + N + 1), selected projection O(B + N + 1), sorting O(B log(B+1) + K log(K+1) + B + K + 1), where B is model count, N total cases and K qualified cases. Retain O(B + N) identity state during validation, and O(B + K + 1) logical returned storage. The built-in sort may allocate linear temporary storage. Do not claim measured throughput or memory consumption from these bounds. A correct solution may choose a different but justified model and state its costs.

Deliver a local script, independently authored tests, a short design note and evidence log. Include the exact command, Python version, expected and observed outputs, one deliberately faulty variant and the test that catches it. A reviewer should be able to reproduce the results without AI or external services. Do not claim a production ML evaluation system: this is a bounded foundational report transformation.

## 16. Industry relevance, safety and review habits

In software and backend engineering, nested response structures are projected into consumer-friendly records. Losing parent IDs or silently skipping a malformed child can corrupt a downstream contract. In data engineering, exploding nested records changes grain; counting the resulting rows as if they were original entities is a classic aggregation error. Keep lineage keys and explicitly document empty-group semantics. In DevOps and SRE, expanding host/check pairs can multiply work; define a task budget before generating any list of jobs. Do not execute real commands or make network calls inside a comprehension.

In ML and MLOps, batches may contain repeated scores and shared evaluation cases. Treat occurrence count and identity as different concepts; using a set to remove repeated scores can invalidate a metric. In retrieval-augmented generation, flattening retrieved chunks across documents without document IDs can break provenance. In agent systems, flattening tool results across tasks must not implicitly authorize subsequent external actions. Those security, observability and distributed architecture mechanisms belong to later disciplines. Here use only local pure transformations, explicitly bounded validation and synthetic fixtures.

AI-assisted workflow: first implement one loop solution and derive expected outputs independently. If you ask an AI assistant for a comprehension refactor, require it to preserve the contract, explain each clause, and identify input/output cardinality and memory behavior. Inspect its actual code rather than trusting claimed tests. Run the tests yourself. Challenge it with a ragged row, repeated value, empty group, iterator reuse, invalid filtered-out record, duplicate identifier and budget overflow. Reject unexplained changes to tests, mutation, default values, error policies or scope. Then modify the solution independently for a new requirement and explain the change without AI. No generated code may run unreviewed in an environment with production access.

Record evidence with: exercise/fixture ID, Python implementation and version, OS, command, input, expected value or exception, actual result, pass/fail, defect/fix, manual vs AI assistance, and residual limitations. A passed local test does not certify production correctness, runtime portability, security or learner mastery. Keep assessment evidence separate from this reference lesson.

## 17. Knowledge assessment and mastery gate

Answer these questions without copying the demonstrations; the short review key follows. Award one point per correct explanation, not merely a guessed output. Suggested threshold: 14/16 plus all practical gates below; this is a lesson-level learning target.

1. Why is `value` valid in `[value for row in rows for value in row]` even though it appears before the `for` clauses?
2. Expand that comprehension into ordinary loops and identify what changes in scope.
3. For `[[], [2, 2], [3]]`, what are the flat and shape-preserving identity outputs?
4. What happens if a filter before the second `for` rejects the outer row?
5. How does a conditional output expression differ from a trailing filter?
6. Why is flattening not the same as deduplication?
7. Why might a comprehension with two `for` clauses do linear rather than quadratic work?
8. Derive the pair count for `for i in range(5) for j in range(i)`.
9. What happens when a one-shot inner iterator is reused for a second outer value?
10. Why can flattening a list of mutable dictionaries still allow mutation of original input?
11. Why is `zip` without `strict=True` risky for a rectangular transpose contract?
12. Why is a generator expression not automatically constant total memory?
13. Explain why a low-score invalid record must be validated before filtering in Lab 2.
14. Give two situations in which explicit loops are more suitable than a comprehension.
15. Why does using a dictionary comprehension not automatically protect against conflicting duplicate keys?
16. How would you independently test a refactor for correct ordering, multiplicity, input preservation and failure behavior?

### Review key (read after answering)

1. Iteration and filters determine candidate bindings before the output expression runs. 2. Outer loop over rows, inner over values, append each value; ordinary loop targets may remain bound in the enclosing scope. 3. `[2, 2, 3]` and `[[], [2, 2], [3]]`. 4. No inner iterable evaluation or emissions for that outer occurrence. 5. Conditional expression emits one of two values; filter emits nothing on rejection. 6. Flattening preserves occurrences, deduplication intentionally removes some. 7. Inner lengths may partition a total N; work includes outer visits plus total inner visits, not necessarily a product of equal lengths. 8. 0+1+2+3+4=10. 9. It is exhausted unless recreated from reusable input. 10. The output contains references to the same objects unless explicitly copied/transformed. 11. It truncates at the shortest row, hiding shape violations. 12. Input, captured references, consumer state and materialized downstream outputs can still occupy memory. 13. Selection is not admission; otherwise filtering could hide a contract violation. 14. Examples: global duplicate checks, contextual validation, early termination or controlled side effects. 15. Repeated equal keys overwrite earlier values. 16. Write independent exact fixtures with repeated and distinct IDs, empty/ragged inputs, compare original input after both outcomes and assert required error types; inject a known defect to check detection.

Practical gates (all required independently): implement both required flattening versions, explain an execution trace, complete the Lab 2 independent tests including a filtered-out malformed row and duplicate, solve at least one new nested transformation and the integrated project acceptance fixtures, detect and correct a deliberate defect, and defend complexity and shape choices without AI. If any practical gate fails, revisit the relevant section, design a fresh fixture, and repeat independently. A theory score alone does not establish mastery.

## 18. Summary and next learning requirement

Nested comprehensions are expressions for building collections; their clauses correspond to nested control-flow blocks in left-to-right order. Distinguish the traversal domain from the emitted structure. Preserve record identity and ordering when the contract requires it, compute output size before allocation, and avoid assuming every nested loop is quadratic. Use lazy traversal for appropriate bounded consumers; use explicit loops for complex validation, state and effects. Keep pure selection separate from admission and use independently designed tests to prove that a readable refactor still satisfies the requirement.

The next scheduled lesson is `10-common-collection-bugs-and-readability-review.md`, which consolidates indexing, mutation, aliasing, missing keys, inappropriate collection choice, deduplication and sorting errors. Complete this lesson's practical evidence before studying that file; file-design progress is not equivalent to learning completion.
