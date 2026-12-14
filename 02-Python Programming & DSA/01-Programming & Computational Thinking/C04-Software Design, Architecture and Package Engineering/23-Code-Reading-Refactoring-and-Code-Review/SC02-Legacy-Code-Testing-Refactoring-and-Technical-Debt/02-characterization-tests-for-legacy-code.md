# Characterization Tests for Legacy Code

> **Discipline:** 02-Python Programming & DSA/  
> **Stage:** 01-Programming & Computational Thinking/  
> **Category:** C04-Software Design, Architecture and Package Engineering/  
> **Module:** 23-Code-Reading-Refactoring-and-Code-Review/  
> **Subcategory:** SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/  
> **Lesson:** 02 — category position 64/77; module position 04/17  
> **Teaching baseline:** CPython 3.13; pytest 9.0.x for the guided lab; optional coverage.py 7.x. Application code uses only the standard library.  
> **Method:** Observe → classify → capture → verify sensitivity → preserve → change deliberately. Perform the independent work without AI.

## 1. Purpose, prerequisites and learning outcomes

Imagine joining an engineering team that maintains a nightly transaction-reporting job. The code has worked for years, but its original author has left. Users depend on its exact output. There are some tests, but they do not cover the paths you need to change. The code looks unnecessarily complicated. Should you immediately simplify it?

No. First establish what the system actually does. A change that looks like a cleanup may alter ordering, rounding, error handling or file contents in ways that downstream consumers depend on. Conversely, a behavior that has existed for years may be a genuine defect. Your job is to distinguish these cases using evidence, not to preserve everything blindly.

A characterization test captures **observable existing behavior** so that a future change that differs from that behavior becomes visible. It is a safety net for investigation and refactoring, not automatic proof of correctness.

By the end of this lesson you should be able to:

- Identify a stable public boundary and choose a risk-based set of representative inputs, including invalid and boundary cases.
- Reproduce current behavior, capture reviewed expected values and explain where the oracle came from.
- Distinguish observations, approved requirements, known defects, unknowns and unintended regressions.
- Write pytest characterization tests for values, exceptions, side effects, CLI output and exit status; isolate time, environment and file dependencies.
- Build and review a golden-master fixture; use semantic comparison or narrow normalization when appropriate.
- Demonstrate that a test passes on the original code, detects a deliberate behavior-changing mutation, and remains useful after a small structural change.
- Use a separate requirement-backed test for a known defect, and understand how strict expected failures are retired when a fix is approved.
- Prepare a traceable baseline and handoff for safe refactoring, with independent evidence, limitations and a protected test corpus.

### 1.1 Prerequisite diagnostic

| Prerequisite | Before advancing, can you…? | Remediation |
|---|---|---|
| Computer Fundamentals: terminal, filesystem, processes, Git | identify the current directory, interpreter and repository revision? | Repeat local terminal and Git exercises. |
| C01 Modules 01–05 | trace loops, functions, list mutation and assertions manually? | Predict a short accumulator function before running it. |
| C02 Modules 06–07 | distinguish exceptions, validation, stdout/stderr and exit status; read CSV and JSON? | Revisit boundary validation and CLI streams. |
| C04 Module 08 | locate source, tests and configuration and use the intended environment? | Revisit project layout and isolated environments. |
| C05 Module 09 | write a test with arrangement, action and assertion; run a negative test? | Revisit test design and systematic debugging. |
| C04 Module 16 | identify public contracts, side effects and dependency injection? | Review 16.03, 16.10 and 16.15. |
| C05 Module 17; C04 Module 22 | avoid untrusted execution and distinguish installed from source code? | Review secure execution and artifact identity. |
| 23.01, 23.06 and 23.11 | trace a call, locate the code revision and distinguish documented from observed behavior? | Repeat the previous investigation labs. |

The module prerequisites remain in force; this self-check is not a claim that you have completed them. Study the worked example, then perform the independent exercises. Allow about 4–6 hours for the core lesson and a separate practice session for the capstone. Time spent is not evidence of mastery.

### 1.2 Scope and progression

This lesson owns **behavioral baseline creation**. The next lesson (`03-refactoring-catalogue.md`) owns the detailed refactoring transformations; the next debt lesson owns prioritization. Module 09 owns basic test mechanics; Module 20 owns advanced testing, mutation systems and deeper test architecture. Module 21 owns profiling. Module 23.08–10 and the later AI-assisted coding discipline own comprehensive agent verification and independent defense. Here you reuse their foundations without requiring their advanced techniques.

## 2. What makes code legacy?

Legacy code is existing software that has to be maintained under real constraints. It need not be old, poorly written or written in an obsolete language. A new component with undocumented contracts and insufficient tests can present the same maintenance risk as a decades-old application. Conversely, mature code with good tests and well-understood interfaces may be easy to maintain.

| Term | Meaning | Example |
|---|---|---|
| Behavior | What can be observed at a chosen interface. | Return value, exception, file output, state change. |
| Intended requirement | Approved behavior the software is supposed to satisfy. | Negative purchase amounts must be rejected. |
| Characterization test | A test based on a reviewed observation of existing behavior. | Current code accepts an empty list and returns zero. |
| Behavioral baseline | Recorded observations and test artifacts associated with an exact revision and environment. | Test suite, fixture hashes, outputs, dependency versions. |
| Regression | A change that violates a relevant previously accepted behavior or requirement. | A report total changes after a rename. |
| Regression test | Test that protects against reappearance of a specific known defect or unwanted behavior. | Test that rejects negative purchase amounts after a fix. |
| Oracle | Basis for deciding whether an observed result is acceptable. | A verified fixture, approved rule, hand-calculated example. |
| Golden master | A reviewed reference output used for subsequent comparisons. | A fixed JSON report. |
| Snapshot | Stored representation of a result or state for comparison. | Serialized API response. |
| Fixture | Controlled input or environment setup used by tests. | Synthetic CSV or fixed clock. |
| Seam | A point where a collaborator or behavior can be substituted without rewriting the caller at that point. | Replace a module's clock function in a test. |
| Determinism | Same relevant inputs and controlled conditions yield the same observable result. | Fixed integer inputs and fixed clock. |

### 2.1 Characterization is a purpose, not a test level

A unit test can characterize a function, an integration test can characterize a database adapter, and a CLI test can characterize a complete program. The label describes why the test exists and how its expected behavior was established, not the framework used.

Consider `total([2, 3]) == 5`. If you derived 5 from an approved sum requirement, this is a specification-based test. If you first ran the legacy function and recorded 5 because callers currently receive that result, it is characterization. It can be both once the observation has been checked against the requirement. The same syntax does not imply identical evidence.

| Question | Characterization | Specification / defect regression |
|---|---|---|
| What is the source of expected behavior? | Reviewed observation at a pinned revision | Approved business rule, contract or verified defect fix |
| What does failure mean? | Something differs; investigate before classifying | A requirement or previously fixed defect may be violated |
| Can it record a known defect? | Yes, explicitly labeled and justified for a limited maintenance phase | Must express intended behavior instead |
| When should it change? | Only with a reviewed change in observation scope or behavior | When the requirement is intentionally changed |

### 2.2 Observable behavior versus implementation

```text
Consumer
  |
  v
Public boundary: function / CLI / library API
  |  inputs, outputs, errors, external effects
  v
Private implementation: loops, local names, helper calls
  |
  v
Dependencies: files, database, environment, clock, network
```

A refactor aims to improve internal structure while preserving relevant external behavior. If a test requires a local variable to be called `result`, renaming it would fail even though consumers see no difference. That is brittle. If a test checks the report's rows, error category and exit status, it is much closer to the consumer contract.

Not all internal behavior is irrelevant. An internal function can be a documented extension point. The number of external writes may be part of a contractual idempotency requirement. Memory limits or latency objectives may also matter. Determine scope with consumers and owners rather than assuming every implementation detail is either protected or disposable.

### 2.3 The epistemic distinction: observation is not endorsement

Suppose a legacy purchase discount accepts `-100` cents and returns `-85`. You observe this twice. The result is real, but it does not prove that negative purchases are allowed. A finance owner may distinguish purchase amounts from signed accounting entries. Record the observation, identify the appropriate contract owner and decide whether it is expected, a defect or unresolved.

Use explicit categories:

| Classification | Action |
|---|---|
| Observed and approved | Protect with a regular test. |
| Observed, not yet approved | Record with provenance and open question; avoid claiming it is a requirement. |
| Confirmed defect | Record discrepancy; optionally protect temporarily during a strictly behavior-preserving phase; add a separate failing desired-behavior test. |
| Unsafe behavior | Do not reproduce against real assets. Use a safe minimal fixture or static evidence; escalate and prioritize remediation. |
| New behavior | Obtain explicit approval; separate the change and update only the affected assertions. |

A test that records a defect may be useful while isolating a structural change, but it must not permanently lock in the defect. An issue reference, scope, owner, removal condition and review decision keep the distinction clear.

## 3. A systematic workflow

The six-step method is deliberately simple. You will use it on the guided repository, then on an unfamiliar codebase.

1. **Pin and inspect.** Identify the revision, interpreter, dependencies, entry point and relevant environment. Read code and docs before running anything. Use only reviewed, authorized code and synthetic inputs.
2. **Select a boundary and examples.** Choose one external flow. Predict the result and state which conditions affect it. Include high-impact branches and error paths.
3. **Observe.** Run the original version in a controlled environment. If helpful, start with an intentionally wrong assertion to expose the actual value. Inspect outputs and error paths, repeat to check stability, and record the actual results. Never turn an unexpected failure into an accepted expected value without review.
4. **Capture and classify.** Store independent literal expectations or reviewed fixtures. Compare against available requirements. Mark known defects separately; document unknowns and input coverage.
5. **Prove sensitivity.** Run the baseline, intentionally change one relevant behavior in a disposable copy, demonstrate that a test fails for the predicted reason, and restore the copy. This is a small manual mutation experiment, not a full mutation-testing campaign.
6. **Protect and hand off.** Save tests, fixtures, environment and observation notes at an identified baseline. Run the same tests before and after each small refactor. Review changes to tests and expected data independently. Intentional behavior changes need a separate decision and requirement-backed test.

```text
Original revision --> approved local observations --> reviewed oracle
        |                                              |
        +-------------- test suite --------------------+
                           |
               baseline passes / mutation fails
                           |
               candidate structural change
                           |
              same suite + protected holdouts
                           |
             equal? --> yes: evidence for scope
                |
                no: investigate mismatch
                    |-- test/environment defect
                    |-- unintended regression
                    `-- approved behavior change (separate)
```

### 3.1 Selecting representative cases

Do not attempt to test every possible input. Partition the input domain into groups with similar expected behavior, then sample normal cases, the transitions between groups and invalid cases. Prioritize according to change risk, downstream consumers, past incidents and the blast radius of incorrect behavior.

For a numeric function, consider zero, one, sign transitions, duplicates, upper limits, empty input, incompatible types and numeric precision. For CSV, consider headers, empty files, malformed cells, Unicode, duplicate rows, ordering and resource limits. For configuration, consider missing values, empty strings and explicit overrides. For external services, consider timeouts, failed responses and partial writes, without sending real requests.

A useful test-plan row contains case ID, input, setup, observation, intended requirement (or unknown), comparison policy, source revision and risk. The oracle should be independent from the code under test. Avoid `assert total(values) == total(values)` or copying the same faulty formula into the expected-value calculation. For a small case, hand-calculate the expected result. For a large report, inspect representative rows and totals before approving the stored fixture.

### 3.2 What to capture at each interface

| Boundary | Capture | Avoid |
|---|---|---|
| Pure function | return value/type, exceptions, input mutation | private variable names and duplicated algorithms |
| CLI | exit status, stdout, stderr, expected files, side effects | full tracebacks or machine-specific paths unless contractual |
| Library API | public signatures, documented errors, state transitions | private helpers and incidental call order |
| Data pipeline | schema, types, row counts, ordering policy, missing values, accepted/rejected rows, sink effects | relying on one checksum alone |
| External adapter | request/response contract, timeout handling, retry/idempotency effects | real credentialed services in unit tests |

Check state before and after. A function can return the expected sum while sorting or deleting elements from the input list; a test of the return alone misses that regression. Similarly, a failed file conversion can leave a partial file even if the error message is correct. The relevant side effects depend on the interface contract.

## 4. Beginner example: from observation to an assertion

The guided lab below uses a small legacy reporting application. All files are original educational fixtures, not real business software. Amounts are integer cents to avoid teaching currency calculations with binary floating point. The example has a deliberately documented defect in purchase validation.

First consider this portion of the original implementation (the complete file appears in Section 6):

```python
# excerpt: legacy.py

def total(values):
    result = 0
    for value in values:
        result = result + value
    return result
```

Trace `[2, 3]`: result starts at 0, becomes 2, then 5. Empty input returns 0; a string in a list can cause `TypeError`. The implementation does not modify a list of integers. This is not a promise that every Python object behaves sensibly under addition. The teaching domain is lists of integer cents, including signed accounting adjustments. No validation contract for arbitrary objects is implied.

After creating `legacy.py` in Section 6, run:

```text
python -c "from legacy import total; print(total([2, 3])); print(total([]))"
```

Expected output:

```text
5
0
```

A first characterization test might intentionally assert 999, observe an assertion failure, then use 5 after checking the calculation. That initial red test is only a discovery aid; do not commit an obviously false assertion as a valid test. A good final assertion is precise: `assert total([2, 3]) == 5`. A separate nonmutation check compares a copy of the original input. `pytest.raises(TypeError)` captures an error category without pinning the interpreter-specific wording.

### 4.1 When types and precision matter

For integer cents, exact equality is appropriate. With floats, `pytest.approx` can compare within a tolerance justified by the domain (not just chosen to make tests pass). A deliberately broad tolerance may hide a real regression. For financial calculations, use integer minor units or a defined `Decimal` policy; changing rounding rules is a behavior change. In Python 3.13, even replacing a loop with a built-in summation can change results for types outside your tested domain. Do not generalize parity from a few integer tests.

## 5. Intermediate mechanisms: isolation, snapshots and test oracles

### 5.1 Isolation and deterministic execution

Tests should avoid depending on each other. A test that changes a global configuration and leaves it changed may make the next test fail depending on execution order. Files should be unique to the test; a test should not assume a preexisting user directory or an active database.

| Dependency | Typical control | Important limitation |
|---|---|---|
| Filesystem | pytest `tmp_path`, synthetic inputs | Temporary files do not sandbox arbitrary code. |
| Time | Pass a clock or patch the clock lookup | A fixed clock does not test all timezone/DST cases. |
| Environment | `monkeypatch.setenv` / `delenv` | Only patch relevant keys; do not expose credentials. |
| Randomness | Inject a seeded `random.Random` instance | A seed does not guarantee every library/version or hardware gives identical results. |
| Network | Explicit fake client, offline replay, local authorized fixture | A fake does not establish real protocol integration or safety. |
| Database | Isolated test DB or in-memory SQLite where compatible | SQLite is not identical to a production database. |
| Module-level state | Fresh process or explicit reset of test-owned state | Reloading is not complete isolation; existing references can survive. |

When patching, replace the name where the code looks it up. If `legacy.report()` calls `legacy.utc_stamp()`, patch `legacy.utc_stamp`, not a random clock module. If it imported a collaborator using `from provider import fetch`, patching `provider.fetch` after import may not affect the already-bound name in `legacy`. Avoid patches that replace the computation you are trying to characterize. A test of the total that mocks the total is circular evidence.

Dependency injection, a narrow wrapper, or a test-only patch can create a seam. Prefer the existing seam first. If no safe seam exists, use an outside-in subprocess baseline or introduce the smallest separately reviewed seam with whatever behavior protection is already available. Do not first rewrite the code and then call the resulting behavior the original baseline.

### 5.2 Golden masters, snapshots and approval

When a report is large, storing every expected field in dozens of assertions may be impractical. A reviewed file provides a reference for comparison. You can compare exact bytes (format and ordering contractual), parsed objects (semantic comparison), or specific fields/invariants. Choose based on the consumers' needs.

```text
Known input + pinned baseline + controlled environment
                       |
                       v
                 candidate output
                       |
                  inspect/review
                       |
                 approved fixture (read-only during tests)
                       |
New output ------------+----> comparison --> mismatch report
```

Generating a fixture is **not** the same as approving it. Keep generation separate from tests. A failing test must never automatically overwrite its golden file. Review the original input, validate the schema and important values by independent arithmetic or requirements, inspect the diff, then explicitly approve the fixture. A golden file may contain an old defect; annotate that and do not represent it as validated business truth.

For JSON, parsed equality ignores object key ordering and whitespace but preserves list order. Beware Python equality such as `True == 1`, so add explicit type checks when numeric/boolean distinctions are contractual. Comparing exact JSON text may be appropriate if a downstream consumer requires byte stability. For CSV, compare headers, row order if relevant, types after parsing, and the required dialect; line endings and encoding can matter. For binary columnar formats, compare schema and semantic rows unless bytes are guaranteed stable.

### 5.3 Volatile fields

Suppose a report includes a timestamp. Requiring the precise time from yesterday makes the test fail every day. Options:

- Freeze the time via an explicit clock seam; compare the complete resulting object.
- When running the full CLI with a real clock, validate the timestamp format and timezone, then mask only that field for parity comparison. This does not prove that the timestamp is fresh; add a separate freshness requirement test if necessary.
- Avoid stripping entire nested objects, arbitrary fields, all numbers or all error messages. You may erase the very regression you are supposed to catch.

Sort only if order is explicitly irrelevant. Never normalize duplicate rows away unless duplicate equivalence is approved. Tolerances require a domain reason. Do not snapshot secrets, tokens, real personal data, or production identifiers; prefer synthetic data. Anonymization requires authorization and review; masking one identifier does not establish privacy.

### 5.4 Complexity and cost of testing

For `n` integers, the accumulator visits every element once and uses a constant number of auxiliary variables (ignoring integer bit-width growth). A report with `n` rows stores `O(n)` output; parsed snapshot comparison costs at least linear time in the size of the material examined. Duplicating a large report in memory may be expensive; chunked comparisons, checksums plus schema/row validations or sampling may help. Sampling is a trade-off, not a proof of whole-dataset equality. A bounded fixture suite runs quickly and makes frequent verification practical. Performance regression benchmarks require a controlled environment and a separate tolerance/measurement plan, not one noisy wall-clock assertion.

## 6. Guided practical lab — legacy purchase report

**Difficulty:** Beginner → intermediate. **Objective:** Characterize a public arithmetic interface and a CSV-to-JSON CLI before changing it. Use a known bug to distinguish observation from specification. Demonstrate a deliberate test failure, safe structural change and separate approved behavior change.

**Prerequisites:** Section 1 diagnostic, pytest basics, basic CSV/JSON and subprocess awareness. **Tools:** Python 3.13, pytest 9.0.x, Git for optional local evidence commits; coverage.py 7.x optional. No network, build, package publishing, services or external account is required. Use an existing approved development environment with pytest installed. If it is missing, obtain the version through your established approved dependency workflow from Module 08; do not install random packages or run unknown setup scripts. `venv` isolates dependencies, not hostile code. No system-wide modification is necessary.

**Problem and requirements:** An inherited report reads a CSV with exactly the header `amount,tier` and integer amounts; unknown tiers are treated as undiscounted in the observed implementation. Gold tier receives 15% off via floor integer arithmetic (for this fixture the expected positive values are independently calculated). Signed amounts are allowed in `total` (accounting context). The *fictional approved purchase requirement* REQ-NEG-01 is different: `discount` must reject negative purchase amounts with `ValueError`. The original program violates this requirement. The current lab uses only synthetic inputs. A later bug-fix demonstration models an explicitly approved change; it is not authorization to edit your real codebase.

Other behavior to investigate: row order retained, count and net total, environment-configured label, UTC timestamp, successful exit 0 with JSON stdout, handled input errors exit 2 with stderr and no stdout. The script reads its input, never writes it. These are candidate observed contracts to validate with the original. Unexpected behaviors outside tested inputs must be recorded, not silently promised. No dependency/network I/O is involved beyond local files and subprocess launch.

### 6.1 Create a disposable working folder

Use a new, empty local folder outside the curriculum tree, e.g. `characterization-lab`. Create the directories using your editor or ordinary filesystem commands. Do not create extra permanent lesson folders or modify the supplied roadmap. From the folder root, create exactly the following practice files; all content is embedded here.

```text
characterization-lab/
├── legacy.py
├── pytest.ini
└── tests/
    ├── fixtures/
    │   ├── orders.csv
    │   └── report.json
    ├── test_characterization.py
    └── test_requirements.py
```

This is a temporary flat layout so that `python -m pytest` from the root can import `legacy`. It is not a recommendation to replace a real package's src layout. Confirm your working directory and tool versions:

```text
python --version
python -m pytest --version
python -c "import sys; print(sys.executable)"
git --version
```

Use `python` from your selected environment on Linux/macOS/Windows; if your shell uses `python3`, substitute that consistently. PowerShell and POSIX shell syntax differ for redirection and environment setup. The Python and pytest commands below use no shell-specific chaining. Use your editor to create files. Avoid running tests from an unrelated real repository; test discovery executes Python imports.

### 6.2 Original application — `legacy.py`

```python
# file: legacy.py
import csv
import json
import os
import sys
from datetime import datetime, timezone
from pathlib import Path


def total(values):
    result = 0
    for value in values:
        result = result + value
    return result


def discount(amount, tier):
    if tier == "gold":
        return amount * 85 // 100
    return amount


def utc_stamp():
    return datetime.now(timezone.utc).isoformat()


def report(path):
    rows = []
    with Path(path).open(encoding="utf-8", newline="") as handle:
        reader = csv.DictReader(handle)
        if reader.fieldnames != ["amount", "tier"]:
            raise ValueError("invalid header")
        for row in reader:
            if None in row or row["amount"] is None or row["tier"] is None:
                raise ValueError("invalid row")
            amount = int(row["amount"])
            rows.append({"tier": row["tier"], "net": discount(amount, row["tier"])})
    return {
        "label": os.getenv("REPORT_LABEL", "legacy"),
        "generated_at": utc_stamp(),
        "count": len(rows),
        "total": total([row["net"] for row in rows]),
        "rows": rows,
    }


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if len(args) != 1:
        print("usage: legacy.py CSV_PATH", file=sys.stderr)
        return 2
    try:
        result = report(args[0])
    except (OSError, ValueError) as exc:
        print(f"report error: {exc}", file=sys.stderr)
        return 2
    print(json.dumps(result, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Read it before executing. Identify the absence of negative validation; do not fix it yet. The `main` guard prevents running CLI parsing during a normal import. The CLI captures expected input errors but does not claim comprehensive validation of arbitrary CSV files or all encodings and numeric types. No external configuration except `REPORT_LABEL` is read by application code.

**Component relationships:**

```text
main(args) --> report(path) --> csv.DictReader --> local synthetic CSV
                   |-------> discount(amount, tier)
                   |-------> total(net values)
                   |-------> utc_stamp() --> datetime
                   `-------> os.getenv("REPORT_LABEL")
main --> JSON stdout + exit 0, or diagnostic stderr + exit 2
```

There is no need to introduce classes, a mock framework, or a dependency injection container. The small clock function is an existing seam. The direct API gives fast targeted tests; the process boundary confirms CLI wiring and output behavior.

### 6.3 Inputs and baseline observation

Create `tests/fixtures/orders.csv` (UTF-8):

```csv
amount,tier
1000,gold
200,standard
0,gold
99,unknown
```

Predict net amounts before execution: 850, 200, 0 and 99. Count 4, total 1149. The row order follows the input. The unknown tier behavior is observed, not declared an approved business requirement. Verify the active label and timestamp separately.

```text
python legacy.py tests/fixtures/orders.csv
python -c "from legacy import discount; print(discount(-100, 'gold'))"
python legacy.py
```

Expected: first command prints a JSON object with the values above and a varying UTC timestamp; label is `legacy` unless `REPORT_LABEL` is set. Second prints `-85` (known defect). Third prints usage to stderr and exits 2. Check the exit status immediately (`echo $?` on POSIX, `$LASTEXITCODE` on PowerShell) rather than after another command. Error messages for missing files may vary by operating system; test a stable error prefix and exit status rather than the whole machine-specific path.

Capture a reference with a fixed clock and explicit environment label. For discovery only, the following command prints a candidate to the terminal; review it before storing it. It changes the module's clock binding only in this short-lived trusted process.

```text
python -c "import legacy, json, os; os.environ['REPORT_LABEL']='lab'; legacy.utc_stamp=lambda: '2026-01-01T00:00:00+00:00'; print(json.dumps(legacy.report('tests/fixtures/orders.csv'), indent=2))"
```

Create `tests/fixtures/report.json` only after reviewing the candidate. The reviewed teaching fixture is:

```json
{
  "label": "lab",
  "generated_at": "2026-01-01T00:00:00+00:00",
  "count": 4,
  "total": 1149,
  "rows": [
    {"tier": "gold", "net": 850},
    {"tier": "standard", "net": 200},
    {"tier": "gold", "net": 0},
    {"tier": "unknown", "net": 99}
  ]
}
```

The timestamp in this golden file is artificial and selected for repeatability. It is not a claim about the time at which the source code was run. Review schema, field types, amounts and row order. Record any discrepancy; do not update the fixture to match a candidate you have not investigated.

### 6.4 Register the marker — `pytest.ini`

```ini
[pytest]
testpaths = tests
addopts = --strict-markers
markers =
    characterization: reviewed observed behavior at the baseline revision
    requirement: approved intended behavior independent of the baseline
```

Markers classify tests; they do not themselves change behavior. `--strict-markers` makes misspelled/unknown marks errors rather than quietly allowing mistakes. `-m characterization` selects baseline tests, `-m requirement` selects requirement tests, and the full suite runs both. Do not routinely select only the tests you expect to pass.

### 6.5 Create the baseline tests — `tests/test_characterization.py`

```python
# file: tests/test_characterization.py
import json
import subprocess
import sys
from datetime import datetime, timedelta
from pathlib import Path

import pytest

import legacy

pytestmark = pytest.mark.characterization
FIXTURES = Path(__file__).parent / "fixtures"
SCRIPT = Path(__file__).resolve().parents[1] / "legacy.py"
FIXED_STAMP = "2026-01-01T00:00:00+00:00"


@pytest.mark.parametrize(
    ("values", "expected"),
    [([], 0), ([2, 3], 5), ([0], 0), ([-2, 3], 1), ([4, 4], 8)],
    ids=["empty", "normal", "zero", "signed", "duplicate"],
)
def test_total_current_behavior(values, expected):
    before = values.copy()
    actual = legacy.total(values)
    assert type(actual) is int
    assert actual == expected
    assert values == before


def test_total_invalid_type():
    with pytest.raises(TypeError):
        legacy.total([2, "3"])


@pytest.mark.parametrize(
    ("amount", "tier", "expected"),
    [(1000, "gold", 850), (101, "gold", 85), (0, "gold", 0),
     (100, "standard", 100), (99, "unknown", 99), (100, "GOLD", 100)],
    ids=["gold", "floor", "zero", "standard", "unknown", "case-sensitive"],
)
def test_discount_current_behavior(amount, tier, expected):
    actual = legacy.discount(amount, tier)
    assert type(actual) is int
    assert actual == expected


def test_known_defect_observation_NEG_01():
    # Temporary observation only: REQ-NEG-01 requires rejection instead.
    # Remove/replace this assertion in the explicitly approved bug-fix change.
    assert legacy.discount(-100, "gold") == -85


def read_golden():
    return json.loads((FIXTURES / "report.json").read_text(encoding="utf-8"))


def assert_report_types(payload):
    assert type(payload["count"]) is int
    assert type(payload["total"]) is int
    assert type(payload["label"]) is str
    assert type(payload["generated_at"]) is str
    assert type(payload["rows"]) is list
    for row in payload["rows"]:
        assert type(row["net"]) is int
        assert type(row["tier"]) is str


def test_report_golden(tmp_path, monkeypatch):
    raw = (FIXTURES / "orders.csv").read_bytes()
    source = tmp_path / "orders.csv"
    source.write_bytes(raw)
    monkeypatch.setenv("REPORT_LABEL", "lab")
    monkeypatch.setattr(legacy, "utc_stamp", lambda: FIXED_STAMP)
    actual = legacy.report(source)
    assert_report_types(actual)
    assert actual == read_golden()
    assert source.read_bytes() == raw


def test_empty_report_and_default_label(tmp_path, monkeypatch):
    source = tmp_path / "empty.csv"
    source.write_text("amount,tier\n", encoding="utf-8")
    monkeypatch.delenv("REPORT_LABEL", raising=False)
    monkeypatch.setattr(legacy, "utc_stamp", lambda: FIXED_STAMP)
    assert legacy.report(source) == {
        "label": "legacy", "generated_at": FIXED_STAMP,
        "count": 0, "total": 0, "rows": [],
    }


@pytest.mark.parametrize(
    "contents",
    ["price,tier\n100,gold\n", "amount,tier\noops,gold\n",
     "amount,tier\n100\n", "amount,tier\n100,gold,extra\n"],
    ids=["bad-header", "bad-number", "missing-cell", "extra-cell"],
)
def test_report_rejects_malformed_csv(tmp_path, contents):
    source = tmp_path / "bad.csv"
    source.write_text(contents, encoding="utf-8")
    with pytest.raises(ValueError):
        legacy.report(source)


def run_cli(args, cwd):
    return subprocess.run(
        [sys.executable, str(SCRIPT), *map(str, args)],
        cwd=cwd, capture_output=True, text=True, encoding="utf-8",
        timeout=5, check=False,
    )


def test_cli_report(tmp_path, monkeypatch):
    source = tmp_path / "orders.csv"
    raw = (FIXTURES / "orders.csv").read_bytes()
    source.write_bytes(raw)
    monkeypatch.setenv("REPORT_LABEL", "lab")
    result = run_cli([source], tmp_path)
    assert result.returncode == 0
    assert result.stderr == ""
    payload = json.loads(result.stdout)
    assert_report_types(payload)
    stamp = datetime.fromisoformat(payload["generated_at"])
    assert stamp.utcoffset() == timedelta(0)
    # Only mask this validated volatile field; leave all other fields intact.
    normalized = {**payload, "generated_at": FIXED_STAMP}
    assert normalized == read_golden()
    assert source.read_bytes() == raw


@pytest.mark.parametrize("kind", ["usage", "missing-file", "invalid-number"])
def test_cli_failure(tmp_path, kind):
    source = tmp_path / "input.csv"
    if kind == "usage":
        args, prefix = [], "usage:"
    elif kind == "missing-file":
        args, prefix = [source], "report error:"
    else:
        source.write_text("amount,tier\nnope,gold\n", encoding="utf-8")
        args, prefix = [source], "report error:"
    result = run_cli(args, tmp_path)
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.startswith(prefix)
    if kind == "invalid-number":
        assert source.read_text(encoding="utf-8") == "amount,tier\nnope,gold\n"
```

**Walkthrough:** The parametrization decorator creates distinct collected cases with stable names. `tmp_path` gives each test a test-owned directory. `monkeypatch` restores the environment and module binding after the requesting test; the subprocess sees the environment label but starts with a fresh Python module, so the in-process clock patch is not transferred. The CLI test validates the real timestamp's parseability and UTC offset, then masks exactly that field before comparing. The source input bytes are checked after processing. The subprocess uses the same interpreter as pytest, an explicit trusted script path, an argument list instead of shell evaluation, a timeout and a test-owned working directory. A timeout becomes a test failure, not an accepted expected result. The small fixture bounds output size; `capture_output` itself is not an arbitrary-output resource limit.

The tests intentionally use public outputs rather than requiring calls to a private helper in a specific order. The direct test checks exact numeric types because Python equality can otherwise conflate booleans and integers. The golden test does not derive expected data by calling `report` inside the assertion. The baseline includes both a positive and negative path; it also labels the known defect instead of hiding it.

### 6.6 Separate desired behavior — `tests/test_requirements.py`

```python
# file: tests/test_requirements.py
import pytest

import legacy

pytestmark = pytest.mark.requirement


@pytest.mark.xfail(
    strict=True,
    raises=AssertionError,
    reason="REQ-NEG-01: legacy purchase discount accepts a negative amount",
)
def test_purchase_rejects_negative_amount():
    rejected = False
    try:
        legacy.discount(-100, "gold")
    except ValueError:
        rejected = True
    assert rejected, "purchase amount must be rejected"
```

Here the expected failure is the intended requirement, not the old output. `strict=True` makes an unexpected pass fail the suite, so a newly fixed behavior cannot silently remain classified as a known failure. `raises=AssertionError` narrows the expected failure category; it does not prove that every assertion failure has the right cause. Inspect the failure reason. An unrelated `TypeError` is not the expected defect. In ordinary tests, prefer `with pytest.raises(ValueError)`; this explicit flag form makes the intended failing assertion clear for the expected-failure demonstration.

**Defect register entry (fictional):** REQ-NEG-01; observed `discount(-100, "gold") == -85`; intended `ValueError`; owner = simulated purchase rule owner; risk = invalid negative purchases; baseline assertion retained only during the structural-change experiment; remove it when the approved fix lands. The signed accounting total remains valid and must not be changed by this fix. No real ticket or owner has been created.

### 6.7 Run and inspect the baseline

From the root:

```text
python -m pytest --collect-only -q
python -m pytest -q -m characterization
python -m pytest -q -m requirement -rxX
python -m pytest -q -rxX
```

Expected collection: 24 items (23 characterization, one requirement). Expected full run: 23 passed, one xfailed; no unexplained skip or failure. `-q` makes output concise; `-rxX` includes expected-failure and unexpected-pass details. Inspect IDs and reasons; a green exit with xfails is not proof that all requirements hold. `pytest` exit 0 can include accounted-for expected failures/skips; exit 1 signals test failures, 2 interruption (also commonly seen on collection failure), 3 internal error, 4 usage error, and 5 no tests collected in this baseline. Read output and confirm collected count; never convert every nonzero status into a behavioral regression.

Re-run the full suite at least twice. Verify the fixture has not changed. If the baseline unexpectedly fails, inspect the environment, input bytes, test collection and actual code version. Do not adjust the expectations just to pass.

**Optional local Git evidence:** in the disposable folder only, verify that it is not within another repository (`git rev-parse --show-toplevel` should fail if no enclosing repository exists). If appropriate initialize with `git init`, stage the exact files listed in 6.1, review the staged diff and commit with a locally configured identity. Do not set global identity or push. For example, after initialization and staging:

```text
git status --short
git add legacy.py pytest.ini tests/test_characterization.py tests/test_requirements.py tests/fixtures/orders.csv tests/fixtures/report.json
git diff --cached
git commit -m "Characterize legacy purchase report behavior"
git rev-parse HEAD
```

If a Git identity is unavailable, record file digests and the baseline results instead. Git is useful for evidence, but not required to execute the tests. Never commit pytest caches, local environments, credentials or customer fixtures.

### 6.8 Prove that the suite detects a regression

Work on a disposable copy of the lab, with the same fixture and tests. Exclude generated `__pycache__` and `.pytest_cache` directories when copying. For rapid same-size source edits, stale timestamp-based bytecode can otherwise obscure which revision ran. Use fresh cache-free copies or disable bytecode writes from the start of the experiment (set `PYTHONDONTWRITEBYTECODE=1` in the lab shell; this does not prevent reading existing caches). Change only the gold return expression in `discount` from `amount * 85 // 100` to `amount * 90 // 100`. This is a deliberate behavior mutation, not a refactor. Predict which tests fail. Run:

```text
python -m pytest -q tests/test_characterization.py -k 'discount or golden or cli_report'
```

The gold example for 1000 cents returns 900 instead of 850; the floor example for 101 cents changes; the report and CLI snapshots differ. The zero and non-gold cases can still pass. This is useful: a test suite should distinguish affected from unaffected behavior. The observation test for the known negative defect is not selected by this particular filter (its test name does not contain `discount`); the full suite would also detect that difference.

Restore the original expression in the disposable copy (or make a new cache-free copy of the pinned original), and run the complete suite again. If using the edited copy, remove only its generated bytecode caches before retesting. Verify the original file and fixture contents match their baseline. A test failure due to syntax error or missing imports would not establish that the intended numerical assertion detects a regression. Inspect the actual failing assertion. Preserve the negative-run evidence rather than suppressing it.

### 6.9 One small behavior-preserving step

Return to a clean baseline copy. In `total`, rename only its local accumulator `result` to `running_total` at all three occurrences. Do not modify tests, inputs, external interface or functionality. Run the full suite again and inspect the source diff. All 23 characterization tests and the known expected failure should retain their outcomes. This demonstrates tested behavior preservation for the selected scope, not proof for all possible inputs and platforms. The next lesson explores larger transformations.

### 6.10 Separate requirement-backed fix (guided contrast)

Only after capturing the original baseline, simulate approval of REQ-NEG-01 in another clean copy (or separate local commit). Add this guard at the beginning of `discount`, before the tier condition:

```python
# insert at the beginning of discount(amount, tier)
    if amount < 0:
        raise ValueError("purchase amount must be nonnegative")
```

The desired behavior is now different. Run the unchanged baseline and requirement tests first: the old defect-observation test fails, and the strict xfail becomes XPASS(strict), failing the suite. This is exactly the signal that an approved behavior change requires a review of the affected expectations.

Replace only `test_known_defect_observation_NEG_01` with a requirement regression test in `test_requirements.py`: remove the old observation from the characterization file, remove the xfail decorator and old requirement function, and use the following instead. Preserve historical evidence in the original baseline copy or commit, not in a misleading current test.

```python
# replacement: test_requirements.py
import pytest

import legacy

pytestmark = pytest.mark.requirement


@pytest.mark.parametrize("tier", ["gold", "standard", "unknown"])
def test_purchase_rejects_negative_amount(tier):
    with pytest.raises(ValueError, match="purchase amount must be nonnegative"):
        legacy.discount(-100, tier)


def test_report_rejects_negative_purchase(tmp_path):
    source = tmp_path / "negative.csv"
    source.write_text("amount,tier\n-100,gold\n", encoding="utf-8")
    # Direct report boundary: no output object should be produced.
    with pytest.raises(ValueError, match="purchase amount must be nonnegative"):
        legacy.report(source)
```

The last test exercises the report boundary rather than the CLI itself. As an independent extension, add a subprocess test confirming exit 2, empty stdout and the diagnostic prefix. No golden file change is needed because the existing golden input contains only nonnegative purchases. The signed `total` case remains passing. Expect 26 passing tests after the stated replacement (22 characterization and four requirement cases). A bug fix deliberately changes behavior; do not call it behavior-preserving refactoring.

### 6.11 Optional branch coverage exploration

If coverage.py is installed in the approved environment, use the *original* baseline from 6.7:

```text
python -m coverage --version
python -m coverage run --branch --source=legacy -m pytest -q
python -m coverage report -m
```

`--branch` asks for branch information in addition to executed statements; `--source=legacy` focuses on application code, and `-m pytest` runs pytest as a module. `report -m` lists missing lines/branches. Child-process coverage is not automatically implied by this simple command; the CLI subprocess may execute lines not recorded by the parent process. For deeper coverage work use Module 20's supported configuration. Do not misinterpret missing subprocess lines as definitive evidence that a branch was not exercised. Coverage reports where execution occurred, not whether assertions were meaningful. A one-line no-op test can execute a branch without checking it. The deliberate mutation experiment is complementary evidence of test sensitivity.

### 6.12 Lab acceptance and cleanup

Preserve baseline revision/digests, test collection, original results, known-defect classification, mutation diff and failure output, restored run, structural-change diff, and separate bug-fix result. Keep snapshots read-only during tests; compare their hashes before and after. The baseline and structural candidate must have identical selected behavior; the intentional bug fix must have a separate requirement test and explicit changes limited to that contract. No unexpected failures, unreviewed expectations or real data. On completion, leave the original copy intact for later exercises. Close test processes and remove only the temporary folders you created after saving evidence, using your file manager or a carefully verified local cleanup. `tmp_path` directories may be retained by pytest according to its policy; they are not permanent curriculum files. Do not delete arbitrary directories or use destructive Git commands to recover.

## 7. Advanced characterization strategies

### 7.1 Differential, property-based and invariant tests

A differential test runs two implementations on the same input and compares their results. This is particularly useful while an old implementation is still available. Keep the baseline independent and pinned; importing a renamed copy that accidentally refers to the new implementation defeats the comparison. If either changes external state, run them against separately initialized equivalent state. Do not run a payment operation twice merely to compare two responses.

For a pure function, a bounded corpus can be enough to start:

```python
# file: parity_example.py (optional scratch script)
from itertools import product


def previous(values):
    result = 0
    for value in values:
        result = result + value
    return result


def candidate(values):
    return sum(values)


def main():
    cases = 0
    for length in range(4):
        for items in product((-2, 0, 3), repeat=length):
            left, right = list(items), list(items)
            expected = previous(left)
            actual = candidate(right)
            assert type(actual) is type(expected)
            assert actual == expected, (items, expected, actual)
            assert left == right == list(items)
            cases += 1
    print(f"{cases} integer-list parity cases passed")


if __name__ == "__main__":
    main()
```

Run `python parity_example.py` in the disposable folder. Expected: `40 integer-list parity cases passed` (1 + 3 + 9 + 27). The test space is explicitly limited to length 0–3 and values -2, 0 and 3. It cannot prove equality for arbitrary inputs or guarantee that `sum` is a drop-in replacement for every possible legacy accumulator. The old implementation is an oracle for parity, not for domain correctness. A shared bug can pass both sides.

Complement parity with a specification-based invariant where justified, such as concatenation additivity for integer sums or preservation of row count for a no-filter transform. A property test generates many inputs and checks an invariant; a differential test compares implementations. They may be combined. Libraries such as Hypothesis offer generators and failing-example reduction; use the approved dependency workflow if you later choose one. You can already learn the reasoning with a finite deterministic corpus. Record input domain, seed or explicit cases, versions and counterexamples; do not claim exhaustive verification beyond the stated finite space. Keep both success and exceptions in the observation record: compare stable exception categories and required side effects, not incidental tracebacks.

### 7.2 A safe comparison for a known behavioral difference

Suppose the old purchase function accepts negative amounts and the approved candidate rejects them. A differential test over negative amounts should find a mismatch, not declare the fix incorrect. Partition parity cases into behavior to preserve and explicitly approved changed cases. Keep the old observation in the historical baseline; add requirement tests for the new domain. Any other mismatch is an investigation item until classified. This avoids both blanket acceptance of differences and blanket preservation of known defects.

### 7.3 Handling difficult legacy dependencies

| Situation | First investigation | Candidate characterization seam |
|---|---|---|
| Function reads an implicit path | Locate path construction and file ownership | Test-owned working directory or explicit path parameter |
| Global mutable cache | Find initialization and lifetime | Fresh interpreter, or narrowly controlled test-owned cache reset |
| Imports trigger expensive actions | Read top-level code before any import | Authorized isolated subprocess with local fixtures; do not import untrusted modules |
| Hard-coded HTTP client | Identify call site, response and exception contract | Approved fake or recorded synthetic response; no live request |
| Transaction writes to database | Identify commit/rollback and schema | Dedicated test database or appropriate test adapter; prove cleanup |
| Timestamp/order varies | Decide which aspects consumers require | Inject clock, verify relevant ordering, narrowly normalize permitted fields |
| Long I/O-heavy function | Map external inputs and outputs first | Characterize at CLI/API, then create a small separately reviewed seam |

If the existing code is untestable at a fine-grained boundary, do not start by extracting dozens of methods. First protect an external flow with a bounded representative case. You can later introduce a wrapper or pass a dependency explicitly, verify external behavior and then characterize the newly isolated component. A sprout function/class introduces new behavior in a separate tested unit; if it changes behavior, treat it as a feature change, not a pure refactor. Scratch experiments to understand an implementation belong in a disposable copy. Never discard uncommitted work in a shared repository.

### 7.4 Flakiness, nondeterminism and failure triage

A test is flaky when repeated runs under ostensibly equivalent conditions sometimes pass and sometimes fail. Not every variation means a defect: nondeterministic order may be allowed, for example. Investigate instead of rerunning until green. Record the failing input, execution order, random seed, environment, time and versions. Reproduce separately and together with other tests. Look for shared state, unclosed handles, race conditions, network dependency, floating point, wall-clock assumptions or resource contention. If you intentionally allow variation, test a justified invariant or tolerance. Do not replace a flaky assertion with an always-passing one, blindly sleep, or mark it xfail without an issue and diagnosis.

A characterization failure after a change can mean one of several things:

| Symptom | Investigation | Appropriate action |
|---|---|---|
| Fails before code is edited | Wrong baseline, environment, stale fixture, or flaky test | Reproduce and identify cause before refactoring |
| Gold total changed after internal rename | Code diff, input and actual assertion | Treat as candidate regression; inspect or revert the specific local change |
| Fixture changes on every run | Volatile fields or hidden state | Control or validate the narrow volatility, not the entire output |
| Expected failure now passes | Intentional repair, unintended change, or unreliable test | Inspect XPASS, review requirement and remove obsolete marker if justified |
| No tests collected | Path, naming, configuration, import/discovery | Inspect collection; do not accept as a green verification run |
| Coverage high but mutation survives | Weak/missing assertions or equivalent mutation | Inspect behavior and strengthen relevant checks |
| Test fails only in full suite | Shared state, fixture scope, order dependence | Isolate and fix test/environment interaction |

### 7.5 Test sensitivity and evidence integrity

Coverage is useful to identify unexercised code; it cannot tell whether the result was checked properly. Mutation testing introduces controlled changes and checks whether tests catch them. A surviving mutant may indicate missing coverage, a weak oracle or an equivalent implementation. One manual mutation is a useful starting diagnostic, not a mutation score. More advanced automated mutation tools and diff coverage belong to Module 20. Record the original source, precise mutation, expected failure, actual failure and restoration. A syntax-error mutant is not evidence of semantic sensitivity.

Keep test and code changes auditable: pin input/output fixtures, compare diffs, review new xfails/skips and assertion changes, check collected IDs, and retain both public and independently protected holdout cases. Do not disclose hidden tests to a coding agent asked to implement a change. An AI-generated test can simply repeat the implementation or mock away the behavior; a passing test report from the same agent is an unverified claim. Run independent commands in a controlled environment and inspect actual results. Never let automated tools rewrite golden files, drop tests, loosen tolerances or change collection configuration without review. A hidden test suite complements visible tests; it is not a substitute for readable requirements and reviewer judgment.

### 7.6 Engineering handoff and staged modernization

A small component may be refactored locally. For a large application, preserve a stable boundary while migrating one vertical slice at a time. A facade or adapter can route traffic between old and new paths; compare results on synthetic replay or separately approved sanitized copies before switching. A strangler-style migration keeps the old component until the replacement meets explicit acceptance criteria. A routing flag is not safety by itself: define rollback, state compatibility and idempotency. Never send shadow requests that create duplicate orders, billing events, emails or database writes. Production shadowing, canaries, observability, access controls and rollback are later system-design and DevOps topics. The current required exercises are local only.

Preserve an evidence record at each step:

```text
Baseline: code revision + environment + reviewed fixtures + test IDs
  -> structural change: same oracle and collected tests
  -> independent reviewer: diff + failure evidence + holdouts
  -> approved behavior change: new requirement + focused tests
  -> new baseline: revision + explicitly reviewed fixture changes
```

## 8. Applications across engineering disciplines

| Area | What to characterize | Risks and separate verification |
|---|---|---|
| Software / backend | API response schema, status codes, exceptions, state changes, CLI semantics | Authz and security requirements must be independently checked; never bless unsafe existing behavior. |
| Data engineering | Input partition schema, row counts, rejected rows, null handling, order if required, data invariants and sink writes | Compare keyed records and schema; count/checksum alone can miss important discrepancies. Keep data synthetic or approved. |
| ML engineering | Preprocessing features, feature order/types, missing-value policy, model wrapper I/O, fixed evaluation set | Pin model/data/config versions. Exact scores may vary across hardware; validate tolerance and metrics separately; parity is not proof of model quality. |
| MLOps / platform | Artifact identity, configuration defaults, validation and deployment command outcomes | A local smoke test does not prove deployment, security or rollback readiness. |
| Generative AI | Prompt assembly, parser/schema validation, tool routing, retry/fallback logic using synthetic recorded responses | Exact live generations may vary; offline replay verifies surrounding code, not provider quality, current model capability or safety. |
| AI agents | Policy checks, authorization decisions, tool arguments, side-effect boundaries, error recovery in simulated environments | Test blocked paths and unsafe actions separately. Never preserve a policy bypass as a desirable behavior. |
| AI infrastructure | Model-adapter interface, caching keys, timeout semantics, resource limits and measurement setup | Latency and cost require controlled load and measurement; avoid exact timing assertions on noisy hardware. |

Example: a data preprocessing refactor changes missing-value treatment from zero to median imputation. Old-versus-new parity tests should detect it. If the model expects zero, that could cause train/serve skew. If the approved training policy changes to median imputation, add a requirement test and evaluate the updated model; do not silently approve a changed snapshot. For an LLM wrapper, replay a synthetic provider response and assert the parsed structured data, refusal/error handling and absence of unexpected tool calls. Do not record real customer prompts, API keys, or provider payloads. Later evaluation lessons handle stochastic quality, safety and statistical evidence.

## 9. Independent practice — do not read a generated solution

For all exercises: use the same teaching environment and safe local workspace; work without AI for the first attempt, test design, debugging and explanation. Use primary documentation if you need API syntax. Record the revision, commands, actual outputs, expected observations, limitations and failed experiments. Save your evidence outside the permanent curriculum tree. Solutions to independent activities are intentionally withheld. The examples below specify inputs and acceptance contracts, not complete implementations of the test solutions.

### Exercise A — strengthen the arithmetic baseline

**Difficulty:** Beginner. **Objective:** Discover missing cases and design a test independently. **Prerequisites:** Sections 2–6; loops, exception handling, pytest parametrization. **Setup:** Clean original lab from Section 6. **Task:** Add at least four new representative integer-domain cases for `total` and `discount`; include a rounding boundary, repeated elements, negative accounting total, and a category string with Unicode or whitespace. Treat unknown/case-sensitive tier semantics as observations until approved. Test one input type outside the intended integer domain, documenting its limitation rather than making it a universal contract. Compute expected values without copying the implementation into assertions.

**Hints:** Identify equivalence classes first; try values near a floor-rounding transition; use a before/after copy for nonmutation. **Verification:** Run full collection and suite; introduce one small mutation not already demonstrated (e.g. make an empty total incorrect), show the new targeted test fails for the intended reason, restore and re-run. **Acceptance:** Independent expected values and classification for each case, deterministic normal/boundary/invalid checks, no changed production behavior, collected IDs, failure and restoration evidence. No new dependencies required. Cleanup only the disposable mutation copy.

### Exercise B — characterize an unfamiliar batch report

**Difficulty:** Intermediate. **Objective:** Apply the six-step method to a different codebase, outside-in, and develop a separate defect register. **Prerequisites:** 23.01 and 23.06; pytest, JSON, text files and environment isolation. **Tools:** Python 3.13, pytest; Git optional. **Setup:** New temporary directory (not the guided lab). Create `batch.py` with the following synthetic inherited implementation. Read and predict before running; do not change it during initial investigation.

```python
# file: batch.py (independent exercise fixture)
import json
import os
import sys
from pathlib import Path


def summarize(path):
    groups = {}
    rejected = 0
    with Path(path).open(encoding="utf-8") as handle:
        for line in handle:
            parts = line.rstrip("\n").split("|")
            if len(parts) != 2:
                rejected += 1
                continue
            group, raw = parts
            try:
                value = int(raw)
            except ValueError:
                rejected += 1
                continue
            if group not in groups:
                groups[group] = 0
            groups[group] += value
    return {
        "label": os.getenv("BATCH_LABEL", "daily"),
        "groups": groups,
        "rejected": rejected,
    }


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if len(args) != 1:
        print("usage: batch.py PATH", file=sys.stderr)
        return 2
    try:
        print(json.dumps(summarize(args[0]), ensure_ascii=False))
    except (OSError, ValueError) as exc:
        print(f"batch error: {exc}", file=sys.stderr)
        return 2
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

**Input:** Each synthetic line is `group|integer`. Example lines: `A|4`, `B|3`, `A|-2`, `bad`, `|7`, `A|oops`. The fictional approved requirement BATCH-EMPTY-01 says an empty group is invalid and increments the rejected count without entering groups; signed integers are otherwise allowed. This requirement is intentionally violated by the legacy code. Determine the actual output yourself. The program also reads an environment label. Do not assume whitespace, case or group order is specified. Use a read-only semantic JSON snapshot for a reviewed multi-row fixture and a CLI test for exit status. You may create temporary `tests/`, `tests/fixtures/` and `pytest.ini` inside this scratch folder only, following the lab pattern.

**Functional tasks:** establish at least eight cases including blank file, multiple groups, duplicate group, invalid number, missing delimiter, extra delimiter, empty group and missing file; include a Unicode group and explicit label override. Test that input bytes remain unchanged. Write a separate desired-behavior test for the empty group defect, with an issue reference and strict expected failure if using xfail. Demonstrate one targeted behavior mutation and restore it. Do not fix the bug in the baseline commit. **Non-functional constraints:** small synthetic text files, deterministic tests, no real network or database, no externally visible writes, timeouts on subprocesses. Document the dependency and call graph and specify whether order is contractual or still unknown.

**Graduated hints:** (1) Start with one concrete successful report at the CLI, not the loop. (2) Observe the groups and rejected count independently from the JSON serialization. (3) Use `tmp_path` and patch the label at the process or module boundary, not the aggregation function. (4) Inspect the empty-group requirement independently of the observed output. **Acceptance:** test suite passes with only the identified requirement failure accounted for; actual observation and approved requirement are distinguishable; a selected mutation fails; after restoration the suite passes again; snapshot never rewritten by tests. The test suite and observation register are your deliverables. Retain the original implementation for comparison; clean up disposable copies only.

### Exercise C — risk-based golden-master design for data / ML code

**Difficulty:** Intermediate → advanced. **Objective:** Design an appropriate baseline without conflating exact equality with quality. **Prerequisites:** Sections 5 and 7. **Scenario:** You inherit a local feature-exporter that emits JSON records with `sample_id`, `features` (ordered numeric values), `missing_count` and `generated_at`. Some consumers require feature order and precise integer counts; floating point features use a separately approved tolerance; timestamp format and timezone are required but exact generation time is not fixed. The code and actual outputs have not been supplied. **Task:** design a synthetic fixture corpus of at least 12 cases, field-level comparison policy, independent invariant and negative/error cases. Create a minimal trusted fake producer of your own only if needed to exercise the test harness; explicitly label it synthetic, not evidence about the inherited system. Include a test that detects changed feature order and one that detects an invalid timestamp; demonstrate that a too-broad normalizer could miss a relevant defect and narrow it. **Hints:** Keep schema, list order and counts intact; choose tolerance from a fictional approved policy and record the value; do not use sorting or rounding merely to pass. **Acceptance:** reproducible comparison and counterexample, no claim to have characterized unsupplied code, no real models, data or APIs, clear explanation of what quality evaluation still needs. Deliver the plan, test harness and results for your synthetic producer only.

### Exercise D — independent holdout and technical defense

**Difficulty:** Advanced for this lesson. **Objective:** verify a change without trusting the implementer's test report. Use your Exercise B codebase, or have a mentor provide an authorized unfamiliar local repo with a small risky flow. Have a mentor create several representative holdout cases or prepare them independently before producing the candidate; keep holdouts out of the candidate's editable workspace. Run the visible baseline, inspect collection and preserve test/fixture digests. Make a small structural change separately (the detailed catalogue comes next) and run both visible and holdout tests from the trusted environment. If a mentor is unavailable, retain a separate read-only copy of your own tests and honestly label it self-held-out, not independently administered. Test one defective candidate or deliberate mutation. Detect and explain changes to test counts, skipped tests, broad mocking, relaxed comparisons or removed assertions if they occur. No AI during defense. **Acceptance:** reproducible original/candidate/mutant comparison, unmodified holdout baseline, no unexplained differences, clear explanation of every material change, and one counterexample that the original test corpus misses. Do not claim hidden-test independence if you authored and saw all cases.

## 10. Lesson-level mini-project and module handoff

**Title:** Establish a behavioral safety net for a legacy reporting flow. **Difficulty:** Intermediate. This is a lesson activity, not a replacement for `../Projects/01-legacy-code-review-and-ai-assisted-refactoring.md`. The module project will later integrate characterization, refactoring, debt analysis, code review and AI verification. Do not generate additional permanent curriculum files or start later lessons now.

**Problem:** You are responsible for changing a risky local reporting component whose existing behavior is underdocumented. You must first demonstrate a reproducible baseline. Use the synthetic Exercise B repository, or a mentor-approved local legacy project whose execution you have reviewed. If the function is substantial, focus on one externally visible vertical slice rather than trying to cover every file. Use a corpus of at least 20 distinct representative inputs where meaningful; record whether each is normal, boundary, invalid or a known/possible defect. Do not invent three defects merely to meet a numeric quota; record discovered discrepancies and unknowns honestly.

**Requirements and constraints:** Write a risk-based test plan, map one call path and side-effect boundary, pin the revision and environment, create reviewed golden-master data for one multi-record report and targeted assertions for other paths, isolate file/time/environment dependencies, distinguish requirements from observations, and prove sensitivity to a controlled behavior change. If using a small structural rename as a preview, run identical tests before and after, no changes to expected values. Do not undertake a large refactor, fix defects or perform production shadowing as part of baseline creation. Use synthetic data, approved dependencies, limited local execution and explicit cleanup. Build/install or publishing checks are unnecessary for the synthetic flat-layout lab; if your selected codebase requires an installed artifact, revisit Module 22's verified local setup with authorization.

**Deliverables (in your temporary practice workspace):** investigation note and dependency diagram, baseline revision/digests and environment register, risk-based test plan, test suite and reviewed fixture, discrepancy/defect register, actual baseline and deliberate-failure results, restored results, optional parity comparison, handoff note with coverage gaps and prioritized next steps. This is not a demand to add new curriculum paths. Keep a separate copy of the original source and fixture. Record review decisions and outstanding questions.

**Acceptance:** all selected stable behavior captured with a justified oracle; no unexplained failures, skips or test-count changes; a deliberately wrong behavior is rejected by a relevant assertion; original restored and verified; known defects explicitly separate from intended requirements; no unsafe execution; you can explain the limits of the suite without AI. If any of these are missing, return to the relevant exercise before advancing.

### 10.1 Reusable investigation and evidence worksheet

Use this structure in your own practice notes (provisional lesson-specific format; the curriculum's approved shared templates take precedence when available):

```text
Investigation question:
Baseline revision / source digests:
Interpreter, OS, tools, dependency versions:
Entry point, call path, side effects:
Case ID / input / setup:
Predicted behavior:
Actual observation / command / exit status:
Intended requirement or unknown / source:
Oracle and comparison policy:
Known defect / issue / owner / removal condition:
Baseline test ID and result:
Mutation / reason / exact diff / failure result:
Restored baseline / result / fixture digest:
Candidate diff and unchanged test IDs (if applicable):
Open risks, untested cases, compatibility limits:
Reviewer and independent-defense evidence:
```

A completed worksheet must contain observed evidence, not just the expected output in this lesson. Keep provenance links or local digests, and avoid leaking confidential paths, data or environment secrets in shared notes.

## 11. Common mistakes and troubleshooting

- **Treating every snapshot as truth:** a snapshot is a reviewed observation within a scope, not an independently approved business rule. Check with the requirement owner and flag defects.
- **Test changes in the same unexplained commit as behavior changes:** the difference becomes difficult to classify. Preserve baseline separately and review each intentional contract change.
- **Testing only the happy path:** verify boundary, malformed, error and nonmutation cases; think about failure side effects as well as outputs.
- **Reimplementing the algorithm inside the expected calculation:** the test may share the same defect. Use literal values, independent calculations, approved requirements or reviewed golden outputs.
- **Mocking away the subject under test:** patch external collaborators only as required for determinism; use a small integration test for actual wiring.
- **Using real customer data because it seems representative:** use synthetic data; if authorized production-derived samples are ever used, follow the approved privacy/security review and do not snapshot secrets.
- **Assuming strict xfail means the defect is fixed:** inspect xfail/XPASS, the issue and the assertion. Retire the marker when the requirement is implemented; avoid broad xfail markers covering unrelated failures.
- **Assuming a test passes because a command exits zero:** inspect collection, counts and reasons. An empty suite, skips or plugin behavior can give misleading confidence. Do not silence failures to obtain a green badge.
- **Changing the fixture on every failure:** investigate the diff, then seek approval if behavior is intentionally changed. Never automatically update expected files during ordinary verification.
- **Assuming all platforms or versions behave identically:** path, locale, line endings, numerical behavior and dependency versions can differ. Re-run on supported environments before compatibility claims.

If `ModuleNotFoundError: legacy` appears, confirm that you are in the temporary root and using `python -m pytest` with the intended interpreter. Do not patch `sys.path` indiscriminately. If tests fail during collection, verify filenames, config and syntax before attributing failures to behavior. If a file test fails, inspect encoding, path and contents; if the subprocess fails, inspect `returncode`, stdout and stderr; if it times out, investigate the hang rather than extending the timeout without evidence. For inconsistent results, isolate the test and repeat the suite while recording environment and state. Use the debugger and source-navigation skills from earlier lessons.

## 12. Knowledge assessment

Answer before consulting examples. These are assessment prompts, not solved questions.

1. Define a characterization test, a regression test and an intended requirement. Can a single assertion serve more than one purpose? Explain.
2. Why might a correct golden snapshot still contain an undesired behavior?
3. Describe the six-step process for establishing a baseline at a pinned revision.
4. Why test return type and input mutation in addition to return value?
5. Give a case where semantic JSON equality is appropriate, and one where byte equality is necessary.
6. What is a seam? Compare clock injection, module-level patching and subprocess isolation.
7. Why is patching the lookup site important? Explain why an in-process patch is not copied into a fresh interpreter.
8. Explain `xfail(strict=True)` and the difference between XFAIL, XPASS and ordinary test failure. What should happen to the marker after a verified fix?
9. Predict which guided-lab tests detect a changed gold discount and which cases remain unaffected. Verify your prediction independently.
10. Why does a coverage report not prove correctness? How does a manual mutation provide different evidence?
11. What risks are introduced by masking all timestamps or sorting all rows? Describe a narrow comparison strategy.
12. What does a differential test establish, and what can it miss if both versions share the same bug?
13. How would you characterize a legacy function that writes to a production database without touching production resources?
14. A candidate passes visible tests after removing a requirement test. How would you detect and respond to this change?
15. Explain why comparing recorded LLM responses can validate integration logic without validating the live model's quality.
16. A bug fix makes a temporary baseline assertion fail. Is the fix necessarily incorrect? Describe the appropriate review and update workflow.
17. A test fails only on Windows. What evidence would you collect before modifying its oracle?
18. Design a characterization strategy for a 200-line data pipeline without reading every repository file linearly. Identify scope and unknowns.

## 13. Mastery verification and completion gate

Use this proposed lesson-level scoring guide as a practice aid, not as an approved replacement for the formal stage or module gate.

| Competency | Points | Evidence |
|---|---:|---|
| Concepts and boundary selection | 15 | explain characterization vs specification and identify relevant observables |
| Representative input design and independent oracle | 20 | reviewed normal/boundary/invalid cases and justified expectations |
| Isolation and golden-master comparison | 20 | deterministic local execution, narrow volatility handling, immutable fixtures |
| Failure sensitivity and restoration | 20 | actual mutant failure for intended reason, restored baseline and test-count evidence |
| Known-defect treatment and change separation | 15 | requirement test and explicit observation/defect decisions |
| Independent defense and reproducibility | 10 | revision, environment, actual evidence and limitations, no-AI explanation |

Suggested readiness threshold: 80/100 with no veto. Veto conditions: unsafe execution or secret exposure; missing original baseline; no meaningful assertion or deliberate failure evidence; unexplained missing/skipped tests; unreviewed golden updates; treating a known defect as an approved rule; inability to explain your own tests independently. Remediate and repeat the relevant exercise. Reading this file or receiving AI-generated tests does not demonstrate mastery.

**Before advancing:** perform Exercise B without a complete solution; explain the observed vs intended difference; show at least one normal and one failure path; run the original, mutation and restored versions; defend test independence; record what remains untested. Revisit in 1–2 days with a new input or codebase and repeat a baseline investigation without copying the guided test suite.

**Next scheduled lesson:** `03-refactoring-catalogue.md` (same subcategory). Carry forward your reviewed baseline, defect register, test IDs, fixture digests and evidence. The next lesson changes internal structure under the protection of these artifacts; do not start it before you can justify the baseline.
