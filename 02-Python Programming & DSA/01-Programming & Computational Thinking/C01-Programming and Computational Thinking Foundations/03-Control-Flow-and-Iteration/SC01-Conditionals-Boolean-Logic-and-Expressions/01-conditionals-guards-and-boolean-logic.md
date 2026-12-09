# 01 — Conditionals, Guards and Boolean Logic

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC01-Conditionals-Boolean-Logic-and-Expressions/`  
**Level:** Beginner → independent foundational programming  
**Estimated study time:** 2–3 hours, plus remediation if needed.

## 1. Purpose and learning outcomes

Until now, you have learned how to represent values and calculate results. A program must also decide what to do with those results. For example, a data pipeline must decide whether an input record is valid before accepting it. A monitoring program must decide whether a measured latency is within a permitted range.

This lesson moves from understanding values and expressions (Module 02) to controlling execution. It builds on the problem decomposition, requirements and tracing skills of Module 01, and prepares you for loops, function design and the transaction classifier project.

By the end you should be able to:

- Translate a written decision rule into a Boolean predicate and a Python conditional.
- Explain exactly which branches run, which are skipped, and where execution continues.
- Choose between `if`, `if/else`, `if/elif/else`, independent `if` statements and nested decisions.
- Use comparisons, truthiness, logical operators and guard conditions correctly.
- Design decision tables and trace execution, including equality boundaries, missing inputs and overlapping rules.
- Detect faulty branch ordering, validate inputs, and test and modify a small decision program without AI assistance.

### Prerequisites and diagnostic

Review Module 02 lessons on variables and `None`, operators and precedence, strings, collections, truthiness, identity and equality. Reuse the input–process–output model and Boolean truth tables from earlier computer fundamentals and computational-thinking study. You need no external packages, functions of your own, loops, APIs or ML libraries.

Before proceeding, answer on paper:

1. What is the difference between `amount = 100` and `amount == 100`?
2. What are the values of `5 >= 5`, `bool("")` and `bool("False")`?
3. How does `None` differ from `0`?
4. What does indentation indicate in a Python program?

Self-check: assignment binds a name; comparison tests equality. The three values in question 2 are `True`, `False`, `True`. `None` denotes absence in an appropriate contract, whereas `0` is a numeric value. Indentation determines the grouping of statements. If any answer is unclear, revisit the relevant Module 02 lesson.

### Study method and local setup

Use a disposable local folder and a Python 3 interpreter. Python 3.12 is the reference baseline; record your installed version using `python --version` (or `python3 --version` / `py -3 --version` as appropriate). Use the same interpreter to run a saved script, e.g. `python decision_lab.py`. Each runnable Python block below is self-contained unless explicitly stated otherwise. Copy one at a time, not the entire Markdown file.

For each worked example: read the rule → predict the output → trace on paper → run → compare → explain discrepancies → change one input. Use only synthetic data. No credentials, network access, package installation or paid services are necessary. Use a plain text editor if diagrams are difficult to display; all diagrams have textual alternatives.

## 2. Mental model: execution is a path

**Control flow** means the order in which statements execute. With sequential flow, Python ordinarily runs statements in their written order. A conditional statement changes the path according to a test.

| Term | Meaning |
|---|---|
| Expression | Code evaluated to obtain a value, e.g. `amount >= 100` |
| Statement | An instruction, e.g. `print("Accepted")` |
| Boolean | The logical values `True` and `False` |
| Predicate | A test expressing a yes/no property, e.g. `amount >= 100` |
| Guard | A condition protecting an action or admitting a particular path |
| Branch | A possible path selected by a decision |
| Suite (block) | Statements controlled by a clause |
| Boundary | A value at which a rule changes its result |
| State | Relevant current values and bindings at a point in execution |

Imagine a warehouse with a scanner. The same arrival procedure occurs for every parcel, but only parcels with valid labels are admitted. The scanner's decision is the predicate; admission is the guarded action.

### Example 1 — A single optional action

```python
amount = 120
print("Checking")
if amount >= 100:
    print("Review required")
print("Finished")
```

Expected output:

```text
Checking
Review required
Finished
```

`amount` is bound to an integer. Python compares it with `100`, tests the resulting truth value, runs the indented block when true, then continues at the final unindented statement. Change `amount` to `99`: the middle message is skipped, but both other messages still appear.

```text
Start -> Checking -> amount >= 100?
                         | yes       | no
                         v           |
                    Review required  |
                         |           |
                         +----+------+
                              v
                           Finished -> End
```

The diagram describes the *language-level* execution path, not CPU instruction counts. A Python implementation parses the source and performs operations to realize this behavior; CPython ordinarily compiles source into bytecode and evaluates it. Exact bytecode, optimization and machine-level branch behavior are implementation-dependent and are not needed to reason about this example.

## 3. Boolean values, comparisons and truthiness

### 3.1 Comparison expressions

Use comparisons to express the intended relationship between values.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal in value | `5 == 5` | True |
| `!=` | Not equal in value | `5 != 6` | True |
| `<` | Strictly less | `5 < 5` | False |
| `<=` | Less or equal | `5 <= 5` | True |
| `>` | Strictly greater | `6 > 5` | True |
| `>=` | Greater or equal | `5 >= 5` | True |
| `is` | Same object | `None is None` | True |
| `is not` | Different objects | `0 is not None` | True |
| `in` | Membership | `"ready" in ("ready", "done")` | True |
| `not in` | Non-membership | `"error" not in ("ready", "done")` | True |

The examples use built-in types. User-defined types and array libraries can implement different comparison behavior; defer those details.

Use `==` for value equality, not `is`. Use `is None` when testing the absence sentinel. Membership in a dictionary normally checks keys; membership in a string checks substrings. Check units and compatible types before ordering values. For example, a string `"100"` is not the integer `100`; comparing them with `>=` raises `TypeError`. Do not compare numerical data as text by accident.

```python
amount = 100
print(amount < 100)
print(amount == 100)
print(amount >= 100)
print("100" == amount)
```

Expected output:

```text
False
True
True
False
```

The distinction between inclusive and exclusive thresholds is a requirements decision, not a formatting preference.

### 3.2 Truth testing

Python permits more than literal Booleans in conditions. It tests whether the evaluated object is truthy or falsy. `bool(value)` exposes the same truth value for ordinary built-in objects.

| Falsy example | Truthy counterpart |
|---|---|
| `False` | `True` |
| `None` | `"None"` |
| `0`, `0.0` | `-1`, `0.1` |
| `""` | `" "`, `"False"`, `"0"` |
| `[]`, `()`, `{}`, `set()` | `[0]`, `(0,)`, `{"x": 0}`, `{0}` |

An empty container can be false even though its type is not `bool`. A non-empty container can be true even if it contains falsy elements. User-defined objects can customize truth testing; for some objects it can raise an exception. Treat that as a later interface-design concern.

```python
records = []
if not records:
    print("No records")

score = 0
if score is None:
    print("Missing")
else:
    print("Present:", score)

print(bool("False"))
```

Expected output:

```text
No records
Present: 0
True
```

Do not use `if not score` to mean “missing” if zero is valid. Do not use `bool(raw_text)` to parse textual true/false flags: the string `"False"` is nonempty. Interpret such flags by an explicit input contract and reject unrecognized representations.

## 4. Three fundamental decision structures

### 4.1 `if`: zero or one block

Syntax pattern (metavariables, not a standalone script):

```text
if condition:
    action
```

Use this for an optional action that has no alternative action. A false condition skips the block.

### 4.2 `if/else`: two possible paths

```python
temperature = 30
if temperature >= 30:
    status = "HOT"
else:
    status = "NORMAL"
print(status)
```

Expected output: `HOT`.

Provided evaluation completes normally, exactly one block runs. If a condition raises an exception, normal branch selection does not complete. `else` has no condition.

| Temperature | `>= 30` | Chosen path |
|---:|---|---|
| 29 | False | NORMAL |
| 30 | True | HOT |
| 31 | True | HOT |

This assumes an already validated integer temperature in degrees Celsius. It is not a real equipment safety specification.

### 4.3 `if/elif/else`: multiple alternatives

Use `elif` for additional tests belonging to the same decision. Python tests them in order until a true condition is found. It does not evaluate later conditions in that chain once a branch is selected. An optional `else` handles the case where no preceding condition holds. Without `else`, no branch may run.

```python
latency_ms = 250
if latency_ms < 100:
    status = "FAST"
elif latency_ms < 300:
    status = "NORMAL"
else:
    status = "SLOW"
print(status)
```

Expected output: `NORMAL`.

Assume a non-negative integer latency. These illustrative thresholds are not an industry standard. A decision table makes the effective rules clear:

| Input interval | First guard | Second guard (if reached) | Result |
|---|---|---|---|
| 0–99 | True | Not evaluated | FAST |
| 100–299 | False | True | NORMAL |
| 300 or more | False | False | SLOW |

Although `250 < 300` is true, it is the earlier false guard that makes the second test reachable. A value of 50 also satisfies the second expression mathematically, but Python never reaches it.

### 4.4 Syntax and indentation rules

- Write a colon after each conditional header.
- Indent each suite consistently; use four spaces per indentation level as the style convention.
- Align `elif` and `else` with their corresponding `if`.
- An `elif` requires a preceding `if` or `elif` in the same statement; `else` can occur only at the end of that chain.
- At a dedent, execution resumes outside the suite when control reaches that point.
- `if` does not introduce a new local scope. However, a name assigned only in a skipped branch may remain unbound if it had no prior binding.

Intentionally faulty syntax, for inspection only:

```text
if amount >= 100
print("Review")
```

The missing colon and indentation are defects. Inspect the first error reported, fix it, then rerun. Avoid mixing tabs and spaces.

## 5. Boolean logic and compound rules

A business rule often requires more than one fact. Define simple predicates first and then combine them.

### 5.1 `and`, `or`, `not`

For Boolean operands, `and` requires both to be true, `or` requires at least one to be true (including both), and `not` reverses the truth value.

| A | B | A and B | A or B |
|---|---|---|---|
| False | False | False | False |
| False | True | False | True |
| True | False | False | True |
| True | True | True | True |

| A | not A |
|---|---|
| False | True |
| True | False |

In general, Python's `and` and `or` return one of their operands, which need not be a Boolean. They can skip evaluating the second operand. In this lesson use Boolean predicates and reason about truth; the detailed value-return and evaluation-order rules belong to the next lesson.

```python
account_active = True
has_permission = False
if account_active and has_permission:
    print("Allowed")
else:
    print("Denied")
```

Expected output: `Denied`.

A logically false access condition must not accidentally grant access. In this toy example the two flags are already validated Booleans; a real service must establish identity and permissions using trusted server-side data.

### 5.2 Precedence and parentheses

Within the operators used here, arithmetic is evaluated before ordinary comparisons, and comparisons bind more tightly than `not`, then `and`, then `or`. Parentheses make grouping explicit.

```python
has_access = True
is_owner = False
is_blocked = True
print(has_access or is_owner and not is_blocked)
print((has_access or is_owner) and not is_blocked)
```

Expected output:

```text
True
False
```

The first expression is true because the access flag is sufficient; the second is false because the blocked flag vetoes both ways of obtaining access. Now try `has_access = False`, `is_owner = True`, `is_blocked = True`: both expressions are false. If the intended policy is “either credential AND not blocked,” choose the second form, not the first.

For already-computed Boolean predicates, these De Morgan equivalences are useful:

- `not (A and B)` has the same truth value as `(not A) or (not B)`.
- `not (A or B)` has the same truth value as `(not A) and (not B)`.

Do not freely reorder expressions that can raise exceptions or cause side effects. Use readable named predicates and parentheses instead of clever expressions.

## 6. Branch ordering, independence and nested decisions

### 6.1 Independent `if` statements versus `elif`

Sometimes every matching action should execute; sometimes the requirement is exactly one outcome.

```python
amount = 150
if amount >= 100:
    print("Standard alert")
if amount >= 150:
    print("High alert")
```

Expected output:

```text
Standard alert
High alert
```

Both independent statements test the value. Now compare an exclusive decision:

```python
amount = 150
if amount >= 150:
    print("High alert")
elif amount >= 100:
    print("Standard alert")
else:
    print("No alert")
```

Expected output: `High alert`.

| Amount | Independent messages | Exclusive message |
|---:|---|---|
| 99 | None | No alert |
| 100 | Standard alert | Standard alert |
| 149 | Standard alert | Standard alert |
| 150 | Standard alert, High alert | High alert |
| 151 | Standard alert, High alert | High alert |

Neither design is inherently better: the decision contract determines whether all matching actions or only one should happen.

### 6.2 Overlapping rules and unreachable branches

This runnable example deliberately implements the wrong priority:

```python
amount = 150
if amount >= 100:
    print("Standard alert")
elif amount >= 150:
    print("High alert")
```

Expected output: `Standard alert` (incorrect under the exclusive policy above).

The second guard is a subset of the first; for every numeric amount satisfying `>= 150`, the earlier `>= 100` is also true. With an unchanged integer input, the high branch can never be reached. Reorder more restrictive overlapping guards before broader ones, or write explicitly disjoint guards. In other rules, a validation or safety veto must precede classification even if it is not the numerically narrowest condition.

### 6.3 Nested conditions and guarded operations

```python
total = 100
count = 0
if count > 0:
    average = total / count
    print(average)
else:
    print("Cannot calculate average")
```

Expected output: `Cannot calculate average`.

The precondition for the guarded division in this example is `count > 0`; no division occurs for zero or negative counts. A real program also needs an input type and domain contract.

A nested conditional can handle several successive checks:

```python
amount = 100
if amount >= 0:
    if amount >= 100:
        print("Review")
    else:
        print("Accept")
else:
    print("Invalid")
```

Expected output: `Review`. The inner comparison runs only when the outer one admits the input. For this simple policy a flat `if/elif/else` chain is often easier to trace. Deep nesting can obscure which conditions are already known. Later, Module 04 will teach early-return guard clauses in functions.

## 7. Guided lab — Synthetic transaction classifier (single record)

**Difficulty:** Foundation, then intermediate. **Goal:** transform requirements into a traceable and tested decision. This is a small preparation exercise, not the complete module project or a real financial risk system.

### 7.1 Requirements and contract

Input: one synthetic `amount_minor` (integer minor units, e.g. paise for INR), with permitted range 0–100,000. A missing value, Boolean, string, float, negative amount or amount above the maximum is invalid. Exact built-in integers only are admitted in this exercise; arbitrary user-defined objects and parsing raw console input are outside its scope.

Output: exactly one label printed on one line: `INVALID`, `ACCEPT`, `REVIEW` or `HIGH_REVIEW`.

| Priority | Condition | Output |
|---:|---|---|
| 1 | Missing (`None`) | INVALID |
| 2 | Not an exact `int` | INVALID |
| 3 | Below 0 or above 100,000 | INVALID |
| 4 | At least 10,000 | HIGH_REVIEW |
| 5 | At least 5,000 | REVIEW |
| 6 | All remaining valid amounts | ACCEPT |

The thresholds are invented for teaching. Using integer minor units avoids binary floating-point rounding in this exercise. Currency-specific scale, rounding rules and real risk decisions require separate contracts.

### 7.2 Decomposition and algorithm

1. Validate presence and type before numeric comparisons.
2. Validate permitted range.
3. Apply the highest-priority matching label.
4. Print the result only after a label has been selected.

```text
READ synthetic amount
IF missing OR not exact integer:
    label <- INVALID
ELSE IF amount outside permitted range:
    label <- INVALID
ELSE IF amount >= 10000:
    label <- HIGH_REVIEW
ELSE IF amount >= 5000:
    label <- REVIEW
ELSE:
    label <- ACCEPT
OUTPUT label
```

```text
Start
  |
  v
Missing or wrong type? --yes--> INVALID --+
  | no                                    |
Outside [0,100000]? ---yes----> INVALID --+
  | no                                    |
>= 10000? -------------yes----> HIGH_REVIEW+
  | no                                    |
>= 5000? --------------yes----> REVIEW ---+
  | no                                    |
ACCEPT -----------------------------------+
                                          |
                                    Print label
                                          |
                                         End
```

All exit paths converge at one output. Each validation failure prevents the remaining comparisons.

### 7.3 Reference implementation

Predict the label before executing. Save this block to your scratch script.

```python
amount_minor = 5000

if amount_minor is None:
    label = "INVALID"
elif type(amount_minor) is not int:
    label = "INVALID"
elif amount_minor < 0 or amount_minor > 100_000:
    label = "INVALID"
elif amount_minor >= 10_000:
    label = "HIGH_REVIEW"
elif amount_minor >= 5_000:
    label = "REVIEW"
else:
    label = "ACCEPT"

print(label)
```

Expected output: `REVIEW`.

`type(amount_minor) is not int` deliberately checks for the exact built-in type under this narrow contract; it rejects `True` even though `bool` is a subclass of `int`. For broader type contracts, `isinstance` is generally preferred; here the exact check is intentional. Type validation is not a substitute for range validation.

### 7.4 Trace before running

| Step for `amount_minor = 5000` | Result | Next action |
|---|---|---|
| Missing test | False | Check type |
| Wrong type test | False | Check range |
| Out of range test | False | Check high threshold |
| `>= 10000` | False | Check review threshold |
| `>= 5000` | True | Bind `label` to `"REVIEW"` |
| `else` | Not reached | Print selected label |

For `amount_minor = "5000"`, the wrong-type guard is true, so numeric comparisons are not reached. For `None`, even the type guard is skipped.

### 7.5 Test matrix and verification

Change only the input assignment and run each case. The expected results below come from the written policy, not from copying program output.

| Input (Python literal) | Expected label | Reason |
|---|---|---|
| `None` | INVALID | Missing |
| `True` | INVALID | Wrong type |
| `"5000"` | INVALID | Wrong type |
| `5000.0` | INVALID | Wrong type |
| `-1` | INVALID | Below domain |
| `0` | ACCEPT | Lower boundary |
| `1` | ACCEPT | Valid low |
| `4999` | ACCEPT | Immediately below review |
| `5000` | REVIEW | Inclusive review threshold |
| `5001` | REVIEW | Immediately above review |
| `9999` | REVIEW | Immediately below high |
| `10000` | HIGH_REVIEW | Inclusive high threshold |
| `10001` | HIGH_REVIEW | Immediately above high |
| `100000` | HIGH_REVIEW | Maximum admitted |
| `100001` | INVALID | Above domain |

For a guided automated check, append this line to the unchanged reference script when the input is `5000`:

```text
assert label == "REVIEW"
```

This is a test assertion, not a validator. An assertion failure raises `AssertionError` in normal execution; optimized execution can remove assertions. Use explicit guards for input validation. Automated testing frameworks and reusable test functions are later topics. Record actual stdout, errors and pass/fail independently for each row.

### 7.6 Correctness reasoning and cost

For exact integer inputs, the valid interval partitions into three disjoint regions: 0–4,999; 5,000–9,999; and 10,000–100,000. Their union is the whole allowed interval. Invalid inputs are handled first. Every normal path binds one label; `else` is reachable only for the low valid region. These facts establish completeness and exclusivity for the declared input domain.

For this fixed decision, with bounded integer inputs and constant-size output, the number of tested clause guards is bounded by five; a compound guard can contain multiple comparisons. Thus decision time and additional space are O(1) per record under this bounded-input cost model. For a general chain of k fixed-cost predicates, worst-case decision time is O(k). Unbounded integer sizes, string lengths or collection membership can change individual predicate costs. No runtime benchmark or production throughput is claimed.

### 7.7 Debug and refactor

Make a scratch copy. Reverse the two classification thresholds. Predict which rows will fail, run the boundary cases, and record the discrepancy. Restore the correct ordering and rerun all rows, not just the failing one. Then rename `label` or extract descriptive Boolean predicates **after** input validation. Confirm unchanged results. Do not move numeric predicates before type validation.

**Guided lab deliverables:** script, pre-execution trace, completed test matrix (actual results), bug reproduction, fix and regression evidence. Pass when every declared row matches the policy with exactly one label, and you can explain why no invalid input reaches numeric comparisons.

## 8. Independent exercises — no full solutions supplied

Use separate scratch scripts. For each task write the contract, decision table, pseudocode, predicted outputs, code and actual results. Work without AI for the first attempt. The hints can be used progressively; do not treat supplied example cases as exhaustive.

### Exercise A — Storage capacity status (beginner)

**Purpose:** exclusive branches and inclusive boundaries. Input is a synthetic integer `used_percent` from 0 to 100 inclusive; reject anything outside that range or not an exact integer. Output one label: `INVALID`, `OK` (0–69), `WARNING` (70–89), `CRITICAL` (90–100). Test `None`, `True`, `"90"`, -1, 0, 69, 70, 71, 89, 90, 91, 100, 101.

Representative results: `70 -> WARNING`, `90 -> CRITICAL`, `101 -> INVALID`. Design your own trace for 89. Hint 1: validate first. Hint 2: descending thresholds simplify overlapping conditions. Acceptance: one label for every case and explain why 100 remains valid.

### Exercise B — Data admission gate (intermediate)

**Purpose:** truth tables, compound rules and a fail-closed default. Inputs are three exact Boolean flags `schema_ok`, `consent_ok`, `is_quarantined`. Output `INVALID` if any is not an exact Boolean. Otherwise output `ADMIT` only when schema and consent are both true and quarantine is false; otherwise `REJECT`. Examples: `(True, True, False) -> ADMIT`; `(True, True, True) -> REJECT`; `("True", True, False) -> INVALID`.

Enumerate all eight valid combinations and at least three invalid cases including integer `1` and `None`. Draw the admission predicate on paper. Hint 1: one flag vetoes the other two. Hint 2: type-check before interpreting flags. Acceptance: no invalid or quarantined input can be admitted; every valid combination has exactly one label. These flags are synthetic and do not establish legal consent or data authorization in a real system.

### Exercise C — Independent alerts versus one priority (intermediate)

**Purpose:** choose decision structure from the requirement. Inputs: exact integers `error_count` (0–100) and `latency_ms` (0–10,000); reject anything outside the contract with a single `INVALID` and no further labels. For valid data, print `ERROR_ALERT` if errors are at least 5 and `LATENCY_ALERT` if latency is at least 300. Print both in that order if both match; print `HEALTHY` if neither matches. Then create a second script with an exclusive policy: error alert takes priority over latency alert.

Examples: `(5, 300)` produces two alert lines in the first script and only `ERROR_ALERT` in the second. `(4, 299)` produces `HEALTHY` in both. Design all four combinations and threshold-adjacent cases, plus wrong-type/out-of-range cases.

Hint 1: define each alert predicate once, after validation. Hint 2: the absence of both alerts is another condition. Acceptance: outputs and order match the two policies, and the learner can explain why replacing independent `if` statements with a chain changes behavior. Compare traces, not execution speed.

### Exercise D — Independent transfer and change request (challenge)

Reimplement the guided classifier from its specification without looking at the code. Change the exercise contract: threshold 6,000 for `REVIEW`, 12,000 for `HIGH_REVIEW`, maximum 80,000; all other requirements unchanged. Add a new test matrix with values below, at and above each changed boundary. Describe which existing tests still apply and why. Ask a reviewer to supply a fresh case after you finish; do not represent your own known cases as hidden tests.

Acceptance: the fresh case passes; all validation and boundary requirements pass; the learner can recreate the decision logic and explain every guard. Do not copy the reference implementation. No real payment, access or monitoring systems should be connected.

## 9. Systematic debugging and common mistakes

| Symptom or mistake | Cause | Investigation and correction |
|---|---|---|
| Syntax error at header | Missing colon or `=` instead of `==` | Read the reported line, compare with the syntax pattern |
| Indentation error | Inconsistent block structure | Align the clauses; indent their suites |
| Unexpected outcome at threshold | `>` instead of `>=` (or converse) | Write expected results immediately below/at/above boundary |
| High tier never appears | Broader rule shadows narrower one | Trace reachability, reorder or partition conditions |
| Multiple actions unexpectedly | Independent `if` statements | Compare actual behavior with the required exclusivity |
| Missing value confused with zero | Truthiness used for absence | Use a sentinel test when `None` is the contract |
| `"False"` treated as true | Nonempty text is truthy | Explicitly parse and validate textual flags |
| `TypeError` on comparison | Wrong type or incompatible domain | Validate before comparing; inspect actual type |
| Name missing after branch | No assignment on one path | Define intended fallback or use a complete chain |
| Wrong grouping | Misread logical precedence | Write named predicates and explicit parentheses |

Debug in this order: reproduce → identify expected result from requirements → trace actual decisions → locate the first divergence → make the smallest correct change → rerun the failing case and the regression matrix. Never modify the expected outputs merely to match faulty implementation. Keep debug prints free from sensitive values and remove temporary prints when finished.

## 10. Engineering applications and design choices

| Domain | Typical conditional rule | Boundary of this lesson |
|---|---|---|
| Software/backend | Validate a field, choose an error or success path | Real APIs require structured errors and trusted authorization |
| Data engineering | Reject records missing a mandatory field | Schema validation and batch processing are later topics |
| DevOps/SRE | Compare a measurement to an illustrative alert threshold | Real alerting needs time windows, SLOs and noise controls |
| Machine learning | Check feature ranges before inference | Statistical validity, drift and calibration are later |
| MLOps/AI infrastructure | Admit workloads under explicit limits | Resource enforcement and concurrent requests need system design |
| Generative AI/agent engineering | Reject tool requests lacking authorization | Real policy enforcement cannot depend solely on model-generated flags |

Prefer straightforward branches over compressed expressions when correctness matters. Named predicates aid review; too many temporary names can obscure a simple rule. Use nesting when a second decision has meaning only after a first decision succeeds. Use a chain when exactly one category is required. Separate validation, decision and output responsibilities conceptually now; reusable function boundaries will be implemented in Module 04.

A passing toy decision script demonstrates foundational logic, not secure production authorization, regulated financial decision-making, or production readiness. Never evaluate arbitrary user text as Python code or shell commands. No external action is performed by the labs.

## 11. AI-assisted coding verification and evidence

After your manual attempt, if AI is permitted for review, ask it to identify possible missed boundaries without supplying a replacement solution. Inspect each suggested change against the written policy. Reject changes that remove type checks, weaken assertions, alter expected outcomes, add unneeded dependencies or introduce unrelated abstractions. Verify every accepted change yourself with the original test matrix and fresh cases. Be able to explain the final code without AI.

Record the following for each activity in your own learning record (do not alter the curriculum's project tree):

| Field | Learner entry |
|---|---|
| Exercise / script version | |
| Python version and OS | |
| Input contract and assumptions | |
| Expected result (before execution) | |
| Actual output / error and exit status if observed | |
| Pass/fail and explanation | |
| Defect, fix and regression result | |
| AI use or independent attempt | |
| Evidence location and unresolved issues | |

Do not present illustrative expected outputs as observed results. Keep only synthetic inputs and sanitized output. Delete only your own disposable scratch files when no longer needed; preserve evidence required for assessment.

## 12. Mastery check and remediation

Answer without referring to the worked code:

1. Can an `if` without `else` execute no suite? Can a complete `if/elif/else` chain execute two suites in normal execution?
2. Why can a later threshold branch be unreachable even though its predicate is true for some inputs?
3. Why are `0`, `None` and `"0"` distinct in a validation contract?
4. Explain `and`, `or` and `not` using truth tables, then explain the effect of parentheses.
5. Sketch a flowchart for an unseen three-tier rule and identify its invalid-input path.
6. Explain when a guard prevents a runtime exception.
7. Show how you would detect and fix an off-by-one threshold error.

**Lesson-level proposed gate:** complete the guided matrix and all independent exercises; demonstrate a fresh independently written conditional, correctly explain all seven questions, and reproduce one bug and regression fix without AI. All declared acceptance criteria and safety/evidence checks must pass; a polished solution alone is not sufficient. This lesson check supports, but does not replace, the module's formal completion gate. If a requirement fails, return to the relevant section, design a different input case, and retry independently.

## 13. Curriculum handoff

Next: [02-short-circuiting-chained-comparisons-and-conditional-expressions.md](02-short-circuiting-chained-comparisons-and-conditional-expressions.md).

That lesson owns detailed operand-return behavior, short-circuit evaluation, evaluation order, chained comparisons and conditional expressions. Subsequent lessons introduce iteration and loop correctness. The [transaction classifier and summary project](../Projects/01-transaction-classifier-and-summary.md) will combine decisions with iterative aggregation once those prerequisites are mastered. These are curriculum paths; they need not exist as finished files at the time you read this lesson.
