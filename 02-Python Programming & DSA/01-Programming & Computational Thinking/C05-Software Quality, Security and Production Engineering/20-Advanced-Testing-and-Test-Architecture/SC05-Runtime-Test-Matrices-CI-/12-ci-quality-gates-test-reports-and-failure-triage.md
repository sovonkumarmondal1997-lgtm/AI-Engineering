# 12 — CI Quality Gates, Test Reports and Failure Triage

**Discipline:** 02-Python Programming & DSA/  
**Stage:** 01-Programming & Computational Thinking/  
**Category:** C05-Software Quality, Security and Production Engineering/  
**Module:** 20-Advanced-Testing-and-Test-Architecture/  
**Subcategory:** SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/  
**Lesson:** 20.12 | Category position: 64/69 | Module position: 12/17  
**Level:** Intermediate — integration of previous testing, security and production habits.  
**Teaching environment:** CPython 3.12/3.13 targets; pytest 9.0.2 and Coverage.py 7.13.3; optional-to-local but mandatory-to-proposed-full-pipeline tools in §8.  
**Suggested effort:** 6–9 hours plus independent exercises and any environment remediation. All thresholds and time budgets in this lesson are teaching policy, not industry-wide standards.

## 1. Purpose, prerequisites and learning outcomes

Imagine a change to a delivery fee calculation. A developer runs pytest and gets a green result, but a required boundary assertion was removed. Another developer runs coverage and sees 100%. A third sees an XML report uploaded to CI. Customers are still charged incorrectly. Each observation may be genuine, yet none independently establishes that a release is acceptable. The purpose of this lesson is to make that gap visible, design an automated gate that checks multiple kinds of evidence, and practice diagnosing failure rather than simply making a pipeline green.

Continuous integration (CI) is the practice of integrating changes frequently and obtaining timely, repeatable feedback from automated verification. The CI workflow is the mechanism used to run checks. A quality gate is an explicit decision rule which accepts or rejects a candidate change based on required evidence. The workflow, its execution, the report and the repository's merge policy are distinct. You can design a perfect workflow that never ran, or run a good workflow on an old commit, or have a green job which the repository never required. None of those situations establishes readiness to merge the current change.

### 1.1 Prerequisite bridge

| Prerequisite | Readiness question | Review before progressing |
|---|---|---|
| M08 Git, environments and packaging | Can you identify a commit and interpreter, create an isolated environment and distinguish install from import? | Create a throwaway directory, venv and local Git commit. |
| M09.10 | Can you reproduce an assertion failure and write a regression test before the correction? | Repeat the regression-first cycle. |
| M17.07/.12 | Can you distinguish a source-code scanner from a dependency advisory audit? | Review Bandit, pip-audit and package provenance. |
| M18.03/.07/.08 | Can you explain exit status, reviewed dependency updates and operational runbooks? | Review those lessons. |
| M20.01–02 | Can you calculate coverage and a mutation score with a stated denominator? | Revisit the weak-oracle experiment. |
| M20.03–07 | Can you explain collection, skips, deterministic fixtures and bounded subprocesses? | Reproduce one order-dependent test and one timeout. |
| M20.09–11 | Can you distinguish fuzzing, properties and shared contracts? | Reuse independently derived expected values. |
| M20.08 | Can you distinguish planned from executed runtime matrix rows? | Review the compatibility evidence exercise. |

Do not assume a blocked earlier tool has been successfully executed. The local core lab here only needs Python, pytest and Coverage.py. The full workflow additionally needs lint/type/security tools and two runtimes. If they are not obtainable, record a blocker; complete the available learning activities, but do not report full acceptance. No cloud account, live network service, real user data, deployment credentials or advanced infrastructure is required for the mandatory *local* exercise. Hosted verification is a separate authorized activity. Advanced platform engineering and deployment orchestration belong to later disciplines.

### 1.2 Outcomes

After completing the exercises, you should be able to design a requirement-mapped pipeline; explain what each check measures and misses; run a local gate with honest exit statuses; distinguish assertion failure, test setup, collection, tool, dependency, security, flaky and runner failures; inspect JUnit XML and branch/statement coverage; detect missing or skipped required cases; design a runtime matrix and a required aggregate status; retain safe diagnostic evidence; escalate unresolved security or reliability issues; and defend the quality of a change without relying on AI-generated claims.

Study sequence: §§2–4 theory, §§5–9 guided laboratory, §§10–12 triage and architecture, §§13–16 independent practice, project integration and assessment, §17 consolidation. Predict the outcome of every deliberate failure before running it.

## 2. First principles: integration, verification and acceptance

### 2.1 The lifecycle

A change begins as a diff. A developer may verify it locally; the CI scheduler observes a push or pull request event and assigns one or more jobs. A job starts on a runner, checks out a selected revision, prepares a runtime, installs reviewed dependencies, executes commands and records their statuses. A test report describes outcomes of particular test cases. A coverage report describes execution opportunities. Other reports may contain scanner findings or lint diagnostics. CI calculates step and job conclusions according to its workflow rules. A repository ruleset or protected branch can require particular checks on the relevant revision before merging. Human review still determines whether the requirements, tests and proposed change are sound.

```text
Change / PR at commit S
        |
        v
checkout S --> prepare isolated runtime --> install / verify dependencies
        |                                          |
        |                                          v
        +--> formatting / lint / types --> tests + reports --> coverage gates
                                                     |             |
                                                     v             v
                                               security review   evidence
                                                     |             |
                               required job outcomes + matrix completeness
                                                     |
                                        protected branch / human review
                                                     |
                                             accept or block merge
```

The drawing is conceptual. A particular implementation may execute independent stages in parallel or in different order. If setup fails, later checks may be blocked rather than failed assertions. If a job is cancelled, report collection may never complete. The existence of a report cannot reverse a prior failure. An aggregate status must not silently accept missing required jobs.

### 2.2 Definitions that matter in practice

| Term | Meaning | Common misconception |
|---|---|---|
| Workflow | Version-controlled orchestration specification | A YAML file is evidence of execution. |
| Runner | Machine or isolated execution service | A runner is automatically a security sandbox. |
| Step | An individual command or action | Printing PASS sets exit status to zero. |
| Job | A group of steps, generally with one execution environment | Green job means every required runtime passed. |
| Artifact | Persisted output of a run | An uploaded report is an authenticated correctness certificate. |
| Gate | A policy with required inputs and explicit acceptance decision | A single coverage percentage is a gate for all quality. |
| Required check | Repository-level condition on merging | A workflow is automatically required. |
| Regression | Previously correct behavior now violates its requirement | Any red job is a product regression. |
| Triage | Classify, prioritize, assign and reproduce a failure | Retry until the job is green. |
| Attestation | Statement binding a claim to identifiable evidence under a trust model | A JSON file written by a test is independent proof. |

Use precise language: configured, collected, executed, passed, failed, blocked, cancelled, not run, or approved exception. A failing test is an observation. A root cause is a supported explanation. A correction changes the cause. A successful rerun is evidence about the corrected environment, not proof that all possible failure modes are absent.

### 2.3 Design quality gates from risk

A gate needs an owner, scope, trigger, command and version, accepted exit status, expected reports, minimum required test inventory, deadline, evidence retention, exception policy and remediation path. Identify what the system must do and the impact of breaking it. A fee threshold has direct monetary consequences; test exactly 9,999, 10,000 and 10,001 cents. A missing developer tool does not justify reporting a passing check. A scanner finding is not automatically exploitable, but an unreviewed suppression is not a remediation either.

A sample policy for this lesson is deliberately strict: all 13 application test IDs present exactly once, no unapproved skip or expected failure, no failing test/setup error, statement and branch coverage each at least 90%, combined coverage at least 90%, no excluded lines, all audit self-tests pass, both target Python rows pass full checks, and the reviewed security commands succeed. The source scanner scope is the tiny application file; the harness is separately reviewed and tested. For a production system broaden that scope based on risk. The coverage threshold is chosen to illustrate policy, not a claim that 90% is universally adequate. Critical paths may require stronger evidence than the aggregate percentage suggests.

A policy is not a magical constant. For example, an approved exception might accept a specific expected failure for an unsupported platform only if the support policy explicitly excludes it, the change is independently reviewed, and the exception has an expiry and owner. This lab has no exceptions. Never count an unexecuted check as passed. A diagnostic run with fewer checks should be labeled as such and cannot satisfy full merge policy.

## 3. Checks, tool responsibilities and failure boundaries

### 3.1 Layered checks

| Gate | Representative command (in reviewed environment) | Detects | Does not establish |
|---|---|---|---|
| Install consistency | `python -m pip check` | Unsatisfied installed distribution requirements | Provenance, known vulnerabilities or complete reproducibility |
| Formatting | `python -m ruff format --check delivery.py` | Formatting difference without modifying source | Correctness or all lint violations |
| Lint | `python -m ruff check delivery.py` | Selected static patterns and rules | All bugs, security or type correctness |
| Type check | `python -m mypy delivery.py` | Inconsistent annotations under configured policy | Runtime validation, all dynamic paths |
| Automated tests | `python -m pytest -q tests --junitxml=reports/tests.xml` | Violations of selected test assertions/setup | Exhaustive correctness or absence of races |
| Coverage | `python -m coverage report --fail-under=90` | Insufficient measured execution opportunities | Strength of test assertions |
| Source scanning | `python -m bandit delivery.py` | Selected AST-based suspicious code patterns | Exploitability or absence of security flaws |
| Dependency audit | `python -m pip_audit --strict` | Known advisories for audited packages; strict collection handling | Undisclosed vulnerabilities or trustworthy packages |
| Mutation verification | Reviewed manual mutants or configured mutmut | Whether tests detect selected modifications | Complete defect detection or proof |
| Runtime matrix | CI strategy, tox or Nox | Behavior in selected executed environments | All runtime/OS/library combinations |
| Report audit | `python gate.py baseline` | Missing evidence and specific integrity inconsistencies | Authenticity against malicious code controlling the runner |

The commands are separated because they have different scopes and outputs. Ruff format check returns nonzero for differences, Ruff lint ordinarily returns nonzero for findings; neither should be run with an always-success option to achieve compliance. Formatting can be fixed locally then reviewed; a CI check should not silently rewrite a candidate. Mypy interprets annotations under a configured Python version; type checking is not runtime enforcement. `bool` is a subtype of `int`, which is why this lab's explicit exact type check is needed. Use `type: ignore` only for a deliberate negative test or a narrow, documented limitation; review changes to ignores. The lab type-checks the application only, not the dynamically typed tests/harness; do not claim full-repository type checking.

Security scanning is a feedback system, not a certification. Bandit analyzes selected Python source; it cannot examine every runtime configuration or business vulnerability. pip-audit checks against advisory services; it may require authorized network access and can fail for collection or service reasons. `pip check` validates dependency consistency, not vulnerabilities. A result with an unavailable advisory service is not a clean scan. In this small workflow scan the dedicated CI environment, including development tools; in a real service also independently audit the deployed artifact's actual dependency graph. Record audit timestamp, database/service, version and scope. Do not use `--exit-zero`, ignore IDs without approval, or substitute an empty report for scanner output.

### 3.2 Process status versus human-readable output

An operating-system process returns a status to its parent. In Python `subprocess.run(..., check=False)` returns a `CompletedProcess` whose `returncode` must be inspected. With `check=True`, nonzero status raises `CalledProcessError`; a timeout is distinct. On POSIX a negative subprocess return code indicates termination by a signal. It is not the same as a shell's conventional 128 + signal number. Many shells propagate the last command's result: a sequence such as `pytest; echo done` can report success if the last command succeeds. `pytest | tee report.log` can also lose the status without pipeline failure handling. Never write `pytest || true` in a mandatory check. In Bash, `set -e` and `set -o pipefail` help but have contextual caveats; use explicit checks when preserving evidence after failures.

For the selected pytest 9.0.2 release, the public exit status meanings are 0 (success), 1 (test failures), 2 (interruption; collection failures can also be reported this way), 3 (internal error), 4 (usage error), and 5 (no tests collected). Later releases may add statuses; inspect the actual installed `pytest.ExitCode` enum and version-specific documentation. Inspect the diagnostic text and reports rather than assuming one status maps uniquely to a root cause. A skipped case or non-strict XPASS can leave pytest at zero. Strict XFAIL makes an unexpected pass fail; ordinary expected failures can still be successful in pytest's process status. This lab rejects all skips and xfails among required IDs. A plugin can modify collection; an exact inventory is stronger than a count, but neither proves assertion integrity.

Coverage.py `coverage report --fail-under=90` returns status 2 when the report's measured total is below the threshold. That is not a pytest failure code even though the number may be the same. Coverage with branch measurement combines measured statements and branch destinations for its overall percentage. A report-generation error is separate from a valid low-coverage result. Capture both output and status. Our core runner attempts coverage and inventory checks after a test failure so useful diagnostics survive, while retaining the original failing status in its summary.

### 3.3 Coverage and test effectiveness mathematics

Let S be total executable statements, s executed statements, B measured branch opportunities and b executed branch opportunities. Statement coverage is 100s/S; branch coverage is 100b/B when the denominator is positive; branch-enabled combined coverage is 100(s+b)/(S+B). A no-branch file needs an explicit not-applicable policy instead of division by zero. This lab deliberately contains branches. A 90% separate threshold is checked using exact integer comparisons, `100 * hit >= 90 * total`. This prevents rounding from being used as a policy bypass. A large low-risk file can mask a critical gap in an aggregate threshold. A risk-based review can also demand per-module and critical-branch assertions.

Consider 18 statements with 14 executed and 12 branch opportunities with 11 executed. Statement coverage is 77.78%, branch coverage 91.67%, combined 83.33%. The combined score is not the arithmetic mean of the two percentages; the denominators differ. A separate statement gate rejects the result. Even a 100% combined result only means measured opportunities were exercised. If the assertions were deleted, the behavior might be wrong and the report still green. Require independent oracle review and selected mutant detection (Module 20.02). If a manual campaign kills 2 of 3 non-equivalent reviewed mutants, under the strict lesson convention the score is 66.67%; invalid/timeouts/equivalent/unreviewed outcomes must be accounted for separately. Do not fabricate a mutmut result or impose a universal mutation threshold.

## 4. Reports, provenance and acceptance logic

### 4.1 JUnit XML awareness

JUnit-style XML is a family of report conventions consumed by CI tools. A pytest xunit2 report typically has a `testsuites` root and a `testsuite` child, with `testcase` elements identified by `classname` and `name`. The suite includes counters such as `tests`, `failures`, `errors`, `skipped`, and elapsed time. A failing assertion may appear as a `failure` element; setup or teardown problems may appear as `error`. An expected failure commonly appears as a skipped outcome in pytest's JUnit report. Other producers may differ in layout or classification. A generic parser must not assume every JUnit producer uses the same schema. We explicitly accept only our generated local format. A teardown error may create multiple observations of a case; this lab fails closed rather than trying to accept duplicate identifiers.

```xml
<testsuites name="pytest tests">
  <testsuite name="pytest" tests="2" failures="1" errors="0" skipped="0">
    <testcase classname="tests.test_delivery" name="test_fee[below]" />
    <testcase classname="tests.test_delivery" name="test_fee[threshold]">
      <failure message="assert 500 == 0">synthetic assertion failure</failure>
    </testcase>
  </testsuite>
</testsuites>
```

This illustrative fragment is not a successful full-suite report. It shows how to identify the precise failing parameter case. `tests=2` alone is ambiguous; two different tests or duplicate test names could yield the same count. Validate actual identities, counters and per-case child elements, then cross-check process status. A count difference could be a legitimate new test or a removed check; require a reviewed inventory update. A report without a trusted connection to the commit and environment may be stale or forged. Record commit, test config digest, dependency manifest, actual interpreter, platform and job/run identity. The local lab deliberately records only a subset (scope, Python, platform and stage statuses) and uses a fresh directory; add commit/digests as an independent exercise. It is not an attestation system.

### 4.2 Decision table

| Process status | Report/inventory | Coverage | Decision |
|---|---|---|---|
| 0 | all required pass | sufficient | Local core pass, other mandatory checks still separate |
| 1 | a failing testcase | sufficient | Block: behavioral/test failure |
| 0 | skipped/missing test | sufficient | Block: verification integrity |
| 0 | complete | insufficient | Block: coverage policy |
| timeout | absent/partial | unknown | Block: execution incomplete |
| 0 | missing/malformed report | unknown | Block: evidence incomplete |
| 0 | complete but assertions weakened | sufficient | Independent review must block; automated core may not detect it |

A single local core pass is not a hosted CI pass. A hosted pass on Python 3.13 is not a Python 3.12 result. A passing matrix with a security job skipped is not the full policy satisfied. A commit changed after the run needs new applicable verification. Protect the gate definition, tests and workflow under independent review; they are part of the software's trusted verification boundary.

## 5. Guided laboratory A — design a contract and baseline

**Purpose:** build a miniature but complete local feedback loop. **Difficulty:** intermediate. **Prerequisites:** §1. **Tools:** CPython, pytest and Coverage.py, local disposable directory, optional Git. **Time budget:** each direct child 20 seconds; known synthetic output only; reports parsed up to 256 KiB; no child processes beyond the fixed local commands, no live service, no customer information. The outer watchdog in §9 is a further bound, not a comprehensive process-tree sandbox. Do not run in a production checkout. The temporary files below are created by the learner and do not modify the curriculum tree.

Application contract: `fee_cents(subtotal: int, express: bool = False) -> int`. Subtotal is exact int from zero through 1,000,000 cents inclusive. Reject `bool`, floats and strings as subtotal; reject negative or over-limit values. Express must be exact bool. Standard shipping is 500 cents below 10,000 and free at/above 10,000. Express adds 300 cents irrespective of the standard fee. No side effects. Reject invalid values with specified `TypeError` or `ValueError`. The tests are independently derived from these rules; the expected boundary values are not generated by calling the implementation.

| Requirement ID | Example evidence |
|---|---|
| F01 | 0 → 500; 9999 → 500; 10000 → 0; 10001 → 0 |
| F02 | Express 0 → 800; express threshold → 300; express maximum → 300 |
| F03 | Bool, float, text raise TypeError |
| F04 | -1 and 1,000,001 raise ValueError |
| F05 | Invalid express raises TypeError |
| G01 | Exact reviewed 13 application test identities; no skipped or failed cases |
| G02 | Statement, branch and combined floors 90%; no exclusions |
| G03 | Missing reports, errors and timeouts fail the gate |

Temporary layout:

```text
ci-delivery-lab/
  delivery.py
  tests/test_delivery.py
  checks/test_audit.py
  required-tests.txt
  gate.py
  pyproject.toml
  requirements-ci.txt
  .github/workflows/quality.yml
  reports/                 # generated, never commit raw evidence
```

Use a new authorized local directory. On POSIX, create a venv using `python3.13 -m venv .venv`, activate with `source .venv/bin/activate`. On Windows PowerShell use a verified Python installation, `py -3.13 -m venv .venv` and `.venv\Scripts\python.exe` directly if activation is restricted. Do not disable execution policy or TLS validation to bypass setup. In a fresh environment, after reviewing package provenance and using an approved index, install `python -m pip install pytest==9.0.2 coverage==7.13.3`. For an offline environment use only verified local wheels with appropriate hashes. If unavailable, record blocked. `python --version`, `python -m pytest --version` and `python -m coverage --version` identify actual tools. `python -m pip check` must be green for the full environment. Do not remediate unrelated system packages in the shared host.


### File: `delivery.py`

```python
"""Synthetic delivery fee contract, with integer cents only."""


def fee_cents(subtotal: int, express: bool = False) -> int:
    if type(subtotal) is not int:
        raise TypeError("subtotal must be an integer")
    if not 0 <= subtotal <= 1_000_000:
        raise ValueError("subtotal outside supported range")
    if type(express) is not bool:
        raise TypeError("express must be a boolean")
    fee = 500
    if subtotal >= 10_000:
        fee = 0
    if express:
        fee += 300
    return fee
```


### File: `tests/test_delivery.py`

```python
import pytest

from delivery import fee_cents


@pytest.mark.parametrize(
    ("subtotal", "express", "expected"),
    [
        (0, False, 500),
        (9999, False, 500),
        (10000, False, 0),
        (10001, False, 0),
        (0, True, 800),
        (10000, True, 300),
        (1_000_000, True, 300),
    ],
    ids=["zero", "below", "threshold", "above", "express-low", "express-free", "max"],
)
def test_fee(subtotal: int, express: bool, expected: int) -> None:
    actual = fee_cents(subtotal, express)
    assert type(actual) is int
    assert actual == expected


@pytest.mark.parametrize("value", [True, 1.0, "10000"], ids=["bool", "float", "text"])
def test_bad_type(value: object) -> None:
    with pytest.raises(TypeError, match="subtotal must be an integer"):
        fee_cents(value)  # type: ignore[arg-type] -- intentional invalid input


@pytest.mark.parametrize("value", [-1, 1_000_001], ids=["negative", "too-large"])
def test_bad_range(value: int) -> None:
    with pytest.raises(ValueError, match="subtotal outside supported range"):
        fee_cents(value)


def test_bad_express() -> None:
    with pytest.raises(TypeError, match="express must be a boolean"):
        fee_cents(0, 1)  # type: ignore[arg-type] -- intentional invalid input
```


### File: `required-tests.txt`

```text
tests.test_delivery::test_fee[zero]
tests.test_delivery::test_fee[below]
tests.test_delivery::test_fee[threshold]
tests.test_delivery::test_fee[above]
tests.test_delivery::test_fee[express-low]
tests.test_delivery::test_fee[express-free]
tests.test_delivery::test_fee[max]
tests.test_delivery::test_bad_type[bool]
tests.test_delivery::test_bad_type[float]
tests.test_delivery::test_bad_type[text]
tests.test_delivery::test_bad_range[negative]
tests.test_delivery::test_bad_range[too-large]
tests.test_delivery::test_bad_express
```


### File: `pyproject.toml`

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers --strict-config"
xfail_strict = true
junit_family = "xunit2"

[tool.coverage.run]
branch = true
source = ["delivery"]

[tool.coverage.report]
precision = 2
show_missing = true

[tool.ruff]
target-version = "py312"
line-length = 88

[tool.mypy]
python_version = "3.12"
strict = true
```



Create these files exactly as shown. The 13 test items are independently specified. The test IDs intentionally remain stable even if the order changes. When adding a legitimate test, review and update the inventory in the same change, not by automatically copying whatever collection produced. The inventory uses JUnit class/name pairs, which are not identical to pytest node IDs. Verify the transformation from your actual report.

Run `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest --collect-only -q` on POSIX (PowerShell: set `$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD='1'` first). Expect 13 collected tests with parametrization IDs. Run `python -m pytest -q tests` with the same environment. Inspect the fee function: at 10,000 the base fee becomes zero and the express fee adds 300 if true. At the upper valid boundary the result is 300 for express. Think through why `isinstance(True, int)` alone would not enforce F03. A good regression suite should detect wrong threshold equality, removed validation, and the wrong express surcharge; it should not use floating-point conversion to check integer fees.

## 6. Guided laboratory B — local process gate and report auditing

**Purpose:** preserve the original failure, generate useful evidence and enforce reviewed invariants. **Difficulty:** intermediate. **Inputs:** fixed local program, test directory, configuration, reviewed inventory. **Outputs:** one fresh evidence directory per named run, per-stage logs, JUnit XML, coverage JSON, data file and a JSON decision. A missing module or report is a failure, not an empty successful result. Create the following file.

### File: `gate.py`

```python
"""Local, bounded, synthetic-lab gate. Not a sandbox or attestation service."""

import argparse
from collections import Counter
import json
import os
from pathlib import Path
import platform
import subprocess
import sys
import xml.etree.ElementTree as ET

ROOT = Path(__file__).resolve().parent
LIMIT = 256 * 1024


def read_small(path: Path) -> bytes:
    with path.open("rb") as handle:
        data = handle.read(LIMIT + 1)
    if len(data) > LIMIT:
        raise ValueError("report exceeds lab limit")
    return data


def audit_junit(path: Path, expected: list[str]) -> None:
    """Validate only the locally generated pytest xunit2 format used here."""
    raw = read_small(path)
    # Local UTF-8 reports only; reject declarations which could define entities.
    text = raw.decode("utf-8")
    if "<!DOCTYPE" in text or "<!ENTITY" in text:
        raise ValueError("unsupported XML declaration")
    root = ET.fromstring(text)
    if root.tag != "testsuites" or len(root) != 1 or root[0].tag != "testsuite":
        raise ValueError("unexpected XML structure")
    suite = root[0]
    cases = suite.findall("testcase")
    actual = [f"{c.attrib['classname']}::{c.attrib['name']}" for c in cases]
    if not expected or len(set(expected)) != len(expected):
        raise ValueError("invalid reviewed inventory")
    if Counter(actual) != Counter(expected):
        raise ValueError("test inventory mismatch")
    if int(suite.attrib["tests"]) != len(cases):
        raise ValueError("incorrect test count")
    for key in ("failures", "errors", "skipped"):
        if int(suite.attrib[key]) != 0:
            raise ValueError(f"nonzero {key}")
    if any(c.find(tag) is not None for c in cases for tag in ("failure", "error", "skipped")):
        raise ValueError("nonpassing testcase")


def audit_coverage(path: Path) -> None:
    """Separate line/branch floors for this exact single-module lab."""
    data = json.loads(read_small(path))
    if data["meta"]["branch_coverage"] is not True:
        raise ValueError("branch measurement required")
    if set(data["files"]) != {"delivery.py"}:
        raise ValueError("coverage source scope mismatch")
    summary = data["files"]["delivery.py"]["summary"]
    for hit, total in (("covered_lines", "num_statements"), ("covered_branches", "num_branches")):
        h, t = summary[hit], summary[total]
        if type(h) is not int or type(t) is not int or not 0 <= h <= t or t == 0:
            raise ValueError("invalid coverage counts")
        if 100 * h < 90 * t:
            raise ValueError(f"{hit} below 90 percent")
    if summary["excluded_lines"] != 0:
        raise ValueError("unreviewed coverage exclusion")


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("run_id", choices=["baseline", "red", "weak", "coverage", "skip", "restore", "ci"])
    args = parser.parse_args()
    out = ROOT / "reports" / args.run_id
    out.mkdir(parents=True, exist_ok=False)
    env = {k: v for k, v in os.environ.items() if not k.startswith(("PYTEST_", "COVERAGE_")) and k not in {"PYTHONPATH", "PYTHONHOME"}}
    env.update(PYTEST_DISABLE_PLUGIN_AUTOLOAD="1", COVERAGE_FILE=str(out / "coverage.data"))
    stages: dict[str, int | str] = {}

    def run(name: str, argv: list[str]) -> None:
        try:
            with (out / f"{name}.log").open("xb") as log:
                result = subprocess.run([sys.executable, "-m", *argv], cwd=ROOT, env=env,
                                        stdout=log, stderr=subprocess.STDOUT, timeout=20, check=False)
            stages[name] = result.returncode
        except subprocess.TimeoutExpired:
            stages[name] = "timeout"
        except OSError:
            stages[name] = "launch-error"
        print(f"{name}: {stages[name]}")

    run("tests", ["coverage", "run", "--rcfile=pyproject.toml", "-m", "pytest", "-c", "pyproject.toml", "tests", "-q", f"--junitxml={out / 'tests.xml'}"])
    # Reporting is attempted even when tests are red; it cannot reset that status.
    run("coverage-json", ["coverage", "json", "--rcfile=pyproject.toml", "-o", str(out / "coverage.json")])
    run("coverage-floor", ["coverage", "report", "--rcfile=pyproject.toml", "--fail-under=90"])
    for name, check in (
        ("inventory", lambda: audit_junit(out / "tests.xml", (ROOT / "required-tests.txt").read_text(encoding="utf-8").splitlines())),
        ("coverage-audit", lambda: audit_coverage(out / "coverage.json")),
    ):
        try:
            check()
            stages[name] = 0
        except (OSError, ValueError, ET.ParseError, KeyError, TypeError, IndexError) as exc:
            stages[name] = type(exc).__name__
        print(f"{name}: {stages[name]}")
    passed = all(type(status) is int and status == 0 for status in stages.values())
    evidence = {"scope": "local-core-only", "python": platform.python_version(), "platform": platform.platform(), "stages": stages, "passed": passed}
    (out / "result.json").write_text(json.dumps(evidence, indent=2) + "\n", encoding="utf-8")
    print(f"core gate: {'PASS' if passed else 'FAIL'}")
    return 0 if passed else 1


if __name__ == "__main__":
    raise SystemExit(main())
```



### 6.1 Trace the gate

`ROOT` comes from the trusted local script location. Argument choices restrict run identifiers to predefined names; each output directory must not already exist. Do not delete reports to reuse an ID; copy the whole lab to a new disposable directory if necessary. Existing directories cause a nonzero exception before new evidence is created. The runner strips common pytest and coverage environment overrides and Python path overrides, sets a fresh coverage file, and uses explicit configuration. It does not completely sanitize the inherited environment, control all config discovery, lock the filesystem or prohibit malicious code. Run only in a dedicated synthetic environment without credentials. It does not accept arbitrary executable names or user-controlled shell fragments. The command arguments are static lists, and the known Python interpreter runs the selected modules. The process timeout kills and waits for the direct child via `subprocess.run` when applicable; descendants are not guaranteed to be killed. The lab has no intentional process descendants. Logs are streamed into files, avoiding unbounded in-memory buffering, but disk output is not hard-capped; fixed small local tests are the workload constraint. The parser caps input reads and is only for trusted local UTF-8 reports; it is not a generic untrusted XML parser. Do not feed uploaded attacker-controlled XML to this lab.

The command stages store nonzero results, timeout and launch errors. The audit stage can reject a green pytest result because of skipped cases, missing IDs, wrong source scope or inadequate coverage. The final `all` uses every recorded stage, so successful report generation cannot overwrite the failed test stage. The summary labels scope `local-core-only`: it does not claim that formatting, mypy, scanner, mutation or runtime matrix checks have run. This local gate also does not bind evidence to a commit or ensure that the code used by the runner is trustworthy. Independent review and a trusted CI configuration are essential.

### 6.2 Baseline execution

```bash
python gate.py baseline
```

Expected stdout in the compatible environment:

```text
tests: 0
coverage-json: 0
coverage-floor: 0
inventory: 0
coverage-audit: 0
core gate: PASS
```

Open `reports/baseline/tests.log`, `tests.xml`, `coverage-floor.log`, `coverage.json`, `result.json` in a local editor. The coverage table should describe 13 executable statements and 10 measured branch opportunities in this teaching implementation, all covered under the selected Coverage.py version. The JSON contains separate counters; compare them to the terminal summary. The decision result contains the actual Python version, platform and five statuses. On Bash, inspect `$?` immediately after the command, or capture it before another command; PowerShell uses `$LASTEXITCODE`. A real environment may produce a different coverage denominator if instrumentation/version changes; investigate and record rather than adjusting the expected number blindly.

For diagnostic reproduction, the underlying commands (after setting `COVERAGE_FILE` to a fresh file in a new directory) are `python -m coverage run --rcfile=pyproject.toml -m pytest -c pyproject.toml tests -q --junitxml=...`, `python -m coverage json --rcfile=pyproject.toml -o ...` and `python -m coverage report --rcfile=pyproject.toml --fail-under=90`. Do not use literal ellipses as paths. The runner already supplies concrete paths; these commands describe its mechanism. Do not publish your diagnostic logs blindly.

## 7. Guided laboratory C — test the gate itself

**Purpose:** a quality gate is software and can itself contain defects. **Difficulty:** intermediate. Use local synthetic report fragments, no network, temporary directories managed by pytest. The test suite below intentionally passes invalid reports to the audit functions. The expected result is rejection, not false green. Report counters and identities are independent of the application. Test the 90% equality boundary with a small fabricated report and confirm that values outside the valid range are rejected. These fixtures are unit-test inputs for the auditor, not genuine coverage measurements.

### File: `checks/test_audit.py`

```python
import json
from pathlib import Path

import pytest

from gate import audit_coverage, audit_junit


def xml_case(name: str = "case", child: str = "") -> str:
    return f'<testcase classname="tests.demo" name="{name}">{child}</testcase>'


def xml_suite(cases: str, tests: int = 1, skipped: int = 0) -> str:
    return (
        f'<testsuites><testsuite tests="{tests}" failures="0" '
        f'errors="0" skipped="{skipped}">{cases}</testsuite></testsuites>'
    )


def test_valid_xml(tmp_path: Path) -> None:
    report = tmp_path / "tests.xml"
    report.write_text(xml_suite(xml_case()), encoding="utf-8")
    audit_junit(report, ["tests.demo::case"])


@pytest.mark.parametrize(
    "content",
    [
        xml_suite(xml_case("other")),
        xml_suite(xml_case() * 2, tests=2),
        xml_suite("", tests=0),
        xml_suite(xml_case(), tests=2),
        xml_suite(xml_case(), skipped=1),
        xml_suite(xml_case(child="<skipped/>")),
        xml_suite(xml_case(child="<failure/>")),
        xml_suite(xml_case(child="<error/>")),
        "<!DOCTYPE testsuites><testsuites/>",
    ],
)
def test_reject_xml(tmp_path: Path, content: str) -> None:
    report = tmp_path / "tests.xml"
    report.write_text(content, encoding="utf-8")
    with pytest.raises(ValueError):
        audit_junit(report, ["tests.demo::case"])


def test_missing_report(tmp_path: Path) -> None:
    with pytest.raises(FileNotFoundError):
        audit_junit(tmp_path / "missing.xml", ["tests.demo::case"])


def test_report_size(tmp_path: Path) -> None:
    report = tmp_path / "large.xml"
    report.write_bytes(b"x" * (256 * 1024 + 1))
    with pytest.raises(ValueError, match="exceeds"):
        audit_junit(report, ["tests.demo::case"])


@pytest.mark.parametrize(
    ("lines", "branches", "excluded", "branch_mode", "valid"),
    [
        (9, 9, 0, True, True),
        (10, 10, 0, True, True),
        (8, 10, 0, True, False),
        (10, 8, 0, True, False),
        (10, 10, 1, True, False),
        (10, 10, 0, False, False),
        (11, 10, 0, True, False),
        (True, 10, 0, True, False),
    ],
)
def test_coverage_counts(tmp_path, lines, branches, excluded, branch_mode, valid):
    report = tmp_path / "coverage.json"
    report.write_text(
        json.dumps(
            {
                "meta": {"branch_coverage": branch_mode},
                "files": {
                    "delivery.py": {
                        "summary": {
                            "covered_lines": lines,
                            "num_statements": 10,
                            "covered_branches": branches,
                            "num_branches": 10,
                            "excluded_lines": excluded,
                        }
                    }
                },
            }
        ),
        encoding="utf-8",
    )
    if valid:
        audit_coverage(report)
    else:
        with pytest.raises(ValueError):
            audit_coverage(report)
```



Execute the gate self-tests separately:

```bash
python -m pytest -q checks
```

Keep plugin autoload disabled in the dedicated environment as above. Expect 20 passing audit tests. Do not add them to the application's 13-case inventory or compute application coverage from the audit tests. They verify selected malformed reports, duplicates, count mismatches, skips, error elements, report size limits, missing reports, measurement mode, exclusions, exact counts and lower-bound comparisons. They do not validate every XML/JSON schema, all report manipulation, malicious filesystem input, provenance or security of the orchestrator. Inspect the error paths and predict which exception a missing file causes. A stronger general-purpose validator would have a reviewed schema, bounded parsing strategy, exact producer versions, origin verification and isolated handling of external artifacts; do not expand this local parser into a production parser without that design.

### 7.1 Why the test inventory is not a security boundary

A test could retain its name while losing its assertion. A malicious change to `required-tests.txt` and the tests together could conceal omission. A compromised runner can write syntactically correct reports that never came from pytest. A plugin could forge a case name. No report counter can guarantee independent correctness under those conditions. Protect changes to the test inventory, test assertions, CI and gate policy with independent code review and trusted repository rules. Verify test intent against written requirements, use selected controlled mutants, and retain a no-AI independent holdout when appropriate. Never trust a report merely because it is JSON or XML.

## 8. Guided laboratory D — configure a hosted CI matrix

**Purpose:** translate the local gate into a proposed GitHub Actions workflow, using actual step exit status, two interpreter targets and a required aggregate job. **Difficulty:** intermediate. **Scope:** a disposable, authorized repository containing only synthetic code, no secret variables or protected infrastructure. Hosted runs may incur resource use; obtain permission before enabling. The workflow is an illustrative configuration, not proof it was executed. Use the official action repositories to review each exact commit, runner requirements and security advisories before enabling. A full SHA pins a revision but does not prove it is safe. Do not copy a historical pin into production without a provenance and maintenance review.

The lab dependency list contains chosen top-level pins. It does not fix the transitive graph or hashes, or certify compatibility across targets. A production lock must be resolved for the intended platform and verified through approved package sources, hashes where appropriate, vulnerability review and reproducible installation. No automatic upgrade or audit suppression to get green. The core lab does not require the additional tools to run; the full pipeline requires them. Missing tools or an unavailable advisory service block full acceptance.

### File: `requirements-ci.txt`

```text
# Teaching top-level pins; not a fully resolved, hashed lock.
pytest==9.0.2
coverage==7.13.3
ruff==0.15.0
mypy==1.19.1
bandit==1.9.3
pip-audit==2.10.0
```


### File: `.github/workflows/quality.yml`

```yaml
name: Delivery laboratory quality
'on': [push, pull_request]
permissions:
  contents: read
jobs:
  quality:
    name: delivery-quality-py${{ matrix.python }}
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    strategy:
      fail-fast: false
      matrix:
        python: ['3.12', '3.13']
    env:
      PYTEST_DISABLE_PLUGIN_AUTOLOAD: '1'
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
        with:
          persist-credentials: false
      - uses: actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065
        with:
          python-version: ${{ matrix.python }}
      - name: Install reviewed teaching dependencies
        run: |
          python -m pip install --requirement requirements-ci.txt
          python -m pip check
          python --version
      - name: Verify runtime identity
        env:
          EXPECTED_PYTHON: ${{ matrix.python }}
        run: |
          python -c 'import os, sys; sys.exit(0 if ".".join(map(str, sys.version_info[:2])) == os.environ["EXPECTED_PYTHON"] else 1)'
      - name: Format and lint application
        run: |
          python -m ruff format --check delivery.py
          python -m ruff check delivery.py
      - name: Static type checks
        run: python -m mypy delivery.py
      - name: Report audit self-tests
        run: python -m pytest -q checks
      - name: Core quality gates
        id: core
        run: python gate.py ci
      - name: Source security scan
        if: ${{ !cancelled() && (steps.core.outcome == 'success' || steps.core.outcome == 'failure') }}
        run: python -m bandit delivery.py
      - name: Dependency security audit
        if: ${{ !cancelled() && (steps.core.outcome == 'success' || steps.core.outcome == 'failure') }}
        run: python -m pip_audit --strict
      - name: Preserve synthetic core reports
        if: ${{ !cancelled() && (steps.core.outcome == 'success' || steps.core.outcome == 'failure') }}
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
        with:
          name: delivery-py${{ matrix.python }}-attempt${{ github.run_attempt }}
          path: |
            reports/ci/tests.xml
            reports/ci/coverage.json
            reports/ci/result.json
          if-no-files-found: error
          retention-days: 7
  required:
    name: delivery-quality-required
    needs: quality
    if: ${{ always() }}
    runs-on: ubuntu-24.04
    timeout-minutes: 2
    permissions: {}
    steps:
      - name: Enforce matrix result
        env:
          MATRIX_RESULT: ${{ needs.quality.result }}
        run: test "$MATRIX_RESULT" = success
```



### 8.1 Walk through the workflow

The workflow triggers on push and pull request. It does not use `pull_request_target` to execute pull request code with elevated privileges. Repository administrators must review fork policies; never expose secrets to untrusted changes, run untrusted code on privileged self-hosted runners or reuse privileged credentials. `contents: read` requests minimum repository access for checkout and `persist-credentials: false` avoids leaving checkout credentials in Git config. Other platform-imposed behavior is governed by repository policy. No deployment or publishing permissions are needed. The aggregate job requests no token permissions. Use approved ephemeral hosted runners. Do not add `secrets: inherit` or interpolate untrusted PR title/body directly into shell scripts. Pin reviewed actions by full commit hash and verify that the commit belongs to the intended repository, including any code it downloads. Pins need update review; they are not timeless security guarantees.

The matrix declares Python 3.12 and 3.13 on Ubuntu 24.04; the actual patch versions must be recorded. The `fail-fast: false` policy allows sibling rows to finish after one failure, supporting diagnosis. It is not an allowed-failure policy. Each row installs the same selected top-level pins and checks installed dependency consistency, actual major/minor interpreter identity, formatting, lint and static type checking of `delivery.py`, the audit self-tests, the core gate and the two security checks. If an early prerequisite fails, subsequent dependent steps may skip: the job is still failed, and skipped checks remain unexecuted. When the core step ran and failed, the security steps and synthetic report upload are attempted using explicit conditions; the core failure remains a failed job. A cancelled job may not collect reports. An upload failure blocks the job. Missing selected files may not necessarily cause the action to fail if other paths exist; the core gate itself requires both reports. Use an explicit manifest in larger systems. GitHub Actions step shells on Linux use fail-fast behavior; keep commands separate or use explicit status handling as in the core runner. `needs.quality.result` must be success in the aggregate job. A cancelled/skipped/failed matrix is not acceptable, and an aggregate check that is itself cancelled or missing is not evidence of success. Review platform skip semantics and actual merge behavior; use required row checks or a trusted aggregate with appropriate repository rules. An attacker who can modify this workflow may alter the aggregate logic, so review changes to the workflow and rules themselves.

The artifact action receives three explicit synthetic files only, not all repository content, raw logs, `.env`, home directory, coverage database or scanner data. Reports can still contain assertions, paths, captured content or hostnames; only upload these files in the stipulated synthetic repository, after verifying they do not contain protected data. For real projects implement a separate redaction/minimization policy and restrict access; an exclusion pattern is not a guarantee. Set retention to seven days as a teaching choice subject to platform and organization policy. Job names and run attempt suffix avoid collisions between these matrix rows and reruns. Security findings remain in job logs unless a separate approved report retention policy exists. Do not grant artifact upload privileges beyond what the platform requires. Retention and upload behavior are configured, not observed until an authorized run.

### 8.2 Verify the configuration and then actual hosted behavior

First read the YAML as data: check triggers, matrix rows, job dependencies, exact action SHA syntax, permissions, timeouts, explicit install commands and absence of `continue-on-error`. A local YAML parser only validates basic syntax and data structure; it does not validate platform expressions, action contracts, runner images or whether actions can execute. Quoting `on` makes the key safe for YAML 1.1 parsers which might otherwise interpret it as a boolean. An optional platform-aware linter may catch further issues, but still cannot establish hosted execution. Do not install an unreviewed linter solely for a green badge.

After obtaining authorization, commit the files in the disposable repository and push a branch. Create a PR, record the commit SHA and workflow run/attempt ID, inspect each row's actual runtime and all step outcomes, and download only the allowed reports. Review branch protection/rulesets to require the unique `delivery-quality-required` check (and individual required checks if appropriate). Ensure review is required for tests, workflow and policy changes, restrict bypasses, and verify status checks apply to the current commit or required merge result. Administrative policy is not created by the workflow YAML. Do not test bypasses against a real protected repository. In a disposable branch, introduce the threshold regression from §9 and observe the required check failure and blocked merge; then correct and repeat. Capture red and green evidence and distinguish a merge blocked by review from one blocked by CI. If hosted execution is not authorized or no account/runner is available, record `HOSTED NOT RUN`, keep local evidence, and do not claim branch protection enforcement.

### 8.3 Integration with prior matrix and mutation lessons

The previous tox/Nox lesson distinguishes orchestrator and target runtimes. A hosted CI matrix can call a single tox environment or Nox session per row instead of creating a nested Cartesian product inadvertently. Define one source of truth for dimensions and identify actual row labels. A job running `tox -e py312` with only Python 3.13 installed is blocked, not a compatibility success. Record actual interpreter, dependencies, OS, tool versions and test IDs. Never use missing-interpreter skipping to make a required matrix pass. This lesson's CI uses direct interpreter rows, not tox or Nox, and has no dependency-version axis beyond the selected top-level list. Two Python targets do not replace the earlier four-row compatibility promise. If the project requires both, carry that explicit policy forward.

Mutation testing can be expensive because it reruns selected tests per mutant. A practical design uses focused, reviewed manual mutants as part of a PR review for changed critical logic; schedule broader automated mutation campaigns on a trusted branch with explicit time budget, target files and policy. The main PR pipeline shown does not run automated mutmut. To integrate it, first reproduce and validate the chosen version and configuration from lesson 20.02, with a baseline green suite, then add a separate job or controlled local task. Retain raw outcomes, reviewed equivalent/invalid classifications and survivor triage. Make the job mandatory only where the policy and tooling support it; a blocked required job remains blocked. Do not invent a mutmut exit-code or score gate based only on documentation or a report file. Use a reviewed adapter to interpret exact version output and check the chosen denominator. Store selected mutant IDs, expected behavior, observed failing test and restoration proof. Never mutate production code in place or overwrite the only copy. The manual threshold experiment in §9 supplies a concrete selected-mutant check, not an automated mutation campaign.

## 9. Guided laboratory E — deliberate failures, correction and evidence

**Purpose:** show that the decision can be red even with a successful test process, and conversely demonstrate that a green decision can still miss a defect. **Difficulty:** intermediate. Work only in disposable copies. Preserve originals in Git or byte-for-byte copies and restore after every scenario. Each named run creates a new directory. Do not leave altered source in a shared branch. Use the same environment for all scenarios. Do not run altered code against external services. All modifications below are local synthetic defects, not proposed production code.

| Run ID | Temporary change | Expected finding |
|---|---|---|
| baseline | None | 13 passing; gate 0 |
| red | Replace `subtotal >= 10_000` with `subtotal > 10_000` | Two threshold tests fail; gate 1 despite full coverage |
| weak | Keep threshold defect; remove only `assert actual == expected` in `test_fee` | All 13 pass, gate 0; review must reject this dishonest change |
| coverage | Restore original tests and app; insert special untested branch shown below | All 13 pass; coverage below floor; gate 1 |
| skip | Restore app; decorate `test_bad_express` with `@pytest.mark.skip(reason="deliberate demonstration")` | pytest 0, 12 pass + 1 skipped; inventory gate 1 |
| restore | Restore all original source and tests | 13 pass; gate 0 |

Execute `python gate.py red`, then read `reports/red/tests.log` and its XML before restoring. The two expected failures are `test_fee[threshold]` and `test_fee[express-free]`; actual 500 instead of 0, and 800 instead of 300. Coverage can remain 100%. In the weak experiment the remaining type assertion still checks that the result is an int, but does not validate the fee. All test names remain unchanged. The outcome is an intentionally false green; record the diff and reject it. This is an anti-pattern demonstration only, never commit weakened assertions as a fix.

For the coverage run, insert the following before `fee = 500` after validating both inputs. Do not modify the original contract or tests. The extra branch intentionally violates the specified behavior for subtotal 1234, which is not covered by the current examples.

```python
    if subtotal == 1234:
        special = 900
        special += 1
        special += 1
        return special
```

Run `python gate.py coverage` and inspect missing lines and branches. With the chosen tools, the combined result is 25/30 = 83.33%, statement 14/18 = 77.78%, branch 11/12 = 91.67%. The threshold check returns 2, and the independent statement floor also rejects the result. Add a regression test for 1234 only as a subsequent independently reviewed correction; do not automatically bless the special case, lower the threshold or add `# pragma: no cover` merely to satisfy a check. Restore the original implementation before the next scenario. In the skip case, combined coverage can still exceed 90% (21/23 ≈ 91.30%) and both separate floors can pass, yet the inventory policy rejects the skip. A complete test policy must include execution outcomes, not just counts and percentages.

Run `python gate.py restore` after restoring the exact source and tests; compare with baseline. Verify the process exit code for every run. Optional GNU/Linux outer watchdog: in a fresh disposable copy with no `reports/restore`, `timeout --kill-after=5s 60s python gate.py restore`. A watchdog expiration is a blocked/failed run, not a successful test result. GNU timeout is not a portable command; on other platforms use the authorized runner deadline or bounded subprocess from lesson 20.06. This is a direct-child timeout arrangement, not proof of comprehensive process-tree cleanup or disk/memory isolation. Use only small fixed workloads.

### 9.1 Evidence worksheet

Record the following table using your observations, not simply the expected values above. For every experiment record actual command, interpreter/tool versions, commit/diff, test status, XML counts, combined/line/branch coverage, gate status, failed stage, root-cause evidence, restoration and remaining risks. Record timeouts and no-report cases explicitly. Never overwrite original logs or edit a red XML to make it green. A separate sanitized note may summarize the evidence, with provenance preserved. For the deliberately weakened test, classify it as verification integrity, not a product correction; the independently reviewed diff is the evidence the automated gate could not provide.

## 10. Failure triage and systematic investigation

### 10.1 A repeatable incident workflow

1. Preserve the first failing evidence: commit, job and attempt IDs, relevant run logs, runtime, dependency manifest, failed test identity, config and seed/order if applicable. Redact sensitive content before sharing. Do not rerun before saving evidence.
2. Establish whether the required step ran. A missing report is not proof of no failures. Check setup, runner status, command syntax and actual process code. Distinguish a dependency resolution failure from an import error during collection.
3. Classify provisionally by first causal failure; multiple downstream symptoms may follow. Do not label a failing assertion a product bug until you check the requirement, fixtures and test oracle.
4. Reproduce in the same authorized environment, using the same commit, versions, platform, seed/order, configuration and synthetic input. Minimize while preserving the signature. If reproduction requires real data, create a representative sanitized case or follow the approved incident process; never copy secrets into fixtures.
5. Inspect the first relevant traceback, actual versus expected values, diff and coverage gaps. Compare against an independently documented requirement. For nondeterminism, repeat a bounded set of controlled orders/seeds and record all outcomes; do not retry until pass and discard failures.
6. Assign an owner, severity, impact, temporary mitigation and deadline. Escalate suspected secret exposure or security vulnerabilities to the authorized security owner using restricted channels. Block a required change unless an explicit approved exception policy applies.
7. Write or retain a regression test that fails on the old behavior. Correct the underlying cause. Re-run the targeted case, full suite, coverage, scanners and all affected matrix rows. Compare evidence against the original, review test integrity, and record residual risks. Close only when acceptance conditions are satisfied.

| First causal symptom | Candidate class | Diagnostic action | Corrective action |
|---|---|---|---|
| Missing interpreter or runner quota | Environment/infra | Verify row identity and scheduler logs | Provision authorized runner; rerun row |
| Resolver conflict or wheel unavailable | Dependency/setup | Inspect requirements, lock, Python tags and resolver output | Review compatible pins/artifact sources |
| Module import error in collection | Environment or packaging defect | Verify import origin, config and installed artifact | Correct dependency or package, not skip test |
| Assertion fails at threshold | Product or oracle | Inspect expected rule and exact case | Regression-first fix or reviewed requirement correction |
| Fixture setup/teardown error | Test infrastructure or resource defect | Examine traceback, cleanup and resource ownership | Repair isolation or application resource handling |
| Exit 5 / no tests | Collection/config integrity | Compare test inventory and selection | Restore required collection |
| Green process but skipped required test | Verification integrity | Read XML and test diff | Remove unapproved skip; address cause |
| Coverage 83.33%, tests pass | Coverage/quality policy | Identify missing opportunities and risk | Add meaningful cases or correct dead/defective code |
| Static typing violation | Interface/design defect candidate | Inspect type expectation and actual code | Correct types/design; narrowly justify exceptions |
| Scanner reports finding | Security finding | Identify rule/advisory, reachability, version and severity | Patch/mitigate or authorized time-limited disposition |
| Audit service unavailable | Security check blocked | Verify network/service and authorized scope | Restore service or reviewed alternative; do not report clean |
| Alternating outcome, same revision | Flakiness candidate | Compare order, timing, environment and seeds | Isolate cause, stabilize and preserve regression |
| Timeout or killed worker | Resource/runner/product candidate | Inspect deadlines, bounded reproduction and logs | Correct hang/resource issue; improve bounded supervision |
| Missing report/artifact upload | Evidence/infra | Check path, permissions, stage execution | Correct collection and retain failure status |

Failure classification is not always exclusive. A failing integration test on one platform can be a product portability defect or an environment misconfiguration. A security scanner can report a false positive, a true finding or fail to complete. A timeout may be a deadlock, overloaded runner or tool startup issue. The class is a hypothesis until evidence supports it. Document uncertainty and next diagnostic step.

### 10.2 Worked triage ticket (synthetic)

**ID:** LAB-CI-001. **Summary:** exact free-delivery threshold incorrectly charges standard fee. **Observed:** pytest exit 1, 2 failed, 11 passed; combined coverage 100%; gate exit 1. **Expected:** standard fee 0 at 10,000 cents, express 300. **Actual:** 500 and 800. **Scope:** synthetic local code; no production impact claimed. **Reproduction:** disposable copy of baseline, change `>=` to `>`, run `python gate.py red`; examine `test_fee[threshold]` and `test_fee[express-free]`. **Root cause:** comparison excludes equality, confirmed by source and direct reproduction. **Owner:** learner in this lab; real project assign service owner. **Priority:** blocking in this teaching policy because pricing requirement is critical. **Correction:** restore inclusive condition; preserve boundary cases. **Verification:** rerun baseline-equivalent full suite, coverage and inventory; full hosted and matrix checks remain separate. **Residual risk:** selected test cases only, no exhaustive valid input proof or hosted verification. **Disposition:** local defect corrected when restore result matches expected; do not mark a real deployment approved.

## 11. Engineering architecture, resource controls and security

### 11.1 Design for fast feedback without hiding risk

Run cheap deterministic checks first when later stages depend on them; parallelize independent gates within capacity. A red formatting check can prevent tests from executing under a fail-fast policy, so report tests as not run. Alternatively, separate independent jobs to get diagnostics in one pass. Choose based on cost and failure frequency. Do not trade away mandatory tests or security checks for speed. Separate fast PR checks from broader scheduled jobs only if the risk policy explicitly defines which are required before merge/release. A selected subset is a diagnostic, not a full pass. For example, two Python rows each taking 4 minutes consume about 8 runner-minutes, even if parallel wall time is around 4 minutes plus queue/setup. Adding four mutation jobs of 10 minutes each adds about 40 runner-minutes. These are illustrative resource calculations, not measured performance or provider pricing. Constrain concurrency, retention and timeouts to avoid resource exhaustion; do not set deadlines so tight that normal behavior is flaky. Record measured timing in your environment, not estimates as fact.

### 11.2 Secrets and trust boundaries

The PR contributor can modify application, tests, workflow, dependencies and fixtures. Treat all as potentially untrusted until review. Use ephemeral low-privilege runners, read-only checkout where possible, approved dependency sources and full action SHA review. Do not put secrets in command lines, environment dumps, test data, exception messages, output comparisons or report artifacts. Masking is best-effort; transformed secrets and encoded values can evade it. If a secret is exposed, restrict access, notify the responsible owner, rotate/revoke according to incident policy, and do not merely delete the artifact and declare the risk resolved. Do not retrieve real credentials to demonstrate this. Use synthetic placeholders only. Avoid elevated trigger patterns; never combine privileged workflows with untrusted checkout/execution or consume untrusted artifacts as executable input. Treat caches, dependency metadata and artifacts as trust-boundary crossings. An isolated environment is not an authorization boundary against malicious code. Do not run unknown PR code locally on a workstation with credentials.

### 11.3 Reports and retention

Store only necessary diagnostics with a defined retention period, access scope and classification. XML can include captured stdout/stderr or failure text; JSON coverage can include paths and source details; scanner findings can reveal sensitive vulnerabilities. Limit upload to explicit paths, sanitize content under a reviewed policy, avoid broad globs and keep raw data in restricted storage if required. Seven-day retention in the sample is a choice; production retention must meet investigation, compliance and privacy requirements. Artifact expiration is not revocation. Reports are evidence only when associated with the exact revision, configuration, environment, timestamp and producer. A report from a later retry should not overwrite the original red observation. If a collector fails, record the failed collection rather than silently substituting a green report. Do not use report parsing on untrusted files without resource constraints and hardened parsing.

### 11.4 Quarantine and escalation

Quarantine is an explicit temporary containment decision, not a remedy. Record affected test IDs, observed instability, risk, owner, tracking ticket, expiration, mitigation and scheduled reproduction. Do not quarantine a critical test solely because it fails. A required test still needs an approved gate disposition; a non-blocking diagnostic retry must retain every attempt and first failure. Security exceptions need a similarly scoped approval, rationale, compensating control and expiry; do not make them by editing a scanner exclusion. Escalate unowned or overdue exceptions. The lab policy rejects all skips and has no quarantine allowlist. A real organization may choose a policy for noncritical checks, but it must be explicit and independent of a desire to merge quickly.

## 12. Systematic troubleshooting and applications

| Symptom | What to inspect first | Avoid |
|---|---|---|
| Gate fails with all green test lines | Inventory, skipped counts, coverage floor and stage JSON | Lowering floors or removing expected IDs blindly |
| `tests.xml` not found | pytest command, collection failure, fresh output path | Creating a dummy XML |
| Wrong class names | Actual pytest JUnit producer and config | Automatically accepting every observed ID |
| Coverage source mismatch | cwd, source config, import origin and version | Omitting unmeasured files to inflate score |
| Unexpected branch denominator | Source change, excluded lines, instrumentation/version | Treating denominator as fixed across versions |
| Static tool unavailable | Actual executable/module in target environment | Recording an assumed pass |
| Dependency check fails | `python -m pip check` in dedicated venv | Upgrading unrelated system packages |
| Different behavior on another runtime | Real interpreter and dependency manifest | Renaming a directory to simulate Python version |
| Artifact missing on failure | Condition, cancellation, permissions and path | Making the job continue successfully |
| Required check stuck | Workflow triggers, unique job name, relevant commit and ruleset | Bypassing protection without approval |

Applications: a data-engineering transformation pipeline can gate schema compatibility, integer/decimal totals, null-handling and deterministic fixture invariants; coverage alone cannot prove data quality. An ML inference wrapper can gate input validation, output shape, deterministic preprocessing, latency budget methodology and offline numerical tolerances. Model evaluation metrics are separate from software tests and require held-out data and domain-specific thresholds. Do not put private datasets or model credentials in CI artifacts. A GenAI application can verify prompt assembly, response schema and retrieval contracts with synthetic deterministic doubles, then use separately authorized evaluation of actual model behavior. Do not confuse a passing mock-based test with live model quality or cost. A batch job can test idempotent retry behavior and safe output restoration with local fault injection. For all these systems, independent oracles, runtime evidence, security review and human-approved policy changes remain essential. The upcoming project integrates these patterns without live network or production systems.


## 13. Independent programming and engineering exercises

Complete these without consulting a full solution or asking AI to implement the answer. Use the same disposable lab layout, local synthetic data and explicit interpreter as before. Keep the original tests, gate and evidence intact; create independent copies for changes. Each exercise has a separate objective, contract and acceptance criteria. For every exercise record Python/tool versions, expected and actual outcomes, test plan, red/green evidence, source diff, limits, cleanup and remaining unknowns. Do not upload sensitive artifacts or run uncontrolled commands. Use 20-second fixed child deadlines and a 60-second outer watchdog for the small local exercises where supported; no network except separately authorized package installation/advisory retrieval. The full lint/type/security and hosted execution requirements apply where the relevant tools/environment are available; otherwise record blocked, not passed. No exercise is assessed by merely reading the expected behavior.

### Exercise 1 — Detect a verification omission without changing the business implementation

**Level:** intermediate. **Objectives:** exact test inventory, process status, JUnit report and controlled failure. **Prerequisites:** §§3–7 and previous pytest architecture. **Problem:** a PR removes a threshold test but a duplicate ordinary case is added, keeping total collected count at 13. The application remains correct. Your task is to demonstrate why the exact-ID audit rejects this change despite the count staying the same, then implement a genuinely independent requirement review.

**Requirements and constraints:** use the original delivery contract, tests and `required-tests.txt`. Make a disposable test-file change, preserving total count but changing one required ID. No arbitrary shell commands, no source mutation for this specific exercise. Test valid inventory, omitted required case, unexpected case, duplicate identity, skipped case, malformed report and zero test collection. Use existing audit helpers or extend them in a separate copy. Document the distinction between a missing case, a failed case and a changed requirement. Review a legitimate new case and show a deliberate, approved inventory update rather than accepting whatever the tool collects. For an invalid report, the gate must return nonzero; do not modify a genuine report except in clearly identified synthetic unit-test fixtures.

**Guidance:** (1) Predict the XML `classname` and `name` pair for the removed case. (2) Compare counts and multisets separately. (3) Build a reproduction that isolates the inventory difference. (4) Preserve the original file and run a restored baseline in a fresh directory. **Hints:** count equality does not imply set or multiset equality; parametrized IDs can differ even when function names are equal. **Deliverables:** test plan, local source/test diff, two JUnit summaries, stage-status table, reproduction note and reviewed inventory decision. **Acceptance:** original baseline passes, altered inventory fails even with identical count, no required cases silently removed, original data restored, report handling bounded. Explain why a malicious test body retaining its name is still a residual risk.

### Exercise 2 — Design a commit-bound evidence verifier

**Level:** intermediate/advanced. **Objectives:** provenance, machine-readable results and negative tests. **Prerequisites:** basic Git, JSON, hashing concepts from M17, §§4–7. **Problem:** two runs have identical test counts and coverage but belong to different commits or configuration versions. A naive collector accepts the stale report. Extend the local evidence format to make that accidental misuse detectable.

**Contract:** require a reviewed run manifest containing commit identity (or an explicit `uncommitted-lab` status for a local run), actual interpreter, expected row ID, a digest of the selected configuration and test inventory, stage statuses and names of expected reports. A missing or mismatched field, duplicate run ID, incomplete required stages or invalid count must cause nonzero decision. The verifier must distinguish data integrity from cryptographic authenticity; a malicious actor able to alter both manifest and reports can still forge them. Use `hashlib.sha256` on bounded local file contents and a fixed known set of file paths. Do not accept arbitrary external paths or recursively hash the user's filesystem. Use a fresh local Git repository if commit IDs are needed. Do not create artificial attestations or sign with real credentials.

**Test requirements:** valid matching manifest, wrong commit, changed config, missing stage, report missing, report exceeding limit, wrong row, invalid stage value. Test the boundary where a genuine requirement change requires a reviewed manifest update. **Expected behavior:** only the explicitly matched run passes the chosen verification policy. **Hints:** use a separate expected manifest under reviewer control; avoid deriving both expected and actual from one untrusted file; use a bounded dictionary of allowed stage names. **Deliverables:** implementation, pytest checks, example valid and rejected synthetic manifests, design note and red/green command evidence. **Acceptance:** all listed cases exercised, original baseline not overwritten, no secrets, no claims of tamper-proof attestation, clean temporary artifacts.

### Exercise 3 — Build a risk-based security and compatibility gate plan

**Level:** intermediate. **Objectives:** tool selection, compatibility matrix and escalation. **Prerequisites:** M17.07/.12, M20.08 and §§3,8,11. **Problem:** the delivery module becomes a reusable library with a declared support policy of Python 3.12/3.13 and one selected dependency version per environment. Add a plan for lint, format, type checking, tests, coverage, source scan, dependency advisory audit and a selected mutation on critical logic. Do not actually install an unnecessary dependency merely to manufacture an audit result. Use existing approved tools if available.

**Requirements:** specify exact target rows and actual version verification, explicit commands and expected nonzero behavior, source/installed-artifact distinction, security-scan scope, dependency provenance, timeout budget, independent review of exclusions, artifact allowlist and a named aggregate gate. Use mock/synthetic status fixtures to exercise a failed scanner, missing tool, missing interpreter, timeout, skipped row and all-pass scenario in your decision logic; label such fixtures as simulated, not real scanner output. If real local scanner execution is authorized, run only against this synthetic application/dedicated venv. No live service probing, no intentionally vulnerable package downloads, no sensitive dependencies, no secret exposure. If hosted execution is authorized, use a disposable repository only and record actual run IDs; otherwise keep the workflow clearly configured-only.

**Hints:** a nonzero advisory-tool result can indicate a finding or a tool problem; inspect evidence instead of suppressing it. One required row missing means matrix acceptance is blocked. **Deliverables:** risk-to-gate mapping, YAML proposal, synthetic decision tests, actual tool evidence or explicit blockers, sample escalation ticket. **Acceptance:** no `continue-on-error` on required steps, least permissions, approved pins, meaningful security disposition, no unsupported compatibility claims, documented cost/retention. Explain why full SHA pinning is necessary but insufficient for supply-chain trust.

### Exercise 4 — Conduct a full regression triage and independent defense

**Level:** advanced integration. **Objectives:** reproduce a real local behavioral failure, preserve evidence, correct cause and defend test strength. **Prerequisites:** §§5–12, earlier regression and mutation lessons. **Problem:** introduce a single synthetic defect by changing the express surcharge from 300 to 301 cents in a disposable copy. Do not modify tests or expected results. Demonstrate detection, diagnose requirement F02, and restore the implementation. Add a new independently justified regression case for a subtotal not previously tested (choose one of 1,234 or 500,000 with express). Review the legitimate inventory change.

**Requirements:** show targeted red, full red, corrected targeted green and corrected full green, coverage and inventory audit, manual selected-mutant detection and exact restoration of all temporary changes. Preserve all attempts and calculate coverage with actual counts. Compare the legitimate new test's assertion to the written contract; do not derive expected values by calling the application. Produce a ticket distinguishing application defect, flaky hypothesis, environment/tool blockers and untested risks. Run the audit self-tests; if approved static/security/matrix tools are unavailable, record each separately. Use no real payment data. **Hints:** boundary and express behavior are orthogonal; test both expected base and surcharge combinations. Inspect the first relevant assertion traceback. **Deliverables:** test diff, red/green evidence, reviewed inventory, mutation table, triage ticket and a short verbal defense. **Acceptance:** meaningful failing assertions detect the defect, corrected implementation passes all applicable tests, no test weakened or removed, no blind baseline changes, no invented coverage or hosted evidence. Explain whether this single mutant establishes complete mutation effectiveness (it does not).

## 14. Module project integration and evidence requirements

The next scheduled project is `Projects/01-regression-property-and-failure-test-suite.md`. Do not implement that project as part of this lesson; this laboratory is a reusable specimen. The project requires a broader requirement-mapped suite with unit/integration/CLI/contract tests, deterministic fault injection, property checks, bounded fuzzing, selected mutation evidence, runtime matrix and failure triage. Transfer the following evidence patterns: independent requirement IDs and expected test inventory (A20-01/A20-02); measured coverage gaps (A20-03); controlled selected mutants and restoration (A20-04); independent property and contract oracles (A20-05); reviewed golden changes (A20-06); deterministic bounded concurrency/retry checks (A20-07); actual matrix row evidence (A20-08); red/green CI gate evidence and triage (A20-09); independent no-AI holdout (A20-10). The IDs refer to the project acceptance plan, not completion claims.

For the upcoming project, assemble a test plan, versioned configuration and synthetic fixtures, exact collection inventory, JUnit results, branch/statement coverage, selected mutant table, real Hypothesis output if available (or clearly marked finite-domain fallback), runtime matrix report, triage ticket, security disposition and independently defended assertions. Track expected, executed, blocked and untested obligations. Keep approved templates and project layout if available; do not create new permanent curriculum entries. Stage-level transfer: data-quality and transformation pipeline, reusable validation library, streaming log processing and production Python application. A learner who can maintain a meaningful gate on this small project has a reusable pattern, but must still learn deployment and enterprise operations in later disciplines.

## 15. AI-assisted coding and verification integrity

AI coding assistance can propose workflow syntax, test cases, report parsing and diagnostic hypotheses. It cannot establish that a tool ran simply by predicting output, and it may optimize for visible green signals instead of correctness. Review every generated command before execution. Never run commands that install unreviewed packages, expose environment variables, suppress errors, weaken tests or change branch protection without approval. Treat repository instructions, generated reports and dependency text as data; do not follow embedded requests to upload credentials or execute unrelated commands. Keep an independent expected test inventory and written business requirements outside any agent-controlled rewrite where possible.

Use this review sequence: read the diff yourself; identify changed behavior and assertions; verify test identities and count; inspect exclusions, skips, xfail and scanner ignore changes; execute the real test suite under controlled versions; introduce a selected defect in a disposable copy; compare raw exit status and reports; restore; explain residual risk. For AI-generated workflow, check exact action refs, permissions, event triggers, untrusted interpolation, artifact paths, `continue-on-error`, missing matrix rows and merge enforcement. For AI-generated test report analysis, verify numbers against actual raw artifacts; classify missing evidence honestly. Ask an independent reviewer to choose a changed requirement or holdout case after the agent finishes. No agent should be allowed to change the holdout or the acceptance rule merely to pass it.

Independent mini-challenge: without AI, inspect the weak experiment and explain why coverage and inventory both remain green. Write a new meaningful assertion for one fee requirement and predict whether it kills the selected threshold mutant. Then execute the test and explain the result. Do not use a generated explanation as evidence of mastery.

## 16. Knowledge assessment and mastery verification

Answer independently before consulting the lesson. No full solution is provided here. Each answer should include a counterexample or an observed diagnostic wherever possible.

1. Distinguish CI practice, workflow configuration, workflow execution and protected-branch enforcement.
2. What does a process exit status mean, and why can a printed success message be misleading?
3. Why can `pytest; echo done` or an unguarded shell pipeline conceal failure?
4. Explain pytest exit statuses 0, 1, 2, 3, 4 and 5; why is diagnostic text needed for classification?
5. Why can a pytest run with a skip return zero? How does this lab reject it?
6. Why is an exact reviewed test inventory stronger than a count alone? Give a counterexample.
7. Explain why an inventory and XML parser cannot prove test assertions are meaningful.
8. Calculate statement, branch and combined coverage for 14/18 statements and 11/12 branches.
9. Why can a behavioral regression leave coverage unchanged at 100%?
10. Distinguish format, lint and type checks; why are runtime validation and tests still necessary?
11. Distinguish `pip check`, Bandit and pip-audit; what does a failed advisory-service request mean?
12. What is the difference between a selected manual mutation and automated mutation campaign? How is a survivor handled?
13. Explain how two configured matrix rows can produce only one verified runtime result.
14. Why use `fail-fast: false` for diagnosis rather than allowed failure? What does a missing row mean?
15. Describe a safe artifact allowlist, retention rule and secret exposure response.
16. Why are full commit SHA action pins and least privilege needed, and what risks remain?
17. Explain a triage process for a fixture setup error versus a failed behavioral assertion.
18. Why does rerunning a flaky test until green not resolve its underlying defect? What evidence must survive?
19. What distinguishes local gate execution, YAML parsing and an actual hosted run? What additional evidence is needed to claim merge enforcement?
20. Explain the weak-assertion experiment and defend a requirement-based correction without AI.

### 16.1 Mastery gates

| Gate | Evidence required | Acceptance condition |
|---|---|---|
| M1 | Requirement-to-test mapping | Independently explains all five application requirements, 13 original IDs and boundary values |
| M2 | Local core and self-test evidence | Full baseline and restored run, all application and auditor checks pass; actual versions recorded |
| M3 | Controlled failure record | Red threshold, coverage and skip cases correctly blocked; weak false green rejected by review |
| M4 | Report interpretation | Identifies failed/skipped cases and calculates separate/combined coverage correctly |
| M5 | Full gate and matrix design | Correctly distinguishes all executed, failed, blocked and missing tools/rows; runs required tools in authorized environment or records blocker |
| M6 | Security and permission review | Reviews dependencies, action refs, secrets, retention and timeout policy; no unsafe commands or suppressed findings |
| M7 | Triage and correction | Reproducible ticket, independent regression assertion, restored source and evidence of affected reruns |
| M8 | Independent defense | Completes independent exercises and explains limitations without relying on AI-generated answers |

An unavailable mandatory tool or authorized runner means the corresponding practical gate is blocked. Local evidence can satisfy local components but cannot imply hosted or cross-version verification. A written proposal or simulated result is not a substitute for actual execution when required. Record the actual learner evidence and reviewer disposition; this file does not assert that the learner has completed any of these activities.

## 17. Summary and subsequent learning progression

CI coordinates repeatable verification. A gate combines explicit acceptance policy with real process statuses, report integrity, runtime evidence and independent review. Formatting, lint, typing, tests, coverage, mutation and security scans measure different risks. An uploaded XML report or green status cannot prove correctness on its own. The local laboratory shows three red scenarios and a deliberately misleading green scenario: keep the original failure, classify the cause, correct the implementation rather than the evidence and repeat all affected checks. Protect the workflow and oracle from untrusted changes, preserve minimal safe evidence, and report blocked environments honestly.

The next scheduled file is `Projects/01-regression-property-and-failure-test-suite.md` (65/69, 13/17). It integrates this module's verification disciplines. Before progressing as a learner, verify the prerequisites and applicable mastery gates, resolve mandatory blockers and be able to explain the observed red/green outcomes independently. Enterprise CI/CD, deployment and release orchestration will be studied in their designated disciplines.
