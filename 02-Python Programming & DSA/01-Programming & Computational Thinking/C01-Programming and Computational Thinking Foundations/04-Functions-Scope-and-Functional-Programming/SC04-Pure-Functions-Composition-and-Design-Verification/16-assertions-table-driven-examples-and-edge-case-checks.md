# 16 — Assertions, Table-Driven Examples and Edge-Case Checks

## 1. Learning context and objectives

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**Subcategory:** `SC04-Pure-Functions-Composition-and-Design-Verification/`  
**Scheduled position:** 283/309 (category); 16/26 (module).

This lesson develops the ability to decide whether a function behaves correctly, rather than merely whether it executes. Files 13–15 established predictable functions, state ownership, higher-order functions and small interfaces. Here, you turn those interfaces into independently checkable behavior. File 17 will use this evidence as the baseline for reviewing and refactoring functions. Later testing modules will deepen framework usage, fixtures, mocking, coverage and test architecture.

### Prerequisites

- Module 01: requirements, pseudocode, correctness reasoning and counterexamples.
- Module 02: integer arithmetic, floor division, comparisons, Boolean values, tuples, lists, equality and types.
- Module 03: conditions, guards, iteration and trace tables.
- Module 04, Files 01–15: function calls, return values, exceptions at an introductory level, purity, immutable values and explicit interfaces.
- Computer Fundamentals: local terminal commands, paths and process exit status.

Use Python 3.12-compatible syntax. The examples require only the standard library, except for the explicitly optional pytest bridge. Run `python --version` first (or use `python3` consistently if that is your installed command). On Windows the launcher `py -3.12` is another option if Python 3.12 is installed. Run in a new local scratch directory, not inside an existing project. Use only synthetic inputs; no network, credentials, purchases, elevated privileges or real billing operations are needed.

### What you should be able to do

By the end you should independently:

1. Define an expected result from a written contract before running code.
2. Explain `assert` execution, `AssertionError`, truth testing and optimization.
3. Separate diagnostic assertions, business validation and automated test checks.
4. Derive normal, boundary, invalid-type and invalid-value cases from requirements.
5. Build and trace a table-driven test loop, including exception cases.
6. Use `unittest` subtests for diagnostics and verify that a deliberately faulty implementation fails.
7. Explain what your test suite proves and what it does not prove.
8. Modify a rule and its independently derived test cases without AI assistance.

**Study order:** predict → trace → implement → run → investigate failure → repair → rerun → independently extend → explain. Do not simply copy a green test suite.

**Readiness check:** What does `return 0` mean? How does `==` differ from `is`? Why does a function that prints a correct answer not necessarily return it? What happens when a function raises `ValueError`? If you cannot explain these, revisit Files 01–03 and 13–15 before starting the lab.

## 2. From expected behavior to verification

Imagine a function that calculates the final price after a discount. It runs successfully and returns `900`. Is it correct? Without a specified original price, currency unit, eligibility threshold and rounding rule, you cannot tell.

A **contract** defines acceptable inputs, outputs, errors and relevant side effects. A **test case** supplies a particular input and an expected observable outcome. An **oracle** is the independent reasoning, specification, calculation or trusted reference used to determine that expected outcome. The actual outcome comes from execution of the function under test.

```text
Written rule ───> Hand calculation / expected exception ───> Expected
                                                               |
Test input ─────> Function under test ──────────────────────> Actual
                                                               |
                                            Compare expected and actual
                                                               |
                                                    Pass or fail
```

A test is evidence about the cases it exercises. One successful case cannot prove that every possible input behaves correctly. A counterexample, however, can disprove a universal claim of correctness.

| Term | Example | Purpose |
|---|---|---|
| Preconditions | Price is a validated nonnegative integer | Describe admissible input |
| Postconditions | Returned price is between zero and original price | Describe guaranteed output |
| Invariant | A running total remains nonnegative for nonnegative entries | Describe a property that holds throughout relevant execution |
| Normal case | Price well above a discount threshold | Demonstrate typical behavior |
| Boundary case | Exactly at the threshold | Check decision edges |
| Negative test | Invalid price such as `-1` | Verify correct rejection |
| Regression test | Reproduce a previously fixed threshold error | Detect recurrence |

Negative tests are not supposed to fail when the implementation correctly rejects the input. A test passes if the specified exception occurs. An unexpected exception is a failure of the test expectation, not proof of successful rejection.

### 2.1 First runnable example: expected values are written first

Save as `first_check.py`.

```python
# file: first_check.py

def total_price(unit_price, quantity):
    return unit_price * quantity


# These examples have a trusted, nonnegative integer input precondition.
expected = 21  # Independent hand calculation: 7 + 7 + 7
actual = total_price(7, 3)
assert actual == expected, f"expected {expected}, got {actual}"
assert total_price(7, 0) == 0
print("Two learning checks passed")
```

Run `python first_check.py`. Expected output: `Two learning checks passed`.

The call binds `unit_price` to 7 and `quantity` to 3. Multiplication computes 21 and returns it. The comparison produces `True`; execution proceeds. The second case checks zero separately. This tiny helper does not validate inputs and must not be exposed as a validated public interface. The assertions in this file are learning checks, not enforcement in the helper.

## 3. Python assertions: syntax, execution and limitations

### 3.1 Forms and runtime behavior

The syntax is `assert condition` or `assert condition, message`. An assertion is a statement, not a function. Under ordinary execution, Python evaluates the condition and tests its truth value. If truthy, control continues. Otherwise it raises `AssertionError`; if the optional message expression is present, it is evaluated on the failure path. The statement has no return value to assign.

For the usual built-in bindings, its behavior can be understood as checking the condition only when `__debug__` is true, then raising `AssertionError` if it is false. This is an explanatory model, not an instruction to redefine built-in names.

```text
Assert enabled?
  no  ──────────────────────────> Next statement
  yes ──> Evaluate condition
             truthy ────────────> Next statement
             falsy  ──> Evaluate optional message
                        Raise AssertionError
```

An expression can be truthy without being the actual Boolean `True`: nonempty strings and nonzero integers are examples. Empty strings, zero and empty collections are falsy. If you require a specific value or type, test that specific contract, not generic truthiness.

Save as `assert_demo.py`.

```python
# file: assert_demo.py

count = 0
assert count == 0  # True, even though count itself is falsy.
print("zero is a valid count")

try:
    assert count > 0, "count must be positive for this demonstration"
except AssertionError as error:
    print(type(error).__name__, str(error))

print("demonstration finished")
```

Expected normal output:

```text
zero is a valid count
AssertionError count must be positive for this demonstration
demonstration finished
```

`try` runs a block in which an exception might occur. `except AssertionError` handles this particular type and binds the exception to `error`. This deliberately handled failure is for learning; normally let a failed test surface. A condition that itself raises another exception does not magically become `AssertionError`. For instance, dividing by zero inside the condition raises `ZeroDivisionError` in normal execution. An exception in the message expression can also interrupt the assertion failure path.

### 3.2 Assertions can disappear

In CPython, optimization requested by `-O` omits assertion code and sets `__debug__` to false; `-OO` additionally removes docstrings. The `PYTHONOPTIMIZE` environment setting can also request optimization. A test command that relies on bare asserts should be run without optimization. This setting is not a general promise that every program becomes faster.

Save this **intentionally unsafe educational contrast**, `optimization_demo.py`. It performs no external operation. Never copy `unsafe_validate` into a real interface.

```python
# file: optimization_demo.py

def unsafe_validate(quantity):
    assert type(quantity) is int and quantity >= 0, "invalid quantity"
    return quantity


def safe_validate(quantity):
    if type(quantity) is not int:
        raise TypeError("quantity must be an integer")
    if quantity < 0:
        raise ValueError("quantity must be nonnegative")
    return quantity


def demonstrate(label, function):
    try:
        result = function(-1)
    except (AssertionError, ValueError) as error:
        print(label, "rejected", type(error).__name__)
    else:
        print(label, "accepted", result)


print("debug:", __debug__)
demonstrate("unsafe", unsafe_validate)
demonstrate("safe", safe_validate)
```

Run `python optimization_demo.py`, then `python -O optimization_demo.py`. Predict both before executing.

| Output line | Ordinary execution | Optimized execution |
|---|---|---|
| Debug | `debug: True` | `debug: False` |
| Unsafe check | `unsafe rejected AssertionError` | `unsafe accepted -1` |
| Safe check | `safe rejected ValueError` | `safe rejected ValueError` |

The second command does not remove the explicit `if` and `raise`. Required validation must run in either mode. The `safe_validate` example validates only type and lower bound; the later lab adds a domain-specific upper limit.

### 3.3 Never place required work inside an assertion

Save `assert_effect_demo.py`. This illustrates an anti-pattern in a harmless in-memory setting, then its correction.

```python
# file: assert_effect_demo.py

items = []
assert items.append("demo") is None  # BAD: required append is inside assert.
print("dependent state:", items)

corrected = []
corrected.append("demo")  # Required operation is unconditional.
assert corrected == ["demo"]  # Optional diagnostic only.
print("corrected state:", corrected)
```

Under normal execution both lists contain `demo`. With `python -O assert_effect_demo.py`, the first list is empty; the second still contains `demo`. `append` modifies the list and returns `None`. Never make required writes, validation, authorization, resource release or other necessary operations depend on assertion evaluation. Do not hide required state changes inside the optional message either.

### 3.4 Choosing the right check

| Situation | Appropriate mechanism | Reason |
|---|---|---|
| External price, API parameter or user input | Explicit guard and exception/error result | Must always reject invalid data |
| Authentication, authorization or quota enforcement | Explicit policy check | Security cannot depend on debug mode |
| Trusted internal invariant, diagnostic only | `assert` | Detect a programmer mistake during debugging |
| Tiny local learning example | Bare `assert` under normal execution | Quick comparison and immediate failure |
| Repeatable automated suite | Test framework assertions | Clear reports, multiple cases and failure status |
| Required internal safety condition | Explicit guard with documented failure | Needed even in optimized execution |

An internal assert must not replace a check needed for correctness or safety. Whether a helper can rely on a precondition depends on its documented callers and trust boundary. A pure function can still raise an exception for invalid inputs. Determinism does not mean every call returns normally.

Avoid `assert (condition, message)` — the parentheses form a nonempty tuple, which is truthy irrespective of the condition (Python may warn). Correct syntax: `assert condition, message`. `assert result` is also inadequate if zero is valid. For floating-point tests, use a justified tolerance instead of blindly comparing approximate calculations for exact equality; that topic is not needed in today's integer lab.

## 4. Designing a table-driven suite from a contract

### 4.1 Problem: synthetic discount at a price threshold

**Difficulty:** guided beginner-to-intermediate. **Goal:** verify an integer business rule with independently calculated expectations, both sides of boundaries, and correct rejection of wrong types and values.

Create a local `lesson16_lab/` directory containing the five files used in §§5–8:

```text
lesson16_lab/
├── price_rules.py
├── check_prices.py
├── test_price_rules.py
├── test_optimization_guard.py
└── test_prices_pytest.py  # optional framework bridge
```

The four earlier demonstration scripts can live in a separate scratch directory. These are lesson-local files, not additions to the authoritative curriculum tree. No dependencies beyond Python for the required path. The optional pytest path uses an already installed, approved environment; installing a package is not a completion requirement.

**Contract:** `final_price(price_minor: int) -> int`.

- `price_minor` must be an exact built-in `int` in the inclusive range 0–10,000. Reject Boolean values, floats, numeric strings, `None` and subclasses; do not coerce them. This strict type policy is deliberate for this exercise.
- Units are synthetic integer minor currency units, not real prices. No conversion, tax or external service.
- A price below 1,000 receives no discount. A price at or above 1,000 receives a 10% discount, rounded down to a whole minor unit. Subtract that rounded-down discount from the original price.
- Return an exact built-in integer. Zero is valid. The result cannot exceed the input or be negative for accepted inputs.
- Wrong type raises `TypeError`. An exact integer outside the allowed interval raises `ValueError`. No mutation, I/O or hidden state.

The formula is deliberately specified as *round the discount down*, not *round the final price down*:

```text
If 0 <= p < 1000: result = p
If 1000 <= p <= 10000: result = p - floor(p / 10)
```

In Python, `p // 10` implements the second formula's discount for the admitted nonnegative integers. At 1,001, the exact discount before rounding is 100.1; round the discount to 100 and return 901. Rounding the final price down instead would give 900, a different policy. Avoid binary floating-point entirely here.

### 4.2 Partition the domain

An equivalence partition groups inputs that are expected to follow the same rule. Boundary-value analysis selects representative inputs at and around decision boundaries. These are test-design techniques, not a proof that all members of a partition behave identically in faulty software.

```text
Rejected          Accepted: no discount        Accepted: discount      Rejected
     ... -2 -1 | 0 1 ... 998 999 | 1000 1001 ... 9999 10000 | 10001 ...
               ^ minimum         ^ eligibility threshold    ^ outside maximum
```

Wrong types are a separate partition; they need not be placed on the integer number line. A boundary case may be valid or invalid. Test below, at and above each meaningful boundary where possible. The change at the threshold means this particular result is NOT globally monotonic: 999 costs 999, while 1,000 costs 900. Do not invent a monotonicity requirement.

### 4.3 Prepare expected results before implementation

Cover the following reference cases, then add your own independent cases. Hide the implementation while working out the expectations. All valid rows use integer inputs and outputs.

| ID | Input | Expected result | Independent reason |
|---|---:|---:|---|
| V01 | 0 | 0 | Lower limit; no discount |
| V02 | 1 | 1 | Just above lower limit |
| V03 | 500 | 500 | Typical ineligible price |
| V04 | 999 | 999 | Just below threshold |
| V05 | 1000 | 900 | Threshold; discount 100 |
| V06 | 1001 | 901 | Just above threshold; discount 100 |
| V07 | 1009 | 909 | Last price before discount increases |
| V08 | 1010 | 909 | Discount increases to 101 |
| V09 | 1234 | 1111 | Discount 123 |
| V10 | 9999 | 9000 | Discount 999 |
| V11 | 10000 | 9000 | Upper limit; discount 1000 |

| ID | Input (Python notation) | Expected exception | Reason |
|---|---|---|---|
| N01 | `-1` | `ValueError` | Immediately below zero |
| N02 | `10001` | `ValueError` | Immediately above maximum |
| N03 | `True` | `TypeError` | Boolean not accepted as exact int |
| N04 | `False` | `TypeError` | Falsy Boolean still not an int under policy |
| N05 | `1000.0` | `TypeError` | Float, not integer object |
| N06 | `"1000"` | `TypeError` | Parsing is outside interface |
| N07 | `None` | `TypeError` | Missing value |
| N08 | `[]` | `TypeError` | Unsupported collection |

Python's `bool` is a subclass of `int`, so `isinstance(True, int)` would admit it. Equality can also mask type defects: `True == 1` and `900.0 == 900` are both true. When exact type matters, verify it separately. Type annotations alone do not reject inputs.

### 4.4 Pseudocode before Python

```text
FUNCTION final_price(p)
    IF p is not exactly a built-in integer
        REJECT with TypeError
    IF p is outside inclusive range [0, 10000]
        REJECT with ValueError
    IF p < 1000
        RETURN p
    discount = integer quotient of p divided by 10
    RETURN p - discount
```

Verification pseudocode:

```text
FOR each valid row
    compute actual from the implementation
    compare actual to the independent expected value
    compare the actual type to the contract
FOR each invalid row
    call function and require the specified exception
    fail if it returns normally or raises an incompatible exception
```

Do not compute expected results by calling `final_price` itself, copying its branch logic into every test or replacing expectations with observed values when a test fails. A separate, mathematically justified oracle can be useful for large finite domains; the manually derived boundary cases remain essential.

## 5. Guided implementation and learning assertions

### 5.1 Implement `price_rules.py`

Attempt the pseudocode independently before looking at this solution.

```python
# file: price_rules.py

def final_price(price_minor: int) -> int:
    """Return a synthetic discounted price for an exact int in [0, 10000]."""
    if type(price_minor) is not int:
        raise TypeError("price must be an integer")
    if not 0 <= price_minor <= 10000:
        raise ValueError("price must be between 0 and 10000")
    if price_minor < 1000:
        return price_minor
    discount_minor = price_minor // 10
    return price_minor - discount_minor
```

The type guard comes first, before comparisons that could raise a different error or admit a Boolean. The bounded range guard limits the domain. An early return handles the no-discount branch. The final two lines have no side effects and perform exact integer arithmetic. The function deliberately has no debug asserts because its required checks must never disappear.

### 5.2 Trace the code

| Input | Type valid? | Range valid? | `p < 1000`? | Discount | Outcome |
|---|---|---|---|---|---|
| 0 | yes | yes | yes | not computed | return 0 |
| 999 | yes | yes | yes | not computed | return 999 |
| 1000 | yes | yes | no | 100 | return 900 |
| 1001 | yes | yes | no | 100 | return 901 |
| 10001 | yes | no | not evaluated | not computed | `ValueError` |
| `True` | no | not evaluated | not evaluated | not computed | `TypeError` |

For 1,001, the parameter binds to the input integer. `discount_minor` binds to the result of floor division, 100. Subtraction returns 901; the original integer is immutable. The function does not change caller-owned state. Different calls have separate local bindings.

### 5.3 Implement `check_prices.py`

This is a small, fail-fast, normal-mode learning script, not a replacement for the durable suite in §6.

```python
# file: check_prices.py
from price_rules import final_price


def main():
    if not __debug__:
        raise RuntimeError("Run learning assertions without optimization")
    cases = [
        ("zero", 0, 0),
        ("below-threshold", 999, 999),
        ("at-threshold", 1000, 900),
        ("above-threshold", 1001, 901),
        ("maximum", 10000, 9000),
    ]
    for case_id, price, expected in cases:
        actual = final_price(price)
        assert type(actual) is int, f"{case_id}: wrong result type"
        assert actual == expected, f"{case_id}: {actual} != {expected}"
        print(case_id, "PASS")
    print(f"{len(cases)} learning cases passed")


if __name__ == "__main__":
    main()
```

Run `python check_prices.py`. Expected output: five case IDs each followed by `PASS`, then `5 learning cases passed`. The loop unpacks each tuple into three names. It does not mutate the table. The failure message identifies the exact row. If a row fails, later rows are not reached. This trade-off is acceptable for a quick learning check, less useful for reporting many independent failures.

Try `python -O check_prices.py`: the explicit optimization guard raises `RuntimeError` rather than reporting misleading success. Do not replace that guard with an assert. The import guard prevents running the demonstration simply by importing its module.

## 6. Automated verification with the standard library

`unittest` is available in the Python standard library. Use a small test class as a container; the complete class and inheritance model will be taught later. `self.assertEqual(actual, expected)` checks equality; `self.assertIs(type(actual), int)` checks identity of the type object. `self.assertRaises(TypeError)` as a context manager checks that the enclosed operation raises the expected exception class or a subclass. If exact exception class is part of the contract, inspect the captured exception separately. Here we require the specified family of exception, not its exact message or class identity.

`with self.subTest(case_id=case_id)` labels each iteration and allows other subtests to run after an ordinary failure when not using fail-fast mode. This improves diagnostics over a bare assert loop. `unittest` assertion methods are ordinary calls, not Python `assert` statements, so these checks are not removed by `-O`. That does not imply arbitrary production code or every possible test suite is safe under optimization.

### 6.1 Implement `test_price_rules.py`

```python
# file: test_price_rules.py
import unittest
from price_rules import final_price


class PriceTests(unittest.TestCase):
    def test_valid_cases(self):
        cases = [
            ("V01", 0, 0), ("V02", 1, 1), ("V03", 500, 500),
            ("V04", 999, 999), ("V05", 1000, 900),
            ("V06", 1001, 901), ("V07", 1009, 909),
            ("V08", 1010, 909), ("V09", 1234, 1111),
            ("V10", 9999, 9000), ("V11", 10000, 9000),
        ]
        for case_id, price, expected in cases:
            with self.subTest(case_id=case_id):
                actual = final_price(price)
                self.assertIs(type(actual), int)
                self.assertEqual(actual, expected)

    def test_invalid_values(self):
        for case_id, price in [("N01", -1), ("N02", 10001)]:
            with self.subTest(case_id=case_id):
                with self.assertRaises(ValueError):
                    final_price(price)

    def test_invalid_types(self):
        cases = [
            ("N03", True), ("N04", False), ("N05", 1000.0),
            ("N06", "1000"), ("N07", None), ("N08", []),
        ]
        for case_id, price in cases:
            with self.subTest(case_id=case_id):
                with self.assertRaises(TypeError):
                    final_price(price)

    def test_int_subclass_rejected(self):
        class SpecialInt(int):
            pass
        with self.assertRaises(TypeError):
            final_price(SpecialInt(1000))

    def test_repeatability(self):
        first = final_price(1234)
        final_price(999)
        self.assertEqual(final_price(1234), 1111)
        self.assertEqual(first, 1111)

    def test_invariants_on_representative_inputs(self):
        for price in (0, 1, 999, 1000, 1001, 1234, 10000):
            with self.subTest(price=price):
                result = final_price(price)
                self.assertTrue(0 <= result <= price)


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_price_rules`. Expect six test methods and an `OK` summary; durations may vary. The eleven valid and eight invalid table rows are not nineteen separate test methods. A method can contain multiple subtests. A passing suite requires all collected methods and applicable subtests to pass. A single unexpected failure or error makes the command unsuccessful.

The subclass in the fourth method is a small demonstration that `isinstance` and exact-type policies differ, not an invitation to study inheritance prematurely. The repeatability check interleaves an unrelated call to expose some stateful behavior; it cannot by itself prove absence of all hidden state. The invariant is necessary but insufficient: a function returning zero for every input satisfies the numeric range while violating the actual pricing rule.

### 6.2 Explicitly check that validation survives optimization

Create `test_optimization_guard.py`. This deliberately launches a second local Python process, not an external service. The test invokes the same interpreter that is running the suite. All arguments are fixed strings. Do not substitute untrusted text into executable code; `-c` executes Python code. No shell is involved, and the subprocess has a ten-second timeout.

```python
# file: test_optimization_guard.py
import subprocess
import sys
import unittest
from pathlib import Path


class OptimizationTests(unittest.TestCase):
    def test_invalid_input_rejected_under_optimization(self):
        snippet = (
            "from price_rules import final_price\n"
            "import sys\n"
            "if __debug__:\n"
            "    sys.exit(3)\n"
            "try:\n"
            "    final_price(-1)\n"
            "except ValueError:\n"
            "    sys.exit(0)\n"
            "else:\n"
            "    sys.exit(2)\n"
        )
        result = subprocess.run(
            [sys.executable, "-O", "-c", snippet],
            cwd=Path(__file__).resolve().parent,
            capture_output=True,
            text=True,
            timeout=10,
            check=False,
        )
        self.assertEqual(result.returncode, 0, result.stderr)


if __name__ == "__main__":
    unittest.main()
```

This is a scaffolded example of process-level regression testing, not a full subprocess tutorial. If the child is optimized and rejects -1 with `ValueError`, it exits 0. Normal return exits 2; unexpectedly enabled debug mode exits 3; another unhandled exception normally exits nonzero. The parent checks exit status. The child does not rely on a bare assertion to prove rejection.

Run the complete required suite:

```bash
python -m unittest -v test_price_rules test_optimization_guard
python -O -m unittest -v test_price_rules test_optimization_guard
```

Expected: seven test methods in each run, `OK`. If process creation is unavailable in a restricted environment, mark this test blocked, do not silently remove it. The other six methods can still be run separately. Keep the optimization demonstration as additional evidence.

### 6.3 Requirements traceability

| Requirement | Evidence |
|---|---|
| Minimum and zero permitted | V01–V02, negative N01 |
| No discount before threshold | V03–V04 |
| Inclusive threshold and round-down discount | V05–V09 |
| Maximum and rejection above | V10–V11, N02 |
| Strict type policy | N03–N08, subclass case |
| Return type | Type check on each valid row |
| Predictable behavior | Interleaved repeatability test and code review |
| Range postcondition | Representative invariant tests |
| Required validation independent of `assert` | Optimized suite and child-process test |

Do not use `except Exception: pass` to check rejection. Such a block would accept unrelated programming errors. Also avoid placing an assertion intended to fail inside a `try` block that catches the same error without checking why it occurred. Keep the smallest relevant call inside `assertRaises` so an unrelated exception cannot satisfy the expectation.

## 7. Debugging, deliberate defect detection and restoration

Run the baseline suite first and record the result. Make a separate disposable copy of the lab, preserve the original and do not edit the tests or expectations during the defect experiment.

| Defect to introduce (one at a time) | Expected detecting evidence | Reason |
|---|---|---|
| Change `price_minor < 1000` to `price_minor <= 1000` | V05 | Threshold price incorrectly receives no discount |
| Change `0 <= price_minor` to `0 < price_minor` | V01 and range invariant | Valid zero is rejected |
| Replace exact type guard with `if not isinstance(price_minor, int)` | N03, N04 and subclass case | Booleans and subclass now admitted |
| Replace explicit range guard with `assert 0 <= price_minor <= 10000` | N01, N02 and optimization guard | Exception contract changes; optimized code no longer rejects |

For each defect:

1. Predict the failed row, actual value or exception before executing.
2. Run the full required suite and record nonzero exit status and failure evidence.
3. Read the traceback from the failing test to the relevant function; distinguish an assertion mismatch from an unexpected exception.
4. Trace the inputs and branch comparison manually.
5. Restore the original implementation, verify the test file has not changed, and rerun the full suite.
6. Explain why a weaker test, such as only checking 500 and 1,234, misses the inclusive-threshold error.

If a deliberately incorrect implementation passes, investigate the test coverage, oracle, test collection or wrong module import. Do not report successful defect detection merely because you expected failure. A syntax error in a mutant is not the targeted semantic defect detection; ensure the faulty version actually loads and executes.

## 8. Optional bridge: pytest parametrization

The core lab requires no third-party packages. If an approved local pytest installation is available, record its actual version (`python -m pytest --version`). Do not install anything merely to complete the core lesson. A later module owns full pytest practice.

Parametrization creates separately identifiable test invocations from rows. `pytest.param` supplies explicit IDs, and `pytest.raises` checks exception behavior. This makes individual cases easier to select and diagnose. The basic syntax is shown here; decorators are taught more deeply later.

```python
# file: test_prices_pytest.py
import pytest
from price_rules import final_price


@pytest.mark.parametrize(
    "price,expected",
    [pytest.param(0, 0, id="zero"),
     pytest.param(999, 999, id="below"),
     pytest.param(1000, 900, id="at"),
     pytest.param(1001, 901, id="above"),
     pytest.param(10000, 9000, id="maximum")],
)
def test_final_price(price, expected):
    actual = final_price(price)
    assert type(actual) is int
    assert actual == expected


@pytest.mark.parametrize(
    "price,error_type",
    [pytest.param(-1, ValueError, id="negative"),
     pytest.param(10001, ValueError, id="too-large"),
     pytest.param(True, TypeError, id="boolean"),
     pytest.param("1000", TypeError, id="text")],
)
def test_rejection(price, error_type):
    with pytest.raises(error_type):
        final_price(price)
```

Run `python -m pytest -q test_prices_pytest.py` without optimization. Expect nine collected cases to pass. This is a subset translation, not a replacement for the full required suite. Pytest can rewrite assertions in collected test modules to provide richer reporting; that does not make bare assertions a reliable validation mechanism in application code. Do not run unrestricted discovery if pytest is absent and the optional file exists; use the explicit standard-library test commands in §6.

## 9. Reasoning about correctness and costs

### 9.1 Why the implementation is reasonable

For every admitted integer p in [0, 999], the first branch returns p. For every admitted p in [1000, 10000], the discount d = floor(p/10) is nonnegative and no larger than p. Hence p - d is an integer between zero and p. The inclusive threshold and rounding follow the written policy. Wrong types and integers outside the domain are rejected before the calculation. These arguments establish intended behavior for the simple reference implementation when combined with the specified Python semantics. Tests support that reasoning but are not a substitute for it.

There are exactly 10,001 valid integer values in the finite exercise domain (10,000 - 0 + 1). Exhaustively checking that domain is feasible as an additional exercise. It does not exhaust all invalid Python objects, runtime states or future changes in requirements. A test oracle for exhaustive checks must still be independent of the implementation. For example, for eligible nonnegative p, the integer equivalent of rounding the final *unrounded* 90% price up is `(9 * p + 9) // 10`; verify this algebraically before using it as a secondary oracle. It is not the same as rounding the final price down.

### 9.2 Time and space

For this bounded integer contract, each valid call uses a fixed number of integer operations and fixed-size bounded values: O(1) time and auxiliary space within the stated domain. Python integers in general are arbitrary precision, so do not extend this claim to unbounded integer bit lengths. Validation of wrong types here uses exact type identity, not caller-provided comparison methods.

For n fixed-size cases, a sequential table loop uses O(n) time and O(n) space for the materialized table, with O(1) additional working space for the loop's local bindings and result (excluding stored reporting). Framework collection, failure traces and captured output can allocate extra memory. Pytest parametrization generally creates multiple collected test items; `unittest` subtests operate within one test method. No benchmark or performance comparison is implied. The fixed-size child process test has startup overhead and a timeout; it is unnecessary for each table row.

Prefer small explicit boundary tables for clear diagnosis, plus selected broader checks when justified. A huge random suite can be slow, non-reproducible or weak if its oracle is wrong. A finite exhaustive check is useful for this tiny domain, but an independent specification and representative negative cases are still necessary.

## 10. Independent practice — write your own solution before AI assistance

All four exercises use a fresh scratch file or disposable copy, Python standard library, bounded synthetic inputs, no network and no real financial decisions. For each exercise, submit the contract, handwritten expected table, pseudocode, complete implementation or test file as appropriate, actual terminal output, negative-case evidence and a short explanation. Expected outcomes below are examples, not complete test suites. Solutions are intentionally withheld.

### A. Quantity cap — beginner

**Purpose:** distinguish zero, upper limit and invalid input. Implement `allowed_quantity(quantity)` that returns the same exact built-in integer if it is between 0 and 50 inclusive. Wrong types raise `TypeError`; out-of-range integers raise `ValueError`. No coercion or mutation. Use explicit guards, never bare assert for validation.

Representative cases: 0 → 0, 50 → 50, -1 → `ValueError`, 51 → `ValueError`, `False` → `TypeError`, `"3"` → `TypeError`.

Decompose: classify type → check range → return. Hint 1: type before range. Hint 2: test one step on either side of each endpoint. Create a table-driven `unittest` test file with at least eight justified rows and exact result-type checks. Verify the suite detects an incorrect exclusive upper bound. Complexity is constant for the bounded domain. Acceptance: every valid case returns the original value, all invalid cases are rejected in normal and optimized execution, and the mutant fails before restoration.

### B. Change one price policy — intermediate

**Purpose:** derive a new oracle from changed requirements instead of preserving obsolete expectations. In a disposable copy of the guided lab, change the eligibility threshold to 1,500. Keep all other contracts and the rounding rule unchanged. Do not edit the authoritative lesson or File 15. First compute your new table, then modify the implementation and explain which old rows need new expectations.

Representative cases: 1499 → 1499, 1500 → 1350, 1501 → 1351, 0 → 0, 10001 → `ValueError`. Include rounding boundaries, maximum, wrong type and a test that distinguishes the old and new policies. Hint: the old threshold must no longer trigger a discount. Document which rule changed and why old expectations are not valid for the revised contract. Complexity remains constant in the bounded domain. Acceptance: pre-change implementation fails the new contract test; revised implementation passes the new suite, including optimized validation and unrelated unchanged behavior.

### C. Regression tests for File 15's quote interface — intermediate

**Purpose:** build tests from an existing interface, without duplicating its implementation. Reuse an unmodified local copy of `quote_rules.py` from File 15. If it is missing, reconstruct it only from the supplied File 15 reference and label that provenance; do not invent a different interface.

File 15 contract reminder: `quote_cost(raw_plan, units)` normalizes an exact string of at most 64 code points by strip and lower, admits only `cpu` (rate 7) and `gpu` (rate 25), and accepts only exact integers 0–1,000. Plan checks precede units checks. Return exact synthetic minor units; wrong type raises `TypeError`, invalid value raises `ValueError`.

Examples: `(" CPU ", 3)` → 21; `("gpu", 0)` → 0; `("gpu", 1000)` → 25000; `("cpu", 1001)` → `ValueError`; `("cpu", True)` → `TypeError`; `("tpu", True)` → `ValueError` (plan checked first). Generate cases for both raw label lengths 64 and 65 by combining `cpu` with trailing spaces. Derive expected outcomes before execution. Do not assert error-message wording unless contractually required.

Write a test table covering all stages at the public interface, including normalization, valid zero, maximum, invalid types and competing invalid inputs. Hint: use a separate expected table, not the rate returned by the code under test. If testing an individual helper, respect its own preconditions. Complexity: O(L) for label processing up to its bound; table iteration O(n) for bounded inputs. Acceptance: at least twelve justified cases, stable expectations and a failing test for one deliberate contract violation in a disposable copy; restore and rerun. No modifications to original File 15.

### D. Detect a weak test suite — advanced within this lesson

**Purpose:** prove that a green suite can accept a faulty implementation. Imagine a test suite for the guided rule that tests only the range invariant on 0, 500 and 2,000. Construct a deliberately incorrect implementation that returns zero for every valid input while preserving explicit validation, and explain why that weak suite passes.

Then write independent tests based on the original specification, including at least the threshold and a rounding example. Add two more distinct plausible defects of your choosing in disposable copies. Do not change expected results to accommodate defects. Use fixed case IDs and preserve the baseline suite. Hint: a necessary property is not necessarily sufficient. Complexity is unchanged for bounded inputs; test effectiveness, not speed, is the objective. Acceptance: document a green weak suite against wrong behavior, a red improved suite against that behavior, detection of both additional defects, and final green restored suite. Explain the limitations of the improved suite and one untested risk.

## 11. Real-world applications and engineering judgment

| Engineering context | Example of boundary or negative verification |
|---|---|
| Software/backend | Pagination limit exactly at maximum; malformed input rejected before processing |
| Data engineering | Empty batch, invalid record type and deduplication key boundary |
| DevOps/platform | Resource quota zero, maximum allocation and denial of unauthorized configuration |
| ML engineering/MLOps | Feature transform on an empty input, incorrect shape or missing value; no silent coercion |
| Generative AI | Token budget exactly at a configured cap; provider request rejected when over cap |
| AI agents | Missing required action argument and rejected unauthorized action, even in optimized mode |
| AI infrastructure | Synthetic usage unit limits, billing arithmetic and independent cost reconciliation |

These are applications of the verification pattern, not implemented systems. Real services need additional controls such as schema validation, authorization, observability, integration tests, provider contracts and numerical evaluation as applicable. Do not extrapolate this lesson to claims of production certification or model quality.

### Common mistakes and remediation

| Mistake | Correction |
|---|---|
| Tests only happy path | Partition input domain; check edge and invalid cases |
| Expected value copied from output | Recalculate from the requirements independently |
| `assert price >= 0` at public boundary | Explicit validation with documented errors |
| `assert (condition, message)` | Use the actual assertion statement syntax |
| `assert result` when zero is valid | Compare exact expected result and type if required |
| Only catch a broad exception | Check the specified exception type around the relevant call |
| Test exception message unnecessarily | Test stable contract, not incidental wording |
| Fix a failing test by changing expected result without a spec change | Recheck oracle, implementation and written policy first |
| Ignore test collection count or exit status | Record executed cases/methods and result |
| Treat all green tests as proof of purity or security | Combine code review, contracts, targeted tests and additional evidence |

## 12. Evidence, safe AI-assisted coding and mastery

Before requesting AI help, derive the case table yourself, implement at least one independent task, reproduce a failure and explain the fix. When reviewing AI-generated tests, compare them with the original requirements. Reject test deletion, disabled assertions, broadened exception catches, changed expected values without specification change, mocks that bypass the real rule and meaningless assertions. Keep an independent case or two out of the AI's proposed test changes and run them yourself. Do not disclose private data, credentials or repository secrets. No tool needs permission to access anything beyond your scratch lab.

Record:

| Field | Learner record (fill from actual execution) |
|---|---|
| Python executable, version, OS | |
| Dependency versions (pytest only if used) | |
| Source file revision / local diff | |
| Test command and optimization mode | |
| Independent expected results and rationale | |
| Actual results, count and exit status | |
| Mutant and targeted failing case | |
| Restored baseline result | |
| Unresolved mismatch, skipped or blocked check | |
| Independent implementation and explanation | |

Preserve evidence without inventing output. The outputs in this lesson are expected observations; record your actual results separately. Delete only disposable scratch copies you created and no longer need, using ordinary file manager operations. Keep your source and evidence. No timing benchmark or paid resource is required.

### Knowledge questions (answer without copying)

1. Why is a successful program execution not evidence of correct output by itself?
2. What happens to the assertion condition and its message under `-O`? Why is the explicit guard retained?
3. What is the difference between a truthiness check and an equality check for a valid zero result?
4. Why is `assert (False, "message")` defective?
5. What is the expected price at 999, 1000, 1001 and 1010? Show the calculation.
6. Why does `isinstance(True, int)` create a problem for the stated strict contract?
7. How does `assertRaises` distinguish an expected error from normal return?
8. How do subtests improve diagnostic feedback? Are subtests necessarily separate methods?
9. Why does a range invariant not prove the pricing formula?
10. How would you test a threshold changed to 1,500 without changing unrelated policy?
11. Why must the test oracle be independent? How could a mutant expose a circular oracle?
12. Which checks remain necessary before deploying an actual price or AI budget system?

### Lesson-local mastery checkpoint

Pass only when you can explain assertions and optimization without notes; correctly predict normal, zero, boundary, rounding and invalid outcomes; reproduce both normal and optimized validation demonstrations; run the seven required methods successfully; detect and restore at least two semantic defects without weakening tests; complete Exercises A–D independently and explain the evidence. The pytest bridge is optional. Any unresolved required check is a remediation item, not a pass. Revisit §§2–3 for assertion misconceptions, §§4–5 for arithmetic or branch errors, §§6–8 for test failures, and §§9–12 for oracle and evidence issues. Then rerun the relevant work and record the result.

Next lesson: `17-function-design-review-and-refactoring-checklist.md` uses trustworthy baseline tests to protect behavior while improving function design. Do not confuse finishing this lesson document with independently mastering the lesson or completing the module.
