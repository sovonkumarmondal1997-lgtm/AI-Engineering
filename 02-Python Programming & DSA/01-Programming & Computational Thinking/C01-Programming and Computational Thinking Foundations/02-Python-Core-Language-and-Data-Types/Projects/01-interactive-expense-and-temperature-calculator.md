# Module 02 Project — Interactive Expense and Temperature Calculator

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Folder:** `Projects/`  
**Project type:** Foundational, independent module-level practical project  
**Suggested effort:** 4–6 hours, including testing and independent review

## 1. Project overview and problem statement

Build a local interactive Python console calculator that performs two independent tasks in one bounded run:

1. Add two expense amounts expressed in Indian rupees (INR) and display their exact total to two decimal places.
2. Convert one Celsius temperature to Fahrenheit and a separate Fahrenheit temperature to Celsius, displaying each result with its unit.

A user should not need to edit source code to supply new valid values. The calculator must keep money separate from temperature, represent each using an appropriate numeric type, and produce results that can be independently checked. This is a small program, not an accounting system, exchange-rate converter, scientific instrument, or production service.

The project is an opportunity to apply the core language knowledge from the 23 technical lessons rather than copy a complete reference implementation. The calculations and expected test results are specified so that correctness can be verified; the executable implementation is your responsibility.

### 1.1 Why this project matters

Many larger systems begin with a boundary where untyped input becomes typed data. A billing service must not silently lose a currency unit, and a monitoring pipeline must not silently confuse temperature scales. The same input–process–output discipline applies to configuration parsers, machine-learning feature preparation, data engineering and AI infrastructure metering. Here the inputs are synthetic, the operations are deterministic, and the program is sufficiently small that every calculation can be traced by hand.

### 1.2 Objectives and deliverable boundary

By completing the project independently, demonstrate that you can:

- Run a Python script in a known interpreter and distinguish source code, runtime values and console text.
- Read strings from standard input, convert them deliberately, store typed values and produce labeled output.
- Choose exact monetary arithmetic and approximate temperature arithmetic for defensible reasons.
- Apply arithmetic precedence, negative values, rounding, formatting and units correctly.
- Separate valid zero from missing or invalid input, and distinguish supported input from future validation requirements.
- Derive expected results before execution, test normal and boundary cases, and record actual results and defects.
- Explain and modify your own code without depending on AI assistance.

No database, GUI, web API, external package, machine-learning model, persistence layer, elaborate class hierarchy or deployment infrastructure is required. Do not confuse this brief with a stage-level project repository.

## 2. Prerequisites and curriculum alignment

Complete Module 01's input–process–output, expressions, requirements, trace and test-case work and all 23 technical lessons of Module 02 before independently implementing the capstone. Use the following map to locate specific knowledge and remediate gaps. The **direct** topics are needed in the minimal program; **transfer** topics are applied in short design or evidence exercises rather than forcing unnecessary features into the calculator.

| File | Relevant capability | Application / evidence |
|---|---|---|
| 01 — Python files, interpreter, REPL and indentation | Execute a script | Direct: record interpreter and invocation |
| 02 — Comments, naming, keywords and syntax errors | Readable source | Direct: descriptive identifiers and diagnose syntax errors |
| 03 — Variables, basic types and `None` | Typed values | Direct: distinguish input strings, numeric values and absence |
| 04 — Input, print and console formatting | Console interface | Direct: four prompts and three labeled outputs |
| 05 — Integer, float, complex, bool and numeric representations | Representation selection | Direct: choose money and temperature representations; reject unsuitable choices in explanation |
| 06 — Operators and precedence | Correct expressions | Direct: parentheses in Fahrenheit conversion |
| 07 — Floating-point precision, rounding and `isclose` | Approximate comparison | Direct: use a tolerance in temperature evidence |
| 08 — Decimal, fractions and choosing numeric types | Exact money | Direct: `Decimal` from text or integer minor units |
| 09 — Strings, indexing, slicing and formatting | Output precision | Direct: format to two places |
| 10 — String methods, split, join, strip and search | Input normalization | Direct: strip external whitespace; transfer: inspect token grammar |
| 11 — Lists, mutation, copying and aliasing | Collection ownership | Transfer: explain whether a list of expense observations needs a copy |
| 12 — List methods, nested lists and shallow/deep copy basics | Nested data | Transfer: predict whether a copied test-record list shares nested records |
| 13 — Tuples and unpacking | Fixed-size data | Transfer: represent a four-input test fixture as a tuple |
| 14 — Tuple methods, starred unpacking and swap | Fixed-position reasoning | Transfer: explain the effect of swapping the two temperature inputs |
| 15 — Dictionaries and lookups | Labeled records | Transfer: design a named input fixture with explicit units |
| 16 — Dictionary methods and missing keys | Lookup policy | Transfer: explain missing key versus default zero in a fixture |
| 17 — Sets and unique values | Distinctness | Transfer: identify why repeated expenses must not be deduplicated |
| 18 — Set operations, frozenset and membership | Required fields | Transfer: compare required fixture fields with present fields on paper |
| 19 — Type conversion and truthiness | Parse text correctly | Direct: conversion and preservation of valid zeros |
| 20 — Mutability and immutability | State ownership | Transfer: keep test inputs and expected results unchanged |
| 21 — Object identity, equality and hashability | Correct comparison | Transfer: numeric equality versus identity; do not compare money using `is` |
| 22 — Built-ins | Summaries and type reasoning | Direct: addition or `sum`, `abs` for error reasoning, format and inspect types |
| 23 — None, sentinels and missing versus empty values | Missing data | Direct: do not substitute missing amounts with zero; transfer: omitted versus explicit null |

### 2.1 Readiness diagnostic (before coding)

On paper, predict the type returned by `input()`, explain why `"125" + "250"` is not numeric addition, and compare `float("0.1")` with `Decimal("0.1")`. Explain why `0` is not missing and why `32 - 32 * 5 / 9` is not the correct inverse conversion. Identify the difference between formatting a value and changing the value used in a calculation.

If you cannot explain these, return to the relevant lessons, reproduce a small example, and repeat with different values. Record a new prediction before running it. Readiness is evidence-based, not the number of hours spent reading.

### 2.2 Downstream boundaries

Module 03 owns detailed control flow and iteration; Module 04 owns functions and scope; the category roadmap assigns comprehensive exception handling to M06 — `06-Exceptions-Validation-and-Resource-Management/` in `C02-Practical Python and Data Processing`. The minimal implementation here uses sequential statements, fixed-size inputs and documented valid-input preconditions. A simple guard can be attempted if you already understand it, but menu loops, custom exceptions, reusable function libraries and full recovery are not prerequisites. If malformed input cannot be safely validated with your current knowledge, document it as unsupported and revisit it after the relevant lesson. Do not disguise unsupported input as successfully processed data.

## 3. Scope, requirements and constraints

### 3.1 Functional requirements

| ID | Requirement | Observable success condition |
|---|---|---|
| F01 | Start a local console script | A user invokes it with the selected Python interpreter |
| F02 | Collect two expense amounts in INR | Two distinct, clearly labeled input prompts; text is not concatenated |
| F03 | Calculate an exact total | Each supported amount contributes once, including repeated values and zero |
| F04 | Collect an independent Celsius input and Fahrenheit input | Each prompt identifies its scale; no accidental reuse of the other input |
| F05 | Convert Celsius to Fahrenheit | Correct scale factor and offset |
| F06 | Convert Fahrenheit to Celsius | Subtraction of 32 occurs before scaling |
| F07 | Display results with units | Three labeled lines; money and temperatures to two decimal places |
| F08 | Declare supported inputs and failure policy | Malformed/unsupported input is either explicitly rejected by an optional guard or documented unsupported at this stage; no claim of correctness outside the contract |
| F09 | Preserve valid zeros | Zero amounts and zero temperatures are processed as data |
| F10 | Stop after one calculation session | No indefinite loop, external service or unintended persistent state |

### 3.2 Non-functional requirements

- **Correctness:** exact money arithmetic for the bounded valid domain; temperatures checked by a stated tolerance before presentation rounding.
- **Clarity:** names identify concepts and units, e.g. `expense_a`, `celsius_input`; no single-letter names except explanatory formulas. Avoid shadowing built-ins such as `sum`, `input`, `type`, `min` and `max`.
- **Reproducibility:** record the Python version, OS, invocation, input sequence, output and independently predicted expected result.
- **Safety:** synthetic values only; no evaluation of input as code, unnecessary packages, network requests or real financial data.
- **Usability:** plain-text prompts, explicit units, predictable line order and no reliance on color, emoji or terminal graphics.
- **Bounded work:** one run, four input values; no file-writing behavior in the calculator. A normal local run should require negligible compute; do not impose a hardware-specific latency gate.

### 3.3 Design decisions and scope limits

The following contract fixes choices that would otherwise be ambiguous. It is deliberately narrow for a first module project.

- Currency: INR only; no refunds, exchange rates, tax, discounts, interest or currency mixing.
- Expense count: exactly two. No deduplication, quantity multiplication or variable-size transaction list.
- Temperature: two separate conversions, not an automatic round trip using a rounded display value.
- Monetary representation: either decimal arithmetic from input strings (recommended baseline) or exact integer paise. Pick one and document it; never convert money through `float`.
- Temperature representation: `float` for the two bounded input values. Complex numbers, NaN and infinity are not supported.
- No automatic default for a blank input or failed conversion. An absent measurement does not mean a measurement of zero.

## 4. Environment and working arrangement

### 4.1 Technology stack

Use Python 3.12 as the instructional baseline, with the standard library only. A compatible interpreter may be used for practice if its actual version is recorded; that does not verify Python 3.12 runtime compatibility. Use a local terminal and text editor. The `decimal` module provides exact decimal representations, and `math.isclose` is useful in independent numeric verification. Neither requires package installation.

Run from your own scratch directory with write access, not a system directory or an unrelated project. Before creating files, check the location and ensure the filename does not already contain work you need. No admin privilege is necessary. The project requires no secrets, API keys, accounts, internet or paid services. A Python environment already available on your computer is sufficient.

```text
python --version
python calculator.py
```

On systems where `python` is not the configured command, use the verified `python3` or Windows `py -3.12` launcher instead; do not assume every machine has all launchers. For example, on Windows, `py -3.12 --version` and `py -3.12 calculator.py` select a registered 3.12 interpreter if installed. Use one interpreter consistently. If no interpreter is available, complete paper traces first and mark execution evidence pending.

### 4.2 Original curriculum location versus learner workspace

The original curriculum has this project **specification** and its project index under `Projects/`; it does not define a separate executable project repository here.

```text
02-Python-Core-Language-and-Data-Types/
└── Projects/
    ├── 01-interactive-expense-and-temperature-calculator.md
    └── README.md
```

For independent work, create a small local scratch folder (example, not a modification to the curriculum tree):

```text
expense-temperature-practice/
├── calculator.py             # your independently written script
└── evidence.md               # predictions, actual outputs, review and variation
```

You may use paper or a separate scratch test script for verification. Do not add mandatory repository folders, CI, dependency manifests or extra original curriculum files. The existing project index and completion gate are separate scheduled documents, not part of this specification.

## 5. Input, data and output contracts

### 5.1 Input order and syntax

The program consumes exactly four lines of input, in this order. Prompt wording may vary, but the order and units must be clear. External leading/trailing whitespace may be stripped. All lexical rules below apply after stripping. ASCII digits mean the characters `0` through `9`, not arbitrary Unicode numeral characters.

| Position | Meaning | Supported text | Supported numeric range (inclusive) |
|---:|---|---|---|
| 1 | First expense, INR | 1–6 ASCII digits, optionally a decimal point followed by 1–2 digits; no sign | 0 to 999999.99 |
| 2 | Second expense, INR | Same grammar as first expense | 0 to 999999.99 |
| 3 | Temperature in Celsius | Optional `+` or `-`, 1–4 ASCII digits, optionally a decimal point followed by 1–3 digits | -273.15 to 1000 |
| 4 | Temperature in Fahrenheit | Same grammar as Celsius input | -459.67 to 1832 |

Leading zeros are allowed within the digit limit. For example, `000125.5`, `0`, `-40`, `+10.25` and ` 12.50 ` are supported when used in the appropriate field. The numeric ranges are educational limits, not claims about the maximum temperatures possible in nature. The lower temperature limits reflect absolute zero on the respective scales. A temperature token such as `-0` is valid; a money token `-0` is outside the unsigned grammar even though its numerical value equals zero.

The baseline precondition also limits each raw input line to at most 32 characters before stripping; use short synthetic test data. This is a usage constraint, **not** an assertion that a simple `input()` call prevents a long line from being read. Robust limits at ingestion belong to later work.

The following are outside the contract: empty lines, missing lines, letters, separators such as commas, currency symbols, exponent notation, underscore separators, non-ASCII numerals, more decimal places than allowed, negative expenses, out-of-range temperatures, `NaN`, `inf` and arbitrary expressions. Merely being accepted by `float` or `Decimal` does not make a token supported.

### 5.2 Internal representation

| Concept | Expected Python representation | Invariant |
|---|---|---|
| Raw input | `str` | Retained as evidence if needed; no execution as code |
| Expense amount | `Decimal` from text, or integer paise | Nonnegative and exact to the paise |
| Expense total | Same monetary representation | Exact sum of two amounts; at most INR 1999999.98 |
| Celsius/Fahrenheit inputs | `float` | Finite, within supported domain |
| Temperature outputs | `float` | Unrounded intermediate result used for numerical verification |
| Displayed result | `str` | Unit label, two digits after decimal point |
| Missing input | No valid value; abort or unsupported case | Never automatically become numeric zero |

In the Decimal approach, a fresh Python process with the normal default decimal context (precision 28) has ample precision for this project's bounded additions. Do not change global decimal context settings. If working in a reused interpreter with a modified context, use a fresh script process or explicitly verify adequate precision first. Do not construct `Decimal` from an already approximated float. In the integer approach, parse the whole and fractional portions of the original text directly into paise; an amount such as `12.5` means 1,250 paise, not 1,205. You must not divide by 100 using binary float merely to display the integer amount: render its whole-rupee quotient and zero-padded remainder.

### 5.3 Output contract

After collecting all four supported inputs, display three result lines in this order. Use ASCII unit labels so the example works in an ordinary terminal:

```text
Total expense (INR): 375.00
Celsius to Fahrenheit (F): 32.00
Fahrenheit to Celsius (C): 100.00
```

These lines correspond to inputs `125`, `250`, `0`, `212`. Exact numeric monetary output uses two places and no grouping separator. The temperature output uses ordinary fixed-point formatting to two places. No rounding of the intermediate value is required before formatting. Negative zero (`-0.00`) is acceptable for a temperature that rounds to zero; optionally normalize it with a documented policy. Do not lose a negative sign for a nonzero displayed temperature. Prompts are not part of the three result lines.

Other valid results differ with input. The fixture table later in the brief supplies expected values. During development, inspect the raw converted temperatures separately before display formatting. A displayed two-decimal string alone cannot demonstrate that an unrounded intermediate value meets a tighter numerical tolerance.

## 6. Mathematical model and numerical reasoning

### 6.1 Expense calculation

Let A and B be the two nonnegative monetary values in rupees. The total is

`T = A + B`.

Addition of two bounded decimal amounts with at most two fractional digits is exact using integer paise or sufficient-precision decimal arithmetic. In the paise representation, if A is 125 rupees and B is 250 rupees, A becomes 12,500 paise, B becomes 25,000 paise, and the total is 37,500 paise = INR 375.00. For `0.10 + 0.20`, the expected total is exactly INR 0.30. The maximum supported total is `999999.99 + 999999.99 = 1999999.98`.

Do not sum textual input before converting. Do not round each amount to fit a contract that already limits input to two decimal places; out-of-contract values are not valid money inputs here. In later billing systems, rounding, refunds and tax require explicit policies, which are not part of this task.

### 6.2 Temperature conversions

Celsius and Fahrenheit scales have different zero points and degree intervals. One Celsius degree of change equals 9/5 Fahrenheit degrees of change. Freezing at 0 C corresponds to 32 F. Therefore:

- Fahrenheit from Celsius: `F = C × (9/5) + 32`.
- Celsius from Fahrenheit: `C = (F − 32) × (5/9)`.

The inverse follows by subtracting 32 from both sides of the first equation and multiplying by 5/9. In Python arithmetic, use `/` for true division and explicit parentheses around the difference in the inverse. Do not use `//` for a fractional scale factor. Do not use `^` for exponentiation; no power operation is needed.

Worked calculations (mathematical values, not execution evidence):

| Input | Mathematical evaluation | Expected display |
|---|---|---|
| 0 C | `0 × 9/5 + 32 = 32` | `32.00 F` |
| 100 C | `100 × 9/5 + 32 = 212` | `212.00 F` |
| -40 C | `-40 × 9/5 + 32 = -40` | `-40.00 F` |
| 68 F | `(68 − 32) × 5/9 = 20` | `20.00 C` |
| 33 F | `(33 − 32) × 5/9 = 5/9` | `0.56 C` |
| 32 F | `(32 − 32) × 5/9 = 0` | `0.00 C` |
| -273.15 C | `-273.15 × 9/5 + 32 = -459.67` | `-459.67 F` |
| -459.67 F | `(-459.67 − 32) × 5/9 = -273.15` | `-273.15 C` |

An absolute temperature and a temperature difference are not interchangeable. The `+32` offset applies to the conversion of a Celsius temperature reading; a change of 10 C corresponds to a change of 18 F, not 50 F. This project converts readings, not intervals.

### 6.3 Accuracy and presentation are different

Binary floating-point numbers approximate many decimal fractions. The conversion formulas are mathematically exact, but evaluating them with floats can produce small representation errors. Do not compare arbitrary temperature results with exact equality as a universal test. For this small bounded domain, use the educational tolerance `rel_tol=1e-12, abs_tol=1e-9` with `math.isclose(actual, expected, ...)` on finite unrounded values. The positive absolute tolerance matters near zero. These thresholds are not a measurement-device accuracy claim.

Display temperatures with fixed-point two-decimal formatting; a formatted string is not the internal numeric value. Avoid rounding intermediates, especially if you later reuse them. A mathematical decimal midpoint can be represented slightly above or below the true midpoint in binary float; do not claim every two-place formatted result follows exact decimal half-even rounding. The mandatory displayed-temperature fixtures avoid ambiguous midpoint cases except for the explicitly designated V13 and V14 representation investigations. If you experiment with midpoint inputs, compare the actual float formatting and document the representation effect instead of changing expected results post hoc.

### 6.4 Isolated guided concept checks (not the project solution)

Predict each assertion before running the small examples. Run them in a separate REPL session or scratch file. These demonstrate individual mechanisms, not the four-input program.

```python
from decimal import Decimal

left = Decimal("0.10")
right = Decimal("0.20")
assert left + right == Decimal("0.30")
assert f"{left + right:.2f}" == "0.30"
```

```python
from math import isclose

assert isclose(0.1 + 0.2, 0.3, rel_tol=1e-12, abs_tol=1e-9)
assert not isclose(0.01, 0.0, rel_tol=1e-12, abs_tol=1e-9)
```

```python
raw_text = "  0  "
number = int(raw_text.strip())
assert number == 0
assert number is not None
assert not bool(number)
```

```python
value = 5 / 9
assert f"{value:.2f}" == "0.56"
assert value != 0.56
```

Use these checks to explain why money and temperature have different verification rules. Do not paste the assertions into the interactive program as a substitute for actual input processing. Assertions are useful learning checks but are not an input-validation strategy.

## 7. Program design and component responsibilities

Keep the first implementation as one small sequential script. Think in conceptual components, not mandatory Python classes, modules or functions.

| Logical component | Responsibility | Does not do |
|---|---|---|
| Console boundary | Prompt in order and read four text inputs | Infer missing values or execute text |
| Representation conversion | Convert supported expense strings and temperature strings | Mix money and temperature types |
| Expense calculation | Add two exact amounts | Deduplicate, convert currency or round invalid input |
| Temperature calculation | Apply both independent affine formulas | Convert differences or chain rounded values |
| Presentation | Format and label the three results | Reuse formatted values as numeric operands |
| Verification | Check fixtures, traces, invariants and observed outputs | Manufacture evidence of passing tests |

### 7.1 Input–process–output and control-flow sketch

```text
START
  |
  v
Read four labeled inputs
  |
  v
Supported-input precondition
  |                   \
  | valid              \ unsupported: see failure policy
  v                     v
Convert representations  Stop / document unsupported case
  |
  +--> exact expense total
  +--> Celsius reading to Fahrenheit
  +--> Fahrenheit reading to Celsius
  |
  v
Format three results, with units
  |
  v
END
```

The precondition is a specification boundary; it is not a claim that the baseline script implements a validation branch. If you choose the guarded extension, implement the explicit validation path and test it. If not, the valid-input path is the supported implementation and the unsupported branch is an external documented precondition.

### 7.2 Design worksheet (complete independently before coding)

Write pseudocode for each conceptual component, then combine it into an ordered sequence. Fill in this worksheet in your evidence notes rather than copying a full implementation.

| Question | Your design response |
|---|---|
| What four names will identify the input text and its units? | |
| Which exact monetary representation will you use and why? | |
| How will you turn each text token into the required representation? | |
| What mathematical expression corresponds to each output? | |
| How will you avoid converting the expense total to float? | |
| How will you separate intermediate temperature values from display text? | |
| What must be true before the result is computed? | |
| What should happen when the precondition is violated? | |
| How will you verify each output without using the same implementation as the oracle? | |

### 7.3 Correctness argument and trace

Preconditions: four supported tokens, correct order and adequate arithmetic representation. The expense sum uses each input exactly once, and both inputs use the same unit; therefore the sum is exact under the chosen bounded representation. Each temperature formula uses its own independent input and the correct scale and offset; therefore the mathematical result corresponds to the requested target scale. Floating-point evaluation introduces bounded approximation for the tested cases, which the explicit tolerance checks. Formatting affects presentation only. The program then terminates after one session.

Trace this sample by hand before writing the program:

| Stage | Expense A | Expense B | C input | F input | Derived state |
|---|---|---|---|---|---|
| Raw text | `"125"` | `"250"` | `"0"` | `"212"` | Four input strings |
| Parsed values (decimal approach) | `Decimal("125")` | `Decimal("250")` | `0.0` | `212.0` | Two decimals and two floats |
| Arithmetic | 125 | 250 | 0 | 212 | Total 375; F result 32; C result 100 |
| Presentation | — | — | — | — | 375.00 INR; 32.00 F; 100.00 C |

Recreate the trace independently with repeated expenses and a negative temperature. If you use integer paise, record the corresponding integer intermediates instead. No loop invariant is necessary for the fixed-size sequential baseline; if you add a bounded loop later, write its invariant and termination condition in the relevant later module.

## 8. Implementation milestones

The following guidance deliberately stops short of providing the complete script. Finish and test one responsibility before integrating the next. Record a prediction and an actual observation for every milestone.

| Milestone | Task | Evidence to collect |
|---:|---|---|
| 0 | Verify interpreter and scratch folder | Version, OS, run command, path checked |
| 1 | Read four inputs and identify their raw types | A synthetic run with the four labels and types noted; remove unnecessary debug output afterward |
| 2 | Convert two supported expense inputs | Confirm chosen exact representation, including zero and a one-digit fraction |
| 3 | Implement expense total | Hand-check repeated values, `0.10` plus `0.20`, and maximum inputs |
| 4 | Implement Celsius-to-Fahrenheit computation | Predict freezing, negative and upper-bound cases |
| 5 | Implement Fahrenheit-to-Celsius computation | Predict boiling, near-zero and a non-integer result; review parentheses |
| 6 | Integrate all three calculations | Confirm the two temperatures remain independent; no cross-unit operations |
| 7 | Format and label outputs | Compare the three result lines against the output contract |
| 8 | Execute fixtures and document invalid-input boundary | Record actual values and failure behavior; resolve valid-domain defects |
| 9 | Independent change and review | Fresh variation, explanation, defect detection and corrected rerun |

### 8.1 Gradual hints (only after your own attempt)

- First inspect a raw string, then consider the type needed for arithmetic. Separate the conversion from the calculation in named steps.
- For exact monetary values, compare the cost of parsing paise manually with using `Decimal` directly from the input string. Think about what happens to a trailing decimal zero.
- For the inverse temperature expression, mentally substitute 32 before writing the expression; the result must be zero.
- If one displayed result is wrong, inspect the raw input, parsed value, unrounded arithmetic result and formatted text separately.
- If a zero result disappears, look for a truthiness check or fallback such as `or`. A numerical zero is a legitimate value.

## 9. Failure and error-handling contract

There are two acceptable scope levels. Declare which you implemented.

**Baseline (required):** valid-input-only. Prompts and documentation define the supported grammar and ranges. Unsupported values are not accepted *by the specification*, even if a conversion constructor would accept them. Do not advertise a validated calculator. For an invalid-input test, record the actual observed outcome (e.g., conversion raises an exception, a value outside the contract is parsed, or EOF stops execution), mark the case unsupported and explain why it must not be interpreted as a valid result. A malformed value that parses or produces a result is a known limitation of this baseline, not a passing rejection test. Do not require the learner to implement a full exception-handling system before the curriculum teaches it.

**Guarded extension (optional):** explicitly reject unsupported text, missing input, invalid ranges, NaN/infinity and conversion failure before printing any successful result lines; provide a short meaningful error, stop the session safely and do not silently replace invalid values with defaults. Implement this only if you can explain the required control-flow and exception concepts, or revisit after their owning modules. No retry loop is required. Do not mark the extension complete unless all listed negative cases are tested for actual rejection. A successful result cannot be emitted for a partial session in this extension.

If a valid-input run unexpectedly fails, reproduce using the same four inputs in a fresh process and examine the failing stage. A traceback is useful evidence, not a valid output. If you interrupt a waiting prompt, stop the process and start a new run. On a typical terminal, Ctrl+C interrupts a running Python script; exact behavior may depend on the environment. Do not repeatedly run an unbounded workload or kill unrelated processes.

## 10. Testing methodology and acceptance fixtures

### 10.1 Establish independent expectations first

1. Write the input tuple and calculate expected money exactly using paise or decimal hand arithmetic.
2. Derive temperature expectations using rational arithmetic or the stated mathematical formula independently of the script. Record the expected unrounded value (a fraction is acceptable), then the expected display.
3. Run the script with those four inputs. Record its actual result lines and, for numeric checks, the unrounded temperature values observed during debugging.
4. Compare money exactly; compare each finite unrounded temperature using the prescribed tolerance; compare formatted result strings separately (except permitted negative zero for temperatures).
5. Record pass or fail per check. Do not replace an expected value with the program output merely because they differ.
6. Correct the defect, record the change, and rerun the failed case and all previously passing mandatory cases.

Do not use a calculator function under test to generate its own expected answers. Manual fixtures and separate verification expressions are sufficient at this stage. Later modules can automate input capture and parameterized tests. The following tables are **expected results**, not claims that your script has already passed them.

### 10.2 Supported input fixtures (mandatory)

All amounts are input as INR text; temperatures are independent C and F readings. Quoted spaces are literal external whitespace. The final three columns specify expected display values; exact expected temperature values before formatting can be derived from the two formulas. For case V07, for example, the inverse expected value is the rational number `5/9`.

| ID | Expense A | Expense B | C input | F input | Total INR | F output | C output | Purpose |
|---|---|---|---|---|---|---|---|---|
| V01 | 125 | 250 | 0 | 212 | 375.00 | 32.00 | 100.00 | Roadmap anchors |
| V02 | 0 | 0 | 0 | 32 | 0.00 | 32.00 | 0.00 | Legitimate zeros |
| V03 | 0.10 | 0.20 | 100 | 32 | 0.30 | 212.00 | 0.00 | Decimal addition |
| V04 | 12.5 | 7.05 | -40 | -40 | 19.55 | -40.00 | -40.00 | One fractional digit and negatives |
| V05 | 10 | 10 | 25 | 68 | 20.00 | 77.00 | 20.00 | Repeated amounts and independent inputs |
| V06 | 999999.99 | 999999.99 | 1000 | 1832 | 1999999.98 | 1832.00 | 1000.00 | Upper bounds |
| V07 | 1.01 | 0.09 | 0.1 | 33 | 1.10 | 32.18 | 0.56 | Fractional result |
| V08 | 0.01 | 0 | -273.15 | -459.67 | 0.01 | -459.67 | -273.15 | Absolute-zero endpoints |
| V09 | 000125.50 | 000000.5 | +10.25 | -4 | 126.00 | 50.45 | -20.00 | Leading zeros, explicit sign |
| V10 | ` 12.50 ` | ` 0 ` | ` -10 ` | ` 50 ` | 12.50 | 14.00 | 10.00 | External whitespace |
| V11 | 7 | 0.01 | -0 | 0 | 7.01 | 32.00 | -17.78 | Signed temperature zero |
| V12 | 9.99 | 0.01 | 37 | 98.6 | 10.00 | 98.60 | 37.00 | Carry across decimal point |
| V13 | 0.01 | 0.01 | -0.125 | 31.999 | 0.02 | 31.78 | 0.00 | Near-zero negative C output; `-0.00` also acceptable |
| V14 | 100000 | 0.99 | 0.125 | 32.001 | 100000.99 | 32.23 | 0.00 | Near-zero positive C output |
| V15 | 500.25 | 49.75 | -100 | 100 | 550.00 | -148.00 | 37.78 | Opposite scale directions |

**Precision note for V13/V14:** ±0.125 C generates exact mathematical Fahrenheit values 31.775 and 32.225, which are decimal rounding midpoints. For V13 and V14 only, accept either adjacent two-decimal Fahrenheit display (31.77 or 31.78; 32.22 or 32.23 respectively), if it agrees with formatting the observed unrounded float and the raw value passes tolerance. The near-zero inverse results must also pass raw-value checks; a correct display alone is insufficient. This is a deliberate representation investigation, not an arbitrary relaxation of numerical correctness.

### 10.3 Unsupported and failure fixtures

Keep the other input lines from V01 unless a row specifies otherwise. These are required *observations* of the boundary policy, not mandatory rejection tests for the valid-input-only baseline. For the guarded extension, each must be rejected without successful result lines. Do not run unsafe payloads; all tokens are inert short text examples. EOF is best simulated by closing the input stream in a scratch run or supplying only the preceding lines, not by affecting other processes.

| ID | Field / situation | Test input | Reason outside contract |
|---|---|---|---|
| N01 | Expense A | empty line | Required amount missing |
| N02 | Expense A | `abc` | Not a decimal amount |
| N03 | Expense B | `-1` | Negative expense unsupported |
| N04 | Expense B | `1.001` | More than two decimal places |
| N05 | Expense A | `1000000` | Exceeds range/digit limit |
| N06 | Expense A | `1,000.00` | Grouping separators unsupported |
| N07 | Expense B | `1e2` | Exponent notation unsupported |
| N08 | Celsius | `NaN` | Not finite |
| N09 | Fahrenheit | `inf` | Not finite |
| N10 | Celsius | `-273.151` | Below lower bound |
| N11 | Fahrenheit | `1832.001` | Above upper bound |
| N12 | Celsius | `0.0001` | More than three fractional digits |
| N13 | Expense A | `1_0` | Underscore not in grammar |
| N14 | Expense B | `१२` | Non-ASCII digits |
| N15 | Fahrenheit | empty line | Missing temperature |
| N16 | Fourth input | EOF after three inputs | Incomplete session |
| N17 | Expense A | `+0` | Signed money unsupported |
| N18 | Celsius | `1000.001` | Above upper bound |
| N19 | Fahrenheit | `-459.671` | Below lower bound |
| N20 | Expense A | 32 spaces followed by `1` | Raw line exceeds 32-character precondition despite valid stripped amount |

If you do not yet know how to simulate EOF in a controlled environment, mark N16 as pending and explain how you would test it after learning subprocess or input handling; do not report an observed result that did not occur. Do not infer that all unsupported values are rejected just because `abc` raises an error. Some constructors accept underscores, scientific notation or non-ASCII digits; support is defined by the contract, not merely by conversion success.

### 10.4 Metamorphic checks (additional mandatory reasoning and runs)

These relationships give useful independent checks even for inputs not present in the fixed fixtures. Write new concrete input cases before running them.

- Swapping the two expense inputs must preserve the exact total and not change either temperature result. Use V04 as a starting point.
- Replacing either amount with zero leaves the other amount as the total. Changing money must not change temperature results.
- Raising a Celsius input by 10 C within bounds must raise its unrounded Fahrenheit output by 18 F. The independently entered F input must not affect that relationship.
- Raising a Fahrenheit input by 18 F within bounds must raise its unrounded Celsius output by 10 C.
- Applying the two mathematical conversions in reverse order to an unrounded reading should recover the original reading within tolerance (subject to the specified valid domain). Do not feed a two-place rounded display into this check and expect the same precision.

### 10.5 Test evidence template

Copy the following into your own evidence document until you can use the approved shared exercise/test/review/evidence templates. This project-local worksheet does not replace those standards.

| Case ID | Inputs | Expected raw values | Expected display | Actual raw values | Actual display / exception | Result | Explanation or defect ID |
|---|---|---|---|---|---|---|---|
| | | | | | | Not run | |

Use distinct statuses: `not run`, `pass`, `fail`, `unsupported — baseline`, `blocked`. For unsupported cases record whether the case parsed, terminated, or was rejected. Do not count them as passed rejection tests unless you actually implemented and verified rejection. Attach a small copied terminal transcript or your own test log. Record the interpreter version, actual commands, chosen representation, selected scope level and any remaining limitations.

## 11. Fault injection, debugging and correction

After the valid-domain implementation works, save a scratch copy or use a reversible edit. Introduce **one** harmless defect at a time in the scratch copy. Predict which test should fail before execution. Restore the original code immediately after each experiment, rerun the relevant fixture, and then rerun the mandatory valid suite. Do not damage the working file or delete tests.

| Experiment | Introduced conceptual defect | Test to investigate | Expected diagnostic |
|---|---|---|---|
| D01 | Treat raw expense strings as values to add | V01 | Concatenation or wrong result type instead of 375.00 |
| D02 | Use an incorrect inverse-conversion grouping | V02 | Inverse result is not zero |
| D03 | Deduplicate equal expenses | V05 | Total becomes incorrect for two distinct equal amounts |
| D04 | Round a temperature intermediate prematurely | V07 | Raw tolerance check can fail even when final display appears correct |
| D05 | Use a zero fallback that changes valid zero to a nonzero value | V02 | Valid zero is lost |

Carry out at least two experiments independently (one monetary and one temperature defect). If you choose a different defect, state which requirement it targets. A test is useful when it detects an intended defect; merely executing code or printing a value is not proof of correctness. Record the changed line, predicted failure, actual failure and restored passing result.

When debugging, inspect the stages in order: raw text → parsed type/value → arithmetic expression → raw result → formatted text. This prevents a formatting fix from hiding an arithmetic error. Consult the relevant owning lesson when a concept is unclear.

## 12. Complexity, resources, security and trade-offs

The number of accepted inputs and calculations is fixed. With the specified bounded text length and numeric magnitude, the program uses constant bounded work and storage relative to the number of input fields. If text length L were unbounded, reading/stripping/parsing costs would depend on L, and arbitrary-precision numeric costs would depend on operand size; do not generalize constant-time arithmetic to arbitrary integers. The baseline is interactive, so wall-clock time is dominated by how long the user waits at a prompt. No production benchmark or profiling requirement is appropriate for four values. If you choose to measure, exclude human input delay, record the environment and do not claim a universal timing guarantee.

| Choice | Benefit | Trade-off / limitation |
|---|---|---|
| Decimal from supported text | Clear exact addition and familiar money formatting | Context-dependent arithmetic; lexical/range validation still required for hostile input |
| Integer paise | Exact addition without decimal context | Manual text parsing and quotient/remainder presentation require care |
| Float temperature | Natural for approximate measurement calculations | Binary rounding; requires tolerance and careful display |
| One sequential script | Easy to trace and appropriate for this module | Repeated logic and limited recovery may motivate later refactoring |
| Explicit valid-input restriction | Keeps prerequisites honest | Not a robust parser and not suitable for deployment |

Safety rules: run only your own inspected code in the scratch workspace with ordinary user permissions. Do not use `eval`, `exec`, shell interpolation, untrusted snippets, remote packages or real payment data. No network is necessary; do not publish personally identifying expenses or logs. The script itself must not write or delete files. If a run unexpectedly waits for input, supply the requested synthetic value or interrupt only that run. Do not use extremely long strings to test resource limits: the documented precondition is sufficient for this exercise, and N20 uses only 33 characters. Clean up only scratch copies you created and no longer need, after checking their paths. Do not delete a working implementation or evidence needed for review.

## 13. Independent implementation and transfer assessment

### 13.1 Mandatory independent variation (no generated solution)

After the main program passes its supported-input checks, make a separate scratch variation: accept **three** expense amounts instead of two while retaining both independent temperature conversions. Maintain the same per-amount grammar and range. Derive the new maximum total, update the number and order of prompts, and design at least four valid tests (including three identical amounts, all zeros and the upper bound) plus one documented unsupported case. Do not copy a complete AI-generated implementation. Record the modified requirements, new expected values, actual results and what remains unchanged. Explain why the temperature calculations are unaffected. This variation does not change the original project contract or curriculum tree.

### 13.2 Concept-transfer evidence using collections

Complete the following small paper or REPL investigation using synthetic fixtures, separate from the baseline script. Do not force every collection type into the calculator just to demonstrate coverage.

- Represent V05 as a tuple of four text tokens and unpack it into four names. Explain why exchanging the last two fields changes the meaning, even if the text is valid.
- Represent that same fixture as a dictionary with the keys `expense_a`, `expense_b`, `celsius`, `fahrenheit`. Predict the difference between a missing `expense_a` key, a key whose value is `None` and a key whose value is `"0"`. Explain why a truthiness-based default is inappropriate after parsing.
- Model required and supplied field names as sets. Remove one required name from a scratch copy, predict the missing-field set and verify it; explain why an expense list itself must not be converted to a set to compute the total.
- Store two fixture dictionaries in a list; predict what happens if a shallow list copy shares a mutable dictionary and you modify that dictionary. Test in a scratch example and describe a safe ownership strategy. Compare value equality and identity without relying on interning or numeric identity.

These tasks supply evidence for collection and object-semantics lessons without introducing an unnecessary record-management feature into the first calculator.

### 13.3 AI-assisted coding and verification rules

First derive requirements, formulas, a design worksheet, expected results and a working attempt without generated code. After your attempt, AI may help explain an error, suggest a test or review a small snippet if permitted by the shared rules. Check every claim against the contract, Python behavior and independent expected results. Never paste secrets, real expense records or untrusted commands. Do not allow AI to remove failing tests, change tolerances to hide defects, claim tests ran when they did not, or replace the independent variation. You must be able to explain every submitted line and make a fresh change without AI assistance.

## 14. Deliverables, review and acceptance

Submit your own script, a short run guide (it may be part of `evidence.md`), completed design worksheet, handwritten or recorded prediction/trace, completed fixture results, fault-injection/restoration evidence, independent variation evidence and concept-transfer evidence. Record what was attempted and what is pending. Do not submit fabricated screenshots, invented logs or a copied solution. The original specification remains unchanged; the learner work belongs in the scratch workspace.

### 14.1 Mandatory acceptance checklist

| Gate | Required evidence |
|---|---|
| A01 — Interpreter and execution | Version/OS recorded; script runs in the chosen local environment |
| A02 — I/O contract | Four correct labeled prompts; three correct unit-labeled result lines; one bounded session |
| A03 — Monetary correctness | Exact results for all supported fixtures; repeated amounts and zeros preserved; chosen representation explained |
| A04 — Temperature correctness | Both formulas correct; finite raw results within tolerance; display checked separately |
| A05 — Supported-input scope | Grammar, ranges, units and baseline/guarded policy recorded; all unsupported cases observed or explicitly blocked with reasons; no unsupported case counted as a pass by default |
| A06 — Testing | All 15 supported fixtures executed and passing; metamorphic checks recorded; expected results written before execution |
| A07 — Debugging | At least two deliberate defects detected and corrected; valid fixtures rerun |
| A08 — Readability and safety | No unnecessary dependencies, risky execution, real sensitive data or incorrect claims about validation |
| A09 — Independent transfer | Three-expense variation implemented and tested; collection/object-semantics evidence completed independently |
| A10 — Defense | Explain types, monetary precision, both formulas, grouping, zero/missing distinction, display vs raw values, and a limitation without relying on generated explanations |

All critical gates must pass to recommend project acceptance. A baseline-only implementation can satisfy the scope gate if its precondition and limitations are clearly documented; an optional guarded implementation must actually meet its additional rejection contract. An unsupported or blocked scenario must be honestly recorded and any mandatory execution evidence gap remediated or escalated under the shared standards before final module acceptance. Do not treat a scoring average as a substitute for a failed critical calculation. Use the approved project acceptance and evidence standard and module `completion-gate.md` when available; this project does not independently certify the entire module.

### 14.2 Self-defense questions

Answer without running code first, then verify an example where appropriate:

1. Why does adding two strings not implement monetary addition?
2. Why is `Decimal(an_already_converted_float)` unsuitable here, and why is `Decimal` from the original text preferable?
3. What would happen if a temperature scale factor were computed using floor division?
4. Why must the inverse conversion subtract the offset before scaling?
5. Why is a legitimate zero not evidence of missing input?
6. Why does a set of expense values produce incorrect results for repeated amounts?
7. What is the difference between exact money equality and a temperature tolerance check?
8. Which unsupported inputs might still be accepted by a standard numeric constructor, and why?
9. Which prerequisite is missing if you cannot implement robust conversion failure recovery?
10. Show one change to the program and explain how you independently verified the affected requirements.

If you cannot defend the program, revisit the relevant numbered lessons, derive a fresh test and repeat the independent exercise. This is a learning gate, not a claim of professional production readiness.

## 15. Next steps and scope boundary

The project index, module README, completion gate, practice questions and module roadmap are separate original files. Use those documents to navigate the curriculum and record module readiness once available. Do not begin a later module's implementation solely because this specification exists. The next learning step after demonstrating the module's requirements is the dedicated control-flow curriculum; robust validation, reusable functions and exception recovery can then extend this simple program without changing the original exercise contract.
