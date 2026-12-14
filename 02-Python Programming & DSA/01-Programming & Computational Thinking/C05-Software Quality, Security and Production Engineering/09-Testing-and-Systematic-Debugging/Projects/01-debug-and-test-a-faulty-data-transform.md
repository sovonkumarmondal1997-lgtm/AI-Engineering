# Practical Project 01 — Debug and Test a Faulty Data Transform

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Location:** `Projects/01-debug-and-test-a-faulty-data-transform.md`  
**Scheduled position:** 11/69 category; 11/16 module (scheduled inventory)  
**Level:** Foundation-to-intermediate integrated engineering project  
**Baseline:** Python 3.13, pytest 9.0.2, Git, local terminal  
**Suggested effort:** 6–10 hours, excluding prerequisite revision and reassessment; adjust to your evidence rather than the clock.

> This is a project specification and an intentionally faulty starter, not a completed project. You are responsible for the investigation, regression tests, repairs, final verification and technical defence. All described outcomes are expectations until you actually observe and record them. Do not use the earlier lessons' repaired implementations as a substitute for investigating this starter.

## 1. Problem statement and learning outcomes

A small inventory ingestion job transforms records received from another program into a minimal, consistent representation for downstream consumers. The upstream job provides a quantity field and possibly unrelated metadata. The downstream job expects a list containing only validated integer quantities. A report says that apparently legitimate records are sometimes rejected, unexpected data may pass, records seem to change after processing, and unsuccessful jobs sometimes leave a file that looks like a completed result.

You have inherited a Python implementation and a small passing test suite. The passing suite is **historical evidence**, not a guarantee that all documented behavior works. Your job is to establish the intended behavior independently, identify the underlying defects, write tests that expose them, make focused corrections and produce evidence that the resulting suite protects the contract. A new green test is useful only if it genuinely checks a requirement and failed for the intended reason before the correction.

This type of work appears in data ingestion, ETL (extract, transform, load), feature preparation, backend request validation, batch jobs and AI service adapters. If a preprocessing step silently loses zero-valued features, mutates records used later or emits an incomplete batch, the downstream consumer may train on incorrect data or make incorrect decisions. You do not need a model, a cloud service or an actual inventory system for this project.

### 1.1 Required capabilities

By the end, you should independently be able to:

- Translate a requirement into a testable contract, independent expected output and appropriate testing level.
- Identify normal, boundary, missing, malformed, invalid-type and failure scenarios; distinguish zero from absence.
- Use pytest collection, assertions, fixtures, parametrization and narrow exception checks correctly.
- Reproduce both exceptions and silent failures; reduce a failing example while preserving its essential behavior.
- Use `pdb`, breakpoints, stepping, call-stack navigation, traceback interpretation and safe diagnostic logging to establish root causes.
- Apply appropriate test doubles only at a dependency boundary; verify the actual parser, transformation, file and CLI behavior separately.
- Isolate test state, use temporary files, restore patched dependencies and demonstrate order independence.
- Follow a regression-first red → green → full-suite → diff → quality-gate workflow.
- Explain what your tests establish, what remains untested, and how you would assess a new defect without AI assistance.

### 1.2 Scope and non-goals

The mandatory project is a deterministic local program and test suite. A minimal CLI is included to exercise exit codes and wiring. The category roadmap allows a CLI extension; this project uses it for the A09-05 evidence requirement. Hosted CI is optional after the local gate has been verified. No database, HTTP service, cloud account, credentials, paid compute, external API, concurrency, production deployment, advanced test architecture or security certification is required. Do not add a framework, a container platform, or a class hierarchy just to complete this exercise. Formal threat modelling belongs to Module 17; atomic file replacement, durable recovery and production operational practices belong to Module 18; coverage and mutation tooling, property testing and runtime matrices belong to Module 20.

## 2. Prerequisites and readiness diagnostic

You should have completed the core of Modules 01–08, particularly functions, conditions, lists and dictionaries, object references and mutation, exceptions and file cleanup (M06), JSON/pathlib/CLI/exit status (M07), and virtual environments, imports and Git (M08). All ten M09 lessons are relevant. No advanced object-oriented or concurrency knowledge is required.

| M09 lesson (relative navigation) | What you must reuse |
|---|---|
| [01 — Test levels](../SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md) | Choose scope by actual dependencies, not framework. |
| [02 — pytest](../SC01-Test-Levels-Pytest-and-Test-Design/02-pytest-assertions-fixtures-and-parametrization.md) | Discover tests; use fixtures and parameter IDs. |
| [03 — AAA](../SC01-Test-Levels-Pytest-and-Test-Design/03-arrange-act-assert-and-test-design.md) | Name behavior and calculate expected results independently. |
| [04 — Boundary tests](../SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md) | Test partitions, limits and invalid data. |
| [08 — Exception contracts](../SC01-Test-Levels-Pytest-and-Test-Design/08-assertions-and-pytest-raises-for-exception-contracts.md) | Verify specific failure types and state, not just a failure. |
| [05 — Debugger](../SC02-Systematic-Debugging-and-Minimal-Reproduction/05-debuggers-breakpoints-and-call-stacks.md) | Inspect actual values and callers. |
| [06 — Tracebacks](../SC02-Systematic-Debugging-and-Minimal-Reproduction/06-tracebacks-logging-and-minimal-reproductions.md) | Preserve a failure while reducing its reproduction. |
| [07 — Test doubles](../SC03-Test-Doubles-and-Isolated-Test-Environments/07-mocking-and-test-doubles.md) | Replace a failing collaborator, not the behavior under test. |
| [09 — Isolation](../SC03-Test-Doubles-and-Isolated-Test-Environments/09-temporary-files-monkeypatch-and-isolated-tests.md) | Use private paths and reversible state changes. |
| [10 — Regression and CI](../SC04-Regression-First-Fixing-and-CI-Checks/10-regression-test-first-bug-fixing-and-basic-ci-checks.md) | Preserve red/green evidence and propagate test exit status. |

Before opening the starter, answer these diagnostic questions in your notes. Can you explain why `bool` is a subclass of `int` but a domain may exclude it? Can you predict what happens to a dictionary when a function removes one key? Can you create a new list of dictionaries without modifying the original? Can you explain the difference between a syntax error, an unexpected runtime exception and a silent logic defect? Can you write a pytest test comparing an actual return value with a literal expected value? Can you explain why a file created before validation is still a side effect even if the process exits unsuccessfully? Can you run a local Python command and identify its exit status? Can you distinguish an expected invalid-input error from a programming bug?

If an answer is unclear, revisit the corresponding lesson and implement a tiny unrelated example before attempting the project. Do not advance by copying someone else's solution. A missing dependency or environment should be recorded as BLOCKED until resolved; a conceptual gap is NEEDS REWORK.

## 3. Product contract — read before inspecting the source

### 3.1 Data model and functional requirements

A quantity is a count of items, represented by a Python integer of exact built-in type `int`. The permitted range is inclusive: 0 through 100. A Boolean (`True` or `False`) is not a quantity. Numeric strings and floating-point values are not converted. A record is a Python dictionary (a JSON object at the file boundary); additional keys are ignored in the returned record, never removed from the input. The batch is a Python list (a JSON array). Input fields and quantities are synthetic and have no relationship to real inventory.

| ID | Requirement | Observable outcome |
|---|---|---|
| R01 | Transform a valid record. | A new dictionary containing only `quantity` with the exact original integer value. |
| R02 | Enforce exact integer type and inclusive range. | Accept 0 and 100; reject -1, 101, booleans, strings, floats, null/missing values, wrong-shaped records. Raise `ValueError` for invalid domain input. |
| R03 | Transform an entire list in original order, including duplicates. | A fresh list containing fresh dictionaries; empty list becomes empty list. No sorting, deduplication, coercion or silent skipping. |
| R04 | Reject a batch containing any invalid record. | Raise `ValueError`, no successful partial return; all caller-owned records remain unchanged on success and rejection. |
| R05 | Read a UTF-8 JSON file and transform it using the real domain functions. | Accept only an input file of at most 65,536 bytes and at most 1,000 records (additional file-boundary constraints); reject oversized, malformed, missing, inaccessible or wrong-shaped input. |
| R06 | Create a new result file only after the complete input has been accepted. | JSON list equal to the domain result. If invalid input or read failure occurs, create no output file. Never overwrite an existing output file; preserve its original bytes. |
| R07 | Expose a CLI for the file operation. | `python quantity_cli.py INPUT OUTPUT`: status 0 with a success summary on stdout and empty stderr; status 2 for expected input/I/O failures with a fixed diagnostic on stderr and empty stdout. Argparse usage errors also exit 2, with usage diagnostics rather than the job-failure message. |
| R08 | Preserve meaningful diagnostic boundaries. | Library functions propagate `ValueError` or `OSError`; `main` translates expected job failures into a safe status/message. Unexpected programmer exceptions are not silently caught. No raw records, filenames or credentials in the fixed job-failure diagnostic. |

An invalid JSON document may raise `json.JSONDecodeError`, a subclass of `ValueError`. An invalid UTF-8 byte sequence raises `UnicodeDecodeError`, also in the `ValueError` hierarchy. A missing file normally raises `FileNotFoundError`, a subclass of `OSError`. Verify specific types where the contract specifies them. Do not insist on a single exact exception subclass for all parser or OS errors. The domain contract uses ordinary `ValueError` and does not prescribe precise message wording; assert type and behavior, not every character. Booleans, floats and numeric strings are not acceptable even if comparing equal to valid integers.

### 3.2 Independent examples

Calculate these without calling the program or a second copy of its algorithm.

| Input | Expected result |
|---|---|
| `{'quantity': 0, 'source': 'toy'}` | `{'quantity': 0}`; input still includes `source`. |
| `{'quantity': 100}` | `{'quantity': 100}` |
| `{'quantity': True}` | `ValueError` (not a valid quantity) |
| `{'quantity': '12'}` | `ValueError` (no coercion) |
| `{'source': 'toy'}` | `ValueError` |
| `[{'quantity': 8}, {'quantity': 0}, {'quantity': 8}]` | `[{'quantity': 8}, {'quantity': 0}, {'quantity': 8}]` |
| `[]` | `[]`, newly allocated |
| `[{'quantity': 4}, {'quantity': 101}]` | `ValueError`; input intact, no partial output file if invoked through file adapter. |
| `{'quantity': 5}` passed as batch | `ValueError` because batch must be a list. |

The equality `True == 1` holds in Python. Therefore, if the required result is an exact integer, compare both value and type where meaningful. A test expecting only equality may miss a type defect. Use a deep copy for checking preservation of nested synthetic metadata if your test needs it; shallow copying a list does not copy the nested dictionaries.

### 3.3 File/CLI examples

A valid JSON file:

```json
[
  {"quantity": 12, "source": "demo-A"},
  {"quantity": 0},
  {"quantity": 100},
  {"quantity": 12}
]
```

Expected result file (whitespace is not contractual):

```json
[{"quantity": 12}, {"quantity": 0}, {"quantity": 100}, {"quantity": 12}]
```

Expected stdout is `processed=4` followed by a newline. Expected stderr is empty; process status 0. Invalid job input, including a syntactically malformed JSON file, returns status 2 with `job_failed` on stderr and no stdout. An existing destination must remain intact, including when input and output name the same existing file. Tests should compare parsed JSON, not formatting, unless deliberately checking file preservation as bytes.

### 3.4 Non-functional requirements and assumptions

- Single process, single writer, private learner-owned workspace; use fixed synthetic file names and no symbolic links. The CLI takes paths from the learner, not arbitrary users. There is no hostile concurrent filesystem writer in this model.
- File adapter reads no more than 65,537 bytes to distinguish the allowed maximum from too-large input. Reject a parsed list longer than 1,000. The pure domain functions do not impose those file-level limits. Inputs are small synthetic values; deep malicious JSON and hostile filesystem races are out of scope. The byte limit is not a complete parser resource guarantee.
- Deterministic results for the same valid values, independent tests, no network calls. The small program should run on a normal CPU-only computer; no GPU or paid API required. Bound each CLI subprocess test by 10 seconds. No time benchmark threshold; record unusually slow runs as diagnostics, not proof of efficiency.
- Use explicit exceptions for runtime validation, not `assert` (assertions may be removed under optimization). Assertions belong in tests or internal invariant checks.
- Output creation uses exclusive-create mode (`x`): never intentionally truncate an existing output. Invalid-input rejection must leave no new result. An I/O failure during output creation or writing may leave an incomplete new file; status 2 is authoritative and that result must be discarded by the learner after inspection. This is **not** an atomic-write or crash-durability guarantee. Do not reuse a failed destination blindly. No automatic retries or exactly-once claims.
- Maintain clear functions and small diffs. Avoid unnecessary dependencies. Do not treat safe educational inputs as proof of security against external callers.

## 4. Proposed architecture and responsibilities

```text
          local command arguments
                    |
                    v
             quantity_cli.main
          [parse args / report status]
                    |
                    v
              file_adapter.run_job
          [bounded read / JSON decode]
                    |
                    v
          quantity_transform.transform_batch
                    |
                    v
          transform_quantity (per record)
                    |
                    v
           complete validated result
                    |
          file_adapter: exclusive write
                    |
                    v
             new output JSON file
```

This is the **intended** architecture, not a representation of the faulty execution order. No file operations are needed inside the domain functions. The intended dependency direction is CLI → adapter → domain. Unit tests exercise the domain in memory. Integration tests call the adapter using the actual local filesystem and JSON decoder. End-to-end tests start the Python CLI in a child process with actual arguments, input and output files, and inspect externally visible results. A test calling `main` directly and replacing `run_job` is a component test of error translation; it is not end-to-end.

| Interface | Input / precondition | Output / failure contract |
|---|---|---|
| `transform_quantity(record)` | Valid dictionary as specified in R01–02 | New dictionary, or `ValueError`; no caller mutation. |
| `transform_batch(records)` | List of records | Fresh ordered list, or `ValueError`; no partial successful result. |
| `load_records(input_path)` | `Path` to a private file | Bounded decoded list, or `ValueError`/`OSError`; does not open output. |
| `run_job(input_path, output_path)` | Two private `Path` values | Count of written records; raises expected library error otherwise. |
| `main(argv=None)` | List of CLI arguments or actual process arguments | 0 or 2 for completed job path; argparse can terminate with `SystemExit(2)` for usage errors. |

The normal path visits each record once. Assuming ordinary dictionary lookup and fixed-size quantity output, transformation time is O(n) and result storage O(n) for n records. JSON parsing/encoding adds work proportional to representation size under ordinary bounded inputs. The full batch is buffered intentionally: the trade-off is memory for simple all-or-nothing input validation. This is not appropriate for arbitrary unbounded ingestion. A streaming transactional design can be considered in later modules.

## 5. Prepare a safe workspace

Create the following **local learner workspace outside the official curriculum tree**, e.g. a new folder named `m09-faulty-transform-lab` under your own training directory. Do not modify previously generated Markdown files. All implementation/configuration/evidence files below are learner-created, not new curriculum entries.

```text
m09-faulty-transform-lab/
  .gitignore
  requirements-ci.txt
  pyproject.toml
  quantity_transform.py
  file_adapter.py
  quantity_cli.py
  fixtures/
    valid.json
    invalid.json
    expected.json
  tests/
    test_historical.py
    test_transform.py          # you create
    test_file_adapter.py       # you create
    test_cli.py                # you create
  evidence/                    # you create; local only
  README.md                    # your implementation README, not curriculum Projects/README.md
  defect-notes.md              # your incident record
  .github/workflows/ci.yml     # optional hosted CI configuration
```

Check `pwd` (or `Get-Location` on PowerShell) before writing. Use a dedicated private Git repository; no remotes or account required. Do not copy or use production datasets, real tokens, home directories or shared folders. Never run destructive recursive removal commands against an unverified path. Prefer a fresh folder rather than clearing an old workspace.

### 5.1 Runtime and dependencies

Create the three configuration files shown below the setup commands before installing dependencies. Use an existing approved Python 3.13 environment or create one. `pytest` is the only direct third-party dependency; `pdb`, `json`, `logging`, `pathlib`, `subprocess`, `unittest.mock`, `copy`, `hashlib` and `tempfile` are part of Python's standard library. `pytest==9.0.2` is the instructional pin, not a claim about the latest version. A direct pin is not a complete transitive lock. If your organization has a vetted lockfile, follow its installation procedure and document any differences. Never bypass an approved package index or install a similarly named unknown package. If offline without a vetted installation, mark the setup blocked rather than improvising package sources.

POSIX (Linux/macOS), from the new lab directory:

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-ci.txt
python --version
python -m pytest --version
python -m pip check
git --version
```

Windows PowerShell (no activation required):

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-ci.txt
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
git --version
```

For subsequent commands on Windows, substitute `.\.venv\Scripts\python.exe` for `python` unless the environment is activated. Use your local approved installation if the launcher names differ. Record OS, interpreter, pytest version, `pip check` result and actual resolved dependencies (`python -m pip freeze`, review before recording because paths or private sources may be exposed). Use a clean environment and the same interpreter for tests and application. Never assume global packages belong to your project.

Create these files before running installation. The `.gitignore` keeps local environment and diagnostics out of Git by default, not out of the filesystem. Keep evidence privately; do not publish unreviewed transcripts.

<!-- lab-file: requirements-ci.txt -->
```text
pytest==9.0.2
```

<!-- lab-file: .gitignore -->
```gitignore
.venv/
__pycache__/
.pytest_cache/
evidence/
.env
```

<!-- lab-file: pyproject.toml -->
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra"
```

Initialize Git only within the new folder, using a local synthetic identity if necessary:

```sh
git init
git config --local user.name "M09 Learner"
git config --local user.email "learner@example.invalid"
git status --short
```

If your Git configuration has hooks or signing requirements, follow your own approved local settings; do not bypass repository security policy. Commit only reviewed synthetic source, fixtures and tests. Keep no secrets in this workspace. No push is needed.

## 6. Guided starting point — intentionally faulty implementation

**Before copying the code:** write R01–R08 and at least six input/output predictions into `defect-notes.md`. Include zero, upper boundary, Boolean, metadata preservation, invalid batch and missing file. For each, decide how you could observe a violation. Record the specification separately from the implementation so you cannot accidentally redefine the requirement to match the defect.

The following source is the inherited starter. It contains several deliberately introduced inconsistencies with the contract. The task is to investigate them. The code is not recommended as a production implementation and must not be run outside your private lab.

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    record.pop("source", None)
    quantity = record.get("quantity")
    if not isinstance(quantity, int):
        raise ValueError("quantity must be an integer")
    if not 0 < quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

<!-- lab-file: file_adapter.py -->
```python
import json
from pathlib import Path

from quantity_transform import transform_batch

MAX_BYTES = 65_536
MAX_RECORDS = 1_000


def load_records(input_path: Path):
    with input_path.open("rb") as stream:
        raw = stream.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError("input too large")
    records = json.loads(raw.decode("utf-8"))
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    if len(records) > MAX_RECORDS:
        raise ValueError("too many records")
    return records


def run_job(input_path: Path, output_path: Path):
    records = load_records(input_path)
    with output_path.open("x", encoding="utf-8") as stream:
        result = transform_batch(records)
        json.dump(result, stream)
        stream.write("\n")
    return len(result)
```

<!-- lab-file: quantity_cli.py -->
```python
import argparse
import logging
from pathlib import Path

from file_adapter import run_job

logger = logging.getLogger(__name__)


def main(argv=None):
    parser = argparse.ArgumentParser(description="Transform quantity records")
    parser.add_argument("input", type=Path)
    parser.add_argument("output", type=Path)
    args = parser.parse_args(argv)
    try:
        count = run_job(args.input, args.output)
    except (ValueError, OSError):
        logger.warning("job_failed")
        return 2
    print(f"processed={count}")
    return 0


if __name__ == "__main__":
    logging.basicConfig(level=logging.WARNING, format="%(message)s")
    raise SystemExit(main())
```

### 6.1 Synthetic fixture files

The independent oracle fixture is calculated from the contract, not generated by the program under test. `source` is synthetic metadata. Add these files exactly; do not overwrite existing unrelated files.

<!-- lab-file: fixtures/valid.json -->
```json
[{"quantity":12,"source":"toy-A"},{"quantity":0},{"quantity":100},{"quantity":12}]
```

<!-- lab-file: fixtures/invalid.json -->
```json
[{"quantity":4,"source":"toy-B"},{"quantity":101}]
```

<!-- lab-file: fixtures/expected.json -->
```json
[{"quantity":12},{"quantity":0},{"quantity":100},{"quantity":12}]
```

### 6.2 Historical tests: green but inadequate

These tests represent a plausible inherited suite. They exercise some ordinary paths but are not the final acceptance suite. Preserve them; add new test files rather than deleting historical coverage. Explain the limitations yourself before expanding the suite.

<!-- lab-file: tests/test_historical.py -->
```python
import json

import pytest

from file_adapter import run_job
from quantity_transform import transform_batch, transform_quantity


@pytest.mark.parametrize("quantity", [1, 12, 100])
def test_existing_positive_quantities(quantity):
    assert transform_quantity({"quantity": quantity}) == {"quantity": quantity}


@pytest.mark.parametrize("record", [{"quantity": -1}, {"quantity": 101},
                                   {"quantity": "12"}, {}])
def test_existing_invalid_values(record):
    with pytest.raises(ValueError):
        transform_quantity(record)


def test_existing_empty_batch():
    assert transform_batch([]) == []


def test_existing_file_roundtrip(tmp_path):
    source = tmp_path / "input.json"
    target = tmp_path / "result.json"
    source.write_text('[{"quantity": 12}, {"quantity": 100}]', encoding="utf-8")
    assert run_job(source, target) == 2
    assert json.loads(target.read_text(encoding="utf-8")) == [
        {"quantity": 12}, {"quantity": 100}
    ]
```

Run `python -m pytest --collect-only -q` and `python -m pytest -q`. Expected historical inventory: nine cases, all passing. If fewer are collected, diagnose discovery before interpreting the status. If any fail unexpectedly, check you copied the complete code, interpreter and files. Record actual output and exit code immediately (`echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell). Do not append a shell fallback that makes failure appear successful.

Then commit the baseline:

```sh
git add .gitignore requirements-ci.txt pyproject.toml quantity_transform.py file_adapter.py quantity_cli.py fixtures tests/test_historical.py
git diff --cached
git commit -m "Record inherited transform and historical tests"
git rev-parse HEAD
```

The starter's nine green tests are not acceptance criteria. Ask what behavior they omit. Which of R01–R08 has weak or missing evidence? Do not change source yet.

## 7. Investigation milestones — reproduce before repair

### 7.1 Milestone 1: contract review and observed incidents (guided method, independent diagnosis)

Create the `evidence/` directory first using your file explorer or `mkdir evidence` if it does not exist. Try the valid and invalid fixtures from the CLI, with different fresh destination paths inside the lab:

```sh
python quantity_cli.py fixtures/valid.json evidence/first-valid.json
python quantity_cli.py fixtures/invalid.json evidence/first-invalid.json
```

Record stdout, stderr, exit status and destination existence after each command, even when the status is 2. Compare the result with the independent fixture; do not use output produced by the faulty program as your oracle. Use fresh output names on retries because exclusive creation refuses existing files. No source changes yet.

For silent behavior, run a small Python REPL experiment using one metadata-bearing record and one Boolean record. Record the input before invocation and afterward, the actual return type and whether an exception occurred. The reproduction should be no more complex than necessary. A return value that compares equal to an integer can still violate the type contract.

Use this incident table; IDs are for your evidence, not pre-solved root causes:

| Incident | Requirement | Minimal input | Expected outcome | Actual outcome | Evidence file/command |
|---|---|---|---|---|---|
| D1: legitimate count rejected | R02 | Choose from contract | Accepted | Fill | Fill |
| D2: unexpected type accepted | R02 | Choose from contract | Rejected | Fill | Fill |
| D3: record changes | R04 | Choose from contract | Input unchanged | Fill | Fill |
| D4: unsuccessful job leaves result | R06 | Choose from contract | No output | Fill | Fill |

Do not equate four symptoms with exactly four root causes in every future project. One defect may cause several failures. Identify distinct causes using evidence and keep your hypothesis separate from confirmed observations.

### 7.2 Milestone 2: write regression tests before fixing source

Create `tests/test_transform.py`, `tests/test_file_adapter.py` and `tests/test_cli.py`. Derive every expected value from the contract and fixtures. Use Arrange–Act–Assert; for each rejection put only the expected failing operation inside `pytest.raises`. Check side effects outside that block. Use new mutable records per test (fixtures or local literals); avoid using parameter objects that are later reused and mutated. Parametrize input cases with clear IDs, e.g. `zero`, `upper-bound`, `bool-true`. Do not compute expected output with `transform_quantity` or use a generated output snapshot as its own oracle.

For each confirmed incident, write at least one **focused** regression that fails on the faulty source specifically because the behavior violates the requirement. Prefer a valid nonzero case with metadata for the mutation investigation so that another boundary failure cannot hide it. For a file-side-effect investigation, ensure the input is parsable and the invalidity arises in the domain. Check the expected error and the resulting filesystem state; a test that stops at the exception and never observes the output path is incomplete.

An unrelated example of the structure (not a solution to the incidents):

```python
# Example only: independent oracle for a different operation.
def double_count(count):
    return count * 2


def test_double_count_returns_eight_for_four():
    count = 4
    actual = double_count(count)
    assert actual == 8
```

Run the new cases individually by node ID, then together with the historical suite. Capture `--collect-only` before the run. Record the expected failing node, actual failure type and relevant assertion or traceback line. A missing import, missing fixture or wrong path is not valid red evidence for a logic defect. Correct the test setup without changing the requirement; rerun until it fails for the intended reason.

Suggested command forms (replace the sample node with your actual test name):

```sh
python -m pytest --collect-only -q
python -m pytest -q tests/test_transform.py::test_your_regression_name
python -m pytest -q --junitxml=evidence/red.xml
```

The number of cases depends on your test design; do not chase a target count. All historical cases should still pass when run in isolation on the untouched starter. Check the new cases actually execute. Commit the tests as a deliberate red checkpoint locally; do not merge red code into a shared protected branch.

```sh
git add tests
git diff --cached
git commit -m "Capture requirement-based regressions before fixes"
git rev-parse HEAD
```

Record a hash of the relevant test file(s) before and after the source-only repairs using Python's `hashlib.sha256(Path(...).read_bytes()).hexdigest()` or compare the exact Git versions with `git diff RED_COMMIT GREEN_COMMIT -- tests` after substituting the real revisions. Hashes verify bytes, not whether the tests are meaningful; both checks matter.

### 7.3 Milestone 3: systematic debugging and minimal reproduction

For each incident, write a hypothesis that can be disproved, then perform one targeted experiment. Do not make many speculative changes at once. Examples of competing explanations include parser conversion, domain validation, shared references, incorrect operation order and inaccurate output handling. Your job is to determine which evidence supports or contradicts each. Do not use a debugger to change the variables in order to obtain a passing run.

For an exception raised by a targeted test, run `python -m pytest -q tests/test_transform.py::test_your_regression_name --pdb` after replacing the node ID. Pytest enters a post-mortem debugger on failure. Use `where` (`w`) to view the stack, `up` and `down` to select frames, `p` to inspect synthetic locals and `q` to exit. The exact active frame depends on the failure; locate the frame from the actual transcript. If a test fails at its assertion rather than inside a domain exception, post-mortem may not retain a returned callee frame. Use a live breakpoint for that case.

For live debugging, choose a **fresh output path** and invoke:

```sh
python -m pdb quantity_cli.py fixtures/valid.json evidence/debug-valid.json
```

At the initial debugger prompt, set `b 11` (the first executable statement inside `main` in the exact starter), then `c` to stop there after imports. If your file differs, locate that statement with `l` before setting the breakpoint. Now set `b quantity_transform.py:LINE`, substituting an actual executable line after the quantity assignment, and `c` to enter the domain function. Use `l` to list surrounding source, `p type(quantity)` and `p quantity` only after the variable is assigned, `n` to step over, `s` to enter a call, `r` to continue until the current function returns, and `w` to inspect caller relationships. `up` and `down` change the selected frame, not execution position. `q` exits; if it interrupts the job, inspect and discard any incomplete lab-only output before retrying. Never paste private data or credentials into a debugger. Remove any temporary `breakpoint()` calls before committing. If the default hook is overridden in your environment, check the environment with Module 09 File 05 before relying on it.

For each distinct issue, reduce to a minimal reproducible example (MRE):

1. Record exact interpreter, Git revision, command and synthetic input.
2. Remove unrelated records, metadata or the CLI when they are not necessary; for a file-side-effect defect keep the real file boundary.
3. Rerun after each reduction and ensure the same violated requirement still appears.
4. Read traceback frames from outer call to innermost failure. A symptom at the CLI is not necessarily the underlying defect. For silent failure, compare expected and actual values/state directly.
5. Capture the first observed violated invariant and the specific code location; explain the mechanism, not only the line number.
6. Document the hypothesis rejected or confirmed. If you cannot reproduce, report that rather than guessing.

Minimum evidence: four incident records; at least one live breakpoint with call-stack and local-state inspection, one actual exception traceback, one silent-state investigation and a runnable MRE for each distinct root cause. Different incidents may share a transcript only if the evidence clearly supports both. Use `logging` for a stable diagnostic event at the CLI boundary and show a test that it contains no raw synthetic marker. Full traceback capture is appropriate for local synthetic investigation; do not put raw exception messages or source payloads into the public CLI diagnostic. The current CLI event is intentionally minimal, not a complete operational logging design.

### 7.4 Milestone 4: repair independently

Make the smallest justified correction for each root cause. Preserve the public interfaces and intended contracts. Do not add new features while fixing defects. Do not edit expected results, replace a real transformation with a mock, suppress a required exception, skip a failing test, or catch broad `Exception` just to turn red into green. The solution code is intentionally not supplied here.

After each change, run its targeted regression, relevant historical cases and then the whole suite. If another test remains red, retain it and investigate. If a test unexpectedly becomes green before the intended correction, explain the dependency between defects rather than claiming an independent fix. Review the diff, ensure no test was weakened and preserve the red test evidence. At the final repair checkpoint, commit only the justified source changes (if you added tests during investigation, commit those separately before final green evidence). Compare against the red revision using the real revision IDs:

```sh
git diff -- quantity_transform.py file_adapter.py quantity_cli.py
python -m pytest -q --junitxml=evidence/green.xml
git add quantity_transform.py file_adapter.py quantity_cli.py
git diff --cached
git commit -m "Correct verified transformation and output defects"
git rev-parse HEAD
git status --short
```

Do not assume a successful Git commit means the source works. Review the actual diff and test inventory. Keep a separate explanatory note for each repaired behavior.

## 8. Build the independent verification suite

### 8.1 Minimum requirement-based test plan

The following is a **proposed plan**; you implement the tests and record the real results. Keep the historical cases. Additional cases should be distinct and traceable to risks rather than duplicates added for an impressive count. Multiple related assertions are appropriate where they verify the same behavior and state.

| Test ID | Level | Setup and input | Independent expected observation | Requirement |
|---|---|---|---|---|
| U01 | Unit | Quantities 0, 1, 99, 100 | Original exact integer, new dictionary | R01–02 |
| U02 | Unit | -1, 101, -100, 1000 | `ValueError` | R02 |
| U03 | Unit | True, False, 1.0, '1', '', None, [], {} as quantity | `ValueError`, no coercion | R02 |
| U04 | Unit | Missing quantity; record is None, list or string | `ValueError` | R02 |
| U05 | Unit | Valid record with nested metadata and `source` | New dictionary with only quantity; original deeply equal to saved input | R01, R04 |
| U06 | Unit | Invalid record containing `source` | `ValueError` and unchanged input | R04 |
| U07 | Unit | List of three valid records with distinct order and duplicate | Literal result in same order; no shared output dictionaries; input unchanged | R03–04 |
| U08 | Unit | Empty list and invalid top-level types | Fresh empty list; wrong shapes raise `ValueError` | R03 |
| U09 | Unit | Valid first record, invalid middle or last, metadata on both | `ValueError`; every input record unchanged | R04 |
| U10 | Unit | Two invocations using same list | Equal values, distinct output lists and dictionaries; input intact | R03–04 |
| F01 | Integration | Real `valid.json` copied into tmp_path | Count 4, exact parsed fixture result, source bytes unchanged | R05–06 |
| F02 | Integration | Real `invalid.json`, target absent | `ValueError`; target absent; source unchanged | R06 |
| F03 | Integration | Malformed JSON, invalid UTF-8, wrong top-level shape | `ValueError`; target absent | R05–06 |
| F04 | Integration | Missing input | `FileNotFoundError`; target absent | R05–06 |
| F05 | Integration | Valid 65,536-byte JSON and 65,537-byte JSON | Exact limit accepted; excess rejected; no target on rejection | R05–06 |
| F06 | Integration | 1,000 valid records and 1,001 records | Exact limit accepted; excess rejected; no target on rejection | R05–06 |
| F07 | Integration | Valid input, existing target with sentinel bytes | `FileExistsError`; sentinel bytes unchanged | R06 |
| F08 | Integration | Valid input and identical input/output path | `FileExistsError`; original file unchanged | R06 |
| F09 | Integration | Valid input, target inside nonexistent parent | `FileNotFoundError`; no parent created | R06 |
| F10 | Integration | Empty JSON list | Count 0, parsed file equals [] | R03, R06 |
| C01 | E2E | Real child process, valid fixture | Exit 0, stdout `processed=4\n`, no stderr, exact result | R07 |
| C02 | E2E | Invalid record in parsable batch | Exit 2, no stdout, fixed stderr, no result | R06–08 |
| C03 | E2E | Missing file, malformed JSON, existing destination | Exit 2, no stdout, fixed stderr; expected path/byte preservation | R06–08 |
| C04 | E2E | Missing CLI argument | Exit 2, usage diagnostic on stderr, no stdout | R07 |
| C05 | Component | Simulated read failure with `monkeypatch`/Mock | `main` returns 2, event logged, no stdout, no created output | R08 |
| C06 | Component | Simulated unexpected programmer `RuntimeError` | Not swallowed by expected-error handler | R08 |

For F05, start with a valid small JSON string (for example `[]`), append ASCII spaces to exactly the desired byte size, and assert the constructed byte length before writing. JSON permits whitespace after the document. For F06 use fresh record dictionaries for every list entry; avoid shared mutable dictionaries caused by multiplying a one-element list. The oracle for 1,000 records can be a count, plus independently specified expected values for each position or the full expected constant list. Limits are file-adapter requirements; do not accidentally impose them on the pure function's list input.

For U06 and U09 preserve a deep copy before calling the program. An exception is not sufficient evidence of correct rejection if the caller's state was altered. For U07 check identity separately from equality. A successful no-op that returns the original list violates the contract even if the lists compare equal. For file cases use one fresh temporary directory per test. If a target was deliberately created beforehand, the expected state is **unchanged**, not absent.

### 8.2 Fixtures and parameterization

A reasonable pytest layout is to use function-scoped fixtures that return new dictionaries or fresh path pairs. Built-in `tmp_path` already provides a unique temporary directory per test invocation; do not generate fixed shared filenames outside it. A fixture using the original JSON assets can copy them into that directory before running the job. Build paths to the assets relative to the test file, not the current directory. If using `Path(__file__).resolve().parents[1]`, confirm it points at the intended lab root. Don't modify the fixture assets while testing.

A small generic example (not part of the final project solution):

```python
import pytest


@pytest.fixture
def fresh_numbers():
    return [2, 4]


def test_local_numbers(fresh_numbers):
    fresh_numbers.append(6)
    assert fresh_numbers == [2, 4, 6]


def test_other_numbers_are_independent(fresh_numbers):
    assert fresh_numbers == [2, 4]
```

Use `@pytest.mark.parametrize` for groups of equivalent behavioral cases. Avoid using one parameter list whose mutable objects are modified across test invocations. Prefer parameterizing scalar inputs and constructing a fresh record in the body. For an invalid dictionary with nested data, construct it per invocation or deep-copy your own template. Test function names should state behavior and condition; a name like `test_1` loses information when CI reports a failure. Test failure messages should make it possible to distinguish wrong type, wrong value, wrong order, unexpected exception and leaked side effect.

Temporary directory retention is managed by pytest and is not necessarily immediate removal after each test. If the project requires a directory to be removed at a defined point, use `tempfile.TemporaryDirectory` for that specifically owned resource. Never delete pytest's general temp root or a user-supplied directory. For this project use a private disposable parent and clean it only after tests and debugger sessions finish. Keep selected synthetic evidence in `evidence/`, not the temporary resource itself.

### 8.3 Test doubles — one justified dependency failure

A real filesystem read error can be hard to simulate portably: permission tests behave differently for privileged users and across Windows/Linux. For C05 you may replace the `run_job` name **as looked up by** `quantity_cli.main`, using `monkeypatch.setattr` and `unittest.mock.Mock(side_effect=OSError("SYNTHETIC_MARKER"))`. The marker is fictional and must not appear in the log event. Construct a fresh mock for each case and verify one call with the expected `Path` arguments, return status, `capsys` stdout and `caplog` record message. Assert that no output file was created; this is meaningful for the simulated path, not proof of real filesystem behavior. Use `caplog.set_level` for the relevant named logger. Reuse the real integration tests F01–F10 and subprocess tests C01–C04 to verify the actual collaborator and external interface. C06 should use a new failure type and a narrow `pytest.raises(RuntimeError)` check.

Do not patch the transformation itself to return the desired quantity in a test intended to prove transformation correctness. That would verify your mock setup, not the real program. Do not leave patches installed beyond their test; `monkeypatch` restores registered changes at teardown. It cannot automatically roll back arbitrary mutations to nested state or undo actual file writes. Demonstrate patch restoration with a subsequent test that uses the actual collaborator (or an explicit check after `monkeypatch.context()`), and run the tests in both orders. Use only local, synthetic dependency failures; no network requests or external services.

### 8.4 CLI and process safety

To launch a real CLI from a test, use `subprocess.run` with `[sys.executable, str(script_path), str(input_path), str(output_path)]`, `shell=False`, `capture_output=True`, `text=True`, `encoding="utf-8"`, `timeout=10`, and `check=False` so you can assert the exit status yourself. This is a fixed trusted interpreter and script, not shell text constructed from input. Resolve `script_path` from the test file's location. Set the subprocess `cwd` to the private test directory. Test the actual outputs, not simply the absence of an exception. A timeout should fail the test and be investigated, not be swallowed. Do not use this pattern to run arbitrary commands or untrusted scripts. The bounded synthetic program emits small output; capturing arbitrarily large output is unsafe. This test runner timeout is not an application-wide deadline or a process-tree isolation guarantee.

### 8.5 Order-independence and test integrity

Choose at least two tests involving mutable input and at least two involving the simulated failure/real collaborator. Run them in explicit node-ID order and reversed order (replace the placeholder IDs). Then rerun the entire suite. A suite that succeeds only after another test created state has a hidden dependency. Record original and reversed results; two successful orders provide evidence for those cases only, not a proof that every possible order works. Make sure the tests are actually executed, no xfail/skip hides a required case, and the process exits 0. Examine each oracle against the requirements; count distinct collected cases, not just test functions.

## 9. Local quality gate and optional hosted CI

### 9.1 Mandatory local checks

Run these commands in the intended lab environment, after restoring the repaired implementation. The evidence directory should already exist.

```sh
python -m compileall -q quantity_transform.py file_adapter.py quantity_cli.py tests
python -m pytest --collect-only -q
python -m pytest -q --junitxml=evidence/final.xml
git diff --check
git status --short
```

Check the exit code of each command. Compilation is a syntax check, not validation of types, behavior or safety. `git diff --check` detects selected whitespace errors in the current unstaged diff; run `git diff --cached --check` before committing staged changes, or `git diff --check RED_COMMIT GREEN_COMMIT` for the actual recorded source diff. Review the complete code and diff as well. Ruff and mypy are optional if you already have approved versions from M08; record versions, applicable configuration and actual findings if used. Untyped starter functions mean a passing type checker is not a proof of input validation. Do not suppress a finding merely for a green result.

For pytest, exit code 0 means the selected tests passed; 1 means tests failed; 2 interruption; 3 internal error; 4 usage error; 5 no tests collected. Do not treat no collection as success. Read `evidence/final.xml` in an editor or a local XML parser; compare reported test counts, failures, errors and skips with the actual collected inventory. A report file's existence is not a successful gate. Use a new report filename for each run to avoid reading a stale artifact. Do not upload raw logs with unreviewed values or host paths.

### 9.2 Negative control: prove the gate actually rejects a defect

After the green commit and unchanged-test verification, perform a controlled experiment in a separate disposable copy of the repaired source and its tests. Reintroduce **one** previously investigated defect without altering the tests. Run the same pytest command and expect a nonzero status with the relevant regression failing. Record the result, restore the correct source in the disposable copy or discard that copy, and run the original green workspace again. This is a selected defect-detection check, not a mutation-testing score. Never reintroduce a defect in a shared branch or production repository. Keep both source revisions and test hashes so a reviewer can distinguish a real failure from manipulated tests.

### 9.3 Optional CI configuration (after local verification)

If you already have an authorized private GitHub repository and want to practice hosted CI, you may create `.github/workflows/ci.yml` in the **learner workspace**. No hosting is required for acceptance of this local project. The following minimal example is a configuration, not evidence of a successful hosted run. It uses the action major tags for a readable learning example; before enabling, check current official action documentation, organizational policy, approved immutable commit pins and supported runners. Do not add credentials or publish evidence without permission. Review costs and limits; avoid running workflows on untrusted code with secrets. If the workflow or service is unavailable, document the limitation; the local gate remains mandatory.

<!-- lab-file: .github/workflows/ci.yml -->
```yaml
name: Python checks
on:
  push:
  pull_request:
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.13'
      - run: python -m pip install -r requirements-ci.txt
      - run: python -m pip check
      - run: python -m pytest -q --junitxml=results.xml
```

This runs a test step on repository events. An installation error, dependency check failure or nonzero pytest status should fail the job; do not add `continue-on-error` or `|| true`. This workflow writes a report to the runner's workspace but does **not** publish an artifact; inspect logs or use an approved artifact-upload step if you independently need one. Branch protection/required checks must be configured separately by an authorized repository administrator, not assumed from the YAML. If you choose hosted verification, save the real run identifier, commit, interpreter version, job status and test summary. Distinguish configured from executed and locally verified from hosted.

## 10. Safety, troubleshooting, and operational handoff

### 10.1 Risk register for this bounded lab

| Asset or boundary | Risk | Control/evidence | Residual limitation |
|---|---|---|---|
| Caller-owned dictionaries | Accidental mutation or data loss | Deep-copy comparison on success and rejection | Not concurrent access safety |
| Input → decoder | Wrong shape, excessive data, malformed bytes | Bounded read, list limit, explicit validation and boundary tests | Parser depth/hostile input not comprehensively defended |
| Domain → output | Partial or misleading artifact | Complete validation before creation; negative side-effect tests | I/O or crash can leave incomplete output |
| Existing destination | Accidental overwrite | Exclusive creation, sentinel byte comparison | Private single-writer model, not race-proof sandboxing |
| CLI diagnostics | Raw values or personal paths in logs | Fixed event, synthetic marker test | Other framework/debug traces may expose data; private lab only |
| Test runner → child process | Hanging or uncontrolled process | Fixed trusted interpreter/argv, timeout, small output | No generalized process-tree or resource sandbox |
| Dependency installation | Wrong or unapproved package | Exact reviewed pytest pin, approved source, version/dependency record | Full provenance and vulnerability audit deferred |
| Test suite → patch/state | Contamination and false green | Function scope, reversible patches, real tests, alternate orders | Not exhaustive state-isolation proof |

Security scanners, full threat modelling, external-input authorization, advanced secret handling and dependency auditing are future lessons, not requirements to run now. No claim of vulnerability-free or production-ready software is made. Keep debug transcripts local, use synthetic markers only, and review outputs before sharing. If a real secret is accidentally copied into evidence, stop using it, remove it from the shareable copy and follow your authorized credential-revocation and incident process; do not use the secret as a test value.

### 10.2 Common implementation mistakes

| Symptom | Likely investigation | Correct engineering response |
|---|---|---|
| Zero rejected | Compare runtime value with documented inclusive range | Inspect actual branch; regression before repair |
| Boolean appears as a valid quantity | Inspect type, not just equality or printed number | Verify exact domain type; test both booleans |
| Red test never reaches assertion | Setup, collection, wrong import or unexpected earlier exception | Fix reproduction/setup, confirm failure reason |
| Invalid batch raises but output exists | Trace adapter call order and file creation | Verify side effects, not only exception status |
| An existing output is overwritten | Inspect open mode and actual before/after bytes | Keep exclusive destination policy; don't test on personal files |
| Tests pass alone but fail together | Shared input, environment or patched dependency | Fresh fixtures, reversible changes, rerun alternate orders |
| Mock tests pass but real program fails | Mock target/semantic mismatch, missing wiring check | Real filesystem and CLI integration, correct namespace |
| `pytest` command not found | Wrong interpreter or missing environment | Use `python -m pytest`; record environment and remediate |
| No tests collected | Names, testpaths, working directory | Inspect `--collect-only`; do not ignore exit 5 |
| CLI stderr contains usage message | Missing/incorrect arguments rather than job failure | Separate argument and domain error tests |
| CLI returns 2 but destination was present before | Exclusive-create policy or stale experiment artifact | Compare prior bytes, use a new target for new run |
| Failure depends on Windows path behavior | Platform-specific environment or newline differences | Compare parsed JSON or meaningful normalized text; record platform; use pathlib |
| Gate green after removing tests | Test inventory changed or status suppressed | Restore tests, inspect diff and red/green evidence |

### 10.3 Mini runbook to include in learner README

Write a concise operational README for your actual implementation (the separate curriculum `Projects/README.md` is not this file). Include exact commands to recreate the environment, run a valid fixture with a fresh output path, run pytest, interpret exit codes, and inspect evidence. Document the input/output contract, private workspace assumptions, limits, known residual risks, and how to reproduce and correct a failed job.

For an expected failure: check status and diagnostic; do not consume any output if the job failed; distinguish invalid input, read error, output conflict and write error using private controlled reproduction and source inspection. Fix the synthetic input or choose a fresh target only after the reason is known. Never overwrite an existing output to make the retry work. If an interrupted or failed write left a file created by your lab, inspect and remove only that known file or choose a fresh name. No automatic retries; no claim that partial output can be recovered safely. If cleanup or a test is blocked, document it rather than deleting unknown resources. Before closing the project, ensure child processes/debugger sessions ended, remove temporary breakpoints, close files, retain only reviewed synthetic evidence, and discard your disposable experiment directories through the file explorer after verifying their identities.

## 11. Deliverables and evidence packet

Submit the learner workspace privately with the following material. Do not modify the official curriculum tree to include these implementation files. If an approved shared template is available, use it for the corresponding record; otherwise retain the following minimum fields and disclose the template gap.

| Deliverable | Required contents |
|---|---|
| Source and configuration | Repaired `quantity_transform.py`, `file_adapter.py`, `quantity_cli.py`, pytest config, direct dependency pin and actual environment record |
| Tests and fixtures | Historical suite unchanged, added unit/integration/CLI/component tests, deterministic independent expected fixture, test plan with requirement/test IDs |
| `defect-notes.md` | Four incident observations, MREs, actual red failure, debugger/traceback evidence, rejected hypotheses, root cause, focused correction, limitations |
| `README.md` | Setup, usage, architecture, contracts, status, limits, troubleshooting, cleanup and rerun instructions |
| Git evidence | Baseline, red and green revision IDs, relevant diff, unchanged regression tests, review notes; no real personal identity or credentials required |
| Environment evidence | OS, Python and pytest versions, resolved dependencies, pip check, command locations, limitations |
| Test evidence | Collected IDs, red and green logs/JUnit summaries, alternate-order runs, negative control and restored green result; actual expected-vs-observed comparison |
| Design decision record | Why pure domain separated from file I/O, why full validation before output, why real integration complements a mock; alternatives and trade-offs |
| Safety and cleanup record | Synthetic input only, temp ownership, bounded operations, output preservation, no unsupported guarantees, remaining risk and cleanup result |
| Completion record | Acceptance IDs with actual evidence links, reviewer, disposition, independent defence and remediation plan |

Use this evidence record for each material test or command:

```text
Evidence ID:
Requirement / incident ID:
Git revision and file or fixture SHA-256:
Environment (OS / Python / pytest):
Exact command or test node ID:
Expected behavior and oracle derivation:
Observed output / exception / exit status:
Observed output-file and input-state changes:
Test count / failures / errors / skips (where applicable):
Interpretation and limitations:
Follow-up / reviewer:
```

Record a fixture digest by reading the exact bytes with `hashlib.sha256`, not by hashing a path string or a reformatted representation. Use the same approach for tests if helpful. Record observations separately from expected results. Do not copy another person's output and present it as your own; do not invent results when a command was not run. A screenshot can supplement a transcript but cannot replace reproducible commands and source identity.

## 12. Acceptance criteria and completion gate

The following six acceptance IDs preserve the module roadmap's criteria. Additional evidence checks strengthen them without changing their essential meaning. A criterion is PASS only when the actual evidence meets the stated condition. A proposed test, expected outcome, passing historical suite or reading this specification does not count.

| ID | Mandatory acceptance condition | Required evidence |
|---|---|---|
| A09-01 | 0 and 100 accepted; -1, 101 and True rejected, plus the other specified invalid partitions | Unit cases with exact types, narrow exception assertions, parameter IDs, actual results |
| A09-02 | Independently calculated transformed records match; input unchanged | Literal/fixture oracle, order and duplicate preservation, fresh outputs, deep comparisons on success and rejection |
| A09-03 | Red test fails for the intended reason before the fix | Red checkpoint, intended failure per distinct cause, MRE, debugger/stack and root-cause evidence, same test green after focused correction |
| A09-04 | Invalid batch produces no output file | Real file adapter and CLI tests on parsable invalid batch, no side effects, existing destination preservation |
| A09-05 | Fixture cleanup and isolation; correct CLI status and stderr | Temporary-resource records, alternate orders, mocked failure/restoration, real CLI success/failure/usage checks and safe diagnostic |
| A09-06 | Full suite restored green and test counts reviewed | Collected inventory, full-suite status 0, no skipped mandatory cases, JUnit report, unchanged tests, diff and negative control/restored green |

All six are required. Also require R05 file limits, the safe handling of I/O failures within the specified model, documentation and no unauthorized resource access. The project cannot pass if tests were weakened, if a required defect has no intended red evidence, or if a required criterion is not independently demonstrated. Hosted CI, extra lint tools and advanced test methods are not mandatory.

### 12.1 Independent defence (no AI assistance)

Once the green suite is established, the reviewer supplies an unseen invalid or boundary case. Before running the program, predict outcome and type/side effects, then design a focused test, run it, and explain the result. If it exposes a real defect, repeat the regression-first workflow. If not, explain why it passes and what it covers. For a requirement-change exercise, work in a separate private copy: the accepted maximum changes from 100 to a reviewer-selected integer between 10 and 99; zero remains valid. First write the changed specification and new independent boundary tests, identify tests whose requirements genuinely changed, and implement the minimal adaptation. Preserve the original project revision and its original test evidence. Requirement changes are not excuses for weakening tests during the original repair. Do not ask AI for the answer, debugging diagnosis, generated tests or implementation during this exercise. A reviewer may ask follow-up variations but must not disclose their solution in advance.

### 12.2 Assessment rubric (instructional, not a universal industry metric)

| Competency | Points | Evidence |
|---|---:|---|
| Contracts and independent test oracles | 15 | R01–R08, predictions, test matrix and correct scope |
| Boundary, invalid and exception tests | 15 | A09-01 and rejection/shape cases |
| Reproduction, debugging and root cause | 20 | Intended red tests, MREs, stack inspection and explanations |
| Focused repairs and test integrity | 15 | Source-only corrective diff, unchanged red tests and green result |
| Integration, isolation and CLI | 15 | Real I/O, no output on rejection, mock boundary, order checks |
| CI, reproducibility and documentation | 10 | Local gate, negative control, environment/evidence, runbook |
| Independent defence | 10 | Unseen case and changed maximum without AI |
| **Total** | **100** | |

Award points according to demonstrated evidence, not effort or file size. A proposed instructional passing threshold is 80/100, **plus** all six mandatory acceptance criteria, correct file-limit behavior, safe execution and independent defence. The threshold is not a substitute for those gates. A mandatory failure or unsafe execution cannot be compensated by other points. Record PASS only after independent review, NEEDS REWORK for a remediable deficiency, BLOCKED for unavailable required environment, evidence or permission. For rework identify the linked lesson, repeat the targeted activity using a fresh case, rerun the full suite and submit updated evidence. Do not claim the whole module is complete until its separate completion gate has been met.

## 13. AI-assisted coding policy and professional review

You may use AI after your independent first attempt to ask for conceptual explanations, alternative debugging hypotheses or review of an already written test. Do not paste sensitive information or your environment dump. Record what AI proposed and what you actually verified. Reject suggestions that change expected values without a requirement change, delete or skip tests, mock the code under test, broaden exception handling to hide a failure, or run commands outside your workspace. Check each proposed change using an independent oracle, actual source diff, targeted test and full-suite run. Do not accept an AI statement that the project is correct, secure or complete as evidence. You must be able to explain every changed line and each assertion without AI. The independent defence in §12.1 is entirely no-AI.

Before submission, perform a small professional code review:

- Does each correction address the demonstrated underlying cause rather than a symptom?
- Do the added tests meaningfully detect the original defect, and do historical tests remain unchanged?
- Are inputs validated explicitly? Is zero preserved and bool excluded? Is rejection free of caller mutation and invalid-input file creation?
- Does the real integration suite cover parser/file/wiring behavior the mock cannot establish?
- Are paths, processes and test resources private and bounded? Are diagnostics safe and limitations explicit?
- Does the local test command propagate failures, including no tests collected? Are reports and revision IDs traceable?
- Are all assumptions and unverified areas honestly documented? Can you explain the trade-offs in one short technical walkthrough?

## 14. Transfer to later engineering projects

The project develops reusable engineering judgment. In `03-data-quality-and-transformation-pipeline`, reuse validation before output and independently calculated data oracles. In `04-rule-based-risk-review-engine`, reuse inclusive boundary reasoning, testable contracts and regression checks. In `06-reusable-python-validation-library`, reuse public behavior checks and precise exception testing. Future data-engineering and ML work should use the same approach for schema/preprocessing errors, feature-value preservation and pipeline wiring; future DevOps work should propagate test failure status and preserve evidence. Generative AI and agent engineering will need controlled adapter simulations and real contract checks as well, but probabilistic model quality, online evaluation and external-service reliability are not established by this local deterministic lab.

## 15. Before proceeding

Use the project orientation in `Projects/README.md` when it is available, and consult the module's `completion-gate.md` after completing the independent project. This specification does not replace either document. The next scheduled curriculum file is the project-directory README. The learner's project is complete only after actual execution, acceptance evidence and independent defence, not merely after the specification has been provided.
