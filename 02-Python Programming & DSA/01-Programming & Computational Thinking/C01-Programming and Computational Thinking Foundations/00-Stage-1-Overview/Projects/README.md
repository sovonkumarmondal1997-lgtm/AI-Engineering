# Stage 1 Projects — Navigation, Execution and Acceptance Guide

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Directory:** `Projects/`

## 1. Purpose and how to use this directory

This directory is the designated home of the ten stage-level project specifications and their corresponding implementation repositories. Use it as the navigation index and execution guide throughout Stage 1, from introductory Python programs to an integrated production-style capstone. It is not a replacement for the individual project briefs, technical lessons, module projects or stage completion policy.

During Module 00, preview each project, understand its problem, identify unfamiliar concepts and record its prerequisites. Do not attempt to independently implement a project before demonstrating the required competencies. The file-design sequence, suggested implementation order and actual learning progress are different things.

Each companion `.md` file defines the proposed project scope, interfaces, expected outcomes, original repository structure, implementation milestones, planned tests and acceptance gates. The same-name directory (without `.md`) is reserved for the implementation and its own README. Read the brief before opening the repository. A repository README describes the implemented behavior only after that behavior has been verified.

The briefs use synthetic data and intentionally bounded local workloads. They teach transferable engineering habits rather than provide ready-made financial, risk, enterprise, security or production-certified systems. All figures in the project index are **expected acceptance examples**, not measured application results.

## 2. Start here — learning and engineering requirements

Use these parent documents before making implementation or completion decisions. Links identify original curriculum locations. If a linked document has not yet been placed in your working tree, obtain the approved version before relying on its policy.

### Learning-planning documents

| Document | Use before or during the projects |
|---|---|
| [Core vs specialist topic map](../SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md) | Identify mandatory core work and conditional or elective depth. |
| [Learning plan](../SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) | Schedule study and practice at a pace supported by evidence. |
| [Prerequisite and learning sequence](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) | Determine admission and the actual dependency order across categories. |
| [Progress tracker](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) | Record actual learning and implementation evidence; reconcile missing prerequisites. |
| [Stage 2 and Stage 3 boundary map](../SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md) | Defer topics owned by later stages rather than expand the present project unnecessarily. |

### Engineering-verification documents

| Document | Use before or during the projects |
|---|---|
| [AI-assisted coding verification rules](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) | Establish permitted assistance, independent tasks and evidence of understanding. |
| [Project acceptance and evidence standard](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) | Define the authoritative acceptance format, traceability and required evidence. |
| [Source and version register](../SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md) | Record authoritative references, actual environment and dependency versions. |
| [Stage completion gates](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) | Determine stage completion only after required curriculum and evidence are reconciled. |

### Shared standards and templates

Use the Stage 1 [shared standards index](../../../00-Shared_Standards_and_Templates/README.md) and its original files: [project README](../../../00-Shared_Standards_and_Templates/project-readme-template.md), [architecture decision record](../../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md), [test plan and edge cases](../../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [completion evidence](../../../00-Shared_Standards_and_Templates/completion-evidence-template.md), [code review](../../../00-Shared_Standards_and_Templates/code-review-checklist.md), [security and data handling](../../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md), and [coding exercise](../../../00-Shared_Standards_and_Templates/coding-exercise-template.md). Use the approved versions; do not assume a filename establishes approval. Resolve conflicts explicitly with the governing curriculum and accepted specification before implementation. This index adds no new mandatory repository files.

## 3. Project index and original paths

All paths are relative to this `Projects/` directory. Repository links designate the planned locations; they become usable as the matching directories are supplied. Place all ten downloaded briefs beside this README using the original filenames, not in their implementation folders. Each repository has its own `README.md`, distinct from this index.

| ID | Companion project specification | Implementation repository | Core engineering focus |
|---|---|---|---|
| P01 | [Personal Expense Ledger CLI](01-personal-expense-ledger-cli.md) | [`01-personal-expense-ledger-cli/`](01-personal-expense-ledger-cli/) | Exact minor-unit arithmetic, validation, CSV persistence, CLI |
| P02 | [Log Investigation and Reliability CLI](02-log-investigation-and-reliability-cli.md) | [`02-log-investigation-and-reliability-cli/`](02-log-investigation-and-reliability-cli/) | Read-only log parsing, filtering, severity counts, diagnostics |
| P03 | [Data Quality and Transformation Pipeline](03-data-quality-and-transformation-pipeline.md) | [`03-data-quality-and-transformation-pipeline/`](03-data-quality-and-transformation-pipeline/) | CSV data contracts, normalization, configurable rules, reconciliation |
| P04 | [Rule-Based Risk Review Engine](04-rule-based-risk-review-engine.md) | [`04-rule-based-risk-review-engine/`](04-rule-based-risk-review-engine/) | Deterministic policy, reason codes, decision precedence, golden fixtures |
| P05 | [Inventory Management System](05-inventory-management-system.md) | [`05-inventory-management-system/`](05-inventory-management-system/) | Domain invariants, service/repository abstraction, JSON storage |
| P06 | [Reusable Python Validation Library](06-reusable-python-validation-library.md) | [`06-reusable-python-validation-library/`](06-reusable-python-validation-library/) | Typed callable contracts, exceptions, decorators, packaging |
| P07 | [Concurrent API Data Collector](07-concurrent-api-data-collector.md) | [`07-concurrent-api-data-collector/`](07-concurrent-api-data-collector/) | Thread/async I/O, separate process CPU comparison, retries, cancellation |
| P08 | [Streaming Log Processing Toolkit](08-streaming-log-processing-toolkit.md) | [`08-streaming-log-processing-toolkit/`](08-streaming-log-processing-toolkit/) | Lazy byte-bounded input, batching, capped aggregation, allocation measurement |
| P09 | [Plugin-Based Task Execution Engine](09-plugin-based-task-execution-engine.md) | [`09-plugin-based-task-execution-engine/`](09-plugin-based-task-execution-engine/) | Trusted registry, callable contracts, dispatch and failure containment |
| P10 | [Production Python Application](10-production-python-application.md) | [`10-production-python-application/`](10-production-python-application/) | WorkJournal: SQLite transactions, idempotency, packaging, CI, recovery |

## 4. Prerequisite and implementation admission map

Module numbers in the following table refer to Stage 1 modules across categories C01–C07, not to project IDs or original file positions. Ranges are inclusive. The listed prerequisites come from the category roadmap; follow the actual approved learning sequence and project-specific readiness demonstrations rather than assuming numeric module order. Earlier projects offer reusable skills, not mandatory code dependencies unless a brief explicitly requires one.

| Project | Required modules / special conditions | Expected minimum acceptance anchor |
|---|---|---|
| P01 | 01–09; revisit 17–18 for hardening | 125 + 250 = 375 paise; fresh process reloads both expenses; invalid input or failed write preserves existing data. |
| P02 | 01–09, 14, 17–18; regex basics from 05 | Two ERROR and one INFO yield ERROR count 2; malformed records follow documented policy; input unchanged. |
| P03 | 01–09, 14, 17–18 | Five rows: 3 accepted, 2 rejected; accepted total 28,197 paise; same input/config gives equivalent results. |
| P04 | 01–11, 16–18, 20; pure rules 04, grouping 05 | 12 rows: 8 evaluated, 4 rejected; 2 ROUTINE, 5 REVIEW, 1 URGENT_REVIEW; exact threshold and policy replay agree with oracle. |
| P05 | 01–11, 16–18, 20; OOP 10 essential | Stock 5 − 2 = 3; selling 4 is rejected with no change; restart preserves 3. |
| P06 | 01–13, 16–17, 20, 22–23; CI concepts from 18 | Valid inputs accepted; invalid inputs raise declared errors; decorator preserves call behavior; clean wheel import and actual CI evidence. |
| P07 | 01–09, 11–12, 14, 17–21; 19 mandatory | Six jobs: 3 successful, 3 failed, 11 attempts at default budget; permanent failures stop; results reconcile and owned resources close. |
| P08 | 01–09, 12, 14–15, 17–18, 20–21; generators and profiling required | 12 records: 9 accepted, 3 rejected; eager and streaming summaries agree; tracked counts plus overflow equal accepted count. |
| P09 | 01–13, 16–18, 20, 22–23; 26 optional | Eight tasks in continue mode: 4 succeeded, 1 failed, 3 rejected, 0 skipped; duplicate/unknown plugins rejected; extension without dispatch changes. |
| P10 | All applicable Stage 1 core; specialist topics only as justified; stage gate after C02–C07 | 11 requests: 5 applied, 2 replayed, 4 rejected; 3 items and 5 committed operations; clean install, recovery, benchmark and release evidence. |

The anchors are intentionally compact. Every applicable functional/non-functional requirement, negative test, boundary, independent task and gate in the companion brief still applies. For instance, the risk-review project's route is not a lending decision; the concurrent project's CPU experiment is not an HTTP speedup claim; and the streaming project's allocation measurement is not automatically process RSS.

### Recommended learning progression

| Learning phase | Projects to approach when admitted | Engineering capability to consolidate |
|---|---|---|
| Foundation | P01 | Translate a problem into a pure computation, validation and persistent CLI behavior. |
| Practical Python and data processing | P02, P03 | Parse bounded structured text, distinguish invalid records from fatal failures, reconcile every admitted row. |
| Domain modelling and software design | P04, P05 | Encode deterministic decisions and preserve domain invariants through explicit service/storage boundaries. |
| Reusable package engineering | P06 | Design a stable API, check decorator behavior, test the installed distribution and verify CI. |
| Concurrency and performance | P07, P08 | Select appropriate execution models and measure equivalent workloads; control resource lifecycles and memory. |
| Extensible software architecture | P09 | Separate contracts, discovery, admission and dispatch; test independent extensions and failure containment. |
| Integrated capstone | P10 | Combine applicable core skills into a reliable, documented, reproducible local application. |

Phases are a suggested planning sequence, not extra admission gates. In particular, P08 does not require concurrency from Module 19, and P09's synchronous core does not require it either. Module 26 is optional for P09's dynamic depth. Do not bring cloud deployment, distributed systems, production databases, ML models or formal interview-DSA requirements into these projects merely to make them appear advanced. Revisit later disciplines when their actual ownership and prerequisites apply.

### Admission checklist for each project

- [ ] Read the entire companion specification, particularly Sections 3, 4, 7–12 and 14–16.
- [ ] Confirm the applicable module completion gates and independently demonstrate the relevant prerequisite skills.
- [ ] Obtain the approved governing standards; resolve any scope, interface, fixture or version conflict before proceeding.
- [ ] Confirm the implementation repository and original required files; identify missing artifacts rather than assuming they exist.
- [ ] Identify the permitted tools, platform, test environment, local workspace and resource budget.
- [ ] Derive expected results independently of the implementation and record normal, boundary, invalid and failure cases.
- [ ] Record the admission decision in the progress tracker. If evidence is missing, identify the owning module, remediate the gap and repeat the readiness check.

## 5. Repository inventory and file responsibilities

The original Module 00 tree contains nine planning/verification files, 185 implementation-repository files, ten companion project specifications, this index and the Module 00 README: 206 original files in total. Directories are not counted as files. This index does not assign new numbering or change the original inventory.

| Project | Original implementation-repository file count | Companion brief file position (category / module) |
|---|---:|---:|
| P01 | 16 | 026/309 · 026/206 |
| P02 | 16 | 043/309 · 043/206 |
| P03 | 18 | 062/309 · 062/206 |
| P04 | 17 | 080/309 · 080/206 |
| P05 | 18 | 099/309 · 099/206 |
| P06 | 17 | 117/309 · 117/206 |
| P07 | 20 | 138/309 · 138/206 |
| P08 | 18 | 157/309 · 157/206 |
| P09 | 18 | 176/309 · 176/206 |
| P10 | 27 | 204/309 · 204/206 |
| **Total** | **185** | This index: 205/309 · 205/206 |

Use Section 6 of each brief for the exact repository tree; this directory-level index intentionally does not reproduce all 185 leaf paths. Preserve existing filenames, including hidden files and workflow paths. A README is not an implementation, and a checked-off file count does not establish project correctness.

| Repository artifact (where present in its original tree) | Responsibility |
|---|---|
| `README.md` | Explain actual setup, commands, architecture, use, tests, constraints and acceptance. |
| `acceptance-criteria.md` | Trace requirements to independent expected results, tests, actual evidence and decision. |
| `architecture-and-decisions.md` | Explain components, interfaces, state, alternatives, consequences and trust boundaries. |
| `learning-notes.md` | Record independent reasoning, mistakes, repairs, assistance and remaining gaps. |
| `pyproject.toml` | Declare package metadata, build backend and applicable tools/dependencies; not a lockfile by itself. |
| `.env.example`, `.gitignore` | Document harmless configuration examples and exclusions; neither loads settings automatically nor protects already-tracked secrets. |
| `config.toml` / `rules.toml` | Store the specified nonsecret config or versioned policy; validate keys and precedence. |
| `src/` | Installable implementation; respect component responsibilities and dependency directions. |
| `data/`, `tests/fixtures/` | Synthetic inputs and expected results with provenance, schema and regeneration guidance. |
| `tests/` | Executable unit, contract, CLI, integration, safety and recovery cases as applicable. |
| `.github/workflows/ci.yml` | Authorized reproducible CI where specified; record actual success and failure behavior. |
| `benchmark-report.md` | Where present, record actual comparable workloads, raw samples, environment, limitations and conclusions. |
| `runbook.md`, `security-review.md`, `release-checklist.md` | Where present, describe operational recovery, risk review and release evidence. |

Use the companion brief to resolve which artifacts apply; do not create extra mandatory files simply because a general pattern appears above.

## 6. Tools, environments and practical safety

The proposed common teaching baseline is CPython 3.12.x. P06–P10 specify a proposed 3.12/3.13 compatibility matrix; verify actual supported patch versions and project-specific dependency constraints rather than assuming all versions are interchangeable. P01–P05 use the standard library at runtime; P06 and P08–P10 also use standard-library runtime components, while P07 specifies HTTPX 0.28.1 for its controlled HTTP workload. Development tools (pytest, build, setuptools, mypy where required, pip and Git) are separate from runtime dependencies. Consult each brief before installing or running anything.

- Use a non-administrator account, an authorized local workspace, and disposable synthetic test data. Learn terminal navigation, paths, file permissions, process exit status and environment isolation first.
- Create a separate virtual environment for each repository with the intended interpreter. Install only reviewed dependencies from an approved source; record exact resolved versions and hashes when required. A newly created venv does not prove build tools are installed. Keep secrets out of configuration and test logs.
- Use the repository README and companion brief for exact commands, working directories and platform syntax. Do not blindly run POSIX commands in PowerShell or assume editable installation verifies the distributable wheel.
- Run local tests first. Where required, build the package, install the exact artifact in a separate environment, verify its import location from outside the checkout, and run the specified tests against that artifact. Do not publish packages or push remote workflows without authorization.
- P07 uses offline mocks by default, with authorized loopback HTTP only. P09 executes reviewed trusted plugins, not arbitrary downloaded code. P10 exercises local database recovery on disposable files. No live credentials, real customer records, paid APIs or production data are required.
- Respect all project-specific bounds and cleanup requirements. Stop on unexpected network access, path escape, resource growth, uncertain state, unsafe writes or sensitive output. Diagnose on a copy, preserve evidence and recover using the documented contract.

## 7. Standard project execution workflow

Apply this sequence to each admitted project; adapt the detailed steps to its own specification and approved standards.

| Step | Action | Observable result before proceeding |
|---|---|---|
| 1. Define | Read problem, constraints, non-goals and input/output contract. | Explain the required behavior and why the scope is bounded. |
| 2. Predict | Derive manual traces, independent golden examples and invariants before coding. | Expected results are justified separately from implementation. |
| 3. Design | Draw component boundaries, data flow, error policy and relevant trade-offs. | Architecture/decision records and requirements are reviewable. |
| 4. Build | Implement the smallest useful vertical slice, then add remaining functionality incrementally. | A narrow working path with verified tests, not just scaffolding. |
| 5. Challenge | Add boundary, invalid, fault, cleanup, regression and holdout cases. | Tests detect intentional defects; restored baseline is checked again. |
| 6. Reproduce | Verify installation, commands, version matrix and applicable CI; collect matched measurements where required. | Evidence tied to the actual source snapshot and environment. |
| 7. Defend and accept | Review safety, documentation, residual risks, independent change/debugging and all project gates. | Record a supported acceptance outcome or concrete remediation plan. |

Never use an implementation's own output as the sole expected-output oracle. A test that passes for both the correct and intentionally defective behavior is not evidence for that requirement. Keep failing runs and corrections visible. Do not claim support for a platform, dependency, feature, performance target or failure mode that was not actually tested.

## 8. Acceptance, verification and independent mastery

The ten briefs each contain six project-specific acceptance gates. Gate labels and order differ by project; use the exact table in its Section 14, not an assumed universal mapping. The following are cross-project review dimensions, not a substitute rubric or additional gates:

| Dimension | Required evidence to consult |
|---|---|
| Admission and design | Module readiness, agreed scope/contract, original tree, manual oracles. |
| Correctness | Requirements mapped to applicable cases; actual outcomes, state invariants and rejected inputs. |
| Safety and reliability | Negative and injected failure evidence, isolation limits, resource cleanup, recovery or input preservation where applicable. |
| Reproducibility | Actual interpreter and dependency versions, source identity, commands, import paths and complete test results. |
| Engineering quality | Code review, clear interfaces, relevant measurements, documentation, CI/release evidence where specified. |
| Independent mastery | Unseen trace or holdout, small no-AI implementation change, diagnosis and repair, and technical explanation. |

Missing mandatory evidence is not a pass. Failed mandatory criteria block acceptance even if many other tests pass. Do not conceal skipped cases, weakened assertions, unverified CI, stale benchmark results or unresolved safety defects. No fixed aggregate percentage can override a mandatory veto.

Use AI only within the approved AI-assisted coding rules. First derive the behavior and expected results yourself. Review every generated change, verify package names and commands, run the tests, inspect actual results and record assistance. Do not give an agent access to secrets, live systems, unauthorized paths or arbitrary plugin loading. Complete the independent tasks without AI; be able to explain, alter and debug the code without relying on generated explanations. If an agent removes tests, weakens assertions, fabricates output or changes the scope, reject or repair the change and retest against the protected oracle.

## 9. Evidence and progress management

Keep these status dimensions separate: specification availability and approval; implementation readiness; repository implementation; verification; learner mastery; and project acceptance. Freeze of a specification is a governance decision; it is not evidence of successful runtime execution. A document can be available for preview while implementation admission is still blocked.

### Initial project status

All ten companion specifications are available for preview. The table below is the initial evidence baseline, not a learner-completion assessment. Review and acceptance must be recorded separately in the approved progress tracker. Implementation evidence is not established merely by the presence of a brief or an example inside it.

| Project | Specification | Formal approval/freeze | Prerequisite admission | Implementation / acceptance evidence |
|---|---|---|---|---|
| P01 | Available — proposed contract | Not established | Pending verification | Not established |
| P02 | Available — proposed contract | Not established | Pending verification | Not established |
| P03 | Available — proposed contract | Not established | Pending verification | Not established |
| P04 | Available — proposed contract | Not established | Pending verification | Not established |
| P05 | Available — proposed contract | Not established | Pending verification | Not established |
| P06 | Available — proposed contract | Not established | Pending verification | Not established |
| P07 | Available — proposed contract | Not established | Pending verification | Not established |
| P08 | Available — proposed contract | Not established | Pending verification | Not established |
| P09 | Available — proposed contract | Not established | Pending verification | Not established |
| P10 | Available — proposed contract | Not established | Pending verification | Not established |

Update status only when actual evidence is recorded and reviewed; use the approved tracker terminology if it differs from these descriptive states. For each project, record the following information in existing evidence documents, without introducing a duplicate tracking system:

- Project ID, approved brief revision/hash, code commit or source snapshot and reviewer decision.
- Prerequisite references and actual readiness demonstration, including remediated gaps.
- Requirement and test IDs; input/fixture identity; independently expected outcome; command; observed outcome; pass/fail and unresolved issue.
- OS, interpreter/runtime version, exact dependency versions, installation/import evidence, timestamps and CI run identity where applicable.
- For benchmark evidence: workload, size, comparable output, environment, repetitions, raw samples, units, baseline, threshold and limitations; distinguish expected values from measurements and traced Python allocation from RSS.
- Failure/recovery evidence, residual risks, AI-assistance declaration, independent work and technical-defense result.
- Acceptance decision, unresolved mandatory blockers and next review action.

Do not count the ten available briefs as ten completed projects. Do not mark Stage 1 complete from this index. Project numbering represents intended progression, not proof of implementation.

## 10. Capstone integration and subsequent curriculum

P10 integrates the applicable engineering competencies from P01–P09, not their source trees. It deliberately uses a new bounded local domain (WorkJournal), rather than coupling ten applications together. Reuse lessons and proven design patterns; introduce a runtime dependency on earlier code only if explicitly approved and tested. The capstone's transactional state and replay semantics must be verified against its own contract; the earlier inventory's single-writer JSON snapshot has different durability and concurrency assumptions.

Before attempting the capstone, reconcile the applicable core requirements across categories C01–C07. Specialist depth remains conditional under the approved core/specialist policy. Complete the capstone's admission, correctness, recovery/security, packaging/CI, performance/operations and independent-acceptance gates. Stage completion remains governed by the parent stage completion document, including required module-level projects and assessments, not only this directory.

These projects establish prerequisites for later software engineering, data engineering, ML and AI engineering work: trustworthy inputs, reproducible Python environments, interfaces, reliability, testing and performance reasoning. Later-stage topics and production-scale systems remain with their owning roadmaps. Consult the boundary map before advancing.

Return to the [Module 00 overview](../README.md) for the complete module navigation when that file is available. Use the learning plan and progress tracker to select the next admitted task; do not skip technical lessons because the corresponding project specification is available.
