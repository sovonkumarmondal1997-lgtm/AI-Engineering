# 08 — Assertions and pytest.raises for Exception Contracts

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Subcategory:** `SC01-Test-Levels-Pytest-and-Test-Design/`  
**Scheduled position:** 05/69 category; 05/16 module (lesson number 08)  
**Baseline:** CPython 3.13, pytest 9.0.2. **Suggested effort:** 3–4 hours, plus remediation if needed.

## 1. Purpose and learning outcomes

A reliable program must behave correctly when work succeeds **and** when it cannot succeed. Imagine a feature-processing pipeline that receives a quantity of `-1`. Rejecting it is correct, but rejection by an accidental `NameError`, silent acceptance, partial modification of the caller's data, or a leaked open file would each violate a different requirement. Testing only the successful path does not distinguish these failures. Testing merely that *something* raises an exception does not distinguish them either.

This lesson turns rejection and failure behavior into explicit, independently verifiable software contracts. It is the final lesson in SC01; it builds on the test levels, pytest, AAA and boundary/regression lessons. Module 06 owns exception semantics and runtime validation; here you use those foundations to design evidence. The next subcategory investigates failures through debuggers and minimal reproductions. Mocking and test-environment architecture are deliberately deferred.

After completing the lesson, you should be able to:

1. Distinguish Python `assert`, explicit `raise`, and pytest's exception expectation mechanism, including behavior under optimization.
2. Specify the successful and rejected outcomes of an interface, including error category, stable diagnostic fields, state changes, propagation and cleanup.
3. Use `pytest.raises()` with the smallest possible action scope and interpret its pass/failure outcomes.
4. Choose between exception-family and exact-type checks; inspect `ExceptionInfo.type`, `.value`, `.traceback`, `.args` on the exception, and explicit causes.
5. Choose robust regex message matching or structured error-code checks without binding a test to accidental wording.
6. Verify custom exceptions, exception chaining and propagation of unrelated failures rather than hide them.
7. Test resource cleanup and input preservation on both successful and rejected paths.
8. Reproduce at least three deliberate contract violations, explain the diagnostic, restore the implementation and rerun all tests without weakening the oracle.
9. Independently implement a new error contract, design a test matrix and defend it without AI assistance.

Study in this order: contract → prediction → simple assertion and exception experiments → guided implementation → controlled failure checks → independent work → assessment → evidence. Do not proceed merely because the test runner is green.

## 2. Prerequisites and readiness diagnostic

| Previous learning | What to recall |
|---|---|
| M01 requirements and correctness | Preconditions, postconditions, failure requirements and independent expected values. |
| M02–05 | Dictionaries, lists, equality versus identity, exact types versus `isinstance`, function calls, control flow, mutation. |
| M06 | `try`, `except`, `finally`, `raise`, exception hierarchy, chaining, explicit validation and resource ownership with `with`. |
| M07–08 | UTF-8 text files, JSON, imports, terminal commands, virtual environments and dependency records. |
| [09.01](01-test-levels-unit-integration-and-end-to-end.md) | Unit versus integration scope; test oracle and feedback cost. |
| [09.02](02-pytest-assertions-fixtures-and-parametrization.md) | Collection, assertion rewriting, parametrization and function-scoped fixtures. |
| [09.03](03-arrange-act-assert-and-test-design.md) | AAA and testing behavior rather than private implementation. |
| [09.04](04-boundary-invalid-and-regression-tests.md) | Boundary data, invalid types, zero, missing fields and regression verification. |

Answer these without consulting the guided solution:

- What is the result of `0 == False`, and why might `type(value) is int` be required in a strict integer interface?
- If a function raises inside a `try` block, is the next statement in that block executed? What happens to its `finally` block?
- What is the difference between `except ValueError` and `except Exception`? Name a defect the latter could hide.
- How would you run only a selected pytest test using a node ID? What does a nonzero exit status mean?
- Who is responsible for closing a file passed to a function? Can you answer without knowing its ownership contract?

If any answer is uncertain, revisit the owning lesson, trace a small function on paper, and run a small local example. Do not advance to file tests before you can explain ownership. The custom exception syntax here requires only a minimal class definition; full object design belongs to later modules. No M10, advanced regex, protocol, concurrency or M14 mastery is required; all necessary previews are explained here.

## 3. Failure behavior is part of correctness

### 3.1 Fundamental terminology

| Term | Meaning in this lesson |
|---|---|
| Exception | Python object representing an abnormal or specially signaled condition; its raising transfers control. |
| Defect | Mistake in a program or design that may cause an observable failure. |
| Expected exception | An exception explicitly permitted or required for the particular call and input by the public behavior contract. |
| Unexpected exception | Exception outside that contract; investigate rather than accept it as a successful rejection. |
| Exception contract | Documented obligations about when a call raises, what kind of exception, stable details, state and cleanup. |
| Exception family | A class and its subclasses, e.g. `ValueError` and subclasses. |
| Error code | Stable machine-readable category, independent of human-readable wording. |
| Assertion | Executable claim about a condition expected to be true. |
| Test oracle | Independently defined expected behavior against which the result is compared. |
| Propagation | An exception travels back through callers until an applicable handler deals with it. |
| Translation | A boundary converts a lower-level exception into a higher-level exception with an appropriate contract. |
| Side effect | Observable change beyond a return value, such as modifying a list, writing a file or opening a resource. |
| Resource ownership | Agreement about who acquires and closes or releases a resource. |

A `ValueError` is not necessarily evidence of an implementation defect. If the user supplies invalid input and the documented behavior is to raise `ValueError`, that call behaves correctly. Conversely, a `ValueError` from a valid input can be a failure. The expectation depends on the requirement, not the exception name alone.

### 3.2 Write the requirement before the test

Consider the existing quantity transform from 09.04. It accepts dictionaries containing a built-in integer `quantity` in the inclusive interval `[0, 100]`. It returns a fresh dictionary with the quantity. Wrong shape, missing value, wrong type (including Boolean), or out-of-range integer raises `ValueError`. The input dictionary remains unchanged. For its batch interface, any invalid row rejects the entire call without a returned partial result; neither interface modifies caller data.

These are examples of separate obligations:

| Input/condition | Return / exception | Other observable obligation |
|---|---|---|
| `{"quantity": 0}` | `{"quantity": 0}` | Integer, fresh mapping; input unchanged. |
| `{"quantity": 100}` | `{"quantity": 100}` | Upper boundary accepted. |
| `{"quantity": -1}` | `ValueError` | Original input unchanged. |
| `{"quantity": True}` | `ValueError` | Boolean must not silently become integer 1. |
| Missing quantity | `ValueError` | Do not invent a default quantity. |
| Valid row followed by invalid row | `ValueError` | No returned partial list and no caller-data mutation. |

The table does not promise a fixed error-message sentence, an exact subclass, a logging side effect or a database rollback. A test must not silently add requirements. When callers need to distinguish errors automatically, design a new explicit contract, for example with stable error codes. The lab in §7 introduces a **new** API for that purpose without changing the old one.

### 3.3 Select the right test level

- **Unit:** exercise a domain validator with fixed in-memory data and check the exact error category plus state. Fast and precise.
- **Integration:** exercise the validator with a real JSON decoder and real stream or file adapter; check error translation, resource cleanup and propagation. A parser stub alone cannot establish the real decoder behavior.
- **End-to-end:** a real CLI or service boundary exposes a public response, exit status, diagnostic stream and output state. Internal exceptions may be translated rather than exposed. This is a separate layer; a CLI's correct rejection does not prove which exception class was raised internally.

Use the smallest level that can observe the required behavior and add selected broader tests for wiring. If an HTTP service converts an internal `ValueError` to a 400 response, a client test checks that response, not a Python exception that never crossed the network. No HTTP server or hosted service is needed in this lesson.

## 4. Python assert versus explicit runtime validation

### 4.1 The statement and its execution

Syntax: `assert condition` or `assert condition, message`. In ordinary non-optimized Python execution, a falsey condition raises `AssertionError`; a truthy one continues. The optional message expression is evaluated when the assertion fails. The language's debug-mode behavior matters: under CPython `-O` (or equivalent optimization), assert statements in ordinary application code are removed. Even the condition and message need not execute. Do not put side effects in either expression.

Conceptual model in normal mode:

```text
compute condition
  ├── truthy → continue
  └── falsey → evaluate optional message → raise AssertionError
```

The following are **different jobs**:

| Mechanism | Purpose | Example | Limitation |
|---|---|---|---|
| `assert` in a test | Check actual against independent expected behavior | `assert result == {"quantity": 0}` | Can be weak or use the wrong oracle; pytest reporting is not proof. |
| `assert` in application logic | Express a developer invariant when debug checks are enabled | `assert remaining >= 0` | Can disappear; not mandatory runtime enforcement. |
| explicit `if ...: raise ...` | Enforce input, authorization or other required runtime contract | `if quantity < 0: raise ValueError(...)` | The condition and error mapping still need tests. |
| `pytest.raises` in a test | Verify a call raises an expected exception | `with pytest.raises(ValueError): ...` | A broad type or block can capture an unrelated failure. |

The correct use of runtime validation remains explicit regardless of optimization. An application must not rely on asserts to protect untrusted input, privileges, money, resource limits or data integrity. Type annotations alone do not enforce runtime conditions either.

### 4.2 Guided optimization experiment

In the disposable workspace defined in §7, create `assert_mode_demo.py`. Run this as a separate ordinary Python program, not as a pytest test. It uses an intentionally unsafe example only to demonstrate a language mechanism; do not copy the unsafe function into an application.

<!-- lab-file: assert_mode_demo.py -->
```python
def unsafe_validate(value):
    assert value >= 0, "negative value"
    return value


def required_validate(value):
    if value < 0:
        raise ValueError("negative value")
    return value


def main():
    print(f"debug={__debug__}")
    for name, operation in (
        ("unsafe", unsafe_validate),
        ("explicit", required_validate),
    ):
        try:
            result = operation(-1)
        except (AssertionError, ValueError) as error:
            print(f"{name}: {type(error).__name__}")
        else:
            print(f"{name}: accepted {result}")


if __name__ == "__main__":
    main()
```

Predict both runs first:

```sh
python assert_mode_demo.py
python -O assert_mode_demo.py
```

Expected normal output:

```text
debug=True
unsafe: AssertionError
explicit: ValueError
```

Expected optimized output:

```text
debug=False
unsafe: accepted -1
explicit: ValueError
```

Trace: `-1 >= 0` is false in normal mode. In optimized mode no assertion performs that guard, so the return is reached. The explicit guard is evaluated in both. The demonstration catches the two known exception classes solely to display both outcomes, not as a recommended application's failure policy. Run normal pytest sessions without optimization. Pytest can rewrite assertions in collected test modules to preserve their checking and diagnostics even when ordinary application asserts have been removed; do not infer application validation behavior from the rewritten test module. Avoid running assurance tests with `PYTHONOPTIMIZE` set.

### 4.3 Meaningful assertions

`assert result` is not the same as `assert result == {"quantity": 0}`. The first would accept many incorrect nonempty mappings. `assert result["quantity"] == 0` can accept `False` because of Python numeric equality. If the type is part of the contract, check it separately. For rejection cases, an assertion after a captured exception is equally important when it checks state or a stable error field. There is no one-assert-per-test rule; multiple related assertions can verify one behavior. Avoid testing the implementation by copying its internal predicate into the oracle.

An `AssertionError` caused by a test's failed assertion is not a valid substitute for the application exception. If you expect `Exception`, it may capture an assertion accidentally raised by test code itself. Keep setup and verification outside the expectation block.

## 5. How pytest.raises works

### 5.1 A first complete test

<!-- lab-file: tests/test_raises_basics.py -->
```python
import re

import pytest


def divide_whole(total, divisor):
    if divisor == 0:
        raise ValueError("divisor must not be zero")
    return total // divisor


def test_division_success():
    assert divide_whole(12, 3) == 4


def test_zero_divisor_is_rejected():
    with pytest.raises(ValueError) as caught:
        divide_whole(12, 0)
    assert caught.type is ValueError
    assert str(caught.value) == "divisor must not be zero"


def test_subclass_matches_family():
    with pytest.raises(LookupError) as caught:
        {}["missing"]
    assert caught.type is KeyError


def test_regex_literal_punctuation():
    message = "quantity outside [0, 100]"
    pattern = r"\A" + re.escape(message) + r"\Z"
    with pytest.raises(ValueError, match=pattern):
        raise ValueError(message)


def test_regex_search_includes_notes():
    error = ValueError("invalid quantity")
    error.add_note("record index 2")
    with pytest.raises(ValueError, match=r"record index 2") as caught:
        raise error
    assert caught.value is error
    assert str(caught.value) == "invalid quantity"


def test_function_form_awareness():
    caught = pytest.raises(ValueError, divide_whole, 12, 0)
    assert caught.type is ValueError
```

The first two tests are behavior examples; the others intentionally raise small built-in exceptions to explore the framework. They do not establish correctness of an application. `divide_whole` has a toy precondition of integer arguments; no general arithmetic API is claimed. Its exact message is an instructional requirement for this example, not a universal rule. `re.escape` means treat regex-special characters literally. `add_note` has existed since Python 3.11; the lab uses 3.13.

### 5.2 Context-manager execution model

```text
Arrange: build valid test setup outside the with block
      ↓
enter pytest.raises(ExpectedType)
      ↓
Act: call just the operation whose failure is required
      ├── returns normally → pytest reports missing exception (FAIL)
      ├── raises different type → unexpected exception propagates (FAIL)
      ├── matching class/family, regex mismatch → expectation fails (FAIL)
      └── matching requirements → exception is captured; execution resumes after with
                                      ↓
Assert: inspect type, details, state and cleanup outside the block
                                      ↓
                           test passes only if all checks pass
```

`pytest.raises` produces a context manager. Python enters it before executing the indented body; its exit mechanism receives exception details if an exception escaped the body. Pytest checks the type (including subclasses) and any message condition; for a match it suppresses that expected exception so the test can inspect it. When no exception is raised pytest signals a failed expectation, not an ordinary success. When the type is wrong it does not suppress the unexpected exception. The test runner reports it. This is test behavior, not a pattern for suppressing errors in production.

The code after a raising operation **inside** the block is unreachable for that execution. `caught` becomes useful after successful capture and exit, not before. For example, in the intentionally bad fragment below, the assert never checks the code when `validate` raises:

```python
# Illustrative anti-pattern; validate is an application function.
with pytest.raises(ValueError) as caught:
    validate(-1)
    assert caught.value.code == "RANGE"  # skipped if validate raises
```

Move the assertion below the `with` block. Do not catch the pytest failure signal inside a broader test to conceal it. A test that reports `DID NOT RAISE` is telling you something specific about the selected call or expectation. It does not automatically mean the test should be changed.

The alternative function form, used in the last test in §5.1, passes the callable and arguments separately; it does not call the function before invoking pytest. Prefer the context-manager form for readability. The standard-library unittest framework also provides `TestCase.assertRaises` and `assertRaisesRegex` for the same general verification purpose; this module uses pytest rather than duplicating the suite. `pytest.raises(ValueError, divide_whole(12, 0))` is incorrect because the function is called before the expectation is established.

### 5.3 Expected, unexpected and subclass behavior

An approximate subset of Python's hierarchy (not exhaustive):

```text
BaseException
├── KeyboardInterrupt
├── SystemExit
└── Exception
    ├── AssertionError
    ├── ValueError
    │   └── JSONDecodeError
    ├── LookupError
    │   ├── KeyError
    │   └── IndexError
    ├── TypeError
    └── OSError
        └── FileNotFoundError
```

`pytest.raises(LookupError)` accepts `KeyError`. That is correct if callers are promised a lookup-error family; if the contract requires `LookupError` itself, use `assert caught.type is LookupError` after the block. Choose exact types only for meaningful compatibility requirements. Otherwise accepting documented subclasses supports extension without brittle tests. Use `pytest.raises((TypeError, ValueError))` only if both types are genuinely permitted by the interface and you do not need to distinguish them for the selected input. Never use `BaseException` as a catch-all to make a test pass; termination signals and unexpected errors are not ordinary rejection evidence.

Use this reasoning table before choosing:

| Contract | Test strategy |
|---|---|
| Must be any subclass of `ValueError` | `pytest.raises(ValueError)` |
| Must be exactly `ValueError` | capture with `pytest.raises(ValueError)` then `caught.type is ValueError` |
| Must be a custom invalid quantity error with stable code | `pytest.raises(QuantityInputError)` plus `caught.value.code` |
| File unavailable must surface the operating-system exception family | `pytest.raises(OSError)` or more specific type if contract names one |
| Valid input must succeed | Call normally; check returned result and state; no raises block needed. |

### 5.4 What you can inspect after capture

| Expression | Meaning |
|---|---|
| `caught.type` | Class of actual exception. |
| `caught.value` | Actual exception instance. |
| `caught.value.args` | Constructor argument tuple (not a guaranteed universal message schema). |
| `str(caught.value)` | Human-readable string representation. |
| `caught.traceback` | Pytest's traceback abstraction for inspection; deeper analysis follows in SC02. |
| `caught.value.__traceback__` | Python traceback linked to the exception, possibly holding stack/frame references. |
| `caught.value.__cause__` | Explicit causal exception if `raise ... from ...` established one. |
| `caught.value.__context__` | Exception being handled when another was raised, if present; not interchangeable with explicit cause. |
| `caught.value.code` | A custom application attribute, available only if the class defines it. |

A decoder exception can retain the original document (for example, `JSONDecodeError.doc`); a chained exception or traceback may expose raw data even when the top-level message is sanitized. Do not log the entire chain from sensitive inputs without an appropriate redaction policy. Do not retain captured exception objects in a global history or store raw traceback objects indefinitely: they may keep frame locals and resources alive, including sensitive data. Prefer concise sanitized summaries for persistent evidence. Inspect after the capture; use exact message or traceback location only if a requirement actually calls for it.

## 6. Message matching, narrow scope and false positives

### 6.1 Regex versus literal versus stable fields

`match=` uses regular-expression search on the formatted exception text, including exception notes in the pinned pytest version. It does not imply exact equality with `str(error)`. A pattern `r"range"` can match a larger string. Square brackets, periods, parentheses, backslashes and other regex metacharacters can change meaning. For example, the pattern `r"[0, 100]"` matches one character from a set; it is not a literal interval. Use `re.escape` for literal text and anchors such as `\A` and `\Z` for an entire formatted string when that is actually promised. Notes may extend that formatted string, so checking `str(caught.value)` directly is clearer for exact message text alone. Avoid relying on OS-specific or Python-version-specific exception wording.

| What matters | Better check |
|---|---|
| Public error category | Narrow exception type/family. |
| Machine-readable rejection reason | `.code`, `.field` or another documented structured attribute. |
| One promised user-facing phrase | Stable phrase with `match=re.escape(phrase)`; anchors only when appropriate. |
| Exact published message, no notes considered | `str(caught.value) == expected_message`. |
| Cause type required for diagnosis | `isinstance(caught.value.__cause__, ExpectedCause)` or exact type if contract requires. |
| File unavailable for an OS operation | Exception class, documented `errno` where applicable; avoid fixed localized text. |

Pytest 9.0.2 also supports `check=callable` (introduced in 8.4), evaluated after the type and optional regex checks. For example `with pytest.raises(QuantityError, check=lambda e: e.code == "RANGE"):` may be useful. We use post-block assertions in this lesson to keep each check visible and compatible with older pytest versions that lack `check`. `pytest.RaisesGroup` exists for exception groups; ordinary `raises` does not verify their nested members. Group behavior and concurrent failure collections are outside this lesson; do not pretend a group containing a type is the same as raising that type directly.

### 6.2 Why a broad exception test can lie

Suppose a validator must reject negative quantities with `ValueError`, but its implementation accidentally references an undefined name. `NameError` is an `Exception`. `pytest.raises(Exception)` would pass, even though the caller's contract is broken. Even `pytest.raises(ValueError)` can be fooled if a different line in the same block raises `ValueError` first.

```python
# Illustrative anti-patterns; names stand for application functions.
with pytest.raises(Exception):
    validate_quantity(-1)

with pytest.raises(ValueError):
    quantity = int("bad")  # setup throws first; validator is never called
    validate_quantity(quantity)
```

Correct the *scope* and oracle, not just the type. Prepare the known invalid value outside the block (e.g. `quantity = -1`), call precisely the validator inside, assert the required reason and unchanged state after. If a conversion itself is the behavior under test then it belongs inside its own expectation block. A high-level action can call many functions internally; its entire public call is the relevant single action, not an excuse to wrap unrelated setup.

### 6.3 Exception translation and cleanup reasoning

A boundary adapter may translate a decoder exception to a domain exception if callers need a consistent API. Catch only the expected lower-level exception around the operation that can legitimately produce it; preserve the cause with `raise NewError(...) from error`. Do not catch `Exception` and translate every programming mistake into "invalid input." Bare `raise` inside a handler re-raises the active exception; a wrapper without an applicable handler naturally propagates it. A deliberate translated exception changes the public type; propagation preserves the original exception object when it is simply allowed to escape.

A raised exception unwinds normal control flow; it does not rewind previous effects. If a function appends a record then raises, the append already occurred. If a function opens a stream and never closes it, the exception alone does not close it immediately. `with` and `finally` can provide cleanup on ordinary success and exception paths, but cleanup itself can fail or mask the original exception. Process termination, disk failures and concurrent state require further design (M18/M20). Test the observable obligations, not just the fact that the call raised.

## 7. Guided lab — structured quantity exception contract

**Difficulty:** beginner to intermediate. **Purpose:** reuse the existing quantity interface unchanged, then design a new structured API that makes type, reason, error translation, state and resource ownership independently testable. **Prerequisites:** §2 and the Python/pytest environment of prior files. **Stack:** Python 3.13, pytest 9.0.2, standard library `io`, `json`, `copy`, `re`, `pathlib`. No external service, API key, database or real data. Suggested lab time 60–90 minutes. Everything below is a disposable workspace exercise, not an addition to the approved curriculum project tree.

### 7.1 Requirements and independent expected behavior

The earlier `transform_quantity` and `transform_batch` keep their original `ValueError`-family contract. The new API `validate_quantity_record(record)` accepts an ordinary dictionary containing exactly a built-in integer quantity in `[0,100]`, ignores extra fields, returns a fresh dictionary with just quantity, never mutates the record. Here "exactly" describes the integer type, not the number of dictionary keys. Missing field, wrong shape, wrong type, and out-of-range input must be distinguished through error codes. The messages are concise safe descriptions; they are not stable machine identifiers.

A small `read_owned_record(stream)` takes ownership of a newly supplied, open readable UTF-8 text stream (e.g. a file or `StringIO`). It reads at most 257 characters, rejects more than 256 characters, parses JSON and calls the new validator. It closes its owned stream on both normal and tested exception paths. It expects one JSON value (no trailing second value) and the domain validator enforces object shape. A malformed JSON string is translated to `QuantityDecodeError` with a `json.JSONDecodeError` cause. Operating-system failures are not translated to bad input. `load_record_file(path)` opens a file for reading with UTF-8 and transfers ownership to the reader. It neither creates nor writes files. A missing file propagates `FileNotFoundError`. A closed stream or faulty interface is a caller/programmer problem; no special domain error for it. Invalid UTF-8 bytes at the file decoding boundary may raise UnicodeDecodeError; that is distinct from JSON syntax and is not translated here. This path is outside the guided test inventory. For exercises supply only synthetic local streams and small regular files.

| ID | Input / failure | Independently expected result |
|---|---|---|
| Q1 | `{ "quantity": 0 }`, 100, or 7 | Fresh dictionary with exactly that integer, no input mutation. |
| Q2 | Non-dict record | Exact `QuantityInputError`, `RECORD_TYPE`, field `record`. |
| Q3 | `{}` | Exact `QuantityInputError`, `MISSING`, field `quantity`. |
| Q4 | `True`, `None`, text, float as quantity | Exact `QuantityInputError`, `TYPE`, field `quantity`. |
| Q5 | `-1` or `101` | Exact `QuantityInputError`, `RANGE`, field `quantity`. |
| Q6 | JSON syntax invalid, including empty | Exact `QuantityDecodeError`, `INVALID_JSON`, field `record`, cause `JSONDecodeError`, stream closed. |
| Q7 | 257 or more characters | Exact `QuantityDecodeError`, `TOO_LONG`, field `record`, no explicit cause, stream closed. |
| Q8 | JSON valid but quantity wrong or absent | Same domain error as Q3/Q4/Q5, stream closed, no translation to `INVALID_JSON`. |
| Q9 | Valid JSON within limit, including exactly 256 characters | Fresh quantity record, stream closed. |
| Q10 | Nonexistent fixture file | `FileNotFoundError` escapes, no new file. |
| Q11 | Existing file with invalid domain content | Domain exception propagates; source file bytes unchanged. |
| Q12 | Existing quantity transform | Zero accepted, invalid rejected, batch input unchanged; behavior unchanged from 09.04. |

### 7.2 Design and boundaries

```text
local synthetic fixture (file or in-memory text stream)
      ↓ load_record_file: open read-only (may raise OSError)
      ↓ read_owned_record: owns stream; with stream guarantees exit attempt
      ├── read ≤ 257 chars → reject over limit
      ├── json.loads → JSONDecodeError translated with explicit cause
      └── validate_quantity_record → precise domain error or fresh record
                                     ↓
                              return to caller

Tests observe: result | exception class + code + cause | input/file state | closed stream
```

Trust boundary: text is external data, never executable instructions. Use JSON, not `eval` or `pickle`. Limit the lab to 256 decoded characters; this is an illustrative text-size bound, not a byte bound, a deadline, a memory guarantee, or a complete security policy. Python's standard JSON decoder accepts duplicate keys (last value wins) and some non-standard constants by default; the lab's contract uses that decoder policy and checks the quantity's type and range. Do not repurpose the lab as a strict security parser or general ingestion service. Unknown extra fields are ignored by design. Caller controls a trusted local path; the lesson does not offer a service accepting arbitrary user paths. Full path security, input budgets and JSON policy belong to M17.

### 7.3 Environment and file layout

Create a new, empty, private working directory named `exception-contracts-lab` outside the curriculum tree. Do not overwrite earlier lab files. From the directory create a venv using your approved M08 environment workflow. Example POSIX commands:

```sh
python3.13 -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
python -m pip install 'pytest==9.0.2'
python -m pytest --version
python -m pip check
```

Windows PowerShell alternatives: `py -3.13 -m venv .venv` then `.\.venv\Scripts\Activate.ps1` if policy allows; otherwise use `.\.venv\Scripts\python.exe -m pytest ...` and that interpreter for the pip/version commands. Do not weaken machine execution policy to activate a venv. Use only a reviewed dependency source and a trusted interpreter; do not install into a system interpreter or share secrets. If exact version is unavailable, mark a blocker or use an approved compatible version and record the difference. Pinning one top-level package is not a complete dependency lock. Record transitive versions with `python -m pip freeze` in the private lab environment, not a secret-bearing global environment. Run `python -m pip check`, resolve relevant conflicts rather than declaring a clean setup by assumption. Ensure optimization is off (`python -c "print(__debug__)"` should print `True`).

Create these files by copying the named blocks in this lesson. The HTML comments immediately above code blocks identify complete files; other fragments are illustrations or commands. `tests/test_contract_probes.py` is deliberately separate from the baseline suite.

```text
exception-contracts-lab/
├── assert_mode_demo.py
├── quantity_transform.py
├── quantity_contracts.py
├── pytest.ini
└── tests/
    ├── test_raises_basics.py
    ├── test_legacy_quantity.py
    ├── test_quantity_contracts.py
    ├── test_reader_contracts.py
    └── test_contract_probes.py   # §9: deliberate failures, not baseline
```

<!-- lab-file: pytest.ini -->
```ini
[pytest]
testpaths = tests
python_files = test_*.py
```

Run named baseline files rather than a blanket `pytest` while deliberately bad probes exist. Before final mastery remove **only** the disposable probe file from this workspace or keep it outside the default test tree after saving the evidence. Do not remove or skip legitimate baseline tests. The local working directory must be the directory above `tests/`. `python -m pytest` selects pytest from the active interpreter and includes the current directory for these flat-module imports. Avoid path hacks.

## 8. Guided implementation and automated verification

### 8.1 Reuse the established quantity interface

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not 0 <= quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

<!-- lab-file: tests/test_legacy_quantity.py -->
```python
from copy import deepcopy

import pytest

from quantity_transform import transform_batch, transform_quantity


def test_legacy_accepts_zero():
    record = {"quantity": 0}
    actual = transform_quantity(record)
    assert actual == {"quantity": 0}
    assert type(actual["quantity"]) is int
    assert actual is not record


@pytest.mark.parametrize("quantity", [-1, 101, True, None, "7"])
def test_legacy_rejects_invalid_quantity(quantity):
    record = {"quantity": quantity}
    before = deepcopy(record)
    with pytest.raises(ValueError):
        transform_quantity(record)
    assert record == before


def test_legacy_batch_rejects_without_input_mutation():
    records = [{"quantity": 7}, {"quantity": -1}]
    before = deepcopy(records)
    with pytest.raises(ValueError):
        transform_batch(records)
    assert records == before
```

These tests check the existing API's type family and observable state, not its undocumented exact message. `deepcopy` snapshots the ordinary nested dictionaries/lists before calling; it is not a guarantee for arbitrary custom objects or intermediate transient changes. Equality checks the final state only. The full predecessor regression suite remains in its own lesson. This selected compatibility suite is not a replacement for it.

### 8.2 Custom exceptions and boundary implementation

A custom exception is a class that describes an application-specific failure. `class QuantityError(ValueError)` inherits from `ValueError`, so older callers that intentionally catch the base family can handle it. Its initializer calls the base initializer via `super().__init__(message)` to preserve ordinary exception message behavior and stores two documented fields. Subclasses represent different failure categories. This is a small interface preview, not a full object-oriented programming lesson.

<!-- lab-file: quantity_contracts.py -->
```python
import json


class QuantityError(ValueError):
    def __init__(self, code, field, message):
        super().__init__(message)
        self.code = code
        self.field = field


class QuantityInputError(QuantityError):
    """Parsed record does not satisfy the domain contract."""


class QuantityDecodeError(QuantityError):
    """Text cannot be accepted or decoded as a record."""


def validate_quantity_record(record):
    if not isinstance(record, dict):
        raise QuantityInputError("RECORD_TYPE", "record", "expected a record")
    if "quantity" not in record:
        raise QuantityInputError("MISSING", "quantity", "quantity required")
    quantity = record["quantity"]
    if type(quantity) is not int:
        raise QuantityInputError("TYPE", "quantity", "expected an integer")
    if not 0 <= quantity <= 100:
        raise QuantityInputError("RANGE", "quantity", "quantity outside [0, 100]")
    return {"quantity": quantity}


def read_owned_record(stream):
    # Contract: caller transfers ownership of an open, ordinary text stream.
    with stream:
        text = stream.read(257)
        if len(text) > 256:
            raise QuantityDecodeError("TOO_LONG", "record", "record too long")
        try:
            record = json.loads(text)
        except json.JSONDecodeError as error:
            raise QuantityDecodeError(
                "INVALID_JSON", "record", "record is not valid JSON"
            ) from error
        return validate_quantity_record(record)


def load_record_file(path):
    # Trusted local pathlib.Path supplied by the caller; never writes input.
    return read_owned_record(path.open("r", encoding="utf-8"))
```

Walk through three paths:

1. `{"quantity": 0, "source": "fixture"}`: dict check passes; key exists; exact built-in integer passes; range accepts zero; new dictionary created; input remains unchanged. No default substitutes for missing values.
2. `{"quantity": true}` at JSON boundary: decoder returns a dictionary containing Python `True`; exact `int` check rejects it with `TYPE`. The JSON decoder itself succeeded, so translation does not take place. As control exits the stream's context, the stream closes; caller can inspect the error.
3. `{"quantity":` malformed text: decoder raises `JSONDecodeError` inside the narrow `try`; handler creates a new `QuantityDecodeError` with cause set to the decoder exception; no domain validation occurs. The `with` exit closes the resource, and the caller receives the domain decoding error. If opening a path fails, the reader is not entered and there is no stream acquired by this call to close.

The validation function is pure for the specified ordinary data. `read_owned_record` is intentionally not pure because it closes a resource. The contract specifies this effect. If ownership were borrowed instead, closing the caller's stream would be a bug. Avoid confusing the two. The bounded read assumes normal blocking local text streams implementing `read(size)`; it is not a network deadline or a limit for hostile stream objects. Resource cleanup on catastrophic termination or cleanup failure is not guaranteed by this lab.

### 8.3 Unit tests of structured exceptions

<!-- lab-file: tests/test_quantity_contracts.py -->
```python
from copy import deepcopy

import pytest

from quantity_contracts import (
    QuantityError,
    QuantityInputError,
    validate_quantity_record,
)


@pytest.mark.parametrize("quantity", [0, 7, 100])
def test_valid_quantity_returns_new_record(quantity):
    record = {"quantity": quantity, "source": "fixture"}
    before = deepcopy(record)
    actual = validate_quantity_record(record)
    assert actual == {"quantity": quantity}
    assert type(actual["quantity"]) is int
    assert actual is not record
    assert record == before


@pytest.mark.parametrize(
    "record, code, field",
    [
        pytest.param([], "RECORD_TYPE", "record", id="wrong-shape"),
        pytest.param({}, "MISSING", "quantity", id="missing"),
        pytest.param({"quantity": True}, "TYPE", "quantity", id="boolean"),
        pytest.param({"quantity": None}, "TYPE", "quantity", id="none"),
        pytest.param({"quantity": "7"}, "TYPE", "quantity", id="text"),
        pytest.param({"quantity": 7.0}, "TYPE", "quantity", id="float"),
        pytest.param({"quantity": -1}, "RANGE", "quantity", id="below-min"),
        pytest.param({"quantity": 101}, "RANGE", "quantity", id="above-max"),
    ],
)
def test_invalid_quantity_contract(record, code, field):
    before = deepcopy(record)
    with pytest.raises(QuantityInputError) as caught:
        validate_quantity_record(record)
    assert caught.type is QuantityInputError
    assert caught.value.code == code
    assert caught.value.field == field
    assert caught.value.__cause__ is None
    assert record == before


def test_custom_error_matches_base_contract():
    with pytest.raises(ValueError) as caught:
        validate_quantity_record({"quantity": -1})
    assert isinstance(caught.value, QuantityError)
    assert caught.value.code == "RANGE"


def test_error_message_mentions_quantity():
    with pytest.raises(QuantityInputError, match=r"quantity"):
        validate_quantity_record({})
```

The message example imposes a small presentation expectation: the missing-quantity message identifies the field, without requiring the entire sentence. The stable code is still the primary machine contract. The parameter table is derived from Q2–Q5, not computed by invoking the production validator. Each row collects separately with a readable case ID. Although list and dictionary parameters are mutable, the validator is required not to mutate them; the test snapshots and checks after each call. Test code should not mutate shared parameters. A `TypeError` from performing an unsupported comparison rather than the promised `QuantityInputError` would fail before the post-capture assertions. An accidental `QuantityInputError` with the wrong code would fail at the code assertion. Both are useful diagnostics.

### 8.4 Integration tests: cause, propagation and ownership

<!-- lab-file: tests/test_reader_contracts.py -->
```python
import json
from io import StringIO

import pytest

from quantity_contracts import (
    QuantityDecodeError,
    QuantityInputError,
    load_record_file,
    read_owned_record,
)


def test_owned_stream_closes_after_success():
    stream = StringIO('{"quantity": 0}')
    try:
        result = read_owned_record(stream)
        assert result == {"quantity": 0}
        assert type(result["quantity"]) is int
        assert stream.closed
    finally:
        stream.close()  # test cleanup only, after observation


@pytest.mark.parametrize("text", ['{"quantity":', ""], ids=["broken", "empty"])
def test_malformed_json_translates_and_closes(text):
    stream = StringIO(text)
    try:
        with pytest.raises(QuantityDecodeError) as caught:
            read_owned_record(stream)
        assert caught.type is QuantityDecodeError
        assert caught.value.code == "INVALID_JSON"
        assert caught.value.field == "record"
        assert isinstance(caught.value.__cause__, json.JSONDecodeError)
        assert stream.closed
    finally:
        stream.close()


@pytest.mark.parametrize(
    "text, code",
    [
        ('{"quantity": true}', "TYPE"),
        ('{"quantity": -1}', "RANGE"),
        ('{}', "MISSING"),
        ('[]', "RECORD_TYPE"),
    ],
)
def test_domain_error_propagates_and_closes(text, code):
    stream = StringIO(text)
    try:
        with pytest.raises(QuantityInputError) as caught:
            read_owned_record(stream)
        assert caught.type is QuantityInputError
        assert caught.value.code == code
        assert caught.value.field == ("record" if code == "RECORD_TYPE" else "quantity")
        assert caught.value.__cause__ is None
        assert stream.closed
    finally:
        stream.close()


def test_exact_text_limit_accepted():
    text = '{"quantity": 100}'
    padded = text.ljust(256)
    assert len(padded) == 256
    stream = StringIO(padded)
    try:
        assert read_owned_record(stream) == {"quantity": 100}
        assert stream.closed
    finally:
        stream.close()


@pytest.mark.parametrize("size", [257, 300])
def test_over_limit_is_rejected_before_decoding(size):
    stream = StringIO(" " * size)
    try:
        with pytest.raises(QuantityDecodeError) as caught:
            read_owned_record(stream)
        assert caught.type is QuantityDecodeError
        assert caught.value.code == "TOO_LONG"
        assert caught.value.field == "record"
        assert caught.value.__cause__ is None
        assert stream.closed
    finally:
        stream.close()


def test_missing_file_propagates(tmp_path):
    missing = tmp_path / "not-present.json"
    assert not missing.exists()
    with pytest.raises(FileNotFoundError):
        load_record_file(missing)
    assert not missing.exists()


def test_invalid_file_remains_unchanged(tmp_path):
    path = tmp_path / "record.json"
    before = b'{"quantity": -1}'
    path.write_bytes(before)
    with pytest.raises(QuantityInputError) as caught:
        load_record_file(path)
    assert caught.value.code == "RANGE"
    assert path.read_bytes() == before


def test_valid_file_reads_real_json(tmp_path):
    path = tmp_path / "record.json"
    path.write_text('{"quantity": 7}', encoding="utf-8")
    assert load_record_file(path) == {"quantity": 7}
```

`StringIO` is a real in-memory text stream from the standard library, not a mocked parser. These tests exercise the boundary together with the real JSON decoder and domain code. Whether a team calls the in-memory component tests unit or small integration tests is a naming convention; the concrete exercised dependencies are what matters. The `tmp_path` fixture supplies a test-specific temporary directory. We use it only at introductory depth; Module 09.09 teaches broader isolation and temporary-resource strategy. Pytest may retain recent temporary directories, so do not treat `tmp_path` as immediate secure erasure. The file tests check actual behavior with small synthetic files, not production paths.

Notice how resource checks are made **before** the test's own `finally` cleanup. If the test used `with StringIO(...) as stream` and asserted `stream.closed` only after that outer context, it would demonstrate the test's cleanup, not the application's. `finally: stream.close()` is a safety net even if an assertion fails, but it does not cause the earlier observation to become true retroactively. For these standard streams double close is harmless. If a resource has different cleanup semantics, design the test accordingly. We do not assert private implementation calls such as the number of internal parser invocations; the error precedence on oversized malformed text is an observable contract. To establish stronger non-invocation evidence, use an appropriate dependency observation technique in 09.07, not here.

### 8.5 Execute and interpret the baseline

Run only the four baseline files (copy as a single line):

```sh
python -m pytest --collect-only -q tests/test_raises_basics.py tests/test_legacy_quantity.py tests/test_quantity_contracts.py tests/test_reader_contracts.py
python -m pytest -q tests/test_raises_basics.py tests/test_legacy_quantity.py tests/test_quantity_contracts.py tests/test_reader_contracts.py
```

Expected collection and successful counts: 6 framework demonstrations, 7 legacy tests, 13 structured quantity tests and 13 reader tests = **39 cases**. Parametrized rows are separate cases. Compare the actual collected names; a missing file or empty collection is not success. For focused feedback use `python -m pytest -q tests/test_quantity_contracts.py::test_invalid_quantity_contract[below-min]` (quote the full node ID in shells that glob brackets). A successful test run normally exits zero; a run with failed tests normally exits one; collection or setup errors require reading the report rather than interpreting a number as a defect diagnosis. This suite does not run a CLI or hosted CI. Record actual counts and status, not the expected counts above, in your evidence.

## 9. Controlled failure experiments — make the contract meaningful

**Purpose:** verify that tests reject the wrong behavior rather than merely produce green output. **Difficulty:** intermediate. Use the same isolated environment and small data. The experiments are intentional, local and reversible. Do not add them to a permanent quality gate, and never change a legitimate expected result to accommodate a defect. Save a clean copy of the lab source in your private workspace, or use a local Git commit. Restore the precise original after each probe. If any probe fails for an unexpected reason, stop, inspect the diagnostic, restore and rerun.

### 9.1 A deliberately mixed probe file

<!-- lab-file: tests/test_contract_probes.py -->
```python
import pytest

from quantity_contracts import QuantityInputError, validate_quantity_record


def unrelated_bug():
    raise NameError("synthetic unrelated defect")


def test_bad_broad_expectation_passes():
    with pytest.raises(Exception):
        unrelated_bug()


def test_narrow_expectation_rejects_unrelated_bug():
    with pytest.raises(QuantityInputError):
        unrelated_bug()


def test_missing_exception_fails():
    with pytest.raises(QuantityInputError):
        validate_quantity_record({"quantity": 7})


def test_bad_setup_passes_without_calling_validator():
    with pytest.raises(ValueError):
        quantity = int("not-a-number")
        validate_quantity_record({"quantity": quantity})


def test_wrong_message_fails():
    with pytest.raises(QuantityInputError, match=r"unrelated-message"):
        validate_quantity_record({})


def test_exact_type_rejects_subclass():
    with pytest.raises(ValueError) as caught:
        validate_quantity_record({"quantity": -1})
    assert caught.type is ValueError


def test_inside_block_skips_wrong_assertion():
    with pytest.raises(QuantityInputError):
        validate_quantity_record({})
        assert False, "unreachable after raise"


def test_outside_block_detects_wrong_reason():
    with pytest.raises(QuantityInputError) as caught:
        validate_quantity_record({})
    assert caught.value.code == "RANGE"
```

These examples purposely include bad tests. Do not treat them as requirements for the real application. Run with `python -m pytest -q tests/test_contract_probes.py` after the baseline. Predict the result: three misleading passes (broad expectation, wrong setup, unreachable assertion); five intended failures (wrong type, no exception, message mismatch, exact-type mismatch and wrong reason). Expected exit status one. Inspect each case; the exact pytest report formatting and durations may differ. A successful `test_bad_broad_expectation_passes` is evidence of the weakness being demonstrated, not a correctness claim. Explain why `test_exact_type_rejects_subclass` fails even though the type family matches; in the real domain contract the custom subclass is intended.

### 9.2 Change only application behavior, not tests

In the disposable `quantity_contracts.py` make one change at a time. Run the targeted command in the last column, inspect failure and restore the original. Commands are arguments after `python -m pytest -q`. Quote node IDs if required.

| Probe | Single change to application | Required diagnostic and target |
|---|---|---|
| P1 | Temporarily replace the RANGE `raise` with `return {"quantity": quantity}`. | `DID NOT RAISE`; `tests/test_quantity_contracts.py::test_invalid_quantity_contract[below-min]`. |
| P2 | Temporarily change that same raise to `raise NameError("synthetic unrelated defect")`. | Unexpected NameError; same target. |
| P3 | Change the RANGE error code to `TYPE` while retaining exception type and message. | Code equality assertion failure; same target. |
| P4 | Temporarily replace `from error` in the JSON translation with `from None`. | Explicit cause assertion fails; `tests/test_reader_contracts.py::test_malformed_json_translates_and_closes[broken]`. |
| P5 | Add `record["quantity"] = 0` immediately before raising the RANGE exception. | Caller-state assertion failure; same target as P1. |
| P6 | Temporarily remove `with stream:` and dedent its entire body one indentation level; do not add any close. | `stream.closed` assertion fails; `tests/test_reader_contracts.py::test_owned_stream_closes_after_success` and the malformed-JSON `broken` case. |
| P7 | Replace `load_record_file`'s body with a `try` around the original return and `except FileNotFoundError: return {"quantity": 0}`. | `DID NOT RAISE`; `tests/test_reader_contracts.py::test_missing_file_propagates`. |

For P6 the test's `finally` still closes the stream after the failing observation. Do not run the leaked-file variant on real files; targeted probes use only in-memory streams. For P5 the exception code and type remain correct, proving that exception checks alone miss the state defect. For P4 note that `from None` suppresses explicit cause and normal chaining display, but the lower-level exception can still exist as implicit context. We check the explicit cause because that is the requirement.

For each probe record the changed line, expected failure, observed result, exact command/exit status, root-cause explanation, and restoration. Then rerun the 39-case baseline and verify every previously passing case is still collected. Check the restored source against the original before saving. These controlled source changes are selected negative controls, not a comprehensive mutation-testing score or an implementation suggestion. The fuller regression-first workflow and CI enforcement belong to 09.10.

## 10. Engineering reasoning and troubleshooting

### 10.1 Diagnose evidence, not just color

| Symptom | Plausible cause | Investigation / corrective action |
|---|---|---|
| `DID NOT RAISE` | Wrong call, wrong input, swallowed exception, missing guard or changed contract. | Verify input independently; check selected node ID; call directly with synthetic input; inspect implementation; do not broaden the expectation. |
| Unexpected `TypeError`, `NameError` or `KeyError` | Defect or incorrect test setup. | Read the exception type and traceback; verify which operation was executed; compare with documented type. |
| Expected family matches but exact type check fails | Subclass returned; possible intentional API extension or contract violation. | Decide using caller requirements; do not assume exact type always required. |
| Regex mismatch | Wrong error, metacharacter interpretation or accidental dependency on wording. | Compare actual message and notes; inspect stable code; correct the test only if its oracle was wrong. |
| AttributeError inspecting `caught.value.code` | Expected exception type may be too broad or custom field missing. | Verify class/instance first and ensure field is documented. |
| Rejection correct but input changed | Prior side effect not undone. | Capture before/after state, isolate mutation, require validation before changes or a genuine rollback policy. |
| Correct rejection but stream open | Ownership or exception-path cleanup bug. | Observe before test cleanup; inspect scope of `with`; verify success and failure separately. |
| A test unexpectedly passes | Wrong setup line throws, post-raise assertions skipped, broad type, weak oracle. | Use narrow scope, independent data, intentional defect probes and actual collection. |
| `fixture not found` or import failure | Environment/discovery problem. | Confirm active interpreter and root, run `--collect-only`, fix setup before evaluating results. |
| Assertion safety check works only in ordinary run | Runtime depends on removable `assert`. | Replace mandatory guard with explicit validation; retest independent behavior under normal and optimized application execution. |

Do not automatically add `except Exception: pass` to silence diagnostics. A failed assertion usually identifies a mismatch, not the complete cause. In the next lesson, you will trace execution and inspect locals with a debugger. Here use minimal input, one changed variable and the test report to establish the first observed contract violation. Treat each proposed explanation as a hypothesis until supported by evidence.

### 10.2 Cost, performance, and state guarantees

For a single ordinary dictionary, typical key lookup and range checking are constant-time operations with a constant-size output. Python integers are arbitrary precision; comparison of arbitrarily large integers is not universally constant-cost. The lab constrains accepted values and data size. With `n` ordinary records, a simple validation loop costs roughly O(n) validation calls; building a list of outputs takes O(n) result space. Failing at row `k` (1-indexed) may visit `k` records before rejection, not necessarily every row. The original caller list may remain unchanged while transient partial results were allocated and then discarded. That is not a transaction.

For the reader, at most 257 characters are requested from an ordinary text stream, then at most 256 characters are passed to the decoder. Parsing and output allocation depend on the text structure; for small ordinary JSON, the work and data representation generally scale with input length, but this is not a universal decoder complexity or resource guarantee. `deepcopy` used in tests scales with the data copied, can consume substantial memory for larger graphs and may invoke custom copy behavior. Limit test fixtures to small plain values. No benchmark measurement is supplied; use M21 for actual profiling, not these theoretical estimates.

Test effort includes setup, execution, diagnosis and maintenance. Exact message assertions are cheap to write but may become expensive to maintain if messages are revised for clarity or localization. Stable error fields add an API commitment and require documentation, but support robust callers and meaningful tests. Exception-family checks permit future compatible subclasses; exact-class checks are justified when distinct classes affect handling. A narrow block costs almost nothing and substantially improves interpretability. Real file tests have more dependencies than pure tests; use a small number to verify the boundary. Do not impose a universal test count or test distribution.

### 10.3 Error-contract review checklist

Before approving a rejection test, ask:

1. Is the rejected condition independently derived from a requirement?
2. Is setup guaranteed to finish before the expectation is established?
3. Is the scope exactly the public action under test, and are post-capture assertions outside it?
4. Does the exception type distinguish expected rejection from unrelated defects? Is subclass behavior appropriate?
5. Are stable attributes tested where required? Is message matching proportionate to its actual contract?
6. Are valid cases, boundary values and conflicting invalid conditions represented? Is error precedence documented where it matters?
7. Are caller state, externally visible effects and resource ownership verified before test cleanup?
8. Does an unrelated operational failure propagate or translate according to an explicit rule?
9. Have you seen the test reject a deliberately wrong behavior for the intended reason?
10. Did you restore the code, check collection, rerun established tests and record limitations?

The test demonstrates the chosen cases and observed properties only. It cannot prove every untested failure path safe, every resource freed, or absence of defects. A good suite documents residual risk instead of making unsupported assurances.

## 11. Real-world engineering applications and AI-assisted verification

| Engineering domain | Exception contract example | Meaningful test evidence |
|---|---|---|
| Software / backend | Missing field, permission rejection, unavailable dependency are distinct conditions. | Unit error fields, integration propagation, public response/exit contract at the boundary; verify no disallowed write. |
| Data engineering | Schema-invalid row and failed file read require different handling. | Domain error code vs `OSError`; preserved source data and no partial accepted batch according to policy. |
| DevOps / SRE | Invalid configuration should fail startup before acquiring resources. | Correct exit and safe diagnostics, no started work; distinguish configuration rejection from transient failure. |
| ML / MLOps | Preprocessing receives an invalid feature, model artifact missing or schema incompatible. | Unit exact type/range rules, integration loader failure/cleanup; no misleading successful inference. Model-quality evaluation is a different concern. |
| Generative AI / agent engineering | Model-generated tool arguments violate schema, while transport failure is an operational problem. | Reject invalid arguments before side effects; separately test authorized tool error and propagation. Never use assertions as authorization or schema enforcement. |
| AI infrastructure | Model server cannot allocate a requested resource or receives an invalid configuration. | Specific documented failure, bounded cleanup, no corrupted state or silent fallback; operational and distributed guarantees require later disciplines. |

These are design examples, not deployed systems. Do not blindly retry validation errors or silently substitute valid-looking values. A retry decision depends on failure category, safety, idempotency and a bounded retry policy; M18 covers that. An exception hierarchy alone does not solve security, governance, model accuracy or distributed consistency.

**AI-assisted verification workflow:** Write the contract, literal expected outcomes and test names yourself before asking an AI assistant to review code. Independently inspect any generated `raises` block for broad type, unrelated setup and skipped assertions. Reject an AI proposal to replace `pytest.raises(QuantityInputError)` with `pytest.raises(Exception)` merely to obtain green tests. Do not accept claims that a try/finally proves cleanup unless the test actually observes the resource state before its own cleanup. Verify generated imports and dependencies against approved sources. Never submit production input or credentials to an assistant. Run unchanged tests yourself, introduce one controlled defect at a time and compare observed diagnostics. Review every source and test diff; keep an unseen case to evaluate the submitted behavior. Explain the code and failure path without AI before recording mastery.

## 12. Independent exercises and mini-project (no complete solutions)

Attempt without AI and without looking at a completed solution. Use the disposable workspace, CPython 3.13 and pytest environment from §7. For each task, write the test plan first, identify a public interface, implement in a new private scratch file and tests, execute collection and selected/full tests, record negative controls and restore the source. No additional curriculum files are required. Keep all inputs synthetic, small and local. Use explicit runtime guards, no network, no secret data, no arbitrary shell commands, no filesystem operations outside the private fixture directory. Run only reviewed local code. Suggested runtime budget: each test invocation should complete in seconds on a typical local machine; if unexpectedly slow, interrupt and investigate rather than increase workload. No heavy resource experiments.

### I1 — Temperature setting rejection (beginner)

**Goal / associated lesson:** §§3–5, exact or family exception behavior, explicit guard. **Prerequisite:** conditions, integer type and AAA. **Problem:** implement `validate_setting(value)` accepting built-in integers from 10 through 30 inclusive; return the same integer on success, raise `ValueError` family for all invalid values. Do not use `assert` as the runtime guard. The expected output for 10 is 10; for 30 is 30; for 9, 31, `True`, `None`, `"20"` it is a rejection. Scope only plain values; no I/O.

Create scratch `setting.py` and `test_setting.py`; use pytest, select independent expected values, and run `python -m pytest -q test_setting.py` from the scratch root. Design at least eight distinct collected cases, including a normal value and both endpoints. Introduce an incorrect return for a rejected value in a disposable copy, observe missing-exception failure, restore and rerun. Demonstrate the explicit guard under `python -O` with an ordinary script or command (not an optimized pytest suite). Hints: separate type and range checks; the subclass policy matters for Boolean; a valid case does not need `raises`. **Acceptance:** all planned cases collected, expected positive result/type, each invalid case rejects, the controlled defect fails for the correct reason and normal and optimized application checks agree. Deliver contract, cases, source, red/green evidence and an explanation of why the type family is sufficient. No resource to close, no rollback needed.

### I2 — Feature identifier with stable diagnostics (intermediate)

**Goal / associated lesson:** §§5–6 and §8.3; custom exception fields and regex trade-offs. **Prerequisites:** M02 strings, M06 exceptions, I1. **Problem:** create a new `validate_feature_id(value)` interface accepting a string of 1–8 ASCII lowercase letters (`a` through `z`) only. Return the original string. Create a custom `FeatureInputError(ValueError)` with public `.code` and `.field`; require exact `FeatureInputError`, field `feature_id`, and precedence `TYPE` before `LENGTH` before `FORMAT`. Examples: `"a"` accepted; `"abcdefgh"` accepted; `""` and `"abcdefghi"` → LENGTH; `"A"`, `"a1"`, `"é"` → FORMAT; `None` → TYPE. No automatic stripping, case conversion or Unicode normalization. Messages must be useful but the complete wording is not contractual. Keep strings ≤20 characters in your synthetic tests. No external files needed.

Use separate scratch files for implementation and tests. Plan a parameter table with explicit IDs and at least one multi-violation case (such as nine uppercase letters) to check precedence. Assert the class, code and field outside the `raises` block. Demonstrate that an unrelated `NameError` and a wrong error code fail meaningful tests; restore code after each. Demonstrate an innocuous message rewrite that leaves code-based tests passing. Hints: ask whether `isalpha()` alone enforces ASCII and lowercase; compare exact type only where the contract demands it; isolate one operation. **Acceptance:** at least ten independent collected cases, including boundaries, type and malformed text; correct precedence; no wrong-type/incorrect-code false passes; no dependence on full message; restoration and full rerun. Deliver source/test files, contract, evidence and explanation of compatibility costs. No resource acquisition or recovery beyond restoring source.

### I3 — Resource ownership and translated errors (intermediate)

**Goal / associated lesson:** §6.3 and §8.4. **Prerequisites:** M06 `with`, chaining, M07 text streams. **Problem:** implement `read_owned_setting(stream)` consuming an open ordinary text stream, taking ownership and closing it on success or rejection. Read at most 17 characters; reject >16 with `SettingReadError` code `TOO_LONG` before conversion; parse an integer using the documented Python `int(text)` behavior for text; translate a conversion `ValueError` to `SettingReadError` code `INVALID_INTEGER` with explicit cause; pass the converted value to `validate_setting` from I1, letting its range error propagate without translating it. Require no change to the earlier `validate_setting` contract. The reader accepts spaces and signs supported by `int`; do not silently claim strict ASCII digit grammar. `" 10 "` returns 10, `"bad"` translates, `"9"` raises the earlier `ValueError` family, `" " * 17` rejects as too long. Use in-memory `StringIO` only; no large or untrusted streams.

Design tests for success, empty, malformed, range failure and length boundary. Include one valid 16-character value (e.g. 10 with surrounding spaces) and 17-character input. Test `.closed` before your own finally cleanup; check the cause only for conversion failure, not range rejection. Use a temporary source change removing the cleanup path to expose a failing resource observation; ensure the test closes even on failure, restore and rerun. Hints: place the conversion in a narrow `try`; move the domain call outside it; `finally` in the test is not the application behavior. **Acceptance:** every planned case collected, correct translation and distinct propagation, both success and failure close, negative control detected, bounded test data and restored source. Deliver source, test plan, evidence and ownership explanation. No production resilience or hostile stream claim.

### P1 — Batch feature intake error contract (independent mini-project)

**Purpose:** integrate requirement-based error contracts, side-effect checks, error propagation and resource ownership without solving the later faulty-transform module project. **Difficulty:** intermediate. **Prerequisites:** all lessons in SC01, especially §7–9 and I1–I3. **Stack:** Python 3.13, pytest 9.0.2, `json`, `io`, `copy`, optional `pathlib` and `tmp_path` for local integration. **Context:** a small feature preparation boundary receives a JSON list of feature identifiers and integer weights. Invalid input must be rejected predictably before returning any accepted list. The component is educational, not production ingestion.

**Functional requirements:** implement `validate_features(records)` and `read_owned_features(stream)` in a new scratch directory. Accept a list of at most four ordinary dictionaries containing `feature_id` satisfying I2 and `weight` a built-in integer 0–10 inclusive. Extra fields ignored. Preserve order and duplicates; return a new list of new dictionaries; empty list is valid. Reject the whole batch for an invalid record; no returned partial data or input mutation. Use custom `FeatureBatchError(ValueError)` with exact class, stable `.code`, `.index` (zero-based record index or `None` for batch/decoder errors), and `.field`. Define and document distinct codes for shape, count, missing field, type, format, range, text length and JSON syntax. Error precedence: list shape and count first, then records in order, within record check record shape, feature ID presence/validity, then weight presence/type/range. Document feature-ID type/length/format precedence consistent with I2. The reader accepts at most 512 decoded characters, reads at most 513, takes ownership, closes on success/failure, translates only JSON decoder syntax errors with explicit cause and lets domain errors propagate. Non-standard JSON parser behavior must be stated; no complete security parser claim. No external writes; no real model invocation.

| Case | Independent expectation |
|---|---|
| `[]` | Fresh empty list. |
| `[{"feature_id":"a","weight":0},{"feature_id":"a","weight":10}]` | Same values/order including duplicate ID; distinct returned dictionaries. |
| One valid record followed by `{"feature_id":"b","weight":true}` | Weight type error at index 1, no mutation. |
| `[{"feature_id":"A","weight":-1}]` | Feature ID format error at index 0 takes precedence. |
| Five otherwise valid records | Batch count error, index `None`. |
| Malformed JSON text | JSON syntax error with decoder cause, stream closed. |
| Valid JSON with invalid weight | Domain error, not syntax error; stream closed. |

**Proposed scratch structure:** `feature_intake.py`, `tests/test_features.py`, `tests/test_reader.py`, `notes.md` (learner-created scratch files only). Start with requirements and literal oracles; implement pure validation before the reader. Write tests first for chosen cases, then implement and iterate. Use independent parametrized data, verify the class/code/index/field and state, and check valid output type, identity and order. For resource tests use `StringIO`, close in test finally only after observing actual state. Limit fixture text to ≤530 characters and records to ≤5. Add one additional unseen-invalid-condition test designed without AI (e.g. competing missing fields or different position) and document what remains untested. Test a wrong error code, leaked resource and partial mutation by deliberately changing only disposable application code, record the intended failures and restore. Do not delete or weaken tests to pass.

**Deliverables:** plain-language contract and failure precedence, original test plan, implementation, collected test list, actual command results, three red/green probes with diff/restoration, safe resource cleanup, limitation register and an independent verbal explanation. **Acceptance:** at least 15 meaningful collected cases including valid, boundary, malformed, missing, invalid type and multiple-invalid precedence; both resource paths observed; exact reason and index; original data unchanged on success/rejection; all three negative controls detected for the intended reasons; complete suite restored and reviewed; no network or external effects; no unreviewed AI-generated change. The count is a minimum learning criterion, not an industry coverage threshold. A learner who fails a required check should remediate and rerun rather than mark the project done. No complete solution is supplied here.

## 13. Knowledge assessment — answer independently

1. Explain the distinction between a Python `assert`, `raise`, and `pytest.raises`. Predict the optimization experiment in §4.2 and explain why it is unsafe to put validation side effects in asserts.
2. Why can a correct program raise an exception for invalid input? Give an example of the same exception class being a defect under a different requirement.
3. Draw a four-path execution diagram for `pytest.raises`: matched type, wrong type, no exception, mismatched message.
4. Why is `pytest.raises(Exception)` dangerous? Give an unrelated exception that would pass.
5. Explain why setup inside a raises block can produce false confidence even with a narrow exception type.
6. Where do you assert `caught.value.code`? What happens to statements after a raising call within the block?
7. Compare `pytest.raises(ValueError)` and `caught.type is ValueError`. Give one good use case for each.
8. What are the differences among `.type`, `.value`, `.args`, `.traceback`, and `.__cause__`? Which object owns each attribute?
9. Why is `match=r"[0, 100]"` not a literal interval match? Explain regex search, escaping and exception notes.
10. Why might a stable error code be a better contract than full human-readable text? When is exact text justified?
11. Distinguish a bare re-raise, explicit chaining and natural propagation. Explain which case the JSON adapter uses.
12. If the application mutates an input list before raising a required exception, has it fulfilled a no-mutation contract? How do you test this?
13. Explain the difference between an owned and borrowed resource. Why should the test observe `closed` before its own cleanup?
14. Classify the guided examples by actual dependencies; which tests would you add at a real CLI boundary? Why not expect its internal Python exception in an external process test?
15. An AI assistant reports a failing test was fixed by broadening the exception type and deleting an error-code assertion. Describe how to evaluate the proposed change and preserve evidence integrity.

Do not treat memorized definitions as mastery. Draw a trace or construct a new small example for each answer where useful. Reattempt any question that cannot be defended from a requirement, an execution observation or a correct language mechanism.

## 14. Mastery verification and evidence record

Use the following proposed lesson-level gate in conjunction with the stage and module completion requirements. It does not replace their approved criteria. Record the result after you actually complete the work, not when you read the lesson.

| Gate | Required evidence |
|---|---|
| G1 — Readiness | Explain type equality, exception flow, ownership and pytest selection without assistance. |
| G2 — Language mechanism | Both ordinary and optimized application runs of the assertion demonstration, with explanation. |
| G3 — Guided suite | All 39 baseline cases collected and passed in the approved environment; record actual version, output and command status. |
| G4 — Probe behavior | Explain all eight deliberate probe results; demonstrate at least P1, P2, P3, P4, P5 and P6, and P7 for file propagation; restore and rerun baseline. |
| G5 — Independent coding | I1–I3 and P1 meet their acceptance criteria, with source and unchanged test-oracle evidence. |
| G6 — Independent defence | Correctly answer the assessment questions and explain a novel invalid-input case, resource path and type choice without AI. |
| G7 — Safety and reproducibility | Synthetic data, reviewed dependencies, no production effects, cleaned resources, complete limitations and actual evidence. |

If a required check fails, mark NEEDS REWORK; if tooling, approved environment or evidence is unavailable, mark BLOCKED. PASS only after every applicable gate is supported. The completed theoretical lesson and a green reference suite do not establish your independent mastery. Repeat a changed case after a delay, and explain why the chosen test would fail under a wrong implementation.

Copy this evidence record to private notes, not an additional curriculum entry:

```text
Lesson: 09.08 — exception contracts
Date/time and timezone:
OS / interpreter / Python version:
pytest and dependency versions / source approval / lock status:
Optimization mode and working directory:
Source revision or digest:
Requirement IDs / independent expected values:
Command / selected cases / expected exit:
Actual output / exit / collected, passed, failed, skipped counts:
Intentional failure ID / modified line / observed diagnostic:
Restoration check / full rerun:
State before/after / resource ownership and observed closure:
Unexecuted checks / limitations / remaining risks:
Independent exercise and assessment evidence:
AI assistance used (if any) / independent review and defence:
Disposition: NOT RUN / NEEDS REWORK / BLOCKED / PASS
```

Save only sanitized evidence. Do not persist raw exception frames, production data or secrets. Keep expected and observed results separate; do not copy the expected output into the actual-output field. After saving evidence, remove only disposable files you created in the verified scratch workspace, including intentional probe files; never delete personal or system paths. Deactivate the lab environment if activated. Keep original curriculum files unchanged. Pytest temporary fixture retention is tool-managed; review your private test directories before cleaning them.

## 15. Summary and subsequent learning progression

An exception is one possible public outcome, not automatically a bug or proof of rejection correctness. A robust exception contract specifies the condition, appropriate error category, stable fields when needed, propagation or translation, side effects and resource obligations. Explicit runtime validation survives normal optimization; test assertions verify behavior, not enforce production trust boundaries. `pytest.raises` catches a matching exception family, and narrow scope plus post-capture checks prevent many false positives. Use regex only for meaningful message requirements; prefer stable structured fields when callers depend on them. Preserve explicit causes when required, and verify the actual resource state before test cleanup. Test success as well as failure, independently challenge tests and record what remains unknown.

This concludes SC01. The next scheduled file is `SC02-Systematic-Debugging-and-Minimal-Reproduction/05-debuggers-breakpoints-and-call-stacks.md` (position 06/69, 06/16). You will learn to locate the cause of a failing contract through breakpoints, local state and call stacks, without guessing or weakening tests. Subsequent traceback/MRE, test-double, environment-isolation and regression-first CI lessons deepen these practices. Proceed only after satisfying the applicable learning and curriculum progression requirements.
