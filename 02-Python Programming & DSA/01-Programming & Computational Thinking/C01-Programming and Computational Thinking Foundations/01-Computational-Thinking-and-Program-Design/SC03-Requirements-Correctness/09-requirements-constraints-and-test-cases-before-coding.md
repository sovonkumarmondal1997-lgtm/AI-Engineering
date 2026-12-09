# 09 — Requirements, Constraints, and Test Cases Before Coding

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC03-Requirements-Correctness-and-Debugging/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 150–210 minutes, plus independent practice and remediation

## 1. Purpose and learning outcomes

Imagine a shop owner tells an engineer: “Apply a discount to large orders.” The engineer writes a program that subtracts 10% from every order greater than 100 rupees. The program runs, but the owner intended orders of exactly 100 rupees to qualify as well. A second engineer uses rounding to the nearest paise, although the owner intended rounding down. Both implementations might look reasonable in isolation. Neither can be judged correct until the policy is made explicit.

The central question in this lesson is not **how to write Python**, but **how to know what Python should do**. We will transform an ambiguous request into a specification, identify restrictions, establish expected outcomes independently, design an algorithm and only then implement it. This order reduces the risk that a mistaken implementation becomes the basis of its own tests.

By the end, you should be able to:

- Distinguish stakeholder goals, functional requirements, quality requirements, constraints, assumptions and design decisions.
- Detect ambiguity, missing rules and conflicting requirements before implementation.
- Convert ordinary-language business rules into observable acceptance criteria and traceable requirement identifiers.
- Define a permitted input domain, exact output contract and rejection precedence.
- Derive normal, boundary, negative and interaction cases directly from a specification.
- Establish an independent expected result (test oracle) without relying on the implementation under test.
- Write test cases before pseudocode, then implement, execute and compare the results.
- Demonstrate that a useful test detects a deliberately introduced defect, and rerun the unchanged suite after correction.
- Change a policy independently and explain the necessary changes to requirements, tests and code.
- Transfer these practices to backend, data and AI engineering without introducing advanced frameworks prematurely.

## 2. Prerequisites and study methodology

Review these lessons as needed:

- [Input, process, output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md)
- [Sequence, selection, iteration, and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md)
- [Problem decomposition](../SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md)
- [Pseudocode, flowcharts, and dry runs](../SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md)
- [State and state modelling](../SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md)
- [Preconditions, postconditions, and edge cases](06-preconditions-postconditions-and-edge-cases.md)

You need basic integer arithmetic, comparisons and an understanding of a function as a named computational operation. Functions, tuples, lists of test records, `for` loops and `raise` are guided previews; detailed language syntax, testing frameworks and exception handling will be covered later.

### 2.1 Readiness diagnostic

Attempt each question before reading its self-check.

| Question | Self-check |
|---|---|
| Does a program that runs without an exception necessarily meet a business requirement? | No; it can execute the wrong rule. |
| What is the difference between `>= 100` and `> 100`? | Only the first includes 100. |
| What does a successful zero result mean? | It is valid if the specification permits it; zero is not inherently failure. |
| If an inventory operation is rejected, what was the earlier model's promise? | Preserve the valid starting stock. |
| What should you establish before running a test? | Its expected outcome, derived independently from the specification. |

If any answer is unclear, revisit the related prerequisite. Do not compensate for a conceptual gap by copying a generated implementation.

### 2.2 Study and execution environment

Use paper or a local text editor first. For the executable part, use Python 3.12 or a compatible later Python 3 interpreter, no third-party packages. Record the actual interpreter version (`python --version` or `python3 --version`). Work in a disposable authorized directory; do not overwrite existing curriculum or project files. A suggested scratch filename is `discount_practice.py`; it is not an addition to the project tree. No network, credentials, production systems or real customer data are necessary.

Work in this order: read the request → clarify and agree on policy → record constraints → write expected cases → design pseudocode → trace → code → run tests → correct and retest → independently change a requirement. The examples labelled expected are predictions, not evidence that you personally executed anything. Record your own observed results separately.

## 3. Requirements: specifying the intended behavior

### 3.1 From a goal to a requirement

A goal states why someone wants a system. A requirement states something the system must do or a property it must satisfy. A goal such as “encourage larger purchases” is not sufficient to determine how a discount should be calculated. A functional requirement such as “an order with subtotal at least 10,000 paise qualifies for a discount of one tenth of its subtotal, rounded down to whole paise” is specific enough to derive examples.

There is a difference between the problem domain (the shop's rules) and the solution domain (the program, data structures and architecture). When the stakeholder changes the threshold, the problem domain changes. When an engineer replaces one correct arithmetic expression with an equivalent one, the implementation changes but the rule does not necessarily change.

| Statement | Classification | Reason |
|---|---|---|
| Encourage larger purchases | Goal | Explains business intent, not exact behavior |
| Apply a discount at or above a specified subtotal | Functional requirement | Defines a decision, once threshold and discount are specified |
| Return a status and monetary result | Interface requirement | Defines observable output |
| Use whole paise rather than fractional paise in outputs | Domain constraint | Limits acceptable representation |
| Process no actual payment | Scope constraint | Excludes an external effect |
| Return within a specified latency under a stated workload | Quality requirement | Defines measurable performance, if the conditions and limit are specified |
| Use a local Python function | Implementation decision or imposed technical constraint | Depends on whether the stakeholder or curriculum requires it |

Requirements and constraints can overlap: a constraint can itself be a requirement. The distinction is useful because it reminds us to separate desired behavior from limits on permissible inputs, outputs or solutions. Do not force every statement into one exclusive category if doing so hides its meaning.

### 3.2 Functional versus quality requirements

Functional requirements specify behavior: accept a valid subtotal, apply a rule, return a total, reject invalid inputs. Quality requirements describe measurable characteristics such as latency, reliability, accessibility or security. A vague statement such as “make it fast” is not yet testable. To operationalize it, a team would need a measurement definition, target, workload and environment. This lesson deliberately defines no production latency target because there is no justified workload or deployment environment.

A negative requirement can be as important as a positive one. “Do not create a payment transaction” prevents an unwanted external side effect. “Do not silently coerce malformed values” protects a contract from surprising behavior. These statements belong in the requirements, not merely in comments after implementation.

### 3.3 What makes a requirement useful?

A good working specification is sufficiently clear, consistent, observable, feasible and traceable for the task at hand. Consider the request “give a fair discount to big orders.” To make it testable, answer these questions:

- What amount is compared: the original subtotal, an amount after tax, or an amount after another discount?
- What counts as big? Is the exact threshold included?
- What is the rate? Is the discount on the entire subtotal or only on the portion above the threshold?
- What monetary unit is used? How is a fractional paise handled?
- Are zero and negative amounts permitted? What about missing data, Boolean values, strings or decimals?
- Does the result include the discount, payable amount, a status, or all three?
- What if the input is invalid? Should it be rejected, corrected or accepted with a warning?
- Does the calculation modify another system?

If the answer is unknown in a real project, flag it for the policy owner. Do not invent a business rule and present it as an agreed requirement. In this exercise, the policy is explicitly supplied for practice.

### 3.4 Ambiguity, incompleteness and conflict

These are different problems:

| Problem | Example | Resolution |
|---|---|---|
| Ambiguity | “Above 100 rupees” used informally | Specify `>=` or `>` explicitly |
| Incompleteness | A 10% rate but no rounding policy | Specify rounding down or another agreed method |
| Conflict | One rule accepts zero; another says all subtotals must be positive | Obtain one consistent rule or explicit precedence |
| Unverifiable quality | “Very fast” | Define metric, threshold and measurement conditions |
| Scope creep | Add payment processing during a discount exercise | Confirm a separate requirement before adding behavior |

An assumption fills a gap temporarily: for example, “all amounts are already expressed in paise.” Document it and verify it before a dependent design is accepted. A design decision chooses among permitted solutions, for example using a tuple to represent the output in this learning exercise. When a design decision becomes part of an agreed public interface, callers can rely on it and changing it may require coordination.

## 4. Constraints, contracts and acceptance criteria

### 4.1 Input domain and units

The input domain is the set of values for which an operation is designed to produce a successful result. For a public entry point, also define what happens outside that domain. In this lesson, a subtotal is an exact Python integer in paise. One rupee is 100 paise. A subtotal of 10,001 means INR 100.01, not 10,001 rupees. Using exact integer paise avoids floating-point currency representation problems for this particular fixed-rate policy.

Numeric text such as `"10000"`, a floating-point value such as `10000.0` and the Boolean `True` are deliberately rejected by the public interface even if another layer could convert them. A separate input-adaptation layer could parse approved text, but it is outside the present scope. Python's Boolean type is a subtype of integer; an exact-type check avoids accepting it accidentally under this particular contract. This is an instructional domain decision, not a universal rule for all Python programs.

### 4.2 Contracts connect requirements to code

A precondition is what must hold before a specified operation is relied on. A postcondition is what the operation promises upon the relevant completion. A public validator has an obligation to handle invalid candidate values according to its own contract; it cannot assume valid inputs merely because its internal calculation does.

The earlier line-total lesson established validation before arithmetic. Here the public entry point validates the subtotal, then a small internal operation can rely on the permitted domain. The success output must be nonnegative and satisfy `subtotal = discount + payable`. The rejection output must not masquerade as a successful zero amount. A status field distinguishes the two.

### 4.3 Acceptance criteria and traceability

An acceptance criterion defines an observable condition that must hold for a requirement to be satisfied. A test case is one concrete input, setup, action and expected outcome used to check such a criterion. One criterion often needs several cases. Passing a single example does not establish a general rule.

Assign short stable identifiers such as `R1` and `T01`. The identifier is not a priority ranking. Traceability links tests to the requirement they examine. It helps answer: which test would detect a change to the threshold? Which requirement has no test? Which test needs review if the rounding policy changes? A matrix is useful even in a small program, but the amount of documentation should remain proportionate to the risk and size of the change.

For example, a criterion for an inclusive threshold is “an order at the threshold qualifies, and one paise below it does not.” Two cases can demonstrate this distinction. Additional rounding cases test a different requirement. A test at the threshold alone will not detect every rounding error.

### 4.4 Separating requirements from implementation instructions

A specification can say that the discount is the greatest whole-paise amount no greater than one tenth of the subtotal. It does not have to mandate Python's `//` operator. An engineer can choose integer floor division because it implements the rule for the defined domain. The arithmetic implementation can change without changing the expected outputs, so tests should not unnecessarily depend on that choice.

An architecture constraint such as “do not make a network request” is different: it restricts the solution regardless of output equality. Testing only the returned number is not enough to prove the absence of external side effects. Code inspection and suitable isolation or integration tests may also be required in a real system.

## 5. Designing tests before coding

### 5.1 Anatomy of a test case

A useful case identifies the requirement, setup, exact input, action, independently predicted result and comparison rule. For an integer arithmetic operation, the comparison can be exact equality. In other domains, such as floating-point ML metrics, the comparison may need a specified tolerance or statistical protocol. Do not introduce a tolerance into an exact integer contract.

| Field | Example |
|---|---|
| ID | T04 |
| Requirement | Inclusive threshold |
| Setup | Fixed policy, no external dependencies |
| Input | 10,000 paise |
| Action | Request a discount calculation |
| Expected output | Status OK, discount 1,000 paise, payable 9,000 paise |
| Actual output | Record after execution |
| Verdict | Pass only if all required output fields match |

A test oracle is the basis for determining the expected result. It may be a manually calculated value, approved business example, mathematically justified reference or another trusted specification. An oracle must not simply call the same implementation to generate the expected answer. If the program calculates a threshold incorrectly and its test computes the expected result with that same condition, the two errors can agree.

### 5.2 Input categories and boundaries

Start by grouping inputs that are expected to follow similar rules (equivalence classes). Select representative examples from each group, and probe their boundaries.

For a discount policy, typical groups are:

- Valid subtotals below the eligibility threshold.
- Valid subtotals at or above the eligibility threshold.
- Eligible subtotals for which the discount is exactly a whole number of paise.
- Eligible subtotals for which the exact fractional discount requires rounding.
- Integers outside the permitted range.
- Incorrect types, missing values and malformed candidate values.

These groups can overlap; rounding categories refine the eligible group. Boundary-value analysis asks what happens at a limit and immediately on either side of it. For integer inputs, test threshold minus one, threshold, threshold plus one. For an inclusive maximum, test maximum minus one, maximum, maximum plus one. Test the zero boundary too. A malformed string is an invalid-input test, not a numeric boundary test.

### 5.3 Why requirements-derived tests matter

Imagine writing a function and then deciding its expected outputs by observing its behavior. The function returns a zero discount at exactly 10,000 paise. If that observed result is copied into the expected column, the test will pass even though the requirement includes equality. The problem is not the automation; it is the source of truth.

A useful suite should detect plausible defects. A deliberate temporary defect, such as excluding equality, can be used to check the suite's sensitivity. This is a small preview of mutation testing: changing code in a controlled way to see whether tests detect a deviation. It does not prove the suite detects every possible defect. Restore the correct code before concluding the exercise.

### 5.4 Coverage is not correctness

Executing every branch is useful but not sufficient. A branch that calculates the wrong discount may still execute. Tests must compare outputs with correct expectations. Passing representative cases is evidence limited to those cases, and even exhaustive tests over a bounded domain do not establish correctness for outside-domain conditions or deployment properties. Formal reasoning and other verification approaches complement testing; they are covered progressively in later lessons.

### 5.5 Test-first versus test-driven development

Writing expected cases before implementation is the core skill here. Test-driven development (TDD) is a broader iterative practice often described as writing a failing test, making it pass, and improving the implementation while preserving behavior. This lesson does not require a full TDD framework. A paper table followed by a small executable test runner is sufficient. Later modules introduce professional testing tools, fixtures, parametrization and CI. The essential point is that expected behavior comes from requirements, not from accidental implementation behavior.

## 6. Worked business example — clarify “apply discount”

### 6.1 Agreed synthetic policy

We will retain the earlier discount example, but take a single already-computed subtotal rather than a basket. This keeps the focus on specification and testing. It is an educational policy, not a real retail or tax rule.

| ID | Requirement / constraint | Acceptance criterion |
|---|---|---|
| R1 | Subtotal must be an exact built-in integer in whole paise, from 0 to 1,000,000 inclusive. | Valid boundary integers accepted; incompatible types and out-of-range integers rejected. |
| R2 | A valid subtotal below 10,000 paise has no discount. | Every such success has discount 0 and payable equal to subtotal. |
| R3 | A valid subtotal at or above 10,000 paise qualifies for a 10% discount on the **entire** subtotal. | Equality included; discount is not limited to the excess. |
| R4 | Round the discount down to the greatest whole-paise amount not exceeding the exact discount. | A fractional discount never rounds upward. |
| R5 | Payable equals subtotal minus discount; both amounts are nonnegative integers. | Exact output and conservation of the subtotal. |
| R6 | Return a three-field tuple `(status, discount_paise, payable_paise)`. Successful status is `OK`. | Zero is a legitimate successful monetary result. |
| R7 | Reject invalid input with `("INVALID_SUBTOTAL", None, None)` before calculating; never silently coerce or clamp. | Malformed, missing-as-None, negative and excessive subtotals have no numeric result. |
| R8 | Calculation is local and deterministic for permitted input and fixed policy; no payment, inventory modification, logging or external calls. | Same input has same result; inspect implementation for absence of external effects. |

A call omitting the required positional argument entirely is a caller error (`TypeError` in Python), not the same as passing `None`. This distinction is part of the callable interface. Tax, shipping, currency conversion, stacked discounts, promotion scheduling, parsing console input and persistence are out of scope.

### 6.2 Mathematical meaning and rounding examples

Let S be the valid subtotal in paise, D the discount and P the payable amount.

- For S < 10,000: D = 0.
- For S >= 10,000: D = floor(S / 10).
- For all valid S: P = S - D.

Floor means the greatest integer not greater than the mathematical value. For 10,009 paise, one tenth is 1,000.9 paise. Round down to 1,000 paise, so payable is 9,009 paise. For 10,010, one tenth is exactly 1,001 paise and payable is 9,009 paise. Notice the payable is unchanged across these two subtotals: the one-paise increase in subtotal is matched by a one-paise increase in discount. That is expected, not a defect.

We round the discount, not the payable independently. If we rounded the exact payable down instead, the subtotal might not equal the sum of the two rounded components. The specified sequence prevents such inconsistency.

### 6.3 Write the expected test cases now — before pseudocode

Use these independently specified values as the reference suite. On paper, calculate each expected total by dividing the subtotal into groups of ten paise; the number of complete groups is the discount for eligible orders. Subtract that discount from the original subtotal. Do not run code yet. The first three threshold cases and the next rounding transition are particularly important.

| ID | Input subtotal | Expected status | Expected discount | Expected payable | Principal requirements |
|---|---|---|---:|---:|---|
| T01 | 0 | OK | 0 | 0 | R1, R2, R5, R6 |
| T02 | 1 | OK | 0 | 1 | R1, R2 |
| T03 | 9999 | OK | 0 | 9999 | R2, R3 |
| T04 | 10000 | OK | 1000 | 9000 | R3, R4, R5 |
| T05 | 10001 | OK | 1000 | 9001 | R3, R4, R5 |
| T06 | 10005 | OK | 1000 | 9005 | R4 |
| T07 | 10009 | OK | 1000 | 9009 | R4 |
| T08 | 10010 | OK | 1001 | 9009 | R4, R5 |
| T09 | 25000 | OK | 2500 | 22500 | R3, R5 |
| T10 | 999999 | OK | 99999 | 900000 | R1, R4 |
| T11 | 1000000 | OK | 100000 | 900000 | R1, R3, R5 |
| T12 | -1 | INVALID_SUBTOTAL | None | None | R1, R7 |
| T13 | 1000001 | INVALID_SUBTOTAL | None | None | R1, R7 |
| T14 | `"10000"` | INVALID_SUBTOTAL | None | None | R1, R7 |
| T15 | `10000.0` | INVALID_SUBTOTAL | None | None | R1, R7 |
| T16 | `True` | INVALID_SUBTOTAL | None | None | R1, R7 |
| T17 | `False` | INVALID_SUBTOTAL | None | None | R1, R7 |
| T18 | `None` | INVALID_SUBTOTAL | None | None | R1, R7 |
| T19 | `""` | INVALID_SUBTOTAL | None | None | R1, R7 |
| T20 | `[]` | INVALID_SUBTOTAL | None | None | R1, R7 |

All monetary columns use paise. The status is part of the output, not a label added by a test reporter. `None` is not numeric zero. Note that these cases are a representative suite and not an enumeration of all valid amounts.

Additional acceptance checks: repeat T04 and verify identical results (R8); inspect the code to confirm no external actions (R8); verify the success tuple has three fields and exact integer monetary values (R5, R6). Check that invalid values never invoke the internal discount calculation (R7). Tests of return values alone cannot establish that an external effect never happened; this is why inspection and a separate call-path check are useful.

### 6.4 Requirement-to-test mapping

| Requirement | Evidence |
|---|---|
| R1 | T01, T02, T10–T20 |
| R2 | T01–T03 |
| R3 | T03–T05, T09, T11 |
| R4 | T04–T08, T10 |
| R5 | Every success case; additional conservation and exact-type checks |
| R6 | Every full-output comparison; zero-versus-rejection comparison |
| R7 | T12–T20 and calculation-path verification |
| R8 | Repeatability check and inspection of the local implementation |

This matrix is not a mathematical proof. It makes omissions visible and helps determine which cases need revision when requirements change.

## 7. Algorithm design — pseudocode, trace and implementation

### 7.1 Decompose the problem

There are three responsibilities: validate the candidate subtotal, calculate the discount for a validated subtotal, and assemble the status/result tuple. No display or input acquisition is required within these responsibilities. A caller can print the result or pass it to another component. Keeping computation separate from presentation makes it easier to test without simulating a console session.

| Responsibility | Input | Output | Assumption |
|---|---|---|---|
| Validate subtotal | Candidate Python object | Boolean | No numeric comparison until exact type established |
| Calculate amounts | Valid subtotal | Discount and payable | R1 already established |
| Coordinate operation | Candidate | Status and amounts or rejection | Preserve R7 and R8 |

### 7.2 Pseudocode

Only after recording the expected cases above, design the following algorithm. `IS EXACT INTEGER` is a conceptual operation; it is not Python syntax. `DIV` denotes nonnegative whole-number division (discard the fractional remainder).

```text
FUNCTION VALID_SUBTOTAL(candidate)
    IF candidate IS NOT EXACT INTEGER
        RETURN FALSE
    END IF
    IF candidate < 0 OR candidate > 1000000
        RETURN FALSE
    END IF
    RETURN TRUE
END FUNCTION

FUNCTION CALCULATE_AMOUNTS(subtotal)
    IF subtotal < 10000
        discount <- 0
    ELSE
        discount <- subtotal DIV 10
    END IF
    payable <- subtotal - discount
    RETURN (discount, payable)
END FUNCTION

FUNCTION QUOTE_DISCOUNT(candidate)
    IF VALID_SUBTOTAL(candidate) IS FALSE
        RETURN ("INVALID_SUBTOTAL", NONE, NONE)
    END IF
    (discount, payable) <- CALCULATE_AMOUNTS(candidate)
    RETURN ("OK", discount, payable)
END FUNCTION
```

The validation function checks type first so comparing an incompatible type with an integer is unnecessary. The internal calculator has a narrower contract: it is only called with a valid subtotal. The public coordinator has the broader input contract and owns rejection.

### 7.3 Text flowchart

Follow the arrows in their direction. Each decision labels both alternatives. A return terminates this invocation; it does not fall through to another return.

```text
START
  |
  v
Receive candidate subtotal
  |
  v
Exact built-in integer? -- No --> Return INVALID_SUBTOTAL, None, None --> END
  | Yes
  v
Within 0..1000000? ------ No --> Return INVALID_SUBTOTAL, None, None --> END
  | Yes
  v
Subtotal < 10000? ------ Yes --> Set discount = 0 ----+
  | No                                               |
  v                                                  |
Set discount = subtotal DIV 10 ----------------------+
                                                     |
                                                     v
                                     payable = subtotal - discount
                                                     |
                                                     v
                                     Return OK, discount, payable --> END
```

### 7.4 Manual dry runs

Predict the result of each decision. A dash means a step is not reached, not a False result. This distinction matters in debugging early-return algorithms.

| Case | Exact int? | In range? | Below threshold? | Discount | Payable | Returned status |
|---|---|---|---|---:|---:|---|
| T03: 9999 | Yes | Yes | Yes | 0 | 9999 | OK |
| T04: 10000 | Yes | Yes | No | 1000 | 9000 | OK |
| T07: 10009 | Yes | Yes | No | 1000 | 9009 | OK |
| T12: -1 | Yes | No | — | — | — | INVALID_SUBTOTAL |
| T14: `"10000"` | No | — | — | — | — | INVALID_SUBTOTAL |

For T07, the remainder after forming 1,000 complete groups of ten is nine paise. The exact discount would have a fractional part of nine tenths of a paise; the policy rounds it down. Subtracting 1,000 leaves 9,009. For T12, an integer multiplication or division could be computed, but the domain rule prohibits calculation. That is a validation issue, not an arithmetic issue.

### 7.5 Translate the verified design into Python

Type the following into your scratch script after recording your predictions. No packages or imports are required.

```python
def valid_subtotal(candidate):
    if type(candidate) is not int:
        return False
    if candidate < 0 or candidate > 1000000:
        return False
    return True


def calculate_amounts(subtotal):
    # Internal operation: caller has established the subtotal contract.
    if subtotal < 10000:
        discount = 0
    else:
        discount = subtotal // 10
    payable = subtotal - discount
    return discount, payable


def quote_discount(candidate):
    if not valid_subtotal(candidate):
        return "INVALID_SUBTOTAL", None, None
    discount, payable = calculate_amounts(candidate)
    return "OK", discount, payable


print(quote_discount(9999))
print(quote_discount(10000))
print(quote_discount(10009))
print(quote_discount(-1))
print(quote_discount("10000"))
```

Expected output:

```text
('OK', 0, 9999)
('OK', 1000, 9000)
('OK', 1000, 9009)
('INVALID_SUBTOTAL', None, None)
('INVALID_SUBTOTAL', None, None)
```

#### Guided syntax explanation

`def` names a reusable operation. Its parameters receive values from a call. `return` ends that invocation and provides a result to the caller. Comma-separated return values here form a tuple, a fixed sequence of fields. `discount, payable = calculate_amounts(candidate)` unpacks that two-field result into two names. `type(candidate) is not int` checks exact type, not whether the value looks numeric. `not` reverses the Boolean result of the validator. `//` is floor division; because the input is nonnegative and the divisor is ten, it produces the required number of complete groups of ten. Python integers support the exact arithmetic used within our bounded domain.

You do not need to master function syntax or object identity in this lesson. Their complete treatment is scheduled later. Be able to explain what each line contributes to the specification and which earlier decision it implements.

## 8. Guided practical lab — tests before code

**Title:** Build and verify a small requirements-driven discount calculator.

**Difficulty:** Beginner with guided function and test-runner previews.

**Associated theory:** Sections 3–7; prerequisite contracts and dry runs from preceding lessons.

**Purpose:** Show that requirements are the source of test expectations, and that implementation correctness is judged against those expectations.

### 8.1 Problem statement and deliverables

Implement R1–R8, using T01–T20 as the unchanged reference cases. Your deliverables are a written specification, input/output contract, traceability table, manually computed expectations, pseudocode, a local executable script, actual test output, a defect reproduction and correction record, and an independent policy variation. Preserve the initial expected table before running anything. No real customer data, external effects or additional libraries are needed.

Use the contract from section 6: one candidate subtotal, exactly three output fields, deterministic local behavior, bounded nonnegative integers, whole-paise rounding down, and explicit invalid status. The script must not convert input strings or Boolean values, and must not create a transaction. Use the decomposition from section 7, not an unnecessarily elaborate framework.

### 8.2 Execution and automated comparisons

Append the following block to the same scratch script after the three definitions and sample calls. This is a preview of data-driven testing. Each row contains an ID, input and an independently specified expected tuple. The values are deliberately copied from the prior paper specification, not computed using `quote_discount`.

```python
cases = [
    ("T01", 0, ("OK", 0, 0)),
    ("T02", 1, ("OK", 0, 1)),
    ("T03", 9999, ("OK", 0, 9999)),
    ("T04", 10000, ("OK", 1000, 9000)),
    ("T05", 10001, ("OK", 1000, 9001)),
    ("T06", 10005, ("OK", 1000, 9005)),
    ("T07", 10009, ("OK", 1000, 9009)),
    ("T08", 10010, ("OK", 1001, 9009)),
    ("T09", 25000, ("OK", 2500, 22500)),
    ("T10", 999999, ("OK", 99999, 900000)),
    ("T11", 1000000, ("OK", 100000, 900000)),
    ("T12", -1, ("INVALID_SUBTOTAL", None, None)),
    ("T13", 1000001, ("INVALID_SUBTOTAL", None, None)),
    ("T14", "10000", ("INVALID_SUBTOTAL", None, None)),
    ("T15", 10000.0, ("INVALID_SUBTOTAL", None, None)),
    ("T16", True, ("INVALID_SUBTOTAL", None, None)),
    ("T17", False, ("INVALID_SUBTOTAL", None, None)),
    ("T18", None, ("INVALID_SUBTOTAL", None, None)),
    ("T19", "", ("INVALID_SUBTOTAL", None, None)),
    ("T20", [], ("INVALID_SUBTOTAL", None, None)),
]


def check_cases(operation):
    passed = 0
    for case_id, candidate, expected in cases:
        actual = operation(candidate)
        # Numeric equality alone would allow 0.0 or False to equal 0.
        exact = type(actual) is tuple and actual == expected
        if exact and expected[0] == "OK":
            exact = type(actual[1]) is int and type(actual[2]) is int
            exact = exact and actual[1] >= 0 and actual[2] >= 0
            exact = exact and actual[1] + actual[2] == candidate
        if exact:
            passed = passed + 1
        else:
            print("FAIL", case_id, "expected", expected, "actual", actual)
    print(passed, "/", len(cases), "passed")
    return passed


if check_cases(quote_discount) != len(cases):
    raise RuntimeError("Discount reference suite failed")
```

Expected final line: `20 / 20 passed`.

The list contains twenty records; `for` processes each one. `len(cases)` returns the number of cases. The runner compares the complete tuple, checks exact output types for successful monetary results and checks the conservation property. This extra type check is important: in Python, `0 == False` and `0 == 0.0` are both true, even though the contract requires exact integers. `raise RuntimeError` signals a failed verification run instead of printing a misleading success summary. The runner deliberately does not depend on `assert`, which can be omitted under optimized Python execution. Required input validation is explicit as well.

The runner is intentionally small. It is not a full testing framework: it does not isolate every case after an unexpected exception, produce detailed reports or manage fixtures. An unexpected exception fails the run and must be investigated. Later modules teach those capabilities.

### 8.3 Additional verification: repeatability and rejection path

R8 requires consistent behavior under fixed policy, and R7 requires validation before calculation. Append this guided verification block only after the previous script passes. It temporarily substitutes a local calculator probe, then restores the original. Treat this as a preview of controlled dependency substitution, not a recommended production architecture. Run in the disposable script, not a shared process or concurrent service.

```python
if quote_discount(10000) != ("OK", 1000, 9000):
    raise RuntimeError("Repeatability check failed")

original_calculator = calculate_amounts
calls = []


def calculator_probe(subtotal):
    calls.append(subtotal)
    return original_calculator(subtotal)


calculate_amounts = calculator_probe
try:
    for case_id, candidate, expected in cases:
        if expected[0] == "INVALID_SUBTOTAL":
            if quote_discount(candidate) != expected:
                raise RuntimeError("Rejection result mismatch")
    if calls != []:
        raise RuntimeError("Invalid candidate reached calculator")
    if quote_discount(10000) != ("OK", 1000, 9000):
        raise RuntimeError("Positive control result mismatch")
    if calls != [10000]:
        raise RuntimeError("Probe did not detect valid calculator call")
finally:
    calculate_amounts = original_calculator

print("Repeatability and rejection-path checks passed")
```

Expected final line: `Repeatability and rejection-path checks passed`.

The `try`/`finally` structure ensures restoration even if a check fails. `calls` records the probe's invocations. The positive control is essential: a probe that never records calls could falsely appear to prove that rejected cases never reach calculation. The observed call for the valid case demonstrates the probe is connected. This is a limited verification of the local call path; the absence of external effects is also checked by inspecting the small implementation. Do not claim a general proof about all future versions of the code.

### 8.4 Acceptance and evidence checklist

- Requirements and expected results existed before pseudocode and code.
- All twenty reference cases match the complete result and required types.
- The exact threshold and rounding transition behave as specified.
- All nine invalid reference cases bypass the calculator; the positive control reaches it once.
- A valid zero is distinguishable from rejection.
- The original calculator is restored after the probe.
- A deliberately introduced defect is detected by the unchanged reference suite, and the corrected suite passes again.
- The program requires no external services, credentials or third-party packages.
- The learner independently changes one requirement and records actual output for new cases.

Record actual evidence using this blank template; do not copy the example expected output into the observed field.

| Case ID | Requirement ID | Expected result (before run) | Observed result | Verdict | Explanation / fix |
|---|---|---|---|---|---|
| | | | | | |

Record the interpreter version, script revision, command, run outcome and unresolved failures. A screenshot alone is not a substitute for a reproducible script and test cases. A failing result is valuable evidence if recorded accurately.

## 9. Debugging and reviewing requirements-derived tests

### 9.1 Deliberate threshold defect

A developer mistakenly excludes equality. Without modifying the working implementation, append this local defective alternative and run the same checker. The function is intentionally wrong, not a proposed production solution.

```python
def defective_threshold(candidate):
    if not valid_subtotal(candidate):
        return "INVALID_SUBTOTAL", None, None
    if candidate <= 10000:  # Intentional defect: excludes equality.
        discount = 0
    else:
        discount = candidate // 10
    return "OK", discount, candidate - discount


if check_cases(defective_threshold) != 19:
    raise RuntimeError("Unexpected threshold defect detection result")
if check_cases(quote_discount) != len(cases):
    raise RuntimeError("Corrected reference suite failed")
```

Expected output:

```text
FAIL T04 expected ('OK', 1000, 9000) actual ('OK', 0, 10000)
19 / 20 passed
20 / 20 passed
```

Why does T04 fail? R3 says exactly 10,000 qualifies, but the defective comparison puts it in the no-discount branch. The correct implementation in section 7 uses `< 10000` in the no-discount branch. Do not modify T04 to accept the defective result. The requirement has not changed. The last run demonstrates that the reference implementation still passes after the experiment. A real regression test should remain in the suite because this defect could recur.

### 9.2 Other plausible defects to investigate on paper

| Defect | Candidate case | Reason it matters |
|---|---|---|
| Round to nearest rather than down | T07 | Fractional discount .9 would round upward |
| Discount only the excess over threshold | T04 or T09 | Violates the entire-subtotal rule |
| Clamp negative values to zero | T12 | Turns invalid input into successful result |
| Convert strings using `int()` | T14 | Changes the interface contract |
| Validate with `isinstance(candidate, int)` only | T16 | Boolean can pass that type check |
| Return `(OK, payable, discount)` | T09 | Field order is part of the interface |
| Use a previous result when validation fails | T04 followed by T12 | Rejection must not expose stale monetary output |

For each, derive the incorrect observed result by hand before attempting any controlled experiment. Do not add these defects to the working script. Use a separate local copy if you wish to test them. Compare the unchanged expected outcomes and restore the correct implementation.

### 9.3 A disciplined debugging procedure

First identify the failing case and confirm the requirement version. Confirm that the expected result was independently calculated and is still valid. Trace the candidate through the validation and threshold decisions. Inspect the earliest point at which behavior differs from expectation. Modify the smallest relevant implementation decision, then rerun the full suite. If the expected outcome itself was wrong, correct it with a requirement-based justification and preserve the old evidence. Do not hide a test failure by deleting a test, loosening the domain or changing expected values without a policy decision.

Review the test suite as code. A runner that prints “passed” regardless of results is defective. A test that compares only status could miss incorrect discount amounts. A test that skips all invalid inputs cannot establish rejection. A test that uses the implementation itself as an oracle may repeat the same error. Inspect evidence as well as the implementation. AI-generated tests require the same review; code generation does not change the source of truth.

## 10. Engineering applications and trade-offs

### 10.1 Backend business rules

Consider a delivery quotation service. A stakeholder specifies free delivery for qualifying orders. Before implementing the endpoint, the engineer must know which subtotal qualifies, whether discounts reduce the qualifying amount, what happens when the address is unavailable, what monetary units are accepted and how failure is represented. The HTTP transport is separate from the domain rule. A local domain function can be verified before the service exists; integration tests later check whether request parsing and response serialization preserve its contract.

The discount calculator is a small example of that separation. It receives a typed value rather than a web request and returns a domain outcome rather than writing a response. This allows a caller to use the same logic in multiple contexts. It does not establish that a future HTTP service is correct, secure or reliable. Those claims require additional requirements and evidence.

### 10.2 Data engineering

Suppose a data pipeline computes the number of valid records in a batch. What is a valid record? Does a missing field reject the entire batch or only one record? Are duplicate identifiers accepted? Does an empty batch have count zero, or is an empty input prohibited? A pipeline can execute successfully and still create misleading statistics when these decisions are implicit.

Derive cases with zero records, one record, a malformed record, a duplicate and a mixed batch. The expected count and rejection behavior must come from the agreed data contract. If the pipeline is not supposed to overwrite the source, include that constraint separately. A correct count alone is insufficient evidence of safe data handling.

### 10.3 ML and AI engineering

An inference admission rule might allow a request only if its estimated token count lies within an agreed limit and a required model capability is available. Before writing a rule, specify whether equality is permitted, whether zero tokens are accepted, how missing estimates are handled, and whether invalid requests are rejected before model invocation. Define the output as an explicit admission decision and reason, rather than relying on a truthy or falsy value of ambiguous meaning.

Testing a deterministic admission rule is different from evaluating an LLM's generated answer. An admission rule has a precise input/output contract; model quality may require labelled data, a metric, a tolerance, evaluation protocols and human review. Do not infer that passing admission checks proves factual accuracy, safety or quality of generated content. Similarly, a toy threshold is not evidence of production token costs or actual model availability.

### 10.4 Agentic workflows and change management

A simulated task may be allowed to move from RUNNING to WAITING_REVIEW but not directly to COMPLETED if approval is required. The requirement must identify authorized transitions, rejection behavior and the state to retain on failure. Test both the status and next state. A valid terminal label alone does not prove that the transition history was valid. This connects the previous state-modelling lesson to requirements-driven testing.

If the approval policy changes, update the specification and expected transitions before changing code. An intentional policy change may legitimately change expected test outputs; a bug fix under unchanged requirements should not. Record the policy version and the reason for each updated expectation. Never treat an agent's claim that its tests pass as a substitute for independent execution and inspection.

### 10.5 Complexity and resources

The reference quote operation uses a fixed number of type checks, comparisons and arithmetic operations on bounded integers. In the usual bounded-word model, its time and auxiliary space are constant, O(1). Python integers can be arbitrarily large in general, so arithmetic is not universally constant-time with respect to integer bit length; our permitted domain bounds those operands. For arbitrarily large invalid integers, no arithmetic is performed beyond comparisons with fixed limits, but we do not make claims about input acquisition, allocation or arbitrary object creation outside the function.

The runner processes n cases, performs one operation per case and retains a pass count. Under the same bounded-input assumptions, the running time is O(n) and the runner's additional working space is O(1), excluding the stored case list, printed output and any instrumentation. The supplied test list uses O(n) storage. The probe records calculator calls, so its list can grow with the number of accepted calls; the guided probe expects exactly one.

More tests cost more execution and maintenance time. More abstraction can clarify policies, but unnecessary layers can obscure a tiny rule. Select representative cases based on risk, add regression cases when defects are discovered, and use a larger bounded search when its cost is justified. Formal performance benchmarking is not necessary for this educational function, and no latency claim is made.

## 11. Independent programming and design exercises

Attempt each exercise without copying the guided implementation. First write requirements and expected cases on paper, then design pseudocode, implement in a separate scratch script, execute, compare and explain. Use only local synthetic data. The hints are graduated: reveal one at a time only if you are blocked. Complete solutions are deliberately withheld. For all exercises, retain original expectations and record observed results independently. A new requirement must be identified before changing an expected result.

### Exercise A — Change the discount policy (required independent variation)

**Level:** Beginner. **Purpose:** Demonstrate that a changed requirement changes the expected results before code changes. **Prerequisite:** Complete section 8.

A new synthetic policy offers 15% of the whole subtotal at or above 20,000 paise, rounded down to whole paise. Preserve the original input range and rejection contract; no external effects. Return the same three fields. Do not modify the reference script; create a separate local scratch copy or implement a new operation independently.

Before writing pseudocode, create a change record listing the affected requirements and those that remain unchanged. Derive at least ten expected cases, including zero, one paise below the new threshold, the threshold itself, one above, a fractional discount, a value where rounding changes, the maximum, a negative integer, a Boolean and a string. Include at least one old eligible case that becomes ineligible. Record a complete expected tuple for every case.

Hints: (1) Identify the changed rate and threshold separately. (2) Express fifteen percent as a ratio of integers, and decide where the rounding occurs. (3) Compare the old and new results for a subtotal between the two thresholds. Do not use floating-point rounding as the specification.

Acceptance: all cases match the independently written expectations; no invalid input reaches calculation; the conservation property holds; the old reference suite still passes against the old policy; explain why changed expectations are legitimate for the new policy but not for an unchanged bug fix. Record any mismatch and its correction. Complexity should remain constant per bounded input.

### Exercise B — Delivery quotation

**Level:** Beginner. **Purpose:** Derive requirements, boundaries and an explicit output contract from a separate domain. **Prerequisite:** Sections 3–5.

Design a quotation rule for a synthetic local delivery service. A valid order amount is an exact integer from 0 through 500,000 paise. The delivery fee is 2,500 paise below 50,000 paise and zero at or above that threshold. The order amount is not modified. Invalid candidates must be rejected without returning a monetary quote. Choose and document a consistent status/result representation before coding. No actual delivery, payment or network request occurs.

Create a requirement table with IDs, expected cases for 0, 49,999, 50,000, 50,001, the maximum, a negative value, an above-maximum value and at least two wrong types. Include one representative ordinary case. Then draw a decision diagram and implement. Add a changed-threshold scenario in a separate revision only after the first version is verified.

Hints: (1) Separate the order amount from the fee and any final payable amount. (2) Which cases distinguish equality from strict comparison? (3) If you expose a payable amount, specify how it relates to the fee before coding.

Acceptance: complete specification and test table predate code; every return field is checked; legitimate zero fee is not mistaken for rejection; the input is not silently converted; explain how the same rule could be reused by a future API. Do not implement the API here.

### Exercise C — Batch data-quality contract

**Level:** Beginner/intermediate design. **Purpose:** Explore ambiguous requirements and multi-record cases. **Prerequisite:** Problem decomposition, basic iteration preview and state modelling.

A synthetic batch contains candidate readings. Agree on this policy: the batch must be an exact list of at most ten items, each reading is valid only if it is an exact integer from 0 through 100, and an invalid reading contributes to a rejected-record count rather than aborting a valid batch. An invalid batch container or excessive length rejects the whole batch. An empty list is valid. Return a status, accepted count and rejected count; for a rejected batch, return no numeric counts. Preserve the original list.

Write a one-line contract for validation, counting and output. Derive expected cases for empty, one valid, one invalid, all valid, all invalid, mixed data, maximum length, excessive length and wrong container type. Include the Boolean case. Define and test the property that accepted plus rejected equals batch length on success. Implement or manually simulate first; if coding, use an explicit loop and avoid in-place mutation. Do not require persistence or real measurement data.

Hints: (1) Container validity differs from record validity. (2) Initialize both counts before iteration. (3) Consider what must hold after each record. Formal loop invariants are the next lesson; here simply record the trace.

Acceptance: expected results and rejection policy are explicit; every case matches; input remains unchanged; distinguish invalid batch from valid batch with invalid records; describe time and storage in terms of batch size.

### Exercise D — Simulated inference admission

**Level:** Beginner/intermediate design. **Purpose:** Transfer test-first reasoning to AI engineering. **Prerequisite:** Pseudocode, Boolean conditions and contracts.

A toy admission function receives an estimated token count and a Boolean model-availability flag. Exact integer estimates from 1 through 4,096 are valid. An available model and a valid estimate of at most 2,048 tokens permit admission. A valid but larger estimate is denied. An unavailable model is also denied. Invalid values must be distinguished from valid denials; specify validation precedence when both inputs are invalid and specify a reason-code policy for valid inputs that fail both admission conditions. This is a local rule simulation, not a real model invocation, API integration or cost estimator.

Before coding, construct a decision table that includes invalid type, lower bound, exact 2,048 threshold, 2,049, maximum, above maximum, unavailable model, both denial conditions, and both invalid fields. State exact output values and all precedence rules. Then write pseudocode, trace at least three cases and implement or simulate it.

Hints: (1) Validate both fields before deciding admission. (2) Use a table to make overlapping denial conditions explicit. (3) Do not confuse the permitted input maximum with the admission limit.

Acceptance: no invalid request is labelled admitted; every overlap has a deterministic outcome; all expected cases are recorded before implementation; explain why this verifies admission logic but not model quality or production security. Use no actual API keys, calls or user prompts.

### Exercise E — Review a defective test design

**Level:** Beginner. **Purpose:** Identify false confidence in verification. **Prerequisite:** Section 9.

A colleague writes a discount function and then constructs its expected values by calling that function on the selected inputs. They test only 1,000, 20,000 and 50,000 paise, compare only the status and report “100% correct.” Review this evidence without coding at first. Identify at least four defects in the verification design and specify replacement tests grounded in the original R1–R8 policy. Explain what a useful failure message should contain. Then create a small independent verification script using your own fixed cases, and show that a deliberately incorrect threshold or rounding rule is detected.

Hints: (1) Ask where the expected answer comes from. (2) Examine the missing boundaries and wrong types. (3) Compare all fields, not just success status.

Acceptance: the review distinguishes test coverage from correctness; replacement tests have independently justified expected outputs; a controlled defect is detected without weakening any expectation; the correct implementation still passes. Preserve both observed runs.

## 12. Knowledge assessment and mastery verification

### 12.1 Closed-notes conceptual questions

Answer in your own words without AI or an interpreter. Do not proceed to the next topic solely because you recognize a definition.

1. Distinguish a stakeholder goal from a functional requirement, a quality requirement and a design decision. Give your own examples.
2. Why is “apply discount” insufficient to implement a program? Name at least five policy questions.
3. What is an acceptance criterion and how does it differ from a concrete test case?
4. What is a test oracle? Explain why calling the implementation to create its own expected value is dangerous.
5. Why should the exact threshold and both adjacent values be tested?
6. Explain the distinction between a valid zero discount and an invalid input response.
7. Why must the exact input type be established before doing a numeric range comparison in the guided design?
8. Why are exact output type checks useful even when a tuple comparison succeeds?
9. What does a positive control establish in the calculator-probe test?
10. When is changing an expected result legitimate? When would it hide a defect?
11. Does complete branch coverage establish correctness? Explain with a discount example.
12. Explain how test-first reasoning applies to an inference admission rule and why it cannot establish model quality.

### 12.2 Applied assessment — independent specification and implementation

Choose a small new local computational business rule other than the reference discount policy or exercises A–D. Define an exact input domain, at least five identified functional requirements or constraints, a boundary or eligibility rule, an explicit rejection contract and at least eight independent expected cases. Include normal, boundary, invalid and overlapping cases where relevant. Write the specification and expected table before pseudocode. Implement and execute the rule in a disposable local script. If a defect is found, record its cause and rerun all affected cases after correction. Change one assumption and create a revised expectation table before modifying the code.

Deliver a clear requirement-to-test mapping, pseudocode or flowchart, trace for three cases, implementation, actual results, defect/retest evidence and a short explanation of limitations. Use no external services or private data. Do not create an additional curriculum file or project repository; this is scratch practice. If your design needs new Python syntax, use pseudocode first and request clarification only for that syntax after making your own attempt.

### 12.3 Mastery gate

Use this rubric for self-assessment and mentor review. Score each row 0 (not demonstrated), 1 (partially demonstrated), or 2 (demonstrated independently with evidence).

| Criterion | Evidence required |
|---|---|
| Requirement precision | Clear threshold, rounding, permitted domain and rejection policy |
| Constraint separation | Distinguishes domain, implementation and scope restrictions |
| Independent expected results | Written before code, justified by policy |
| Boundary and invalid coverage | Includes exact limits, adjacent values and wrong types |
| Algorithm trace | Matches specified decisions and return fields |
| Implementation | Complete and reproducible local script or approved simulation |
| Verification | Complete comparisons, actual outcomes and failure handling |
| Debugging | Controlled defect detected and corrected without changing unchanged-policy expectations |
| Independent variation | New policy and revised tests precede code changes |
| Technical defense | Explains choices, limitations and transfer to another problem |

Suggested mastery threshold: at least 16/20, with full marks on requirement precision, independent expected results, boundary and invalid coverage, verification and independent variation. This is a learning criterion, not formal certification. Any unresolved critical correctness or evidence issue blocks mastery regardless of score. Revisit the relevant section, redo a new case independently and re-evaluate. Do not mark the lesson mastered just because the reference program runs.

### 12.4 Responsible AI-assisted learning

First solve and trace independently. If you use a coding assistant afterwards, ask it to critique your requirements or point to a missing case, not to generate your independent solution. Inspect all proposed changes; ensure no tests were deleted, skipped or weakened. Compare expected values against the written policy, not the agent's answer. Execute the code yourself and record actual outcomes. Explain the corrected code without assistance and implement a changed policy unaided. Never provide production data, credentials or proprietary code to a tool without authorization.

## 13. Summary and downstream learning handoff

A correct implementation is judged against explicit intended behavior, not the fact that it executes. Requirements define behavior, constraints define limits, contracts connect responsibilities, and tests provide concrete evidence. Derive expectations independently before pseudocode or code. Test normal behavior, boundaries and invalid values, including full output types and rejection behavior. Preserve expectations across a bug fix; change them only when justified by a corrected specification or an intentional policy revision.

The worked discount example transformed an ambiguous request into eight traceable requirements, twenty fixed expected cases, a decomposition, pseudocode, manual traces, Python implementation, a small executable runner and a defect experiment. Its synthetic domain is deliberately bounded. The same reasoning supports business rules, data processing and AI workflow decisions.

Next scheduled topic: [Loop invariants and basic correctness reasoning](10-loop-invariants-and-basic-correctness-reasoning.md). Testing gives evidence for selected executions; the next lesson introduces reasoning about properties preserved throughout iteration and why a loop terminates. Do not advance before you can independently specify a policy, derive tests and explain a failure without relying on generated solutions.
