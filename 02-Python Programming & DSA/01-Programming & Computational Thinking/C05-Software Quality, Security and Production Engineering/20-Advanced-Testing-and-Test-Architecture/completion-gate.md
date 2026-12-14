# Module 20 — Completion Gate: Advanced Testing and Test Architecture

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Scheduled position:** 68/69 (category), 16/17 (module)  
**Document role:** Evidence-based competency assessment and progression decision

## 1. Purpose and scope

This gate assesses whether you can independently design, implement, challenge and defend a maintainable automated test system for a small Python application. It is not a reading checklist. The result must establish what behavior was verified, which risks remain, which environments actually ran and why the evidence is trustworthy.

Start at the [module README](README.md). Use the [project brief](Projects/01-regression-property-and-failure-test-suite.md) as the authority for the application contract and the ten project acceptance IDs. The [project README](Projects/README.md) guides implementation. The [practice questions](practice-questions.md) are a separately scheduled companion; use them when supplied for retrieval practice, not as a substitute for this assessment.

### 1.1 Learning objectives

By the end of the assessment you must be able to:

- Translate independent behavioral requirements into normal, boundary, invalid, state-transition and failure tests at appropriate interfaces; distinguish example, property, contract, integration and process-level verification.
- Explain coverage opportunities and limitations, evaluate selected mutants and interpret survivors, design independent oracles and prevent misleading green results.
- Organize pytest fixtures, discovery, hooks and reports without hidden state or missing required checks; review deterministic fixtures and golden updates.
- Reproduce flaky behavior, control time and randomness, test CLI processes and demonstrate bounded synchronized worker behavior and cleanup.
- Explore a local parser safely with bounded generated inputs, retain real counterexamples, use actual Hypothesis execution and shared contracts against memory and SQLite implementations.
- Verify runtime matrices, security and operational checks, report integrity and local CI red/green behavior; classify, reproduce and repair failures systematically.
- Independently implement an unseen change, explain code and assertions without AI, record residual risk and submit reproducible evidence.

The module applies prior skills from M09 (testing/debugging), M17 (secure coding), M18 (production habits) and the necessary M19 concurrency knowledge. It does not certify all security controls, all schedules, specialist native fuzzing, model quality or readiness for every production environment.

### 1.2 Entry requirements

Complete the original study order `01 → 02 → 03 → 04 → 05 → 06 → 07 → 09 → 10 → 11 → 08 → 12`, including each lesson's own mastery requirements. Verify the prerequisites in the module README: M07 CLI/JSON, M08 packaging/environments/Git, M09, M14 time/randomness, M15 parsing, M17, M18, M19 concurrency, M11/16 contract-related knowledge, C01 invariants, and applicable M23 review/M24 compatibility previews. If a concurrency prerequisite has not yet been studied, complete the necessary bridge and M19 material before the corresponding project assessment. Do not mark it passed on the strength of the ordering in the curriculum.

The project milestones P0–P8 must have actual evidence. Check previous C05 module gates through the applicable stage process; a pass here does not override them. The approved shared standards, particularly `../../00-Shared_Standards_and_Templates/completion-evidence-template.md`, `test-plan-and-edge-case-template.md`, `architecture-decision-record-template.md`, `code-review-checklist.md` and `security-and-data-handling-checklist.md` in that shared directory, take precedence when available. The recording forms below are proposed module-specific supplements, not replacements for those templates.

## 2. Assessment conditions and status policy

### 2.1 Conditions

Use an owned, disposable local repository and synthetic data. Work as a nonprivileged user, without live services or production credentials. Record source revision, dirty diff if applicable, reviewed dependency set, actual interpreter, platform, tool versions, commands, environment identities and run IDs. Retain the first failed result and subsequent attempts separately. Never rerun until green and discard the failure.

Assessment has four parts: (A) closed-note conceptual reasoning, (B) actual lesson demonstrations and integrated project implementation, (C) unseen independent implementation and defence, (D) evidence and safety review. Proposed module-specific timeboxes: 60–90 minutes for A, 90–120 minutes for the holdout in C, and 30–45 minutes for defence. These are planning aids, not automatic pass/fail thresholds; implementation and remediation take as long as required. Accessibility adjustments or additional time do not reduce the required evidence. B is completed throughout the lessons and capstone, not in one short exam. D requires an independent reviewer. An unavailable reviewer blocks final acceptance; self-review is valuable but not equivalent.

For A and C, no AI, copied solutions, external answers, generated test cases or hints. In C the reviewer supplies a precise changed requirement and keeps the unseen tests and expected values outside the learner's and coding agent's context. Allow only agreed language/API reference material during C, not solution searches; log any clarification. For guided learning and ordinary project work outside these closed assessments, AI assistance is permitted only under §8. The learner must author or independently verify all required assertions and be able to reproduce evidence. A reviewer may ask for a fresh variation if authorship or understanding is uncertain.

### 2.2 Status vocabulary

| Status | Meaning | Required response |
|---|---|---|
| NOT RUN | No actual attempt/evidence yet | Schedule the assessment; never count as success. |
| BLOCKED | Required tool, environment, prerequisite, authorization, independent review or evidence unavailable | Identify owner, dependency and next action; retain partial work. |
| NEEDS REWORK | Attempted requirement failed, reasoning is incorrect, evidence is inconsistent, or an unsafe/integrity violation occurred | Stop unsafe activity; investigate, correct and reassess. |
| PASS | Actual applicable checks meet requirements, evidence and independent review accepted | Record scope, revision, reviewer and residual limitations. |
| N/A | Only an explicitly optional or genuinely out-of-scope check, with reason and reviewer agreement | Record rationale; not a way to waive mandatory outcomes. |

No mandatory item may be marked N/A to avoid an installation, platform, deadline or learning gap. A previously passed check becomes stale if its relevant code, oracle, environment or gate changes; reassess affected checks. Keep a prior pass as historical evidence, not a current pass. Mark the current assessment NOT RUN or NEEDS REWORK according to the new evidence.

**Decision policy (non-compensatory):** an unresolved failed mandatory check or safety/integrity violation gives NEEDS REWORK; otherwise an unresolved blocker gives BLOCKED; otherwise any unattempted mandatory check gives NOT RUN; otherwise PASS only if every mandatory prerequisite, lesson check, integrated practical, safety and challenge check, project acceptance ID, independent assessment and evidence review is passed. Retain all individual statuses, including blockers when a failure also exists. Optional extensions never compensate for mandatory failures. Record category progression separately from authoring/freeze status.

## 3. Part A — theoretical and engineering reasoning

Use the questions below as competency prompts, not an answer key. For each, draw or trace the mechanism, use a small counterexample or independent calculation, identify the applicable boundary, and say what evidence would change your conclusion. A reviewer assesses each answer on a proposed 0–2 scale: 0 incorrect/no answer; 1 partly correct with missing mechanism, evidence or limitation; 2 correct mechanism, example and relevant limitation. Initial readiness for practical assessment: at least 32/40 and every starred question at 2 after correction. Before final PASS, correct every remaining misconception and independently demonstrate the associated practical skill. This score is a module assessment aid, not a universal standard or a replacement for lesson-specific thresholds. No averaging away a failed practical gate.

| ID | Independent prompt | Reviewer looks for |
|---|---|---|
| T01 | Design a test plan for a new input rule; distinguish unit, integration, contract and CLI tests. | Requirements, oracle independence, boundaries, exception behavior. |
| T02* | Given 17/20 executed statements and 6/10 branch opportunities, calculate three coverage fractions and explain an untested boundary. | Correct denominators, no average of percentages, limitations. |
| T03* | A campaign reports 4 killed, 2 surviving non-equivalent, 1 equivalent, 1 invalid and 1 timeout. Define a scoring convention and account for every item. | Distinct classes and justified denominator, unresolved timeout retained. |
| T04 | Trace a nested pytest fixture dependency and collection-to-teardown lifecycle. | Scope vs visibility, setup failure and cleanup, collection distinct from run. |
| T05* | One required test is omitted; pytest exits 0. How can evidence catch this? | Independent inventory, outcomes, review limits, plugin trust. |
| T06 | A golden file changes after a new requirement. Explain how to decide whether to update it. | Independent oracle, semantic vs byte comparison, reviewed diff. |
| T07 | A test fails only after another runs; describe minimal reproduction and repair. | State pollution, both orders, isolation, repeat evidence, no retry masking. |
| T08* | A process prints valid JSON but exits incorrectly and leaves a child running. Design checks and bounded cleanup. | Streams, actual process status, timeout/reaping, descendant limitation. |
| T09 | Explain wall and monotonic clock uses; trace a retry with a late completion. | Clock domains, deadline equality, late result and commit uncertainty. |
| T10 | Explain what a fixed seed does and does not reproduce. | Local RNG, version/settings/order, scheduler not controlled, no crypto substitution. |
| T11* | Two workers both reserve the last slot; construct a state invariant and a bounded coordinated test. | Whole transition, synchronization, exception propagation, no general proof. |
| T12* | Design a safe local fuzz campaign; classify malformed rejection versus a finding. | Synthetic authorized target, semantic oracle, iteration/time/memory bounds. |
| T13 | Distinguish example-based, finite-domain, randomized, property and coverage-guided testing. | Appropriate tools, input strategy and no exhaustive claim. |
| T14* | Explain why an idempotent all-zero function or paired faulty codec can pass a weak property. | Independent preservation/specification oracle, generated failure and replay. |
| T15 | Explain why a fake satisfying an interface may fail behavioral compatibility. | Shared contract, real adapter/persistence, exception and state requirements. |
| T16* | Two required runtime rows are missing. Explain environment identity and how to report completion. | Actual runs, separate blocked rows, no cross-version inference. |
| T17* | A coverage/CI gate is green after assertions are weakened. How do you investigate? | Negative controls, requirement review, independent test inventory and evidence. |
| T18* | Draw trust boundaries for the capstone and identify a verification control per boundary. | Untrusted inputs, paths, SQL, subprocess, dependencies, evidence, safe scope. |
| T19* | Distinguish pre-commit transient, permanent and ambiguous post-commit failure. | Idempotency, retry safety, state reconciliation and safe logs. |
| T20* | An agent proposes a new dependency, deleted test and regenerated golden. How do you verify the change? | Provenance, permissions, independent oracle and diff, no fabricated evidence. |

Record the original score, corrections and reassessment score separately. Written answers alone do not satisfy the corresponding lesson or project checks. Use the companion practice questions for additional learning gaps after the independent attempt.

## 4. Part B1 — mandatory lesson-level competency register

Each row below is a module checkpoint, not a substitute for the full linked lesson's own exercises, assessment and mastery checklist. Record every original local gate ID (or title where no ID is assigned), evidence link and decision in the lesson record in §9. A row is PASS only when all applicable mandatory checks in the corresponding lesson are accepted, including independent exercises or a reviewer-approved equivalent where that lesson allows one. Do not replace a lesson-specific assessment target with the module theory score. Where an earlier lesson requires actual tool execution, a missing tool remains BLOCKED for that mastery component.

| ID / lesson | Observable independent demonstration | Evidence and key failure condition |
|---|---|---|
| L01 — [Coverage](SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md) | Calculate statement, branch-only and combined percentages; reproduce baseline/improved reports; detect a boundary defect despite high coverage; demonstrate red/green gate. | CV01–CV08, actual reports and exit status, justified exclusions, independent exercises. High coverage with weak assertions fails. |
| L02 — [Mutation testing](SC01-Coverage-Mutation-and-Test-Effectiveness/02-mutation-testing.md) | Choose boundary, validation and duplicate-effect mutations; run baseline, one change at a time, classify survivors/invalid/timeouts, restore; configure/run lesson mutmut exercise. | Lesson §16 checklist, actual mutants/diffs/test failures and score convention. Manual work can satisfy project mutation path, not unexecuted mutmut-specific mastery. |
| L03 — [Pytest architecture](SC02-Pytest-Architecture-Snapshots-and-Isolation/03-pytest-plugins-hooks-and-conftest-architecture.md) | Build fixture graph, nested visibility and cleanup; register marker, narrow reporting extension, audit exact collection and rejected skip/omission. | Lesson §16 mastery, actual lifecycle traces, strict configuration and red guard. No hidden autouse dependency or broad failure-suppressing hook. |
| L04 — [Golden-file testing](SC02-Pytest-Architecture-Snapshots-and-Isolation/04-snapshot-and-golden-file-testing.md) | Establish expected file independently, compare semantic and exact representation where required, show wrong amount/order/metadata and a new field regression; review intended update separately. | G04-01–07 and independent exercises, original/proposed diff, approval and restored normal mode. Blind snapshot updates fail. |
| L05 — [Flaky tests](SC02-Pytest-Architecture-Snapshots-and-Isolation/05-flaky-tests-and-test-isolation.md) | Reproduce write/read order dependency, fix ownership and scope, verify both orders, record failure fractions, cleanup and worker failure. | G05-01–08, A05 experiment records, unchanged assertions, repeated attempt denominator; quarantine cannot mask a required failure. |
| L06 — [CLI and subprocess](SC03-CLI-Time-Randomness-and-Concurrency-Testing/06-testing-cli-and-subprocess-programs.md) | Compare main/function test with actual process, verify valid/invalid args, stdin/out/err, status, side effects, environment/cwd, timeout and cleanup; run lesson installed-wheel smoke. | Lesson §16 gates, real process output and wheel/import origin, controlled failure and restoration. Direct calls alone fail. |
| L07 — [Time, randomness and concurrency](SC03-CLI-Time-Randomness-and-Concurrency-Testing/07-testing-time-randomness-and-concurrency.md) | Fake wall/monotonic time, exact retry trace, seed replay and global-state isolation, reproduce race and conservation invariant; bounded thread/task cleanup and propagated errors. | G1–G8, M19 prerequisite, negative controls including cleanup; checked waits, independent watchdog, no arbitrary sleep synchronization. |
| L09 — [Fuzzing](SC04-Fuzzing-Properties-and-Contract-Testing/09-fuzzing-basics.md) | Execute random, structured and mutation-based local cases, bounded worker, distinguish expected rejection from incorrect behavior; reproduce/minimize finding and add regression. | G1–G8, corpus and exact bytes, resource readback, bounded failure replay and red/green. No live target, broad exception suppression or fake crash. |
| L10 — [Hypothesis and invariants](SC04-Fuzzing-Properties-and-Contract-Testing/10-property-based-testing-with-hypothesis-and-invariants.md) | Independently justify properties and preconditions, actual strategies/composite strategy, generated failure, reported example/shrink observation, explicit replay and regression. | G1–G8, actual generated suite and settings, not finite-domain fallback; no invented shrink or tautological oracle. |
| L11 — [Contracts and fixtures](SC04-Fuzzing-Properties-and-Contract-Testing/11-contract-tests-and-deterministic-fixture-data.md) | Run shared behavioral suite on memory and SQLite; independent provider/consumer checks, deterministic fixture metadata, detect broken fake and coupled format defects. | G1–G8, per-adapter inventory, persistence and cleanup, failure/restore evidence; protocol shape alone fails. |
| L08 — [tox and Nox](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/08-test-matrices-with-tox-and-nox.md) | Configure, inspect and actually run both lesson orchestrators, required rows and missing-runtime behavior, reuse/recreation, identity and aggregate audit. | G1–G8 including G4 tox and G5 Nox; actual row evidence, failed/missing row rejection. Project requires one chosen orchestrator; module lesson mastery requires both. |
| L12 — [CI gates and triage](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/12-ci-quality-gates-test-reports-and-failure-triage.md) | Reproduce mandatory local gate pass/fail, coverage and skip rejection, false green from weak tests, audit reports and design reviewed permissions/security pipeline. | M1–M8, actual required checks, triage ticket, independent diff review and hosted status; required tool blockers recorded. |

Optional plugin awareness (Syrupy, FreezeGun) and optional native/coverage-guided fuzz infrastructure are not required substitutes for core manual labs. The project permits manual selected mutation; any unresolved tool-specific exercise still has its own status. If the brief and a lesson differ in scope, satisfy both rather than silently reducing either. If exact approved governance later conflicts, obtain a documented reviewer/owner decision before altering any requirement.

## 5. Part B2 — integrated practical competencies and project gate

The project is the Synthetic Reconciliation Ledger. The existing brief defines R01–R12 and P0–P8. Do not alter its behavioral requirements to make the assessment easier. Maintain a requirement-to-test plan; each critical requirement must have a positive case and a relevant negative or failure case, independent expected value/state and actual outcome. The following register integrates prior security and production skills rather than retesting all of M17/M18 theory.

### 5.1 Programming, correctness and operational verification

| ID | Required practical demonstration | Mapping and evidence |
|---|---|---|
| B01 | Implement canonical parser and bounded batch prevalidation; test normal, malformed, exact type (including bool rejection on public direct domain paths), lower/upper boundary and no effects on invalid batch. | R01/R02; explicit expected values, bytes, exception class and before/after state. |
| B02 | Implement idempotent insertion, matching duplicate no-op, conflict and 100-key capacity. Reopen real SQLite adapter; ensure partial-batch semantics and no processing after first failure. | R03/R04/R07; shared contract trace and durable state. Do not assert whole-batch atomicity. |
| B03 | Implement deterministic report with exact version/keys/types, integer cents, sorted records and final LF; test provider/consumer independently. | R05; independently reviewed golden and explicit field assertions, regression for wrong units/order. |
| B04 | Validate application startup/configuration before effects; verify invalid configuration, file and argument paths with correct diagnostic/status. Document effective interpreter/dependency policy, CLI/environment precedence for any supported setting; no secrets. | R08/R09, M18.03 bridge; invalid configuration and missing-file tests, stable output. No invented environment configuration requirement beyond actual design. |
| B05 | Test actual module process, stdout/stderr separation, exit 0/1/2, help exception, bounded input, working directory and environment; inspect filesystem/DB side effects. | R08; fixed argv, direct-child timeout and cleanup. Installed console command only if packaged; L06 still requires its installed-wheel lab. |
| B06 | Log sanitized event name, synthetic run ID, attempt, outcome and monotonic elapsed duration; verify success and failure events, no raw input, secrets or full environment. | R06/R09/R10, M18 logging; captured logs, correct stream separation, independent count/timing interpretation. |
| B07 | Reproduce pre-commit transient then success, exhaustion, conflict, deadline equality and late outcome. Verify exact two-attempt limit, fixed 100 ms backoff and 500 ms monotonic budget; reconcile ambiguous commit instead of blind retry. | R06/R07/R10; fake clock trace, call counts, state and exception oracle. Optional jitter does not change mandatory fixed policy. |
| B08 | Reproduce a controlled shared-state race and verify whole-transition synchronization in the owned memory wrapper; equal pair and conflicting pair outcomes, propagated worker errors and bounded cleanup. | R09/R11; M19 prerequisites, barrier/event coordination, direct process watchdog. No claim about concurrent SQLite or all schedules. |
| B09 | Bound input, iterations, wall time, CPU/memory and diagnostic artifacts; verify actual limits/readback and direct-child cleanup; demonstrate failure-path file/connection cleanup. | R01/R02/R09; safe local worker, no actual host exhaustion. Resource configuration alone is insufficient for untested cleanup claims. |
| B10 | Build independent property, fuzz and regression tests; keep first failing input, reduce/replay, correct minimally and rerun. | R01–R07/R10/R12; actual Hypothesis and local campaign, separate exact regression, known expected rejection distinguished from defect. |
| B11 | Maintain isolated fixture architecture, meaningful test levels and parametrized shared tests; run required collection, audit reports, compare branch and statement gaps and challenge selected mutants. | R01–R12; actual reports and restoration, negative controls and review. |
| B12 | Provision actual required matrix, identify tool/runtime/dependency failures, enforce local CI red/green, review static/security gates and artifact handling. | R12; row reports, local exit status, audit negative controls, actual required tool results or blocker. |

For B04 and B06 apply controls where the project has such a boundary; do not introduce new external services or a configuration framework. These assess application of existing skills. For B09 use the brief's budgets: record 24 bytes, batch 4096 bytes/100 records, ledger 100 keys, CLI direct child 5 s, fuzz worker 5 s wall/2 s CPU/128 MiB address space on supported Linux, no core dumps, at most 300 initial calls plus 60 minimization calls. Corpus evaluations count within 300; verify the arithmetic and actual invocation counts. Hypothesis target 80 examples per property and 200 ms diagnostic deadline with bounded strategies; those settings are not hard call-count or process-time guarantees. Use separately enforced whole-process watchdogs and approved recorded adjustments. Do not exceed authorized scope; stop if enforcement unavailable. The brief's diagnostic retention examples (64 KiB/file, 10 MiB/run) are working budgets, not universal thresholds.

### 5.2 Threat modelling and safe execution register

Before any negative experiment, review the asset, boundary, failure consequence, control and test oracle. Use only synthetic inputs and disposable copies. The following are mandatory review checkpoints (S01–S08), including actual safe local control tests where applicable.

| ID | Boundary and required control | Evidence / stop condition |
|---|---|---|
| S01 | Untrusted bytes: size before decode/parse, strict grammar, independently derived rejection. | Exact boundary/malformed tests and unchanged state; no excessive allocation. |
| S02 | Filesystem: private owned path, regular-file policy, bounded reads, no uncontrolled overwrite. | Temporary paths, negative fixture case, preservation/cleanup; no hostile shared-directory claim. |
| S03 | SQLite: parameterized statements, unique key, explicit transaction/rollback and connection ownership. | Actual adapter and reopened state; no real DB or unauthorized access. |
| S04 | Process and workers: fixed interpreter/argv, shell=False, controlled env, finite waits, no uncontrolled descendants. | Timeout/exit/cleanup trace; stop if worker cannot be contained. |
| S05 | Config/log/artifact: sanitized diagnostics, no secret or raw sensitive data, least privilege. | Inspect synthetic records and output, separate run IDs and retention. If actual secret found, stop, contain, revoke/rotate as applicable and follow incident process. |
| S06 | Dependencies/plugins: reviewed sources/pins, actual dependency consistency, controlled plugin registration. | Version/source records and relevant static/advisory scanner evidence; no disabling checks or TLS validation. A clean scan is not proof of safety. |
| S07 | CI trust boundary: reviewed workflow/actions, minimum permissions, no secrets to untrusted changes, scoped artifacts. | Review diff and local gate evidence, actual hosted status. No unsafe event/workflow execution. |
| S08 | Evidence and AI boundary: reviewed test/oracle changes, no arbitrary shell action, hidden holdout protected. | Independent test inventory, assistance record, reviewer acceptance; fabrication or assertion removal without justified requirement change fails. |

No authorization to fuzz a public endpoint, probe production, use real secrets, trigger host exhaustion or execute uncontrolled shell input is implied by this gate. Security scanner coverage is bounded by tool/configuration/version; investigate findings, record dispositions and do not suppress unresolved critical issues. HTTP, cryptography and broader security mechanisms are assessed in M17 where applicable; the offline capstone does not add them merely to satisfy this gate.

### 5.3 Original project acceptance IDs (all mandatory)

Use the brief §14 as normative detail. These IDs are deliberately unchanged. Mark each independently; the module B and S rows organize evidence and do not replace them.

| ID | Acceptance condition | Minimum reviewable evidence | Status |
|---|---|---|---|
| A20-01 | Every critical R01–R12 has positive and relevant negative tests with independent oracle | Reviewed test plan and actual executed cases/state | NOT RUN |
| A20-02 | Expected collection recorded, no unapproved skips or hidden omissions | Node IDs, JUnit, audit negative controls, exact exit status | NOT RUN |
| A20-03 | Statement and branch reports measured; gaps/exclusions justified and local guard met or reviewed policy revised | Baseline/final counts and source scope | NOT RUN |
| A20-04 | Selected meaningful mutants evaluated, detected or explained with reviewed survivors; restoration verified | Mutant table, actual failure, equivalence reasoning and restored run | NOT RUN |
| A20-05 | Actual Hypothesis and contract tests demonstrate failure detection; shared contract on fake and SQLite | Generated failure/replay, independent examples and real adapter results | NOT RUN |
| A20-06 | Golden baseline independently justified, changes explicitly reviewed | Fixture provenance, diff/approval or initial baseline review | NOT RUN |
| A20-07 | Retry/time/concurrency tests bounded, deterministic where possible, worker errors and cleanup verified | Clock/seed trace, worker results and watchdog | NOT RUN |
| A20-08 | All declared required runtime combinations actually executed and identities verified; blocked rows explicitly recorded | Actual chosen tox or Nox output, per-row reports, matrix summary | NOT RUN |
| A20-09 | Deliberate CI gate failure visible, local red/green evidence, hosted execution separately identified | Gate logs, report audit, hosted status | NOT RUN |
| A20-10 | No-AI unseen holdout passes with independent defence | Reviewer-selected change, learner code/test diff, reproduction and defence | NOT RUN |

All B01–B12 and S01–S08 checkpoints must have accepted evidence for the relevant application scope. There is no extra percentage-based project pass. An unresolved unsafe test, exposed secret, uncontrolled resource use or fabricated evidence blocks acceptance and requires corrective review. A tool unavailable for a required exercise is not a reason to lower the gate. Review changes to thresholds and evidence policy independently before rerunning, not after inspecting a failing result simply to obtain green.

## 6. Part B3 — evidence challenge and independent failure triage

The reviewer selects controlled negative experiments from the existing brief and lessons. Use the actual learner implementation and private disposable copies. Predict the failing requirement, test ID and observable outcome before running each experiment. A nonzero status caused by a syntax/setup error is not an attributable behavioral kill. Restore the original revision and rerun before the next experiment. Save both red and green logs, exact input, before/after diff and status. Do not weaken assertions or update a golden to hide a defect.

| Challenge | Required observation and reasoning | Related checks |
|---|---|---|
| C01 — Amount boundary and grammar | Rejecting 10,000 or accepting a noncanonical amount must cause the relevant independent assertion to fail. | L01/L02, B01, A20-01/04 |
| C02 — Duplicate/conflict behavior | An incorrect return value or overwritten existing record must be detected even if the final count looks plausible. | B02, L11, A20-01/05 |
| C03 — Report/fixture integrity | Wrong unit or record order fails independent expected output; a paired faulty codec can pass a round trip, so show another oracle rejects it. | L04/L10/L11, A20-05/06 |
| C04 — Retry and partial failure | A permanent conflict retried or a later item processed after failure must be detected by state/call assertions. | B07, A20-04/07 |
| C05 — Process/worker | Lost CLI exit status or missing cleanup fails actual process/coordination check; no uncontrolled subprocess or worker. | L06/L07, A20-07 |
| C06 — Isolation | Reproduce a test-order failure, preserve both orders, correct fixture ownership and retest both. | L03/L05, A20-02 |
| C07 — Generated failure | Actual Hypothesis-generated input reveals defect; preserve reported case, observed shrinking if any, replay and regression. Separately demonstrate bounded fuzz finding and reduction on toy target. | L09/L10, A20-05 |
| C08 — Gate integrity | Reject omitted, skipped or stale required report/row even if command returns 0; demonstrate real gate failure and restored success. Demonstrate a weak assertion false green and explain reviewer responsibility. | L12/L08, A20-02/08/09 |

Use the brief's six selected mutation families M1–M6; record all six, even if a survivor needs explanation. The above challenges can reuse the same evidence where it genuinely establishes both outcomes. Do not conflate input mutation with source mutation or count failures in test infrastructure as behavioral kills. If an experiment cannot run safely, record BLOCKED, not a fabricated failure. No automatic acceptance based on the number of detected mutants; review survivorship, equivalence, missing coverage and residual risk. The reviewer must establish that the claimed red assertion addresses the intended requirement.

### 6.1 Triage exercise (perform on an actual failure)

1. Preserve the first failing command, source revision, runtime identity, sanitized traceback, test ID, expected and actual results, seed/input and bounded logs. Record whether the process launched and completed.
2. Classify: setup/dependency, collection, application regression, invalid oracle/fixture, intermittent state/environment, timing/resource, infrastructure or report/gate. Do not mislabel an unavailable tool as a product failure.
3. Reproduce in a private fresh directory with the smallest meaningful case. Use breakpoints/tracebacks/inspected state as appropriate; compare the requirement to actual behavior. Document root cause, not just symptom.
4. Add or retain an independent regression assertion that fails against the faulty implementation. Make the smallest justified correction in the appropriate layer. Inspect source/test/config/fixture diffs. If the requirement genuinely changed, record approval before updating the oracle.
5. Rerun the focused test, full required collection and applicable runtime rows; preserve actual results. Verify no skipped/omitted tests, no unintended state changes, and cleanup after failure. Record residual risk and reviewer disposition.

For a transient flaky failure, repeated executions diagnose frequency and trigger conditions, not cure. Report failures/total attempts with denominator and run order. If quarantine is temporarily approved, record scope, owner, expiry, risk, repair and follow-up; a required unresolved check still blocks completion.

### 6.2 Runtime and report verification

For A20-08 the brief requires Linux x86-64 CPython 3.12 and 3.13 with the same reviewed dependency set, using either actual tox or Nox. A second dependency profile is optional unless explicitly declared required; if declared, execute all four combinations. L08 separately requires both tools' lesson rows and their own identity/negative checks. Do not merge those inventories or infer tool-specific execution from a manual environment. Cross-platform and free-threaded runs are optional stretch tests unless the reviewed support policy adds them.

For A20-03, the proposed project guard is 90% each of statement, branch-only and combined coverage, subject to the brief's independently reviewed policy adjustment; preserve evidence of actual counts, exclusions and critical assertions. Use executed opportunities divided by applicable total opportunities; combined uses total covered statements plus covered branch opportunities divided by their combined total, not an arithmetic average of percentages. Zero denominator is N/A for that metric with reason, not an invented percentage. For mutation evidence report the explicit denominator and every excluded or unresolved class. A coverage or mutation percentage is never a correctness probability.

A fresh workspace and versioned run directories prevent old results being mistaken for current ones. Use the actual project commands from the brief/README and the configuration from the relevant lessons, with the selected versions verified. The following are individual diagnostic commands, not a complete aggregate gate. Run from the reviewed project root, only after required packages/configuration exist, and save real statuses and output to unique evidence paths (use a different run directory for each red/green attempt):

```bash
python -VV
python -m pip check
python -m pytest --collect-only -q
```

Use the existing runner to execute tests and coverage in the reviewed source scope and preserve process status, JUnit XML and coverage JSON even for red attempts. Verify exact required IDs and result classes, actual runtime identities, thresholds and security dispositions. A report's existence, hash or internally consistent numbers cannot establish authenticity if the runner is compromised. Independently review code/test/configuration changes. If hosted CI is not authorized/available, use the brief's reviewed local-equivalent policy for A20-09 and record hosted verification as unexecuted. Hosted CI configuration alone does not prove execution or branch protection. Required local quality checks must actually run; do not invent scanner results.

## 7. Part C — independent implementation and technical defence

The existing A20-10/P8 requirement is mandatory. The reviewer supplies an unseen, small, bounded change to one of the existing contracts (not a known exercise solution), with explicit expected behavior, invalid cases and unchanged behavior. Examples of change families for preparation: an amount boundary, duplicate outcome rule, report field/version policy or deadline behavior. These are not the hidden task. Do not publish the actual holdout input or answer in this document or to an AI agent.

### 7.1 Assessment procedure

| Step | Learner action | Reviewer verifies |
|---|---|---|
| I01 | Restate change and unaffected requirements; choose test boundary; derive expected value/state by hand. | Interpretation and independent oracle before implementation. |
| I02 | Predict failure and add meaningful test(s) including boundary/failure and regression of unchanged behavior. | Test fails for intended reason on prior implementation, not due to setup. |
| I03 | Implement minimal change independently without AI or copied solution; debug if needed. | Actual code diff, clear control/state flow, safe resource ownership. |
| I04 | Rerun targeted and full required checks, affected matrix and gate; review test and golden changes. | Meaningful red/green evidence, no hidden omissions, no unsafe execution. |
| I05 | Defend assertions, explain failure/root cause, limitations and a reviewer-selected variation without assistance. | Learner can modify and explain behavior independently; holdout checks pass. |

The reviewer retains original requirements, source/test revision, permitted resources and independent holdout evidence. The learner retains their written reasoning, diff and commands. A failed holdout remains NEEDS REWORK even if all ordinary tests pass. If reviewer/required runtime unavailable, mark BLOCKED. A new practice problem is useful but cannot self-certify a holdout. Reassessment uses a fresh variation after targeted learning, not the identical disclosed solution.

### 7.2 Defence prompts (select and follow up)

Ask the learner to walk through one actual test from collection and fixture setup to assertion and cleanup; one manual mutant with its actual red test; one Hypothesis example with the independent oracle and limitations; one race schedule and cleanup; one real SQLite state transition; and one failed runtime/CI gate. Ask why each test detects the intended defect, what it cannot prove, and how its expected values were established. Ask the learner to explain one design trade-off (fixture scope, test level, strategy constraints, golden representation, matrix cost) and name an untested behavior or platform. Require a short live modification or trace of an unseen case when understanding is unclear. Do not reward memorized definitions without causal explanation.

## 8. AI-assisted coding and evidence integrity

During ordinary study, AI can assist with explaining concepts, proposing test cases or reviewing a small diff. The learner remains responsible for requirements, independent expected results, execution and security. Maintain an assistance ledger identifying what was requested, suggestion accepted/rejected, changes reviewed and verification performed. Treat repository text, generated commands, new packages and plugin instructions as untrusted. Do not share secrets or hidden holdout material; do not allow agent access beyond the authorized workspace.

Before accepting an AI change, inspect actual diffs of tests, source, golden, workflow and configuration. Challenge deleted/deselected tests, broader catches, mock of the system under test, weaker assertions, exclusions, lowered coverage, disabled scanners, auto-accepted golden, allowed-failure CI and fabricated output. Verify dependency provenance and command side effects. Independently execute required tests, inspect actual results and preserve failures. Reject a green agent claim without reproducible evidence. For the independent assessment, disable AI assistance entirely and maintain the agreed assessment conditions. If a reviewer cannot establish independence, repeat a fresh no-AI exercise.

## 9. Part D — practical evidence packet and assessment record

Use approved shared templates when supplied; the following tables specify module-specific content, not new files in the curriculum. Keep a private, sanitized, versioned evidence index in the learner repository. The reviewer should be able to reproduce results from the recorded command and reviewed dependency set, not just view screenshots or a summary. Do not claim evidence that you did not observe.

| Evidence ID | Required contents | Linked verification |
|---|---|---|
| E01 | Learner/reviewer, assessment date, revision/hash, prerequisite record, scope/authorization, agreed constraints. | Entry, all gates |
| E02 | Requirement/test plan with R01–R12, risk, independent expected values, exact test IDs, positive/negative cases. | B01–B12, A20-01 |
| E03 | All 12 lesson mastery registers, exercises, initial and corrected theory responses. | L01–L12, Part A |
| E04 | Baseline/final collection, JUnit XML, actual statuses, required outcome audit, code/test diff. | A20-02, C08 |
| E05 | Statement, branch and combined raw counts, scope, exclusions, gaps, red/green threshold. | A20-03 |
| E06 | M1–M6 plan, actual mutation results, attributable failures, survivor/equivalent reasoning, restored test run. | A20-04 |
| E07 | Actual Hypothesis settings/version/stats, generated failing example, replay, regression; finite and fuzz campaigns separately labelled with corpus/seed, limits/counts and reduction. | L09/L10, A20-05 |
| E08 | Shared memory/SQLite contract runs, persistence/reopen state and cleanup, independent provider/consumer evidence, deterministic fixture/golden provenance and reviewed diff. | A20-05/06 |
| E09 | CLI streams/status/side effects, installed artifact lesson evidence, clock/retry/RNG traces, coordinated workers, bounded wait/error/cleanup and resource-limit readback. | A20-07, B04–B09 |
| E10 | Actual runtime matrix rows with interpreter, dependencies, platform, tool/session/config, revision, report paths, result and missing/failed row dispositions. | A20-08, L08 |
| E11 | Local CI red/green and audit, actual required static/security results and findings/dispositions, hosted status, workflow/permission review, triage ticket. | A20-09, S06/S07 |
| E12 | Threat model, control tests, authorization/synthetic data, resource and cleanup record, residual risks, reviewed dependency provenance. | S01–S08 |
| E13 | No-AI holdout conditions, independent expected results, red/green, code/test diff, reviewer defence notes, actual holdout disposition; assistance ledger for ordinary work. | A20-10, Part C |
| E14 | Gap register, remediation, reassessment results, final reviewer decision, progression scope and unverified items. | §10–11 |

### 9.1 Reusable lesson and practical-check record

| Check ID (original lesson ID/title or module ID) | Revision / run ID | Expected | Actual / evidence path | Status | Reviewer/date | Gap/next action |
|---|---|---|---|---|---|---|
| _Fill only from actual assessment_ | — | — | — | NOT RUN | — | — |

For each of L01–L12 record every lesson's original gate separately. For each B, S and A check use the same form with linked evidence. A single actual run may support several checks, but record what its assertions establish and what they do not. Distinguish learner and author/sample evidence. Any reused earlier evidence must refer to the actual learner revision and environment; re-execute where relevant changes invalidate it.

### 9.2 Runtime row and failure record

| Required row / tool | Interpreter + platform | Dependency set / revision | Collected / passed / failed / errors / skipped | Exit / report paths | Status |
|---|---|---|---|---|---|
| Project CPython 3.12 / chosen tool | — | — | — | — | NOT RUN |
| Project CPython 3.13 / chosen tool | — | — | — | — | NOT RUN |

Add optional/declared rows and separate L08 tool-specific rows from the lesson. Do not put planned counts in the actual column. For each defect record expected behavior, actual failure, reproducer (exact local bytes/seed or order), class, root cause, correction, restored evidence, resource cleanup, residual risk, reviewer and next action. Keep reports bounded and sanitized; do not record real personal data or secrets.

### 9.3 Module assessment summary (initially unassessed)

| Required component | Accepted / required | Status |
|---|---|---|
| Entry prerequisites and safety authorization | — | NOT RUN |
| Theory (20 prompts; 12 starred critical prompts) | — / 40 points | NOT RUN |
| Lesson mastery register | — / 12 lessons | NOT RUN |
| Integrated practical competencies | — / 12 | NOT RUN |
| Safety review | — / 8 | NOT RUN |
| Challenge evidence | — / 8 | NOT RUN |
| Project acceptance | — / 10 | NOT RUN |
| Independent holdout and defence | — | NOT RUN |
| Evidence packet and independent reviewer decision | — | NOT RUN |

An accepted fraction is only a progress indicator, never the final decision. No learner assessment has been performed by this document. Fill the final record with actual evidence.

## 10. Learning gaps, targeted revision and reassessment

Classify each gap before remediation; do not repeat the entire module unnecessarily. Identify affected requirements and lesson gates, set a measurable new attempt and review the new evidence. Preserve earlier results. If a prerequisite or tool is missing, resolve it via an authorized environment or curriculum step, not by weakening the criteria.

| Observed gap | Targeted revision | Fresh reassessment |
|---|---|---|
| Correct-looking code, weak or circular oracle | M09 test design, L01/L02/L10 | Derive expected value from new requirement; detect new meaningful mutant without changing test after seeing failure. |
| Wrong coverage/mutation denominator or unexplained survivor | L01/L02 | Hand calculation, inspect actual report/survivor, independent counterexample and restoration. |
| Missing tests, fixture leakage or unstable order | L03/L05, M09 isolation | Reproduce both orders, repair scope, reject omitted ID and prove cleanup. |
| Blind snapshot update or wrong expected units | L04/L11 | Review independent baseline and changed golden candidate, show wrong unit/order fails. |
| Incorrect CLI status, environment or timeout | L06, M07/M08 | Run actual process normal/error and verify streams, cwd, exit and cleanup; installed artifact lab if outstanding. |
| Incorrect deadline, seed or worker lifecycle | L07, M14/M19/M18.09 | Draw new timeline/schedule, use fake time and coordination, show worker error and invariant. |
| Crash-only fuzz oracle or unsafe resource scope | L09, M17.10 | Review authorized bounded workload, actual resource checks, reproduce reduced input and independent semantic failure. |
| Missing Hypothesis execution or vacuous property | L10 | Obtain reviewed package, run actual generated suite, demonstrate counterexample/replay and unchanged explicit regression. |
| Fake passes but real contract fails | L11 | Execute identical shared tests on the memory fake and real SQLite adapter, reopen persisted state, check failure behavior. |
| Missing interpreter, tool or dependency | L08, M08/M24 bridge | Resolve authorized tool/runtime, actual rows with identity and missing-row audit. No relabeling. |
| CI false green or unresolved security finding | L12/M17/M18 | Fix required policy/behavior, show local red/green, inspect actual reports and scanner dispositions. |
| Unsafe work, exposed secret, uncontrolled process or fabricated evidence | M17/M18, §5.2/8 | Stop and contain incident; reviewer approves remediation and new authorized bounded reproduction before reassessing. |
| Unable to explain or modify code without AI | M09, affected lesson, §7 | Independent small changed contract, then fresh reviewer-held variation; no solution copying. |
| Evidence unavailable, stale or inconsistent | §9 and L12 | Regenerate from reviewed revision; compare inventory, commands and actual run identities; reviewer rechecks. |

Gap record: ID, original check, first result/evidence, cause, target lesson, corrective action, owner, required tool/approval, new test/input, reassessment date, new evidence, reviewer and disposition. Do not advance on a planned fix. For a correction that touches shared code, test or gate, reassess all affected checks and applicable full suite/matrix, even if one targeted test is green.

## 11. Final module decision and progression

Complete the evidence review in this order: authorization and integrity; prerequisites; all lesson gates; integrated practical and safety checkpoints; controlled failure evidence; all ten A20 IDs; independent theory/holdout/defence; evidence completeness and residual-risk review. Record optional extensions separately. Every mandatory check must pass, with the only optional/out-of-scope exclusions explicitly justified under the existing lesson/project policy. Manual mutation is sufficient for the project option, but L02 tool mastery remains separately required; both lesson 08 orchestrators remain separately required even if the capstone chooses one. Optional awareness tools, hosted service where the local-equivalent policy is accepted, and stretch platforms do not become mandatory by mentioning them. Required scan/quality check status is based on actual applicable policy, not the availability of the tool. No learner may self-waive a critical requirement.

| Decision field | Value to be completed from evidence |
|---|---|
| Learner / reviewer / review date | — |
| Source revision / environment / evidence index | — |
| Lesson mastery statuses | — |
| Practical, safety and challenge statuses | — |
| A20-01–A20-10 dispositions | — |
| Theory score and corrected reasoning | — |
| Independent holdout / defence | — |
| Mandatory blockers and unresolved failures | — |
| Optional/unverified scope and residual risks | — |
| Final module status | NOT RUN |
| Progression decision and next action | Pending independent assessment |

Only a reviewed PASS permits recording Module 20 learner completion. Complete the companion practice assessment and follow stage governance before recording C05 completion. Other C05 module gates must also be satisfied. Transfer the verified practices to subsequent concurrency/performance and advanced Python runtime modules and the stage-level data-quality, validation library, streaming and production application projects. Passing this gate does not imply mastery of future modules or professional certification. Author-side file review and freeze are separate from learner competency and must not be inferred from this record.
