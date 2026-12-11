# 01 — Exceptions, Validation, and Useful Errors

> **Lesson 06.01 · SC01 — Error Taxonomy and Exception Handling**  
> **Category:** C02-Practical Python and Data Processing  
> **Stage:** 01-Programming & Computational Thinking  
> **Discipline:** 02-Python Programming & DSA  
> **Teaching baseline:** Python 3.13; standard library and built-ins only.  
> **Estimated study time:** 2–3 hours, including independent practice (adjust according to mastery).

## 1. Purpose and learning outcomes

Until now, most of your programs have probably assumed that their inputs are correct. Real applications cannot make that assumption. A number may arrive as text, a required field may be missing, a file may not exist, or an operation may be unavailable. A reliable program must distinguish a successful result from a failure and make each failure understandable.

This first lesson of Module 06 introduces a contract-based way of thinking about failure. It prepares you to implement dependable Python utilities before you begin reading files, building data pipelines or accepting requests from users and AI systems.

By the end, you should independently be able to:

- Explain normal and exceptional execution and the difference between an error condition and an exception object.
- Predict what happens when an operation raises an exception, including propagation through a function call.
- Recognize and appropriately select `ValueError` and `TypeError`.
- Convert external text into a validated integer, enforce a precondition and return a well-defined result.
- Separate parsing, domain validation, business logic and caller-owned error presentation.
- Write messages identifying the failed field, constraint and corrective action without exposing input data.
- Test successful, boundary, malformed, missing and wrong-type values; identify silent failure and unexpected exceptions.

### 1.1 Curriculum boundaries

This file teaches exception fundamentals, not the entire exception-handling system. File 02 develops error taxonomy and traceback diagnosis; File 03 develops all `try` constructs and re-raising; File 04 covers hierarchy, handler ordering and cleanup; File 06 covers exception chaining, notes and custom types; File 05 covers file resource lifetime; Files 07 and 08 develop recovery policy and assertion safety. Later modules own file/CLI processing (07), testing architecture (09/20), type contracts (11), context manager implementation (12), secure coding (17), production observability (18) and profiling (21). Here, file and network errors are conceptual examples only.

## 2. Prerequisites and entry diagnostic

| Prior knowledge | What you must be able to do | Revisit if blocked |
|---|---|---|
| Computer Fundamentals | Run a local Python script from a terminal; identify the working directory and an executing process | Terminal, shell and OS/process lessons |
| C01 / 01 | State inputs, outputs, preconditions and expected cases | Preconditions, postconditions and edge cases |
| C01 / 02 | Explain `str`, `int`, `float`, `bool`, `None`, `type`, `int()` and string methods | Core data types, conversion and truthiness |
| C01 / 03 | Write `if`, `or`, comparisons and a finite `for` loop | Conditions and iteration |
| C01 / 04 | Define and call a function, return a value and separate responsibilities | Function contracts and pure functions |
| C01 / 05 | Iterate through a small collection of examples | Collection-processing habits |

Without AI or notes, predict the type and result of `int("42")`, `int(4.9)`, `type(True)`, and `" 7 ".strip()`. Write a function that returns twice its integer input. Explain what a caller is. Check your predictions locally. Expected cues: integer 42, integer 4 (truncation toward zero), `bool`, string `"7"`; a caller invokes a function. If you cannot explain a result, revisit its prerequisite before continuing. This diagnostic does not assume you have completed the preceding files.

## 3. Study workflow and safe environment

Use a normal user account, an existing Python installation, and a new private scratch directory outside the curriculum source tree. No packages, cloud service, GPU, credentials, or production data are required. A terminal and plain text editor suffice; diagrams are text-based. Check `python --version` (use `python3` or `py -3.13` where appropriate), and use the same interpreter for every command. An optional `python -c "import sys; print(sys.executable)"` identifies it. Do not install unknown packages or run scripts with administrator privileges. Use only the supplied synthetic inputs. Save snippets as new scratch files; do not overwrite existing files. Each example is standalone unless it explicitly imports the guided module. All outputs shown below are **expected learning outputs**, not your own execution evidence.

For each example: predict → run → compare → explain → change one input → rerun → record. The scripts have finite loops over tiny fixtures, no external I/O beyond interpreter/script access and console output. Stop if an unexpected exception appears, output differs or a run exceeds five seconds on an already-started local interpreter (an illustrative stop budget, not a guaranteed runtime); investigate instead of repeatedly retrying. Interrupt with Ctrl+C if needed. Delete only the scratch files you created when finished, or retain them as sanitized evidence. No resource handle is acquired explicitly in this lesson.

## 4. What is an error? What is an exception?

An **error condition** is a situation that prevents an operation from satisfying its intended contract. A **defect** is a flaw in code or design. A **failure** is an observed inability to produce the required behavior. Invalid input is not automatically a defect: rejecting it correctly is successful validation.

An **exception** is Python's mechanism for signaling and transferring control when an exceptional condition occurs. It is represented by an object. A function can return a value on success or raise an exception rather than produce its normal result. Not all exceptions indicate bugs (for example, expected invalid input); not all bugs raise exceptions (a wrong total can look plausible). Syntax errors are also represented by exception types, but invalid source usually prevents that source from running in the first place. File 02 will develop these distinctions.

**Analogy:** A parcel counter normally accepts a valid parcel and issues a receipt. If the parcel violates a weight rule, it rejects it and explains the rule. If the counter's equipment fails, asking the customer to change the parcel will not repair the equipment. An exception communicates a problem; the appropriate action depends on its meaning and context.

| Term | Meaning | Example |
|---|---|---|
| Contract | Agreed conditions for inputs, results and failures | Quantity is a whole number from 0 through 1000 |
| Precondition | Condition required before an operation proceeds | Quantity has been validated |
| Postcondition | Condition promised after successful completion | Returned quantity is an integer in range |
| Validation | Checking whether input meets a contract | Rejecting a negative quantity |
| Parsing/conversion | Transforming a representation into a value | `int("42")` produces `42` |
| Raise | Signal an exception and leave the normal path | `raise ValueError("quantity must be nonnegative")` |
| Handle/catch | Respond to an exception in a matching handler | Show a correction message |
| Propagation | An unhandled exception travels outward to an enclosing handler or caller | A parser's failure reaches its caller |
| Boundary | Point where data or control enters a component | User text arriving at a parser |

## 5. Normal versus exceptional execution

### 5.1 Successful conversion

Save as `normal.py` and run `python normal.py`.

```python
# run: normal.py
print("start")
quantity = int("42")
print(quantity)
print("finished")
```

Expected:

```text
start
42
finished
```

`int()` interprets the text as a base-ten integer by default. The assignment binds `quantity` only once the right-hand expression succeeds. The interpreter continues in source order.

### 5.2 Failed conversion — deliberately unhandled

Save separately as `failure.py`. This is an intentional negative experiment, not a program to deploy.

```python
# run: failure.py (intentional ValueError)
print("start")
quantity = int("abc")
print(quantity)
print("finished")
```

Expected: `start` appears on stdout; Python reports a traceback ending with `ValueError` (the detail and formatting may vary). Neither later `print` executes. A normally invoked script with this unhandled exception terminates unsuccessfully; an interactive interpreter typically returns to its prompt. The failed assignment does not create a new binding or replace a previously bound value.

| Step | `"42"` | `"abc"` |
|---|---|---|
| Print start | Executed | Executed |
| Convert text | Returns integer 42 | Raises `ValueError` |
| Assign quantity | Binds 42 | Not performed |
| Print quantity | Executed | Skipped |
| Print finished | Executed | Skipped |

### 5.3 Minimal handling

```python
# run: handle.py
try:
    quantity = int("abc")
except ValueError:
    print("quantity must be a whole number")
print("conversion attempt ended")
```

Expected:

```text
quantity must be a whole number
conversion attempt ended
```

`try` marks the operation whose expected failure you want to handle. `except ValueError` responds to that kind of failure (including its subclasses). When conversion fails, the handler runs, then execution proceeds after the construct if the handler finishes normally. The failed operation is not resumed. Do not use `quantity` afterward unless you know it was assigned successfully. The message says the *attempt* ended, not that conversion succeeded. Detailed syntax comes in File 03.

## 6. Exception objects, types and messages

An exception is not just a line of text. Its type categorizes the condition, and the object carries associated information. A traceback supplies execution context when an exception is raised. You do not need to know class implementation yet: calling a built-in exception type creates an instance (an object of that type).

```python
# run: object_demo.py
problem = ValueError("quantity must be nonnegative")
print(type(problem).__name__)
print(str(problem))
print(problem.args)
print("creating an exception is not raising it")
```

Expected:

```text
ValueError
quantity must be nonnegative
('quantity must be nonnegative',)
creating an exception is not raising it
```

`type(problem).__name__` gives the type's name, `str(problem)` its printable description, and `args` a tuple of construction arguments. These properties are useful for diagnosis; do not assume all exception classes format messages identically or that every exception has a nonempty message. Constructing the object alone does not interrupt execution. `raise problem` would signal it.

### 6.1 Which exception should I use?

| Exception | Typical meaning | Representative operation (not all are input failures) |
|---|---|---|
| `ValueError` | An accepted kind of argument contains an inappropriate value | `int("abc")`, or a negative quantity prohibited by a contract |
| `TypeError` | An object is of an unsupported type for the operation | `int(None)`, or passing a list to a text-only parser |
| `ZeroDivisionError` | Division by zero | `12 / 0` |
| `KeyError` | A required mapping key is absent in direct lookup | `{}["quantity"]` |
| `FileNotFoundError` | A requested filesystem entry cannot be found | A missing input file (do not run here) |
| `PermissionError` | An operation is refused for lack of permission | Opening a protected file (do not run here) |

`RuntimeError` is one particular exception type, not a synonym for every runtime failure. For this lesson choose `ValueError` for bad text or out-of-range integers and `TypeError` for unsupported Python types. This convention is a documented API decision for the functions we write; another API may deliberately use a unified validation exception.

```python
# run: explicit_raise.py (intentional ValueError)
quantity = -3
if quantity < 0:
    raise ValueError("quantity must be nonnegative")
print("quantity accepted")
```

Expected: a traceback ending in `ValueError: quantity must be nonnegative`; acceptance is never printed. The check is ordinary conditional logic. The exception signals that the operation cannot fulfill its contract. No handler is necessary in the validating function if the caller is responsible for deciding what to do.

## 7. Exception propagation: who decides what to do?

Python tracks active function calls. Conceptually, each call has a frame containing its execution position and local state. On failure, Python looks for a handler in the relevant enclosing execution contexts; if none handles the exception in a function, the call ends exceptionally and the exception propagates outward. A traceback can preserve information about the calls involved. Cleanup constructs may execute as control leaves scopes; they are taught later. This is language-level behavior, not a claim about CPython's bytecode or physical stack layout.

```text
Caller starts
  |
  +--> prepare_quantity(raw)
         |
         +--> int(raw)
                |
                +-- valid --> return int --> caller continues
                |
                +-- invalid --> ValueError
                                  |
                          no handler in function
                                  |
                          caller's matching handler
```

```python
# run: propagation.py
def prepare_quantity(raw):
    print("inside parser")
    number = int(raw)
    print("parsed")
    return number

try:
    result = prepare_quantity("abc")
    print("accepted", result)
except ValueError as problem:
    print(type(problem).__name__)
    print("quantity must be a whole number")
print("caller finished")
```

Expected:

```text
inside parser
ValueError
quantity must be a whole number
caller finished
```

Dry run: `prepare_quantity` is called; conversion raises before `number` is assigned; its later statements and the caller's success print are skipped; the caller's handler binds the exception object to `problem`; the final print executes. Replace `"abc"` with `"7"` in your scratch copy: `inside parser`, `parsed`, `accepted 7`, `caller finished`. The handler is skipped on success.

A parser knows whether text is acceptable; it normally does not know whether its caller is an interactive form, a batch job or a service. Let callers choose whether to request corrected input, reject a record or stop. Repeating the same invalid value is not recovery. Retrying an unavailable dependency is a separate, context-dependent decision, not a default response to any exception.

## 8. Validation from first principles

### 8.1 Conversion is not validation

`int("-3")` succeeds, but an inventory quantity of -3 violates our domain rule. `int(3.9)` returns 3 and `int(True)` returns 1, neither of which we want to accept as a text quantity. `bool` is related to integers in Python (`isinstance(True, int)` is true); exact type checks in this particular contract deliberately exclude booleans. Truthiness is not a substitute for validity: zero is false in a Boolean condition but is an allowed quantity.

Think in layers:

```text
External representation → check supported type and length
                        → parse text into integer
                        → check domain range
                        → validated domain value
                        → business calculation or state change

Any failed check → documented exception → caller's error policy
```

| Check | Question | Example rejection |
|---|---|---|
| Presence/type | Is this the required kind of object? | `None`, `True`, `3.5` |
| Size | Is the representation within our lab budget? | Text longer than 32 characters |
| Format | Can text represent an integer under the stated grammar? | `""`, `"abc"`, `"3.5"` |
| Domain/semantic rule | Does the parsed value satisfy the business constraint? | `"-1"`, `"1001"` |

A representation can pass one check and fail the next. Validation does not make a value trustworthy for every use: authorization, authenticity, freshness, cross-field rules and safe downstream use are separate concerns.

### 8.2 Define the contract before writing code

For a synthetic inventory field, adopt this lesson-specific policy (not a universal business requirement):

- `parse_quantity(raw)` accepts an exact built-in `str` of at most 32 characters **before** conversion. The grammar is the default decimal string grammar of Python's `int()`, which allows surrounding whitespace, an optional sign, leading zeros, certain underscores between digits and Unicode decimal digits. This is intentional for the lab. A protocol that requires ASCII digits only must impose a narrower grammar.
- The resulting integer must be in the inclusive range 0–1000. No silent correction, clamping, default, or float truncation is permitted. Negative zero represents zero and is accepted.
- `validate_quantity(quantity)` accepts an exact built-in `int` only, excluding `bool` and integer subclasses; it returns the same valid integer. This strict policy is a deliberate simplification, not a recommendation to use exact checks everywhere.
- Wrong type raises `TypeError`; too-long text, malformed text and out-of-range values raise `ValueError` with a fixed, field-specific message. No raw value is embedded in the custom messages.
- No external state is changed. The return value is an integer, never a string, `None`, error flag or substitute quantity. Unexpected failures must not be silently converted into success.

The 32-character cap keeps conversion tiny; it is not a universal security limit and does not prevent memory use that occurred before the string reached the function. A real ingress layer must impose its own byte/record limits before materializing data. Python has version/configuration-dependent restrictions on very long integer conversions; this lesson does not change them.

## 9. Guided coding: build a validated quantity processor

**Objective and difficulty:** beginner → intermediate; apply File 06.01 with functions, `if`, `int`, `raise`, narrow `try/except` and return values. Use Python 3.13, no third-party packages, scratch directory rules in Section 3. Plan for 25–35 minutes. The problem is to convert input text safely and calculate a toy order total at 12 price units per item. Work through the decomposition below, then run the example. No file persistence, external resources, real money or inventory updates are involved.

### 9.1 Implementation

Save as `quantity.py` in your scratch directory. The functions do not print, read input, or modify shared state. `show_order` is an example caller; its printing is a side effect. A module is a Python file whose definitions can be imported; `if __name__ == "__main__"` runs the demonstration when the file is executed directly, not when tests import it. This is a narrow preview of Module 08.

```python
# run: quantity.py

def validate_quantity(quantity):
    """Return an exact integer in [0, 1000], or raise."""
    if type(quantity) is not int:
        raise TypeError("quantity must be an integer")
    if quantity < 0 or quantity > 1000:
        raise ValueError("quantity must be between 0 and 1000")
    return quantity


def parse_quantity(raw):
    """Convert bounded integer text to a validated quantity."""
    if type(raw) is not str:
        raise TypeError("quantity must be supplied as text")
    if len(raw) > 32:
        raise ValueError("quantity text must be at most 32 characters")
    try:
        quantity = int(raw)
    except ValueError:
        raise ValueError("quantity must be a whole number")
    return validate_quantity(quantity)


def calculate_total(quantity):
    """Calculate a toy total from a valid integer quantity."""
    validated = validate_quantity(quantity)
    return validated * 12


def show_order(raw):
    """Present one result; caller owns handling of expected input failures."""
    try:
        quantity = parse_quantity(raw)
    except (TypeError, ValueError) as problem:
        print("Order rejected:", str(problem))
        return
    total = calculate_total(quantity)
    print("Order total:", total)


if __name__ == "__main__":
    for raw in ("5", "0", "", "abc", "-1", "1001", None, True, " 7 "):
        show_order(raw)
```

Run `python quantity.py`. Expected:

```text
Order total: 60
Order total: 0
Order rejected: quantity must be a whole number
Order rejected: quantity must be a whole number
Order rejected: quantity must be between 0 and 1000
Order rejected: quantity must be between 0 and 1000
Order rejected: quantity must be supplied as text
Order rejected: quantity must be supplied as text
Order total: 84
```

### 9.2 Walk through each responsibility

1. `parse_quantity` guards the input type before using `len` or `int`. Wrong type is not coerced into something acceptable.
2. The length check happens before potentially expensive conversion. The `try` contains only `int(raw)`, so the handler cannot accidentally relabel an error from a later calculation as a parsing problem. A new `ValueError` supplies a consistent, user-safe description; Python keeps implicit exception context, which can contain the original raw value. Do not expose a raw traceback or chained exception at a user-facing boundary. File 06 will cover chaining explicitly.
3. `validate_quantity` checks the domain rule separately. `-1` converts successfully but fails this step. A valid zero returns normally.
4. `calculate_total` owns the pricing operation and defends its independently callable interface. Checking the range again at this public boundary is cheap here; a larger design may enforce validated values once with a dedicated type (later modules).
5. `show_order` is the only presentation function. It handles the two documented parser exceptions, prints the reason and returns early on rejection. The tuple after `except` matches either type. It intentionally does not surround `calculate_total` with the same handler. A surprising calculation failure should propagate, not appear to be bad customer input. The synthetic demonstration continues across independent cases; it is not a production batch recovery policy.

| Input | Type guard | Conversion | Range guard | Final action |
|---|---|---|---|---|
| `"5"` | Pass | 5 | Pass | 5 × 12 = 60 |
| `"0"` | Pass | 0 | Pass | 0 × 12 = 0 |
| `"abc"` | Pass | Raises | Not reached | Reject format |
| `"-1"` | Pass | -1 | Raises | Reject range |
| `True` | Raises | Not reached | Not reached | Reject type |

### 9.3 Verify using an executable test table

Tests must be able to fail when code is wrong. Save `test_quantity.py` beside `quantity.py`. This simple automated harness uses functions, loops and explicit checks so you can understand it without a test framework. `raise AssertionError` here reports a *test failure*, not invalid application input. Unlike the `assert` statement, this explicit raise remains executable under optimization. Full testing frameworks and assertions are taught later.

```python
# run: test_quantity.py
from quantity import parse_quantity, validate_quantity, calculate_total


def check_equal(actual, expected):
    if type(actual) is not type(expected) or actual != expected:
        raise AssertionError("unexpected result or result type")


def check_error(function, value, expected_type, expected_message):
    try:
        function(value)
    except (TypeError, ValueError) as problem:
        check_equal(type(problem), expected_type)
        check_equal(str(problem), expected_message)
    else:
        raise AssertionError("expected exception was not raised")


valid_cases = [("0", 0), ("42", 42), ("1000", 1000), (" 7 ", 7),
               ("+8", 8), ("1_0", 10), ("৪২", 42), ("-0", 0),
               ("0" * 32, 0)]
for raw, expected in valid_cases:
    check_equal(parse_quantity(raw), expected)

for raw in ("", "   ", "abc", "3.5", "1__0"):
    check_error(parse_quantity, raw, ValueError,
                "quantity must be a whole number")
for raw in ("-1", "1001"):
    check_error(parse_quantity, raw, ValueError,
                "quantity must be between 0 and 1000")
for raw in (None, True, 4, 3.5, [], b"7"):
    check_error(parse_quantity, raw, TypeError,
                "quantity must be supplied as text")
check_error(parse_quantity, "0" * 33, ValueError,
            "quantity text must be at most 32 characters")
check_equal(validate_quantity(0), 0)
check_error(validate_quantity, True, TypeError,
            "quantity must be an integer")
check_error(validate_quantity, -1, ValueError,
            "quantity must be between 0 and 1000")
check_equal(calculate_total(5), 60)
check_equal(calculate_total(0), 0)
check_equal(calculate_total(1000), 12000)
check_error(calculate_total, 1001, ValueError,
            "quantity must be between 0 and 1000")
print("All checks passed")
```

Run `python test_quantity.py`. Expected: `All checks passed`, but only if all tests finish normally. Run `python -O test_quantity.py` as an optional preview of optimized mode; the explicit checks still run. `else` is a small testing preview: it executes when the `try` finishes normally, so a missing exception cannot falsely pass. A different unexpected exception propagates. Checking the exact exception type and message is appropriate for this deliberately stable toy contract; avoid treating arbitrary built-in error wording as stable across versions.

The table includes genuine boundaries, malformed strings, Unicode digits (Bengali), a 32/33 length pair and wrong types. The expected values are specified independently of the implementation. The suite is not a proof of correctness for every possible input.

### 9.4 Guided debugging and mutation check

In a separate scratch copy, change `quantity > 1000` to `quantity >= 1000`. Predict which test fails and why. Run the test harness against that copy (keep `quantity.py` and `test_quantity.py` together in the copied directory). The valid `"1000"` test should fail. Restore the correct `>` operator and rerun the full suite. Do not edit the test oracle to match the bug. Next, temporarily replace the malformed-input raise with `return 0`; predict why the malformed cases now fail. Restore and rerun. This demonstrates that tests detect both a boundary regression and silent defaulting. Record actual error types and the final successful run.

**Guided acceptance and deliverables:** two scratch scripts, predicted versus observed outputs, normal/negative test transcript and both mutation failures followed by restored pass. Explain each function's contract aloud without AI. If a test fails, identify the failing input, expected value or exception, smallest responsible check and corrective change before rerunning. Use only the supplied bounded fixtures. Stop after diagnosing a mismatch; do not introduce retries or resource operations. Time and resource considerations appear in Section 12.

## 10. Useful error messages and safe presentation

A useful message tells the intended audience what failed and what they can do about it. For an expected invalid field, name the field, describe its constraint and suggest an allowed value or action when helpful. For an unexpected failure, the external response should be safe and should not pretend the user can fix an internal defect; preserve appropriate diagnostic evidence for authorized engineers without leaking secrets.

| Poor message | Better message | Why |
|---|---|---|
| `Error` | `quantity must be a whole number` | Locates the field and correction |
| `Invalid` | `quantity must be between 0 and 1000` | States the allowed range |
| `Success` after rejecting | `Order rejected: quantity must be supplied as text` | Distinguishes failure from success |
| `Bad quantity: <raw payload>` | `quantity must be a whole number` | Avoids reflecting private input |
| `Your quantity is wrong` for unavailable storage | `Unable to process the order; contact support` | Does not blame the wrong cause |

Do not include passwords, API keys, raw requests, personal records, internal file paths or complete stack traces in a public response. Even a message you wrote safely can be accompanied by an unsafe underlying traceback. In the guided caller, `str(problem)` is appropriate only for its documented, fixed validation exceptions; a production boundary should map known safe errors to public messages and use a safe fallback for unexpected failures. Internal diagnostics need access control and redaction too. Stable machine-readable error identifiers may help clients, but detailed error API design belongs later. A public message and a diagnostic record serve different audiences.

## 11. Common mistakes and systematic investigation

| Mistake | Failure mode | Corrective approach |
|---|---|---|
| `except: pass` | Hides failures including interruption signals | Handle only expected errors; otherwise propagate |
| Returning zero when conversion fails | Confuses rejected input with valid zero | Raise a documented error |
| `if not quantity:` | Rejects valid zero | Check the actual range |
| `int(raw)` on every object | Accepts booleans or truncates floats | Enforce the input type first |
| Checking range before conversion | Comparing incompatible types or wrong string ordering | Parse, then apply the numeric rule |
| Catching errors around the whole workflow | Mislabels calculation or infrastructure failures | Limit the handler to the operation it owns |
| Printing error but continuing with old value | Stale or unbound result may be used | Return early or choose explicit recovery |
| Using assertions as the only input guard | Optimized execution may remove checks | Use `if` and `raise`; File 08 explores why |
| Logging raw input or returning traceback | Can expose confidential data | Fixed messages; controlled diagnostics |
| Retrying malformed input unchanged | Repeats deterministic failure | Require corrected input or reject |

Consider this deliberately defective implementation:

```python
# run: bad_default.py (intentional logic defect)
def bad_parse(raw):
    try:
        return int(raw)
    except ValueError:
        return 0

print(bad_parse("0"))
print(bad_parse("abc"))
```

Expected: `0` followed by `0`. It runs, but the second result violates our contract. A data pipeline would be unable to tell a real zero from malformed input. Exception handling is not the same as correctness.

Investigation procedure: write down the expected contract; reproduce using one synthetic input; record actual result and type; determine whether the problem is conversion, validation, environment or calculation; trace the first divergence; change the smallest responsible statement; rerun the failing case and previously passing cases. Preserve unexpected failures for diagnosis. Do not treat the final line of a traceback as a complete root-cause analysis; File 02 will teach traceback investigation in depth.

## 12. Engineering trade-offs and resource considerations

| Choice | Benefit | Limitation / appropriate use |
|---|---|---|
| Explicit type/range checks | Clear preconditions and meaningful domain errors | Repeated checks can add duplication if ownership is unclear |
| Attempt conversion and catch its specific failure | Uses Python's real integer grammar; avoids a duplicate parser | Must document grammar and avoid overbroad handlers |
| A stricter format allowlist | Appropriate for a protocol with specific representation requirements | May reject otherwise legitimate human input; define locale policy |
| Return value plus explicit failure status | Useful for anticipated high-volume outcomes or reporting | Callers must check status; no indistinguishable sentinel |
| Raise an exception | Natural failure propagation and no normal result | Traceback construction and handling have cost; not a substitute for a policy |

The guided functions process one string at a time. For text length `n`, conversion must inspect the representation and may require more than linear time for large decimal integers, depending on implementation. No general O(n) conversion guarantee is assumed. The fixed 32-character cap bounds the accepted conversion work for this lab, and integer results are bounded to 0–1000. Domain checks and multiplication of these bounded integers use constant-size working values. Python strings already exist at the boundary, so the cap does not bound upstream memory allocation. An exception can retain traceback/context information and associated references; do not retain unbounded collections of exceptions or raw input records in real systems. We make no measured latency or memory claims; Module 21 handles profiling. Choose readability and correct failure behavior before performance optimization.

## 13. Real-world engineering transfer

| Area | Example use of this lesson | Failure distinction |
|---|---|---|
| Software/backend engineering | Validate order quantities in a request | Bad input versus service defect |
| Data engineering | Convert a CSV field into a bounded domain value | Invalid row versus unreadable source |
| DevOps/SRE | Check deployment configuration or worker count | Invalid setting versus unavailable host |
| ML/MLOps | Validate input feature counts and preprocessing settings | Invalid feature versus broken pipeline |
| GenAI/Agent engineering | Check an agent tool argument such as a requested item count | Invalid model-generated argument versus tool outage |
| AI infrastructure | Check a batch size before allocating work | Invalid configuration versus exhausted hardware |

These are illustrative applications, not complete production designs. A model-generated value is untrusted until the relevant checks pass; validation alone does not authorize an agent action. The same principle transfers to all ten stage projects: expense ledger (amount contracts), log investigation (valid fields), data quality pipeline (row rejection), risk review (rule inputs), inventory (stock), reusable validation library (stable errors), concurrent API collector (failure separation), streaming toolkit (record validity), plugin engine (argument contracts) and production application (safe boundaries). Resource cleanup, authorization, structured logging, concurrency and reliability remain later responsibilities.

## 14. Independent practice — no complete solutions supplied

Use the common setup and safety constraints in Section 3. For each exercise, write the contract and a table of expected cases first, implement in a new scratch script, run a negative test and record the evidence. Work independently before using hints or AI. All fields and fixtures are synthetic, no network or files are processed by the exercises, and the five-second stop budget applies to each finite script. The tests must compare result types as well as values and verify the documented error type/message; a caught error is not a passing test unless it matches the oracle. Do not add fallback values simply to make the test pass.

### Exercise A — validate a page size (beginner)

**Objective / prerequisite:** apply explicit checks, types, range and `raise` after Sections 5–8. Write `validate_page_size(size)` that accepts exact built-in integers 1–100 inclusive and returns the same integer. No coercion. Wrong type: `TypeError("page_size must be an integer")`; invalid range: `ValueError("page_size must be between 1 and 100")`.

| Input | Expected |
|---|---|
| `1`, `20`, `100` | Same integer |
| `0`, `101`, `-1` | Range error |
| `True`, `None`, `"20"`, `20.0` | Type error |

Decompose: check supported type, check range, return. Hint 1: determine what must be true before a numeric comparison. Hint 2: remember the relationship between bool and int. Trace `0` and `True` separately. Deliver a function, test table and run transcript; acceptance requires all listed cases and one additional independent boundary case. Complexity: bounded integer domain, no acquired resources. If a case fails, inspect the first guard that did not execute as expected.

### Exercise B — parse a strict ASCII worker count (intermediate)

**Objective / prerequisite:** transfer Section 9 to a stricter grammar without copying its parser. Write `parse_workers(raw)` for exact built-in strings of length 1–8 characters, consisting solely of ASCII characters `0` through `9` (leading zeros allowed, no spaces, signs, underscores or Unicode digits), with parsed value 1–64 inclusive. Wrong type: `TypeError("workers must be supplied as text")`; invalid length or grammar: `ValueError("workers must contain 1 to 8 ASCII digits")`; out-of-range parsed value: `ValueError("workers must be between 1 and 64")`. Return an integer on success, no printing.

| Input | Expected |
|---|---|
| `"1"`, `"64"`, `"00000001"` | 1, 64, 1 |
| `"0"`, `"65"` | Range error |
| `""`, `" 2"`, `"+2"`, `"1_0"`, `"২"`, `"000000001"`, `"2.0"` | Grammar/length error |
| `None`, `True`, `2` | Type error |

Hint 1: `int()` alone accepts more than the required grammar. Hint 2: iterate characters and compare with `"0"` and `"9"`; decide what to do with empty text. Hint 3: convert only after the bounded representation passes. Trace `"২"` and `"65"`. Deliver the independent implementation and tests, including a secret-like synthetic invalid marker that must not appear in the custom message. Acceptance: all listed cases, exact contract, and one additional test that detects removal of the length guard. Resource bounds: 8 characters before conversion; no external state. Do not attempt large-input stress tests.

### Exercise C — separate caller policy and business logic (intermediate)

**Objective / prerequisite:** use Section 9 functions and Section 7 propagation. Implement your own `process_count(raw)` using your Exercise B parser and a business function `slots_for_workers(workers)` that accepts validated exact integers 1–64, returns `workers * 2`, and raises `TypeError("workers must be an integer")` for a wrong type and `ValueError("workers must be between 1 and 64")` for an out-of-range integer. In `process_count`, report either `Slots: N` or `Rejected: <safe validation message>`; handle only parser errors and do not call the calculation on invalid text. There is no retry and no external state. Test `"3"` → `Slots: 6`, `"64"` → `Slots: 128`, `"65"` → range rejection, `"abc"` → format rejection, `None` → type rejection. Directly call the business function with `True`, `0`, `64` and `65` to test its own contract.

Hint 1: sketch two distinct execution paths. Hint 2: decide how the caller knows the parser returned normally. Hint 3: a narrow handler and an early return can make the rejected path explicit. In a scratch copy, deliberately insert `raise RuntimeError("synthetic calculation failure")` inside the calculation function after validation; a valid input must now propagate the unexpected exception rather than print a rejection or success. Remove the injected fault and rerun. Deliver code, a hand-traced success/failure path, stdout observations and regression evidence. Acceptance requires no success output on rejected input, no hidden calculation failure, and exact expected outputs. The only side effect is console output; finite small cases, no cleanup beyond scratch files.

### Exercise D — code review / micro-design challenge (intermediate)

Imagine an inventory pipeline where an engineer proposes the `bad_parse` example from Section 11. Without implementing a full pipeline, write a one-page review explaining the defect, its downstream effect, a better parser contract, two tests that distinguish valid zero and invalid text, one safe error message and which component should decide recovery. Compare an invalid quantity with a missing source file: why should they not be treated identically? Draw a three-component text diagram (input → validation → processing) showing the rejection path. Acceptance: accurate distinction, explicit error contract, independent test oracles and no unauthorized recovery. No code solution required; no network or real inventory data.

## 15. Knowledge assessment and independent defense

Answer before rereading the lesson. Do not use AI to produce your answers. Demonstrate rather than just describe where possible.

1. What is the difference between an error condition, a defect and an exception object?
2. Why does `int("-1")` succeed while the quantity validator rejects its result?
3. Explain `ValueError` versus `TypeError` using two concrete inputs.
4. Does creating `ValueError("bad")` raise it? What changes when it is raised?
5. Describe what happens to an assignment and subsequent statements when the right-hand conversion fails.
6. What does the caller do when there is no handler in the called function?
7. Why is a raw traceback unsuitable as a public error response?
8. Why is `return 0` on conversion failure dangerous? Why is `if not quantity` wrong here?
9. Which parts of our grammar are policy choices rather than universal Python rules?
10. Why is retrying an invalid value unchanged not a useful recovery decision?
11. What does a 32-character cap guarantee in this lesson, and what does it not guarantee?
12. How can you prove a test suite is able to detect a boundary bug?

**Teach-back:** explain the propagation example on paper and trace one valid, one malformed, one wrong-type and one out-of-range input. Reimplement a new contract without looking at Section 9 (e.g., exact integer count 2–16, with a text adapter and a fixed safe error message). Write tests before implementation. Ask a reviewer to supply one unseen valid and invalid case from your documented contract; if no reviewer is available, create holdout cases before writing the implementation and keep them separate until the end. Do not claim independent peer review if only you reviewed the code.

## 16. AI-assisted coding verification

Only after an unaided attempt, you may request a review of your solution. Keep your original version and tests. Check every proposed change against the contract; predict its effects before executing it. Do not accept an AI-generated change that coerces wrong types, swallows exceptions, removes a negative test, changes expected values without a contract decision, or replaces a failure with a misleading success. Rerun unchanged tests, add a new negative test and deliberately inject a small safe bug to prove detection. Explain every line and reproduce the critical guard and caller policy without AI. Use no private inputs when sharing code or evidence.

## 17. Completion evidence and mastery gate

Record the following for your own study (do not fill actual results until observed):

| Evidence field | Your record |
|---|---|
| Lesson, date, version and environment | |
| Interpreter version and executable; OS; dependencies (none external) | |
| Scratch script and command | |
| Synthetic case / expected result or exception | |
| Actual result / observed failure | |
| Test pass/fail, regression and mutation results | |
| Correction, limitations and unresolved issues | |
| Independent implementation / teach-back evidence | |
| Status and next review date | |

Before continuing, all critical checks should be satisfied with actual evidence:

- [ ] Entry diagnostic completed independently; prerequisites remediated as needed.
- [ ] Normal and deliberately exceptional examples reproduced and explained.
- [ ] Quantity parser returns exact integers for valid cases; wrong types, empty, nonnumeric, negative and too-large values are rejected with the documented error.
- [ ] Valid zero remains distinguishable from rejection; the caller never uses an unvalidated result.
- [ ] Error messages are actionable and do not echo raw input; unexpected failures propagate.
- [ ] Guided checks pass, both deliberate mutations are detected and the restored suite passes.
- [ ] Independent exercises and unseen cases are implemented, tested and defended without AI assistance.
- [ ] Knowledge assessment and evidence table completed; no unobserved result reported as a pass.

These are lesson-level mastery checks, not the module completion gate or a claim of production readiness. If any fails, reproduce the smallest case, revisit its section or prerequisite, correct the code, rerun the failed and regression cases, and repeat the independent explanation. Mark the lesson not started, in progress, blocked, or passed with observed evidence. Revisit the core contract after a day and after a week.

## 18. Summary and next lesson

Reliable Python functions distinguish a valid return value from an exception, check external representations before applying business rules, and let the caller own context-dependent handling. Exceptions communicate failure; validation defines what is acceptable; clear messages support correction and diagnosis. Never silently replace a rejected value with plausible data.

The next scheduled file is `02-syntax-runtime-and-logic-errors-and-tracebacks.md` in the same subcategory. It explains how to identify and reproduce different failure categories and interpret traceback evidence. Proceed in your learning only after the current lesson's mastery evidence is ready.
