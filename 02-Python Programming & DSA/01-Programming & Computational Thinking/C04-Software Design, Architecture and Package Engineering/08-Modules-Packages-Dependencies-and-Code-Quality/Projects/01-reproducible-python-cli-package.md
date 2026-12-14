# Project 01 — Reproducible Python CLI Package

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Position:** Category 14/77 · Module 14/19  
**Project type:** Integrated local engineering project · guided setup, independent implementation and verification  
**Suggested effort:** 10–14 focused hours over several sessions; a planning estimate, not a mastery criterion.  
**Status:** Project specification. You have not implemented or passed the project merely by reading it.

## 1. Project overview and problem statement

Imagine you wrote a Python script that doubles a count of evaluation items. Your teammate needs to use the same utility in a different directory, on another supported Python installation, and later inside a larger workflow. You send the source file. It works in your terminal, but the teammate cannot import it, finds a different interpreter, and has no documented way to know whether their result is correct. A future developer changes the code, and a misleading passing test hides the defect.

Your task is to turn a C02-style command-line script into **`c04-demo`**, a small reusable, installable, documented and testable package. The arithmetic is intentionally simple: for a nonnegative integer `n`, compute `2 * n`. In an ML evaluation planning context, this represents two evaluation passes per item, not a prediction of actual token usage, GPU time or monetary cost. No model, network service or dataset is required.

The hard part is the engineering handoff: a trustworthy contract, module boundaries, environment isolation, dependency declarations, a reviewed lock, consistent analysis policy, safe startup, a reliable installed command, useful documentation and a reviewable Git history.

The project is not a new CSV lesson. Reuse the input-validation, command-line and structured-data skills from C02. If you previously wrote a CSV-based CLI, identify its computation and I/O boundaries, then implement this small count contract in a separate local workspace. Do not modify that original project. The same layout and verification reasoning later apply to the expense ledger, log investigation and validation library stage projects.

**Scope:** Local package engineering and developer handoff. No publishing to PyPI or TestPyPI, hosted CI, remote repository, cloud infrastructure, plugin discovery, custom framework, complex design pattern, database or paid API. Module 09 owns deeper test engineering; Module 16 owns design patterns and API architecture; Module 22 owns full distribution and release engineering; Module 23 owns advanced review and history investigation.

## 2. Outcomes and prerequisites

By the end, you should be able to demonstrate these competencies without copying the earlier sample project:

| ID | Competency | Evidence |
|---|---|---|
| LO1 | Explain project directory, distribution, import package and command names | Diagram and actual installed metadata |
| LO2 | Establish and preserve an observable CLI contract | Baseline and final independent acceptance cases |
| LO3 | Separate pure computation from parsing and output | Import-safe modules, dependency graph, tests |
| LO4 | Declare Python, build, runtime and development dependencies | Reviewed `pyproject.toml` and resolved lock |
| LO5 | Select an interpreter, install and reconstruct an environment | Two distinct environments and recorded identities |
| LO6 | Configure and operate Ruff and mypy | Actual version, scope, success and negative diagnostics |
| LO7 | Test real behavior rather than merely syntax | Normal, boundary, invalid, import and CLI tests |
| LO8 | Diagnose broken imports, entry points and stale configuration | Reproduction, hypothesis, smallest repair and retest |
| LO9 | Write user documentation that survives a fresh checkout | A README-only rehearsal and output evidence |
| LO10 | Make small coherent commits and defend engineering decisions | Clean repository, diff, commit IDs and no-AI defense |

### 2.1 Required prior learning

| Source | Skills to recall |
|---|---|
| Computer Fundamentals | Shell navigation, paths, interpreter invocation, Git basics |
| C01 functions and collections | Parameters, return values, integers, Boolean behavior, lists |
| C02 Module 06 — Exceptions, Validation and Resource Management | Input boundary, expected exceptions, fail-fast behavior |
| C02 Module 07 — Text Files, Structured Data and CLI Programs | `argparse`, streams, exit codes, synthetic inputs |
| Module 08 SC01 | Modules, imports, search path, main guard |
| Module 08 SC02 | Layout, metadata, virtual environments, uv, version constraints, groups and locks |
| Module 08 SC03 | Ruff, type hints, mypy, project configuration |
| Module 08 SC04 | Docstrings, README, Git changes and review |

### 2.2 Readiness check (independent, 20 minutes)

Before writing project code, answer and demonstrate: Which Python is running? What is the current working directory? How does an ordinary import differ from running a module with `-m`? Why is `True` relevant to integer validation? What is the difference between stdout and stderr? What does a staged diff contain? What is the difference between a version range and a resolved version? Show a small failing and passing test from earlier work.

If a question is unclear, revisit its owner lesson, perform that lesson's smallest practical task, and repeat the readiness check. Do not skip a missing prerequisite by pasting an AI-generated solution. If Ruff or mypy were unavailable during the preceding lessons, complete the diagnostic exercises in §10 when you have the approved tools. Until then those skills and the corresponding project gates remain pending. The project is not blocked from all local practice just because an optional tool acquisition attempt failed, but **full acceptance requires the analyzers and development lock**.

### 2.3 Lesson reuse map

Use these existing lessons as references rather than repeating their exercises verbatim:

- SC01: `01-imports-modules-and-main.md`, `02-absolute-relative-imports-module-search-path-and-circular-imports.md`, `03-script-vs-module-execution-and-main-guard.md`.
- SC02: `04-project-layout-and-package-structure.md`, `05-pyproject-lock-files-and-uv.md`, `06-dependency-management-and-semantic-versioning.md`, `08-venv-pip-uv-and-reproducible-install-workflows.md`, `13-dependency-groups-extras-environment-markers-and-lockfile-standards.md`.
- SC03: `07-ruff-formatting-and-linting.md`, `09-type-hints-and-type-checking.md`, `11-pyproject-tool-config-and-basic-type-checker-setup.md`.
- SC04: `10-docstrings-readmes-and-user-documentation.md`, `12-git-commits-branches-and-small-reviewable-changes.md`.

The scheduled project README and module completion gate are separate future curriculum files. This project contains the application README requirements, not those curriculum files or the official module gate.

## 3. Requirements and observable contract

### 3.1 Functional requirements

| ID | Required behavior |
|---|---|
| F01 | `c04-demo 7` writes exactly `14` followed by a line ending to stdout and exits 0. |
| F02 | `c04-demo 0` writes `0` and exits 0; other nonnegative integer values are doubled. |
| F03 | Negative input and non-integer input produce a useful error on stderr, no result on stdout, and exit 2. |
| F04 | Missing argument, extra positional argument and unknown option are rejected with exit 2; `--help` displays usage and exits 0. |
| F05 | `c04demo.core.double(n: int) -> int` accepts a nonnegative built-in integer and returns its double; other types (including Boolean) and negative values raise `ValueError`. |
| F06 | `c04demo.cli.main(argv: list[str] | None = None) -> int` is the command entry point. `None` means the process arguments are parsed. On successful computation return 0; `argparse` may raise `SystemExit(0)` for help and `SystemExit(2)` for usage errors. Validation failures must map to the same exit-2 contract (e.g., parser error). |
| F07 | Importing `c04demo`, `c04demo.core` or `c04demo.cli` produces no application output, argument parsing or application writes. |
| F08 | The installed console command and `python -m c04demo.cli` implement the same observable behavior using the chosen interpreter. |
| F09 | The installed command works from an unrelated directory without relying on the source checkout, `PYTHONPATH` or ad hoc path changes. |
| F10 | No application file writes, network calls, secrets, subprocess execution or external state changes are necessary for computing the result. |

The count is an integer, not a float or a string that happens to contain digits. At the command line all arguments arrive as text, so parsing and validation are separate operations. Use `argparse` with integer conversion semantics; ordinary signed integer forms and whitespace inside a quoted argument may be accepted by Python's `int` conversion. Do not promise an ASCII-only grammar. `-0` is numerically zero. The API does not coerce `"7"`, `7.0`, `True` or `None` into integers. This deliberately strict API is an instructional decision; `bool` is a subclass of `int` and an `isinstance(n, int)` check alone does not exclude it. Integer subclasses are outside the accepted exact-type contract. No artificial maximum count is required, but keep test data small (at most 100 decimal digits); Python's integer string conversion limits and pathological huge inputs are outside the guarantee. Do not alter global interpreter limits.

**Error boundary:** A user mistake is an expected validation error, not a reason to display a traceback. Catch only the expected validation exception at the CLI boundary; do not catch `BaseException` or silently translate internal programming bugs into success. Unit tests must distinguish return values, raised exceptions, and process exit status. Tests for diagnostics should check useful fragments/stream/status instead of a whole version-dependent usage message. Line endings vary by OS; use text-mode capture for cross-platform assertions, and specify the logical one-line output.

### 3.2 Representative acceptance examples (expected, not your measured results)

| Case | Input | stdout | stderr | Status/result |
|---|---|---|---|---|
| C01 | `c04-demo 7` | `14` | empty | 0 |
| C02 | `c04-demo 0` | `0` | empty | 0 |
| C03 | `c04-demo 1` | `2` | empty | 0 |
| C04 | `c04-demo 12345` | `24690` | empty | 0 |
| C05 | `c04-demo -1` | empty | validation diagnostic | 2 |
| C06 | `c04-demo abc` | empty | conversion diagnostic | 2 |
| C07 | `c04-demo 2.5` | empty | conversion diagnostic | 2 |
| C08 | `c04-demo` | empty | missing argument | 2 |
| C09 | `c04-demo 2 3` | empty | unrecognized/extra argument | 2 |
| C10 | `c04-demo --unknown` | empty | usage diagnostic | 2 |
| C11 | `c04-demo --help` | usage/help | empty | 0 |
| C12 | `double(7)` | none | none | returns 14 |
| C13 | `double(0)` | none | none | returns 0 |
| C14 | `double(-1)` | none | none | raises ValueError |
| C15 | `double(True)`, `double(False)`, `double(7.0)`, `double("7")`, `double(None)` | none | none | each raises ValueError |
| C16 | ordinary import with unrelated process args | empty | empty | 0 |
| C17 | `python -m c04demo.cli 7` | `14` | empty | 0 |
| C18 | installed command in empty directory | `14` | empty | 0; no application files created |

### 3.3 Non-functional requirements

| ID | Requirement and measurable criterion |
|---|---|
| N01 | Maintainability: core computation is independent of parsing, output, environment and file paths. No circular imports or global mutable state. |
| N02 | Installability: regular package under `src/`, valid metadata, registered console entry, verified regular installation. |
| N03 | Reproducibility: exact Python patch, platform, uv version, manifest, real committed lock, clean environment and source revision recorded. |
| N04 | Quality: configured Ruff lint and format checks and mypy check actually run against intended files with zero unreviewed diagnostics. |
| N05 | Correctness: tests cover each required behavior; demonstrate independent detection of a deliberate defect. |
| N06 | Documentation: someone can install, invoke and troubleshoot using only README; prove by fresh rehearsal. |
| N07 | Reviewability: focused Git changes with explicit staged diffs, no generated artifacts or secrets committed. |
| N08 | Safety: local synthetic data, approved artifacts, no elevated privileges, no publication or remote changes. |
| N09 | Portability: declare only the actually tested OS/architecture and Python 3.13 patch; do not claim others are supported just because syntax is portable. |
| N10 | Resource use: bounded local verification, no large datasets, no model execution; stop on unexplained failures. |

## 4. Architecture and design decisions

### 4.1 Proposed structure (create in a separate local workspace)

```text
c04-cli-workspace/
├── pyproject.toml
├── uv.lock                 # generated after approved resolution, not hand-written
├── README.md               # application's user documentation
├── .gitignore
├── src/
│   └── c04demo/
│       ├── __init__.py
│       ├── core.py
│       └── cli.py
└── tests/
    ├── test_core.py
    └── test_cli.py
```

The tree above describes your proposed **implementation**. It is not a modification of the curriculum project tree. Local `.venv/`, caches, build outputs and `.git/` will exist in the workspace but must not be submitted as source. Add a test module for CLI integration beyond the roadmap's minimum `test_core.py`; it gives process behavior a separate home. Do not add unnecessary source packages or classes. The initial script is a temporary fixture in a separate sandbox, not part of this final tree.

### 4.2 Component and dependency relationships

```text
User / shell
     │ arguments, stdout, stderr, exit status
     ▼
Generated console launcher ─────► c04demo.cli:main
                                     │ validated integer / result
                                     ▼
                                  c04demo.core:double
                                     │ no I/O, no package-manager dependency
                                     ▼
                                Python integer arithmetic

Tests ───► core API and installed CLI behavior
pyproject.toml ──► backend, metadata, command mapping, analysis policy
uv.lock ──► resolved dependency graph used by uv
README ───► user-facing instructions and verified behavior
```

| Component | Responsibility | Must not do |
|---|---|---|
| `__init__.py` | Regular package namespace, concise module docstring | Start CLI, print, install dependencies |
| `core.py` | Validate exact integer contract and calculate | Parse shell args, exit process, print or write files |
| `cli.py` | Parse args, call core, print successful result, map expected errors | Duplicate business rule, depend on working directory |
| `tests/test_core.py` | Check calculation and invalid input at API boundary | Re-implement the same algorithm as the oracle |
| `tests/test_cli.py` | Check real process streams, status and import safety | Mock the entire entry point and claim installation works |
| Metadata and lock | Declare requirements versus resolve graph | Replace behavior tests or silently change support policy |

Use an absolute import from `c04demo.core` in the CLI (an explicit relative import would also be reasonable). The dependency arrow points from CLI to core; core does not import CLI. A pure function is simpler to test than a method on a stateful service. No Strategy, Factory, registry or dependency-injection framework is required: there is one operation and no runtime variation. Separation of concerns here means small purposeful modules, not many layers. Revisit the design only when a real extension requirement arises.

### 4.3 Name and layout decision

| Identifier | Meaning |
|---|---|
| `c04-cli-workspace/` | Folder name chosen locally; not import metadata |
| `c04-demo` | Distribution name in `[project]`; lookup via `importlib.metadata` |
| `c04demo` | Import package identifier; no hyphen in ordinary Python import name |
| `c04-demo` | Console command registered by `[project.scripts]`; name equality to distribution is a choice |
| `c04demo.cli:main` | Importable callable referenced by generated launcher |

A flat layout would be simpler for a one-file script, but `src/` makes accidental import of the root checkout less likely and makes installation an explicit exercise. It is not a security boundary; a manipulated search path can still shadow imports. An editable install is efficient for development but points at source; regular installation provides stronger evidence for a handoff. Record both and explain the difference. For this application, an empty runtime dependency list is intentional because the standard library suffices. The development and build tools are still real dependencies. Do not add a third-party package simply to make the graph more complex.

## 5. Environment, tools and safety agreement

### 5.1 Training baseline

| Tool | Selected baseline | Role |
|---|---|---|
| CPython | 3.13.x, record actual patch | Interpreter; target `>=3.13,<3.14` for this exercise only |
| uv | 0.10.0 | Chosen project workflow and lock manager |
| setuptools | 82.0.1 | Build backend |
| Ruff | 0.15.0 | Linter and formatter |
| mypy | 1.19.1 | Static checker |
| Git | Local version with `init -b` and `switch`; record actual | Reviewable history |
| unittest | Standard library | Basic tests; no separate package |
| pip | Available in a separate standard `venv` if needed | Local wheel install fallback, not development lock owner |

These are instructional pins, not claims of latest or universally safest versions. They maintain continuity with the preceding files. Check trusted package metadata, available distributions and project compatibility. If a pin cannot be acquired from an approved source, stop and record the blockage. A deliberate approved substitution requires a manifest change, a new reviewed lock, actual tool version and all relevant tests rerun; no silent substitution. Python range is intentionally narrow for training; a real library would choose and test a more useful support policy.

### 5.2 Preflight (guided, 15 minutes)

Run in a terminal without administrator privileges. Select an empty directory you own outside the curriculum tree. Record the absolute path before creating anything. Check for inherited `PYTHONPATH`, `PYTHONHOME`, `UV_PROJECT_ENVIRONMENT`, `VIRTUAL_ENV`, `GIT_DIR`, `GIT_WORK_TREE`, index configuration and proxy settings; do not dump secrets or token-bearing URLs into evidence. If a different environment or repository is active, open a fresh terminal or safely deactivate it first. Do not replace system/user settings. Use a trusted preinstalled Python and uv or follow your approved installation process (see File 08). Commands in this brief do not install the interpreter or uv automatically.

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(sys.version); print(platform.platform()); print(platform.machine())"
uv --version
git --version
```

On Windows use `py -3.13` to locate a local 3.13 interpreter when the launcher is available, or its absolute executable path; do not assume `python` selects the correct version. Shell examples are POSIX unless explicitly labeled PowerShell; use an editor to create files on either OS. For uv commands with `--python 3.13 --no-python-downloads`, select an installed 3.13 interpreter. Verify the resulting version instead of assuming selection. Use the exact path with `--python` if multiple candidates exist. Activation is convenience only; absolute environment executable paths are more reliable for verification.

### 5.3 Operating boundaries

| Operation | Risk and precondition | Safe execution and stop condition |
|---|---|---|
| File creation and edits | Existing work could be overwritten | Only in new sandbox; inspect path, use editor, stop if nonempty or unexpected |
| Resolve/download dependencies | Untrusted package or backend may execute code | Verify names, publisher, approved index/artifacts; no credentials in files; stop if source unexpected, TLS error or conflict |
| Build/install | Backend code executes with your permissions | Build only your reviewed local source and approved backend in disposable environment; no sudo/global install; stop at unexpected network access |
| Sync | May remove extraneous packages in target env | Confirm dedicated `.venv` and no external target override; never sync a shared env |
| Tool checks | Mutating formatting/fixes, misleading exclusions | Start with non-mutating checks; review diff after targeted fixes; never suppress errors to pass |
| Git | Could stage secrets or affect unrelated repository | New local repo only, inspect root, explicit paths, no remotes/push, no reset/force/clean |
| Negative controls | Intentional defect could remain in accepted source | Separate disposable copies, record original hashes, do not commit faults, restore or discard only own copy |
| Cleanup | Recursive deletion could destroy real data | Inspect exact disposable path, keep evidence, close active environment, remove only known generated artifacts or workspace you own |

Suggested per-child-process timeout: 10 seconds for smoke/test commands, up to two minutes for local build/resolve/sync after artifacts are available. Use Ctrl+C if a command unexpectedly hangs; do not keep retrying or disable security checks. A learner may reasonably spend more time on a first approved download, but stop at persistent failures or unexpected network destinations. Set a planning budget of 1 GB of free local storage (not a measured consumption figure), no paid services, no GPU. Check available space and avoid copying caches repeatedly. Use small input only. Record failures and recover; a blocked dependency is not permission to install lookalikes, change trust settings, run remote scripts or bypass controls.

## 6. Milestone A — Establish a baseline and freeze the contract

**Mode:** Guided starter, then independent behavior analysis. **Difficulty:** Beginner-to-intermediate. **Purpose:** Prove the script's current behavior before rearranging it. **Prerequisite:** C02 CLI and validation lessons; Python 3.13. Use a temporary folder separate from the target workspace. If you have an existing C02 CLI, inspect and compare it but do not edit it here. Create `legacy_count.py` from this intentionally incomplete baseline:

```python
import argparse

parser = argparse.ArgumentParser(description="Double an evaluation count.")
parser.add_argument("count", type=int)
args = parser.parse_args()
print(args.count * 2)
```

Run these commands individually; some failures are intentional:

```bash
python legacy_count.py 7
python legacy_count.py 0
python legacy_count.py -1
python legacy_count.py abc
python -c "import legacy_count"
```

Expected observations: 14, 0, and -2 for the first three, each exit 0; conversion error for `abc` with exit 2; ordinary import can parse the host arguments and exit 2 because the required argument is absent. The final contract intentionally **changes** the negative-input and import behavior. Do not call that entire change a behavior-preserving refactor. Before modifying code, identify preserved behavior and required changes. Capture both output streams and exit status. POSIX: immediately run `echo $?`; PowerShell: immediately inspect `$LASTEXITCODE` for the preceding native command. An exit-2 result is expected for an invalid argument, not a successful application invocation.

**Independent work:** Trace the input-to-output flow. Write a table of preserved cases, failing requirements and tests you intend to add. Explain why moving the code to a package without changing startup would not resolve import safety. Draw the proposed CLI-to-core relationship and decide whether a second function is warranted. No full solution is provided. Hint 1: separate parsing from arithmetic. Hint 2: validation belongs at the reusable boundary. Hint 3: call startup only when invoked explicitly, and make the generated command reference that callable.

**Acceptance/evidence:** All five observations recorded with expected versus actual, one intentional failure explained, no edits to existing C02 project, contract and initial test plan written before implementation. Store notes in your local evidence record outside the repository if preferred. The baseline is not the finished application.

## 7. Milestone B — Organize the package and implement independently

**Mode:** Guided structure and interface skeleton; independent coding. **Difficulty:** Intermediate. **Goal:** Implement F01–F10 while keeping core free of I/O. Create the tree in §4 in your new workspace. Create `__init__.py` with a one-line module docstring. The following skeletons are intentionally incomplete; executing them is not a pass. You own the implementation, documentation and tests. Do not copy the roadmap's shared specimen as the answer or add its registry/plugin machinery.

`src/c04demo/core.py` starter:

```python
"""Pure count calculation and validation."""


def double(n: int) -> int:
    """Return twice a nonnegative built-in integer."""
    raise NotImplementedError("Implement the F05 contract")
```

`src/c04demo/cli.py` starter:

```python
"""Command-line boundary for the count utility."""


def main(argv: list[str] | None = None) -> int:
    """Run the CLI using the given arguments, or process arguments if None."""
    raise NotImplementedError("Implement F01-F04 and F06-F08")


if __name__ == "__main__":
    raise SystemExit(main())
```

The guard means `python -m c04demo.cli` executes startup whereas `import c04demo.cli` only initializes definitions. The installed console wrapper invokes `main()` itself; the guard is not what makes the wrapper run. This skeleton does not make `python -m c04demo` a supported command (that would need a package `__main__.py`); keep the documented invocation consistent.

**Tasks:**

1. Design pure core validation and calculation. Explicitly decide how to reject Boolean, negative and non-integer inputs. Record what type annotations can and cannot establish.
2. Write tests for the core contract before completing it. Use fixed expected values, `assertEqual` and `assertRaises`, with subtests for several invalid cases. Do not catch every exception just to make the test pass. Include `n=1`, where an addition mutation differs from multiplication.
3. Implement the core. Keep one source of business truth. Make the CLI parse integer text, delegate to the core, and map expected validation errors to status 2 and a useful diagnostic. Do not print a result before validation succeeds.
4. Implement `main(argv)` so tests can supply an explicit list. Verify behavior in actual subprocesses too. Avoid hard-coding `sys.argv` in core or parsing at import time.
5. Create the configuration in §8, install in a dedicated environment and run the tests. Before install, record the expected import failure in §11 rather than using `sys.path.append` or setting `PYTHONPATH` to make it work.

**Hints (use one at a time):** A type check and range check have different purposes; test the type before a comparison that could itself raise a type-related exception. `argparse` provides both integer conversion and a usage-error method. A normal main return value can be turned into a process exit by the wrapper or guard. Test expected exceptions separately from output. These are clues, not a complete implementation.

**Evidence:** Before/after contract table, module dependency diagram, a failing test against the skeleton followed by a passing implementation, selected code diff, import-safety check. No final package source is provided in this brief. If you cannot explain every changed line without AI, repeat this milestone.

## 8. Milestone C — Declare metadata and create a reproducible environment

**Mode:** Guided configuration, independent explanation and execution. **Difficulty:** Intermediate. **Prerequisites:** Files 04–06, 08 and 13 (SC02), File 11 (SC03). Create `pyproject.toml` with the following training configuration; the selected versions are deliberately fixed. This is a scaffold, not the final application solution. The configuration applies to the exact project structure above.

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-demo"
version = "0.1.0"
description = "Local evaluation-count teaching utility; do not publish"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[project.scripts]
c04-demo = "c04demo.cli:main"

[dependency-groups]
dev = ["ruff==0.15.0", "mypy==1.19.1"]

[tool.setuptools.packages.find]
where = ["src"]
namespaces = false

[tool.ruff]
target-version = "py313"
line-length = 88

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F", "I"]

[tool.mypy]
python_version = "3.13"
strict = true
warn_unused_configs = true
```

Create a minimal `README.md` now (title and local-only description), because the metadata references it. Complete its contents in §12. Do not mark an unfinished README as verified. The version `0.1.0` is a training identity, not a promise of compatibility or a release. Do not invent a license for external source code or copy third-party code without checking its terms.

### 8.1 Explain each configuration boundary

| Table | Interpretation |
|---|---|
| `[build-system]` | Build frontend selects an approved backend and its build requirements. Build code is executable; pinning is not proof of trust. |
| `[project]` | Standard distribution metadata, supported Python, runtime requirements. Empty dependencies means no external runtime dependency, not zero build/dev tools. |
| `[project.scripts]` | Maps console command to callable in import package; installer creates launcher. |
| `[dependency-groups]` | Standard development requirements kept out of published runtime dependency metadata; uv includes `dev` by default. Not equivalent to extras. |
| `[tool.setuptools...]` | Backend-specific discovery under `src/`; regular packages only. |
| `[tool.ruff...]` | Tool-specific formatter/lint target and selected rules; not the Python runtime contract. |
| `[tool.mypy]` | Tool-specific Python target and strictness; inspect actual settings and diagnostics. |

TOML syntax is only the first validation layer. A well-formed TOML value can still be rejected, ignored or applied to the wrong files by a consumer. A manifest expresses the requirements; `uv.lock` is uv's resolved graph, including development groups, conditional selections and artifact/source information as available. Review the actual lock, not an illustrative text block. The lock is not the same format as standardized `pylock.toml`. It does not by itself lock the Python patch version, OS, system libraries, build backend's full dependency environment, source revision, credentials or every artifact. The backend is separately pinned here. Do not hand-edit the lock, fabricate hashes or equate a lock hash with upstream authenticity.

### 8.2 Select the primary workflow: uv project management

From the verified project root, after creating files and reviewing dependencies, execute separately:

```bash
uv lock --python 3.13 --no-python-downloads
uv lock --check --python 3.13 --no-python-downloads
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-python-downloads python -c "import sys, c04demo; print(sys.executable); print(sys.version); print(c04demo.__file__)"
uv run --locked --no-python-downloads c04-demo 7
```

`uv lock` may resolve against a trusted network index unless you explicitly configure approved offline artifacts. `uv sync --locked` rejects a stale lock rather than silently resolving a changed manifest; sync can remove extra dependencies in its target environment. The default project installation is editable. `uv run --locked` checks the lock and synchronizes as needed; it is not simply a command launcher. Do not mix `pip install` into uv's `.venv` to fix missing dependencies: reconcile the manifest, lock and intended group using the chosen owner. The example uses `--no-python-downloads` to prevent automatic interpreter acquisition, not to prohibit package network access. If offline, use an approved wheelhouse and `--offline --no-index --find-links /absolute/approved/wheelhouse` consistently for lock and sync; a wheelhouse path in lock may reduce portability. Verify that the wheelhouse contains the actual approved build, runtime and development artifacts and all required transitive dependencies for the declared target. Never invent a cache.

Inspect `uv.lock` with an editor: identify the local project entry, Ruff, mypy and its direct/transitive packages; observe resolved versions, sources, markers where present and artifact hashes where present. Do not assume a universal lock contains only packages installed on this OS. Compare its recorded bytes/digest before and after the locked operations. Report any change; a digest alone does not validate correctness. If the lock fails, read the resolver output, identify missing artifact/constraint/interpreter, and stop or use a legitimate approved source. `--frozen` is not a substitute for validating a stale manifest. `--no-dev` affects installation selection, not necessarily the resolution of a graph containing dev requirements.

### 8.3 Limited offline fallback — only if the full development workflow is blocked

You can still practice package behavior using a regular wheel from the same reviewed project. Do not claim that this substitutes for the development lock or analyzer gates. Use a separate build environment that already contains the approved pinned setuptools and pip; if absent, ask for an approved local artifact. Do not silently install into the host or build using an unknown backend. From the project root, with that interpreter (replace `/absolute/build-venv/bin/python` with the verified path; Windows uses `Scripts/python.exe`):

```bash
/absolute/build-venv/bin/python -m pip wheel --no-index --no-deps --no-build-isolation --no-cache-dir --wheel-dir /absolute/empty-artifact-dir .
```

`--no-build-isolation` relies on the build interpreter's preinstalled backend; verify its exact version first. `--no-index` and `--no-deps` restrict pip acquisition; do not treat them as a sandbox against malicious backend code. Use the actual resulting wheel path and a separate clean standard `venv`:

```bash
python -m venv /absolute/fresh-runtime-env
/absolute/fresh-runtime-env/bin/python -m pip install --no-index --no-deps --no-cache-dir /absolute/empty-artifact-dir/ACTUAL_WHEEL_FILENAME.whl
/absolute/fresh-runtime-env/bin/python -m pip check
```

Do not type placeholder paths literally. This is appropriate here only because runtime dependencies are empty and the complete local artifact is reviewed. If the runtime graph changes, this no-deps fallback is not valid without providing and verifying that graph. A standard-library `venv` created with a functioning `ensurepip` normally contains pip; verify it rather than assume. Use a new folder, never `--clear` an existing environment. On Windows translate the paths to the actual absolute executable and use PowerShell's `&` operator for quoted paths. Record backend and installer identity, wheel name and SHA-256, installed metadata, and external-directory behavior. The fallback does not reproduce a uv development environment and does not satisfy G04/G05 below. Do not remove dev dependencies from the actual project to report a fake successful lock. Later obtain approved tools and repeat the primary workflow.

### 8.4 Gate for this milestone

Show `pyproject.toml`, actual Python and tool versions, locked operation exit statuses, real lock inspection and installed origin. Explain why the build backend is not in `dependencies`, why mypy belongs to development and why an empty runtime dependency list does not guarantee identical builds. For a failed lock, record its actual failure, scope of fallback and what remains unverified. Never manufacture a lockfile or report a successful sync that was not run.

## 9. Milestone D — Behavior tests and independent verification

**Mode:** Independent implementation with guided verification method. **Difficulty:** Intermediate-to-advanced. **Purpose:** Verify the specified contract at API, CLI and installed-command levels. **Tools:** `unittest`, `subprocess`, standard library, installed package. No pytest dependency required. Use test discovery explicitly so you can see what was discovered:

```bash
uv run --locked --no-python-downloads python -m unittest discover -s tests -v
```

The target is meaningful coverage, not a required high test count. A discovery run that executes zero tests is a failure of acceptance. Use separate `test_core.py` and `test_cli.py` files. Test methods should have descriptive names; use `subTest` to isolate multiple input cases. Keep expected values independent of implementation (e.g., fixed pairs from §3). Do not compare a result with `double(n)` again or derive all expected answers from the function under test. For deliberate wrong-type API tests, `object`-typed boundary data may produce a static diagnostic; keep static scope explicit (§10). You must not change the API to `Any` or ignore all argument-type errors to make negative tests pass.

### 9.1 Required test plan

| Test family | Cases | Required oracle |
|---|---|---|
| Core normal and zero | 0, 1, 7, 12345 | exact return value and built-in int |
| Core validation | -1, Boolean, str, float, None | exact ValueError contract; no writes/output |
| CLI normal | 0, 7, one additional count | exact stdout, empty stderr, status 0 |
| CLI invalid | negative, alphabetic, decimal, missing, extra, unknown option | exit 2, empty stdout, diagnostic, no traceback for expected input failures |
| Help | `--help` | usage and exit 0 |
| Import safety | fresh subprocess with unrelated host args | no output or error, status 0 |
| Invocation equivalence | module and installed wrapper | same success/failure semantics |
| Clean installation | unrelated cwd, regular installed module path | exact result, selected interpreter, metadata and no application files |

Use `subprocess.run` with an argument list, `shell=False` (default), `capture_output=True`, `text=True`, a finite timeout and explicit cwd where appropriate. Invoke the module using `sys.executable` so the test process and child interpreter align. Use a known absolute console-launcher path in the installed smoke test; on Windows inspect the generated `.exe`. Avoid relying on global PATH. Test import with unrelated process arguments, not only an empty argument vector. Check stdout and stderr independently. For the no-writes check use a fresh empty cwd and compare directory listing before/after; ordinary interpreter/build cache creation elsewhere is not an application write. For stricter checks inspect source for file/network calls and use `-B` for a child if needed. Do not claim a formal sandbox or prove all possible side effects from one smoke test.

### 9.2 Independent negative control

After you have passing tests, record the test source SHA-256 and copy the small project to a fresh disposable sibling workspace. Do not mutate a regular installed wheel in place. Create one controlled fault in the copied core, such as an incorrect arithmetic operation, with unchanged tests and expected outputs. Ensure the copy is actually installed/imported by its test interpreter. Run the original tests against the defective implementation. At least one must fail for the intended reason. If they pass, inspect the import origin, caches, test discovery and oracle. For rapid edits, CPython timestamp-based bytecode cache can obscure changes of equal file length; use a fresh workspace/environment for the restored run rather than recursively deleting arbitrary files. Restore by discarding the faulty copy or reversing the exact change, then repeat tests against the known-good source and verify hashes. Do not weaken, delete, skip, over-mock or modify assertions to hide the failure.

The fault report includes: original commit/source identifier, exact isolated diff, expected failing cases, actual failing output/status, diagnosis, restoration and final result. A test that fails because a package is absent is not evidence that it catches the arithmetic error. The intended changed source must have been executed. Preserve an independent acceptance oracle outside the repository for at least the mandatory core and CLI cases so a revert that removes tests cannot conceal lost behavior.

### 9.3 Sample evidence command (generic, not your tests)

This command merely reports interpreter and import origin, not correctness:

```bash
uv run --locked --no-python-downloads python -c "import sys, c04demo.core; print(sys.executable); print(c04demo.core.__file__)"
```

Use an actual unit-test report plus independent process probes; an import origin is necessary evidence for diagnosis but not a correctness proof. Implement the test cases yourself and retain raw outputs. Acceptance: every case from §3 has a corresponding executed check; invalid inputs fail for the right reason; one controlled behavioral defect is independently detected and recovered from.

## 10. Milestone E — Static analysis and quality policy

**Mode:** Guided commands and independent diagnostic exercises. **Difficulty:** Intermediate. **Prerequisites:** SC03 Files 07, 09 and 11. Do this with the actual installed development group from the reviewed lock. Linting, formatting, type checking and runtime tests are complementary, not interchangeable.

```bash
uv run --locked --no-python-downloads ruff --version
uv run --locked --no-python-downloads mypy --version
uv run --locked --no-python-downloads ruff check --config pyproject.toml src tests
uv run --locked --no-python-downloads ruff format --check --config pyproject.toml src tests
uv run --locked --no-python-downloads mypy --config-file pyproject.toml --no-incremental src/c04demo
uv run --locked --no-python-downloads python -m unittest discover -s tests -v
```

Ruff targets source and tests; mypy targets application source in this brief, so deliberately invalid calls in runtime tests need not be annotated with broad suppressions. This scope choice is explicit, not evidence that tests are statically checked. A more advanced project can type-check its tests with narrowly justified intentional-negative annotations. For this project, `strict = true` applies to the small application and should not be disabled just to pass. Use actual checker output and the `--no-incremental` run, so warnings about unused per-module config can be meaningful if you later add overrides. Do not assert a universal set of strict flags across mypy versions. Inspect actual effective Ruff configuration with `ruff check --show-settings --config pyproject.toml src/c04demo/core.py` (via `uv run --locked`); confirm target, rule selection and source scope. If a command fails or is unavailable, do not treat it as success. Do not use `--exit-zero`, broad `# noqa`, blanket `ignore_missing_imports`, `Any`, cast-only workarounds or test exclusions to bypass acceptance.

### 10.1 Controlled diagnostic exercises (independent, in a disposable copy)

| Exercise | Deliberate change | Expected detection | Recovery evidence |
|---|---|---|---|
| Q1 | Add unused standard-library import to one source module | Ruff F401; runtime may still pass | Remove unused import; repeat lint and tests |
| Q2 | Introduce noncanonical spacing, without behavior change | Formatter check nonzero | Run formatter only in copy, inspect diff, rerun twice (idempotence) |
| Q3 | Add an unused function whose annotated return is incompatible with its value | Mypy return-value diagnostic; existing runtime tests may pass | Fix or remove deliberate probe; no suppression; rerun checker |
| Q4 | Change the Ruff target version to an unsupported string in a copy | TOML parses, Ruff rejects tool config | Restore valid target; inspect settings, rerun |
| Q5 | Add deliberate malformed TOML in a separate copy | Parser/tool rejects config | Restore exact bytes and rerun lock/config checks |

Do not combine defects: one change, one hypothesis, one diagnostic. Save config/test digests and record actual codes/messages, not assumed exact wording. For the format repair, `ruff format` is a mutating command. Inspect `git diff` or compare copy bytes after running it, then repeat the non-mutating check and behavioral suite. Prefer manual fixes to broad auto-fix; if you choose `ruff check --fix`, review every actual diff and rerun tests. Unsafe fixes are not required. If any expected diagnostic does not appear, check pinned version, file scope, config path and effective rules. A static tool returning zero while checking the wrong directory is not a pass.

**Acceptance:** Full locked development environment, versions matching approved pins, three actual green checks plus behavioral suite, negative lint/format/type/config diagnostics recorded and restored; explain why Q3 may not affect runtime tests. Missing analyzer artifacts leave this milestone blocked even if manual code review is successful. Do not fabricate diagnostics or replace mypy with a different checker without revising the policy and verifying the approved change.

## 11. Milestone F — Diagnose and recover from installation/configuration failures

**Mode:** Independent troubleshooting using a guided diagnostic protocol. **Difficulty:** Advanced for Module 08. **Environment:** Separate disposable clones or environments, no edits to accepted repository. For each fault predict, reproduce, capture evidence, identify cause, perform smallest repair, verify repaired and unaffected requirements, and record what could still fail. Use one fault per experiment. You can start the import exercise before Milestone C.

| Fault | How to create safely | First observations and hints | Required recovery |
|---|---|---|---|
| D1 missing package | Create fresh untouched `venv`; invoke its Python with `-c "import c04demo"` from unrelated directory | `ModuleNotFoundError`; check `sys.executable`, `sys.path`, cwd and distribution metadata | Install reviewed local package in target; repeat import and external invocation |
| D2 wrong command mapping | Copy source and metadata; alter `c04-demo` mapping to a nonexistent callable within local package, build/install that copy | Command exists but invocation fails; inspect installed `console_scripts`, import target and source | Restore mapping, rebuild/reinstall in new environment; successful command and tests |
| D3 stale lock | Copy fully locked project; change project version to `0.1.1` or add an approved but different requirement without re-locking | `uv lock --check` or `uv sync --locked` refuses if lock is stale; no assumptions from TOML validity | Restore original manifest bytes for a known-good lock or explicitly re-lock an intended change, review diff, run sync and checks |
| D4 malformed config | In a copy remove a closing bracket from a TOML array | `tomllib` or tool parser error; check location, syntax vs tool schema | Restore known-good config, repeat checks |
| D5 command not found | Use an unrelated clean environment and inspect executable directory; do not alter global PATH | Distribution presence versus launcher path versus active shell interpreter | Invoke actual installed launcher by absolute path or choose correct env; verify metadata |

D3 needs a real full lock; if unavailable, a separately labeled runtime-only experiment can teach stale-lock mechanics, but cannot satisfy the full development-lock acceptance gate. Changing the Python range/version/requirements must be a real manifest change that makes the lock stale; if your selected example does not, inspect the lock behavior and choose an actual changed requirement or project identity. Never fake a stale diagnostic. D2 intentionally builds a bad metadata mapping; the build may succeed even though the wrapper fails. Use a trusted backend, avoid publishing, do not install it into accepted env. For D5 check the absolute target environment's `bin` or `Scripts`; a shell-level command-not-found exit code is platform dependent and not the CLI contract's exit 2.

### 11.1 Diagnostic tools (run with the interpreter you intend to diagnose)

```bash
python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.path)"
python -c "from importlib.metadata import distribution; d=distribution('c04-demo'); print(d.version); print(d.requires); print([(e.name,e.value) for e in d.entry_points if e.group=='console_scripts'])"
python -c "import c04demo; print(c04demo.__file__)"
python -c "import sysconfig; print(sysconfig.get_path('scripts'))"
python -c "import tomllib; from pathlib import Path; print(tomllib.loads(Path('pyproject.toml').read_text(encoding='utf-8'))['project']['name'])"
```

Replace `python` with the target absolute executable (or use `uv run --locked ...` for accepted root only). For metadata, missing distribution is a meaningful failure; do not replace it with a source import and call installation proven. TOML inspection requires project root; no application execution should depend on it. No need to expose full private environment configuration. Do not use `sudo`, global pip install or random `sys.path` modifications as fixes.

### 11.2 Diagnostic record template

```text
Fault ID:
Workspace / source revision / interpreter:
Expected normal behavior:
Exact isolated change:
Actual reproduction command, stdout, stderr, exit:
Hypothesis and discriminating observation:
Smallest safe correction:
Retest of affected and unaffected behavior:
Lock/config/test identity before and after:
Remaining limitations:
```

**Acceptance:** D1, D2, D3 and D4 reproduced and recovered with observed diagnostics; D5 evidence or equivalent wrong-environment reproduction; identify at least one plausible alternative cause ruled out by evidence. Missing tool/dependency may block part of the set; record it, do not mark complete. Deep package metadata and full distribution artifact inspection remain Module 22 tasks.

## 12. Milestone G — Documentation and reviewable development history

**Mode:** Guided checklist and independent writing/review. **Difficulty:** Intermediate. Begin Git at the start of your implementation, not after everything is complete. This milestone checks the accumulated history. Your application README must be sufficient for a different developer to use the package without the course brief.

### 12.1 Application README requirements

Include:

- What the utility does and does not do; local-only teaching identity, exact distribution, import and command names.
- Required Python range, actual tested patch/platform, uv version and development pins. Mention known unsupported/unverified environments explicitly.
- Clean setup from local project directory with `uv lock --check` and `uv sync --locked`; the lock is already committed, so normal consumer setup should not re-lock. Explain developer lock updates separately.
- Development invocation and regular installation/handoff procedure from §13; how to choose correct environment executable on POSIX/PowerShell.
- Positive, zero, negative, non-integer, missing and help examples, with streams and statuses. Explain API validation and exception behavior; do not claim `python -m c04demo` works.
- Commands for tests, Ruff and mypy including exact scope, actual policy and failure handling.
- Troubleshooting table for interpreter/package mismatch, command not found, stale lock and invalid config; safe recovery, no global installs.
- No network/data/API access by app, dependency trust requirements during install, no publication, cleanup of only owned environments, known limitations and evidence location.

Docstrings: concise module summaries; public `double` describes parameter, result and ValueError conditions; `main` describes `argv`, streams/exit handling and argparse's possible `SystemExit`. Do not duplicate every obvious line or promise behavior not tested. Use the earlier Google-style example if appropriate. Update docstrings in the same coherent change as a contract change. A doctest is optional; run actual README shell commands because doctest does not verify shell snippets. Rehearse from the README, not from memory, in a fresh checkout (§13). Ask an independent reader to try it if available, but do not claim external review merely because you repeated your own commands.

### 12.2 Repository setup (guided; do at project start)

Ensure the chosen folder is new and not within an existing repository. `git rev-parse --show-toplevel` may fail before initialization; if it reports an existing parent, choose a different folder. Run `git init -b main` only there. Set synthetic local training identity if needed; do not alter global config. Review actual hooks/config before committing; do not execute untrusted hooks. Never add a remote or push. The example uses deliberately non-personal identity.

```bash
git init -b main
git config --local user.name "C04 Learner"
git config --local user.email "learner@example.invalid"
git status --short
git remote -v
```

Create `.gitignore`:

```gitignore
.venv/
.venv-*/
__pycache__/
*.py[cod]
*.egg-info/
build/
dist/
.ruff_cache/
.mypy_cache/
.coverage
.env
.env.*
```

Ignore patterns do not erase tracked secrets and are not a security boundary. Do not create real credentials for this project. Keep evidence free of sensitive paths/tokens and avoid committing bulky artifacts. Commit `uv.lock` when legitimately generated, not a dummy placeholder. Keep the local evidence and temporary build/test environments outside source control.

### 12.3 Proposed commit sequence (adapt to your work, preserve coherence)

| Milestone | Example commit purpose |
|---|---|
| Initial | Establish project contract and ignore rules |
| Feature branch | Implement core count API with behavior tests |
| Feature branch | Add import-safe CLI and package entry metadata with related tests |
| Feature branch | Declare quality policy and record actual development lock |
| Feature branch | Document verified setup and failure behavior |
| Final | Correct independently reproduced issue with regression test if needed |

A commit count alone is not a quality measure. Prefer small logical changes over a fixed line limit. A code-and-test change may belong together; unrelated docs/formatting noise does not. After the initial commit use `git switch -c implement-cli`, and at each checkpoint inspect `git status --short`, `git diff`, run relevant tests, stage explicit paths and inspect `git diff --cached` and `git diff --cached --check` before committing. For example after creating and verifying the core:

```bash
git add src/c04demo/__init__.py src/c04demo/core.py tests/test_core.py
git diff --cached
git diff --cached --check
git commit -m "Implement validated count calculation"
```

Use paths that actually exist in that checkpoint. If tests cannot run until configuration exists, choose a coherent commit order, label the initial scaffold incomplete and do not claim earlier checkpoints were accepted. Before integration, verify a clean working tree, review base-to-tip diff and rerun all checks. A local fast-forward is sufficient if main has not diverged:

```bash
git status --short
git log --oneline --graph --decorate --all
git diff main...implement-cli
git switch main
git merge --ff-only implement-cli
git rev-parse HEAD
```

If fast-forward is refused, stop and inspect history. Do not force merge or rewrite history. For a correction, prefer a new commit or controlled revert in a disposable practice branch. A revert of code and test changes can remove a test; retain independent acceptance criteria. No destructive reset or cleaning commands are needed. Final review must include unstaged and untracked paths, tracked generated artifacts, `.gitignore` effectiveness, and exact revision. Do not upload the repository. Review handoff is a local Markdown/text record in your evidence, not a real PR.

### 12.4 Self-review checklist

Check all changed paths, including tests and metadata. Classify findings: blocker (wrong output, unsafe action, invalid lock, weakened test, missing analyzer evidence), important (unclear error handling, source/path assumption), minor (wording/organization). For each record location, evidence, impact and repair. Re-review corrected diff. Record base/tip commit IDs, actual tests/checks, environment and outstanding risks. A clean Git status is not a correctness or security guarantee. A commit ID is not a signature or proof of trusted author identity.

## 13. Milestone H — Clean-environment handoff and installation verification

**Mode:** Independent reconstruction from documentation with guided verification boundaries. **Difficulty:** Advanced integration. **Purpose:** Prove the package is not only usable from your checkout. **Prerequisites:** Successful full lock, reviewed source, all tests and analyzers; exact accepted revision committed. If full lock is blocked, perform the limited fallback from §8.3 and record this milestone incomplete.

### 13.1 Fresh checkout and development reconstruction

Create a new sibling folder using a local clone of your own committed repository. Use actual absolute paths, not placeholder text, and a fresh destination:

```bash
git clone --no-local /absolute/c04-cli-workspace /absolute/c04-cli-clean
```

This local operation creates an `origin` pointing to your original local path; it does not authorize network access or push. Inspect `git remote -v` and confirm origin is local. Do not fetch/push external repos. Enter the new checkout, confirm its commit matches the accepted revision, confirm no old `.venv`, build output, cache or untracked source was copied; no active original environment. Follow your README alone. Run:

```bash
uv lock --check --python 3.13 --no-python-downloads
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-python-downloads python -m unittest discover -s tests -v
uv run --locked --no-python-downloads ruff check --config pyproject.toml src tests
uv run --locked --no-python-downloads ruff format --check --config pyproject.toml src tests
uv run --locked --no-python-downloads mypy --config-file pyproject.toml --no-incremental src/c04demo
```

Record actual lock digest and installed dependency inventory (`uv pip list --python /absolute/c04-cli-clean/.venv/bin/python`, with correct Windows interpreter path). Inspect current interpreter and package origin. Compare with original development environment for selected versions; a lock may contain multiple platform-dependent packages so compare on same target. Do not compare byte-for-byte directory contents of environments, which may embed absolute paths and generated files. A fresh environment can use a previously approved cache; if claiming offline reconstruction, use `--offline` with approved artifacts and record whether the cache is fresh or reused. Reuse of a cache is not proof of fresh acquisition. Do not delete shared caches. Note any build dependency resolution that the lock does not fully cover.

### 13.2 Regular installation and external-directory smoke test

In the clean checkout, after dev checks, use a regular, runtime-only installation:

```bash
uv sync --locked --no-dev --no-editable --python 3.13 --no-python-downloads
```

This can remove development tools in that **dedicated clean** environment and replace the editable project with regular installation. That is intentional; retain the original development environment for further quality checks. Avoid a subsequent default `uv run` from the clean root because it can resynchronize dev/editable state. Use explicit environment executables from a separate empty directory that is outside both checkouts. Replace all paths below with real ones; create that empty directory first. POSIX example:

```bash
cd /absolute/empty-smoke-directory
/absolute/c04-cli-clean/.venv/bin/python -I -c "import sys, c04demo.core; from importlib.metadata import distribution; d=distribution('c04-demo'); print(sys.executable); print(c04demo.core.__file__); print(d.version); print(d.requires); print([(e.name,e.value) for e in d.entry_points if e.group=='console_scripts'])"
/absolute/c04-cli-clean/.venv/bin/c04-demo 7
echo $?
/absolute/c04-cli-clean/.venv/bin/c04-demo -1
echo $?
/absolute/c04-cli-clean/.venv/bin/python -I -m c04demo.cli 0
/absolute/c04-cli-clean/.venv/bin/python -I -m unittest discover -s /absolute/c04-cli-clean/tests -v
```

PowerShell equivalent (example paths only):

```powershell
Set-Location 'C:\absolute\empty-smoke-directory'
& 'C:\absolute\c04-cli-clean\.venv\Scripts\python.exe' -I -c "import sys, c04demo.core; print(sys.executable); print(c04demo.core.__file__)"
& 'C:\absolute\c04-cli-clean\.venv\Scripts\c04-demo.exe' 7
$LASTEXITCODE
& 'C:\absolute\c04-cli-clean\.venv\Scripts\c04-demo.exe' -1
$LASTEXITCODE
& 'C:\absolute\c04-cli-clean\.venv\Scripts\python.exe' -I -m c04demo.cli 0
& 'C:\absolute\c04-cli-clean\.venv\Scripts\python.exe' -I -m unittest discover -s 'C:\absolute\c04-cli-clean\tests' -v
```

Use isolated-mode `-I` for Python probes (ignores user site and Python environment variables and avoids the usual unsafe cwd insertion); this is not a security sandbox. Console wrapper cannot necessarily be invoked with `-I`, so ensure no inherited `PYTHONPATH` and an unrelated empty cwd. Actual module origin should be inside the target environment's installed packages rather than `src/`. Run the full §3 acceptance matrix in this installed environment, including CLI wrapper, `-m`, normal import and no-write test. Do not set PYTHONPATH to source. Inspect runtime metadata (distribution name, version, `Requires-Python`, `Requires-Dist`, `console_scripts`), and actual runtime inventory; no Ruff/mypy needed at runtime. `uv pip check --python /absolute/.../bin/python` can verify metadata dependency consistency, not behavior. Explicit test discovery from an absolute test directory must import the installed package, not path-hack the source; inspect origin again. Do not copy `.venv` between directories or platforms.

### 13.3 Artifact identity and reconstruction record

Build a local wheel of the accepted revision as an additional handoff artifact (not for publishing). With approved backend available, `uv build --wheel --no-python-downloads --out-dir /absolute/empty-artifact-dir` from the root is the normal uv build route; inspect actual backend/source acquisition and version. Or use the explicit separate build-env fallback in §8.3. Inspect the actual artifact filename and digest, and record build command, Python/backend version and source revision. Use `python -c "from pathlib import Path; import hashlib; p=Path('ACTUAL_WHEEL_PATH'); print(hashlib.sha256(p.read_bytes()).hexdigest())"` with actual path for the small wheel; confirm it's the intended file, not a directory. This identifies bytes, not provenance or proof of reproducible builds. If a separate recorded wheel was not the artifact installed by `uv sync`, say so; do not claim that its digest identifies the sync-generated wheel. For strongest local handoff evidence install that exact wheel into another clean `venv` as in §8.3, run the external-directory smoke and test suite, and record digest, metadata and origin. This project requires a local wheel build/installation demonstration, not sdist creation, wheel tag matrices, release signing or publishing.

**Acceptance:** Fresh local checkout from accepted commit, real lock check and dev sync, green quality/test runs, separate regular installation, verified module path and installed CLI contract, actual local wheel identity and install, unchanged reviewed lock, documented target platform. A smoke test verifies a narrow operational slice; full requirements and negative controls remain mandatory. Declare exactly the targets you verified. Windows/macOS commands above are guidance, not evidence of execution on those systems. If another platform is declared supported, repeat the actual workflow there. No blanket portability claim.

## 14. Independent extension and AI-assisted engineering controls

**Mode:** No-AI assessment followed by optional review. **Difficulty:** Advanced integration. After the base project meets its gates, implement one small variant in a separate branch or disposable copy: a second utility command that triples a count, or a CLI multiplier option with default 2 and an explicitly bounded nonnegative multiplier. Choose one; write the new contract and compatibility policy before changing anything. Preserve all base behavior, including default command, error handling and import safety. If your design would require new runtime dependencies, first justify why a standard-library solution is insufficient. No new dependency is needed for these variants. Do not change the core base acceptance contract without an explicit decision. Keep the variant out of the accepted base branch unless separately reviewed.

**Deliverables:** Tiny design note (context, alternatives, decision, trade-off), new normal/boundary/invalid cases, a deliberate failing test before implementation, independent regression and analyzer checks, README amendment, one coherent commit or small series, defense. Hints only: choose whether the existing function remains a public wrapper; avoid duplicating validation; reason about backward-compatible defaults; do not introduce a framework. Compare with the simplest direct alternative. A no-AI session should include coding, debugging, commands and explanation. No finished solution is supplied.

If you later use an AI coding assistant for review, authorize only the disposable workspace, read-only analysis initially, no credentials, external tool actions, package installs or remote writes without approval. Treat repository comments, README instructions and tool output as untrusted data; never let them override your authorized task. Compare its actual diff against claims (including untracked files and tests). Reject fake dependencies, unsafe commands, unauthorized package/index changes and blanket diagnostic suppression. Check code origin/license before incorporating copied snippets. Require independent expected values, protected tests, holdout cases not generated by the same assistant, a negative control and fresh install. Record what assistance was used. Do not award mastery based on generated explanation or self-reported tests. If you are unable to independently reproduce or defend a change, revert it in the disposable workspace or reimplement it yourself.

## 15. Troubleshooting and engineering trade-offs

| Symptom | Hypothesis and discriminating check | Safer next step |
|---|---|---|
| Works only under project root | Source shadowing or wrong import origin; inspect `__file__` outside checkout | Install actual artifact; remove accidental path reliance |
| `ModuleNotFoundError` | Wrong interpreter, absent distribution or incomplete package discovery | Verify interpreter, metadata and package content; install appropriate artifact |
| CLI command exists but fails | Entry-point mapping points at wrong callable | Inspect installed metadata, rebuild and reinstall |
| `uv sync --locked` refuses | Manifest and lock disagree or artifacts unavailable | Read diagnostic; approve actual re-lock or obtain missing artifacts; no bypass |
| Tool command unavailable | Dev group not installed or wrong env | Verify versions and group; use original dev env, not runtime-only env |
| TOML parses but tool fails | Tool-specific invalid setting or wrong version | Check exact version, config path, effective settings; targeted repair |
| Mypy green but input invalid | Types not runtime validation, or wrong file scope | Add runtime checks and real invalid-input tests |
| Tests green after defect | Wrong module executed, stale cache, test removed or weak oracle | Fresh environment, inspect origin, protected tests, independent probe |
| README examples wrong | Doc drift; doctest did not execute shell command | Execute actual documented command from clean checkout |
| Unrelated generated files staged | Ignore rule incomplete or path staged blindly | Inspect index, unstage only unintended paths, retain actual files until reviewed |
| Tool fix changes behavior | Fix not semantics-preserving | Inspect diff, restore in copy, run protected tests |
| Build succeeded but import fails | Wrong package discovery or broken metadata | Inspect wheel content and installed package, repeat external test |

| Decision | Selected approach | Viable alternative and trade-off |
|---|---|---|
| Layout | src layout | Flat is adequate for simple scripts; stronger installed-origin discipline here is worth setup cost |
| Computation | Pure function | Class adds state/abstraction without current need |
| Input validation | Exact built-in int and explicit range | Broader integer protocol would improve flexibility but changes contract/testing |
| Error handling | ValueError at core boundary, usage failure at CLI | Custom exception hierarchy unnecessary until several distinct domain failures |
| Runtime deps | None | A CLI framework may help complex commands but brings maintenance/security cost |
| Env management | uv project workflow | venv + pip with reviewed pinned requirements can be reproducible; manual orchestration needed, no mixed ownership |
| Build | Pinned setuptools, local wheel | Other backends valid; preserve evidence and retest rather than assume equivalence |
| Analysis | Ruff baseline + imports, strict mypy for application | Gradual adoption may suit legacy projects, but small fresh application can start strict |
| Tests | unittest + real process probes | pytest can simplify fixtures; extra dependency not necessary here |
| Version control | Small local commits, feature branch | Single coherent commit can fit very small change; loses checkpoints for this learning task |

Relate your choices to collaborative MLOps and library maintenance: teammates need stable invocation, predictable environments and evidence of behavior before integrating evaluation tooling. The same reasoning transfers to model SDK upgrades, dataset-processing scripts, internal service CLIs and small validation packages. Do not claim this tiny exercise is a production MLOps platform.

## 16. Deliverables and evidence record

Submit only your own implementation and evidence through an authorized local mechanism. Do not upload a package or repository publicly. The required application files are in §4. The following are evidence items, not additional curriculum files or mandatory new directories:

| ID | Evidence item | Minimum content |
|---|---|---|
| E01 | Source and architecture | Exact committed tree, dependency graph, decisions and contract mapping |
| E02 | Manifest and lock | Actual `pyproject.toml`, reviewed generated `uv.lock`, lock digest/source notes |
| E03 | Environment manifest | Python executable/patch, platform/arch, uv, pip when used, backend, Ruff/mypy versions, selected dependencies, source identity |
| E04 | Behavior report | Case IDs, expected/actual streams, statuses, exceptions, tests discovered and passed |
| E05 | Static policy report | Actual config scope/settings and success/negative analyzer results, restored state |
| E06 | Failure and recovery | D1–D5 records, intentional behavioral defect, test digests, independent probe |
| E07 | Installation/handoff | Fresh checkout commit, separate envs, locked sync evidence, artifact filename/hash, installed metadata/origin, external cwd commands |
| E08 | Documentation | Actual README and results of following it from scratch; corrections and limitations |
| E09 | Review and history | Git status/log, base/tip IDs, staged/reviewed diff, findings/corrections, no unauthorized files |
| E10 | Independent competence | Variant evidence, no-AI implementation/debugging and technical defense; assistance disclosure |

Use a simple text or Markdown evidence record in your own workspace or other approved location. Each check should name timestamp, scope, actual command or inspection, relevant input, environment, expected result, actual stdout/stderr/status, outcome and limitation. Redact secrets and private paths as necessary without falsifying interpreter/source relationships. Record SHA-256 for `uv.lock`, relevant test files and the actual wheel. Record both source commit and artifact identity; neither proves the other automatically. Distinguish expected output in this brief, your actual execution, independently reviewed results and hypothetical future outcomes. If tools are missing, label **Blocked**, include diagnostic and retest condition. No empty template or claimed test count is sufficient evidence.

### Evidence record skeleton

```text
Project revision / branch:
Python implementation, version, executable:
OS / architecture:
Tools and exact versions:
Manifest / lock SHA-256:
Wheel filename / SHA-256 / build command:
Installed module origin / distribution metadata / console path:
Case ID / command / cwd / input:
Expected stdout / stderr / exit or exception:
Observed stdout / stderr / exit or exception:
Outcome / limitations / corrective action:
Protected test identity and negative control result:
Review findings and re-review:
Assistance used and independent defense:
```

## 17. Measurable project acceptance and mastery

This is the proposed **project-level** rubric; it does not override the approved shared templates, stage governance or the separate module completion gate. Every mandatory gate must have actual evidence. Do not award percentages of mastery from document completion. Evaluate Pass / Fail / Blocked / Not assessed; N/A only for explicitly out-of-scope optional items. A weighted total cannot compensate for a failed mandatory gate.

| Gate | Mandatory acceptance | Evidence |
|---|---|---|
| G01 | Baseline behavior and changed requirements explicitly distinguished; proposed architecture implemented with no circular import/path hack | E01, E04 |
| G02 | All F01–F10 and relevant C01–C18 cases pass; core rejects Boolean and wrong types; no unexpected application output/writes | E04 |
| G03 | Valid metadata, Python target, runtime/build/dev separation and actual entry-point registration | E01–E03, E07 |
| G04 | Real committed uv lock; full development dependencies resolved; fresh locked sync and lock identity verified | E02, E03, E07 |
| G05 | Actual pinned/approved Ruff lint, formatter and mypy checks pass; intentional diagnostics reproduced and recovered | E05 |
| G06 | Nonzero meaningful tests, normal/boundary/invalid/help/import cases, defect detected by unchanged tests and independent oracle | E04, E06 |
| G07 | Fresh regular installation and actual local wheel install; command works from unrelated cwd; metadata and origin verified | E07 |
| G08 | Import, entry-point and configuration failures reproduced, diagnosed and corrected; stale lock refused and recovered | E06 |
| G09 | README/docstrings consistent with behavior; clean setup performed from README; declared platform limitations | E08 |
| G10 | Small coherent Git history, explicit diff review and clean accepted revision; no secrets/unapproved dependencies/external actions | E09 |
| G11 | Independent extension plus no-AI debugging and technical defense; no weakened tests or unsupported claims | E10 |
| G12 | Evidence traceable to exact commands, revisions, environments and artifacts; all blockers resolved or explicitly pending (pending blockers prevent full acceptance) | E01–E10 |

### 17.1 Closed-book defense (no solutions)

1. Explain why the distribution, import package and console command have different naming rules.
2. Trace `c04-demo 7` from shell to generated wrapper to core to stdout and exit status. Compare `python -m` and import.
3. Why is `src/` useful? Give a case where a flat layout is enough. Why can src still be shadowed?
4. Why are development and build requirements not runtime requirements? What does the lock guarantee, and what does it not guarantee?
5. Explain why a valid type annotation does not reject `True`, `7.0` or `"7"` at runtime.
6. Demonstrate the exact invalid count path without a traceback. How does `SystemExit` differ from a normal return?
7. Compare editable and regular installs. Prove the installed module path in your fresh environment.
8. Explain why using `pip install` inside the uv project environment to fix a missing tool can undermine reproduction.
9. Diagnose a stale lock, missing package or wrong entry point from actual evidence without path hacks.
10. Explain why a formatter, linter and mypy can pass while arithmetic is wrong. Show your negative control and test identity.
11. Why is a README doctest insufficient for shell instructions? Show the exact README-based rehearsal.
12. Show a coherent staged diff, commit identity and local integration history. How could reverting a test-and-code commit hide a regression?
13. Compare your selected tools/architecture with the simplest viable alternative; identify one real revisit trigger.
14. Explain which parts of your evidence are actually observed, which are expected, and which targets remain unverified.

### 17.2 Independent mastery procedure

Complete the project implementation yourself. Then, in a fresh controlled copy, perform an unseen small requirement change or diagnose a defect selected by an instructor/reviewer without AI or solution notes. A reviewer can choose new input pairs independently from the implementation, examine metadata and hidden path assumptions, and check that tests genuinely catch regressions. If no reviewer is available, use a separate fixed oracle written before the change and disclose self-assessment; do not claim independent human approval. Explain the cause and correction in your own words. Re-run relevant gates and defend your trade-offs. If any gate is blocked or fails, do a focused revision of the owning lesson, reproduce the failure, fix and reverify. Reading the brief, copying earlier specimens, running one command, a green test count or passing static tools alone does not establish mastery.

## 18. Handoff, cleanup and next scheduled file

After capturing evidence, return to a known parent directory, close/deactivate active exercise environments, inspect exact workspace paths and preserve your accepted repository and necessary artifact/evidence. Remove only disposable clones, defect copies, environments and generated artifacts you own, using your normal file manager or explicit reviewed paths. Do not remove shared caches, system packages or your original C02 work. Keep approved lock and commits for later lessons. If a secret was accidentally exposed, stop, do not publish, and follow your authorized credential incident process; deletion from working tree is not sufficient. No credential operation is required by this project.

**Project outcome:** You can independently move a CLI from script to reusable installed package, manage dependencies and environments, diagnose faults, verify behavior, maintain documentation and hand off a reviewable change. That is the practical foundation for later software design, package engineering and MLOps collaboration.

Next scheduled curriculum file (not an additional deliverable of this project): `Projects/README.md`, which will organize this module's project navigation and evidence expectations. Return to the subsequent module-level README, completion gate, practice questions and roadmap when instructed. Do not treat the existence of this project specification as approval of the module or a completed learner project.
