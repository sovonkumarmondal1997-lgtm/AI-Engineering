# 08 — Test Matrices with tox and Nox

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/`  
**Lesson:** 20.08 | **Category position:** 63/69 | **Module position:** 11/17  
**Level:** Intermediate — from runtime isolation to evidence-driven compatibility engineering.  
**Teaching configuration:** CPython 3.12 and 3.13; pytest 9.0.2; packaging 25.0 and 26.1; tox 4.68.2; Nox 2026.10.20. These are selected teaching pins, not recommendations to use the newest release or assertions of support.  
**Suggested study effort:** 5–8 hours, plus independent implementation and remediation.

## 1. Purpose, prerequisites and learning outcomes

Consider a Python tool that selects eligible versions of an internal software package. On your laptop, every test passes. A teammate installs another supported Python version and upgrades a library that parses version identifiers. Their tool rejects a legitimate release. Both developers have the same source code, but not the same execution environment. A single green test run describes one environment, not all environments that the organization promises to support.

A runtime test matrix turns compatibility promises into explicit combinations of inputs to the *test execution system*. Instead of maintaining separate test code for each Python version, we run the same requirement-based suite with different interpreters and dependencies. tox and Nox automate creation of environments, dependency installation and execution of commands. They are orchestration tools, not replacements for pytest or independent correctness oracles. This lesson introduces both, explains when to select either, and builds a small, auditable compatibility laboratory.

### 1.1 Prerequisite bridge

| Prerequisite | Readiness check | If not ready |
|---|---|---|
| M08 packaging and environments | Explain a module, installed distribution, interpreter, `pip`, `venv`, dependency specification and `python -m` | Create a disposable virtual environment and run its Python by full path |
| M24 compatibility preview | Explain why an API's supported versions and an observed result differ | Read §2 and distinguish target, observed and unsupported |
| M09.02/.03/.04/.09/.10 | Write parametrized boundary tests; explain setup and collection failure | Repeat pytest and regression-first exercises |
| M17.12 and M18.07 | Explain why an unreviewed package index and unrestricted upgrades are risky | Revisit dependency provenance and change review |
| M20.03/.05/.06 | Explain fixture isolation, plugin autoload and subprocess return codes | Repeat an isolated test and verify its status |
| M20.09–11 | Explain independent oracles and deterministic compatibility fixtures | Repeat a bounded local test with specified expected values |

A Python interpreter runs Python code. A *distribution* is installable project material with metadata; a Python import name need not equal a distribution name. A virtual environment usually points to an existing base interpreter while providing separate installation directories. Creating a virtual environment is not the same thing as installing a new Python version. If you use CPython 3.13 to create three environments, you have three environments running 3.13, not three distinct runtime versions. Do not simulate 3.12 by naming a directory `py312`.

This lesson assumes the learner can create and use a local venv and read a short Python program. Full runtime-release support policy belongs to M24; comprehensive CI, branch protection, quality gates and hosted reports belong to 20.12; containerized runtime provisioning, fleet management and distributed build systems belong to later disciplines. No advanced cloud setup or concurrency code is mandatory here.

### 1.2 Learning outcomes

After the guided labs and independent exercises, you should be able to:

- Derive a bounded compatibility matrix from a declared support policy and dependency constraints.
- Distinguish orchestrator Python, target Python, installed dependency versions, operating system, architecture, test inputs and installed artifact.
- Explain tox's environment-oriented configuration and Nox's session-oriented execution model.
- Configure equivalent test rows using both tools, select a subset, inspect the actual interpreter, and handle missing interpreters honestly.
- Use explicit dependency versions, isolate test commands, distinguish reuse from recreation and reason about installation reproducibility.
- Collect per-row evidence, detect false green matrix claims, classify environment failures and preserve meaningful regression assertions.
- Explain cost, security, portability and limitations, and defend a supported-version statement without AI.

**Learning route:** §§2–4 theory, §§5–9 guided implementation, §§10–12 diagnostic and architecture reasoning, §13 independent exercises, §§14–16 project, AI and mastery, §17 review. Predict results before running a command. Do not treat reading as demonstrated competence.

## 2. First principles of compatibility and test matrices

### 2.1 A support policy is a requirement, not a result

Compatibility means that a specified interface or observable behavior works under stated conditions. It is not an unlimited promise that all internals, all platform APIs or future dependencies behave identically. A package can declare `requires-python = ">=3.12,<3.14"` in project metadata; that is an installation constraint on Python versions, not a test report. A maintainer might publish Linux x86-64 support only while allowing installation on other platforms. Separate installation metadata from the documented support policy, tested combinations and known exceptions. Classifiers also do not establish evidence.

A *matrix axis* is a variable with selected values. A *row* is one combination, such as CPython 3.13, Linux x86-64, packaging 26.1 and pytest 9.0.2. A *matrix job* is the execution of a row, including environment preparation, dependency installation, runtime verification and test execution. An *orchestrator* coordinates these actions. A *test runner* discovers and executes test cases and produces a result. A *fixture* supplies test data and state. These are separate responsibilities even when one tool provides several conveniences.

| Dimension | Examples | Why it matters |
|---|---|---|
| Runtime implementation | CPython, PyPy | Language implementations may differ in extension support and performance |
| Runtime version | 3.12, 3.13, patch release | APIs, deprecations, grammar and dependency wheel compatibility |
| Runtime build | regular CPython, free-threaded build | Concurrency and extension behavior can differ |
| Platform | Linux, Windows, macOS | Paths, process behavior, file handles, shell and signal semantics |
| Architecture | x86-64, ARM64 | Native wheels, numerical libraries, operating-system packages |
| Application dependency | packaging 25.0, 26.1 | API behavior, constraints and transitive dependencies |
| Test dependency | pytest 9.0.2 | Test collection, plugins, reporting and configuration |
| Artifact | source checkout, installed wheel | Import paths and missing packaged resources |
| Environment configuration | timezone, locale, optional feature flag | Parsing, formatting and behavioral variation |

A parametrized pytest test changes *function inputs within an environment*. A runtime matrix changes *the environment in which the test process runs*. Neither substitutes for the other. Running 30 tests across four jobs means up to 120 test-item executions but not 120 independent behaviors or 120 distinct source tests. Similarly, high statement coverage in one environment does not guarantee compatibility on another.

### 2.2 Constructing a matrix mathematically

For the teaching application we choose these axes:

- Interpreter: CPython 3.12, 3.13.
- Application dependency: packaging 25.0, 26.1.
- Host: Linux x86-64 (one OS/architecture combination).
- Test harness: pytest 9.0.2 and selected dependencies (held fixed).

The full Cartesian product has `2 × 2 × 1 × 1 = 4` rows. Name each explicitly:

| Row ID | Python | packaging | pytest | Host |
|---|---|---|---|---|
| `py312-pack25` | 3.12 | 25.0 | 9.0.2 | Linux x86-64 |
| `py312-pack26` | 3.12 | 26.1 | 9.0.2 | Linux x86-64 |
| `py313-pack25` | 3.13 | 25.0 | 9.0.2 | Linux x86-64 |
| `py313-pack26` | 3.13 | 26.1 | 9.0.2 | Linux x86-64 |

Why choose two dependency versions? A library can alter parsing, normalization, error type or accepted input between releases. Holding pytest fixed isolates an important experimental variable. Pinning test tools also reduces surprise during diagnosis. The two selected versions do not represent every release between them. The application policy is a test target, not a claim that every possible Python patch and every intervening packaging release is certified.

Suppose support expands to three operating systems and two architectures on every system. The theoretical count becomes `2 × 2 × 3 × 2 = 24`. Not all combinations are necessarily available or relevant; a runner image or dependency wheel may be missing. An excluded row must have a policy-based explanation, not simply a history of failure. If OS A supports both architectures, OS B supports one and OS C supports one, the host axis has four valid host pairs rather than six: `2 × 2 × 4 = 16`. Document the specific exclusions.

### 2.3 Choosing valid, useful combinations

Start from the product's support promise. Consult metadata and upstream release documentation for the intersection of Python ranges and supported dependency versions. Then identify risky dimensions: minimum supported versions, maximum tested versions, newly introduced releases, native extensions, platform-dependent filesystem APIs, known regressions and deployment-critical combinations. Select all mandatory rows for a small matrix. For a larger system, explicitly choose a representative fast subset for local or pull-request use, and a broader release or scheduled suite. Pairwise selection can cover pairs of factor values, not necessarily higher-order interactions. Security-critical or contract-critical rows should not be dropped merely to improve throughput.

A compatibility constraint such as `packaging>=25,<27` leaves the resolver choices; two pins in a test matrix intentionally exercise two exact releases. A minimum version test must actually install that version, not merely let a resolver select a more recent version inside a range. If constraints conflict, record resolution failure and review policy. Do not solve an unsatisfiable environment by silently loosening a pin or using a different interpreter.

### 2.4 Define the status vocabulary before execution

| Status | Meaning | Accept as required compatibility evidence? |
|---|---|---|
| Planned | Config exists; no run attempted | No |
| Blocked | A required tool, interpreter, dependency or runner is unavailable | No |
| Skipped | Tool or policy deliberately omitted a row | No, unless row was explicitly optional; still not verified |
| Setup failed | Environment creation or installation failed | No |
| Identity failed | Actual runtime/dependency does not match declared row | No |
| Test failed | Test command returned unsuccessful status; inspect phase | No |
| Invalid evidence | Report missing, stale, malformed, incomplete or inconsistent | No |
| Passed | Required commands and meaningful checks succeeded in the actual environment | Yes, only for that specific observed scope |
| Excluded | Outside an approved support policy with recorded reason | Not required; no claim of passing |

A missing interpreter is not a test of the application. A dependency resolution error is not automatically a behavioral bug in the application, though it may reveal a broken installation contract. A test assertion failure is not automatically a product defect: fixtures, oracle and test infrastructure must also be reviewed. Distinguish the first failing layer before applying corrective action.

## 3. How isolated test execution works internally

### 3.1 Environment layers and process boundaries

```text
Developer shell / CI runner (host OS, architecture)
  |
  +-- tool environment: Python hosting tox or Nox
        | reads reviewed configuration; selects row
        | discovers target interpreter; creates/reuses venv
        | installs requested packages and resolves dependencies
        v
      row environment (target interpreter + local site-packages)
        | invokes row Python using controlled command arguments
        v
      pytest process -> collection -> fixtures -> test items -> result
        | writes logs, exit status, JUnit report
        v
      per-row evidence -> independent comparison with declared policy
```

The interpreter used to install tox/Nox need not be the interpreter tested by the child. The selected target interpreter supplies Python executable/runtime; the environment provides an installation prefix and package lookup configuration. Activation is a shell convenience that changes command lookup; explicit executable paths are more auditable. `sys.executable` tells you the executable path in the running process; `sys.version_info` gives the runtime version; `sys.prefix` and `sys.base_prefix` help identify ordinary venvs. A venv can be configured to expose system packages, so different prefixes alone do not prove hermetic isolation. Inspect `pyvenv.cfg`, import origins and installed versions.

When running a child process, inherited environment variables, working directory, credentials, `PATH`, locale and filesystem remain relevant. A venv does not sandbox file access, network access or executable code. A plugin or dependency can execute code with the user's permissions. Run only trusted configurations and packages in a disposable, low-privilege environment. Module 17's supply-chain controls still apply.

### 3.2 Dependency installation and reproducibility

A package *requirement* specifies allowed versions; a *constraint* restricts resolution without itself requesting installation; a *pin* selects an exact version, and a lock or reviewed wheel set can capture resolved transitive versions and artifact identities. A package version is not a hash of its binary. Multiple platform-specific wheels or source distributions may share a version. An interpreter's compatibility tags and `Requires-Python` metadata affect artifact selection. Installation can build a distribution using additional build dependencies, which are another source of variation.

The lab pins the direct dependency and important test dependencies. It does not provide a full platform-specific hashed lock, an immutable OS image or a validated wheelhouse. Record actual installed versions with `python -m pip list --format=json` or metadata, and use `python -m pip check` to detect inconsistent installed requirements. Neither proves absence of vulnerabilities or correctness. A reproducible release process may need vetted lock files, controlled indexes, hashes, immutable runner images, pinned build dependencies and recorded interpreter builds. Avoid mixing public and private sources carelessly. Do not print index credentials or copy unknown caches.

### 3.3 Reuse versus recreation

Reusing an environment saves creation and installation time. It can also retain a manually installed extra, generated output or stale package, especially if someone deliberately skipped install steps. tox normally tracks environment configuration and changes and may recreate/update when necessary; exact invalidation depends on version, settings and plugins. Nox commonly recreates session environments by default; explicit reuse options alter that lifecycle. Recreating the venv does not necessarily clear the package-download cache, outer tool environment, project directory or external data. Thus a clean release verification needs a clean workspace, reviewed dependency resolution and appropriate environmental controls in addition to fresh venvs.

| Operation | What changes | What it does not establish |
|---|---|---|
| Rerun tests | Execute same suite again | Fresh dependencies or new interpreter |
| Reuse venv | Keep selected environment; tool may reinstall as configured | Absence of stale state |
| Recreate venv | Delete/rebuild tool-managed environment | Hermetic OS or network isolation |
| Fresh checkout/workspace | Avoid project-local leftovers | Trusted dependencies or interpreter identity |
| Install wheel outside checkout | Exercise installed artifact | Full compatibility or production behavior |

Do not remove arbitrary directories to force recreation. Use the tool's recreation option in an owned workspace. Save prior logs before replacing environments. For the lab, every report directory is write-once by convention: a repeat uses a new disposable workspace or an explicitly archived report directory. Never overwrite red evidence with green evidence.

## 4. Tool models — tox and Nox

### 4.1 tox: declarative environment orchestration

In tox 4, a configuration can specify environment names, dependency requirements and commands. Our lab uses `tox.ini` rather than a newer TOML configuration syntax to focus on a small, explicit example. The `[tox]` section declares shared orchestration settings; `[testenv]` defines shared run-environment settings. A generated environment list expands factors enclosed in braces. A Python factor like `py312` indicates Python 3.12; a factor like `pack25` can select a particular dependency line. For a named environment, tox resolves the configuration, finds the interpreter, prepares the environment, installs dependencies and executes commands. A failed command normally fails its environment; never use failure-ignoring options for mandatory tests.

| Field | Purpose in this lesson |
|---|---|
| `requires` | Specify requirements for the tox host environment; tox may provision a suitable host if needed |
| `env_list` | Declare default environments, including factor expansion |
| `skip_missing_interpreters` | Explicitly make unavailable interpreters fail rather than silently skip |
| `package = skip` | Skip installation of a project package for this source-only exercise |
| `deps` | Install test and runtime dependencies; factor-conditioned entries select the pin |
| `set_env` | Supply controlled command environment variables |
| `commands` | Run the same row runner with an environment-specific identity |
| `{env_name}` | Substitute current tox environment name |

Do not confuse `package = skip` with skipping dependencies. We intentionally test a local module with no packaging metadata. A distributable project should also exercise installed artifacts: define the project build metadata, remove the skip setting, choose an appropriate package mode and run artifact tests outside the checkout so source imports cannot shadow installed code. M20.06 already taught installed CLI verification. No installed application wheel is required for this lesson's small source lab.

Tox is especially suitable for teams with a standardized static matrix. The configuration is concise, can be reviewed as data, and supports factor expansion. It can also execute arbitrary commands configured by the repository, so declarative does not mean safe. Avoid adding shell snippets, external executable allowances or plugins without a reason.

### 4.2 Nox: Python-based sessions

A `noxfile.py` is imported and executed as Python code. Decorated functions describe sessions. `@nox.session(python=[...])` expands target interpreters; `@nox.parametrize(...)` expands additional factors. Nox calls a function with a session object representing the configured environment. `session.install(...)` requests package installation; `session.run(...)` executes a command. The session's requested `python` property is configuration, not proof that the executable matches. Our shared row runner checks the actual process.

A function-based session is useful when setup requires modest branching or reusable Python helpers. Resist writing a custom build platform merely to run tests. A Noxfile is code; reviewing it includes import-time side effects, dependencies, external commands and unsafe interpolation. In this lab, `venv_backend="venv"` uses the target interpreter's standard-library venv, and `download_python="never"` means missing interpreters are not fetched automatically by Nox. The explicit missing-interpreter error option prevents silent skipped sessions. The external-run error option limits accidental use of unapproved executables outside the session; it is not a sandbox.

### 4.3 Comparison and selection

| Criterion | tox | Nox |
|---|---|---|
| Main configuration style | Declarative INI/TOML | Python functions/decorators |
| Unit of execution | Named environment | Session (possibly parametrized) |
| Common matrix mechanism | Factors and environment lists | Interpreter lists and parametrization |
| Dependency setup | `deps`, packaging settings | `session.install`, explicit orchestration |
| Default environment lifecycle | Commonly reused when valid; recreation flag available | Commonly recreated; reuse configurable |
| Good fit | Stable, conventional project matrices | Flexible, small task/session workflows |
| Review burden | Understand expansion, substitutions and overrides | Understand Python execution and control flow |
| Core limitation | Does not prove installed runtime identity or test quality | Does not prove installed runtime identity or test quality |

Both tools can orchestrate linting, type checking and other tasks, but those tasks have different success semantics. This lesson focuses on identical behavioral tests for a controlled matrix. In a real repository, choose one main orchestrator unless there is a concrete migration or integration requirement. Here we intentionally configure both for comparison; running both does not double compatibility coverage when the environments are identical. Tool compatibility itself is a separate verification dimension.

## 5. Guided laboratory A — design the compatibility contract

**Objective:** Implement a bounded, local version-selection function and independent tests. **Difficulty:** Intermediate. **Prerequisites:** pytest parametrization, `ValueError`, dependency installation and basic packaging vocabulary. **Time budget:** 45–60 minutes, excluding downloads. **Security:** synthetic inputs only; no package downloads are triggered by the application; no public service or credentials. **Deliverables:** application module, tests, an expected-value table and a first test run. **Success:** correctly accept/reject the specified versions and detect both deliberately introduced defects later.

### 5.1 Problem statement and requirements

An internal release-selection tool accepts a candidate version identifier as a string. It must decide whether that identifier denotes an eligible stable public release. This is a synthetic version policy, not a general resolver or an actual application support policy.

| ID | Contract |
|---|---|
| R1 | Input must be a Python string of length 1–128 characters inclusive; invalid input raises `ValueError("invalid release identifier")` |
| R2 | Parse the version using public `packaging.version.Version` semantics; valid version spellings may normalize to the same value |
| R3 | Accept stable public version identifiers in the half-open interval `[1.2, 2.0)` under version ordering |
| R4 | Reject prereleases (including development releases) and local versions even if their ordered value falls inside the interval |
| R5 | Accept post-releases when they otherwise satisfy the interval and public-version rules |
| R6 | Return an actual Boolean, never mutate state, contact a service or install a package |
| R7 | Use deterministic, independently reviewed expected values under both selected packaging versions |

For clarity, the version domain here is a single public version identifier, not a requirement specifier or dependency URL. Python string length counts code points, not encoded bytes. The maximum length limits the size of parser input; it does not make arbitrary third-party code safe. There is no network connection, subprocess or filesystem access in the application function.

### 5.2 Reasoning before coding

Do not compare raw version strings lexicographically. For example, `"1.10" < "1.2"` is true as a lexical string comparison because the first differing digit is `1` versus `2`. Under version semantics 1.10 is newer than 1.2. The intended result for 1.10 is true, since 1.10 is before 2.0. The lower bound is inclusive, so 1.2 and 1.2.0 are both true; 2.0 is false. A prerelease like 1.5a1 is not eligible even though it lies numerically between the boundaries. A post-release like 1.5.post1 is eligible. A local label such as `1.5+local` is explicitly excluded. An epoch of 1 makes `1!1.5` outside the interval with epoch 0. These are decisions from requirements, not deductions copied from the implementation.

The `Version` object supplies comparison and normalized attributes. `is_prerelease` covers pre/development releases in its documented semantics. `local` is `None` for a version without a local label. The application explicitly checks input type to keep its own exception contract stable even if the dependency changes handling of non-string inputs. Catch the documented `InvalidVersion` exception, not every exception. The `raise ... from exc` form preserves causal context for authorized debugging; do not dump real sensitive inputs in public logs. Our tests use only synthetic values.

### 5.3 Workspace and files

Create a new disposable directory under your own workspace, for example `matrix-lab`. Do not create extra folders in the curriculum itself. The following files are learner-created artifacts embedded in this lesson, not additional scheduled curriculum files:

```text
matrix-lab/
├── release_policy.py
├── run_row.py
├── audit_rows.py
├── tox.ini
├── noxfile.py
└── tests/
    ├── test_release_policy.py
    └── test_row_identity.py
```

Generated environments and reports live under this disposable directory (or a dedicated local tools environment). Add `.tox/`, `.nox/`, `.venv*/`, `reports/`, `__pycache__/` and `.pytest_cache/` to its ignore policy if you use Git. Do not commit virtual environments, credentials or raw private logs. Preserve selected sanitized evidence separately.

### 5.4 Application implementation

**File: `release_policy.py`**

```python
"""Local synthetic release compatibility policy (no network or installation)."""
from packaging.version import InvalidVersion, Version

LOWER = Version("1.2")
UPPER = Version("2.0")
MAX_VERSION_LENGTH = 128


def eligible_release(candidate: str) -> bool:
    """Accept only public stable releases/post-releases in [1.2, 2.0)."""
    if type(candidate) is not str or not 1 <= len(candidate) <= MAX_VERSION_LENGTH:
        raise ValueError("invalid release identifier")
    try:
        value = Version(candidate)
    except InvalidVersion as exc:
        raise ValueError("invalid release identifier") from exc
    return (
        not value.is_prerelease
        and value.local is None
        and LOWER <= value < UPPER
    )
```

**Walkthrough:** module import constructs fixed `Version` bounds. A call checks the type and size before parsing. If parsing fails, the function raises a domain-level `ValueError` with a stable message. Otherwise the final Boolean expression checks the release type, local label and half-open interval. Python's `and` short-circuits; all clauses are Boolean comparisons, so the result is Boolean. The `<=` versus `<` boundary is intentional. There is no use of an implementation-derived expected value in the tests.

### 5.5 Independent behavioral assertions

**File: `tests/test_release_policy.py`**

```python
import pytest

from release_policy import eligible_release


@pytest.mark.parametrize(
    ("candidate", "expected"),
    [
        ("1.1.99", False), ("1.2", True), ("1.2.0", True),
        ("1.2.1", True), ("1.9", True), ("1.10", True),
        ("2.0", False), ("2.0.1", False), ("0.9", False),
        ("1.2rc1", False), ("1.5a1", False), ("1.5b2", False),
        ("1.5.dev1", False), ("1.5.post1", True),
        ("1.5+local", False), ("1!1.5", False),
        ("v1.2", True), (" 1.2 ", True), ("1.02", True),
        ("1.0.post999", False), ("1.99.999", True),
    ],
)
def test_release_contract(candidate, expected):
    assert eligible_release(candidate) is expected


@pytest.mark.parametrize("candidate", [None, True, 1.2, b"1.2", "", "x", "1..2", "1" * 129])
def test_invalid_identifier(candidate):
    with pytest.raises(ValueError, match="^invalid release identifier$"):
        eligible_release(candidate)


def test_length_boundary():
    assert eligible_release("1.2" + " " * 125) is True
    with pytest.raises(ValueError, match="^invalid release identifier$"):
        eligible_release("1.2" + " " * 126)
```

There are 21 valid-identifier cases with explicit expected decisions, eight invalid-identifier cases and one length-boundary test item with two assertions, for 30 application test items. The test cases for `v1.2`, surrounding spaces and `1.02` verify accepted alternative spellings under the documented parsing semantics. `is expected` verifies exact Boolean identity rather than truthiness. `pytest.raises` checks the type and anchored public error message, not a dependency-private exception. The expected values were specified from R1–R7; the tests do not call `Version` to derive their own expected decisions.

Before implementing, predict results for `1.2`, `1.2rc1`, `1.5.post1`, `2.0`, `1.10`, `1!1.5`, `True`, and the two length-boundary strings. Then run the tests using the setup in §6. Trace each assertion and classify invalid input separately from valid-but-ineligible input. A `False` result is a normal decision, not a test failure if the expected decision is false. A crash, incorrect return, wrong error or unexpected state change is a product failure candidate.

## 6. Guided laboratory B — establish the shared row runner

**Objective:** Separate runtime identity, dependency consistency, application tests and evidence. **Difficulty:** Intermediate. **Estimated time:** 60–90 minutes. **Requirements:** use exact Python and dependency identity, fixed subprocess commands, finite timeouts, a fresh per-row report directory and no automatic relabeling. **Deliverables:** `run_row.py`, its unit tests and a local manual run. **Acceptance:** a correctly provisioned row passes; wrong version or missing isolation fails before pytest; existing evidence cannot be silently overwritten.

### 6.1 Provision a trusted tools environment

Check available Python versions first. On Linux/macOS, use the installed interpreter commands or their known absolute paths:

```bash
python3.12 --version
python3.13 --version
python3.13 -m venv .venv-tools
.venv-tools/bin/python -m pip --version
```

On Windows, in PowerShell, use the installed Python launcher if present:

```powershell
py -3.12 --version
py -3.13 --version
py -3.13 -m venv .venv-tools
.\.venv-tools\Scripts\python.exe -m pip --version
```

If a command is missing, provision the interpreter through your approved operating-system, Python distribution or organization-managed installation method. Check the installed executable and runtime; do not download arbitrary binaries from a search result. If an interpreter cannot be installed, mark that row blocked. Installing tox/Nox does not certify a target interpreter. This lab's Linux x86-64 audit deliberately does not count a Windows/macOS run as Linux evidence; those platforms may run the tests with separate policy and report directories.

In the tools venv, from a trusted shell with an approved package index, install the selected orchestrator versions. The public-index commands below are appropriate only if authorized; an organization may require an approved internal mirror or wheelhouse. Review the package names and releases first. Do not run pip as administrator or use `--trusted-host` to bypass TLS validation. Do not add an unapproved extra index. Use finite network retry and request timeout settings and a whole-command timeout appropriate for your environment; pip's request timeout alone is not a full execution deadline.

```bash
.venv-tools/bin/python -m pip install --index-url https://pypi.org/simple --retries 1 --timeout 15 "tox==4.68.2" "nox==2026.10.20"
.venv-tools/bin/python -m pip check
.venv-tools/bin/python -m tox --version
.venv-tools/bin/python -m nox --version
```

PowerShell uses `.\.venv-tools\Scripts\python.exe` in place of the tools interpreter above. The commands install orchestrators and their resolved dependencies, not the application dependency matrix. If unavailable, use the explicitly labeled manual fallback below. Do not import a stub named `nox` or fake the output of `tox list` to claim the real tool ran. Exact pinned orchestrator validation remains required for mastery.

### 6.2 Write the shared row runner

**File: `run_row.py`**

```python
"""Small local row runner; no arbitrary commands or external targets."""
import argparse
import json
import os
import platform
from importlib import metadata
from pathlib import Path
import subprocess
import sys
from time import monotonic

ROOT = Path(__file__).resolve().parent
ROWS = {
    "py312-pack25": ("3.12", "25.0"),
    "py312-pack26": ("3.12", "26.1"),
    "py313-pack25": ("3.13", "25.0"),
    "py313-pack26": ("3.13", "26.1"),
}
RUNNERS = ("tox", "nox", "manual")
PYTEST_VERSION = "9.0.2"


def validate_identity(row, implementation, python_minor, packaging_version,
                      pytest_version, isolated):
    expected_python, expected_packaging = ROWS[row]
    if implementation != "CPython":
        raise ValueError("wrong interpreter implementation")
    if python_minor != expected_python:
        raise ValueError("wrong Python minor version")
    if packaging_version != expected_packaging:
        raise ValueError("wrong packaging version")
    if pytest_version != PYTEST_VERSION:
        raise ValueError("wrong pytest version")
    if not isolated:
        raise ValueError("expected a virtual environment")


def run_step(argv, log, env, seconds):
    # Only caller-owned, fixed commands. No shells or background workers.
    with log.open("x", encoding="utf-8") as stream:
        try:
            result = subprocess.run(
                argv, cwd=ROOT, env=env, stdout=stream,
                stderr=subprocess.STDOUT, timeout=seconds, check=False,
            )
        except subprocess.TimeoutExpired:
            return {"status": "timeout", "returncode": None}
        except OSError as exc:
            return {"status": "launch-error", "error_type": type(exc).__name__,
                    "returncode": None}
    return {"status": "passed" if result.returncode == 0 else "failed",
            "returncode": result.returncode}


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("runner", choices=RUNNERS)
    parser.add_argument("row", choices=tuple(ROWS))
    args = parser.parse_args()
    out = ROOT / "reports" / f"{args.runner}-{args.row}"
    try:
        out.mkdir(parents=True, exist_ok=False)
    except FileExistsError:
        print("Report directory exists; preserve it before rerunning.", file=sys.stderr)
        return 2
    started = monotonic()
    evidence = {"runner_label": args.runner, "row": args.row, "status": "identity-error",
                "python": platform.python_version(), "implementation": platform.python_implementation(),
                "os": platform.system(), "architecture": platform.machine(),
                "executable": sys.executable, "isolated": sys.prefix != sys.base_prefix,
                "steps": {}}
    status = 2
    try:
        import packaging
        import pytest

        evidence["packaging"] = metadata.version("packaging")
        evidence["pytest"] = metadata.version("pytest")
        evidence["installed"] = sorted(
            (dist.metadata["Name"], dist.version) for dist in metadata.distributions()
        )
        validate_identity(
            args.row, evidence["implementation"],
            f"{sys.version_info.major}.{sys.version_info.minor}",
            evidence["packaging"], evidence["pytest"], evidence["isolated"],
        )
        for module in (packaging, pytest):
            if not Path(module.__file__).resolve().is_relative_to(Path(sys.prefix).resolve()):
                raise ValueError("dependency imported outside the virtual environment")
        if packaging.__version__ != evidence["packaging"] or pytest.__version__ != evidence["pytest"]:
            raise ValueError("module and distribution version disagree")
        env = os.environ.copy()
        for key in ("PYTHONPATH", "PYTHONHOME", "PYTEST_ADDOPTS", "PYTEST_PLUGINS"):
            env.pop(key, None)
        env["PYTEST_DISABLE_PLUGIN_AUTOLOAD"] = "1"
        env["PYTHONNOUSERSITE"] = "1"
        env["PIP_DISABLE_PIP_VERSION_CHECK"] = "1"
        env["PIP_NO_INDEX"] = "1"
        steps = evidence["steps"]
        steps["pip_check"] = run_step([sys.executable, "-m", "pip", "check"],
                                      out / "pip-check.txt", env, 15)
        if steps["pip_check"]["status"] != "passed":
            evidence["status"] = "dependency-check-failed"
        else:
            steps["pytest"] = run_step(
                [sys.executable, "-m", "pytest", "-q", "--strict-markers", "--strict-config",
                 "--junitxml", str(out / "tests.xml"), "tests"],
                out / "pytest.txt", env, 30,
            )
            evidence["status"] = "passed" if steps["pytest"]["status"] == "passed" else "test-command-failed"
            status = 0 if evidence["status"] == "passed" else 1
    except (ImportError, metadata.PackageNotFoundError, ValueError) as exc:
        evidence["identity_error_type"] = type(exc).__name__
        # Fixed validation messages, never a dump of arbitrary environment variables.
        if isinstance(exc, ValueError):
            evidence["identity_error"] = str(exc)
    finally:
        evidence["elapsed_seconds"] = round(monotonic() - started, 3)
        (out / "row.json").write_text(json.dumps(evidence, indent=2) + "\n", encoding="utf-8")
    print(f"{args.runner} {args.row}: {evidence['status']}")
    return status


if __name__ == "__main__":
    raise SystemExit(main())
```

This is a small teaching helper rather than a general matrix orchestration framework. tox, Nox or a learner can call it. It accepts only a known runner label and row identifier through `argparse` choices. The mapping `ROWS` is the declared matrix. The tool's environment name is an assertion about which environment is intended; the runner obtains actual runtime facts from `platform`, `sys.version_info` and `importlib.metadata`. It checks the implementation, Python minor version, exact dependency versions, venv prefix and import origins for both `packaging` and `pytest`. Metadata and module version attributes must agree. These are consistency checks for a trusted local process, not attestation against malicious code. A version label alone could be forged. Other transitive packages are inventoried but their origins are not all checked; this is not an exact lock verifier.

The fixed `pip check` command checks installed dependency consistency. If that command fails, no behavioral test run is counted. If successful, the runner starts the current row's interpreter with `-m pytest`, requests strict configuration/markers, disables unrequested plugin auto-loading, and selects the `tests` directory. Pytest's return status is recorded. A child with exit status 0 can still have skipped tests, so §9 performs an independent completeness check. The test subprocess runs from the known source directory. There are no shell commands, arbitrary executables, child-launched workers or network targets in this lab. `PIP_NO_INDEX=1` is set for the verification subprocesses, not for tool installation; it is not a network sandbox. Some environment variables are removed, but others are inherited; use a trusted clean environment with no unnecessary secrets.

The runner's 15-second dependency-check and 30-second pytest limits are pedagogical. `subprocess.run` handles a timeout of its direct child, waiting for termination before raising; process creation itself can delay timeout delivery, and descendants are not generally guaranteed to be killed. Do not extend this lab to uncontrolled subprocess trees. Provisioning and installing packages takes place before the runner and is not bounded by these two timeouts. An independent outer deadline for the complete tool invocation is still appropriate. Local logs are redirected to files rather than buffered into memory; these tests have small, known outputs. For untrusted code, this alone would not enforce a disk quota or prevent arbitrary resource use.

`out.mkdir(..., exist_ok=False)` refuses to reuse a report directory; this protects ordinary evidence from accidental overwrite. It does not provide atomic durable artifact storage or defend against an attacker who controls the workspace/symlinks. The reports are intentionally local and trusted. JSON and test XML should not be read from arbitrary untrusted sources. `finally` writes a row record when this process reaches it, including expected identity failures. If the process is killed, disk is unavailable or setup fails before the runner launches, a report may be absent. Absence is never a successful result.

### 6.3 Test the identity guard independently

**File: `tests/test_row_identity.py`**

```python
import pytest

from run_row import ROWS, validate_identity


@pytest.mark.parametrize("row,versions", list(ROWS.items()))
def test_identity_accepts_declared_tuple(row, versions):
    validate_identity(row, "CPython", *versions, "9.0.2", True)


@pytest.mark.parametrize(
    ("observed", "message"),
    [
        (("PyPy", "3.13", "25.0", "9.0.2", True), "wrong interpreter implementation"),
        (("CPython", "3.12", "25.0", "9.0.2", True), "wrong Python minor version"),
        (("CPython", "3.13", "26.1", "9.0.2", True), "wrong packaging version"),
        (("CPython", "3.13", "25.0", "8.4.2", True), "wrong pytest version"),
        (("CPython", "3.13", "25.0", "9.0.2", False), "expected a virtual environment"),
    ],
)
def test_identity_rejects_wrong_environment(observed, message):
    with pytest.raises(ValueError, match=message):
        validate_identity("py313-pack25", *observed)
```

These nine unit test items test the pure validation function independently from the real environment. Four positive cases exercise each declared row; five negative cases vary implementation, minor version, dependency pin, test-tool pin and isolation. These positive unit tests do **not** run four interpreters: they test the function using supplied facts. The actual row runner gathers facts from the real interpreter. Distinguish these two verification layers.

The combined test suite has 30 application items + 9 identity-guard items = 39 test items. The next lesson will expand CI gate semantics; for now the independently expected count is 39 and no skipped or failed cases are acceptable for the unchanged teaching lab. When you change the test inventory through legitimate requirements, review the expected inventory and update the audit deliberately, not automatically.

### 6.4 Manual fallback using real virtual environments

A manually provisioned environment is useful for diagnosing tool installation and for proving a particular runtime/dependency tuple independently of tox/Nox. It is not evidence that tox or Nox can provision that tuple. Create two new virtual environments with the actual available 3.13 interpreter. From your authorized package index:

```bash
python3.13 -m venv .venv-manual25
python3.13 -m venv .venv-manual26
.venv-manual25/bin/python -m pip install --index-url https://pypi.org/simple --retries 1 --timeout 15 pytest==9.0.2 pluggy==1.6.0 iniconfig==2.3.0 pygments==2.20.0 packaging==25.0 'colorama==0.4.6; sys_platform == "win32"'
.venv-manual26/bin/python -m pip install --index-url https://pypi.org/simple --retries 1 --timeout 15 pytest==9.0.2 pluggy==1.6.0 iniconfig==2.3.0 pygments==2.20.0 packaging==26.1 'colorama==0.4.6; sys_platform == "win32"'
.venv-manual25/bin/python run_row.py manual py313-pack25
.venv-manual26/bin/python run_row.py manual py313-pack26
```

PowerShell: use `py -3.13 -m venv` and each environment's `Scripts\python.exe` path; the outer single quotes around the marker expression keep it one argument. If Python 3.12 is available, create two more separate environments using `python3.12` or `py -3.12`, install the corresponding package sets and run `manual py312-pack25` and `manual py312-pack26`. Never change the label to 3.12 when actually running 3.13. For this Linux matrix, verify that the host is the expected platform. In a restricted offline lab, use only an authorized pre-reviewed wheelhouse with `--no-index --find-links /path/to/reviewed-wheelhouse`; lack of artifacts is an honest blocker. Do not copy virtual environments across machines as a general reproducibility method.

Expected row result after correct installation is `manual py313-pack25: passed` (or its corresponding row). The row directory contains `row.json`, `pip-check.txt`, `pytest.txt` and `tests.xml`. Read these files, verify the actual dependency versions and interpreter, and count the test items. A result of `identity-error`, `dependency-check-failed` or `test-command-failed` requires diagnosis. If a tool is unavailable but two manual rows pass, report exactly two *manual* rows passed and the remaining rows unverified. The commands above are the intended learner setup; an offline fallback must be described precisely rather than presented as a fresh installation.

## 7. Guided laboratory C — configure and execute tox

**Objective:** Express the same four rows using tox 4. **Difficulty:** Intermediate. **Time budget:** 45–75 minutes plus approved provisioning time. **Requirements:** target interpreters exist or are explicitly blocked; dependency pins are factor-specific; missing interpreters fail; tests use one shared runner. **Evidence:** tool version, listed environments, resolved configuration for each, real execution exit status, per-row metadata and logs. **Acceptance:** all required tox rows must pass before claiming a complete tox matrix; if a prerequisite is unavailable, record the blocker instead.

### 7.1 Configuration file

**File: `tox.ini`**

```ini
[tox]
requires = tox==4.68.2
env_list = py{312,313}-pack{25,26}
skip_missing_interpreters = false

[testenv]
package = skip
deps =
    pytest==9.0.2
    pluggy==1.6.0
    iniconfig==2.3.0
    pygments==2.20.0
    colorama==0.4.6; sys_platform == "win32"
    pack25: packaging==25.0
    pack26: packaging==26.1
set_env =
    PYTHONNOUSERSITE = 1
    PYTEST_DISABLE_PLUGIN_AUTOLOAD = 1
    PYTEST_ADDOPTS =
    PYTEST_PLUGINS =
    PYTHONPATH =
commands =
    python run_row.py tox {env_name}
```

The braces in `py{312,313}-pack{25,26}` form two factor groups. The intended generated combinations match §2.2. `pack25:` and `pack26:` are factor conditions; the matching line applies to the corresponding environment. The other pinned packages apply to both. `colorama` is conditionally installed on Windows, as indicated by the environment marker; the Linux audit is still scoped to Linux. The `py312`/`py313` factors select the Python version rather than treating the orchestrator's interpreter as sufficient. With `skip_missing_interpreters = false`, missing Python must be a non-successful required environment.

`requires` is a tox host requirement, not a runtime dependency. It may trigger provisioning of a tox environment if the hosting version differs; install the selected version in advance rather than allowing surprising package downloads. `package = skip` is intentional for the unpackaged source lab. `set_env` limits selected command environment variables and helps avoid loading uncontrolled plugins. The row runner performs further checks; no arbitrary shell expression or untrusted input becomes a command. The tool still executes configuration-defined code and uses the host's filesystem and network permissions.

### 7.2 List, inspect, select, execute

Use the tools venv Python (adjust the path on Windows):

```bash
.venv-tools/bin/python -m tox list
.venv-tools/bin/python -m tox config -e py313-pack25 -k deps commands base_python
.venv-tools/bin/python -m tox config -e py313-pack26 -k deps commands base_python
.venv-tools/bin/python -m tox run -e py313-pack25
```

Observe actual environment names and resolved deps; if names or configuration differ, stop and diagnose. `list` and `config` inspect configuration, not compatibility. A selected run exercises one row only. The actual package versions and interpreter must come from the new row JSON, not from `tox.ini`. Record the tool exit code immediately after the command (`echo $?` on POSIX shells, `$LASTEXITCODE` in PowerShell). Then run the whole matrix in a new workspace or after archiving the report directory. Do not run the full matrix over the same write-once report paths without archiving them first.

```bash
.venv-tools/bin/python -m tox run
```

A complete run should attempt all four declared default environments. If 3.12 is absent, the required 3.12 rows must be unsuccessful; the 3.13 rows may still be evaluated. Do not change `skip_missing_interpreters` just to obtain a successful release command. Running only `py313-pack25,py313-pack26` is an explicitly local subset, not the full matrix. In an environment with GNU `timeout` you can use a finite outer watchdog, for example `timeout 300s .venv-tools/bin/python -m tox run`; select a deadline appropriate for approved installation time and remember this is not comprehensive descendant containment. Other platforms should use their own approved job timeout and cancellation mechanism. Never leave orphaned processes running.

### 7.3 Environment reuse and recreation experiment

First preserve `reports/` in a new, named sibling directory or copy its approved sanitized contents to an evidence directory outside the lab. A subsequent run using the same `.tox` environment may reuse or update it. Inspect tool logs to determine what occurred; do not infer it from duration alone. Force recreation of one environment in the owned workspace:

```bash
.venv-tools/bin/python -m tox run -e py313-pack25 -r
```

`-r` requests recreation of the selected environment. The output evidence must again identify the actual Python and packaging version. The environment may still use a cached wheel, and the outer tools venv may persist. Compare the actual installed versions and test outcomes across reuse and recreation. If they differ, investigate dependency resolution, fixture state, working directory and stale files. Never edit the generated `.tox` environment to hide missing dependencies. If the command fails because report paths already exist, archive them first and rerun, preserving that failure record. Do not delete unrelated files.

### 7.4 Debugging exercise within the guided lab

Predict which environment uses packaging 26.1. Temporarily change the `pack26` requirement to packaging 25.0 in a disposable config copy. With a correctly provisioned Python 3.13 and available package source, the runner should reject `py313-pack26` due to the wrong dependency version. The original config must be restored and reviewed. This deliberate defect concerns the orchestration setup rather than the product. Keep the evidence separate from real passing rows. If the tool cannot run, use the manual wrong-dependency experiment in §9 and mark the tox-specific experiment blocked.

## 8. Guided laboratory D — configure and execute Nox

**Objective:** Implement equivalent session-oriented orchestration and compare lifecycle decisions. **Difficulty:** Intermediate. **Time budget:** 45–75 minutes plus approved installation time. **Requirements:** exact interpreter list, two dependency parameters, fixed session commands, strict missing-interpreter policy and no automatic downloads. **Deliverables:** Noxfile, actual session list, selected and complete run records, reuse/recreation observations. **Acceptance:** identical behavioral expectations to tox, no missing mandatory session counted as success.

### 8.1 Session implementation

**File: `noxfile.py`**

```python
import nox

nox.options.error_on_missing_interpreters = True
nox.options.error_on_external_run = True
nox.options.reuse_existing_virtualenvs = False


@nox.session(python=["3.12", "3.13"], venv_backend="venv", download_python="never")
@nox.parametrize("packaging_version", ["25.0", "26.1"], ids=["pack25", "pack26"])
def tests(session, packaging_version):
    session.install(
        "pytest==9.0.2", "pluggy==1.6.0", "iniconfig==2.3.0",
        "pygments==2.20.0", 'colorama==0.4.6; sys_platform == "win32"',
        f"packaging=={packaging_version}",
    )
    py_factor = str(session.python).replace(".", "")
    pack_factor = packaging_version.split(".")[0]
    session.run(
        "python", "run_row.py", "nox", f"py{py_factor}-pack{pack_factor}",
        env={"PYTHONNOUSERSITE": "1", "PYTEST_DISABLE_PLUGIN_AUTOLOAD": "1",
             "PYTEST_ADDOPTS": "", "PYTEST_PLUGINS": "", "PYTHONPATH": None,
             "PYTHONHOME": None},
    )
```

The decorator order declares a session with two Python targets and two parameter values. `ids` labels the dependency alternatives for readability. The intended matrix has four sessions; use `nox --list` to obtain the actual labels instead of guessing names. A `Session` provides the configured Python identifier, and `session.install` installs the requested packages into the session environment. `session.run` executes the selected environment's `python` command. The function constructs a row ID only from fixed declared factors, not from untrusted shell input. `str(session.python).replace(".", "")` converts the configured strings `3.12` or `3.13` to the expected factor. It would not support arbitrary full interpreter paths or new aliases without changing the mapping; the row runner fails unknown labels. Actual interpreter and distribution identity are checked separately.

`nox.options.error_on_missing_interpreters = True` enforces the required missing-runtime policy even outside CI. `error_on_external_run` prevents accidental external commands unless explicitly permitted; it is not an isolation boundary. `reuse_existing_virtualenvs = False` requests fresh environments by default for this lab. `download_python="never"` prevents automatic interpreter downloads. The session passes selected environment variables to the verification command; installing dependencies still trusts the surrounding package configuration and authorization. Check the environment before running. Do not execute an untrusted Noxfile even just to list sessions, because it is executable Python.

### 8.2 List and run

```bash
.venv-tools/bin/python -m nox --list
.venv-tools/bin/python -m nox --python 3.13 --error-on-missing-interpreters
```

The second command selects sessions targeting Python 3.13, so the two 3.13 dependency alternatives are intended. For one exact session, use `-s` followed by the exact quoted session name printed by `--list`. Quoting prevents the shell interpreting spaces or parentheses. Never invent a session name from a different Nox release. Check the actual reports. For the full declared matrix, after preserving earlier evidence:

```bash
.venv-tools/bin/python -m nox --error-on-missing-interpreters
```

A missing 3.12 interpreter is a failure under this policy, even if the available sessions are green. Run with a whole-command watchdog on a controlled local environment if needed; dependencies and interpreter discovery are not governed by the row runner's internal timeouts. Do not use `--no-error-on-missing-interpreters` for a mandatory release matrix. If Nox cannot be installed or cannot discover a required interpreter, record the real diagnostic and mark those sessions blocked or failed at setup.

### 8.3 Compare fresh and reused sessions

After saving earlier per-row reports, exercise the documented reuse option on the same target:

```bash
.venv-tools/bin/python -m nox --python 3.13 --reuse-existing-virtualenvs
```

After preserving those reports, explicitly request no reuse:

```bash
.venv-tools/bin/python -m nox --python 3.13 --no-reuse-existing-virtualenvs
```

Inspect logs to establish whether Nox created or reused each environment. Reuse does not necessarily skip `session.install` commands. A `--no-install` override can skip installation and undermine dependency verification; do not use it for mandatory clean runs. A row that still passes after reuse gives evidence for that environment and suite, not proof of hermeticity. If you ran both tools, compare results and installed dependency inventories. Different pip or virtual-environment backends may still resolve different transitive packages even with equal direct pins. Do not declare tox and Nox equivalent implementations in every possible setting; they are alternative orchestrators for the same specified test commands here.

## 9. Guided laboratory E — matrix completeness and controlled failure verification

**Objective:** Demonstrate that green subsets, wrong runtime labels and superficially valid reports are insufficient. **Difficulty:** Intermediate to advanced. **Time budget:** 60–90 minutes. **Prerequisites:** local test reports, JSON, simple XML tree traversal, exit statuses. **Requirements:** no external reports, finite read sizes, reviewed matrix count, per-row independent audit, deliberate red tests and safe restoration. **Deliverables:** audit helper, red/green evidence, explicit support statement. **Acceptance:** missing or nonpassing required rows produce an unsuccessful audit; original tests detect controlled regressions in available environments.

### 9.1 Audit the complete evidence set

**File: `audit_rows.py`**

```python
"""Check completeness of one trusted local matrix evidence directory."""
import argparse
import json
from pathlib import Path
import xml.etree.ElementTree as ET

from run_row import ROWS, RUNNERS, PYTEST_VERSION

EXPECTED_TESTS = 39
MAX_REPORT_BYTES = 1024 * 1024


def bounded_read(path):
    with path.open("rb") as stream:
        data = stream.read(MAX_REPORT_BYTES + 1)
    if len(data) > MAX_REPORT_BYTES:
        raise ValueError("report exceeds lab size limit")
    return data


def audit_row(root, runner, row):
    folder = root / f"{runner}-{row}"
    if not folder.is_dir():
        return "MISSING", "no row directory"
    try:
        info = json.loads(bounded_read(folder / "row.json"))
        expected_py, expected_pack = ROWS[row]
        if (info["runner_label"], info["row"]) != (runner, row):
            return "INVALID", "wrong row identity"
        if info["status"] != "passed":
            return "FAILED", info["status"]
        if (info["python"].rsplit(".", 1)[0], info["packaging"], info["pytest"],
            info["implementation"], info["isolated"], info["os"], info["architecture"]) != (
                expected_py, expected_pack, PYTEST_VERSION, "CPython", True, "Linux", "x86_64"):
            return "INVALID", "runtime does not match Linux x86-64 matrix"
        for step in ("pip_check", "pytest"):
            if info["steps"][step]["returncode"] != 0 or info["steps"][step]["status"] != "passed":
                return "INVALID", "unsuccessful command"
        # Only parse XML produced by our own trusted local pytest process.
        tree = ET.fromstring(bounded_read(folder / "tests.xml"))
        cases = list(tree.iter("testcase"))
        if len(cases) != EXPECTED_TESTS:
            return "INVALID", "unexpected number of test cases"
        ids = {(case.get("classname"), case.get("name")) for case in cases}
        if len(ids) != EXPECTED_TESTS or any(None in item for item in ids):
            return "INVALID", "duplicate or missing test identifiers"
        if any(case.find(tag) is not None for case in cases for tag in ("failure", "error", "skipped")):
            return "INVALID", "non-passing test case"
        return "PASSED", f"{len(cases)} passing test cases"
    except (OSError, ValueError, KeyError, TypeError, AttributeError, ET.ParseError):
        return "INVALID", "missing, malformed or oversized evidence"


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("runner", choices=RUNNERS)
    args = parser.parse_args()
    root = Path(__file__).resolve().parent / "reports"
    outcomes = []
    for row in ROWS:
        state, reason = audit_row(root, args.runner, row)
        outcomes.append(state)
        print(f"{row}: {state} — {reason}")
    return 0 if all(state == "PASSED" for state in outcomes) else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

The independent helper enumerates the four required rows rather than discovering only the reports that happen to exist. It checks the expected runner label, runtime identity (including Linux x86-64 in this declared policy), dependency versions, status and return codes. It parses the locally generated JUnit XML only, limits each read to 1 MiB and checks that 39 distinct `(classname, name)` pairs are present without failure, error or skipped elements. It fails if a mandatory row is missing or invalid. This is an elementary completeness check, not a proof of authenticity. A malicious actor could alter the tests and reports together or replace a test with another while keeping the same count. In a production gate, additionally review the exact required node IDs, report provenance, source revision, immutable run identity, artifact integrity and orchestrator exit status. M20.03 showed why count alone is not sufficient, and M20.12 covers fuller CI quality gates.

The `runner_label` is caller-supplied and not cryptographic evidence. Only label a row `tox` if it was actually executed by tox; likewise for Nox. The audit cannot infer tool provenance from a string. Independently preserve actual tool commands, version and exit status. A missing folder is reported as `MISSING`, not as an invented tool failure; use tool logs to distinguish missing interpreter, dependency setup, deliberate omission or a crashed runner. The Linux host comparison is intentionally fixed for this matrix. To test a Windows/macOS matrix, extend the policy with a host factor and explicit expected platform values; keep separate evidence, and run on actual authorized hosts. Do not merely rename Linux reports or edit their metadata to simulate a platform.

Run after each real campaign:

```bash
python3.13 audit_rows.py manual
python3.13 audit_rows.py tox
python3.13 audit_rows.py nox
```

These commands can use any suitable trusted Python 3.12/3.13 since they inspect the selected campaign's local files rather than executing the test target. The exit status is 0 only if all four rows pass the audit, 1 otherwise. If only the 3.13 manual rows ran, the expected pattern is:

```text
py312-pack25: MISSING — no row directory
py312-pack26: MISSING — no row directory
py313-pack25: PASSED — 39 passing test cases
py313-pack26: PASSED — 39 passing test cases
```

The overall audit is unsuccessful. In a status table, distinguish missing evidence from a known blocker such as the unavailable 3.12 interpreter. Keep the reason with the result. Do not create synthetic passing XML for missing rows.

### 9.2 Negative experiment 1: wrong interpreter or dependency

In a fresh disposable copy of the lab, call the 3.13 packaging-25 environment with a requested `py312-pack25` row. The row should fail identity validation and not launch pytest. In another fresh copy, request `py313-pack26` using the packaging-25 environment. It should similarly fail. Use the known full path to your actual existing manual environment, not a shell alias; the sample below assumes those environments are present in the current copy:

```bash
.venv-manual25/bin/python run_row.py manual py312-pack25
.venv-manual25/bin/python run_row.py manual py313-pack26
```

Do not execute the second command if its report directory already exists: preserve evidence or use a fresh workspace. Expected status is `identity-error` and exit 2. The actual `python` or `packaging` values in `row.json` expose the mismatch. A genuine `py312` row requires Python 3.12, not a changed environment name. If you instead deliberately run a row a second time without archiving its existing report folder, the runner refuses and returns 2. A report-folder collision is a run-management failure, not an application regression.

### 9.3 Negative experiment 2: requirement-based regressions

Record expected behavior before editing. In a separate disposable copy, change `LOWER <= value` to `LOWER < value`. Keep all original tests and use the actual packaging-25 row. The eligible 1.2 boundary is wrongly rejected, including equivalent normalized spellings. A correct test suite must detect that change. Preserve the traceback and failing test IDs. Restore the exact original source in a clean copy and rerun. In a different disposable copy, replace `not value.is_prerelease` with `True` and run the packaging-26 row. Alpha, beta and development releases inside the interval should incorrectly pass, which the tests must detect. Do not remove the assertions or expand accepted inputs to turn red into green. These experiments detect selected defects only; they are not a mutation-score campaign.

Expected diagnostic evidence includes a successful `pip check` followed by unsuccessful pytest, demonstrating a product-level failure after environment setup. The wrong-runtime experiment instead stops before tests. Both are non-successful matrix rows for different reasons. After restoring the original file, rerun both dependency combinations, confirm the same test count and review the source diff. If additional tools are available, repeat the same regressions in a selected tox and Nox environment. Do not reuse the red evidence directory as the green output directory.

### 9.4 Negative experiment 3: evidence integrity

Using only disposable copies of known local reports, perform these modifications one at a time: remove `tests.xml`; change the OS field from Linux to Windows; add a `skipped` element inside one `testcase`; remove one `testcase`; change the pytest returncode from 0 to 1; change the runner label; damage the JSON syntax. Use the audit helper for the corresponding row. Each modified report should be invalid or non-passing. Restore each original report or discard the copy. The purpose is to test the audit, not to create misleading compatibility claims. A malicious report with a valid-looking count may still evade the simple check; keep original trusted runner logs and exact source revision.

### 9.5 Worked execution trace and evidence interpretation

The selected test suite has 39 items per row. Two successful executions in two genuinely distinct dependency environments give `2 × 39 = 78` passing item observations, not 78 different test definitions. The declared four-row matrix would have 156 passing observations if all ran successfully with the same count. In a two-row run, observed row completeness is `2/4 = 50%`. This is a *matrix completion fraction*, not statement coverage, a confidence probability or a proof of compatibility. If you configure both tox and Nox for the same four rows, there are eight tool-specific execution jobs, but only four unique runtime/dependency/host tuples. Report both dimensions honestly.

**Example of a correctly scoped report for a restricted environment:**

| Runtime tuple | Manual execution | tox execution | Nox execution |
|---|---|---|---|
| CPython 3.12 / packaging 25.0 | Blocked if interpreter absent | Blocked if tool/runtime absent | Blocked if tool/runtime absent |
| CPython 3.12 / packaging 26.1 | Blocked if interpreter absent | Blocked if tool/runtime absent | Blocked if tool/runtime absent |
| CPython 3.13 / packaging 25.0 | Pass if actual run and audit checks pass | Not verified without actual tool run | Not verified without actual tool run |
| CPython 3.13 / packaging 26.1 | Pass if actual run and audit checks pass | Not verified without actual tool run | Not verified without actual tool run |

This table is an example of how to record the state, not a substitute for your own results. If actual tests fail, record those failures. Do not label the whole matrix green when 3.12 is missing. A tool-specific release claim requires real tool execution plus passing checks for every required row and a successful orchestrator exit status. A manual result may help validate the application while the orchestration remains blocked.

## 10. Systematic failure triage and troubleshooting

### 10.1 Diagnose the first failed boundary

```text
Row selected?
  no -> inspect selection/exclusion/skip policy
  yes -> target interpreter found?
           no -> provision approved runtime or report blocked
           yes -> environment and dependencies prepared?
                    no -> diagnose creation/resolution/build/install
                    yes -> observed identity matches expected?
                             no -> correct selection/pin/import path
                             yes -> pip check successful?
                                      no -> repair inconsistent dependency set
                                      yes -> test command succeeds?
                                               no -> identify collection/setup/assertion/timeout
                                               yes -> expected evidence complete?
                                                        no -> fix evidence/selection; not a pass
                                                        yes -> row passed in declared scope
```

Do not immediately modify the application when a matrix row fails. Identify the layer, preserve the first failure, compare it against a known good row and vary one axis at a time. If multiple axes changed simultaneously, the cause remains uncertain until isolated. A single interpreter may reveal a dependency problem caused by missing wheels rather than code semantics. A passed test on one row does not disprove a defect observed on another.

| Symptom | First evidence to inspect | Corrective reasoning |
|---|---|---|
| Missing `python3.12` | Actual interpreter discovery, PATH, target configuration | Install approved runtime or mark row blocked; never relabel 3.13 |
| `No matching distribution found` | Package name, pinned release, index policy, Python compatibility, network authorization | Verify metadata and availability; don't assume nonexistent release solely from a restricted index |
| Resolver conflict | Conflicting requirements and constraints, Python markers | Reconcile dependency policy; don't remove a required pin to hide it |
| Build fails | Build backend, native toolchain, compatible wheel availability | Provision approved build tools or narrow support with authorization |
| `ModuleNotFoundError` | Executable, import origin, installed distribution, cwd | Check environment setup versus packaging omission |
| `pip check` fails | Named dependency mismatch | Repair installed set; don't ignore because tests pass |
| Wrong runtime label | `row.json` and tool's resolved configuration | Correct interpreter or factor mapping; never edit metadata to match expectations |
| Tests collected: 0 | Test selection, current directory, naming and config | Restore expected discovery; pytest's no-tests status is not success |
| Collection error | Import traceback, plugin and Python syntax compatibility | Distinguish unsupported syntax and misconfigured dependencies |
| Setup error | Fixture traceback, missing test file or environment state | Repair isolation or setup; not automatically a product bug |
| Assertion failure | Test ID, expected value, actual value, failing row | Reproduce same row and review independent requirements |
| Timeout | Which command timed out, partial logs, resource use | Identify blocked process or resource problem; don't blindly increase limits |
| Missing report | Tool log, row invocation, report-path collision, premature termination | Preserve failure, repair evidence path; never generate replacement green evidence |
| Pass with skips | JUnit skipped elements, selected tests, policy | Investigate required cases; optional cases require explicit policy |

The first environment-specific issue can mask later behavioral failures. A row's failed setup is a result about the environment preparation process. Once corrected, the application still needs testing. Likewise, a `pip check` success checks declared installed requirements, not application behavior. A failed pytest command may indicate a harness failure rather than an assertion failure. Inspect `pytest.txt` and the relevant report; do not infer that all nonzero exits mean product defects. Earlier lessons covered fixtures, exceptions and pytest selection; use those mechanisms rather than suppressing output.

### 10.2 Minimal reproducibility record

For each unsuccessful row record:

- Intended row, support policy, actual command, orchestrator version and exit code (if available).
- Runtime full version, implementation, platform, architecture, dependency set and actual import origins; for missing interpreters, record what could be determined, not fictional details.
- Source revision, test inventory and reviewed configuration version; identify whether installation used trusted wheels, a source build, reused environment or a local fallback.
- First failing stage, exact relevant test ID and sanitized excerpt; distinguish an expected controlled failure experiment from an unresolved real defect.
- Reproduction command with exact interpreter and dependency pins, expected behavior, observed behavior, correction, regression test and rerun scope.
- Missing evidence, owner, next verification requirement and whether the release remains blocked.

Keep a copy of original red logs. When using Git, inspect `git diff` and `git status` in the disposable repository before interpreting results; compare the actual changed files with the approved requirements. Do not rely on a tool-generated summary without inspecting the logs. Do not treat retries as a corrective action. If failures are intermittent, follow M20.05's isolation procedure and document the remaining uncertainty. A repeat that passes is useful diagnostic information but does not erase a failure.

### 10.3 Think through platform-dependent behavior

Consider `Path("data") / "record.json"` compared with a hard-coded `/tmp/data/record.json`. The first uses the platform's path conventions, but both still depend on cwd and filesystem permissions. Windows may treat open-file deletion differently; signals, launchers, executable extensions, case sensitivity and line endings vary by platform and configuration. Some filesystems are case-sensitive and others aren't; don't assume an OS name alone determines it. Use `Path`, temporary directories, explicit encodings and documented process APIs. For numeric ML code, dependency builds and BLAS/GPU drivers may alter numerical behavior, so choose domain-justified tolerances and verify actual hardware/software combinations. No GPU or real user data is needed here.

The teaching audit requires Linux x86-64. If your learning machine is Windows, you can still run the Python application and both tools if installed; document that as Windows evidence, not the Linux row. For a separate Windows audit, establish a reviewed target policy and change both the row identity definition and expected host fields, with separate output paths. Test the audit rejects Linux evidence in that new policy. Cross-compiling a wheel or setting a platform marker does not execute the application on another OS. A CI provider can supply real runner hosts, but its hosted execution and runner images must be independently verified. CI configuration is covered in the next lesson.

## 11. Architecture, execution cost and resource management

### 11.1 Quantify the matrix cost

For planning, decompose each job's duration into interpreter provisioning, venv setup, dependency resolution/download, installation/build, test execution and evidence processing. Let `s_i` be the setup cost and `t_i` the execution/report cost for row `i`. Sequential wall time is approximately `sum(s_i + t_i)` ignoring overhead and contention. Under ideal parallelism with enough independent workers, it may approach `max(s_i + t_i)`, but total worker time is still roughly the sum. Real performance depends on CPU, memory, cache contention, network throughput and CI queue time.

Illustrative four-row plan (not measured):

| Row | Setup | Tests + reports | Total |
|---|---:|---:|---:|
| py312-pack25 | 20 s | 15 s | 35 s |
| py312-pack26 | 24 s | 16 s | 40 s |
| py313-pack25 | 18 s | 15 s | 33 s |
| py313-pack26 | 21 s | 16 s | 37 s |
| Sum | 83 s | 62 s | 145 s |

With two ideal workers and an assignment of 35+37 seconds and 40+33 seconds, makespan is about 73 seconds before overhead. Four simultaneous jobs would ideally approach 40 seconds, but can saturate memory or cause network/CPU contention. If each isolated environment consumes an illustrative 120 MiB of disk, four consume 480 MiB before package caches, report files and the tools environment. These are planning values, not universal costs. Measure your actual workload. Do not confuse per-row process wall time with CPU time, or with end-to-end installation time. `row.json` records only the elapsed time of the row runner, not provisioning; do not infer provisioning costs from it.

### 11.2 Risk-based selection

| Phase | Example selection policy | Trade-off |
|---|---|---|
| Local iteration | Current interpreter and production dependency pin | Fast feedback; other required rows not verified |
| Pull-request verification | All small mandatory combinations, plus high-risk platform-specific tests | More cost but better change detection |
| Release | Full approved support matrix, clean environments and installed artifact where relevant | Longer; necessary evidence for claims |
| Scheduled compatibility exploration | Candidate upstream release or broader combinations explicitly labeled exploratory | Detect upstream change early; does not silently alter mandatory pins |

A team might decide to verify 3.12 and 3.13 with both packaging versions for every release because the matrix is small. If a future matrix becomes large, separate the mandatory release contract from exploratory combinations and document which rows are selected at each phase. Preserve a clear owner for every declared mandatory row. Avoid a combinatorial explosion by rejecting meaningless combinations at planning time rather than silently ignoring failures at runtime. Do not change the product's support promise without review.

Use caching only with keys that reflect relevant interpreter, OS, architecture and dependency inputs. Never reuse a mutable virtual environment indiscriminately across incompatible Python or architecture builds. A downloaded wheel cache is not necessarily an installed-environment cache. A stale cache can be a useful diagnostic clue; rebuild one row in a clean workspace to distinguish it from source defects. Verify the actual installed set even when reuse appears efficient.

### 11.3 Safety, dependency provenance and operational controls

The orchestrator reads repository configuration; the configuration can execute code. Python packages and build scripts can execute code during installation, import, collection and testing. Treat repository changes, tool plugins, package indexes, dependency artifacts and generated reports as trust boundaries.

| Asset or risk | Required practice in the teaching lab | Residual risk |
|---|---|---|
| Developer credentials | No production secrets; trusted disposable workspace and low privilege | A venv is not a sandbox |
| Dependency provenance | Exact reviewed names/releases and authorized index or wheelhouse; avoid untrusted extra indexes | Version pins do not establish hashes or absence of vulnerabilities |
| Tool configuration | Review `tox.ini`, `noxfile.py`, commands, plugins and changes before running | Noxfile and tox commands may execute arbitrary code |
| External commands | Known interpreter and fixed argv, no `shell=True`, no arbitrary user arguments | Not general process isolation |
| CPU/time | Small suite, 15s/30s direct-child limits and approved outer job deadline | Setup/network/descendants require additional controls |
| Memory and disk | Bounded input (128 chars), only a few environments and small reports; track disk before recreation | No OS-enforced resource quota in the lab |
| Reports and logs | Local synthetic data, no raw env dumps, restricted access, review before sharing | Paths and package inventory may expose internal information |
| XML and JSON | Parse only trusted local generated evidence, enforce a read-size bound | No hardened parser for arbitrary malicious reports |
| Environment reuse | Review cache keys, inventory versions, recreate for clean verification | Outer state and OS remain variable |

Before installation, check available disk space, set a total lab time budget and ensure you have authorization. The example uses bounded deterministic data and no network calls from the application. Package installation may require approved network access and execute third-party code. If the install cannot be completed safely, stop at the documented blocker. Do not disable certificate checks, invent package sources, use production credentials or run as root just to obtain green tests. Do not use uncontrolled scripts to download new interpreters. Do not print full environment variables, home directory contents or private source data in evidence. Do not execute arbitrary repositories to test compatibility without authorization.

At the end, preserve sanitized reports and remove only the disposable workspace/environments you created, using your file manager or a reviewed exact-path deletion operation. Ensure no tool is still running. Do not delete the curriculum directory or other projects' caches. A cleanup operation that fails should be reported separately. This lesson does not claim production-grade resource isolation or supply-chain validation.

## 12. Engineering applications and trade-offs

### 12.1 Software engineering: library upgrades

A utility package supports two Python minors and a constrained version range of a parsing library. Changing the application contract to use an upstream new behavior may be acceptable only when product requirements and supported versions are updated. Test the old and new supported dependency versions against the same public contract. If the latest candidate fails, investigate its release notes and behavior. You might pin the previous supported version temporarily with owner and expiry, implement a backward-compatible adapter, or intentionally change policy through review. Don't remove the failing combination without authorization. Installation compatibility, source-level behavior and packaged-resource tests each answer different questions.

### 12.2 Data engineering: schema and serialization boundaries

A data pipeline transforms records using an optional format library. Different library versions may normalize timestamps, nulls, categories or integer types differently. Build a deterministic synthetic fixture, explicit type and semantic assertions and a dependency matrix for supported versions. Test on actual runtime combinations used by workers. If a fixture is large or sensitive, replace it with a minimal reviewed synthetic example preserving the relevant contract. A green matrix says the tested transformations behaved correctly for those examples; it does not validate a live data source, production-scale performance or every possible schema evolution.

### 12.3 Machine learning and AI engineering

An ML inference wrapper may rely on a tokenizer, numerical library and model serialization format. Compatibility matters because a version upgrade can change shapes, dtypes, preprocessing, model loading, device selection or output distributions. Use small synthetic fixtures and independently defined shape/type/range/invariant checks for supported CPU combinations first. For floating-point results, justify tolerances using the intended numerical contract; don't use an excessive tolerance that conceals real regressions. For GPU or accelerator compatibility, build a separate approved matrix with actual driver, hardware and library versions. A CPU-only run cannot certify CUDA behavior. A test using a local stub cannot establish remote provider behavior. Model quality, robustness, safety, privacy and cost evaluations are separate gates; software runtime compatibility is necessary but not sufficient.

### 12.4 Choosing the right verification tool

If your goal is to verify one deterministic business function, start with pytest, not a matrix orchestrator. If you need repeated identical checks across environments, add tox or Nox. If you need native OS or architecture coverage, arrange actual runners. If you need installed artifact verification, test a wheel in a separate environment. If you need to validate an interaction boundary, use the contract tests from M20.11. If you need generated input exploration, use the bounded techniques in M20.09 and M20.10. A tool is valuable when it addresses a real verification risk, not because more tooling looks more advanced. Keep a simple local command for debugging so a failing row can be reproduced without requiring all orchestration layers at once.

## 13. Independent programming and engineering exercises

Do not request or read complete solutions before attempting these tasks. Use the guided lab for reference, then work in a new disposable workspace. Each exercise is an independent assessment of the relevant lesson outcomes. Record your own requirements, predictions, source code, actual commands, exit statuses and unresolved blockers. Use only authorized local synthetic inputs, trusted dependencies, bounded subprocesses and a fixed execution budget. The following exercises are specifications and hints, not solutions.

### Exercise 1 — Design a small supported-runtime matrix

**Level:** Foundational to intermediate. **Associated concepts:** §§2–4, M08 and M09. **Estimated effort:** 45–75 minutes. **Problem:** A synthetic format-checking function receives a text label representing a supported release. The application must run on two explicitly chosen supported CPython minors, with two reviewed releases of one pure-Python library. Select an allowed dependency only after verifying its version compatibility. Define one OS/architecture target; name every combination. Implement the function with an explicit valid-input and invalid-input contract and at least eight independent tests.

**Functional requirements:** Include lower/equality/upper boundaries, invalid type, invalid syntax and an explicit normal rejection. Run the same test suite for every selected row. Use exact dependency pins, an isolated environment, a version record and meaningful assertions. **Non-functional requirements:** No network at test time, no private inputs, a test-time budget of 30 seconds per row, no unbounded generated data. For unavailable interpreters or packages, mark rows blocked. Do not weaken the policy to fit the machine.

**Approach and hints:** First specify expected results in a table. Then derive the Cartesian product and identify valid combinations. Choose a single local runner initially, then create tox configuration with explicit environment names or factors. Compare the resolved deps and actual runtime information. A directory name is not a runtime observation. Use `sys.version_info` and distribution metadata, not the name of a Python alias. If a test fails, preserve the first failure and reproduce it in the same environment.

**Deliverables and acceptance:** Source, tests, matrix table, configuration, actual invocation logs, sanitized runtime inventory, known limitations. Every row has a status with a reason; each passing row has actual runtime and test evidence. At least one intentionally wrong boundary must fail without weakening the test. If a required runtime is unavailable, the matrix is incomplete and the corresponding practical gate remains pending. Explain why a passed subset isn't a pass for the whole matrix.

### Exercise 2 — Implement an equivalent Nox session design

**Level:** Intermediate. **Associated concepts:** §8 and M20.03. **Estimated effort:** 60–90 minutes. **Problem:** Reuse the test suite from Exercise 1 without duplicating tests. Express the same declared support policy using Nox sessions, including a dependency factor. Inspect the generated session list, select one exact session and then execute the full required set where available.

**Requirements:** Document which Python hosts Nox versus which Python runs tests. Use an approved environment backend, explicit missing-interpreter handling and a no-download policy for target interpreters. Use known fixed commands and no `shell=True`. Keep the application and test code identical between orchestrators. Preserve separate report paths. Compare dependency versions, not merely command outputs. Review an actual reuse and recreation cycle if the tool is installed. If installation fails, document the failure, do not use a stub tool, and do not mark the runtime gate passed.

**Hints:** Build the session list first. A decorator can expand interpreter values; another can expand dependency choices. Avoid custom loops if simple parametrization works. `session.python` describes configuration; check the observed target. Save evidence before repeating the same row. An installation method may still run on a reused environment.

**Test and failure requirements:** A deliberately incorrect dependency pin or expected identity must be rejected before product tests. A missing required interpreter must be non-successful under the declared policy. Verify that selected sessions are not mistaken for all sessions. Keep test-data and report changes separate from product code.

**Deliverables and acceptance:** Reviewed Noxfile, actual session listing where available, selected and full execution logs, comparison with tox, recreation/reuse record and explanation of remaining limitations. A correct theoretical config alone is insufficient for actual Nox mastery. No complete solution is supplied.

### Exercise 3 — Diagnose a false-green compatibility report

**Level:** Intermediate to advanced. **Associated concepts:** §§6, 9 and 10; M20.03/.05/.06. **Estimated effort:** 60–90 minutes. **Problem:** A colleague claims all four required rows passed, but two actual reports are missing. One available report has a wrong dependency version; a second contains skipped tests. Design a small independent report-verification helper for your own local matrix and use synthetic report copies to test it.

**Functional requirements:** Enumerate all required row IDs from a reviewed policy. Detect wrong interpreter/OS/dependency, missing report, invalid JSON, duplicate test identities, incorrect test count, failures, errors and skips. Require actual successful command statuses. Use a maximum report size and parse only known local synthetic report files; never accept an arbitrary path or remote report as trusted. Ensure any mandatory invalid row produces a non-successful aggregate result. Do not fabricate reports for unavailable environments.

**Approach and hints:** Separate status classification from file reading. Consider how to distinguish `MISSING`, `FAILED` and `INVALID`. Use a temporary directory for each test case so evidence experiments cannot mutate genuine reports. Start with one known passing report and change one field at a time. Include an independent test-ID inventory rather than only checking count if possible. Do not imply that report checks defend against an adversary controlling both code and evidence.

**Testing and acceptance:** Demonstrate at least six negative cases and one positive case for the checker. Prove that a partial matrix exits unsuccessfully, even when all executed tests pass. Restore/discard all modified report copies. Provide the original command outcomes, audit test cases, correction, remaining threat model and a written explanation of why report provenance matters. The checker must not call external services, use secrets or suppress mandatory failures.

### Exercise 4 — Dependency upgrade and release-support decision

**Level:** Advanced within this lesson's scope. **Associated concepts:** §§10–12, M18.07, M20.11. **Estimated effort:** 90–120 minutes. **Problem:** You maintain a synthetic version parser or deterministic local data adapter. Its team plans to upgrade a dependency while preserving a minimum supported version. Create an explicit contract that is stable across those versions. Build a test plan with old/new dependency pins, real available runtime combinations, an installed-artifact verification proposal and a clear distinction between source tests and artifact tests.

**Requirements:** At least one shared behavioral test must expose a deliberate regression in a disposable source copy. Record the environment in which the defect appeared and reproduce it without changing multiple axes simultaneously. Create a risk-based local/PR/release selection table with a calculated number of jobs and estimated time/disk cost clearly labeled as estimates. Identify one realistic OS-specific concern and explain how to verify it on an actual host. If unavailable, mark that target pending rather than inferring cross-platform behavior.

**Constraints and hints:** Use only local synthetic data, a reviewed dependency, an approved installation source, no real release or private package. Keep resource use small (no more than four active test environments; use a suitable outer job deadline). Do not publish anything. Think about whether an installation metadata change is a product policy change. Preserve the original passing suite; use a failing regression test before correction. Consider whether direct dependencies, transitive packages, build backends and wheel selection are independently fixed. Separate an exploratory upstream release from mandatory support.

**Deliverables and acceptance:** Requirements and support policy, source and tests, matrix configuration, actual per-row logs/blocked rows, red and restored green evidence, cost reasoning, proposed compatibility statement and risk register. The statement must not claim unexecuted Python versions or hosts. Explain the change, chosen correction, remaining verification requirements and whether the release gate is satisfied. A release is not authorized by this exercise; it is a local engineering decision simulation.

## 14. Module project integration and evidence requirements

This lesson contributes to the planned Module 20 project `Projects/01-regression-property-and-failure-test-suite.md`. The project specification is scheduled separately; do not create additional curriculum files now. Transfer the techniques rather than copying this synthetic application into the project without adapting its contracts.

A reasonable integration workflow is to establish the capstone's supported environments, define required compatibility tuples, select one orchestrator, run the existing regression/property/failure suite unchanged across available rows, verify actual versions, and preserve per-row evidence. If property tests require Hypothesis, include its reviewed dependency in each relevant environment. A missing Hypothesis package is a setup blocker, not permission to deselect required property tests. Likewise, a missing mutation or snapshot plugin is not a successful run of the corresponding tool. Prior lesson evidence must remain separately scoped. The module project should not claim mastery from configuration-only work.

Use the following evidence schema for each project run (the row runner is an illustrative implementation, not a mandated production architecture):

| Field | Record |
|---|---|
| Requirement | Approved support policy, mandatory/optional/excluded combinations |
| Source | Revision/dirty state, configuration identity, test inventory |
| Environment | OS, architecture, runtime, tool version, dependency versions, provenance |
| Execution | Exact commands, observed status, selected rows, elapsed time and scope |
| Tests | Collected/executed/passed/failed/skipped/error results, required node IDs |
| Evidence | Per-row sanitized logs and reports, run identifier, integrity review |
| Failure | First failed layer, reproduction, owner, correction and rerun |
| Residual risk | Unexecuted versions/platforms, incomplete installation, missing tools, limitations |
| Gate | Pass only for satisfied declared requirements; otherwise blocked or failed |

Independent acceptance requires meaningful tests, not merely the expected file count or tool command. The next lesson covers CI gates, artifacts and failure-triage workflows. This lesson's outputs become inputs to those workflows, not a substitute for hosted CI execution.

## 15. AI-assisted coding verification and independent engineering

AI coding assistants may propose tox/Nox configuration, but they can also invent flags, use incompatible tool versions, silently skip missing interpreters, install the wrong package, run tests in the outer environment, drop a failing factor or generate misleading reports. Do not approve a change solely because an agent reports that the matrix is green.

1. Write the support policy and required row list before asking for assistance.
2. Ask for a small configuration and identify all commands it would execute. Review imports, package sources, dependency pins, tool version and interpreter provisioning. Reject unauthorized commands or untrusted dependencies.
3. Check the actual configuration and source diff, including test discovery, test count, assertion changes, skipped/xfail tests, disabled plugins, failure-ignoring settings and missing-runtime policy. Confirm the tool did not change the supported combinations.
4. Independently list and inspect the resolved environments or sessions using the real selected tool. Verify actual runtime, dependencies and import origins. Preserve actual command results. Never accept a fabricated listing, test log or screenshot.
5. Run the same suite with one deliberately defective application in a disposable copy. Make the assistant's claimed improvement falsifiable. Confirm the test failure remains visible and the restored baseline passes.
6. Verify missing-row behavior and audit invalid evidence. Run an independent subset without AI, explaining each command and expected result. Do not give an agent credentials or allow automatic interpreter downloads without approval.
7. Document which parts were proposed by AI, what was reviewed, what was independently executed, what was not verified, and why. Keep private paths and secrets out of public reports.

An important skill is debugging without AI: choose a failing row, invoke the actual interpreter directly, inspect the first traceback, reason about the environment and write a minimal reproduction. Then explain why your correction preserves the support contract. If you cannot do that independently, repeat the guided exercise before proceeding.

## 16. Knowledge assessment and mastery verification

### 16.1 Assessment questions (attempt before using any assistance)

1. What does runtime compatibility testing establish, and what does it not establish?
2. Distinguish a pytest parametrized input, a tox environment and a Nox session.
3. Explain why two venvs created using the same CPython interpreter do not represent two Python minor versions.
4. A package has 3 supported Python versions, 2 dependency versions and 3 host combinations. Calculate the full number of rows. If one host is removed for both dependency versions on one Python, how many valid rows remain?
5. Why is `Requires-Python` a declaration rather than a test report?
6. Explain `env_list`, a factor condition, `deps`, `package = skip`, and `commands` in the teaching tox configuration.
7. What is the role of `requires` in tox compared with the application dependency requirements?
8. How do the two Nox decorators in the teaching example expand the matrix?
9. Why is a Noxfile security-sensitive even when only listing sessions?
10. What does `session.python` represent, and why must the runner independently inspect the process?
11. Explain how to prevent missing required interpreters from being treated as successful verification in both tools.
12. Why might a reused venv pass while a freshly created venv fails?
13. Distinguish a pin, a constraint and a reviewed lock or wheel set. Why is `pip check` insufficient for a security or correctness claim?
14. Given `1.10`, `1.2`, `1.5.dev1`, `1.5.post1`, `2.0` and `1.5+local`, predict eligibility under the lab contract and justify each answer without copying the implementation.
15. Why does the application convert a documented parser error into its own stable `ValueError` contract?
16. A row failed during dependency installation and never produced XML. Classify the failure and explain your next step.
17. The 3.13 rows each passed 39 tests; neither 3.12 row ran. Calculate the matrix completion fraction and explain why the 78 passing observations are not a full compatibility certificate.
18. An XML report has 39 cases but one is skipped; the process returned 0. Explain why the row is not acceptable under this lab policy and how the independent audit detects it.
19. Why can changing a report label, test count or `skip_missing_interpreters` setting not establish a real compatibility result? What further evidence would protect against test deletion and report manipulation?
20. Design an ML wrapper matrix with an explicit CPU scope and a separately blocked GPU row. Explain how numerical tolerances, native dependency builds, actual hardware and resource budgets affect your verification claim.

### 16.2 Observable mastery gates

| Gate | Required independent evidence | Status rule |
|---|---|---|
| G1 — Concepts | Explain environment layers, policy, matrix axes and test oracles; solve matrix math | Pass on correct reasoning |
| G2 — Test design | Implement meaningful tests, including boundaries, invalid input and deliberate regression | Pass on observed red/green behavior without weakened assertions |
| G3 — Runtime identity | Run real isolated environments, record actual interpreter and dependency versions, reject incorrect labels | Pass only for actual demonstrated scope |
| G4 — tox | Configure/list/inspect/run required environments, exercise missing-runtime policy and recreation | Pending if tool or required runtime unavailable |
| G5 — Nox | Configure/list/run sessions with exact dependency factors, exercise missing-runtime policy and reuse/recreation | Pending if tool or required runtime unavailable |
| G6 — Matrix completeness | Independently audit required rows, reject missing/invalid/failed reports, disclose platform gaps | Pass only with correct evidence handling; full compatibility still requires all required rows |
| G7 — Safety and maintainability | Review dependency sources, bounded execution, cleanup, no sensitive data, risk-based cost choices | Pass when practical safeguards and residual risks explained |
| G8 — Independent defense | Reproduce a failing row, explain correction and limitations without AI | Pass only after independent demonstration |

Do not treat this table as a claim of learner completion. A partial matrix may be valid learning evidence, but G4/G5 and any full-support claim remain pending until the required tool-specific runs are actually executed. If only Python 3.13 is available, document the two missing 3.12 rows. If tox/Nox are unavailable, complete the manual diagnosis and application tests, then arrange an authorized suitable environment for mandatory tool verification. Do not lower mastery criteria to bypass blockers. Full static analysis and deeper CI policies are addressed in related lessons; no unsupported tooling result may be claimed.

### 16.3 Self-review checklist

- [ ] I can explain why a test matrix represents environment combinations rather than additional test input examples.
- [ ] I can reproduce a row with the correct interpreter, dependency pin and test command.
- [ ] I checked the actual tool and runtime versions and distinguished configured rows from executed rows.
- [ ] I kept missing, skipped, setup-failed, assertion-failed and passed states distinct.
- [ ] I preserved original negative evidence and restored the correct implementation without changing requirements or assertions.
- [ ] I understand reuse/recreation, dependency pin limitations, platform differences and safe resource cleanup.
- [ ] I can defend the matrix selection, actual evidence and unverified combinations without AI.
- [ ] I have not claimed compatibility with untested runtimes, platforms, architectures, dependencies or artifacts.

## 17. Summary and subsequent learning progression

Runtime compatibility is an explicit contract over environments. tox and Nox help automate environment selection, provisioning and repeated execution of the same test suite. tox emphasizes declarative environments; Nox emphasizes Python-defined sessions. Neither tool establishes correctness just by creating a matrix, and neither supplies a universal sandbox or complete dependency lock. Use independently justified test oracles, real interpreter and dependency observations, a clear missing-interpreter policy, and per-row evidence.

A green subset is not a green matrix. A configured Python 3.12 row cannot be certified by running Python 3.13 under a different directory name. A manually executed row is not evidence that tox or Nox provisioned it. A successful return code must be interpreted together with required test execution and evidence. Compare actual versions and failing layers, preserve red results, and report blockers rather than fabricating completion. Choose the matrix based on support commitments and risk, not on tool availability alone.

The next scheduled lesson is `12-ci-quality-gates-test-reports-and-failure-triage.md` (category 64/69, module 12/17). It connects test matrices and the earlier testing techniques to repeatable CI gates, evidence artifacts and failure triage. Before progressing in your learning, be able to explain the supported tuple, demonstrate the available practical results, and identify unresolved verification requirements. Do not infer mastery of a tool that you could not execute.
