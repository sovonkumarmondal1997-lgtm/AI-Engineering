# Module 18 — Production Habits for Python Programs: Completion Gate

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** `18-Production-Habits-for-Python-Programs/`  
**Location:** Module root / `completion-gate.md`  
**Scheduled position:** 50/69 category; 16/18 module (supplied generation schedule)  
**Baseline:** CPython 3.13; record actual patch, platform and tools  
**Policy status:** Reviewed candidate; proposed module assessment policy, subject to approved shared standards and stage governance.  
**Learner status:** NOT RUN. No assessment results have been supplied.

## 1. Purpose, authority and scope

This document determines whether you can independently design, implement, test, diagnose and operate a bounded local Python application under normal and controlled failure conditions. It is not a lesson, a project solution, a release approval for a commercial system, or a record that you have already passed. The assessed capability is application-level production discipline: validate before acquiring mutable resources, make behavior observable, preserve committed effects, limit work and failure amplification, recover derived artifacts, measure rather than guess, and leave useful operational documentation.

Start at the [module README](README.md), then complete all twelve lessons and the [project orientation](Projects/README.md) and [project specification](Projects/01-idempotent-batch-job-with-runbook.md). Use [practice questions](practice-questions.md) for retrieval and transfer before the final assessment. Consult the [module roadmap](roadmap-Production-Habits-for-Python-Programs.md) for sequencing. The latter two files are scheduled but not yet generated at this document's review; missing mandatory assessment material is a blocker to formal completion, not a waiver. Keep the original paths. Learner evidence records and implementation files are not extra curriculum entries.

The category roadmap requires every lesson mastery check, all critical project acceptance IDs, safe and authorized exercises, independent explanation of code and tests, and a reviewed evidence packet. This document operationalizes those requirements. The proposed scoring rubric is inherited from the category's suggested rubric and project specification; the detailed assessment tasks, score subdivisions, and status decision procedure below are proposed local design decisions. The actual approved stage completion rules, project acceptance standard, AI-assisted coding verification rules and shared templates take precedence when available. If there is a conflict, record it and obtain a reviewed resolution before issuing a formal PASS. Neither an absent governance document nor a high score authorizes bypassing a mandatory gate.

**Scope:** one owned local workspace, one application process at a time for the integrated project, synthetic inputs, local SQLite transactions, derived JSON report, explicit retry and shutdown contracts. Do not infer distributed exactly-once semantics, multi-writer correctness, power-loss durability, production deployment readiness, enterprise incident management or exhaustive security certification. Earlier lesson-specific concurrent tests may be performed in isolated fixtures without expanding the project contract. Advanced test architecture belongs to M20, runtime profiling to M21, asynchronous cancellation to M19, distribution to M22 and platform orchestration to later disciplines.

## 2. Entry readiness and assessment procedure

Before assessment, demonstrate M06 exception and cleanup skills; M07 file/CLI/data handling; M08 environment and dependency management; M09 test design and defect isolation; M14 SQLite/time; M16 responsibility boundaries; M17 defensive coding; and M19 interruption awareness only. If you cannot explain a prerequisite, complete targeted remediation rather than delegating it to an assistant. The prerequisite-safe lesson order is 01 → 03 → 12 → 02 → 10 → 04 → 05 → 09 → 11 → 06 → 07 → 08. The source roadmap lists 01 → 12 → 03; File 12 requires File 03. This study recommendation follows the README and does not change the source inventory or generation schedule.

| Phase | Work | Required evidence | Stop condition |
|---|---|---|---|
| P1 — Readiness | Locate every lesson, project requirements and governing policy; reproduce approved environment | Entry diagnostic, platform and lock identity, unresolved prerequisites | Missing mandatory tool, inaccessible policy or unsafe environment |
| P2 — Lesson mastery | Complete each lesson's original mastery criteria, independent exercises and mini-project where required | Twelve individually reviewed mastery records | Any critical behavior, safety or independent defence unmet |
| P3 — Project | Build the receipt batch application independently; test its full contract | A18-01 through A18-09, state scenarios, test plan, operational packet | Any acceptance failure, unresolved state or missing independent operator |
| P4 — Transfer assessment | Solve an unseen bounded variant, debug a fault and write a regression test without AI | Original design, code, tests, holdout observations, explanation | Cannot independently reason about code or verify failure |
| P5 — Evidence review | Reproduce representative checks on the final revision and apply the rubric | Reviewer decision, results, limitations, remediation or completion record | Evidence incomplete, inconsistent or untrusted |

Run assessments in owned temporary/private workspaces; keep the source and evidence separate from live test state. Confirm supported OS and shell. No production credentials, real customer data, arbitrary packages, network targets, global settings or destructive recovery actions. If an exercise requires a tool you cannot use safely, do not improvise a risky substitute: record BLOCKED and arrange an approved equivalent only through the reviewer and governing policy.

Allowed in the independent phase: approved language/library documentation, previously authored personal notes if reviewer permits, editor, debugger, compiler, test runner and normal local tools. No generative assistance, agent-generated implementation/test/diagnosis, copied solution, hidden external helper or alteration of holdout tests. Record allowed resources before the attempt. AI review may occur only in a separately recorded later phase, after the original independent attempt is preserved. A reviewer may provide the task and clarify its contract without writing the solution. Assessment duration is planned with the reviewer; no invented mandatory time limit substitutes for evidence. Stop when the safe workspace or deadline of a test harness is exceeded.

## 3. Twelve mandatory lesson mastery records

The table is a minimum traceability index, **not a replacement for any original lesson's complete mastery checklist**. For every row attach the original lesson criteria individually, including any guided failure variation, independent exercise, mini-project acceptance, negative control and platform-specific condition required by that lesson. Where a lesson calls for a reviewer or an unseen variant, do not substitute self-certification. A single project result can support multiple criteria only if each mapping is explicit and each requirement is actually demonstrated. A tick for reading or an author-side review report never counts as your execution evidence.

| ID / lesson | Knowledge and independent implementation | Minimum observable proof (in addition to full lesson requirements) | Status |
|---|---|---|---|
| L18-01 — [Configuration and environment files](SC01-Configuration-Validation-and-Startup/01-configuration-and-env-files.md) | Settings schema, environment, optional dotenv, trusted sources, typed conversion, secret boundary | Four configuration scenarios, malformed/required-secret rejection, safe provenance, no job effects, bounded file input, independent mini-project | NOT RUN |
| L18-03 — [Validation errors and exit codes](SC01-Configuration-Validation-and-Startup/03-validation-errors-and-exit-codes.md) | Failure taxonomy, exception contracts, stdin/stdout/stderr awareness, actual process status | Actual 0/1/2 subprocess outcomes, startup gate spy, invalid input no artifact, lost-status regression, safe error output | NOT RUN |
| L18-12 — [Configuration precedence and validated startup](SC01-Configuration-Validation-and-Startup/12-configuration-precedence-and-validated-startup.md) | Explicit four-layer precedence, missing vs empty, immutable validated snapshot, cross-field rules, dependency ordering | Independent precedence matrix; invalid startup no business I/O; dependency failure, success and cleanup; safe status | NOT RUN |
| L18-02 — [Safe and useful logging](SC02-Logging-Observability-and-Metrics/02-safe-and-useful-logging.md) | Logger routing, handler levels, propagation, redaction, exception and volume policy | Actual events and severity, sentinel absence with positive events, stdout separation, bounded rejection logging, wrong-severity/duplicate regression | NOT RUN |
| L18-10 — [Structured logs, correlation IDs and basic metrics](SC02-Logging-Observability-and-Metrics/10-structured-logs-correlation-ids-and-basic-metrics.md) | Structured schema, run identity vs job identity, elapsed clock, counters/gauges/histogram units and cardinality | Parse events, same/fresh IDs, reconcile partial failure and final counts, histogram boundaries and sum, deterministic duration, no high-cardinality identifiers in metrics | NOT RUN |
| L18-04 — [Idempotency and repeatable jobs](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/04-idempotency-and-repeatable-jobs.md) | Stable key and payload encoding, transactions, persistent replay, conflict, uncertain outcome, local contention | Separate-process replay, exact persisted rows, fault after marker/effect, rollback and retry, post-commit output error, lesson-specific contention verification | NOT RUN |
| L18-05 — [Safe file writes](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/05-safe-file-writes.md) | Buffered writes, same-directory staging, fsync, replace, directory durability and ownership | Old/new bytes and digests, pre-effect failure cleanup, uncertain replacement/post-effect failure, owned orphan and platform limitation evidence, lost-update reasoning | NOT RUN |
| L18-09 — [Bounded retries, timeouts, backoff and jitter](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/09-bounded-retries-timeouts-backoff-and-jitter.md) | Retry eligibility, replay authorization, deadline vs timeout, cap and jitter, Retry-After awareness | Fake-clock traces, exact attempt counts and delay schedule, permanent failure no retry, exhaustion, cancellation, late result, last cause, hint handling | NOT RUN |
| L18-11 — [Graceful shutdown and recovery](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/11-graceful-shutdown-and-recovery-from-partial-failure.md) | Stop admission, finish/rollback unit, persistent checkpoint, bounded cooperative cleanup | Stop before/during/after commit, restart without duplicates, verified persistent progress and report state; supported signal evidence or explicit blocker | NOT RUN |
| L18-06 — [Profiling and measuring before optimizing](SC04-Performance-Dependencies-and-Release-Operations/06-profiling-and-measuring-before-optimizing.md) | Wall/CPU time, latency/throughput, workload, variability, timeit/cProfile, complexity and memory awareness | Independent correctness oracle, raw repeated baseline/candidate samples, separate profile, calculation and honest adoption decision | NOT RUN |
| L18-07 — [Dependency upgrades and supply-chain awareness](SC04-Performance-Dependencies-and-Release-Operations/07-dependency-upgrades-and-supply-chain-awareness.md) | Direct/transitive constraints, release notes, provenance, hashes, lock review, audit limits | Controlled offline upgrade, clean environments, incompatible candidate contract failure despite metadata check, repaired candidate, reconstruction/rollback and unresolved risk | NOT RUN |
| L18-08 — [READMEs, runbooks and release basics](SC04-Performance-Dependencies-and-Release-Operations/08-readmes-runbooks-and-release-basics.md) | Documentation responsibilities, release identity, smoke/regression gates, rollback and escalation | README/runbook rehearsal, wrong business result despite valid digest, invalid config recovery, preserved baseline restoration and independent usability evidence | NOT RUN |

For each lesson record: initial independent attempt; exact criterion IDs (use original IDs where provided); test IDs and oracle; command and environment; actual observation; source revision; remaining untested conditions; reviewer and disposition. Reuse the supplied lesson examples only as practice, not as proof of independent ability. Retain the original failing reproduction and the corrected version. A passing current test suite does not erase evidence of an earlier failure or make a stale result current.

## 4. Project acceptance — all nine mandatory gates

Use the exact project specification, especially Sections 4–6 (architecture and contracts), 9 (state table and tests), 10 (performance/release) and 11 (runbook). The following criteria preserve the original roadmap identifiers. Do not create a second incompatible specification or change expected outcomes after executing the test. Before starting, derive the expected result independently and freeze the test oracle for that attempt. Separate expected and observed values. Every gate remains NOT RUN here.

| ID | Required behavior and acceptance procedure | Evidence reviewer checks | Status |
|---|---|---|---|
| A18-01 | Invalid startup creates no database effect or output. Run S01 in fresh workspace and invalid config/last input on previously valid state; reject before resource acquisition | Exit 2; actual absence vs existing unchanged paths, logical rows and report bytes; source-precedence tests and no-effect proof | NOT RUN |
| A18-02 | Initial commit then replay exactly one effect per key. Execute S02 then S03 in separate processes, single-key test and distinct keys with same payload | Both tables' exact keys/quantities/digests, independent count and total, unchanged report, exit 0 each, fresh run ID distinct from stable key | NOT RUN |
| A18-03 | Reused key with changed payload rejected. Execute S04 and conflict after earlier committed valid unit | Exit 2; fixed safe reason; original row and payload digest unchanged; earlier valid commit preserved and subsequent unit not started | NOT RUN |
| A18-04 | Pre-commit failure leaves both tables unchanged for failed unit. Inject after marker and after effect in S06/S07 | Actual fault trace, exit 1, fresh read-only state check, no partial marker/effect, prior committed work intact; recovery S08 | NOT RUN |
| A18-05 | Known no-effect replacement failure leaves old report and no owned temp residue. Execute S09 | Exit 1; prior H2 bytes identical, DB has committed extension, exact temp directory inventory, no hidden cleanup failure | NOT RUN |
| A18-06 | Rerun regenerates report from DB. Perform S08/S10/S11/S13/S20 and repeated manifest after export fault | Exit 0 on successful recovery; expected H3 or relevant H0/H1/H2, exact committed rows and no added effects; distinguish incomplete batch from recovered report | NOT RUN |
| A18-07 | Bounded retry, no permanent error retry, and exhaustion. Execute S15/S16 and deterministic retry/cancellation cases | Calls and sleep trace, remaining allowance, max attempts/deadline, last cause, no final unnecessary sleep, retry safe only before effect | NOT RUN |
| A18-08 | Logs safe and operational counts correct across success/replay/conflict/transient/partial failure/stop/publication failure (including S19) | Parsed safe structured logs, positive events and sentinel absence, actual counters reconciled to independent DB state, one run identity per invocation, business output separation | NOT RUN |
| A18-09 | Independent reviewer completes recovery using documented runbook Section 11.3 | Attributed independent operator transcript, clean setup, exact commands, before/after rows, digests and statuses; no author intervention that changes state or conceals failure | NOT RUN |

All nine are mandatory regardless of rubric score. Missing reviewer = BLOCKED, not a passing self-rehearsal. If recovery is not safe, stop and escalate instead of inventing a result. The following module demonstration consolidates the minimum required behavior; it does not remove the remaining scenario/boundary tests in the project specification.

### 4.1 Mandatory integrated demonstration

Run from your learner repository root with the approved environment. The CLI below is a contract of your implementation; it is not a shipped program. Prepare the documented synthetic fixtures in new private workspaces using your own reviewed setup procedure. Use subprocess tests with explicit cwd/environment, captured stdout/stderr, actual return code and bounded parent timeout. Alternatively capture `$?` immediately in a POSIX shell or `$LASTEXITCODE` in PowerShell. Do not confuse a pipeline's status, pytest's status and the application status. Use the application's exit 0 success, 1 operational failure, 2 validation/conflict, 3 cooperative stop conventions; a signal termination may instead have an OS-specific result. A test command exit 0 does not establish that every required case was executed; inspect collection, failures, skips and expected-failure markers.

```bash
python -m receipt_batch --workspace scratch/demo run
python -m receipt_batch --workspace scratch/demo run
python -m receipt_batch --workspace scratch/demo recover-report
```

Run these only after implementing the project and preparing the intended workspace. The third command verifies repeatable recovery, not automatic failure injection. Prepare separate fault scenarios via test harness seams, not arbitrary production CLI flags. Use the following reference states, copied in substance from project Section 9.2. `M/E` is marker/effect count; totals represent committed quantities; H0–H3 are expected report identities, not actual output records. No report is not equivalent to an empty valid report.

| Step | Initial state / action | Expected exit | Expected persisted M/E, sum | Report / recovery expectation |
|---|---|---:|---|---|
| S01 | Fresh invalid config | 2 | DB absent | Absent; diagnose config from runbook |
| S02 | Fresh valid initial fixture | 0 | 2/2, 12 | H2 |
| S03 | Repeat S02 | 0 | 2/2, 12 | H2 identical |
| S04 | Conflict from S02 | 2 | 2/2, 12 | H2 unchanged |
| S05 | Extension from S02 | 0 | 3/3, 19 | H3 |
| S06 | Fresh, fail after marker on first unit | 1 | 0/0, 0 | Absent; schema may exist |
| S07 | Fresh, fail after effect on second unit | 1 | 1/1, 7 | Absent |
| S08 | Restart S07 with initial manifest | 0 | 2/2, 12 | H2 |
| S09 | From S02, extension + known pre-replace failure | 1 | 3/3, 19 | H2 unchanged and stale; no owned temp residue |
| S10 | Recover report only from S09 | 0 | 3/3, 19 | H3 |
| S11 | Repeat recovery from S10 | 0 | 3/3, 19 | H3 identical |
| S12 | Fresh, stop between initial units | 3 | 1/1, 7 | Absent |
| S13 | Restart initial manifest from S12 | 0 | 2/2, 12 | H2 |
| S14 | Fresh, stop before first commit with zero budget | 3 | 0/0, 0 | Absent |
| S15 | Fresh, permanent preflight failure first unit | 1 | 0/0, 0 | Absent |
| S16 | Fresh, transient retry exhaustion first unit | 1 | 0/0, 0 | Absent |
| S17 | Recover-report on missing DB | 1 | DB absent | Absent |
| S18 | Recover-report on verified initialized empty DB | 0 | 0/0, 0 | H0 |
| S19 | Fresh, output flush failure after both commits and replace | 1 | 2/2, 12 | H2 published; verify independently, no reprocessing |
| S20 | Recover-report from S12 without finishing batch | 0 | 1/1, 7 | H1; remaining work still pending |

Use independent scenario workspaces except where a row explicitly builds on a preceding state. Never manually edit persistent rows to force expected results. Compare exact row sets and quantities, not merely counts (two different rows can have the same sum). Check schema and foreign keys using the documented read-only method after exclusive ownership is confirmed. Do not remove SQLite sidecars, reset the database or create compensating effects to hide a failed test. If commit/replace outcome is unknown, inspect actual state and escalate on inconsistency. A report-only recovery does not automatically complete pending input.

| Identity | Expected bytes | Expected SHA-256 (exact JSON including trailing LF) |
|---|---:|---|
| H0 | 72 | `bee075b198dd4451dd723f10b22999efb9d2b25700d9d2fb8b992c46bac1f2ed` |
| H1 | 110 | `7b68d6c215e64ef85d56ac0e5a707a336c1c8782b6bcb269f5334ba00faad89a` |
| H2 | 150 | `bfcdc61bd7e96fc7c042f8f57ed2582c6d04e91d95beaac1661b6d4717c6f010` |
| H3 | 189 | `41409d4fab4212bcce2de1756ba5933282ba6ca633d551a6864d65aeaeea17ab` |

These constants apply only to the project fixtures and renderer contract. The independent reviewer must recalculate actual bytes/digest and compare with the expected oracle. Hash equality alone does not prove DB consistency or publisher authenticity. Record actual results even when they differ.

### 4.2 Independent runbook rehearsal (mandatory)

The project specification's Section 11.3 governs the rehearsal. The learner prepares a new workspace using the reviewed `tools/prepare_recovery_demo.py` support script, with a known pre-effect replacement fault. The reviewer independently reconstructs the approved environment, runs the smoke test in a separate clean workspace, invokes the preparation script for a new target, checks the initial stale-report state, follows the documented recovery command, then repeats recovery and the intended extension manifest as specified. No author intervention to change state or conceal failure. The reviewer diagnoses a configuration failure and an execution failure from the runbook; uses exit/status, safe event evidence and read-only state; explains when to escalate. At minimum record:

- Operator identity or locally assigned reviewer ID, date, app revision, environment, authorization and workspace identifier.
- Exact commands, initial state, actual stderr/stdout and status, verified M/E keys and quantities, H2 → H3 comparison, unchanged business effect set on repeat.
- Preparation failure or unclear instruction, if any; author intervention, if any; stop reason and disposition; retest after remediation if documentation needed correction.

No independent operator available: do an author rehearsal for learning and label it as such, but A18-09 and formal completion remain blocked. A reviewer who helped implement the recovery procedure cannot be the independent operator for that procedure. Do not publish confidential identity information; use an attributable private record.

## 5. Cross-cutting competency verification

These are mandatory local assessment dimensions, not additional project acceptance IDs. Map concrete evidence to them even if already collected for a lesson or A18 gate. Record NOT RUN until evidence exists. The reviewer uses the full criterion, not only a keyword or a screenshot. This table also scopes the category-wide completion-gate requirements to M18.

| Dimension | Independent task and verification | Evidence of failure or gap |
|---|---|---|
| Conceptual understanding | Explain precedence, failure classes, process exit vs result, transaction and publication boundaries, safe retry, stop/restart, measurement limits and release gates; give a counterexample for each | Definitions memorized but cannot predict concrete state |
| Python programming and design | Implement typed settings, pure domain function, owned-resource adapters, explicit exception contracts and bounded controllers; explain each nontrivial branch | Hidden global state, assert as input validation, copied code cannot explain |
| Automated testing and contracts | Write independent expected values, unit/parameterized boundary tests, real SQLite/filesystem integration and actual CLI subprocess checks; isolate faults at narrow seams | Circular oracle, mocks replacing the behavior under test, missing negative path |
| Systematic debugging | Reproduce a seeded defect, reduce failing case, inspect actual state/traceback, isolate first divergence, make a minimal justified correction | Guessing changes, masking exception, editing expected output to match bug |
| Regression verification | Preserve a failing reproduction and test, correct implementation, rerun targeted and full suite, inspect diff, demonstrate negative control in disposable copy | Test weakened/deleted, only targeted green test, restored source not verified |
| Secure programming | Validate types/limits/paths, reject unauthorized sources, use fixed workspace filenames and safe diagnostics, prevent synthetic sentinel disclosure | Real secrets, arbitrary paths or unsafe cleanup; missing positive event makes absence test vacuous |
| Threat modelling | Identify assets, entry points, trust boundaries, attacker/fault assumptions, controls, verification IDs and residual risks | Claims protection against an adversarial shared directory or all crashes without evidence |
| Configuration and startup | Document deterministic source precedence, absence vs invalid/empty, validation before business I/O, safe failures and dependency ordering | Invalid input causes DB or output mutation; provenance leaks token |
| Logging and observability | Validate schema/severity, distinct run vs job IDs, independent count reconciliation, monotonic timings, bounded volume and safe stderr | Duplicate/misleading events, unbounded labels, raw exception leak, false success |
| Idempotency and recovery | Verify persistent key/payload, exact row sets, transaction rollback, stale derived report and restart; distinguish uncertainty from rollback | Duplicate effects, orphan marker, lost committed data, report wrong but status success |
| Resource management | Validate input and timing limits, close owned resources, no work admission after observed stop, bounded retries, safe temp cleanup, document hard timeout limits | Retry storm, leaked resource, indefinitely blocked harness, unsafe forced cleanup |
| Performance and reproducibility | Repeat equal-work comparisons, separate profiling, inspect variation, record environment and correctness; reproduce reviewed dependencies | Single fabricated sample, optimized code changes semantics, unpinned/unreviewed install |
| Release and operational readiness | Review exact artifact identity and compatibility, smoke/regression oracle, recovery/rollback trigger, independent runbook rehearsal | Equate hash or pip check with application correctness; destructive rollback |
| Independent problem solving and AI review | Implement a changed requirement and regression without AI; then review an optional suggestion independently, preserve holdouts and explain every change | Cannot defend code, unreviewed agent action, unsupported tool claims or fabricated evidence |

### 5.1 Boundaries of advanced assessment

The general generation prompt mentions advanced test architecture, coverage/mutation analysis, property-based testing, contract testing, compatibility testing, continuous integration and failure triage. M18 requires the following foundational application, not a duplicate of M20 or a silent omission of these concepts:

| Topic | M18 assessment requirement | Deferred specialization / optional evidence |
|---|---|---|
| Test architecture | Organize isolated unit tests, real persistence/file integration, subprocess end-to-end tests; explain where test doubles stop | Advanced fixture architecture, distributed systems and framework design (M20) |
| Coverage and mutation analysis | Demonstrate a controlled defect causing a relevant assertion to fail; restore and rerun; explain why line coverage and a single mutation are not mastery | Formal mutation score and coverage tooling/thresholds (M20); measured coverage may supplement but not replace behavior evidence |
| Property-based and invariant testing | State and test invariants across several independent bounded inputs, such as replay preserves key/effect set, markers/effects agree and report equals committed snapshot | Hypothesis strategies, shrinking and comprehensive property suites (M20) |
| Contract testing | Verify exact CLI statuses, report format, retry adapter and dependency behavior independently | Consumer-driven cross-service contracts (M20 and later) |
| Runtime compatibility | Clean approved CPython 3.13 environment, supported platform declaration, dependency contract regression, mark untested OS and interpreter combinations | Full runtime/version matrix and packaging compatibility (M20/M22/M24) |
| CI and failure triage | Define reproducible test commands, capture exit and collection counts; show a failed check prevents release and trace the failing stage | Full CI platform infrastructure, matrix execution and artifact pipelines (M20 and DevOps) |

Optional tools may strengthen evidence, but a missing mandatory tool or behavior is BLOCKED. A platform-specific mandatory lesson check must not be silently reclassified as optional. Use approved alternative evidence only with explicit reviewer/governance approval. Do not claim tests on unsupported platforms. The module does not require live deployment, remote systems, real credentials, advanced profiler tooling or paid infrastructure.

### 5.2 Threat/control verification checklist

Complete a learner-authored threat register before implementation and update it after testing. For each row specify the asset, entry point, assumption, control, exact test ID and observed result, plus residual risk and owner. The examples below are minimum topics, not an exhaustive attack model.

| Asset / failure mode | Control to demonstrate | Verification target |
|---|---|---|
| Committed receipts / duplicate or conflicting input | Stable identity and exact payload comparison; unique constraints; atomic marker/effect commit | Replay, conflict, failure after either insert, reopen state |
| Report / partial or stale file | Same-directory private staging, fsync and replace as required, independent snapshot and recovery | Known pre-replace error, post-publication uncertainty, stale H2 to H3 |
| Workspace / path redirection or destructive cleanup | Fixed names, private owned directory, reject prohibited symlinks, no arbitrary paths, identify owned temp | Negative tests in disposable fixtures; no touching real unrelated files |
| Configuration / unauthorized source or malformed values | Explicit precedence, allowlisted keys, bounded reads, typed checks | Unknown/empty/Boolean/out-of-range input and absence of business I/O |
| Diagnostic data / injection or secret leak | Fixed event identifiers, bounded structured fields, sanitize messages, omit raw settings | Synthetic sentinel and control characters, valid event presence, parse every emitted line |
| Availability / oversized input or retries | Input and report bounds, deadline and attempts, stop admission, resource cleanup | Limit boundaries, fake-clock exhaustion, cooperative stop, timeout harness |
| Release / compromised or incompatible dependency | Approved source, exact lock/hash, clean installation and contract tests | Lock diff, artifact verification, negative-control incompatible candidate, rollback reconstruction |
| Evidence / false PASS | Independent oracle, protected holdouts, attributable raw evidence, separate expected/actual | Reviewer rerun, diff inspection, no silent skips or changed assertions |

Residual risk examples: trusted directory assumption does not eliminate time-of-check/time-of-use race under a hostile writer; atomic visibility does not guarantee power-loss durability; timeouts are cooperative; no guarantee of arbitrary external effect idempotency; known-vulnerability tools cannot detect all malicious or unknown package behavior. Do not represent a narrow synthetic sentinel test as comprehensive secret protection.

## 6. Independent assessment protocol (no full solution)

The existing project is required. In addition, the reviewer supplies an unseen bounded variation so that reproducing the project from a guide is insufficient. The following is a task design, not a solved implementation; the reviewer chooses concrete values and independent holdouts before assessment. Keep it within local synthetic data and the stated application scope. Do not mutate the original project contract for acceptance: create a separately named branch or disposable copy, preserve the accepted baseline, and record the variant contract and changed evidence. Do not require production access.

| Task | Required independent work | Reviewer observation |
|---|---|---|
| T1 — Written reasoning | Draw startup and recovery boundaries, predict state for selected S scenarios before execution, explain why a failed export can follow committed business effects | Own written predictions and justification; correct misconception with own counterexample |
| T2 — Changed requirement | Implement a reviewer-selected new synthetic batch transformation with a local persistence boundary and changed pure validation or report rule; retain stable identity, original committed data and bounded resources | Before/after contract, chosen data structure and transaction boundary, independent expected outputs and new tests; no hidden changes to baseline |
| T3 — Seeded defect | Reviewer introduces one bounded defect in disposable source (e.g. lost status, premature checkpoint, retry after permanent error, wrong report total); learner reproduces and isolates it | Red reproduction, first divergent state, root-cause hypothesis, minimal correction, targeted and full regression output |
| T4 — Fault and recovery | Inject one specified failure at a safe boundary and one unseen negative input; use independent state inspection; recover with same key or report-only command when justified | Correct no-duplicate/no-loss behavior within model, actual status, verified report, safe escalation if uncertain |
| T5 — Independent operator and defence | Explain all changed code and tests, show reviewer holdouts, discuss limitations; independent operator completes A18-09 | Attributable review evidence, unassisted explanation of alternatives and failed tests |

Example transfer prompt (for practice only, not the unseen final holdout): adapt a local synthetic batch to maintain a different derived grouping in its report without changing committed receipt identities. State the new report schema, collision and ordering rules, and output size bound. Predict initial/replay/conflict and export-failure/recovery outcomes, independently generate expected values, implement and test. Explain how you know no effect is repeated. Do not use the example itself as the reviewer's unseen input.

Reviewer instructions: keep holdout fixtures and expectations separate from learner-editable test files. Select at least one unseen boundary and one controlled failure; record their expected state before execution. Verify original acceptance evidence on the baseline revision, and regression plus changed behavior on the variant revision. Do not silently accept an arbitrary exception as the expected failure: verify type/reason, exit and state. Record both attempts if an assessment is repeated. Return enough diagnostic information for learning while preserving the integrity of any future unseen variant.

For each written answer, explain what the mechanism does, why it matters, when it fails and how to verify it. During oral defence, independently trace the actual implementation rather than naming abstract patterns. If you need to consult notes during the defence, record the permitted resource and whether the explanation remained independent. Practice questions are preparation, not a substitute for this assessment.

### 6.1 AI-assisted verification (after the independent attempt)

Preserve the initial source, tests and reasoning. If you use AI subsequently, record the purpose, files shared, permissions and proposed diff without sensitive data. Review each changed line, including test deletions, changed expected values, broader catches, newly mocked interfaces, added dependencies and shell commands. Reject invented packages, unauthorized writes, credential requests and claims of tests run without actual evidence. Run the independent oracle and holdouts unchanged, and re-execute full regression from the final revision. An AI-generated explanation is not your defence. If AI use occurred during an independent assessed phase, mark that attempt invalid and repeat the relevant task under the agreed conditions; do not falsify the record. Report verified outcomes and unverified claims separately.

## 7. Reproducibility, evidence packet and reviewer procedure

Use the actual approved shared templates when available: `completion-evidence-template.md`, `test-plan-and-edge-case-template.md`, `code-review-checklist.md`, `security-and-data-handling-checklist.md`, `architecture-decision-record-template.md`, `project-readme-template.md`, `coding-exercise-template.md` and `lesson-template.md`. Do not invent their contents. Pending access, the following provisional record structure is sufficient for organizing candidate evidence but cannot establish template compliance. The files are learner-owned submission artifacts, not new entries in the original curriculum tree.

| Evidence component | Minimum required content |
|---|---|
| Identity | Attempt ID, learner, reviewer, date/time, original project revision and variant revision, artifact/fixture hashes and paths, environment and approval references |
| Environment | Python executable and patch, OS/architecture/shell, SQLite runtime, pytest/pip and relevant tools, reviewed lockfile digest, authorized install procedure, unsupported platforms |
| Lesson records | Twelve mastery records with original criterion IDs, independent work, test results, negative controls and remaining gaps |
| Requirements and tests | Traceability from requirement to test ID, oracle, fixtures, initial state, actual commands, assertions, exact observed outcome, disposition |
| Runtime evidence | Separate actual stdout/stderr and exit, independent DB row identities/counts, report bytes/digest, safe logs and counters, retry timeline, cleanup |
| Debugging and defence | Original failing reproduction, expected failure reason, patch, full regression, reviewer holdouts, own explanation and AI-use record |
| Security | Threat/control/test/residual-risk register, authorization, synthetic data policy, test evidence, audit and scanner status, no raw secrets |
| Operational and release | App README, runbook, architecture decision, test plan, lock review, raw benchmark samples, release checklist, rollback trigger, recovery reviewer transcript |
| Decision | Per-gate status, actual score if applicable, blocking conditions, remediation owner and due review point, reviewer rationale and next action |

Example environment and test commands (run only inside your approved learner environment; record actual results, not the text of this code block as evidence):

```bash
python --version
python -c "import sys, platform, sqlite3; print(sys.executable); print(platform.platform()); print(sqlite3.sqlite_version)"
python -m pip --version
python -m pip check
python -m pytest --version
python -m pytest --collect-only -q
python -m pytest -q -ra
```

Capture command status immediately and record collected, passed, failed, errors, skipped, xfailed, xpassed, deselected/not-run and interrupted outcomes as applicable. Record both collection and execution configurations; counts may differ with selection or setup failure. A mandatory behavior cannot be credited via a skipped, expected-failure, deselected or uncollected test. No tests collected is not PASS. A nonzero test runner status needs explanation even if some tests passed. Do not compare pytest exit codes directly with the project's 0/1/2/3 contract. Do not invent a universal test-count minimum; requirements and independent oracles determine sufficiency. Reproduce representative tests on the exact final revision in a freshly created approved environment; actual installation and `pip check` are necessary but not sufficient. Preserve the tool versions and raw results. Record unexecuted checks and why.

### 7.1 Fillable evidence record (repeat per requirement)

| Field | Learner/reviewer entry |
|---|---|
| Attempt / requirement / test ID | Pending |
| Source revision and fixture identity | Pending |
| Environment and actual command | Pending |
| Initial state and independent expected result | Pending — establish before execution |
| Actual status / output / state | NOT RUN |
| Actual test count / errors / skips | NOT RUN |
| Evidence path / digest / reviewer | Pending |
| Residual risks and unsupported behavior | Pending |
| Disposition and remediation | NOT RUN |

Do not put actual environment values, credentials, full personal paths or raw private logs in a public evidence packet. Retain sanitized records that still allow reproduction of synthetic behavior; store original evidence securely if required by reviewer. Use digests only on approved artifacts. Record every meaningful source/fixture/lock change after test execution; stale evidence must be revalidated. Preserve previous attempts rather than rewriting history.

### 7.2 Reviewer quality checks

1. Match all lesson and project requirements to evidence for the assessed revision. Verify configuration and input identities before reading expected outcomes.
2. Independently inspect the row sets and report bytes for representative replay, rollback and recovery. Run at least the project-required scenarios plus the agreed holdouts; inspect raw evidence for the others. Verify logs against actual results, not against other derived logs alone.
3. Inspect the source/test diff, protected assertions, fault injection scope, exception handling and cleanup. Check that negative controls fail for the intended reason, not import/setup error. Check that restoring code does not change the oracle.
4. Inspect permission/safety scope, actual dependency verification and known limitations. Do not upgrade a residual risk to a guarantee on the strength of a unit test or scanner output.
5. Conduct independent defence and operator rehearsal; check that instructions reproduce the result without author intervention. Record any manual correction and repeat after revision.
6. Apply the rubric and decision policy only to verified evidence. Explicitly state what was not independently rerun, what is pending, and why. Sign or attribute the final disposition and retain the revision identity.

## 8. Provisional scoring and completion decision

The category roadmap proposes 25 correctness/test reasoning, 20 debugging/root cause, 20 defensive security, 20 reliability/recovery and 15 evidence/independent explanation, with suggested threshold 80/100 plus all critical gates. This document applies that same distribution. Subcriteria below are proposed scoring aids; they do not establish an official stage rule. Award marks for verified competencies, not number of files read, copied test counts, or total time spent. For each subcriterion, full points require independent correct behavior, verified evidence and explanation; partial points require explicitly demonstrated portions; zero means no demonstrated credit. Record the basis for every score. Do not calculate a final score from incomplete evidence as though the missing checks passed.

| Area | Subcriterion | Max | Actual |
|---|---|---:|---|
| Correctness and test reasoning | Configuration, CLI and domain contract | 8 | — |
| Correctness and test reasoning | Independent oracle, positive/negative/boundary tests and real integration | 10 | — |
| Correctness and test reasoning | Correct unseen variant and regression | 7 | — |
| Debugging and root cause | Reproduction and first divergent state | 7 | — |
| Debugging and root cause | Root cause, minimal patch and explanation | 7 | — |
| Debugging and root cause | Red/green negative control and full regression | 6 | — |
| Defensive security | Threat model and testable controls | 7 | — |
| Defensive security | Safe inputs/workspace/resource limits and diagnostic protection | 8 | — |
| Defensive security | Supply-chain review and residual-risk reasoning | 5 | — |
| Reliability and recovery | Transactional replay, conflict and rollback | 8 | — |
| Reliability and recovery | Safe publication and restart, independent operator | 7 | — |
| Reliability and recovery | Bounded retry and cooperative shutdown | 5 | — |
| Evidence and independent explanation | Reproducible environment, measurement and release records | 5 | — |
| Evidence and independent explanation | Complete traceability and honest evidence review | 5 | — |
| Evidence and independent explanation | Independent defence and AI-review discipline | 5 | — |
| Total | | 100 | NOT ASSESSED |

### 8.1 Mandatory non-compensatory requirements

Every original lesson mastery criterion; all nine A18 gates; the required independent transfer/debugging/defence; safe authorized execution; correct critical behavior, no synthetic sentinel leakage on required surfaces, no unbounded retry or unauthorized action, no falsified evidence; a reviewed reproducible evidence packet; applicable governance requirements and approved mandatory tools. No numerical score can compensate for a missing mandatory gate, wrong persisted effect, unsafe practice or evidence-integrity issue. A valid local 80/100 result is not formal module completion until all required policy/approval conditions are satisfied.

| Status | Meaning and required action |
|---|---|
| NOT RUN | No attempt/observation for this criterion. Execute it; does not count as passed. |
| BLOCKED | Required tool, reviewer, governance, artifact, environment or evidence missing; or unsafe to execute. Resolve blocker before verification. |
| NEEDS REWORK | Executed behavior, independent reasoning, documentation, evidence integrity or assessed score fails requirement. Record defect and remediation; rerun. |
| PASS | All applicable required checks actually executed and verified, sufficient score, no unresolved critical failure, approved reviewer/governance disposition on exact revision. |

For individual criteria use these statuses rather than fabricated PASS. For overall candidate review: if an observed critical or other mandatory failure exists, record NEEDS REWORK and separately list all blockers; if no known failure but mandatory prerequisites/evidence/review missing, record BLOCKED (or NOT RUN for a wholly unstarted learner attempt, with blockers separately recorded). If all learning evidence meets this proposed gate but governing approval remains unavailable, record "local evidence satisfied; formal completion BLOCKED". Only after approved governance and actual review can PASS be issued. If rubric below 80 with all mandatory behaviors met, record NEEDS REWORK under proposed policy and improve the identified subcriteria. Do not use optional N/A to waive mandatory checks. Optional scope exclusions must include rationale and reviewer acknowledgement.

Illustrative decision cases (not learner results): 85/100 with all mandatory evidence but unavailable governing template → formal BLOCKED; 95/100 with duplicate committed effect → NEEDS REWORK; 90/100 and reviewer unavailable → BLOCKED (A18-09); 79/100 with all other requirements satisfied → NEEDS REWORK under proposed threshold; 80/100 with every approved mandatory condition and review satisfied → eligible PASS under this proposed rubric, subject to actual governance. 80 is inclusive; no rounding up or arbitrary denominator change. No score assigned to this learner today.

## 9. Targeted remediation and reassessment

Use observed evidence to classify the first failing requirement. Keep the original failure trace and correct the root cause, not the symptom. Reassess at the relevant layer first, then rerun dependent integration and full regression. Changes to configuration, dependency graph, persistence schema, report contract or safety boundary require reviewing all affected previous evidence. Never reset a used database to hide an invariant violation. Use clean synthetic workspaces for reproducible scenarios. If a reviewer must repeat the independent defence, use a fresh variant/holdout where possible, with independent expectations fixed before execution.

| Gap | Return to | Required reassessment |
|---|---|---|
| Wrong configuration precedence, invalid startup mutation or lost status | 01, 03, 12; M06 | Rebuild settings contract, test negative last input and no business I/O, actual 0/1/2 status |
| Unsafe diagnostic, missing positive event or incorrect count | 02, 10; M17 | Parse all required events, check sentinel with positive events, reconcile to exact DB state |
| Duplicate receipt, wrong conflict policy, orphan marker/effect | 04; M14 SQLite | Reproduce with independent row oracle, inject both insert-boundary faults, reopen and replay |
| Partial report, unsafe staging or stale report falsely treated as current | 05, 11 | Verify old bytes and cleanup for known pre-effect failure, inspect state, recover report without adding effect |
| Unbounded wait or incorrect retry/cancellation | 09, 11 | Fake-clock attempt/delay/deadline trace, permanent no-retry, stop/restart, cleanup and limitation |
| Misleading performance claim or unsupported optimization | 06; M09 | Equivalent inputs/outputs, independent oracle, raw repeated samples, separate profile, decision with variance |
| Unsafe dependency change or unusable release | 07, 08; M08/M17 | Reviewed lock diff, clean environment, contract failure detection, known-good reconstruction and verified smoke |
| Runbook unclear or independent reviewer unable to recover | 08, project Section 11 | Revise commands, preconditions, exact expected outputs and escalation; independent rerun in fresh workspace |
| Weak test, circular oracle, skipped required case, evidence inconsistency | M09 and associated lesson | Protect independent expected values, reproduce and rerun meaningful negative control; verify raw results on final revision |
| Cannot solve variant or explain AI-assisted code | Relevant lesson, M16 and M09 | Unassisted bounded change, own test/diagnosis, unchanged holdouts, verbal defence |
| Missing approved tool, template or operator | Shared governance / project setup | Obtain approved resource or explicit authorized equivalent; rerun affected checks; keep BLOCKED until resolved |

Reassessment record: original attempt ID and status; observed gap; lesson and exact criterion; correction revision; retest command and actual outcomes; affected regression/holdouts; reviewer, unresolved limits and new disposition. Preserve rejected attempts. Timebox the next review session if needed, but do not progress on schedule alone. Falsified evidence or unauthorized exercise requires explicit review of affected evidence and a fresh safe attempt; do not simply award partial credit.

## 10. Completion record and progression

Fill only after evidence has been collected. This initial blank record is not a certificate.

| Decision field | Initial state |
|---|---|
| Learner / reviewer / assessed date | Pending |
| Assessed source revision / variant / environment / lock | Pending |
| Entry readiness | NOT RUN |
| Lesson mastery | 0 of 12 verified in this assessment record |
| Project acceptance | 0 of 9 verified in this assessment record |
| Independent transfer, debugging and defence | NOT RUN |
| Safety, reproducibility and evidence review | NOT RUN |
| Provisional score | NOT ASSESSED / 100 |
| Governance/template verification | BLOCKED pending actual approved documents |
| Independent reviewer disposition | Pending |
| Learner completion status | NOT RUN; formal approval unavailable |
| Module document freeze | Separate curriculum QA decision, not learner completion |
| Approved progression | Pending |
| Unresolved limitations and remediation | Enter actual findings |

Complete the practice-question file when available; revisit incorrect answers, implement an unseen requirement and defend the result. The module roadmap is a sequencing aid; it does not award mastery. When all requirements are verified and reviewed under applicable governance, proceed to the next approved learning step according to the stage roadmap. M19 uses resource ownership and cooperative cancellation foundations; M20 deepens test architecture; M21 deepens performance; M22 deepens packaging and distribution; M24 addresses compatibility. These are scope relationships, not permission to bypass prerequisite or stage requirements. Do not infer completion of C05, the stage, or enterprise readiness from passing a local module gate. Maintain an honest progress tracker distinguishing document generation, document freeze, learner mastery, project acceptance and progression approval.
