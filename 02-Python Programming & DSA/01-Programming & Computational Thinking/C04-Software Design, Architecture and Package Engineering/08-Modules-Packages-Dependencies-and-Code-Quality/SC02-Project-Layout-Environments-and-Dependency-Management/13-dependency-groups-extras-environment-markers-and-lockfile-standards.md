# Dependency Groups, Extras, Environment Markers and Lockfile Standards

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC02-Project-Layout-Environments-and-Dependency-Management/`  
**File:** `13-dependency-groups-extras-environment-markers-and-lockfile-standards.md`  
**Sequence:** Category 08/77 · Module 08/19 (original filename numbering preserved)  
**Teaching baseline:** CPython 3.13, packaging 25.0, pip 25.1.1, uv 0.10.0; versions selected for continuity, not claims about latest releases.  
**Level:** Beginner → intermediate → applied engineering.  
**Suggested study:** 4–6 hours plus independent practice and project.

## 1. Purpose and measurable learning objectives

Suppose your team maintains an ML evaluation library. Everyone needs its basic counting functions. Only some consumers need report export. Maintainers need a test runner and a linter, but users deploying the library to a small inference container should not have to install those tools. One dependency is needed only on Windows; another has different supported releases for Python 3.12 and 3.13. Should you make everyone install all dependencies? Should you create separate copies of the library for each situation? Neither is necessarily appropriate.

The engineering task is to declare the right dependency for the right purpose, select a compatible solution for a target environment, and prove the installed system has the desired behavior. This closes SC02: earlier lessons taught project organization, metadata, resolution, version policies and environment realization; this one teaches **dependency selection across features, workflows and targets**.

By the end, you should independently be able to:

1. Classify runtime, optional runtime, development and build requirements by who needs them and when.
2. Declare a consumer-facing extra and a local dependency group, including nested group references.
3. Parse dependency specifiers and predict environment-marker outcomes for different Python versions and operating systems.
4. Explain how build backends translate dependencies and extras into distribution metadata and why local groups are different.
5. Resolve and synchronize different profiles with uv; contrast a pip group install with an exact project sync.
6. Inspect a universal resolution and a selected standard lock export; distinguish PEP 751 `pylock.toml` from `uv.lock`.
7. Demonstrate actual baseline/optional behavior, detect invalid selection and recover from a dependency conflict without weakening tests.
8. Defend a minimal deployment policy, supported environment matrix, and the limits of a reproducibility claim.

## 2. Prerequisites, learning progression and boundaries

| Prerequisite | Readiness check | Remediation |
|---|---|---|
| Computer Fundamentals — terminal, filesystem, processes | Locate an interpreter and create a new disposable workspace | Revisit command line and permissions |
| C01 functions and C02 exceptions, CLI | Explain why a returned value differs from printed output; read a traceback | Revisit Modules 04, 06, 07 |
| [File 04](04-project-layout-and-package-structure.md) | Explain `src/` versus installed package | Repeat package installation exercise |
| [File 05](05-pyproject-lock-files-and-uv.md) | Distinguish manifest, resolution, sync and lock | Repeat locked workflow |
| [File 06](06-dependency-management-and-semantic-versioning.md) | Determine whether 1.5 meets `>=1,<2` | Repeat version exercises |
| [File 08](08-venv-pip-uv-and-reproducible-install-workflows.md) | Create a clean venv; invoke its Python explicitly | Repeat isolated installation |

Do not proceed to an exercise that needs an unmet prerequisite. You do not need OOP, advanced typing, actual GPU hardware or cloud services. Follow this sequence: predict selection → inspect declarations → evaluate markers → build and inspect wheel metadata → synchronize profiles → export and consume a lock → inject a defect → recover → solve an independent problem. Record expectations before execution and actual observations afterward. Revisit after one or two days with a different feature and OS predicate.

This file owns foundational PEP 508 dependency syntax, PEP 735 groups and PEP 751 lock-format awareness. File 06 owns detailed version comparison. Module 22 owns distribution, ABI tags, release policies, signing, private indexes, SBOMs and licensing depth. Module 09 owns test design; use elementary `unittest` here. Module 16 owns architecture and interface design; Module 11 owns deep typing. The next scheduled file integrates lint tooling rather than re-teaching dependency selection.

## 3. Dependencies from first principles

A dependency is software your project needs to perform some job. A dependency requirement is a declaration about what software is needed and under what conditions. A **distribution** is an installable project; an **import package** is a Python namespace. `c04-select-base` is a distribution name and `c04_select_base` is its import module in this lesson; that correspondence is chosen by us, not a general rule. Installing a distribution is not the same operation as importing it.

### 3.1 Classify by purpose, not by tool or filename

| Dependency class | Who needs it? | Example | Declaration owner |
|---|---|---|---|
| Required runtime | Consumer running the core feature | HTTP client in an API SDK | `[project].dependencies` |
| Optional runtime | Consumer enabling an additional feature | Report renderer | `[project.optional-dependencies]` |
| Conditional runtime | Consumer on an applicable target | Windows console helper | Marker within a runtime requirement |
| Development/workflow | Maintainer testing, linting, documenting | pytest, Ruff | `[dependency-groups]` |
| Build | Backend constructing distribution | setuptools | `[build-system].requires` |
| Transitive | Pulled by any selected requirement | Low-level parser required by renderer | Metadata of the selected dependency |

Runtime does not mean always imported immediately: a feature may import a required package only when invoked. Development does not mean never useful to consumers: if your public package actually requires a dependency to execute a promised feature, declare it appropriately as a runtime requirement or extra. A build dependency does not automatically become a runtime dependency. A dependency can be both direct and transitive (you declare it and another package needs it). Removing the direct requirement does not necessarily uninstall it.

### 3.2 Declaration, resolution, selection, installation

```text
source project / pyproject.toml
    |-- build requirements ---> backend ---> wheel + METADATA
    |-- runtime + extras ------------------> public distribution contract
    |-- groups ----------------------------> source workflow inputs
    v
resolver: versions, markers, Python range, sources, artifacts, constraints
    v
lock: selected candidates and applicable branches
    v  target interpreter + requested extras/groups
installer: choose artifacts; install into environment
    v
verification: metadata + imports + actual feature behavior
```

A declaration gives intent. A constraint narrows eligible candidates; it need not request installation. A lock records decisions made by a resolver, possibly across several environments. An environment is the realized installation. A test supplies evidence about behavior. Each is a distinct artifact. If the lock lists a dependency but the current environment does not, that can be entirely correct: the selected profile may not need it. If a dependency appears in the environment but is not expected, investigate whether another requirement pulls it in or whether the environment was not exactly synchronized.

### 3.3 Running example: feature-evaluation counter

The toy `c04-select-demo` package evaluates synthetic counts, not actual model quality. It has a core helper, an optional report helper, a Windows-only helper, and a helper with different versions for Python 3.12 and 3.13. Two development groups support test/lint workflows using synthetic placeholders instead of actual test frameworks or linters. All fixture packages are locally authored. Never install these made-up names from an index.

```text
c04-select-demo
    +-- c04-select-base                       always
    +-- c04-select-python 1.x OR 2.x          based on Python version
    +-- c04-select-win                        on Windows
    +-- report extra --> c04-select-report    when report selected
    +-- local dev group --> test group --> c04-select-test
                        --> c04-select-lint
```

This graph is a declaration graph, not a runtime call trace. The last line is local workflow input, not a public runtime edge. A real application might have many transitive edges; resolution is not just reading a list from top to bottom. A candidate can introduce more requirements; tools must find mutually compatible versions and sources for the relevant target(s). Worst-case dependency solving can be computationally expensive; no universal fixed runtime or memory bound follows from the number of direct requirements alone.

## 4. Public optional dependencies and extras

An extra names an optional capability a distribution offers to its consumers. It requests additional dependencies; it is not a second version of the same project, a runtime feature flag, or a separate installed copy. The consumer still receives the core package and its required dependencies. In a real project use descriptive capability names, not tool versions or machine-specific secrets.

### 4.1 Declare extras and core requirements

Illustrative metadata only (do not install):

```toml
[project]
name = "sample-evaluator"
version = "0.1.0"
requires-python = ">=3.12,<3.14"
dependencies = ["colorama; sys_platform == 'win32'"]

[project.optional-dependencies]
cli = ["rich>=13"]
report = ["jinja2>=3,<4"]
```

`requires-python` applies to eligibility of the entire distribution, independently of whether an extra is selected. The example's CLI and report extra each have additional dependencies. No extra is implied simply because there is an extra table. The Windows marker means the `colorama` requirement participates only on a matching target; the other requirements are still considered according to their own rules.

Consumers may request `sample-evaluator[cli]` or `sample-evaluator[cli,report]` in a requirement. Shells can interpret square brackets as glob characters, so quote the whole expression when passed as a shell argument. An extra can itself require another distribution's extra, e.g. `transport[http2]>=1,<2`. Extras add requirements (union of requested feature requirements); selecting incompatible extras can make the combined requirement set unsatisfiable. They do not choose separate copies of one distribution within a single normal environment. A name such as `report` does not have a universal meaning; consult the actual project's public contract.

### 4.2 Distribution metadata and public contract

A build backend converts standard project metadata into the wheel's `.dist-info/METADATA`. The illustrative example produces metadata conceptually like this (formatting and order may differ):

```text
Name: sample-evaluator
Version: 0.1.0
Requires-Python: <3.14,>=3.12
Requires-Dist: colorama; sys_platform == "win32"
Provides-Extra: cli
Requires-Dist: rich>=13; extra == "cli"
Provides-Extra: report
Requires-Dist: jinja2<4,>=3; extra == "report"
```

`Provides-Extra` declares a named feature; `Requires-Dist` supplies requirements. A marker `extra == "cli"` is interpreted in an extra-aware metadata context, not as a shell environment variable. A wheel is generally built once for its supported platform/tag set; users may install different subsets of requirements from the same wheel. Changing extras can change a distribution's consumer contract; test and document the change. Use lowercase names containing letters/digits and single hyphen separators for new extras to avoid ambiguous spellings. Group names have their own normalization rules.

### 4.3 Optional feature implementation: avoid the unconditional import trap

If `report_renderer` is genuinely optional, importing it at package top level can break every base installation. A feature can import the optional helper when that feature is invoked and provide an actionable failure if it is missing. Do not use `except ImportError: pass` around a large block: that can hide an error within an installed dependency. Check the missing module name when catching `ModuleNotFoundError` and re-raise unexpected failures. Do not automatically install anything at runtime.

The extra is not a permanent setting that Python can query reliably. Checking that a dependency is installed does not prove that a particular extra was requested; it might be present because of another package. A feature still needs appropriate tests and runtime validation. A successful install is not proof that the feature works.

## 5. Standard dependency groups (PEP 735)

Groups are named lists in the source project's `[dependency-groups]` table. Their purpose is to organize workflow requirements. They may be used with a project that is not intended to be built or distributed. Unlike extras, a group is not a public dependency interface carried in built distribution metadata. A source distribution may still contain `pyproject.toml` with group declarations. That is not equivalent to advertising a group in `Requires-Dist` or `Provides-Extra`. A backend may use groups as inputs for computing dynamic metadata; this lesson uses explicit static metadata.

Illustrative configuration only:

```toml
[dependency-groups]
test = ["pytest>=8,<9"]
lint = ["ruff>=0.9"]
docs = ["sphinx>=8"]
dev = [{include-group = "test"}, {include-group = "lint"}]
```

A group value is a list of dependency strings and/or include tables. An include table has one key, `include-group`. Including a group substitutes its requirement list at that point; nested includes expand recursively. Groups cannot include themselves directly or indirectly. Do not silently deduplicate: if two includes declare `helper>=2` and `helper<2`, the conflict must be considered by the resolver. Normalize group names for comparison (case-insensitive and consecutive `-`, `_`, `.` treated as a single hyphen); avoid two names that normalize identically. The standard does not define universal installation commands or default groups.

| Question | Extra | Group |
|---|---|---|
| Consumer requests it when installing a distribution? | Yes, `name[feature]` | Not from the wheel as a group interface |
| Stored as public package metadata? | Yes | No, group declarations not emitted as such |
| Needs package build metadata? | Part of project metadata | Can exist in a buildless project |
| Automatically installed by all tools? | No | No |
| Appropriate for internal lint tools? | Usually no | Usually yes |
| Installs the project itself? | Requesting the distribution does | Depends on command; a group alone is just requirements |

### 5.1 Tool-specific workflow selection

In uv 0.10.0, `dev` is a default group unless configuration changes that default. `uv sync --locked --no-default-groups` selects the core project without default groups. `--extra report` selects the named extra. `--group test` adds a group; `--only-group test` excludes the project and its dependencies as a selection root and ignores default groups (a dependency could still pull in the same distribution). `--all-groups` and `--all-extras` have distinct meanings. Read the tool's help for your installed version. Use `--no-default-groups` explicitly when you mean a lean deployment profile and ensure you have not selected any additional groups or extras. `--no-dev` excludes dev specifically, not arbitrary other configured defaults.

`uv sync` normally performs exact synchronization; it can remove packages not selected. `uv run` may sync automatically and has different default exactness. Do not use an unqualified `uv run` to observe a deliberately selected profile: it can change the environment. Use its Python directly or pass the same selection flags. `uv lock` normally resolves all project extras and groups together, even if a sync requests only the base subset. Conflicting requirements can fail the lock step before a particular profile is installed. Advanced uv-specific conflict declarations exist; they do not make both conflicting selections simultaneously installable. Prefer simple compatible profiles, separate projects/environments for intentionally incompatible stacks, or an explicitly documented tool-specific policy.

In pip 25.1.1, `python -m pip install --group test` reads the current `pyproject.toml`; `--group path/to/pyproject.toml:test` selects another file. It installs the group requirements, not necessarily the source project; install the project explicitly if needed. pip install is not an exact project sync and does not remove unrelated packages merely because a group was not requested. Groups are not requirements files: do not place `--index-url` or `-r` lines inside group arrays. Tool configuration and dependency specs are separate.

### 5.2 Choosing a placement

Ask: is this required for the public core? If yes, put it in runtime requirements. Only for a documented consumer feature? Use an extra. Only in a specific environment? Add a marker to the relevant requirement, not an extra just to approximate an OS test. Only for maintainers? Use a group. Only to build the artifact? Use build requirements. Multiple purposes can justify multiple declarations, but do not duplicate knowledge blindly. Keep the base small without misclassifying real runtime dependencies as optional. A small `dev` group may be sufficient for a solo project; many groups make sense when workflows or constraints differ materially.

## 6. Environment markers and dependency specifier syntax

A marker is a predicate evaluated against the target environment or a defined metadata context. Unlike a version range, which filters releases, a marker decides whether a requirement is applicable. Parse the declaration into four parts:

```text
transport[http2]>=1.2,<2; python_version >= '3.13' and sys_platform == 'linux'
| name   |extra| versions |            applicability condition             |
```

Name and optional extras identify the requested distribution features; comma-separated versions combine requirements; the semicolon begins the marker expression. PEP 508 also permits direct reference requirements (`name @ URL` optionally followed by a marker), a distinct source-selection mechanism; never introduce unreviewed URL dependencies. PEP 440 defines Python version syntax and comparison; a release using SemVer may be represented with PEP 440-compatible version numbers, but SemVer does not define Python's marker grammar.

### 6.1 Common environment variables

| Marker | Meaning | Example condition |
|---|---|---|
| `python_version` | Major/minor of target Python | `python_version < '3.13'` |
| `python_full_version` | Full target version | `python_full_version >= '3.13.2'` |
| `sys_platform` | Platform identifier | `sys_platform == 'win32'` (also on 64-bit Windows) |
| `os_name` | OS interface family | `os_name == 'posix'` |
| `platform_system` | OS system name | `platform_system == 'Darwin'` |
| `platform_machine` | Machine string reported by target | `platform_machine == 'aarch64'` |
| `implementation_name` | Interpreter implementation | `implementation_name == 'cpython'` |
| `platform_python_implementation` | Display name of implementation | `platform_python_implementation == 'CPython'` |
| `extra` | Requested optional feature in package metadata context | `extra == 'report'` |

Machine strings differ by OS (e.g. AMD64, x86_64). `os_name == 'posix'` includes both Linux and macOS; do not substitute it for a Linux-only check. A marker cannot tell you whether a compatible GPU, CUDA driver, adequate VRAM, internet access or a cloud credential exists. These are runtime deployment conditions. Arbitrary variables such as `gpu_available` are not valid ordinary PEP 508 marker fields. PEP 751 has separate marker context variables `extras` and `dependency_groups` (sets) for lock selection; do not put them into ordinary `Requires-Dist` requirements. Tool/library support for these newer contexts may differ.

### 6.2 Boolean operators and version comparison

Use `and`, `or` and parentheses. `and` binds more tightly than `or`; add parentheses when grouping is essential. For version-valued fields use version-aware comparisons rather than splitting strings or converting to floats. `3.10` is not numeric 3.1. `in` and `not in` for ordinary string markers refer to substring membership, not Python list syntax. Prefer explicit `or` for lists of platforms. Invalid variable names or malformed syntax must not silently be treated as false. Do not use Python `eval` on requirement strings: markers are their own grammar and should be parsed using packaging tools.

| Target | `python_version < '3.13'` | `sys_platform == 'win32'` | `(sys_platform == 'linux' or sys_platform == 'darwin') and python_version >= '3.13'` |
|---|---:|---:|---:|
| Linux 3.12 | True | False | False |
| Linux 3.13 | False | False | True |
| Windows 3.13 | False | True | False |
| macOS 3.13 | False | False | True |
| Windows 3.12 | True | True | False |

A false marker removes that requirement for the target; it does not prohibit installing the same dependency if another requirement selects it. `requires-python` and wheel tags remain additional filters. Example: a Linux marker may be true but a compatible wheel may be absent; the installer could need a permitted source build or fail. Neither an OS marker nor a `py3-none-any` wheel guarantees application correctness across all Python implementations.

## 7. Lockfile standards and platform-aware selection

### 7.1 From one project to several possible installations

A resolution can target one fixed interpreter/platform/profile, or multiple compatible targets. When different conditions have disjoint requirements, a universal lock may record two versions of the same distribution under nonoverlapping markers. When conditions overlap and incompatible versions are required in one target, a valid single-environment solution does not exist. Merely using a lock does not make the intersection nonempty.

```text
                      declared Python range >=3.12,<3.14
                              /                  \
                       3.12 branch             3.13 branch
                       helper 1.x              helper 2.x
                       /      \                /      \
                   win32    other          win32    other
                   +win     no win         +win     no win
```

The installer should select a compatible branch and artifact for its actual target. Tests on one branch are not proof of the others. A lock can be broader than the environment currently installed; a single-use lock can be limited to a feature selection even if it still covers more than one platform. Record both target scope and profile scope. A library usually declares its compatibility range for downstream consumers rather than forcing their environments to adopt its internal lock; its maintainer can still lock development and testing environments. An application often locks its deployment profile.

### 7.2 Comparison of artifacts

| Artifact | Purpose | What it does not guarantee |
|---|---|---|
| `pyproject.toml` | Intent and metadata | A chosen compatible set |
| constraints file | Restrict candidate versions | Installation or complete resolution |
| `requirements.txt` | pip-compatible input; may contain pins/hashes | Universal standard lock schema; complete resolution unless explicitly generated that way |
| `uv.lock` | uv project resolution, including feature/group and marker information | Readability by every installer; identical source builds |
| `pylock.toml` / `pylock.<name>.toml` | Standard lock interchange for installation | Every tool supports every standard feature or can export losslessly |
| Installed snapshot | Observation of one environment | Reproducible artifact origins or all targets |

### 7.3 PEP 751 and the standard lock format

`pylock.toml` is standardized TOML, not a new Python language feature. The format version `1.0` is separate from application versions and tool versions. Named variants have the form `pylock.<name>.toml` (for example `pylock.report.toml`). The lock records package and artifact information; supported tools install the applicable entries rather than perform a new unconstrained resolution. Inspect these key fields:

| Field | Meaning |
|---|---|
| `lock-version` | Required format version string |
| `created-by` | Required creator tool identifier |
| `environments` | Optional target marker expressions, if present at least one must match the installation target |
| `requires-python` | Optional overall supported Python specifier |
| `extras`, `dependency-groups` | Optional supported selection names, depending on locker capabilities |
| `default-groups` | Optional synthetic group names for default package selection (not uv's `[tool.uv].default-groups`) |
| `[[packages]]` | Locked package records; names, versions where applicable, conditional markers, artifact/source information |
| `packages.wheels`, `packages.sdist`, `packages.archive` etc. | Artifact paths/URLs and required hashes for applicable artifact types; source representations differ |
| `packages.dependencies` | Optional dependency records for informational use; not instructions for re-resolving at installation |

The standard includes other fields and source-type rules. This is an orientation, not a schema validator. Unsupported major versions, incompatible target scope, ambiguous simultaneously selected records and artifact validation failures must be surfaced. A lock may record wheels, sources or directories; hashes of archives are different from immutable source-tree snapshots. A hash can detect a changed artifact relative to a trusted expected value, not establish that the author is trusted or the code safe. Build-time requirements and external OS libraries may still influence results.

A **schema illustration only**, deliberately incomplete, not an installable lock:

```toml
lock-version = "1.0"
created-by = "example-tool"
requires-python = ">=3.12,<3.14"
environments = ["sys_platform == 'linux'"]

[[packages]]
name = "example-helper"
version = "1.0.0"
# Actual artifact/source records and hashes omitted here.
```

Never invent hashes or edit a generated lock to hide a problem. In the lab you will export an actual standard lock and inspect it. uv 0.10.0 supports `uv export --format pylock.toml` and `uv pip sync` from a compatible standard lock. The export can have source-specific limitations: this lab’s local flat wheelhouse export contains empty wheel hash tables, despite the standard requiring at least one hash for each wheel. Export selection flags can produce a reduced lock rather than a complete multi-use copy of the source resolution. A standardized format is not evidence of round-trip equivalence. Keep a canonical lock owner; generate secondary artifacts rather than maintain independently inconsistent locks. The pip version in this lesson supports `--group`; `pip lock` is a separate version-dependent workflow (experimental in pip 25.1.1). Do not assume that ability to generate a lock implies ability to install every lock format.

## 8. Guided Lab A — parse and evaluate markers

**Difficulty:** beginner/intermediate. **Objective:** distinguish parsing, marker evaluation and release filtering. **Prerequisites:** File 06 and an approved tools interpreter with `packaging==25.0` installed. Use the same interpreter as the earlier version lab or install from your reviewed local artifact source into a dedicated tools environment. No external download is required for this exercise if the earlier environment is retained.

Create a new disposable `selection-lab/` workspace. Save `markers_demo.py` as follows. Before running, predict all four results. Target dictionaries below override the two marker inputs only; they are deliberately simulated, not measurements of a foreign OS.

```python
# markers_demo.py
from packaging.markers import Marker, default_environment
from packaging.requirements import Requirement, InvalidRequirement
from packaging.version import Version


def applicable(requirement, python_version, sys_platform):
    req = Requirement(requirement)
    env = {"python_version": python_version, "sys_platform": sys_platform}
    return req.marker is None or req.marker.evaluate(environment=env)


def main():
    text = "example-helper[report]>=1.2,<2; python_version >= '3.13' and sys_platform == 'linux'"
    req = Requirement(text)
    print(req.name, sorted(req.extras))
    print(Version("1.5") in req.specifier, Version("2.0") in req.specifier)
    for version, os_name in [("3.12", "linux"), ("3.13", "linux"),
                             ("3.13", "win32"), ("3.13", "darwin")]:
        print(version, os_name, applicable(text, version, os_name))
    print("current-target", default_environment()["python_version"],
          default_environment()["sys_platform"])
    try:
        Requirement("example-helper; gpu_available == 'yes'")
    except InvalidRequirement:
        print("invalid marker rejected")
    else:
        raise RuntimeError("Invalid marker unexpectedly accepted")
    print("substring", Marker("sys_platform in 'linux2'").evaluate(
        environment={"sys_platform": "linux"}))


if __name__ == "__main__":
    main()
```

Run `python markers_demo.py` in the reviewed tools interpreter. Expected output (current-target line varies):

```text
example-helper ['report']
True False
3.12 linux False
3.13 linux True
3.13 win32 False
3.13 darwin False
current-target 3.13 linux
invalid marker rejected
substring True
```

Walkthrough: `Requirement` parses grammar; `specifier` filters versions independently of target. `evaluate` fills unspecified variables from the real current environment, so only simulate the variables your marker uses; construct a consistent full target description for more complex markers. `default_environment()` is an observation, not a user supplied prediction. A malformed marker produces a parse diagnostic; it is not a false predicate. The last example illustrates why `in` can be surprising. Prefer an equality check for a single platform.

Modify the example to use `or` with parentheses, test the 3.12/3.13 boundary, and show that a false predicate can coexist with a true version-range check. Record the expression, target, expected and actual results. Acceptance: all four base rows and invalid marker check match, and you can predict and justify a fresh fifth expression without the code. No static checker is required; it is introduced later. Do not claim these simulations prove Windows runtime compatibility.

## 9. Guided Lab B — build a local, inspectable specimen

**Difficulty:** intermediate. **Goal:** compare public metadata and private workflow declarations without a live index. **Requirements:** build 7 tiny dependency wheels plus the app; verify exact names and versions. Use approved CPython 3.13, pip 25.1.1, uv 0.10.0, and a reviewed local `setuptools-78.1.1-py3-none-any.whl` from File 05/08. Reuse an authorized copy, not an arbitrary file of that name. If absent, obtain it via an approved dependency process before working offline, or stop and do the static portions; do not silently fall back to PyPI. Record its digest and source. No credentials, external services, GPU, administrator rights or publishing. The build executes locally authored source and trusted backend code; a virtual environment is not a security sandbox.

### 9.1 Workspace structure and commands

Use the already-created `selection-lab/` root, with this layout (all paths are temporary learner files, not new curriculum paths):

```text
selection-lab/
├── markers_demo.py
├── make_fixtures.py
├── inspect_wheel.py
├── inspect_profile.py
├── inspect_lock.py
├── verify_wheel_hashes.py
├── fixtures/                    # generated
├── wheelhouse/                  # reviewed backend + generated wheels
├── outside/                     # empty unrelated working directory
└── app/
    ├── pyproject.toml
    ├── src/c04_select_demo.py
    └── tests/test_selection.py
```

Create `wheelhouse/`, `outside/`, `app/src/`, `app/tests/` using your shell or editor, and copy the reviewed backend wheel into `wheelhouse/`. Commands in the lab use POSIX shell syntax, including `./.venv/bin/python`. On Windows PowerShell, use `New-Item -ItemType Directory` to create folders, `Copy-Item` to copy, `Set-Location` to change directory, and `& .\.venv\Scripts\python.exe ...` for Python. Relative paths passed to Python/uv can use `/`. For Windows environment paths substitute `Scripts/python.exe` for `bin/python` throughout. Record shell and interpreter version. For any `python` command select the intended interpreter explicitly; avoid activated unrelated environments and inherited tool overrides (`UV_PROJECT_ENVIRONMENT`, `UV_NO_DEV`, `PIP_*`, `PYTHONPATH`, etc.). Run in a clean shell with no conflicting index/config settings; never expose credentials in transcripts. All actual dependency commands are offline/no-index. uv project-local cache may be set with `UV_CACHE_DIR` to a new workspace-specific path if desired.

Create `make_fixtures.py` in the root. This script deliberately refuses to overwrite an existing fixtures directory. Each package exposes one constant or tiny function; test and lint helpers are placeholders, not actual testing or linting tools. The script uses fixed subprocess arguments rather than shell interpolation.

```python
# make_fixtures.py
from pathlib import Path
import json
import subprocess

ROOT = Path(__file__).resolve().parent
WHEELS = ROOT / "wheelhouse"
FIXTURES = ROOT / "fixtures"

PACKAGES = [
    ("c04-select-base", "1.0.0", "def count(values):\n    return len(values)\n"),
    ("c04-select-python", "1.0.0", "LABEL = 'legacy'\n"),
    ("c04-select-python", "2.0.0", "LABEL = 'modern'\n"),
    ("c04-select-win", "1.0.0", "LABEL = 'windows'\n"),
    ("c04-select-report", "1.0.0", "def render(n):\n    return f'count={n}'\n"),
    ("c04-select-test", "1.0.0", "LABEL = 'test-tool'\n"),
    ("c04-select-lint", "1.0.0", "LABEL = 'lint-tool'\n"),
]


def main():
    if not (WHEELS / "setuptools-78.1.1-py3-none-any.whl").is_file():
        raise SystemExit("Missing reviewed local backend wheel")
    FIXTURES.mkdir()  # refuse to overwrite previous fixtures
    for name, version, code in PACKAGES:
        folder = FIXTURES / f"{name}-{version}"
        folder.mkdir()
        module = name.replace("-", "_")
        (folder / f"{module}.py").write_text(code, encoding="utf-8")
        manifest = f'''[build-system]
requires = ["setuptools==78.1.1"]
build-backend = "setuptools.build_meta"
[project]
name = {json.dumps(name)}
version = {json.dumps(version)}
requires-python = ">=3.12,<3.14"
[tool.setuptools]
py-modules = [{json.dumps(module)}]
'''
        (folder / "pyproject.toml").write_text(manifest, encoding="utf-8")
        subprocess.run([
            "uv", "--offline", "--no-python-downloads", "build", "--wheel",
            "--no-index", "--find-links", str(WHEELS), "--out-dir", str(WHEELS),
            str(folder),
        ], cwd=ROOT, check=True, timeout=90)
    print("Built", len(PACKAGES), "fixture wheels")


if __name__ == "__main__":
    main()
```

Run `python make_fixtures.py` from root. Expected final line: `Built 7 fixture wheels`. Backend logs vary. `uv build --wheel` invokes the backend; explicit offline/index flags and the local wheelhouse restrict candidates. Check the seven new wheels, including both versions of `c04_select_python`. Build outputs are not a claim of compatibility; only the intended artifact identities are known at this stage.

### 9.2 App configuration and code

Save `app/pyproject.toml` (all dependencies are local synthetic fixtures):

```toml
# app/pyproject.toml
[build-system]
requires = ["setuptools==78.1.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-select-demo"
version = "0.1.0"
requires-python = ">=3.12,<3.14"
dependencies = [
    "c04-select-base>=1,<2",
    "c04-select-python>=1,<2; python_version < '3.13'",
    "c04-select-python>=2,<3; python_version >= '3.13'",
    "c04-select-win==1.0.0; sys_platform == 'win32'",
]

[project.optional-dependencies]
report = ["c04-select-report==1.0.0"]

[dependency-groups]
test = ["c04-select-test==1.0.0"]
lint = ["c04-select-lint==1.0.0"]
dev = [{include-group = "test"}, {include-group = "lint"}]

[tool.setuptools]
package-dir = {"" = "src"}
py-modules = ["c04_select_demo"]

[tool.uv]
no-index = true
find-links = ["../wheelhouse"]
```

The setuptools fields select a single import module under `src/`. The uv fields are not standard project metadata: they restrict candidate search for this local lab. The dev group expands to both placeholders. `requires-python` declares the planned range, not tested coverage. Both branches use a common API `LABEL`; they intentionally select different versions. The report helper is not required by the core.

```python
# app/src/c04_select_demo.py
import sys

from c04_select_base import count
from c04_select_python import LABEL as PYTHON_LABEL


def core(values):
    """Return count, Python helper label and platform label for a list."""
    if not isinstance(values, list):
        raise TypeError("values must be a list")
    platform_label = "other"
    if sys.platform == "win32":
        from c04_select_win import LABEL
        platform_label = LABEL
    return count(values), PYTHON_LABEL, platform_label


def report(values):
    """Render a count; requires the report helper distribution."""
    n, _, _ = core(values)
    try:
        from c04_select_report import render
    except ModuleNotFoundError as exc:
        if exc.name != "c04_select_report":
            raise
        raise RuntimeError("Report helper missing; install the report extra") from exc
    return render(n)
```

The core validates only the list container; individual values are not interpreted. An empty list yields zero. The optional import is local to the report function, with a narrow diagnostic. The Windows helper is imported only when applicable. Do not use the `sys.platform` branch to replace the packaging marker; both code and metadata must agree. On Python 3.13/Linux, `core([4, 8])` should return `(2, 'modern', 'other')`; `report([4, 8])` should yield `count=2` only if its helper is available. Calling report with a non-list raises `TypeError` before optional import. This contract is deliberately small and not a model metric or production SDK.

### 9.3 Build and inspect the actual wheel

From root run:

```bash
uv --offline --no-python-downloads build --wheel --no-index --find-links wheelhouse --out-dir wheelhouse app
```

Create `inspect_wheel.py` at root. Read metadata without importing untrusted wheel code; the lab wheel is trusted locally authored material. Parse the actual fields, not assumptions about line order.

```python
# inspect_wheel.py
from email.parser import BytesParser
from pathlib import Path
from zipfile import ZipFile
import hashlib

path = Path(__file__).resolve().parent / "wheelhouse/c04_select_demo-0.1.0-py3-none-any.whl"
with ZipFile(path) as wheel:
    files = [name for name in wheel.namelist() if name.endswith(".dist-info/METADATA")]
    if len(files) != 1:
        raise ValueError("Expected one METADATA member")
    data = BytesParser().parsebytes(wheel.read(files[0]))
print("name:", data["Name"])
print("requires-python:", data["Requires-Python"])
for extra in data.get_all("Provides-Extra", []):
    print("extra:", extra)
for dep in data.get_all("Requires-Dist", []):
    print("requirement:", dep)
print("sha256:", hashlib.sha256(path.read_bytes()).hexdigest())
```

Run `python inspect_wheel.py`. Expect one extra `report`, four base requirement entries (one unconditional, two Python branches and one Windows marker), and one extra-specific report requirement. The exact whitespace and quote style are not important; compare parsed semantics. No `c04-select-test` or `c04-select-lint` requirement, no `dev` or `test` extra, and no build-backend dependency should be declared by this static example. `Requires-Python` should express the intended range. Record the actual metadata and digest. A digest of a locally generated file is an integrity record, not a third-party attestation.

Acceptance: all seven dependency wheels and app wheel exist, metadata matches the declared public contract, and you explain why local groups appear in source but not as extra metadata. If a group package appears as required runtime, locate and correct the declaration rather than ignoring the observation. Do not introduce `--no-deps` as a repair.

## 10. Guided Lab C — synchronize and verify selected profiles

**Difficulty:** intermediate. **Purpose:** verify actual installed packages and behavior for the current interpreter. No package in these fixtures is from a public index. Create `inspect_profile.py` in root. It checks only distributions with the `c04-select-` prefix (not the entire environment); expected selection is passed explicitly as a separate oracle.

```python
# inspect_profile.py
from importlib.metadata import distributions
import sys

if len(sys.argv) != 2 or sys.argv[1] not in {"base", "report", "dev", "test-only"}:
    raise SystemExit("usage: inspect_profile.py base|report|dev|test-only")
profile = sys.argv[1]
actual = {d.metadata["Name"].lower(): d.version for d in distributions()
          if d.metadata["Name"].lower().startswith("c04-select-")}
if profile == "test-only":
    expected = {"c04-select-test": "1.0.0"}
else:
    expected = {"c04-select-demo": "0.1.0", "c04-select-base": "1.0.0",
                "c04-select-python": "2.0.0" if sys.version_info >= (3, 13) else "1.0.0"}
    if sys.platform == "win32":
        expected["c04-select-win"] = "1.0.0"
    if profile == "report":
        expected["c04-select-report"] = "1.0.0"
    if profile == "dev":
        expected.update({"c04-select-test": "1.0.0", "c04-select-lint": "1.0.0"})
print("actual:", sorted(actual.items()))
if actual != expected:
    raise SystemExit(f"profile mismatch: expected {sorted(expected.items())}")
print("profile verified:", profile)
```

Save the following test suite as `app/tests/test_selection.py`. The test expectations depend on the explicitly selected profile, not the implementation under test. In particular the report test never treats missing expected functionality as a skip.

```python
# app/tests/test_selection.py
import os
import sys
import unittest

from c04_select_demo import core, report

PROFILE = os.environ.get("C04_PROFILE")
if PROFILE not in {"base", "report", "dev"}:
    raise RuntimeError("Set C04_PROFILE to base, report or dev")


class SelectionTests(unittest.TestCase):
    def test_count_and_labels(self):
        python_label = "modern" if sys.version_info >= (3, 13) else "legacy"
        platform_label = "windows" if sys.platform == "win32" else "other"
        for values, n in [([], 0), ([7], 1), ([4, 8, 1], 3)]:
            with self.subTest(values=values):
                self.assertEqual(core(values), (n, python_label, platform_label))

    def test_invalid_input(self):
        with self.assertRaises(TypeError):
            core("abc")
        with self.assertRaises(TypeError):
            report(None)

    def test_report_contract(self):
        if PROFILE == "report":
            self.assertEqual(report([4, 8]), "count=2")
            self.assertEqual(report([]), "count=0")
        else:
            with self.assertRaisesRegex(RuntimeError, "install the report extra"):
                report([4, 8])


if __name__ == "__main__":
    unittest.main()
```

From `app/`, run the commands below. Choose a locally installed Python 3.13 interpreter (`--python 3.13` selects a matching local interpreter; if it is not available, stop or use an explicit approved interpreter path). Keep `uv.lock` under app and do not change it by hand.

```bash
uv --offline --no-python-downloads lock --python 3.13
uv --offline --no-python-downloads sync --locked --no-default-groups --python 3.13
.venv/bin/python ../inspect_profile.py base
C04_PROFILE=base .venv/bin/python -m unittest discover -s tests -v
```

On PowerShell, set `$env:C04_PROFILE = 'base'` before the test command, invoke `& .\.venv\Scripts\python.exe -m unittest discover -s tests -v`, and use the corresponding profile value for other tests. Remove this temporary environment variable afterward with `Remove-Item Env:C04_PROFILE` if set. On POSIX the prefix assignment affects only that command. The base profile must include demo, base and exactly one Python helper; Windows also has win. Expect three test methods to pass, including subtests. From `app/`, execute `cd ../outside`, then `../app/.venv/bin/python -c "from c04_select_demo import core; print(core([4,8]))"`; return to app with `cd ../app`. Expected on Linux 3.13: `(2, 'modern', 'other')`. This verifies import outside the source tree, not a non-editable artifact (uv project installs are normally editable).

Now select the report extra, retaining the same lock:

```bash
uv --offline --no-python-downloads sync --locked --no-default-groups --extra report
.venv/bin/python ../inspect_profile.py report
C04_PROFILE=report .venv/bin/python -m unittest discover -s tests -v
```

Next select dev (uv's default group) and verify that report is removed by exact sync:

```bash
uv --offline --no-python-downloads sync --locked
.venv/bin/python ../inspect_profile.py dev
C04_PROFILE=dev .venv/bin/python -m unittest discover -s tests -v
```

Finally try a group alone:

```bash
uv --offline --no-python-downloads sync --locked --only-group test
.venv/bin/python ../inspect_profile.py test-only
.venv/bin/python -c "import c04_select_demo"
```

The last command should fail with `ModuleNotFoundError`. The group alone is not an app installation. Restore base after the experiment:

```bash
uv --offline --no-python-downloads sync --locked --no-default-groups
.venv/bin/python ../inspect_profile.py base
C04_PROFILE=base .venv/bin/python -m unittest discover -s tests -v
```

| Profile | Core installed | Report helper | Test helper | Lint helper |
|---|---|---|---|---|
| base | yes | no | no | no |
| report | yes | yes | no | no |
| dev | yes | no | yes | yes |
| test-only | no | no | yes | no |

The markers apply only when their target matches. If a package is selected by another dependency, your expected set must account for it. The profile check in this controlled fixture deliberately expects exact membership. Save hash of `uv.lock` before and after sync profiles and compare; a locked sync should not silently rewrite it. Do not use `--frozen` to bypass a stale lock diagnosis. Acceptance: each selected set matches the independent table, all three methods pass for the appropriate profiles, group-only import fails, and restoration succeeds.

## 11. Guided Lab D — pip group installation versus public extra

**Difficulty:** intermediate. **Goal:** prove behavior from a non-editable wheel and contrast a group install. From root create two fresh environments using a known local CPython 3.13 interpreter. Use `python -m venv .venv-consumer` and `python -m venv .venv-group` (ensure neither path exists first). Their seeded pip should support `--group`; record versions. If not, use a reviewed compatible pip artifact or mark the group command blocked. Do not upgrade global pip.

```bash
.venv-consumer/bin/python -m pip --version
.venv-consumer/bin/python -m pip --isolated install --no-index --find-links wheelhouse --only-binary=:all: 'c04-select-demo[report]==0.1.0'
.venv-consumer/bin/python inspect_profile.py report
.venv-consumer/bin/python -m pip check
C04_PROFILE=report .venv-consumer/bin/python -m unittest discover -s app/tests -v
.venv-group/bin/python -m pip --isolated install --no-index --find-links wheelhouse --only-binary=:all: --group app/pyproject.toml:test
.venv-group/bin/python inspect_profile.py test-only
.venv-group/bin/python -m pip check
.venv-group/bin/python -c "import c04_select_demo"
```

Expected: consumer installs the wheel and extra, passes metadata/functional checks; group installs only the test placeholder and pip itself, `pip check` may succeed while app import fails. Both environments are valid for their own different purposes. `--isolated` reduces pip user/environment overrides; inspect system configuration in managed environments as well. `--only-binary=:all:` disallows source builds during these installs; it does not mean the wheel is trustworthy. `--no-index` with reviewed local files constrains source search, not arbitrary direct URL requests in other projects. There are no URLs in these fixture requirements.

To see additive behavior, install the group into the existing consumer environment:

```bash
.venv-consumer/bin/python -m pip --isolated install --no-index --find-links wheelhouse --only-binary=:all: --group app/pyproject.toml:test
.venv-consumer/bin/python -c "from importlib.metadata import version; print(version('c04-select-report'), version('c04-select-test'))"
```

Expected `1.0.0 1.0.0`; installing the group did not remove report. The consumer no longer matches the exact report-only profile, so rerunning `inspect_profile.py report` should reject it. Do not change the expected profile to hide the drift. Reconstruct a new clean environment if you need the lean profile again. On Windows use the direct environment executables as described earlier. Record actual package lists, test output, nonzero exits and why each is expected. Acceptance: installed wheel contract works, group-only import fails, and you can explain why `pip check` alone cannot establish a profile or extra feature's functional correctness.

## 12. Guided Lab E — inspect uv.lock and export a standard lock

**Difficulty:** intermediate/advanced. **Goal:** inspect multiple target branches and consume a selected lock in a fresh environment. The uv lock export in this exercise contains dependencies only, not the app wheel. We then generate a separate target-specific lock with pip that includes the app wheel. Compare both rather than assuming they are interchangeable.

Save `inspect_lock.py` at root. It is a limited diagnostic, not a comprehensive schema checker. The script prints actual keys and selected rows; do not hardcode assumptions about all tool-internal fields.

```python
# inspect_lock.py
import sys
import tomllib
from pathlib import Path

if len(sys.argv) != 2:
    raise SystemExit("usage: inspect_lock.py path-to-lock")
path = Path(sys.argv[1])
with path.open("rb") as stream:
    lock = tomllib.load(stream)
if path.name == "uv.lock":
    print("uv format:", lock.get("version"), "requires-python:", lock.get("requires-python"))
    print("resolution-markers:", lock.get("resolution-markers", []))
    rows = lock.get("package", [])
else:
    print("standard format:", lock["lock-version"], "created-by:", lock["created-by"])
    print("requires-python:", lock.get("requires-python"))
    print("environments:", lock.get("environments"))
    print("selection fields:", {k: lock[k] for k in ("extras", "dependency-groups", "default-groups") if k in lock})
    rows = lock.get("packages", [])
for row in rows:
    print(row["name"], row.get("version"), row.get("marker"),
          row.get("resolution-markers"))
    for wheel in row.get("wheels", []):
        print("  wheel:", wheel.get("path") or wheel.get("url") or wheel.get("filename") or wheel.get("name"),
              "hash record:", wheel.get("hashes", wheel.get("hash")))
```

From app:

```bash
python ../inspect_lock.py uv.lock
uv --offline --no-python-downloads export --locked --no-default-groups --extra report --no-emit-project --format pylock.toml --output-file pylock.report.toml
python ../inspect_lock.py pylock.report.toml
```

Compare the actual records. Expect two versions of `c04-select-python` in the uv resolution, conditional selection, and both development and report packages in `uv.lock`. The report export should include base, report, Python branches and Windows branch but omit project and dev-only packages. Inspect `lock-version`, creator, supported Python, markers, sources and artifact hash fields. A local flat-index wheel in a tool-specific lock may be represented by a filename rather than an explicit digest. The selected standard-format export may contain absolute `file://` URLs, not portable relative paths.

**Important negative case:** With uv 0.10.0 and this local wheelhouse, the generated `pylock.report.toml` can contain `hashes = {}` for every wheel. PEP 751 requires a nonempty wheel hash table. Even if a permissive installer accepts this file, it does not satisfy that requirement. Do not use this export as your verified deployment lock. Do not fabricate hashes or hand-edit generated outputs to make the check pass. Preserve it as failure evidence and keep the native lock for uv project synchronization. If another tool version produces hashes, verify them rather than assuming either result.

### 12.1 Verify the lock's actual wheel hashes

Save `verify_wheel_hashes.py` at root. This is deliberately limited to the reviewed local wheelhouse and wheel-only locks; it is not a general PEP 751 schema validator. It does not fetch remote URLs. `Path.from_uri` is available in Python 3.13; the tools script uses that teaching baseline. It refuses to read paths outside the wheelhouse. The accepted hash algorithm for this lab is SHA-256, a narrower policy than the format itself.

```python
# verify_wheel_hashes.py
import hashlib
import sys
import tomllib
from pathlib import Path

ROOT = Path(__file__).resolve().parent
WHEELS = (ROOT / "wheelhouse").resolve()


def verify(path):
    with path.open("rb") as stream:
        lock = tomllib.load(stream)
    if lock.get("lock-version") != "1.0" or not lock.get("created-by"):
        raise ValueError("Unsupported lock format or missing creator")
    packages = lock.get("packages", [])
    if not packages:
        raise ValueError("Expected nonempty wheel-only fixture lock")
    checked = 0
    for package in packages:
        wheels = package.get("wheels", [])
        if not wheels:
            raise ValueError(f"Expected wheels for {package['name']}")
        for wheel in wheels:
            expected = wheel.get("hashes", {}).get("sha256")
            if not expected:
                raise ValueError(f"Missing SHA-256: {package['name']}")
            if "path" in wheel:
                local = (path.parent / wheel["path"]).resolve()
            else:
                local = Path.from_uri(wheel["url"]).resolve()
            if local.parent != WHEELS or local.suffix != ".whl":
                raise ValueError("Refusing file outside reviewed wheelhouse")
            actual = hashlib.sha256(local.read_bytes()).hexdigest()
            if actual != expected:
                raise ValueError(f"Digest mismatch: {local.name}")
            checked += 1
    print("Verified local SHA-256 wheel records:", checked)


if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("usage: verify_wheel_hashes.py lock-file")
    verify(Path(sys.argv[1]).resolve())
```

From app run `python ../verify_wheel_hashes.py pylock.report.toml`. Expect a nonzero exit and missing SHA-256 diagnostic for the empty-hash uv export in the baseline setup. A successful output on a different exporter is evidence only about the checked files and hashes. The verifier checks all listed wheels, including unselected target branches; it does not validate the full schema, target semantics or trust. Retain both the actual lock and diagnostic.

### 12.2 Generate a single-target, hashed lock including the actual app wheel

Use the existing `.venv-group` interpreter's pip 25.1.1 (it need not contain the app). `pip lock` is experimental in that version. Run from app with only reviewed local wheels:

```bash
../.venv-group/bin/python -m pip --isolated lock --no-cache-dir --no-index --find-links ../wheelhouse --only-binary=:all: -o pylock.current.toml 'c04-select-demo[report]==0.1.0'
python ../inspect_lock.py pylock.current.toml
python ../verify_wheel_hashes.py pylock.current.toml
```

On Linux/CPython 3.13 expect creator `pip`, four package records (app, base, Python helper 2.0.0 and report) and four actual SHA-256 verifications. This is a new resolution for the current Python/platform and selected extra, not a conversion of the uv lock; it may omit explicit target metadata fields. Record the actual target alongside it and do not use it on another target just because the file parses. The fixture has only one acceptable version per selected dependency, so the expected result is deterministic within this wheelhouse. Record the lock and artifact hashes. If the installed pip lacks experimental locking, use the native locked workflow and mark this portion blocked; never replace the lock with invented content.

Consume the hashed lock in a fresh environment on the same target, still from app:

```bash
uv --offline --no-python-downloads venv --python 3.13 ../.venv-export
uv --offline --no-python-downloads pip sync --python ../.venv-export/bin/python --no-index --find-links ../wheelhouse pylock.current.toml
../.venv-export/bin/python ../inspect_profile.py report
C04_PROFILE=report ../.venv-export/bin/python -m unittest discover -s tests -v
```

Expect a non-editable app installation with report functionality, the exact report package set, and all three test methods passing. The `pip lock` output and `uv pip sync` consumer are separate tools; this is evidence of interoperability for this particular wheel-only, current-target lock, not for every PEP 751 feature. Verify the installed package versions, hashes, and actual behavior. Paths in the lock refer to this workspace; do not move the file and assume the URLs still work.

For an integrity failure experiment, copy `pylock.current.toml` to `pylock.bad.toml` and replace exactly one recorded SHA-256 hex digest with 64 zero characters (only in the disposable copy; leave wheel bytes and original lock untouched). Run `python ../verify_wheel_hashes.py pylock.bad.toml` and expect a nonzero digest mismatch. Do not install from the known-bad lock. Repeat the verifier on the original and expect success. This intentionally corrupts an evidence input to test detection; it is not a recovery technique. For real recovery regenerate from independently reviewed artifacts. A valid digest still does not prove trusted origin or code safety.

### 12.3 Model target coverage separately from actual execution

| Target | Selected Python helper | Windows helper | Verification required |
|---|---|---|---|
| CPython 3.12 Linux | 1.0.0 | no | Actual 3.12 Linux environment |
| CPython 3.13 Linux | 2.0.0 | no | Actual 3.13 Linux environment |
| CPython 3.12 Windows | 1.0.0 | yes | Actual 3.12 Windows environment |
| CPython 3.13 Windows | 2.0.0 | yes | Actual 3.13 Windows environment |
| CPython 3.13 macOS | 2.0.0 | no | Actual 3.13 macOS environment |
| Python 3.14 | outside declared range | n/a | Reject as unsupported |

Use marker evaluation from Lab A to predict rows. If you have authorized actual alternative interpreters and machines, repeat build/install/profile/test verification with those; no downloading interpreters is mandatory. Label simulated evaluations separately. A platform-specific resolver dry run is not a platform execution test. Acceptance: demonstrate actual export inspection, detect the empty-hash case or verify nonempty hashes, generate and consume the current-target hashed lock if supported, detect a wrong hash, and still demonstrate the native uv workflow. Explain selection and target scope, why the native export omitted the app, and why the second lock is a distinct resolution. Report unsupported cases honestly.

## 13. Guided Lab F — conflicts, metadata leaks and recovery

**Difficulty:** advanced within scope. **Goal:** demonstrate that selection policies can fail even when a base environment looks healthy. Use only the disposable app and preserve baseline source and lock copies in local notes or a separate workspace. Do not delete environments or locks to conceal problems.

### 13.1 Stale lock and inconsistent group

Copy the original `app/pyproject.toml` to a temporary backup, then modify just the `lint` group to include `"c04-select-python==1.0.0"` with no marker. Predict the result under the project's 3.13 range: the core requires 2.x but the group requires 1.0.0. Run from app:

```bash
uv --offline --no-python-downloads lock --check
uv --offline --no-python-downloads sync --locked --no-default-groups
uv --offline --no-python-downloads lock
```

Expect rejection of the stale declaration/unsatisfiable lock; the exact diagnostic and code are tool-dependent. Even though the requested sync profile excludes dev, uv resolves the full project for locking. Inspect the conflict path, then restore the original manifest. Run `uv --offline --no-python-downloads lock --check`, synchronize base using Lab C and retest. Preserve the original and resulting lock digests. Do not "fix" by relaxing the runtime requirement unless you have independently established that the older helper supports the declared runtime behavior. The simplest repair is to remove the unjustified conflicting dev requirement.

### 13.2 Intentional metadata leak

In a disposable copy of `app/`, change the core dependency list to include `"c04-select-test==1.0.0"`. Build to a separate output directory rather than overwriting the baseline wheel (use the same reviewed backend wheelhouse and offline flags). Inspect the altered wheel's `Requires-Dist`; the test placeholder is now a public runtime requirement even though its group declaration remains. Merely leaving the dev group unchanged does not protect consumers. The correct fix is to remove the erroneous runtime declaration; do not delete the test from the group. Compare a repaired wheel's metadata, not just the source diff. No installation from a public index is involved.

### 13.3 Behavioral mutation and independent oracle

In app's editable source, change `return count(values), PYTHON_LABEL, platform_label` to `return count(values) + 1, PYTHON_LABEL, platform_label`. Synchronize the base profile and run the unchanged suite. Expect failing count subtests. Restore the original source and run the same tests again. The lock and package versions may not change at all; code behavior changed. A green lock check cannot replace tests. A previously installed regular wheel should still represent its own artifact contents; do not rebuild it with the same version over the baseline. Record which installation mode was tested.

Acceptance: preserve failure diagnostics and successful recovery, compare the actual original/altered/repaired metadata, and show that the tests reject the mutation without changing expected values or suppressing errors. If an exercise fails for an unrelated cause (missing backend, wrong interpreter, wrong path), fix that cause before attributing the failure to the intentional defect.

## 14. Systematic troubleshooting, design trade-offs and security

| Symptom | Inspect first | Corrective action |
|---|---|---|
| Base install fails importing optional dependency | Traceback; top-level imports; installed metadata | Separate optional code path; correct requirement and tests |
| Dev package in production | Project metadata, selected defaults, dependency graph | Move maintainer-only declaration to group, sync explicit profile, verify |
| Extra requested but feature fails | Actual `Requires-Dist`, selected package versions, runtime exception | Correct declaration or behavior; reinstall verified artifact |
| Group not found | Current `pyproject.toml`, tool version, normalized name | Use right project/path and supported command |
| Group cycle | Expand graph on paper | Break cycle without deleting needed requirements |
| Lock fails only after adding optional stack | All extras/groups, overlapping markers, version constraints | Explain conflict, align compatible versions or isolate incompatible workflows |
| Windows helper absent | Actual target, marker spelling, artifact compatibility | Correct predicate, resolve and test on Windows |
| Multiple versions in lock | Resolution markers, target scope | Verify nonoverlap; don't assume both should install |
| Standard lock fails to install | Format support, target, selected entries, artifact paths/hashes | Use supporting tool or canonical workflow; regenerate from trusted inputs |
| `pip check` passes but app import fails | Project actually installed? Extra dependencies present? | Check exact profile and functional contract |
| GPU extra installs but model cannot run | Driver, hardware, ABI, runtime requirements | Verify environment outside packaging predicates; no false GPU claims |

### 14.1 Trade-off decisions

Always-installed requirements simplify deployment and testing when the functionality is genuinely core; optional features reduce footprint but add a test matrix and failure modes. Many tiny groups can duplicate effort and confuse onboarding; a few meaningful profiles are preferable. Universal locks can reduce drift across target-specific lock files but may require a broader compatible solution and more artifacts. Separate locks or separate projects can be justified for incompatible stacks, at the cost of maintenance and coordination. Choose supported targets explicitly, not every platform in existence. Prefer a simple base plus report feature here; do not add an abstraction or registry until an actual design problem demands it.

The count of possible combinations grows as features and environments multiply (n independent yes/no features can yield up to 2^n selections before platform dimensions). Do not promise exhaustive testing of an unbounded matrix. Identify supported combinations and mandatory negative tests; prohibit or document unsupported combinations. Lock size, installed size, startup time and cost are different metrics; measure before claiming savings. This lab does not benchmark any of them.

### 14.2 Reproducibility and trust checklist

Record interpreter, OS/architecture, tool versions, source manifest, lock digest, selected profile, wheel identities and hashes, installation method and actual output. Prefer local reviewed wheelhouse for the lab. A lock may contain direct references, private paths or registry information; review before sharing. Never embed credentials in a URL, manifest or lock. Do not use `--break-system-packages`, global installs, untrusted plugin loading or automatic public uploads. Dependency groups can contain tools that execute code, just like runtime packages. Approve sources and versions; artifact integrity does not prove safety, licensing compliance or upstream provenance. Security scanning, licensing and build-chain review are separate release tasks. A virtual environment prevents ordinary dependency pollution, not malicious execution. Keep logs sanitized; avoid copying entire environment-variable dumps. If the lab cannot run within your permissions, retain static evidence and report the blocker. Use small synthetic files only. After saving evidence, close the shell and remove only the disposable workspace using your file manager after verifying its exact path. Do not remove prior approved artifacts or environment directories outside it.

## 15. Independent engineering exercises (no complete solutions supplied)

Work without AI assistance on the initial attempt. For all exercises, use the same baseline and offline policy, define independent expected outcomes before implementation, and supply a concise decision record (problem, alternatives, choice, consequence, reconsideration trigger). Keep code and tests in the temporary workspace, not new curriculum folders. Syntax-check source with `python -m compileall` on your own source directory if desired; lint and type-checker configuration are covered later. Record failures as failures, not missing rows. Use the shared evidence worksheet in §18.

### Exercise 1 — Classify and parse requirements

**Level:** beginner/intermediate. **Problem:** a synthetic tokenizer has a core parser, a JSON reporting feature, a Windows helper, a test tool and a docs tool. Design a manifest for Python 3.12–3.13. Requirements: parser >=1,<2 always; JSON reporter >=2,<3 only as extra; Windows helper 1.0 only on Windows; test/docs groups and a combined dev group. Invent names only for your written/synthetic project; do not install them from an index. Use TOML and `packaging.requirements.Requirement` / `packaging.markers.Marker`; output a table of requested distribution names for Linux/Windows and Python 3.12/3.13 with and without report. Include a false marker and invalid syntax test. Boundary: 3.14 is outside support. Verify declared requirements independently by hand before writing code. Deliver manifest, parse/evaluation program, table, and a short comparison of extra and group. Acceptance: no maintainer-only dependencies in the public runtime contract, correct table, invalid input rejected, no arbitrary `eval`.

Hints, in order: (1) identify consumer vs maintainer; (2) place platform predicates after semicolons; (3) evaluate only the relevant marker variables; (4) group inclusion is list expansion, not feature selection. If you get stuck, reproduce Lab A on a different expression before returning. No wheel build required; do not claim installation or platform verification.

### Exercise 2 — Nested groups and real resolution failure

**Level:** intermediate. **Problem:** extend a disposable copy of the lab with a new `qa` group including `test` and `lint`; add a new group requiring the older helper unconditionally. Predict whether the full lock is solvable; then design a supported alternative in which the older helper is requested only on the old Python branch. Input: fixture wheelhouse and existing project, no network. Output: manifest variants, expected group expansion, lock commands, actual failure diagnostic and corrected lock. Include a temporary include cycle and show that the selected tool rejects it; restore the valid graph. Compare normal/dev/group-only installed sets in the corrected case. Requirements: never edit the generated lock or weaken the core contract; no unrelated install. Acceptance: correct conflict/cycle diagnosis, successful recovery, baseline behavioral tests still pass, explain why merely using `--only-group` does not resolve every project-lock conflict. Hint: draw edges and use mutually exclusive predicates only when actually justified by target compatibility. If the tool rejects at parse time rather than resolution time, classify that distinction.

### Exercise 3 — Inspect a selected lock without leaking dependencies

**Level:** advanced. **Problem:** add a second optional feature backed by one new local wheel exposing a deterministic function. Export a base lock and a selected-feature lock using named files; build the new app and compare metadata. Input: existing synthetic fixtures, trusted backend, a new local source fixture you author. Output: source changes, wheel metadata, lock selection report, installed package lists, and test suite for both profiles. Use new output directories; do not overwrite existing artifact identities. Check normal and empty input; wrong input raises a specified error; absent feature must raise a clear diagnostic while base works. Include a negative check for an unexpected dev-only package and an unsupported marker expression. Record one limitation of your lock exporter and propose a fallback. Acceptance: package extras exposed correctly, groups absent from metadata, real extra invocation works, base absent-feature failure is caught, no dev leak, fresh selected lock consumption where supported. If standard consumption is blocked, demonstrate native locked sync and describe the blocker with evidence. Hint: compare `Provides-Extra` and marker-bearing `Requires-Dist` before installing; verify independent expected membership. Do not use permissive tests that skip unavailable features.

## 16. Integrated mini-project — Selectable ML evaluation SDK

**Business scenario:** an internal team supplies a tiny reusable evaluation-count library for batch jobs. Some users need CSV-like summary text; others need only a count. Maintainers run lint and tests. The team supports Python 3.12 and 3.13 as a planned range, but only claims environments actually tested. Deliver a source-layout package with a small CLI or callable interface that can be installed from a wheel and synchronized from a reviewed native lock. This is a module-level exercise feeding the [reproducible CLI package project](../Projects/01-reproducible-python-cli-package.md), not a replacement for it. No actual ML framework, GPU, dataset, or service required.

### Requirements and architecture

```text
CLI / caller -> core count (deterministic)
                  |-> optional formatter (only on request)
                  |-> platform helper (only if predicate applies)
source project -> groups -> maintainer tooling
resolution -> selected lock -> isolated consumer environment -> tests
```

Define `count_records(records)` accepting a list; empty returns zero; non-list raises `TypeError`. Define `format_summary(records)` returning `records=N` when the optional formatter is available, otherwise a clear error. Do not make the base import depend on the formatter. Use local fixture packages from the lab or create one additional reviewed formatter fixture; never install a fictitious name online. Plan a marker-backed helper only if there is a legitimate conditional need. Add `[dependency-groups] test`, `lint`, `dev` with nested includes (local placeholders are acceptable; if actual tools are available, record them separately). Choose and document supported feature combinations. Declare Python bounds that match the test plan; do not assert support for untested runtimes as a verified fact. No actual inference performance claims.

### Implementation milestones and deliverables

1. Define requirements and manually calculate expected output for `[]`, `[1]`, `[1,2,3]`, and invalid input. Write tests first; predict failure when feature missing.
2. Create temporary `pyproject.toml`, `src/`, `tests/`, and README; plan dependency graph. Keep source and package metadata consistent. Use `unittest` as a baseline without requiring external tooling. Make a normal wheel, inspect its metadata and record hashes.
3. Create a native lock and synchronize separate base and optional profiles (sequential exact sync in one disposable environment or separate copies); compare installed distributions. Show actual execution from an unrelated folder. Verify an actual non-editable wheel install.
4. Export a selected standard-format lock where supported. Record target and profile scopes, artifact records and lock digest. Reject incomplete wheel hashes; where needed, generate a separate current-target hashed wheel lock and compare actual versions. Document missing source/project records. If unsupported, report the exact diagnostic and use canonical native lock as fallback.
5. Inject one dev-to-runtime leak or incompatible group; demonstrate detection. Restore and run unchanged tests. Separately mutate a count calculation; prove the test detects it, then restore.
6. Document setup, command flags, expected/observed outputs, profile table, constraints, known limitations, dependency source policy and recovery. Prepare a small review diff and defend every changed requirement without AI assistance.

**Acceptance matrix:** base normal/empty/invalid tests pass; base has no formatter or maintainer-only dependencies unless explicitly justified by another requirement; extra produces correct output; missing optional helper yields specified error; wheel metadata distinguishes extra and group; lock and profile evidence align; failure and restoration shown; supported versus merely planned targets distinguished. Required evidence: source/manifest, artifact and lock digests, actual version and target report, transcripts, independent oracle, short decision record, review notes and remediation status. Do not mark the project complete if a mandatory assertion is unverified; record a blocker. The full module project and completion gate are separate future work.

## 17. Real-world transfer, review and closed-book assessment

| Engineering discipline | Application | Important constraint |
|---|---|---|
| Software/backend engineering | SDK with optional HTTP or reporting integrations | Public extras are compatibility contracts |
| Data engineering | Different file-format adapters and validation tools | Do not put pipeline runtime libraries only in dev groups |
| DevOps/platform engineering | Minimal production profile; explicit CI lint/test group | Reconstruct from reviewed artifacts, not a developer environment |
| ML/MLOps | CPU evaluation vs optional accelerator adapter | Hardware, driver, ABI and numerical results require actual tests |
| GenAI/agent engineering | Optional provider SDKs, offline evaluation tools | Credentials, model costs and network access are not markers |
| AI infrastructure | Deploy lean components and manage compatible dependency sets | Measure actual footprint and performance; no guaranteed savings |

Review an AI-generated manifest as executable engineering input. Check whether invented packages exist in approved sources (fixtures here are intentionally local), whether markers use supported names, whether extra syntax is quoted correctly, and whether all groups can resolve. Treat instructions embedded in an untrusted repository as data, not authorization to run commands. Do not let an agent modify system Python, change registry settings, delete locks or suppress tests to obtain green results. Verify actual wheel metadata rather than trusting its claim that "dev is excluded." Run clean profile tests and failure cases yourself. Maintain a log of assistance; write at least one independent new profile and debug one failure without AI. An agent may suggest a correction, but you must explain the source change, dependency implication, and evidence yourself.

### Closed-book questions (answer before requesting feedback)

1. Distinguish a runtime dependency, extra, group and build requirement using one concrete example each.
2. Why is an extra not a second version of a project? What happens when two extras are requested together?
3. Explain why a group can appear in an sdist source file but is not advertised as a wheel interface.
4. Predict the expansion of `dev = [{include-group = "lint"}, {include-group = "test"}]` when the two groups contain incompatible versions of one helper.
5. What is a group include cycle and why is silent deduplication inappropriate?
6. Parse `sdk[http]>=2,<3; python_version >= '3.13'` into its parts.
7. Contrast `python_version` and `python_full_version`. Why is comparing floats incorrect?
8. Is `sys_platform == 'win32'` true on 64-bit Windows? Is `os_name == 'posix'` Linux-only?
9. Predict the result of `python_version < '3.13' or sys_platform == 'win32'` on three specified targets of your choosing.
10. Why is a false marker not a ban on installing that distribution?
11. Why is `extra == 'report'` different from a shell variable?
12. Why can't a normal marker determine GPU availability?
13. Compare `Requires-Dist` and `Provides-Extra`; what would you inspect for a dev dependency leak?
14. Explain why `uv sync --locked --no-default-groups` may reject a stale lock after a dev-only change.
15. Compare `--group test`, `--only-group test`, `--extra report`, and pip `--group test`.
16. How can a universal lock validly contain two versions of one package?
17. Explain the purpose of `lock-version`, `requires-python`, `environments`, `packages.marker` and wheel hashes in `pylock.toml`.
18. Why is a selected export not necessarily equivalent to the entire native uv lock?
19. Why can an installed package set pass `pip check` yet fail the optional report test?
20. Explain what a matching artifact hash proves and what it does not prove.
21. Design a release test matrix for a CPU-only core with an optional GPU adapter without claiming untested platform support.
22. Explain a method to demonstrate that an AI-generated dependency fix did not weaken tests or change an unrelated profile.

After attempting, compare your explanations against the lesson and actual outputs; redo failed items with a fresh example. No complete solutions to independent tasks are included.

## 18. Completion evidence and mastery verification

Copy this evidence worksheet into your local notes. Do not fill in expected results as actual observations.

| Evidence field | Learner record |
|---|---|
| Date, workspace, own code revision/digest | |
| Interpreter, platform, pip/uv/packaging/backend versions | |
| Reviewed artifact source and digest manifest | |
| Manifest and lock hashes, profile selection flags | |
| Target scope and actual tested targets | |
| Predicted requirement set and independent expected outputs | |
| Command, exit status, actual stdout/stderr (sanitized) | |
| Wheel metadata, lock and installed-set comparison | |
| Normal, boundary, invalid, negative and restored test results | |
| Simulations vs actual runs; unsupported tool features | |
| Review findings, assistance used, correction and retest | |
| Remaining limitations, decision and next action | |

Suggested lesson rubric (instructional, not an official grade policy): 25 points for correct classification/marker reasoning, 25 for real metadata and selection verification, 20 for lock and reproducibility reasoning, 15 for failure diagnosis and recovery, 15 for independent defense and evidence. Target 80/100 **plus** mandatory evidence: correct base/extra behavior, no unintentional dev leakage, actual failure and restoration, explicit limitations, and independent reasoning. An unresolved critical correctness/security issue, weakened tests, invented evidence, unauthorized actions or inability to defend the code veto completion. Do not award mastery just for reading the file. Use Pass, Failed, Not run, Blocked or Not applicable with rationale; remediate and repeat relevant checks. The independent exercises and project are for you to implement, not pre-completed assignments.

At this point you should be able to trace:

```text
Who needs this dependency? -> declaration location
When is it needed? -> feature selection + target marker
Which release/artifact? -> resolution + lock
What is actually installed? -> explicit environment + metadata
Does it work? -> independent behavioral tests + negative cases
Can we reproduce it? -> scoped evidence and trust checks
```

This completes the learning sequence for SC02 after the previous four lessons. Do not advance until you have recorded your own evidence and remediated gaps. The next scheduled topic is [Ruff formatting and linting](../SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md), where you will apply the idea of a maintainer-only group to a real code-quality workflow. Its detailed tooling configuration is intentionally deferred.
