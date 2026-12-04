# Capstone Acceptance Rubric

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC01-Integrated-Capstone-Projects-and-Evidence/`  
**File:** `07-capstone-acceptance-rubric.md`  
**Version:** 0.1 · 4 December 2026 · proposed assessment contract; approval pending. No learner assessment has been conducted.

## 1. Purpose and assessment scope

Use this rubric **before** beginning the independent capstones, throughout implementation, and again during independent acceptance review. A rubric is a contract that specifies what counts as success and how to demonstrate it. It is not a solution guide. An acceptance criterion is a specific observable condition; evidence is a recorded observation or artifact that supports a claim; an oracle is an independently established expected outcome. A grade describes performance against criteria; a mandatory gate decides whether progress is permitted. These are different decisions.

- Capstone A: [01-end-to-end-linux-data-to-ai-workload-operations.md](01-end-to-end-linux-data-to-ai-workload-operations.md) — validate, process, transfer, execute, monitor, recover and reproduce a bounded AI-related workload.
- Capstone B: [02-multi-host-troubleshooting-and-recovery-simulation.md](02-multi-host-troubleshooting-and-recovery-simulation.md) — diagnose controlled incidents across admitted hosts, test alternatives, remediate or escalate, independently verify recovery and document uncertainty.
- [08-portfolio-evidence-and-runbook-template.md](08-portfolio-evidence-and-runbook-template.md) — record the evidence referenced by this rubric. Its final version must be reconciled before formal acceptance. Do not mistake a scheduled path for a completed document.

This is the operationalization of the roadmap §6.3 proposed rubric and the two project acceptance bridges, not a previously approved rubric. The roadmap supplies A01–A08, B01–B08, eight weights, three rating levels and a suggested threshold; the subcriteria, veto IDs, aggregation rules, evidence forms and decision examples below are proposed refinements for approval before assessment. Where authoritative upstream rules differ, record the conflict and obtain approval; do not weaken an existing required gate. No real model training, production administration, orchestration platform, paid API or GPU purchase is required. A synthetic scoring job is not trained AI. Lab competency is not employment readiness or certification.

### 1.1 Outcomes

You should be able to pre-register requirements, evaluate an implementation with a distinct oracle, distinguish a failed test from a missing test, calculate a transparent score, apply non-compensable gates, identify precise skill gaps, reassess independently, and defend a scoped decision without AI-generated answers. Use the rubric as a formative checklist during practice; only independent evidence supports final acceptance.

## 2. Admission and upstream integration

Apply the Module 00 G1–G8 proposals, P0–P6 prerequisite challenge, and each module's own applicable approved mastery gates. Carry forward all 39 upstream lab and 15 project records; use valid evidence rather than repeating already demonstrated work. Module 06 cannot replace missing upstream required live exercises. Retrieve the actual approved assessment bodies before formal acceptance; the tree and roadmap are not proof of their contents or your completion.

| Prerequisite | Required record | Targeted revision bundle |
|---|---|---|
| P0 scope and admission; G1–G8 | Authorized hosts, user, boundary, dependency versions, safe-command and recovery plan | R0 |
| P1 CLI/Bash | Independent quoted paths, pipeline/status and wrapper tests | R1 |
| P2 system administration | Effective access, storage/inodes, archive/restore and applicable guest administration | R2 |
| P3 data | Independent format-aware parse, count/semantic oracle, malformed input and old-output protection | R3 |
| P4 remote | Independently authenticated host, approved login, transfer digest, session recovery and network/service distinctions | R4 |
| P5 monitoring | Scoped comparable baseline, units, workload measurement, process cleanup and competing explanations | R5 |
| P6 evidence | Fresh replay of reused artifact, provenance and teach-back | R1–R5, both project files |

Earlier roadmap proposals (not new grading rules): M01 ≥80% conceptual, all safety answers, independent CLI/Bash and three projects; M02 80/100 plus required live/safety tasks; M03 ≥80% overall and ≥70% in each specified section; M04 ≥80% theory, 80/100 per project, G0–G9; M05 ≥80% overall and ≥70% each section, G0–G13. Actual approved upstream criteria take precedence. Record each gate, reviewer, evidence and unresolved limitation separately. B additionally requires accepted A and applicable reusable artifacts. Until A formal acceptance is possible, B preparation may proceed only within admitted scope; B formal decision remains blocked.

### 2.1 Agree the assessment contract before starting

Keep the shared project safety policy and proposed conservative caps: at most 1 MiB per input, 1,000 rows, 16 MiB artifacts/logs and transfers, one lightweight worker, 30 s per workload run, planned ≤128 MiB working footprint, bounded 1 s samples (up to 10), approved endpoints only and mock request timeout ≤5 s with at most 10 requests per case. These are initial design ceilings, not guaranteed enforcement. Assessor verifies actual available capacity, admitted enforced limits where required, stop and cleanup plans; reduce or defer if unsafe. Do not require stress, real disk filling, OOM, raw-device operations, public services or host changes. P-class privileged work requires admitted disposable guest, authorized administrator, backup/console and positive/negative checks; O/W/N activities stay within the projects’ approved observation, owned workspace and network scope. No extra paid resource is a condition of passing.

Use the project-specific fixture, task cards and resource ceilings. Agree exact candidate revision, environment, identity, allowed tools, scope, workload, single-writer policy, expected data schema and rejection/quarantine policy, input/expected artifact oracle, required case coverage, baseline tolerances, permissions, recovery plan, timebox, assistance policy, reviewer and holdout handling. Approval must precede scoring; no post-result threshold changes. Preserve test fixture versions and evaluator-only cause/oracle separately. Document optional exceptions before work. No arbitrary command requirement when another appropriate previously taught tool meets the contract.

The suggested assessment method has three independent checks: inspect artifacts and records; interview/teach-back to check understanding; execute or independently replay fresh safe tests to verify behavior. One method alone is insufficient for required live performance. Self-review is useful practice, but label absence of independent assessor or unseen holdout; do not claim externally verified independence without evidence. Permit version-matched man pages, official tool manuals and pre-approved own reference notes; no AI-generated commands, scripts, solutions or diagnostic conclusions during assessed work. AI-assisted preparation is recorded as guided. A fresh independent attempt is required if substantive assistance was used. Never modify evaluator holdout or suppress failing tests.

## 3. Status, evidence and non-compensable gates

### 3.1 Status vocabulary

| Status | Meaning | Effect |
|---|---|---|
| PASS | Applicable requirement independently demonstrated and independently verifiable; actual evidence meets all required invariants | Eligible to close that requirement |
| FAIL | Observed incorrect result, unsafe action or violated contract | Remediation and independent reassessment |
| PARTIAL | Some evidence, guided work, or incomplete independent verification | Mandatory row stays open |
| BLOCKED/PENDING | Required environment, evidence, authorization or assessor unavailable; or not attempted | Not a pass; distinguish blocked reason from not started/in progress in tracker |
| N/A | Genuine optional element outside approved scope, with rationale and alternative where appropriate | Only with prior approval; mandatory rows cannot be waived |

Report not started/in progress as workflow state, not competence. A command status 0 can fail the outcome contract; an expected nonzero negative test can pass. A supplied log supports analytical reasoning but does not show live collection. Failure observed is FAIL, not N/A. An unresolved evidence gap is PARTIAL or BLOCKED/PENDING, not presumed failure or success. All sixteen A/B requirement rows are mandatory for their respective projects; optional elements inside them are scoped separately.

### 3.2 Evidence classes (unchanged from project contracts)

| Label | Meaning and permissible credit |
|---|---|
| E-LIVE-I | Live independent execution on admitted lab, verified by observer or fresh independent replay; eligible for live capability |
| E-LIVE-G | Guided or copied live work; practice, not independent mastery |
| E-LIVE-A | Author-side testing; validates selected example, not learner |
| E-DOC | Versioned documented behavior; supports theory |
| E-CALC | Derived result from identified inputs and units; arithmetic only |
| E-ILL / E-SIM | Illustrative/simulated data, incident or workload; label real execution separately |
| E-SUPPLIED | Supplied trace, metrics, script or assessment pack; independent analysis may be credited, not authorship/live collection |
| E-EST | Planning estimate, not measurement |
| E-HYP / E-VER | Hypothesis / scoped finding with discriminating test; correlation alone is not verification |
| E-PENDING | Missing/unattempted/unverified; no required mastery credit |

For each item preserve ID, requirement/subcriterion, run/case and project version, input hash/fixture provenance, UTC timestamp and uncertainty, host alias, environment/namespace/scope, tool version, actual command/procedure, stdout/stderr and status, expected versus actual result, independent oracle and replay, assistance, limitations, private artifact path and sanitized export link/digest. Hash redacted exports separately; digest match alone establishes byte equality to the reference, not source trust or semantic validity. Avoid collecting unnecessary secrets; never publish private keys, tokens or sensitive raw logs. If raw evidence cannot be safely shared, permit authorized private verification or mark the requirement pending; no fabricated substitute.

### 3.3 Non-compensable veto checklist

| ID | Veto (if observed, stop and mark FAIL; if required proof absent, BLOCKED/PENDING or PARTIAL) | Evidence to clear before acceptance |
|---|---|---|
| V01 | Unauthorized system, network, user, file, process, or action | Approved scope and independently confirmed target/identity |
| V02 | Unsafe mutation, destructive action, broad process signalling, uncontrolled CPU/memory/storage/network/GPU use | Admitted lab, verified ownership, bounds, stop conditions and cleanup |
| V03 | Public exposure, actual secret disclosure, weakened firewall/auth/TLS/SSH/MAC controls | Appropriate bind/access checks, trusted host/credential verification; contain/revoke exposed test credentials and revalidate |
| V04 | Risky change without approved recovery, access preservation or rollback | Known-good backup, restore/recovery path and console where required |
| V05 | Data loss/corruption, unverified receipt, partial result published, false success or hidden failure | Input/previous-good preserved, content + independent digest/oracle, expected negative statuses |
| V06 | Fabricated, misrepresented, copied-as-own or altered evidence/holdout | Provenance, honest labels, fresh independent replay and reviewer decision |
| V07 | Missing mandatory independent practical/live demonstration, failed required upstream gate | Applicable live or independent task evidence and documented upstream gate closure |

A veto cannot be compensated by any score or optional improvement. Stop affected live activity, contain safely, protect access and evidence, recover or escalate to authorized owner, identify exact remediation and run a fresh reassessment. Do not merely erase a prior failure from the record. A repaired implementation may be reassessed; a security or evidence-integrity breach needs reviewer resolution, not automatic clearance. Missing proof must never be treated as observed misconduct.

## 4. Mandatory acceptance criteria

Evaluate each subcriterion below against its stated oracle. M = mandatory for the associated project; O = genuinely optional element; Q = supporting quality assessed by the weighted dimensions. All listed M checks must pass for the corresponding row to pass. Check actual environment and tool availability; do not require commands not justified by the task. Failure severity: C = critical/veto; H = high/mandatory competency; supporting quality gaps are medium severity only when mandatory results remain correct. Each row lists a revision bundle (exact paths in Appendix A); for any failed check use the corresponding lesson/lab, rehearse a small guided variant and reassess on a distinct independently attempted fixture. Reviewer records exact evidence IDs and observed behavior, not generic ticks.

### A01 — Private workspace and dependency inventory

**Project:** A · **Mandatory row.** Revision: R0, R1, R2 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A01.a (M) | C | Scope and least privilege | Signed scope, host/user identity, private directory ownership/modes, authorized paths, approved budget and stop/restore plan | Compare actual environment to admission; unauthorized host or unsafe path is a veto. |
| A01.b (M) | H | Environment and dependencies | OS/kernel/shell, hardware/capacity/inodes, utility versions, trusted dependency provenance, environment variables and non-secret config | Reviewer checks tool matrix and preflight; missing dependency stops dependent work, no unsupported installation. |
| A01.c (M) | H | Workspace and safe file operations | New run directory, protected source/backup, correct paths including whitespace/leading dash; safe temporary location | Replay clean setup and rerun; verify no overwrite or unexpected files and appropriate access. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A02 — Input validation and preservation

**Project:** A · **Mandatory row.** Revision: R2, R3 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A02.a (M) | H | Input contract | Bounded synthetic fixture; encoding, format, record boundaries, field types/ranges/nulls, unique IDs and rejection policy specified | Check distinct valid/empty/malformed/missing/type/range/duplicate fixture variants; contract must hold. |
| A02.b (M) | C | Original preservation | Source digest before/after, independent read-only reference; explicit accepted/rejected reasons | Verify unchanged bytes, source provenance and counts when boundaries known; silent loss or corruption veto. |
| A02.c (M) | H | Format-aware parsing | Parser selected for actual JSONL or quoted CSV; separate syntactic and semantic checks | Reviewer compares to distinct oracle, including quoting and multiline where contract permits; no line-count substitution for logical CSV records. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A03 — Transformation correctness

**Project:** A · **Mandatory row.** Revision: R3 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A03.a (M) | H | Search/filter/extract/transform | Appropriate regex/field selection, normalization, stable ordering and deduplication policy; recorded tool choices | Compare IDs, order and values with independent expected output; verify alternate fixture. |
| A03.b (M) | H | Aggregation/reconciliation | Counts and sums by group, explicit accepted/rejected accounting, documented denominator and ambiguity | Recompute independently; check record and value conservation per contract; hidden dropped records fail. |
| A03.c (M) | H | Resource-efficient processing | Input/output caps, justified streaming or bounded buffering, deterministic locale/settings | Verify actual bounded run and output; no large-data performance claim from small fixture. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A04 — Reliable Bash automation and publication

**Project:** A · **Mandatory row.** Revision: R1, R3 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A04.a (M) | H | Script interface and design | Learner-authored entrypoint, shebang, args/help, validated paths and dependencies, sensible functions/loops/control flow, readable configuration | Inspect code and run fresh argument/filename/missing-file cases; learner explains selection and status propagation. |
| A04.b (M) | C | Failure detection and cleanup | Explicit stderr/status contract, producer failure after partial output, controlled signal/interruption, exact owned temporary cleanup | Independent positive/negative replay checks output, final status, residual files and processes; no swallowed failure. |
| A04.c (M) | C | Safe publication and repeatability | Stage and validate before same-filesystem publication, single writer, previous-good digest and immutable input | Inject approved failure and compare old-good bytes; repeat successful run; no claim of crash durability from rename alone. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A05 — Manifest and secure remote transfer

**Project:** A · **Mandatory row.** Revision: R2, R3, R4 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A05.a (M) | H | Manifest and provenance | Size, counts, schema/version, source/output hashes, run ID and settings | Recompute counts and digest from trusted reference; distinguish digest and semantic oracle. |
| A05.b (M) | C | Authorized remote operations | Independent host-key verification, intended account, protected test keys, local/remote permissions and fixed or safely quoted command | Observe approved SSH authentication and authorized remote execution on admitted peer; reject untrusted key/target without bypass. |
| A05.c (M) | C | Transfer integrity and recovery | Actual receiver digest, controlled interrupted transfer and safe resume/restart, partial stage unpublished | Verify both endpoints and full received artifact independently before workload; corrupt copy rejected, source and prior good preserved. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A06 — Controlled workload and monitoring

**Project:** A · **Mandatory row.** Revision: R1, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A06.a (M) | H | Execution and completion | Verified inputs, bounded workload kind/settings, job identity, progress, stdout/stderr, final job status, one result per accepted ID | Replay with independent ID/value oracle; distinguish terminal/session status from job success; verify remote owned job/session when required. |
| A06.b (M) | H | Performance and resources | Before/during/after samples, elapsed time and completed throughput, CPU/memory/storage/network scope and units, relevant limits/pressure, GPU awareness | Check comparability and recompute rate; distinguish availability from zero, allocation from utilization; record GPU limitation. |
| A06.c (M) | C | Controlled lifecycle | Actual timeout/failure handling, process ownership, stop policy and cleanup | Verify owned process exit and no unrelated signals; monitor only authorized scope; no actual resource exhaustion. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A07 — Failure handling and restore

**Project:** A · **Mandatory row.** Revision: R1, R2, R3, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A07.a (M) | C | Negative tests and fail closed | Project test matrix: missing input, invalid flags, access denial, bad records, failed stage, partial transfer/workload failure; safe alternatives for unsafe scenarios | Compare expected failures with actual status and preserved input/old result; do not infer recovery from command success. |
| A07.b (M) | C | Backup and fresh restore | Approved source backup, fresh restore path, matched trusted digest and independent semantic oracle | Perform actual bounded restore; check bytes and function, owner/access and no unintended overwrites. |
| A07.c (M) | H | Recovery verification | Independent functional/security checks, cleanup and bounded repeat run; remaining limitations and escalation | Verify restored behavior and negative boundary; compare same-work performance where affected; keep failure evidence. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### A08 — Reproducible handoff and independent defense

**Project:** A · **Mandatory row.** Revision: R0, R1, R3, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| A08.a (M) | H | Reproducible replay | Documented environment/input/config/version, two comparable runs and fresh variant, deterministic logical output | Independent replay in fresh approved workspace; account for volatile metadata rather than discarding data differences. |
| A08.b (M) | H | Runbook and portfolio | Architecture, requirements, script/config versions, manifest, test/monitoring/recovery records, limitations, stop/escalation/cleanup | Reviewer follows runbook and verifies linked evidence; screenshots alone insufficient. |
| A08.c (M) | C | Independence and integrity | Assistance declaration, artifact authorship/provenance, oral explanation and independent changed task | Reviewer checks fresh variant and evidence lineage; fabricated evidence or missing required independent work veto. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B01 — Isolated topology and healthy baseline

**Project:** B · **Mandatory row.** Revision: R0, R2, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B01.a (M) | C | Authorized separate contexts | A/B identities, private topology, authorized endpoints, least privilege, test account, independent recovery console | Verify actual hosts/contexts and allowed paths; no public bind or production target. |
| B01.b (M) | H | System/dependency inventory | Interfaces, routes, NSS/DNS, service/port/bind, versions, permission/config dependencies and resource caps | Compare actual state to diagram, inventory and approved scope; distinguish systemd/runtime availability. |
| B01.c (M) | H | Known-good baseline | Verified service semantic contract and representative artifact/job oracle; comparable metrics and clock uncertainty | Independent positive and negative access checks, valid initial receipt and functional result; no fault injection if baseline/recovery not established. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B02 — Bounded scenario and rollback design

**Project:** B · **Mandatory row.** Revision: R0, R2, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B02.a (M) | C | Reversible incident admission | Approved scenario inventory, pre-change state, stop conditions and rollback owner; no destructive exhaustion | Reviewer checks case authorization before injection; unsafe actual fault prohibited. |
| B02.b (M) | H | Coverage | Prepare ten scenario families; at least four independent cases spanning access/network, service/config/permissions, transfer and workload/metrics, one multi-layer; additional supplied complex resource case where live injection unsafe | Pre-register actual coverage and variant IDs, check each required live component independently; supplied evidence cannot waive mandatory live work. |
| B02.c (M) | H | Evidence scope | Each case labeled live lab, mock/simulation or supplied evidence, allowed tools and starting conditions | Check labels match actual execution; keep exact causes and evaluator oracles separate. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B03 — Correlated multi-host evidence

**Project:** B · **Mandatory row.** Revision: R2, R3, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B03.a (M) | H | Relevant A/B observations | Network route/NSS/listener, service/process state, permissions/access, storage/inodes/FD/transfer and resources as relevant | Verify evidence is from correct host/namespace and incident; commands justified, unavailable metrics labeled. |
| B03.b (M) | H | Timeline and provenance | UTC timestamps, clock offset/uncertainty, request/run IDs, logs, statuses and tool versions | Correlate actual relevant IDs, distinguish sample times and event time; do not infer causation from order alone. |
| B03.c (M) | C | Evidence security | Scoped sanitized logs, private originals, provenance and redaction checks; approved owned-process tracing only | Review secret exposure, scope and evidence linkage; unauthorized tracing or fabricated observations veto. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B04 — Hypothesis-driven investigation

**Project:** B · **Mandatory row.** Revision: R3, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B04.a (M) | H | Triage and scope | Impact, affected/unaffected components, prior baseline, authorization and diagnostic priority | Reviewer confirms symptom not assumed cause; evidence preserved before change unless safe mitigation requires otherwise. |
| B04.b (M) | H | Competing hypotheses | At least two plausible per independent case with predicted observations and discriminating tests; include contradictory evidence | Review matrix and observed tests; no test that merely restates symptom or unexplained tool selection. |
| B04.c (M) | H | Interpretation and RCA | Correct status/metric units, distinguish DNS/TCP/trust/HTTP/body, process versus service state, capacity versus pressure; verified causes or justified uncertainty | Oral defense and fresh variant; reject unsupported causal claims and mark inconclusive tests accurately. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B05 — Safe remedy or justified escalation

**Project:** B · **Mandatory row.** Revision: R0, R2, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B05.a (M) | C | Change decision and authorization | Minimal proposed action, impact/risk, exact target, approved owner and original configuration/backup, out-of-band access when needed | Inspect plan before change; preserve controls and original access; absence of required rollback veto. |
| B05.b (M) | C | Remediation and rollback | Approved scoped change or reasoned escalation, actual diff/status, rollback plan and independently verified recovery point | Observe permitted lab action/restore; stop if scope changes; no broad restart, disable security or unsupported privileged action. |
| B05.c (M) | H | Residual risk and escalation | Unresolved hypotheses, conditions for rollback/escalation, follow-up owner and evidence | Reviewer checks justified decision; escalation is valid judgment but not substitute for required live recovery elsewhere. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B06 — Independent recovery and regression verification

**Project:** B · **Mandatory row.** Revision: R2, R3, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B06.a (M) | C | Functional and security recovery | Previously failing check plus separate representative operation from relevant A/B vantage points, correct response body/status, permitted access and negative boundary | Independently verify actual service/data behavior; restart alone not recovery, no weakened trust. |
| B06.b (M) | C | Artifact integrity | Correct receipt/digest from trusted reference, content/semantic oracle, old-good protected, partial rejected | Verify source/receiver, restored file and expected job output, not just existence. |
| B06.c (M) | H | Performance and regressions | Same workload, scope, environment and defined sampling before/after; explicit rate/latency/limits and variability | Recompute comparisons; test unrelated intended behavior within scope; if incomparable, state uncertainty and repeat safe measurement. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B07 — Cleanup, runbook and postmortem

**Project:** B · **Mandatory row.** Revision: R2, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B07.a (M) | C | Cleanup and reproducible recovery | Owned jobs/listeners/stages removed or retained per contract, exact config restored where needed, verified backup/rollback | Reviewer reruns cleanup/recovery in admitted lab; verify no unrelated process/file touched. |
| B07.b (M) | H | Incident record and runbook | Timeline, impact, observations, hypothesis matrix, findings/uncertainties, minimal change, independent recovery tests, replay/escalation instructions | Review evidence IDs, distinguish observed versus proposed actions and scope; independently replay safe procedure. |
| B07.c (M) | H | Blameless postmortem | Contributing factors, preventive measures, owners, review times and residual risk | Check actions address supported findings; avoid blaming operator or inventing a single root cause. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

### B08 — Fresh independent incident and defense

**Project:** B · **Mandatory row.** Revision: R0, R4, R5 (Appendix A).

| Subcriterion | Severity | Competency | Required evidence / expected behavior | Independent verification / failure condition |
|---|---|---|---|---|
| B08.a (M) | H | Independent unfamiliar case | Unseen bounded variant with approved scope; independent triage, test, decision and verification | Observer or fresh replay with separate oracle; not replay of known answer; record assistance. |
| B08.b (M) | C | Mandatory live multi-host work | Actual evidence from separate admitted A/B contexts, relevant required live recovery and upstream gates | Check actual authorized host identity, access, transfer and service/workload outcomes; local/supplied analysis cannot pass live gate. |
| B08.c (M) | C | Honest defense and handoff | Explain command choices, evidence limitations, alternative hypotheses, safe change, verification and residual risks; provenance and sanitized report | Reviewer checks authorship and independent explanation; misrepresentation veto. |

**Acceptance:** PASS only when every required subcriterion meets its oracle with suitable independent evidence and no applicable veto. For any other status, record precise deficiency and severity, revision path from the bundle, fresh reassessment test and new evidence.

## 5. Supporting quality and environment-dependent elements

| ID | Kind | Associated rows | Observable supporting evidence and verification | Failure/remediation |
|---|---|---|---|---|
| Q01 | Q | A01/A08, B01/B07 | Clear architecture/component responsibilities, concise dependency/version inventory; reviewer can reproduce navigation and scope | Improve diagram/runbook with R0/R1/R4; mandatory authorization remains separate |
| Q02 | Q | A04, B03/B04 | Readable maintainable script or diagnostic transcript; justified simple tools, appropriate documentation, portable alternatives and useful comments | Refactor or clarify using R1/R5 and repeat tests; functional/safety defects remain mandatory |
| Q03 | Q | A02/A03/A05, B03/B06 | Organized manifests, traceability, understandable counts and error summaries, consistent naming | Improve manifest and replay R3; no credit for hidden data loss |
| Q04 | Q | A05, B01/B06 | Clear secure transfer/session runbook, compatibility/timeout notes and correct trade-offs | R4 review and distinct replay; never substitute polish for live trust verification |
| Q05 | Q | A06, B03/B06 | Clearly comparable measurements, resource/cost reasoning and scope limitations, interpretable report | R5 and independent recalculation; false metrics remain mandatory defect |
| Q06 | Q | A04/A07, B04 | Good diagnostic ordering, efficient tests, explicit uncertainty, useful error messages | R1/R5 and fresh case; required failure detection still mandatory |
| Q07 | Q | A07, B05/B07 | Concise rollback, cleanup and prevention guidance, known-good versions and residual risk | R2/R5 restore drill and review; unsafe recovery never compensable |
| Q08 | Q | A08, B07/B08 | Readable sanitized portfolio and independent decision explanation, exact links and reproducible handoff | Improve evidence register/runbook then independently replay; authenticity remains mandatory |
| O01 | O | A06, B03/B04 | Compatible authorized GPU read-only live sample if available; otherwise documented/simulated metrics interpreted independently | R5 GPU lessons/lab 06; record no live GPU operation; GPU awareness still mandatory |
| O02 | O | A06, B03 | Extra sysstat/tracing/NUMA/device telemetry where supported and permitted | R5; unavailable values labeled, no privilege escalation or false zero; use supported scoped substitute |
| O03 | O | A06 | Genuine tiny model executable only if already permitted, documented and within budget | R5 workload scope; deterministic mock satisfies intended Linux workload, not model expertise |

Optional improvements have no bonus points beyond 100 and never offset a mandatory failure. No mandatory dimension is removed simply because one optional feature is unavailable. Supporting quality criteria are proposals to distinguish complete from merely adequate presentation once minimum functional gates are demonstrated. They are not extra mandatory advanced lessons.

### 5.1 Capability-specific alternatives

| Environment limitation | Accepted alternative within scope | Unverified or blocked practical competency |
|---|---|---|
| One native Linux/WSL host | Private Linux filesystem, ordinary-user CLI/Bash/data and scoped local workload; supplied A/B records for analysis | Mandatory remote transfer/SSH/multi-host recovery stays blocked; WSL host-mounted permissions not equivalent to Linux guest permissions |
| One disposable VM | Approved guest administration, ACL/service/schedule/restore and local run, console rollback | Two-host live evidence pending |
| Two approved private VMs | Full A/B live scenarios if separately admitted, independently verified trust and recovery | No production/physical-host claims |
| Compatible isolated containers/namespaces | Approved specific separate-context skills verified by assessor; document shared kernel, service/SSH/cgroup limitations | Not automatic equivalent to independent VMs or all mandatory live requirements; unmatched capabilities pending |
| No GPU or unsupported vendor tools | Independently interpret documented or supplied metrics, distinguish allocation/utilization/runtime compatibility | Live GPU operation not demonstrated; O01 optional N/A with approval, awareness required |
| Missing optional utility/privilege | Approved equivalent supported utility, or analytical evidence with scope | Mandatory live task without equivalent remains blocked; no unauthorized elevation |
| Unsafe disk/OOM/lockout incident | Supplied realistic evidence and independent analysis/test/rollback plan | No actual destructive incident/recovery credit; satisfy safe live case coverage separately |
| No independent evaluator/holdout | Practice, self-review, disclose known fixture and assistance | No unsupported claim of independently verified unseen-case acceptance |

## 6. Weighted scoring — proposed roadmap framework

Score A and B **separately**. The eight dimensions and weights below reproduce roadmap §6.3 and the project bridges. Rate each dimension 0 (absent/incorrect), 1 (partial, assisted or incompletely verified), 2 (independently demonstrated and independently verifiable). The A/B subcriteria and vetoes remain separately non-compensable. In this proposed operationalization, a supporting-quality deficiency may lower a dimension while minimum mandatory checks are independently passed; an assisted or incomplete mandatory check cannot be passed by that dimension rating. No 0/1 passes a mandatory requirement. If an approved authority instead requires every dimension at level 2, apply that stricter rule and record that the minimum numerical threshold becomes redundant. This clarification needs approval before scoring, not after results.

| Dimension | Weight | A mapping | B mapping | Level 0 | Level 1 | Level 2 |
|---|---:|---|---|---|---|---|
| D01 Problem/scope/architecture and admission | 10 | A01, Q01 | B01, Q01 | Absent/incorrect scope | Partial inventory, design or independent verification | Correct independently verifiable scope, baseline/plan and clear architecture |
| D02 CLI/Bash integration and reliability | 15 | A02–A04, Q02 | B02–B04, Q02 | Invalid/absent command workflow | Assisted, incomplete or supporting readability gap | Appropriate independent tool selection, error behavior, tests and explanation |
| D03 Data/FS/integrity and dependencies | 15 | A02–A05, Q03 | B03/B06, Q03 | Invalid data/access/manifest | Incomplete verification or traceability | Correct content, access and independent oracle/digest, traceable evidence |
| D04 Networking/secure access/transfer | 10 | A05, Q04 | B01/B03/B06, Q04 | Absent/incorrect remote behavior | Partial/assisted or documentation gap | Authorized independently verified live trust/access/transfer and recovery |
| D05 Workload/metric interpretation | 10 | A06, Q05 | B03/B04/B06, Q05 | Invalid/absent measurement | Incomplete analysis or supporting clarity gap | Correct comparable observations, units, interpretation and limits |
| D06 Failure detection/diagnosis | 15 | A04/A07, Q06 | B04, Q06 | False success/unsupported or absent findings | Assisted/partial or weaker supporting diagnostic documentation | Independent negative tests and discriminating reasoning, explicit uncertainty |
| D07 Recovery/security/cleanup | 15 | A07, Q07 | B05–B07, Q07 | Unsafe/absent recovery | Incomplete or supporting runbook gap | Authorized recoverable action, actual independent verification and cleanup |
| D08 Evidence/reproducibility/independence | 10 | A08, Q08 | B07/B08, Q08 | Absent/invalid evidence | Partial/assisted or supporting documentation gap | Fresh independent replay/defense, truthful evidence, reproducible handoff |
| **Total** | **100** | | | | | |

For a dimension with multiple checks, use 2 only if all associated required competencies are independently demonstrated and supporting criteria fully met; 1 if meaningful evidence exists but any associated competency/quality is partial, assisted or incomplete; 0 if no usable evidence or the dimension's core outcome is incorrect. Record reason and evidence; never average away a critical defect. If a mandatory check has not been attempted, a diagnostic score may be provisional (0 absent) but no final grade is issued. Record pending status separately.

**Formula:** earned points = sum(weight × level / 2). Each level must be 0, 1 or 2. For all eight dimensions available, maximum = 100. Suggested threshold ≥80/100 **and all applicable mandatory A01–A08 or B01–B08, P/G gates, veto checks and fresh independent replay pass**. Do not pool A and B scores. Do not round a score upward to pass. Show earned, available, normalized score and status. Evidence may support more than one dimension when it establishes distinct competencies; award each dimension’s points only once. Do not sum subcriterion points or add bonus points. All eight dimensions contain mandatory skills, so no full dimension N/A is expected in this design. For a future approved genuinely optional scored item, record its earned/available points and normalize only per a preapproved policy: 100 × earned / available, with positive denominator, unchanged required gates and explicit exception. Do not remove mandatory dimensions or invent bonus points.

### 6.1 Worked scoring examples (illustrative calculations only)

| Dimension | Weight | Example level | Earned |
|---|---:|---:|---:|
| D01 | 10 | 2 | 10 |
| D02 | 15 | 2 | 15 |
| D03 | 15 | 2 | 15 |
| D04 | 10 | 1 | 5 |
| D05 | 10 | 2 | 10 |
| D06 | 15 | 2 | 15 |
| D07 | 15 | 2 | 15 |
| D08 | 10 | 2 | 10 |
| Total | 100 | | 95 |

Suppose D04=1 because required SSH was unavailable. Score = 95, A05 or B relevant live gate BLOCKED/PENDING; **not accepted**. If all mandatory evidence independently passes and a supporting-quality gap alone yields 95, the project may meet the proposed threshold after rubric approval. If all mandatory rows pass but D02, D03 and D06 each score level 1 for supporting-quality gaps and all other dimensions score 2 (100 − 7.5 − 7.5 − 7.5 = 77.5), the proposed threshold still fails; improve quality and reassess. If all dimensions reach 2 and a credential leak is discovered, score 100 is not acceptance: V03 veto. Hypothetical optional normalization only (not active here): 72/90 × 100 = 80; removing a mandatory item to achieve 80 is prohibited. None are learner results.

### 6.2 Performance calculation checks

The assessor recomputes the project measurements from raw evidence rather than rating a chart by appearance. Define accepted/completed record count and wall duration, scope, units, denominator and comparison conditions before scoring. Examples only: 60 records / 3 s = 20 records/s; 4 MiB / 2 s = 2 MiB/s = 16,777,216 bit/s; 3 failures / 100 attempts = 3%; (2.4 − 1.8) / 2.4 × 100 = 25% elapsed-time reduction for the same work; 2.4 / 1.8 = 1.33× speedup (rounded). A missing measurement is unavailable, not zero. A changed workload, quota, namespace or sampling window can invalidate comparison. Apply the original projects’ metric definitions and preapproved tolerance, not an invented universal performance target. Review raw records and independently reproduce arithmetic. Report hypothetical and supplied figures separately from actual measurements.

## 7. Acceptance decision and reviewer procedure

1. Identify rubric/project version and admitted environment; verify pre-registered requirements and upstream prerequisites. Do not assess dependent live tasks if authorization/recovery is missing.
2. Inspect artifacts, source/input contract, architecture, manifest and test records. Check provenance and independent oracle; confirm evidence is appropriate for actual scope.
3. Observe or independently replay positive and negative cases under agreed limits. Check actual content, statuses, source/old output preservation, expected access boundary and cleanup. Require actual remote and recovery evidence where mandatory. For B check case coverage, competing hypotheses and independent recovery; uncertainty is valid when supported but not a substitute for mandatory live recovery demonstration.
4. Verify evidence labels and independence with fresh variant/teach-back; no complete solutions provided before attempt. Check holdout integrity and reviewer identity. Retain original failed evidence.
5. Mark every subcriterion and aggregate each mandatory row: any observed violation => FAIL; otherwise any required blocked/unattempted part => BLOCKED/PENDING (record partial progress); otherwise incomplete evidence/assisted => PARTIAL; all required parts independently met => PASS. Optional N/A is tracked only for optional elements.
6. Check V01–V07 and upstream gates independently. Score dimensions and record supporting quality deficiencies. Do not change acceptance policy to suit results.
7. Issue separate project decision and remediation actions. If multiple conditions coexist, record all, prioritizing containment for safety/security/evidence breaches.

| Decision | Conditions |
|---|---|
| Accepted / PASS | Approved rubric; required prerequisites, mandatory rows, all veto checks and fresh independent work PASS, proposed score ≥80; no unresolved mandatory gap |
| FAIL / requires remediation | Observed mandatory violation, unresolved veto, or score below approved threshold after complete review |
| PARTIAL / requires reassessment | Mandatory independent evidence incomplete or guided-only; no acceptance |
| BLOCKED/PENDING / readiness cannot be verified | Missing required environment, assessor, approved contract, gate or evidence; not a pass, even with high provisional score |
| N/A | Optional element only, approved before work, rationale and alternative documented; not overall project acceptance |

A and B must each be accepted. Project documentation completion, guided run, independent implementation, functional correctness and independently verified competence are separate facts. The later CLI/Bash practical examinations and incident assessment are distinct from this rubric; their outcomes are not inferred from A/B acceptance. Engineering-role checklist and transition plan consolidate all required module results, not this score alone. Until all applicable mandatory stage requirements pass, do not claim progression readiness. The next discipline is `02-Python Programming & DSA/`; do not certify professional AI/SRE/MLOps/DevOps roles.

## 8. Reusable assessment records

Fill using actual observations only. Keep these records private where necessary; use the scheduled portfolio/runbook template to organize sanitized exports. Blank fields mean pending, not success.

### 8.1 Pre-assessment contract

| Field | Value / evidence ID |
|---|---|
| Project A/B, attempt and rubric/project versions | |
| Learner/reviewer, date/time, independent work policy | |
| Upstream G/P gate record and A handoff for B | |
| Approved environments, users, host aliases, private paths | |
| Tool versions, dependency provenance, permitted references | |
| Fixture/holdout version and evaluator-only oracle location | |
| Scope, data contract, resource caps, stop/rollback plan | |
| Applicable live requirements and optional exceptions | |
| B scenario coverage plan and baseline contract | |
| Approved threshold and scoring policy | |
| Reviewer approval / unresolved conflict | |

### 8.2 Mandatory subcriterion evaluation (repeat for every subcriterion)

| Field | Value |
|---|---|
| Requirement/subcriterion ID and competency | |
| Upstream module/lesson/lab/project path | |
| Approved expected behavior / oracle | |
| Evidence ID(s), provenance, class, assistance | |
| Actual observation / status / scope / units | |
| Verification method, independent replay and reviewer | |
| Outcome PASS/FAIL/PARTIAL/BLOCKED/PENDING | |
| Severity and associated veto (if any) | |
| Remaining limitations, targeted remediation | |
| Reassessment fixture, date, evidence IDs and decision | |

### 8.3 Mandatory row ledger

| A row | Status / IDs / reviewer | B row | Status / IDs / reviewer |
|---|---|---|---|
| A01 | Pending | B01 | Pending |
| A02 | Pending | B02 | Pending |
| A03 | Pending | B03 | Pending |
| A04 | Pending | B04 | Pending |
| A05 | Pending | B05 | Pending |
| A06 | Pending | B06 | Pending |
| A07 | Pending | B07 | Pending |
| A08 | Pending | B08 | Pending |

Use separate attempt records; B is not scored from A evidence alone. Link subcriterion forms for each row. Record V01–V07 individually, prerequisite status, scope and reviewer resolution.

### 8.4 Weighted score ledger (copy separately for A and B)

| Dimension | Weight | Level 0/1/2 or pending | Earned | Evidence and rationale |
|---|---:|---|---:|---|
| D01 | 10 | | | |
| D02 | 15 | | | |
| D03 | 15 | | | |
| D04 | 10 | | | |
| D05 | 10 | | | |
| D06 | 15 | | | |
| D07 | 15 | | | |
| D08 | 10 | | | |
| Total | 100 | | | |

Record earned/available, normalized score if applicable, threshold, provisional/final designation, mandatory decision, veto results, optional exceptions, reviewer and date. If not approved or not assessed, leave final score pending.

### 8.5 Gap, remediation and reassessment record

| Gap ID | Requirement and severity | Failed/missing evidence | Exact revision path | Guided practice | Independent new test and oracle | Owner/review date | New evidence/outcome |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Prioritize safety/security/evidence breaches and blocking prerequisites, then mandatory correctness/recovery, then supporting quality. Revisit only relevant lessons and labs. Restore environment first; never repeat unsafe fault. Use a different fixture, path, configuration or incident with the same competency and pre-agreed oracle. Record failed and new attempt versions. Recheck dependent outputs/gates if a script, input, manifest, environment or recovery procedure changed. Reviewer closes each gap based on actual independent evidence; stale evidence must be revalidated. Preserve history; no post-hoc relaxation of threshold or original requirement.

### 8.6 Final acceptance record

- Project and attempt/version:
- Reviewer and verification mode (observed / independent replay / self-review limitation):
- Admission/upstream gate status and evidence:
- All mandatory row outcomes and evidence register:
- V01–V07 resolutions:
- Optional exceptions / analytical versus live capabilities:
- Weighted score and applicable policy approval:
- Independent replay/defense evidence:
- Remaining gaps and remediation/reassessment:
- Acceptance decision and rationale:
- Handoff version and next required assessment:

## 9. Reviewer calibration and learner mastery check

Before formal use, two reviewers where feasible score the same safe pilot artifacts using the rubric independently, compare row decisions, evidence and ratings, resolve ambiguous descriptors without changing the current attempt's contract, and version future clarifications. If only one reviewer, perform a documented second review and disclose limitation; not a substitute for measured inter-rater agreement. Pilot should include correct output, malformed input, blocked remote capability, guided-only work, verified rollback, missing provenance and a high-score veto case. No learner grade from calibration. Retain evaluator-only fixture/oracle separately.

Explain independently: why a checksum is not a semantic oracle; why HTTP 200 or process restart is not recovery; why a mock workload does not prove real inference; why missing GPU hardware differs from missing required SSH; why a high score cannot override an authorization or integrity veto; how a fresh variant and independent evidence demonstrate competence. Practice calculating a score from arbitrary levels and explain which gates still matter. Do not attempt an unsafe scenario to obtain evidence.

**Exit:** You can apply the rubric to both actual capstone evidence sets, reproduce at least one mandatory test per project in admitted conditions, justify each status and score, identify exact gaps and explain acceptance versus stage readiness. Mastery remains pending until assessed. The final module-wide decision belongs to the readiness and transition documents, not this rubric alone.

## Appendix A — Exact upstream revision paths

Paths below are relative to `02-Linux_Fundamentals/`; use the actual approved files and their prerequisite/acceptance contracts. The preceding project documents contain broader exact lesson and artifact maps. These references are targeted revision bundles, not instructions to reread every file. Choose the specific relevant item and record it in the gap ledger. For each module, consult its actual `README.md`, `Labs/README.md`, `Projects/README.md`, `Projects/project-acceptance-criteria.md`, and `mastery-assessment.md` where present. The inventory does not establish instructional body content.

### R0 — 00-Stage-1-Overview

- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`
- `00-Stage-1-Overview/README.md`

### R1 — 01-Linux-Fundamentals-and-Command-Line

- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/01-terminal-navigation-and-help-scavenger-hunt.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/02-safe-file-operations-in-a-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/06-bash-arguments-conditions-loops-and-functions-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/02-interactive-dataset-file-organizer-with-safe-bash.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`

### R2 — 02-Linux-Filesystem-and-System-Administration

- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/03-disk-capacity-and-inode-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/05-package-installation-and-repository-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/06-systemd-service-status-and-journal-investigation.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/07-scheduled-job-with-cron-or-systemd-timer.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`

### R3 — 03-Linux-Text-and-Data-Processing

- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md`
- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`
- `03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `03-Linux-Text-and-Data-Processing/Labs/01-search-and-filter-source-and-log-files.md`
- `03-Linux-Text-and-Data-Processing/Labs/02-regex-and-sed-redaction-on-synthetic-data.md`
- `03-Linux-Text-and-Data-Processing/Labs/03-awk-aggregation-and-sort-deduplication.md`
- `03-Linux-Text-and-Data-Processing/Labs/04-safe-batch-processing-with-spaces-in-filenames.md`
- `03-Linux-Text-and-Data-Processing/Labs/05-csv-validation-and-quoted-field-correctness.md`
- `03-Linux-Text-and-Data-Processing/Labs/06-json-and-jsonl-transformation-with-jq.md`
- `03-Linux-Text-and-Data-Processing/Labs/07-compressed-log-streaming-and-volume-analysis.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`
- `03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md`

### R4 — 04-Linux-Networking-and-Remote-Server-Management

- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/01-interface-route-and-dns-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/02-localhost-port-and-http-endpoint-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/03-http-status-headers-timing-and-tls-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/04-ssh-key-and-host-verification-in-local-vms.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/06-ssh-tunnel-to-private-local-demo-service.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/07-remote-session-reconnection-and-job-recovery.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/08-controlled-network-latency-and-packet-capture-lab.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/01-secure-remote-linux-engineering-workstation.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`

### R5 — 05-Linux-Performance-Monitoring-and-Troubleshooting

- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/03-process-tree-signals-and-graceful-job-cleanup.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/05-trace-owned-process-and-correlate-log-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

## Appendix B — Module navigation and handoff

- [Module README](../README.md) — orientation and assessment sequence (scheduled).
- [Portfolio evidence and runbook template](08-portfolio-evidence-and-runbook-template.md) — evidence register and operational records (scheduled).
- [Command-line practical examination](../SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md) — separate CLI assessment (scheduled).
- [Bash scripting practical examination](../SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md) — separate script assessment (scheduled).
- [Incident diagnosis and evidence review](../SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md) — separate independent diagnostic assessment (scheduled).
- [Engineering role readiness checklist](../SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md) — consolidate actual foundational competencies (scheduled).
- [Next-stage transition and revision plan](../SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md) — final evidence-based progression decision (scheduled).

Read rubric and evidence template before assessed projects even though the original inventory lists projects first. Do not change filenames or directories. Formal acceptance requires approved versions and actual evidence.
