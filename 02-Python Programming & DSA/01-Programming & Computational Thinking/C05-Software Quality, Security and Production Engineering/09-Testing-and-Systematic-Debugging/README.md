# Module 09 — Testing and Systematic Debugging

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Location:** module-root `README.md` (not `Projects/README.md`)  
**Scheduled position:** 13/69 category; 13/16 module  
**Recommended workload:** 20–32 hours (roadmap estimate; allow additional time for independent practice and remediation)  
**Learner completion:** not assessed.

## 1. Start here

This is the entry point for Module 09. Learn to turn a behavioral requirement into independently checkable evidence, reproduce and isolate defects, and build a small reliable test suite. Testing checks specified behavior; debugging investigates why an observed failure occurs. A passing test is evidence about a particular requirement, input, oracle and execution environment, not proof of universal correctness.

**First lesson:** [01 — Test Levels: Unit, Integration and End-to-End](SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md). First complete the readiness check in §3, then follow §5 in its stated order. For the integrated assignment, use the [project index](Projects/README.md) and [project specification](Projects/01-debug-and-test-a-faulty-data-transform.md). These two files have different purposes: the index explains how to orient and start; the brief defines the actual task.

Use the [module roadmap](roadmap-Testing-and-Systematic-Debugging.md), [practice questions](practice-questions.md) and [completion gate](completion-gate.md) when they are available in your curriculum checkout. Those three original targets are scheduled after this README and have not yet been generated in the current sequence. Links intentionally preserve their eventual locations; do not treat an unavailable assessment as completed. The detailed module gate and approved stage governance control sign-off once available.

## 2. Purpose, outcomes and scope

M09 is the foundation of C05's quality engineering spine. Earlier programming modules teach you how to express and implement a contract; this module teaches you how to establish trustworthy evidence that the implementation satisfies that contract. Later C05 modules extend this to application security, operational reliability and advanced test architecture.

By the end, independently demonstrate the ability to:

- Choose a test level for a specific risk and explain what it does not verify.
- Design readable pytest cases with meaningful assertions, independent expected results, parametrized cases and appropriately scoped fixtures.
- Select valid, boundary and invalid cases; check explicit exception contracts and the absence of unintended effects.
- Reproduce failures using minimal synthetic input; interpret traceback chains, inspect stack frames and test hypotheses using a debugger.
- Use a justified test double to control a dependency while retaining real integration tests for behavior that doubles cannot establish.
- Isolate filesystem, environment and mutable application state; verify cleanup, restoration and execution-order independence.
- Record an intended failing regression before a focused source correction; rerun the unchanged test and the complete suite; review the diff and demonstrate a failure-propagating local quality gate.
- Defend your test design, root-cause explanation and changed requirement without AI assistance.

**Non-goals:** This module does not teach formal mutation scores, line/branch coverage interpretation, pytest plugins/hooks architecture, golden-file testing, fuzzing, property-based testing, concurrent testing or runtime matrices in depth; these are owned by M20. Full application threat modelling and secure coding controls belong to M17. Durable writes, retries, operational recovery and production observability belong to M18. Deployment, enterprise CI infrastructure and ML model-quality evaluation are not requirements of M09. A local test gate is not a production release certificate.

## 3. Prerequisites and entry readiness

The roadmap requires M01–08 core, with M06 and M07 completed before file/CLI integration. Refresh the corresponding prerequisite materials in the parent stage rather than relearning their full contents here. The M01–08 shorthand describes foundational knowledge, not an instruction to invent a missing numbered module or rename the original tree.

| Prior knowledge | Needed for M09 | Readiness evidence |
|---|---|---|
| Computational thinking and requirements (M01) | Preconditions, postconditions, edge cases, decomposition and independent expected results | Write a contract and calculate an expected output by hand. |
| Python core types, control flow and functions (M02–04) | Exact types, Boolean vs integer, conditions, loops, references, mutation, scope, return values | Implement a small deterministic function and explain caller-owned state. |
| Exception and resource management (M06) | Explicit validation, propagation, try/finally and context managers | Predict which exception escapes and when cleanup occurs. |
| Files, structured data and CLI (M07) | Local paths, JSON/CSV, stdout/stderr and process status | Read a synthetic fixture and explain success/failure status. |
| Modules, packages, dependencies and code quality (M08) | Imports, introductory decorators, virtual environments, Git and dependency management | Identify the interpreter, explain import lookup, inspect a local diff. |

Before lesson 01, write a small pure function in a separate scratch directory. State its input and output, hand-calculate a normal and boundary result, create a simple assertion, and explain one invalid input and how the caller's data should be affected. Explain every dependency you use. Run the function and compare the observation to your independently calculated result. Do not copy the exercise's solution from an AI tool. This is a readiness diagnostic, not an additional curriculum file or a replacement for the entry checks inside each lesson.

If conceptual readiness is missing, mark NEEDS REWORK and revisit the relevant prerequisite. If a required interpreter, package, permission or evidence file is unavailable, mark BLOCKED and resolve it before using that exercise as proof. Do not infer readiness from the presence of a document.

## 4. Original module structure

The physical layout below is preserved. The tree is documentation, not a ready-to-run Python repository. The four subcategory folders contain ten numbered topic files; the Projects folder contains two documents; the module root contains four supporting documents. Learner-created source, fixtures, tests and reports belong in separate disposable lab workspaces.

```text
09-Testing-and-Systematic-Debugging/
├── SC01-Test-Levels-Pytest-and-Test-Design/
│   ├── 01-test-levels-unit-integration-and-end-to-end.md
│   ├── 02-pytest-assertions-fixtures-and-parametrization.md
│   ├── 03-arrange-act-assert-and-test-design.md
│   ├── 04-boundary-invalid-and-regression-tests.md
│   └── 08-assertions-and-pytest-raises-for-exception-contracts.md
├── SC02-Systematic-Debugging-and-Minimal-Reproduction/
│   ├── 05-debuggers-breakpoints-and-call-stacks.md
│   └── 06-tracebacks-logging-and-minimal-reproductions.md
├── SC03-Test-Doubles-and-Isolated-Test-Environments/
│   ├── 07-mocking-and-test-doubles.md
│   └── 09-temporary-files-monkeypatch-and-isolated-tests.md
├── SC04-Regression-First-Fixing-and-CI-Checks/
│   └── 10-regression-test-first-bug-fixing-and-basic-ci-checks.md
├── Projects/
│   ├── 01-debug-and-test-a-faulty-data-transform.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Testing-and-Systematic-Debugging.md
```

### Subcategory responsibilities

| Original subcategory | Purpose and exit checkpoint |
|---|---|
| [SC01 — Test Levels, Pytest and Test Design](SC01-Test-Levels-Pytest-and-Test-Design/) | Establish the contract, test level, independent oracle, pytest workflow, edge cases and exception evidence. Exit when an intended failure has a clear reason and its test level is justified. |
| [SC02 — Systematic Debugging and Minimal Reproduction](SC02-Systematic-Debugging-and-Minimal-Reproduction/) | Investigate values, execution paths, frames, tracebacks and minimal inputs. Exit when the first violated invariant and the actual root cause are distinguished from symptoms. |
| [SC03 — Test Doubles and Isolated Test Environments](SC03-Test-Doubles-and-Isolated-Test-Environments/) | Control external dependencies and test state, preserve real integration and clean up. Exit when a dependency failure and order-independent behavior are demonstrated. |
| [SC04 — Regression-First Fixing and CI Checks](SC04-Regression-First-Fixing-and-CI-Checks/) | Combine failing regression, focused repair, full rerun, diff and automated status. Exit with reproducible red/green and negative-control evidence. |
| [Projects](Projects/) | Apply all ten lessons to the intentionally faulty data-transform project and submit independent evidence. |

## 5. Recommended study sequence and file guide

Follow **01 → 02 → 03 → 04 → 08 → 05 → 06 → 07 → 09 → 10**. Exception-contract lesson 08 deliberately precedes the debugger lessons. File numbering and subcategory classifications remain unchanged. Study each topic through explanation, worked example, guided execution, independent exercise, review and mastery check. The following exit evidence is a navigation summary; the actual lesson's detailed exercise and mastery requirements take precedence.

| Order | Individual file | Study focus | Evidence before advancing |
|---:|---|---|---|
| 1 | [Test levels: unit, integration and end-to-end](SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md) | Classify test scope by actual collaborators; distinguish pure function, real SQLite/file integration and local CLI end-to-end evidence. | Classify six tests, defend each boundary, and show a failure caught at each chosen level with an independent oracle. |
| 2 | [pytest assertions, fixtures and parametrization](SC01-Test-Levels-Pytest-and-Test-Design/02-pytest-assertions-fixtures-and-parametrization.md) | Discover tests, use assertion rewriting, parameter IDs, fixture dependencies, scopes and yield cleanup. | Inspect collection, reproduce an intentional failure, restore green without changing expected values, and explain fixture teardown. |
| 3 | [Arrange–Act–Assert and test design](SC01-Test-Levels-Pytest-and-Test-Design/03-arrange-act-assert-and-test-design.md) | Translate a requirement into focused Arrange–Act–Assert tests; calculate expected values independently. | Expose a weak assertion or circular oracle; demonstrate a changed return value detected by a meaningful test. |
| 4 | [Boundary, invalid-input and regression tests](SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md) | Choose equivalence partitions, boundary values, missing/malformed/invalid inputs; preserve prior behavior through regression tests. | Demonstrate zero and upper-bound behavior, invalid rejection and caller-state preservation; reproduce a defect before correcting it. |
| 5 | [Assertions and pytest.raises for exception contracts](SC01-Test-Levels-Pytest-and-Test-Design/08-assertions-and-pytest-raises-for-exception-contracts.md) | Distinguish assertions from runtime validation; use narrow pytest.raises scopes, exception classes, structured fields and causes. | Show the intended exception contract, wrong-type failure, state/cleanup checks and why an assert is not runtime input validation. |
| 6 | [Debuggers, breakpoints and call stacks](SC02-Systematic-Debugging-and-Minimal-Reproduction/05-debuggers-breakpoints-and-call-stacks.md) | Use pdb or breakpoint(), step and inspect frames, locals, caller paths and object state; investigate hypotheses rather than guess. | Capture the relevant branch, call stack and value; explain the root cause and verify a focused correction. |
| 7 | [Tracebacks, logging and minimal reproductions](SC02-Systematic-Debugging-and-Minimal-Reproduction/06-tracebacks-logging-and-minimal-reproductions.md) | Read traceback chains, reduce a failure to a minimal reproducible example, and log useful synthetic diagnostics without exposing secrets. | Preserve the original symptom during reduction; identify the first violated invariant and verify the repaired case. |
| 8 | [Mocking and test doubles](SC03-Test-Doubles-and-Isolated-Test-Environments/07-mocking-and-test-doubles.md) | Use dummy, stub, fake, spy and mock appropriately; inject dependencies; patch the lookup namespace and retain real integration. | Demonstrate a controlled collaborator failure and a real integration test that catches a defect a double can miss. |
| 9 | [Temporary files, monkeypatch and isolated tests](SC03-Test-Doubles-and-Isolated-Test-Environments/09-temporary-files-monkeypatch-and-isolated-tests.md) | Use tmp_path, tempfile, monkeypatch and explicit resource ownership to isolate files, environment and process state. | Reproduce and remove order-dependent state leakage; verify restoration after failure and no unintended file writes. |
| 10 | [Regression-test-first bug fixing and basic CI checks](SC04-Regression-First-Fixing-and-CI-Checks/10-regression-test-first-bug-fixing-and-basic-ci-checks.md) | Record red before repair, make the smallest justified fix, verify targeted and full suites, review Git diffs and propagate CI status. | Show collected inventory, intended red and green results, reviewed diff, local quality gate and negative control; distinguish hosted CI from local execution. |

After the ten lessons, move to the original supporting files below. Use practice questions for retrieval practice before submitting the completion gate; generation order is not the same as the learner's study order.

| File | Purpose | Availability at this generation position |
|---|---|---|
| [Projects/01-debug-and-test-a-faulty-data-transform.md](Projects/01-debug-and-test-a-faulty-data-transform.md) | Controlling project requirements, faulty starter, independent repair, acceptance criteria and evidence. | Generated; learner implementation not assessed. |
| [Projects/README.md](Projects/README.md) | Project orientation, exact setup, safety and execution route. | Generated. |
| [README.md](README.md) | This module-level entry point, not a second project brief. | Current file. |
| [completion-gate.md](completion-gate.md) | Detailed module-level sign-off and remediation policy. | Scheduled; not generated yet. |
| [practice-questions.md](practice-questions.md) | Independent retrieval practice, applied reasoning and changed-requirement exercises. | Scheduled; not generated yet. |
| [roadmap-Testing-and-Systematic-Debugging.md](roadmap-Testing-and-Systematic-Debugging.md) | Detailed sequencing, readiness and learning checkpoints. | Scheduled; not generated yet. |

### Workload and learning method

Use the roadmap's 20–32-hour estimate as a planning guide, not a deadline or evidence of mastery. The individual lessons' study-time suggestions and the project brief's 6–10-hour estimate can require longer than the roadmap estimate when combined; allow additional time and prioritize evidence rather than force completion into the estimate. The project estimate excludes remediation. The roadmap is not a measured study-duration guarantee.

For each lesson: read the contract, predict the result before executing code, run the guided example, compare expected and actual outcomes, deliberately reproduce the specified safe defect, restore the original behavior, and attempt the independent tasks without the supplied implementation as your oracle. Keep an evidence note with the relevant requirement, test IDs, result, root-cause explanation and known limitations. Revisit the specific topic if you cannot explain the observed result.

## 6. Required environment and tools

| Component | Baseline and purpose |
|---|---|
| Interpreter | CPython 3.13 instructional baseline. Record the exact patch version and OS; 3.13.5 was used in the preceding author-side lesson checks. |
| Test runner | `pytest==9.0.2`, the existing module/project direct dependency pin; not a latest-version claim or a fully locked transitive environment. |
| Standard library | `unittest`, `unittest.mock`, `pdb`, `traceback`, `logging`, `tempfile`, `pathlib`, `os`, `json`, `csv`, `sqlite3`, `argparse`, `subprocess`, `copy`, `hashlib` and `venv` as required by the individual lessons. SQLite is used in some lessons, not required for the final JSON project. |
| Version control | Git for local baseline, regression and corrective diff evidence; no remote needed for mandatory work. |
| Editor / terminal | Any text editor, private local terminal and writable training folder. Optional VS Code debugger follows the debugger lesson. |
| Optional tools | Authorized GitHub Actions, approved Ruff or mypy from M08; not prerequisites for local M09 completion. |
| Infrastructure | Local CPU-only computer; no GPU, paid service, production account, database server or live API needed. |

### 6.1 Workspace preparation

Do not run test commands from the curriculum root: its Markdown files are not the runnable lab. Create a new, private, disposable working directory for each lesson or project outside the curriculum tree. Verify your current directory and read the relevant lesson before copying its named code blocks. For the project, follow the exact [workspace and dependency instructions](Projects/README.md) and the named `requirements-ci.txt` block in the brief. Use an approved package source; inspect the package name and version. Do not install arbitrary replacement packages or modify global Python to fix a lesson.

Example environment setup for a new lesson workspace on POSIX (Linux/macOS), provided CPython 3.13 is installed and available as `python3.13`:

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python --version
python -m pip install pytest==9.0.2
python -m pytest --version
python -m pip check
git --version
```

Windows PowerShell equivalent, provided the Python launcher and CPython 3.13 are installed:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip install pytest==9.0.2
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
git --version
```

For a project with the supplied dependency file, use the brief's `python -m pip install -r requirements-ci.txt` rather than substituting the illustrative installation above. On Windows without activation, use `.\.venv\Scripts\python.exe` instead of `python` in subsequent commands. Check command status before continuing. Record the exact Python and pytest versions, OS, dependency check result and relevant configuration. `pip check` reports installed package dependency compatibility; it is not a security or provenance audit. If installation fails, mark BLOCKED. Do not silently change the pin, skip dependency checks or claim compatibility with an untested environment.

### 6.2 Common verification commands

From the appropriate prepared local lab containing the actual test files:

```sh
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q --junitxml=results.xml
```

Use a new report filename for each meaningful baseline, red or green checkpoint (or archive the prior report before rerunning) so evidence is not overwritten. A collection command lists discoverable cases; it does not execute them. Check the actual test inventory and the process exit status. For the pinned pytest workflow, 0 means successful tests, 1 test failures, 4 command usage error and 5 no tests collected. Nonzero is not successful verification. Do not add a shell fallback that masks failure. For an expected red check, verify the intended assertion and cause, not just any nonzero exit. The complete local gate includes the collection review, suite and diff review specified in the project; one XML file alone does not establish acceptance. Hosted CI requires its own observed evidence and permission.

## 7. Practical project requirements

The single original project is [Debug and Test a Faulty Data Transform](Projects/01-debug-and-test-a-faulty-data-transform.md). Read [Projects/README.md](Projects/README.md) first. Estimated project effort is 6–10 hours excluding remediation. The specification defines the detailed R01–R08 requirements, starter blocks, historical tests and assessment; do not replace its contract with this orientation summary.

The exercise is a local JSON quantity-processing pipeline with a domain transformation, bounded file adapter and CLI. The core accepts exact integer quantities 0–100 inclusive, excluding Boolean values, preserves input state and rejects an invalid batch without creating an output file. The generated project brief includes the CLI as part of A09-05 although the roadmap describes it as an optional extension; follow the existing brief for this integrated exercise. The original starter is intentionally faulty, and the historical suite is intentionally incomplete. Do not interpret the starter's green suite as repaired behavior. Read its requirements and calculate expected outcomes before opening the defective implementation. The brief's specified limits (65,536 input bytes and 1,000 records at the file boundary) remain controlling. No claim of crash-safe writes or comprehensive filesystem security is made.

Required evidence sequence: prepare an isolated lab and record requirements/oracles; collect and run historical cases; reproduce D1–D4 independently; record intended red regressions before repairing; investigate with debugger/traceback and minimal examples; make focused corrections; verify meaningful unit, real file integration and CLI E2E cases; test cleanup, restoration and a controlled dependency failure; run the complete suite and negative control; review Git diff and submit evidence. Do not delete or weaken tests to obtain green. Preserve the actual test counts, changed files, red and green outputs, fixture identity, command status and untested behavior. The learner-created source, tests, README, test plan, defect notes, decision record and evidence packet are not additional original curriculum files.

## 8. Assessment, completion and remediation

Reading the ten lessons and generating documentation is not module completion. Complete the lesson mastery checks and independent exercises, then the integrated project. Use the [practice questions](practice-questions.md) for independent recall and the [completion gate](completion-gate.md) for detailed final assessment when those scheduled documents are available. The project brief preserves all six acceptance IDs:

| Acceptance ID | Mandatory project evidence | Learner status |
|---|---|---|
| A09-01 | Accept 0 and 100; reject -1, 101, True and other specified invalid cases. | Not assessed |
| A09-02 | Independently computed output matches; caller inputs unchanged. | Not assessed |
| A09-03 | Intended failing regression before the fix, root cause recorded and unchanged regression passes after correction. | Not assessed |
| A09-04 | Invalid batch creates no output; existing destination preserved. | Not assessed |
| A09-05 | Fixture cleanup and isolation; correct CLI exit status and diagnostics. | Not assessed |
| A09-06 | Complete restored suite green; test counts reviewed; negative control rejects the defect. | Not assessed |

The brief's proposed project score is 80/100 plus all mandatory acceptance IDs, specified file-limit behavior, safe execution and independent technical defence. This is a project rubric, not a newly invented module grading policy or approved stage-wide threshold. No numerical score compensates for a critical failure, manipulated test, unsafe action or missing required evidence.

**Module exit demonstration:** Given an unseen defect, identify its root cause with a debugger or trace, write a failing regression, fix it without changing the expected result and demonstrate isolated green tests. Independently explain the requirement, oracle, failing path, corrective diff, selected test levels, cleanup, actual results and limitations. A reviewer may supply an unseen invalid/boundary case and a changed upper limit in a separate copy; preserve the original accepted evidence. Do not use AI for the independent design, debugging, test writing, changed-requirement implementation or defence. For permitted assisted practice, inspect generated diffs, run independent tests and explain the code; AI assertions are not evidence.

Use these dispositions provisionally until approved stage governance is available:

| Disposition | Meaning and next action |
|---|---|
| PASS | Every applicable mandatory check has actual reviewed evidence and independent competence is demonstrated. Record reviewer and disposition. |
| NEEDS REWORK | A required explanation, test or behavior is deficient. Identify the related lesson in §5, redo a fresh focused case and rerun the full affected suite; resubmit evidence. |
| BLOCKED | A required tool, environment, authorization, supporting document or evidence is unavailable. Record the blocker; do not mark PASS on an assumption. |

Keep actual and expected outcomes separate. Record environment/version, test inventory, command, exit status, failure details, skipped/untested behaviors, source revision, reviewer and disposition. Prior author-side execution checks establish feasibility of guided examples, not your independent mastery. The module completion gate remains an outstanding scheduled file at this generation position.

## 9. Authorization, privacy and resource management

- Use only your own or explicitly authorized local training files and synthetic data. Do not point intentionally faulty code, debuggers or tests at production services, customer data, live credentials or another person's files. Do not upload evidence containing confidential values or full paths that expose private information.
- Read code and commands before running them. Use a private disposable directory, explicit file paths, bounded test inputs and subprocess timeouts from the corresponding lesson. Avoid broad deletion, privileged commands, real network dependencies, unbounded loops and unexpected writes outside the lab. For the final project use its documented size/record limits, local CLI timeout and single-writer assumptions.
- Prefer function-scoped fixtures where sharing is unnecessary; use context managers or verified teardown for owned resources. `tmp_path` gives a per-test directory; pytest may retain temporary directories according to its policy, so do not assume immediate deletion. `monkeypatch` restores registered changes at teardown, not arbitrary side effects or in-place mutations of unrelated objects.
- Stop or leave the debugger before ending a lab; close files, local database connections and subprocesses that you own. Inspect the intended destination before cleanup. Remove only confirmed disposable resources inside your own lab, and retain sanitized evidence that must be reviewed. If cleanup fails, record the affected resource and resolve it safely rather than deleting unrelated state.
- Keep real integration tests for important behaviors; avoid fake dependencies that hide an actual faulty boundary. Review all output for sensitive values and do not commit secrets, local virtual environments or unwanted generated artifacts. Hosted CI is optional and requires an authorized repository, safe configuration and actual status verification. No paid infrastructure is required.

## 10. Shared standards and subsequent curriculum

The following are original stage-level paths. Apply the approved bodies when available; the bodies are not available in the current generation workspace. The purposes listed here follow the category roadmap's provisional activation rules, not an assertion of approved-template compliance. These functional links assume the original parent tree layout.

| Shared standard / template | Apply in M09 |
|---|---|
| [Shared standards index](../../00-Shared_Standards_and_Templates/README.md) | Locate controlling versions, scope and policy. |
| [Lesson template](../../00-Shared_Standards_and_Templates/lesson-template.md) | Lesson mechanisms, guided practice, independent mastery evidence. |
| [Coding exercise template](../../00-Shared_Standards_and_Templates/coding-exercise-template.md) | Contract, constraints, expected result, implementation, tests and independent variation. |
| [Test plan and edge case template](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md) | Requirement-to-test mapping, independent oracle, expected/actual outcome and untested cases. |
| [Code review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md) | Review source/test diff, contract, error behavior and test integrity. |
| [Architecture decision record template](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) | Context, alternatives, chosen test boundary and consequences. |
| [Project README template](../../00-Shared_Standards_and_Templates/project-readme-template.md) | Reproducible learner repository setup and evidence navigation. |
| [Security and data handling checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) | Authorized synthetic data, safe resource handling and limitations. |
| [Completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) | Actual reproducible results, outstanding requirements and reviewer disposition. |

Stage governance: consult the original [prerequisite and learning sequence](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md), [progress tracker](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md), [AI-assisted coding verification rules](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [project acceptance and evidence standard](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [source and version register](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md) and [stage completion gates](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md). These declared paths also lack retrieved bodies; existing approved governance takes precedence over proposed guidance when available.

### Transfer to later modules and projects

M09 is an early prerequisite, not a reason to skip intervening programming modules. Follow the stage sequence: after M09, complete relevant object design, typing, standard library, data and architecture foundations in M10–16 before the later C05 modules as required by their own prerequisites. M19 is required before advanced concurrency testing; no mastery of M19 is required to start M09.

| Subsequent module | How M09 evidence transfers |
|---|---|
| [M17 — Secure Python Coding](../17-Secure-Python-Coding/) | Extend independent invalid-input and no-side-effect checks to trust boundaries, secure operations and defensive tests. |
| [M18 — Production Habits for Python Programs](../18-Production-Habits-for-Python-Programs/) | Extend regression, isolated configuration and failure diagnostics to safe writes, reliability and recovery. |
| [M20 — Advanced Testing and Test Architecture](../20-Advanced-Testing-and-Test-Architecture/) | Extend meaningful test design to coverage, mutation, property-based and contract testing, test matrices and CI triage after required prerequisites. |

The later module links identify original folders, not completed artifacts. Reuse the foundational evidence patterns in the stage projects `03-data-quality-and-transformation-pipeline`, `04-rule-based-risk-review-engine` and `06-reusable-python-validation-library`: independent transformation outputs, threshold boundary tests and explicit reusable validation contracts. These are existing stage-level projects, not additional M09 projects. In ML and AI engineering, these skills transfer to deterministic preprocessing, schema validation, feature contracts and local service integration; model statistical quality and probabilistic evaluation require separate later study.

**Your immediate action:** complete the readiness check, open the [first lesson](SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md), and follow the specified order. If the module gate is unavailable or any mandatory evidence remains unresolved, retain a BLOCKED or NEEDS REWORK disposition rather than declaring completion.
