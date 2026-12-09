# 15 — Function Composition and Small Testable Interfaces

## 1. Learning context and objectives

| Curriculum level | Location |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C01-Programming and Computational Thinking Foundations/` |
| Module | `04-Functions-Scope-and-Functional-Programming/` |
| Subcategory | `SC04-Pure-Functions-Composition-and-Design-Verification/` |
| Previous lesson | `14-pure-functions-immutability-and-higher-order-functions.md` |
| Next lesson | `16-assertions-table-driven-examples-and-edge-case-checks.md` |

**Purpose:** Learn to turn a computational problem into cooperating functions whose responsibilities, inputs, outputs, units, failure behavior and ownership are clear. This is the bridge from individual pure functions to reusable, testable business-rule components. The same reasoning later supports service interfaces, data transformations and ML preprocessing.

**Prerequisites:** Module 01 problem decomposition and correctness reasoning; Module 02 strings, integers, tuples, lists and object references; Module 03 conditionals, loops and execution tracing; Module 04 parameters, return values, argument binding, scope, first-class functions and closures; Files 13 and 14 (purity, side effects, immutability and higher-order functions). Revise those lessons if needed. You do not need classes, web frameworks, third-party packages or advanced mathematics.

**Learning sequence:** Understand data flow → trace nested and sequential calls → specify contracts → decompose a problem → design and implement a pipeline → test stages and their integration → isolate I/O → debug a broken pipeline → solve independent variations → defend design decisions.

By the end you should be able to:

- Compose compatible functions in the correct order and explain Python's execution of the calls.
- Specify inputs, outputs, units, preconditions, postconditions, errors, effects and ownership.
- Distinguish useful decomposition from unnecessarily fragmented code.
- Build a deterministic normalize → validate → calculate workflow with an explicit I/O boundary.
- Verify components independently and verify their actual connections together.
- Reason about failure propagation, invalid intermediate values, reuse, cost and maintainability.
- Modify an assumption and independently implement, test and explain the resulting changes.

### Readiness check (before coding)

On paper, explain why `return` is different from `print`, why `True` is not a suitable quantity even though Python treats Boolean values as integers in some contexts, why a string cannot be mutated in place, and what happens when a function raises an exception before its caller receives a value. Predict `abs(-3) + 1`. If you cannot answer, revisit function return values, Python types, guards and File 13. The numeric answer is 4; exceptions interrupt ordinary execution until handled.

## 2. What composition means

A function is a named or otherwise callable operation with a defined behavior. **Function composition** connects the result of one operation to the input of another. A pipeline is an ordered series of processing stages. Its useful property is not the number of stages, but the clarity of the behavior between them.

Imagine a document-processing office: one person standardizes the input form, another checks its completeness, and a third calculates the required fee. Each person has a specific responsibility and a known handoff. If the first person supplies a date in a format the next person cannot understand, the workflow breaks even when each person works correctly in isolation.

```text
input x ──► f ──► intermediate y ──► g ──► output z
             f: A → B                g: B → C
```

For suitable inputs, the mathematical notation `(g ∘ f)(x) = g(f(x))` means apply `f` first and `g` second. Here A, B and C represent the respective domains or sets of acceptable values, not necessarily Python classes. In programming, an intermediate result must satisfy both the next function's type requirements and its semantic requirements. Exceptions, external state and effects make real software more complicated than a total mathematical function.

### 2.1 First example: nested calls versus named steps

Predict both output lines before running this complete script.

```python
def double(value):
    return value * 2


def add_three(value):
    return value + 3


nested = add_three(double(4))
intermediate = double(4)
sequential = add_three(intermediate)
print(nested)
print(sequential)
```

Expected output:

```text
11
11
```

Walkthrough:

| Step | Call or binding | Result |
|---|---|---|
| 1 | `double(4)` | `value` refers to 4 in that call; multiplication yields 8 |
| 2 | Return from `double` | 8 becomes the argument to `add_three` |
| 3 | `add_three(8)` | Its own local `value` refers to 8; addition yields 11 |
| 4 | Return | Caller binds `nested` to 11 |
| 5 | Sequential form | The intermediate binding makes the same data flow explicit |

Python evaluates the callable expression and argument expressions before invoking the outer function. In this example, `double(4)` must finish before `add_three` receives its argument. The outer callable name is resolved before the inner argument expression is evaluated; saying that Python evaluates every part of an outer call only after the inner call would be inaccurate. Each function call has its own execution context; local names from one call do not become locals of the other. Returned objects can remain reachable via the caller. Do not infer specific object allocation or memory addresses from the trace.

The two forms here are equivalent in value because the functions are stable and pure. In general, rewriting a nested expression into separate statements can change when names are resolved or effects occur. Do not assume arbitrary effectful expressions can always be rearranged safely.

### 2.2 Order matters

```python
def double(value):
    return value * 2


def add_three(value):
    return value + 3


print(add_three(double(4)))
print(double(add_three(4)))
```

Expected output:

```text
11
14
```

The first computation is `2 × 4 + 3 = 11`; the second is `2 × (4 + 3) = 14`. Having the same function names and inputs does not guarantee equivalent behavior after reordering. A pipeline that validates a raw string before normalizing it may reject a legitimate input that would have been valid after normalization.

### 2.3 Composition is not limited to nested syntax

Sequential assignment often reads better than deeply nested calls. A function can also return several related values using a tuple, which a caller unpacks to supply multiple parameters to the next function. A coordinator (sometimes called an orchestrating function) connects the steps. It is not a new Python language construct.

A composed callable can be created using the higher-order function concept from File 14:

```python
def compose_two(first, second):
    def combined(value):
        return second(first(value))
    return combined


def trim(text):
    return text.strip()


def lowercase(text):
    return text.lower()


normalize = compose_two(trim, lowercase)
print(repr(normalize("  CPU  ")))
```

Expected output: `'cpu'`.

`combined` captures the bindings `first` and `second` from the enclosing call. Calling the returned function runs them in the specified order. This helper assumes trusted one-argument callables with compatible contracts. It does not check their purity, compatibility, error behavior or resource use. A callback that writes to a file would still write to the file inside a composed function. The explicit coordinator used in the main lab is preferable when stages have different signatures, named intermediate units and important validation rules. Do not create a generic pipeline framework just to avoid writing three readable statements.

### 2.4 Separate computation from effects

```text
Caller / console / file / API (effectful boundary)
             │ raw values
             ▼
     Pure business operation
        normalize → validate → calculate
             │ result or documented exception
             ▼
Caller / output adapter (effectful boundary)
```

The pure operation works with ordinary values, without reading a console or writing to disk. The boundary translates between external interactions and these values. File 13 established why deterministic calculations are simpler to test; here we apply that idea to the relationship between components. The boundary itself also deserves tests. A clean core cannot guarantee a correct console message, status code or input translation.

## 3. Design small, explicit interfaces

An **interface** is the agreed way a caller interacts with a component. A function signature identifies parameters and optional defaults; a contract explains what those parameters mean and what behavior the caller can rely on. A function with two parameters may have a complicated contract. Conversely, a function with several parameters can be clear if they all belong to one coherent task.

| Contract element | What the caller needs to know |
|---|---|
| Purpose | One coherent responsibility, not implementation trivia |
| Inputs | Parameter names, accepted types, ranges and units |
| Preconditions | What must already be true before calling |
| Output | Return type, meaning, units and valid range |
| Postconditions | What is guaranteed on successful completion |
| Failure | What invalid input means and what exceptions or failure values are produced |
| Effects | What is read, printed, written or changed outside the call |
| Ownership | Whether inputs are borrowed, mutated, copied or retained; whether result aliases input |
| Resource expectations | Bounded work, input-size assumptions and important costs |

### 3.1 Types alone are not enough

Consider two integer-valued quantities: a rate in minor currency units per compute unit, and a total number of compute units. Both are `int`, but swapping them in more complicated calculations can silently produce wrong results. A number representing cents is not automatically a number representing dollars. A return value of `0` may be a valid zero charge, not a failed operation.

```python
def calculate_cost(rate_minor_per_unit: int, units: int) -> int:
    """Return a charge in minor units for already validated inputs."""
    return rate_minor_per_unit * units


print(calculate_cost(25, 3))
print(calculate_cost(7, 0))
```

Expected output:

```text
75
0
```

The annotations document the intended types; Python does not automatically enforce them at the call boundary. The simple calculation assumes validated inputs. The signature does not encode non-negativity, currency, the range or the requirement that these parameters come from a trusted validation stage. The docstring and tests must make those rules clear. Later modules develop stronger typing and validation tools.

### 3.2 Ownership and mutation are part of the interface

```python
def append_tag_in_place(tags, tag):
    tags.append(tag)


def with_tag(tags, tag):
    return tags + [tag]


original = ["cpu"]
result = with_tag(original, "gpu")
print(original, result)
print(append_tag_in_place(original, "gpu"))
print(original)
```

Expected output:

```text
['cpu'] ['cpu', 'gpu']
None
['cpu', 'gpu']
```

The first design borrows and mutates the caller's list and has no explicit return statement. The second creates a new outer list (a shallow operation); it is safe from shared nested mutation only under a suitable element contract, such as immutable strings here. If callers assume the in-place operation returns a list, a downstream stage may receive `None` instead. Neither design is universally right: document the intended behavior, use it consistently, and choose based on correctness and resource needs.

### 3.3 Choose a useful boundary, not a line-count target

Cohesion describes how closely a component's responsibilities belong together. Coupling describes dependencies between components. Aim for high cohesion and clear, necessary dependencies. Small functions make testing easier when their behavior can be specified independently; many tiny wrappers with no meaningful responsibility can hide the workflow.

| Design | Appropriate when | Risk |
|---|---|---|
| One cohesive function | A short rule has one clear purpose | Can grow into unrelated I/O and policy decisions |
| Named helper functions | Steps have distinct contracts, reuse or failure modes | Excessive indirection if helpers are trivial and disconnected |
| Explicit coordinator | Ordering, intermediate values and failure handling matter | Can become a large monolith if it also implements all business rules |
| Higher-order composition | Repeated compatible transformation patterns actually exist | Hidden execution, incompatible callbacks, premature abstraction |

A practical test: can you describe the component's job in one precise sentence, predict its outputs without running unrelated components, and replace its implementation while preserving the contract? If not, refine the boundary. This is a heuristic, not a universal rule.

## 4. Guided lab — synthetic compute usage quotation

### 4.1 Environment and safety

Use a new, disposable local directory, for example `lesson15-lab`, created in a location you own. Use Python 3.12 as the instructional baseline or a supported later interpreter. Record the exact output of `python --version` (use `python3` or `py -3.12` if that is how your interpreter is installed). Use the same interpreter for all commands. No package installation, cloud accounts, network requests, secrets, GPU hardware or real billing data are required. Do not run this against a real pricing or payment system. All amounts and rules are synthetic. Save the code blocks exactly in the named files; do not copy Python fence markers or expected outputs into source code.

Shell commands below assume that the terminal is already open in the lab directory. They are not Python REPL commands. On Windows, substitute the appropriate interpreter command if necessary. Check the current folder before executing. Remove only your disposable lab files when finished, after saving your evidence; no destructive recursive command is needed.

### 4.2 Problem statement

Build a local library that quotes a charge for an imaginary compute service. The caller provides a plan label and a number of abstract compute units. Standardize the label, validate the plan and quantity, calculate the total, then display a message only at the I/O boundary.

The compute unit here is an invented integer usage unit, not a GPU-hour, token, FLOP, byte or real vendor billing metric. The minor currency unit is a fictional accounting unit (like a cent). No exchange rate, taxes, rounding policy, provider pricing, or financial transaction is involved.

| Plan code | Rate (minor units per compute unit) |
|---|---:|
| `cpu` | 7 |
| `gpu` | 25 |

Requirements:

- Accept an exact built-in `str` for the raw plan, no more than 64 Unicode code points before normalization. Normalize using `.strip().lower()`; do not remove interior whitespace, transliterate, or silently guess an unknown plan.
- Accept only canonical plan codes `cpu` and `gpu` after normalization. Empty or unknown codes are invalid.
- Accept an exact built-in `int` for units in the inclusive range 0–1,000. Reject `bool`, floats, numeric strings, `None` and other types. The library expects an already typed integer, not console text. A future parser belongs outside the core.
- Return the exact total in integer minor units. A zero quantity is legitimate. No implicit rounding or floating-point arithmetic.
- For invalid input, raise `TypeError` for incorrect types and `ValueError` for violated value constraints. Report the first failing stage in pipeline order, not all possible issues.
- Never calculate a charge for a request that fails validation. Never print, mutate caller-owned input, or contact external services in the core.
- Display one success or rejection line from the adapter. Expected input errors map to status `2`; successful display maps to `0`. Other unexpected errors, including output failures, are not silently converted into validation errors.

### 4.3 Expected behavior before coding

Write your own expected results in your notebook first. Then compare against this manually calculated oracle. An oracle is an independent basis for determining the expected outcome; it must not merely call the implementation again.

| Raw plan | Units | Expected result or failure | Reason |
|---|---:|---|---|
| `" CPU "` | 3 | 21 | 7 × 3 |
| `"gPu"` | 4 | 100 | 25 × 4 |
| `"cpu"` | 0 | 0 | 7 × 0 |
| `"gpu"` | 1000 | 25000 | maximum accepted quantity × 25 |
| `"cpu"` | -1 | `ValueError` | below minimum |
| `"gpu"` | 1001 | `ValueError` | above maximum |
| `"cpu"` | `True` | `TypeError` | exact integer required |
| `"cpu"` | `"3"` | `TypeError` | parser is outside contract |
| `"  "` | 2 | `ValueError` | normalized code is empty |
| `"tpu"` | 2 | `ValueError` | unknown plan |
| `None` | 2 | `TypeError` | plan not a string |
| 65 spaces | 2 | `ValueError` | raw length exceeds limit even if stripping would shorten it |
| `"tpu"` | `True` | `ValueError` | plan validation precedes quantity validation |

There are multiple possible wrong inputs. Choose a documented validation order rather than letting accidental code order become an undocumented interface.

### 4.4 Decompose and specify the interfaces

| Function | Inputs and preconditions | Successful output | Failure and effects |
|---|---|---|---|
| `normalize_plan` | Any input value at the public boundary; exact str, length ≤64 | Trimmed lowercase str, not necessarily valid plan | TypeError / ValueError for raw constraints; no external effects |
| `validate_request` | Canonical code supplied by normalizer (direct calls with noncanonical codes rejected); typed quantity | `(rate_minor_per_unit, units)` tuple of ints with rate 7 or 25 and units 0–1000 | TypeError / ValueError; no external effects |
| `calculate_cost` | Trusted validated rate and quantity, from validator; no independent input checks | Nonnegative int ≤25000 for the two supported plans | Outside contract if called with unvalidated data; no external effects for valid inputs |
| `quote_cost` | Raw plan, typed units; accepts invalid inputs for rejection | Total minor units as int | Propagates input errors from earlier stages; no external effects |
| `show_quote` | Same inputs as public operation; writable console output | Status int 0 or 2; prints exactly one line on handled paths | Handles expected input errors from quote; output failures propagate; writes to stdout |

`calculate_cost` has a trusted precondition, not an enforcement mechanism. Its multiplication is deliberately reusable and does not reimplement plan validation. Do not expose it as an untrusted-input endpoint. The validator is the admission boundary for the rate and quantity pair. Both elements of the tuple are immutable integers, so no mutable state crosses this boundary. The functions do not retain or modify caller objects. For immutable inputs, Python may reuse an object; there is no contract promising fresh identity.

### 4.5 Pseudocode and design diagram

```text
NORMALIZE(raw_plan):
    reject unless raw_plan has exact string type
    reject if raw length exceeds 64
    return stripped, lowercase text

VALIDATE(plan, units):
    reject unless plan has exact string type
    map cpu to rate 7; map gpu to rate 25; reject other codes
    reject unless units has exact integer type
    reject unless 0 <= units <= 1000
    return (rate, units)

CALCULATE(rate, units):
    return rate * units

QUOTE(raw_plan, units):
    plan = NORMALIZE(raw_plan)
    rate, valid_units = VALIDATE(plan, units)
    return CALCULATE(rate, valid_units)

DISPLAY(raw_plan, units):
    try to obtain QUOTE
    on TypeError or ValueError from QUOTE, display rejection and return 2
    otherwise display the total and return 0
```

```text
raw_plan ──► normalize_plan ──► plan ───────┐
                                             ▼
units ─────────────────────────────► validate_request
                                             │
                                 (rate_minor_per_unit, units)
                                             │ unpack
                                             ▼
                                     calculate_cost
                                             │ total_minor
                                             ▼
                                      quote_cost returns
                                             │
                                      show_quote prints

Failures in normalization or validation ──► propagate out of quote_cost
                                            └─► show_quote handles expected errors
```

The diagram shows logical data flow: `show_quote` actually calls `quote_cost` first; `quote_cost` calls the three pure stages in sequence and returns the final value to its caller. An exception prevents subsequent stages on that call. It does not automatically undo prior side effects, which is why the pure core is deliberately effect-free.

### 4.6 Implement the core — `quote_rules.py`

Before copying this reference, implement your own version from the requirements and pseudocode. Compare only after tracing at least one valid and one invalid case.

```python
def normalize_plan(raw_plan: str) -> str:
    """Normalize a bounded raw plan label without validating membership."""
    if type(raw_plan) is not str:
        raise TypeError("plan must be a string")
    if len(raw_plan) > 64:
        raise ValueError("plan is too long")
    return raw_plan.strip().lower()


def validate_request(plan: str, units: int) -> tuple[int, int]:
    """Return the synthetic rate and quantity for a canonical plan."""
    if type(plan) is not str:
        raise TypeError("plan must be a string")
    if plan == "cpu":
        rate_minor_per_unit = 7
    elif plan == "gpu":
        rate_minor_per_unit = 25
    else:
        raise ValueError("unknown plan")

    if type(units) is not int:
        raise TypeError("units must be an integer")
    if not 0 <= units <= 1000:
        raise ValueError("units must be between 0 and 1000")
    return rate_minor_per_unit, units


def calculate_cost(rate_minor_per_unit: int, units: int) -> int:
    """Return minor units; callers must supply the validated rate and units."""
    return rate_minor_per_unit * units


def quote_cost(raw_plan: str, units: int) -> int:
    """Normalize, validate and calculate a synthetic charge without I/O."""
    plan = normalize_plan(raw_plan)
    rate_minor_per_unit, valid_units = validate_request(plan, units)
    return calculate_cost(rate_minor_per_unit, valid_units)
```

Walkthrough:

1. `normalize_plan` guards type before calling string methods. Raw length is checked before normalization, so a huge whitespace-only label is not accepted merely because the normalized result is short. `len(str)` counts code points, not encoded bytes or visual glyphs.
2. `.strip()` removes leading and trailing whitespace; `.lower()` returns a lowercase form. It is not full Unicode normalization and not a guarantee of identifier equivalence. Membership still requires the exact canonical result.
3. `validate_request` independently checks its input type and supported plan. This separates format normalization from business policy. It maps the code to a rate with simple branches. A small fixed policy needs no configuration framework.
4. The quantity check uses `type(units) is int` deliberately. The more common `isinstance(units, int)` would also accept `True` and `False`. Rejecting subclasses is a narrow lab policy, not a general Python recommendation.
5. `return rate_minor_per_unit, units` returns a tuple. The coordinator unpacks it into two names; both values satisfy the calculation's contract.
6. `calculate_cost` multiplies two validated bounded integers. Integer arithmetic produces exact values here, with no currency rounding ambiguity. The caller does not infer failure from zero.
7. `quote_cost` is a thin, readable coordinator. It does not duplicate the implementation of the stages or catch failures just to hide them.

A function's annotations specify intended types but do not automatically enforce the contract. The explicit `if` and `raise` statements are the enforcement used here. `TypeError` indicates a disallowed type; `ValueError` indicates a disallowed value of an otherwise accepted type. The `raise` statement interrupts the usual return path. Full exception handling is developed later; this example introduces only the minimum needed at an I/O boundary.

### 4.7 Trace normal and failing requests

For `quote_cost(" GPU ", 4)`:

| Call / operation | Local bindings or intermediate value | Next action |
|---|---|---|
| `quote_cost` | `raw_plan=" GPU "`, `units=4` | Call normalize |
| `normalize_plan` | type and length accepted; result `"gpu"` | Return string |
| `quote_cost` | `plan="gpu"` | Call validator |
| `validate_request` | rate=25, units=4 | Return `(25, 4)` |
| `quote_cost` | unpack pair into rate=25, valid_units=4 | Call calculation |
| `calculate_cost` | 25 × 4 | Return 100 |
| `quote_cost` | final return | Caller receives integer 100 |

For `quote_cost(" GPU ", -1)`:

| Stage | Outcome |
|---|---|
| Normalize | `"gpu"` |
| Validate plan | rate=25 |
| Validate units type | accepted |
| Validate units range | fails, raises `ValueError` |
| Calculate | not called |
| Quote | no normal return value; exception propagates |

For `quote_cost("tpu", True)`, the unsupported plan is rejected before quantity validation, so the error is `ValueError` rather than `TypeError`. This is intentional and testable. No state is committed by any of the pure stages. This is not a general transaction guarantee for pipelines containing effects.

### 4.8 Implement the I/O adapter — `quote_demo.py`

```python
from quote_rules import quote_cost


def show_quote(raw_plan: str, units: int) -> int:
    """Display the quote or a safe rejection; return an application status."""
    try:
        total_minor = quote_cost(raw_plan, units)
    except (TypeError, ValueError):
        print("Invalid quote request.")
        return 2

    print(f"Quote: {total_minor} minor units")
    return 0


if __name__ == "__main__":
    raise SystemExit(show_quote(" GPU ", 4))
```

Run:

```text
python quote_demo.py
```

Expected output:

```text
Quote: 100 minor units
```

Expected process exit status: 0. `show_quote` returns an ordinary integer, not an automatic process exit code. The script entry point passes it to `SystemExit`. Importing the module does not run the guarded demo. The adapter catches only the two documented input-error types raised within the quote call; the successful output operation is deliberately outside the `try` block. This avoids treating a printing error as invalid input. An unexpected `TypeError` or `ValueError` caused by a defect inside the core could still be misclassified; larger systems may use domain-specific exception types and structured diagnostics. Do not assume this educational adapter is a complete production error-handling strategy.

This is a fixed-input demo, not a user-facing argument parser. It accepts no command-line flags. To observe an invalid case, call `show_quote("gpu", -1)` from a separate scratch script or REPL after importing the function; expect `Invalid quote request.` and returned status 2 (not a process exit unless explicitly passed to `SystemExit`). Avoid printing raw rejected values that could contain sensitive data in real systems.

## 5. Verify small interfaces and integrated behavior

### 5.1 Why both levels of tests are necessary

A unit test exercises a focused component in isolation. A small integration test exercises real cooperating components across their boundaries. Both may run in one local process with no external dependencies. The labels are about scope, not whether a particular tool is used.

Example failure: normalization produces `"gpu"`, validation produces `(25, 4)`, and multiplication works correctly. But the coordinator passes the original `" GPU "` to the validator. Every stage could pass its unit tests while the actual quote operation fails. Conversely, an integrated quote may pass for one input while the normalization helper mishandles another input used by a future caller. Test at both levels.

A meaningful test checks behavior against a separately reasoned expectation, including an error or boundary where appropriate. The following uses built-in `unittest` only as a lightweight verification harness. Its class syntax is scaffolding, not a lesson in object-oriented design. `self.assertEqual` checks observed values against expected values; `self.assertRaises` checks the expected exception type; `subTest` labels individual cases inside a test method. The methods run via the test runner, not by calling them manually. File 16 will develop table-driven verification and assertion semantics in more depth.

### 5.2 Write `test_quote_rules.py`

Predict each expected value before copying or running the tests. In your own work, write the test cases before the implementation where feasible. Use the real imported functions; do not replace them with mocks that always return correct values.

```python
import io
import unittest
from contextlib import redirect_stdout

from quote_demo import show_quote
from quote_rules import (
    calculate_cost,
    normalize_plan,
    quote_cost,
    validate_request,
)


class QuoteTests(unittest.TestCase):
    def test_normalize(self):
        self.assertEqual(normalize_plan("  GPU\t"), "gpu")
        self.assertEqual(normalize_plan("  "), "")
        self.assertEqual(normalize_plan("g pu"), "g pu")
        self.assertEqual(normalize_plan(" " * 61 + "CPU"), "cpu")

    def test_normalize_rejects_invalid_raw_inputs(self):
        with self.assertRaises(TypeError):
            normalize_plan(None)
        with self.assertRaises(ValueError):
            normalize_plan(" " * 65)

    def test_validate_returns_rate_and_quantity(self):
        self.assertEqual(validate_request("cpu", 0), (7, 0))
        self.assertEqual(validate_request("gpu", 1000), (25, 1000))

    def test_validate_rejects_bad_codes(self):
        for code in ("", "tpu", "GPU", "g pu"):
            with self.subTest(code=code):
                with self.assertRaises(ValueError):
                    validate_request(code, 2)
        with self.assertRaises(TypeError):
            validate_request(7, 2)

    def test_validate_rejects_bad_quantities(self):
        for units in (True, False, 3.0, "3", None):
            with self.subTest(units=units):
                with self.assertRaises(TypeError):
                    validate_request("cpu", units)
        for units in (-1, 1001):
            with self.subTest(units=units):
                with self.assertRaises(ValueError):
                    validate_request("gpu", units)

    def test_calculate_in_minor_units(self):
        self.assertEqual(calculate_cost(7, 3), 21)
        self.assertEqual(calculate_cost(25, 4), 100)
        self.assertEqual(calculate_cost(25, 1000), 25000)
        self.assertEqual(calculate_cost(7, 0), 0)

    def test_integrated_valid_quotes(self):
        self.assertEqual(quote_cost(" CPU ", 3), 21)
        self.assertEqual(quote_cost("gPu", 4), 100)
        self.assertEqual(quote_cost("cpu", 0), 0)
        self.assertEqual(quote_cost("gpu", 1000), 25000)

    def test_integrated_failures(self):
        with self.assertRaises(ValueError):
            quote_cost("  ", 2)
        with self.assertRaises(ValueError):
            quote_cost("tpu", True)
        with self.assertRaises(ValueError):
            quote_cost("gpu", -1)
        with self.assertRaises(TypeError):
            quote_cost("cpu", True)
        with self.assertRaises(TypeError):
            quote_cost(None, 2)
        with self.assertRaises(ValueError):
            quote_cost(" " * 65, 2)

    def test_repeatable_and_silent_core(self):
        request = (" GPU ", 4)
        output = io.StringIO()
        with redirect_stdout(output):
            first = quote_cost(*request)
            second = quote_cost(*request)
        self.assertEqual((first, second), (100, 100))
        self.assertEqual(request, (" GPU ", 4))
        self.assertEqual(output.getvalue(), "")

    def test_adapter_success(self):
        output = io.StringIO()
        with redirect_stdout(output):
            status = show_quote("cpu", 0)
        self.assertEqual(status, 0)
        self.assertEqual(output.getvalue(), "Quote: 0 minor units\n")

    def test_adapter_rejection(self):
        for plan, units in (("gpu", -1), (None, 2)):
            with self.subTest(plan=plan, units=units):
                output = io.StringIO()
                with redirect_stdout(output):
                    status = show_quote(plan, units)
                self.assertEqual(status, 2)
                self.assertEqual(output.getvalue(), "Invalid quote request.\n")


if __name__ == "__main__":
    unittest.main()
```

Execute from the lab directory:

```text
python -m unittest -v test_quote_rules
```

Expected summary (the elapsed time varies): `Ran 11 tests` followed by `OK`. Subtests check additional inputs but do not count as separate top-level test methods in that summary. The runner should return exit status 0. Read the actual summary rather than assuming it matches this prediction. `io.StringIO` supplies a text buffer and `redirect_stdout` temporarily redirects stdout within the test scope, restoring it afterward. These are local single-threaded tests; stdout redirection is not an isolation mechanism for concurrent programs. The test only observes stdout, values and the listed failures; it cannot prove absence of every possible side effect. The input-preservation check uses immutable values. Do not claim this establishes safety for arbitrary mutable input or callbacks.

### 5.3 Map test cases to requirements

| Requirement | Independent verification |
|---|---|
| Trim and lowercase, keep interior spaces | `test_normalize` |
| Raw type and size rejection | `test_normalize_rejects_invalid_raw_inputs` |
| Correct rate and preserved quantity | `test_validate_returns_rate_and_quantity` |
| Reject unknown/noncanonical plans | `test_validate_rejects_bad_codes` |
| Exact integer and inclusive limits | `test_validate_rejects_bad_quantities` |
| Correct arithmetic and units | `test_calculate_in_minor_units` |
| Correct stage connection and order | `test_integrated_valid_quotes`, `test_integrated_failures` |
| Repeatable results and no stdout from core | `test_repeatable_and_silent_core` |
| Adapter output and status for valid/invalid | `test_adapter_success`, `test_adapter_rejection` |

These are representative tests, not exhaustive proof. They do not establish every Unicode behavior, resource-failure behavior, or the absence of all hidden effects. The absence of unexpected side effects is also checked by reading the implementation. In particular, the provided tests check invalid results and error types, not direct call counts on every stage. The control-flow trace and code review establish why calculation is not reached on invalid inputs; a later independent test could instrument that property if required.

### 5.4 Debugging drill: introduce and detect a real defect

Work on a copy of the lab files. First run the unchanged suite and save its result. Change only this line in `quote_cost`:

```text
rate_minor_per_unit, valid_units = validate_request(raw_plan, units)
```

This discards the normalized intermediate value. Predict: normalization and validation unit tests remain successful, but composed quotes involving surrounding whitespace or mixed case fail. Run the same tests and examine the traceback: the unknown-plan error arises from `validate_request`, but the root cause is the wrong value at the coordinator boundary. Restore the original line and run the full suite again.

Second drill: change `if not 0 <= units <= 1000:` into `if not 0 < units <= 1000:`. Predict which zero-quantity unit, integration and adapter tests fail. Run, save the failing result, restore and rerun. Never remove a test, change its expected result to match a defect, or replace validation with an unconditional success just to obtain green tests.

Systematic debugging procedure:

1. Reproduce the failure with the smallest known input.
2. Read the error type and call stack; identify the failed contract.
3. Trace the actual values before and after each boundary. Temporary diagnostic output belongs in a scratch caller, not permanently in the pure core.
4. Compare the actual intermediate result with your paper trace.
5. Correct the smallest responsible implementation change.
6. Run the targeted failing test and then the full suite. Retain before/after evidence and explain why the correction is valid.

## 6. Correctness and engineering trade-offs

### 6.1 Reason about correctness without relying on tests alone

For a successful call under the lab contract:

- The normalizer returns a string and does not alter the integer quantity.
- The validator can return only `(7, u)` or `(25, u)` where `u` is an exact integer and `0 ≤ u ≤ 1000`.
- Multiplying a nonnegative quantity by either positive rate yields a nonnegative integer. The largest possible accepted result is `25 × 1000 = 25000`.
- No normal return from the coordinator is possible until all earlier steps return successfully. An exception skips the remaining ordinary statements in that invocation.
- The core returns a value, does not print, and has no mutable external state under normal execution with the documented built-in input types and stable function bindings.

These are contract-based arguments. They assume the functions have not been monkey-patched, the interpreter operates normally, and sufficient resources exist. They are not proofs about every Python object or runtime failure. This small finite pipeline has no unbounded user-controlled loops; its string operations are bounded by the raw input admission policy. A caller could still allocate a huge object before passing it in; the length guard cannot prevent upstream allocation.

### 6.2 Time and space reasoning

Let `n` be the number of code points in an admitted raw plan label and let `m` be the length of the normalized result. For this bounded transformation, a simple cost model counts character scanning and output creation. Trimming and lowercasing perform work proportional to the processed text; lowercasing may change length, and exact implementation details differ. The text processing is modeled as O(n + m) time and O(n + m) possible temporary character storage. The maximum input length is fixed at 64 code points here; Python's Unicode lowercase mappings have bounded expansion for the supported Unicode database, so under this lab's fixed policy text work is bounded. No exact allocated byte count is implied.

The validator compares against two fixed strings and performs bounded numeric checks. After validation, multiplication uses small bounded integers; treating it as O(1) within this fixed domain is appropriate. Arbitrarily large Python integer operations are not universally constant time. With the bounded quantities and plan count, the whole accepted request has a fixed upper bound on this modeled work; the symbolic text cost explains how a generalized version would scale. Output formatting is also bounded by the result range. No latency, memory benchmark or throughput claim is being made.

For `k` sequential stages, total ordinary work is the sum of the work in each stage for its actual input, plus call and orchestration overhead; it is not automatically O(k) if stage work depends on data size. If every stage materializes a new list of `n` elements, repeated copying adds work, and peak memory depends on simultaneously live intermediates. File 14 covered shallow copying. Prefer simple loops or a single cohesive operation if composition adds unnecessary copies or indirection; measure before optimizing.

### 6.3 Failure, abstraction and ownership decisions

| Decision | Advantage | Limitation / trade-off |
|---|---|---|
| Normalize before membership validation | Accept intended alternate casing and outer whitespace | Must still bound and type-check raw input first; normalization cannot grant authorization |
| Pure core + I/O adapter | Deterministic tests without console capture for core functionality | Adapter requires its own tests and failure policy |
| Validated pair handed to calculation | No duplicated business policy; clear unit conversion boundary | Trusted precondition must not be bypassed by external callers |
| Explicit names between steps | Debugging and review are straightforward | Slightly more lines and call overhead than an inlined expression |
| Fixed simple plan branches | Readable and dependency-free | Many evolving plans may justify a separate immutable configuration contract |
| Exact built-in types | Avoids surprising Boolean quantity or subclass behavior in lab | Less flexible than a deliberately designed general numeric interface |
| Exceptions rather than sentinel `0` | Invalid requests cannot be confused with legitimate zero charge | Callers must understand and handle documented failure types |

Keep the validation policy in one authoritative place. If a product later changes its rate or unit range, identify what contract changes, update requirements and independent test expectations deliberately, and review downstream callers. A changed requirement is not the same thing as a refactor. File 17 covers behavior-preserving refactoring and review in more detail.

## 7. Independent practice — implement without AI first

Do not use the reference lab as a copy-and-rename template without thinking. Each task requires a contract table, pseudocode, predicted examples, implementation, test evidence and a short design defense. No complete solutions are supplied. All amounts and data are synthetic. Keep experiments local, bounded and dependency-free. Suggested hint order: reread requirements → trace a single example → consult an official Python reference if needed → request a conceptual hint only after recording your own attempt.

### Exercise A — Temperature report (beginner)

**Objective:** Connect two small pure functions and keep output separate.

**Requirements:** Accept exact built-in `int` Celsius values in [-40, 50], reject other types with `TypeError` and out-of-range values with `ValueError`. Convert to integer Fahrenheit using `F = C × 9 / 5 + 32` only for Celsius values divisible by 5 (reject others explicitly, no rounding). Choose an integer-only implementation for the permitted inputs. Write a separate report adapter, returning 0 for success and 2 for invalid input. Do not print inside conversion or validation.

| Input | Expected result |
|---|---|
| 0 | 32°F |
| 25 | 77°F |
| -40 | -40°F |
| 50 | 122°F |
| 1 | ValueError |
| 55 | ValueError |
| True | TypeError |

**Deliverables:** Two pure functions (validation, conversion), coordinator, output adapter and unit/integration tests. Explain why the arithmetic is exact in the restricted domain. Identify the input/output units at every handoff. Test the displayed success and failure separately.

### Exercise B — Change one compute-quote policy (intermediate)

**Objective:** Independently adapt the guided lab to a new business rule and update the contract and tests before modifying code.

**Requirements:** Add plan `batch` at 11 minor units per compute unit, with a plan-specific maximum of 200 units. Preserve `cpu` and `gpu` rates and 0–1000 limits. Maintain normalization, strict type rejection, validation order, status mapping and no external effects in the core. Do not introduce a new generic framework. Work on a separate copy.

| Input | Expected result |
|---|---|
| `" BATCH "`, 200 | 2200 |
| `"batch"`, 201 | ValueError |
| `"batch"`, 0 | 0 |
| `"batch"`, False | TypeError |
| `"gpu"`, 1000 | 25000 |

**Deliverables:** Revised requirement and interface table, your design, new unit and integration tests, unchanged baseline tests where behavior is preserved, passing full suite and a diff explanation. Compare the complexity and readability of branching versus a data mapping. You are not required to choose the more abstract option. Explain which downstream interfaces remain unchanged and why.

### Exercise C — Normalize and calculate a small batch (intermediate)

**Objective:** Compose a reusable operation over multiple requests while preserving ownership.

**Requirements:** Accept an exact list of at most 20 request tuples, each exactly two items `(raw_plan, units)`; reject wrong container or tuple type with `TypeError`, wrong tuple length or over-limit list with `ValueError`. Reuse the original quote contract for each pair. Return a new list of integer totals in original order. Empty input returns a new empty list. Do not modify the input list or nested contents. Stop on the first invalid request; never return a partial list on failure. No printing or external effects. Process the list sequentially; if earlier pure computations have run, their private results can be discarded safely. This is not an external transaction.

| Input | Expected result |
|---|---|
| `[("cpu", 3), (" GPU ", 4)]` | `[21, 100]` |
| `[]` | `[]`, different outer list identity |
| `[("cpu", 3), ("gpu", -1)]` | ValueError; no normal result |
| `[("cpu",)]` | ValueError |
| `[["cpu", 3]]` | TypeError |
| 21 valid request tuples | ValueError |

**Deliverables:** Explain the container contract and ownership, give loop invariant and termination reasoning, implement the wrapper, test order/empty input/limits/malformed values and input preservation, and estimate time and extra space using `b` for the number of admitted requests. Hint: after processing `i` successful entries, the private result contains exactly the first `i` charges. Explain whether a copied result is necessary here.

### Exercise D — Diagnose an interface mismatch (advanced within this lesson)

**Objective:** Identify a composition defect without changing the intended behavior of working helpers.

Suppose `normalize_plan` returns a canonical string; `validate_request` returns `(rate_minor_per_unit, units)`; `calculate_cost` expects two validated integers. A colleague writes the following sketch:

```text
plan = normalize_plan(raw_plan)
validated = validate_request(plan, units)
return calculate_cost(validated)
```

Predict the failure: does Python receive the two arguments expected by the calculation? Explain why a tuple of two elements is still one positional argument when passed this way. Repair the coordinator without changing any helper contracts. Then devise a second defect where a coordinator returns the normalized string instead of the total. Write a test that catches that error even though the helpers still pass their own tests. Demonstrate failing and restored test runs. Explain why adding a broad exception handler or a fallback zero would conceal a real defect.

**Deliverables:** Original paper traces, tests, minimal corrective changes, regression evidence and a verbal defense of the interface boundaries.

## 8. Common mistakes and review habits

| Mistake | Consequence | Corrective habit |
|---|---|---|
| Confusing return with print | Downstream function receives `None` | Return computational values; display at boundary |
| Reordering normalization and validation | Legitimate requests rejected or malformed inputs mishandled | Document and test intended stage order; check raw bounds first |
| Passing a tuple as if automatically unpacked | Argument-binding error | Explicit unpacking or documented `*` expansion |
| Assuming annotations enforce runtime types | Invalid inputs can reach business logic | Apply explicit checks at the agreed boundary |
| Treating a valid zero as a failure | Incorrect error response | Distinguish `0` from exceptions or explicit failure representations |
| Mixing cents and dollars or tokens and bytes | Numerically plausible but wrong output | Name units and document transformations |
| Duplicating business rules in all layers | Policy drift | Keep one owner of the rule; distinguish trust boundaries from needless repeated checks |
| Testing only helpers | Wiring errors escape | Test actual end-to-end composition as well |
| Testing only the final result | Local boundary bugs escape, diagnosis harder | Test each meaningful helper contract |
| Catching all exceptions or returning a fallback | Genuine defects concealed | Handle expected failures at appropriate boundary; propagate unexpected ones |
| Adding a pipeline framework for three calls | More concepts, indirection and debugging cost | Use explicit calls until a real repeated pattern justifies abstraction |
| Claiming all tests prove purity or production readiness | Unsupported engineering claim | State exactly what the evidence demonstrates |

## 9. Where this matters in professional engineering

The following are architectural mappings, not working implementations of production systems. The purpose is to recognize the same data-flow and contract reasoning in larger systems.

| Discipline | Example composition | Important boundary contract |
|---|---|---|
| Software engineering | Parse request → validate domain input → compute rule → format response | Types, units, errors and side-effect ownership |
| Data engineering | Standardize field → validate schema → derive value | Null policy, field types, reject handling, row ownership |
| ML engineering | Normalize feature input → validate shape/range → apply fitted transformation | Training/inference preprocessing consistency, fixed fitted state, feature order |
| AI engineering | Normalize bounded request → validate supported policy → build request payload | Token/byte units, authorization outside normalizer, effectful provider call separated |
| Backend / DevOps | Parse local settings → validate configuration → derive execution plan | Explicit resource limits; applying changes is separate from calculating a plan |

For ML preprocessing, a fitted transformer can be deterministic for fixed learned parameters but fitting changes learned state. A transformation must use the intended version of the fitted parameters; do not fit on evaluation or inference data merely to reuse a pipeline. For AI services, an external model call is an effectful operation with possible variable output, cost and failures. A deterministic preprocessor cannot make the entire service pure. Advanced model pipelines, networking, concurrency, distributed transactions, production logging and dependency injection are deferred to their designated later modules.

## 10. Independent verification and safe AI-assisted coding

Complete a paper trace and first implementation without AI. If you later use assistance, retain your original attempt and record exactly what was changed and why. Treat generated code as untrusted until you can explain its behavior. Do not provide secrets, private repositories, production billing records or real customer data to tools during this lab. No network access is needed.

For each independent exercise, retain:

- Requirement version, contract table, assumptions and expected outputs written before execution.
- Interpreter version, exact commands and local filenames.
- Your pseudocode and initial implementation; any subsequent diff and explanation.
- Actual normal, boundary and rejection outputs; record mismatches rather than editing expected outcomes to fit.
- Unit and integration test results with exit status, plus a deliberate defect, failed test evidence and successful restoration.
- A short explanation of ownership, units, failure behavior, complexity and why the abstraction level is appropriate.
- AI assistance, if any, and the manual checks performed. Independently reproduce at least one change and one debugging task with assistance disabled.

Suggested evidence record (fill in actual results, not predictions):

| Check | Predicted behavior | Observed behavior | Evidence / action |
|---|---|---|---|
| Valid normalized quote | 100 | Not run | Record actual output |
| Zero units | 0 | Not run | Record boundary result |
| Boolean quantity | TypeError | Not run | Record failing call or test |
| Miswired coordinator | test failure | Not run | Record failure and restoration |
| Independent policy change | per own oracle | Not run | Record implementation and tests |

The provided expected outputs and tests are learning material, not evidence that you have executed or mastered them. Keep your own evidence separate. Avoid deleting tests, introducing overbroad mocks, weakening guards, or changing expectations merely to make a test run pass.

## 11. Knowledge assessment and mastery checkpoint

Answer without looking at the reference implementation, then defend your reasoning in a short oral or written explanation.

1. What is function composition? Give a data-flow diagram for three stages.
2. Why can `g(f(x))` and `f(g(x))` produce different results?
3. In `outer(inner(4))`, when is the outer callable resolved and when is it invoked?
4. Explain the difference between a signature and a contract, using a rate and quantity example.
5. Why must the normalization boundary check raw type and length even though validation follows?
6. Why is an exact integer check appropriate here, and why might it be too restrictive in a different library?
7. Why is `0` not an appropriate error sentinel in the quote system?
8. Explain why the calculation stage has a trusted precondition and how you would protect external callers.
9. What happens when the validator raises `ValueError`? Which subsequent stages run?
10. Why do independently passing unit tests not guarantee correctly wired composition?
11. Give a concrete example of an interface ownership mismatch and how it would affect a downstream operation.
12. When is a generic higher-order composer useful, and when does it make a small workflow harder to maintain?
13. Explain the difference between theoretical processing cost and a measured benchmark.
14. How would you detect a generated solution that silently weakens a boundary check?

### Mastery gate (lesson-local, not a module completion gate)

Pass only when you can independently:

- Explain all core contract, ordering and failure-propagation concepts, with no unresolved correctness misconceptions.
- Produce one working pipeline from a new requirement, including a paper trace and explicit types, units, ownership and errors.
- Complete Exercises A–D, demonstrate meaningful tests at component and integration levels, and show one real defect detected and corrected without AI.
- Demonstrate valid zero, maximum, invalid type and invalid value handling, and that the core does not depend on I/O in the implemented design.
- Explain your abstraction and resource choices without claiming unsupported benchmarks or production readiness.
- Record reproducible evidence; resolve any failed required check before progressing in study.

If you cannot predict the call order, revisit Section 2 and File 14. If you cannot specify a contract, rewrite Section 4.4 from memory and check it against the requirements. If tests pass despite a deliberate wiring defect, repair the test oracle or integration coverage, not the expected behavior. If you rely on AI to explain your code, implement a different small pipeline without AI and repeat the defense.

**Downstream connection:** File 16 formalizes assertions, table-driven examples and edge-case checks; File 17 develops design review and refactoring. The module project later integrates these skills into a reusable business-rule function library. Do not treat this scratch lab as that completed project or as a deployed compute billing service.
