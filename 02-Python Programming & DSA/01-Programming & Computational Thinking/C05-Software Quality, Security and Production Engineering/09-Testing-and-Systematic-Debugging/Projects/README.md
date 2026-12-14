# Module 09 — Practical Projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Location:** `Projects/README.md`  
**Scheduled position:** 12/69 category; 12/16 module  
**Project status:** Learner implementation and acceptance not assessed.

This is the project orientation and navigation document. It tells you what to study, where to find the requirements, how to start safely, and what evidence you must produce. It is not the README of a completed software repository. You will write that separate README inside your own local implementation workspace.

## 1. Project index and purpose

| Project | Purpose | Suggested effort |
|---|---|---|
| [01 — Debug and Test a Faulty Data Transform](01-debug-and-test-a-faulty-data-transform.md) | Diagnose an inherited quantity-processing program, establish independent behavioral tests, repair defects, and prove the local test gate detects regressions. | 6–10 hours, excluding remediation |

Start with the [project specification](01-debug-and-test-a-faulty-data-transform.md). It is the authoritative task description for this exercise: §§3–4 establish the contracts and architecture, §§5–6 supply the setup and intentionally faulty starter, §§7–9 guide investigation and testing, and §§10–13 define safe execution, deliverables, acceptance and independent work.

The scenario is a deterministic local data transformation similar to validation in ETL, data-quality pipelines and machine-learning feature preparation. A small historical test suite passes despite defects. Your work is to produce better evidence, not simply make an existing suite green.

### Learning objectives

By completion, independently demonstrate that you can:

- Convert a written behavior into a test with an independent expected result (oracle).
- Choose unit, real file integration and real CLI end-to-end tests according to the boundary under investigation.
- Identify boundary, invalid-type, missing-data, exception and state-preservation failures.
- Use pytest fixtures, parametrization, narrow exception assertions, debugger frames, tracebacks and minimal reproductions to isolate causes.
- Simulate a dependency failure without replacing the actual behavior being tested; isolate resources and restore patched state.
- Preserve intended red evidence before a focused fix, rerun the complete suite, review the Git diff and verify a failure-propagating local quality gate.
- Explain results, limitations and an unseen variation without AI assistance.

### Scope and non-goals

The required project is a local, single-writer, synthetic JSON transformation with a small CLI and automated test suite. No GPU, database, external API, production data, cloud account or paid infrastructure is required. The project brief includes the CLI for acceptance A09-05, although the category roadmap describes it as an optional extension. Hosted CI and additional lint/type-check tools are optional; local verification is mandatory. Do not expand the lab into advanced framework architecture, formal threat modelling, concurrent processing, durable persistence, a deployed service or probabilistic ML evaluation. Those concerns belong to later modules or disciplines. No security or production-readiness certification is implied.

## 2. Prerequisites and lesson navigation

Complete M01–08 core, especially M06 (exceptions and cleanup), M07 (files, JSON, paths, CLI and status codes) and M08 (imports, environments and Git). Review functions, lists, dictionaries, exact types, conditions, references and mutation. Follow the instructional order below; filenames retain their original numbering.

| Order | Associated lesson | Apply during the project |
|---:|---|---|
| 1 | [01 — Test levels](../SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md) | Separate unit, integration and end-to-end evidence. |
| 2 | [02 — pytest](../SC01-Test-Levels-Pytest-and-Test-Design/02-pytest-assertions-fixtures-and-parametrization.md) | Collect tests, use fixtures and named cases. |
| 3 | [03 — Arrange–Act–Assert](../SC01-Test-Levels-Pytest-and-Test-Design/03-arrange-act-assert-and-test-design.md) | Calculate expected values before implementation. |
| 4 | [04 — Boundary and regression tests](../SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md) | Select normal, edge and invalid partitions. |
| 5 | [08 — Exception contracts](../SC01-Test-Levels-Pytest-and-Test-Design/08-assertions-and-pytest-raises-for-exception-contracts.md) | Check precise failure types and unchanged state. |
| 6 | [05 — Debuggers](../SC02-Systematic-Debugging-and-Minimal-Reproduction/05-debuggers-breakpoints-and-call-stacks.md) | Inspect branch decisions, values and caller frames. |
| 7 | [06 — Tracebacks and logging](../SC02-Systematic-Debugging-and-Minimal-Reproduction/06-tracebacks-logging-and-minimal-reproductions.md) | Reduce failing examples; record safe diagnostics. |
| 8 | [07 — Mocking and test doubles](../SC03-Test-Doubles-and-Isolated-Test-Environments/07-mocking-and-test-doubles.md) | Simulate a collaborator failure and retain real integration. |
| 9 | [09 — Temporary files and monkeypatch](../SC03-Test-Doubles-and-Isolated-Test-Environments/09-temporary-files-monkeypatch-and-isolated-tests.md) | Demonstrate isolation, cleanup and restoration. |
| 10 | [10 — Regression-first fixing and CI](../SC04-Regression-First-Fixing-and-CI-Checks/10-regression-test-first-bug-fixing-and-basic-ci-checks.md) | Preserve red/green evidence, review changes and propagate status. |

**Entry diagnostic:** In a separate small scratch example, write a function with a documented input/output contract, hand-calculate its expected result, write a test, explain whether a caller's dictionary can change, and identify the status of a local Python command. Explain why a Boolean must be rejected if the quantity contract requires exact integers. Complete the detailed diagnostic in the project brief §2. If you cannot explain or implement these tasks independently, revise the linked lessons before opening the starter. If required tools or permissions are missing, mark setup BLOCKED; if knowledge is incomplete, mark NEEDS REWORK.

## 3. Required environment and setup

| Component | Requirement |
|---|---|
| Computer | Ordinary CPU-only machine with a private writable training directory and a terminal; no accelerator. |
| Interpreter | CPython 3.13 instructional baseline; record exact version and OS. |
| Test dependency | `pytest==9.0.2` (the brief's direct pin, not a claim about the latest version). |
| Standard library | `json`, `pathlib`, `argparse`, `logging`, `pdb`, `traceback`, `subprocess`, `unittest.mock`, `copy`, `hashlib`, `tempfile`. |
| Version control | Git, local repository; no remote required. |
| Optional | Editor/IDE debugger, authorized GitHub Actions, approved Ruff/mypy from M08. |

### 3.1 Create the learner workspace

Create a new private folder named `m09-faulty-transform-lab` outside the curriculum tree. Verify the current directory using `pwd` or PowerShell `Get-Location`. Follow the [workspace preparation instructions](01-debug-and-test-a-faulty-data-transform.md#5-prepare-a-safe-workspace) in the brief. Copy the exact named configuration blocks (`requirements-ci.txt`, `.gitignore`, `pyproject.toml`) from §5.1. Do not install arbitrary packages to resolve a missing dependency. The source and fixtures in §6 are copied only after the contract predictions required by §6 have been recorded.

POSIX (Linux/macOS), from the new lab directory:

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-ci.txt
python --version
python -m pytest --version
python -m pip check
git --version
```

Windows PowerShell (activation not necessary):

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-ci.txt
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
git --version
```

For subsequent `python` commands on Windows, use the environment's executable path above unless activated. Use an approved launcher if your installation differs. Use a vetted package source or an approved lockfile, and record any deviation. An internet connection may be required for installation unless dependencies are already available from an approved local source; the application and tests themselves run offline. A direct dependency pin does not lock its transitive dependencies. `pip check` checks installed dependency compatibility, not package provenance or vulnerabilities. Record actual resolved versions privately, review them for sensitive paths, and stop if required setup checks fail. Follow the brief §5.1 for local Git initialization and approved hook/signing settings.

### 3.2 Workspace versus curriculum files

The original curriculum directory contains this README and one project specification. Your **separate implementation workspace** should contain the three Python modules `quantity_transform.py`, `file_adapter.py`, `quantity_cli.py`; `fixtures/`; `tests/`; `requirements-ci.txt`; `pyproject.toml`; `.gitignore`; `evidence/`; `defect-notes.md`; and your own implementation `README.md`. The optional CI configuration belongs in that workspace, not in the curriculum. See the exact tree in the brief §5. Preserve the historical tests and create the new test files specified there. Keep the evidence directory local and private. No generated implementation, logs or temporary files should be committed into the curriculum tree.

## 4. Contract checkpoint — before opening the starter

Read the [product contract](01-debug-and-test-a-faulty-data-transform.md#3-product-contract--read-before-inspecting-the-source) and [architecture](01-debug-and-test-a-faulty-data-transform.md#4-proposed-architecture-and-responsibilities). The brief's R01–R08 are controlling. This is a navigation summary, not a replacement contract.

| Boundary | Expected behavior |
|---|---|
| Domain (R01–R04) | A list of dictionaries becomes a fresh list of fresh dictionaries containing only exact `int` quantities from 0 to 100 inclusive. Reject booleans, numeric strings, floats, missing values and invalid shapes with `ValueError`. Preserve order, duplicates, zero and all original records; reject the entire invalid batch. |
| File adapter (R05–R06) | Read UTF-8 JSON, at most 65,536 input bytes and 1,000 records at this boundary. Read at most 65,537 bytes to detect oversize. Invalid input/read failure creates no result; existing destinations are never overwritten. Pure domain functions do not inherit file limits. |
| CLI and diagnostics (R07–R08) | Valid job: status 0, `processed=N` on stdout, empty stderr. Expected job failure: status 2, `job_failed` on stderr, empty stdout. Usage errors also use 2, but have usage diagnostics. Library propagates `ValueError`/`OSError`; unexpected programming errors are not silently swallowed. |

Input validation and output creation are separate responsibilities. The invalid-input guarantee is not a claim of crash-safe or atomic output: an I/O failure during writing may leave a new incomplete file. A failed job's result must not be consumed. Consult the brief §3.4 for exact assumptions and cleanup policy.

Record at least six independent predictions covering zero, upper boundary, Boolean, metadata preservation, invalid batch and missing file in `defect-notes.md`. Do not calculate expected results by calling the starter, duplicating its algorithm or taking its output as the oracle. The brief includes synthetic valid, invalid and expected fixtures. You must explain the expectation before investigating observed behavior.

## 5. Recommended implementation route

The project is regression-first. Keep the original requirements and the historical tests unchanged during the repair.

| Milestone | Work to perform | Evidence before advancing |
|---|---|---|
| 1 — Prepare | Complete environment and contract checkpoint; create starter from §6. | Environment record, independent predictions, verified local paths. |
| 2 — Baseline | Collect and run historical suite; record Git baseline and fixture identity. | Expected nine historical cases; actual count, status, output and revision recorded. |
| 3 — Reproduce | Investigate D1–D4 with minimal inputs; inspect values, traceback, stack and side effects. | Observed incidents and rejected hypotheses; do not fix yet. |
| 4 — Red | Write meaningful independent tests for each distinct cause, confirm they fail for the intended reason, save red revision/evidence. | Exact failure, expected vs actual, test identity and root-cause evidence. |
| 5 — Green | Make focused source corrections and rerun unchanged regression tests and complete suite. | Green revision, test counts, unchanged assertions and focused diff. |
| 6 — Strengthen | Implement all test-plan partitions, real file/CLI tests, mocked failure and alternate-order checks. | Traceability, resource restoration, no skipped mandatory behavior. |
| 7 — Quality gate | Run local checks, negative control in disposable copy, restore green; review evidence. | Actual nonzero rejection and subsequent green status, XML and reviewed diff. |
| 8 — Defence | Submit evidence and explain an unseen case and changed maximum without AI. | Reviewer disposition against all acceptance IDs. |

### 5.1 First execution (intentionally faulty baseline)

Only after §3 setup and §4 predictions, copy the named starter files and synthetic fixtures from brief §6, including `tests/test_historical.py`. From the lab root:

```sh
python -m pytest --collect-only -q
python -m pytest -q tests/test_historical.py
```

Expected historical suite: nine collected and nine passed. This is a prediction for the supplied starter, not evidence of correct implementation. If collection differs, check interpreter, paths, test configuration and source identity before proceeding. Create `evidence/` if absent. With fresh destination names inside the lab, reproduce the CLI observations:

```sh
python quantity_cli.py fixtures/valid.json evidence/first-valid.json
python quantity_cli.py fixtures/invalid.json evidence/first-invalid.json
```

These commands intentionally run faulty code, so an otherwise valid fixture may fail and invalid input may leave an artifact. Inspect actual stdout, stderr, status and destination existence; do not consume a failed result. Record status immediately (`echo $?` in POSIX shells, `$LASTEXITCODE` in PowerShell). The brief §7 gives the incident and debugging sequence. Do not replace the starter with code from earlier lessons. Independently identify causes rather than treating the D1–D4 observations as a complete solution.

## 6. Testing and verification guidance

Use the [minimum test plan](01-debug-and-test-a-faulty-data-transform.md#8-build-the-independent-verification-suite) (U01–U10, F01–F10, C01–C06) and expand representative partitions into actual cases as appropriate. These IDs are groups of requirements, not a prescribed final test count.

| Level / method | Required evidence |
|---|---|
| Unit | Valid and invalid partitions, exact type, independent values, fresh output and unchanged input on success and rejection. |
| Real integration | Actual JSON decoding, file limits, missing/malformed inputs, exclusive output, no output for rejected batch, preserved existing bytes. |
| CLI end-to-end | Real bounded child process, actual status/stdout/stderr, expected parsed result or absence/preservation of destination. |
| Component / test doubles | Controlled read failure at dependency boundary and unexpected exception propagation; do not mock the transform, parser or full CLI to claim real integration coverage. |
| Isolation | `tmp_path`, fresh mutable state, scoped monkeypatch, cleanup evidence and at least two execution orders per brief. |
| Regression | Same intended red test passes after source-only fix; historical tests unchanged, no weakened oracle or hidden skip. |

### 6.1 Mandatory local quality gate

After your repair and after creating `evidence/`, run the commands in brief §9.1. Use a fresh XML filename for each new run (the example below assumes `evidence/final.xml` is unused).

```sh
python -m compileall -q quantity_transform.py file_adapter.py quantity_cli.py tests
python -m pytest --collect-only -q
python -m pytest -q --junitxml=evidence/final.xml
git diff --check
git status --short
```

Check each exit status immediately. A passing compiler does not establish behavior; the Git whitespace check is not a complete code review. Review staged or committed changes as described in the brief, including the red-to-green diff. For the pinned pytest baseline, status 0 indicates successful selected tests, 1 failed tests, 2 interruption, 3 internal error, 4 usage error, 5 no tests collected. Inspect the collection and XML failures, errors and skips as well; a file or zero status alone cannot establish all mandatory cases ran. Do not add `|| true`, skip tests or ignore the exit status to make a gate green.

After green, deliberately reintroduce one previously investigated defect in a separate disposable copy, keep tests unchanged, run the same pytest gate, and record the intended failure. Restore or discard that copy and rerun the original green workspace. This is a controlled negative check, not a mutation-testing score. Hosted CI is optional and must be clearly labelled configured, not executed, until actual authorized run evidence is available. Follow brief §9.3 if you choose it; confirm action pins, permissions and runner policy before enabling. No credentials, public upload or remote repository are required.

## 7. Safety and resource management

- Work only with synthetic fixtures and private, authorized paths. Do not use real inventory, user data, credentials, arbitrary paths, symlinks or shared/production directories. Never delete an unverified path recursively.
- Respect the 65,536-byte / 1,000-record file-input bounds and the 10-second limit for each CLI subprocess test. Use an argument list and `shell=False` (default), the intended interpreter, and controlled local working directory. Keep each experiment bounded; no live network or untrusted external commands.
- Use explicit validation for external input, not runtime `assert` checks that optimization may remove. Preserve existing output; if a write fails, never treat the incomplete new file as success or retry into the same destination blindly. Stop and inspect only known lab-owned artifacts.
- Use temporary paths, close resources, end subprocesses/debugger sessions, restore patched state and remove temporary breakpoints. Confirm cleanup and record retained pytest artifacts or cleanup failures. A temp fixture is not an OS-level sandbox.
- Avoid raw inputs, paths, secrets or environment dumps in diagnostics and AI prompts. Review evidence before sharing, including local metadata. Use approved dependency sources and least-privilege local execution.
- The bounded model does not establish hostile JSON/parser resistance, symlink-race safety, crash durability, concurrency, full security, or production suitability. Do not claim those properties or a performance guarantee.

If the program fails, check the status and stderr first, distinguish setup, usage, domain and I/O problems, reproduce in the private workspace and inspect the relevant source. The brief §10 contains the detailed troubleshooting table and runbook requirements.

## 8. Evidence and submission navigation

Use the [deliverables and evidence packet](01-debug-and-test-a-faulty-data-transform.md#11-deliverables-and-evidence-packet) as the source of required fields. Your actual workspace README must describe reproducible setup, use, contracts, known limitations, troubleshooting, cleanup and reruns; this curriculum index is not that deliverable.

| Learner deliverable | Where to find requirements / where to record it |
|---|---|
| Repaired source and configuration | Brief §§3–6; submit three modules, config and dependency/environment record. |
| Test plan, fixtures and tests | Brief §8; record requirement/test IDs, independent oracle, expected/actual and untested cases in your private evidence packet. |
| `defect-notes.md` | Brief §7; four incident observations, MREs, debugger evidence, hypotheses, red/green and cause/correction. |
| Architecture decision record | Brief §§4,11; record decision context, alternatives, consequences and revisit trigger for domain/I/O separation and real integration. |
| Learner `README.md` | Brief §10.3; exact commands, safe runbook, limits and actual status. |
| Git and test evidence | Brief §§7,9,11; baseline/red/green revision IDs, source diff, test hashes, collected IDs, XML, alternate order, negative control. |
| Safety and cleanup | Brief §10; record synthetic-only policy, resource ownership, bounds, actual cleanup and remaining risks. |
| Completion evidence | Brief §12; acceptance ID, observed evidence link, reviewer, disposition and remediation. |

### Shared template navigation

The original shared-standards folder defines the following template paths. They are navigation targets in the parent curriculum, not new files generated here. Use the actual approved documents when available; their approved contents must not be inferred from this README. If unavailable, record the blocker and use the brief's minimum fields provisionally.

| Template | Intended use |
|---|---|
| [Project README template](../../../00-Shared_Standards_and_Templates/project-readme-template.md) | Learner setup, usage and handoff documentation. |
| [Test plan and edge-case template](../../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md) | Requirements-to-test mapping and expected/observed outcomes. |
| [Architecture decision record template](../../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) | Record design decisions and trade-offs. |
| [Code review checklist](../../../00-Shared_Standards_and_Templates/code-review-checklist.md) | Review source, test integrity and evidence. |
| [Security and data-handling checklist](../../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) | Confirm authorization, synthetic data, cleanup and residual risks. |
| [Completion evidence template](../../../00-Shared_Standards_and_Templates/completion-evidence-template.md) | Record execution and reviewer disposition. |

Keep evidence links relative to your own private workspace once the files exist. Do not add dead links to imaginary learner outputs. Record exact commands, environment, source/fixture identity, expected and observed results, status, counts, limitations and reviewer. A screenshot may supplement, not replace, the reproducible record. Never present the instructor's examples or review results as your own.

## 9. Acceptance checklist and independent mastery

The [project acceptance criteria](01-debug-and-test-a-faulty-data-transform.md#12-acceptance-criteria-and-completion-gate) define all mandatory checks. Every initial status below is **NOT ASSESSED / UNEXECUTED BY LEARNER**, not PASS.

| Acceptance ID | Required observable condition | Evidence / initial status |
|---|---|---|
| A09-01 | Accept 0 and 100; reject -1, 101, True and other specified invalid partitions. | Unit, exact types and exception tests — NOT ASSESSED. |
| A09-02 | Independently calculated records match; input unchanged; order, duplicates and fresh outputs preserved. | Oracle and state evidence — NOT ASSESSED. |
| A09-03 | Regression fails for intended reason before repair; same test passes after focused correction. | Red/green, MRE, debugger/trace and diff — NOT ASSESSED. |
| A09-04 | Invalid batch creates no result file; existing destination preserved. | Real file/CLI tests — NOT ASSESSED. |
| A09-05 | Fixture cleanup, state restoration and correct CLI status/stderr. | Isolation and CLI evidence — NOT ASSESSED. |
| A09-06 | Full suite restored green and collected test inventory reviewed. | XML, actual status, unchanged tests, negative control — NOT ASSESSED. |

All six criteria, R05 file limits, safe execution, documented I/O-failure handling, reproducibility and independent defence are mandatory. The project brief proposes an 80/100 instructional score plus these gates; it is not a replacement for them or an approved stage-wide threshold. Do not mark PASS merely because a historical suite, a private author specimen or a tutorial ran successfully. Use NEEDS REWORK for remediable deficiencies; BLOCKED for missing required tools, permission or evidence. Record the reason, revisit the relevant lesson, then rerun and submit updated evidence for review.

### Independent implementation and AI use

Begin with your own contracts, predictions, tests and diagnosis. After the independent first attempt, AI may help explain a concept or review your reasoning; record suggestions and verify them using source diffs, independent oracles and actual execution. Reject suggestions that weaken tests, mask failures, mock the subject under test, expose data or expand permissions. You must explain each changed line and assertion. For the final no-AI defence, the reviewer supplies an unseen invalid/boundary input and a changed maximum between 10 and 99 in a separate private copy, preserving zero and the original revision. Predict, test, explain and adapt independently as required in brief §12.1. No complete repair or assessment solution is supplied here.

## 10. Completion and next navigation

When all evidence is ready, submit it for independent review; author-side documentation verification is not learner completion. Use the module-level `completion-gate.md` for the separate module decision when available, and the module `README.md`, `practice-questions.md` and `roadmap-Testing-and-Systematic-Debugging.md` for orientation, retrieval practice and sequencing. These module-level files are scheduled separately; no availability or approval is implied here. If a mandatory reference is unavailable, record the limitation and do not claim formal completion.

**Next action for the learner:** Open the [project specification](01-debug-and-test-a-faulty-data-transform.md), complete its readiness diagnostic, and record the independent contract predictions before copying the faulty starter. Do not proceed to a later module simply because the project documentation has been generated.
