# 03 — Arrange–Act–Assert and Test Design

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 09-Testing-and-Systematic-Debugging  
**Subcategory:** SC01-Test-Levels-Pytest-and-Test-Design  
**Lesson:** 03/10 numbered lessons; scheduled position 03/16 (module), 03/69 (supplied category schedule)  
**Learning baseline:** CPython 3.13; pytest 9.0.2 for examples.  
**Suggested study time:** 2.5–3.5 hours, including independent practice and review.

## 1. Purpose and learning outcomes

In [File 01](01-test-levels-unit-integration-and-end-to-end.md), you learned what a test can observe and how to choose its boundary. In [File 02](02-pytest-assertions-fixtures-and-parametrization.md), you learned to execute assertions, prepare fixtures and run several cases from one test definition. Now you must learn to design tests that deserve to pass. A test runner cannot tell you which requirements matter, whether the expected result is correct, or whether an assertion is too weak. These are engineering decisions.

Imagine a pipeline that should preserve a valid zero-valued measurement. The pipeline returns a dictionary, and the developer checks that the dictionary is nonempty. Even if the result contains the wrong number, the test passes. The problem is not pytest; the problem is the test design. A well-designed test expresses a particular requirement, creates a controlled situation, runs the real behavior and compares the observation to a justified expectation.

By completing this lesson, you should be able to:

1. Derive test cases from requirements, preconditions, postconditions and invariants, before inspecting implementation logic.
2. Explain and apply Arrange–Act–Assert (AAA) and its relationship to Given–When–Then.
3. Choose meaningful assertions for returned values, types, state changes, absence of unintended changes and rejection behavior.
4. Write readable, focused, independently runnable tests through public interfaces, using descriptive names and controlled fixtures.
5. Decide when to use multiple related assertions, separate tests, or parametrization instead of blindly following a rule about test length or count.
6. Expose a weak test, a circular oracle and a brittle implementation-specific check; distinguish a real defect from a harmless refactor.
7. Demonstrate deliberate failure detection, restore the implementation, rerun the complete suite, and independently defend the test design.

**Scope:** test design and evidence, not a second lesson on pytest mechanics. Systematic boundary analysis and regression strategy belong to 09.04; exception contracts to 09.08; debuggers and minimal reproductions to 09.05–06; test doubles to 09.07; temporary resources and monkeypatch to 09.09; CI to 09.10. M20 owns formal mutation testing, coverage, advanced fixtures and property-based tests. This lesson requires neither OOP nor later architecture modules.

## 2. Prerequisites and readiness diagnostic

| Prerequisite | Where to revise | Why it matters |
|---|---|---|
| Problem decomposition, requirements, preconditions, postconditions, edge cases | M01 | Convert business rules into observable checks. |
| Values, types, dictionaries, lists, equality, identity and truthiness | M02 | Choose assertions that detect subtle wrong results. |
| Conditional logic, loops and collection processing | M03, M05 | Trace a small batch transformation. |
| Functions, pure functions, side effects, assertions | M04 | Decide what to observe and avoid coupling. |
| Explicit exceptions and cleanup | M06 | Check expected rejection rather than swallowing errors. |
| Modules, imports, environments and local commands | M07–08 | Run a predictable test suite. |
| Test levels and independent oracle | 09.01 | Select a meaningful boundary. |
| pytest discovery, assertions, fixtures and parametrization | 09.02 | Implement the design. |

**No-AI entry check:** For a function that returns the length of a list, state its input contract and manually predict the result for `[]` and `[2, 2, 5]`. Explain the difference between `==` and `is`, why `bool(0)` is false, and why `0 == False` is true. Then write two pytest tests with exact expected results and inspect their collection. Explain whether a test should use a new list or share one that another test modifies. If you cannot do these tasks, revise the corresponding prerequisite; do not substitute copying an answer for the readiness check. Your prior file download is not evidence of mastery.

### How to learn this topic

Read the requirement → decide the test oracle → predict the result → build the test → execute it → deliberately challenge the test → review its quality → complete an independent variation. Keep observations and predictions separate. Use the practice questions before checking your notes.

## 3. What test design actually means

A test is an executable experiment with controlled conditions and an expected observation. Test design is the process of deciding which conditions, actions and observations will provide evidence about a requirement. It starts with behavior, not with lines of code.

| Term | Meaning in this lesson |
|---|---|
| Requirement | A behavior or constraint the program is expected to satisfy. |
| System under test (SUT) | The function, component or program being exercised. |
| Test boundary | The part of the system and its collaborators included in the experiment. |
| Scenario | A meaningful situation, including input and starting state. |
| Oracle | An independent basis for deciding what result should be accepted. |
| Test case | A specific scenario, action and expectation. |
| Precondition | A condition assumed or required before a successful operation. |
| Postcondition | A promised result or state after successful execution, under the contract. |
| Invariant | A condition that must continue to hold over the relevant states or operations. |
| Public interface | A supported entry point or observable contract that callers may rely upon. |
| Side effect | A change outside a returned value, such as modifying input, writing a file or updating state. |
| Positive case | An accepted scenario with an expected successful outcome. |
| Negative case | A scenario expected to be refused or handled as a specified failure. |
| Brittle test | A check that fails for irrelevant changes, or depends on incidental details or conditions. |
| False confidence | Believing a passing test demonstrates more than it actually checked. |

### 3.1 From requirement to evidence

```text
Business requirement / risk
           |
           v
Define public contract and select scenario
           |
           +------> Independent expected result (oracle)
           |                         |
           v                         v
Arrange known state --> Act --> Compare observation
                                    |
                             pass / fail / error
                                    |
                          review scope and gaps
```

Consider a rule: `normalize` must return a dictionary containing the integer amount, including zero. A test that checks only `isinstance(result, dict)` verifies a part of the shape, not the numeric meaning. A test that checks `result == {"amount": 0}` adds a value expectation, but Python's equality semantics allow `False == 0`. If the contract promises an exact integer, also check `type(result["amount"]) is int`. The appropriate assertions come from the contract, not from a general rule to always check every type.

A passing test provides evidence about the selected execution, not proof for every possible input. A failing assertion is an observed discrepancy; it could come from the implementation, the test, its assumptions, or the environment. A rejected invalid input can be a **successful test** if rejection is required. A setup/import problem prevents the intended experiment from taking place. Verification asks whether the implementation matches the specified behavior; validation asks whether the specified behavior solves the intended problem. Both matter; correct code implementing the wrong business rule is still unsuitable.

### 3.2 Start with a small test plan

Before coding, answer:

- What is the externally meaningful outcome?
- Which valid and invalid situations have different expected outcomes?
- What initial state is required? What dependencies must be real, controlled or absent?
- How will I compute the expected result without calling the production behavior?
- What would a plausible incorrect implementation do, and would my assertion notice?
- What remains outside this test's scope?

For example, if an order-summary function must count all records, including zero-valued records, and total the amounts, use three records with amounts 0, 7 and 12. The oracle is `count = 3`, `total = 19`, obtained by reading the requirement and doing simple arithmetic. A test using only nonzero records could miss a zero-drop defect. A test checking only the total would miss that defect even with zero present.

| Requirement | Input | Expected observable result | Risk if omitted |
|---|---|---|---|
| Preserve zero | `{"amount": "0"}` | `{"amount": 0}`, integer not bool | Lost valid measurement |
| Normalize text | `{"amount": " 007 "}` | `{"amount": 7}` | Incorrect representation handling |
| Count zero records | 0, 7, 12 | count 3, total 19 | Silent row loss |
| Reject missing amount | `{}` | `ValueError` | Invalid records accepted |
| Preserve original input | existing input dictionary | original contents unchanged | Caller data corrupted |

This is a requirement-to-test mapping, not a coverage percentage. More cases will be added using systematic partitions in File 04.

## 4. The Arrange–Act–Assert pattern

AAA is a way of organizing a test. It is not a Python keyword, a pytest decorator or a mechanism that automatically enforces correctness. You can use it with pytest, `unittest`, manual experiments, integration tests and end-to-end checks.

```text
ARRANGE                  ACT                     ASSERT
Prepare inputs,          Invoke the chosen        Compare observed result
state and oracle    -->  behavior exactly    -->  and relevant state with
                         as planned               the independent oracle
```

### 4.1 Arrange — make the situation explicit

Create the data, expected result, and any required dependency or initial state. Avoid starting with a hidden global value that depends on another test. For a small pure function, a local literal is often clearer than a fixture. For repeated meaningful setup, use a fixture as taught in File 02, but keep case-specific inputs and expected outcomes visible in the test or parameter table.

### 4.2 Act — exercise the behavior

Invoke the function or public operation. Store its return value if you need to inspect it. Do not accidentally call a state-changing operation twice when intending to inspect one execution. A single conceptual action is a useful default, not an absolute requirement: a workflow might need to submit a record and then read its state, or call the same API twice to verify independence. In such cases, label the scenario and explain why the sequence is the behavior being verified.

### 4.3 Assert — compare against the oracle

Check the observable outcome. The assertion should fail if the requirement is violated. It should also provide a useful diagnostic. A precise comparison with a literal usually makes the expected and actual values clear. Several assertions can describe one coherent behavior: for example, a returned amount, its exact type and preservation of the original record. If unrelated behaviors fail together in one huge test, split them so each failure has a clearer explanation.

### 4.4 Worked example — the simplest complete pytest test

Create this optional warm-up file in your local exercise directory. `sum` is a Python built-in and the expected total is computed on paper from the input.

<!-- warmup-file: test_warmup.py -->
```python
def test_sum_of_two_positive_numbers_returns_five():
    # Arrange
    items = [2, 3]
    expected = 5

    # Act
    actual = sum(items)

    # Assert
    assert actual == expected
```

Expected command and result: `python -m pytest test_warmup.py -q` → one passing test. Run it after preparing the environment in section 8. The runner imports the test file, calls the function, the code binds `items` and `expected`, invokes `sum`, then evaluates equality. If the assertion is false, pytest reports failure; reaching the end without an exception is normally a pass. Comments and blank lines aid readability; they have no effect on pytest's runtime behavior.

The same behavior can be described in business language:

| Given | When | Then |
|---|---|---|
| A list containing 2 and 3 | The total is requested | The result is 5 |
| A record with amount text `"0"` | It is normalized | The result includes integer zero |
| A record without amount | It is normalized | It is rejected with `ValueError` |

Given–When–Then is a scenario-description style; AAA expresses the corresponding executable phases. You do not need a BDD framework to use the language. Teardown is separate from the assertion phase: if a test creates resources, cleanup must still run on failure (fixture or context manager, as in File 02). A test's final assertion is not a cleanup guarantee.

## 5. Choosing assertions that detect the right failures

### 5.1 Match the assertion to the promise

| Requirement | Useful assertion pattern | Weak or inappropriate alternative |
|---|---|---|
| Exact number | `assert actual == 19` | `assert actual` (any nonzero number passes) |
| Exact integer zero | `assert actual == 0` and `assert type(actual) is int` | `assert not actual` (None, False, empty containers also pass) |
| Ordered list | `assert actual == [7, 0, 12]` | set comparison (loses order and multiplicity) |
| Exact mapping | `assert actual == {"amount": 7}` | `assert "amount" in actual` (value and extra keys unchecked) |
| Fresh object | `assert result is not original` plus relevant values | `assert result != original` (fresh copy may have equal content) |
| No mutation | compare original to independent snapshot | `before = original` (aliases the same object) |
| Rejection | narrow `with pytest.raises(ValueError): ...` | catch any exception and return without checking |
| Float result with documented tolerance | `assert actual == pytest.approx(expected, rel=0, abs=0.001)` | arbitrary large tolerance or exact equality for all floats |

The table describes patterns, not a requirement to use every assertion for every function. Identity is appropriate only when object identity matters. Exact type checking is useful for a strict schema; if a contract allows subclasses, `isinstance` may be correct. Avoid imposing a type or ordering requirement that the caller was never promised. `pytest.approx` is for justified numerical tolerance; for example, if a sensor output has an absolute error tolerance of 0.001, 1.0005 is within tolerance of 1.0 while 1.01 is not. Do not use approximate comparisons for integer record counts or exact string identifiers.

### 5.2 Multiple assertions are not automatically bad

Imagine a successful normalization must produce an integer and preserve input. The two properties are both meaningful. Several assertions for one outcome can be easier to understand than several nearly identical tests. If a value assertion fails, later assertions in that same test body are not executed; separate cases are useful if you need independent diagnostics. Avoid a test named `test_everything` that normalizes three records, writes a file, sends a request, and checks unrelated data. A failure near the beginning prevents the later checks and makes the boundary unclear.

### 5.3 The circular-oracle problem

Suppose the implementation calculates `total = quantity * price`. If the business rule includes a discount, simply repeating the multiplication in the test might reproduce the same defect. An even more direct mistake is assigning `expected = summarize(records)` and comparing the next call to it: a deterministic wrong implementation passes.

Instead, write a business example before reading the code: 2 items at 500 minor currency units each, with a fixed discount of 100 units, should produce 900 units. Then check that literal. An independent oracle can also be a separately justified formula, an authoritative reference dataset or a simpler reference implementation with different assumptions and implementation. Those require their own review. Simple literal examples reduce the chance that test logic has its own bugs. Avoid generating a baseline from the current implementation and declaring it correct simply because it is repeatable.

### 5.4 Preconditions, postconditions and invariants

For a valid record, the precondition includes a supported amount representation. The postcondition is a new normalized mapping with exactly the amount field, an integer in 0–100, and no modification to the original input. For invalid input, the failure contract specifies rejection. A batch-level invariant is that the original records are not modified while the summary is calculated. A test comparing the input before and after can observe final preservation, but cannot prove that no temporary intermediate modification ever happened. Keep the evidence claim within what was observed.

Assertions inside tests verify expectations; application validation must use explicit checks and exceptions. Python can remove ordinary `assert` statements under optimization. Do not run this learning suite with `-O` or `PYTHONOPTIMIZE`, and never implement untrusted-input validation using only assertions. More exception design in 09.08.

## 6. Behavior-focused, readable, maintainable tests

### 6.1 Test the public contract rather than incidental implementation

A caller cares that `normalize({"amount": " 007 "})` returns `{"amount": 7}` and leaves the original data unchanged. The caller generally does not care whether the implementation uses `strip`, a helper or a different variable name, provided the promised behavior is preserved. A test requiring the source code to contain `raw.strip()` would fail when a developer renames `raw` to `value`, even though the result remains correct. Such a test is a poor behavioral oracle.

Private implementation checks can be justified if an internal contract itself is important (e.g., a separately maintained algorithm with a stable interface), or if a particular dependency interaction is an explicit operational requirement. Do not blindly forbid all interaction checks; do not require incidental call counts or order for an implementation that is allowed to change. Mocking details follow in 09.07.

### 6.2 Names describe behavior, not a test number

Use a consistent convention such as `test_<operation>_<scenario>_<expected_behavior>`. Examples:

- `test_normalize_zero_preserves_integer_value`
- `test_summarize_empty_batch_returns_zero_counts`
- `test_summarize_invalid_record_rejects_batch_without_input_mutation`

Prefer a concise name with a meaningful scenario ID to an extremely long name. `test_1`, `test_function`, and `test_normalize_works` leave reviewers guessing. When several rows share the same behavior, put scenarios in `pytest.param(..., id=...)` and use one name for the behavior. Preserve distinct tests when different behaviors have different expectations or setup. Names do not prove that the test actually checks what they say; inspect the body.

### 6.3 Avoid unnecessary duplication without hiding the scenario

Two short tests may repeat a couple of lines and still be clearer than a helper that takes ten arguments. Parametrize when the same setup/action/assert structure repeats across a family of input values; keep independent oracles visible. Use a fixture when common setup is meaningful. Do not put the primary operation in a fixture solely to shorten the test; that can obscure the Act phase and turn a behavior failure into a setup error. An integrated workflow may use a fixture to arrange existing state, with the operation under test still explicit.

### 6.4 Test independence and data preparation

Every test should run alone, and a suitable suite should not depend on arbitrary order. A fresh local dictionary or a function-scoped fixture prevents accidental sharing of the same mutable input. `before = record.copy()` creates a shallow copy; nested mutable objects would still alias. In this exercise, the records contain only string or bool scalar values; a shallow dictionary snapshot is sufficient. For the batch, create one new dictionary per record. If later contracts include nested objects, choose an appropriate independent snapshot rather than assuming shallow copies are enough.

```text
Bad design: test A mutates global list --> test B reads changed list
Good design: test A gets own list; test B gets own list
             either can run first or alone
```

Use synthetic fixtures, predictable values, and no external services for this exercise. File or database adapters need separate integration evidence when those collaborators matter; a pure unit test cannot prove correct production wiring. Do not confuse using pytest fixtures with automatic isolation of all OS or external state.

## 7. Design review before implementation — the amount pipeline

The guided example retains File 02's public `normalize` interface and exact implementation. We add a small new pure batch-summary function, not a redesign of the previous module project. This makes the difference between checking an individual transformation and checking its composition visible.

### 7.1 Contracts (decide these before reading code)

**A01 — normalize(record):** accepts a dictionary whose `amount` is a string. After stripping surrounding whitespace, it must contain 1–3 ASCII decimal digits and represent an integer from 0 to 100 inclusive. Ignore extra fields. Return a newly allocated dictionary containing exactly `amount` as an `int`. Reject unsupported record/amount with `ValueError`; do not mutate the caller's input. This is the same contract as File 02. Leading zeros are permitted; negative signs, decimal points, bools and missing values are not.

**A02 — summarize(records):** caller supplies a list of records. Each record is validated by `normalize`; if any record is invalid, propagate `ValueError` and return no summary. For an empty list, return `{"count": 0, "total": 0}`. For a valid list, count every record (including zero) and sum its normalized amount. Return a new mapping with integer counts and totals; do not modify any input record or the input list. Extra metadata on a record remains untouched. Inputs other than a list are rejected with `ValueError`. No external state is read or written. There is no partial external effect to roll back. The lesson's input sizes are capped by the exercise, not by a production enforcement mechanism.

| ID | Scenario | Oracle derived before code |
|---|---|---|
| N1 | amount `"0"` | exact amount 0 as int |
| N2 | amount `" 007 "` | exact amount 7 as int |
| N3 | amount `"100"` | exact amount 100 as int |
| N4 | amount `"12"`, extra label | amount 12 only; original label preserved |
| N5 | missing, bool, `"101"` | reject each with ValueError; original unchanged |
| N6 | two calls on same input | fresh output objects with correct amount, original unchanged |
| S1 | `0, 7, 12` | count 3, total 19; unchanged inputs |
| S2 | empty batch | count 0, total 0 |
| S3 | valid first row, missing amount second row | reject entire operation; unchanged inputs |
| S4 | tuple rather than list | ValueError |

Why not simply use `sum` as an oracle in the test? For S1, explicit arithmetic gives us the independent total 19 and count 3 without reproducing the implementation. If the algorithm changed but the expected results stayed the same, the tests should still pass. N6 deliberately exercises two calls because freshness of output across invocations is the behavior being checked. S1 is a component-composition check exercising the real normalizer and summary together in memory. A team may call it a sociable unit test or small component integration test depending on its declared boundary. It is not an end-to-end test; it does not exercise the file/SQLite/CLI interface from 09.01.

### 7.2 Dependency and cost model

```text
Tests ---- public normalize(record) ---- pure representation checks
  |
  +------- public summarize(records) --> actual normalize(record)
                                         repeated per row
                                        --> count and total
```

For a record containing L characters, trimming has O(L) worst-case time and may allocate O(L) additional space; the subsequent digit/number operations are bounded by three characters. For n records of lengths L_i, batch time is O(n + sum(L_i)) under the ordinary small-integer cost model; it stores only current normalized data and running counters, with peak transient string space O(max L_i), excluding inputs. Python integers have variable precision; those bounds abstract away growing integer bit costs, acceptable for this small lab. The test snapshot stores O(n) dictionaries of bounded size. All examples use fewer than ten rows and short synthetic strings. These are theoretical bounds, not benchmark results.

## 8. Guided practical exercise — build and execute the AAA suite

**Difficulty:** beginner to intermediate. **Objective:** create the implementation and test plan above, implement explicit AAA tests and verify failures against preserved oracles. **Prerequisites:** sections 2–7 and File 02. **Tools:** CPython 3.13, pytest 9.0.2, text editor, terminal, optional Git. **Resources:** no network after approved dependency installation, no credentials, no service/database, less than ten synthetic records per case, short strings (at most 32 characters for the exercise), local private workspace. Do not run any experiment in a production repository. The following source and test files are local practice artifacts, not new curriculum-tree files.

### 8.1 Environment and local structure

Reuse an isolated approved M08 environment if it has the selected versions; otherwise create a dedicated directory outside the curriculum repository. In a terminal, create a new `aaa-design-lab` directory using `mkdir aaa-design-lab`, then `cd aaa-design-lab`. If it already exists, choose a new name rather than overwriting it. In Linux/macOS, with Python 3.13 installed:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell (if Python launcher available):

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If activation is restricted, use the environment interpreter directly (e.g. `.\.venv\Scripts\python.exe -m pytest` in PowerShell) rather than lowering execution policy. All later `python` commands assume the environment is active or explicitly addressed. If pytest is absent, install only the reviewed pin from your approved package index: `python -m pip install pytest==9.0.2`. Verify package name and origin before installation, and record actual versions. The pin is a learning reproducibility target, not a security certification. Production needs approved locked transitive dependencies and update review. No admin rights or paid service required.

```text
python --version
python -m pip --version
python -m pytest --version
python -m pip check
python -c "import sys; print(sys.executable); print(sys.flags.optimize)"
```

Expect Python 3.13.x, pytest 9.0.2, no broken dependency requirements and optimize flag 0. Clear inherited pytest selection options or use a clean environment before interpreting counts. Check `PYTEST_ADDOPTS`, `PYTEST_PLUGINS` and `PYTHONOPTIMIZE` if set; do not print your entire environment. If untrusted third-party plugins are present, use a clean environment; in pytest 9.0.2 `--disable-plugin-autoload` disables automatic entry-point plugin loading, not every explicitly loaded plugin. Run commands from the lab root, not your home directory. Stop if setup is blocked; record actual outputs rather than treating an unrun suite as a pass.

Create the following files (using an editor, create `tests/` as a directory). Keep the optional warm-up and experiments outside `tests/` so they cannot accidentally enter the main suite.

```text
aaa-design-lab/
├── .venv/
├── pyproject.toml
├── amount_normalizer.py
├── batch_summary.py
├── tests/
│   ├── test_normalize.py
│   └── test_summary.py
├── test_warmup.py             # optional, section 4.4
├── test_design_probes.py      # temporary experiments, section 9
└── test_shared_state.py       # temporary experiment, section 9
```

### 8.2 Configuration

<!-- lab-file: pyproject.toml -->
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

The default suite is restricted to `tests/` when no explicit path is supplied. You can still explicitly select a probe file. Use exact filenames; do not name your application module `pytest.py`.

### 8.3 Implementation — the unchanged normalizer

<!-- lab-file: amount_normalizer.py -->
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

Walkthrough: read the field, enforce text type, trim, check representation, convert, verify numeric range, return a new dictionary. The input is not assigned to or modified. Note how validation is explicit rather than implemented with assert. For the successful example `" 007 "`, the internal numeric value is 7; the oracle in the test is written independently as 7. We do not assert that `strip` was called or that there are exactly six branches.

### 8.4 Implementation — summarize an entire list

<!-- lab-file: batch_summary.py -->
```python
from amount_normalizer import normalize


def summarize(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    count = 0
    total = 0
    for record in records:
        amount = normalize(record)["amount"]
        count += 1
        total += amount
    return {"count": count, "total": total}
```

For S1, dry-run the internal variables to predict behavior (the literal output still comes from the requirements):

| Step | Amount | Count | Total |
|---|---:|---:|---:|
| Initial state | — | 0 | 0 |
| First record | 0 | 1 | 0 |
| Second record | 7 | 2 | 7 |
| Third record | 12 | 3 | 19 |

In S3, the first iteration may change local counters; the next invalid row raises before a result is returned. No external state or partial output exists. A real database-writing pipeline would need separate transaction/failure requirements; this example intentionally avoids them.

### 8.5 Unit tests with readable AAA phases

<!-- lab-file: tests/test_normalize.py -->
```python
import pytest

from amount_normalizer import normalize


@pytest.mark.parametrize(
    "record, expected",
    [
        pytest.param({"amount": "0"}, {"amount": 0}, id="zero"),
        pytest.param({"amount": " 007 "}, {"amount": 7}, id="padded"),
        pytest.param({"amount": "100"}, {"amount": 100}, id="maximum"),
        pytest.param(
            {"amount": "12", "label": "synthetic"},
            {"amount": 12},
            id="extra-field",
        ),
    ],
)
def test_normalize_valid_record_returns_exact_mapping(record, expected):
    # Arrange: case data and independent oracle supplied by the table.
    raw = record.copy()
    before = record.copy()

    # Act
    actual = normalize(raw)

    # Assert: one successful transformation contract.
    assert type(actual) is dict
    assert actual == expected
    assert type(actual["amount"]) is int
    assert raw == before


@pytest.mark.parametrize(
    "record",
    [
        pytest.param({}, id="missing"),
        pytest.param({"amount": True}, id="bool"),
        pytest.param({"amount": "101"}, id="above-maximum"),
    ],
)
def test_normalize_invalid_record_raises_without_mutation(record):
    # Arrange
    raw = record.copy()
    before = record.copy()

    # Act and expected rejection assertion are combined here.
    with pytest.raises(ValueError):
        normalize(raw)

    # Assert: rejection must not alter the caller's record.
    assert raw == before
    assert {key: type(value) for key, value in raw.items()} == {
        key: type(value) for key, value in before.items()
    }


def test_normalize_repeated_calls_return_independent_objects():
    # Arrange
    record = {"amount": "12"}

    # Act: two calls are necessary for this independence scenario.
    first = normalize(record)
    second = normalize(record)
    first["amount"] = 99

    # Assert
    assert first is not second
    assert second == {"amount": 12}
    assert record == {"amount": "12"}
```

**Why these tests are designed this way:** the first family varies valid representations, uses exact output, checks type, and compares the original against a separate snapshot. The copied parameter protects the literal table objects from accidental mutation. It is not sufficient for nested mutable data. The second family also compares field types: for the bool case, equality alone would not notice replacement of `True` by `1`. It places only the operation expected to fail in the `raises` block; setup errors cannot satisfy it. `pytest.raises(ValueError)` accepts subclasses too, which is appropriate for this contract. The rejection assertion and Act naturally overlap because the context manager observes the exception. The final test checks independence across calls; changing the first returned object is part of the scenario. It is not an artificial requirement for every function in Python.

### 8.6 Batch tests with controlled fixture data

<!-- lab-file: tests/test_summary.py -->
```python
import pytest

from batch_summary import summarize


@pytest.fixture
def records():
    return [{"amount": "0"}, {"amount": " 007 "}, {"amount": "12"}]


def test_summarize_valid_batch_counts_zero_and_preserves_input(records):
    # Arrange
    before = [record.copy() for record in records]
    expected = {"count": 3, "total": 19}

    # Act
    actual = summarize(records)

    # Assert
    assert type(actual) is dict
    assert actual == expected
    assert type(actual["count"]) is int
    assert type(actual["total"]) is int
    assert records == before


def test_summarize_empty_batch_returns_zero_counts():
    records = []
    expected = {"count": 0, "total": 0}

    actual = summarize(records)

    assert type(actual) is dict
    assert actual == expected
    assert type(actual["count"]) is int
    assert type(actual["total"]) is int
    assert records == []


def test_summarize_invalid_record_rejects_batch_without_input_mutation():
    records = [{"amount": "7"}, {}]
    before = [{"amount": "7"}, {}]

    with pytest.raises(ValueError):
        summarize(records)

    assert records == before


def test_summarize_non_list_rejects_input():
    records = ({"amount": "7"},)

    with pytest.raises(ValueError):
        summarize(records)
```

The fixture is function-scoped by default and gives the first test a fresh list. The other scenarios create their own explicit data. Tests do not depend on the first test's result. Do not make this fixture session-scoped merely to avoid allocating three tiny dictionaries. No teardown is needed for ordinary local in-memory data that owns no external resource.

### 8.7 Execute and inspect the suite

From the lab root, run the following (include the optional plugin flag in each command if needed):

```text
python -m pytest --collect-only -q
python -m pytest tests/test_normalize.py -q
python -m pytest tests/test_summary.py -q
python -m pytest -q
python -m pytest -q tests/test_normalize.py::test_normalize_valid_record_returns_exact_mapping[zero]
```

If your shell treats brackets as glob syntax, quote the node ID, e.g. `python -m pytest -q 'tests/test_normalize.py::test_normalize_valid_record_returns_exact_mapping[zero]'`.

Expected results (your own actual transcript must be recorded): 12 collected, 8 passing normalizer cases (4 + 3 + 1), 4 passing summary cases, 12 total, 1 selected case. Check exact collected node IDs and no skipped cases. No-test collection or an import error is not a successful assertion run. For a failing test, first read its name and actual vs expected values. Do not change the expectation unless you independently establish that the requirement or oracle was wrong.

To verify independence in the exercised order, run these separately:

```text
python -m pytest -q tests/test_summary.py tests/test_normalize.py
python -m pytest -q tests/test_normalize.py tests/test_summary.py
python -m pytest -q tests/test_summary.py::test_summarize_valid_batch_counts_zero_and_preserves_input
```

Expect 12, 12 and 1 passes respectively. These checks exercise two orderings and one selected item; they are not mathematical proof of universal order independence. Inspect both tests and fixture scope as additional evidence.

### 8.8 Optional `unittest` equivalent

AAA is not specific to pytest. Place the following in an optional `test_unittest_demo.py` outside `tests/`. Run `python -m unittest test_unittest_demo -v`; expect one passing test. You do not need to learn class design now: `TestCase` supplies the runner-facing test object; the method body is the same design.

<!-- warmup-file: test_unittest_demo.py -->
```python
import unittest

from amount_normalizer import normalize


class NormalizeTests(unittest.TestCase):
    def test_zero_preserves_integer_value(self):
        record = {"amount": "0"}
        expected = {"amount": 0}

        actual = normalize(record)

        self.assertEqual(actual, expected)
        self.assertIs(type(actual["amount"]), int)
```

Use pytest for the remaining lesson. The purpose of this optional comparison is to show that naming, oracle and AAA design transfer across frameworks.

## 9. Guided verification experiments — challenge your own tests

**Difficulty:** intermediate. **Objective:** show that tests can distinguish specific wrong behavior, irrelevant implementation changes and a flawed test itself. Use only the disposable lab. Before changing a file, preserve the verified baseline in a separate copy or Git commit; change one thing at a time. Do not apply these changes to other projects. Record the original requirement, predicted failing case, command, actual observation, cause and restored result. These are manual controlled fault experiments, not a formal mutation-testing score (M20).

### 9.1 Compare weak, circular and meaningful oracles

Create `test_design_probes.py` outside `tests/` for the experiment only. It intentionally contains poor tests. Never keep them as a substitute for the real suite.

<!-- probe-file: test_design_probes.py -->
```python
import inspect

from amount_normalizer import normalize


def test_weak_truthiness_probe():
    record = {"amount": "12"}
    actual = normalize(record)
    assert actual["amount"]


def test_circular_oracle_probe():
    record = {"amount": "12"}
    expected = normalize(record)
    actual = normalize(record)
    assert actual == expected


def test_brittle_source_probe():
    assert "raw.strip()" in inspect.getsource(normalize)
```

In the baseline, all three pass when explicitly selected: `python -m pytest test_design_probes.py -q`. Why does that not imply any of them is a strong test? The first ignores numeric correctness, the second derives its oracle from the SUT, and the third checks source text, not behavior. `inspect.getsource` is used only to demonstrate brittleness and assumes the local Python source file is accessible.

**Experiment A — wrong nonzero result:** change only the final return in `amount_normalizer.py` to the following temporary line (preserve indentation):

```python
    return {"amount": 13 if amount == 12 else amount}
```

Prediction: both weak and circular probes pass because 13 is truthy and repeatable. The exact output check for `extra-field` must fail, with expected 12 and actual 13. Run:

```text
python -m pytest test_design_probes.py -q -k 'truthiness or circular'
python -m pytest tests/test_normalize.py -q -k extra-field
```

Expect 2 passed and 1 deselected; then 1 failed and 7 deselected. Identify the mismatch, not merely the failure count. Restore the original line and run the full suite. Expect 12 passing cases. The original expected value must remain 12.

**Experiment B — wrong type but equal value:** temporarily change the same return line to:

```python
    return {"amount": False if amount == 0 else amount}
```

Python considers `False == 0` true; the dictionary comparison alone would pass. The exact-type assertion detects the violation. Run `python -m pytest -q tests/test_normalize.py -k zero`; expect one failed case at the type assertion. Restore original and rerun 12 cases.

**Experiment C — wrong batch count:** in `batch_summary.py`, insert an intentional conditional immediately after `amount = normalize(record)["amount"]`:

```python
        if amount == 0:
            continue
```

The normalizer itself remains correct; the batch counts only two records and total stays 19. Run `python -m pytest tests/test_normalize.py -q` (8 pass) and `python -m pytest tests/test_summary.py -q` (1 fails, 3 pass). Confirm actual count 2 vs expected 3. A total-only check would have missed it. Restore baseline and rerun all 12. This demonstrates how a broader composition check catches a defect outside the normalizer boundary.

### 9.2 Verify a behavior-preserving refactor

In the normalizer, rename the local variable `raw` to `value` at all three references (`raw = ...`, `isinstance(raw, str)`, `raw.strip()`). Do not change the interface, validation or output. Run the full 12-case suite; expect all pass. Then explicitly run the source probe with `python -m pytest test_design_probes.py -q -k brittle`. Expect one failure and two deselections despite preserved behavior. A passing behavioral suite is evidence only for selected cases, not proof that arbitrary refactors are safe. Restore the original variable name and rerun the suite. Delete the probe file only after recording its role and results; never delete genuine requirement-based tests to obtain a green run.

### 9.3 Reproduce a test-isolation defect

Create a disposable `test_shared_state.py` outside `tests/`:

<!-- probe-file: test_shared_state.py -->
```python
shared = []


def test_append_changes_shared_state():
    shared.append(7)
    assert shared == [7]


def test_empty_assumes_shared_state_is_fresh():
    assert shared == []
```

Predict the result of each order before executing:

```text
python -m pytest -q test_shared_state.py::test_append_changes_shared_state test_shared_state.py::test_empty_assumes_shared_state_is_fresh
python -m pytest -q test_shared_state.py::test_empty_assumes_shared_state_is_fresh test_shared_state.py::test_append_changes_shared_state
```

First order: one pass and one failure. Second order: two passes. The root cause is shared mutable state, not an unstable Python equality operator. Each invocation is a fresh Python process, but items within one session can share module state. Fix the test design by constructing a new list in each test (or use a function-scoped fixture). Replace the entire probe with:

<!-- corrected-probe-file: test_shared_state.py -->
```python
def test_append_changes_own_state():
    items = []
    items.append(7)
    assert items == [7]


def test_empty_has_own_fresh_state():
    items = []
    assert items == []
```

Run both orders using the new test names, and run `python -m pytest test_shared_state.py -q`. Expect two passes in each run. These are deliberately small demonstrations of test setup; testing Python's built-in list is not an application requirement. Remove the probe after recording evidence. Run `python -m pytest -q` to confirm the 12-case baseline remains intact. Restore/delete only your own disposable lab files; no blanket deletion command is necessary. Save your notes first.

### 9.4 What to conclude, and what not to conclude

The designed tests detect the selected wrong value, wrong type and wrong composition behavior. The source probe demonstrates one kind of false alarm. The order experiment shows how setup contamination can produce inconsistent outcomes. These observations do not show that every possible defect is detected or that the production application is secure. The guided exercise acceptance requires collection of all 12 baseline cases, all three intended defect detections, the harmless-refactor contrast, the isolation repair, restoration of the original code and a final passing suite with unchanged requirement expectations.

## 10. Troubleshooting and test-design review

| Symptom | Investigation | Corrective approach |
|---|---|---|
| Green suite but output is wrong | Read assertions and independent oracle | Add a missing behavioral check; do not simply increase test count. |
| Failure despite equivalent public result | Identify private variable, source or call-order check | Replace with a supported contract check, unless interaction is required. |
| Tests pass alone but fail together | Check shared mutable fixtures, module globals, order | Fresh per-test state; reproduce both orders. |
| `ValueError` test passes unexpectedly | Check whether exception arose in setup or in the intended call | Narrow context, inspect documented rejection; later File 08. |
| Failure at setup/collection | Read runner diagnostics, selected root, dependency and import path | Fix environment/fixture wiring before evaluating behavior. |
| Both actual and expected change together | Inspect aliasing or expected value computed from SUT | Use independent literals or a reviewed reference. |
| Every assertion after first failure is absent | Understand execution stopped at first failing assertion | Split unrelated behaviors; keep coherent checks together. |
| Test name says "does not mutate" but only result checked | Review named promise and observed state | Compare independent before/after snapshots. |
| Parametrized case not collected | Inspect node IDs and naming/configuration | Restore test and run expected inventory. |

### Review checklist for a test change

1. What requirement does this test protect? Is the source of the oracle independent of the implementation?
2. Is the test boundary correct and does the Act exercise the real relevant behavior?
3. Are the fixture values obvious, synthetic, controlled and isolated? Is cleanup guaranteed if required?
4. Does the assertion distinguish correct and incorrect values, types, state and failures according to the contract?
5. Are test names and scenario IDs clear? Are there unrelated behaviors combined or unnecessary duplicate cases?
6. Would a plausible wrong implementation fail for a meaningful reason? Would a harmless refactor pass the behavioral suite?
7. Are previously established expectations unchanged unless a requirement change is explicitly authorized? Is the collected inventory intact?
8. What cases and integration boundaries remain unverified?

A review may reveal an incorrect test oracle rather than an implementation defect. Resolve the requirement first, show the evidence, then make the justified change. Never rewrite expected output to match actual output just because a coding assistant says the implementation is correct.

## 11. Industry applications and trade-offs

| Engineering context | AAA scenario | Important limit |
|---|---|---|
| Software/backend | Arrange a synthetic inventory, reserve an item, check stock and response | A unit test does not verify database concurrency or authentication. |
| Data engineering | Arrange input rows with zero and missing values, transform, check row counts, values and preservation | A correct transform does not prove source schema, storage or batch orchestration. |
| DevOps/SRE | Arrange local job configuration, invoke validation, check expected error/exit behavior | Hosted infrastructure and failure recovery need their own tests. |
| ML engineering | Arrange known numeric features, run preprocessing, check feature values, order and schema | Correct preprocessing is not evidence of predictive accuracy. |
| MLOps | Arrange a tiny synthetic model-artifact manifest, validate compatibility, check accept/reject | Actual artifact provenance, deployment and model behavior need further evidence. |
| Generative AI | Arrange a fixed request, construct a deterministic prompt or parse a structured response, check required fields | Exact matching nondeterministic generated text is often unsuitable; evaluate model quality separately. |
| AI agents | Arrange synthetic tool arguments and policy, request validation, check rejected operation | Tool wiring, authorization and prompt-injection defenses require dedicated later verification. |
| AI infrastructure | Arrange documented token-limit settings, validate budget arithmetic, check accepted/rejected limits | Throughput, GPU usage, billing and provider semantics require separate measurements. |

Trade-offs: stronger assertions can detect more violations but overspecification increases brittle failures. More cases consume time and maintenance; prioritize behavior and risk, not raw test count. In-memory checks give fast feedback but cannot replace integration evidence. Shared expensive resources may improve speed but can harm isolation; justify the choice and reset state. Test design should match the real interface and its actual guarantees. These are engineering judgments, not universal numerical rules. No performance improvement is claimed without measurement.

### AI-assisted coding verification

First write your own contract, hand-calculated cases and one failing or passing test without AI. Then, if allowed, ask an AI assistant to review your test design. Compare suggestions with the original requirement. Reject any change that replaces the SUT with a fake, changes `expected` to equal actual, drops zero-valued cases, suppresses failures, changes discovery to omit tests or claims coverage proves correctness. Inspect the diff, rerun collection and tests, and introduce one controlled wrong behavior with unchanged tests. Ask a reviewer to supply a withheld case; if studying alone, write and seal an extra case before inspecting the implementation. Do not send secrets, private datasets or production traces. Independently explain every assertion and corrective change.

## 12. Independent practice and mini-project — no complete solutions

Perform these after the guided experiments without using generated code. Use the same isolated environment; make separate local exercise directories, each with an implementation and `tests/` folder and the simple configuration from section 8. Use `python -m pytest --collect-only -q` and `python -m pytest -q` from each root; record actual results. All tasks use synthetic data, fewer than 20 records per case, strings under 32 characters, no external I/O, secrets or network, no admin permissions. Keep implementation and tests separate. Use explicit input checks, avoid mutation unless contract permits it, and restore each deliberate defect after the experiment. Static type checking and advanced linting are optional if already configured; do not claim they ran unless they did. Independent answers and actual implementation are intentionally not supplied.

### Exercise I1 — strengthen a weak test (beginner)

**Purpose:** identify an inadequate oracle and express AAA. **Prerequisite:** sections 3–5. **Problem:** implement `minutes_to_seconds(minutes)` accepting exact nonnegative integers, rejecting bool and other invalid types with `ValueError`. Return the integer number of seconds; no side effects. Starter check to critique: `assert minutes_to_seconds(2)`. This could pass for an incorrect result.

**Requirements and examples:** input 2 → 120, 0 → 0, negative input → rejection, bool → rejection. Design at least one additional valid case yourself. Use `minutes.py` and `tests/test_minutes.py`. Determine oracle on paper, write a test table, implement, run, then deliberately make the positive case return a wrong nonzero value. The strong test must fail for the intended value mismatch; restore the implementation and rerun. Explain whether exact type is part of the contract.

**Hints (use in order):** identify the conversion rule; choose one literal expected result; distinguish `bool` from `int`; test rejection in a narrow block. **Acceptance:** all agreed cases collected, precise values/types and invalid cases checked, wrong nonzero value detected, final green, independent explanation and transcript. No broad catch or assert-only runtime validation.

### Exercise I2 — choose focused test cases (intermediate)

**Purpose:** practice public behavior, ordered results and preservation. **Prerequisite:** sections 5–7. Implement `unique_in_order(items)` accepting a list of strings and returning a new list with the first occurrence of each string in original order; invalid type or element raises `ValueError`. Case-sensitive equality; empty strings are valid. Do not mutate input. Use `unique.py`, `tests/test_unique.py`. Example input `["b", "a", "b"]` → `["b", "a"]`; empty list → `[]`. Define cases for duplicates, ordering, invalid element, empty string and input preservation. Include an independent freshness check if justified. A sorting implementation is not equivalent to preserving first-occurrence order.

**Hints:** think about output sequence vs a set; select cases distinguishing sort and deduplication; compare original contents with a new list. **Acceptance:** exact ordered output and rejection tested; at least one defect that sorts or mutates input detected; restored suite and clear test names. Discuss time/space cost of your chosen implementation without inventing timings.

### Exercise I3 — diagnose a flawed oracle (intermediate)

**Purpose:** develop review and failure reasoning. **Prerequisite:** section 9. Create `fee.py`, `tests/test_fee.py`. Implement `delivery_fee(order_value)` for exact nonnegative integer minor units. Orders at or above 5000 have fee 0, below 5000 have fee 250. Invalid types/negative values raise `ValueError`. Example: 4000 → 250, 5000 → 0. First write your expected outcomes before reading any AI-generated implementation. Design a weak or circular oracle as an isolated disposable probe and a requirement-based test. Introduce a controlled off-by-one defect at the cutoff. Run the flawed and strong checks; interpret results; restore and verify. No monetary floating-point calculation is needed.

**Hints:** exact threshold and one value on either side; a fee of zero is valid, not a failure; `expected = delivery_fee(...)` cannot establish the business fee. **Acceptance:** show which observation exposes the cutoff violation, no changed oracle after seeing implementation, preserved test inventory and final green. Delete only the disposable flawed probe after evidence collection.

### Mini-project P1 — deterministic feature-quality summary (intermediate)

**Purpose:** transfer test design to an ML preprocessing-style component. This is an independent lesson exercise, not the Module 09 project brief. **Prerequisites:** all sections; ordinary functions, collections, exceptions, pytest. No models, GPUs or additional dependencies.

**Problem:** design two public functions in `features.py` and `summary.py` with tests `tests/test_features.py` and `tests/test_summary.py`. `prepare_feature(record)` accepts a dictionary with `score` as an exact integer in [0, 10]; ignore additional keys; return a new dictionary with `score` and `is_high` (bool, true when score >= 8). Invalid record or score (including bool) raises `ValueError`. `summarize_features(records)` accepts a list of records; invokes the actual preparation behavior; return exactly `{"count": int, "high_count": int, "total_score": int}`. Empty list gives all zero; any invalid record rejects entire call with `ValueError`. No input mutation, external I/O or partial output.

**Representative expected data:** scores `[0, 7, 8, 10]` → count 4, high_count 2, total_score 25. A zero score remains counted. A score of 8 is high; score 7 is not. Calculate at least two more expected batches by hand. No full implementation or test solution is provided.

**Implementation guidance:** first write the contract and a requirement-ID table with inputs, oracle, boundary and test name. Then implement the feature function and its tests. Add the summary composition and distinct scenarios for mixed and empty batches, rejection and input preservation. Separate the positive and negative families. Use parametrization where it helps clarity, not for unrelated behavior. Choose local literals or a function-scoped fixture. Record actual collection and pass counts. Test both individual files and the full suite, including an alternate order. Introduce a controlled defect (e.g., threshold shifted or zero excluded), show the exact test failure with unchanged oracle, restore source, rerun full suite. Inspect changes and identify any missing test.

**Graduated hints:** (1) decide output for each input before writing code; (2) draw two function boundaries and list what each must guarantee; (3) a summary can have correct total but incorrect count, so observe both; (4) if a test depends on prior state, arrange fresh data. Use hints only after an independent attempt.

| Acceptance ID | Required evidence |
|---|---|
| P1-A | Hand-calculated cases for valid 0, 7, 8, 10, empty batch and at least two invalid scenarios; explicit contract and expected outcomes. |
| P1-B | Meaningful tests through both public interfaces; exact values and types, rejection and preservation. |
| P1-C | Actual collection, each file individually passing, complete suite passing and no unjustified skips. |
| P1-D | One selected defect produces a failure for the intended reason; source restoration and full green without changing oracle or dropping tests. |
| P1-E | Alternate order run, independent review of fixture scope, recorded limitations and explanation of untested boundaries. |
| P1-F | Without AI, implement a reviewer-provided variation such as threshold 6; independently update the specified requirements and affected tests, explain why a requirement change differs from hiding a defect. |

**Deliverables:** implementation, tests, requirement/test mapping, version information, command transcripts, before/after diff or precise change description, failure explanation, independent defence and remaining risks. Keep the exercise repository local; do not add it to the curriculum tree. If blocked, record the blocker and remediation rather than fabricating a run.

## 13. Knowledge assessment — answer independently

1. Why can a pytest suite be green even when the software violates a requirement?
2. Explain the relationship between a requirement, test case, oracle and observed result.
3. Describe Arrange, Act and Assert using one example that is not in this lesson.
4. Why is AAA a convention rather than a pytest mechanism? Where does teardown belong?
5. Why can `assert not actual` be misleading if the desired result is integer zero?
6. When is checking `type(value) is int` appropriate, and when might it overspecify behavior?
7. Explain why a test can legitimately contain three assertions or more than one call.
8. What is circular about calculating the expected value using the same function under test?
9. How do you test input preservation, and why does an alias fail as a snapshot?
10. When should two similar tests be parametrized, and when should they remain separate?
11. Distinguish public behavior from private implementation detail. Give an example of a harmless refactor a brittle test would reject.
12. If a batch's count is 2 and total is 19 for three inputs 0, 7 and 12, which requirement failed? What evidence would locate the responsible component?
13. Why might a test pass when run alone but fail in a suite? How would you reproduce and remove that dependency?
14. What does a passing `pytest.raises(ValueError)` case establish? What could make it misleading?
15. An AI assistant proposes replacing `assert actual == expected` with `assert actual` and removing the zero case. Explain how you would verify and reject or justify those changes.

**Code-review challenge:** on paper, design the test plan for a function that returns the first positive integer from a list or `None` if none exists. Decide what invalid types mean, state the behavior for empty input and write three focused test cases. Then implement and run them independently. Do not assume a particular private algorithm. No solution is provided before your attempt.

## 14. Mastery gate and evidence record

This lesson is complete for you only when evidence demonstrates the following. A file being available or a provided suite passing is not your own mastery.

| Gate | Evidence required | Remediation if absent |
|---|---|---|
| G1 — concepts | Explain AAA, oracle, boundary, positive/negative cases, public vs private behavior and why tests are incomplete evidence. Answer at least 12/15 questions correctly, with all questions on independent oracle, assertion meaning and test isolation correct. | Revisit sections 3–6 and answer a new example. |
| G2 — design | Map requirements to independent expected results before implementation; justify test level, names, data and assertion selection. | Rewrite plan without code or AI. |
| G3 — guided execution | 12 collected and passing, both file orders, three controlled defects detected for correct reasons, source-probe contrast, isolation repair and restored suite. | Reproduce smallest failing case; restore known baseline. |
| G4 — independent implementation | Complete I1–I3, P1-A through P1-E and code-review challenge; explain each test and any unverified case. | Implement missing scenario or revise weak oracle. |
| G5 — independent defence | Complete P1-F or comparable withheld variation without AI. Explain an unexpected failure and defend the corrective change. | Repeat with a new variation after review. |
| G6 — integrity | Save actual environment, test inventory, failure and restoration evidence, and limitations. No fabricated output, deleted requirement tests, masked failure or unauthorized execution. | Mark blocked or needs rework; correct evidence. |

**Reusable evidence record** (copy into your learning notes, not into the curriculum tree):

```text
Lesson: 09.03 / date / learner:
Exercise ID and requirement version:
Python implementation/version and OS:
pytest/version, package approval and interpreter path:
Source revision or file digest, test revision:
Synthetic input / oracle and reasoning:
Chosen boundary and untested collaborators:
Expected collection and expected result:
Actual command / collected IDs / exit code / output:
Intentional fault and exact failing assertion:
Root cause / correction or restoration / reviewed diff:
Actual full-suite rerun and alternate order:
Assumptions, untested conditions, unresolved blockers:
Independent solution and reviewer/holdout result:
Disposition: PASS / NEEDS REWORK / BLOCKED
```

Keep the expectations, observations and assessment status distinct. If a runner exits before collection, record setup failure rather than a behavioral pass. If a test fails for an unintended reason, fix the test environment or design and repeat; do not call it a successful negative control. Do not commit temporary broken source or private data. Once your evidence is saved, remove only the disposable files you created or keep the verified baseline under your local learning workspace. Deactivate the environment when done (`deactivate` if activated).

## 15. Summary and next lesson

A strong test is designed from a requirement, not from the code's current output. AAA makes the starting state, operation and expected observation explicit. Focused tests use meaningful assertions, isolated data, readable names and the appropriate public boundary. Multiple related assertions can be useful; the important question is whether they establish the promised behavior. Deliberate wrong-behavior experiments challenge a test, while a harmless refactor helps reveal unnecessary coupling. Green tests do not prove complete correctness.

The next scheduled topic is `04-boundary-invalid-and-regression-tests.md`. It builds on the test-design plan you created here by teaching systematic selection of boundary and invalid cases and preserving established behavior after fixes. Later in this subcategory, File 08 examines exception contracts in depth. The Module 09 project will combine this lesson's requirement-based design with debugging, isolation and regression-first repair. Do not advance your learning until the applicable mastery evidence above is complete or your mentor has recorded a remediation plan.
