# Regression-Test-First Bug Fixing and Basic CI Checks

**Module:** `09-Testing-and-Systematic-Debugging/`  
**Subcategory:** `SC04-Regression-First-Fixing-and-CI-Checks/`  
**Lesson:** 10 | Scheduled file 10/16 in Module 09, 10/69 in C05 (scheduled inventory)  
**Level:** Beginner to intermediate engineering practice  
**Environment:** Python 3.13, pytest 9.0.2, Git, local terminal; optional GitHub Actions, Ruff and mypy  
**Study plan:** Approximately 3–4 hours plus independent practice. Work in a disposable local repository, not the curriculum repository.

## 1. Purpose and learning outcomes

You can now write tests, inspect a call stack, minimize a failure, test exceptions, replace collaborators appropriately and isolate filesystem and environment state. This lesson connects those abilities into one professional engineering workflow: when someone reports a defect, turn the report into repeatable evidence, correct its actual cause, protect the behavior permanently and establish an automated check that rejects an incorrect revision.

Imagine a data transformation service that rejects a valid measurement of zero. A developer changes the code and tells the team that the issue is solved. How can a reviewer know? Running a single successful example is not enough. The reviewer needs evidence that the original failure was reproduced, that the correction satisfies the agreed requirement, that previously working behavior remains intact and that another developer can reproduce the result. A repeatable check must also fail when a future change reintroduces the defect.

After this lesson you should be able to:

- Translate a defect report into a precise behavioral contract and independent expected result.
- Write a regression test before modifying defective application code, and distinguish an intended assertion failure from an unrelated error.
- Apply root-cause investigation, minimal correction and targeted/full-suite verification without weakening tests.
- Explain red–green–refactor, distinguish regression-first bug fixing from general test-driven development (TDD), and review a change using Git.
- Explain CI events, workflows, jobs, runners, steps, status checks, artifacts and required merge checks at a foundational level.
- Interpret pytest exit codes, collection counts, skips, setup failures and JUnit XML reports; propagate failures correctly.
- Configure a simple clean-environment test job, reason about version pins and identify when optional format, lint and type checks are appropriate.
- Demonstrate locally that a known defective revision fails the same test gate used by a proposed CI workflow.
- Document evidence and limitations, independently defend AI-assisted changes, and prepare for the module's integrated project.

The lesson does not teach production deployment, release orchestration, advanced pytest hooks, formal mutation scores, runtime matrices or comprehensive CI/CD security. Those belong to later modules and disciplines. A successful local test is not a production-readiness guarantee.

## 2. Prerequisites and readiness diagnostic

| Prerequisite | What you must be able to do | Revision if needed |
|---|---|---|
| M01–05 | Trace conditionals, functions, lists/dicts and invariants; independently compute results | Preconditions, functions and collection processing |
| M06–07 | Explain `ValueError`, resource cleanup, JSON, standard streams and process exit status | Exceptions, files and CLI lessons |
| M08 | Use a virtual environment, install reviewed dependencies, inspect Git status/diffs and commits | Package setup and Git lessons |
| M09 SC01 | Write named AAA tests, parametrization, boundary tests and `pytest.raises` | Files 01–04 and 08 |
| M09 SC02–03 | Inspect tracebacks, reduce a failure, select real vs fake dependency, isolate temp data | Files 05–07 and 09 |

Before starting, answer without AI:

1. For the existing `transform_quantity` contract (integer 0–100 inclusive, booleans excluded), is zero valid? Why is `if not quantity` not an adequate validity check?
2. What is the expected output for `[{"quantity": 0}, {"quantity": 100}]`? Derive it from the contract, not from the code.
3. What is the difference between a failing assertion and a test that never ran because its fixture could not start?
4. How would you verify that the caller's list was not mutated? Where should a temporary JSON file live?
5. What does a nonzero process exit code indicate to an automated runner? How would you see the current Git diff?

Check answers using the prerequisite lessons. If you cannot answer 1–2, revise File 04; 3–4, revise Files 02, 03, 08 and 09; 5, revise Modules 07–08. Do not proceed to the integrated lab before you can explain all five. Use the theory → prediction → guided execution → independent variation → evidence cycle throughout this file.

## 3. Defect reports and regression-first reasoning

### 3.1 Vocabulary

| Term | Meaning in this lesson |
|---|---|
| Requirement | A behavior the system is expected to provide, including failure behavior. |
| Defect | A flaw in implementation or another artifact that can cause behavior to violate a requirement. |
| Failure | An observed discrepancy between required and actual behavior under particular conditions. |
| Regression | Previously established behavior becomes incorrect after a change. |
| Regression test | A repeatable check that protects previously established behavior; it may have been written for a historical defect or for an existing requirement. |
| Test oracle | Independent basis for determining what the result should be. |
| Reproduction | Specific inputs, environment and steps that reliably expose the observed failure. |
| Root cause | The underlying condition responsible for a failure, supported by evidence rather than speculation. |
| Baseline | Known revision, test inventory and outcomes before a proposed change. |
| Negative control | An intentional, bounded defect or condition that should cause a test to reject the implementation. |
| Corrective change | A code change intended to restore the agreed behavior, not to hide its failure. |
| Test gate | A policy and mechanism that disallows progression when required checks fail. |

An old bug is not necessarily a regression: perhaps zero has never been supported correctly. Even then, once its intended behavior is established, a test that guards it after correction belongs in the regression suite. Regression testing is broader than repeating a set of historical bug tests: your ordinary boundary and integration tests also protect established behavior when changes occur.

### 3.2 Testing versus debugging versus fixing

Testing asks, “Does this observation match the contract?” Debugging asks, “Why does it not match?” Fixing changes the implementation or other faulty artifact to restore the contract. These activities reinforce one another but are not interchangeable.

For example, a CLI may return exit code 2 for an input that should succeed. That is an observed failure at the interface. The underlying exception might come from `transform_quantity`, the JSON parser, or a bad argument. A traceback or a reduced call can isolate the relevant branch. Changing the CLI to always return 0 would conceal the failure, not correct the domain behavior. A regression test must verify the correct data as well as success status.

### 3.3 Why put the regression test first?

A new test that only runs after a fix may pass even on the defective implementation. It may never exercise the failing condition. You need two observations using the same oracle: failure on the known defective revision for the intended reason, then success on the corrected revision. Capture the failure before editing the implementation. Verify that the old revision really reaches the behavior in question.

```text
Contract + reported failure
          |
          v
Reproduce in controlled workspace ---- cannot reproduce? ----> record uncertainty, gather evidence
          |
          v
Write focused regression test using independent expected result
          |
          v
RED: test fails for intended reason? ---- no ----> repair test/setup or revisit hypothesis
          |
          v
Investigate causal mechanism -> make smallest justified correction
          |
          v
GREEN: targeted regression passes? ---- no ----> investigate, do not weaken oracle
          |
          v
Full suite + inspect diff + check collection and report
          |
          v
Optional behavior-preserving refactor -> rerun tests
          |
          v
CI verification of candidate revision -> review / merge policy
```

“Red” is not a goal in itself. If your test fails because `quantity_transform` cannot be imported, you have not established that zero is incorrectly rejected. If it fails because your expected value is wrong, fix the test according to the contract and rerun on the defective code. If the test already passes, inspect the collected node ID, input, oracle and revision. Sometimes the report was mistaken or the problem was fixed elsewhere; do not manufacture a failure to satisfy a ritual.

### 3.4 Red–green–refactor and change management

In TDD, tests frequently precede new feature implementation; a red test expresses a missing behavior, a green implementation satisfies it, and refactoring improves structure while preserving behavior. Regression-first bug fixing applies the same feedback loop to an already observed defect. The important distinction is purpose: a new feature changes the agreed behavior; a defect fix restores it. Obtain agreement on ambiguous requirements before changing either tests or implementation.

A minimal correction is the smallest *coherent* change that addresses the cause. It is not necessarily the fewest characters. If several boundary adapters violate the same contract, a shared validation fix may be more appropriate than many workarounds. Avoid unrelated renames, automatic broad formatting, dependency upgrades and new abstractions in a defect-only change. If a refactor is justified, separate it from the correction where practical and test again. Do not merge a deliberately red commit into a shared protected branch; local commits or evidence snapshots can capture the red phase on a private branch.

### 3.5 A worked reasoning example

Suppose the contract is “nonnegative integer quantity, maximum 100.” A defective conditional is `if not 0 < quantity <= 100: raise ValueError(...)`. For quantity 0, `0 < 0` evaluates to false. The chained comparison is therefore false, `not` makes it true and the exception is raised. For quantity 1 the comparison succeeds. For -1 and 101 it fails, which is correct. A targeted correction changes the strict lower bound to inclusive `0 <= quantity <= 100`. Do not delete the entire range check: that would accept 101 and -1. Do not change the type check to `isinstance(quantity, int)` without revisiting the boolean rule: `bool` is a subclass of `int`, and the contract specifically excludes it.

| Quantity | Required | Defective range expression accepts? | Corrected accepts? |
|---:|---|---|---|
| -1 | Reject | No | No |
| 0 | Accept | No | Yes |
| 1 | Accept | Yes | Yes |
| 100 | Accept | Yes | Yes |
| 101 | Reject | No | No |

These are predictions; in the lab you will observe the actual results. The table assumes the exact integer type check has already succeeded. A test of only 1 and 100 would miss the original defect. A test of 0 alone would miss removal of the upper bound. Requirements, not number of tests, determine useful coverage.

## 4. Designing trustworthy regression evidence

### 4.1 Start with a defect record

A usable report includes: affected behavior, expected versus actual outcome, input (small synthetic reproduction), version/revision, execution command, frequency, relevant environment, impact, and unknowns. Avoid raw production payloads, access tokens, personal data and entire environment dumps. In real teams, the severity of a data-loss bug depends on where the data is used; do not invent impact metrics.

Example record `QTY-001`:

- Expected: zero quantity is accepted, retained exactly and appears in the resulting list.
- Observed symptom in the exercise: `ValueError` from quantity validation and the CLI exits unsuccessfully.
- Input: a single synthetic record `{"quantity": 0}`.
- Affected component: pure domain transform, with downstream CLI impact.
- Hypothesis: the lower comparison is exclusive. Verify from code and reproduced behavior; the report is not proof of the cause by itself.
- Non-goals: redesigning the JSON reader, changing allowed fields, changing type policy or adding a new output schema.

### 4.2 Choose the right test level

Use the smallest stable test that detects the causal defect. A unit test of the pure function quickly identifies the zero boundary. A CLI-level check of the same user-visible failure verifies that parsing, transformation, exit status and result serialization work together. You do not need to duplicate every input at every level; keep richer domain cases at the cheaper level and select broader cases where wiring or side effects matter.

| Risk | Evidence | Why |
|---|---|---|
| Zero lost by comparison | Unit regression, literal expected dictionary | Fast, isolates cause |
| Valid zero never reaches output | E2E local CLI fixture, parsed JSON plus exit code | Exercises actual wiring |
| Invalid quantity accepted | Existing boundary tests | Protects rejection behavior |
| Invalid row silently dropped | Batch and CLI failure tests | Protects all-or-error contract |
| Unexpected input mutation | Compare independently recorded original | Protects caller state |
| Test no longer discovered | Collection inventory and gate exit status | Detects missing evidence |

### 4.3 An oracle must be independent

A weak test calculates its expected output by calling the same function as its actual output. Both are wrong together. Another weak test only asserts that some result exists. For this lab, `{"quantity": 0}` is derived from the requirement and can be written literally. Assert type where relevant: in Python `False == 0` is true, so checking equality alone may not verify integer type. Reject a bool explicitly and test the exact output type for the normal and regression paths.

Exception tests should check the relevant operation only. A broad expected exception could accidentally match an unrelated setup failure. A genuine error in the test is different from a rejection that the contract requires. An expected `ValueError` is success for an invalid-input test when it occurs in the intended scope. The same exception for valid zero is failure.

### 4.4 What to preserve during correction

Before the fix record the test file hash or Git revision, collected node IDs, failing outcome and exact expected behavior. After the fix use the same test file and input. A legitimate test change may be needed when a requirement is corrected or a test itself is defective, but document and review that separately, and establish the red evidence again. Do not silently remove cases, mark them skipped or `xfail`, broaden exceptions, mock the function under test, disable collection, or regenerate expected output from the implementation. An expected failure marker is useful for documented outstanding work in some projects but is not evidence that a required regression has been fixed.

## 5. G1 — prepare a safe, reproducible local repository

**Objective:** create a repeatable baseline with Git and pinned test dependencies. **Difficulty:** beginner/intermediate. **Prerequisites:** Section 2, M08. **Tools:** a supported CPython 3.13 installation, Git, pytest 9.0.2. **Constraints:** no production services, admin permissions, secrets or real data; work inside a newly created private directory, and keep the lab separate from all actual project repositories. No remote is required for local practice.

Create a new directory `m09-regression-lab` using your file manager or terminal (`mkdir m09-regression-lab`, then `cd m09-regression-lab`). Confirm `pwd` or `Get-Location` points to that new directory. Do not use an existing directory of that name containing important files. Initialize a repository only there:

```sh
git init -b main
git config --local user.name "Local Lab"
git config --local user.email "lab@example.invalid"
python --version
python -m venv .venv
```

Activate on Linux/macOS with `source .venv/bin/activate` (Bash/Zsh), or on Windows PowerShell with `.\.venv\Scripts\Activate.ps1`. If execution policy prevents activation, do not change system-wide policy; use `.venv\Scripts\python.exe` explicitly instead of `python`. Verify that your interpreter is 3.13 before continuing; use your installed version-specific command if needed to create the environment. A virtual environment isolates installed Python packages; it does not sandbox filesystem or network access.

Create these files in the lab directory. Code blocks with named paths below are complete file contents. All proposed lab files are temporary practice artifacts, not additions to the curriculum tree.

```text
m09-regression-lab/
  .gitignore
  requirements-ci.txt
  pyproject.toml
  quantity_transform.py
  quantity_cli.py
  inspect_report.py           # optional local report reader, add in G5
  tests/
    test_quantity.py
    test_cli.py
    test_regression.py        # add only after initial baseline
  .github/workflows/ci.yml    # optional hosted workflow, after local verification
  .venv/                      # local only
  evidence/                   # local only; create when needed
```

<!-- lab-file: .gitignore -->
```gitignore
.venv/
__pycache__/
.pytest_cache/
.ruff_cache/
.mypy_cache/
evidence/
.env
```

<!-- lab-file: requirements-ci.txt -->
```text
pytest==9.0.2
iniconfig==2.3.0
packaging==25.0
pluggy==1.6.0
Pygments==2.20.0
colorama==0.4.6; sys_platform == "win32"
```

This is a version-pinned dependency list for the Python 3.13 lab, including pytest's transitive dependencies on the intended platform. It is not a hash-locked or independently security-audited artifact set. A real repository should use its approved lock workflow from M08, verify package provenance and integrity, review transitive changes and record installation evidence. Do not treat old pins as an instruction to use vulnerable packages indefinitely. If a required package cannot be obtained from an approved source, record a blocker instead of choosing an arbitrary alternative package.

<!-- lab-file: pyproject.toml -->
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--strict-config", "--strict-markers", "--disable-plugin-autoload"]

[tool.ruff]
target-version = "py313"
line-length = 88

[tool.mypy]
python_version = "3.13"
```

From the new environment, install the reviewed dependency list using your approved index policy. Network access is only needed for this setup step if the reviewed wheels are not locally available. No credentials are required for the public-package lab. Do not paste index credentials into logs.

```sh
python -m pip install -r requirements-ci.txt
python -m pip check
python -m pytest --version
python -m pip --version
```

Expected: installation succeeds, dependency consistency check reports no broken requirements and pytest reports 9.0.2. Record actual versions (including Python patch version), OS and Git revision. `pip check` checks installed dependency requirements; it is not a vulnerability or provenance scanner. For an approved offline wheelhouse use `python -m pip install --no-index --find-links=wheelhouse -r requirements-ci.txt` only if you already have reviewed compatible artifacts there. A pin identifies a version, not the exact bytes or trustworthiness of every distribution.

`testpaths` limits default collection to `tests` when run from the root; strict config/markers catch selected mistakes; disabling plugin autoload reduces interference from unrelated installed plugins. Explicitly loaded plugins may still run. Remove inherited `PYTEST_ADDOPTS` and `PYTEST_PLUGINS` from the lab shell if set by another project, or start a clean terminal; do not dump their values. Check `python -m pytest --collect-only -q` instead of assuming all intended tests ran. A configuration file is executable-policy input: review changes to it as carefully as tests.

**Acceptance for G1:** correct interpreter, approved dependencies, clean `pip check` or documented blocker, no other repositories modified. Save versions and initial `git status`. No assessment credit for installation alone.

## 6. G2 — integrated application contract and deliberately faulty baseline

**Objective:** establish a reproducible existing behavior baseline and expose a missing boundary check. **Difficulty:** intermediate. **Prerequisites:** G1 and M09 Files 01–09. **Architecture:** pure domain function plus a small real JSON file/CLI adapter. The input limit and adapter are lesson-specific; they are not changes to the earlier domain contract or the module project's specification.

```text
Synthetic JSON file -> quantity_cli.py -> transform_batch -> transform_quantity
                             |                                     |
                       input/exit policy                    domain validation
                             |
                         stdout / stderr
```

### 6.1 Requirements and independent test plan

| ID | Required behavior |
|---|---|
| R1 | `transform_quantity(record)` accepts dict records with an exact `int` quantity in [0,100], returns a new dict containing only `quantity` with its original value. Extra fields are ignored. |
| R2 | Non-dict record, missing quantity, non-integer (including bool), below-zero or above-100 quantity raises `ValueError`. |
| R3 | `transform_batch(records)` accepts a list, preserves order, yields a new list of new result dictionaries; empty list is allowed. Reject the entire batch if any record is invalid. No mutation of input. |
| R4 | CLI accepts exactly one input path in the privately owned lab, reads at most 4097 bytes to enforce a 4096-byte limit, decodes UTF-8 and parses JSON. A list with at most 20 records is required. No external data, no file writes by the application. |
| R5 | On success CLI returns status 0, writes a JSON array plus newline to stdout and no stderr. On documented invalid input, bad path or missing argument, status 2, no stdout and a generic diagnostic on stderr. Unexpected programmer errors are not converted to success. |

This is a local controlled program, not a secure public file service. The path is deliberately supplied by a trusted learner and restricted operationally to the lab. It does not enforce a hostile path allowlist. The byte cap bounds read size, not every possible parser/OS risk; no untrusted or pathological inputs, symlinks, device files or network files are permitted. Domain functions retain the earlier contract without a batch-size cap; only the CLI adds the small exercise bound.

Plan tests before running the baseline. In the baseline we intentionally omit zero (a teaching reconstruction of incomplete historical coverage); the later regression tests add it permanently. Do not imitate this omission in a new real system.

| Test phase | Cases and expected results |
|---|---|
| Existing unit | 1 and 100 accepted, -1 and 101 rejected; true, false, text, missing and non-dict rejected; empty list accepted; valid list order and freshness; invalid later row rejects without mutation; wrong container rejected. |
| Existing CLI | Valid JSON `[1,100]` as records returns matching data, invalid later row rejects, malformed JSON rejects, missing file rejects, missing argument rejects, 21 rows rejects, >4096 bytes rejects. |
| New regression | Unit zero returns `{"quantity": 0}` with exact int and unchanged original; CLI zero followed by 100 succeeds and returns both records. |

### 6.2 Deliberately faulty implementation

Create the first version of `quantity_transform.py` exactly as shown. The defect is a controlled one-line modification of the corrected function taught in earlier files; it exists only in this private lab.

<!-- lab-file: quantity_transform.py (faulty baseline) -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not 0 < quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

The type policy is unchanged. Only the lower limit is wrong. `transform_batch` builds a new list and does not modify the caller's records; if a later record fails, it does not return a partial list. The adapter must also avoid printing partial output.

<!-- lab-file: quantity_cli.py -->
```python
import json
import sys
from pathlib import Path

from quantity_transform import transform_batch

MAX_BYTES = 4096
MAX_RECORDS = 20


def load_records(path):
    with path.open("rb") as handle:
        raw = handle.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError("input too large")
    records = json.loads(raw.decode("utf-8"))
    if not isinstance(records, list) or len(records) > MAX_RECORDS:
        raise ValueError("invalid batch size or shape")
    return records


def main(argv):
    if len(argv) != 1:
        print("usage: quantity_cli.py INPUT_JSON", file=sys.stderr)
        return 2
    try:
        records = load_records(Path(argv[0]))
        result = transform_batch(records)
    except (OSError, ValueError):
        print("input rejected", file=sys.stderr)
        return 2
    print(json.dumps(result))
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```

`JSONDecodeError` and `UnicodeDecodeError` derive from `ValueError`, so the expected parse/encoding failures are covered by this handler. The `with` statement closes the file even on exceptions. The CLI emits a generic diagnostic for this exercise; debugging happens on synthetic data at the domain boundary. The program does not catch every exception and does not write any output file. The `SystemExit` value becomes the process status. A function's return value is not automatically an OS exit code unless you propagate it at the entry point.

### 6.3 Existing domain tests

<!-- lab-file: tests/test_quantity.py -->
```python
from copy import deepcopy

import pytest

from quantity_transform import transform_batch, transform_quantity


@pytest.mark.parametrize("quantity", [1, 100])
def test_accepts_existing_valid_values(quantity):
    record = {"quantity": quantity, "unused": "synthetic"}
    actual = transform_quantity(record)
    assert actual == {"quantity": quantity}
    assert type(actual["quantity"]) is int
    assert actual is not record


@pytest.mark.parametrize(
    "record",
    [
        {"quantity": -1},
        {"quantity": 101},
        {"quantity": True},
        {"quantity": False},
        {"quantity": "0"},
        {},
        None,
    ],
)
def test_rejects_invalid_record(record):
    with pytest.raises(ValueError):
        transform_quantity(record)


def test_empty_batch():
    assert transform_batch([]) == []


def test_batch_preserves_order_and_input():
    records = [{"quantity": 100}, {"quantity": 1}]
    before = deepcopy(records)
    actual = transform_batch(records)
    assert actual == [{"quantity": 100}, {"quantity": 1}]
    assert records == before
    assert actual is not records
    assert actual[0] is not records[0]
    assert actual[1] is not records[1]


def test_invalid_later_record_does_not_mutate_input():
    records = [{"quantity": 1}, {"quantity": 101}]
    before = deepcopy(records)
    with pytest.raises(ValueError):
        transform_batch(records)
    assert records == before


def test_batch_requires_list():
    with pytest.raises(ValueError):
        transform_batch({"quantity": 1})
```

These are 13 individual unit cases (two accepted, seven rejected, four other behaviors). Parametrization expands cases at collection time. `deepcopy` records a snapshot of this small synthetic input, not an oracle derived from the production algorithm. The rejection checks focus on the public operation. Tests should not assert incidental error-message wording when the contract does not require it.

### 6.4 Existing CLI tests

<!-- lab-file: tests/test_cli.py -->
```python
import json
import subprocess
import sys
from pathlib import Path

import pytest

SCRIPT = Path(__file__).resolve().parents[1] / "quantity_cli.py"


def run_cli(root, *args):
    return subprocess.run(
        [sys.executable, str(SCRIPT), *args],
        cwd=root,
        capture_output=True,
        text=True,
        timeout=5,
        check=False,
    )


def test_cli_valid_batch(tmp_path):
    source = tmp_path / "input.json"
    source.write_text('[{"quantity": 1}, {"quantity": 100}]', encoding="utf-8")
    result = run_cli(tmp_path, str(source))
    assert result.returncode == 0
    assert json.loads(result.stdout) == [{"quantity": 1}, {"quantity": 100}]
    assert result.stderr == ""


@pytest.mark.parametrize(
    "raw",
    [
        b'[{"quantity": 1}, {"quantity": 101}]',
        b"not json",
        b"\xff",
        b"[{}]",
        b"{}",
        b"[" + b'{"quantity":1},' * 20 + b'{"quantity":1}]',
        b" " * 4097,
    ],
    ids=["invalid-later", "malformed", "encoding", "missing", "shape", "rows", "bytes"],
)
def test_cli_rejects_input(tmp_path, raw):
    source = tmp_path / "input.json"
    source.write_bytes(raw)
    result = run_cli(tmp_path, str(source))
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.strip() == "input rejected"
    assert list(tmp_path.iterdir()) == [source]
    assert source.read_bytes() == raw


def test_cli_missing_file(tmp_path):
    result = run_cli(tmp_path, "missing.json")
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.strip() == "input rejected"
    assert list(tmp_path.iterdir()) == []


def test_cli_missing_argument(tmp_path):
    result = run_cli(tmp_path)
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.startswith("usage:")
```

Ten CLI cases are collected: one normal, seven invalid, one missing file and one missing argument. `sys.executable` selects the same interpreter as pytest, avoiding a different Python executable on PATH. The script path is fixed, arguments are passed as a list, `shell=False` is the default, the working directory is privately owned and each child has a five-second timeout. `check=False` is deliberate because some child nonzero statuses are the behavior under test; the assertions still verify the exact status. This bounded child produces small output; `capture_output` is not a general output-size limit. No external services are involved.

### 6.5 Establish and record the historical baseline

Create the `tests` directory and the files above, but do not create the new regression file yet. Run:

```sh
python -m pytest --collect-only -q
python -m pytest -q --junitxml=evidence/baseline.xml
git status --short
git add .gitignore requirements-ci.txt pyproject.toml quantity_transform.py quantity_cli.py tests/test_quantity.py tests/test_cli.py
git diff --staged
git commit -m "Record synthetic baseline with existing tests"
git rev-parse HEAD
```

Expected: 23 collected and 23 pass, report created. `--junitxml` creates parent directories as needed in this configuration. If a command fails unexpectedly, stop and investigate; do not continue to the commit just because the next command succeeds. The Git snapshot is local only. Why can this suite be green when the application is defective? It does not exercise valid zero. The green result says only that the selected examples matched their expected behavior on this revision.

Deliverables: baseline revision, test inventory, test report and statement of untested behavior. In your own words, identify which requirements have only partial evidence. Do not claim R1 is fully satisfied by this baseline.

## 7. G3 — reproduce the defect and write the regression first

**Objective:** produce a red result for the intended bug, not for broken setup. **Difficulty:** intermediate. **Input:** zero quantity; **expected:** preserved integer zero. Work on a local fix branch: `git switch -c fix/qty-zero`. The pre-existing bug should still be present. Do not change application files yet.

### 7.1 Minimal reproduction and hypothesis

At the project root run the following bounded command (the quote style works in Bash and PowerShell):

```sh
python -c 'from quantity_transform import transform_quantity; print(transform_quantity({"quantity": 0}))'
```

Expected: an uncaught `ValueError` with the range diagnostic. The code should reach `transform_quantity`, not fail at import. If your shell quoting behaves differently, create a local temporary Python file containing the import and function call, run it, and remove it once evidence is captured. A CLI symptom is not necessary for the minimal unit reproduction, but keep a separate CLI case to verify the external behavior.

Dry-run the conditional with zero. The value is of exact integer type and the range expression fails only at the lower comparison. You can inspect it in the debugger from File 05 if needed: invoke pytest for the targeted case with `-x --pdb` in an interactive local terminal, use `where`, `up`, `down` and `p quantity` on the relevant frame; quit with `q` when finished. Do not run interactive breakpoints in CI. Capture only synthetic local state. The regression command itself is enough to reproduce the problem; debugger output is supporting evidence, not the fix.

### 7.2 Add two permanent regression tests

Write the expected outcomes from R1 and R5 before reading any fix. In the same lab create:

<!-- lab-file: tests/test_regression.py -->
```python
import json
import subprocess
import sys
from pathlib import Path

from quantity_transform import transform_quantity

SCRIPT = Path(__file__).resolve().parents[1] / "quantity_cli.py"


def test_qty_001_preserves_zero():
    record = {"quantity": 0, "unused": "synthetic"}
    actual = transform_quantity(record)
    assert actual == {"quantity": 0}
    assert type(actual["quantity"]) is int
    assert actual is not record
    assert record == {"quantity": 0, "unused": "synthetic"}


def test_qty_001_cli_preserves_zero(tmp_path):
    source = tmp_path / "zero.json"
    raw = '[{"quantity": 0}, {"quantity": 100}]'
    source.write_text(raw, encoding="utf-8")
    result = subprocess.run(
        [sys.executable, str(SCRIPT), str(source)],
        cwd=tmp_path,
        capture_output=True,
        text=True,
        timeout=5,
        check=False,
    )
    assert result.returncode == 0, result.stderr
    parsed = json.loads(result.stdout)
    assert parsed == [{"quantity": 0}, {"quantity": 100}]
    assert type(parsed[0]["quantity"]) is int
    assert result.stderr == ""
    assert source.read_text(encoding="utf-8") == raw
    assert list(tmp_path.iterdir()) == [source]
```

The unit regression fails with an unexpected application `ValueError` before reaching its comparisons; the CLI regression fails at the expected-success status assertion (actual 2). Both are intended red outcomes because they directly expose the violated contract. An import error or missing fixture would not establish the defect. The test code must not catch the valid-input exception as expected. The CLI's independent expected data prevents a false fix that prints an empty list and returns 0.

### 7.3 Execute the red phase

```sh
python -m pytest --collect-only -q
python -m pytest -q tests/test_regression.py --junitxml=evidence/red-target.xml
```

Expected collection: 25. Expected targeted run: 2 failed, exit 1. Capture the exit status immediately using `echo $?` in Bash/Zsh or `$LASTEXITCODE` in PowerShell (a separate next command); in a script save it immediately rather than losing it after another program runs. If using Windows cmd.exe, inspect `%ERRORLEVEL%` immediately after the Python command. Check the traceback and failing status; do not treat any arbitrary nonzero code as the desired red result.

Then run:

```sh
python -m pytest -q --junitxml=evidence/red-full.xml
```

Expected: 2 failed, 23 passed, exit 1. There are 25 collected cases. Record test identity, assertion or exception, input and actual versus expected behavior. This red phase is the one place where nonzero is expected as part of investigation; it must still be propagated as failure in the automated gate. The other tests show that the environment and unrelated historical cases are functioning.

Record the regression test hash with:

```sh
python -c 'from pathlib import Path; import hashlib; print(hashlib.sha256(Path("tests/test_regression.py").read_bytes()).hexdigest())'
```

Capture the red snapshot:

```sh
git add tests/test_regression.py
git diff --staged
git diff -- quantity_transform.py
git commit -m "Reproduce QTY-001 zero quantity rejection"
git rev-parse HEAD
```

The application diff before this commit should be empty. If local repository hooks prohibit red commits, keep the failing test and captured hash/results outside the protected history instead; do not disable hooks. The purpose is preservation of evidence. Never push this intentionally failing snapshot to a shared main branch.

### 7.4 Falsify competing hypotheses

| Hypothesis | Discriminating observation |
|---|---|
| JSON parser converts zero incorrectly | Pure function call with integer zero fails without JSON; parser is not necessary for failure. |
| CLI chooses wrong path | Pure function fails with no filesystem; valid baseline CLI works. |
| Test oracle expects incorrect behavior | R1 explicitly includes zero; independently derived expected result matches agreed contract. |
| Exclusive lower limit | Inspect exact comparison; zero alone violates it despite valid type. Correct only comparison, rerun unchanged tests. |

These observations narrow the investigation. They do not establish that other defects cannot exist. Root-cause confirmation is stronger when a focused change corrects the red tests and all previous checks still pass.

## 8. G4 — focused correction, green evidence and review

**Objective:** restore specified behavior with minimal change and preserve all existing checks. **Difficulty:** intermediate. **Constraints:** do not alter either regression or historical tests. Use only the private lab.

Replace `quantity_transform.py` with the corrected version below. It is the same domain implementation used in preceding lessons.

<!-- lab-file: quantity_transform.py (corrected) -->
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

The required source diff is:

```diff
-    if not 0 < quantity <= 100:
+    if not 0 <= quantity <= 100:
```

Before doing anything else, predict the two targeted test outcomes. Then run:

```sh
python -m pytest -q tests/test_regression.py --junitxml=evidence/green-target.xml
python -m pytest -q --junitxml=evidence/green-full.xml
python -m pytest --collect-only -q
git diff -- quantity_transform.py
git diff -- tests
git diff --check
```

Expected: 2 passed, 25 passed, 25 collected; exit 0 for both test invocations. `git diff -- tests` should be empty; compare the test hash to the red hash from Section 7. `git diff --check` detects selected whitespace problems, not semantic correctness. A targeted green result alone is not sufficient: an over-broad fix that removes range checking would satisfy zero while violating earlier invalid-value cases. The full suite protects those behaviors.

Run a second order of the files to exercise independence:

```sh
python -m pytest -q tests/test_regression.py tests/test_cli.py tests/test_quantity.py
```

Expected: 25 passed. Passing in two orders is evidence against the particular order-dependencies exercised, not proof of complete isolation. Each child uses its own `tmp_path`, and all fixtures are synthetic. Pytest may retain temporary directories for recent runs; for this disposable lab clean them only if you own the exact paths. Avoid `--basetemp` pointing to any existing valuable directory because pytest can clear it.

Review and commit only the focused correction:

```sh
git status --short
git add quantity_transform.py
git diff --staged
git commit -m "Fix QTY-001 inclusive lower bound"
git show --stat HEAD
git show HEAD -- quantity_transform.py
git log --oneline -3
```

If any earlier test fails, pause the commit, identify whether the failure is related, reproduce it and restore correct behavior without weakening the oracle. `git diff` shows unstaged changes relative to the index, `git diff --staged` staged changes relative to HEAD, `git show HEAD` the committed patch. Untracked files do not appear in ordinary `git diff`; `git status` is essential. A clean working tree does not mean the code is correct, and a commit is not proof of a successful run.

### 8.1 Why not refactor here?

The corrected function is short and cohesive. No refactor is necessary. Red–green–refactor is a useful loop, not a requirement to change code unnecessarily. If you later extract a validation helper for a justified reuse case, rerun the same tests and inspect the behavioral diff independently. Keep unrelated refactoring out of the minimal fix.

### 8.2 Complexity and failure behavior

For the small fixed-field record, lookup and comparison have constant expected time under ordinary Python dictionary assumptions; adversarial or exotic dictionary subclasses are outside this exercise. For `n` ordinary records, batch processing is O(n) time and O(n) output storage, with O(1) auxiliary work per record excluding the output. The range correction does not change complexity. JSON decoding requires work and memory depending on input size/structure; the adapter reads at most 4097 bytes and accepts at most 20 records. A process launch adds fixed but environment-dependent overhead per CLI case. Do not claim speed improvements without a benchmark. M18 and M21 own more advanced resource and performance engineering.

**G4 acceptance:** same two regression tests red before and green after, full 25-test suite green, same test hash, independently justified one-line correction, no unrelated changes, and actual evidence saved. If these conditions are not met, mark NEEDS REWORK.

## 9. Continuous integration from first principles

### 9.1 What CI is and why teams use it

Continuous integration is the practice of integrating small changes frequently and checking the integrated code automatically so incompatibilities are discovered quickly. A CI server is a tool supporting that practice, not the practice itself. In a team, one developer changes a data parser, another updates a caller and a third changes dependency versions. Each may work locally, yet their combination might fail. CI repeatedly creates an environment for the candidate revision and runs agreed checks, producing visible status and logs.

CI is distinct from continuous delivery or deployment. This lesson creates a verification workflow, not a deployment pipeline. Passing it does not release or deploy anything.

| Term | Meaning |
|---|---|
| Event/trigger | An occurrence such as a pull request or push that requests a workflow run. |
| Workflow | Configuration describing jobs, triggers and steps. |
| Runner | Machine/environment executing jobs. |
| Job | Group of steps, usually sharing one runner and workspace. |
| Step | An individual action or command in a job. |
| Check/status | Report of the outcome associated with a specific revision or candidate. |
| Artifact | Stored output such as a test report, useful for later inspection. |
| Required check | Repository rule that must be satisfied before eligible changes can merge. |

```text
Developer -> reviewed commit / pull request
                   |
                   v
          CI workflow on runner
                   |
    checkout -> Python setup -> install pinned deps -> pip check -> pytest
                                                        |           |
                                                        |           +-> JUnit XML
                                                        v
                                            success/failure status
                                                        |
                                   required check + review policy -> merge decision
```

A new runner reduces reliance on local caches, files, credentials and hidden dependencies. It does not make executions automatically deterministic or secure. The runner image, tool versions, dependency index, checkout identity, locale, configuration and test data can all influence results. A workflow that tests an old commit does not validate the newest revision. Required status checks must correspond to the correct candidate and configured trusted status source. Review and branch rules remain separate controls.

### 9.2 Which checks belong in a foundational gate?

A fast gate should protect high-value contracts while giving prompt feedback. For this small program, run dependency consistency and the entire test suite. Also consider code style, lint and static types when the repository has a reviewed policy and tool versions.

| Check | Question answered | What it does not establish |
|---|---|---|
| `python -m pip check` | Do installed distributions meet their declared requirements? | Package provenance, vulnerability absence, behavior |
| `python -m pytest --collect-only -q` | Which tests are selected? | Whether their behavior passes |
| `python -m pytest -q` | Do exercised cases meet assertions and expected exceptions? | Exhaustive correctness |
| `ruff format --check .` | Would formatter change source? | Correctness and security |
| `ruff check .` | Do selected lint rules report violations? | All runtime defects |
| `python -m mypy quantity_transform.py quantity_cli.py` | Does checked annotated code meet type-checker rules? | Runtime data validation or all behavior |

Use optional tools only if already installed through the approved M08 dependency workflow. Record their versions and add them (and transitive dependencies) to the reviewed environment lock before adding them to a required job. Do not install arbitrary versions or enable a new gate without testing its behavior. The core lab deliberately retains the unannotated earlier implementation; mypy's default treatment of untyped function bodies can miss issues, so a strict type gate should follow an intentional annotation effort. `ruff format` modifies code; `ruff format --check` checks without rewriting. Do not use automated fixes or unrelated formatting to bury the defect diff. Optional tool commands here are examples, not required parts of the minimal gate.

### 9.3 Pytest process exit status

A shell starts a process and receives a status when it terminates. Automation normally considers zero success and nonzero unsuccessful. For the pinned pytest 9.0.x baseline:

| Code | Interpretation | Appropriate response |
|---:|---|---|
| 0 | Session completed successfully under its selected tests/options | Inspect count, skip/xfail policy and expected cases; no guarantee of universal correctness. |
| 1 | Tests failed, including some setup/teardown error situations | Inspect detailed report; distinguish application regression from broken test/setup. |
| 2 | Interrupted session, also possible collection error | Review traceback or interruption; do not label the candidate passing. |
| 3 | Internal pytest error | Inspect tool/plugin/environment issue; report blocker. |
| 4 | Usage/configuration invocation error | Correct invocation or configuration. |
| 5 | No tests collected | Investigate discovery and selection; do not treat absence of tests as green. |

Exit meanings can vary with tool version and plugins; check the pinned tool's documentation and actual behavior. A successful pytest run can include skipped or expected-failure cases; a policy requiring all intended cases must check inventory and results, not just exit zero. Skips may be legitimate (e.g., OS-specific behavior) when explicitly justified, but not a substitute for mandatory evidence. In this lab all 25 required cases must execute and pass with no skips or xfails. In later modules learn how to implement richer report gates.

### 9.4 Never hide a failing command

Do not write `python -m pytest -q || true` or add `continue-on-error: true` to a mandatory test step. The former changes a failing shell command into an apparently successful compound command, and the latter changes how the workflow treats a step failure. Similarly, a shell pipeline into a log collector may report the last program's status rather than pytest's unless configured to preserve pipeline failures. A report can be useful even when the job fails. Report publication should not convert the test failure into a pass.

Use the actual test invocation as the gate, with its status preserved:

```sh
python -m pytest -q --junitxml=evidence/ci-results.xml
```

In Bash scripts, if you must collect the return code manually, capture it immediately (`status=$?`) and `exit "$status"` after nonessential reporting; an interactive shell should not be exited merely to see a status. PowerShell script equivalent: `$status = $LASTEXITCODE`, then `exit $status` at the script boundary. Avoid wrapping commands that hide errors. In an ordinary GitHub Actions `run` step, a nonzero exit from the single command already fails that step without a wrapper. A failing setup step should also prevent normal later checks from silently passing.

## 10. G5 — local gate and JUnit XML evidence

**Objective:** demonstrate that the same automated test command fails on the known defective implementation and passes after restoration, and read machine-readable evidence. **Difficulty:** intermediate. **Prerequisites:** G4. **Resources:** private repo, small local data, no hosted infrastructure. **Acceptance:** correct exit status, counts and failure identity, no skipped required cases, exact restoration of fixed code and tests.

### 10.1 Run the local gate

From the fixed revision, run `python -m pytest -q --junitxml=evidence/ci-green.xml`. Expected exit 0, 25 passed. For a controlled negative check, first ensure the fixed source is committed and `git status --short` is clean (ignored evidence is allowed). Temporarily edit only the known comparison back to `0 < quantity <= 100`; do not edit tests, configuration or requirements. This is an intentional private negative experiment, not a production mutation.

Run `python -m pytest -q --junitxml=evidence/ci-red.xml`. Expected exit 1, two intended failures and 23 passes. Inspect both failing IDs. Restore the corrected line manually, compare with `git diff -- quantity_transform.py` (expected empty), and run `python -m pytest -q --junitxml=evidence/ci-restored.xml`. Expected exit 0, 25 passed. If the experiment was interrupted, check `git status` and the actual source before any further run; do not commit the temporary defect. No broad reset or destructive cleanup is necessary.

### 10.2 Read JUnit XML

JUnit-style XML is structured test-report data, not a proof of correctness and not a gate by itself. Typical pytest output includes a `testsuites` container and `testsuite` element with attributes such as `tests`, `failures`, `errors`, `skipped`, time and individual `testcase` entries. A failed case may contain a `<failure>` child; fixture/collection problems may appear as errors. Details depend on configuration and pytest version. Reports can contain sensitive output and paths. Only inspect local synthetic reports, do not publish raw data from real failures. An abruptly terminated process may leave no report or an incomplete one. A report from a previous invocation may be stale; use distinct filenames for evidence or a fresh workspace.

To inspect the three reports, use this complete optional local helper in `inspect_report.py`. It only reads locally generated, bounded trusted lab reports; it is not an untrusted XML parser service or a universal report validator.

<!-- lab-file: inspect_report.py -->
```python
import sys
from pathlib import Path
from xml.etree import ElementTree as ET


def main(argv):
    if len(argv) != 1:
        print("usage: inspect_report.py REPORT_XML", file=sys.stderr)
        return 2
    try:
        with Path(argv[0]).open("rb") as handle:
            data = handle.read(1_000_001)
        if len(data) > 1_000_000:
            raise ValueError("report too large")
        root = ET.fromstring(data)
        suites = [root] if root.tag == "testsuite" else root.findall("testsuite")
        if not suites:
            raise ValueError("no suite")
        for suite in suites:
            fields = {key: int(suite.attrib[key]) for key in ("tests", "failures", "errors", "skipped")}
            print(fields)
            for case in suite.findall("testcase"):
                for kind in ("failure", "error", "skipped"):
                    if case.find(kind) is not None:
                        print(kind, case.attrib.get("name", "unknown"))
    except (OSError, ET.ParseError, KeyError, ValueError):
        print("report unavailable or invalid", file=sys.stderr)
        return 2
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```

Run separately for each generated report:

```sh
python inspect_report.py evidence/ci-green.xml
python inspect_report.py evidence/ci-red.xml
python inspect_report.py evidence/ci-restored.xml
```

Expected summary for green/restored is `{'tests': 25, 'failures': 0, 'errors': 0, 'skipped': 0}`. Red is `{'tests': 25, 'failures': 2, 'errors': 0, 'skipped': 0}` with both named regressions listed (unexpected exception during test call is a test failure). The helper can return 0 while reading a report that contains failures; that means it read the file successfully, not that the tests passed. Never substitute its status for the pytest status. Do not derive global pass counts by summing overlapping aggregate and child suites; the helper supports the simple pytest-generated structure only. A suite with setup or collection errors needs separate interpretation rather than the simple arithmetic `total - failures - errors - skipped` in every possible report format.

### 10.3 Demonstrate an absent test collection

Create a new empty directory named `empty_checks` in the private lab (no files inside). Run `python -m pytest -q empty_checks`. Expected exit 5 (no tests collected). The explicit directory bypasses the normal `testpaths` default. Do not modify testpaths to point there or treat zero collected as success. Delete the empty directory you created if no longer needed. Then rerun the normal gate, confirm it still collects all 25 required cases and passes. This negative control checks the runner's status behavior, not a defect in the transform.

### 10.4 Failure triage

| Symptom | First evidence to examine | Next action |
|---|---|---|
| Failed expected output | node ID, actual/expected, input and revision | Reproduce targeted case, inspect contract and cause |
| Fixture error | setup/teardown traceback | Fix test environment or intended fixture behavior, rerun |
| Import error | first relevant import, interpreter, root, package path | Restore correct environment, verify collection |
| No tests | collection output, testpaths, naming or selection | Restore intended test inventory, not exit masking |
| Dependency install failure | package version and approved source diagnostics | Resolve reviewed dependencies; if unavailable mark blocked |
| Timeout or cancellation | runner/child status, elapsed time, logs | Investigate bounded reproduction; do not silently extend limits indefinitely |
| Local passes, CI fails | revision, platform, versions, config, hidden state | Reproduce the CI conditions; avoid speculative changes |
| Report missing/stale | run identity, timestamps, process status | Re-run in fresh controlled workspace and preserve original uncertainty |
| Flaky result | repeated controlled runs and order/input evidence | Investigate shared state or nondeterminism; don't retry until green and call it fixed |

The local exercise is complete when the red and restored runs match the expected status and report contents, with test and source integrity preserved. No hosted CI account is necessary for this part.

## 11. G6 — configure a basic CI workflow (optional hosted verification)

**Objective:** translate the locally verified test command into a repeatable clean-runner job. **Difficulty:** intermediate. **Prerequisites:** Git, G1–G5, authorization to use a private repository if attempting hosted execution. **Constraints:** no deployment, no secrets, no privileged workflow events, no production infrastructure, no mandatory paid service. The following is proposed configuration; only actual hosted logs can establish hosted execution.

Create `.github/workflows/ci.yml` inside the disposable lab repo after the corrected code is verified. The example targets a GitHub-hosted Linux runner and the exact Python patch used for this course's demonstration. If that patch or runner is unavailable, select a reviewed compatible patch and record the deviation, then rerun tests; do not imply identical environments.

<!-- lab-file: .github/workflows/ci.yml -->
```yaml
name: Python checks
"on": [push, pull_request]
permissions:
  contents: read
jobs:
  test:
    name: Python 3.13 tests
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - name: Checkout candidate
        uses: actions/checkout@v6
        with:
          persist-credentials: false
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.13.5"
      - name: Install reviewed dependencies
        run: python -m pip install -r requirements-ci.txt
      - name: Record interpreter and tool version
        run: |
          python --version
          python -m pytest --version
      - name: Check installed requirements
        run: python -m pip check
      - name: Run tests
        run: python -m pytest -q --junitxml=evidence/ci-results.xml
      - name: Upload synthetic test report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: pytest-results
          path: evidence/ci-results.xml
          if-no-files-found: warn
          retention-days: 3
```

Explanation:

- `on` selects push and pull-request events. The quoted key also avoids generic YAML 1.1 parsers treating `on` as a boolean. Do not use `pull_request_target` to execute untrusted proposed code with elevated permissions.
- `permissions` limits the default token to read-only repository contents for this lab. Checkout does not persist credentials for later steps. Never add production credentials to a test job.
- The runner image and Python version are explicit. A tagged runner image can still change over time; exact Python alone does not make a fully immutable environment. The `uses` entries are documented teaching examples of action major tags, not immutable pins. Before real use, review trusted action releases and use reviewed full commit SHAs where policy requires immutable references. Confirm action/runner compatibility at execution time. Do not invent SHAs.
- Installation uses the same pinned list as G1, not arbitrary latest dependencies. A failure in installation or `pip check` prevents the ordinary test step from running. `run` executes commands in the runner's shell; the pytest command is the required test step and its nonzero status fails the job.
- `always()` requests the report-upload step even after earlier failures; a report may be absent if setup failed. The warning on missing report is diagnostic and does not turn a failed test step into success. A hard timeout or cancellation can prevent artifact delivery; no report is guaranteed. The report contains synthetic data only and is retained briefly.
- The job has a 10-minute limit and needs no service containers, remote database or model API. Actual queue time, cost and runner availability depend on the repository and account. Do not assume unlimited free minutes. Local practice is sufficient if hosted execution is unavailable.

### 11.1 Verify configuration versus execution

First inspect YAML indentation, file path and commands. Verify exact job name, test command, no masking flags, dependency filename and report path. A generic YAML parser can check syntax, not GitHub-specific semantics, availability of actions, permissions or runner scheduling. A configured job is not a completed job.

If you are authorized and choose to use a private hosted lab repository, review the workflow and dependencies first, commit the workflow (and optional inspector if you want it under version control), and push only the corrected revision to the test branch. Configure repository rules to require the actual check emitted by this job for the intended protected branch, and require review where appropriate. The precise UI and rule availability vary by repository settings and plan. Observe a successful run for the tested revision, then create a separate temporary defect branch for a deliberately red run; do not merge it. Inspect the failing test and artifact, correct that branch, observe a successful new check and verify the required-check rule prevents the failing candidate from merging when applicable. Record revision, run ID, job status, report and any bypass rules. A configured rule can be bypassed by certain authorized roles depending on settings; do not claim enforcement without testing your authorized setup. No hosted account, repository creation, permission changes or cost-bearing activity is needed to complete the local demonstration. Mark hosted verification NOT RUN if not attempted.

### 11.2 Reproducibility and engineering costs

Local developer checks are faster to start and easier to debug. CI provides consistent shared evidence and detects clean-environment differences, but startup, installation, network, process creation and artifact storage cost time/resources. For a 25-case suite, prioritize fast deterministic tests; add expensive integration tests only where they catch meaningful risks. As projects grow, use separately justified stages and environments (M20 and DevOps). Do not choose an arbitrary universal coverage or latency threshold. Do not claim that a test pass is a security audit or a production release approval.

**G6 deliverables:** workflow file, explanation of each step, same local test command, hosted status (NOT RUN or actual run evidence). If required actions or lock installation are blocked, record them separately; do not mark them as passed by inspecting YAML. If you change optional lint/type commands, record versions, pin dependencies and demonstrate a negative case before making them mandatory.

## 12. Independent practice — solve without AI first

All exercises use fresh private folders or temporary copies, Python 3.13 and the reviewed pytest environment. Save requirements, independent expected outputs, code, test inventory, red/green evidence, diff, full-suite report and remaining limitations. Keep input sizes under 20 records or 4 KiB as applicable, no network/credentials, and bound subprocesses at five seconds if used. Do not modify the reference lab or curriculum files. Complete solutions are deliberately withheld. The tasks increase in difficulty and prepare for the module capstone. If setup fails, document the blocker and remediate using Sections 2 and 10.

### I1 — Inclusive rating boundary (beginner/intermediate)

**Purpose:** separate correct oracle from defective implementation. Create `rating.py` and `tests/test_rating.py` in a new lab; define `validate_rating(value)` as accepting exact integers 1–5 inclusive and returning the same integer. Invalid values (bool, string, below/above bounds) raise `ValueError`. Start with the controlled defective predicate `1 < value <= 5` after type validation. Independently implement the existing tests (2, 5 accepted and invalid values rejected) and record their outcome before introducing a regression for 1. Do not remove type or upper-bound checks.

Inputs and expected outcomes: 1→1, 5→5, 0/6/True/"1"→`ValueError`. Test both return type and value. Use `python -m pytest -q tests/test_rating.py`; collect before/after and preserve test hashes. **Hints:** (1) inspect exact type, (2) hand-calculate the comparison for the boundary, (3) compare only the predicate after correction. **Acceptance:** expected red reason for 1, unchanged tests green after fix, all listed boundaries protected and no broad validation removal. Explain why equality with `True` would not be enough.

### I2 — Missing versus empty configuration (intermediate)

**Purpose:** test isolation and meaningful regression of a state-dependent behavior. In a new directory, design `resolve_mode(default)` reading a synthetic environment key `M09_FIX_MODE`. Valid modes are `preview` and `write`. When the variable is missing, return the validated default; when it is present but empty, reject with `ValueError`; unknown mode also rejects. Defect starter: a lookup using `os.environ.get("M09_FIX_MODE") or default`. It conflates empty with missing. Implement existing valid/default cases first; then add an independently derived regression for empty, using `monkeypatch` to avoid leaking environment state.

Representative input: missing + `preview`→`preview`; `write` + `preview`→`write`; empty + `preview`→error; invalid default→error even when override is valid (explicit exercise policy). Use a fresh private repo, synthetic values only; never display the full environment. Test absence and empty separately and run the cases in both orders. **Hints:** (1) determine whether the key exists, (2) avoid truthiness as validation, (3) keep default validation independent. **Acceptance:** reproduce the intended failure, preserve prior behavior, verify both orders, and explain how a broad `except Exception` or shared environment mutation could invalidate evidence.

### I3 — CI failure integrity (intermediate)

**Purpose:** detect false-green automation. Create a fresh `tests/test_probe.py` with one contract-derived passing test and one intentional failure against a local synthetic function. Use `python -m pytest -q --junitxml=evidence/probe.xml` to inspect actual failure status and report. In a separate *disposable shell script* demonstrate how explicitly replacing the returned status with 0 would falsely label a failing command as successful; clearly label that script as a deliberately invalid example and never include it in the final gate. Then implement a correct single-command gate and demonstrate it returns nonzero for the same failure. Test an empty selection too. Do not modify test outcomes to obtain green. Finally correct the local synthetic function, rerun the same tests and verify green. Use a new report filename each run.

**Hints:** (1) distinguish application status, pytest status and shell status, (2) capture the process status immediately, (3) compare report and status rather than trusting either alone. **Acceptance:** document observed codes 1/5/0 with appropriate cases, identify false masking, preserve original tests, explain why a report-upload step cannot be the required test check. Optional: outline a read-only hosted job, mark NOT RUN unless actually run. No need to install additional tools.

### P1 — Feature-count quality gate (independent mini-project)

**Context:** a downstream ML feature loader needs a deterministic count summary. A change that loses valid zeros could distort feature quality metrics. This small project is distinct from the forthcoming faulty data transformation capstone; it practices end-to-end regression discipline and basic CI rather than providing its solution.

**Contract:** `summarize_counts(values)` accepts a list of exact integers 0–10 inclusive (max 20 values for this exercise), returns a new dictionary `{"count": n, "total": sum_of_values, "zeros": number_of_zero_values}`. Empty list produces three zeros. Reject invalid list, invalid item, bool or excessive count with `ValueError`; leave input unchanged. For `[0, 2, 0, 10]` the result is `{"count": 4, "total": 12, "zeros": 2}`. For `[2, 10]`: `{"count": 2, "total": 12, "zeros": 0}`. A batch of length 21 must be rejected. Use literal expected outputs derived by hand. Write a small local JSON adapter that reads a synthetic list of at most 4096 UTF-8 bytes from an owned temp directory, prints the summary on success, and emits a nonzero exit plus no result on failure. Choose and document a specific failure status and diagnostics before tests. No writes to external paths or network calls.

**Implementation and test plan:** Create `counts.py`, `counts_cli.py`, `tests/`, a reviewed pinned dependency list and a local Git history in a fresh workspace. Seed exactly one controlled defect that drops zero values when computing count (not total), e.g., an erroneous truthiness filter; the full faulty code is your work. Start with existing cases containing no zero, boundary-invalid cases and empty list. Reproduce a failing zero-containing case and add unit and CLI regressions before fixing. Include mixed values, all-zero, maximum value, invalid boolean, malformed JSON, missing file, 20 and 21 values, and input unchanged on success/failure. Verify exact count and zero count, not only total. Keep tests isolated with `tmp_path` and bound children. Document expected outcomes before implementation. Design a minimal gate running pytest with JUnit XML, then demonstrate its status on the faulty and corrected source; inspect collection, test names and report. Review the diff and record which change addressed the cause. Do not supply a production security claim. The learner may use the earlier local CI template with reviewed adjustments; actual hosted execution is optional and separately recorded.

**Deliverables:** contract/test plan, minimal reproduction, code and tests, red and green logs/status, report summaries, Git revision or immutable source snapshots, test hashes, negative-gate experiment, clean final status, explanation of remaining risks and a five-minute independent defense. **Acceptance:** all contract cases execute, zero is counted and preserved, invalid batch returns no result, tests are unchanged between red/green, full suite passes, gate rejects the intentionally defective variant, and source is restored. No credit for a mocked implementation that avoids the real count behavior. **Graduated hints:** first compute count, sum and zero count manually; next trace how truthiness changes the input population; finally separate validation from aggregation and verify each boundary. Do not consult generated full solutions until you have submitted your own attempt and evidence.

## 13. Engineering applications and AI-assisted code verification

| Discipline | Example regression and corresponding verification |
|---|---|
| Software engineering | An inclusive billing limit is accidentally made exclusive. Protect boundary and rejection behavior with focused tests and review the one-line change. |
| Backend engineering | A valid empty query produces an incorrect HTTP error. Reproduce at the smallest layer and retain an interface test for status and body. |
| Data engineering | A parser drops zero values from a batch. Compare input/output record counts and exact values on deterministic synthetic fixtures. |
| ML engineering | Preprocessing drops valid zero-valued features. Protect feature order, shape and data semantics; separately evaluate model performance where needed. |
| MLOps | A packaging change breaks model artifact loading. Verify the actual local loader, pin the test environment and separate runtime tests from model quality evaluation. |
| Generative AI and agents | A tool adapter maps an error to success. Use a local stub for controlled failures, real parsing and validation, and independent expectations; do not call a paid model for every unit test. |
| DevOps/SRE and AI infrastructure | A status wrapper returns success even when checks fail. Verify the original command status and use the right revision for a required check. Later modules cover platform-scale policy. |

When an AI coding assistant proposes a fix, treat the generated patch, explanation and tests as unverified. A plausible description is not a root-cause finding. Before using AI, state the requirement and hand-compute at least one expected output. Reproduce the issue yourself. Save existing test hashes and inspect Git status. After AI suggestions, compare the complete diff, including tests, lock files, workflow conditions and tool configuration. Ask whether a failing check was removed, skipped, replaced with a mock, widened or masked. Run the old revision with the new regression and the corrected revision with the identical regression in disposable copies. Check collection and report outcomes. Then solve an altered boundary independently without AI; explain every line of your correction and why it does not weaken invalid-input rejection. Do not share secrets or sensitive production traces with an AI tool. Do not execute unreviewed agent commands or install packages merely because an agent proposes them.

A useful independent challenge is to deliberately restore the one-line defect and ask whether the gate rejects it. A passing gate on both variants means the current tests are insufficient for that defect, not that the defect is harmless. This is a focused negative control, not a measured mutation score. Formal mutation testing, coverage tools, runtime matrices and advanced CI quality gates belong to Module 20.

## 14. Knowledge assessment and mastery verification

Answer these questions in your own words before consulting the lesson. No complete answer key is provided before your independent attempt.

1. Distinguish a defect, a failure and a regression using a new example.
2. Why is a failing test written before a correction stronger evidence than a test first run afterwards?
3. Can an unexpected exception count as the intended red result? Give an example and a counterexample.
4. Explain why `0 < quantity <= 100` rejects zero, while removing the range check is an invalid correction.
5. Why does the existing baseline pass? What does 23/23 not establish?
6. What extra evidence does the CLI regression establish beyond the unit test?
7. Why use exact integer type for the quantity contract? What makes `False == 0` relevant?
8. Explain what should be preserved between red and green phases, and when changing a test is legitimate.
9. Explain the differences between `git diff`, `git diff --staged`, and `git show HEAD`.
10. Distinguish a CI workflow, job, runner, step, status check and artifact.
11. What should you investigate for pytest exit codes 1, 4 and 5? Why is exit 0 alone not enough?
12. Explain why publishing JUnit XML does not enforce a merge gate and why stale reports are dangerous.
13. Why should format checks avoid rewriting source during required CI verification? How does type checking differ from runtime validation?
14. What does a pinned dependency list guarantee and what does it not guarantee? Why record the exact interpreter and revision?
15. An AI assistant claims a bug is solved after removing a failing case. Describe an independent verification workflow that could refute that claim.

### 14.1 Evidence packet

Create your own local evidence notes (outside the curriculum repository). Use one record per command. Do not enter expected results into the observed-result field. Save the synthetic input or its hash, the exact source revision or checksum, command, exit code and pertinent stdout/stderr summary. For reports record the relative path, suite counts and any discrepancies. Record actual tool versions, OS, package lock revision and relevant config without disclosing secrets. Keep old red logs even after correction. A missing report or interrupted run must be marked as such.

| Evidence ID | Requirement | Revision and test ID | Expected | Observed / exit | Artifact | Result |
|---|---|---|---|---|---|---|
| E1 | Existing baseline | Fill in | 23 passed | Learner records | baseline.xml | Pending |
| E2 | Zero regression | Fill in | 2 failed for intended cause | Learner records | red-target.xml | Pending |
| E3 | Full red | Fill in | 2 failed, 23 passed | Learner records | red-full.xml | Pending |
| E4 | Focused green | Fill in | 2 passed | Learner records | green-target.xml | Pending |
| E5 | Full green | Fill in | 25 passed | Learner records | green-full.xml | Pending |
| E6 | Test integrity | Fill in | Same hash, test diff empty | Learner records | hash/diff | Pending |
| E7 | Negative gate | Fill in | Exit 1, correct failures | Learner records | ci-red.xml | Pending |
| E8 | No collection | Fill in | Exit 5 | Learner records | command log | Pending |
| E9 | Restored gate | Fill in | Exit 0, 25 passed | Learner records | ci-restored.xml | Pending |
| E10 | Hosted CI (optional) | Fill in | Actual status for candidate | NOT RUN until executed | run ID/report | Pending |

### 14.2 Lesson completion criteria

All mandatory items must be independently demonstrated, not merely checked after reading. The following is the lesson-specific proposed self-assessment; the module-level completion gate remains separate.

- [ ] I can explain the red–green–refactor loop and distinguish test failures, collection/setup failures and expected rejection tests.
- [ ] I recorded the historical baseline and both intended red cases before the fix, with independently derived oracles.
- [ ] I reproduced the underlying cause, applied only the justified correction and verified the unchanged tests against both revisions.
- [ ] I reviewed the source/test diff and collection; full corrected suite executes with no unjustified skips or expected failures.
- [ ] I demonstrated that a deliberately reintroduced defect and empty collection cannot silently pass the local gate, and restored the working source.
- [ ] I can read the report without confusing artifact creation with gate success; I distinguish configured CI from hosted execution and can explain the merge policy.
- [ ] I completed I1–I3 and P1 independently and can defend my solutions, including one changed requirement supplied by a reviewer.
- [ ] I answered the knowledge questions and corrected misunderstandings through new exercises.
- [ ] I documented all outstanding limitations, version deviations and blocked activities, and cleaned up only lab-owned resources after preserving evidence.

If any mandatory item fails, mark NEEDS REWORK and repeat the corresponding guided exercise on a fresh synthetic case. If a required environment is unavailable, mark BLOCKED rather than inventing results. Hosted CI is optional for this lesson; record NOT RUN if not executed. Do not declare learner mastery from a successful run of the supplied code alone. Retain the local evidence securely, and remove your disposable workspace using your file manager only when you no longer need it. If you used a private hosted repository, follow its approved retention and cleanup process; never delete shared resources.

## 15. Summary and subsequent learning progression

The core workflow is requirement → reproduction → independent regression → intended red → root cause → focused fix → targeted green → full suite → diff review → repeatable check. A red result must have the correct reason; a green result must preserve the oracle and the inventory. A test report explains selected outcomes but does not replace a nonzero exit code. CI makes checks repeatable on candidate revisions; branch policy and review determine merge eligibility. None proves total correctness or production readiness.

This is the final numbered lesson in Module 09. The next scheduled curriculum file is `Projects/01-debug-and-test-a-faulty-data-transform.md`. Apply the complete testing and debugging sequence independently there: define the transformation contract, reproduce controlled defects, create meaningful failing regressions, investigate using debugger/trace evidence, correct and verify without weakening tests, and record results. The project specification and its acceptance criteria are separate from this lesson's guided lab. After the module project and completion process, Module 17 builds upon these techniques for defensive security tests, Module 18 for operational reliability and Module 20 for advanced verification architecture.
