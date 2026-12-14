# 01 — Coverage: Line, Branch, and What It Really Means

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C05-Software Quality, Security and Production Engineering/`  
> **Module:** `20-Advanced-Testing-and-Test-Architecture/`  
> **Subcategory:** `SC01-Coverage-Mutation-and-Test-Effectiveness/`  
> **Lesson:** 01 of 12 technical lessons (scheduled file 01/17)  
> **Baseline:** Python 3.13, Coverage.py, pytest and pytest-cov  
> **Study allocation:** approximately 3–4 hours, including practice; spend longer if a mastery check fails.

## 1. Purpose and learning outcomes

Imagine that every automated test in a payment application passes. An error in its refund calculation still reaches customers. How could that happen? Perhaps no test reached the refund code, or perhaps a test executed it but never checked the amount returned. These are different problems. Coverage helps investigate the first, but cannot by itself resolve the second.

This lesson connects the requirement-based tests you learned in Module 09 with the advanced test architecture of Module 20. It teaches you to measure execution, interpret what is missing, design meaningful additional tests and communicate residual risk. You will calculate coverage by hand, measure the same examples using tools, compare their results and expose a defect even when all measured lines and branches are covered.

By the end, you should be able to:

- distinguish executable statement/line coverage, branch coverage, condition coverage awareness and behavioral requirement verification;
- explain how Coverage.py collects and analyzes execution data;
- compute statement, branch and combined coverage from raw counts, including aggregate results;
- use Coverage.py directly and through pytest-cov, configure measurement scope and read terminal, HTML, JSON and XML reports;
- interpret uncovered lines, missing transitions, partial branches and excluded code;
- write positive, boundary, invalid-input and failure tests with independent expected outcomes;
- demonstrate why both 100% measured coverage and passing tests can coexist with incorrect software;
- configure and check a local coverage gate, justify risk-based targets, recognize metric manipulation and document limitations;
- independently explain your implementation and test evidence before advancing to [02 — Mutation testing](02-mutation-testing.md).

### 1.1 Prerequisites and readiness

| Curriculum dependency | Knowledge you will reuse | If you cannot do this yet |
|---|---|---|
| M03 and M04 | Trace `if` conditions, return values and function calls | Trace two inputs through a three-line function. |
| M06 | Explicit exceptions and validation | Distinguish a type error from an invalid value. |
| M08 | Local environment, dependency pinning, imports and Git | Create an isolated environment; run an import from the intended root. |
| M09.01–04, 08, 10 | Test levels, pytest, parametrization, independent oracles, exception and regression tests | Write one passing test and one intentionally failing boundary assertion, then restore it. |
| M17, M18 and M19 | Risk boundaries, operational failure modes and awareness of worker processes | Review the relevant prerequisite before reasoning about coverage outside one process. |
| M11/M16 and M24 preview | Interfaces, dependency boundaries and runtime compatibility | Explain why instrumentation of a fake or a different runtime may not describe the real deployment. |

The module's broader entry gate also includes M17–19, M11/16 and the M24 compatibility preview. This first lesson's hands-on specimen needs only the earlier Python and testing skills. Do not infer that later prerequisites are complete just because this exercise runs.

**Readiness check (without AI):** write a function that accepts an integer and returns whether it is nonnegative; independently choose test inputs for a negative, zero and positive number. Explain why `assert function(0) is True` is different from calling `function(0)` without checking its return. Run `python -m pytest --collect-only -q` on your own test file. If you cannot explain a failing assertion or the collected tests, revise Module 09 before starting.

**Learning sequence:** theory → manual control-flow trace → guided measurement → missing-behavior tests → controlled defect experiment → independent exercises → project transfer → mastery check.

## 2. What coverage actually measures

### 2.1 Execution is not verification

A **requirement** states what the software must do. A **test case** supplies conditions and compares observations with an expected outcome. The **test oracle** is the basis for deciding whether those observations are correct. A test suite collects multiple test cases. **Code coverage** describes how much of a defined source-code scope was exercised during a particular measurement run.

```text
Requirements ────────────────> independent expected results
     │                                      │
     v                                      v
Test inputs ──> application code ──> actual result ──> assertion
                      │                                   │
                      v                                   v
               execution recorder                    pass / fail
                      │
                      v
               coverage report
```

The recorder observes execution. The assertion checks behavior. Neither replaces the other. Even a failing test can execute and cover code. Importing a module can execute definitions, decorators and top-level initialization without verifying its business functions.

Consider an order rule: delivery costs 500 minor currency units below a subtotal of 10,000, otherwise zero. A test that calls the rule and checks only that the return value is an integer may pass for a completely wrong fee. A good test checks the exact amount, especially at the threshold. This difference between **reachability** and **fault detection** is the central idea of this lesson.

### 2.2 Terminology

| Term | Meaning |
|---|---|
| Executable statement/line | A source location the selected tool identifies as an execution opportunity. |
| Covered / missing | An opportunity observed / not observed in the measured run. |
| Instrumentation | The mechanisms used to observe execution events. |
| Decision | A control-flow choice, such as an `if` condition. |
| Branch / arc | In Coverage.py's branch model, a possible source-line transition; branch opportunities arise where execution can follow alternative destinations. |
| Partial branch | An executed branch location with one or more possible destinations not visited. |
| Denominator | The set of eligible opportunities included in a metric. |
| Exclusion | A documented instruction to remove a source region or certain branch obligations from reporting. |
| Coverage gate | A pass/fail rule checking a metric against a declared policy. |
| Test effectiveness | The ability of tests to detect meaningful violations of requirements, not just reach code. |
| Residual risk | A relevant risk not eliminated by the available verification evidence. |

### 2.3 Types of coverage and their limits

| Metric | Question answered | What it misses |
|---|---|---|
| Statement/line | Which measured executable source locations ran? | Untaken alternatives on an executed decision; incorrect results. |
| Branch | Which eligible alternative source-line destinations were taken? | Some expression-level decisions, input combinations, path combinations and assertions. |
| Condition (awareness) | Did each relevant Boolean subexpression independently evaluate to true and false under the chosen criterion? | Does not necessarily exercise all combinations or prove correct output. |
| Path (awareness) | Which sequences of control-flow transitions were followed? | Complete enumeration can be infeasible, especially with loops. |
| Requirements coverage (test-plan metric) | Which named behaviors have mapped verification cases? | Mapping alone does not establish case quality or success. |

Coverage.py's familiar `Stmts` count refers to executable source locations identified by its analysis, not every physical line in a file, Python abstract syntax tree node or bytecode instruction. Blank lines and comments do not add executable statements. A multiline expression can be represented by a single starting location, and several operations on one physical line are not necessarily distinguished. Do not count the lines in an editor and call that the denominator.

A function definition may be counted when the module is imported. This does not mean its function body has been called. Distinguish measurement of definitions from the behavior of those functions. In addition, specifying an importable source name can cause Coverage.py to import it while locating its source; avoid significant import-time side effects.

## 3. Calculating coverage from first principles

Let `S` be the number of eligible statement locations and `s` the number executed. Let `B` be the number of eligible branch destinations and `b` the number taken. Repeated executions do not increase these unique opportunity counts.

```text
Statement coverage (%) = 100 × s / S
Branch-only coverage (%) = 100 × b / B
Combined coverage (%) = 100 × (s + b) / (S + B)
```

The combined formula is what Coverage.py reports as `Cover` when branch measurement is enabled. With branch measurement disabled, `Cover` is statement coverage. When `B = 0`, do not infer that any decisions were tested: the branch-only ratio has no applicable denominator, and combined coverage reduces to statement coverage if `S > 0`. Tools may use display conventions for empty scopes; always inspect counts.

### 3.1 Why branch coverage adds information

Suppose the function sets a default fee, conditionally sets the fee to zero, then returns it. A high subtotal visits all its source lines. But execution has never gone from the condition directly to the final return (the low-subtotal alternative).

```text
          fee = 500
              │
              v
        subtotal >= 10000?
           /           \
       true             false
         │                │
      fee = 0             │
         └───────┬────────┘
                 v
              return fee
```

The source statements can all be visited while an alternative is missing. The later lab will reproduce this using exact source and report counts.

### 3.2 Manual numerical example

A file has nine eligible statement locations; seven run. It has six branch destinations; three are taken.

1. Missing statements: `9 - 7 = 2`.
2. Statement coverage: `7 / 9 × 100 = 77.777...%` (77.78% to two decimals).
3. Missing branch destinations: `6 - 3 = 3`.
4. Branch-only coverage: `3 / 6 × 100 = 50.00%`.
5. Combined coverage: `(7 + 3) / (9 + 6) × 100 = 66.666...%` (66.67%).

The combined result is **not** the arithmetic mean of the statement and branch percentages. It weights the underlying counts. A report saying 66.67% combined does not say that 66.67% of statements ran.

### 3.3 Aggregating modules correctly

Consider the following theoretical example, not a tool measurement:

| File | Executed / eligible statements | Taken / eligible branches | Combined |
|---|---:|---:|---:|
| A | 9/10 | 2/2 | 11/12 = 91.67% |
| B | 45/90 | 3/8 | 48/98 = 48.98% |
| Total | 54/100 | 5/10 | 59/110 = 53.64% |

The correct total is obtained by adding counts before dividing. Averaging the file percentages would give a misleading result because the files have different numbers of opportunities. Similarly, combining test runs should union the covered locations for the same source and mode, not add percentages or count already covered opportunities twice.

## 4. How Coverage.py works internally

Coverage.py is a Python code execution measurement library and command-line tool. pytest is a test runner, and pytest-cov is a plugin that connects the two. They have distinct responsibilities.

```text
python -m coverage run -m pytest ...
    │
    ├── select source and measurement mode
    ├── run pytest: collection, setup, tests, teardown
    ├── observe Python execution events (including imports)
    └── store measured line/arc data in .coverage
                               │
source files ── static analysis┤
                               v
                     compare possible vs observed
                               │
             terminal / HTML / JSON / XML reports
```

The measurement process has three logical phases:

1. **Execution:** instrument the Python interpreter and record source locations reached; in branch mode, record transitions between lines. Depending on runtime and version, Coverage.py uses different measurement cores, such as tracing implemented in C or Python. CPython also exposes newer monitoring mechanisms, but support for branch measurement varies with runtime and Coverage.py version. The lab uses the default compatible core, not a manually selected one.
2. **Analysis:** determine reportable source locations and, for branch mode, possible transitions, respecting the interpreter's line information, structural analysis and configured exclusions. This is not a proof that every reported possibility is feasible for your application.
3. **Reporting:** compare the observed locations/transitions against eligible opportunities. The `.coverage` data file stores measurement data (normally SQLite in modern Coverage.py); use the supported commands and APIs rather than editing it. The source used to generate the report must match the source measured.

Collection, fixture setup and teardown can execute application code too. Tests need not pass for those events to be recorded. Conversely, code run before measurement begins or in an uninstrumented process may not be observed. The measured scope matters as much as the percentage.

### 4.1 Branch-analysis limitations

- Coverage.py uses source-line destinations, not a full truth table of each Boolean operand. For `if authenticated and authorized:`, a test with both true and another with `authenticated=False` can exercise both decision outcomes without ever evaluating `authorized=False` when authentication succeeds. Python short-circuits `and` when its first operand is false. Design separate authorization cases even if the tool is green.
- A loop can exercise its body and its exit without testing every iteration count, input size or sequence of events. A branch may also be structurally partial (for instance, a deliberate `while True` with a break). Coverage.py recognizes some such structures, not arbitrary domain invariants.
- Exception flow, generators and short-circuit expressions can have tool- and runtime-dependent reporting details. Do not assume that branch coverage enumerates every exception type, raised location, generator termination or scheduling interleaving.
- A Python wrapper reaching a line that calls a native library, external service or GPU kernel is not proof of coverage inside that dependency. It also says nothing about every configuration, operating system or hardware combination.
- Multiple decisions can each take both alternatives without exercising all combinations. For `n` independent binary decisions, up to `2**n` combinations can exist before feasibility constraints; loops may add unbounded paths. Exhaustive path testing is not this lesson's goal.

## 5. Guided lab — Measuring a delivery-fee rule

**Difficulty:** beginner to intermediate within Module 20. **Goal:** measure real execution and use a behavioral contract to improve tests. **Resources:** one small local Python process at a time, fewer than 20 test cases per run, small local report files, no external services. No account, API key, database or GPU is needed.

### 5.1 Isolated environment and files

Use a new, privately owned disposable folder outside the official curriculum tree (e.g. `coverage-practice`). All files below are temporary learner-created artifacts, not new curriculum files. Open a terminal in that folder. Use the Python 3.13 interpreter from Module 08 to create an environment:

```bash
python -m venv .venv
```

Activate it using the command for your shell:

```bash
# Linux / macOS (bash or zsh)
source .venv/bin/activate
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

If activation is restricted, do not change system security settings; call `.venv\Scripts\python.exe` (Windows) or `.venv/bin/python` (POSIX) in place of `python` throughout. Confirm `python --version` and `python -m pip --version` point to the intended environment. From an approved package index, install the following reviewed version targets (not a complete transitive lockfile or a guarantee of vulnerability-free dependencies):

```bash
python -m pip install pytest==9.0.2 coverage==7.13.3 pytest-cov==7.0.0
python -m pytest --version
python -m coverage --version
python -m pip show pytest-cov
python -m pip check
```

For a reproducible environment beyond the lab, use Module 08's approved dependency lock and provenance policy. The three pins here match the runtime used for the worked measurements; installing fresh from an index was not part of those measurements. If installation or compatibility fails, record the blocker rather than downloading an unverified replacement.

To prevent unrelated third-party pytest plugins from auto-loading during the exercise, set the following in this terminal only. Explicitly enable pytest-cov when needed later.

```bash
# POSIX shell
export PYTEST_DISABLE_PLUGIN_AUTOLOAD=1
```

```powershell
# PowerShell
$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = "1"
```

Initial structure:

```text
coverage-practice/            (local scratch workspace)
├── .venv/                    (created by venv)
├── .coveragerc
├── quality_lab.py
└── test_fee.py
```

Run commands from this workspace root. Do not reuse a production package or existing coverage data. Avoid `PYTHONOPTIMIZE`/`python -O`, preexisting `COVERAGE_*` and `PYTEST_ADDOPTS` overrides; inspect unexpected settings safely (never dump secret-bearing environment variables). Keep only synthetic data in reports.

### 5.2 Define the contract before implementing

The example is a fictional delivery policy, in integer minor currency units, not a real pricing system.

| Requirement | Contract | Examples decided independently |
|---|---|---|
| R1 — type | Only built-in `int` values are accepted; other types, including bool, raise `TypeError`. | `True`, `1.5`, `"10000"`, `None` rejected. |
| R2 — range | Negative integers raise `ValueError`. | `-1` rejected. |
| R3 — paid delivery | For nonnegative subtotals below 10,000 return 500. | `0`, `9999` → 500. |
| R4 — free delivery | For subtotals at or above 10,000 return 0. | `10000`, `10001` → 0. |
| R5 — purity | No file, network, logging, external calls or mutable shared state; valid return is a built-in integer. | Calls may be repeated; inputs are immutable integers. |

Precondition for a normal return: a built-in nonnegative integer. Invalid inputs have explicit exception contracts. Postcondition: exactly the fee specified in R3/R4. The rule has no external side effects and no maximum subtotal requirement; parsing untrusted huge numbers and request limits belong at the application boundary, not in this toy rule.

Create `quality_lab.py` exactly as below. Do not add blank lines until after this experiment if you want the same reported source line numbers.

```python
def delivery_fee_cents(subtotal_cents: int) -> int:
    if type(subtotal_cents) is not int:
        raise TypeError("subtotal must be an integer")
    if subtotal_cents < 0:
        raise ValueError("subtotal must be nonnegative")
    fee = 500
    if subtotal_cents >= 10_000:
        fee = 0
    return fee
```

The type annotation documents the normal interface; it does not perform runtime validation. `type(x) is int` intentionally excludes booleans and subclasses for this particular contract. A regular `isinstance(x, int)` would accept bool. Explicit `raise` handles invalid values, even when Python assertions are disabled. Integer units avoid floating-point currency arithmetic in this example. There are a fixed number of decisions and no iteration: for ordinary bounded-size integers the function has O(1) time and auxiliary space; Python integers can be arbitrarily large, so general arithmetic costs depend on operand sizes. No performance benchmark is claimed.

Execution map (numbers match the file):

```text
1: define function (at import)
2: wrong type? ─ yes ─> 3: TypeError (exit)
      │ no
4: negative? ─── yes ─> 5: ValueError (exit)
      │ no
6: fee = 500
7: at least 10000? ─ yes ─> 8: fee = 0
      │ no                      │
      └──────────┬──────────────┘
9:               return fee
```

Notice the three branching source lines: 2, 4 and 7. Each has two eligible destinations for this specimen. Total branch opportunities: six.

### 5.3 Configure measurement

Create `.coveragerc` (INI format):

```ini
[run]
source = quality_lab

[report]
show_missing = True
precision = 2
```

`source` limits the measured application scope to the named module; we do not count tests or dependencies as application coverage. In larger applications list the intended package roots, including eligible modules never imported by tests. `show_missing` displays gaps and `precision` controls decimal display and threshold precision. This initial configuration leaves branch mode off by default so we can compare modes deliberately.

### 5.4 Phase A — Happy-path test and statement coverage

Create `test_fee.py`:

```python
from quality_lab import delivery_fee_cents


def test_free_delivery_at_threshold():
    actual = delivery_fee_cents(10_000)
    assert actual == 0
    assert type(actual) is int
```

This test uses the contract, not an implementation-derived formula, as its oracle. Predict which source lines are reached before running these commands:

```bash
python -m pytest --collect-only -q test_fee.py
python -m coverage erase
python -m coverage run -m pytest -q test_fee.py
python -m coverage report -m
```

`python -m coverage` uses the current interpreter's installed package. `run` begins measurement, its second `-m` runs pytest as a Python module, and pytest's `-q` requests quiet output. `report -m` displays missing locations. `erase` removes prior measurement data in this scratch workspace; do not use it to delete required evidence from a real project.

**Observed reference result (timings omitted):** one test passed; statement report:

```text
Name             Stmts   Miss   Cover   Missing
quality_lab.py       9      2  77.78%   3, 5
TOTAL                9      2  77.78%
```

Lines 3 and 5 never execute, so the error handling is not measured. Line 7 does execute, but this report cannot tell whether the alternative is exercised. The executed function definition at line 1 is included because import occurs during pytest collection.

### 5.5 Phase B — Enable branch measurement

Keep the exact same test suite. A normal `coverage run` starts fresh unless append is explicitly requested. Run:

```bash
python -m coverage run --branch -m pytest -q test_fee.py
python -m coverage report -m
python -m coverage json -o baseline.json
```

**Observed reference result:** one test passed.

```text
Name             Stmts   Miss Branch BrPart   Cover   Missing
quality_lab.py       9      2      6      3  66.67%   3, 5, 7->9
TOTAL                9      2      6      3  66.67%
```

| Column | Interpretation |
|---|---|
| `Stmts` | Nine eligible statement locations. |
| `Miss` | Two unexecuted statement locations. |
| `Branch` | Six eligible branch destinations, not six separate `if` statements. |
| `BrPart` | Three missing alternatives at already executed branch locations in this report. Do not treat this as a universal count of all missing branch destinations. |
| `Cover` | Combined coverage of 10 of 15 opportunities. |
| `Missing` | Missing statements 3 and 5, plus a missing transition 7→9. |

The JSON file exposes exact branch destinations, including those leading to missing lines. For example, the missing transitions are `2→3`, `4→5` and `7→9`. The text report displays the first two via the missing statement locations rather than redundantly listing arrows. A branch location never reached at all can have missing destinations without being counted as partially executed. Use JSON counts rather than subtracting `BrPart` from `Branch` to calculate general branch coverage.

| Input | 2: wrong type | 4: negative | 7: free | Return or exception |
|---|---|---|---|---|
| `10000` | false | false | true | `0` |
| `True` (not yet tested) | true | not reached | not reached | `TypeError` |
| `-1` (not yet tested) | false | true | not reached | `ValueError` |
| `9999` (not yet tested) | false | false | false | `500` |

The first three observed branch transitions are `2→4`, `4→6`, `7→8`. Verify by reading `baseline.json` in a local editor: under `files`, select `quality_lab.py`, then inspect `summary`, `missing_lines`, `executed_branches` and `missing_branches`. The file's `summary` shows 7 covered lines, 9 statements, 3 covered branches, 6 branches, 77.78% statement coverage, 50.00% branch-only coverage and 66.67% combined. These agree with the calculation in Section 3.2.

### 5.6 Phase C — Cover the two exception requirements

Append the following to `test_fee.py` (the initial test must remain unchanged):

```python
import pytest


@pytest.mark.parametrize("value", [True, 1.5, "10000", None])
def test_rejects_non_integer(value):
    with pytest.raises(TypeError, match="subtotal must be an integer"):
        delivery_fee_cents(value)


def test_rejects_negative_subtotal():
    with pytest.raises(ValueError, match="subtotal must be nonnegative"):
        delivery_fee_cents(-1)
```

We append the import here to make the experiment incremental; in a maintained test file, put imports at the top. `pytest.mark.parametrize` produces four distinct type-rejection cases. `pytest.raises` checks the exception class (including subclasses) and `match` checks the specified message using a regex search. The context contains only the call intended to fail. Checking the message is appropriate here because the demonstration intentionally defines stable diagnostic wording; for real contracts prefer stable error categories or codes rather than fragile incidental text. When exact exception type matters, inspect the captured exception's type explicitly.

```bash
python -m coverage run --branch -m pytest -q test_fee.py
python -m coverage report -m
python -m coverage json -o partial.json
```

**Observed reference result:** six tests passed.

```text
Name             Stmts   Miss Branch BrPart   Cover   Missing
quality_lab.py       9      0      6      1  93.33%   7->9
TOTAL                9      0      6      1  93.33%
```

All nine statements ran. Only five of six branch destinations ran: statement coverage is 100%, branch-only coverage is 83.33%, combined coverage is `(9+5)/(9+6) × 100 = 93.33%`. The low-subtotal behavior is still unverified. This is a concrete demonstration of why full line coverage does not imply full branch coverage.

### 5.7 Phase D — Test the missing behavior and boundary

Append this test to the same file:

```python
@pytest.mark.parametrize("subtotal, expected", [(0, 500), (9999, 500), (10001, 0)])
def test_delivery_fee_partitions(subtotal, expected):
    actual = delivery_fee_cents(subtotal)
    assert actual == expected
    assert type(actual) is int
```

Why three cases? Zero is the lower valid boundary; 9999 is immediately below the free-delivery threshold; 10001 is immediately above it. The existing test covers exactly 10000. They verify meaningful behavior rather than merely selecting inputs to make the last missing transition disappear.

```bash
python -m pytest --collect-only -q test_fee.py
python -m coverage run --branch -m pytest -q test_fee.py
python -m coverage report -m
python -m coverage json -o full.json
python -m coverage html -d htmlcov
python -m coverage xml -o coverage.xml
```

**Observed reference result:** nine tests collected and nine passed; nine statements and six branches covered; 100.00% combined coverage. All missing lines and transitions for the measured file are gone. The HTML, JSON and XML commands produced reports successfully.

| Stage | Passing cases | Statements | Branches | Combined (branch mode) |
|---|---:|---:|---:|---:|
| A: initial | 1 | 7/9 = 77.78% | not measured | not applicable |
| B: same tests | 1 | 7/9 = 77.78% | 3/6 = 50.00% | 66.67% |
| C: exceptions | 6 | 9/9 = 100% | 5/6 = 83.33% | 93.33% |
| D: boundary partitions | 9 | 9/9 = 100% | 6/6 = 100% | 100.00% |

Open `htmlcov/index.html` locally and select the module. Inspect highlighted source, missing-line and partial-branch annotations (their appearance can vary by version/theme). JSON is suitable for programmatic count checks; XML is a machine-readable interchange format often consumed by CI dashboards. Neither JSON nor XML is a test outcome report: pytest's JUnit report, for example, answers a different question. Inspect both before accepting an automated verification run.

**Checkpoint:** independently reconstruct all three ratios for phases B, C and D, identify which test first takes `7→9`, and explain why nine passing cases is not the same as nine executed statements. Save the actual outputs you observe separately from these reference results.

## 6. Guided negative control — 100% coverage with a real defect

**Difficulty:** intermediate. **Goal:** distinguish reaching code from checking the required outcome. **Prerequisites:** Section 5, a restored correct `quality_lab.py`, and a recorded green strong suite. Keep a backup of the original source in this scratch folder (e.g. `quality_lab.original.txt`) or a local Git commit. Do not perform this experiment on a shared or production application.

Create a separate file `weak_checks.py`. Its name is deliberately outside the usual `test_*.py` discovery pattern. Run it only explicitly for the demonstration; do not replace or weaken `test_fee.py`.

```python
import pytest

from quality_lab import delivery_fee_cents


def test_returns_integer():
    for subtotal in (0, 10_000, 10_001):
        assert type(delivery_fee_cents(subtotal)) is int


def test_invalid_values():
    with pytest.raises(TypeError):
        delivery_fee_cents(True)
    with pytest.raises(ValueError):
        delivery_fee_cents(-1)
```

The strong suite checks both exact fee and return type; R5’s absence of side effects is also reviewed directly in the tiny pure source, not claimed from coverage. The return type assertion is valid as one component of the contract but insufficient to establish the fee amount. The exception checks are meaningful for the chosen inputs but cover fewer rejection cases than the strong suite.

```bash
python -m coverage run --branch -m pytest -q weak_checks.py
python -m coverage report -m
```

**Observed:** two tests passed, all nine statements and six branch destinations covered (100.00% combined).

Now introduce one deliberate defect in line 7 of the scratch source: replace `>= 10_000` with `> 10_000`. The amount 10,000 now incorrectly costs 500. Do not change any test or expected result.

```bash
python -m coverage run --branch -m pytest -q weak_checks.py
python -m coverage report -m
python -m pytest -q test_fee.py
```

**Observed reference results:** the weak suite still reports two passed and 100.00% combined coverage. The strong suite reports one failed, eight passed. `test_free_delivery_at_threshold` fails because the actual fee is 500, not the expected 0. This is a failure of test sensitivity in the weak suite, not a measurement failure in Coverage.py. Both branches remain reachable on other inputs despite the defect.

| Implementation | Weak suite | Strong suite | Weak suite combined coverage |
|---|---|---|---:|
| Correct | 2 passed | 9 passed | 100% |
| Deliberately defective | 2 passed | 1 failed, 8 passed | 100% |
| Restored | not required to rerun | 9 passed | not required to remeasure weak suite |

Restore the exact original `>=` comparison using the backup or your scratch Git diff. Run `python -m pytest -q test_fee.py` and repeat the full measurement before using it as evidence. If your strong test fails for an unexpected reason, stop and inspect the source diff and traceback. Do not change expected values to make it pass. Record the intentionally failing run separately from the final baseline.

**Success criterion:** the defect remains undetected by weak tests yet is detected by the unchanged precise assertion, and the original implementation is restored. This is a small manual preview of mutation testing. The next lesson owns mutation operators, tools, scores and classifications; this lesson makes no mutation-score claim.

## 7. Exclusions, scope and configuration integrity

An uncovered line is a prompt for investigation. It is not automatically a request to exclude the line. There is a difference between removing a whole file from measured/reporting scope and suppressing a specific reportable statement or branch obligation. Excluded code still runs normally if invoked; an exclusion changes the report, not program behavior.

| Mechanism | Effect and appropriate use |
|---|---|
| `[run] source` | Declares the application scope to measure and assists discovery of unexecuted source. |
| `[run] omit` | Removes matching files from measurement; may be appropriate for reviewed generated/vendor code outside team ownership. |
| `[report] omit` | Removes matching files from reports, potentially changing the denominator even when data exists. |
| `# pragma: no cover` | Excludes a marked statement or introduced clause/block from report obligations; can remove an alternative from branch accounting. |
| `# pragma: no branch` | Marks a justified intentional partial branch; does not prove the branch cannot occur. |
| `[report] exclude_also` | Adds regex patterns to built-in statement exclusion rules. Inspect which lines or blocks match. |
| `[report] exclude_lines` | Replaces the built-in statement exclusion list rather than simply appending; use with care. |

Configuration files may also be supplied through `pyproject.toml` (`[tool.coverage.run]`, `[tool.coverage.report]`), `setup.cfg` or `tox.ini` with the corresponding supported sections. Choose one deliberate configuration, document it and avoid conflicting project/home environment settings. Pin tools because default exclusions and supported options can change. For example, this Coverage.py version has built-in exclusions for certain placeholder and type-checking constructs; inspect the actual configuration and report instead of assuming all physically present lines count.

### 7.1 Guided experiment — An unjustified exclusion

**Difficulty:** intermediate. **Objective:** see how changing the denominator can artificially improve the combined percentage without improving the suite. **Scope:** scratch source only, after restoring Section 6.

Use only the initial test via its pytest node ID:

```bash
python -m coverage run --branch -m pytest -q test_fee.py::test_free_delivery_at_threshold
python -m coverage report -m
```

The baseline is the phase B result: 66.67% combined. Temporarily append `# pragma: no cover` to the `raise ValueError("subtotal must be nonnegative")` line, leaving the rest unchanged. This exclusion is intentionally unjustified because R2 is an actual requirement.

```bash
python -m coverage run --branch -m pytest -q test_fee.py::test_free_delivery_at_threshold
python -m coverage report -m
python -m coverage json -o exclusion.json
```

**Observed:** one test passes; report shows eight statements, one missing, four branch destinations, two partial branch obligations and 75.00% combined; missing locations `3, 7->9`. JSON lists line 5 as excluded. The conditional's excluded alternative no longer counts as a branch; the branch destinations for line 4 are both removed from that branch denominator. Seven of eight statements and two of four branches are counted as covered, giving `(7+2)/(8+4) = 75%`. No new test was added. The increase from 66.67% to 75% is a metric change, not additional assurance.

Remove the pragma and confirm the initial report returns to phase B. Run the full strong suite again. Preserve the comparison as a diagnostic example, never as approved coverage.

**Real-project exclusion decision record:** identify the exact source and risk, explain why the obligation is out of scope or infeasible under supported configurations, identify alternative evidence, assign a reviewer/owner and set a review date. Revisit the decision when requirements or platform support change. Do not exclude exception handling, authorization or data-integrity checks merely because testing them is difficult.

## 8. pytest-cov integration and reporting workflow

The direct Coverage.py approach is useful for learning and for any Python runner. pytest-cov offers convenient pytest options and integrated reporting. Use one measurement orchestrator per run: do not nest `coverage run` around `pytest --cov`.

From the restored lab root (with the original `.coveragerc`):

```bash
python -m pytest -p pytest_cov -q --cov=quality_lab --cov-branch --cov-report=term-missing --cov-report=json:plugin.json --cov-fail-under=90 test_fee.py
```

`-p pytest_cov` explicitly loads the approved installed plugin (required for the controlled environment in Section 5.1). In an ordinary environment with default plugin auto-loading, that explicit option is generally unnecessary. Option meanings:

| Option | Purpose |
|---|---|
| `--cov=quality_lab` | Measure the specified source module; overrides configured source. |
| `--cov-branch` | Enable branch measurement; overrides the configured branch option. |
| `--cov-report=term-missing` | Display the summary and missing locations. |
| `--cov-report=json:plugin.json` | Produce a separate JSON report. |
| `--cov-fail-under=90` | Fail the pytest invocation when total measured coverage is below the chosen lab floor. |

**Observed:** nine passed; 100.00% combined; threshold reached; exit status 0. Plugin JSON counts matched the direct Coverage.py full report.

For repeatable branch measurement you can change the scratch `.coveragerc` to the following after the guided comparison:

```ini
[run]
source = quality_lab
branch = True

[report]
show_missing = True
precision = 2
fail_under = 90
```

With this configuration, `python -m coverage run -m pytest -q test_fee.py` measures branches without an explicit flag; the subsequent `coverage report` applies the threshold. The same policy can be shared with the plugin when it is invoked with `--cov` (no source override) and an explicit `--cov-config=.coveragerc`. Restore the original config if repeating statement-only phases. Report commands may enforce the configured threshold; a diagnostic run intentionally below it should be recorded as a negative control.

### 8.1 Measurement boundaries and data combination

- For independent suites of the same revision, same mode and compatible source paths, configure separate parallel data files and use `coverage combine` to union the observations before reporting; avoid accidentally appending data from old revisions or failed runs. A full aggregate can conceal a weak individual test job, so retain job-level evidence too.
- A child Python process is not automatically measured just because its parent is. In pytest-cov 7, the older plugin subprocess mechanism was removed in favor of Coverage.py's subprocess support, e.g. `[run] patch = subprocess` (which enables parallel data collection). Confirm the supported child startup, termination, working directory, data collection and combination behavior in the pinned versions. Do not assume this also measures non-Python children. Detailed subprocess testing is lesson 20.06; the present lab intentionally has no application child processes.
- Multiprocessing, alternative runtimes, native extensions and distributed workers may require different settings or tools. Record the measured and unmeasured boundaries. Test matrices (20.08) and concurrency testing (20.07) will address their own concerns.

## 9. Coverage gates and professional decision-making

A quality gate is an automated enforcement decision, not simply a generated report. A passing suite and a passing coverage gate are separate predicates. Example lab policy: combined coverage ≥90%, tests must pass, R1–R4 must have meaningful assertions, and no unapproved exclusions or missing critical behavior are allowed. The 90% floor is a teaching decision, not a universal industry standard.

### 9.1 Verify both pass and fail locally

Use the original `.coveragerc` from Section 5.3 (no persistent threshold) and the restored implementation. First run the full test suite and the report threshold:

```bash
python -m coverage run --branch -m pytest -q test_fee.py
python -m coverage report --fail-under=90
```

**Observed:** nine passed; gate passes (100.00%, report exit 0). Next intentionally run only the initial case:

```bash
python -m coverage erase
python -m coverage run --branch -m pytest -q test_fee.py::test_free_delivery_at_threshold
python -m coverage report --fail-under=90
```

**Observed:** one test passed, but the coverage report failed because 66.67% is below 90%. The report command exited with status 2. To inspect the immediately preceding native command's status use `echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell. This is Coverage.py's report exit code, not pytest's interruption code. Do not run another command before inspecting the status.

Repeat the plugin's negative gate by selecting the same node ID in the plugin command from Section 8. In the verified environment this gave one passing test but a failing pytest-cov invocation with exit status 1. Always verify exact behavior for the installed tool version. Then rerun the full suite and gate to leave a green baseline. A test command that exits with 5 (no tests collected in the pinned pytest version), collection errors or skipped required cases must not be accepted as verification.

### 9.2 Policy design and risk-based thresholds

A practical review process:

```text
requirements and risks -> test plan -> tests -> fresh coverage
    -> inspect missing critical behavior -> local/CI policy check
    -> reviewer confirms oracles, exclusions and residual risk
    -> accept, remediate, or block
```

| Strategy | Use case | Trade-off |
|---|---|---|
| Whole-project floor | Prevent substantial erosion of a mature suite | Can hide low-coverage critical modules in a large codebase. |
| Per-component floor | High-risk validation, payment or authorization component | Needs component-specific measurement and maintenance. |
| Changed-line coverage | Review newly introduced code in a large legacy system | Diff tooling and an agreed comparison baseline are needed; existing gaps remain. |
| No unexplained regression | Protect prior measured coverage on comparable source/configuration | Legitimate changes can alter the denominator; investigate rather than blindly compare percentages. |
| Requirement-level gate | Ensure specific financial, data-integrity and security behaviors are tested | Requires an independent risk/test mapping, not just a single tool command. |

Suppose a codebase has 95% overall coverage but never tests rejection of unauthorized access. The missing access control is more important than the aggregate percentage. A high-risk branch may require negative tests, integration tests and a review of the actual authorization boundary even when the rest of the code passes a numeric floor. Conversely, a small amount of unreachable or platform-specific code may have a documented, approved alternative verification plan. Decide with the accountable owner; never lower a target merely to make a build green.

A CI job must run tests, propagate nonzero exit statuses, use a clean source revision and publish reports without masking failures. Inspect skips, xfails, test selection and coverage exclusions. Coverage.py's combined gate is not a separate branch-only gate; a separate policy can derive branch-only and statement ratios from JSON counts and explicitly define how zero denominators are handled. Lesson 20.12 owns CI implementation and triage; no hosted CI service is required or claimed here.

### 9.3 Cost and resource trade-offs

Instrumentation records execution events and reports require source analysis, memory and disk. Exact overhead depends on runtime, measurement mode, test workload and core; no overhead number is assumed. A fast pure-function test suite can run coverage on every change, while expensive integration tests may run in a separately monitored job with an appropriate feedback budget. Record why, retain equivalent quality requirements and do not silently omit expensive paths. A coverage-instrumented runtime is not a valid substitute for an uninstrumented production performance benchmark. M21 owns deeper measurement.

## 10. Troubleshooting and review habits

| Symptom | Hypothesis and investigation | Correct response |
|---|---|---|
| `No data was collected` | Wrong source, imports not reached, measurement not started, child process unmeasured | Check `python -m pytest --collect-only -q`, root and `python -m coverage debug config`; inspect warnings. |
| pytest cannot import module | Wrong cwd/interpreter or shadowed package | Run from scratch root, verify environment and `quality_lab` origin; do not alter global paths blindly. |
| `--cov` is unrecognized | Plugin absent or disabled | Check `python -m pip show pytest-cov`; explicitly load approved plugin as in Section 8. |
| Unexpectedly high coverage | Stale/combined data, tests included as source, import-time execution, exclusions | Inspect fresh JSON counts, source scope, exact test inventory, revision and config. |
| Unexpectedly low branch coverage | Legitimate alternative missing, impossible condition, runtime-dependent arc | Trace the source and plan a requirement-based case; review only justified exclusions. |
| All tests pass yet defect persists | Weak oracle, missing boundary, mock replaces real behavior | Introduce controlled negative case and require an exact contract check. |
| Coverage and test results disagree | Failing tests still ran code; gate separate from test assertions | Preserve both statuses and investigate actual failure. |
| Reports differ between machines | Different source, test selection, tool/runtime version or environment | Compare versions, scope, config, branch mode and collected cases before judging. |
| No report for child program | Parent only measured, child terminated before writing data | Review supported subprocess instrumentation and data collection; report limitation. |

Useful local diagnostic commands (run only inside your scratch root):

```bash
python -m coverage debug config
python -m coverage debug data
python -m pytest --collect-only -q test_fee.py
python -m pip check
```

These diagnostic commands assist investigation; do not assume they alone establish correctness. Review output before sharing because local paths, configuration and logs can reveal sensitive information. Avoid suppressing warnings, ignoring report errors or running broad environment dumps simply to make verification quiet.

## 11. AI-assisted coding and test-integrity review

A coding agent can write syntactically correct tests that exercise the application and still miss the contract. Treat its coverage claim as an unverified claim until you can reproduce it.

Use the following review workflow:

1. Freeze your independent requirement table and expected values before asking for code. Hold back at least one independently chosen boundary or failure case until the agent's changes are reviewed.
2. Review changes to application source, tests, config and CI together. Compare collected node IDs, test counts, skips/xfails and assertion content with the previous revision. Added tests must not conceal removed ones.
3. Identify suspicious patterns: calling functions with no assertions, asserting only types or truthiness, calculating expected output with the same production function, mocking the function being tested, swallowing exceptions, skipping failures, excluding hard-to-test code or narrowing source scope.
4. Recreate measurement in a clean scratch environment. Save counts and missing locations, not just the coverage percentage. Check independent held-out cases and the known threshold defect without changing tests.
5. Restore and rerun; explain every test and report without AI. Refuse to accept fabricated tool results, changed denominators without justification or a green CI status with suppressed failures.

Never give an agent real credentials or unrestricted access to production systems for this lesson. Review proposed installs, plugin code, shell commands and report contents. A virtual environment isolates dependencies; it is not a security sandbox for untrusted code.

## 12. Real engineering applications and scope boundaries

| Discipline | Where coverage helps | Evidence still needed |
|---|---|---|
| Software/backend | Identify missing validation and error-handling paths | Exact API behavior, authentication, persistence and real integration. |
| Data engineering | Locate skipped null, malformed, duplicate and rejection paths | Schema/data contracts, record-level invariants, rollback and replay tests. |
| DevOps/SRE | Find untested configuration errors and retry-exhaustion logic | Failure simulation, bounded timeouts, deployment/runtime evidence. |
| ML/MLOps | Measure executed Python preprocessing, feature validation and inference wrappers | Dataset quality, model evaluation, numerical tolerances, drift and hardware compatibility. |
| Generative AI/agents | Exercise refusal, fallback, budget exhaustion and tool-argument validation paths | Evaluation of generated outputs, tool permissions, real contract tests and safety assessments. |
| AI infrastructure | Exercise batching, routing and request-budget control logic | Load/performance evidence, device behavior and recovery tests. |

Python source coverage is not model accuracy, dataset coverage, prompt coverage, policy compliance, GPU-kernel coverage or security assurance. Coverage measurement is one input to broader verification. Module 17 owns secure programming, Module 18 owns reliability habits, Module 19 owns concurrency mechanics, Module 21 owns advanced profiling, and the rest of Module 20 owns mutation, fixtures, fuzzing, property-based tests, runtime matrices and CI design.

## 13. Independent practical exercises (no complete solutions supplied)

Complete these without copying generated implementations or asking AI for solutions. Each uses the isolated environment and same local tools as Section 5; make a fresh scratch subfolder for each exercise outside the official curriculum tree. Use no network or personal data; keep tests under 30 cases per exercise and do not introduce infinite loops or large allocations. Keep reference results separate from your own actual observations.

### Exercise 1 — Diagnose an unseen coverage gap (intermediate)

**Purpose:** translate requirements into tests and reconstruct coverage ratios. **Prerequisites:** Sections 2–5. **Problem:** implement a shipping weight rule `shipping_band(grams)` with the following contract: built-in integer weights 1–500 inclusive return `"light"`; 501–2000 inclusive return `"standard"`; larger positive integers return `"heavy"`; non-integers raise `TypeError`; zero or negative integers raise `ValueError`. No external effects. Do not use the production function to generate expected results.

**Tasks:** create `shipping_band.py`, `test_shipping_band.py` and a scoped `.coveragerc`. Begin with only a single valid case. Predict execution, measure line and branch coverage, then inspect missing locations and add independently calculated tests for all boundaries (0, 1, 500, 501, 2000, 2001) and representative invalid types. Record exact results and exception checks. Use `python -m coverage run --branch -m pytest -q test_shipping_band.py` and `python -m coverage report -m`; also generate JSON.

**Hints:** (1) partition the allowed domain before writing conditions; (2) compare neighboring boundary inputs; (3) map arrows to behavior rather than attempting to match the fee lab's counts.

**Deliverable and acceptance:** a test plan, implementation, independent test suite, baseline and improved JSON, hand calculations matching tool counts, one failing boundary assertion against a controlled wrong comparison followed by restoration. Every declared contract is checked, all missing locations are explained, and no exclusion is introduced merely to raise the score. Explain resource use and no external effects. If any test or command fails unexpectedly, preserve it, diagnose the first violated requirement and rerun. Remove only the scratch files after retaining evidence.

### Exercise 2 — Investigate a compound decision (intermediate to advanced)

**Purpose:** discover why branch coverage is weaker than complete condition/behavior coverage. **Prerequisites:** short-circuit Boolean logic (M03), Section 4. **Problem:** create a local pure function `may_export(authenticated, has_permission)` which returns true only when both arguments are built-in bools and both are true. Reject non-bool arguments using `TypeError`. No real authentication, tokens or data export operations are used.

**Tasks:** write the truth table before implementation. Start with only the two valid combinations `(True, True)` and `(False, True)` plus any type-rejection cases needed to exercise validation. Measure branch coverage. Determine whether `(True, False)` and `(False, False)` are verified; design meaningful tests for them even if branch coverage is already full. Explain which second-operand evaluations are skipped. Introduce one bounded logical defect in a scratch copy, record which independent tests detect it, then restore. Use the same coverage commands with source `may_export` (choose this module name) and test file `test_may_export.py`.

**Hints:** (1) trace left-to-right evaluation; (2) think about whether a false first operand makes the second irrelevant; (3) distinguish authorization outcomes from line transitions.

**Acceptance:** four independently justified valid combinations, at least two invalid type cases covering each argument, exact Boolean and exception assertions, baseline/improved report counts and a documented red/green negative control. Do not claim that the toy rule implements a real security system.

### Exercise 3 — Audit a coverage gate and suspicious changes (advanced)

**Purpose:** defend metric integrity and reproduce a quality-gate decision. **Prerequisites:** Sections 6–11. **Problem:** suppose a teammate reports 100% combined coverage, but their change removes an important negative test, excludes the rejection clause, and introduces a broad mock of the function under test. The requirement remains unchanged. Simulate these risks in a disposable copy of your own Exercise 1 (one change at a time; keep the original suite untouched).

**Tasks:** preserve the original source/config/test inventory and baseline. Examine each proposed change separately; predict how test behavior and denominator might change; measure what actually happens. Establish a local, justified combined coverage floor and an independent mandatory-behavior checklist; demonstrate a full-suite pass and a selected incomplete run or deliberately failing assertion blocking acceptance. Restore all changes and rerun. Request a held-out case from a reviewer, or record one from the contract before implementing; do not derive it from the measured code.

**Hints:** (1) compare raw counts and config diff first; (2) a numeric gate can pass while a requirement-level gate fails; (3) audit the real implementation instead of accepting mocked outcomes.

**Acceptance:** a short risk register, before/after coverage and test inventory, observed gate status, independent negative control, restored clean baseline and reasoned accept/block decision. Any attempted manipulation must remain isolated, documented and rejected from the final suite. No hosted CI is required. Remove the temporary copy after recording sanitized evidence.

## 14. Mini-project transfer — Requirement-to-coverage dossier

Apply the lesson to one previously implemented pure domain component from the stage-level `03-data-quality-and-transformation-pipeline`, `04-rule-based-risk-review-engine` or `06-reusable-python-validation-library`. If you have not completed any, use your independent shipping exercise. This is a small learning activity, not a new curriculum project or a replacement for [Module 20's integrated project](../Projects/01-regression-property-and-failure-test-suite.md).

Define the interface, at least four requirements including a rejection/failure, and the impact of violating each. Write an independent test plan, run tests and branch coverage, trace missing opportunities, add meaningful cases, and demonstrate that one deliberately introduced defect is detected by the unchanged suite. Document application scope, dependencies and unmeasured behavior. Restore the correct source and verify the gate. Deliver one local evidence dossier using the record below; keep it private and free of real customer records. Do not proceed to broader tooling until you can defend the results.

## 15. Knowledge assessment (answer before checking your notes)

1. Why is executing a function different from asserting its contract? Give a concrete example.
2. Why does Coverage.py count executable source locations instead of every physical line?
3. A report contains 40 eligible statements, 8 missing statements, 16 branch destinations, and 6 missing branches. Compute statement, branch-only and combined coverage.
4. Two modules have different denominators. How would you aggregate their results? Why not average the percentages?
5. Explain `7->9`, `BrPart` and the difference between a missing statement and a missing destination.
6. Why did Phase C have 100% line coverage but not 100% branch coverage?
7. How could a test suite with 100% branch coverage fail to detect a faulty Boolean expression or boundary value?
8. What happens to the coverage denominator when an unjustified clause is excluded? Why is that risky?
9. Why can failed tests still contribute coverage? What must a quality gate check besides coverage?
10. When would you use Coverage.py directly instead of pytest-cov? Why avoid nesting them?
11. How would you investigate an uncovered child process? What does the parent report not establish?
12. Which evidence would you require before accepting an AI-generated claim that a component is fully tested?
13. Explain why a coverage target should depend on risk and ownership. Provide a scenario where a high aggregate should still block a release.
14. State what coverage can and cannot establish about an ML inference service.

Do not advance on memorized definitions alone. Draw one control-flow diagram for an unfamiliar example and defend your test inputs, assertions and measurement scope aloud without AI assistance.

## 16. Evidence record, cleanup and mastery verification

Create your own local notes using the following record. This is a lesson-specific working record, not a replacement for the approved shared completion template.

```text
Lesson: 20.01 — Coverage
Date / OS / Python implementation and version:
Tool versions and dependency record:
Source revision or hash / config / measurement mode:
Measured source and process scope / exclusions:
Requirement IDs and independently calculated expected behavior:
Collected test IDs / passed / failed / skipped / xfailed:
Command, actual output and exit status per run:
Statement counts: covered / total / percentage:
Branch counts: covered / total / percentage (or not measured):
Combined counts and percentage (when branch mode is enabled):
Missing statements / transitions and interpretation:
Negative control: intended defect, expected failure, actual failure:
Restoration diff and clean rerun:
Gate policy and owner / pass and fail evidence:
Unmeasured scenarios, remaining risk and remediation:
AI assistance used, if any / independent explanation and holdout:
Self-assessment and reviewer disposition:
```

Retain only necessary sanitized reports and the source/test/config versions that generated them. Do not commit `.venv`, coverage databases, HTML artifacts, unrelated logs or secrets to the curriculum repository. After completing the experiments, restore all source and configuration changes; remove the temporary weak suite and disposable exclusion variants from any final submission. In your terminal, `unset PYTEST_DISABLE_PLUGIN_AUTOLOAD` (POSIX) or `Remove-Item Env:PYTEST_DISABLE_PLUGIN_AUTOLOAD` (PowerShell) if you set it for this lab, restoring any previous value if there was one. Deactivate the environment if you activated it; close the terminal. Delete only the known scratch workspace after retaining evidence, not your parent curriculum directory.

### 16.1 Completion gate for this lesson

| ID | Required evidence | Acceptance condition |
|---|---|---|
| CV01 | Concepts and numerical reasoning | Correct manual statement, branch-only and combined calculations and explanation of denominators. |
| CV02 | Guided baseline and improved reports | Reproduce and explain the measured pattern including missing lines and partial transition. If tool version changes counts, reconcile the difference rather than altering tests. |
| CV03 | Meaningful tests | Boundary, invalid-type and exception tests evaluate the independent contract; initial assertion retained. |
| CV04 | Negative control | Weak tests demonstrate the limitation, precise test detects the threshold defect, and original source is restored with passing tests. |
| CV05 | Configuration and integrity | Explain source scope and the exclusion experiment; no unjustified exclusions in final evidence. |
| CV06 | Quality gate | Show successful and deliberately unsuccessful local gate with real exit statuses. |
| CV07 | Independent exercise and transfer | Complete all three exercises and the dossier, including original test plan and independent or held-out verification. |
| CV08 | Evidence and explanation | Distinguish expected from observed, record versions and risks, defend decisions without AI and clean up scratch resources. |

Mark each criterion `PASS`, `NEEDS REWORK`, or `BLOCKED` based on actual evidence. If CV01–CV08 are not all satisfied, remediate the corresponding section before advancing. A tool or environment blocker is not a pass. Completing this lesson does not establish full module, stage or production readiness.

## 17. Summary and next topic

Coverage reveals where measured execution did and did not occur. Line coverage identifies missing statement locations, branch coverage exposes alternative source-line transitions, and Coverage.py's branch-mode headline combines both opportunity sets. None measures the adequacy of assertions or the completeness of all software behaviors. Improve tests from requirements and risk, measure honestly, challenge the suite with independently chosen defects, and preserve verifiable evidence.

**Next lesson:** [02-mutation-testing.md](02-mutation-testing.md). It builds on the manual negative-control experiment to investigate systematic test sensitivity. Do not start it until you have completed this lesson's independent mastery check and are ready to proceed.
