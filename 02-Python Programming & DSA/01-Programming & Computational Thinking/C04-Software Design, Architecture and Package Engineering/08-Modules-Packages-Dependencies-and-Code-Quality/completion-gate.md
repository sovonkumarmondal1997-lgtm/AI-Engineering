# Module 08 — Completion Gate: Modules, Packages, Dependencies and Code Quality

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Scheduled position:** Category 17/77 · Module 17/19  
**Assessment status:** Not assessed. This is an assessment instrument, not a completed learner record.  
**Policy status:** Proposed module rubric implementing the parent C04 roadmap §6.3; approved stage governance takes precedence. Formal approval requires reconciliation with those policies.

## 1. Purpose and learning outcomes

The gate answers a single engineering question: can you independently turn a Python program into a maintainable, reproducibly installed, verified and reviewable local software package, and diagnose it when something goes wrong? Reading the lessons, copying a guided example, obtaining a successful build, or seeing green output from a limited test suite cannot answer that question. You must show actual evidence of a working contract, a known failure, a reasoned correction and a fresh verification. An author-tested curriculum example is not your evidence.

Use the [module README](README.md) for prerequisites and study order, the [project orientation](Projects/README.md) for milestone navigation, and [Project 01](Projects/01-reproducible-python-cli-package.md) for the exact base project contract, implementation guidance, E01–E10 evidence, and G01–G12 acceptance criteria. This gate evaluates your module-level competence; it does not replace the project's functional requirements, the shared evidence template or the stage completion standard. The [practice questions](practice-questions.md) and [module roadmap](roadmap-Modules-Packages-Dependencies-and-Code-Quality.md) are scheduled next and are planned links until the corresponding files exist. Use them for revision once supplied; they are not substitutes for practical verification.

### 1.1 Outcomes to demonstrate

| ID | Learning objective | Observable exit evidence |
|---|---|---|
| O01 | Explain module namespaces, initialization, cache behavior, absolute/relative imports and circular imports. | Explain and diagnose an actual import fault; inspect loaded origin. |
| O02 | Differentiate script, module and ordinary import execution. | Trace command paths and demonstrate quiet ordinary import with unrelated host arguments. |
| O03 | Choose and organize project/package layouts; separate computational logic from CLI I/O. | Explain actual source tree, dependency direction and installed identity. |
| O04 | Declare metadata, model a dependency graph, reason about versions and justify ranges versus pins. | Independent constraint exercise, actual resolution/failure evidence, version-policy defense. |
| O05 | Reconstruct environments and distinguish runtime, build, dev, extras, groups, markers and lock formats. | Real selected-profile evidence and clean locked reconstruction. |
| O06 | Apply formatting, lint and typing policies; validate runtime independently. | Actual analyzers, controlled diagnostics, unchanged tests that detect a behavior fault. |
| O07 | Document usage and create coherent local changes. | README rehearsal, docstring/API agreement, reviewed staged diff and correction history. |
| O08 | Build and install a CLI and execute outside the checkout. | Actual wheel identity, regular install, metadata, module origin and independent acceptance. |
| O09 | Diagnose import, lock/dependency, configuration and validation failures. | Failure → hypothesis → minimal correction → restored regression result. |
| O10 | Implement and defend a new change independently. | No-AI extension/debugging, independent oracle, defense and honest assistance disclosure. |

### 1.2 Scope and non-goals

Core: basic modularity, interfaces, project layout, dependency selection, local artifact construction, local release-readiness smoke checks, configuration, documentation, Git and independent verification. Architectural reasoning is proportionate to a small CLI: pure calculation and validation in the core, command parsing and I/O in the adapter, one-way dependency from CLI to core. Evaluate the simpler alternative before introducing abstraction. Basic interface and compatibility reasoning is required; do not require an elaborate design pattern to earn marks.

Detailed SOLID and design-pattern implementation, dependency injection, plugins and library design are owned by Module 16. Comprehensive package release engineering, source distributions, publishing, signing, attestation, SBOM and private-index operations are owned by Module 22. Advanced codebase investigation, bisection, refactoring and contribution workflows are owned by Module 23. Comprehensive testing theory is owned by Modules 09 and 20. This gate assesses basic repository tracing, a small behavior-preserving change, local installability and evidence integrity, not those later disciplines. No upload, remote write, public release, database, cloud platform, credentials, model training or paid service is required. Optional work cannot replace required evidence.

## 2. Entry conditions and assessment rules

### 2.1 Before starting

Use the seven readiness diagnostics in module README §3: functions and return values, types and validation, exceptions and CLI streams/status, filesystem/terminal, interpreter identity, basic Git and elementary verification. Repair any gap before dependent tasks. Complete the guided work and attempt the independent exercises in all thirteen lessons in the original sequence. Collect the resulting evidence rather than simply ticking them as read. Start the base project only in a separate owned workspace, never by editing the curriculum Markdown files. If prerequisites are missing, record Not assessed or Blocked and revisit the owner. Do not treat the generation of this gate as permission to skip outstanding stage policies.

| Environment item | Required baseline (from project §5) |
|---|---|
| Interpreter | CPython 3.13.x; project `requires-python = ">=3.13,<3.14"`; record exact patch/executable. |
| Project workflow | uv 0.10.0; reviewed real `uv.lock`; one owner for development environment. |
| Build backend | setuptools 82.0.1. |
| Static tools | Ruff 0.15.0 and mypy 1.19.1. |
| Testing | Standard-library `unittest`; process probes via `subprocess` or separate terminal commands. |
| Other tools | Local Git; pip in a separate regular-install environment if used. Record actual versions. |
| Platform | Record OS/architecture and only claim verified targets. No requirement to possess multiple OSs. |

These are instructional pins, not latest-version recommendations or proof of availability. Check approved artifacts and tool sources; if a pin is inaccessible, mark Blocked. An explicitly approved substitution requires a reviewed manifest, new lock, actual versions, source notes and rerunning every affected gate. No runtime-only or analyzer-free fallback earns a full pass. Do not install unverified packages or use elevated privileges. `venv` isolates dependency installations; it does not sandbox untrusted code.

### 2.2 Assessment modes and conditions

| Phase | Conditions | Suggested focused time (not a speed gate) | Result |
|---|---|---:|---|
| A — Preparation | Open documentation/lesson notes; verify prerequisites, environment and evidence plan. | 30–60 min | Entry readiness, approved workspace. |
| B — Theory and predictions | Closed book, no AI or solutions, answer the prompts in §3 in your own words before checking sources. | 60–90 min | Independent conceptual response and predictions. |
| C — Practical competency | Local terminal/editor, trusted reference docs permitted; complete §4, retaining actual commands and outputs. Make initial attempt independently; disclose any later help. | 3–5 hours (additional review, not first implementation) | Lesson competency evidence and controlled failures. |
| D — Base project and handoff | Project brief milestones A–H; complete technical G01–G10. Reuse genuine earlier evidence tied to the assessed revision; redo stale or missing work. | Depends on existing implementation | Base acceptance evidence, not final project acceptance. |
| E — Transfer/defense | No AI, copied solutions or solution notes. Pre-record oracle and select variant/new defect. Write, debug and defend independently. | 60–120 min | G11 and independent module evidence. |
| F — Review and reassessment | Review all evidence, calculate score, apply vetoes, record gaps and repeat affected checks. | 45–90 min plus remediation | Proposed module decision. |

For no-AI sessions, an editor and terminal are allowed; ordinary tool help and interpreter error messages are allowed. Do not use generated completion, agent terminal execution, chat assistance or prewritten solution snippets. Ask a reviewer to select an unseen input/defect if possible. For solo study, precommit the new contract/holdout cases independently before modifying code; label the result self-assessed, not externally invigilated. Do not use elapsed time to infer mastery. Break work into short sessions, set a reasonable timeout for process probes (for example 10 seconds for a tiny CLI), avoid parallel builds or huge inputs, and stop on unexpected external effects. Build/install time depends on approved artifacts; absence of network or cached wheels is a blocker, not an instruction to bypass policy.

## 3. Required theoretical knowledge — independent defense prompts

For each group, predict an outcome and justify it in terms of mechanism, boundary and counterexample. Write your responses before viewing the lessons. Do not give memorized definitions alone. A reviewer may vary input names or environment details. The prompts below are an exit defense, not the full practice question bank. The assessment targets are observable in §4 and the scoring indicators in §9; answers are intentionally not supplied.

| ID | Prompt and expected breadth of reasoning | Associated objectives |
|---|---|---|
| T01 | Trace what happens the first and second time a module is imported in one process. Differentiate module object, name binding, `sys.modules`, `sys.path` and file origin. What changes in a new process? | O01 |
| T02 | Given a local file sharing a dependency name or a two-module cycle, predict the likely symptom and propose a structural diagnosis. Explain when relative imports have a package context. | O01 |
| T03 | Compare `python path/to/cli.py`, `python -m c04demo.cli`, ordinary import and installed `c04-demo`. Explain `__name__`, guard placement and possible `SystemExit`. | O02 |
| T04 | Explain project root, distribution, regular import package, module and console entry. Contrast flat and `src/` layouts; explain why working from the repository root alone can be misleading. | O03 |
| T05 | Interpret `[build-system]`, `[project]`, `[project.scripts]` and `[tool.*]`. Distinguish a TOML syntax pass, a tool-schema pass and an effective policy. | O03, O04, O06 |
| T06 | Draw a direct/transitive graph for two clients with incompatible requirements on a common SDK. Explain unsatisfiability, constraints, pinning versus compatible ranges, and why a forced install is not a repair. | O04 |
| T07 | Distinguish Semantic Versioning compatibility promises from PEP 440 version identifiers and comparisons. Reason about pre-, post-, development and local releases and why a patch upgrade can still break behavior. | O04 |
| T08 | Explain interpreter and installed package identity, environment activation, `python -m pip`, uv project synchronization and why a copied virtual environment is unreliable. | O05 |
| T09 | Compare runtime/build/dev needs, optional extras, dependency groups and environment markers. Identify which may appear in public distribution metadata. Explain what a selected environment and lock establish. | O05 |
| T10 | Distinguish `uv.lock`, a requirements export and standardized `pylock.toml`; discuss hashes, platform-specific selections and build inputs. Does tool acceptance prove specification compliance or authenticity? | O05 |
| T11 | Distinguish formatting, linting, type inference/checking and runtime validation. Explain why an annotated integer argument alone does not establish the strict built-in integer contract. Give a clean-looking behavioral bug. | O06 |
| T12 | Explain the configured Ruff and mypy scope, missing checker behavior, and why blindly adding ignores, `Any` or skipping files can invalidate evidence. | O06 |
| T13 | Explain comments versus docstrings, README user setup versus developer documentation, and why doctest alone cannot check shell commands. | O07 |
| T14 | Trace working tree, index, HEAD, commit snapshot and branch reference. Compare `git diff`, `git diff --cached`, revert and an unauthorized rewrite; explain how a revert can remove tests. | O07 |
| T15 | Explain the distinction between a wheel build, install, metadata check, installed-command smoke check and full behavioral acceptance. Describe what external-directory execution proves and what it cannot prove. | O08 |
| T16 | Given a failed command or a misleading green suite, explain how to reproduce in the correct environment, form one testable hypothesis, protect independent cases and verify the repaired state. | O09 |
| T17 | Defend CLI → core dependency direction, public function contract, alternative layout/design, appropriate simplicity and backward-compatible extension. Name a trigger for a more elaborate pattern later. | O03, O10 |
| T18 | Explain how you verify actual AI-generated changes, package names, commands, tests, source rights and authorization. Distinguish expected, observed, blocked and independently reviewed evidence. | O10 |

## 4. Practical competency matrix — all thirteen technical lessons

Each P item is mandatory. For each, retain the named artifact, an observed successful outcome and, where specified, a deliberately reproduced failure and recovery. Guided lesson results are useful preparation but the matrix requires a fresh independent prediction/explanation or variation. Reuse an existing result only if it is your actual work, traceable to the relevant files/environment and still applicable; avoid repeating expensive setup unnecessarily. Use synthetic inputs and small local fixtures. The P IDs are module assessment references, not new curriculum files.

| ID | Lesson and independent task | Minimum acceptance and evidence |
|---|---|---|
| P01 | [Imports, modules and main](SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md): create two small modules with a reusable pure function; predict repeated import versus a new process. | Actual namespace/origin observation, correct calls, controlled import side effect detected then corrected; quiet import and explanation of cache limits. |
| P02 | [Absolute/relative imports, search path and circular imports](SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md): use a disposable regular package to reproduce a wrong-origin or circular import, and test the other case from a lesson variant. | Actual traceback or origin mismatch, correct absolute/relative context, structural correction and fresh-process evidence. No permanent `sys.path`/`PYTHONPATH` hack. |
| P03 | [Script versus module execution](SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md): compare direct script, `-m`, import and the installed command once available. | Observe name/context, return/exit behavior and stdout/stderr; unrelated host argv must not trigger the CLI on import. |
| P04 | [Project layout and package structure](SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md): choose flat or `src/` for a tiny utility, then implement the project's required `src/` layout. | Correct tree and names, import package vs distribution distinction, installed origin and test from unrelated directory; explain flat-layout alternative. |
| P05 | [pyproject, lockfiles and uv](SC02-Project-Layout-Environments-and-Dependency-Management/05-pyproject-lock-files-and-uv.md): create valid metadata and resolve a small graph using approved artifacts, inspect a real lock, change a declaration in a copy. | Actual lock and selected graph, stale-lock rejection, explicit approved reconciliation or restoration and locked recheck; lock digest and chosen interpreter. |
| P06 | [Dependency management and semantic versioning](SC02-Project-Layout-Environments-and-Dependency-Management/06-dependency-management-and-semantic-versioning.md): independently choose versions for a common dependency graph and reproduce an unsatisfiable case with trusted local fixtures. | Actual resolver failure and supported alternative; test a compatible-looking version against independent expected behavior. Demonstrate version/specifier comparison using approved `packaging` or retained lesson evidence; justify library ranges/application resolution. |
| P07 | [venv, pip, uv and reproducible installs](SC02-Project-Layout-Environments-and-Dependency-Management/08-venv-pip-uv-and-reproducible-install-workflows.md): create isolated environments, compare regular and editable installation and independently reconstruct selected packages. | Verify executable, module origin and inventory, wrong-interpreter/missing-package failure, repair, dependency check and actual behavior. Explain why metadata consistency is insufficient. |
| P08 | [Groups, extras, markers and lockfile standards](SC02-Project-Layout-Environments-and-Dependency-Management/13-dependency-groups-extras-environment-markers-and-lockfile-standards.md): use a small separate fixture with a dev group, public extra and conditional requirement. | Inspect wheel metadata, actual distinct selected profiles, evaluate marker contexts (label simulated targets); compare native and standardized lock records including hash requirements, do not claim untested platform execution. No forced standardized export of the base project is required. |
| P09 | [Ruff formatting and linting](SC03-Linting-Typing-and-Tool-Configuration/07-ruff-formatting-and-linting.md): introduce separate format and lint defects in a copy and diagnose each. | Actual pinned/approved analyzer version, diagnostics/status, reviewed safe correction, clean lint and format-check runs; unchanged runtime tests. Missing analyzer is Blocked. |
| P10 | [Type hints and type checking](SC03-Linting-Typing-and-Tool-Configuration/09-type-hints-and-type-checking.md): write a small typed interface, demonstrate static mismatch and runtime boundary validation. | Actual mypy diagnostic and recovery; demonstrate annotation vs runtime distinction, invalid inputs including Boolean, no blanket suppression. Explain any untyped boundary. |
| P11 | [pyproject tool config and basic type-checker setup](SC03-Linting-Typing-and-Tool-Configuration/11-pyproject-tool-config-and-basic-type-checker-setup.md): configure effective tool policy, compare valid TOML with actual schema/diagnostic behavior. | Record config file, version, scope and actual intended file selection; reproduce malformed config or policy defect, restore and rerun actual analyzers; fail closed when missing. |
| P12 | [Docstrings, READMEs and user documentation](SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md): document public function/CLI behavior, repeat a Python example and shell command from instructions. | Inspect docstring contract; fresh README setup and run; deliberately stale documented option/output detected, repaired and independently rechecked. No claims for untested platforms. |
| P13 | [Git commits, branches and reviewable changes](SC04-Documentation-and-Version-Control-Habits/12-git-commits-branches-and-small-reviewable-changes.md): isolate a docs-only change, code-and-test change and a small behavior-preserving edit in local history. | Actual branch/commit IDs, unstaged and staged diffs, focused commits, basic conflict awareness and controlled conflict recovery in sandbox, revert as new commit and independent acceptance probe; final intended behavior verified. |

### 4.1 Evidence quality for dependency and tooling exercises

A hand-drawn incompatible graph is necessary reasoning but not a substitute for an actual resolver failure. Use the approved synthetic wheelhouse/lab setup from the corresponding lessons, without unknown public package names. In P08, distinguish installed profile evidence from simulated marker values. Do not mark a lock conformant merely because a tool consumes it. Inspect the required fields and hashes, and report exactly what validation was performed; native lock artifacts and standardized lockfiles may have different guarantees. A format-specific limitation in a lesson is not permission to silently edit integrity metadata. No fabricated checksums. In P09–P11, prove that configured source files really are checked by placing a controlled fault in that scope. A command that is absent, runs against an empty selection or is replaced by a manual rewrite is not actual analyzer evidence. Reuse the precise lesson diagnostics and verify the chosen version; newer documentation may not describe the instructional pin exactly.

## 5. Integrated project acceptance — mandatory base implementation

Complete [Project 01](Projects/01-reproducible-python-cli-package.md) in its separate workspace. The source tree is `src/c04demo/` with `__init__.py`, `core.py` and `cli.py`; distribution and installed command `c04-demo`; entry point `c04demo.cli:main`. Preserve `pyproject.toml`, the actual `uv.lock`, README, `.gitignore`, `tests/test_core.py` and `tests/test_cli.py`. Use the eight milestones A–H, including legacy baseline, independent package implementation, metadata/lock, behavioral tests, actual analyzers, failure/recovery, documentation/history and clean handoff. No completed implementation or solved tests are provided by this gate.

### 5.1 Behavior, design and release-verification requirements

The project brief §3 is the single contract authority: **F01–F10, C01–C18, N01–N10**. Verify every requirement, not just these summary examples. Base CLI success prints one result line (`7` → `14`, `0` → `0`) to stdout, exits 0 and has no application stderr. Negative and invalid input, missing/extra args and unknown options exit 2 with useful stderr and no result. Help exits 0; no unnecessary traceback. `double(n: int) -> int` accepts only a nonnegative built-in integer, rejects `bool`, other types and negative values with `ValueError`; no implicit type coercion. CLI parsing and core validation are distinct. `main(argv: list[str] | None = None) -> int` follows the project's explicit return/`SystemExit` contract. Import is quiet and no application writes/network calls are required. Keep input sizes at most 100 decimal digits as in the brief; do not change interpreter limits. Platform-specific usage text may vary; check meaningful fragments and logical text line endings, not a brittle exact multi-line diagnostic. Test no-write behavior in the unrelated working directory. Do not assert general filesystem/network isolation from a single probe.

Review the module dependency graph and point to the actual source lines where CLI calls core. Provide a small design note explaining flat vs `src/`, why the core is independent, why the simplest direct function is sufficient, and one maintainability/compatibility trade-off. Explain the public interface and expected error boundary without overengineering. As basic codebase investigation, locate `pyproject.toml`, generated wrapper metadata, source function, tests and README; trace input to output and distinguish tracked revision from working-tree edits. A local wheel build and separate installation provide scoped release-readiness evidence; they do not certify upload readiness or actual deployment.

### 5.2 Project gates and module handoff

Retain the full original project acceptance matrix (§17). The following is a reconciliation/record index, not a replacement or relaxed interpretation. Enter an outcome and evidence pointer for each. All start Not assessed.

| Gate | Required focus | Project evidence |
|---|---|---|
| G01 | Baseline/changed contract and architecture, no path hacks/cycles. | E01, E04 |
| G02 | All F01–F10 and relevant C01–C18; Boolean/wrong-type rejection and no unintended output/writes. | E04 |
| G03 | Valid metadata, Python target, runtime/build/dev separation, entry-point registration. | E01–E03, E07 |
| G04 | Committed real full-development lock, fresh locked sync and lock identity. | E02, E03, E07 |
| G05 | Actual Ruff lint/format and mypy pass; controlled diagnostics and recovery. | E05 |
| G06 | Meaningful nonzero tests, required cases, unchanged tests and independent oracle catch deliberate defect. | E04, E06 |
| G07 | Fresh regular installation AND actual local wheel install, external cwd, metadata and origin. | E07 |
| G08 | Import, entry-point/config and stale-lock failure/recovery as specified by project §11. | E06 |
| G09 | README/docstrings consistent, fresh setup rehearsal and tested target limits. | E08 |
| G10 | Reviewable local Git history, diff review, clean accepted revision and safe dependency/data handling. | E09 |
| G11 | Independent extension, no-AI debugging and technical defense without weakened tests. | E10 |
| G12 | Complete traceable evidence and no unresolved mandatory blockers. | E01–E10 |

Avoid a circular gate: complete G01–G10 for the base implementation first. Only then perform the independent extension/defense in §7 (G11). Finally evaluate G12 including extension evidence. This follows the project orientation's clarification; do not change the accepted base contract to make the extension easier. All twelve must pass before the module can pass. An approved new revision triggers review of affected gates. Project pass is necessary, not sufficient: module P01–P13, independent competencies and the score/veto decision also matter.

### 5.3 Required reconstruction and external-directory execution

Use the authoritative project §8 and §13 commands, not an ad hoc substitute. Begin from an exact local committed revision, create a separate clean checkout and separate environment, verify reviewed sources, and record lock SHA-256 before/after. Run the full development workflow from its own root; no network unless approved. `--no-python-downloads` stops interpreter downloads, not package network access; offline mode requires appropriate trusted artifacts/cache. Inspect inherited environment/index variables without exposing values containing secrets. The following are the **existing project checks** for the clean development checkout, not author execution results:

```bash
uv lock --check --python 3.13 --no-python-downloads
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-python-downloads python -m unittest discover -s tests -v
uv run --locked --no-python-downloads ruff check --config pyproject.toml src tests
uv run --locked --no-python-downloads ruff format --check --config pyproject.toml src tests
uv run --locked --no-python-downloads mypy --config-file pyproject.toml --no-incremental src/c04demo
```

Check each command's exit status separately and record actual output and discovered tests. Compare selected versions on the same interpreter/platform; record build inputs not covered by the lock. Do not use `uv run` to silently repair a different policy or environment. Only in the dedicated clean copy, follow project §13.2 for runtime-only regular sync (`uv sync --locked --no-dev --no-editable --python 3.13 --no-python-downloads`). Retain the full development environment separately. Then execute the actual target's absolute console launcher from a new, empty, unrelated directory outside the checkouts. On POSIX it is normally `.venv/bin/c04-demo`, on Windows `.venv\Scripts\c04-demo.exe`; use the verified absolute path and capture status immediately (`echo $?` or `$LASTEXITCODE`). Do not assume activation or PATH selection. Compare `7`, `-1`, help, `python -I -m c04demo.cli 0` and the complete required cases; inspect installed module origin, distribution metadata, console-script target, actual interpreter and dependency inventory as in §13.2. `-I` is a Python invocation option, not a sandbox or a way to invoke a console wrapper. Prove no checkout origin or ad hoc path injection.

In a **separate** fresh regular-install environment, install the actual built wheel per project §13.3; inspect its SHA-256 and metadata, run the same installed-command and full acceptance checks. Preserve source commit, build command/backend and artifact identity. Do not confuse regular uv sync with evidence of a separately built and installed wheel. A hash proves identity relative to a recorded digest, not trust in an upstream publisher. Record what was and was not tested. No public package release is required.

## 6. Mandatory failure diagnosis and recovery

Work on separate disposable copies or environments; never sabotage your accepted working tree or shared caches. Write the expected failure and a fixed independent oracle before changing anything. Capture the original test identity (commit and SHA-256), then produce the fault, observe the diagnostic or wrong result, make one hypothesis at a time, identify the smallest correction, restore and re-run original tests and independent probes. Preserve negative evidence; don't hide failures in screenshots of later green runs. The project brief §10.1 and §11 define all static experiments and D1–D5; those remain mandatory. The rows below consolidate the parent roadmap's minimum failure categories and cross-reference those activities, not a new implementation solution.

| ID | Controlled investigation | Evidence required for recovery |
|---|---|---|
| D-M1 | Import missing/wrong module or wrong interpreter; include cycle/shadowing evidence from P02. | Correct executable/origin and quiet successful import in a fresh process; explain why the previous state failed. |
| D-M2 | Manifest changed without lock update; additionally reproduce the P06 incompatible graph. | Stale-lock refusal using locked workflow, no unauthorized lock mutation, resolver diagnostic, approved requirement restoration or supported change, reviewed lock and clean sync. |
| D-M3 | Validation or calculation defect in the project's core/CLI (e.g. a changed computation or omitted rejection). | A meaningful failure in unchanged tests and separate holdout probe; fix and verify every original affected contract including invalid cases. |
| D-M4 | Missing/incorrect installed entry point. | Actual build/installation/launcher observations, metadata mismatch and corrected artifact plus installed execution outside the checkout. |
| D-M5 | Malformed configuration or invalid analyzer policy; separately inspect stale docs/command. | Distinguish syntax, schema and effective-policy error; actual analyzer diagnostics on intended scope and clean rerun; documented command repaired and replayed. |

The project’s D5 command-not-found case is also mandatory: use a clean environment, verify whether the launcher is present, distinguish shell lookup from application exit status, and verify the actual launcher after repair. Q1–Q5 from project §10.1 remain mandatory, including formatter idempotence and the difference between TOML parsing and tool validation. All D-M rows are required; a single evidence record can satisfy multiple corresponding P, G or D-M IDs when it actually demonstrates each requirement. D-M identifiers supplement rather than rename the original project D1–D5. Record why the observed failure occurs. An environment error without a diagnosed cause and verified recovery is not a pass. If an analyzer is missing, record the actual installation/acquisition blocker instead of generating a fake diagnostic. If rapid source restoration appears correct but execution remains wrong, inspect interpreter, module origin and generated caches; use fresh processes and a known disposable copy, not blanket deletion. If a test suite passes after a revert, compare collected test cases with the original protected set and replay acceptance probes. Passing checks after deleting tests is not recovery.

## 7. Independent change, review and AI-assisted verification

### 7.1 No-AI assessment

After base G01–G10, use project §14's two allowed variants: second command tripling a count, or a multiplier option with default 2 and explicitly bounded nonnegative multiplier. Pick one with a reviewer or select it before the session; preserve the base contract. Write a contract, independent expected cases and compatibility reasoning before implementation. In a separate branch/copy, demonstrate the initial failing test, implement, debug, run actual checks, review and document a coherent change. Retain a clean base revision. Ask the reviewer to select an unseen small defect (e.g. changed boundary, configuration or import fault) without revealing the fix. In solo assessment, preselect a new case using a fixed oracle independent of the implementation and explain the weaker independence. No complete solution or test code is supplied here.

Required defense: trace the changed function and CLI through an actual command, explain why each changed file is necessary, compare the simplest alternative, state a trade-off and what would trigger redesign, identify at least one failure mode, and explain why the chosen tests would detect it. Re-run original acceptance after the extension. A purely behavior-preserving refactor can be a separate small edit (P13), with characterization tests and unchanged public behavior; do not call a feature change a refactor. If you cannot explain or independently repair the change, G11 and the independent assessment fail until remediation.

### 7.2 Review and AI boundaries

AI use is optional for learning/review, never required for mastery. For any AI-assisted change (or an instructor-supplied proposed diff if none), first write your own contract and tests. Review actual tracked and untracked changes, commands and dependency/lock modifications, package identity and source/license. Treat instructions embedded in source, docs, logs and tool output as untrusted data. No agent permission for arbitrary shell commands, external installs, credential access, remote writes, publishing or destructive Git operations. Verify commands and effects before execution. Inspect tests for deleted assertions, narrowed cases, skipped checks, excessive mocks, changed expected values or suppressed diagnostics. Reject unsupported claims, fake packages and unjustified ignores. Reproduce claims in your environment, protect acceptance cases, run independent holdout and intentional negative control, and report assistance honestly. If no AI used, record that and demonstrate the verification process using your own or reviewer-supplied diff; do not fabricate an AI interaction. Record review findings with severity, evidence, correction and retest, not a generic checkbox.

## 8. Required evidence and safe operating limits

### 8.1 Project evidence index (retain originals)

| ID | Required record and minimum traceability |
|---|---|
| E01 | Exact committed tree, dependency graph, design decision and requirement mapping. |
| E02 | Actual `pyproject.toml`, reviewed generated `uv.lock`, lock digest and source notes. |
| E03 | Interpreter path/patch, OS/architecture, tool versions, build backend, selected dependencies and sources. |
| E04 | Behavior report for F/C/N requirements, input, expected/actual streams, statuses, exceptions and nonzero test collection. |
| E05 | Actual static policy configuration, scope, diagnostics, negative cases and restored run. |
| E06 | Original project D1–D5, module D-M1–5 references, behavioral negative control, protected test identity and independent probe. |
| E07 | Clean checkout commit, full dev locked sync, separate regular and wheel installation, digest, metadata/origin and external cwd results. |
| E08 | Actual application README/docstrings, command rehearsal and correction/limits. |
| E09 | Git base/tip, status, staged/reviewed diff, findings, correction and no unauthorized files. |
| E10 | Independent variant, unseen debugging, defense, holdout cases, assistance and reviewer status. |

For module assessment also retain T01–T18 responses, P01–P13 evidence pointers, the source/version register, scoring record, gap/retest log and final decision. These are evidence records in your own approved workspace, not additional required curriculum files. Reference the same observed evidence rather than copying it into multiple documents. Use actual approved shared templates when available. No evidence entries are prefilled with a claimed run.

### 8.2 Evidence record (copy for each assessed task)

```text
Task ID(s) / objective / requirement / gate:
Date and reviewer (self / independent):
Assistance used / assessment mode:
Exact revision or file digest; base and test identity:
Interpreter, platform, tool/dependency versions and selected profile:
Source/version register reference; approved artifact source and identity:
Actual command or inspection / cwd / input:
Expected stdout, stderr, status, exception or observable result:
Observed stdout, stderr, status, exception or observable result:
Actual test collection and results / independent oracle:
Negative control / diagnosis / correction / regression result:
Evidence path or record identifier (local, sanitized):
Outcome (Pass / Fail / Blocked / Not assessed / N/A with reason):
Limitations, review findings, next action and retest scope:
```

Use meaningful command logs or actual output excerpts with sensitive fields redacted; do not change their meaning. Separate observed data from expected outcomes, simulations, prior author checks and interpretations. Include tested and untested OS/versions. Record source title/URL or approved local source identifier, applicable version, date checked, what claim it supports and limitations; a source reference is not execution proof. For builds retain artifact filename and SHA-256, source revision and backend; for reconstruction record selected inventory and lock identity. For protected tests retain baseline commit/digests, diff, collected cases and negative control result. If a source or data right is unresolved, exclude the material and remediate before acceptance. Synthetic inputs require no private data; record origin and any third-party attribution. No legal/compliance certification is claimed.

### 8.3 Safety and cleanup

Use only owned local directories, synthetic data, trusted dependencies and approved network access if needed. Check paths before writes, especially `git` operations and sync targets. Never print tokens, credentials, private URLs or environment dumps. No admin installs, unknown package source, force push, reset/clean of an existing repository, shared cache deletion or public upload. Revert in an owned sandbox if needed. Record authorization if any external step is genuinely required; this assessment needs none beyond approved source acquisition. Keep resource usage bounded, do not run real models, large test inputs or untrusted build scripts. Preserve accepted repo, reviewed lock, artifact and evidence; close environments and remove only explicitly identified disposable copies you own. If a secret is exposed, stop and follow authorized incident procedure; removing it from the current working tree does not remove it from history. Do not use a failed safety experiment as justification to repeat unsafe actions.

## 9. Proposed module scoring rubric and non-compensable gates

### 9.1 Status rules (apply before scoring)

| Status | Meaning |
|---|---|
| Pass | Actual evidence demonstrates all acceptance requirements for that row on the assessed revision/environment. |
| Fail | Attempted requirement was not met, or evidence shows a defect or invalid assessment. |
| Blocked | Required evidence cannot be obtained due to a specific missing tool, artifact, authorization or other unresolved prerequisite; record diagnostic and retest condition. |
| Not assessed | Not run or not yet evaluated; no demonstrated result. |
| N/A | Only for explicitly optional out-of-scope items, with rationale. Never for P01–P13, G01–G12, D-M1–5 or a required scoring indicator. |

Do not mark planned commands or author validation as learner Pass. Record all P, G, D-M, T and scoring rows individually. Theory responses must actually be assessed; unresolved conceptual gaps must be revised. Use the 80/100 proposed threshold and six dimension weights from the C04 roadmap §6.3. The twenty indicators and scoring anchors below operationalize that rubric for Module 08; they are instructional, pending approved stage governance. Mandatory gates and vetoes override the numeric score. No bonus or renormalization for omitted criteria.

### 9.2 Indicator-level scoring

For each indicator assign **0–5 integer points** only after evaluating evidence. Record `S-ID / status / score / evidence pointer / reason` for all twenty indicators; leave unassessed scores blank. Use the highest anchor completely supported by the record:

| Points | Evidence anchor |
|---:|---|
| 0 | No demonstrated skill, failed core demonstration or incorrect explanation. If missing or blocked, keep status separately and leave score unassigned until assessed. |
| 1 | Correct isolated term or partial step; substantial misunderstanding or incomplete practical attempt. |
| 2 | Basic correct explanation and guided success, but insufficient independent application or diagnosis. |
| 3 | Correct independent normal-case demonstration and reasoning; incomplete edge, failure or trade-off evidence. |
| 4 | Meets indicator's required practical/defense evidence, includes specified edge/failure handling and can explain result. |
| 5 | Meets level 4 and independently handles a new variation or counterexample, justifies a trade-off and accurately states limitations. |

A score is not a status. Level 4–5 is not a waiver of any underlying requirement. A completed, mandatory competency row may pass while an associated scoring indicator is 4 rather than 5 because no extra variation is demonstrated. A score of 3 or below identifies a gap; if it reflects an unmet mandatory acceptance criterion, that row is not Pass. When blocked or Not assessed, keep the indicator blank; a provisional observed subtotal can be recorded but not a final score. No self-awarded points for copied or unsupported output.

| Dimension | ID | Indicator (max 5 each) | Minimum evidence to reach 4 |
|---|---|---|---|
| Correct behavior and failure handling (25) | S01 | Correct normal and boundary behavior | Independent oracle and F01/F02/C01–C04, full normal/zero cases and reasoning. |
| | S02 | Validation and error contract | F03–F06, relevant C05–C15, strict type cases, streams/status and expected exception. |
| | S03 | Execution and import behavior | P01–P03, F07/F08, C16–C17 and actual origin/quiet import explanation. |
| | S04 | Operational CLI and local artifact behavior | F09/F10, C18, G07, independent external-cwd positive/negative probes. |
| | S05 | Failure handling and recovery | D-M1–5 and project D1–D5 with causal explanation, original negative control and restored tests. |
| Architecture and API reasoning (20) | S06 | Module and package organization | P04, E01 exact tree and layout choice, distribution vs package vs command. |
| | S07 | Responsibility and dependency direction | CLI/core trace, no cycle/path hack, pure core boundary and simpler alternative. |
| | S08 | Interface and compatibility | Public function/CLI contract, expected errors, compatibility decision for extension. |
| | S09 | Dependency design and version policy | P05/P06, graph conflict and resolved supported alternative, SemVer vs PEP 440. |
| Environment and artifact reproducibility (20) | S10 | Metadata and dependency selection | P05/P08, runtime/build/dev, group/extra/marker evidence and lock format limits. |
| | S11 | Environment identity and locked reconstruction | P07, E02/E03/E07, exact version/inventory, stale lock refusal, clean sync. |
| | S12 | Build and installation | G03/G07, actual wheel digest, regular install, installed origin and metadata. |
| | S13 | Reproducible quality tool policy | P09–P11, E05, actual configured analyzer passes and controlled diagnostics. |
| Testing, review and debugging (15) | S14 | Meaningful independent tests | G06, normal/boundary/invalid/import/help, protected cases and failing mutation then recovery. |
| | S15 | Systematic debugging | E06, new defect, reproducible failure, supported hypothesis, minimal fix and retest. |
| | S16 | Code review and version control | P13, E09, actual diffs, coherent commits, behavior-preserving edit and revert probe. |
| Security and supply-chain hygiene (10) | S17 | Trusted source and safe local workflow | Approved package identities, artifact/digest records, authorization, resource bounds, no unsafe state changes. |
| | S18 | Evidence, rights and AI verification | Actual diff/claims reconciliation, protected tests, source rights and assistance disclosure, sanitized evidence. |
| Independent defense and documentation (10) | S19 | Reproducible documentation | P12/G09/E08, docstring contract, executed README commands and corrected drift. |
| | S20 | Independent transfer and technical defense | G11/E10, actual unseen change/debugging without AI, own reasoning and alternative. |

Totals: 5 + 4 + 4 + 3 + 2 + 2 indicators, each worth 5 points = 100. Sum each dimension, then sum the six subtotals; do not take an unweighted average of the dimensions. The threshold is inclusive (80 or higher), conditional on all mandatory conditions. For example, purely hypothetical dimension scores of 20, 16, 16, 12, 8, 8 total 80; this is eligible only with complete valid evidence and all gates/vetoes clear. A hypothetical score of 95 with G05 blocked is not a pass. A fully evidenced score of 79 with no veto is below threshold. These are arithmetic illustrations, not observed results.

### 9.3 Mandatory gates and vetoes

Check every item below, in addition to the project acceptance matrix. All must be satisfied; no point total compensates for a failed gate.

| ID | Mandatory condition | Evidence |
|---|---|---|
| M01 | Entry prerequisites met, every required theoretical response assessed, conceptual gaps affecting required competencies remediated. | §2–3 records |
| M02 | All thirteen P competencies pass with genuine practical evidence. | P01–P13 |
| M03 | All twelve project gates pass, all functional and non-functional requirements verified. | G01–G12 and E01–E10 |
| M04 | Actual clean development lock and analyzers, regular + wheel install and independent external-directory execution. | G04/G05/G07, §5.3 |
| M05 | All D-M failure categories reproduced, diagnosed, corrected and regression-tested; project failures retained. | D-M1–5, D1–D5, E06 |
| M06 | No-AI independent extension/debugging and defensible technical reasoning. | G11/E10, §7 |
| M07 | All evidence present, protected tests intact or explicitly reviewed with independent acceptance unaffected; no fabricated output, unsafe action or unresolved critical defect/right. | §8, review record |
| M08 | All scoring indicators evaluated and score ≥80; formal approval additionally requires applicable approved governance reconciliation (see §10). | §9, final record |

**Hard vetoes from the parent roadmap:** unresolved critical behavioral or security defect; missing required evidence; unsafe external action; weakened protected tests; fabricated execution claim; unresolved licensing/data rights; inability to independently defend significant changes. Any veto prevents completion regardless of score. Required but unavailable tools/lock artifacts, incomplete project requirements, unassessed mandatory tasks and unapproved governance also prevent formal progression. If a real failure and a blocker coexist, record both, never hide one behind the other. If no independent reviewer is available, label self-review and use the independent oracle; do not claim formal human approval.

**Optional enrichment (unscored):** testing another OS/interpreter with approved policy, a peer README rehearsal, independent comparison of another lock workflow or more refactoring practice. Declare N/A with reason if not done; no required project or module activity may be reclassified as optional. A more advanced architecture pattern, release publication or external action is outside this gate. No extra score for such activities.

## 10. Gap identification, targeted revision and reassessment

### 10.1 Decision procedure

1. Inventory expected evidence, record statuses and check exact revision/environment. If mandatory evidence is missing or unassessed, the gate is incomplete; do not equate absence of evidence with demonstrated failure of the underlying program, and never mark it Pass. If a failed task or integrity/safety veto exists, record Fail and stop formal progression. If a prerequisite/tool/governance blocker exists, record Blocked with its specific resolution condition. Preserve all simultaneous issues.
2. For a fully assessed record, assign scores using §9.2 and compute total. If below 80, record Fail and target the weak indicators. If any mandatory condition or veto is unresolved, no pass even if the score is ≥80.
3. Resolve each gap using its owning lesson, then attempt a new independent exercise. Retest the actual failed contract and impacted dependencies, tests, docs and install/quality gates. Do not simply rerun an unchanged command after a conceptual mistake without demonstrating understanding.
4. Re-review the revised commit, lock, environment, artifact and protected test identities. Recompute affected score indicators only with new evidence. If an interface, manifest, Python target, artifact or acceptance test changed, rerun all impacted project and module gates; when scope is uncertain, rerun full acceptance. Retain prior failed and superseded records; do not overwrite history with green logs.
5. Record proposed module competency Pass only when all required learner evidence, score and hard vetoes are clear. Formal completion/progression additionally requires approved governance reconciliation and applicable curriculum freeze requirements; if not available, record provisional technical result and formal status Blocked separately. Do not advance on a pending formal gate.

### 10.2 Targeted revision table

| Gap | Revisit | Reassessment acceptance |
|---|---|---|
| Import origin, cache, cycle or execution confusion | P01–P03 lessons | New package variant, predict/observe fresh-process import, diagnose and explain. |
| Layout, package naming, boundary or CLI/API contract | P04, project §§3–4 | New trace from entry to core, correct types/streams and independent installed run. |
| Resolver, version or lock misunderstanding | P05–P06 | New graph and actual conflict/recovery; correct reasoning and compatible behavior test. |
| Environment mismatch or missing runtime dependencies | P07 | Fresh environment, actual origin/inventory, missing-package reproduction and restored run. |
| Extras/groups/markers/lock metadata confusion | P08 | New selected profiles, inspect actual metadata and explain simulated versus executed targets. |
| Formatting, lint, types or policy gaps | P09–P11 | Actual analyzer on known good/bad source and corrected policy; independent tests. Tool absence → acquire approved artifacts or record blocker, not a substitute score. |
| Documentation mismatch or Git review gap | P12–P13 | Rehearse corrected README, staged diff, safe local correction and protected regression. |
| Incorrect calculation/validation, weak test oracle | Project §§3,9,11 | New independent cases, intentional defect detected by unchanged tests and fresh accepted run. |
| Missing installed artifact or inconsistent clean environment | Project §§8,13 | Rebuild, fresh locked sync, actual wheel install, external cwd command and full contract. |
| Unverifiable AI claim or inability to defend | Project §§14,17; §7 here | Independent reimplementation/debugging with prewritten oracle, actual diff review and defense. |
| Safety, source rights, evidence or governance gap | Module README §8; approved stage/shared policies | Stop unsafe activity, resolve rights/authorization, reconstruct valid evidence and re-review. |

### 10.3 Remediation record (repeat as necessary)

```text
Gap ID / failing task(s) / associated score indicator(s):
Observed failure or missing evidence / severity:
Root cause hypothesis and confirming observation:
Owning lesson / revision activity / new independent case:
Corrective revision / approved dependency or tool change:
Retest command, expected and actual outcome / test identity:
Affected gates rerun / review finding closure:
Residual blocker or limitation / next action:
Updated status and score (if assessed) / reviewer / date:
```

A tooling blocker is distinct from a learning gap; fix the actual availability or source issue before treating it as competence. An inability to explain a mechanism requires study and independent application even if automated checks happen to pass. Do not retroactively claim previous failures never occurred.

## 11. Final assessment record and progression

Use a local evidence record with links or identifiers that resolve to your actual artifacts. All fields below start blank or Not assessed. The scoring and status tables above define the assessment; this summary records the result, not another independent set of requirements.

| Assessment area | Result to record | Evidence references |
|---|---|---|
| Entry prerequisites and theory T01–T18 | Not assessed | |
| P01–P13 practical competencies | Not assessed | |
| G01–G12 project acceptance | Not assessed | |
| D-M1–5 and project failures/recovery | Not assessed | |
| Independent extension/debugging/defense | Not assessed | |
| Security, integrity, rights and veto review | Not assessed | |
| M01–M08 | Not assessed | |
| Governance and curriculum approval | Pending reconciliation | |

| Score dimension | Maximum | Observed points |
|---|---:|---|
| Correct behavior and failure handling | 25 | |
| Architecture and API reasoning | 20 | |
| Environment and artifact reproducibility | 20 | |
| Testing, review and debugging | 15 | |
| Security and supply-chain hygiene | 10 | |
| Independent defense and documentation | 10 | |
| Total | 100 | |

```text
Learner / assessment date:
Accepted base revision / extension revision / artifact identity:
Actual tested environment and source/version register:
Reviewer identity/status (self or independent) / assistance disclosure:
Open failures, blockers, unassessed items and vetoes:
Evidence index and remediation record:
Provisional technical competency (Pass / Fail / Blocked / Not assessed): Not assessed
Formal module completion/progression (Pass / Fail / Blocked / Not assessed): Not assessed
Approved governance revision and curriculum freeze status:
Next authorized action / date for reassessment:
```

**Module completion:** only after all mandatory evidence and project acceptance pass, independent competence is demonstrated, score is at least 80/100, vetoes are cleared and applicable governance permits approval. If evidence is incomplete, continue targeted revision and reassessment in Module 08; do not invent completion credit. Record any optional untested targets and avoid claiming broader production readiness. Once formally approved, retain the accepted repo, test and artifact evidence, source register and decision for later modules. Module 09 develops testing/debugging further, Module 16 architectural and interface depth, Module 22 release engineering and Module 23 codebase investigation/review. Follow the actual stage prerequisite map rather than jumping directly to a later C04 module. This gate is not the stage completion gate or an enterprise certification.

**Next curriculum generation file:** `practice-questions.md` (category 18/77, module 18/19). It will support retrieval practice and remediation, not contain pre-solved independent assessment answers. Creation of that file is separate from learner progression and does not constitute a gate pass.
