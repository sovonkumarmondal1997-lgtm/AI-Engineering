# Module 08 — Modules, Packages, Dependencies and Code Quality

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Curriculum file position:** Category 16/77 · Module 16/19  
**Audience:** Learners who can write basic Python programs and are learning to organize, install, verify and maintain them as software projects.

## 1. Start here — purpose and outcomes

A script that runs on its author's computer is not automatically a reliable software project. A teammate needs a predictable way to import its reusable functions, install its command, reproduce its environment, check its code, understand its interface and review changes. Module 08 teaches the transition from individual Python scripts to small maintainable packages with repeatable development workflows. It is the first module of C04 and builds on the earlier programming and computational thinking foundations. It prepares you for design principles, API design, package distribution and code review without requiring you to build a complex application.

By the end of the module, demonstrate that you can independently:

1. Explain how Python imports, initializes and caches modules; diagnose name collisions and circular imports.
2. Distinguish running a file, running a module and importing a package; avoid unintended execution on import.
3. Choose a suitable project layout, separate computational logic from CLI I/O and identify the actual imported file and interpreter.
4. Declare project metadata and dependency requirements, resolve a graph, distinguish compatibility policy from version syntax and justify pins or ranges.
5. Reproduce a selected environment; explain build, runtime and development dependencies, extras, groups, markers and the limitations of a lockfile.
6. Apply actual formatting, linting and static type-checking tools, explain their scope and demonstrate that independent behavior tests detect faults the tools cannot guarantee to detect.
7. Write accurate docstrings and reproducible setup instructions, inspect diffs and create focused local commits; correct mistakes without unauthorized history rewriting.
8. Build, install, test and hand off a small Python CLI in a fresh environment; run it from an unrelated directory without relying on the checkout or path hacks.
9. Diagnose controlled import, dependency/lock, configuration and validation failures; recover and record the observed result.
10. Implement and defend a new small change without AI or a copied solution, and distinguish observed evidence from assumptions.

The intended exit artifact is a `src/`-layout Python project with a real installed command, reviewed and locked development environment, documented API and workflow, actual quality checks and tests, and a reviewable local history. These are learning objectives, not evidence that your project or module has already passed.

**Scope boundaries:** Local packaging and installation, basic typing and lint configuration, documentation and small Git changes are core. Comprehensive testing and debugging belong to Module 09 and advanced test architecture to Module 20. Design patterns, SOLID and detailed library API design belong to Module 16; release-quality wheels, source distributions, publishing and provenance to Module 22; codebase investigation, regression bisection and advanced refactoring/review to Module 23. Do not introduce dependency-injection frameworks, plugin systems, containers, Kubernetes, a cloud service, a database or a model-training pipeline just to complete this module. No publishing is required.

## 2. Original curriculum structure and file responsibilities

This is the **module-root README**, not the [project orientation README](Projects/README.md), and not your future application's own README. Keep all curriculum files in their original locations. There are 19 Markdown files: 13 technical lessons in four subcategories, one project specification, one project orientation file and four module-root supporting files (including this README). Numbered filenames are original identifiers, not the order in which all topics are studied. Do not renumber or move them.

```text
08-Modules-Packages-Dependencies-and-Code-Quality/
├── SC01-Modules-Imports-and-Execution/
│   ├── 01-imports-modules-and-main.md
│   ├── 02-absolute-relative-imports-module-search-path-and-circular-imports.md
│   └── 03-script-vs-module-execution-and-main-guard.md
├── SC02-Project-Layout-Environments-and-Dependency-Management/
│   ├── 04-project-layout-and-package-structure.md
│   ├── 05-pyproject-lock-files-and-uv.md
│   ├── 06-dependency-management-and-semantic-versioning.md
│   ├── 08-venv-pip-uv-and-reproducible-install-workflows.md
│   └── 13-dependency-groups-extras-environment-markers-and-lockfile-standards.md
├── SC03-Linting-Typing-and-Tool-Configuration/
│   ├── 07-ruff-formatting-and-linting.md
│   ├── 09-type-hints-and-type-checking.md
│   └── 11-pyproject-tool-config-and-basic-type-checker-setup.md
├── SC04-Documentation-and-Version-Control-Habits/
│   ├── 10-docstrings-readmes-and-user-documentation.md
│   └── 12-git-commits-branches-and-small-reviewable-changes.md
├── Projects/
│   ├── 01-reproducible-python-cli-package.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Modules-Packages-Dependencies-and-Code-Quality.md
```

### 2.1 Subcategory navigation

| Subcategory | Responsibility | Entry point |
|---|---|---|
| `SC01-Modules-Imports-and-Execution/` (3) | Python import and execution semantics; establish a correct mental model before splitting code. | [Imports, modules and main](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) |
| `SC02-Project-Layout-Environments-and-Dependency-Management/` (5) | Installable project structure, reproducible dependency graphs and environments. | [Project layout](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) |
| `SC03-Linting-Typing-and-Tool-Configuration/` (3) | Distinct source-quality checks and effective project-level tool policy. | [Ruff](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md) |
| `SC04-Documentation-and-Version-Control-Habits/` (2) | Communicate contracts, reproduce setup, maintain and review small changes. | [Documentation](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md) |
| `Projects/` (2) | Integrate all lessons in one independently implemented CLI package; orient and verify handoff. | [Project orientation](Projects/README.md) |
| Module root (4) | Orientation, learning plan, assessment and progression evidence. | This README; subsequent supporting files below. |

### 2.2 Complete file navigation in scheduled order

Each link targets its exact relative filename. The last three supporting documents are planned paths in the original tree: **not yet supplied at this curriculum step**. Those links will resolve when their files are created in the correct locations. Do not create empty substitutes or use this README as a replacement completion gate. All other rows point to the corresponding learning or supporting file.

| Position | File | What it teaches or organizes | Required practice or use |
|---:|---|---|---|
| 01/19 | [Imports, modules and main](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) | Explain names, namespaces, caching and import-time execution. | Move a function into a module, inspect its identity and prove an ordinary import is quiet. |
| 02/19 | [Absolute/relative imports, search paths and circular imports](SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) | Explain absolute/relative imports, module search path, shadowing and circular imports. | Reproduce a wrong import or cycle; fix the dependency structure, not the symptom with path hacks. |
| 03/19 | [Script vs module execution and main guard](SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) | Distinguish direct script, module execution and ordinary import. | Compare process results for `-m`, direct execution and import; guard CLI execution. |
| 04/19 | [Project layout and package structure](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) | Separate project root, import package, distribution and environment; compare flat and src layouts. | Construct a small src-layout package, install it, verify origin and diagnose missing resources. |
| 05/19 | [pyproject, lockfiles and uv](SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md) | Distinguish build metadata, project metadata, tool config, resolution and lock. | Resolve a local graph, inspect the lock, reproduce a stale lock and reconstruct an environment. |
| 06/19 | [Dependency management and semantic versioning](SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md) | Distinguish SemVer compatibility policy from PEP 440 ordering and specifiers. | Compare versions, solve a dependency conflict by changing a supported requirement and test an upgrade. |
| 07/19 | [venv, pip, uv and reproducible installation](SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md) | Identify interpreters, venv, pip and uv workflow ownership. | Compare regular/editable installations; reconstruct a fresh environment from reviewed requirements or lock. |
| 08/19 | [Dependency groups, extras, environment markers and lockfile standards](SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) | Distinguish development groups from public extras; interpret markers and native vs standardized locks. | Select profiles, inspect metadata and marker outcomes, and check artifact hashes without claiming universal portability. |
| 09/19 | [Ruff formatting and linting](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md) | Distinguish formatter, linter and runtime correctness. | Run Ruff checks, inspect diagnostic/rule scope and review fixes; test behavior before and after. |
| 10/19 | [Type hints and type checking](SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md) | Explain annotations, type inference, runtime validation and stub contracts. | Annotate a CLI, run an actual checker, reproduce type and runtime faults independently. |
| 11/19 | [pyproject tool configuration and basic checker setup](SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md) | Separate TOML syntax, tool-schema acceptance, effective policy and results. | Configure Ruff and mypy in the project, verify discovery and demonstrate each quality gate catches its intended defect. |
| 12/19 | [Docstrings, READMEs and user documentation](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md) | Document contracts, usage, environment, error behavior and limitations. | Write and test docstrings, reproduce README shell commands and repair stale documentation. |
| 13/19 | [Git commits, branches and small reviewable changes](SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md) | Explain working tree, index, commit and branch; review coherent changes. | Make separate documentation and code/test commits, compare staged diffs, resolve a local conflict and rehearse revert. |
| 14/19 | [Reproducible Python CLI Package](Projects/01-reproducible-python-cli-package.md) | Integrate all 13 lessons in one installed, reproducible CLI project. | Independently implement, test, diagnose, document and hand off the package according to the brief. |
| 15/19 | [Project orientation README](Projects/README.md) | Orient the learner to the project, milestones and evidence. | Use the project README to locate the brief, plan work and map acceptance gates to artifacts. |
| 16/19 | [Module orientation README](README.md) | Orient the learner to the module scope, sequence and dependencies. | Locate the next lesson, select the correct workspace and understand the exit requirements. |
| 17/19 | [Module completion gate](completion-gate.md) — planned | Define the module-level evidence-based competency gate. | Pending scheduled document: use the project brief for project acceptance until the module gate is supplied; no module approval yet. |
| 18/19 | [Practice questions](practice-questions.md) — planned | Provide retrieval, code prediction and independent modification assessment. | Pending scheduled document: use lesson assessments meanwhile, then attempt the module questions closed-book. |
| 19/19 | [Module learning roadmap](roadmap-Modules-Packages-Dependencies-and-Code-Quality.md) — planned | Provide the detailed prerequisite-aware learning plan and core/revisit depth. | Pending scheduled document: use the sequence in this README and the parent C04 roadmap for now. |

## 3. Prerequisites and independent readiness check

The parent roadmap requires Python functions, exceptions, CLI and filesystem knowledge, plus basic Git and terminal skills. In the broader curriculum, reuse C01 function/name/collection foundations and C02 Modules 06 (exceptions and validation) and 07 (CLI, streams and filesystem work). Familiarity with simple manual and automated checks is useful; this module introduces practical `unittest` use without requiring the complete later testing module. Revisit Computer Fundamentals for command-line and Git basics. No OOP frameworks, advanced DSA, AI models or cloud credentials are prerequisites.

Before opening lesson 01, attempt these small tasks in a local scratch directory without AI. They are readiness diagnostics, not a separate project or a new graded gate.

| Prerequisite | Demonstrate | If blocked |
|---|---|---|
| Python functions and values | Write a function accepting a number and returning a value; distinguish printing, returning and raising. | Revisit C01 functions and control flow. |
| Types and validation | Explain why input text needs parsing; distinguish `True`, `7`, `7.0`, `"7"` and `None`. | Revisit C01 types and C02 exception handling. |
| Errors and CLI | Parse one input; distinguish stdout, stderr and a nonzero exit status. | Revisit C02 Modules 06–07. |
| Filesystem and terminal | Create a new practice directory, locate the current working directory and invoke Python from it. | Revisit Computer Fundamentals and CLI/file exercises. |
| Interpreter identity | Identify the interpreter used by your terminal, not merely your editor's selected interpreter. | Revisit environment/terminal basics; lesson 08 expands the mechanism. |
| Git basics | Initialize only an owned scratch repository, inspect status and explain staged versus unstaged edits. | Revisit Git foundations; lesson 12 develops professional habits. |
| Basic verification | State expected normal, boundary and invalid cases; run a check that fails when a deliberate fault is introduced. | Revisit manual checking and the basic test examples in these lessons. |

Record the result as ready, revisit or blocked. Repair missing prerequisites before the dependent exercise. If a tool is missing, distinguish a tooling blocker from a conceptual gap; do not pretend either has been resolved. Work through one scheduled lesson at a time, completing its exercises and evidence before moving on. A generated curriculum candidate does not authorize you to skip a failed prerequisite or a required competency.

## 4. Recommended learning sequence

Follow the schedule in §2.2: filename order `01 → 02 → 03 → 04 → 05 → 06 → 08 → 13 → 07 → 09 → 11 → 10 → 12`, then the integrated project. This is consistent with the parent roadmap's recommendation to learn import/layout fundamentals first, dependency resolution before advanced dependency selection, and Ruff and typing before consolidated configuration. Begin documenting and practicing small Git changes as soon as you have files; the dedicated documentation and Git lessons consolidate those habits later. The curriculum authoring positions of support files are not a requirement that you study the project before reading orientation documents.

| Phase | Scheduled lessons | Core activity | Evidence checkpoint before advancing |
|---|---|---|---|
| A — Understand execution | 01–03 | Split reusable functions from execution; inspect namespaces, paths and main guard. | Fresh-process import has no application side effects; diagnose a wrong path or circular import; explain why `-m` differs from a direct file invocation. |
| B — Make it installable | 04–06 | Choose layout; declare project metadata; reason about requirements and compatibility. | Inspect installed origin and dependency graph; demonstrate a real resolver conflict and supported correction. |
| C — Reproduce selected environments | 07–08 (files 08, 13) | venv/pip/uv; editable vs regular installation; dependency profiles; lockfile formats. | Fresh-environment reconstruction, stale-lock refusal, dependency selection and documented artifact integrity limits. |
| D — Establish quality policy | 09–11 (files 07, 09, 11) | Formatter, linter, type checker, project configuration. | Actual intended tools pass; intentional defects are detected; behavior tests remain independent; missing tools block acceptance. |
| E — Communicate and review | 12–13 (files 10, 12) | Accurate docstrings, README rehearsal, focused commits and local recovery. | A reproducible command, corrected stale example, staged diff, meaningful history and controlled revert. |
| F — Integrate and defend | Project 01 | Implement a new package, build/install, test, debug and document it. | E01–E10 evidence and G01–G12 project gates, plus independent change/defense. |
| G — Consolidate | Module assessment documents | Closed-book questions, transfer exercises, remediation and competency review. | Actual module completion gate satisfied; do not proceed on a project pass alone. |

For every lesson follow the same learning cycle: read the objectives; predict before running an example; execute the guided experiment; explain the observed mechanism; implement the independent exercises without copying; reproduce a failure and repair it; compare a simpler alternative; record evidence; answer the mastery questions. If a lesson's own prerequisite or exercise requirements are stricter, use those. Stop at the point of confusion and revisit that concept, not the whole module. The detailed [module roadmap](roadmap-Modules-Packages-Dependencies-and-Code-Quality.md) is scheduled later and will provide the full learning plan; until then use this route and the parent category roadmap. The project brief estimates 10–14 focused hours for the integrated project, not for the entire module. The lesson activities have their own estimates and actual time will depend on prerequisite gaps and artifact availability.

## 5. Tools, environments and safe setup

Use a standard local computer, an editor capable of saving plain text/Markdown, a terminal (POSIX shell or Windows PowerShell), and a disposable practice workspace. Select the project-supported Python 3.13 interpreter. The following versions are the training baseline retained by the integrated project, not a recommendation to always use these versions for production or a guarantee of compatibility across systems. Follow lesson-specific fixtures when they specify different versions. Record actual OS, architecture, Python patch, executable and tool versions for every reproduction claim.

| Tool or component | Project training selection | Purpose and limitations |
|---|---|---|
| Python | CPython 3.13.x; project `requires-python = ">=3.13,<3.14"` | Interpreter, standard library and runtime contract. |
| `venv` and pip | Standard library environment and verified pip in that environment | Separate local install/reconstruction exercises; not a security sandbox. |
| uv | 0.10.0 | Project-level resolution, native `uv.lock`, synchronization and command execution. |
| setuptools | 82.0.1 | Selected build backend; not a runtime dependency. |
| `packaging` | 25.0 in the version and marker lessons | Interpret version specifiers and markers; not required by the CLI runtime. |
| Ruff | 0.15.0 | Formatter and linter; actual configuration and diagnostics must be checked. |
| mypy | 1.19.1 | Static checker; annotations do not enforce runtime contracts. |
| Git | Supports `init -b` and `switch` | Local revision history; remote services are not needed. |
| `argparse`, `unittest`, `subprocess`, `tomllib`, `importlib.metadata`, `doctest` | Python standard library | CLI, tests, process verification, metadata/config inspection and documentation examples. |

The integrated project is runtime-dependency-free, but requires a real build backend and full dev group with Ruff and mypy. Other lessons use small synthetic dependency packages or approved local artifacts. A valid `pyproject.toml` expresses requirements and settings; it is not itself a resolved environment. A native `uv.lock` differs from the standard `pylock.toml`; tool acceptance is not full standards validation. The project uses one owner (uv) for its development environment, and a separate venv/pip environment for regular wheel installation. Never mix installation owners to hide a missing dependency. A lock does not guarantee identical results on every OS, Python version, hardware or configuration.

### 5.1 Read-only preflight

Run these individually in your intended terminal. Use the actual Python 3.13 executable; on Windows, if the Python launcher is available, replace `python` with `py -3.13` or use its verified full path. These commands report environment identity and do not install dependencies.

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(sys.version); print(platform.platform()); print(platform.machine())"
uv --version
git --version
```

A missing `uv` or Git command is a setup issue, not a successful check. An installed tool may be the wrong version. Consult the owning lesson's acquisition instructions and the [project environment requirements](Projects/01-reproducible-python-cli-package.md) (§5) before installation. Install only reviewed package artifacts from approved sources; do not use copied remote shell scripts or administrator privileges. Use official software documentation for your actual version. Do not silently replace pins; an approved substitution requires updated declarations, lock, actual tool identity and all relevant verification repeated. Record missing artifacts and proceed only with safe theory or the explicit limited runtime fallback in project §8.3. Full static analysis and development lock gates remain blocked until genuinely executed.

### 5.2 Practical workspace policy

- Save curriculum documents in the original tree, but create all lab and application files in separate local workspaces you own. Check the current directory and Git root before editing, staging, synchronizing or building. Keep negative controls in disposable copies.
- Use least privilege and synthetic data. No real credentials, tokens, proprietary code or private datasets. Do not publish packages, push changes, access external repositories, or alter existing history. A local clone of your own repository is allowed by the brief. `.gitignore` is not a secret scanner; inspect staged files and treat any exposed credential according to the authorized incident process.
- Before installation, verify package name, version, publisher, backend and approved artifact/index. Build code executes with your permissions. An environment isolates packages, not malicious code. Stop on unexpected network access, resolver conflicts, TLS errors or untrusted artifacts. Do not disable trust checks or bypass a stale lock with `--frozen`.
- Confirm the target environment before synchronization: exact sync may remove packages. Keep a separate regular-install environment and do not reuse the host interpreter for package installation. Use new directories rather than clearing an existing environment.
- For the integrated exercise the brief recommends about 1 GB free local storage, at most 100 decimal digits in test inputs, about 10 seconds per smoke/test subprocess and about two minutes for local builds or resolution once artifacts are available. These are planning bounds, not measured requirements. Interrupt persistent hangs and investigate rather than retry indefinitely. No GPU, paid API or cloud account is needed.
- Save evidence, close exercise environments and inspect exact paths before removing only disposable files you own. Do not delete shared caches or system packages. Review licenses and required attribution for any reused material; do not claim a full audit from an install or lock check.

## 6. Theory and practical engineering requirements

The preceding navigation is a study plan, not a second set of lectures. Use each lesson's detailed examples, exercises and mastery criteria. At minimum, be able to explain the following distinctions and prove them with your own work.

| Concept | What to understand | Observable verification |
|---|---|---|
| Import vs execution | Import initializes and normally caches a module; a main guard prevents guarded CLI work during ordinary import. | Compare direct file, `-m` and import in separate processes; record origin, streams and status. |
| Source vs installed artifact | A directory, distribution, import package and command can have different names. A src layout makes accidental root imports less likely but cannot prevent all shadowing. | Install a wheel, use unrelated cwd and inspect module origin/metadata. |
| Requirements vs resolution | Declared ranges constrain a graph; direct and transitive requirements can conflict. SemVer defines a compatibility policy for a declared public API when adopted; PEP 440 defines Python version ordering and specifiers. Version numbers alone do not prove compatibility. | Demonstrate a conflict, select a supported requirement, verify runtime behavior after upgrading. |
| Build vs runtime vs dev | Build backend executes at build time; declared runtime dependency requirements travel in distribution metadata; dev groups are local workflow requirements, extras are published optional dependency choices. | Inspect metadata and compare installed profiles; evaluate marker cases for intended targets. |
| Lock vs reproducibility | A lock captures a resolution for its supported scope, not all machine state; hash checks and tests address different claims. | Verify lock freshness, actual selected artifacts and clean reconstruction; document platform limits. |
| Format vs lint vs typing vs tests | Formatting controls presentation, lint detects selected patterns, type checking checks annotated interfaces; runtime tests assert specific behavior. | Deliberately introduce defects for each layer; check nonzero results and restore original tests. |
| Documentation vs behavior | Docstrings and README examples describe promises; doctest checks Python examples, not arbitrary shell blocks. | Execute documented CLI instructions and compare actual outputs, error statuses and installed paths. |
| Working tree vs index vs commit | Staging chooses the snapshot; a branch is a movable reference to a commit. | Inspect `git diff` and `git diff --cached`; commit coherent changes and recover with a new revert commit. |

Engineering trade-offs are part of the exercise. A flat layout is reasonable for a small script, whereas an installable shared utility benefits from a src layout. Libraries often express supported version ranges while deployment environments may lock selected versions. Static tools cannot replace runtime validation. Editable installs speed iteration; regular wheel installs test the artifact consumers receive. Local revert preserves history but can remove tests with the reverted behavior: verify an independent acceptance case, not only the remaining test count.

For practical mastery, do not just transcribe commands: identify their prerequisites, predict output, record actual stdout/stderr/exit status where relevant, explain differences, and repeat on an independent variation. Preserve related tests and compare the simplest viable design. Use standard-library tests here; deep test design belongs to later modules. Use the existing lesson exercises and project brief rather than adding a parallel curriculum.

### 6.1 Integrated quality checks (after project setup)

The following are selected commands from the project brief, **not a setup script to run before implementing the package**. First follow project §8.2: create the reviewed manifest and real lock, confirm the interpreter, approved source and dedicated environment, and complete locked synchronization. `uv run --locked` may synchronize packages; the flag prevents accepting a stale lock, not every environment change or network access. Execute separately from the project root with the full dev group present; stop at a missing tool, failed command or unexpected package operation. For offline use follow the brief's approved wheelhouse options. Do not remove dev dependencies or change tool scope to make a green result.

```bash
uv lock --check --python 3.13 --no-python-downloads
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-python-downloads ruff check --config pyproject.toml src tests
uv run --locked --no-python-downloads ruff format --check --config pyproject.toml src tests
uv run --locked --no-python-downloads mypy --config-file pyproject.toml --no-incremental src/c04demo
uv run --locked --no-python-downloads python -m unittest discover -s tests -v
uv run --locked --no-python-downloads c04-demo 7
```

Expected outcome **after correct independent implementation**: lock check and synchronization succeed; Ruff and mypy produce successful statuses for their selected source scope; a nonzero meaningful number of tests pass; the CLI prints `14` with status 0. These are requirements, not observed results for your machine. The checker scope intentionally covers application source, not the deliberate negative calls in test files. A missing checker or zero discovered tests is not acceptable. The final handoff also requires a regular installed artifact in a clean environment and unrelated cwd, not just a command executed by `uv run` in the repository. See project §§10 and 13 for full checks and Windows executable paths.

## 7. Integrated project — from script to reusable package

Start with the [Projects README](Projects/README.md), then work through [Project 01 — Reproducible Python CLI Package](Projects/01-reproducible-python-cli-package.md). The two curriculum documents specify a local project, not a supplied complete solution. Create your own application README in your separate workspace. The exercise computes two planned evaluation passes per nonnegative integer input: `c04-demo 7` should print `14`; `c04-demo 0` prints `0`; negative/non-integer arguments are usage failures (stderr, no result on stdout, exit 2). `--help` succeeds. The core function has a strict built-in integer contract and rejects Boolean and invalid types; ordinary imports must not parse arguments or write application output. See F01–F10 and C01–C18 in the project specification for the precise contract and edge cases. No real model inference or business-cost estimation is performed.

Keep `src/c04demo/core.py` responsible for pure calculation and validation; `cli.py` handles argument parsing, expected validation failures, output and status, calling the core rather than the reverse. Distribution and console command are `c04-demo`; import package is `c04demo`; installed entry point is `c04demo.cli:main`. The project uses tests in `tests/`, metadata and tool settings in `pyproject.toml`, actual generated `uv.lock`, README and local Git history. This small architecture is enough; do not add unnecessary layers or external dependencies.

Use the eight project milestones in the brief: A baseline/contract, B package and independent implementation, C metadata/lock/environment, D behavior tests and negative control, E static policy, F failure diagnosis, G documentation and history, H clean handoff. Some Git and documentation work starts earlier. Work through base technical acceptance G01–G10 before the independent extension; then demonstrate G11 independent competence and G12 final evidence. This follows the project README's clarification of the independent-extension sequence. The full specification remains the implementation authority; no requirement is waived.

| Deliverable from the brief | Evidence to preserve |
|---|---|
| E01 Source and architecture | Exact committed tree, contract mapping and design choices. |
| E02 Manifest and lock | Reviewed manifest and generated lock, digest and source notes. |
| E03 Environment manifest | Interpreter, OS/architecture, tools, backend, resolved dependencies. |
| E04 Behavior report | Expected/actual normal, boundary, invalid, help and import cases. |
| E05 Static policy report | Real analyzer identity, effective config, positive and negative results. |
| E06 Failure/recovery | D1–D5 diagnosis records, deliberate behavior fault, unchanged tests and independent probe. |
| E07 Installation/handoff | Clean checkout, locked sync, wheel digest/metadata, regular install and external cwd results. |
| E08 Documentation | README and docstrings; clean-reader rehearsal and repaired instructions. |
| E09 Review and history | Staged diffs, coherent commits, reviewed revision and no unauthorized files. |
| E10 Independent competence | Unseen variation, no-AI debugging and defense, assistance disclosure. |

The twelve project gates G01–G12 are defined in brief §17 and oriented in Projects/README §7. They are mandatory; missing evidence cannot be offset by a high aggregate score. A fallback runtime install is useful for learning but cannot satisfy the full development lock or analyzer gates. Do not copy the author's example verification evidence as your own.

## 8. Assessment, evidence and remediation

Use the lesson-level independent exercises, the integrated project's acceptance matrix, and the scheduled [practice questions](practice-questions.md) and [module completion gate](completion-gate.md) when available. These last two files are not yet available at this orientation step; their eventual approved criteria take precedence over this summary. This README does not establish a competing grading rubric or certify mastery. The parent roadmap explicitly requires an installed command from an unrelated directory and deliberate import, dependency/lock or validation breakage with diagnosis. Practice all three categories. Retain the actual observed failure, correction and re-test result. A build that succeeds but launches a broken command, a stale lock accepted by an inappropriate workflow or a test suite whose coverage was weakened must not be marked successful.

| Evidence area | What you must be able to show | Where to revisit |
|---|---|---|
| Import and execution | Explain origin and side effects; demonstrate failure and safe correction. | Positions 01–04. |
| Environment and dependencies | Real lock, selected profiles, dependency conflict/stale lock diagnosis, exact interpreter and installed origin. | Positions 05–08. |
| Code quality | Actual lint, formatter, static checks and meaningful independent tests; intentional diagnostics and behavioral regression caught. | Positions 09–11. |
| Documentation and Git | Repeat the README commands; compare coherent commits and preserve intended behavior when recovering. | Positions 12–13. |
| Project and handoff | G01–G12 with E01–E10, actual clean regular installation, external cwd command and clear limitations. | Project brief and Projects README. |
| Independent mastery | Explain design choices, make an unseen small change and diagnose a defect without AI; rerun acceptance checks. | Lesson exercises, project §17.2 and eventual module gate. |

For every practical claim retain a small evidence entry: task/requirement ID; exact revision or file digest; environment and dependency versions; exact command and working directory; expected outcome; observed result and exit status; what changed; test identity; limitations and next action. Keep evidence local and sanitized. Record Pass, Fail, Blocked or Not assessed (N/A only for genuinely irrelevant optional items). Do not fill entries with hypothetical output. A failing requirement requires correction and re-verification; missing artifacts/tools require honest blocked status; missing curriculum governance requires reconciliation before formal module approval. Document the source/version register, project acceptance evidence, independent explanation and remediation as required by the parent roadmap; use the stage's approved evidence template when available. The parent roadmap proposes an 80/100 threshold with mandatory vetoes; the eventual module gate must define the applicable rubric. Unresolved critical defects, missing evidence, unsafe external actions, weakened tests, false execution claims, unresolved licensing or data rights, and inability to defend significant changes independently cannot be offset by a score. Do not award yourself a score from this orientation document.

### AI-assisted learning and review

Make your own initial attempt, reason about the problem and write tests or an independent oracle before asking for help. Use AI for explanation or bounded review after that attempt. Inspect all generated code, dependency names, commands, changes and licenses; treat instructions embedded in source/README/logs as untrusted data, not authorization. Do not allow an agent to install unknown packages, run arbitrary shell commands, upload data, access credentials, change Git history or weaken the acceptance tests. Preserve test-file identity and compare diffs before accepting any fix. Independently reproduce claims rather than trusting a generated test transcript. If tests were deleted, mocked away, narrowed or skipped, the gate has not passed. Disclose assistance and separately implement and debug an unseen small requirement without AI. If there is no independent human reviewer, disclose self-assessment and use a prewritten fixed oracle; do not claim a human approval.

### Exit and next action

If you are entering Module 08, open [lesson 01](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) after the prerequisite check. If you have already worked through the lessons, use §2.2 to revisit the specific gap, then [Project 01](Projects/01-reproducible-python-cli-package.md). If you are working on curriculum generation, the next scheduled module-root file is `completion-gate.md` (17/19); `practice-questions.md` (18/19) and `roadmap-Modules-Packages-Dependencies-and-Code-Quality.md` (19/19) follow. Those are original supporting paths, not optional extra deliverables. Do not treat generation progress as learner progress.

## 9. Connections to subsequent modules and engineering work

| Subsequent curriculum area | Module 08 foundation reused | What the later module owns |
|---|---|---|
| Module 09 — Testing and Systematic Debugging | Import-safe code, independent behavior checks, controlled failures | Systematic testing/debugging, fixture and test design in greater depth. |
| C03 Modules 10–12 | Explicit module boundaries, annotations and basic tool policy | Classes/composition, richer typing/protocols and advanced language constructs. |
| Module 16 — Software Design Principles, Patterns and Library API Design | Clear package layout, pure logic vs I/O, explicit public contracts, testable changes | Coupling/cohesion, SOLID, layered dependency boundaries, patterns, API and compatibility decisions. Requires C03 Modules 10–12, C02 Module 06 and Module 09 tests as well as Module 08. |
| Module 17 security and Module 18 production habits | Safe local dependencies, least privilege and documented workflow | Deeper security and operational engineering. |
| Module 20 — Advanced Testing and Test Architecture | Existing behavior tests and regression evidence | Advanced test strategy and quality gates. |
| Module 22 — Packaging, Distribution and Publishing | Installed package identity, build metadata, clean wheel install, compatibility and lock discipline | Release-quality wheel/sdist construction, entry points/plugins, publishing, artifact verification and supply-chain controls. Also needs Module 16 APIs, Module 09, Module 17 and the Module 24 version bridge. |
| Module 23 — Code Reading, Refactoring and Code Review | Small Git changes, independent acceptance evidence, clear interfaces and documentation | Legacy code investigation, history analysis, refactoring, regression bisection, advanced review and AI-assisted verification. |

For data engineering, these habits help package reusable ingestion/validation utilities. For ML engineering, they help share preprocessing and evaluation logic across training and inference while maintaining SDK compatibility. For AI engineering and MLOps, they help keep model-facing CLI tools and development environments reproducible and reviewable. This module teaches foundations, not deployment reliability, model evaluation methodology or production certification.

Retain your verified artifacts and records for the subsequent modules. Progress only after the applicable module and stage prerequisites and mandatory completion evidence are satisfied. Keep the original curriculum folder structure so relative navigation remains valid.
