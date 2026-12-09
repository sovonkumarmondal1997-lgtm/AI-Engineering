# 02 — Short-Circuiting, Chained Comparisons and Conditional Expressions

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC01-Conditionals-Boolean-Logic-and-Expressions/`  
**Level:** Beginner → independent foundational programming  
**Estimated study time:** 2–3 hours, excluding independent remediation.

## 1. Purpose, prerequisites and outcomes

In File 01, you learned how a program selects a branch. Here you will learn how Python decides which parts of a *condition or expression* it actually evaluates. This distinction is essential: even before a program enters an `if` block, evaluating a badly written condition can cause an exception, discard a valid input, or perform an unwanted operation.

This lesson connects the values, object semantics and operators from Module 02 with the computational thinking and correctness reasoning from Module 01. It prepares you to write safe loop conditions, process synthetic transactions, design reusable validation functions, and reason about data admission in later data and AI engineering modules.

You should finish able to:

- Predict which operands are evaluated, in which order, and what object is returned by `and`, `or` and `not`.
- Distinguish truth testing, Boolean values, missing values and operand selection.
- Construct safe, ordered guards for division, sequence access, mapping access and bounded numeric input.
- Translate mathematical ranges into chained comparisons, including exact boundaries, and prove why the shared expression is evaluated only once.
- Choose between a conditional expression and an `if/else` statement, including when the selected result is falsy.
- Trace, test, debug and independently refactor expressions without changing their contract.

### Prerequisite diagnostic

Review [File 01](01-conditionals-guards-and-boolean-logic.md), and Module 02 lessons 06 (operators), 11 (lists), 15 (dictionaries), 19 (truthiness), 21 (identity), and 23 (`None` and missing values). Recall the difference between a value and its truth value.

Predict: `bool(0)`, `bool("False")`, `0 is None`, `3 < 3`, and `3 <= 3`. Then explain why a comparison such as `None > 0` is not an appropriate missing-value test. Self-check: the results are `False`, `True`, `False`, `False`, `True`; ordering `None` and an integer raises `TypeError`. If you cannot explain these results, revisit the earlier lessons before proceeding.

### Study environment and method

Use a disposable local folder and a Python 3 interpreter. Python 3.12 is the reference language baseline. Record your actual version using `python --version` (or `python3 --version` or `py -3 --version`, as appropriate). Save and run one example at a time, for example `python expression_lab.py`. All fenced `python` blocks are independent runnable examples; fences marked `text` contain expected output, pseudocode or intentionally faulty examples that should not be run together with working code. No external dependencies, credentials, network requests, or paid resources are required. Use synthetic data exclusively.

For each example: write down the required result and type, mark the order of evaluation, predict skipped expressions, execute, compare, and change one input. Expected outputs in this lesson are specifications for your local reproduction, not records of your own execution.

## 2. Fundamental terminology and mental model

| Term | Meaning |
|---|---|
| Operand | An expression supplied to an operator, such as `count` in `count > 0`. |
| Evaluation | The process of obtaining a value from an expression; it may also raise an exception or change state. |
| Truth testing | Interpreting an object's truth value for a decision. |
| Short-circuiting | Skipping a later operand because the earlier result is sufficient to determine the selected result. |
| Guard | A condition that must hold before a dependent operation is safe or appropriate. |
| Side effect | An observable action beyond yielding a value, such as printing or removing a list item. |
| Precedence | Rules specifying how operators group in an expression. |
| Conditional expression | An expression selecting one of two values according to a condition. |

Think of a receptionist verifying whether a visitor has an appointment before checking the appointment number. If the first check fails, there is no reason to access a nonexistent number. Short-circuiting makes that dependency explicit in a program.

In ordinary Python evaluation, subexpressions are evaluated in a defined order, generally left to right, according to their grouping. Precedence determines the grouping, not a blanket rule that every textual token runs left to right. Boolean operators, comparison chains and conditional expressions have special rules that can skip work. A conditional expression tests its condition before its textual left branch.

At the language level, the runtime obtains an operand object, truth-tests it when required, and either selects that object or evaluates the next expression. A selected list or dictionary is not automatically copied. At the implementation level, an interpreter may use conditional jumps or other equivalent mechanisms. The exact bytecode and optimizations depend on the interpreter/version; the observable language behavior does not depend on memorizing particular instructions.

## 3. Short-circuit evaluation: `and`, `or`, `not`

### 3.1 The `and` operator

Syntax: `left and right`.

1. Evaluate `left` and test its truth value.
2. If it is falsy, the expression yields that very value; `right` is not evaluated.
3. Otherwise evaluate `right` and yield its value.

```text
Evaluate left
     |
Is left truthy?
  |          |
 no         yes
  |          |
use left   evaluate right
  |          |
  +----------+----> result
```

For two operands in an ordinary value-producing expression, there is no mandatory truth test of the selected right operand by `and` itself. An enclosing `if`, `bool()` or another logical operation can require such a test. The result is not automatically converted to a Boolean.

### 3.2 The `or` operator

Syntax: `left or right`.

1. Evaluate `left` and test its truth value.
2. If it is truthy, yield that very value without evaluating `right`.
3. Otherwise evaluate `right` and yield its value.

```text
Evaluate left
     |
Is left truthy?
  |          |
 yes         no
  |          |
use left   evaluate right
  |          |
  +----------+----> result
```

### 3.3 The `not` operator

Syntax: `not operand`. Evaluate and truth-test its one operand, then produce a Boolean representing the opposite truth value. Unlike `and` and `or`, `not` always returns a `bool` when it succeeds. It cannot skip its sole operand. `not not x` produces the same Boolean truth value as `bool(x)` for ordinary successful truth tests; prefer `bool(x)` if conversion is your intention.

### Example 1 — Values, types and truth values

```python
print(repr(0 and 9), type(0 and 9).__name__)
print(repr(3 and 0), type(3 and 0).__name__)
print(repr(0 or 5), type(0 or 5).__name__)
print(repr("ready" or "fallback"))
print(repr([] or {}))
print(not "ready", not [])
print(bool("ready" and 12))
```

Expected output:

```text
0 int
0 int
5 int
'ready'
{}
False True
True
```

Trace `3 and 0`: evaluate `3`; it is truthy, so evaluate `0`; return the integer `0`, not the Boolean `False`. Trace `[] or {}`: the empty list is falsy, so the selected result is the empty dictionary. It is also falsy, but that does not cause `or` to invent a third alternative.

### 3.4 Truth table versus operand selection

| Truth of A | Truth of B (if evaluated) | `A and B` yields | `A or B` yields |
|---|---|---|---|
| False | False | A, B skipped | B |
| False | True | A, B skipped | B |
| True | False | B | A, B skipped |
| True | True | B | A, B skipped |

If both operands are Booleans, this gives the familiar Boolean truth tables. For arbitrary objects, the table describes *which object* is selected. In particular, do not read the second column as proof that the skipped operand was truth-tested. Its hypothetical truth value is included only to illustrate the four logical cases.

Built-in zero values, `None`, empty strings and empty collections are usually the relevant falsy inputs here. Nonempty strings such as `"0"`, `"False"` and `" "` are truthy. Custom objects may define truth testing through `__bool__` or `__len__`; these mechanisms are covered later in object-oriented programming. Truth testing can fail for some objects, so a guard is not a universal guarantee of safety for arbitrary types.

### Example 2 — Observe skipped work

`print()` produces a visible side effect and returns `None`. Use that property solely as a local tracing aid.

```python
print(False and print("AND right"))
print(True or print("OR right"))
print(True and print("AND evaluated"))
print(False or print("OR evaluated"))
```

Expected output:

```text
False
True
AND evaluated
None
OR evaluated
None
```

Neither `AND right` nor `OR right` appears. The inner calls in the last two lines execute before the outer `print` can display their returned `None`. Do not infer that a false result means nothing happened; the right operand might have performed work before yielding a falsy value.

### 3.5 Multiple operands and references

For `a and b and c`, evaluation stops at the first falsy operand that is tested; otherwise the last operand is the result. For `a or b or c`, evaluation stops at the first truthy operand that is tested; otherwise the last operand is the result. The final operand need not be truth-tested merely to return its value. If an earlier evaluated expression raises an exception, the exception propagates; later operands do not serve as exception handlers.

### Example 3 — Selection does not copy data

```python
primary = ["event-1"]
backup = ["event-2"]
selected = primary or backup
print(selected is primary)
selected.append("event-3")
print(primary)
print(backup)
print(None or "" or "local")
print("ready" and 7 and 0)
```

Expected output:

```text
True
['event-1', 'event-3']
['event-2']
local
0
```

`selected` and `primary` refer to the same list. If you require independent mutable state, explicitly choose an appropriate copying strategy. A short expression is not a defensive copy or a memory isolation boundary.

## 4. Guarding operations that could fail

A useful guard expresses a precondition for a later computation. Order requirements by dependency first, then consider cost. Never move an expression before the check that makes it safe.

### Example 4 — Missing input and a positive range

```python
x = None
print(x is not None and x > 0)
x = 0
print(x is not None and x > 0)
x = 3
print(x is not None and x > 0)
```

Expected output:

```text
False
False
True
```

| x | First comparison | Second comparison | Result |
|---|---|---|---|
| `None` | False | Skipped | False |
| `0` | True | False | False |
| `3` | True | True | True |

This guard assumes `x` is either `None` or an orderable numeric value. If `x` is untrusted and might be a string or collection, the `None` check alone is insufficient. Reversing the tests can raise `TypeError` before the absence check is reached.

### Example 5 — Division and sequence access

```python
total = 120
count = 0
if count > 0 and total / count >= 10:
    print("Above target")
else:
    print("No qualifying average")

records = []
if records and records[0] == "READY":
    print("First record ready")
else:
    print("No ready first record")
```

Expected output:

```text
No qualifying average
No ready first record
```

In the first case, the count condition protects division, assuming nonnegative integer counts and numeric totals. Zero is not a denominator. In the second case, testing a list for nonemptiness protects index 0. A nonempty list does not guarantee an arbitrary index is valid: for a nonnegative integer index use `0 <= index < len(records)` before indexing. Decide how to handle negative indices according to the contract rather than inadvertently admitting Python's negative-index behavior.

In an actual reporting application, an absent average and an average below a target may require different outputs. Do not combine them in one branch unless the requirements explicitly allow it. This example intentionally asks only whether there is a qualifying average.

### Example 6 — Mapping and type guards

```python
record = {"status": "ready", "amount": "5000"}
valid = (
    "amount" in record
    and type(record["amount"]) is int
    and 0 <= record["amount"] <= 100000
)
print(valid)
record = {"status": "ready"}
valid = (
    "amount" in record
    and type(record["amount"]) is int
    and 0 <= record["amount"] <= 100000
)
print(valid)
```

Expected output:

```text
False
False
```

The membership check protects dictionary lookup; the exact type check protects numeric ordering. `type(value) is int` is intentional for this exercise's built-in integer contract: Python's `bool` is a subtype of `int`, and a permissive integer check could accept `True` as 1. In other applications, choose a validation policy appropriate to the accepted types instead of applying exact type checks indiscriminately.

Assume a built-in, locally owned dictionary whose contents are not concurrently modified. If it can change between checks and use, validating and reading separate times is not a general synchronization solution. Complex shared-state handling belongs to later modules. For a stable single record, a named value read once often improves clarity.

### 4.1 `or` can also guard work

For the business rule “use the valid local value, otherwise derive a substitute”, `or` is suitable only if *truthiness* accurately represents validity. If `0`, `False` or an empty collection are valid, a truthiness-based default would violate the contract. If the first condition is truthy, the alternative expression will not run; if evaluating the first condition raises, `or` does not catch the exception.

### Example 7 — Missing is not the same as falsy

```python
configured_limit = 0
wrong_limit = configured_limit or 5
correct_limit = 5 if configured_limit is None else configured_limit
print(wrong_limit, correct_limit)
configured_limit = None
print(5 if configured_limit is None else configured_limit)
raw_name = "   "
print(raw_name.strip() or "anonymous")
```

Expected output:

```text
5 0
5
anonymous
```

In this example a limit of zero disables retries and must be preserved. For a display name, the stated policy treats an empty or whitespace-only string as absent, so `strip()` followed by `or` is appropriate for a known string input. These two defaults use different policies. Never choose a default expression without first defining what “missing” means.

## 5. Chained comparisons

### 5.1 Mathematical intervals and syntax

Python permits adjacent comparisons in one expression. `lower <= value <= upper` represents both `lower <= value` and `value <= upper`, with the intermediate expression evaluated only once. The second comparison is reached only if the first comparison's result is truthy.

For ordinary integers:

| Interval | Python | Includes endpoints? |
|---|---|---|
| Closed [1, 5] | `1 <= x <= 5` | Both |
| Open (1, 5) | `1 < x < 5` | Neither |
| Half-open [1, 5) | `1 <= x < 5` | Lower only |
| Half-open (1, 5] | `1 < x <= 5` | Upper only |

### Example 8 — Predict endpoints

```python
x = 1
print(1 < x < 5, 1 <= x < 5)
x = 3
print(1 < x < 5, 1 <= x < 5)
x = 5
print(1 < x < 5, 1 <= x <= 5)
print(2 < 5 > 3)
print(1 != 2 != 1)
```

Expected output:

```text
False True
True True
False True
True
True
```

The last two lines show that a comparison chain relates adjacent pairs only. `2 < 5 > 3` does not compare 2 with 3. `1 != 2 != 1` is true because both adjacent pairs are unequal, although the first and final operands are equal. Do not use an inequality chain to assert that all values are distinct. Mixed operators are permitted, but prefer explicit named predicates if their meaning is not immediately clear.

### 5.2 Single evaluation of the shared operand

Consider `lower < measurement < upper` where `measurement` is an expression obtaining a value. A conceptual evaluation algorithm is:

```text
Evaluate lower once -> L
Evaluate measurement once -> M
Compare L < M -> first_result
If first_result is falsy:
    yield first_result; do not evaluate upper
Otherwise:
    evaluate upper once -> U
    yield the result of M < U
```

This is explanatory pseudocode, not a literal source-to-source rewrite: keep the evaluation of the first operand before the shared operand, and do not eagerly evaluate the upper bound. For normal built-in numeric comparisons the results are Booleans. User-defined rich comparisons can return other objects, and a nonfinal comparison must be truth-tested to decide whether the chain continues; array-style ambiguous truth results require specialist handling later.

### Example 9 — A shared expression with a visible state change

```python
readings = [4, 9]
result = 1 < readings.pop(0) < 5
print(result, readings)
readings = [4, 9]
result = 1 < readings.pop(0) and readings.pop(0) < 5
print(result, readings)
```

Expected output:

```text
True [9]
False []
```

| Form | First reading | Second comparison uses | Remaining list | Result |
|---|---:|---:|---|---|
| Chain | 4 | Same 4 | `[9]` | True |
| Repeated call | 4 | New 9 | `[]` | False |

The `pop(0)` call removes the first element and returns it. Here it demonstrates a single evaluation, not a recommendation to use state-mutating comparisons or a queue based on front-removal from large lists. The example deliberately uses two-element lists. In normal code, read once into a clearly named variable when the operation is significant or stateful.

### Example 10 — The final operand can be skipped

```python
remaining = []
print(5 < 2 < remaining[0])
print(0 < 2 < 5)
```

Expected output:

```text
False
True
```

Because `5 < 2` is false, Python never attempts the invalid lookup. If the first comparison were true, the final operand would be evaluated and could raise `IndexError`. Do not rely on an unrelated inequality to protect a list access in a real program; use an explicit guard that establishes index validity.

### 5.3 Boundaries and domain validity

A range test does not convert text to numbers and does not establish that the source is trustworthy. Validate the type and missing-value policy before checking bounds. Numeric special values require particular attention: a floating-point NaN is unordered in ordinary float comparisons, so a range test rejects it, while `not (x < lower or x > upper)` may incorrectly admit it.

### Example 11 — A floating-point boundary trap

```python
x = float("nan")
print(0.0 <= x <= 1.0)
print(not (x < 0.0 or x > 1.0))
```

Expected output:

```text
False
True
```

If the domain requires finite floats, use an explicit finiteness policy, for example `math.isfinite` after a suitable type check. Revisit Module 02 numerical precision before applying thresholds to floating-point model outputs. The remaining exercises use bounded integers to isolate logical reasoning from rounding.

## 6. Conditional expressions (`value_if_true if condition else value_if_false`)

A conditional expression is used when a program needs a *value* rather than a collection of statements. Its three conceptual parts are the result expression for a truthy condition, the condition, and the result expression for a falsy condition. It is sometimes called a ternary expression because it has three parts.

Evaluation order differs from the written order:

```text
Evaluate condition first
       |
   Truth test
    /     \
 true    false
   |        |
left expr  right expr
   |        |
   +--------+----> selected value
```

The unselected expression is not evaluated. Both branches must still be syntactically valid Python; a syntax error cannot be hidden in an unselected branch of a script. A conditional expression may be used wherever the appropriate expression syntax permits, for example on the right-hand side of an assignment or as a function argument. It does not require both branches to have the same type, but the consumer's contract may require consistent result types.

### Example 12 — Expressing a simple selection

```python
amount = 5000
label = "REVIEW" if amount >= 5000 else "ACCEPT"
print(label)
if amount >= 5000:
    label = "REVIEW"
else:
    label = "ACCEPT"
print(label)
```

Expected output:

```text
REVIEW
REVIEW
```

Both forms express the same single threshold rule for a valid amount. They are not replacements for the entire previous lesson's multi-tier classifier. Prefer the expression when both choices are simple values; prefer the statement for multiple actions, validation stages, or several priority rules.

### Example 13 — The selected branch can be falsy

```python
count = 0
total = 30
average = total / count if count > 0 else None
print(average)
condition = True
print(0 if condition else 99)
print(condition and 0 or 99)
```

Expected output:

```text
None
0
99
```

The division does not occur. The last line is a classic faulty imitation of a conditional expression: because the intended true result is zero, the `or` fallback replaces it. The real conditional expression returns zero as required. Do not substitute `condition and A or B` for `A if condition else B`.

### 6.1 Readable expression versus nested expression

A sequence such as `"A" if first else "B" if second else "C"` groups as `"A" if first else ("B" if second else "C")`. Python first tests `first`, and only if needed tests `second`. For several categories or policy priorities, prefer `if/elif/else` with meaningful names and a decision table rather than nesting conditional expressions. Do not use a conditional expression just to hide side effects: ordinary statements show the intended actions more directly.

## 7. Precedence, evaluation order and observable effects

For the operators relevant here (stronger binding first): grouping and calls/indexing; arithmetic; bitwise operators; comparisons (including identity and membership); `not`; `and`; `or`; conditional expressions. This is a selected subset, not a complete precedence table. Use parentheses to clarify intentional grouping, but remember that parentheses do not force a skipped operand to execute.

### Example 14 — Grouping can change the result

```python
print(True or False and False)
print((True or False) and False)
print(not 2 == 3)
print(1 + 2 * 3)
print(10 + (2 if False else 3))
print(10 + 2 if False else 3)
```

Expected output:

```text
True
False
True
7
13
3
```

In line 1, `and` groups more tightly than `or`, but its entire right-side expression is skipped because the left operand of `or` is truthy. In line 2 the parenthesized result becomes the left operand of `and`, so the final `False` is reached. Line 3 is equivalent to `not (2 == 3)`. Line 6 groups as `(10 + 2) if False else 3`, so the addition does not execute. Operator precedence is about structure, while evaluation order and short-circuit rules determine execution.

### Example 15 — A conditional expression evaluates its middle first

```python
steps = ["condition"]
result = "left" if steps.pop() == "condition" else steps[0]
print(result, steps)
```

Expected output:

```text
left []
```

The condition removes the only list item, then the selected left expression produces `"left"`. Accessing `steps[0]` would fail if reached. This example is for tracing only; prefer a separate statement for any state mutation in production code.

### 7.1 Bitwise operators and eager arguments are different

`&`, `|` and `~` are not short-circuit Boolean operators. For built-in Booleans, `&` and `|` can yield similar truth values, but both operands are evaluated if evaluating the first succeeds. For integers they operate on bit patterns; do not replace `and` or `or` with these operators in a scalar guard. `~` is bitwise inversion, not logical negation.

### Example 16 — Eager operand evaluation

```python
values = [1]
print(False and values.pop())
print(values)
print(False & bool(values.pop()))
print(values)
```

Expected output:

```text
False
[1]
False
[]
```

Likewise, ordinary function arguments are evaluated before the function executes. An expression like `max(0, 10 / count)` cannot protect the division when `count` is zero. Do not try to implement lazy value selection merely by passing both branch computations into a normal function. Function design, callable arguments and array-oriented operations belong to later modules.

### 7.2 Cost and safety considerations

When independent pure tests can be reordered without changing policy, checking a cheap discriminating predicate first may save an expensive check. Suppose a guard is true for 20 of 100 records and a dependent check is required only for those records. Under those stated assumptions, the dependent check executes 20 times rather than 100: 80 evaluations are avoided. This is a count-based illustration, not a timing benchmark or a guarantee about production workloads.

For a fixed expression with a bounded number of constant-cost operations, time and extra reference storage are constant relative to the number of records. For a chain of k adjacent comparisons, up to k comparisons are evaluated; the chain may stop earlier. Actual costs depend on operand operations, including string length, collection lookup, integer magnitude, custom methods and temporary allocation. Short-circuiting does not make an expensive evaluated operand cheap. It also cannot undo a side effect already performed.

Use pure predicates where possible. Never place required audit logging, cleanup, authorization enforcement, or state mutation solely in an operand that may be skipped. A local Python guard is not an authentication system, an atomic transaction, or a substitute for authorization at a service boundary. Validate inputs before expensive conversion or computation, and keep network requests, real credentials, and production data outside this lab.

## 8. Guided practical lab — Validate a synthetic feature and select a review decision

**Difficulty:** Intermediate within this foundation module. **Lesson:** File 02. **Prerequisites:** File 01, dictionaries, identity checks and integer comparisons. **Purpose:** Convert a written contract into ordered guards, a range test and a value-selection expression. This is a local rule-based simulation, not a trained model, real financial decision or production risk policy.

### 8.1 Problem and contract

A hypothetical feature pipeline receives a single synthetic score and an optional review threshold. A score of zero is meaningful. A threshold of zero is also meaningful. Do not lose either through a truthiness-based fallback. The `enabled` flag indicates whether this particular review rule is active. The output is one status string. The priority of validation, disabled mode and missing data is part of the exercise contract, not a general business rule.

| Input | Allowed | Meaning |
|---|---|---|
| `score` | Built-in integer in [0, 100], or `None` | `None` means unavailable, not zero. |
| `threshold` | Built-in integer in [0, 100], or `None` | `None` selects default 70. |
| `enabled` | Exactly `True` or `False` | Strings and integers are invalid flags. |

Reject floats, strings, booleans in numeric fields, out-of-range integers and other objects without coercion. Inputs are named variables already bound to local values; no parsing or external storage is required.

| Priority | Condition | Output |
|---:|---|---|
| 1 | Any input violates its allowed domain | `INVALID` |
| 2 | All inputs valid and rule disabled | `DISABLED` |
| 3 | Rule enabled and score missing | `MISSING` |
| 4 | Rule enabled, score present, score at or above effective threshold | `REVIEW` |
| 5 | Rule enabled, score present, score below effective threshold | `ACCEPT` |

A missing threshold is valid. A disabled rule does not excuse an invalid score or threshold. For example, a disabled record with a missing score is `DISABLED`, but a disabled record with a negative score is `INVALID`.

### 8.2 Decompose before coding

1. Check the score domain using a disjunction: absence is permitted; otherwise check the exact type before ordering.
2. Validate the threshold similarly, and validate the flag separately.
3. Handle invalid data first, then disabled state, then absence of the score.
4. For valid enabled present data, select the effective threshold with an explicit `None` check and select the label using a conditional expression.
5. Emit one status. Do not mutate inputs.

```text
START
  |
Validate all three input domains
  | invalid --------------------------> INVALID
  | valid
Is enabled false? ---- yes ----------> DISABLED
  | no
Is score None? ------- yes ----------> MISSING
  | no
Select effective threshold (70 only for None)
  |
Is score >= effective threshold?
  | yes                              | no
REVIEW                              ACCEPT
  +-----------------------------------+
                   |
                emit status
```

Before writing code, create a paper oracle from this decision table. A test oracle is an independent specification of expected results. Do not derive it by copying the expression you intend to test.

### 8.3 Guided implementation

```python
score = 0
threshold = 0
enabled = True

score_valid = score is None or (
    type(score) is int and 0 <= score <= 100
)
threshold_valid = threshold is None or (
    type(threshold) is int and 0 <= threshold <= 100
)
flag_valid = type(enabled) is bool

if not (score_valid and threshold_valid and flag_valid):
    status = "INVALID"
elif not enabled:
    status = "DISABLED"
elif score is None:
    status = "MISSING"
else:
    effective_threshold = 70 if threshold is None else threshold
    status = "REVIEW" if score >= effective_threshold else "ACCEPT"

print(status)
```

Expected output:

```text
REVIEW
```

Walkthrough for the given values: `score is None` is false, exact integer type is true, and both endpoint comparisons are true. The threshold guard follows the same path. The flag passes its exact type check. The first three branches are not selected. Because `threshold is None` is false, the effective threshold is zero. The score equals it, so `REVIEW` is selected. Had you used `threshold or 70`, the result would incorrectly have been `ACCEPT`.

For `score = "0"`, the absence test fails and the type test is false; the range comparison is skipped, so no string/integer ordering occurs. The first branch emits `INVALID`. For `score = None`, the absence check succeeds; the type and range tests are skipped. The rule's disabled or missing branch is selected before attempting the final numeric comparison.

### 8.4 Guided verification matrix

Run the same script repeatedly, replacing only the three input assignments. Use these expected outcomes before executing; record observed outcomes and errors separately. For each boundary, explain why equality belongs to its stated class.

| ID | Score | Threshold | Enabled | Expected status | Reason |
|---|---|---|---|---|---|
| T01 | 0 | 0 | `True` | REVIEW | Valid zero threshold, equality |
| T02 | 0 | `None` | `True` | ACCEPT | Default threshold |
| T03 | 69 | `None` | `True` | ACCEPT | Just below default |
| T04 | 70 | `None` | `True` | REVIEW | Default boundary |
| T05 | 71 | `None` | `True` | REVIEW | Just above default |
| T06 | 100 | 100 | `True` | REVIEW | Upper endpoint |
| T07 | 99 | 100 | `True` | ACCEPT | Just below custom limit |
| T08 | `None` | 50 | `True` | MISSING | Absent score |
| T09 | `None` | `None` | `False` | DISABLED | Disabled before missing |
| T10 | 80 | 50 | `False` | DISABLED | Rule disabled |
| T11 | -1 | 50 | `False` | INVALID | Invalid before disabled |
| T12 | 101 | 50 | `True` | INVALID | Score above domain |
| T13 | `"70"` | 50 | `True` | INVALID | Wrong score type |
| T14 | `True` | 50 | `True` | INVALID | Boolean not score |
| T15 | 70.0 | 50 | `True` | INVALID | Float not score |
| T16 | 70 | -1 | `True` | INVALID | Threshold below domain |
| T17 | 70 | 101 | `True` | INVALID | Threshold above domain |
| T18 | 70 | `False` | `True` | INVALID | Boolean not threshold |
| T19 | 70 | 50 | `"False"` | INVALID | String not flag |
| T20 | 70 | 50 | 1 | INVALID | Integer not flag |

**Failure drill:** On a disposable copy, change the effective-threshold expression to `threshold or 70`. Predict the failing cases before running T01 and T02. Restore the correct implementation and re-run both. Then change `score >= effective_threshold` to `score > effective_threshold`, predict the equality failures, and restore the original. Preserve the original expectations; never alter them just to make an incorrect implementation pass.

**Acceptance:** Every specified test must return the exact string without exceptions, with validation and precedence preserved. Add at least four fresh cases not in the table, including an invalid threshold when disabled and a valid custom threshold just above the score. Keep both the predicted and observed outcomes, and explain why the mutation tests are capable of detecting faults.

**Cost and safety:** Only bounded, constant-size synthetic values and fixed work are needed. A bounded built-in integer domain makes comparisons constant cost for this contract; no meaningful timing claim follows. Do not use real data, execute code from raw inputs, or attach external services. Inputs remain unchanged. For an eventual pipeline, validation, scoring and reporting can be separated into functions after Module 04; no function definitions or loops are required for this lab.

## 9. Independent practical exercises (no complete solutions)

Complete the following after the guided lab. Write pseudocode and an expected-results table before implementation; use a fresh local script per exercise. Try without AI or copying the guided implementation. Hints are progressively revealing; use them only after a first attempt. Each task uses the same local-only safety rules and Python baseline as Section 1. For each task submit source, a trace of at least one skipped operand, expected versus observed results, a debugging note and an explanation of correctness. Tests must include the given cases plus a fresh boundary and a fresh invalid case where relevant.

### Exercise A — Safe denominator gate (beginner)

**Objective:** Arrange guards so a potentially invalid division is never reached. **Inputs:** `total` (exact built-in integer 0–1000), `count` (exact built-in integer 0–100), or invalid values of either type/range. **Output:** `INVALID` for an out-of-domain input; `UNAVAILABLE` for valid inputs with count zero; `TARGET` for valid nonzero count with average at least 10; otherwise `BELOW`. Use integer-domain checks and a suitable safe division guard or an explicit branch. No conversion of text or Boolean values. For example, `(20, 2)` → `TARGET`, `(19, 2)` → `BELOW`, `(0, 0)` → `UNAVAILABLE`, `(20, -1)` → `INVALID`, `("20", 2)` → `INVALID`. Include `(0, 1)` and invalid total with zero count. Keep the original contract for equality. Fixed work on bounded inputs only.

**Hints:** (1) Check exact types before bounds. (2) Unavailable is not below target. (3) Identify the precondition for a valid denominator before considering the average. **Acceptance:** all expected statuses, no exceptions for specified invalid types, and no division on invalid or zero counts. Explain how a reversed guard could fail.

### Exercise B — Preserve a configured zero (beginner → intermediate)

**Objective:** Select a configuration value without conflating absence and falsiness. **Input:** `retry_limit`, either `None` or an exact built-in integer 0–5. **Output:** print the effective integer (default 3 for `None`), or `INVALID` for all other inputs. Cases: `None` → `3`; `0` → `0`; `1` → `1`; `5` → `5`; `-1`, `6`, `False`, `"3"` → `INVALID`. Design a validation guard and then a conditional expression. Use no network calls; the configuration is only a value selection exercise, not actual retry execution.

**Hints:** (1) Absence and zero have different contracts. (2) Validate before selecting the value. (3) Explain why `retry_limit or 3` is a counterexample. **Acceptance:** valid cases produce an integer, not a string or Boolean; invalid cases yield the exact error label, with zero retained. Change the default to 4 on your own and verify only the absent case changes.

### Exercise C — Prove a single evaluation (intermediate)

**Objective:** Distinguish chained comparisons from repeated state-changing expressions. **Input:** a local built-in list `samples` of two bounded integers; bounds fixed at 1 and 5, exclusive. **Output:** print the decision for the first sample and the remaining list, consuming exactly one sample for a valid nonempty input. Extend your program to handle empty lists by printing `EMPTY` without consuming anything; for this extension the admitted list has length 0 or 2, both elements exact integers within 0–10 when present; reject other shapes/types as `INVALID` without mutation. No loops are needed for a fixed two-element shape. Cases: `[4, 9]` → `True [9]`; `[1, 4]` → `False [4]`; `[5, 2]` → `False [2]`; `[]` → `EMPTY`; `[4]` → `INVALID`; `[4, "9"]` → `INVALID`. You may use `pop(0)` only after validating the entire admitted shape. Provide a trace of the original chain and a hypothetical incorrect rewrite with two `pop(0)` calls using a disposable list; do not run the faulty rewrite against any real data.

**Hints:** (1) Shape and type checks precede access. (2) Both adjacent comparisons must refer to the same measurement. (3) Compare the list state after one read with the state after two reads. **Acceptance:** one removal only for admitted nonempty inputs, no mutation of invalid or empty inputs, correct exclusive boundaries. Explain why a short-circuited second comparison does not reverse the first removal.

### Exercise D — Conditional-expression refactoring and independent review (intermediate)

**Objective:** Refactor without weakening a contract or introducing eager evaluation. **Inputs:** `available` (exact Boolean), `price` (`None` or an exact built-in integer 0–100). **Output:** `INVALID` when either input is invalid; `UNAVAILABLE` when available is false or price is `None`; otherwise the integer price (including zero). Examples: `(True, 0)` → `0`, `(True, 100)` → `100`, `(True, None)` → `UNAVAILABLE`, `(False, 20)` → `UNAVAILABLE`, `(False, -1)` → `INVALID`, `(1, 20)` → `INVALID`. Write a statement-based solution, then refactor only the final two-way selection to a conditional expression if it remains readable. Compare both results against your prewritten oracle. A reviewer suggests the following expression after validation:

```text
result = (available and price) or "UNAVAILABLE"
```

Find an admitted counterexample and explain precisely how the returned operand flows through both operators. Propose your own correction; do not copy a model-generated replacement. **Acceptance:** both versions agree on every prewritten and fresh case, preserve zero and reject invalid inputs before selection, and you can defend the readability of your chosen final form. No external price data or financial computation is required.

## 10. Debugging and common mistakes

| Symptom or mistake | Root cause | Investigation / correction |
|---|---|---|
| `TypeError` in a missing-value guard | Numeric ordering ran before validating type or absence | Split predicates; test absence/type first. |
| `ZeroDivisionError` despite an apparent check | Division was evaluated before the guard, or the check used the wrong operand | Trace the exact denominator and evaluation order. |
| `IndexError` or `KeyError` | Access evaluated before required shape/membership check | Check admitted index or key before lookup. |
| Default replaces a legitimate 0 | Truthiness incorrectly used as absence | Define missing explicitly; preserve valid falsy values. |
| `result is True` is false even for a truthy result | `and`/`or` may return a non-Boolean object | Inspect `repr(result)` and `type(result)`; convert explicitly if a Boolean is required. |
| Unexpected mutation or missing print | An evaluated operand had side effects, or the operand was skipped | Separate required effects into ordinary statements. |
| Range admits/excludes an endpoint | Wrong strict/non-strict operator | Test below, equal and above every boundary. |
| Chain checks the wrong property | Adjacent pairs confused with all-pairs comparison | Expand the intended relationships explicitly. |
| `&` used for a scalar guard | Bitwise evaluation is not short-circuiting | Use scalar Boolean operators; revisit array semantics later. |
| Complex one-liner hides policy | Concision prioritized over explicit control flow | Use named predicates, decision table and branches. |
| Tests pass but skipped path is untested | Tests only check final output on happy path | Observe safe side effects or use a sentinel operation in a disposable trace. |

### Systematic debug procedure

1. Reproduce with the smallest synthetic input that fails; record its exact type and value.
2. Write the intended result and contract independently of code.
3. Add parentheses on paper to expose precedence. Mark the first expression actually evaluated.
4. Use a trace table with the columns `step`, `operand`, `evaluated/skipped`, `value/type`, `truth test` and `state change`.
5. Fix the earliest incorrect dependency, result selection or boundary. Do not catch every exception to conceal a faulty guard.
6. Re-run the original test and neighboring normal/boundary/invalid cases. Remove temporary debugging prints; ensure required production effects have not been moved into optional operands.

For example, for `configured_limit = 0` and `configured_limit or 5`: step 1 obtains the integer zero; step 2 truth-tests it as false; step 3 evaluates integer five and returns it. There was no syntax or runtime error, but the program violated the configuration requirement. This is a logical defect, and an exception-only test would not detect it.

## 11. Industry applications and engineering boundaries

| Discipline | Application | Required engineering judgment |
|---|---|---|
| Software engineering | Feature flags and configuration defaults | Distinguish false, missing and disabled; keep effectful operations explicit. |
| Backend engineering | Check request fields before accessing them | Guards complement, but do not replace, authentication, authorization and schema validation. |
| Data engineering | Admit a valid feature before performing a transformation | Separate missing and invalid records; validate types and preserve zeros. |
| DevOps/SRE | Decide whether a bounded synthetic metric crosses an alert threshold | Use exact threshold policy; do not hide mandatory alert/audit actions in optional operands. |
| ML engineering/MLOps | Guard scalar feature evaluation or select a fallback model identifier | Numeric domain and finiteness matter; do not use scalar truth testing on arbitrary arrays. |
| Generative AI engineering | Use a fallback prompt configuration only if missing according to contract | An empty prompt may be invalid or intentional; define the policy first. |
| Agentic AI | Test authorization and policy preconditions before a proposed action | Actual external actions require separately enforced permissions and approvals; no live actions in this lesson. |
| AI infrastructure | Avoid computing a local estimate when required metadata is absent | Measure real savings separately; an expression trace is not a throughput benchmark. |

These scenarios illustrate the same programming principles; they are not implementations of production services. Later modules introduce functions, exceptions, type annotations, concurrent state, API validation and specialized numerical libraries. For NumPy-style arrays or tensors, element-wise selection and truth evaluation have different contracts; do not transplant scalar `and`/`or` into vectorized logic. Learn their documented semantics when those libraries are introduced.

## 12. Knowledge assessment and mastery gate

Answer independently before reviewing earlier sections. Do not use a tool to obtain answers during the first attempt.

1. What is evaluated, truth-tested, skipped and returned by `[] and 10`, `[] or 10`, and `not []`? Include types.
2. Why does `0 or 5` return 5? When is that correct, and when is it a defect?
3. Describe the order in `x is not None and x > 0`. Which invalid type is still not protected by that guard alone?
4. Expand `1 < value <= 5` conceptually. Why is duplicating a stateful expression not equivalent?
5. Does `1 != 2 != 1` prove all three values are distinct? Justify.
6. Explain why the condition is evaluated before the textual first branch in a conditional expression.
7. Compare `a or b and c` with `(a or b) and c` using concrete inputs that distinguish them.
8. Explain why `False & expression` and `False and expression` may have different effects.
9. Give a counterexample to using `condition and A or B` as a general conditional selection.
10. What can and cannot be inferred about performance from observing that a right operand was skipped?
11. Design normal, equality-boundary, missing and wrong-type cases for a new scalar threshold guard.
12. When should you replace a conditional expression with ordinary `if/else` statements?

### Evidence and independent defense

Maintain a local learning record (not a new required curriculum file) with interpreter/version, OS, example or exercise identifier, input contract, expected outputs, observed outputs, failed test and corrective change, whether you used AI, and unresolved limitations. Mark each skill as Not assessed, Needs remediation or Demonstrated independently. Use the stage's approved evidence standard when available.

| Skill | Required evidence |
|---|---|
| Operand semantics | Explain result object and type for `and`, `or`, `not`, including a falsy selected value. |
| Evaluation tracing | Correctly identify skipped side effects and chain shared-operand behavior. |
| Guards and defaults | Write a safe type/missing guard and preserve zero on a new input. |
| Comparison boundaries | Demonstrate both endpoint behavior and adjacent-pair interpretation. |
| Conditional selection | Refactor equivalent statement/expression without dropping falsy results. |
| Correctness and debugging | Complete guided matrix, detect both mutations, implement all four independent exercises, and pass fresh tests. |
| Independence and safety | Explain every line; no hidden solution copying, real credentials or unauthorized actions. |

Proposed lesson-level mastery rule: answer at least 10 of the 12 knowledge questions correctly, with questions 1, 3, 4, 6 and 9 mandatory; demonstrate every skill in the table independently, without compensating for a failed critical requirement with a high theory score. If a guard, default, boundary or side-effect test fails, revisit its relevant section, correct the defect and attempt a fresh case. Passing a guided example alone does not constitute mastery.

Use AI only after the independent attempt for explanation or code-review feedback. Keep the original expected cases; compare any AI changes against the requirements, not merely its assertion that tests passed. Reject weakened guards, changed thresholds, deleted checks or misleading claims about return types. Close AI assistance and independently reimplement or modify at least one guard and explain the new result with a paper trace. Record assistance honestly; do not call assisted work independent.

## 13. Summary and curriculum handoff

`and` selects the first falsy left value or the right value; `or` selects the first truthy left value or the right value; `not` yields a Boolean negation. Chained comparisons reuse intermediate values and stop on a falsy nonfinal comparison. Conditional expressions evaluate the condition first and only one result expression. Guard ordering is a correctness requirement, not just an optimization. Choose defaults by their contract, preserve legitimate falsy data, and prefer readable statements when decision policy is complex.

Next: [03-for-while-loops-and-loop-control.md](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md). That lesson introduces iteration, repeated condition checks, state updates and termination. Later, the [transaction classifier and summary project](../Projects/01-transaction-classifier-and-summary.md) combines guarded decisions with loop-based aggregation. Do not implement later projects until their prerequisites are satisfied; these are curriculum paths, not claims that those files already exist.
