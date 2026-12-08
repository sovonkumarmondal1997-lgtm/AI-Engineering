# Shared Standards and Templates

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Audience:** Learners beginning Python and progressing toward independent, production-oriented software engineering  
**Document revision:** 1.0 candidate  
**Maintainer:** Curriculum owner; learners maintain their own instantiated records.

## 1. Purpose and audience

Learning to write a program is not the same as learning to engineer reliable software. A program may run successfully for one input yet give the wrong answer for another, expose private information, or be impossible for somebody else to reproduce. This folder provides a shared working method for preventing and detecting these problems throughout the stage.

A **standard** describes a practice expected in a defined context. A **template** is a reusable structure for recording information. A **checklist** guides inspection of specific risks and requirements. An **evidence record** connects a claim to something that can be checked. A filled-in form is not proof that the program works. The checks and resulting evidence matter.

This README is the central index and usage guide. It does not teach Python syntax, provide all eight other templates, or replace module lessons, project briefs or acceptance gates. A module README explains its learning scope; a project README explains how to use and verify a particular software project. The shared README explains how to choose and apply common practices.

By the end of the stage, you should be able to:

- Turn a learning objective into a runnable demonstration and solve a new exercise independently.
- Specify a program's inputs, outputs, constraints, error behavior and acceptance criteria before implementing it.
- Compare design alternatives, justify consequential decisions and record their limitations.
- Plan and execute meaningful tests, including boundary and negative cases, and verify fixes.
- Review code for correctness, readability, maintainability, security and appropriate resource use.
- Reproduce a project from its documentation, protect its data and record verifiable evidence of work and learning.

## 2. Original folder structure

```text
00-Shared_Standards_and_Templates/
├── README.md
├── architecture-decision-record-template.md
├── code-review-checklist.md
├── coding-exercise-template.md
├── completion-evidence-template.md
├── lesson-template.md
├── project-readme-template.md
├── security-and-data-handling-checklist.md
└── test-plan-and-edge-case-template.md
```

There are nine core learning objects: one navigation document, six reusable templates and two checklists. Advanced fields become applicable only as prerequisites are met. The links below are the intended relative destinations in the original curriculum tree. A destination not yet authored is a planned reference, not evidence of an existing approved file; do not create a competing file to work around it.

## 3. Template index and activation rules

| File | Responsibility | When to use | What it produces |
|---|---|---|---|
| [README.md](README.md) | Orientation, selection and governance navigation | Before the stage and each module | Appropriate artifact selection and scope |
| [architecture-decision-record-template.md](architecture-decision-record-template.md) | Record significant engineering choices | When choosing persistence, interface, dependency, concurrency, packaging or other consequential design | Decision with context, alternatives, rationale, consequences, validation and revisit trigger |
| [code-review-checklist.md](code-review-checklist.md) | Inspect code and changes | After implementation and iteratively during changes; initially manual | Findings, severity/impact, disposition and verified fixes |
| [coding-exercise-template.md](coding-exercise-template.md) | Specify and solve programming problems | Each applicable exercise, before coding | Problem contract, expected results, independent plan, solution reference and reflection |
| [completion-evidence-template.md](completion-evidence-template.md) | Connect competency and acceptance claims to observable evidence | After relevant activity, before gate evaluation | Traceable results, assistance disclosure, limitations and status |
| [lesson-template.md](lesson-template.md) | Organize concept learning and active practice | Each topic lesson or equivalent learning record | Objectives, explanations, worked examples, guided and independent practice, mastery checks |
| [project-readme-template.md](project-readme-template.md) | Make a software project understandable and reproducible | Projects and reusable applications; minimal form for a standalone script where useful | Scope, setup, usage, examples, architecture links, tests, limitations and recovery guidance |
| [security-and-data-handling-checklist.md](security-and-data-handling-checklist.md) | Establish safe execution and responsible data handling | Before coding/running and before sharing; revisit after changes | Data rights, trust boundaries, safety decisions, negative checks and unresolved risks |
| [test-plan-and-edge-case-template.md](test-plan-and-edge-case-template.md) | Specify and verify intended behavior | Before or alongside implementation; rerun after changes | Test cases, expected/actual results, environment, defects and retest evidence |

### 3.1 How much documentation is necessary?

**Required baseline within this guide:** identify the objective and applicable requirements; predict behavior independently; check relevant safety boundaries; implement and verify; inspect the work; record honest evidence and apply the governing gate. These activities can be combined in a few lines for a beginner exercise. Use an appropriate lesson and exercise record, relevant checks and completion evidence. Project work uses its own README, review, test plan and security checklist at a depth proportionate to risk. A significant decision activates an ADR. A capstone should demonstrate at least one significant ADR and independent variation under the roadmap's proposed rubric.

**Context-dependent:** detailed ADRs, test matrices, peer review, type checking, dependency records, build artifacts, CI results, profiling and recovery exercises become necessary where the module, project, risk or governing policy calls for them. CI (continuous integration) means automatically checking changes in a shared development workflow. Do not demand these tools before they are taught.

**Optional improvements:** diagrams, extra examples and additional review by another learner can help when relevant. Optional does not mean a required check can be skipped. A module or stage requirement can make a normally optional activity mandatory. Where a field is irrelevant, explain why rather than silently leaving it empty. When an applicable requirement cannot be verified, mark it Blocked or Not run, not N/A.

| Activity | Appropriate level of application |
|---|---|
| Paper exercise or first function | Lesson and exercise records, expected cases, basic safety, manual test/review and evidence; ADR normally N/A. |
| Local CLI (command-line interface) | Exercise/project requirements, README, safe file boundaries, normal and malformed inputs, code review and reproducible results; ADR for consequential storage choices. |
| Reusable package | Full project documentation, dependency and public interface decisions, clean-environment tests, compatibility, review, security and evidence. |
| Integrated capstone | All applicable artifacts, significant decisions, traceable requirements, failure/recovery checks, reproducibility, independent defense and gate evidence. |

## 4. Prerequisites and learning order

You need basic file and folder navigation, a text editor, elementary arithmetic and a terminal. Reuse the preceding `01-Computer Fundamentals/` discipline, especially computer/digital foundations, number representation, operating systems and memory, terminal/shell knowledge and `02-Linux_Fundamentals/`. If you cannot locate a file, recognize a working directory or distinguish a command from its output, revisit those lessons before running code. No external service, paid account or GPU is required here.

Markdown is plain text with formatting conventions. A heading starts with `#`, a list item with `-`, and a code fence with three backticks. A relative Markdown link such as `[Lesson template](lesson-template.md)` points to a file beside the current document; `../` points to its parent. Keep filenames and capitalization exact. Open links in your editor or repository viewer; after moving a copied record, recheck paths relative to its new location.

File creation order follows the original tree. Study order is different: the learner needs foundational practices before advanced ones. Open the index, identify the relevant module and only then activate what the task needs.

| Phase | Focus | Additional shared-workflow practice | Exit evidence |
|---|---|---|---|
| A — Orientation | README, lesson, exercise, basic security | 2–3 hours | Explain each file and prepare a paper exercise with expected outcomes. |
| B — First programs | Manual test design, self-review, evidence, simple project README | 4–6 hours across modules 01–07 | Independently implement and check a function; record a fixed defect. |
| C — Modular Python | ADR basics, environments, interfaces, package structure and tests | 5–8 hours alongside relevant modules 08–18 | Defend a decision and reproduce a small project. |
| D — Advanced engineering | Advanced review/testing, security, concurrency, profiling and packaging | 6–10 hours integrated with projects | Record failure handling, measured trade-offs and reproducibility. |
| E — Integration | Apply all relevant standards to the capstone | 3–5 hours of review plus implementation | Trace requirements to verified results and resolve blocking issues. |

These are estimates for shared-workflow practice, not the duration of the Python stage. Follow the actual prerequisite and learning sequence when available; module numbers and category order are not a strict dependency sequence. Introduce Python/manual dry runs first; Git and virtual environments with module 08, automated testing with module 09, type checking with module 11, advanced test tools with module 20, profiling with module 21, and packaging tools with module 22. A virtual environment isolates Python dependencies by default, not malicious code. Use the stage-approved supported Python and dependency versions; do not assume the newest version is the correct one for a project.

## 5. Repeatable engineering workflow

```text
Objective and prerequisites → lesson and guided practice → independent attempt
→ problem contract and expected behavior → safety check → significant design choice (if needed)
→ test plan → implementation → run checks → inspect/review → fix and retest
→ update project documentation → record evidence → evaluate applicable gate
```

A dry run is a manual trace of the program's steps without executing code. For an independent exercise, plan and predict results first; do not obtain the complete solution from a tool. For a project, specify acceptance criteria with identifiers such as R-01, then test cases with identifiers such as T-01. Choose a simple design that meets the requirements; compare alternatives if the decision is significant. Perform safety checks before execution, and again before publishing or sharing evidence.

A test oracle is the independent basis for an expected result, such as a hand calculation or a written business rule. Compare actual behavior with that expectation; do not calculate expected results using the same implementation under test. A regression test protects behavior against later changes. Review the change and tests themselves: a passing test is not useful if it cannot detect the relevant error. Correct defects, rerun affected checks and relevant regressions, then update documentation. Keep the evidence tied to the exact checked revision.

### 5.1 Shared engineering rules

| Area | Expected practice |
|---|---|
| Learning | Explain the concept, trace a worked example, practice with guidance, then solve an unseen variation independently. |
| Specification | Describe inputs, outputs, constraints, side effects, failure behavior and acceptance criteria. Avoid ambiguous requirements. |
| Design | Prefer sufficient simplicity. Record significant alternatives, trade-offs, evidence and triggers to reconsider. |
| Programming | Use meaningful names, clear boundaries and appropriate error handling. Follow taught Python conventions and the project style; avoid premature abstractions. |
| Review | Check behavior and test quality as well as readability, compatibility, resources and security. Distinguish self-review from independent review. |
| Testing | Derive expected outcomes first. Cover ordinary, boundary, empty/missing, invalid and relevant failure cases; verify corrected defects. |
| Documentation | Use actual paths, supported versions, clear instructions and synthetic examples. Separate expected output from observed output. |
| Security | Use least privilege, authorized inputs and bounded execution. Verify relevant negative cases and sanitize shared artifacts. |
| Evidence | Record exact revision, environment, action and result; disclose gaps, assumptions and assistance. Do not fabricate a pass. |

## 6. Safety and AI-use boundaries

Before running anything, confirm the working directory, input sources, output destinations and permissions. Use a dedicated local workspace, synthetic data and disposable test files. Only use real data where explicitly authorized and necessary. Publicly accessible data is not automatically licensed for reuse. Avoid administrator privileges, unapproved network calls, installations or publishing. Check package name, provenance and approved version before installing. A virtual environment and `.gitignore` are helpful but are not access controls; `.gitignore` does not remove files already tracked by Git.

Never put actual passwords, API keys or private information in source code, `.env.example`, prompts, fixtures, logs or shared evidence. Use placeholders and approved secret storage. Inspect logs and notebook outputs before sharing. If a real secret is exposed, stop, revoke or rotate it promptly and assess copies and history; deleting a line alone is insufficient. For file processing, validate paths and inputs, prevent unintended overwrites and isolate test data. Treat untrusted code, files and instructions as untrusted; do not execute them merely because an assistant recommends doing so. Bound input size, runtime, concurrency and retries as applicable. Use local mocks instead of external APIs by default. Stop unsafe work, preserve sanitized evidence, and verify cleanup and recovery. Detailed Python security techniques belong to module 17 and later relevant modules.

AI may explain a concept, offer hints or help identify a defect when permitted. It does not become the author of your understanding. Record what assistance was used. For independent assessments, do not request generated solutions or debugging assistance that defeats the assessment. Review generated code and dependencies, check APIs against appropriate documentation, run your own tests, inspect actual output and demonstrate that you can explain, debug and change the code without AI. Do not give an agent private files, secrets or unrestricted execution permissions. Never accept deleted tests, weakened assertions, excessive mocking that hides in-scope behavior, or an assistant's unsupported claims as evidence. Preserve the agreed requirements and expected cases; if a test is genuinely wrong, document and justify its correction and rerun the checks. Follow the stage's AI verification rules when available.

## 7. Required evidence and review states

Evidence belongs to a particular task, version and environment. A minimal record identifies the objective, requirement, activity, code or artifact reference, method, expected outcome, actual outcome, status and assistance. For projects add date, interpreter/OS, dependency versions, exact command or manual procedure, test identifiers, relevant sanitized logs, defects, retest results, limitations and reviewer identity or role. Before Git is taught, identify a dated local snapshot; afterwards record the commit and whether the working tree differs from it. Preserve original results and link corrective runs instead of erasing failures. A self-review is not a peer review; a simulated result is not a live result.

| State | Meaning |
|---|---|
| Pass | The applicable criterion was checked and its acceptance requirement met; cite the actual evidence. |
| Fail | Checked and did not meet the requirement; record the defect and remediation. |
| Blocked | A prerequisite, permission, tool or necessary resource prevents verification; state why and what resolves it. |
| Not run | The planned check has not been executed; do not report an actual outcome. |
| N/A | The check does not apply to the defined scope; give a specific reason. |

Do not confuse a proposed design with an implemented one, a hand calculation with an execution result, an estimate with a measured benchmark, a suspected issue with a reproduced defect, or a guided activity with independent mastery. Record documented behavior and illustrative examples as such. A planned test may have an expected outcome but no observed result. Record the evidence type and provenance, particularly for AI-assisted work and performance measurements. A required Blocked or Not run check cannot pass a gate.

**Traceability example (illustrative only):** `R-01` in the acceptance criteria → implementation reference in `src/` → `T-01` in `tests/` → actual run record → review finding and verified correction → completion evidence → progress tracker. Link the authoritative record instead of duplicating logs. Never expose secrets in evidence.

## 8. Guided practice: selecting and using the standards

### 8.1 Beginner: a threshold rule on paper

Suppose a toy program accepts a non-negative whole-number amount and flags amounts of 500 or greater. This is a made-up exercise, not a financial risk model. Define R-01 as accepting built-in non-negative integers (not booleans), R-02 as applying the inclusive threshold, and R-03 as rejecting invalid inputs with a specified error. Before learning functions and exceptions, reason about it on paper. Later implement it as a local function using the exercise template. No personal records or external calls are needed; an ADR is N/A because no significant architectural choice is involved.

| Test | Input | Expected behavior | Actual | Status |
|---|---|---|---|---|
| T-01 | 0 | Not flagged | — | Not run |
| T-02 | 499 | Not flagged | — | Not run |
| T-03 | 500 | Flagged | — | Not run |
| T-04 | 501 | Flagged | — | Not run |
| T-05 | -1 | Reject according to the specified error contract | — | Not run |
| T-06 | `True` | Reject according to the specified error contract | — | Not run |
| T-07 | `"500"` | Reject according to the specified error contract | — | Not run |

Before implementing, specify the precise exception behavior for R-03 using the relevant lesson. After module 09, convert these cases into automated checks. A common defect is using a strict comparison instead of an inclusive one. In a disposable copy, introduce that defect, check that T-03 detects it, restore the implementation and rerun. Record actual results and a self-review. A tiny README can describe how to run the checks. Keep the original shared templates unchanged.

**Independent variation:** flag only valid amounts from 500 through 1000 inclusive. Specify normal, boundary (499, 500, 1000, 1001) and invalid cases without copying a solution. Explain what changed and verify it independently. No solution is supplied for this task.

### 8.2 Intermediate: expense ledger or validation library

When the prerequisites and actual project brief are available, identify a real design choice. For an expense ledger using one currency and two decimal places, integer minor units and decimal arithmetic are reasonable alternatives. If you select integer minor units, document exact parsing, formatting and limitations; the illustrative expected sum of 1010 and 20 minor units is 1030. A change to multiple currencies or fractional units may require reconsideration. This is not a mandated project implementation.

Prepare malformed-data and boundary tests before coding. Document a clean local setup, review the change and tests, inspect fixture rights and logs, fix failures, rerun and record evidence. Independently explain the choice and implement a small additional requirement. Ask another learner to reproduce the setup if available; otherwise explicitly record self-verification only.

### 8.3 Advanced: integrated capstone

After the relevant modules, use `10-production-python-application/`. Link requirements to tests and actual results, record consequential decisions, verify negative and failure/recovery cases, reproduce the README in a fresh environment and inspect dependencies and shared artifacts. For performance work, define workload and resource limits, collect a baseline, compare under matched conditions, repeat measurements and disclose variability. Explain the design and independently complete a new change or debugging task. Local evidence supports local claims; it does not establish commercial deployment, live reliability or regulatory compliance.

## 9. Curriculum integration

The first stage owns general Python program design, applied programming, object design, testing, security, packaging, concurrency, performance and runtime engineering. The second stage, `02-Data Structures & Algorithms/`, reuses these practices but owns formal algorithm correctness, complexity analysis, differential testing, algorithm benchmarking and interview preparation. Its separate shared folder must not be replaced with this one. The existing legacy names `00-Stage-3-Overview/` and `stage-2-and-stage-3-boundary-map.md` remain unchanged; follow the actual folder hierarchy rather than inferring an additional stage from their names.

In the following application map, I = index, L = lesson, X = exercise, E = evidence, A = ADR, R = review, P = project README, S = security and T = test plan. All modules use I/L/X/E as appropriate; projects apply P/R/S/T proportionately and A for significant choices. Specific emphasis below is guidance, not a substitute for actual acceptance criteria. Module labels are preserved in their original category order.

### `C01-Programming and Computational Thinking Foundations/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `00-Stage-1-Overview/` | Ten stage projects; see section 5 | I, L, E, S — use governance and project acceptance standards; bootstrap local workspace and track prerequisite evidence. |
| `01-Computational-Thinking-and-Program-Design/` | `01-trace-and-test-a-small-business-rule-algorithm.md` | X, T — trace a business rule; specify pre/postconditions and boundary cases before coding. |
| `02-Python-Core-Language-and-Data-Types/` | `01-interactive-expense-and-temperature-calculator.md` | X, T, R — distinguish empty/missing, equality/identity, numerical precision and mutation; test calculator results. |
| `03-Control-Flow-and-Iteration/` | `01-transaction-classifier-and-summary.md` | X, T — trace loops and branch boundaries; test empty and single-item sequences. |
| `04-Functions-Scope-and-Functional-Programming/` | `01-reusable-business-rule-function-library.md` | X, R, T — document function input/output, scope and side effects; test reusable rules. |
| `05-Problem-Solving-Collections-and-Algorithmic-Habits/` | `01-group-and-deduplicate-order-records.md` | X, T, A — test duplicate keys, empty collections and stable ordering; justify collection choice when significant. |

### `C02-Practical Python and Data Processing/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `06-Exceptions-Validation-and-Resource-Management/` | `01-validated-input-and-resource-cleanup-lab.md` | S, T, R — test invalid inputs, exception specificity and resource cleanup. |
| `07-Text-Files-Structured-Data-and-CLI-Programs/` | `01-csv-to-json-cli-with-malformed-record-handling.md` | P, S, T — specify CLI behavior, file encoding, malformed data and safe output handling. |
| `14-Standard-Library-Toolkit/` | `01-standard-library-file-and-time-toolkit.md` | X, P, T — test file/time utilities with controlled fixtures and explicit time assumptions. |
| `15-Bytes-Binary-Data-and-Advanced-Text-Processing/` | `01-unicode-and-binary-record-parser.md` | S, T — check invalid byte sequences, encoding boundaries, truncation and bounded parsing. |
| `25-Data-Visualization-and-Notebook-Workflows/` | `01-reproducible-data-quality-notebook.md` | P, S, E — rerun notebook in a fresh kernel, record input provenance and inspect rendered outputs for sensitive data. |

### `C03-Object-Oriented and Advanced Python Programming/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `10-Object-Oriented-Programming-and-Data-Modelling/` | `01-inventory-domain-model.md` | A, R, T — model inventory constraints; test state transitions and invalid updates. |
| `11-Python-Typing-and-Interface-Contracts/` | `01-typed-validation-contracts.md` | R, T — distinguish annotation from runtime enforcement; verify boundary validation and public contracts. |
| `12-Iterators-Generators-Decorators-and-Context-Managers/` | `01-lazy-log-stream-and-timing-decorator.md` | A, R, T — demonstrate laziness, exhaustion, decorator behavior and context cleanup. |
| `13-Advanced-Python-Data-Model-and-Object-Design/` | `01-custom-collection-and-equality-contract.md` | A, R, T — test equality/hash consistency and custom collection behavior; prefer simple design. |

### `C04-Software Design, Architecture and Package Engineering/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `08-Modules-Packages-Dependencies-and-Code-Quality/` | `01-reproducible-python-cli-package.md` | P, R, S, E — record interpreter/dependencies, review layout/imports and demonstrate clean setup. |
| `16-Software-Design-Principles-Patterns-and-Library-API-Design/` | `01-refactor-a-plugin-based-task-runner.md` | A, R, T — compare alternatives; refactor a task runner without changing accepted behavior. |
| `22-Packaging-Distribution-and-Publishing/` | `01-build-and-install-a-local-wheel.md` | P, S, T, E — build/install a local wheel in a separate environment; verify metadata and test public API. |
| `23-Code-Reading-Refactoring-and-Code-Review/` | `01-legacy-code-review-and-ai-assisted-refactoring.md` | R, E, T — review legacy code and AI-assisted changes; retain baseline and regression evidence. |

### `C05-Software Quality, Security and Production Engineering/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `09-Testing-and-Systematic-Debugging/` | `01-debug-and-test-a-faulty-data-transform.md` | T, E, R — reproduce faulty transformation; write regression test and verify fix. |
| `17-Secure-Python-Coding/` | `01-secure-file-and-command-validation-lab.md` | S, T, R — demonstrate rejection of unsafe local inputs and verify data/redaction controls. |
| `18-Production-Habits-for-Python-Programs/` | `01-idempotent-batch-job-with-runbook.md` | A, P, S, T, E — test reruns, partial failure, safe writes and recovery; document runbook. |
| `20-Advanced-Testing-and-Test-Architecture/` | `01-regression-property-and-failure-test-suite.md` | T, E, R — examine test isolation, mutation/coverage gaps, properties, golden fixtures and CI failure evidence. |

### `C06-Concurrency, Parallelism and Performance Engineering/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `19-Concurrency-Parallelism-and-Asynchronous-Python/` | `01-bounded-concurrent-job-runner.md` | A, T, S, E — bound concurrency; test timeout/cancellation and resource release with local mock. |
| `21-Profiling-Memory-and-Runtime-Performance/` | `01-profile-and-optimize-a-streaming-parser.md` | A, E, T — record baseline, workload and environment; verify correctness and comparable runtime/memory observations. |

### `C07-Advanced Python Language and Runtime Engineering/`
| Original module | Existing module project / integration | Shared-template application |
|---|---|---|
| `24-Modern-Python-Language-Features-and-Version-Compatibility/` | `01-python-version-migration-and-compatibility-check.md` | P, T, E — document supported versions and test compatibility; record migration decision if significant. |
| `26-Metaprogramming-and-Dynamic-Python/` | `01-explicit-registry-and-declarative-api-lab.md` | A, S, R, T — review dynamic execution boundaries; prefer explicit registry where sufficient. |
| `27-CPython-Internals-and-Runtime-Behaviour/` | `01-bytecode-and-runtime-profiling-lab.md` | L, A, E, T — distinguish CPython details from language guarantees and record build/version for runtime experiments. |

### 9.8 Supporting files and module boundaries

Subcategory folders organize topics; numbered topic lessons use the learning and exercise methods. Module READMEs and roadmaps describe scope and sequence. `practice-questions.md` supports active recall, reasoning and independent practice. `Projects/README.md` indexes project briefs rather than replacing the actual software project's README. `completion-gate.md` consumes relevant results and evidence where present. Module 24 lists two roadmap filenames; preserve both and resolve their respective roles from their contents, not their names alone.

## 10. Stage-level project integration

All ten stage-level project repositories and matching briefs are located in `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/Projects/`. Use each existing `acceptance-criteria.md` for requirements, `architecture-and-decisions.md` for significant choices, `README.md` for operation, `src/` for implementation and `tests/` for verification, along with existing supporting files. Do not add new files to the shared target folder to store project-specific records. The following focus areas are suggested applications; use the project brief and acceptance criteria for actual requirements.

| Original project folder and brief (same basename + `.md`) | Intended progression and suggested evidence focus |
|---|---|
| `01-personal-expense-ledger-cli/` | Fundamentals through file I/O and package/test basics. Validate amounts and exact arithmetic; test malformed storage, CLI input and totals. Document storage choice, safe synthetic records and reproducible commands. Link `test_ledger.py`, `test_storage.py`, `test_cli.py`. |
| `02-log-investigation-and-reliability-cli/` | Apply parsing, filters, reporting, exceptions, logging and CLI contracts. Use synthetic logs; verify malformed lines, empty input and redaction; link parser/filter/report design and tests. |
| `03-data-quality-and-transformation-pipeline/` | Define `data-contract.md`, validate `orders.csv` as synthetic or authorized fixture, record transform rules and expected rejection behavior; demonstrate repeated run and failure handling; link `runbook.md`. |
| `04-rule-based-risk-review-engine/` | Apply typed domain logic and deterministic decisions; define threshold and rule precedence, test invalid transactions and independently justified `tests/golden/decisions.jsonl`; record configuration decisions and limits. Do not claim regulatory risk-model validity. |
| `05-inventory-management-system/` | Model entities, repository/service boundaries and quantity invariants; test invalid state transition, persistence and CLI behavior; justify object design. |
| `06-reusable-python-validation-library/` | Review public contracts and decorators, verify error semantics and packaging; build/install locally, record version and CI/test evidence from `.github/workflows/ci.yml` if actually executed. |
| `07-concurrent-api-data-collector/` | Compare sequential/concurrent design; local mock only by default; test timeout, partial failure, cancellation, concurrency limit and cleanup; record environment and resource bounds. |
| `08-streaming-log-processing-toolkit/` | Test streaming and malformed/large synthetic logs, iterator exhaustion and bounded-memory behavior; compare measured baseline and optimized workloads; document parser limitations. |
| `09-plugin-based-task-execution-engine/` | Use explicit registry or justified alternative; review plugin trust, failure handling and configuration; test unknown plugin, duplicate name and rejected execution without loading untrusted code. |
| `10-production-python-application/` | Integrate nine standards; verify requirements, CI/test outputs where run, benchmark methodology, `release-checklist.md`, `runbook.md`, `security-review.md` and residual risks. Demonstrate fresh setup, independent defense and one recovery test. No claim of commercial production deployment from a local project. |

Start projects 01–02 after core syntax, functions, exceptions, files and introductory testing; expand to 03–04 after validation and configuration. Project 05 follows OOP and interfaces; 06 follows package and typing fundamentals and packaging; 07 follows concurrency; 08 follows iteration and profiling; 09 follows design and security; 10 integrates accepted core work. Confirm this suggested order against the actual prerequisite map.

### 10.1 Reuse existing records

| Shared artifact | Where to apply or link its instantiated content |
|---|---|
| Lesson and exercise | Topic notes, `learning-notes.md` where present, project brief and acceptance criteria; do not reveal independent solutions. |
| ADR | `architecture-and-decisions.md`; preserve historical decisions and link their supporting validation. |
| Project README | Existing project `README.md`; use the real run and test commands. |
| Test plan | `acceptance-criteria.md` links to `tests/` and actual result records. |
| Code review | Review/diff findings and dispositions linked in project evidence. |
| Security | Existing data/configuration docs, `.env.example`, `.gitignore`, `runbook.md`, and `security-review.md` where present. |
| Completion evidence | Applicable project acceptance record, completion gate and stage progress tracker. |

## 11. Stage policy references and precedence

The original curriculum design identifies the following governance files under `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/`. Use the actual content of the applicable policy and project/module gate when available. These relative links identify planned locations; unavailable policies must not be treated as passed, or invented from filenames.

### `SC01-Learning-Planning-Prerequisites-and-Progress/`

- [core-vs-specialist-topic-map.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md)
- [learning-plan.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md)
- [prerequisite-and-learning-sequence.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md)
- [progress-tracker.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md)
- [stage-2-and-stage-3-boundary-map.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md)

### `SC02-Engineering-Verification-Sources-and-Completion/`

- [ai-assisted-coding-verification-rules.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md)
- [project-acceptance-and-evidence-standard.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md)
- [source-and-version-register.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md)
- [stage-completion-gates.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md)

Use the learning plan and prerequisites to choose the next task, the core/specialist map to determine depth, the boundary map to avoid re-teaching, and the tracker to record demonstrated progress. The verification group determines AI-use requirements, acceptance evidence, tool/source versions and completion rules. Apply project-specific requirements and the relevant module gate as well. When a policy imposes a stricter requirement, follow it; if documents conflict or a required policy is missing, record the issue and resolve it with the curriculum owner before claiming completion. No shared template may waive a safety requirement, an applicable test or a stage gate.

## 12. Mastery and acceptance

This folder is learned progressively. For the initial navigation checkpoint, without looking at the index, identify which artifact you would use to (1) understand a confusing concept, (2) investigate a failing boundary test, and (3) change a persistence format. Explain why the choices differ, locate all nine entries in the curriculum tree and repair a broken relative link in a disposable copy. Before all templates have been delivered, treat unavailable link destinations as pending and perform the link exercise with your own local sample files. Then select appropriate artifacts for a small function and a CLI, explaining which details differ.

Use the following proposed shared-folder diagnostic alongside the actual module and stage gates: 0 = absent or not demonstrable; 1 = partial or guided; 2 = independent and evidence-supported. Apply only to material already taught, justify N/A, and record Blocked or Not run separately.

| Dimension | Observable evidence for level 2 |
|---|---|
| Navigation | Select appropriate artifacts, explain scope and precedence. |
| Lesson mastery | Explain and demonstrate a concept, solve a new variation. |
| Exercise specification | Specify clear contracts, expected values and criteria. |
| Architecture reasoning | Justify a significant choice, downside and revisit trigger. |
| Test quality | Independent expected results, relevant negative and boundary checks, detected fault. |
| Review | Identify a real defect and verify a correction. |
| Documentation | Reproduce setup and behavior within the tested environment. |
| Security | Demonstrate relevant negative checks and safe data handling. |
| Evidence | Trace claims to revision, environment and actual results; disclose gaps and assistance. |

Suggested capstone target: all applicable dimensions at 2, with a significant ADR and independent exercise. A score is a diagnostic, not a waiver. Incorrect critical behavior, missing required verification, unauthorized actions/data, exposed secrets, material unresolved security issues, fabricated evidence or inability to explain/modify your own code block acceptance. Remediate gaps, rerun affected and regression checks and evaluate the governing gate. Learning completion requires demonstrated competency, not a downloaded file or an attractive project README.

## 13. Transfer to later engineering disciplines

| Discipline | How these foundations transfer |
|---|---|
| Data Engineering | Data contracts, schema/quality checks, repeatable pipeline runs and safe fixture handling. |
| DevOps, SRE and Platform Engineering | Reproducible environment and release records, rollback/recovery checks and configuration hygiene. |
| Backend and distributed systems | Explicit interfaces, error contracts, resource bounds and consequential architectural decisions. |
| ML and MLOps | Data provenance, versioned experiment evidence, reproducible runs and evaluation discipline. |
| Generative AI, agents and AI infrastructure | Independent validation of code and outputs, permission and cost boundaries, measured latency/resource trade-offs. |
| Full-stack AI and solution engineering | Traceable requirements, understandable documentation, user-oriented acceptance and secure handoffs. |

Later disciplines teach the specialized methods. The AI-assisted coding discipline owns deeper agent workflows and protected independent verification. The shared Python folder establishes foundational habits, not production certifications or complete instruction in those disciplines.

## 14. Common mistakes and maintenance

| Mistake | Correct approach |
|---|---|
| Completing every advanced field for a tiny exercise | Apply proportional depth; explain genuine N/A. |
| Writing an ADR for every minor line change | Record only consequential choices and their consequences. |
| Reading a lesson or copying code and declaring mastery | Solve and explain an independent variation. |
| Writing tests after seeing the desired output | Define expected behavior independently before implementation; add regression cases when defects are found. |
| Equating code coverage or number of tests with correctness | Inspect assertions and relevant behavior; verify tests detect faults. |
| Calling self-review independent peer review | Identify reviewer role and actual review method. |
| Hiding errors by catching all exceptions or weakening tests | Specify failure behavior, fix causes and retest. |
| Duplicating logs and private records in multiple files | Link a canonical sanitized record; minimize exposure. |
| Assuming a local demo proves production reliability | Limit claims to the actual tested conditions. |
| Treating all planned files or links as approved | Check their availability and use the actual governing content. |

Keep the original template as the reusable baseline; copy or adapt its fields into the appropriate existing lesson/project record. Maintain exact filenames, clear identifiers, stable terminology and relative links. Record template revision with significant instantiated artifacts. If a standard changes, document date, owner, reason, affected modules/projects, migration and revalidation steps. Do not silently change historical evidence. Do not alter an approved frozen baseline without explicit authorization; report the issue and assess affected records first.

### Version and change history

| Revision | Date | Change | Responsibility |
|---|---|---|---|
| 1.0 candidate | 2026-12-09 | Initial orientation, navigation, activation and evidence guidance | Curriculum owner maintains the approved baseline; learner maintains activity records. |
