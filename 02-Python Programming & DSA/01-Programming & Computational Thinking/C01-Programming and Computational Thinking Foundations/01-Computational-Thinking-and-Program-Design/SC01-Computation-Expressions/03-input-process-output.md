# 03 — Input, Process, and Output

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC01-Computation-Expressions-and-Control-Basics/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 90–150 minutes, excluding remediation

## 1. Purpose and learning outcomes

Suppose a shop asks you to build a program that calculates the combined price of two products. Before writing Python, you must decide what the program receives, what the calculation means, what result it must produce, and what happens when the supplied data cannot be used. A program can execute without errors and still give a wrong result if these decisions are incorrect.

In [Algorithms, Programs, and Data](01-algorithms-programs-and-data.md), you learned to distinguish a procedure from its implementation and data. In [Values, Expressions, Statements, and Variables](02-values-expressions-statements-and-variables.md), you learned how expressions evaluate and how names become bound to values. Here you organize those operations into meaningful responsibilities using the Input–Process–Output (IPO) model.

After completing this lesson, you should be able to independently:

- Define input, processing, output, transformation, boundary and contract.
- Identify the required data, types, units, ranges and assumptions of a simple problem.
- Separate raw input acquisition, interpretation, validation, computation and presentation.
- Specify a successful output and an explicit failure outcome before writing code.
- Distinguish valid, invalid, missing, empty and unexpected inputs, including valid zero values.
- Design an IPO table and pseudocode for a small business problem, then trace and implement a valid-input demonstration.
- Explain how separating computation from input/output improves testing and allows a different interface to reuse a business rule.
- Predict outcomes, verify normal and boundary cases, and diagnose errors through evidence rather than guesswork.

This is a paper-first lesson. Full console programming, type conversion, control flow, exception handling, functions, files, APIs and formal software testing are taught in later lessons. The limited Python examples here introduce only the operations required to demonstrate the design.

## 2. Prerequisites and learning method

Recall basic addition, division with a remainder, the distinction between text and numbers, and the computer's input, processing and output roles from Computer Fundamentals. You should be able to explain assignment, expressions and simple program state from the previous two lessons. No external packages, network services, database, or paid tools are required.

| Readiness question | Expected understanding |
|---|---|
| What does `x = 3` do? | Binds the name `x` to an integer value. |
| What is the result of `3 + 2`? | Integer 5. |
| What is different about `"3"` and `3`? | One represents text; the other a number. |
| Does a program that runs always satisfy its requirements? | No; the result must be checked against a specification. |
| How many paise make one rupee? | 100. |

If you cannot explain the first four answers, revisit the preceding two lessons. If the last answer or division with remainder is unclear, work through Section 5 on paper before running the code.

Use this sequence: understand the problem → write the contract → draw the IPO model → predict examples → design pseudocode → trace → run or simulate → compare with expected results → investigate mismatches → solve a different problem independently.

Use only synthetic data. For independent exercises, put away the worked solution and AI assistance until you have recorded an honest attempt. If your interpreter is not ready, complete the paper exercise and record execution as pending; do not report a simulation as an observed program run.

## 3. The Input–Process–Output model

### 3.1 What is IPO?

IPO is a simple way of describing a computational task in terms of what it receives, what it does, and what it produces.

| Responsibility | Meaning | Example: calculating a bill |
|---|---|---|
| Input | Data supplied to the task | Two product prices |
| Process | Operations that interpret, transform or combine data | Add the two prices |
| Output | Results made available to a consumer | Total price |

```text
Data supplied            Operations                 Result
+-------------+         +---------------+         +-------------+
|    INPUT    | ------> |    PROCESS    | ------> |    OUTPUT   |
+-------------+         +---------------+         +-------------+
 two prices               calculate sum             total price
```

The diagram describes the direction of data flow, not the physical wiring of a computer. IPO is an abstraction: it intentionally hides details that are not needed to understand the task. A real program can repeat this pattern many times, use intermediate outputs as later inputs, read configuration, keep state, write files, or interact with other systems. Not every program reads from a keyboard or displays a result. A calculation might receive values from another program component and return a result without displaying anything.

The scope of the model matters. A keyboard is an input device at the hardware level; text typed through a terminal is an input to a particular Python program; the integer obtained by interpreting that text is an input to a calculation inside that program. All three descriptions can be correct at different boundaries.

### 3.2 What is a boundary?

A boundary is a point where data passes between responsibilities or components. At each boundary, ask who provides the data, who consumes it, and what must be true about it. For example, the terminal-facing part of a program may receive the string `"1250"`, while the calculation expects the integer `1250` in paise. The two boundaries have different requirements.

An input operation interacts with a source, such as a user or file. A computation works with values. An output operation delivers a result, such as printing it to a terminal. This separation is conceptual initially; later you can enforce it with functions and modules.

### 3.3 Why this model matters

Consider two possible descriptions of the same request:

- Vague: "Add the prices and show the result."
- Precise: "Receive exactly two nonnegative whole-number amounts in INR paise, each at most 100,000; calculate their sum in paise; display that total in INR with exactly two decimal digits. Reject missing, malformed, or out-of-range input."

The second description gives you a basis for testing. It prevents the programmer and the user from making different assumptions about the unit, the number of prices, or how to treat a negative value. It also reveals what remains unspecified, such as taxes, discounts or the handling of multiple currencies. Those are not part of this exercise.

## 4. Input requirements and data contracts

### 4.1 Input is more than a value

A useful input specification contains the following information:

| Property | Question to ask | Example |
|---|---|---|
| Name | What does this field represent? | `price_a_paise` |
| Source | Where does it come from? | Terminal text, synthetic fixture |
| Representation | How is it encoded or expressed? | Decimal digit characters, then an integer |
| Type | What kind of value is expected? | Integer at the calculation boundary |
| Unit | What does one numeric unit mean? | One paise, not one rupee |
| Range | What values are allowed? | 0 through 100,000 inclusive |
| Requiredness | Can the value be absent? | No; both prices are required |
| Quantity | How many values are needed? | Exactly two |
| Meaning | What business rules apply? | Nonnegative item price, no discounts |
| Failure behavior | What if requirements are not met? | Reject; do not calculate a successful total |

A **contract** is an explicit agreement describing what a component expects and what it promises. At this level it is a written specification, not a special Python construct. A contract may later be expressed in validation code, type annotations, tests, or an API schema; none of those mechanisms automatically guarantees every business rule is enforced.

A **precondition** is a requirement that must hold before the relevant computation starts. A **postcondition** is a requirement that must hold after a successful computation. The addition step requires two validated integers; afterward the result must equal their mathematical sum. The dedicated correctness lesson will cover these ideas more deeply.

### 4.2 Valid, missing, empty, invalid and unexpected data

These categories are useful for reasoning; they can overlap, so a contract should define how to classify a particular failure. For this lesson, use the following classifications for a required price field.

| Category | Example | Interpretation |
|---|---|---|
| Valid ordinary input | `"1250"` | A permitted representation and value. |
| Valid boundary input | `"0"` or `"100000"` | Lower or upper permitted limit. |
| Missing input | End of input before the second line | The required value never arrived. |
| Empty input | Press Enter without typing characters | A line arrived, but its text is empty. |
| Malformed input | `"abc"` or `"12.50"` | Does not follow the integer-text format. |
| Semantically invalid input | `"100001"` | Correct digit syntax, but outside the allowed range. |
| Unexpected representation | `"INR 12.50"`, `"1,250"`, `"-1"` | May be meaningful in another format, but not in this contract. |
| Unexpected type at calculation boundary | Text `"1250"`, `None`, or Boolean `True` | Not a permitted price integer in this contract. |

A zero amount is not missing. The string `"0"` is also not empty. Treating missing data as zero without authorization can hide a defect and change the business result. A price may be zero when the exercise explicitly allows it. A missing price must not silently become zero.

Distinguish **syntactic validation** (does the representation have the agreed form?) from **semantic validation** (is the interpreted value allowed by the problem?). A value can pass one and fail the other. In Python, `int("100001")` can succeed even though the price is too high. Likewise, Python accepts various integer-string spellings that a deliberately stricter interface can reject. Conversion is not the same as validation.

### 4.3 Decide a concrete contract before implementation

The guided exercise uses two layers of input. The chosen maximum is a training constraint carried over from the earlier price exercise, not a real-world pricing rule.

| Boundary | Allowed data | Responsibility |
|---|---|---|
| Raw input | Exactly two lines, each 1–6 ASCII digits (`0`–`9`), no whitespace, signs or separators; leading zeros allowed within the length limit | Acquisition and lexical validation |
| Calculation input | Exactly two Python integers representing 0–100,000 paise inclusive; Boolean values excluded | Interpretation and range validation before arithmetic |
| Calculation output | Integer sum in 0–200,000 paise inclusive | Addition |
| Display output | One line `Total: INR R.PP` with nonnegative whole rupees and exactly two paise digits, no grouping separator | Formatting and presentation |
| Failure output | Clear rejection identifying the missing or invalid field; no successful total | Error reporting; for a later CLI implementation, a failure status |

The paper contract treats the input as a finite two-field request. The short interactive demonstration reads two lines and stops; it does not verify absence of extra lines, enforce a length limit, reject all malformed forms or provide a polished error message. It is intentionally a valid-input preview, not the finished contract-enforcing program. Later you will implement these checks with the language mechanisms taught in Modules 02–03 and the subsequent error-handling lessons. A stream-based interface needs an explicit request boundary before extra fields can be meaningfully detected; do not wait for an interactive user to close the terminal merely to prove that no third price exists.

The strict raw-input rule is a deliberate example of an allowlist: only known permitted representations should be accepted. It is not a universal convention; a different approved contract could permit surrounding whitespace or signed numbers. The calculation should still operate on correctly interpreted values.

## 5. Computational processing and data transformation

### 5.1 Types and units are not the same thing

A type describes supported operations and representation; a unit describes meaning. An integer may be a count, seconds, paise, rupees, or an identifier. Two integers do not necessarily describe quantities that can be added meaningfully.

Example: `1250` paise equals INR 12.50, not INR 1250.00. If another system provides INR 7.50 as decimal text, it must be interpreted according to that system's format and converted to 750 paise before addition. Do not add the numeric values `1250` and `7.50` without first reconciling units.

### 5.2 Transformations inside IPO

A transformation changes a data representation, value, structure or interpretation according to a rule. It may be numerical (addition), textual (formatting), or representational (turning digit text into an integer). Different transformations have different purposes.

```text
Raw input           Validated numeric values       Computed value        Display text
"1250", "750" ---> 1250, 750 paise -------------> 2000 paise --------> "Total: INR 20.00"
                interpret + validate               add                  format + present
```

- Acquisition obtains the raw strings.
- Interpretation converts permitted text to numeric values.
- Validation checks the representation and business rules. In this design, lexical checks precede numeric conversion and range checks follow it.
- Computation adds the numeric values.
- Formatting transforms the numerical result into a human-readable representation.
- Presentation delivers the formatted text to the terminal.

These are separate responsibilities even though some can be performed by a single expression in a small script. Combining them prematurely makes diagnosis harder. If a total looks wrong, you need to know whether the original data, interpretation, arithmetic or display is wrong.

### 5.3 Exact monetary arithmetic for this exercise

For whole-number paise, addition is exact using Python integers. No fractional binary floating-point calculation is required. For a nonnegative integer total `t`, the number of whole rupees is `t // 100` (floor division), and the remaining paise is `t % 100` (remainder).

For 1,257 paise:

- 1,257 = 12 × 100 + 57.
- Whole rupees = 12.
- Remaining paise = 57.
- Display = INR 12.57.

For 1,005 paise, the remainder is 5, which must be displayed as `05`. For 99 paise the whole rupees is 0 and the remaining paise is 99, so the display is INR 0.99. The reconstruction rule `100 * whole_rupees + remaining_paise == total_paise` must hold, and the remainder must be between 0 and 99 inclusive. These conditions apply to the chosen nonnegative domain; signed amounts and currency rounding policies are not covered here.

Real payment and accounting systems must additionally specify currency, permitted scale, rounding, overflow behavior at external boundaries and transaction rules. This small example is not a financial application.

### 5.4 Output is a contract too

An output must be useful to its intended consumer. The calculation output is an integer (suitable for further calculations or machine-to-machine communication). The display output is text (suitable for a person reading a terminal). An output contract specifies type, unit, shape, meaning, formatting and failure behavior.

| Consumer | Suitable output | Why |
|---|---|---|
| Next calculation | `2000` paise as integer | Preserves exact numeric value and can be reused. |
| Terminal user | `Total: INR 20.00` | Human-readable and includes currency. |
| Future API client | A field such as `total_paise` plus currency metadata | Machine-readable; the consumer can choose presentation. |

An API is a defined way for software components to interact. The API example is a future design illustration, not an implemented interface. Avoid requiring another program to parse human-readable output when a structured numeric result would be clearer.

An output can be wrong even when the arithmetic is correct: `Total: INR 20.0` violates the two-digit display rule. An error is also an outcome; it is not a successful total. In a production CLI, error reporting and a nonzero exit status help callers distinguish failure from success. Those mechanisms will be implemented later.

## 6. Worked business example — two product prices

### 6.1 Problem and IPO table

A shop needs a small calculator for two item prices. It must calculate the combined amount without tax or discounts, using the contract in Section 4.3.

| Input | Process | Output |
|---|---|---|
| Raw price A `"1250"`, price B `"750"` | Check both inputs are present and follow the text format | Eligible text for conversion, or rejection |
| Eligible text | Interpret as integers; check both ranges | Validated values 1250 and 750 paise, or rejection |
| Validated integer prices | Add 1250 + 750 | Numeric total 2000 paise |
| Total 2000 paise | Divide into whole rupees and remaining paise; format | `Total: INR 20.00` |

The table shows several nested IPO stages. Each successful intermediate output becomes the next stage's input. If a stage rejects a field, do not continue along the success path.

### 6.2 Pseudocode before Python

Pseudocode describes an algorithm using human-readable instructions. It is not Python source and should not be pasted into the interpreter. The following is the full intended behavior on paper. Conditional instructions will be studied in detail in the next lesson and Module 03.

```text
RECEIVE a complete request containing two price fields
IF either field is missing or an unexpected field is present:
    REPORT the request error and STOP
FOR each of the two fields:
    IF text is empty or does not contain 1 to 6 ASCII digits only:
        REPORT the field error and STOP
    INTERPRET text as a whole-number amount in paise
    IF amount is outside 0 to 100000 inclusive:
        REPORT the range error and STOP
ADD the two validated amounts to obtain total_paise
COMPUTE whole_rupees = total_paise DIV 100
COMPUTE remaining_paise = total_paise MOD 100
FORMAT remaining_paise using exactly two digits
PRESENT Total: INR whole_rupees.remaining_paise
```

Here `DIV` and `MOD` mean integer quotient and remainder for the nonnegative values in this exercise. The words `IF` and `FOR` are conceptual selection and repetition, not syntax you must memorize or implement yet.

```text
[Receive complete request]
            |
            v
[Validate shape, text, then range] -- invalid --> [Report error / stop]
            |
          valid
            v
[Add numeric prices] --> [Format rupees and paise] --> [Present total]
```

### 6.3 Dry run (manual execution trace)

Use paper first. For raw inputs `"1250"` and `"750"`:

| Step | Action | New value or outcome | Unit/type |
|---:|---|---|---|
| 1 | Receive first and second fields | `"1250"`, `"750"` | Text |
| 2 | Check shape and allowed text | Both accepted | Validation outcome |
| 3 | Interpret both fields | 1250, 750 | Integer paise |
| 4 | Check numeric limits | Both accepted | Validation outcome |
| 5 | Add both amounts | 2000 | Integer paise |
| 6 | Divide by 100 using integer quotient | 20 | Integer rupees |
| 7 | Calculate remainder | 0 | Integer paise within one rupee |
| 8 | Format and display | `Total: INR 20.00` | Text |

Now dry-run `""` and `"750"`: the first field exists but is empty, so lexical validation rejects it. Dry-run `"abc"` and `"750"`: the first field exists but contains characters outside the permitted digits, so it is malformed. Both are errors, but the reason is different. In either case no valid total exists for that request. Dry-run an absent first field: the shape/acquisition requirement fails before conversion. Record these as different cases even if a simple demonstration raises the same exception for two of them.

## 7. Introductory Python demonstrations

All complete code examples use only standard Python built-ins and syntax; Python 3.12 is the instructional baseline. Run them as separate scripts in a private practice workspace using your available Python 3 interpreter. `python --version`, `python3 --version`, or `py -3 --version` can identify the interpreter depending on your installation; choose the working command and use it consistently. Do not type shell commands into the Python `>>>` prompt. The filenames below are temporary learner practice files, not additions to the prescribed curriculum project tree.

### 7.1 First separate computation from presentation

Use known valid inputs so you can test arithmetic without depending on typing or a terminal prompt.

```python
price_a_paise = 1250
price_b_paise = 750

total_paise = price_a_paise + price_b_paise
whole_rupees = total_paise // 100
remaining_paise = total_paise % 100

message = f"Total: INR {whole_rupees}.{remaining_paise:02d}"
print(message)
```

Expected output:

```text
Total: INR 20.00
```

The first two statements bind the input names. The third computes the total. The next two compute the display components. The formatted string (an f-string) inserts the values between braces into text. The `:02d` portion formats an integer using at least two positions and fills a short value with leading zeroes; our remainder range of 0–99 makes the result exactly two digits. Finally, `print()` writes the message and normally ends it with a newline.

No actual input acquisition is implemented in this first script. The first two assignments stand in for already-validated data. This is useful for repeatable testing, but it does not prove that the terminal interface will accept or reject data correctly.

### 7.2 See why the type of raw input matters

```python
raw_a = "1250"
raw_b = "750"
print(raw_a + raw_b)

price_a_paise = int(raw_a)
price_b_paise = int(raw_b)
print(price_a_paise + price_b_paise)
```

Expected output:

```text
1250750
2000
```

The first `+` joins strings; the second adds integers. The program executes successfully in both cases. Only the second result meets the numerical requirement. `int()` is a built-in callable that can interpret a suitable integer string; it does not enforce the exercise's allowed price range or strict text format.

### 7.3 Add a console input adapter — valid-input preview

A console or terminal interface is often called a CLI (command-line interface). The script below reads a line at a time using `input()`. It displays a prompt, reads a line of text, removes the trailing newline, and returns a string. If the user presses Enter on an empty line, the result is the empty string. End-of-input before a line can be read raises `EOFError`. The prompt is not the value returned by `input()`.

```python
raw_a = input("Price A (paise): ")
raw_b = input("Price B (paise): ")

price_a_paise = int(raw_a)
price_b_paise = int(raw_b)

total_paise = price_a_paise + price_b_paise
whole_rupees = total_paise // 100
remaining_paise = total_paise % 100
message = f"Total: INR {whole_rupees}.{remaining_paise:02d}"
print(message)
```

Example interactive transcript (the numbers after the prompts are typed by the learner):

```text
Price A (paise): 1250
Price B (paise): 750
Total: INR 20.00
```

Unlike the first script, this one depends on external input. Nevertheless the arithmetic and formatting expressions are identical. This is the beginning of separation between the interface and the computation.

**Important limitation:** This preview assumes the learner supplies the two permitted lines. It is not a complete implementation of Section 4.3. It may raise exceptions for invalid text or missing input, or silently compute a result for values that convert but violate the business rules. It also acquires both lines before conversion, so malformed first input does not cause immediate rejection before asking for the second. Do not distribute it as a production-ready calculator.

### 7.4 Inspect failure without pretending to handle it

Run the preview separately with an empty first line and a valid second line. In a fresh run, type `abc` as the first line and a valid second line. Both attempts raise `ValueError` during the conversion of the first field. The precise traceback varies with the interpreter and script path. The missing-field case can be reasoned about on paper if you are unfamiliar with end-of-input controls; an automated runner can supply only one line and close input, causing `EOFError` on the second read. Do not confuse pressing Enter with closing input.

A range violation is different: `100001` and `0` are convertible, and the preview displays `Total: INR 1000.01` instead of rejecting the first field. This is a logical/requirements defect relative to the full contract, not a Python exception. Similarly, `+5` is accepted by `int()` even though the chosen raw input format excludes signs. These examples demonstrate why a successful conversion is insufficient evidence of validation.

The appropriate next step in a complete implementation would be to reject invalid input before computing a total and to produce clear failure outcomes. Detailed conditional and exception-handling code is deliberately deferred; do not use `eval()` to interpret user text or suppress errors indiscriminately.

## 8. Guided practical lab — verify the two-price calculation

**Objective:** Design and verify the calculation and formatting steps independently of input acquisition, then observe the behavior of the console preview.  
**Difficulty:** Beginner.  
**Prerequisites:** Sections 1–7, basic arithmetic, name bindings.  
**Environment:** A private local workspace, Python 3, no installation of third-party packages, no network or credentials. A paper-only alternative is acceptable for the design stage; record actual execution separately.

### 8.1 Write expected results before running

Copy the following acceptance cases to your learning record. Calculate each independently on paper, using integer addition and the quotient/remainder rule. Cover cases that exercise both the numerical calculation and the output format.

| Case | Price A (paise) | Price B (paise) | Expected numeric total | Expected display |
|---|---:|---:|---:|---|
| N1 — ordinary | 1250 | 750 | 2000 | `Total: INR 20.00` |
| N2 — fractional rupees | 1200 | 57 | 1257 | `Total: INR 12.57` |
| B1 — both zero | 0 | 0 | 0 | `Total: INR 0.00` |
| B2 — below one rupee | 50 | 49 | 99 | `Total: INR 0.99` |
| B3 — one-rupee boundary | 99 | 1 | 100 | `Total: INR 1.00` |
| B4 — leading zero in remainder | 1000 | 5 | 1005 | `Total: INR 10.05` |
| B5 — maximum values | 100000 | 100000 | 200000 | `Total: INR 2000.00` |
| B6 — zero plus maximum | 0 | 100000 | 100000 | `Total: INR 1000.00` |

For each case, modify only the first two assignments in the Section 7.1 script. Record actual numeric total and display separately. To inspect the numeric total during development, temporarily add `print(total_paise)` before the existing final `print(message)` and label this a diagnostic run. Remove it before testing the required one-line output. Do not silently change the expected output to match what your program happens to print.

### 8.2 Verify using simple checks

The following complete example introduces `assert` only as a learning-time check. An assertion checks a condition and raises `AssertionError` if the condition is false when assertions are enabled. Run without optimization options such as `-O`, which can remove assertions. Never use assertions as your only validation of external inputs.

```python
price_a_paise = 1000
price_b_paise = 5

total_paise = price_a_paise + price_b_paise
whole_rupees = total_paise // 100
remaining_paise = total_paise % 100
message = f"Total: INR {whole_rupees}.{remaining_paise:02d}"

assert total_paise == 1005
assert whole_rupees == 10
assert remaining_paise == 5
assert 100 * whole_rupees + remaining_paise == total_paise
assert message == "Total: INR 10.05"
print(message)
```

Expected output: `Total: INR 10.05`. Here `==` compares values rather than binding a name. A failed check signals a mismatch to investigate. The literal `1005` and text `"Total: INR 10.05"` were derived from the requirement and hand calculation, not from the implementation. The reconstruction check complements, but does not replace, the independently chosen expected values: a consistently wrong total could still satisfy the reconstruction rule.

### 8.3 Negative and failure-case verification

This matrix distinguishes the full intended contract from the deliberately incomplete console preview. Supply the listed raw text on separate lines. Quotation marks in the table describe strings; do not type the quotation marks. Only use the short, safe synthetic examples below. Missing input can be simulated on paper.

| ID | Raw fields | Full contract expectation | Predicted console preview behavior |
|---|---|---|---|
| F1 | `""`, `"750"` | Reject empty A; no total | `ValueError`; no successful total |
| F2 | `"abc"`, `"750"` | Reject malformed A; no total | `ValueError`; no successful total |
| F3 | `"1250"`, absent second line (EOF) | Reject missing B; no total | `EOFError`; no successful total |
| F4 | `"12.50"`, `"750"` | Reject decimal-text A; no total | `ValueError`; no successful total |
| F5 | `"100001"`, `"0"` | Reject out-of-range A | Prints `Total: INR 1000.01` — known validation gap |
| F6 | `"+5"`, `"0"` | Reject unexpected sign | Prints `Total: INR 0.05` — known validation gap |
| F7 | `" 5 "`, `"0"` | Reject whitespace | Prints `Total: INR 0.05` — known validation gap |
| F8 | `"0000005"`, `"0"` | Reject over-length A | Prints `Total: INR 0.05` — known validation gap |
| F9 | `"1"`, `"2"`, extra field `"3"` in a finite request | Reject unexpected third field | Reads two lines, prints `Total: INR 0.03` — no request-shape enforcement |
| F10 | `"-1"`, `"0"` | Reject negative A | Prints `Total: INR -1.99` — known domain and display gap |
| F11 | `"12"`, `""` | Reject empty B; no total | `ValueError`; no successful total |
| F12 | `"000005"`, `"0"` | Accept valid leading zeros | Prints `Total: INR 0.05` |

F10 demonstrates why the nonnegative precondition matters: floor division of -1 by 100 is -1, and the corresponding remainder is 99. Concatenating these components is not a correct signed-money display. Do not extend this formatting rule to negative totals; signed-money formatting requires a different explicit design.

When a preview behaves as predicted but violates the full contract, record **preview observation matches prediction; full requirement not implemented**. Do not mark the full requirement passed. Exception cases are not evidence of friendly error reporting either.

### 8.4 Guided deliverables and acceptance

Produce an IPO table, written input/output contract, pseudocode, one complete valid trace, a separate empty and malformed trace, and a record of your normal, boundary and failure-case results. Include the Python version, environment, actual outputs and comparison to the prewritten expectations. The calculation exercise passes when all eight valid cases produce the expected total and text, and you explain each known preview gap. A fully validated CLI is not required in this lesson; its contract is a design deliverable, not a claim of implementation.

If you encounter an unexpected result, isolate the first incorrect intermediate value. Retest the failing case after any repair, then rerun earlier cases to ensure the repair did not break correct behavior.

## 9. Debugging through responsibility boundaries

### 9.1 A repeatable investigation method

When a result is wrong, ask in order:

1. Did the program receive the intended fields, in the agreed order and representation?
2. Were the fields interpreted as the intended types and checked against their permitted units and ranges?
3. Did the calculation use the correct values and operator?
4. Did formatting preserve the calculation's meaning?
5. Did presentation deliver the correct result to the intended consumer?

Use a minimal reproducible input and inspect intermediate values. Avoid adding unrelated fixes or changing several assumptions at once. Remove diagnostic output when it violates the final output contract.

### 9.2 Fault example — correct calculation, incorrect presentation

```python
price_a_paise = 1000
price_b_paise = 5
total_paise = price_a_paise + price_b_paise
whole_rupees = total_paise // 100
remaining_paise = total_paise % 100
print(f"Total: INR {whole_rupees}.{remaining_paise}")
```

Predict the result before executing. The actual text is `Total: INR 10.5`, which does not match the required `Total: INR 10.05`. The arithmetic is correct; presentation loses the leading zero. Repair only the format specification to `:02d`, then run cases B1, B3, B4 and N2. A test using only INR 12.57 would not expose this problem because the remainder already contains two digits.

### 9.3 Common mistakes

| Mistake | Consequence | Corrective reasoning |
|---|---|---|
| Add raw strings instead of integers | Concatenation rather than addition | Identify the calculation boundary and interpret text first. |
| Add a rupee value to a paise value | Numerically plausible but wrong amount | Require one agreed unit before arithmetic. |
| Treat missing or empty input as zero | Hides missing data | Specify and enforce requiredness. |
| Assume `int()` implements business validation | Out-of-range and unexpected representations can pass | Separate conversion from validation. |
| Format the total before subsequent numeric calculations | Downstream code may manipulate text instead of a number | Preserve the numeric result and format at the presentation boundary. |
| Assume every error is a syntax error | Misdiagnoses valid code that fails at runtime or violates requirements | Distinguish syntax, runtime exceptions and logical defects. |
| Change expected results after seeing the program output | Produces misleading evidence | Derive test expectations from the contract first. |
| Print raw sensitive input in debug messages | Can disclose data | Use synthetic inputs; minimize and redact evidence. |

## 10. Engineering applications and trade-offs

### 10.1 Separate computation from the interface

In the two-price example, the first script uses fixed inputs while the second reads terminal text. The calculation itself does not need to know where the values came from. Later, a reusable function can accept two already-validated price integers and return their sum. The CLI can acquire and validate text, call the calculation and present a formatted result. An API endpoint can perform a similar job with request fields and return machine-readable data. Neither interface should silently change the rule.

```text
CLI input adapter ----\
                        > validated integers --> shared addition --> numeric total --> CLI display
API input adapter ----/                                            \--> API response
```

This is a conceptual design, not a deployed architecture. Reusable computation and adapter design are taught more fully in later function and backend modules. An API may require different validation at its own boundary, but the shared business rule must have a stable contract. A separate function alone does not guarantee purity or safety: it could still read global state or perform other effects. The goal is explicit dependencies and testable behavior.

For a tiny program, separating everything into many classes would add unnecessary complexity. Start with clearly named stages in a readable script, then extract reusable pieces when the curriculum introduces functions and the need for reuse is established. This is a balance between simplicity and maintainability.

### 10.2 Industry transfer examples

| Domain | Input | Processing | Output / failure concern |
|---|---|---|---|
| Software engineering | Quantity, unit price | Calculate subtotal | Integer amount; reject invalid quantity. |
| Data engineering | Synthetic order records | Parse, validate, standardize units | Valid records and rejected-record information; avoid silently dropping bad rows. |
| Backend engineering | API request fields | Validate contract and apply business rule | Structured response; distinguish error from success. |
| DevOps / SRE | Synthetic request and error counts | Compute error rate for a defined interval | Metric and units; zero requests requires a defined outcome. |
| ML engineering | Raw feature values | Apply the agreed transformation | Features of expected type and shape; prevent unit mismatch between training and serving. |
| MLOps | Model predictions and labeled examples | Calculate an agreed evaluation metric | Metric and evidence; missing labels affect validity. |
| Generative AI | Synthetic prompt and bounded configuration | Invoke a model and check response shape | Text or structured response; distinguish model output from verified truth. |
| Agentic AI | A task request and authorized context | Select and execute a permitted step | Result or explicit failure; validate any action and authority before execution. |
| AI infrastructure | Token usage and price-per-million-token data | Apply pricing rules with consistent units | Estimated cost; missing provider or price information must not become zero. |

These are conceptual examples for recognizing boundaries. They do not require calling a model, deploying infrastructure, calculating an advanced metric or accessing a real service. Those skills have their own later curriculum owners.

### 10.3 Resources, safety and reliability

For the fixed two-price example, the number of arithmetic operations does not increase with the number of records because exactly two prices are permitted. With the stated bounded integer sizes, the example has constant-sized computational work and a small bounded working set; waiting for input or writing output is a separate concern. Python integers are not fixed-width machine integers, so do not generalize constant-cost arithmetic to arbitrary-size values. A parser that accepts unrestricted strings may consume resources before it can reject them. Production designs enforce reasonable input and request size limits and handle failure paths. Formal complexity analysis is deferred to Module 05 and the DSA discipline.

Do not evaluate untrusted text as Python code. Do not run the preview with huge inputs, actual financial data, passwords, API keys or personal information. No network, filesystem write, privilege escalation or cloud spending is needed. If a future service exposes this rule externally, its authorization and privacy policies must be enforced separately from data validation.

## 11. Independent exercises — attempt before requesting solutions

For each exercise, first write the problem statement, input/output contract, IPO table, expected results and failure policy on paper. Then implement the valid-input calculation with basic assignments, arithmetic and printing. If the full contract needs control flow or exception handling not yet taught, express those checks in pseudocode and mark them as not implemented. Do not copy the two-price program and claim independent mastery. Use the hints only after attempting the design.

### Exercise A — Inventory packaging (beginner)

**Purpose:** Separate numeric transformation from formatting in a non-monetary problem.  
**Problem:** A warehouse receives a count of individual items and a pack capacity. Determine how many complete packs can be made and how many individual items remain.  
**Inputs:** Two validated integers: item count 0–10,000, pack capacity 1–100.  
**Output:** `Full packs: X; remaining items: Y`, with nonnegative integer values.  
**Constraints:** No fractional items; capacity zero is invalid, not a special answer. Required fields must not be missing.  
**Concepts:** IPO, units, integer quotient and remainder, output formatting.

| Input (items, capacity) | Expected result |
|---|---|
| 23, 5 | `Full packs: 4; remaining items: 3` |
| 0, 5 | `Full packs: 0; remaining items: 0` |
| 5, 5 | `Full packs: 1; remaining items: 0` |
| 5, 0 | Reject; no successful output |
| absent, 5 | Reject; no successful output |

**Tasks:** Write the transformation steps; draw a flow from validated numeric inputs to a pair of results and then text; trace 23 and 5; implement and run the three valid examples; choose an additional boundary case before running. Explain how a missing field differs from a zero count.

**Hints:** (1) Think in groups of the capacity. (2) The quotient counts completed groups and the remainder counts leftover items. (3) Check the reconstruction relationship using the original inputs.

**Acceptance:** All valid outputs match the prewritten expectations, the remainder is less than the capacity, the item count can be reconstructed, and the invalid scenarios are explicitly rejected in the paper design. Save your trace, implementation, test record and one self-generated case. The computation uses a fixed number of operations for bounded integers; no external data or packages are needed.

### Exercise B — Synthetic inference batch cost (beginner to foundational)

**Purpose:** Transfer IPO and units to an AI engineering context without using an actual model.  
**Problem:** A simulated inference service charges a fixed whole number of paise per completed request. Calculate the total in paise and display it as a whole-number amount with its unit.  
**Inputs:** Completed requests (integer 0–10,000) and paise per request (integer 0–100).  
**Output:** `Estimated cost: N paise`.  
**Constraints:** This is a synthetic fixed-rate exercise, not real provider billing; no tokens, discounts, taxes, retries or API usage. Zero requests and zero rate are allowed; missing values are not.

| Requests, rate | Expected result |
|---|---|
| 30, 4 | `Estimated cost: 120 paise` |
| 0, 4 | `Estimated cost: 0 paise` |
| 10000, 100 | `Estimated cost: 1000000 paise` |
| -1, 4 | Reject; no successful output |
| 30, missing | Reject; no successful output |

**Tasks:** Design the IPO model, label units of the operands and result, dry-run the ordinary case, implement the valid-input calculation, and run each valid case. Then specify a change to the output interface so a future consumer receives the numeric total instead of the display text. Preserve the underlying rule. Add one case with a malformed text field to the paper contract.

**Hints:** (1) A count multiplied by a cost per request produces cost. (2) Keep the numeric value separate from its presentation. (3) Test the zero-rate case as well as the zero-count case.

**Acceptance:** The calculation, formatting and failure design satisfy the stated contract; the learner independently explains why units combine correctly, demonstrates an additional case and identifies at least one scope limitation. Keep synthetic values and report only observed results as executed evidence. The calculation needs a fixed number of arithmetic operations for the bounded inputs.

### Exercise C — Refactor a faulty responsibility description (independent design)

A fictional inventory tool receives a string quantity, prints it immediately, then treats the printed message as a numeric input to a calculation. It also replaces absent quantities with zero without telling the user.

**Task:** Identify at least three design defects. Propose an IPO diagram, a numeric contract, a presentation contract and a missing-input policy. Choose a normal, a zero, an empty and a missing case. Write expected outcomes before attempting an implementation of the valid computation. Describe which checks cannot yet be implemented with your current knowledge.

**Acceptance:** Your design separates acquisition, interpretation, calculation and presentation; distinguishes zero from missing; identifies the output consumer; and makes no claim of executing unimplemented validation. Defend your choices without AI or a reference solution. No real data, network calls or additional project directories are required.

## 12. Knowledge assessment and mastery verification

### 12.1 Explain without the lesson open

1. What are the three parts of IPO? Why is the model an abstraction rather than a complete picture of program execution?
2. How does a raw text input differ from the numeric input to a calculation?
3. Why can two integer values be incompatible for addition even though their Python types match?
4. What belongs in an input contract and an output contract?
5. Why are zero, empty text, missing input and malformed text distinct cases?
6. Can `int()` succeed for a value that the business contract rejects? Explain a case other than the guided example.
7. Why should monetary calculations in this exercise stay in integer paise until presentation?
8. Why can correct arithmetic still produce incorrect display text?
9. What must change when replacing a CLI with an API, and what should remain unchanged?
10. How would you test a program without deriving the expected answer from that same program?
11. Why are assertions not a substitute for validating untrusted input?
12. What additional requirement is needed to claim that the two-line console preview enforces the complete request contract?

Do not proceed solely because you can recall definitions. Explain each answer using an example you have not copied from the guided section.

### 12.2 Practical evidence record

Use your existing learning notes or a private practice record. Leave unknown fields pending rather than inventing results.

| Evidence field | Learner record |
|---|---|
| Lesson / attempt date | |
| Interpreter version and OS | |
| Practice script identifier or revision | |
| Input/output contract and assumptions | |
| Pseudocode and dry-run location | |
| Case ID, exact input and expected result (before run) | |
| Observed output, error category and comparison | |
| Guided / independent / simulated / executed | |
| Defect, root cause, repair and retest | |
| Known limitations or not-yet-implemented checks | |
| AI assistance used, if any, and what was independently verified | |
| Independent variation and explanation | |

A passing test of the valid calculation is not proof that all external inputs are validated. A paper simulation is not a runtime observation. Keep these distinctions in your record. If an AI-generated solution is used for additional practice after your independent attempt, compare it with the contract and protected expected results, verify actual behavior, and explain or repair it yourself. Do not remove tests just to obtain a pass.

### 12.3 Lesson readiness gate

Use three states for each objective: **not demonstrated**, **guided only**, or **independently demonstrated**. The following is a lesson-level readiness checklist, not a replacement for the module's formal completion gate.

| Competency | Evidence required |
|---|---|
| IPO and boundaries | Explain an original example with distinct input, process and output. |
| Contracts and units | Write a contract identifying type, unit, range, requiredness and failure outcome. |
| Data transformation | Trace the two-price calculation, including its formatted output. |
| Failure reasoning | Separately identify empty, missing, malformed and semantically invalid input; explain the preview limitations. |
| Correctness and debugging | Verify normal and boundary outputs against independently written expectations; reproduce and diagnose a display defect. |
| Independent implementation | Complete at least one new valid-input exercise without copying or AI; explain every line and modify one assumption independently. |
| Evidence integrity and safety | Record actual observations accurately; do not use real sensitive data or claim unimplemented validation. |

All seven competencies should be independently demonstrated before claiming lesson mastery. If interpreter access is unavailable, paper design may be ready but the practical execution requirement remains pending. If a competency is weak, revisit its relevant section, solve a new variation, and retest rather than repeating a memorized answer. Do not compensate for a missing correctness or safety competency with a high score elsewhere.

## 13. Summary and learning handoff

The IPO model organizes a task into data received, transformations performed, and results delivered. The most important engineering habit is to define what those boundaries mean before writing code: types, units, permitted values, missing-data behavior, expected results and failure outcomes. Parsing is not the same as validation, numerical computation is not the same as presentation, and an executed program is not automatically correct.

In the two-price example you separated terminal text from integer paise, calculated an exact sum, and formatted it in rupees. You traced normal and invalid cases, recognized the limitations of a valid-input preview, and practised verifying a calculation independently of the interface.

The next scheduled lesson is [Sequence, Selection, Iteration, and Abstraction](04-sequence-selection-iteration-and-abstraction.md). It explains the control structures that will later allow the paper validation design to become executable. The later problem decomposition and correctness lessons deepen contract design, while Module 02 owns detailed console I/O, types, conversion and formatting; Module 03 owns executable conditional and iterative logic; Module 04 owns reusable functions and interfaces. Error handling and production integration belong to subsequent curriculum modules. The current lesson prepares the design habits needed for the Module 01 business-rule tracing project and the later personal expense ledger CLI. Do not attempt the full stage-level repository until its prerequisites are met.
