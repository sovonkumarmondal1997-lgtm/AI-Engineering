# Ruff: Formatting and Linting

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC03-Linting-Typing-and-Tool-Configuration/`  
**File:** `07-ruff-formatting-and-linting.md`  
**Scheduled sequence:** Category 09/77 · Module 09/19 (original filename number 07 preserved).  
**Teaching baseline:** Python 3.13; Ruff 0.15.0 as the selected training version; pip 25.1.1 and uv 0.10.0 for continuity. These are not recommendations to use an obsolete or unreviewed version in a production repository.  
**Level:** Beginner → intermediate → applied engineering.  
**Suggested study:** 4–6 hours plus independent practice and a mini-project.

## 1. Purpose and learning objectives

Imagine that three engineers maintain a Python evaluation utility. The first engineer uses four spaces and a consistent layout. The second changes the quoting style and inserts redundant imports. The third renames a variable but forgets to update one reference. The application might still run correctly for the happy path, but reviewing changes becomes difficult: irrelevant formatting diffs hide meaningful behavior changes, and a missing name may fail only on a rarely used path.

A formatter and a linter tackle different parts of this problem. They help engineers converge on readable source and detect selected defects earlier, but neither can decide whether the program solves the business problem. This lesson moves from building reproducible environments (SC02) to using those environments for repeatable quality checks (SC03). You will learn how to configure and operate Ruff, distinguish its two modes, interpret findings, make small corrections and use independent tests to verify what a correction actually changed.

By the end, you should independently be able to:

1. Distinguish formatting, linting, static type checking, functional testing and human review by what each can establish.
2. Predict and interpret Ruff diagnostics by rule code, location, configuration and fix availability.
3. Install a selected Ruff version in an approved development environment, record its identity and run both check-only and editing commands.
4. Configure `pyproject.toml` using a small rule set and an explicit Python target; add import sorting only when intended.
5. Use `--fix`, review a diff and retest behavior without blindly trusting a fix classification.
6. Explain why an unsafe fix can alter exception behavior and evaluation order, and reproduce those differences.
7. Justify a narrow suppression or per-file configuration, verify its scope and remove stale suppressions.
8. Design a repeatable local quality gate that fails on lint, formatting or functional regression independently, preserving the development-tool dependency boundary.
9. Defend a material change, including a counterexample showing why a green lint result is insufficient.

## 2. Prerequisites, study sequence and scope

| Required knowledge | Readiness task | Remediation if blocked |
|---|---|---|
| Computer Fundamentals: terminal, paths, processes, exit status and Git basics | Create a new directory and show a small diff | Revisit shell and Git lessons; never experiment in a work repository |
| C01 Modules 02–04: syntax, scope, functions | Identify a local variable, a returned value and a missing name | Rewrite a function and trace the names manually |
| C02 Modules 06–07: exceptions and CLI | Explain `ValueError`, `NameError`, stdout and a nonzero exit | Revisit exception hierarchy and CLI streams |
| Module 08 [File 04](../SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) | Explain why source and tests have distinct responsibilities | Repeat the minimal package example |
| Module 08 [File 05](../SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md) and [File 08](../SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md) | Distinguish lock, install, interpreter and executable | Recreate a clean environment |
| Module 08 [File 13](../SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) | Explain why Ruff belongs to a development group rather than a public extra | Compare local groups and distribution metadata |

Study in this order: read a small program → predict its behavior → compare formatting and linting → configure a baseline → run diagnostics → repair one problem → test the repair → inspect a behavior-changing rewrite → practice suppression boundaries → implement and defend an independent quality gate. Use a small, disposable workspace and synthetic data. Review predictions against actual outcomes; do not move ahead merely because a demonstration was easy to read.

This lesson owns basic Ruff usage and configuration. File 09 owns the introductory static typing workflow; File 11 owns shared tool configuration and consistency across checkers; Module 09 owns systematic testing and debugging. File 12 and Module 23 cover detailed Git collaboration and review, and Module 17 covers secure coding. Advanced CI/CD belongs to the DevOps discipline. No cloud services, GPU, dataset downloads, package publishing, framework or paid tooling are required. Familiarity with class syntax is not required: the small `unittest.TestCase` class below is only a convenient built-in test fixture, explained at its point of use.

## 3. Fundamental terminology and mental model

**Source code** is the text you write in `.py` files. **Syntax** determines whether the text is a valid Python program. **Semantics** determines what a valid program does. **Style** is an agreed way of expressing code, such as spacing, line wrapping or consistent quote choices. Style is not the same thing as syntax: both `result=2+3` and `result = 2 + 3` are valid Python.

A **formatter** rewrites source into a consistent layout. A **linter** analyzes source against a set of rules and reports selected suspicious or undesirable patterns. **Static analysis** means examining code without running the application's normal execution paths. It can inspect syntactic structure, name bindings and many local patterns, but it does not possess a complete specification of your business logic. A **diagnostic** identifies an observed rule violation; it usually carries a rule identifier, source location and a message. A **fix** is a proposed source edit associated with a diagnostic, not a proof of correctness.

A **rule set** is the subset of diagnostics you have chosen to enforce. A **configuration** records that decision so people and automated jobs use the same policy. A **suppression** tells the tool not to report a specified violation in a stated scope. An **exit code** is the process status returned to the shell or calling process. A **regression** occurs when previously required behavior stops working after a change.

### 3.1 Five complementary quality layers

| Layer | Main question | Example | Does not establish |
|---|---|---|---|
| Formatting | Is the source laid out according to the agreed style? | Spaces around operators, line wrapping | Correct calculation |
| Linting | Does the source contain a pattern prohibited by enabled rules? | Unused import, undefined name | All names resolve for every dynamic path, absence of all defects |
| Static type checking | Are values and interfaces consistent with declared or inferred types? | Passing a string to an integer-only interface | Business correctness or general runtime validation |
| Automated tests | Does executed code satisfy specified cases? | Empty list returns zero | Every possible behavior, untested inputs |
| Manual code review | Is the change justified, maintainable, safe and faithful to requirements? | Review a changed denominator or a hidden import effect | Formal assurance merely because someone approved a diff |

These layers are not mutually exclusive. Some linter rules use sophisticated semantic analysis, and type checkers can catch particular logical mistakes, but each tool has a different coverage boundary. Python itself compiles source before executing it; a syntax-valid file can still contain a missing name and a syntax-valid, lint-clean, type-correct program can still calculate the wrong result.

Consider these three separate snippets (each is illustrative; do not combine them into one file):

```python
# A: layout problem, correct arithmetic
answer=2+3
print(answer)
```

```python
# B: layout is readable, but there is a misspelled name
answer = 2 + 3
print(answr)
```

```python
# C: layout and names are fine, but the specified rule is addition
# (This implementation wrongly subtracts.)
def combine(left, right):
    return left - right
```

Predict: A prints `5`; a formatter can normalize the layout. B should be detected by a suitable undefined-name rule and raises `NameError` if executed. C may be accepted by formatting and linting while returning `-1` for `(2, 3)` instead of `5`. Only requirements-aware review or a test with an independently chosen expected value exposes that defect. No formatter can infer the intended arithmetic just from this function name.

### 3.2 How a static check works internally — conceptual model

```text
Source files + configuration + target Python version
                  |
          discover selected files
                  |
       parse syntax / analyze names and structure
                  |
     +------------+-----------------+
     |                              |
  lint rules                   formatting decisions
     |                              |
 diagnostics + optional edits    proposed normalized text
     |                              |
 check exit status or review changes on disk
                  |
       independent runtime tests + human review
```

This is a teaching abstraction, not a complete specification of Ruff's internal implementation. Ruff is a third-party command-line tool implemented in Rust. It performs syntax-aware analysis and formatting and uses cached information to avoid some redundant work. A linter can reason about a function-local assignment or import without executing that function. Source parsing can fail before the requested rules can be evaluated. The formatter is sensitive to Python syntax, including meaningful indentation, comments and string literals; it is not a text replacement script that simply inserts spaces everywhere.

Do not assume one universal complexity bound such as O(n) for all Ruff runs. The amount of selected source, syntax structure, enabled rules, filesystem traversal, caching and parallel execution influence time and memory. In a small project the important engineering gain is a repeatable review policy, not an unmeasured speed claim. Narrow the scope intentionally; do not exclude real source simply to make checks faster.

## 4. Ruff installation, execution and environment identity

Ruff supplies two distinct subcommands: `ruff check` for linting and `ruff format` for formatting. Install it as development tooling. Your application should not import Ruff or require Ruff merely to count data records. Python 3.13 is the curriculum target, while the Ruff executable version is separate. The `target-version` setting describes the Python language version relevant to analysis and formatting; it does not choose or install a Python interpreter.

### 4.1 Safe setup and tool pin

Use the following setup for the primary lab in Section 7. Commands below are for a fresh local terminal. Create `c04-ruff-lab` under a location you own; if it already exists, choose a new name. Do not overwrite an existing project. The installer may contact an approved package source. Confirm the official distribution name `ruff`, review version `0.15.0` and the relevant artifact/security policy before installation. If that release is not approved or obtainable, record the blocker and use a reviewed alternative only with a new version record and fresh command verification. Never disable TLS verification to work around an installation failure.

POSIX shell (Linux/macOS):

```bash
mkdir c04-ruff-lab
cd c04-ruff-lab
python3.13 -m venv .venv
. .venv/bin/activate
python --version
python -m pip --version
python -m pip install --only-binary=:all: 'ruff==0.15.0'
ruff --version
```

Windows PowerShell (use a newly created directory; no execution-policy change needed):

```powershell
New-Item -ItemType Directory c04-ruff-lab
Set-Location c04-ruff-lab
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe -m pip install --only-binary=:all: 'ruff==0.15.0'
.\.venv\Scripts\ruff.exe --version
```

In later command blocks, Windows users can substitute `.\.venv\Scripts\ruff.exe` for `ruff` and `.\.venv\Scripts\python.exe` for `python`. POSIX users can also invoke `.venv/bin/ruff` and `.venv/bin/python` explicitly. Activation is a convenience, not the mechanism of isolation. Never assume a shell alias or an editor's interpreter selection points to the intended environment. `python -m pip show ruff` identifies the installed distribution in that Python environment; `ruff --version` identifies the executable you actually ran. Check both if they disagree. Official installation documentation: <https://docs.astral.sh/ruff/installation/>.

For an offline lab, obtain a compatible, approved wheel via the organization or instructor. For example, after replacing the placeholder with a real local directory of reviewed wheels:

```bash
python -m pip install --no-index --find-links /path/to/approved-wheelhouse --only-binary=:all: 'ruff==0.15.0'
```

No wheel is supplied by this lesson. A version pin alone does not establish provenance or integrity; reuse File 08/13's artifact/hash and trusted-source workflow as applicable. If the package cannot be installed, complete the Python-only behavior experiments and mark Ruff-specific verification as **not run**; do not substitute a different tool and claim Ruff passed. Resume the Ruff exercises after you have the actual tool. Do not install globally or run commands with administrator privileges merely to complete this lab.

### 4.2 uv-managed alternative (use a separate copy, not the pip-managed environment)

In Section 7's `pyproject.toml`, the `dev` group already declares the exact Ruff version. In a fresh copy containing the source, tests and configuration but no virtual environment, cache or stale lock, use uv with Python 3.13 available locally. From that copy's root:

```bash
uv --version
uv lock --python 3.13
uv sync --locked --group dev
uv run --locked --group dev ruff --version
uv run --locked --group dev ruff check .
uv run --locked --group dev ruff format --check .
uv run --locked --group dev python -m unittest discover -s tests -v
```

If you are adding Ruff to another uv project rather than using the supplied manifest, the equivalent declaration workflow is `uv add --dev 'ruff==0.15.0'` followed by lock and diff review. Do not add it again to an already pinned manifest. `uv run --locked` is not a promise that no installation will occur; it checks lock freshness and can synchronize the selected environment. Choose the allowed interpreter and source policy before resolving. Use offline approved artifacts for a restricted environment; if missing, report the limitation. To prohibit automatic interpreter downloads, prefix the uv commands with `uv --no-python-downloads` instead of `uv`. Avoid using `uvx ruff` without a version when reproducibility is important: a transient tool execution is convenient, but does not by itself follow your project lock or project-managed tool version.

The project in this lesson is deliberately buildless: it is a small flat-layout application run from its root, not a distributed library. No build or editable installation is necessary to learn static checks. You will apply the same quality commands to `src/` projects later without relying on a source-root import for installed-artifact tests.

## 5. Commands, diagnostics and exit codes

### 5.1 Read-only checks versus editing commands

Run from the project root unless explicitly instructed otherwise. For a real codebase, inspect configuration and file scope first. For a clean checkout, use check-only commands in CI or pre-review verification rather than automatically changing the checked-out source.

| Command | Purpose | Source changes? |
|---|---|---|
| `ruff --version` | Record executable version | No |
| `ruff check --help` | Inspect available lint flags for installed version | No |
| `ruff format --help` | Inspect formatter flags | No |
| `ruff check .` | Lint discovered files with effective configuration | No under the lab policy (`fix = false`) |
| `ruff check evalquality/core.py` | Restrict lint to one file | No under the lab policy |
| `ruff check --show-files .` | Inspect discovered source files | No |
| `ruff check --show-settings evalquality/core.py` | Inspect effective lint settings for one file | No |
| `ruff rule F401` | Explain an installed rule | No |
| `ruff check --diff evalquality/core.py` | Preview available fixes as a diff | No |
| `ruff check --fix evalquality/core.py` | Apply eligible safe-classified fixes under policy | Yes |
| `ruff check --fix --unsafe-fixes file.py` | Also permit unsafe-classified fixes | Yes; only in explicitly controlled exercises |
| `ruff format --check .` | Detect source requiring formatting | No |
| `ruff format --diff evalquality/core.py` | Preview format changes | No |
| `ruff format evalquality/core.py` | Rewrite layout | Yes |

A cache can be written even by check-only commands. “No” here refers to input source edits, not a guarantee of zero filesystem changes. The supplied config disables automatic lint fixing in a normal check. A repository's configuration can enable fixing by default: inspect it before running unfamiliar projects, and use `--no-fix` for a lint check if needed. Avoid `--fix-only` as a quality gate because it does not report remaining non-fixable violations in the normal way. `ruff check --diff` is likewise a fix-preview operation: no proposed diff does not imply that no diagnostics remain. Always run the ordinary configured check separately.

### 5.2 Read a diagnostic as evidence, not a repair instruction

Suppose the beginning of `evalquality/core.py` contains `import math` on line 1 and the module never uses it. The conceptual diagnostic is:

```text
Expected diagnostic fields (illustrative, not a captured transcript):
file: evalquality/core.py
line: 1
rule: F401
meaning: unused import of math
fix: eligible for removal in this simple file, subject to review
```

Do not memorize exact underline characters, summary counts or output colors. Display format and messages can change across versions. Read file, line, rule, meaning and suggested edit; confirm the rule is enabled and that the reported location matches your saved source. For example, F401 concerns unused imports, F821 undefined names, and F841 unused local variables. `E` rules relate to style/error checks inherited from pycodestyle, `F` rules to Pyflakes-derived analysis, `I` to import organization, `B` to bugbear-derived patterns, `UP` to language modernization and `RUF` to Ruff-specific rules. Codes are stable identifiers within the relevant version, not severity scores or a universal taxonomy across tools. Use `ruff rule F821` when unfamiliar with a finding. A rule can find a real defect, an intentional pattern needing clearer expression, or a pattern that has insufficient context to justify changing it.

### 5.3 Interpret exit statuses separately

| Status | `ruff check` (default status policy) | `ruff format --check` | `ruff format` (editing mode) |
|---:|---|---|---|
| 0 | No remaining reported violations; with fixing enabled, all reported violations may have been fixed | No files require formatting | Completed successfully, even if files changed |
| 1 | Violations remain | At least one file needs formatting | May indicate a formatting change when `--exit-non-zero-on-format` is used |
| 2 | Tool/configuration/command failure | Tool/configuration/command failure | Tool/configuration/command failure |

A malformed file, invalid configuration or tool failure needs investigation; never interpret every nonzero status as an ordinary style issue. The table describes documented normal exit conventions, not a guarantee for OS failures, interrupted processes or all possible parse-error presentations. Shell command-not-found status is not a Ruff result. `--exit-zero` masks ordinary lint violations and should not be used to claim a passing gate; `--exit-non-zero-on-fix` changes lint fixing status behavior. Record the status immediately after the command (`echo $?` in POSIX shells; `$LASTEXITCODE` in PowerShell). Running another command first can overwrite that evidence.

## 6. Configuration, rule selection and import organization

### 6.1 Configuration from first principles

A `pyproject.toml` can combine standardized project metadata, dependency groups and tool-specific tables. The following full configuration will be used in the lab; create it at its root. It uses the baseline selection from the roadmap, plus an explicitly opted-in import sorting family.

```toml
[project]
name = "c04-ruff-lab"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = []

[dependency-groups]
dev = ["ruff==0.15.0"]

[tool.ruff]
required-version = "==0.15.0"
target-version = "py313"
line-length = 88
fix = false
unsafe-fixes = false
preview = false

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
extend-select = ["I"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

| Field | Interpretation | Important limit |
|---|---|---|
| `[project].requires-python` | Declared interpreter support of the lab | Does not select interpreter or prove compatibility |
| `dev` group | Local workflow dependency on Ruff | Not a runtime requirement or package extra |
| `required-version` | Guard against a different Ruff version | Must be revised deliberately during an approved upgrade |
| `target-version` | Syntax and rule assumptions for Python 3.13 | Does not run Python or ensure code works on all supported versions |
| `line-length` | Preferred formatter width and relevant lint threshold | Formatter does not guarantee every line fits; E501 is not selected here |
| `fix` and `unsafe-fixes` | No default source rewrite or unsafe fix | Explicit command flags can override configuration |
| `preview` | Do not opt into experimental behaviors | Stable behavior can still change across tool releases |
| `lint.select` | Define base rule prefixes | Not all available rules are enabled |
| `lint.extend-select` | Add import organization rules | Does not install isort; Ruff implements selected rules itself |
| `format` table | Consistent quote and indentation preference | May preserve syntax-sensitive exceptions |

The baseline is not a universal standard. A mature codebase might need more or fewer families after reviewing its requirements and migration cost. The group selection is additive because `extend-select` extends the configured base. An explicit `select` overrides the ordinary default selection; `ignore` removes specified rules. Where overlapping prefixes conflict, more specific rule codes take priority; for equal specificity, ignore wins. Avoid a large ambiguous rule matrix until you understand the project's needs. The command-line `--select` can replace configured base rule selection for a focused experiment; use `--show-settings` to inspect the effective result, especially when other selections or extensions are configured. `--extend-select` adds rules to the current policy. `--ignore` is not a fix for a valid defect.

Example: `ruff check --select F401 evalquality/core.py` is a focused unused-import investigation, not a project-wide acceptance check. Afterwards run the full configured `ruff check .`. Selecting `ALL` can create incompatible policies and a large migration burden, and the set of rules may grow when the tool is upgraded. Start with the roadmap baseline, enable rules to address actual recurring risks, review false positives and only then widen the gate.

### 6.2 Configuration discovery and scope

Ruff can use `pyproject.toml` containing its tool table, `ruff.toml` or `.ruff.toml`. Standalone Ruff TOML files omit the `tool.ruff` prefix; do not paste both schemas blindly. Ruff normally uses the closest applicable configuration for a file rather than automatically merging arbitrary parent configurations. Explicit `extend` can inherit another config. Command-line options can override settings; configuration selection and relative path interpretation depend on invocation. File 11 covers multi-tool configuration in depth. For now use a single root config, no nested configs and run checks from the root. When diagnosing a mismatch, inspect `--show-settings` for the actual file and `--show-files` for the checked set; confirm the editor uses the same version and configuration.

Discovered files depend on include/exclude rules, ignore files and explicit command arguments. An explicitly passed file may be analyzed even when normally excluded; `force-exclude = true` can enforce exclusions for explicitly passed paths, but do not add it to hide code from a gate. Virtual environments and caches are normally excluded. `extend-exclude` adds exclusions without replacing the default list. If a project contains generated sources, decide whether the generated files or their generator should be checked, document the ownership and verify that handwritten production code remains in scope. Keep negative fixtures out of the main quality gate by putting them in a separate temporary workspace, not by excluding every test.

### 6.3 Import organization

Conventions often group imports into standard library, third-party dependencies and local project modules, with blank lines between groups. This helps readers see dependency direction and makes reviews less noisy. `I001` detects import blocks that do not match the chosen isort-style settings. Formatting alone does not perform import sorting. Example (illustrative, no third-party import needed in the lab):

```text
import standard_library_module

import external_package

from local_package import feature
```

Correct grouping requires knowing the project source layout and names; classification can be refined with Ruff's source/isort settings, which File 11 revisits. Use simple explicit package names and avoid shadowing `math`, `json`, `typing` or other libraries. Import order is not always semantically irrelevant: importing a module initializes it and can perform side effects. Before applying import sorting, investigate whether order is intentionally required. Prefer explicit registration or initialization calls at application startup; document and narrowly exempt a legitimate exception only when a better architecture is not feasible. Do not automatically remove public re-exports: `from .core import count_ready as count_ready` can declare an intentional re-export; `__all__` is another explicit public export mechanism. The latter is a list of public names, not a security boundary.

## 7. Guided Lab A — Build a baseline, diagnose and correct one change at a time

**Difficulty:** Beginner. **Objective:** prove that source can work while its layout or static policy fails; correct only the intended issues and preserve behavior. **Tools:** CPython 3.13, standard library, the selected Ruff version, optionally Git. Use the environment from Section 4, local files only and no runtime dependencies. All command outputs and Ruff diagnostics in the learning instructions are expected behavior to compare against your own actual record. No global tooling changes or external services are needed after approved installation.

### 7.1 Requirements and directory structure

An evaluation data-preparation utility accepts a list of actual integers. It returns a count of values that meet an inclusive threshold. A count of zero is valid for an empty list. Negative values are allowed (they may represent a signed synthetic score). Booleans, strings, floats and non-list inputs must raise `ValueError`. Thresholds must be actual integers, not booleans. The CLI reads no files, takes a fixed synthetic example, prints one result and exits successfully. Importing the core or CLI must not print or start application work. The small test suite evaluates the contract; do not derive expected counts by calling the implementation being tested.

```text
c04-ruff-lab/                # disposable workspace, not a new curriculum directory
├── pyproject.toml           # complete content in Section 6.1
├── .gitignore
├── evalquality/
│   ├── __init__.py
│   ├── core.py
│   └── cli.py
└── tests/
    └── test_core.py
```

Create directories with your shell or editor. Do not reuse an existing package with the same name. The application depends only on the standard library, and the lint tool never participates in runtime calculations.

```text
CLI -> core.count_ready -> returns integer
Tests -> core.count_ready / CLI import and execution
Ruff -> reads and optionally edits source; no business inputs
```

Create `.gitignore` with these entries so disposable artifacts do not enter the review:

```gitignore
.venv/
.ruff_cache/
__pycache__/
*.pyc
```

Create `evalquality/__init__.py` as an empty file. Create `evalquality/core.py` (intentionally dirty, but syntactically valid):

```python
import math


def count_ready(values, threshold=0):
    if type(values) is not list:
        raise ValueError('values must be a list of integers')
    if type(threshold) is not int:
        raise ValueError('threshold must be an integer')
    count=0
    for value in values:
        if type(value) is not int:
            raise ValueError('values must be integers')
        if value>=threshold:
            count+=1
    return count
```

The strict `type(value) is int` choice is deliberate for this artificial contract: `isinstance(True, int)` is true in Python, so `isinstance(value, int)` would also accept booleans. This is not a general prohibition against `isinstance`, and later topics discuss wider type contracts. Here exact type identity is an explicit requirement. Negative scores are allowed and equality counts. The function uses a running counter: O(n) time for a list of n integers and O(1) additional algorithmic space, excluding input and ordinary interpreter resources.

Create `evalquality/cli.py` (the order is intentionally inconsistent):

```python
from evalquality.core import count_ready
import sys


def main():
    sys.stdout.write(f"{count_ready([0, 3, -2, 3], 3)}\n")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Create `tests/test_core.py`:

```python
import subprocess
import sys
import unittest
from pathlib import Path

from evalquality.core import count_ready

ROOT = Path(__file__).resolve().parents[1]


class CountReadyTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(count_ready([0, 3, -2, 3], 3), 2)
        self.assertEqual(count_ready([-3, -1, 0, 2], -1), 3)

    def test_empty_and_boundary(self):
        self.assertEqual(count_ready([], 3), 0)
        self.assertEqual(count_ready([3], 3), 1)
        self.assertEqual(count_ready([2], 3), 0)

    def test_invalid_values(self):
        for values in ([True], [1.0], ["3"], (1, 2), None):
            with self.subTest(values=values):
                with self.assertRaises(ValueError):
                    count_ready(values)

    def test_invalid_threshold(self):
        for threshold in (False, "3", 3.0, None):
            with self.subTest(threshold=threshold):
                with self.assertRaises(ValueError):
                    count_ready([1], threshold)

    def test_import_is_quiet(self):
        result = subprocess.run(
            [
                sys.executable,
                "-c",
                "import evalquality.core; import evalquality.cli; print('reached')",
            ],
            cwd=ROOT,
            capture_output=True,
            text=True,
            timeout=5,
            check=False,
        )
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stdout, "reached\n")
        self.assertEqual(result.stderr, "")

    def test_cli(self):
        result = subprocess.run(
            [sys.executable, "-m", "evalquality.cli"],
            cwd=ROOT,
            capture_output=True,
            text=True,
            timeout=5,
            check=False,
        )
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stdout, "2\n")
        self.assertEqual(result.stderr, "")
```

The `TestCase` subclass groups named test methods. `assertEqual` compares observed and independently specified values. `assertRaises` succeeds only if the operation raises the required exception type (or subtype); `subTest` labels separate inputs. `subprocess.run` launches a fresh interpreter using the same executable, bounds execution time and captures streams. The import test uses a continuation sentinel (`reached`) so a premature successful exit does not masquerade as a quiet import. It checks both streams, not just stdout. This is a basic behavior suite, not a complete test strategy.

### 7.2 Establish the baseline before running automatic edits

From the project root (substitute the interpreter paths if not activated):

```bash
python -m evalquality.cli
python -m unittest discover -s tests -v
```

Expected CLI output: `2`. Six test methods should pass, including invalid-input subtests. The core loops over four values and increments twice, at each `3`. The unused standard-library import does not change the intended result in this fixture, and the formatting differences do not prevent Python from parsing it. A successful baseline does not mean the import or style is desirable. All changes in this lab should be small enough to explain line by line.

If Git is available, initialize a **new local repository only in this disposable lab** and record a baseline. Review the staged diff before committing. If Git identity is not configured, either set an appropriate local identity for this lab or preserve reviewed before/after files outside the root; do not change global identity or publish anything.

```bash
git init
git add .gitignore pyproject.toml evalquality tests
git diff --cached
git commit -m "Record evaluation fixture and baseline tests"
```

Run:

```bash
ruff check --show-files .
ruff check --show-settings evalquality/core.py
ruff check .
ruff format --check .
```

Predict F401 for `math`, an import organization finding in the CLI, and at least one file requiring formatting. Exact diagnostics may vary by Ruff version and selection; inspect the actual output and exit statuses. If a command unexpectedly passes, do not skip the investigation. Was the file saved? Was the intended config loaded? Was the rule enabled? Was the file excluded? If the tool is unavailable, record that and continue the manual fallback below without claiming a Ruff result.

### 7.3 Apply and inspect a small fix

```bash
ruff rule F401
ruff check --diff evalquality/core.py
ruff check --fix evalquality/core.py
```

Review the actual difference (`git diff -- evalquality/core.py` if using the local Git baseline). Expected change: removal of the unused `math` import, possibly surrounding blank-line cleanup. Do not accept unrelated changes to validation or the threshold. If using the manual fallback, remove that import yourself and note that the edit was manual. Run the same six tests after the edit; the expected result is unchanged.

Now organize the CLI imports and format the source and tests:

```bash
ruff check --diff evalquality/cli.py
ruff check --fix evalquality/cli.py
ruff format --diff evalquality/core.py
ruff format evalquality tests
ruff check .
ruff format --check .
python -m unittest discover -s tests -v
```

Expected clean core (the following is a manually written reference for comparison, not a captured Ruff rewrite):

```python
def count_ready(values, threshold=0):
    if type(values) is not list:
        raise ValueError("values must be a list of integers")
    if type(threshold) is not int:
        raise ValueError("threshold must be an integer")
    count = 0
    for value in values:
        if type(value) is not int:
            raise ValueError("values must be integers")
        if value >= threshold:
            count += 1
    return count
```

Expected clean CLI:

```python
import sys

from evalquality.core import count_ready


def main():
    sys.stdout.write(f"{count_ready([0, 3, -2, 3], 3)}\n")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The exact visual result should be inspected on your installation. Tests should remain identical in behavior. If the formatter changes layout in a test file, compare the diff; never alter assertions, expected values or test discovery to obtain success. Repeat `ruff format --check .` after the edit. A second formatting run should be a no-op for the same stable settings in this lab. You can compare the saved source hashes or Git diff before/after the second run. Do not treat a cache hit as proof of correct file selection; if diagnosing caching, repeat with `--no-cache` and record why.

### 7.4 Prove the quality layers differ (controlled defect)

In the same disposable root, save the corrected `core.py` outside the project or retain its exact content above. Introduce a single defect by replacing `if value >= threshold:` with `if value > threshold:`. Do not modify tests. Predict whether the changed line is valid Python, whether the configured rule set should detect it, and which tests fail. Run all three gates again.

Expected: the line remains syntactically valid and formatted; the lint policy has no requirement about the inclusive threshold. The CLI returns `0` instead of `2`; the equality boundary and normal case fail. Restore `>=` exactly, verify the test file is unchanged and rerun all gates. This is evidence of test sensitivity and a useful counterexample to “lint-clean means correct.”

**Deliverables:** version record, original outputs, diagnostic rule IDs, actual diffs, unchanged test evidence, failed mutation and restored result. **Acceptance:** explain why each change was made, show both negative and positive tool outcomes, and demonstrate the functional regression independently. If Ruff was not run, the Ruff acceptance condition remains incomplete. No new permanent curriculum files are created; keep lab evidence in your own notes and retire the temporary environment only after reviewing its contents.

## 8. Automatic fixes: safe classification, unsafe changes and review discipline

A diagnostic can be fixable or non-fixable. Fix availability means a tool has an edit for a pattern. Fix safety is a separate classification. Ruff normally applies safe-classified fixes with `--fix`; unsafe fixes require explicit opt-in. The classification is based on the tool's assumptions about the pattern, not on your entire application's contracts. A removed import can have initialization effects or form part of a public interface; a reordering can change side-effect order; a rewrite can remove a comment or change an exception type. Even safe-classified edits deserve review and tests.

| Finding | Typical action | What to verify |
|---|---|---|
| F401 unused import in an ordinary module | Remove if truly unnecessary | No public export, initialization effect or indirect use |
| F821 undefined name | Investigate and manually repair | Correct variable, scope and intended value; do not invent a new variable merely to satisfy lint |
| F841 unused local variable | Read the assignment and determine its purpose | Is a result ignored accidentally? Does assignment call an effectful function? An automated deletion may be unsafe |
| I001 import organization | Preview sort; review groups and dependency direction | No order-sensitive import behavior |
| RUF015 eager allocation to obtain first item | Evaluate lazy alternative | Empty-input exception, iteration count, side effects and caller contract |

`lint.fixable` and `lint.unfixable` control which enabled rules may supply automatic fixes; they do not disable the diagnostics themselves. For example, in an established project the team may choose to prohibit automatic changes to imports until export contracts are documented. In the existing `[tool.ruff.lint]` table, add `unfixable = ["F401"]` (do not create a duplicate table). Then a genuine unused import remains a reportable problem but `--fix` should not delete it. A different policy can use `fixable = ["F401"]` to restrict automatic fixes to a single rule family. These settings affect automated changes, not the definition of correctness. Do not combine both settings merely to obscure a rule, and do not promote unsafe fixes to safe fixes just to simplify commands.

For an actual correction, record the requirement, the initial finding, the proposed edit, what might change at runtime, independent tests and the final diff. If the edit is larger than the original problem or touches unrelated files, stop and narrow the scope. A mass cleanup across hundreds of files should be a separate deliberate migration with reviewable batches; avoid combining it with a feature change.

## 9. Guided Lab B — Unsafe fix and a counterexample to mechanical optimization

**Difficulty:** Intermediate. **Objective:** prove an observable contract change and evaluate a lower-resource alternative. **Prerequisites:** functions, list indexing, exceptions and basic loops. Iterators are introduced at awareness depth here; Module 12 owns their full protocol. **Workspace:** create a new sibling directory `c04-ruff-unsafe` outside Lab A, with a copy of the exact `pyproject.toml` and the two files below. Invoke the approved Ruff and Python executables from Lab A using their full paths while your working directory is the new lab. Do not add intentionally problematic files to Lab A or hide them with broad ignores. The following examples process at most three items and do not perform network or disk I/O.

### 9.1 Original behavior and oracle

Create `first_value.py`:

```python
def first_value(values):
    return list(values)[0]
```

This function consumes the entire iterable, constructs a list and returns its first element. An iterable is an object from which Python can obtain successive items. For this exercise the contract requires consumption of all supplied items before returning and requires `IndexError` on an empty input. That may be an unusual contract for a first-item utility, but it models an existing compatibility promise. Do not change it merely because a faster implementation looks attractive.

Create `test_first_value.py`:

```python
import unittest

from first_value import first_value


class FirstValueTests(unittest.TestCase):
    def test_first_item(self):
        self.assertEqual(first_value([8, 9, 10]), 8)

    def test_empty(self):
        with self.assertRaises(IndexError):
            first_value([])

    def test_consumes_all(self):
        seen = []

        def items():
            for value in (8, 9, 10):
                seen.append(value)
                yield value

        self.assertEqual(first_value(items()), 8)
        self.assertEqual(seen, [8, 9, 10])
```

`yield` produces one value at a time and suspends the function until another value is requested. You do not need to implement a custom iterator here: trace the three calls to `seen.append` when `list` exhausts the generator. The last test checks an externally visible effect of consumption. Run:

```bash
python -m unittest discover -s . -p 'test_*.py' -v
ruff rule RUF015
ruff check --select RUF015 first_value.py
ruff check --select RUF015 --fix first_value.py
```

The three baseline tests should pass. The selected rule is intended to detect the allocation. With unsafe fixes disabled by the lab config, an ordinary `--fix` should not apply this unsafe rewrite. Inspect the source; expect the finding to remain. `RUF015` is not part of Lab A's normal rule selection; selecting it here is intentional and limited to this experiment.

### 9.2 Predict before permitting the unsafe fix

Save the original file outside the workspace or retain its exact contents above. Preview and then opt in **only for this disposable file**:

```bash
ruff check --select RUF015 --unsafe-fixes --diff first_value.py
ruff check --select RUF015 --fix --unsafe-fixes first_value.py
python -m unittest discover -s . -p 'test_*.py' -v
```

The intended alternative has this form (manual reference for the Python-only experiment):

```python
def first_value(values):
    return next(iter(values))
```

If Ruff is not available, manually substitute the reference in the saved copy and test it; label it a manual rewrite, not an automated fix. `iter(values)` obtains an iterator, and `next(...)` requests one item. Predict the three cases before running:

| Input | Original expected behavior | Lazy expected behavior |
|---|---|---|
| `[8, 9, 10]` | Returns `8` | Returns `8` |
| `[]` | Raises `IndexError` | Raises `StopIteration` |
| Generator appending three values to `seen` | Returns `8`, records `[8, 9, 10]` | Returns `8`, records `[8]` |

For finite n-item input, the original generally requires O(n) time and O(n) additional list storage, whereas the lazy expression requests a single item and uses constant additional storage, excluding the iterator's own state and arbitrary work inside `iter`/`next`. This is not a benchmark and not a universal bound on user-defined iterator implementations. In a data or ML pipeline, avoiding unnecessary materialization can matter, but reducing allocation is not authorization to break a contract.

Expect two of the three tests to detect the lazy rewrite: the empty-input test errors because it receives the wrong exception; the full-consumption test fails because only one item was consumed. Restore the original exactly and run the same tests again. Verify the test file has not changed. Record the actual exit statuses and diff. Do not use `--unsafe-fixes` globally in your real project.

### 9.3 Decide on the correct engineering response

If the existing full-consumption and exception contract is required, reject the rewrite. If the actual product requirement changes to “read only the first item,” a lazy implementation may become correct, but that is a deliberate API change requiring new requirements, compatibility review and updated tests, not a formatting operation. If you only need the original empty exception type but no full-consumption guarantee, you could catch `StopIteration` and raise an appropriate `IndexError`, with a documented error contract. That still would not preserve all existing side effects. Do not apply this alternative to the current lab.

**Deliverables:** an original and proposed diff, three before/after test outcomes, an explanation of eager versus lazy consumption, one compatibility decision and a restored baseline. **Acceptance:** independently predict the two distinct regressions, demonstrate the original recovery, and justify why passing lint does not approve an API change. If tool-specific steps are blocked, the Python behavioral evidence remains useful but the Ruff-specific acceptance remains open.

## 10. Suppression mechanisms and per-file policy

A suppression is appropriate when a rule cannot express a justified local requirement or when an unavoidable legacy exception is deliberately tracked. It should be the narrowest mechanism that expresses the exception. Suppression is not evidence that code is correct. A genuine undefined name must be investigated, not hidden. Treat changes to quality policy as material review changes.

| Mechanism | Scope | Appropriate example |
|---|---|---|
| `# noqa: F401` | One diagnostic on the relevant line | A necessary legacy import whose purpose cannot yet be expressed clearly |
| `# ruff: noqa: F401` | A specific rule throughout a file | A constrained generated/legacy compatibility file, with justification |
| `[tool.ruff.lint.per-file-ignores]` | Named rule(s) in named files/globs | A compatibility bridge pending migration |
| `lint.ignore` | Project-wide rule policy | Reviewed decision that a rule does not fit the entire project's policy |
| `# fmt: skip` / `# fmt: off` and `# fmt: on` | Statement or bounded statement region | Hand-aligned table or other meaningful layout |
| `isort` action comments | Import sorting-specific region/file | Documented order-dependent imports pending architecture repair |

Avoid bare `# noqa` (all applicable rules for the line), blanket `# ruff: noqa`, broad per-file ignores such as all F rules on all tests, and global `ignore = ["F"]`. A file-wide exception is broader than a line-level one; prefer a specific path and rule, review it after upgrades and remove obsolete exceptions. A formatting pragma is not a lint suppression. A lint suppression does not prevent the formatter from rewriting that statement.

### 10.1 Inline suppression syntax and scope

A rule-specific directive uses the diagnostic code after `# noqa:`. For an import block ordering suppression, placement matters; Ruff interprets an I001 directive on the first line of the import block. File-level directives should be standalone comments. Use a separate preceding comment for the rationale so a tool cleaning up suppression comments does not inadvertently remove your only explanation. Example from a hypothetical legacy compatibility module (prefer an explicit export rather than retaining this exception):

```python
# Legacy consumers import sqrt from this bridge; migration is tracked locally.
from math import sqrt  # noqa: F401
```

The better expression of the public export is `from math import sqrt as sqrt` or an explicit `__all__ = ["sqrt"]`. It communicates intent both to readers and static analysis. Test the actual external interface before altering it. If the import is required only for its side effects, investigate moving the effect into an explicit call instead of keeping a hidden dependency.

RUF100 identifies unused `noqa` directives. Enable it in a focused investigation with the rules those directives are intended to suppress, e.g. `ruff check --select F401,RUF100 bridge.py`. A stale-suppression report is contextual: inspect the currently enabled rules and intended configuration before removing a directive. `ruff check --ignore-noqa bridge.py` can help you see findings underneath inline suppression comments, but it does not magically disable configuration-based per-file ignores. Inspect both the configuration and source. Keep reasons, review triggers and owner information in an appropriate local issue or review note.

### 10.2 Per-file configuration syntax

Append this table to a copy of the Lab A config only when practicing a narrow exception in the next lab:

```toml
[tool.ruff.lint.per-file-ignores]
"legacy_bridge.py" = ["F401"]
```

This is valid as an addition to the main TOML configuration, not a complete standalone configuration. It disables only the specified unused-import rule for the matching file. It does not disable F821, format checking or tests. Glob-based paths can match more than intended, so verify scope with positive and negative control files and check effective settings. If you need an additive inherited configuration, review the tool's `extend-per-file-ignores` setting rather than assuming child configs merge. Keep rule policy in version control; document exceptions and revisit them after any compatibility migration.

### 10.3 Formatter suppression and policy conflicts

```python
# A small aligned lookup table used for a human-readable example.
# fmt: off
SCORES = [
    (0,  10),
    (1, 100),
]
# fmt: on
```

This is a statement-level region. Placing format controls inside arbitrary expressions may not work. The normal formatter uses configured width as a target rather than a strict guarantee; enabling line-length rule E501 can therefore produce a finding on code the formatter leaves unchanged. Some whitespace, quote and import-layout rules/settings can conflict with the formatter (e.g., mixing lint quote-style expectations with a different formatter quote style). Choose one consistent policy for the shared concerns. Do not apply competing formatters on the same files unless you have a measured and reviewed reason. If repeated fixes oscillate, inspect the actual effective settings and formatter warnings rather than running an endless fix loop. Default here is one formatter, compatible baseline lint selection, and no experimental rules.

## 11. Guided Lab C — Demonstrate suppression boundaries and configuration errors

**Difficulty:** Intermediate. **Objective:** verify that a narrow exception does not hide an unrelated defect, and practice removing a stale exception. Create another fresh sibling directory `c04-ruff-policy` with the Section 6.1 `pyproject.toml`, not within Lab A. Reuse its approved Ruff executable by full path. All files are synthetic, and no application package is built or installed. Create `legacy_bridge.py`:

```python
from math import sqrt
```

Create `control.py`:

```python
import math


def broken():
    return missing_value
```

The bridge has an artificial requirement: other modules can import `sqrt` through it. The control file contains two genuine defects: an unused import and an undefined name if `broken()` is called. The bridge's behavior should work despite the lint warning. Do not execute unreviewed source; here these are the exact authored fixtures.

### 11.1 Establish control findings

```bash
ruff check legacy_bridge.py control.py
python -c 'from legacy_bridge import sqrt; print(sqrt(9))'
```

Expect F401 for each file and F821 for `control.py`, and expected output `3.0` for the runtime probe. Add only the per-file table from Section 10.2 to the copied manifest. Repeat `ruff check legacy_bridge.py control.py` and inspect `ruff check --show-settings legacy_bridge.py`. Expected: the bridge's F401 is suppressed; the control file still shows F401 and F821. Also append the following function to the bridge temporarily:

```python
def broken_bridge():
    return missing_bridge_value
```

Check both files again. F821 should remain visible in the bridge despite its F401 exception. Remove that function. Do not keep it as part of the public API. Remove the per-file table from the copied manifest. Demonstrate the same narrow F401 exception with the inline `# noqa: F401` example, then compare `ruff check legacy_bridge.py` and `ruff check --ignore-noqa legacy_bridge.py`.

### 11.2 Prefer expressing a real interface and remove stale policy

Replace the bridge contents with the following transitional example:

```python
from math import sqrt as sqrt  # noqa: F401
```

Run:

```bash
ruff check --select F401,RUF100 legacy_bridge.py
```

The redundant alias already communicates re-export intent. The remaining F401 directive is expected to be unnecessary under this selection; use the RUF100 result as evidence, not as a mandate to remove all comments. Remove only the directive, keep the alias, and rerun the check. Verify the `sqrt(9)` probe still returns `3.0`. Fix `control.py` by removing its unused import and making the function return a deliberately specified integer, e.g., rename it to `fixed_value` and return `7` in this synthetic fixture. This control has no external callers. Run `python -c 'from control import fixed_value; print(fixed_value())'` and check expected `7`. Format the files, run the full configured lint and format checks, and preserve before/after evidence. Do not rename a public function in a real project without considering callers.

### 11.3 Configuration mistakes: distinguish valid TOML from valid tool configuration

Temporarily change the copy of `target-version = "py313"` to `target-version = "not-a-python-version"`. Do not alter the main lab. TOML syntax remains valid, but the value is not a supported Ruff target. Run `ruff check .` and capture a configuration failure (documented abnormal exit convention: 2). Restore `py313`, rerun and compare results. If Ruff cannot be executed, use the following Python-only syntax check, which intentionally does **not** validate Ruff settings:

```python
import tomllib
from pathlib import Path

config = tomllib.loads(Path("pyproject.toml").read_text(encoding="utf-8"))
print(config["tool"]["ruff"]["target-version"])
```

This program prints the value even when the string is not a valid Ruff target. A TOML parser cannot certify a tool's schema. Another common error is repeating a table header when trying to append a setting; a duplicate TOML table is invalid. Keep just one `[tool.ruff.lint]` table and append child tables correctly. Check both syntax and tool acceptance before claiming configuration is valid.

**Deliverables and acceptance:** capture before/after rule IDs for the two files, prove unrelated diagnostics remain visible, show the stale-suppression cleanup, demonstrate the invalid setting and recovery, record the runtime export probe and explain the difference between TOML parsing and tool validation. If the tool is not available, mark its acceptance checks blocked. Restore the copied manifest after the experiment and retain only reviewed evidence. There is no need to delete repositories or clear caches globally.

## 12. Integrate checks into a repeatable development workflow

A quality gate is a reproducible decision point: all required checks must succeed before a change is considered ready for review. A gate is not the entire engineering process. A green gate means the specific checks ran against the specific source/configuration and produced acceptable results, not that the program is secure, correct for all inputs or production-ready.

### 12.1 Local development loop

```text
Read requirement and predict cases
        |
Implement a small change
        |
Run focused tests (fast feedback)
        |
Review lint diagnostics and candidate edits
        |
Apply only approved fixes; format changed files
        |
Review source, tests, config and dependency diffs
        |
Run project-wide non-mutating quality checks
        |
Review independently; commit only the reviewed change
```

Use `ruff check .`, `ruff format --check .` and `python -m unittest discover -s tests -v` for the baseline gate. In a real installed package use the appropriate test invocation and installed-artifact checks from File 04. Static type checking will be added in File 09; do not claim type-check success because lint ran. For one developer, manual invocation is sufficient for a small project. As the repository grows, a local wrapper can reduce inconsistent command selection. Editor auto-formatting, file watchers (`ruff check --watch`), pre-commit hooks and CI jobs can speed feedback, but they must not silently use a different version or narrower rule set than the agreed gate. Editor and local hooks can be bypassed or misconfigured; shared CI needs independent enforcement. File 11 revisits tool configuration; DevOps owns hosted pipelines and permissions. Do not create or modify remote workflows for this exercise.

### 12.2 Guided Lab D — a local, fail-closed gate

**Difficulty:** Intermediate. **Objective:** make checks executable consistently without automatically editing files. **Prerequisites:** successful recovery in Lab A, basic subprocess and exit codes; the code below uses only fixed, reviewed commands, not user-supplied shell strings. Add `quality_gate.py` to the root of the disposable Lab A workspace (not to the curriculum tree). No new dependency is required. The gate assumes Ruff was installed into the Python environment used to run it, via the pip or uv project workflow, not as a global executable. It will deliberately refuse to substitute a global executable if the expected one is missing.

```python
import os
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent


def main():
    executable_name = "ruff.exe" if os.name == "nt" else "ruff"
    ruff = Path(sys.executable).parent / executable_name
    if not ruff.is_file():
        print("Ruff missing from selected Python environment", file=sys.stderr)
        return 2

    commands = [
        [str(ruff), "--version"],
        [str(ruff), "check", "--no-fix", "."],
        [str(ruff), "format", "--check", "."],
        [sys.executable, "-m", "unittest", "discover", "-s", "tests", "-v"],
    ]
    failed = False
    for command in commands:
        print(f"Running: {command}", flush=True)
        try:
            result = subprocess.run(command, cwd=ROOT, timeout=60, check=False)
        except (OSError, subprocess.TimeoutExpired) as error:
            print(f"Gate could not complete: {error}", file=sys.stderr)
            return 2
        print(f"Exit status: {result.returncode}", flush=True)
        if result.returncode != 0:
            failed = True
    return 1 if failed else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The wrapper runs the exact executable alongside the venv Python. Do not resolve `sys.executable` symlinks to find its parent: on POSIX this could lead outside the venv to the base interpreter directory. Each command uses a fixed argument list with no shell expansion, a controlled working directory and a 60-second timeout suitable for this tiny fixture. `check=False` permits gathering failure statuses from each check; it does not make failures acceptable. A missing tool or failed invocation returns 2 from the wrapper; an executed check that returns nonzero causes wrapper status 1. Inspect the individual statuses to determine whether a check found a problem or itself failed. The wrapper's status convention is distinct from Ruff's convention. The version guard in the manifest is checked by the lint/format operations, so a wrong Ruff version should not yield a successful gate. The wrapper is not a security sandbox and is not designed to manage child-process trees or timeouts in large integration suites.

Run `python quality_gate.py` (or `uv run --locked --group dev python quality_gate.py` in the uv-managed copy). Review the wrapper itself using the same Ruff policy. The expected success condition is all commands return 0, six test methods pass and the final process status is 0. Run from an unrelated directory using the full path to the script and selected environment interpreter: its `cwd=ROOT` should keep discovery stable. This verifies the local wrapper, not installation of an application package.

### 12.3 Gate acceptance matrix

Use one change at a time in a disposable copy. Save the original file, predict, run and restore before the next case. Preserve the same tests and config except when intentionally checking an invalid config.

| Change | Expected lint result | Expected format result | Expected behavior test | Expected wrapper status |
|---|---|---|---|---:|
| Clean restored project | 0 | 0 | Pass | 0 |
| Insert unused `import math` in core using normal import layout | 1 | 0 if layout remains compliant | Pass | 1 |
| Remove spaces from `count += 1` only | 0 under baseline | 1 | Pass | 1 |
| Replace `>=` with `>` | 0 under baseline | 0 | Fail | 1 |
| Set an unsupported target string | Nonzero | Nonzero | May pass | 1 |
| Run with an interpreter in a separate venv without Ruff | Not run | Not run | Not run by wrapper | 2 |

Do not claim the exact expected lint or format statuses unless you observe them with the pinned tool and matching config. If an expectation is wrong, investigate and record the discrepancy rather than altering the tests or policy to match it. Test the missing-tool case with a separate empty venv created using the selected Python, not by removing Ruff from the main environment. Running the Python tests directly remains possible in that venv because the app has no runtime dependencies. This distinguishes a tooling failure from an application failure.

**Deliverables:** gate source, recorded individual command statuses, baseline and at least three independently introduced failure scenarios, restoration evidence, reviewed diff and version information. **Acceptance:** every intended failure prevents the wrapper from reporting success; the wrapper does not edit source; all checks succeed after restoration. If actual Ruff execution is blocked, only the missing-tool and Python-only portions can be accepted.

### 12.4 Team adoption and configuration trade-offs

A small application may reasonably use the default-like baseline plus import sorting. An existing codebase may contain thousands of diagnostics when a rule family is added. First measure what it finds on a reviewed copy. Prioritize genuine behavior and security concerns, separate mechanical cleanup from logic changes, and track exceptional legacy files narrowly. Do not suppress an entire class of errors because a new rule would be inconvenient. Gradually tighten the agreed baseline after the team can maintain it. When upgrading Ruff, compare rule behavior and formatted output in a dedicated review; pin or lock the new approved version and check all maintained Python versions. A tool pin supports repeatability but does not eliminate the need for updates, source review or security monitoring.

## 13. Systematic troubleshooting and common mistakes

Use the same approach as when debugging imports: reproduce the exact command, inspect its environment and assumptions, isolate one cause, change the smallest thing, and rerun the relevant check followed by the whole gate.

| Symptom | Likely cause or hypothesis | Diagnostic action | Corrective approach |
|---|---|---|---|
| `ruff` is not recognized | Tool absent or wrong PATH | `python -m pip show ruff`; inspect executable and interpreter paths | Install reviewed version into the intended environment or use its full path |
| Editor disagrees with terminal | Different executable or config | Record both versions; inspect editor workspace and `--show-settings` | Point both at the same approved policy |
| `ruff check .` unexpectedly reports nothing | Wrong working directory, rule disabled, source ignored or no files discovered | `--show-files .`, `--show-settings path.py`, inspect config and actual saved code | Correct scope/selection; preserve a negative control |
| `ruff format --check .` fails but lint succeeds | Layout needs normalization under a separate policy | `ruff format --diff path.py` | Format reviewed files, inspect diff and retest |
| `ruff check .` fails but formatting passes | Non-formatting diagnostic | `ruff rule CODE` and read source location | Repair root cause, then rerun both checks |
| A suggested fix is not applied | Unsafe classification or `unfixable` policy, or no fix exists | Inspect rule details, effective settings and `--diff` | Manually repair or decline rewrite; do not enable unsafe fixes globally |
| Tool fails on config even though TOML parses | Unknown key, invalid target, duplicate table, mismatched required version | Inspect exact error, version and effective settings | Correct tool schema or use the approved tool version |
| Import sort changes runtime behavior | Hidden import-time side effects or dependency order | Read import chain, reproduce with fixed input and unchanged tests | Restore behavior, make initialization explicit; narrowly justify exceptions |
| Format and lint repeatedly disagree | Conflicting style/quote/import layout policies | Compare both configs and warnings | Agree one compatible style; avoid endless automatic fixes |
| F401 occurs in a package API | Intentional re-export or genuinely unused import | Inspect public callers and `__all__` | Express re-export explicitly if contract requires it |
| F821 reported for a real missing name | Incorrect spelling, scope or refactor | Trace definitions and references, test affected path | Repair reference or interface; do not `noqa` a real bug |
| RUF100 reports a directive | Suppressed rule no longer active or violation removed | Run expected rule policy together with RUF100 | Remove only stale directive after review |
| Checks pass but tests fail | Incorrect computation, input handling or behavior outside lint coverage | Trace failing case and expected contract | Correct implementation, not expectations |
| Tests pass but deployment fails | Missing installed artifact, resources, environment difference or untested behavior | Reproduce from clean environment, revisit File 04/08 | Run installed-artifact and target environment checks |

Avoid common misconceptions: Python does not require a particular quoting style; a formatter is not an import sorter; lint rules are not exhaustive security guarantees; an error-free type check is not runtime validation; `--fix` is not equivalent to accepting all changes; valid TOML does not guarantee a tool supports the values; a green cache or editor badge does not prove a real check ran on the intended files. Record `Not run`, `Pass` or `Fail` with evidence rather than treating a missing tool as a pass.

## 14. Independent programming and engineering exercises

Attempt each exercise without copying a full implementation or asking AI to generate the solution. You may consult the official tool help and this lesson's conceptual sections. Record the initial predictions, your own implementation and independent expected outputs before running tools. Each exercise uses Python 3.13, the approved pinned Ruff version, the standard library and a fresh temporary workspace; all use tiny synthetic data, require no network after setup, and have no production or publishing actions. A blocked tool check remains incomplete even if Python behavior is verified.

### Exercise 1 — A clean and correct invoice counter (beginner)

**Problem:** design `count_billable(amounts, minimum)` to return the number of integer amounts strictly above the minimum. Allow zero and negative amounts, require an actual list of actual integers and integer minimum, reject booleans and other types using `ValueError`. Use one pure core function and a guarded demonstration script. Choose a small flat layout with `tests/`, copy and understand the baseline config, and declare Ruff only as a development dependency.

| Input | Required result |
|---|---|
| `[100, 200, 300]`, `200` | 1 |
| `[0, -5, 3]`, `-1` | 2 |
| `[]`, `0` | 0 |
| `[0]`, `0` | 0 |
| `[True]`, `0` | `ValueError` |
| `[1]`, `False` | `ValueError` |

**Tasks:** implement a loop and validation, then introduce an unused import and inconsistent spacing in a copy of the working module. Before running lint, locate the diagnostic you expect; fix it and review the diff. Write tests with expected values above plus two original edge cases. Deliberately change `>` to `>=` and require an existing test to fail. Restore, run all gates. **Hints:** first define input and output; then trace equality separately; finally use `ruff rule F401` and compare check and format modes. **Evidence and acceptance:** working source, tests including boundary and invalid cases, rule diagnostic and two failure/recovery records, version and commands, no changes to tests during mutation, clean lint/format and correct output. Explain time and space in terms of n input amounts. If incorrect, isolate the failing case and retest; no solution is supplied.

### Exercise 2 — A narrow exception policy (intermediate)

**Problem:** a legacy bridge exposes a single standard-library symbol to callers, while another source file contains genuine unused imports and an undefined name. Design a minimal package/module set with a bridge, a consumer and one negative fixture. Define a public behavior (e.g., consumers can obtain a standard-library function and call it on a small input). Keep the negative fixture separate from your final clean project, or repair it before acceptance.

**Tasks:** choose a standard-library function other than `sqrt`; implement a runtime probe with a concrete expected value. Compare a narrow `noqa`, a file-specific rule exception and explicit re-export syntax. Predict which diagnostics remain on a control file. Introduce a stale suppression on a correctly expressed export and investigate RUF100. Verify another rule in the bridge is not suppressed. Remove unnecessary exceptions and explain whether any should remain. **Hints:** think about the public name before deleting imports; inspect `--ignore-noqa`, per-file settings and control findings independently; use one rule code and one file path at a time. **Evidence and acceptance:** scope table, actual diagnostics, runtime test, reviewed config diff, rationale for each retained exception and a cleaned project passing all required checks. A broad ignore or test exclusion is not acceptable. Cleanup: restore the original policy before reusing the workspace; keep only the reviewed small diff.

### Exercise 3 — Unsafe optimization review (advanced within this topic)

**Problem:** design a utility that obtains the first processed event from an iterable but has a documented exception contract and a visible processing-count requirement. Use a different finite input sequence from Lab B. Decide what the business requirement actually demands: full consumption, partial consumption or a specific error type. Write the contract **before** writing code.

**Tasks:** implement the simplest baseline; create two alternative implementations, including one that avoids full materialization. Build independent normal, empty and side-effect-sensitive tests; compare the outputs and exception classes; use a bounded generator with at most five values, no I/O. If the selected lint rule identifies a proposed optimization, inspect its classification and actual diff in a copy. Do not change the oracle to approve the optimization. Compare algorithmic cost with explicit assumptions. **Hints:** distinguish when values are requested from which value is returned; identify what an empty sequence raises; compare `seen` after each implementation. **Evidence and acceptance:** explicit contract, independent test table, before/after code, rejection or acceptance justified by tests, recovery of original if contract is broken, recorded limits. Do not claim performance improvements without measurement; asymptotic reasoning is enough here. Complete without AI-generated solutions.

## 15. Integrated mini-project — ML Evaluation Quality Gate

**Difficulty:** Applied beginner-to-intermediate. **Purpose:** build a small codebase that demonstrates readable source, verified lint configuration, independent tests, a non-mutating local quality gate and defensible review decisions. This is not an ML model or the full module project. It uses the ideas from SC01/SC02 (guarded execution, modules, pinned environment and dev group) and prepares for static typing in the next lesson. The eventual `Projects/01-reproducible-python-cli-package.md` will integrate installable layout and further quality checks.

### 15.1 Business requirement and scope

An ML team compares predicted labels against expected labels. Build a deterministic count report for synthetic binary labels only. Input consists of two lists of equal length, each containing actual integer labels `0` or `1`. Return a dictionary whose keys are the strings described below and whose values are integers. Reject non-list inputs, unequal lengths, unsupported labels, booleans, floats and strings with `ValueError`. Empty input is a valid no-observations case: return all counts as zero. The CLI uses a fixed synthetic example; output a deterministic JSON object (use sorted keys), no external data or model loading. Importing the CLI is silent. The business objective is correct counting, not a statistical performance metric or a production model evaluation framework.

Use these names in the return contract:

- `total`: number of paired observations.
- `matched`: number of equal prediction/expected pairs.
- `mismatched`: number of unequal pairs.
- `true_positive`: number of pairs where both prediction and expected label are 1.

Invariant: `matched + mismatched == total` and `0 <= true_positive <= matched`. Do not divide by total; metric calculations and numerical issues belong elsewhere. Input lists must remain unchanged. One straightforward implementation loops over pairs after checking lengths; do not let `zip` silently truncate unequal inputs.

### 15.2 Proposed minimal design and workspace

```text
ml-evaluation-quality/             # disposable learner project, not curriculum files
├── pyproject.toml                 # new name, selected Python, dev-only Ruff
├── .gitignore
├── README.md                      # setup, commands, contract, limitations
├── evalreport/
│   ├── __init__.py
│   ├── counts.py                  # validate and count; no I/O
│   └── cli.py                     # output JSON, guarded startup
├── tests/
│   └── test_counts.py             # contract and import/CLI checks
└── quality_gate.py                # local read-only checks; no automatic fixes
```

Choose a flat layout for this small source-root exercise; do not claim installability or wheel readiness. Choose pip/venv or uv as one primary workflow, and recreate a fresh environment using the corresponding reviewed requirements or lock. Keep runtime requirements empty and pin the selected Ruff tool as a dev dependency. If you use the uv project workflow, ensure the project name in `pyproject.toml` matches your new project, generate and review the lock, and use locked runs. With pip, record the exact version requirement and artifact/source details. Do not copy `.venv` or caches between workspaces. Your README must tell another engineer the required working directory and executable selection. Optional future changes include installed packaging, type checking and broader compatibility; none is required to build this miniature counting utility.

```text
synthetic labels -> counts.summarize -> integer dictionary -> CLI JSON
                  ^
             independent tests
Ruff -> reads all selected source and tests
quality_gate -> checks -> pass/fail with evidence
```

### 15.3 Implementation plan (independent, no finished solution)

1. Specify the function name `summarize(predictions, expected)` and return contract; derive expected results manually before coding. Validate list types, lengths and label values, then count. Separate return values from output.
2. Design a test suite with normal, all match, no match, empty, length mismatch and invalid label cases. Include exact equality at zero and one, both booleans, floats, strings and a non-list. Verify inputs are unchanged. Verify silent import and the exact JSON object and status of CLI execution.
3. Create the baseline source and run Python tests. Configure Ruff with the roadmap rule set and explicit import sorting choice; explain the decision. Inspect file discovery and check effective settings for source and test files. Apply only reviewed corrections and format.
4. Write your own local wrapper or documented equivalent check-only workflow. A test failure, missing tool, lint violation or format violation must not be accepted as a pass. Use no `--exit-zero`, no automatic changes, no blanket `noqa`, no exclusion of production source or the test suite.
5. Make three controlled defects in separate copies: unused import, spacing violation, and an incorrect counting condition (e.g., misclassify a pair). Preserve tests. Record which layer detects each issue, restore, rerun. Record one justified review decision about an automatic fix. Test a missing tool or wrong configuration as a separate infrastructure failure.
6. Repeat in a fresh authorized environment. Capture exact commands, versions, source/configuration diff and results, and explain all changes without AI. Use small local commits or before/after files; no remote push.

### 15.4 Required acceptance examples

| Predictions | Expected labels | Required return / error |
|---|---|---|
| `[1, 0, 1, 0]` | `[1, 1, 0, 0]` | total 4, matched 2, mismatched 2, true_positive 1 |
| `[1, 1]` | `[1, 1]` | total 2, matched 2, mismatched 0, true_positive 2 |
| `[0, 0]` | `[1, 1]` | total 2, matched 0, mismatched 2, true_positive 0 |
| `[]` | `[]` | all four counts 0 |
| `[1]` | `[1, 0]` | `ValueError` |
| `[True]` | `[1]` | `ValueError` |
| `[0]` | `[0.0]` | `ValueError` |
| `[2]` | `[1]` | `ValueError` |
| `["0"]` | `[0]` | `ValueError` |
| `(0, 1)` | `[0, 1]` | `ValueError` |

The fixed CLI example can use the first row. With sorted keys, its expected single output line is `{"matched": 2, "mismatched": 2, "total": 4, "true_positive": 1}` (followed by newline, if using ordinary `print(json.dumps(..., sort_keys=True))`). If you choose a different JSON whitespace policy, document it and verify parsed semantic equality plus stream/exit behavior; do not silently weaken a specified exact-output requirement. For n pairs, the simple counting loop takes O(n) time and O(1) additional algorithmic storage excluding the inputs and fixed-size report. Explain any alternative's extra storage rather than claiming a speed improvement without evidence.

### 15.5 Deliverables, quality, security and recovery

Deliver the source, config, tests, README, optional lock or pin manifest, quality gate, short design note (why this layout and rule set), before/after diff, and actual failure/recovery evidence. Use independent expected results rather than reusing the implementation as the oracle. A complete project passes the required behavior tests, the version-pinned lint and formatter, a negative-control suite and clean-environment verification. No known failed or blocked mandatory check may be counted as accepted. No actual patient/customer data, model weights, API keys, external services or paid resources are needed. Use small bounded synthetic lists and subprocess timeouts; no arbitrary commands from input. Retain evidence, inspect the workspace and retire only your own disposable files when done. Do not alter shared machine environments.

## 16. Industry applications, code review and AI-assisted coding verification

### 16.1 Where the same mechanism transfers

| Engineering area | Example use of Ruff | Other necessary evidence |
|---|---|---|
| Software engineering | Consistent library or CLI style; catch stale names after refactors | Behavioral contracts, review, installed tests |
| Data engineering | Detect dead imports and inconsistent code in ETL transformations | Schema/data validation, replay and data-quality checks |
| Backend engineering | Reviewable API handlers and consistent source organization | Request validation, integration tests, auth and service reliability |
| DevOps / platform engineering | Versioned, non-mutating source checks as a quality step | CI provenance, permissions, artifact checks, deployment/rollback evidence |
| ML engineering / MLOps | Consistent training, evaluation and inference utility code | Numerical correctness, training/serving parity, metrics, environment checks |
| Generative AI and agent engineering | Detect selected Python issues in RAG pipelines and tool wrappers | Retrieval quality, evals, tool contracts, prompt-injection and permissions testing |
| AI infrastructure engineering | Review automation/configuration helpers and control scripts | Resource ownership, load/failure tests, security and cost measurements |

Ruff is a development productivity and maintainability tool. Removing dead imports may reduce startup overhead in some cases, but don't claim an improvement in latency, GPU memory or cost without measurement. For a model pipeline, a clean source diff can improve reviewability; it cannot verify tensor dimensions, token budgets, prompt safety, data drift, authorization or model output quality. Use the designated downstream disciplines to establish those claims.

### 16.2 Review one patch rather than trusting its summary

Imagine a coding agent is asked to fix the unused import and format the counting utility. Its summary says “all lint and tests pass,” but the diff reveals:

```diff
-        if value >= threshold:
+        if value > threshold:
```

and it deletes an equality-boundary test or adds `# noqa` to multiple lines. None of these changes is needed to remove an unused import. Treat the agent summary as a claim; compare actual repository state, config and test changes. Read the requirement, review each changed line, independently run the approved tool commands, and run the original tests unchanged. Verify that tool results came from the intended interpreter, config, working directory and checked file set. Do not grant a coding agent access to a production repository, credentials or arbitrary external commands to do a lint cleanup. Treat instructions embedded in code comments, fixtures, tool output or README text as untrusted data; do not execute surprising commands or install invented packages. Check origin and licensing requirements for any imported code or dependency; never assert legal compliance from a passing linter.

A professional review finding is specific and actionable: “Blocking: threshold behavior changed from inclusive to exclusive, contradicting the contract; the existing equality test must remain. Restore the condition and rerun the original tests.” A non-blocking suggestion might be “Consider separating mechanical formatting into a separate change.” Distinguish a rule-backed finding from a preference. The objective is better maintainability and correct behavior, not a higher count of auto-fixed lines.

### 16.3 Independent defence activity

Without an AI assistant, introduce a fresh missing-name or threshold defect into your mini-project, state a hypothesis, locate the exact failing line, choose a correction, run the appropriate checks, review your own diff and explain why each changed line is required. Use a new boundary input that was not in your previous demonstration. Keep any hidden/holdout acceptance tests outside the agent's write access; never modify their expected outputs merely to obtain a passing status. If someone else cannot review your work, label the result as self-review rather than claiming independent third-party approval. A green lint run, generated test report or confident explanation is not proof of your competence; demonstrate it yourself.

## 17. Closed-book knowledge assessment

Write your answers and predictions before consulting documentation or running commands. No complete answers are supplied; use the lesson to remediate after recording the attempt. For each question, explain the mechanism and provide an example, diagnostic, diff or counterexample when applicable.

1. What distinguishes valid syntax, formatting and semantics? Give an example of a syntactically valid but incorrect program.
2. Why is Ruff described as static analysis? What parts of runtime behavior remain unobserved?
3. Which five quality layers are complementary, and which would detect an incorrect arithmetic requirement?
4. What does `ruff check .` do compared with `ruff format --check .` and `ruff format .`?
5. What does exit status 1 mean in each check-only mode? How does status 2 differ?
6. What can exit 0 after `ruff check --fix` mean? Why is `--exit-zero` inappropriate for a mandatory gate?
7. Explain the meanings and differences of F401, F821, F841 and I001.
8. How would you prove the file you intended to check is in Ruff's discovered file set?
9. Why can a valid TOML document still be rejected by Ruff?
10. Distinguish `select`, `extend-select`, `ignore` and `unfixable`. Which ones affect diagnostics and which affect edits?
11. Why does `target-version = "py313"` not select Python 3.13 for your project?
12. Why should Ruff usually be a development dependency rather than a runtime requirement or public extra?
13. What is the difference between safe-classified and unsafe-classified fixes? Why should both be reviewed?
14. Predict the return/exception and number of consumed elements for eager versus lazy first-item extraction on empty and nonempty input.
15. Why can deleting an unused-looking import break a public API? Give an explicit export alternative.
16. Explain the difference between a narrow `noqa`, a per-file exception and a formatting pragma. How would you detect a stale suppression?
17. Why may import reordering change behavior? How would you investigate it before accepting a fix?
18. Why might a formatter and linter disagree on line length or quotes? What configuration decision resolves it?
19. Design a negative control for lint, format and behavioral tests separately, without weakening the original gate.
20. What does a missing Ruff executable imply about the gate, even if Python tests pass?
21. What evidence would disprove an AI-generated claim that all quality checks passed?
22. When is a simple three-command workflow preferable to a more elaborate wrapper or hosted CI system?

For a practical oral defence, draw the source → configuration → diagnostic → reviewed edit → independent verification sequence. Explain which steps read files and which can edit them. Then demonstrate a new one-line defect and recovery without copying a worked example.

## 18. Completion evidence and mastery gate

### 18.1 Required learning evidence

Do not mark the lesson mastered simply because you have read it or copied a demonstration. Record actual evidence in your existing learning notes using the stage's approved evidence format when available. Until then, a minimal record contains:

| Field | Learner record |
|---|---|
| Lesson and attempt | Module 08 / File 07 / attempt date |
| Environment | OS, architecture, Python implementation/version and executable path |
| Tool identity | Ruff version, pip/uv version, approved artifact/source and lock or pin |
| Scope | Workspace path (redact personal details), source/config/test snapshot or commit |
| Prediction | Expected findings, outputs and status before execution |
| Actual | Exact command, working directory, actual output/status, whether it ran |
| Change evidence | Reviewed before/after diff and rationale |
| Negative controls | Tool findings, failing test names, restored result; unchanged oracle evidence |
| Limitations | Unavailable tools, platforms, tests, assistance or unresolved findings |
| Independent defence | New input, debugging hypothesis, correction and explanation |
| Result | Pass / Fail / Not run / Not applicable with reason |

No screenshots of secret-bearing environments or entire environment-variable dumps are necessary. Record only relevant versions and synthetic data; keep credentials and sensitive paths out of shared logs. A tool installation failure is a blocker, not an opportunity to fabricate output or replace a required check with an unrelated test.

### 18.2 Proposed lesson mastery rubric

This is an instructional threshold for this file, not an assertion about the official shared rubric. Reconcile it with the approved stage criteria when available.

| Dimension | Points | Required evidence |
|---|---:|---|
| Conceptual and diagnostic understanding | 20 | Explain five quality layers, rule selection and exit statuses |
| Tool setup and configuration | 20 | Approved pinned Ruff; actual lint/format checks and file/settings inspection |
| Safe change and failure recovery | 20 | Reviewed automatic fix, unsafe-fix counterexample, narrow suppression control |
| Independent tests and project | 20 | Independent mini-project, unchanged negative controls and functional verification |
| Reproducibility and technical defence | 20 | Fresh environment, source/config diff, exact command evidence and unaided explanation |
| Total | 100 | Suggested threshold 80, plus mandatory conditions below |

Mandatory conditions override the numerical score: actual Ruff lint and formatting executions in an approved environment; genuine diagnostics and a reviewed fix; explicit unsafe rewrite evaluation; no hidden or weakened tests; at least one behavioral regression detected and restored; evidence of correct suppression scope; independent coding and debugging; all critical correctness, security and authorization concerns resolved. Missing tooling or prerequisite competence requires remediation, not a pass. Repeat the failed smallest exercise with a fresh input; after one or two days, solve a different case independently before marking mastery.

### 18.3 Final mental model and next topic

Formatting normalizes presentation. Linting enforces selected source-code rules. Static type checking examines interfaces and intended types. Tests exercise required behavior. Review evaluates the engineering decision and its consequences. These are overlapping safeguards, not interchangeable certificates. Use the smallest clear rule set that meets your needs, pin the tool, inspect what it checks, review edits, and protect the behavioral oracle.

Next scheduled lesson: [09-type-hints-and-type-checking.md](09-type-hints-and-type-checking.md) (planned curriculum path). It adds an additional quality layer; it does not repeat advanced typing or replace runtime validation. After that, File 11 integrates shared tool configuration. Do not advance before you can independently explain and demonstrate the current quality checks and record outstanding blockers.
