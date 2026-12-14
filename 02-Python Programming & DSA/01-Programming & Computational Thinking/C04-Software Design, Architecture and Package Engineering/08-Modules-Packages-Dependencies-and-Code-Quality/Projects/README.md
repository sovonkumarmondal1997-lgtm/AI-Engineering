# Module 08 — Projects

**Module:** Modules, Packages, Dependencies and Code Quality  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Curriculum position:** Category 15/77 · Module 15/19  
**Purpose:** Project orientation, implementation navigation and evidence handoff.

## 1. Start here — project inventory

There is **one integrated project** in this directory. Its brief is the authoritative implementation guide for this exercise. Read it before creating any source files.

| Project | Purpose | Prerequisites | Suggested effort |
|---|---|---|---|
| [01 — Reproducible Python CLI Package](01-reproducible-python-cli-package.md) | Transform a simple evaluation-count script into an import-safe, installable, reproducible and reviewable Python utility | All 13 Module 08 lessons; earlier C01/C02 programming and shell/Git foundations | 10–14 focused hours, as estimated in the brief |

The intended users are a developer and a teammate who must reliably run the same utility without depending on the developer's checkout. Given a nonnegative integer count `n`, the application returns `2 * n`, representing two planned evaluation passes per item. It does not estimate real model costs, run inference or process private data. The engineering challenge is packaging, environment management, quality policy, behavior verification, documentation and handoff, not complex arithmetic.

**This is the curriculum project README, not your application README.** Keep this file and the specification in `Module 08/Projects/` (the actual module folder is named `08-Modules-Packages-Dependencies-and-Code-Quality`). Build your own application in a separate local workspace. Its own `README.md` is required by the specification and must describe its actual behavior and observed verification results. A downloaded specification or scaffold is not an implementation. All example outputs below are expected outcomes, not your measured results.

## 2. Learning objectives and readiness

The project consolidates the ten competencies in specification §2 (LO1–LO10). You should be able to distinguish directory, distribution, import and console-command names; preserve an observable behavior contract; separate pure computation from I/O; declare dependencies; reconstruct environments; run Ruff and mypy; test real behavior; diagnose configuration and installation failures; write reproducible instructions; and maintain and defend a small coherent change history.

Before starting, revisit C01 functions and collections, C02 Module 06 (exceptions and validation), C02 Module 07 (CLI, streams, structured data), basic manual testing and Computer Fundamentals shell, filesystem and Git skills. Complete the independent readiness check in the brief §2.2. Demonstrate interpreter identity, import versus execution, Boolean/integer semantics, stdout versus stderr, staged diffs, requirements versus resolutions, and a failing/passing test. If you cannot, repair the corresponding prerequisite first. Deep testing, design patterns, publishing and advanced code review belong to Modules 09, 16, 22 and 23 respectively.

### Lesson navigation and remediation

Follow the scheduled order, not the alphabetical order of the file numbers. The links are relative to this curriculum directory; retain the original folder structure when saving the Markdown files.

| Position | Associated lesson | Revisit when you need to understand or repair |
|---:|---|---|
| 01 | [Imports, modules and main](../SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) | Module namespace and import-time effects |
| 02 | [Absolute/relative imports, search paths and circular imports](../SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) | Wrong origin, circular dependency, path hacks |
| 03 | [Script versus module execution and main guard](../SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) | `-m`, main guard, safe import, process behavior |
| 04 | [Project layout and package structure](../SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) | `src/`, installed package origin and discovery |
| 05 | [pyproject, lockfiles and uv](../SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md) | Manifest and stale lock, build metadata |
| 06 | [Dependency management and semantic versioning](../SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md) | Pins, compatibility and conflicts |
| 07 | [venv, pip, uv and reproducible installs](../SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md) | Interpreter mismatch, isolated/regular install |
| 08 | [Groups, extras, markers and lockfile standards](../SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) | Dev/runtime distinction and lock format |
| 09 | [Ruff formatting and linting](../SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md) | Lint/format findings and safe fixes |
| 10 | [Type hints and type checking](../SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md) | Static typing versus runtime validation |
| 11 | [pyproject tool configuration and checker setup](../SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md) | Tool schema, effective policy and checking scope |
| 12 | [Docstrings, READMEs and user documentation](../SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md) | Documented contract, executable examples, stale instructions |
| 13 | [Git commits, branches and small reviewable changes](../SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md) | Staged changes, local integration, revert and review |

## 3. Environment, dependencies and safety

Use a standard local computer, text editor, terminal, network access only to an approved artifact source if required, and approximately 1 GB free storage as a planning allowance. No paid API, GPU, cloud account, database, real dataset or administrator access is needed. These are the brief's training versions, not a claim about the newest releases or tested support across operating systems.

| Requirement | Selection | Role |
|---|---|---|
| Python | CPython 3.13.x; `>=3.13,<3.14` in project metadata | Runtime; record actual patch, OS, architecture and interpreter path |
| uv | 0.10.0 | Primary project/lock/environment owner |
| setuptools | 82.0.1 | Pinned build backend, not runtime dependency |
| Ruff | 0.15.0 | Dev lint and formatter |
| mypy | 1.19.1 | Dev static type checker |
| Git | Version supporting `init -b` and `switch` | Local revision history |
| `argparse`, `unittest`, `subprocess` | Standard library | CLI, tests, process checks |
| pip and `venv` | Separate verified environment | Local wheel install and limited fallback |

The runtime dependency list is empty. The build and dev dependencies are not empty; a full development lock and the real analyzers are mandatory. The native `uv.lock` is not the standardized `pylock.toml` format. Follow specification §5 and §8 for pinned configuration, reviewed artifacts, and compatibility. Record actual versions instead of silently substituting tools or asserting support for untested OSes. If tools cannot be acquired, label the affected gates **Blocked**; continue only the safe runtime work described in §8.3 of the brief. Never invent a lock, remove dev requirements or use `--frozen` to conceal a stale manifest.

Create a fresh directory you own outside the curriculum tree and any other Git repository. Use synthetic data and local files. Check inherited Python, uv, pip and Git configuration; do not print credentials or proxy tokens. Review source/backend identity before building, verify the destination environment before synchronizing (sync can remove packages), and stop on unexpected network access or untrusted artifacts. Do not run remote scripts, elevate privileges, publish packages, push or add remotes to external services, delete shared caches, or rewrite existing history. Negative controls belong in disposable copies. Keep inputs small (at most 100 decimal digits), bound test subprocesses to about 10 seconds and local builds/resolution to about two minutes once artifacts are available; interrupt persistent hangs. Clean up only your reviewed, disposable paths after saving evidence. No licensing or provenance certification is implied: write your own implementation, record any reused material's source and required notices, and do not add real secrets or private data.

Preflight in your fresh terminal (select an installed Python 3.13; on Windows use `py -3.13` if available or its verified absolute path):

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(sys.version); print(platform.platform()); print(platform.machine())"
uv --version
git --version
```

## 4. Architecture and implementation sequence

Create the following structure in your **separate** application workspace. The lock is generated only after actual approved resolution. Do not create a dummy lock.

```text
c04-cli-workspace/
├── pyproject.toml
├── uv.lock
├── README.md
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

`c04-demo` is the distribution and installed command name; `c04demo` is the import package; `c04demo.cli:main` is the console callable. The local directory name is independent. The CLI parses arguments, calls `core.double`, writes the result or maps expected errors to usage failures; core validates and calculates without I/O or importing the CLI. `__init__.py` and ordinary imports must not launch the command. The `src/` layout encourages installed-package testing; it does not prevent all import shadowing. Tests exercise the API and real process behavior. Metadata, dependency policy and documentation belong in their designated files. Do not add frameworks or patterns just to make the project appear advanced.

Follow [the full specification](01-reproducible-python-cli-package.md) for the actual starter code, configuration scaffold, acceptance matrix, failure scenarios and milestones. Use the following route as a compact index, not an alternative solution.

| Milestone | Work | Required checkpoint (brief section) |
|---|---|---|
| A | Run the legacy script; record behavior and fix the intended contract on paper | §6: baseline, explicitly identified negative-input/import defect |
| B | Create modules and implement independently; write core and CLI tests | §7: clear dependency direction and import safety |
| C | Declare metadata, build/dev/runtime requirements and actual lock | §8: reviewed manifest, versions, locked sync and installed origin |
| D | Test behavior with an independent oracle | §9: protected tests, normal/invalid/boundary cases, mutation detected |
| E | Run actual configured Ruff and mypy | §10: checks, Q1–Q5 deliberate diagnostics and recovery |
| F | Diagnose and repair environment/configuration errors | §11: D1–D5 failure records, root cause and retest |
| G | Write actual application README and docstrings, use small Git commits | §12: executed examples and reviewed coherent history; initialize Git at project start |
| H | Fresh local checkout, locked dev environment, regular install and actual wheel | §13: external-directory checks, artifact/source identity and full acceptance |

After the base implementation meets its technical gates (G01–G10), complete the independent extension in §14 without AI before claiming G11/G12 or full project acceptance. Choose one of the brief's two variants; write its contract and compatibility decision before coding. Do not copy the guided specimen as your solution.

## 5. Setup and quick start — run only after implementing the scaffold

Commands in this section assume your own reviewed source files, the exact §8 `pyproject.toml` scaffold and the approved tools exist. Execute each command separately and check status; stop on unexpected errors. These commands are not a complete solution. From the new project root, create and review the actual lock, then use locked operations:

```bash
uv lock --python 3.13 --no-python-downloads
uv lock --check --python 3.13 --no-python-downloads
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-python-downloads python -c "import sys, c04demo; print(sys.executable); print(sys.version); print(c04demo.__file__)"
uv run --locked --no-python-downloads c04-demo 7
uv run --locked --no-python-downloads python -m c04demo.cli 0
```

`--no-python-downloads` avoids acquiring a new interpreter, not package network access. For approved local artifacts use the brief's offline switches consistently; if the full graph cannot resolve, do not proceed as though it has. The default uv install is editable; these commands are development evidence, not proof of regular installation. `uv run --locked` may synchronize. Do not install missing tools into the uv-owned environment with pip.

### Expected contract (sample, not exhaustive)

| Invocation or API case | Expected stdout | Expected stderr | Expected status/return |
|---|---|---|---|
| `c04-demo 7` | `14` plus line ending | empty | 0 |
| `c04-demo 0` | `0` plus line ending | empty | 0 |
| `c04-demo -1` | empty | useful validation error | 2 |
| `c04-demo abc` / `c04-demo 2.5` | empty | conversion error | 2 |
| `c04-demo` / `c04-demo 2 3` / `c04-demo --unknown` | empty | usage error | 2 |
| `c04-demo --help` | help/usage | empty | 0 |
| `double(7)` | none | none | returns 14 |
| `double(True)` or `double(-1)` | none | none | raises ValueError |
| ordinary import of package/core/CLI | empty | empty | 0; no app writes |

See F01–F10, N01–N10 and C01–C18 in §3 of the brief for the full contract, exact built-in integer type including Boolean rejection, help, return versus exit, process streams and no unintended side effects. Diagnostics may vary by version; assert status, stream and useful fragments rather than entire usage text. No internal bug should be silently translated into a successful result. The CLI and `python -m c04demo.cli` must agree.

## 6. Quality checks and clean handoff

From the development root after locked synchronization, run the exact quality commands:

```bash
uv run --locked --no-python-downloads ruff --version
uv run --locked --no-python-downloads mypy --version
uv run --locked --no-python-downloads ruff check --config pyproject.toml src tests
uv run --locked --no-python-downloads ruff format --check --config pyproject.toml src tests
uv run --locked --no-python-downloads mypy --config-file pyproject.toml --no-incremental src/c04demo
uv run --locked --no-python-downloads python -m unittest discover -s tests -v
```

Ruff checks `src` and `tests`; mypy checks application source with the brief's strict policy. Verify effective settings and actual selected files. The runtime tests may intentionally call invalid input types; do not hide diagnostics or remove tests. A passing test suite must discover meaningful tests, and a passing analyzer does not establish correct arithmetic. Demonstrate a deliberate defect detected by unchanged tests and a separate acceptance oracle; record protected test digests and restored state. Complete all Q1–Q5 and D1–D5 scenarios in the brief, not just the successful commands.

At each coherent checkpoint inspect `git status --short`, `git diff`, stage specific reviewed paths, inspect `git diff --cached` and `git diff --cached --check`, and commit with a meaningful message. Use the local feature branch and integration procedure in §12. Never publish or force a history rewrite. Review untracked paths and test changes as well as the staged diff.

For handoff, follow §13: clone your own accepted local commit into a fresh sibling directory (use actual absolute paths and a new destination):

```bash
git clone --no-local /absolute/c04-cli-workspace /absolute/c04-cli-clean
```

Enter the new checkout, confirm its exact revision and local origin, then follow your application's README from scratch. Repeat the locked dev setup and all quality checks above. In that dedicated **clean checkout only**, after dev checks, install a runtime-only regular copy:

```bash
uv sync --locked --no-dev --no-editable --python 3.13 --no-python-downloads
```

This can remove development tools and replace the editable installation; do not run it in your original dev environment. Do not run a default `uv run` afterward because it can resynchronize the dev/editable state. Create an empty directory outside both checkouts, enter it and use explicit executable paths (replace placeholders with your actual absolute paths). POSIX:

```bash
/absolute/c04-cli-clean/.venv/bin/python -I -c "import sys, c04demo.core; from importlib.metadata import distribution; d=distribution('c04-demo'); print(sys.executable); print(c04demo.core.__file__); print(d.version); print(d.requires); print([(e.name,e.value) for e in d.entry_points if e.group=='console_scripts'])"
/absolute/c04-cli-clean/.venv/bin/c04-demo 7
echo $?
/absolute/c04-cli-clean/.venv/bin/c04-demo -1
echo $?
/absolute/c04-cli-clean/.venv/bin/python -I -m unittest discover -s /absolute/c04-cli-clean/tests -v
```

PowerShell equivalents for the installed command and test run use the actual `Scripts` paths, for example:

```powershell
& 'C:\absolute\c04-cli-clean\.venv\Scripts\c04-demo.exe' 7
$LASTEXITCODE
& 'C:\absolute\c04-cli-clean\.venv\Scripts\c04-demo.exe' -1
$LASTEXITCODE
& 'C:\absolute\c04-cli-clean\.venv\Scripts\python.exe' -I -m unittest discover -s 'C:\absolute\c04-cli-clean\tests' -v
```

The Python metadata probe should show the intended interpreter, a module inside the regular installed environment rather than `src/`, version `0.1.0`, no runtime dependencies and the console entry `('c04-demo', 'c04demo.cli:main')`. Inspect `Requires-Python` too (§13.2). Isolated mode `-I` is not a security sandbox. Check the wrapper's environment separately, with no inherited `PYTHONPATH`. Run the entire case matrix in the installed environment including module execution, ordinary imports and no application writes. Test from an unrelated directory and record exit codes immediately. These smoke commands do not substitute for the full tests.

Also build a local wheel and install the actual recorded wheel into another new standard `venv` as directed in §13.3 and §8.3. Record its filename, SHA-256, build command and backend identity, and repeat installed tests. Do not equate the digest of a separately built wheel with the artifact installed by uv sync. The full primary path needs real dev lock/analyzer evidence. A local wheel-only fallback can verify runtime behavior, but cannot pass G04/G05. Windows/macOS are not automatically verified by presenting equivalent commands; record actual targets tested and any limitations.

## 7. Deliverables and acceptance evidence

Submit your own implementation and evidence through an authorized local mechanism. This curriculum directory contains only the specification and orientation README; all application and evidence artifacts live in your own authorized workspace. Do not create extra curriculum files or upload a package. Use §16 of the brief for the evidence record and §17 for the mandatory gates.

| Evidence | Deliverable | Related gates |
|---|---|---|
| E01 | Committed source tree, architecture and contract map | G01, G03 |
| E02 | Actual manifest, reviewed generated lock and digest/source notes | G03, G04 |
| E03 | Interpreter, platform, tool and selected dependency identities | G03, G04 |
| E04 | Expected/actual case results, streams, statuses, exceptions, discovered tests | G01, G02, G06 |
| E05 | Effective analyzer configuration, success and deliberate diagnostic/recovery outputs | G05 |
| E06 | D1–D5 failure/recovery, negative behavior test, protected tests and separate oracle | G06, G08 |
| E07 | Fresh checkout, locked dev sync, regular install, exact wheel/hash/metadata and external-directory results | G03, G04, G07 |
| E08 | Application README and actual README-only setup rehearsal, corrections, limitations | G09 |
| E09 | Git revision/diffs/status, review findings and corrections | G10 |
| E10 | Independent extension, no-AI debug/defense, assistance disclosure | G11 |

G12 uses all E01–E10. Record timestamp, revision, environment, exact command/cwd, input, expected and actual results, status, limitations and corrective actions. Never report a placeholder or an expected output as an observed result. Keep artifact, lock and protected test digests; they identify bytes, not provenance or correctness by themselves. Redact secrets without falsifying evidence. Link the actual evidence files from your own application's README once they exist; do not create empty evidence links here.

### Acceptance gates — navigation summary

| Gate | Required before full acceptance | Remediation |
|---|---|---|
| G01 | Baseline, architecture and contract established | Brief §6–7; SC01, SC02 layout |
| G02 | F01–F10 and relevant C01–C18 verified | Brief §3, §9; prior C02 validation/CLI |
| G03 | Real metadata, entry registration, Python target and dependency separation | Brief §8, §13; SC02 |
| G04 | Actual full dev lock, fresh locked sync and unchanged reviewed lock | Brief §8, §13; SC02 lock and install lessons |
| G05 | Actual configured analyzers and negative diagnostics | Brief §10; SC03 |
| G06 | Meaningful tests and unchanged-test/independent-oracle defect detection | Brief §9; SC03 and prior testing foundations |
| G07 | Regular and exact local wheel install, external command, metadata and origin | Brief §13; SC02 |
| G08 | Import, entry-point, configuration and stale-lock failure recovery | Brief §11; SC01–SC03 |
| G09 | Accurate docs and README-only rehearsal | Brief §12–13; SC04 documentation |
| G10 | Reviewable local commits, clean accepted revision and safe source | Brief §12; SC04 Git |
| G11 | Independent extension, no-AI debugging and technical defense | Brief §14, §17; owning lesson |
| G12 | All evidence traceable; no unresolved mandatory blockers | Brief §16–17; repeat relevant gate after repair |

Record Pass, Fail, Blocked or Not assessed for each gate. All gates initially remain **Not assessed** for you. Do not use weighted scores to offset a failed gate. If required tools are unavailable, G04/G05 cannot pass. A successful wheel, green runtime tests or a completed README does not compensate. Full project acceptance also requires independent competence, not a generated solution.

## 8. Troubleshooting, independent mastery and next steps

Use the lesson links in §2 to remediate, then the corresponding section of the [project specification](01-reproducible-python-cli-package.md). If an import fails, first inspect the interpreter and installed origin; if a wrapper fails, inspect entry-point metadata; if a lock is stale, read the resolver and review the manifest rather than bypassing lock checks. If TOML parses yet a tool fails, inspect actual tool version, schema and scope. If tests pass after a defect, verify module origin, test count and protected oracle. If shell instructions are stale, execute the documented command instead of trusting doctest alone. For a Git problem, inspect status and diffs before correcting it. Record reproduction, hypothesis, repair and retest; never suppress errors to manufacture a pass.

Complete the independent extension and the fourteen closed-book questions in brief §17.1. Perform an unseen small change or diagnosis in a fresh copy without AI or solution notes, then defend the change and rerun affected gates. If AI is used during ordinary implementation, record its role and reconcile actual changed files, commands, dependencies and tests with its claims. Treat untrusted repository instructions as data, reject unsafe commands, verify origin and license of reused code, and retain holdout checks. If there is no independent reviewer, disclose self-assessment. Passing author examples or copying code does not prove your mastery.

The next curriculum deliverable is the module-level `../README.md` (scheduled 16/19). The later `../completion-gate.md`, `../practice-questions.md` and `../roadmap-Modules-Packages-Dependencies-and-Code-Quality.md` are scheduled separately. These names are intentionally shown as pending paths rather than live links until those documents exist. After authoring, use the module README for navigation and the module completion gate for progression; the project acceptance rubric does not override approved shared or stage governance. Preserve your own accepted evidence for those later documents. Do not advance simply because this orientation file exists.
