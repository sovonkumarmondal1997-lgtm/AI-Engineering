# 06 — Preconditions, Postconditions, and Edge Cases

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC03-Requirements-Correctness-and-Debugging/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 150–210 minutes, plus independent practice and remediation

## 1. Purpose and learning outcomes

A program can run without an error and still produce an incorrect answer. Suppose a shop calculates the cost of three notebooks at 250 paise each. The correct total is 750 paise. A program that adds the two numbers instead of multiplying them produces 253 paise. Python has executed the instructions correctly, but the instructions do not meet the business requirement.

Now consider a request for minus three notebooks. Multiplication is mathematically possible: `-3 * 250` evaluates to `-750`. But the shop's purchase policy may prohibit negative quantities. The problem is not the ability of Python to perform arithmetic; it is the failure to distinguish a permitted business input from a merely computable value.

This lesson introduces **contracts**: explicit statements of what an operation requires and what it promises. A precondition describes an obligation before an operation; a postcondition describes the required outcome after it completes under its contract. Edge cases help you discover errors that ordinary examples may conceal.

By the end, you should be able to:

- Define preconditions, postconditions, input assumptions and expected behavior, and distinguish them from implementation instructions.
- Identify who establishes a condition and who is responsible for the promised outcome.
- Distinguish a valid input, boundary value, edge case, malformed value, absent field and valid-but-empty result.
- Describe normal and rejection outcomes without confusing zero with failure.
- Translate a small arithmetic requirement into a precise, testable contract, pseudocode and a dry run.
- Implement an explicit validation boundary and a calculation with a clear return contract.
- Design representative tests using input categories, boundaries and combinations of conditions.
- Explain why Python assertions cannot be relied upon for validating untrusted input.
- Identify and correct a logical defect using independent expected results and regression checks.
- Apply the reasoning to inventory, data engineering, and simulated ML/AI operations without prematurely introducing production frameworks.

You are learning how to decide whether software is correct, not merely how to make it execute.

## 2. Prerequisites and study methodology

Review these files if necessary:

- [Values, expressions, statements, and variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md)
- [Input, process, output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md)
- [Sequence, selection, iteration, and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md)
- [Problem decomposition](../SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md)
- [Pseudocode, flowcharts, and dry runs](../SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md)
- [State and state modelling](../SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md)

Basic integer multiplication and comparisons are sufficient. Function definitions, tuple returns, exceptions and `assert` are guided previews; detailed syntax and exception handling belong to subsequent modules. Recall that a name refers to an object, and that assigning a new value does not automatically update earlier derived values.

### 2.1 Readiness diagnostic

Answer before continuing; use a pencil and paper rather than an interpreter or coding assistant.

| Question | Self-check after attempting |
|---|---|
| What is `3 * 250`? | 750. |
| Does being an integer imply a quantity is valid? | No: its range and meaning also matter. |
| If a sale of four units is rejected when three remain, what is the expected stock? | Three; rejection preserves the valid state in that model. |
| What does a dry run record? | The steps, decisions and values as the algorithm executes. |
| If a function returns `0`, does this necessarily mean failure? | No; the interface defines the meaning. |

If any answer is unclear, revisit the corresponding lesson before coding. An inability to distinguish rejection from a zero result is a prerequisite gap, not a reason to memorize test outputs.

### 2.2 Learning sequence and environment

1. Understand the contract and write its rules in ordinary language.
2. Identify input categories and decide the failure policy.
3. Write independent expected results, pseudocode and manual traces.
4. Type the guided Python code locally; compare actual results with the predictions.
5. Reproduce and repair a defect without changing the expected result to fit it.
6. Complete an independent variation with a changed assumption, then explain your solution without AI.

Use a local, authorized disposable practice directory. Examples require Python 3.12 language features or a compatible later Python 3 interpreter, no external packages, credentials, live transactions, network requests or real customer data. Record the actual version with `python --version` (or your configured `python3 --version`). Use the same interpreter for normal and optimized runs. Do not overwrite an existing project file: use a new practice script outside the curriculum tree. The filenames suggested for practice are local scratch filenames, not additions to the original project tree.

All outputs labelled expected are predictions for the specified examples, not evidence of your own execution. Keep your observed outputs separately.

## 3. Contracts and preconditions

### 3.1 What a specification describes

A specification explains what an operation is required to do. Its implementation explains how it does that work. This separation allows two engineers to cooperate without needing to know each other's internal code.

For example, the operation `calculate_line_total(quantity, unit_price_paise)` can have the following simple specification:

- Accept an order quantity and a unit price expressed in whole paise.
- For permitted values, calculate the exact line total in paise.
- Reject prohibited values according to a documented policy.
- Do not modify inventory or create a transaction.

This specifies observable behavior. Whether the total is calculated using multiplication or repeated addition is an implementation decision, although multiplication is simpler here. A correct implementation must satisfy the same promised behavior for the entire specified domain, not only the examples in the lesson.

A contract is an engineering agreement between the caller (the code requesting an operation) and the implementation (the code providing it). It is not automatically enforced simply because a comment or document describes it.

### 3.2 Preconditions: before the operation

A precondition is a condition that the caller must establish before invoking an operation that relies on it. It can involve inputs, existing state, resources or a relationship among multiple values.

| Operation | Example precondition | Why the condition matters |
|---|---|---|
| Divide a total by a count | Count is greater than zero | Avoid an undefined mathematical division. |
| Read a list item by index | Index is in the permitted range | Ensure a valid item exists under the chosen indexing policy. |
| Compute an internal line total | Quantity and price are nonnegative integers in the permitted ranges | Ensure the computation represents the declared purchase policy. |
| Apply an internal inventory sale | Requested sale is positive and does not exceed current stock | Preserve valid inventory. |

For the last example, an external inventory service may accept arbitrary sale requests and reject an excessive quantity. Its internal subtraction operation can have a stronger precondition that stock is sufficient. Be precise about which interface you mean.

A precondition is not the same as an `if` statement. The statement is one way to check a condition. A precondition can be guaranteed by a previous validated operation, by a verified data source, or by an earlier part of a program. It can also be violated if these assumptions are wrong.

### 3.3 Preconditions versus input validation

A common mistake is to state that an operation requires valid input, then assume it automatically promises a particular error for invalid input. A strict internal contract might make no promise at all outside its permitted domain. If an operation promises to return a rejection for malformed data, that rejection must be part of its own defined behavior.

Consider these two interfaces for the same calculation:

| Interface | Caller obligation | Implementation obligation |
|---|---|---|
| Internal calculation | Supply already validated integers within bounds | Return the exact product. |
| Public validation boundary | Supply two Python argument objects (they need not be valid quantities or prices) | Validate them, return a documented rejection or compute the product. |

The public boundary has a broader input contract. It cannot rely on the stronger precondition of the internal operation until it has established that condition. This is why contracts and defensive input validation work together rather than contradicting each other.

```text
Caller (possibly malformed data)
              |
              v
+--------------------------------+
| Public operation               |
| Validate type, presence, range |
+--------------------------------+
        | valid           | invalid
        v                 v
+------------------+   Return rejection,
| Internal product |   no numeric total
| Validated inputs |
+------------------+
        |
        v
Return success and exact total
```

The arrows describe responsibilities and execution order. They do not imply a security sandbox or a separate process. All components in this exercise run locally in one Python interpreter.

### 3.4 Input assumptions: make them explicit

An assumption is something the design relies on. Some assumptions become preconditions; others describe the environment or the problem scope.

For example:

- The unit price is already expressed in paise, not rupees. A number by itself does not encode a currency unit.
- Quantity counts indivisible items, not kilograms or hours.
- The operation computes a quotation, not a financial transaction.
- Zero quantity and zero price are permitted by this particular policy.
- Python objects are already available. Transport decoding and parsing user-entered text occur at another boundary.

If a caller supplies `250` meaning rupees rather than paise, an integer range check may still accept it. Type and range checks cannot establish the meaning of arbitrary data. Units, provenance and field definitions must be documented and preserved by upstream components. Do not infer units from magnitude.

## 4. Postconditions and expected behavior

### 4.1 What must be true after completion?

A postcondition describes the observable result and relevant state after an operation has completed according to its contract. It can describe return values, permitted state changes, state preservation or specified exceptions.

For an internal line total calculation, with valid quantity `q` and valid unit price `p`, the promised total `t` satisfies:

```text
t = q × p
```

Additional useful properties follow from this formula and the input domain:

- The total is an integer number of paise.
- The total is nonnegative.
- If quantity or price is zero, the total is zero.
- Neither input value changes, and no inventory or external state is modified.

The formula is the central correctness requirement. Nonnegativity alone is insufficient: returning the number `1` for every valid input is nonnegative but generally incorrect. Test the specific relationship between input and output, not only its type or range.

### 4.2 Successful and rejected outcomes

The public operation will return two values: a status and a result. In Python, a pair of values can be represented by a tuple. We use a tuple as a small preview of later collection and function lessons.

| Outcome | Status | Result |
|---|---|---|
| Valid quantity and price | `OK` | Exact nonnegative integer total in paise |
| Invalid quantity | `INVALID_QUANTITY` | `None` |
| Valid quantity but invalid price | `INVALID_PRICE` | `None` |

The status distinguishes the outcome. `None` denotes absence of a computed total. It is not an integer zero, an empty string or a missing argument. The caller should check the status before using the result.

If a valid quantity of zero returns `("OK", 0)`, it is a success even though zero evaluates as false in a Boolean context. The outcome `("INVALID_QUANTITY", None)` is different. A test should check both fields and the type of the numeric result for successful cases.

The operation is not specified to throw a business-validation exception for these two supplied objects. Returning status codes and using exceptions are both possible interface designs. In this lesson status codes make the different outcomes easy to trace. An omitted positional argument is a different case: Python rejects the call with `TypeError` before the function body executes, because the signature requires two arguments.

### 4.3 State-related postconditions

Recall the inventory exercise: stock was five, sale of two produced three, and a request for four left stock unchanged. A success postcondition for a sale could be `new_stock = old_stock - requested_quantity`; a rejection postcondition could be `new_stock = old_stock`. These promises specify both the result and the transition. The invariant `0 <= stock <= capacity` constrains valid states at operation boundaries.

Do not confuse these three concepts:

| Concept | When it applies | Example |
|---|---|---|
| Precondition | At an operation's entry | Valid starting inventory is between zero and capacity. |
| Postcondition | On the specified completion path | A rejected sale leaves stock unchanged. |
| Invariant | At all designated state boundaries | Stock remains within its permitted range. |

An invariant need not be a statement about every machine instruction; its checking points are part of the model. The later loop-invariant lesson develops formal preservation reasoning. Here, identify the property and the places where it must hold.

### 4.4 Requirements and correctness

Correctness is relative to the specification. A program that rejects zero quantity is wrong under this lesson's purchase policy but could be correct for a different policy that requires at least one item. Neither policy is universally correct. If requirements are contradictory, clarify the intended behavior before implementing or changing tests.

Think of two questions:

- **Is the requirement right for the problem?** For example, does the business really allow a zero-price item?
- **Does the implementation meet that requirement?** For example, does the code return zero when the price is zero?

Both matter. Tests can reveal departures from the stated rules but cannot decide what the stakeholder intended if the rules never specify it. A passed test is evidence about that test; it is not proof of all possible behavior. You will develop stronger correctness arguments in subsequent lessons.

## 5. Boundary values, edge cases and invalid inputs

### 5.1 Typical cases, boundaries and edges

A normal case represents ordinary expected use, such as quantity 3 and unit price 250. A boundary value sits at or near the limit of a permitted domain. An edge case involves an unusual or limiting scenario that may expose an overlooked assumption; an edge case can be valid or invalid.

For a permitted integer quantity from 0 through 100 inclusive:

```text
      invalid          permitted domain                    invalid
         |                    |                               |
        -1     0     1   ...  50  ...  99    100              101
         x     [------------------------------]               x
              lower                        upper
```

The interval includes both endpoints. The values -1 and 101 are immediately outside the permitted domain. In an integer domain, 1 and 99 are immediately inside the respective bounds. Tests should include all six of these values rather than only a typical midpoint. Boundaries are derived from the requirements, not the source code.

Examples of other edges include empty collections, very short text, very large valid values, equal values, repeated entries, and interactions between multiple independent constraints. A valid empty list may legitimately produce a count of zero, while an average of an empty list may be undefined unless a policy specifies a special result.

### 5.2 Invalid, empty, missing and falsy are different

| Candidate input | Representation | Meaning for this lesson |
|---|---|---|
| `0` | Exact integer | Valid quantity or price at lower bound. |
| `None` | Singleton absence marker | Invalid candidate quantity or price. |
| `""` | Empty string | Invalid type; not zero. |
| `"   "` | Nonempty whitespace string | Invalid type; no text parsing in this operation. |
| `"0"` | Nonempty string | Invalid type even though a separate parser could convert it. |
| `[]` | Empty list | Invalid type for a scalar quantity or price. |
| `False` | Boolean | Invalid under the exact-integer policy. |
| `0.0` | Floating-point number | Invalid under the exact-integer policy, despite numeric equality to zero. |
| Omitted argument | No supplied object for a required parameter | Incorrect call; Python raises `TypeError`. |

The term *falsy* describes how a value behaves when tested for truth. It does not describe whether the value satisfies a data contract. For instance, `if not quantity:` would reject valid zero, but it would not reject a nonempty string such as `"abc"`. Use the condition that expresses the actual requirement.

Python's `bool` is a subclass of `int`; `True` and `False` can behave numerically as 1 and 0. A strict policy that permits only exact built-in integers can be checked with `type(value) is int`. This is a deliberate policy for this exercise, not a rule to always prefer exact type checks in Python; other interfaces may intentionally accept compatible numeric types. Type checking must occur before comparisons to avoid comparing incompatible objects.

### 5.3 Syntactic versus semantic validity

At a text boundary, syntactic validation checks whether the text has the allowed structure. Semantic validation checks whether the interpreted value makes sense under the business rule.

For an illustrative decimal-digit-only field, `"25"` may be syntactically valid and `"101"` may also be syntactically valid, but the latter is outside the allowed quantity range. `"abc"` is not syntactically valid. The current exercise begins after parsing; it rejects strings including `"25"`. A later adapter may explicitly parse text and pass an integer to this operation. Do not silently expand the contract by adding `int(value)` to the core calculation. For example, conversion of `2.9` to an integer truncates toward zero, potentially converting an invalid fractional quantity into a valid-looking quantity.

Validate input at trust boundaries and preserve the relevant invariants inside your program. Validation does not by itself guarantee authorization, confidentiality, or the absence of other vulnerabilities. Those require additional controls beyond this lesson.

### 5.4 Representative test selection

Rather than trying every imaginable input, start by grouping candidate inputs that should have similar behavior. For quantity, the groups include valid integers in range, integers below range, integers above range, and non-integers. Pick a normal example and values at and adjacent to each boundary. Include representative incompatible types such as Boolean, string and `None` because Python's behavior differs across these types.

Test the price boundaries independently while holding quantity at a normal valid value. Test both fields at their maxima together. Test multiple invalid fields to check the declared precedence. Holding one field valid helps isolate the cause of a rejection; combining fields tests interactions that single-field cases miss.

Do not confuse a failure scenario with an invalid input: a failure can occur for a valid request if the environment cannot perform the promised work. Our pure calculation does not require disk, network or payment services. External service failures are therefore out of scope. A defect in the computation is still possible and is demonstrated later.

## 6. Worked business example — a bounded line-total calculation

### 6.1 Problem and contract

A shop wants a local price quotation for a single product line. The input is the quantity purchased and the unit price, and the result is an exact integer number of paise. One rupee is 100 paise. No discount, taxes, shipping or inventory updates are included in this operation; those would need separate contracts.

The following are synthetic policy decisions for this practice problem, not industry-wide limits:

| Rule ID | Requirement |
|---|---|
| R1 | Quantity must be an exact built-in integer from 0 to 100 inclusive. |
| R2 | Unit price must be an exact built-in integer from 0 to 100,000 paise inclusive. |
| R3 | If both inputs are permitted, return `("OK", quantity * unit_price_paise)`. |
| R4 | If quantity is invalid, return `("INVALID_QUANTITY", None)`, without calculating a total. |
| R5 | If quantity is valid and price is invalid, return `("INVALID_PRICE", None)`, without calculating a total. |
| R6 | If both are invalid, the quantity error takes precedence. |
| R7 | The operation has no external side effects, does not mutate supplied objects, and is deterministic for permitted values and these defined rejection conditions. |

The maximum total is `100 * 100000 = 10000000` paise, or INR 100,000.00. A unit price of zero is a permitted promotional item, and a quantity of zero is a permitted empty line quotation. Negative prices or quantities are outside scope; refunds and fractional quantities require a different specification.

The public function expects exactly two argument objects. The internal helper expects the two already validated integers. It is not a public validation API; calling it directly with invalid data is outside its contract.

### 6.2 Write expected results before the implementation

These are reference expectations, derived from the policy and independent arithmetic. Copy them onto paper, then add your own cases before reading the code.

| ID | Quantity | Unit price (paise) | Expected status | Expected total (paise) | Rule coverage |
|---|---:|---:|---|---:|---|
| N1 | 3 | 250 | OK | 750 | Normal product |
| Q1 | 0 | 250 | OK | 0 | Lower bound |
| Q2 | 1 | 250 | OK | 250 | First positive quantity |
| Q3 | 99 | 250 | OK | 24750 | Upper-adjacent valid |
| Q4 | 100 | 250 | OK | 25000 | Upper bound |
| Q5 | -1 | 250 | INVALID_QUANTITY | None | Below bound |
| Q6 | 101 | 250 | INVALID_QUANTITY | None | Above bound |
| P1 | 3 | 0 | OK | 0 | Zero price |
| P2 | 3 | 1 | OK | 3 | First positive price |
| P3 | 3 | 99999 | OK | 299997 | Upper-adjacent price |
| P4 | 3 | 100000 | OK | 300000 | Maximum price |
| P5 | 3 | -1 | INVALID_PRICE | None | Below bound |
| P6 | 3 | 100001 | INVALID_PRICE | None | Above bound |
| C1 | 100 | 100000 | OK | 10000000 | Combined maximum |
| C2 | 0 | 0 | OK | 0 | Combined zero |
| C3 | -1 | -1 | INVALID_QUANTITY | None | Error precedence |
| T1 | `True` | 250 | INVALID_QUANTITY | None | Boolean type |
| T2 | `3.0` | 250 | INVALID_QUANTITY | None | Float type |
| T3 | `"3"` | 250 | INVALID_QUANTITY | None | Numeric text |
| T4 | `""` | 250 | INVALID_QUANTITY | None | Empty text |
| T5 | `None` | 250 | INVALID_QUANTITY | None | Absence marker |
| T6 | `[]` | 250 | INVALID_QUANTITY | None | Empty collection |
| T7 | 3 | `False` | INVALID_PRICE | None | Boolean price |
| T8 | 3 | `250.0` | INVALID_PRICE | None | Float price |
| T9 | 3 | `"250"` | INVALID_PRICE | None | Numeric text price |
| T10 | 3 | `""` | INVALID_PRICE | None | Empty price text |
| T11 | 3 | `None` | INVALID_PRICE | None | Missing-value marker |
| T12 | 3 | `[]` | INVALID_PRICE | None | Empty collection price |
| C4 | `None` | `""` | INVALID_QUANTITY | None | Two malformed inputs |

A valid result of zero must remain distinguishable from a rejection. The final column helps you explain why each test exists. Adding many redundant tests is not the same as expanding meaningful coverage.

### 6.3 Decomposition and pseudocode

Separate validation from calculation and presentation, as in the earlier bill-decomposition lesson. An internal operation can calculate only after the public operation has established its precondition.

```text
PROCEDURE LINE_TOTAL(quantity, price)
    IF quantity is not an exact integer THEN
        RETURN (INVALID_QUANTITY, no result)
    END IF
    IF quantity < 0 OR quantity > 100 THEN
        RETURN (INVALID_QUANTITY, no result)
    END IF
    IF price is not an exact integer THEN
        RETURN (INVALID_PRICE, no result)
    END IF
    IF price < 0 OR price > 100000 THEN
        RETURN (INVALID_PRICE, no result)
    END IF
    total ← INTERNAL_PRODUCT(quantity, price)
    RETURN (OK, total)
END PROCEDURE

PROCEDURE INTERNAL_PRODUCT(quantity, price)
    REQUIRE quantity and price are already validated
    RETURN quantity × price
END PROCEDURE
```

`REQUIRE` describes the internal caller's obligation, not an executable Python instruction. The public operation does not attempt range comparisons for non-integer objects and returns immediately upon the first violation.

```text
Start → Receive two objects
                |
                v
          Quantity valid? -- No --> Return INVALID_QUANTITY, None --> End
                |
               Yes
                v
            Price valid? -- No --> Return INVALID_PRICE, None ----> End
                |
               Yes
                v
        Compute exact product
                |
                v
        Return OK, total ------------------------------------------> End
```

Each grouped validation decision comprises a type check followed by an inclusive range check only if the type was valid. This diagram is a textual flowchart and requires no rendering software. There is no path from a rejection to calculation.

### 6.4 Dry runs

Use a trace table to record only executed steps. A dash means a decision was not reached; it does not mean the condition was false.

| Case | Quantity type/range | Price type/range | Calculation | Returned pair |
|---|---|---|---|---|
| `(3, 250)` | Both pass | Both pass | `3 * 250` | `("OK", 750)` |
| `(0, 250)` | Both pass | Both pass | `0 * 250` | `("OK", 0)` |
| `(100, 100000)` | Both pass | Both pass | `100 * 100000` | `("OK", 10000000)` |
| `(-1, 250)` | Type passes; range fails | — | — | `("INVALID_QUANTITY", None)` |
| `(None, 250)` | Type fails; range skipped | — | — | `("INVALID_QUANTITY", None)` |
| `(3, "250")` | Both pass | Type fails; range skipped | — | `("INVALID_PRICE", None)` |
| `(-1, -1)` | Type passes; range fails | — | — | `("INVALID_QUANTITY", None)` |

For a normal case, the next operation is predictable from the two valid values. For a rejected case, the next state of any external system remains unchanged because this quotation function has no external effects. The expected rejection is still a successful execution of the validation algorithm, even though it is not a successful quotation.

## 7. Guided Python implementation and assertions

### 7.1 Implement the public and internal contracts

Type the following example into a fresh local scratch script such as `line_total_lab.py`. Read the pseudocode first. Predict all four printed pairs before running it.

```python
# Example A: complete reference implementation

def _validated_product(quantity, unit_price_paise):
    # Caller must establish the valid integer and range conditions.
    return quantity * unit_price_paise


def calculate_line_total(quantity, unit_price_paise):
    if type(quantity) is not int:
        return ("INVALID_QUANTITY", None)
    if quantity < 0 or quantity > 100:
        return ("INVALID_QUANTITY", None)

    if type(unit_price_paise) is not int:
        return ("INVALID_PRICE", None)
    if unit_price_paise < 0 or unit_price_paise > 100000:
        return ("INVALID_PRICE", None)

    total = _validated_product(quantity, unit_price_paise)
    return ("OK", total)


print(calculate_line_total(3, 250))
print(calculate_line_total(0, 250))
print(calculate_line_total(-1, 250))
print(calculate_line_total(3, None))
```

Expected output:

```text
('OK', 750)
('OK', 0)
('INVALID_QUANTITY', None)
('INVALID_PRICE', None)
```

Run using your configured Python command, for example `python line_total_lab.py`.

### 7.2 Read the implementation as an engineer

- `def` introduces a named operation. The two names in parentheses are parameters that receive objects when a call is made.
- `type(quantity) is not int` checks whether the type is different from the exact built-in integer type. `is` compares object identity here, not numerical equality. This rejects Boolean values before numeric comparisons.
- The first `return` encountered in the function exits it. Therefore invalid quantity prevents price validation and calculation.
- The second range comparison uses `or`: either violation is enough to reject the value. The permitted interval includes both endpoints.
- `_validated_product` starts with an underscore by convention, signalling that the helper is internal. This convention is not access control. Its mathematical precondition is established by the public function's earlier checks.
- The public function returns a pair; it does not print, alter stock, or write to disk. The demonstration calls use `print` outside the function. Separating presentation makes it easier to test the returned values directly.

### 7.3 Checking an output without confusing zero and failure

Append the following block to the script from Example A, or run it with the definitions loaded in the same session.

```python
# Example B: dependent caller example
status, total = calculate_line_total(0, 250)
if status == "OK":
    print("Quotation accepted:", total, "paise")
else:
    print("Quotation rejected:", status)

status, total = calculate_line_total(3, -1)
if status == "OK":
    print("Quotation accepted:", total, "paise")
else:
    print("Quotation rejected:", status)
```

Expected additional output:

```text
Quotation accepted: 0 paise
Quotation rejected: INVALID_PRICE
```

The syntax `status, total = ...` assigns the two tuple elements to names. A caller must not multiply or format the numeric result until it has established the success condition. In this example a legitimate zero is not rejected. Detailed tuple unpacking and argument binding are covered later.

### 7.4 Assertion versus validation

An assertion states an internal expectation that should hold when the program is operating correctly. Python's `assert condition, message` normally raises `AssertionError` if the condition evaluates false. When optimization is requested with `-O`, Python omits assert statements in compiled code. Therefore assertions cannot be used as the only check for untrusted input, access control, financial restrictions or other required runtime rules.

A precondition is a specification; an assertion is a language construct; an explicit rejection is a behavior in a specified interface. They are related but not interchangeable.

The following is an intentionally defective teaching example. Use a separate scratch file, `assertion_demo.py`. There is no real inventory or transaction.

```python
# Example C: deliberately unsafe validation pattern (local demonstration only)

def assertion_only_total(quantity, unit_price_paise):
    assert type(quantity) is int and 0 <= quantity <= 100
    return quantity * unit_price_paise

try:
    print(assertion_only_total(-1, 250))
except AssertionError:
    print("Assertion triggered")
```

Predict what happens before running:

| Command | Expected output |
|---|---|
| `python assertion_demo.py` (ordinary non-optimized interpreter) | `Assertion triggered` |
| `python -O assertion_demo.py` | `-250` |

The small `try/except` block catches the expected assertion failure so the demonstration can print its outcome. It is a guided preview of exception handling. The defective example is not a full validator even in the ordinary run: it also lacks price validation. Its purpose is to show that an assertion can disappear and invalid input can reach computation. Never copy this pattern into a public boundary.

The explicit `if`/`return` checks in Example A remain in force when Python runs in optimized mode. An assertion used in a test or internal debugging context should not have necessary side effects: do not put a stock update, network request or required logging action inside an assert expression. Tests written with `assert` must run without optimization, or the checks can disappear. The verification harness below instead uses explicit failure checks that remain active under optimization.

## 8. Guided practical lab — test the contract, not the implementation

### 8.1 Exercise brief

**Title:** Verify a bounded product quotation. **Difficulty:** Beginner with guided function and test previews. **Associated topic:** This lesson. **Prerequisites:** Sections 2–7. **Goal:** Show that normal, boundary and invalid cases satisfy the specified return contract, and that calculation is not called for rejected inputs.

Use the synthetic requirements R1–R7, the two supplied argument objects, and the status/result pair already specified. The only data is local test data. No dependencies or external services are required. Keep the expected-results table separate from your observed outputs and do not derive the expected answer by invoking the implementation under test.

### 8.2 Executable verification harness

Append this block after Example A (and optionally Example B). It uses a list of tuples containing inputs and independently determined expected outputs. The `for` loop visits each case, and a failure raises an error with the case identifier. Later modules will teach collections, functions and test frameworks in more detail.

```python
# Example D: dependent verification harness; run after Example A
cases = [
    ("N1", 3, 250, ("OK", 750)),
    ("Q1", 0, 250, ("OK", 0)),
    ("Q2", 1, 250, ("OK", 250)),
    ("Q3", 99, 250, ("OK", 24750)),
    ("Q4", 100, 250, ("OK", 25000)),
    ("Q5", -1, 250, ("INVALID_QUANTITY", None)),
    ("Q6", 101, 250, ("INVALID_QUANTITY", None)),
    ("P1", 3, 0, ("OK", 0)),
    ("P2", 3, 1, ("OK", 3)),
    ("P3", 3, 99999, ("OK", 299997)),
    ("P4", 3, 100000, ("OK", 300000)),
    ("P5", 3, -1, ("INVALID_PRICE", None)),
    ("P6", 3, 100001, ("INVALID_PRICE", None)),
    ("C1", 100, 100000, ("OK", 10000000)),
    ("C2", 0, 0, ("OK", 0)),
    ("C3", -1, -1, ("INVALID_QUANTITY", None)),
    ("T1", True, 250, ("INVALID_QUANTITY", None)),
    ("T2", 3.0, 250, ("INVALID_QUANTITY", None)),
    ("T3", "3", 250, ("INVALID_QUANTITY", None)),
    ("T4", "", 250, ("INVALID_QUANTITY", None)),
    ("T5", None, 250, ("INVALID_QUANTITY", None)),
    ("T6", [], 250, ("INVALID_QUANTITY", None)),
    ("T7", 3, False, ("INVALID_PRICE", None)),
    ("T8", 3, 250.0, ("INVALID_PRICE", None)),
    ("T9", 3, "250", ("INVALID_PRICE", None)),
    ("T10", 3, "", ("INVALID_PRICE", None)),
    ("T11", 3, None, ("INVALID_PRICE", None)),
    ("T12", 3, [], ("INVALID_PRICE", None)),
    ("C4", None, "", ("INVALID_QUANTITY", None)),
]

passed = 0
for case_id, quantity, price, expected in cases:
    actual = calculate_line_total(quantity, price)
    if type(actual) is not tuple or actual != expected:
        raise AssertionError(f"{case_id}: expected {expected}, got {actual}")
    if expected[0] == "OK" and type(actual[1]) is not int:
        raise AssertionError(f"{case_id}: result must be an exact integer")
    if expected[0] != "OK" and actual[1] is not None:
        raise AssertionError(f"{case_id}: rejection must have no total")
    passed = passed + 1

print(f"{passed}/{len(cases)} cases passed")
```

Expected additional output: `29/29 cases passed`.

`raise AssertionError(...)` here is an explicit instruction in a verification harness, not an `assert` statement. The checks remain active with `-O`. Tuple equality alone would consider `( "OK", 0.0 )` equal to `( "OK", 0 )`, so the explicit type check is needed to enforce the return contract. If a case fails, the script stops at the first failure; it does not claim that the remaining cases passed. This small harness is intentionally not a replacement for a professional test framework.

### 8.3 Verify the rejection path and caller obligations

A result alone cannot show whether a rejected request entered the internal calculator. Inspect the control flow, and use the following guided test-double preview in the same scratch script after Example D. A test double is a temporary substitute used to observe a component boundary. This test temporarily replaces only the helper name in this local module and restores it even if a check fails. Do not apply this technique to a live system or concurrent code.

```python
# Example E: dependent rejection-path verification; run after A and D
original_product = _validated_product
calls = []


def recording_product(quantity, price):
    calls.append((quantity, price))
    return original_product(quantity, price)


try:
    _validated_product = recording_product
    for case_id, quantity, price, expected in cases:
        if expected[0] != "OK":
            calls.clear()
            actual = calculate_line_total(quantity, price)
            if actual != expected or calls != []:
                raise AssertionError(f"{case_id}: rejection path failed")

    calls.clear()
    if calculate_line_total(3, 250) != ("OK", 750):
        raise AssertionError("Valid result failed")
    if calls != [(3, 250)]:
        raise AssertionError("Expected exactly one helper call")
finally:
    _validated_product = original_product

print("Rejection paths and positive control passed")
```

Expected additional output: `Rejection paths and positive control passed`.

The positive control establishes that the recorder can actually detect a valid helper invocation. Without it, an empty call list might simply mean the recorder was incorrectly connected. The list stores only synthetic input pairs. `finally` restores the original binding when the block exits, whether or not a check succeeds. This is a guided preview, not the required technique for your independent solution; a future test module will introduce more systematic test doubles and isolation.

An omitted argument is not the same as `None`. To observe the distinction, add this independent code block after A:

```python
# Example F: dependent signature demonstration
try:
    calculate_line_total(3)
except TypeError:
    print("Required argument omitted")
else:
    raise AssertionError("Expected a missing-argument TypeError")
print(calculate_line_total(3, None))
```

Expected additional output:

```text
Required argument omitted
('INVALID_PRICE', None)
```

In a future API or CSV adapter, a missing field may be detected before calling this function. That adapter must define whether absence, empty text and an explicit null marker are distinct. Here, the function receives two supplied objects; do not pretend it can inspect the absence of a required Python argument inside its body.

### 8.4 Lab tasks, evidence and acceptance

1. Manually calculate N1, Q1, Q2, Q4, Q5, C1, T5 and C3 before execution. Mark non-executed decisions with a dash.
2. Run Example A, B, D, E and F in the same disposable script, in that order. Run Example C separately in normal and optimized mode. Record commands, interpreter version, output and any failure.
3. Add a case for whitespace-only quantity and another for quantity 0 with invalid price. Predict their statuses without consulting the implementation. Explain why a successful zero calculation cannot bypass price validation.
4. Explain the difference between testing a returned status and proving the calculator was not called. Reproduce a rejection and a positive control.
5. Complete Exercise A in Section 11 without copying the guided implementation. Compare your output with expectations you wrote before execution.

Acceptance requires all reference cases to match, the rejection path to skip computation, the zero case to remain a success, the assertion demonstration to be explained accurately, and the independent variation to be independently defended. Record any failed checks and remediate rather than removing or weakening tests. Restore the helper after the observation experiment. Keep scratch files separate from real repositories; no cleanup of system files is necessary. The local scripts and their synthetic traces are the practical evidence.

## 9. Debugging contracts and checking assumptions

### 9.1 A boundary defect that ordinary cases miss

Consider an engineer who writes the quantity rejection check as `quantity <= 0 or quantity >= 100`. At first glance it resembles the correct rule, and the normal case of quantity 3 will succeed. But the requirement states that the interval includes both zero and one hundred. The comparisons exclude both endpoints.

The following example runs after A and isolates the comparison defect for exact integer quantities and a fixed valid price. It does not implement a full public validator and must not be used as one.

```python
# Example G: dependent boundary-defect demonstration

def defective_quantity_check(quantity):
    if quantity <= 0 or quantity >= 100:
        return ("INVALID_QUANTITY", None)
    return ("OK", quantity * 250)


for quantity in [-1, 0, 1, 99, 100, 101]:
    print(quantity, defective_quantity_check(quantity),
          calculate_line_total(quantity, 250))
```

Expected additional output:

```text
-1 ('INVALID_QUANTITY', None) ('INVALID_QUANTITY', None)
0 ('INVALID_QUANTITY', None) ('OK', 0)
1 ('OK', 250) ('OK', 250)
99 ('OK', 24750) ('OK', 24750)
100 ('INVALID_QUANTITY', None) ('OK', 25000)
101 ('INVALID_QUANTITY', None) ('INVALID_QUANTITY', None)
```

The first disagreement at zero is enough to disprove correctness of the defective implementation. The second at one hundred exposes an independent upper-bound mistake. Notice that the correct fix is not to remove validation, change the expected output or adjust the requirement to match the code. It is to reject strictly below zero and strictly above one hundred. Check both endpoints and adjacent values again after the fix. Regression tests are checks retained to catch the reappearance of previously discovered defects.

### 9.2 Other common defects

| Defect | Small counterexample | Why the contract fails | Corrective reasoning |
|---|---|---|---|
| Add instead of multiply | `3, 250` | 253 is not 750. | Check the exact product, not only nonnegativity. |
| Reject falsy quantity | `0, 250` | Valid zero is rejected. | Express the range, not truthiness. |
| Return `0` for invalid input | `-1, 250` | Rejection indistinguishable from a valid zero if no status exists. | Separate status and result. |
| Accept any `isinstance(q, int)` under this strict policy | `True, 250` | Boolean passes a subclass-aware integer check. | Apply the specified exact-type policy. |
| Compare before checking type | `None, 250` | Incompatible comparison can raise `TypeError`. | Establish type before range. |
| Skip price validation when quantity is zero | `0, None` | Invalid price is accepted even though a mathematical zero is tempting. | Establish both preconditions before computing. |
| Replace validation with `assert` | `-1, 250` in optimized mode | Assertion-only protection disappears. | Use required explicit runtime checks. |
| Return a valid-looking stale total | Success followed by rejection | A previous amount may be reused by the caller. | Require status success and replace or clear the previous outcome. |

A bug may reside in a caller, validator, calculator or presenter. Do not immediately rewrite the whole program. Start with the smallest failing input, record the expected result from the contract, trace the first divergence, propose a hypothesis and run a focused test. After correction, repeat the failed case and unaffected normal cases. The later debugging lesson develops this methodology more thoroughly.

### 9.3 Inspect assumptions at component interfaces

Consider a price field produced in rupees and consumed as paise. A value of 250 may pass every type and range test yet still be interpreted as INR 2.50 instead of INR 250.00. This defect is not detected by the numeric validator because the field meaning is not represented by the bare integer. Fix the upstream data contract or explicitly convert at the appropriate boundary, with known units. Do not silently multiply every input by 100; that would corrupt already-correct paise inputs.

In another example, a function returning `("OK", 750)` might be consumed by a caller expecting only `750`. The function satisfies its own specification but the caller violates the interface. Correct the call site or negotiate a new interface, and update the dependent tests. A successful integration requires agreement about inputs, output format and error behavior, not just individually correct calculations.

## 10. Engineering applications, trade-offs and resource reasoning

### 10.1 Contracts across engineering disciplines

| Context | Possible input assumption or precondition | Promised behavior or rejection | Useful edge case |
|---|---|---|---|
| Expense ledger | Amount is valid in the declared currency units | Accepted entry is recorded exactly once in the stated operation; invalid entry is rejected | Zero amount, negative amount or missing category under the chosen policy |
| Inventory | Valid starting stock and permitted event | Accepted sale reduces stock by requested quantity; rejected sale preserves stock | Sale equal to remaining stock |
| Data quality pipeline | Record has required fields, interpreted types and defined units | Accepted record meets target schema; rejected record has an explicit outcome | Empty field versus explicit null versus numeric zero |
| ML feature preparation | Values belong to a declared schema and measurement range | A feature vector has the expected length and order; invalid record does not enter inference | Zero measurement, absent measurement, wrong units |
| Model evaluation | Predictions and labels are aligned; denominator policy is defined | Metric corresponds to the declared population and formula | Empty evaluation slice or denominator zero |
| AI task workflow | Event, current state and required approvals satisfy the operation rules | Permitted transition and outcome; rejected transition does not authorize an action | Approval missing, duplicate request, task already terminal |

These are illustrative contracts, not complete implementations or production guarantees. For example, exactly-once recording needs a precise identity, storage and retry policy; checking an amount is not sufficient to guarantee it. Model evaluation requires more than input validity to establish model quality, and an AI agent needs an authorization boundary in addition to validation. Do not connect these exercises to actual customer systems or model APIs. These examples teach how to state and test local behavior before reasoning about a larger system.

### 10.2 Design trade-offs

A narrow internal contract allows a component to focus on one responsibility. Revalidating every input at every internal arithmetic step may introduce redundant code and inconsistent policies. However, relying on undocumented assumptions at an external boundary is fragile. A practical design validates once at an appropriate boundary, passes validated representations to internal operations, and checks critical conditions again at a new trust boundary or where the state may have changed. This lesson operates with immutable scalar integers and no concurrent state changes, so no intervening invalidation is possible within its pure calculation path.

Status codes can make ordinary validation failures easy for callers to handle explicitly. Exceptions can provide a clear failure path when a call cannot meet its contract. A sentinel such as `None` can be appropriate if absence has a single well-defined meaning; it is insufficient on its own when callers need to distinguish several failure reasons. Whichever representation you choose, document how the caller must consume it and verify that legitimate zero values are not confused with absence. Do not mix incompatible conventions arbitrarily.

Avoid overdesign. A two-field pure calculation does not need a web framework, database, class hierarchy, dependency injection framework or distributed orchestration. A helper is useful here because it demonstrates the validation boundary and the internal precondition. A simple single function can also meet the contract if its behavior remains testable. Choose the simplest design that communicates and enforces the requirements.

### 10.3 Time and space considerations

The public function executes a bounded number of type checks and comparisons, followed by at most one multiplication and construction of a two-element tuple. With the explicit numeric bounds in this exercise, successful calculations involve small bounded integers. For this fixed-size, bounded-input domain the usual algorithmic operation count and auxiliary storage can be described as constant, O(1). The return pair also contains a bounded-size result.

Do not interpret that statement as a universal machine-level guarantee about Python operations. Python integers can grow beyond fixed hardware word sizes, and comparing or multiplying unbounded integers can depend on their representation sizes. Rejected candidates may already occupy arbitrary memory at the caller. This function does not create an unbounded integer product because it checks the range before multiplying; a real text adapter must also bound input size before expensive parsing. No timing benchmark is required or implied here.

A harness executing k test cases performs k function calls, so its number of operations grows linearly with k for these bounded cases; its stored test data also grows with the number of cases. The temporary recorder in Example E retains at most one valid call during this particular test. Resource claims about this harness must not be confused with those about the actual quotation function. More formal complexity analysis and measurement techniques are deferred to their designated lessons.

## 11. Independent programming and design exercises

Complete the following after the guided lab. For each exercise, state assumptions, draw a small contract or decision table, write pseudocode and expected results before implementation, then implement and test in a fresh authorized local scratch script. Record the observed result and explain any mismatch. No real data, network access or external action is needed. Full solutions are intentionally withheld; hints indicate the direction, not the complete algorithm. Do not let an AI assistant write or repair your independent solution before your first attempt.

### Exercise A — Changed policy: minimum purchase quantity

**Difficulty:** Beginner. **Purpose:** Change one assumption independently, as required by this lesson. **Prerequisites:** Guided lab. **Problem:** A different shop allows quantities 1 through 20 inclusive, and prices 0 through 100,000 paise inclusive. Zero quantity is no longer valid. Zero price is still valid. The same status/result convention and quantity-first rejection precedence apply.

Design a calculation from the new requirements, not by copying the reference implementation. The contract must give the exact product for accepted values, and no amount for rejected inputs. No mutation or external effects are permitted.

Reference examples: `(2, 50)` gives `("OK", 100)`; `(0, 50)` is rejected as an invalid quantity. You must write your own expected results for the lower and upper limits, neighboring values, zero price, both maxima, malformed inputs and a combined failure before running your implementation.

**Graduated hints:** First write the two permitted intervals. Next distinguish integer type from range. Finally decide which error wins when both inputs are invalid. Avoid rewriting only the expected values after a failure.

**Deliverables and acceptance:** Contract with changed rule identified, pseudocode, trace of three different execution paths, independent script, test table and actual evidence. Every documented normal and boundary case must match; you must explain why the original zero-quantity rule no longer applies. Demonstrate a fresh example without looking at the guided solution.

### Exercise B — Average of synthetic sensor measurements

**Difficulty:** Beginner to intermediate preview. **Purpose:** Model an input whose valid empty case requires a deliberate policy. **Problem:** Accept an exact integer `total` from 0 to 10,000 and an exact integer `count` from 0 to 100. If `count == 0` and total is zero, return `("EMPTY", None)`; if count is zero and total is positive, return `("INVALID", None)`. For positive count, return `("OK", total / count)`; reject invalid type or range with `("INVALID", None)` before division. These synthetic limits are not a physical sensor model.

Reference examples: `(10, 2)` gives `("OK", 5.0)`; `(0, 0)` gives `("EMPTY", None)`. Distinguish legitimate average zero for a positive count from the absence of an average. Use cases whose valid divisions have exact binary floating-point results for this beginner exercise (e.g. integer or half-integer quotients). Detailed approximate floating-point checks belong to the numeric precision lesson. The result type for a successful division is float in this exercise.

**Hints:** Establish type/range for both inputs first. Then ask whether the denominator is zero and which zero-count outcome applies. Only the success path may divide. Think about why the empty status is not the same as invalid.

**Deliverables and acceptance:** Rule table, pseudocode, traces for success/empty/rejection, code and independently expected tests for valid zero average, empty, inconsistent count/total, upper bounds, wrong type and negative input. No division by zero occurs on a specified rejection or empty path. Explain the difference between a postcondition for a successful result and one for an empty result.

### Exercise C — Reserved inventory and state preservation

**Difficulty:** Intermediate reasoning. **Purpose:** Combine contracts with state modelling. **Problem:** Start with stock 5 and reserved quantity 2. A request to reserve more units is accepted only if the current state contains exact integers with `0 <= reserved <= stock <= 10` and the requested additional quantity is an exact integer from 1 through the unreserved quantity. Invalid current state is reported separately; invalid requests on valid state leave both stock and reserved unchanged. Successful reservation increases reserved by the request without decreasing stock. Report an explicit status and return the resulting two values; define the invalid-state result so it cannot be mistaken for repaired valid state. Do not perform a sale or persist anything.

Reference behavior: from `(5, 2)`, reserve 2 gives `(5, 4)` on success; from `(5, 4)`, reserve 2 is rejected and leaves `(5, 4)` unchanged. Decide explicit status codes before implementing. Include zero remaining capacity, exact remaining capacity, excess request, invalid starting state, zero request, wrong type and a consecutive accepted/rejected sequence. Preserve the original state for invalid requests.

**Hints:** Distinguish valid state from permitted transition. Compute available units as a derived value. Write a rejection postcondition using old and new state, then test the complete sequence, not just the final invariant.

**Deliverables and acceptance:** State and transition table, explicit preconditions and postconditions, pseudocode, independent implementation and test evidence. Explain why a state inside the numeric bounds can still result from an incorrect operation. Verify both status and returned state.

### Exercise D — Review a proposed AI admission rule on paper

**Difficulty:** Beginner to intermediate. **Purpose:** Identify ambiguous requirements and test cases without using any AI infrastructure. **Problem:** A proposed model-serving admission rule says: “Accept small requests if the system is ready.” The proposer has not defined small, ready, missing fields or whether acceptance performs a model call. This is a design exercise, not an instruction to deploy a service.

Write a synthetic, local-only specification with a numeric request-size limit, explicit units, Boolean readiness, rejection reasons and precedence. Do not confuse admission with inference success or permission to access a real system. Define whether zero is permitted. Specify what happens for equality with the limit, missing readiness, Boolean quantity, a valid request when not ready, and two invalid fields. Write expected outcomes before drafting pseudocode.

**Hints:** Separate request validity from business eligibility. Clarify whether a result is a decision or a completed action. Ask how the caller distinguishes an invalid request from an otherwise valid request that cannot be admitted.

**Deliverables and acceptance:** Unambiguous rule table, input/output contract, decision flowchart, at least six independent expected cases covering boundary and rejection behavior, and a manual trace of three distinct paths. Implementation is optional for this paper exercise; any simulation must be local and synthetic. No actual network calls or spending. Explain the limits of your rule and why a validated request is not necessarily authorized.

### Exercise E — Debug a contract mismatch without AI

**Difficulty:** Beginner. **Purpose:** Diagnose an incorrect caller independently. **Problem:** A caller receives a pair from a quotation operation following the guided contract. It incorrectly treats a result of `0` as rejection and then treats any nonzero result as acceptance without checking status. It also reuses the last successful amount after a subsequent failure. Design a corrected caller with no external effects.

Test a positive successful total, a zero successful total, an invalid request, and a success followed by a rejection. The caller should present the documented outcome and must not present a stale amount after failure. Use a local synthetic fixture of status/result pairs. Do not change the calculation contract to accommodate the faulty caller.

**Hints:** Which field expresses success? What information must be replaced when a new request finishes? Is `None` a valid numeric amount?

**Deliverables and acceptance:** Written debugging hypothesis, minimal counterexamples, corrected pseudocode and code, regression cases, actual output, and a short explanation of why the failure was a caller defect rather than an arithmetic defect. Reproduce the correction without AI.

## 12. Knowledge assessment and mastery verification

### 12.1 Conceptual questions — attempt independently

1. Define a precondition and a postcondition in your own words. Who owns each obligation?
2. Why can a public validation boundary accept a broader class of inputs than an internal calculator?
3. Is every mathematical integer a valid quantity under a bounded business policy? Explain.
4. Explain the difference between a boundary case and an invalid case. Can a boundary case be valid?
5. Under the guided contract, explain the different meanings of `0`, `None`, `""`, `False` and an omitted argument.
6. Why does `type(value) is int` reject Boolean values, and why might a different application choose a different type policy?
7. Why is a nonnegative result insufficient to establish that a product calculation is correct?
8. Why should a test check a rejection's result field and, where required, state preservation or absence of a side effect?
9. What is the danger of using `assert` as the sole validation boundary? What happens in optimized mode?
10. Why is returning `("OK", 0)` not equivalent to returning `("INVALID_QUANTITY", None)`?
11. How would you test a permitted integer interval from 1 to 20 without exhaustively testing every Python object?
12. Explain the distinction between a test passing and proving an operation correct for its complete domain.
13. Give a counterexample in which both input fields pass numeric validation but their units are wrong.
14. Which of the earlier inventory properties is an invariant, and which property is a rejection postcondition?
15. Explain why a function with bounded arithmetic does not establish the resource safety of a surrounding text parser or service.

### 12.2 Applied assessment — no worked solution

A local training application accepts a number of completed exercises and a number of assigned exercises. Both are exact integers in the range 0–50. Completed exercises must not exceed assigned exercises. A zero-assigned record is allowed only if completed is also zero; it yields an explicit no-assignment outcome. For a valid nonempty assignment, return the count of remaining exercises. Invalid inputs must produce a rejection with no numeric result. No database, account or real training records are involved.

Before implementation, define a complete contract with a deterministic precedence for multiple invalid conditions. Produce a decision table, pseudocode, traces for at least three distinct outcomes and an independently specified test table that includes equality, zero assignment, one exercise, both maxima, completed exceeding assigned, negative values, missing-value markers and incompatible types. Implement a local function without AI, test it, and explain the relation between the accepted input pair and the output. State the no-side-effect policy and verify the return representation, not just the numeric value. Add one new requirement (for example, a smaller maximum) and demonstrate a controlled change with regression tests.

### 12.3 Evidence record

Use a private learner-owned record following the applicable approved curriculum evidence format if available. The following fields are sufficient to organize your practice; they do not replace any required shared template.

| Field | Learner record |
|---|---|
| Lesson and exercise ID | |
| Date, interpreter version and execution command | |
| Requirements and assumptions written before code | |
| Pseudocode and trace locations | |
| Expected output and rationale recorded before execution | |
| Actual output and result of each test | |
| Defect, first divergence and correction | |
| Regression test evidence | |
| Independent variation and no-AI explanation | |
| AI assistance used, if any, and independent verification | |
| Unresolved issue and retest plan | |

Do not enter expected output as observed output. Do not claim that reading the guided implementation demonstrates independent skill. If you use AI after making a genuine attempt, record the exact assistance, review the changes and rerun tests against your own expected cases. Do not share private paths, credentials or real data. Do not modify a test simply to make a wrong implementation pass; if a test expectation is truly wrong, justify the correction from the specification and keep a record of it.

### 12.4 Mastery gate

Use this rubric as a lesson-level self-assessment aid. The module-level completion gate remains authoritative when available. Score each criterion independently: 0 = not yet demonstrated; 1 = demonstrated with guidance; 2 = independently demonstrated and explained with evidence.

| Competency | Evidence required for score 2 |
|---|---|
| Contract reasoning | Correctly separate caller obligations, successful and rejected outcomes, and invariants in a fresh scenario. |
| Domain and boundaries | Identify permitted values, adjacent boundaries and distinct invalid/empty/missing cases. |
| Design before coding | Produce a clear contract, pseudocode, manual trace and expected results before running code. |
| Implementation | Implement a fresh local function that enforces the contract with explicit validation. |
| Verification | Test success, zero, boundaries, rejection and relevant state preservation; explain the purpose of each case. |
| Debugging | Reproduce a logic defect, explain the first divergence, correct it and run regressions. |
| Assertion and safety reasoning | Explain optimized execution and why assertions do not enforce required validation or authorization. |
| Independent transfer | Complete Exercise A or an equivalent changed assumption and the applied assessment without AI; defend the design. |

A proposed lesson mastery decision is that every criterion reaches 2. An average score cannot compensate for a missing safety or correctness competency. Any unverified result remains pending. If the assertion distinction is unclear, repeat the local experiment; if zero is mishandled, redo the status/result reasoning; if the boundary trace fails, draw the interval again; if the implementation works only with AI assistance, solve a smaller fresh exercise manually and retest. Keep your remediation and evidence separate from the lesson itself.

## 13. Summary and downstream learning handoff

A correct program meets a specified contract. A precondition describes what must hold at entry for the operation's promises to apply. A postcondition describes the permitted outcomes after completion. A validation boundary can promise explicit rejections even for malformed objects, while a narrower internal component relies on established conditions. State invariants express properties that must remain true at designated boundaries. Edge cases expose ambiguities and defects that normal examples can miss.

The central example demonstrated an exact product with bounded integer inputs, explicit status codes, an absence marker on rejection, quantity-first precedence and no external effects. You should now be able to explain why zero can be valid, why Boolean and missing values may be invalid, why a successful execution is not sufficient for correctness, and why a test must compare observed behavior with an independently derived expectation.

The next scheduled lesson, [Requirements, constraints, and test cases before coding](09-requirements-constraints-and-test-cases-before-coding.md), builds on this foundation by translating ambiguous stakeholder requests into measurable acceptance criteria and requirements-derived tests. The following lesson covers loop invariants and basic correctness reasoning; later lessons deepen debugging, Python type semantics, exception handling, functions and test frameworks.

The eventual inventory-management, expense-ledger, data-quality and rule-based review projects reuse these principles. They are not required to be completed before this lesson, and the scratch examples here are not their repository implementations. Persistence, concurrent updates, API validation, authorization, floating-point precision, formal verification and production testing remain later topics. Do not move on until you can independently articulate and test a small contract with both successful and rejected outcomes.
