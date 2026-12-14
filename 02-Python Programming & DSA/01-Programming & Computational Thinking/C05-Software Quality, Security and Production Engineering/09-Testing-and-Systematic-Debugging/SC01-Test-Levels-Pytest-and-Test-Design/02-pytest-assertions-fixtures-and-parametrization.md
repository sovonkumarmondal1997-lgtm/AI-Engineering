# 02 — pytest Assertions, Fixtures and Parametrization

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 09-Testing-and-Systematic-Debugging  
**Subcategory:** SC01-Test-Levels-Pytest-and-Test-Design  
**Lesson:** 02/10 numbered lessons; scheduled position 02/16 (module), 02/69 (category, supplied schedule)  
**Learning baseline:** CPython 3.13; pytest 9.0.2 for the demonstrations  
**Suggested study time:** 3–4 hours, including independent practice and review.

## 1. Purpose and learning outcomes

In the preceding lesson you learned to choose the right testing boundary and to compare observed behavior with an independently determined expectation. You now need a practical way to write, run, organize and repeat those checks without duplicating setup for every test. This is where pytest becomes useful.

Imagine a data pipeline accepting amounts of `0`, `12`, and `100` but rejecting malformed input. Instead of manually invoking the program for every value, you can describe the cases in a table, let pytest run them individually, and receive a report identifying exactly which case failed. When a test requires a file or another resource, pytest can create it before the test and arrange cleanup afterward. This is valuable for software correctness, reliability and maintainability, but the framework cannot decide what the correct business behavior should be. You still own the requirement and oracle.

By completing this lesson, you should be able to:

1. Prepare an isolated Python environment, install a reviewed pytest version and verify that the runner belongs to that interpreter.
2. Explain default test discovery, inspect collected node IDs and run a suite, a file, a single test or one parameterized case.
3. Explain ordinary Python assertions versus pytest assertion rewriting, interpret failure details and write meaningful comparisons.
4. Create fixtures, request them by name, compose fixture dependencies and explain when values are cached and released.
5. Select appropriate fixture scopes and demonstrate independent mutable state and yield-based resource cleanup after an intentional failure.
6. Convert duplicated tests into a parameterized input/expected-output table, predict the count and identify individual failures without weakening expectations.
7. Diagnose common discovery, import, setup, assertion, scope and parametrization problems; record reproducible evidence and defend the tests independently.

**Scope:** foundational pytest usage only. Detailed Arrange–Act–Assert design belongs to 09.03; boundary and regression strategy to 09.04; exception contracts to 09.08; mocking to 09.07; temporary-path and monkeypatch techniques to 09.09; CI to 09.10. Advanced plugins, hooks, `conftest.py` architecture, coverage and test matrices belong to M20. No external service is required.

## 2. Prerequisites and entry diagnostic

| Prior knowledge | Where to revise | Why it matters now |
|---|---|---|
| Requirements, preconditions, postconditions and independent expected outcomes | M01, M04 | Design meaningful assertions. |
| Functions, arguments, return values, lists, tuples and dictionaries | M02–04 | Read test signatures and case tables. |
| Mutable objects and aliasing | M02, M05 | Understand shared fixture and parameter state. |
| Explicit exceptions, `try/finally`, `with` | M06 | Understand rejection and resource cleanup. |
| Text files, UTF-8 and paths | M07 | Create a controlled temporary CSV file. |
| Python modules, imports and virtual environments | M08 | Install and run tests in the correct project. |
| Test levels, oracle, test boundary and isolation | [09.01](01-test-levels-unit-integration-and-end-to-end.md) | Distinguish tool behavior from test purpose. |

Only a minimal decorator/generator bridge is needed; deeper mechanics belong to M12. You do not need to complete M12 first. The prior lesson's mastery is a learner prerequisite, not something inferred from having a copy of that file.

**Readiness diagnostic (without AI):** Write a function returning twice an integer, calculate the expected outputs for `0` and `7` on paper, check them using `assert`, and explain why `assert actual` does not prove that `actual == 14`. Create two separate lists and show that appending to one does not mutate the other. Explain the purpose of `finally`. Run `python --version` in your terminal. If any of these fail, revise the corresponding prior module; if you cannot explain why a test belongs to a specific level, return to 09.01 before starting the guided work.

## 3. Fundamental terminology and the pytest execution model

| Term | Meaning |
|---|---|
| pytest | A Python testing framework/runner that collects, executes and reports tests. |
| Test module | An importable Python file containing test functions or other supported test objects. |
| Test item | A single collected runnable case, including an individual parameterized invocation. |
| Collection | Finding/importing test modules and building the list of test items. |
| Node ID | A pytest identifier such as `tests/test_amount.py::test_normalize[zero]`. |
| Assertion | A check of a condition that should hold; a false condition normally raises `AssertionError`. |
| Oracle | An independently justified expected result or rule against which an observation is checked. |
| Fixture | A pytest-managed provider of test setup, data or resources, optionally with cleanup. |
| Scope | The lifecycle boundary over which a fixture instance may be reused. |
| Dependency | A resource or value required by a test or another fixture. |
| Parametrization | Generating multiple collected cases from a test definition and specified argument values. |
| Setup / call / teardown | The phases of preparing a test, executing its body and releasing its resources. |

A runner does more than execute a script from top to bottom. A typical session proceeds as follows:

```text
python -m pytest tests
        |
        v
Read options/configuration; determine collection targets
        |
        v
Import test modules; discover test functions
        |
        +--> expand parameter tables into individual items
        |
        v
For each selected item:
    setup required fixtures --> call the test --> teardown ended scopes
        |
        v
Aggregate outcomes, diagnostics and process exit status
```

Collection can execute import-time Python code. Never collect tests from a repository you have not reviewed and do not point pytest at your entire home directory. `--collect-only` avoids the ordinary test-call phase, but it is not a sandbox and does not prevent import-time side effects or all plugin activity.

If setup fails, the test body may never run. If the body fails, ordinary pytest-managed teardown still runs for fixtures that successfully acquired and yielded their resources. A teardown error can be reported even when the test body passed. A session can have passing tests and errors at the same time. Inspect the final summary, collection count and exit status, not only a green dot.

pytest is not a testing level: a pure function test, a real file-parser integration test and an end-to-end command test may all use the same framework. Pick the boundary first. The runner does not know whether your test oracle is correct or your test is useful.

## 4. Prepare a safe, isolated learning environment

Use a **new disposable folder** called `pytest-foundations-lab` in a workspace you own, outside the curriculum tree. The following files are local practice artifacts, not additions to the roadmap. Do not copy secrets or real production records. Use Python 3.13 installed by an approved route; no administrator permissions, paid services or GPU are needed. Use an approved package index or reviewed offline wheelhouse. The demonstration pin is for reproducibility, not a claim that it is the newest or safest version. Consult your dependency policy for upgrades.

On Linux/macOS, in a shell, from a parent workspace where this folder does not yet exist:

```bash
mkdir pytest-foundations-lab
cd pytest-foundations-lab
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install pytest==9.0.2
python --version
python -m pip --version
python -m pytest --version
python -m pip check
```

On Windows PowerShell, if the Python launcher is available:

```powershell
mkdir pytest-foundations-lab
cd pytest-foundations-lab
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install pytest==9.0.2
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
```

For all later commands, replace `python` with `.\.venv\Scripts\python.exe` on Windows if you have not activated the environment. PowerShell activation is optional (`.\.venv\Scripts\Activate.ps1` if already permitted); do not weaken system execution policy. On POSIX, you can similarly invoke `.venv/bin/python` directly. If a command is missing, check M08 rather than changing system Python. Installation needs network access unless the approved artifacts are already local. If installation is prohibited or unavailable, mark practical execution blocked, not passed.

`venv` isolates Python dependency installation, not filesystem access, network access or process privileges. `python -m pip` and `python -m pytest` use the chosen interpreter; a bare `pip` or `pytest` executable might come from another environment. Confirm identity:

```bash
python -c "import sys, pytest; print(sys.executable); print(pytest.__version__)"
python -m pip freeze
```

Record installed versions in private notes; `pip freeze` is an inventory of installed distributions, not a complete artifact-hash lock or proof of supply-chain security. Review output before sharing it. Work without third-party pytest plugins in this exercise; they can change collection/reporting. In a fresh isolated environment, pytest's own built-in plugins are sufficient.

## 5. Discovery, test selection and configuration

### 5.1 Default naming conventions

Under standard pytest discovery, common test filenames start with `test_` or end with `_test.py`. Test function names start with `test` (use `test_` consistently for clarity). pytest also supports `Test`-prefixed classes without a custom `__init__` and `unittest.TestCase` subclasses. This lesson uses ordinary functions only.

| Example | Expected under ordinary directory collection |
|---|---|
| `test_amount.py` with `def test_zero(): ...` | Collected. |
| `amount_test.py` with `def test_maximum(): ...` | Collected. |
| `amount_checks.py` with `def test_zero(): ...` | Not normally discovered by filename. |
| `test_amount.py` with `def check_zero(): ...` | Not normally collected as a test. |
| `amount.py` containing application functions | Not normally a test file. |

Explicitly selecting a file, configuration changes or plugins can alter discovery. A helper function is useful even when not collected; call it from a test or fixture if it participates in verification. Defining a function does not execute it. Importing a test module does execute its module-level statements and decorators, so avoid resource acquisition and heavy processing there.

### 5.2 A small project configuration

Create the following file at the root of the disposable folder. It uses the established INI-style pytest settings inside TOML, compatible with the selected pytest release. The `[tool.pytest.ini_options]` table is configuration for pytest, not a Python packaging declaration. `testpaths` sets the default starting directory when no path is specified and pytest runs from the root directory; explicit paths may override it.

<!-- file: pyproject.toml -->
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_functions = ["test_*"]
```

Note that this deliberately narrows the function pattern to the `test_` convention; it is not a description of every possible default discovery behavior. Avoid changing the patterns simply to hide failing tests. The reported `rootdir` identifies the configuration/node-ID base, not a guarantee that your application imports resolve. For this small flat layout, run `python -m pytest` from the directory containing `amount_normalizer.py`. The Python `-m` invocation normally adds the current directory to the import path; packaged applications should use the install/layout practices from M08 rather than manual `sys.path` hacks.

### 5.3 Useful commands and outcome meanings

Run the following commands **after** creating the files in section 8. In each example, `-q` reduces verbosity and `-v` increases it. Use explicit selection rather than relying on a prior run's cached selection.

| Command | Purpose |
|---|---|
| `python -m pytest --collect-only -q` | List the collected node IDs and count without running test bodies. |
| `python -m pytest -q` | Run configured test suite and show a concise report. |
| `python -m pytest -v` | Display individual case results. |
| `python -m pytest tests/test_amount.py -q` | Run one test module. |
| `python -m pytest "tests/test_amount.py::test_normalize[zero]" -q` | Run one parameterized item. Quotes prevent shell globbing. |
| `python -m pytest -k zero -q` | Select items by a name/keyword expression; inspect actual selection. |
| `python -m pytest -x -q` | Stop after the first failure/error; not full-suite evidence. |
| `python -m pytest --setup-show -q` | Display fixture setup/teardown activity. |
| `python -m pytest --fixtures tests/test_fixtures.py` | Inspect available fixture names and descriptions. |
| `python -m pytest -s -q` | Disable normal stdout/stderr capture for demonstration; use only synthetic data. |
| `python -m pytest --tb=short -q` | Display shorter tracebacks. |

On POSIX, immediately after the run, `echo $?` shows the exit status. In PowerShell, `$LASTEXITCODE` reports the last native program status. In pytest 9.0.2, the public exit codes are:

| Code | Meaning |
|---:|---|
| 0 | A successful run (inspect skips, expected failures and collection before accepting evidence). |
| 1 | Tests failed or execution-phase errors occurred. |
| 2 | Interrupted session, also commonly used for collection errors. |
| 3 | Internal pytest error. |
| 4 | Command usage error. |
| 5 | No tests collected. |

Later versions may add meanings; check the installed version. A skip or an expected failure (`xfail`) does not demonstrate a behavior passed. Do not introduce these outcomes to conceal a defect. A run stopped with `-x`, or a filtered run, is not equivalent to running every required test. Full CI policy is covered in 09.10 and M20.

## 6. Assertions: from Python semantics to pytest diagnostics

### 6.1 What Python itself does

An `assert` statement expresses a condition you expect to hold. Under ordinary (non-optimized) Python execution, a false condition raises `AssertionError`; an optional expression after a comma supplies diagnostic context. Conceptually, `assert condition, message` means the following when `__debug__` is true: evaluate the condition; if false, raise `AssertionError(message)`. The message expression is evaluated on failure. No success message is printed by ordinary Python just because an assertion passes.

**Illustrative expressions** (not separate practice files):

```python
actual = 12
assert actual == 12
assert isinstance(actual, int)
assert actual != 0, "nonzero amount expected"
```

The `==` operator compares equality, `is` compares identity, and `assert value` tests truthiness. A common error is writing `assert actual, expected`; this checks whether `actual` is truthy, not whether it equals `expected`. Another is `assert (actual == expected, "message")`, which creates a non-empty tuple that is truthy (Python may warn). Do not put assignments or required operations inside assertions. In particular, `assert save_record(...)` can lose the call under ordinary optimized Python execution. Use explicit runtime validation for invalid external input, authorization and business rules; tests should check that validation instead of relying on assertions as production defenses.

Run these commands in the disposable folder:

```bash
python -c "assert 2 + 2 == 5"
python -O -c "assert 2 + 2 == 5; print('ordinary assert omitted')"
```

Expected: the first produces an `AssertionError` and nonzero exit status; the second prints its message and exits successfully because ordinary assertions are removed under `-O`. These are deliberately separate from pytest. pytest may rewrite assertions in collected tests, so optimized execution of rewritten tests is not identical to ordinary Python. Do not run this course's tests under `-O` or `PYTHONOPTIMIZE`.

### 6.2 What pytest adds: assertion rewriting and introspection

Ordinary Python does not automatically describe every operand of a failed comparison. pytest can transform the abstract syntax tree (a structured representation of parsed Python code) of discovered test modules before execution. This instrumentation retains information useful for reporting values and differences when an assertion fails. It is an import-time mechanism, not a new Python assertion keyword and not a proof engine. Imported helper/application modules are not automatically rewritten simply because they are called from a test; specialized registration belongs to M20.

```text
assert actual == expected
      |
      v
pytest imports and rewrites eligible test module
      |
      v
evaluate comparison at runtime
      |                         |
      true                      false
      |                         |
      continue                  failure details (operands/diff, location)
```

For example, `assert {"amount": 1} == {"amount": 0}` should fail; a pytest report can identify the differing `amount` value. Plain Python may provide only the exception and location unless you supply a message. Use `--assert=plain` in the controlled failure experiment to compare the reporting mechanisms; this disables rewriting, not the ordinary test check. Normal pytest execution should retain rewriting. Exact display varies by version, types, verbosity and available source.

### 6.3 Choose an assertion that matches the contract

| Contract | Useful assertion | Why |
|---|---|---|
| Amount converted to zero | `assert actual == 0` | Zero is valid despite false truthiness. |
| Result has exact mapping contents | `assert result == {"amount": 12}` | Checks value and expected keys. |
| Boolean is not an integer result | `assert type(result["amount"]) is int` | `True == 1` in Python, so equality alone may miss a wrong type. Use exact type only when contract requires it. |
| Input not changed | `assert record == original` | Verifies an observable state guarantee; take an appropriate independent copy before the call. |
| New dictionary promised | `assert result is not record` | Checks object identity when a new object is part of the contract. |
| Approximate float | `assert value == pytest.approx(0.3)` | Useful for a genuine floating-point tolerance contract; default tolerance is not appropriate for every domain. |
| Invalid input | `with pytest.raises(ValueError): ...` | Checks rejection; use a narrow context. Detailed exception rules belong to 09.08. |

Do not assert `result is not None` when the real requirement is a specific amount. Do not compute the expected value using the function under test. Use meaningful independent expected values and explicit failure checks. More than one assertion is appropriate when they describe the same behavior (for example, content and non-mutation).

## 7. Fixtures: dependency management and lifecycle

### 7.1 From repeated setup to a fixture

Without a fixture, every test might create the same small input dictionary manually. Repetition is not always harmful, but repeated complex setup or cleanup is a maintainability problem. A fixture is an explicitly declared provider that pytest invokes when needed. A small example, used in the complete lab:

```python
import pytest


@pytest.fixture
def raw_record():
    return {"amount": "12"}
```

The `@pytest.fixture` decorator marks/registers a function as a fixture. A decorator is Python syntax that applies a callable to a function at definition time; you need not implement decorators yourself here. A test requests the fixture through a parameter named `raw_record`. pytest looks up that name, invokes the provider when required and passes its result to the test. The parameter is not a string argument and is not resolved by inspecting its type annotation. Calling `raw_record()` directly is not the supported way to use a fixture; put ordinary reusable operations in helper functions and let pytest manage the fixture.

### 7.2 Fixtures can depend on other fixtures

The following diagram describes the lab's `normalized_record` fixture, which takes `raw_record` as an argument:

```text
raw_record  (fresh dictionary)
     |
     v
normalized_record (calls normalize on raw_record)
     |
     v
test_normalized_fixture(raw_record, normalized_record)
```

pytest resolves the required dependencies before calling the test. For an ordinary function-scoped fixture, requests for that fixture within the same test share its cached object. A dependent fixture and the test do not receive two separate dictionaries just because they both requested the name. A different test item receives fresh setup when using the default scope. This is critical for mutable objects.

Fixture order is governed by scope, dependencies and (where used) autouse behavior, not a reliable rule based on the order of function definitions. Prefer explicit dependencies rather than depending on incidental order. If a setup function raises an exception, its dependent fixtures and tests cannot proceed normally; inspect the setup error before blaming application logic.

Fixtures are not oracles. A fixture that calls `normalize` to obtain the actual output is fine if the test compares that output against an independently specified literal. A fixture returning `normalize(record)` as the expected result for another call to `normalize(record)` would be circular.

### 7.3 Scope: how long can a fixture be reused?

| Scope | Typical lifetime of one non-parametrized instance | Appropriate example | Risk |
|---|---|---|---|
| `function` (default) | One test item | Mutable dictionary, temporary per-test state | Repeated expensive setup. |
| `class` | Tests in a test class | Shared immutable data for a group | Cross-test mutation. |
| `module` | Tests in one test module | Read-only lookup table | State persists across functions. |
| `package` | Tests within the relevant package scope | Shared immutable package-level dataset | Hidden dependencies and wider impact. |
| `session` | A test session | Fixed immutable configuration | State leak across many tests. |

Fixtures are ordinarily created when requested and released when their scope ends. Scope is not the same as availability (which tests can discover a fixture). Parametrized fixtures can be instantiated more than once within their scope; a session is not a global singleton across separate pytest processes. A narrow-scoped fixture can depend on a broader one; the reverse can cause `ScopeMismatch`. For example, a session-scoped fixture cannot depend on the per-test `raw_record` fixture. Module 20 covers complex availability and fixture architecture. Keep fixtures local to a test module here.

**Rule of thumb:** default to function scope for mutable state. Use broader scope only when reuse is justified by measured or reasoned setup cost and the resource's state is immutable or safely reset. A shared mutable list or dictionary can make tests pass only in a particular order. Copying shallowly is insufficient for nested mutable values; design fresh data or use an appropriate deep copy when required.

### 7.4 `return` versus `yield` and cleanup

A `return` fixture supplies a result. Use it for simple data with no external cleanup. A yield-based fixture suspends at `yield` and passes a value to the requester. When the fixture's lifetime ends, pytest resumes the generator for cleanup; the value must be yielded exactly once. Generator details belong to M12, but the following model is sufficient:

```text
setup: acquire resource
        |
        v
      yield resource ------> test reads/writes resource
                                   |
                            pass or ordinary failure
                                   |
        <--------------------------+
        v
teardown: close/release resource; reverse dependency order
```

Use a context manager or `try/finally` to protect acquisitions. In a yield fixture, code after `yield` runs during normal managed teardown even if the test assertion fails. If setup raises before reaching `yield`, the code simply placed after `yield` is not reached; use `with` or `finally` around the already acquired resource. Successfully established other fixtures still get their normal teardown. Process termination, interpreter crash, power loss or operating system failure can prevent cleanup entirely. No fixture is a substitute for resource ownership and recovery design.

For local files, `TemporaryDirectory` provides a context-managed private scratch directory. Opening a file with `with` closes the handle before directory deletion (important on Windows). The built-in `tmp_path` fixture also provides per-test paths, but pytest may retain recent directories for diagnosis; it does not promise immediate deletion. Here we use a context-managed temporary directory because we want to demonstrate deletion during teardown. Detailed `tmp_path`, restoration and monkeypatch are covered in 09.09.

### 7.5 Cost and isolation trade-off (hypothetical calculation)

Suppose an expensive setup takes 200 ms and the test call takes 5 ms. For 20 sequential tests, if setup runs before every test, the simplified total is `20 × (200 + 5) = 4100 ms`. If a safe immutable resource is created once, the simplified total is `200 + 20 × 5 = 300 ms`. Both exclude teardown, runner overhead and scheduling. This is a theoretical calculation, not a measured speedup. Broadening scope might save time but risks cross-test contamination. Do not trade correctness for speed without evidence.

## 8. Guided practical A — Build a complete reproducible suite

**Difficulty:** beginner to intermediate. **Purpose:** apply the execution model, assertion semantics, fixtures, dependency chains, cleanup and parameterized case reporting. **Prerequisites:** sections 2–7. **Tools:** Python 3.13, pytest 9.0.2 and standard library only. **Workspace:** the new private folder from section 4. All test files below are created in that folder, never in the curriculum tree.

### 8.1 Problem, functional requirements and constraints

Reuse the `normalize` behavior from 09.01, as a standalone module. This is not a new business policy. The guided test table exercises a representative subset of its contract. The original CSV/SQLite/CLI integration is not repeated here because this lesson focuses on pytest mechanics.

| ID | Behavioral contract |
|---|---|
| R1 | Accept a dictionary with an `amount` string. Trim surrounding whitespace; remaining text must be 1–3 ASCII decimal digits and represent 0–100 inclusive. |
| R2 | Return exactly `{"amount": integer_value}`, with an integer value and a new dictionary. Do not mutate the input. |
| R3 | Raise `ValueError` for non-dictionary, missing/non-string amount, malformed representation or outside range. |
| R4 | For the local test file demonstration, create a synthetic CSV containing header `amount` and one record `12`, read it using the real CSV parser, verify the parsed value and clean up the owned directory. |
| R5 | Each test item must receive independent mutable state; shared fixture data, if any, must be immutable. |

These are intentionally small bounded examples: fewer than 30 test items, one local tiny file, no network, no subprocess in application code and no sensitive data. The normalizer is not a general-purpose hostile-input protection mechanism; resource-boundary design is covered later. R3 verifies the selected rejection cases without inspecting brittle error wording. Use only data described below.

### 8.2 Establish expected outputs before coding

| Case ID | Raw amount | Expected integer |
|---|---|---:|
| zero | `"0"` | 0 |
| normal | `"12"` | 12 |
| maximum | `"100"` | 100 |
| padded | `" 007 "` | 7 |
| one | `"1"` | 1 |

Rejected dictionaries: `{"amount": "101"}`, `{"amount": "-1"}`, `{"amount": ""}`, `{"amount": True}`, `{}`, `{"amount": "１２"}`; also reject the non-dictionary `None`. These inputs are selected from the stated contract, not inferred from code output. The Unicode full-width digits are rejected because the contract specifically restricts ASCII. Do not silently reinterpret the specification to match an implementation.

### 8.3 Local project layout

Create the `tests` directory in the workspace. Use the `pyproject.toml` already defined in section 5.2. Your local layout should look like this (generated cache directories are not listed):

```text
pytest-foundations-lab/
├── .venv/
├── pyproject.toml
├── amount_normalizer.py
└── tests/
    ├── test_amount.py
    ├── test_fixtures.py
    └── test_scopes.py
```

### 8.4 Application implementation

Create `amount_normalizer.py` exactly as below. It is the same normalization function as File 01, extracted to remove unrelated I/O dependencies. Read the contract and predict the outcome of `" 007 "` before running it.

<!-- file: amount_normalizer.py -->
```python
def normalize(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    raw = record.get("amount")
    if not isinstance(raw, str):
        raise ValueError("amount must be text")
    text = raw.strip()
    if not (1 <= len(text) <= 3 and text.isascii() and text.isdecimal()):
        raise ValueError("amount must contain 1 to 3 ASCII digits")
    amount = int(text)
    if not 0 <= amount <= 100:
        raise ValueError("amount outside allowed range")
    return {"amount": amount}
```

Trace for `{"amount": " 007 "}`: `.get()` reads the string, `strip()` yields `"007"`, the representation checks pass, `int` returns `7`, the inclusive range check passes, and the function allocates a new dictionary. The original remains unchanged. For `True`, string validation rejects before integer conversion. For length L, trimming may cost O(L) time/space; representation validation and conversion after the length check are bounded by three characters. No external I/O occurs. Tests on the function alone are unit tests.

### 8.5 Start with two simple tests, then replace duplication

In `tests/test_amount.py` first write this intermediate version. Run `python -m pytest tests/test_amount.py --collect-only -q` and then `python -m pytest tests/test_amount.py -q`. Expect two collected/passing cases. This is a complete intermediate version, **replace it** in section 8.6 rather than appending to it.

<!-- intermediate-file: tests/test_amount.py -->
```python
from amount_normalizer import normalize


def test_zero():
    assert normalize({"amount": "0"}) == {"amount": 0}


def test_normal():
    assert normalize({"amount": "12"}) == {"amount": 12}
```

These tests are easy to read but repeat a pattern. A table of case data becomes valuable when testing a family of similar behaviors. Keep distinct workflows as distinct tests; parametrization is not a reason to hide unrelated actions in one large function.

### 8.6 Parametrization: turn the table into distinct tests

`@pytest.mark.parametrize` attaches parameter metadata to a test definition. During collection, pytest expands the rows into separate items. The argument name string (or tuple/list of names) identifies test parameters, and each row must match the number of names. With one parameter, a sequence of individual values is sufficient. `pytest.param` gives a row an explicit `id`, useful for precise selection and readable reporting.

Replace `tests/test_amount.py` with the following full version:

<!-- file: tests/test_amount.py -->
```python
import pytest

from amount_normalizer import normalize


@pytest.mark.parametrize(
    "raw, expected",
    [
        pytest.param("0", 0, id="zero"),
        pytest.param("12", 12, id="normal"),
        pytest.param("100", 100, id="maximum"),
        pytest.param(" 007 ", 7, id="padded"),
        pytest.param("1", 1, id="one"),
    ],
)
def test_normalize(raw, expected):
    record = {"amount": raw}
    original = record.copy()
    result = normalize(record)
    assert result == {"amount": expected}
    assert type(result["amount"]) is int
    assert record == original
    assert result is not record


@pytest.mark.parametrize(
    "record",
    [
        pytest.param({"amount": "101"}, id="too-large"),
        pytest.param({"amount": "-1"}, id="negative"),
        pytest.param({"amount": ""}, id="empty"),
        pytest.param({"amount": True}, id="boolean"),
        pytest.param({}, id="missing"),
        pytest.param({"amount": "１２"}, id="non-ascii"),
        pytest.param(None, id="not-dict"),
    ],
)
def test_rejects_invalid(record):
    with pytest.raises(ValueError):
        normalize(record)
```

**Walkthrough:** pytest creates five invocations of `test_normalize` and seven of `test_rejects_invalid`. Each row provides inputs, not expected code execution. `raw` and `expected` are bound from the selected row. The test creates its own dictionary for successful inputs and compares the actual result to the expected mapping, checks exact integer type, verifies input preservation and confirms a new object. The shallow `copy` is sufficient for this flat string dictionary. The rejection rows hold distinct literal objects, and the test never mutates them. `pytest.raises(ValueError)` passes when the enclosed call raises the requested type or a subclass; no exception or an unrelated type fails. Use only the action expected to raise. Lesson 08 covers exact type and error-message contracts.

Run:

```bash
python -m pytest tests/test_amount.py --collect-only -q
python -m pytest tests/test_amount.py -v
python -m pytest "tests/test_amount.py::test_normalize[zero]" -q
```

Expected: 12 collected, 12 passed in the file, and one passed in the final selected run. A typical node ID is `tests/test_amount.py::test_normalize[zero]`. The name `zero` is a case identifier, not an input value. A failure in one row normally does not stop the remaining rows unless a stop option is active. A loop inside one ordinary test can run the same inputs but may stop at its first failing assertion and reports one collected item instead of individual cases. A parametrized test yields more granular evidence, at the cost of potentially repeated setup.

### 8.7 Fixture dependencies and yield cleanup in a complete test module

Create `tests/test_fixtures.py`:

<!-- file: tests/test_fixtures.py -->
```python
import csv
from pathlib import Path
from tempfile import TemporaryDirectory

import pytest

from amount_normalizer import normalize


@pytest.fixture
def raw_record():
    return {"amount": "12"}


@pytest.fixture
def normalized_record(raw_record):
    return normalize(raw_record)


@pytest.fixture
def report_dir():
    with TemporaryDirectory(prefix="pytest-amount-") as directory:
        path = Path(directory)
        print("SETUP report_dir")
        yield path
    assert not path.exists()
    print("TEARDOWN report_dir removed")


@pytest.fixture
def report_file(report_dir, raw_record):
    path = report_dir / "amounts.csv"
    with path.open("x", encoding="utf-8", newline="") as stream:
        writer = csv.writer(stream)
        writer.writerow(["amount"])
        writer.writerow([raw_record["amount"]])
    print("SETUP report_file closed writer")
    yield path
    print("TEARDOWN report_file")


def test_normalized_fixture(raw_record, normalized_record):
    assert normalized_record == {"amount": 12}
    assert raw_record == {"amount": "12"}
    assert normalized_record is not raw_record


def test_mutates_own_record(raw_record):
    raw_record["amount"] = "0"
    assert normalize(raw_record) == {"amount": 0}


def test_fresh_record(raw_record):
    assert raw_record == {"amount": "12"}


def test_csv_integration(report_file):
    with report_file.open(encoding="utf-8", newline="") as stream:
        rows = list(csv.DictReader(stream))
    assert rows == [{"amount": "12"}]
    assert normalize(rows[0]) == {"amount": 12}
```

**Execution trace:** For `test_csv_integration`, `report_file` depends on `report_dir` and `raw_record`. pytest initializes those first. `report_file` creates a previously absent file (`x` means exclusive creation), writes two synthetic CSV rows, closes the writer and yields a `Path`. The test opens the file for reading, closes it after parsing, checks rows independently and normalizes the first row. When the test is finished, `report_file` resumes, then its dependencies can be released. `report_dir` leaves the context manager, deletes its owned temporary directory, verifies absence and prints a diagnostic marker. The fixture does not delete arbitrary paths. `report_file` does not own directory deletion; its teardown marker demonstrates dependency order. If file creation fails before its `yield`, its writer context still closes any successfully opened handle and the already established directory fixture can clean up.

The actual tests classify as three function/fixture unit-oriented tests and one real local CSV integration test. The file fixture creates a known input; it is not an independent production CSV writer correctness test, and it does not exercise the CLI or SQLite boundaries from File 01. Fixture tests intentionally verify isolation (changing one test's dictionary does not affect the next) and the actual data result. The print markers are for this lesson, not required production test logging.

Run:

```bash
python -m pytest tests/test_fixtures.py -q
python -m pytest -s -q "tests/test_fixtures.py::test_csv_integration"
python -m pytest --setup-show -q tests/test_fixtures.py
```

Expected: four passed in the file. With capture disabled, the selected CSV test shows `SETUP report_dir`, then `SETUP report_file closed writer`, the test outcome, `TEARDOWN report_file`, then `TEARDOWN report_dir removed`. Exact spacing and interleaving of progress characters vary. `--setup-show` can display additional built-in fixtures. A success indicator for the test body alone is insufficient; verify teardown completed and the final summary shows no error.

### 8.8 Demonstrate safe sharing with immutable state

Create `tests/test_scopes.py`:

<!-- file: tests/test_scopes.py -->
```python
import pytest

from amount_normalizer import normalize


@pytest.fixture(scope="module")
def allowed_limits():
    print("SETUP allowed_limits")
    return (0, 100)


@pytest.fixture
def limit_record(allowed_limits):
    return {"amount": str(allowed_limits[0])}


def test_lower_limit(limit_record):
    assert normalize(limit_record) == {"amount": 0}


def test_upper_limit(allowed_limits):
    assert normalize({"amount": str(allowed_limits[1])}) == {"amount": 100}
```

`allowed_limits` is an immutable tuple of integers. Both test items reuse the same module-scoped fixture within this single module run; `limit_record` is function-scoped and may depend on it. The test expectations remain literal 0 and 100. The shared fixture is only a setup input; it does not define the oracle. With `-s`, the setup marker should appear once for both tests. There is no resource cleanup necessary for this immutable value. This small demo is not a reason to make every fixture module-scoped.

### 8.9 Run and verify the complete suite

From the lab root:

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -s -q tests/test_scopes.py
python -m pytest -q tests/test_fixtures.py::test_fresh_record tests/test_fixtures.py::test_mutates_own_record
python -m pytest -q tests/test_fixtures.py::test_mutates_own_record tests/test_fixtures.py::test_fresh_record
```

Expected count: `5 + 7 + 4 + 2 = 18` collected cases. A normal baseline run should show `18 passed`; the scope run `2 passed` and one setup marker; each order-specific run `2 passed`. These are expected results for your future run, not your actual observations. Save the actual collection list, report and status. The two execution orders check a specific isolation scenario, not all possible order dependencies.

| Requirement | Evidence in this suite | Remaining limitation |
|---|---|---|
| R1/R2 | Five valid rows, identity/type/input checks, two scope examples | Not exhaustive representations, types or combinations. |
| R3 | Seven explicit rejection rows | Exact error text and invalid-input non-mutation are not comprehensively checked. |
| R4 | Real CSV read and teardown absence assertion | No CLI, SQLite or real production input; crash cleanup not established. |
| R5 | Fresh and mutated-record tests, both selected orders, immutable scope fixture | Not a guarantee against all shared state leaks. |

## 9. Guided practical B — Observe failures without weakening the tests

**Difficulty:** intermediate. **Purpose:** verify that assertions detect wrong behavior, teardown still occurs on ordinary failure, and collection problems cannot be mistaken for passes. **Tools and constraints:** same local environment; only edit these disposable lab files; make a known-good copy first; restore each change before the next experiment. Do not change expected outcomes to match the defect. No complete CI or mutation-testing tool is used here.

### B1. Compare rewritten and plain assertions; preserve the oracle

1. Record the green 18-case baseline. In `amount_normalizer.py` temporarily replace `return {"amount": amount}` with `return {"amount": amount + 1}`.
2. Run the zero case only: `python -m pytest "tests/test_amount.py::test_normalize[zero]" -q`. Expect one failure showing actual amount `1` vs expected `0`.
3. Run the same command with `--assert=plain`. Expect an assertion failure again, generally with less comparison information. Inspect the file and failing expression rather than treating presentation as the defect.
4. Run all five valid rows using `python -m pytest tests/test_amount.py -k test_normalize -q`; expect five failures. The other seven rejection rows are deselected, not passed.
5. Restore the original return statement without editing the test oracle. Run `python -m pytest -q`; expect 18 passed.

The defect is the extra increment, not the zero-case expected value. A controlled wrong implementation is a negative control: if a useful test cannot notice it, the test needs improvement. This is a small deliberate fault demonstration, not a mutation score or comprehensive defect analysis.

### B2. Confirm resource cleanup after a test failure

1. Keep the restored implementation. In `test_csv_integration`, after the correct row assertion, insert `assert rows == [{"amount": "99"}]  # deliberate failure probe` before the normalization assertion. This is a temporary diagnostic probe, not an approved business expectation.
2. Run `python -m pytest -s -q tests/test_fixtures.py::test_csv_integration`. Expect one failed case and both teardown markers, including `TEARDOWN report_dir removed`. Verify there is no teardown error. The marker follows the fixture's actual directory-absence assertion. The test body stops at the probe; the final application check is not reached.
3. Remove only the inserted probe. Rerun the CSV test, then the full suite. Expect one and 18 passed respectively. No assertion from the real suite has been removed or weakened.

### B3. Diagnose missing discovery, missing fixture and bad parameter arity

Conduct one experiment at a time and restore the original file after each.

| Temporary change | Command / expected evidence | Correction |
|---|---|---|
| Rename `tests/test_scopes.py` to `tests/scope_examples.py` | `python -m pytest --collect-only -q`: 16 instead of 18 items | Restore the filename. |
| In `test_fresh_record`, rename the function parameter to `missing_record` and leave its body unchanged | `python -m pytest -q tests/test_fixtures.py::test_fresh_record`: setup error, fixture not found | Restore `raw_record`. The test body did not run. |
| In the first `pytest.param` row of `test_amount.py`, remove the `0` expected-value argument | `python -m pytest tests/test_amount.py --collect-only -q`: collection error because names/values do not match | Restore `pytest.param("0", 0, id="zero")`. |
| Change `@pytest.fixture` above `raw_record` to `@pytest.fixture(scope="session")` | Run `test_mutates_own_record` then `test_fresh_record` using the command in 8.9: second test fails | Restore function scope and rerun both orders. |

If the first change yields a green 16-case run, it still means two checks were not executed. A missing fixture or collection error is not a product-behavior failure. Identify the stage where execution stopped. The shared mutable fixture experiment demonstrates state contamination caused by scope, not a defect in `normalize`.

### B4. Explicitly verify a no-test result

Create a new empty subdirectory `empty_checks` in your lab. Run `python -m pytest empty_checks -q` and inspect status immediately. Expected: no tests ran, exit code 5 on the selected version. Remove the empty directory after the experiment. Run the complete suite from the root, inspect collection and confirm all 18 items pass again.

**Acceptance for practical B:** evidence of the intended comparison failures in B1, the ordinary failure and successful cleanup in B2, the collection-count reduction, setup and collection errors and scope contamination in B3, exit code 5 in B4, and a restored 18-item green suite. Mark any unexecuted experiment honestly. Keep the original requirement table unchanged. Document the exact command, failure stage, observed output and corrective change.

## 10. Intermediate parametrization design and common failure modes

### 10.1 Multiple arguments and combinations

A table of pairs `(raw, expected)` represents paired observations, not every combination of two independent parameters. For instance, the lab's five pairs produce five test items. Stacking two decorators for independent dimensions can produce a Cartesian product. Two encodings × three record counts = six combinations if all combinations are meaningful. Do not generate large products indiscriminately; select cases according to risks and resource limits. Full property-based generation belongs to M20.

The following optional independent-from-the-main-suite demonstration uses one parameter for a constant boundary and another for input values. Save as `combination_demo.py` in the lab root; explicitly select this file only (it is outside the configured discovery pattern). This avoids changing the 18-case baseline.

<!-- file: combination_demo.py -->
```python
import pytest


@pytest.mark.parametrize("prefix", ["A", "B"])
@pytest.mark.parametrize("suffix", ["1", "2", "3"])
def test_join(prefix, suffix):
    result = "".join([prefix, suffix])
    assert len(result) == 2
    assert result[0] == prefix
    assert result[1] == suffix
```

Run `python -m pytest combination_demo.py --collect-only -q` and `python -m pytest combination_demo.py -q`. Expect six items and six passed. The component-position assertions establish the two-character concatenation contract without calling `join` to generate the expected string. This is an illustration of independent dimensions, not a prescription to test every possible combination.

### 10.2 Parameter data is not automatically copied

pytest passes parameter objects as they are. If two rows reference the same dictionary, mutation in one case can affect another. Distinct case IDs do not guarantee distinct objects. Prefer immutable scalar inputs and construct mutable data in the test or function-scoped fixture. If a complex nested object must be reused, design independent construction or copy the necessary nested structure explicitly. Do not mutate a shared expected-value object as a shortcut to make assertions pass.

A useful way to organize data is a small table inline when the behavior is visible, a named immutable constant if shared within the module, and a local fixture if resource construction or teardown is needed. A fixture answers “what setup does this test need?”; parametrization answers “which case values should run?”; an oracle answers “what should happen?”. They can be combined but are not interchangeable. More advanced fixture parametrization with `params=` and `request.param`, indirect parametrization, dynamic hooks, custom marks and fixture factories belong to M20 or later lessons. An empty parameter list can produce skipped cases under ordinary settings; always inspect the actual inventory and do not equate skipped items with evidence.

### 10.3 Troubleshooting guide

| Symptom | Likely layer | Investigation and corrective action |
|---|---|---|
| `No module named pytest` | Environment | Confirm `sys.executable`, `python -m pip --version`, installed pytest. Use correct venv, not global installation. |
| `ModuleNotFoundError: amount_normalizer` | Import/collection | Confirm working directory and file spelling; run `python -m pytest` from lab root. Use M08 package installation for larger projects. |
| Zero or fewer collected items than expected | Discovery | Check names, `testpaths`, selection options, current root and `--collect-only`. Do not change names to hide failures. |
| `fixture ... not found` | Setup/fixture availability | Check test argument and provider names, fixture visibility, decorator and `--fixtures`. |
| `ScopeMismatch` | Setup/lifetime | A broader fixture likely requests a narrower fixture. Correct dependency direction or scope. |
| Recursion/dependency-cycle error | Setup | Draw the dependency graph; remove circular requirements. |
| Parameter row length mismatch | Collection | Count argument names and row values; verify test signature. |
| False assertion with actual/expected values | Call | Recalculate oracle from specification; inspect actual state, identify wrong code or test assumption. |
| `DID NOT RAISE` | Call | Verify the operation really is invalid and the expected exception contract; do not use broad catch or weaken rejection. |
| Cleanup error | Teardown | Inspect resource ownership, handle closure, permissions and fixture order; preserve evidence and remediate. |
| Passes alone but fails with suite | Isolation | Compare both orders, inspect shared fixtures/global state/parameter mutation; make state independent. |
| All pass but an intentional defect survives | Test quality | Inspect collection, selected code and independent oracles. Add meaningful behavior coverage. |

Use a systematic triage workflow: reproduce with the same interpreter, check collection, classify the phase, run one relevant item, inspect the first meaningful failure, form a hypothesis, change one justified thing, rerun the item and then the complete suite. Do not suppress unexpected errors. Formal debugging with breakpoints and minimal reproduction follows in 09.05–06.

## 11. Engineering applications, trade-offs and safety

| Domain | Typical fixture and parameterized test design | Limit of that evidence |
|---|---|---|
| Software/backend engineering | Fresh local request object; table of business-rule inputs and exact status/result contracts. | Does not establish deployment wiring or authorization by itself. |
| Data engineering | Small deterministic record/CSV fixture; input representation, missing fields and schema variants. | Cannot establish all real dataset distributions or distributed job correctness. |
| DevOps/SRE | Synthetic configuration fixture; valid/invalid values and error contracts. | Not a real deployment or service-level objective measurement. |
| ML/MLOps | Fixed feature vectors with independently computed preprocessing values; deterministic synthetic data for model input contracts. | Does not measure predictive generalization, model fairness or drift. |
| GenAI/agent engineering | Local structured tool-argument fixtures; valid and rejected shapes; controlled adapter cases. | Does not prove safe model behavior or prompt-injection resistance. Use approved test doubles and separate real integration/evaluation later. |
| AI infrastructure | Small request metadata and batching-policy cases; check arithmetic and boundary decisions. | Not GPU throughput, production latency or cost benchmarks. |

Prefer low-cost deterministic cases that exercise real behavior. Broad shared setup can save repeated resource acquisition but makes failures harder to isolate. A fixture is worthwhile when it makes setup ownership and dependencies clearer, not merely because two lines repeat. A parameter table is worthwhile when each row evaluates a coherent contract. Keep independent expected data separate from implementation; do not use the production function to generate its own expected result.

**Safe practice:** use local synthetic values only, never production databases, API keys, account records or confidential logs. pytest imports and executes Python and is not a security sandbox. Inspect all source, including AI-generated tests and fixture teardown, before running it. Keep this exercise under the stated small case count and file size; do not generate unbounded cases, use sleeps to force order, modify global environment, or introduce unauthorized external dependencies. A Python venv is not a privilege boundary. Formal security assessment belongs to M17 and operational recovery to M18.

## 12. Independent exercises (do not request solutions before attempting)

Complete the following after the guided suite has been restored. Use separate new disposable folders or test files explicitly selected outside the baseline; do not modify or inflate the baseline's 18-case inventory. Use only Python and the same pytest environment. Record expected values first. No complete solutions are supplied. Hints should be used only after a genuine independent attempt.

### Exercise C — Discovery and assertion audit (beginner)

**Objective:** identify collection and assertion problems. **Prerequisites:** sections 3–6. **Workspace:** `discovery-audit/` with a small test file of your own and a known configuration. **Problem:** write three tests of a function returning the number of characters in a string. Use empty text, `"abc"`, and `" "`, expecting 0, 3 and 1. Deliberately create one non-discovered test, then fix its name. Compare a false truthiness assertion with an exact equality comparison for the empty case. Restore the correct suite. Do not use AI or copy a ready-made solution.

**Constraints:** three independent expected results, short strings only, no I/O or plugins. **Hints:** inspect filename and function prefix; truthiness is not equality; check the item count. **Acceptance:** three collected/passing items after repair; captured evidence of missed discovery and a meaningful controlled failure; explain why no-test or reduced-count runs are insufficient. Submit the code and observed commands/statuses. Remove temporary files after preserving evidence.

### Exercise D — Fixture lifecycle and independent state (intermediate)

**Objective:** design dependency and cleanup rather than copy setup. **Prerequisites:** section 7 and guided practical A/B. **Workspace:** `fixture-lifecycle/` with one test module. **Problem:** a synthetic inventory dictionary starts with `{"quantity": 3}`. Provide a function-scoped fixture, a derived fixture that uses the dictionary to calculate a new value (quantity + 2), and a resource fixture that creates a private temporary text file containing `3`. Write a test that mutates its own dictionary, a test expecting an unchanged quantity, and a test for the derived value 5. Write a separate integration test reading and converting the file to integer 3. The file must be closed and its owned directory cleaned after both successful and ordinarily failing test calls.

**Requirements:** explicit dependency graph, function scope for mutable objects, independent literals as oracles, UTF-8 and context-managed resources, no writes outside the test's private temp directory. Introduce a temporary false comparison in the file test and prove cleanup by a marker emitted only after verifying directory absence. Restore it. Run the state tests in both orders. **Hints:** use `@pytest.fixture`, request by argument name, place cleanup in a context manager or `finally`; never assume a test executes before another. **Acceptance:** four useful cases pass, both orders pass, one deliberate failure still cleans up, full suite restored; explain the before/yield/after stages and what happens if setup fails. Evidence: source, graph, actual collection, status and teardown output. If cleanup fails, stop and inspect only your owned resources.

### Exercise E — Parametrize a new feature parser (intermediate)

**Objective:** transfer the mechanism to a new contract without copying the amount parser. **Workspace:** `feature-parser-practice/` with `feature.py`, `tests/test_feature.py`, and a minimal pytest configuration. **Problem:** implement `parse_flag(raw)` for a synthetic feature flag. It accepts strings only, trims whitespace, matches case-insensitively the words `yes` and `no`, and returns `True` or `False` respectively. Anything else raises `ValueError`. It has no side effects. Use separate valid and invalid parameter tables with readable IDs.

| Case | Expected outcome |
|---|---|
| `"yes"`, `" YES "`, `"YeS"` | `True` |
| `"no"`, `" No "` | `False` |
| `""`, `"maybe"`, `"1"`, `None`, `True` | `ValueError` |

**Constraints:** no external dependencies other than pytest; no live model; only local synthetic inputs; exact bool type/result required. Do not compute expected values using `parse_flag`. Do not assert truthiness for a legitimate false result. Make the implementation independently; plan before coding. **Hints:** validate input type before string operations; select two independent case families; use `is True`/`is False` or exact type plus value when the contract requires booleans. **Acceptance:** ten separately collected and passing items, one deliberate implementation error that misclassifies `no` and is detected by the relevant cases, unchanged oracle and restored full suite. Demonstrate one unseen valid and one unseen invalid input. Record actual output and remaining risks; formal exception design follows in File 08.

### Exercise F — Short integrated test-design project (intermediate)

**Goal:** design tests for a local synthetic sensor-reading normalizer without using the reference solution. This is a lesson exercise, not the module capstone. **Prerequisites:** M01–08, 09.01 and current lesson. **Workspace:** `sensor-pytest-practice/` with `sensor.py`, `tests/test_sensor.py`, and `pyproject.toml`. **Contract:** `normalize_reading(record)` accepts a dictionary with a `reading` field containing an integer (boolean excluded), from -10 through 10 inclusive; returns a new dictionary `{"reading": integer, "status": "ok"}`; leaves original untouched; invalid input raises `ValueError`. A private UTF-8 text file fixture contains one synthetic line `-10`; a test parses it with a helper or standard `int` and passes it into the normalizer. File deletion/closure must be shown in the ordinary failure path. No need for SQLite, CLI, HTTP, model or external tools.

**Implementation guidance:** write a requirement table, hand-compute outcomes, design the function, select at least five valid cases (including -10, 0 and 10) and at least five rejected cases (including -11, 11, `True`, missing field and wrong type), parameterize each family, use a fixture for mutable test data and a context-managed resource fixture for the file. Use an explicit ID per row. Compare actual result, type and input preservation. Design at least one holdout case with a reviewer or independently before reading the implementation. Add one intentional defect (such as rejecting zero), observe a useful failure, restore and rerun. Explain why a file integration test is not E2E.

**Nonfunctional requirements:** small deterministic test set (maximum 25 cases); one local file under 1 KiB; no credentials/network; no third-party plugins; no modification of personal files; reproducible commands from project root; evidence of cleanup, no hidden order dependency and no unsupported production readiness claims. If an environment or prerequisite is missing, record blocked status instead of inventing evidence.

**Hints, in order:** (1) distinguish integer types from boolean subclass behavior; (2) write valid and invalid tables separately; (3) construct a fresh dictionary for each case; (4) make resource ownership explicit with `with` or `finally`; (5) check collection before claiming a pass. Stop reading hints as soon as you can solve the problem.

**Acceptance and deliverables:** a small source module and tests, requirement-to-test table, test inventory (at least ten parameter rows, a fresh-state demonstration and a file integration case), actual green result with no unexplained skip, one red/green defect check with unchanged test expectations, ordinary-failure cleanup evidence, recorded versions and full command output. Explain each line of the fixture dependency chain and solve a changed upper bound of 20 without assistance (change the documented requirement and affected independent expectations deliberately, not to hide an existing defect). Keep the changed exercise separate from the original evidence. The project is not completed until you demonstrate these checks independently.

## 13. Knowledge assessment — answer independently

1. Explain how pytest moves from collection to execution, and why importing a test module can itself have side effects.
2. What is the difference between `pytest`, `python -m pytest`, and ordinary execution of a Python file? How do you verify the interpreter?
3. Under the lab configuration, which files and function names will pytest discover? How would you prove that an expected item was actually collected?
4. Why does `assert result` fail to verify a legitimate zero? What is the difference between `assert result, expected` and `assert result == expected`?
5. Explain how ordinary Python `assert` works and what assertion rewriting contributes. Why is `assert` inappropriate for validating untrusted runtime input?
6. What is a fixture? How does pytest supply a fixture value to a test? How is a fixture dependency different from a parameterized argument?
7. Explain when a function-scoped fixture is created, reused, and discarded. Why may two tests fail only when executed together?
8. List all five fixture scopes and give a reason to prefer function scope. Can a session-scoped fixture depend on a function-scoped one?
9. Draw the dependency graph for `test_csv_integration`. What runs before the test, and what happens after a normal assertion failure? What if a fixture raises before `yield`?
10. Explain why a mutable dictionary passed as a parameter may cause contamination and how you would avoid it.
11. Predict the number of items collected for a five-row single table, a seven-row rejection table and two stacked parameter lists of lengths 2 and 3.
12. Distinguish a collection error, setup error, failed assertion, teardown error, and no-test-collected status. Which are evidence of a violated application requirement?
13. Why is a 16-case green run not acceptable evidence for an expected 18-case suite?
14. For a feature transformation function and a real CSV file adapter, identify appropriate fixtures, assertions, parameter values, testing boundaries and limitations.
15. Review a hypothetical AI-generated suite that changes expected results after observing actual output and makes all data fixtures session scoped. Identify the weaknesses and propose evidence-based corrections.

Do not rely on memorized definitions. Explain using your own small examples and command evidence. After attempting, compare your reasoning against the relevant sections rather than searching for an answer key. Repeat weak areas with changed inputs.

## 14. Evidence, independent verification and mastery gate

### 14.1 Record evidence, not just expectations

Use your own private learning notes. The following is a lightweight learning record, not a substitute for any approved shared template supplied separately.

| Field | What to record |
|---|---|
| Lesson / exercise ID | 09.02 and A, B, C, D, E or F |
| Environment | OS, interpreter path/version, pytest version, installed dependency inventory, configuration |
| Requirements and cases | Requirement IDs, independent expected results, selected node IDs, reason for each case |
| Actual command | Working directory, invocation and options, exit status |
| Observations | Collection count, pass/fail/error/skip counts, relevant sanitized failure excerpt and cleanup evidence |
| Negative control | Exact controlled change, failing case, cause, restoration and restored full suite |
| Limitations | Unexecuted checks, remaining risks, platform gaps, blocked environment |
| Independent defence | Your explanation of fixture lifecycle, scope, oracle and changes, including one unseen case |

### 14.2 AI-assisted coding verification

Attempt exercises unaided first. AI may explain a failing message after you have reproduced it and formed your own hypothesis. Review all AI-proposed code before execution, including imports, fixture setup and teardown, paths, dependency additions and test selection. Never approve a change merely because it reports green. Compare diffs; reject deleted tests, weakened assertions, broad exception handling, fake cleanup, `skip`/`xfail` concealment or changed expected outcomes without a justified requirement change. Verify the collection inventory and run a negative control with an independently chosen expected result. Use a fresh holdout variation and defend the code without AI. Do not paste credentials or personal datasets into AI tools or test output.

### 14.3 Measurable lesson completion criteria

- [ ] Explain the complete runner lifecycle, default discovery, configured naming rules, and distinctions between Python assert and pytest rewriting.
- [ ] Demonstrate the correct interpreter and pytest environment; record versions and dependency inventory.
- [ ] Show 2 initial simple cases, then 12 parameterized cases, then the final 18-case suite; identify specific node IDs.
- [ ] Show a controlled assertion failure with the expected mismatch and a restored 18-case suite without changing the oracle.
- [ ] Demonstrate a yield fixture and dependent fixture cleanup after a deliberate failure; explain the pre-yield failure limitation.
- [ ] Explain all five scopes, prove function-scope isolation in both selected execution orders, and identify the contaminated shared-scope experiment.
- [ ] Demonstrate distinct discovery/setup/collection/no-test failures and their corrections.
- [ ] Complete the independent exercises and the changed-requirement holdout without a complete AI solution; defend at least one case per test family.
- [ ] Answer all assessment questions with correct reasoning and submit reproducible evidence of actual results, including unresolved limitations.

A passing baseline is not sufficient for mastery. If any critical check is missing, mark `NEEDS REWORK` or `BLOCKED` as appropriate and revisit the corresponding section. Do not claim the module capstone or stage gate is passed. If the independent exercise is successful, retain the evidence for the module completion gate.

### 14.4 Cleanup

After preserving sanitized learning evidence, exit the virtual environment with `deactivate` if activated. Close editors/processes using temporary files. Delete only the disposable lab folders you created and no longer need, using your file manager after checking their exact paths. Do not recursively delete system temp directories, your home directory, project repository or unrelated pytest caches. The managed `TemporaryDirectory` handles its own ordinary cleanup; investigate and remove only your owned leftovers if an unexpected termination prevented cleanup.

## 15. Summary and next lesson

pytest automates collection, execution, fixture lifecycles and reporting. Python assertions express conditions; pytest can improve failure diagnostics. Fixtures make setup and resource ownership explicit, scope governs reuse, and yield-based cleanup is designed for managed teardown. Parametrization makes a family of cases individually observable. The most important distinction remains: a test framework runs your checks; you must define meaningful requirements and independent oracles, verify collection, inspect failures and recognize residual risk.

Next scheduled lesson: `03-arrange-act-assert-and-test-design.md`. It builds on the test body and fixture knowledge in this file to develop focused, readable behavioral tests. Proceed as a learner only after the relevant mastery checks are met and the curriculum's applicable progression requirements are satisfied.
