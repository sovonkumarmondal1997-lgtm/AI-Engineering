# Module 08 — Practice Questions and Independent Engineering Exercises

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Position:** Category 18/77 · Module 18/19  
**Purpose:** Retrieval practice, prediction, evidence-based debugging, independent coding and preparation for the module completion gate.  

## 1. How to use this practice bank

This is not another theoretical lesson or a replacement for the [module completion gate](completion-gate.md). Use it after the corresponding lessons and alongside the [module orientation](README.md). Work through the three conceptual levels before attempting the independent exercises. If you cannot explain a basic answer, revisit its owner lesson first. The question IDs are stable references for your learning log, not new curriculum files.

- **Level A — Foundations:** closed-book recall in your own words. Name the mechanism, not only the command. Then check your reasoning against the linked lesson.
- **Level B — Application:** predict before execution, justify assumptions, collect actual evidence and explain any discrepancy. Where a question describes a hypothetical scenario, label it as such; if you run it, record the actual result separately.
- **Level C — Engineering judgment:** defend a design choice, give a counterexample and identify the risk or cost of the alternative. Use the simplest supported approach.
- **Independent exercises:** use a fresh local workspace, prepare the acceptance oracle before implementation, and do not consult AI or a complete solution during your first attempt. Consult graduated hints only after recording a genuine attempt. During later remediation you may use AI to clarify an error, but record its contribution, inspect changes and rerun independently.

For **every question** use this response form: `ID | answer/prediction | mechanism | evidence or counterexample | why the alternative is incorrect or less appropriate | confidence | revision needed`. For predictions record the exact command, expected output/status, actual output/status, environment and reason for a mismatch. A reasoning question can use a hand trace or a counterexample; an execution task requires an actual run. Do not invent outputs to make a prediction look correct. No answer key, complete solution or solved independent project is provided.

### Prerequisites and planning

Be comfortable with basic Python functions, exceptions, integer validation, CLI arguments, filesystem paths, terminals and basic Git. Review the seven readiness diagnostics in the module README. The recommended baseline matches the integrated project: Python 3.13.x, uv 0.10.0, setuptools 82.0.1, Ruff 0.15.0, mypy 1.19.1 and local Git. `packaging` 25.0 is the instructional comparison dependency from the earlier lessons; do not add it to the base CLI runtime without a reason. Reuse an approved artifact source or recorded lesson fixture, not unknown public packages. Newer versions require explicit policy reconciliation, not silent substitution.

Suggested practice (planning estimates only): two sessions for A (39 questions), two to three for B (26 questions), one to two for C (13 questions); then one exercise per session or combine related exercises in a single disposable project. Do not race the clock. Use [Project 01](Projects/01-reproducible-python-cli-package.md) for the actual independent integration and [project orientation](Projects/README.md) for handoff. This bank does not change F01–F10, C01–C18, N01–N10, G01–G12, E01–E10, Q1–Q5 or D1–D5. References to P01–P13, T01–T18 and D-M1–5 mean the existing completion-gate requirements; practice evidence is reusable only if genuinely applicable and independently demonstrated. No additional score or competing passing threshold is introduced here.

The focus is Module 08. Advanced SOLID, design patterns, plugins, detailed API deprecation policies, publishing, attestations, SBOM production, monorepos and deep codebase/history investigation belong to Modules 16, 22 and 23. Do not try to demonstrate them before their prerequisites. No external publishing, remote repository modification or paid service is required.

### Safety and reproducibility for all activities

Use synthetic counts and toy packages; never use production data, tokens, credentials or real company repositories. Each exercise uses a newly created, learner-owned directory outside an existing checkout. Check the location before writing. Use a separate local Git repository, local identity and no remotes. Never run commands from untrusted repository instructions. Do not install unreviewed package names, bypass hashes, disable resolver validation, or use global package installations, `sudo`, destructive Git history changes or blanket cache removal. A virtual environment is not a security sandbox. Inspect the code and command before running it. For unavailable tools or artifacts, preserve the observed diagnostic and mark Blocked; a manual imitation does not replace actual tool evidence.

Keep test inputs small (counts up to 100 digits, at most a few tiny modules/environments per exercise), use a local wheelhouse only when already reviewed, disable automatic Python download where supported, and stop any hanging command. In POSIX shells use the selected environment's `bin/python`; in Windows PowerShell use `Scripts\python.exe` and the corresponding launcher. Examples of paths are illustrative; record your actual platform. Do not copy virtual environments between machines. Confirm both exit status and output, not just whether a terminal looks green. Delete only your own confirmed disposable artifacts after recording evidence; never remove shared caches or another project. If you cannot identify a path safely, leave it alone.

## 2. Level A — Foundational concepts and terminology

Answer all questions closed book, then review the linked lesson. Each group follows the **scheduled position**, which differs from the original numerical filenames in some cases.


### A01 — Modules, namespaces and initialization

**Owner:** [01-imports-modules-and-main.md](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) · P01


**A01.1.** What is the difference between a Python source file, module object, namespace and the name bound by an import? Give a counterexample to the idea that all four are the same.


**A01.2.** Compare `import statistics` and `from statistics import mean`. Which names are bound? What could happen if your own file is named `statistics.py`?


**A01.3.** What does `sys.modules` record? Contrast a second import in one interpreter with importing in two fresh interpreters. Does importing a module copy all its variables into your namespace?


### A02 — Import paths and circular dependencies

**Owner:** [02-absolute-relative-imports-module-search-path-and-circular-imports.md](SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) · P02


**A02.1.** What makes an import absolute or explicit relative? What does a leading dot refer to? Explain when a relative import lacks a package context.


**A02.2.** What roles do `sys.path`, current working directory, installed packages and `sys.modules` play in discovery? Why is the current directory not the only possible origin?


**A02.3.** Describe a regular package and the limited namespace-package exception to `__init__.py`. Why should a new learner not delete initialization files just to fix a missing import?


### A03 — Script versus module execution

**Owner:** [03-script-vs-module-execution-and-main-guard.md](SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) · P03


**A03.1.** Explain `__name__` in direct execution and ordinary import. What purpose does the main guard serve? Is a function definition inside a module automatically executed when imported?


**A03.2.** Why does `python -m package.cli` differ from `python package/cli.py`? Consider discovery, package context and the search path rather than only the spelling.


**A03.3.** Distinguish a function returning an integer, raising `SystemExit`, and a process exit status. Where are stdout and stderr observed?


### A04 — Project layout and package structure

**Owner:** [04-project-layout-and-package-structure.md](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) · P04


**A04.1.** Distinguish project root, import name, distribution name, environment and lockfile. Give an example where the distribution and import names differ.


**A04.2.** Sketch flat and `src/` layouts for a tiny CLI. Locate source, tests, metadata, README and generated artifacts. What does an installation step change?


**A04.3.** Which responsibilities belong in a pure calculation module, CLI adapter and package initialization? Why does this separation support testing?


### A05 — pyproject, lockfiles and uv

**Owner:** [05-pyproject-lock-files-and-uv.md](SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md) · P05


**A05.1.** What responsibilities do `[build-system]`, `[project]`, `[project.scripts]` and `[tool.*]` have? Distinguish build requirements from runtime requirements.


**A05.2.** Why is a manifest not a resolved environment? What additional information can a lock record? What does it still not establish about runtime behavior?


**A05.3.** Define resolution, synchronization and installation. Contrast uv project management with its pip-compatible interface.


### A06 — Dependency graphs and version policy

**Owner:** [06-dependency-management-and-semantic-versioning.md](SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md) · P06


**A06.1.** Distinguish direct, transitive, runtime and development dependencies. Draw a graph where removing a direct declaration does not remove the package from the environment.


**A06.2.** What are a version requirement, version constraint, exact pin and version range? How is a constraints file different from requesting installation?


**A06.3.** Distinguish SemVer's public API compatibility policy from PEP 440 Python version syntax and comparison. Why is a patch number not proof of behavior?


### A07 — venv, pip, uv and reproducible installations

**Owner:** [08-venv-pip-uv-and-reproducible-install-workflows.md](SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md) · P07


**A07.1.** What is a virtual environment? Describe base interpreter, `sys.executable`, `sys.prefix`, installed packages and activation. Is it a security sandbox?


**A07.2.** Why use `python -m pip` with a known interpreter rather than assuming `pip` on PATH belongs to it? What does `pip check` establish?


**A07.3.** Contrast requirements files, constraints files and resolved locks; compare a regular wheel installation with an editable installation. Why is copying a `.venv` risky?


### A08 — Groups, extras, environment markers and lockfile standards

**Owner:** [13-dependency-groups-extras-environment-markers-and-lockfile-standards.md](SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) · P08


**A08.1.** What are public optional dependencies (extras) versus development dependency groups? Why can a dependency group be absent from installed package metadata?


**A08.2.** What is an environment marker? Explain `python_version`, `sys_platform` and a selected extra in context. Does a false marker uninstall an arbitrary already-installed package by itself?


**A08.3.** Distinguish `uv.lock`, a requirements export and standardized `pylock.toml` (PEP 751). Which are tool-native and which have standardized interoperability intentions?


### A09 — Ruff formatting and linting

**Owner:** [07-ruff-formatting-and-linting.md](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md) · P09


**A09.1.** What does a formatter do? What does a linter do? Explain why they differ from automated tests and type checking.


**A09.2.** What are rule identifiers and rule selection? Why should a team inspect the effective configuration rather than assume the default rules cover every file?


**A09.3.** Compare `ruff check`, `ruff format --check`, `ruff format` and `ruff check --fix`. Identify which are intended nonmutating checks and which may change files.


### A10 — Type hints and type checking

**Owner:** [09-type-hints-and-type-checking.md](SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md) · P10


**A10.1.** What are type annotations and static type inference? Do Python annotations enforce values at runtime?


**A10.2.** Explain `list[int]`, `str | None`, return annotations and the difference between `None` and zero. Why can treating all falsey values as missing be incorrect?


**A10.3.** What are typed and untyped dependencies and `.pyi` stubs? Why does a stub not make the installed implementation obey its contract?


### A11 — Project-level tool configuration

**Owner:** [11-pyproject-tool-config-and-basic-type-checker-setup.md](SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md) · P11


**A11.1.** Why can a syntactically valid TOML file be rejected by a tool? Distinguish syntax, tool schema, effective configuration and behavioral acceptance.


**A11.2.** Where should Ruff and mypy configuration live in this module's project? What is the difference between target language version, actual interpreter and `requires-python`?


**A11.3.** Why must a gate use actual exit status and source scope, including tool presence? Why is a missing tool not a pass?


### A12 — Docstrings, README and user documentation

**Owner:** [10-docstrings-readmes-and-user-documentation.md](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md) · P12


**A12.1.** Distinguish comments, docstrings, type annotations and a README. Who is the intended reader of each?


**A12.2.** What should a public function docstring specify beyond its name and types? Where should exceptions, units, examples and limitations appear?


**A12.3.** What is the difference between a README setup command and an interactive Python example? What can doctest verify and what cannot it verify?


### A13 — Git commits, branches and reviewable changes

**Owner:** [12-git-commits-branches-and-small-reviewable-changes.md](SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md) · P13


**A13.1.** Explain working tree, index, HEAD, commit snapshot and branch reference. Which is changed by `git add` and which by `git commit`?


**A13.2.** Compare `git diff` and `git diff --cached`. What should you check before staging and committing? Why is a meaningful commit message useful?


**A13.3.** What is isolated development on a branch? Compare fast-forward integration and a merge with diverging changes. What is a conflict marker telling you?


## 3. Level B — Prediction, configuration and troubleshooting

Write predicted behavior first. For a scenario with missing details, state reasonable assumptions and show how to check them. Do not execute hypothetical package names against a public index.


### B01 — Modules, namespaces and initialization

**Owner:** [01-imports-modules-and-main.md](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) · P01


**B01.1.** A module creates a log file at top level. Two consumers import it in the same process. Predict when the side effect occurs and why this is not a reliable application-start mechanism. Design a quiet-import check.


**B01.2.** A consumer imports a name from a module, then that module rebinds the name. Will all consumers automatically see the new binding? Distinguish binding from mutation of a shared object, with your own tiny experiment.


### B02 — Import paths and circular dependencies

**Owner:** [02-absolute-relative-imports-module-search-path-and-circular-imports.md](SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) · P02


**B02.1.** A local `json.py` is found instead of the standard library `json` during a script run. Form a hypothesis, identify an origin probe, and state what to change in a disposable copy. How would you distinguish a cache effect?


**B02.2.** Given `a.py` imports `b.VALUE` before defining `a.VALUE`, and `b.py` imports `a.VALUE` before defining its own, trace the partial initialization. Which requested name is unavailable? Compare moving the shared constant to a third module with deferring an import inside a function.


### B03 — Script versus module execution

**Owner:** [03-script-vs-module-execution-and-main-guard.md](SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) · P03


**B03.1.** In a regular package with `from .core import scale` in `cli.py`, predict outcomes for direct file execution, module execution from the package parent, and ordinary import. State assumptions about installation and working directory.


**B03.2.** Design a subprocess-based import-safety test with unrelated host arguments. What false positive might result from testing only `--help`? What would prove no application parsing took place?


### B04 — Project layout and package structure

**Owner:** [04-project-layout-and-package-structure.md](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) · P04


**B04.1.** A flat-layout test imports source from the checkout even though no package was installed. Design an experiment that reveals the false assurance; contrast it with a `src/` layout and a fresh regular install.


**B04.2.** A wheel installs successfully but the application cannot read a required bundled resource. What evidence differentiates a missing artifact from a bad current-directory assumption? State one repair at each boundary.


### B05 — pyproject, lockfiles and uv

**Owner:** [05-pyproject-lock-files-and-uv.md](SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md) · P05


**B05.1.** A teammate changes the declared version range but does not update `uv.lock`. Design a stale-lock experiment using `uv lock --check` and `uv sync --locked` in a local project. Which files must be compared before and after?


**B05.2.** An application installs from a reviewed local wheelhouse, then that wheelhouse disappears. What additional evidence or inputs are necessary for a clean reproduction? Explain why a lockfile alone cannot recreate missing bytes.


### B06 — Dependency graphs and version policy

**Owner:** [06-dependency-management-and-semantic-versioning.md](SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md) · P06


**B06.1.** Candidate versions are 1.2, 1.8, 2.0, 2.1. Consumer A requires `>=1.2,<2`, B requires `>=1.8,<3`. List allowed final releases. Now B requires `>=2`; explain the resolver outcome and a supported repair.


**B06.2.** Use `packaging.version.Version` and `packaging.specifiers.SpecifierSet` to reason about `1.5.dev1`, `1.5a1`, `1.5rc1`, `1.5`, `1.5.post1`, `1.5+lab`. Separate ordering from specifier matching and prerelease selection policy. Compare `>=1.2,<2` with `~=1.2.0`.


### B07 — venv, pip, uv and reproducible installations

**Owner:** [08-venv-pip-uv-and-reproducible-install-workflows.md](SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md) · P07


**B07.1.** Your editor sees a package but the terminal cannot import it. List evidence probes in a useful order, including executable identity, installed metadata and import origin. Which observations would falsify a wrong-interpreter hypothesis?


**B07.2.** An editable install reflects a source edit while a regular wheel install does not. Predict how a fresh interpreter, installed command and tests should behave after a deliberate mutation and restoration. Explain why cache cleanup alone is insufficient if you are executing the wrong artifact.


### B08 — Groups, extras, environment markers and lockfile standards

**Owner:** [13-dependency-groups-extras-environment-markers-and-lockfile-standards.md](SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) · P08


**B08.1.** Interpret a runtime requirement `local-helper>=1; python_version < "3.13"`, an extra `report`, and a dev group `test`. Construct a 2 × 2 table for Python 3.12/3.13 and base/report selection, then separately identify the effect of explicitly selecting the dev group. Names are hypothetical, not public install instructions.


**B08.2.** Given a wheel metadata record with `Provides-Extra: report` and conditional `Requires-Dist` plus a separate group in source, predict which dependencies a consumer sees. Describe evidence from actual selected profiles and distinguish simulated platform markers from real execution.


### B09 — Ruff formatting and linting

**Owner:** [07-ruff-formatting-and-linting.md](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md) · P09


**B09.1.** Given `import math` followed by `def area(x): return x*x`, identify the likely lint and formatting concerns under a policy selecting F and standard formatting. Does the calculation become correct merely when those concerns disappear?


**B09.2.** A proposed unsafe rewrite changes an eagerly evaluated list to a lazy generator. Describe a consumer for which timing of evaluation or exceptions matters. What test would detect changed behavior?


### B10 — Type hints and type checking

**Owner:** [09-type-hints-and-type-checking.md](SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md) · P10


**B10.1.** Predict `repeat(3)` and `repeat("3")` for `def repeat(n: int) -> int: return n * 3`. Which call conflicts with the annotation? Design a runtime boundary test, including Boolean and negative input under a strict nonnegative built-in integer contract.


**B10.2.** A function annotated `str | None` is passed to a consumer that accepts only `str`. Design a narrowing experiment and compare explicit validation, a cast and `Any`. Which evidence is needed beyond a static pass?


### B11 — Project-level tool configuration

**Owner:** [11-pyproject-tool-config-and-basic-type-checker-setup.md](SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md) · P11


**B11.1.** A nested Ruff config selects a different rule set. A root invocation returns zero. How would you inspect file selection and settings, choose an explicit configuration path, and inject a small controlled fault to verify the intended policy?


**B11.2.** A mypy override refers to a nonexistent module name. The TOML parser passes. Plan a test of override matching and warning behavior with incremental checking disabled, recording exact version and output rather than assuming all versions agree.


### B12 — Docstrings, README and user documentation

**Owner:** [10-docstrings-readmes-and-user-documentation.md](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md) · P12


**B12.1.** A function returns `0` for no items, but the docstring claims it raises an error. How do you identify the intended contract, correct documentation or implementation, and avoid making tests agree with a wrong change?


**B12.2.** All Python examples pass doctest, but a documented command uses a retired CLI flag. Design a fresh-environment documentation rehearsal with expected stdout, stderr and exit status. Why does doctest alone miss this?


### B13 — Git commits, branches and reviewable changes

**Owner:** [12-git-commits-branches-and-small-reviewable-changes.md](SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md) · P13


**B13.1.** A file is staged, then edited again before an ordinary commit. Predict which content is committed and what remains in the working tree. How can a staged diff and commit inspection establish this?


**B13.2.** Two branches edit the same README line differently. In a disposable repository, plan an abort-and-retry merge, resolve intentionally, and verify both behavior and history. Why not accept all of one side blindly?


## 4. Level C — Engineering decisions and trade-offs

Write a short review or decision record for each case: context, alternatives, rationale, risk, required evidence and conditions for revisiting the choice.


### C01 — Modules, namespaces and initialization

**Owner:** [01-imports-modules-and-main.md](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) · P01


**C01.1.** An ML preprocessing helper imports a CLI that reads process arguments. Identify the unwanted dependency and propose a two-module boundary. Explain why a main guard alone is not a repair for every import-time side effect.


### C02 — Import paths and circular dependencies

**Owner:** [02-absolute-relative-imports-module-search-path-and-circular-imports.md](SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) · P02


**C02.1.** A teammate proposes adding an absolute home-directory path to `sys.path` at startup. Review portability, accidental shadowing, and why a successful local import is inadequate. Specify proof from an unrelated directory.


### C03 — Script versus module execution

**Owner:** [03-script-vs-module-execution-and-main-guard.md](SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) · P03


**C03.1.** An installed console script calls `main` while a developer invokes `python -m package.cli`. Define equivalence for valid input, invalid input and help, and propose a way to detect unintended success when the module forgot to invoke its entry function.


### C04 — Project layout and package structure

**Owner:** [04-project-layout-and-package-structure.md](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) · P04


**C04.1.** A service team wants a one-file disposable script rather than a package. Defend when that choice is sufficient and when a `src/` layout with declared metadata is worth its cost. State a migration trigger.


### C05 — pyproject, lockfiles and uv

**Owner:** [05-pyproject-lock-files-and-uv.md](SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md) · P05


**C05.1.** A deployment job silently runs a resolver on every launch. Compare a reviewed lock update in development with a locked reconstruction. Discuss time, security updates, deterministic selection and when explicit re-resolution is appropriate.


### C06 — Dependency graphs and version policy

**Owner:** [06-dependency-management-and-semantic-versioning.md](SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md) · P06


**C06.1.** An SDK patch satisfies the declared range and `pip check`, yet changes a count result. Design an upgrade acceptance procedure with independent tests, exclusion or supported rollback, and a documented security-update strategy. Compare library ranges and application deployment pins.


### C07 — venv, pip, uv and reproducible installations

**Owner:** [08-venv-pip-uv-and-reproducible-install-workflows.md](SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md) · P07


**C07.1.** Compare a pip hash-checked install from a reviewed requirements file with `uv sync --locked`. What guarantees are conditional on artifact availability, the platform and build inputs? Describe a no-network reconstruction without modifying the host environment.


### C08 — Groups, extras, environment markers and lockfile standards

**Owner:** [13-dependency-groups-extras-environment-markers-and-lockfile-standards.md](SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) · P08


**C08.1.** A standardized lock export contains a wheel record with `hashes = {}`. The installer accepts it. Explain how to check the relevant standard, independently hash the exact artifact, distinguish integrity from provenance, and report the tool-specific limitation without inventing a digest.


### C09 — Ruff formatting and linting

**Owner:** [07-ruff-formatting-and-linting.md](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md) · P09


**C09.1.** A developer suppresses all lint errors to meet a deadline. Prepare a review that differentiates a justified line-level exception from policy evasion, requires actual scope evidence, and checks that format is idempotent and tests unchanged.


### C10 — Type hints and type checking

**Owner:** [09-type-hints-and-type-checking.md](SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md) · P10


**C10.1.** A stub claims `score() -> int`, but the dependency returns `"5"`. The checker reports success. Propose a test and correction strategy at the external boundary without modifying the vendor package or silencing all missing-import diagnostics.


### C11 — Project-level tool configuration

**Owner:** [11-pyproject-tool-config-and-basic-type-checker-setup.md](SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md) · P11


**C11.1.** A team sets `strict = true` but adds broad ignores, excludes the source tree and runs a gate that returns success when a command is missing. Review the actual changes, propose a fail-closed sequence, and explain how gradual adoption differs from bypassing the agreed policy.


### C12 — Docstrings, README and user documentation

**Owner:** [10-docstrings-readmes-and-user-documentation.md](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md) · P12


**C12.1.** A teammate claims the package supports every OS because README commands worked on Linux. Write review feedback asking for evidence, supported-version language, dependency sources, and concise troubleshooting without duplicating the entire codebase.


### C13 — Git commits, branches and reviewable changes

**Owner:** [12-git-commits-branches-and-small-reviewable-changes.md](SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md) · P13


**C13.1.** A revert removes a feature and the tests added with it. All remaining tests pass. Design an independent acceptance probe and evidence-preserving correction; explain why rewriting shared history or staging secrets is not acceptable.


## 5. Independent practical exercises — EX01–EX13

These are **practice** IDs prefixed `EX`, not the integrated project's E01–E10 evidence IDs. Each EX is linked to the owner lesson and the corresponding P competency, but a completed EX is not automatic P credit. Work in a new `m08-exNN` directory per task; use the common procedure below. Where a task uses an installed project, independently construct it using the matching earlier lesson or your accepted project copy; do not assume the curriculum Markdown is itself an executable repository. The tasks deliberately vary the examples; only stimulus files and incomplete scaffolds are provided.

### 5.1 Common practical exercise contract

For every exercise: (1) read the objective, required structure and behavior; (2) write a test/expected result table before coding; (3) record your tool version and exact working directory; (4) create the named files in the disposable directory with your editor; (5) implement independently, observing the stated boundary; (6) predict and run normal, boundary and failure cases, save real stdout/stderr/status and, for tests, case counts; (7) reproduce the named controlled defect only in a copy, diagnose and restore; (8) rerun original tests and an independently specified probe; (9) review code and configuration diffs, justify one alternative; (10) document evidence, cleanup and remaining limitations. Each task includes two hints; read H1 only after an attempt, H2 after another. The hints are directional, not full solutions. Where applicable run the existing pinned Ruff/mypy policy, actual wheel build/installation and dependency consistency checks; label missing or unavailable tools Blocked, never manually manufacture their output. Use `python -m unittest discover -s tests -v` for tests you create under `tests/` (run with the intended interpreter and installed project). Record the exact test source hash before and after mutations. No test may be weakened to pass.

An exercise passes its **practice acceptance** when the named contract is demonstrated with the expected independent evidence and all applicable failure/recovery probes. If blocked, use conceptual questions for revision but leave the practical status blocked. Mastery requires independently explaining the mechanism, modifying a fresh variant and defending the trade-off. Use the actual module gate for formal progression.


### EX01 — Import-time execution

**Level:** Beginner. **Owner:** [01-imports-modules-and-main.md](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md). **Prerequisites:** Python functions; P01. **Objective:** demonstrate P01 reasoning through a new controlled variation.

**Setup / required structure:** Use `measure.py`, `consumer.py`, `tests/test_measure.py`. Create the following intentionally noisy stimulus in `measure.py`:

```python
print("loaded")


def triple(n: int) -> int:
    return n * 3
```

**Independent task:** Write a consumer that imports the module twice in one process, calls `triple(4)` and observes the namespace/origin. Compare with two independent processes. Then redesign the module so imports are silent; direct execution may show a demonstration only when explicitly requested. Keep the computational interface unchanged.

**Contract, cases and constraints:** Normal: 4 → 12; zero → 0; negative -2 → -6 (this exercise is arithmetic, not the project strict count contract). Import must emit no application output after repair; repeated imports should be explained, not used for initialization. No network or writes on import.

**Commands and verification:** `python consumer.py`, `python -c "import measure"`, `python -m unittest discover -s tests -v` from the scratch root. Capture original and repaired output, module origin and identity in a process; compare fresh processes.

**Graduated hints:** H1: Identify every top-level executable statement. H2: Separate the user-requested demonstration from the reusable function.

**Deliverables and acceptance:** Evidence: source pair, prediction trace, tests for arithmetic and a quiet import from a fresh process with unrelated arguments; preserve the original noisy observation. Explain why simply deleting an import in the consumer loses a feature. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX02 — Import resolution and partial initialization

**Level:** Intermediate. **Owner:** [02-absolute-relative-imports-module-search-path-and-circular-imports.md](SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md). **Prerequisites:** EX01; P02. **Objective:** demonstrate P02 reasoning through a new controlled variation.

**Setup / required structure:** Make `probe_pkg/__init__.py` empty, create `probe_pkg/a.py` and `probe_pkg/b.py` with the following deliberate cycle (each fenced block is a separate file):

`probe_pkg/a.py`
```python
from .b import B

A = 3
```

`probe_pkg/b.py`
```python
from .a import A

B = A + 2
```

**Independent task:** Predict then import `probe_pkg.a` from the parent. Trace when each module binds its names. Repair the relationship structurally, keeping public values A=3 and B=5. Separately create a disposable local file `fractions.py` with a marker variable, invoke a fresh process from its parent and observe which `fractions` is imported; remove or rename only that toy file and rerun.

**Contract, cases and constraints:** Normal: A=3, B=5; cycle must be reproduced before correction; wrong-origin probe must name actual imported path. After repair ordinary import is silent, no absolute path hacks. Avoid invoking the standard-library name until the shadow fixture is isolated.

**Commands and verification:** `python -c "import probe_pkg.a"` and an origin probe using `__file__` / `__spec__`; use a fresh process after each edit. Record original traceback, dependency graph before/after and both corrected observations.

**Graduated hints:** H1: Draw arrows from importer to imported dependency. H2: Identify which binding could live in a third module with no reverse dependency.

**Deliverables and acceptance:** Evidence: both original failure and separate shadowing evidence; independent tests of public values; explain why changing import order or deferring an import may not remove the underlying coupling. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX03 — Execution contexts and CLI safety

**Level:** Intermediate. **Owner:** [03-script-vs-module-execution-and-main-guard.md](SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md). **Prerequisites:** EX02; P03. **Objective:** demonstrate P03 reasoning through a new controlled variation.

**Setup / required structure:** Create `ctx_pkg/__init__.py` empty and the following diagnostic `ctx_pkg/cli.py` (stimulus only):

```python
print(__name__, __spec__ is None)
```

**Independent task:** Compare direct file, `-m` and ordinary import in fresh processes; then independently build a reusable `ctx_pkg/core.py` and `cli.py` that scales a count by 3. `main(argv: list[str] | None = None) -> int` uses argparse; no parsing on import. CLI prints one result on success; accepts nonnegative integer input, rejects missing, negative, float text and extra argument.

**Contract, cases and constraints:** Inputs `4`, `0`, `-1`, `x`, empty argv and `--help`. Expected result 12/0, status 0; invalid inputs no result, stderr diagnostic and status 2; help usage status 0. Import with unrelated host args silent. Use package execution from parent; direct script with relative imports need not work and should be explained.

**Commands and verification:** `python ctx_pkg/cli.py`, `python -m ctx_pkg.cli`, `python -c "import ctx_pkg.cli"`; after implementation add arguments and subprocess tests. Capture `__name__`, spec/context observation and exit behavior.

**Graduated hints:** H1: Determine when the module is imported versus run. H2: Keep computation, argument parsing and invocation boundaries distinct.

**Deliverables and acceptance:** Evidence: before/after source, commands/status, independent input matrix, import probe and diagnosis of direct-file context. Do not change the integrated project doubling contract. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX04 — Installed origin and project layout

**Level:** Intermediate. **Owner:** [04-project-layout-and-package-structure.md](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md). **Prerequisites:** EX03; P04. **Objective:** demonstrate P04 reasoning through a new controlled variation.

**Setup / required structure:** Create an independent small `src/` project with `pyproject.toml`, `README.md`, `src/layout_probe/__init__.py`, `src/layout_probe/core.py`, `tests/test_core.py`; choose distribution `layout-probe-local` and import `layout_probe`. Use the complete build metadata pattern in File 04, changing only names and the exercise contract.



**Independent task:** Implement `increment(n: int) -> int` for built-in nonnegative integers; reject invalid values with `ValueError`. Provide a named console entry if reusing EX03; otherwise demonstrate an installed import. Compare a flat sketch and this actual src tree. Build a wheel using the approved backend/artifacts, install in a disposable clean venv, and test from an unrelated directory.

**Contract, cases and constraints:** Normal 5→6; boundary 0→1; negative, True and string rejected. Before installation fresh import must fail (ensure name not already present). After install import origin points to target environment, not checkout. Test with unchanged assertions from the external directory.

**Commands and verification:** Use File 04 local offline build/install workflow (`python -m pip wheel --no-deps --no-index --no-build-isolation --wheel-dir <wheel-dir> .` only in a prepared builder; use an already reviewed backend). Install the resulting exact wheel with target interpreter `-m pip install --no-deps --no-index <wheel>`; use actual paths, not literal placeholders. If missing backend, mark blocked.

**Graduated hints:** H1: Find where importable code lives versus where metadata lives. H2: Check the installed module path, not merely the project root.

**Deliverables and acceptance:** Evidence: both sketches, wheel filename/digest, installed metadata, successful and unsuccessful import traces, unit tests, cwd and runtime identity; justify installation overhead. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX05 — Manifest and locked reconstruction

**Level:** Intermediate. **Owner:** [05-pyproject-lock-files-and-uv.md](SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md). **Prerequisites:** EX04; P05. **Objective:** demonstrate P05 reasoning through a new controlled variation.

**Setup / required structure:** Create `pyproject.toml` in a disposable buildless project with the following minimal starter metadata (no public synthetic dependencies):

```toml
[project]
name = "lock-probe-local"
version = "0.1.0"
requires-python = ">=3.12,<3.14"
dependencies = []

[dependency-groups]
dev = []
```

**Independent task:** Lock and sync the empty graph locally first. Then use a separate copy of File 05’s approved local wheelhouse graph (build it with the lesson if needed), map direct and transitive requirements and inspect real lock records. In the empty project copy change `requires-python` to `>=3.13,<3.14`; predict whether the lock remains current, check and reconcile explicitly. Repeat a locked reconstruction with a fresh environment.

**Contract, cases and constraints:** Use Python 3.13 and the selected uv; no runtime code required for the empty graph. Confirm locked checks pass on the baseline and reject a genuinely stale manifest. If the chosen change does not stale the lock on your tool, record that outcome and select a supported graph-changing declaration in the local fixture. Preserve digest before rejected operations; inspect updated lock separately.

**Commands and verification:** `uv lock --offline --no-python-downloads`, `uv lock --check --offline --no-python-downloads`, `uv sync --locked --offline --no-python-downloads`; for wheelhouse graph use the exact approved File 05 source/config options. Never point synthetic names at public indexes.

**Graduated hints:** H1: Compare intended requirements with the lock record. H2: Inspect the selected Python range and graph, and distinguish stale lock from unavailable artifact.

**Deliverables and acceptance:** Evidence: manifests, actual uv version, before/after lock digests, graph and resolution/sync diagnostics; prove fresh reconstruction and discuss buildless vs installable policy. No pretend full dev lock. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX06 — Version intersections and supported repair

**Level:** Intermediate. **Owner:** [06-dependency-management-and-semantic-versioning.md](SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md). **Prerequisites:** EX05; P06. **Objective:** demonstrate P06 reasoning through a new controlled variation.

**Setup / required structure:** Use a paper candidate list and `compare_versions.py`; reuse File 06’s approved local wheel fixtures for actual conflict and recovery. Install `packaging==25.0` only from approved artifacts in an exercise environment, if not already available. Starter for comparison:

```python
from packaging.specifiers import SpecifierSet
from packaging.version import Version

candidates = ["1.4", "1.7", "1.9", "2.0", "2.1"]
left = SpecifierSet(">=1.4,<2")
right = SpecifierSet(">=1.7,<2.1")
# Independently select the intersection and write a test.
```

**Independent task:** Write the intersection function and tests. Replace right with `>=2,<3` and predict an empty intersection. In a local resolver fixture reproduce an actual unsatisfiable graph, then select a supported requirement combination. Record exact fixture metadata rather than substituting the paper candidates for real wheel versions. Test a compatible-looking upgrade against a protected contract.

**Contract, cases and constraints:** First case accepts exactly 1.7 and 1.9; incompatible case accepts none. Test inclusive/exclusive boundaries and malformed version input. Test pre/post/dev/local ordering using the separate exercise questions; do not equate a comparison with a resolver decision. For actual graph preserve fixture-specific expected behavior.

**Commands and verification:** `python compare_versions.py` and unittest; File 06 offline uv lock workflow for actual resolution; record selected versions and error status, then valid lock and unchanged tests.

**Graduated hints:** H1: A candidate must satisfy each active requirement. H2: Change a supported parent requirement, not installed package metadata or resolver safeguards.

**Deliverables and acceptance:** Evidence: intersection tests, graph, actual conflict/recovery diagnostics, version inventory and upgrade test, policy rationale. Paper-only success is not P06 completion. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX07 — Interpreter identity and installation modes

**Level:** Intermediate. **Owner:** [08-venv-pip-uv-and-reproducible-install-workflows.md](SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md). **Prerequisites:** EX04–EX06; P07. **Objective:** demonstrate P07 reasoning through a new controlled variation.

**Setup / required structure:** Use the accepted tiny `layout-probe-local` project from EX04 in a new copy plus distinct `regular-env`, `editable-env`, `outside/` directories. Record builder and target paths.



**Independent task:** Create two isolated venvs; install the same baseline via regular wheel and editable workflow from the approved File 08 lab. Use an unrelated cwd to probe `increment(5)` and metadata. Modify source to return `n + 2` in the disposable checkout only. Predict both results before testing. Restore source, retest, and reconstruct one target from recorded inputs.

**Contract, cases and constraints:** Baseline result 6 in both modes. Defective editable result 7; regular result 6, provided neither import points to checkout through environment contamination. A never-installed environment should not import the exercise package. Use independent tests and actual origin. If rapid edits cause stale bytecode, isolate generated cache in your own copy and use a fresh process.

**Commands and verification:** `python -m venv <env>`, explicit environment interpreter `-m pip --version`, `-m pip check`, `-m pip show layout-probe-local`; File 08 reviewed offline regular/editable install commands. Do not delete shared caches.

**Graduated hints:** H1: Compare executable and module file origin in each environment. H2: Check whether the installation refers to source or contains a copied wheel.

**Deliverables and acceptance:** Evidence: baseline/defect/recovery results, path and version inventory, pip consistency and separate behavior test, reconstructed result. Explain why passing pip check before installation does not prove package presence. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX08 — Dependency profile and lock integrity review

**Level:** Intermediate–advanced. **Owner:** [13-dependency-groups-extras-environment-markers-and-lockfile-standards.md](SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md). **Prerequisites:** EX05–EX07; P08. **Objective:** demonstrate P08 reasoning through a new controlled variation.

**Setup / required structure:** Create a new copy of File 13’s synthetic selectable SDK fixture. In a paper-only sketch use the following valid fragment; these names are not instructions to fetch real packages:

```toml
[project.optional-dependencies]
report = ["local-helper>=1"]

[dependency-groups]
test = ["local-test-helper>=1"]
```

**Independent task:** Using the lesson’s actual approved wheel names and setup (not the sketch names), define a public extra, dev group and conditional runtime requirement. Build a wheel, inspect `METADATA`, select base, extra, group and combined profiles in disposable environments. Use marker evaluation for 3.12/3.13 and platform variations; label simulated targets. Compare native lock and a standardized lock record using File 13’s verified hashed-lock workflow if available.

**Contract, cases and constraints:** Record expected dependency sets from actual fixture metadata before installing; verify extra/group difference and no dev group leak into wheel metadata. Inspect every selected wheel digest in a lock copy and deliberately alter one digest; verifier must reject mismatched hash. Restore and verify; report tool-specific conformance limitations rather than rewriting integrity fields.

**Commands and verification:** Use the File 13 wheelhouse/profile and lock commands; `python -m pip check` with actual target interpreter, `packaging.markers.Marker` for simulation and `hashlib.sha256` for independent exact artifact comparison. No public index or fake checksums.

**Graduated hints:** H1: Identify consumer metadata vs project-only declarations. H2: Separate marker evaluation, selection, resolution and artifact verification.

**Deliverables and acceptance:** Evidence: four profile inventories, wheel metadata, marker truth table, lock/hash records and negative/recovery probe. Unsupported tooling is Blocked; no claim of full standardized schema certification. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX09 — Linting, formatting and protected behavior

**Level:** Intermediate. **Owner:** [07-ruff-formatting-and-linting.md](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md). **Prerequisites:** EX03; P09. **Objective:** demonstrate P09 reasoning through a new controlled variation.

**Setup / required structure:** Use `quality_probe.py` and your own `tests/test_quality.py`. The following intentionally imperfect code is the only starter:

```python
import math


def scaled(n:int)->int:
    return n*4
```

**Independent task:** Predict which faults lint vs formatting checks will detect with File 07’s approved F rules and formatting settings. Write tests before any edit. Run actual selected analyzer; correct one issue at a time, inspect the diff, verify second formatting run leaves bytes unchanged. Introduce arithmetic mutation `n*5`, observe unchanged tests and restore.

**Contract, cases and constraints:** Normal 3→12, zero→0, negative -1→-4 (pure arithmetic example; no strict project validation requirement). Unused import and formatting issue must be independently observable, mutation must fail an independent test, final actual checks and tests pass. Do not use `--exit-zero`, blanket `noqa` or unsafe fixes to pass.

**Commands and verification:** From a reviewed exercise environment, `ruff check quality_probe.py`, `ruff format --check quality_probe.py`; review scope/config before running; `ruff format quality_probe.py` mutates only that file. Repeat nonmutating check, compare digests and run tests.

**Graduated hints:** H1: A formatting discrepancy may be behavior-preserving. H2: Keep a behavioral oracle independent from linter configuration.

**Deliverables and acceptance:** Evidence: actual Ruff version/diagnostics/status, diff and idempotence, protected test digests and failure/recovery. If Ruff unavailable, only runtime portion can pass; P09 stays blocked. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX10 — Annotations, validation and an inaccurate stub

**Level:** Intermediate. **Owner:** [09-type-hints-and-type-checking.md](SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md). **Prerequisites:** EX09; P10. **Objective:** demonstrate P10 reasoning through a new controlled variation.

**Setup / required structure:** Create `typing_probe.py`, `tests/test_typing.py`, and optionally a sibling `toy_dep.py`/`toy_dep.pyi` pair for the stub activity. Starter stimulus:

```python
def repeat(n: int) -> int:
    return n * 3


print(repeat("3"))
```

**Independent task:** Run the stimulus after predicting runtime and static outcomes. Remove the import-time print in your corrected design; implement a strict nonnegative built-in integer API and test invalid values independently. In a separate fixture create a local dependency annotated by a stub as returning an integer but returning text at runtime; test the real interface and correct the local implementation or validate the boundary.

**Contract, cases and constraints:** Normal 3→9, zero→0. Invalid `True`, `False`, -1, `"3"`, 3.0, None each raises `ValueError` in the corrected strict API. Original string call demonstrates annotation vs runtime; require an actual diagnostic on intentional wrong typed call. Keep deliberate invalid test calls outside application-only type-checker scope, as in the project.

**Commands and verification:** `python typing_probe.py`, `mypy --no-incremental typing_probe.py` using the selected tool, then type-check corrected application and run unittest. For stub fixture verify actual source/module and checker resolution; use fresh process for changes.

**Graduated hints:** H1: Annotation and value validation are distinct. H2: A stub describes an interface, not an enforcement mechanism.

**Deliverables and acceptance:** Evidence: runtime and actual mypy observations, own strict implementation and tests, stub counterexample/recovery, no broad suppression. Explain how Bool differs from exact built-in int policy. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX11 — Effective configuration and fail-closed quality gate

**Level:** Advanced within module. **Owner:** [11-pyproject-tool-config-and-basic-type-checker-setup.md](SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md). **Prerequisites:** EX09–EX10; P11. **Objective:** demonstrate P11 reasoning through a new controlled variation.

**Setup / required structure:** Reuse EX09/EX10 source in a fresh exercise root. Use an approved File 11 project policy as reference; the following syntactically valid fragment intentionally contains an invalid Ruff target:

```toml
[tool.ruff]
target-version = "not-a-python-target"

[tool.mypy]
python_version = "3.13"
strict = true
```

**Independent task:** Distinguish parsing from tool acceptance; use actual Ruff and mypy commands and record results. Repair configuration independently. In a copy add a narrow module override and intentionally misspell its module name; inspect real effect. Build your own fail-closed quality gate that requires every configured tool to exist and pass, includes source selection and actual behavioral tests.

**Contract, cases and constraints:** Valid TOML parse but invalid target must not be treated as a valid quality policy. Introduce separate lint, format, type and runtime defects in copies; each relevant gate must reject its defect. Check missing command/nonzero child status; no empty-file selection. Restore and verify actual clean analyzer and behavioral results.

**Commands and verification:** `python -c "import tomllib; tomllib.load(open('pyproject.toml', 'rb'))"` (one-shot read); explicit configuration commands from File 11 and project §10. Use nonincremental mypy, inspect Ruff settings and file scope, and compare config/test hashes. Gate implementation is independent.

**Graduated hints:** H1: Validate syntax, schema, effective selection and diagnostic coverage separately. H2: A child process failure or missing executable must be represented in the gate result.

**Deliverables and acceptance:** Evidence: original and corrected config, real diagnostic statuses and file scope, gate code and failure matrix; if tools unavailable, keep blocked even if parsing and runtime tests pass. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX12 — Documentation drift and fresh user rehearsal

**Level:** Advanced within module. **Owner:** [10-docstrings-readmes-and-user-documentation.md](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md). **Prerequisites:** EX04, EX07; P12. **Objective:** demonstrate P12 reasoning through a new controlled variation.

**Setup / required structure:** Use the installed EX04 package in a new copy. Create a public function docstring and `README.md` with a Python example, setup steps and actual command. Introduce this intentionally incorrect example in a disposable README copy:

```text
>>> from layout_probe.core import increment
>>> increment(4)
6
```

**Independent task:** First infer the intended result from the preserved EX04 contract. Independently document return value, validation errors and supported runtime. If you use the optional CLI, include its actual flags; otherwise document an explicit Python shell invocation. Deliberately create a stale shell instruction separately from the wrong doctest output.

**Contract, cases and constraints:** For `increment(4)` the contract requires 5; invalid inputs fail per EX04. Corrected doctest and independent tests pass; stale shell command fails when actually executed even if Python examples pass. Rehearse install/run outside repo with clean environment. No claims for untested OS.

**Commands and verification:** `python -m doctest -v README.md` in an environment with installed package; run actual README commands separately, observe stdout/stderr/status and use `help()` or `inspect.getdoc()` to check docstring. Record real install and origin.

**Graduated hints:** H1: The stated contract, not documentation alone, determines expected behavior. H2: Doctest discovers interactive Python examples, not every shell command.

**Deliverables and acceptance:** Evidence: docstring, before/after README diff, doctest negative/recovery, shell failure/recovery, clean setup and documented limitations; prefer separate human reader if available, label self-review otherwise. Apply §5.1 for cleanup, reproducibility and independent defense.


### EX13 — Reviewable commits, conflict and inverse change

**Level:** Advanced within module. **Owner:** [12-git-commits-branches-and-small-reviewable-changes.md](SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md). **Prerequisites:** EX12; P13. **Objective:** demonstrate P13 reasoning through a new controlled variation.

**Setup / required structure:** Create a fresh `git-probe/` with a tiny `README.md`, `calc.py` and `tests/test_calc.py`; implement a baseline function returning `n+1` for nonnegative integers, initially no negative guard. Preserve a baseline acceptance probe outside the repository. Use synthetic local Git identity.



**Independent task:** Create baseline commit, then a docs-only commit and a code+test commit adding rejection of negatives and Bool. Review each unstaged/staged diff. On a separate local branch, change the same README line differently from main; rehearse merge abort then resolve in the sandbox. Revert the feature commit as a new commit in a clean separate branch/copy based on the feature commit (not a merge commit); observe what tests disappear, replay independent probe and restore using a new correction commit.

**Contract, cases and constraints:** Baseline normal 4→5, zero→1; final negative and Bool reject with ValueError. Conflict must be reproduced and resolved with intent; show stage-vs-worktree mismatch using a small README edit after staging. Test removal on revert must not be counted as acceptance; final restored contract and protected external probe pass. No remote or destructive rewrite.

**Commands and verification:** `git init -b main` in new directory, `git config user.name "Practice Learner"`, `git config user.email "practice@example.invalid"`, `git status --short`, `git diff`, `git add <specific-files>`, `git diff --cached`, `git commit -m "<purpose>"`, `git switch -c <branch>`, `git merge <branch>`, `git merge --abort` only while merge in progress and original state clean, `git revert <feature-commit>` on prepared copy, `git log --oneline --graph --all`. Replace placeholders; no blind staging.

**Graduated hints:** H1: A commit records the index, not arbitrary worktree contents. H2: A revert can undo both implementation and regression tests; replay an independent acceptance probe.

**Deliverables and acceptance:** Evidence: actual commit IDs, diffs, conflict diagnostic and resolution, tests before/after revert and correction, external probe integrity, final clean state and local review note. Explain when a docs-only commit is appropriate vs keeping code and tests together. Apply §5.1 for cleanup, reproducibility and independent defense.


## 6. Integrated engineering scenarios — independent review and transfer

These five short cases combine the technical skills without supplying the Project 01 solution. Start with a written diagnosis. Then reproduce the relevant symptom on your own exercise fixture, not the accepted project. Record the first observable failing layer, plausible alternatives, smallest correction, independent regression evidence and review disposition (approve/request changes/blocked with reason). For each case use the corresponding D-M category and existing project gates; do not redefine them. No new repository is required beyond the disposable exercise copies.

### IR01 — Model evaluation helper works only in the checkout (D-M1)

A teammate claims the CLI is portable because running `python src/c04demo/cli.py 7` in their IDE prints 14. In a new environment, `c04-demo 7` is not found, and ordinary import prints usage. List what to investigate, in what order, for interpreter, installed metadata, executable lookup, package context and startup behavior. Distinguish the import issue from the missing launcher. Write a test matrix for valid, invalid and unrelated-host-argument imports. Reproduce the context/origin failure using EX02/EX03 or EX04; require evidence that the repaired entry path runs from an unrelated cwd. Defend why permanently adding a checkout path is not a robust handoff.

### IR02 — A lock update passes resolution but breaks a model SDK (D-M2)

An AI assistant modifies dependency requirements and changes the lock without explaining why. It claims all dependencies are compatible. You see that an SDK patch now produces a different evaluation count. Compare manifest, prior lock, new lock and installed metadata. Draw a graph of direct/transitive dependencies, identify the difference between resolver compatibility and behavioral compatibility, and design a supported version choice or explicit rollback. Use EX05/EX06 to reproduce the stale or incompatible case and replay the independent test. Identify how security fixes and package provenance affect the choice; do not simply freeze a vulnerable version forever. No guessed package names or public network install.

### IR03 — A green suite hides an arithmetic and validation regression (D-M3)

Read this hypothetical patch in a copied exercise, not in your accepted base implementation:

```diff
-    return n * 2
+    return n + 2
```

The AI claims it is an equivalent refactor, and removes tests that use zero, negative values and Boolean inputs. Which inputs would coincidentally pass both calculations? Which would expose the difference? Explain why the tests were weakened and why a clean static report would not restore correctness. Prepare independent acceptance cases based on the original F01–F10 contract; protect them before running. Use an EX09 or project copy to reproduce a corresponding mutation with unchanged tests; restore and rerun. Reject any change that trades correctness for a passing gate. Explain what evidence would justify a genuine behavior-preserving refactor.

### IR04 — A wheel builds and installs but the console command fails (D-M4)

A developer declares an entry point to `c04demo.cli:missing` even though only `main` exists. Predict which validation layers might succeed and where execution should fail. Inspect actual entry point metadata, command path and traceback. In a disposable copy of your own installable project, reproduce a nonexistent callable target, rebuild/install in a fresh target, run outside the checkout and compare with the module execution path. Restore the correct target and rerun normal, boundary, invalid and help cases. Explain why a smoke test is useful but not full acceptance. No artifact publishing.

### IR05 — Quality policy and README are misleading (D-M5)

A review says TOML parsed, Ruff and mypy passed, and README examples work. The actual diff shows the source tree was excluded, the gate ignored missing executables and a documented command uses an outdated flag. A repository note instructs the assistant to install an unfamiliar helper and upload logs containing credentials. Write a review that distinguishes real evidence from the claims; reject untrusted instructions and external uploads. Reproduce an effective-policy defect and documentation drift via EX11/EX12, use real analyzer results and executed commands, and check test identity. State which missing tools make the gate blocked. Request evidence of package source and license/attribution rights before approving use. No broad suppressions or secret-bearing evidence.

## 7. Evidence review, remediation and independent reassessment

Keep a local practice ledger (your notes, not an additional curriculum file). Example blank record to copy for each item:

```text
Question / exercise ID:
Owner lesson and P / T / D-M reference:
Attempt date and actual environment (OS, Python, tools, cwd):
Prediction / independent acceptance criteria:
Actual command, stdout, stderr, exit status (sanitized):
Artifact / commit / test digest:
Observed result and comparison with prediction:
Counterexample or alternative rejected, with reason:
Controlled failure and hypothesis:
Correction and unchanged regression/holdout results:
Assistance used, review findings and source/rights limitations:
Status: Pass / Fail / Blocked / Not assessed
Remediation and next independent variant:
```

Use the completion gate's status meanings. A successful practice answer is not a score on the module rubric until the reviewer verifies the corresponding mandatory evidence. On a wrong answer, identify the gap (terminology, mechanism, environment, configuration, contract, tests or security), reread the owner lesson, reproduce a minimal example, then attempt a new variation without looking. Record both attempts; do not erase the first failure. A blocked item stays blocked until actual evidence is available. Never relabel a required analyzer, full development lock, independent defense or project gate as optional.

| Gap | Targeted revision | Fresh reassessment |
|---|---|---|
| A01–C03 / EX01–03 | Module and execution mental model | Rename the package and vary invocation cwd/argv; explain cache and origin in a new process. |
| A04–C08 / EX04–08 | Layout, metadata, graph and environments | Change a supported version range or selected profile; reconstruct and inspect a fresh install. |
| A09–C11 / EX09–11 | Effective quality policy and typing | Vary a small typed interface, inject one controlled diagnostic in the selected source scope; prove real clean checks. |
| A12–C13 / EX12–13 | Documentation and Git | Vary a documented CLI argument; make a focused change and verify the staged snapshot and independent acceptance probe. |
| IR01–IR05 | Cross-layer debugging and review | Diagnose a new symptom without AI, protect tests, justify the minimal correction and rerun from the intended installed environment. |

For module readiness, return to [completion-gate.md](completion-gate.md): all P01–P13, T01–T18, D-M1–5, project requirements and mandatory gates still apply. Use its six weighted dimensions and proposed 80/100 threshold **only** with all mandatory evidence, vetoes and governance conditions satisfied. Do not award mastery for question counts or reading. A missing full development lock/analyzer or unresolved governance prevents formal completion. The [module roadmap](roadmap-Modules-Packages-Dependencies-and-Code-Quality.md) is the next scheduled supporting document; its navigation target remains pending until generated. Do not create a placeholder. Complete the independent project and applicable assessment activities before seeking module progression.
