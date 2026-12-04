# Portfolio Evidence and Runbook Template

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC01-Integrated-Capstone-Projects-and-Evidence/`  
**File:** `08-portfolio-evidence-and-runbook-template.md`  
**Version:** 0.1 · 4 December 2026 · reviewed candidate; approval pending. All learner records remain unfilled.

## 1. Purpose and learning outcomes

Engineering evidence is a record that allows someone else to check a claim. A portfolio describes the problem, design, implementation, results and limitations; an operational runbook tells an authorized operator how to execute, verify, investigate and recover a workflow; an incident report documents a particular event. A project README provides orientation and entry points, while learning notes record your understanding and gaps. These documents refer to the same evidence rather than duplicate raw logs or replace actual verification with screenshots.

Use this template for both [Capstone A — data-to-AI operations](01-end-to-end-linux-data-to-ai-workload-operations.md) and [Capstone B — multi-host troubleshooting](02-multi-host-troubleshooting-and-recovery-simulation.md), before implementation, during execution and after independent review. Apply the [capstone acceptance rubric](07-capstone-acceptance-rubric.md) independently. This is a documentation and evidence framework, not another capstone, an answer key, or an alternative grading scheme. Its record identifiers and organization are proposed conventions; do not change approved upstream gates or acceptance criteria. A documentation draft is not proof of work.

By completing this file's practical activities you should be able to plan evidence collection before execution, trace claims to versioned artifacts, separate expected and observed outcomes, capture scoped command and measurement records, write replayable runbooks, document investigated incidents with uncertainty, protect sensitive information, and support a reviewer in independently reproducing a bounded operation. Explain any submitted claim and its limitations without relying on a generated explanation. These practices support software, data, DevOps, SRE, platform, backend, ML/MLOps, AI infrastructure and AI application engineering; this stage does not certify professional or production competency.

## 2. Prerequisites, navigation and usage sequence

Read the Module 00 admission, safe-command policy, official reference register, progress and role map. Reuse the prior modules' actual approved README, learning notes, labs, projects, acceptance criteria and mastery assessments when available. The roadmap and original tree establish intended coverage, not actual completion. Consult R0–R5 in rubric Appendix A and the exact dependency registers in both capstones. Carry forward all 39 upstream lab and 15 project records and their applicable gate evidence without unnecessary duplication. A stale or guided-only artifact needs targeted fresh verification. B formal acceptance requires A acceptance; preparation may occur only within admitted scope.

| Module | Evidence to reuse, with provenance | What to revise if evidence is insufficient |
|---|---|---|
| 00 | G1–G8, authorization, tool matrix, lab and recovery plan | R0; confirm actual applicable gate policy |
| 01 | CLI transcript, workspace bootstrap, safe file organizer, job runner, Bash tests | R1; status, quoting, cleanup, negative tests |
| 02 | Permissions/ACL, inventory, service/schedule evidence, backup/restore | R2; effective access, trusted software, capacity, safe restoration |
| 03 | Data contract, ETL, logs, parser tests, manifests | R3; semantic validation and previous-good protection |
| 04 | Authorized topology, SSH trust, verified receipt, session and endpoint checks | R4; access boundaries, actual transfer and recovery |
| 05 | Baselines, scoped monitoring, bottleneck reports, incidents and remediation | R5; measurement units, context and recovery tests |

P0–P6 and applicable upstream mastery gates remain separate from portfolio quality. Record each actual result, including unavailable approved source bodies. Do not perform live work until its safety prerequisites are met.

### 2.1 Progressive documentation workflow

1. Revise prerequisite artifacts and classify what each can prove. In guided practice, copy these blank forms and try the small unrelated example in §10.
2. Before an independent attempt, agree scope, requirements, versions, permitted references, budget, test oracle and evidence plan with the evaluator. Keep holdout fixtures/answers in a separate evaluator-controlled location.
3. While implementing, collect a minimal record at each decision, test, state transition and failure. Capture the true status immediately; preserve relevant pre-change evidence.
4. After implementation, verify functional outcomes with a distinct oracle, check integrity and recovery, then write the runbook and report from the evidence, not from recollection.
5. Reproduce the documented operation on a fresh approved fixture/environment. Record differences and any assistance. Have the reviewer inspect, interview and test independently.
6. Resolve gaps, re-evaluate dependent claims after changes, prepare sanitized exports and attach the rubric decision. Only a separately authorized review can close mandatory gates. A failed or blocked requirement remains visible.

## 3. Evidence architecture and storage policy

### 3.1 Information flow

```text
Pre-agreed requirement + independent expected outcome
                    |
             authorized lab run
                    |
       bounded observations / test results
                    |
    private evidence + versioned source + manifest
                    |
          register: IDs, context, outcomes
           /                          \
  reviewer replay + acceptance     sanitized export review
           |                          |
      rubric decisions           portfolio / runbook
           |                          |
      gap and reassessment       scoped public claims only
```

A claim points to one or more evidence IDs, which point to actual artifacts and verification methods. A requirement may have several evidence items and an evidence item can support multiple distinct claims; do not count the same rubric dimension multiple times. Preserve attempt history; supersede a record rather than silently overwrite it. Keep sensitive materials out of collection whenever possible, not merely out of publication.

### 3.2 Suggested private learner workspace (not curriculum-tree additions)

```text
capstone-workspace/                 # approved private root, ordinary test user
  input/                            # protected original synthetic fixture(s)
  scripts/                          # reviewed versioned learner scripts
  config/                           # non-secret configuration
  runs/<run-id>/                    # unique admitted attempt
    stage/                          # bounded staging
    results/                        # verified run outputs
    logs/                           # necessary scoped synthetic logs
    evidence-private/               # restricted original records
  published/                        # private validated result, not public website
  backup/                           # independently tested restoration copy
  report-sanitized/                 # reviewed exports only
    portfolio.md                    # copy section 5
    evidence-register.md            # copy section 6
    runbook.md                      # copy section 7
    incident-report.md              # copy section 8 for each applicable case
    acceptance-record.md            # rubric results and evidence links
```

Names in angle brackets are placeholders, not shell arguments. This is the shared capstone workspace convention, not a request to create additional curriculum files. Use private filesystem directories owned by the test account; verify intended modes (private directory 0700, ordinary private data files 0600 as appropriate), umask, ACL/MAC and parent traversal. Do not assume Windows-mounted files in WSL honor Linux mode semantics. Separate the reviewer-only holdout and credentials entirely; do not put private keys, tokens or real customer data in this tree. An approved reviewer may use scoped access to necessary originals without copying them into public exports.

### 3.3 Safety, budget and evidence retention

Use O/W/N/P/X classifications from the two project files: observational; owned workspace write; authorized network operation; explicitly admitted privileged guest change; prohibited. Before any state change, confirm actor, exact target, expected effects, stop limit, preflight, backup, rollback, verification and cleanup; P requires approved disposable guest, administrator and recovery console. Never run untrusted logs or supplied configuration as shell code. No public exposure, trust bypass, broad deletion or process signalling, uncontrolled resource stress, production changes or actual resource exhaustion. Stop and escalate if authorization or identity is uncertain, or real harm is possible.

Keep the parent projects' proposed caps: ≤1 MiB/input, ≤1,000 rows, ≤16 MiB generated artifacts/logs and transfer per run, one lightweight worker, ≤30 s/workload run, planned ≤128 MiB footprint, ≤10 one-second samples, one transfer at a time to admitted peers, ≤5 s/request and ≤10 requests per case. These are design ceilings, not enforced guarantees. Confirm actual entitlement, free space, memory headroom and appropriate limits before running. Stop collection before exceeding approved evidence storage; record sampling/truncation and keep essential observations, not silent loss. Plan aggregate storage separately for multiple attempts, backups and exports. No paid service/GPU purchase required. Use supported local tools; absent systemd, sysstat, SSH, compatible GPU or isolated second host means document actual limitation, not privilege escalation or invented output. Supplied metrics can support reasoning only.

Agree retention with mentor before capture: purpose, access roles, private retention deadline, evidence-review date, authorized deletion/cleanup method and minimal export fields. Retain failed attempts and approved originals while review is open; when no longer required, dispose only of explicitly owned artifacts according to policy. If sensitive information was accidentally collected, restrict access, notify owner, revoke/rotate affected credentials through approved processes and follow authorized evidence handling; do not distribute the original or silently erase the incident. Never promise secure erasure from a simple file deletion or redaction alone.

## 4. Evidence language, identifiers and credibility

### 4.1 Classification (reuse the rubric labels)

| Class | Meaning | What it can establish |
|---|---|---|
| E-LIVE-I | Independent live execution in admitted lab, verified by observer or fresh independent replay | Eligible for scoped demonstrated live capability |
| E-LIVE-G | Guided/copied live demonstration | Practice; not independent mastery |
| E-LIVE-A | Author-side controlled test | Example behavior only; not learner competency |
| E-DOC | Versioned documented behavior | Theory/source support |
| E-CALC | Derived calculation from specified inputs/units | Arithmetic, not measurement |
| E-ILL / E-SIM | Illustration / simulated incident, data or workload | Analytical or simulation scope only |
| E-SUPPLIED | Supplied artifact, trace, fixture, screenshot, script or measurement | Independent analysis possible; no authorship/live collection claim |
| E-EST | Estimated budget, time or capacity | Planning only |
| E-HYP / E-VER | Testable hypothesis / scoped finding supported by test | Hypothesis is not a verified cause |
| E-PENDING | Missing, unavailable, unattempted or unverified | No required mastery credit |

Record separate dimensions: execution provenance (live/guided/author/supplied), data/workload/incident nature (synthetic/mock/simulated/real), assistance, and finding status. For example, independent execution of a mock may be E-LIVE-I for a Linux operation and E-SIM for the workload's model behavior. It cannot support a real model-training claim. A supplied trace may be independently analyzed without being live collection. Actual live two-VM recovery is lab evidence, not production exposure.

Keep workflow state (`not started`, `in progress`, `completed documentation`) distinct from acceptance: PASS, FAIL, PARTIAL, BLOCKED/PENDING or approved N/A. PASS requires suitable independent evidence and the rubric oracle, not an output file or a zero status. A correct negative test may return nonzero. N/A is only for genuinely optional elements approved before assessment; no mandatory live or safety gate waived. A missing record is not a pass or proof of wrongdoing.

### 4.2 ID and version conventions

Proposed format: `A-R02-E03` (project A, run 02, evidence 03); `B-R01-E04` for B. A case ID (such as `B-CASE-02`) is a separate field. Rubric identifiers such as `A05.b` are not evidence IDs. Use unique evidence IDs, explicit record version, attempt ID and supersedes link when correcting; never reuse an ID for different bytes. Cross-reference both prior and replacement attempts. Distinguish report/version identifiers from tool versions, fixture hashes, script/config digests, test oracle revision and evaluator identity. A digest is a byte fingerprint, not proof of author, authorization, semantic accuracy or immutable storage. Keep trusted reference digests separately under appropriate access; a changed file plus changed manifest can otherwise appear consistent.

## 5. Copyable portfolio evidence template (one per project)

Copy the following sections into the private portfolio record, then export a sanitized version only after review. Blank fields mean pending; never invent observations. Use actual artifact paths relative to the approved workspace, and link by evidence ID instead of including confidential raw output.

### P01 — Identity, problem and scope

- Project title / A or B / exact curriculum path:
- Portfolio version / attempt / run and case IDs / date UTC:
- Author / permitted collaborator / reviewer role / verification mode:
- Learning objectives and related upstream gates (P0–P6, G and module-specific):
- Engineering problem / operational impact or intended benefit:
- Scope, exclusions, assumptions and authorization reference:
- Workload type (mock/simplified/real), environment type, simulated versus actual activities:
- Independent work policy / supplied artifacts / assistance declaration reference:

### P02 — Requirements and architecture

| Requirement and subcriterion | Functional/nonfunctional objective | Expected result/oracle revision | Constraint / safety boundary | Evidence IDs | Status |
|---|---|---|---|---|---|
| | | | | | pending |

Describe components, dependencies, data/control flow, publication boundary, trust boundaries, failure points and recovery path. For A include dataset, runner, staged/validated artifacts, worker and observation. For B include separate A/B roles, service, network path, access and recovery console. Draw actual admitted topology using aliases and no real secrets or unnecessary private addresses. Mark planned versus deployed components. Record diagram version and confirm against actual scoped observations. An architecture diagram describes design; it is not proof of deployment.

### P03 — Environment, dependencies and workspace

| Host alias/context | OS/distribution/kernel/shell/arch | CPU entitlement / memory / storage / GPU visibility | User/permission scope | Tool/version/provenance | Capability or limitation |
|---|---|---|---|---|---|
| | | | | | pending |

- Actual lab admission and approval record; network scope and independent host trust reference:
- Workspace layout, ownership, modes/effective access, environment variable names and non-secret values only:
- Supported environments / dependency installation authorization / trusted package origin:
- Approved resource cap, actual capacity/headroom, cost ceiling and stopping conditions:
- Backup/restore and recovery console reference; credential lifecycle owner (no secret values):

### P04 — Implementation, input and artifact contracts

- Input format, encoding, line ending/record boundary, schema/header and semantic constraints:
- Synthetic data origin/generator revision, input size, source digest and expected counts/ID set:
- Validation, rejection/quarantine, duplicates, stable order and independent expected output:
- Script/config version and provenance; dependencies and reviewed interface (arguments, status, stdout/stderr):
- Pipeline stages and failure detection; staging/publication rule; source preservation and cleanup:
- Authorized transfer paths, source/receiver integrity verification, partial recovery/session persistence:
- Workload configuration, run/stop procedure, output contract and expected ID coverage:

| Decision ID | Alternatives | Selected approach and why | Trade-offs (correctness/security/cost/complexity/portability) | Evidence / unresolved assumption |
|---|---|---|---|---|
| | | | | |

### P05 — Testing, performance and recovery

Link the test matrix, command records, measurements and artifact manifests from §6. Include positive/negative cases, independent expected values, safe failure handling, before/after observations, recovery and regression evidence. For B link each case's §8 report. Separate transport success, command status, application behavior, semantic output and recovery status. For A describe verified old-good preservation, interrupted transfer recovery and independent restore; for B describe actual vs proposed remediation, alternative hypotheses and A/B independent checks. Do not mark missing environment-dependent tasks complete. Include security and privacy review plus actual cleanup outcomes.

### P06 — Results, reproducibility and limitations

| Claim ID | Precisely scoped claim | Required evidence IDs and oracle | Independent verification mode | Limitations / status |
|---|---|---|---|---|
| | | | | pending |

- Reproduce from fresh approved workspace: runbook version, inputs, reviewed scripts/configs, actual tool versions, expected output and negative test:
- Exact same-fixture replay / fresh variant (holdout) / differences in volatile metadata:
- Verified outcomes, failed tests, blocked capabilities, open gaps and residual risk:
- Reviewer decision under rubric / mandatory gate states / proposed or approved scoring policy:
- Learning reflections and next revision/reassessment:
- Public summary limited to verified lab scope; no real production, employment or certification claim:

### P07 — Independent implementation declaration (learner fills after work)

- Which parts did I design, write, test and explain independently?
- Which scripts, data, examples or solutions came from others/AI; when, why, version and what was changed?
- Which phases were guided or assisted, and which occurred without AI-generated commands, scripts or diagnostic solutions?
- How were inherited artifacts independently reviewed and revalidated?
- Which fresh variant and technical defense support my independent capability?
- What cannot be independently verified, and what did the reviewer actually observe?
- Learner declaration / date / reviewer acknowledgement (not prefilled):

## 6. Evidence register and reusable observation forms

### 6.1 Master evidence register

One row per distinct evidence item; split wide tables into linked detailed cards if necessary. `pending` is a placeholder, not an observation.

| Evidence ID/version | Requirement/subcriterion | Description/type | Host/context and run/case | UTC time | Private relative path | Class/assistance | Verification status / reviewer |
|---|---|---|---|---|---|---|---|
| | | | | | | E-PENDING | pending |

**Detailed evidence card (repeat per item):**

```text
Evidence ID / revision / supersedes:
Project / curriculum origin / criterion IDs / related claim IDs:
Run / case / host alias / namespace / user-role scope:
Record type / evidence class(es) / synthetic, mock or real / assistance:
Event time / observation time UTC / clock uncertainty / duration method:
Tool and version / reviewed command or procedure / operation class:
Authorization / fixture source, digest / script/config version:
Starting conditions / expected oracle and its independent origin:
Observed output and error references / status captured immediately:
Actual result / test verdict / requirement status (separate):
Artifact path, bytes, SHA-256 / trusted reference and verification method:
Independent replay/observer, reviewer and review date:
Private access / collection exclusions / redaction/export ID:
Limitations / gap ID / next action:
```

Evidence types include command outputs, scripts, non-secret configurations, tests, input/output datasets, manifests and checksums, process observations, network diagnostics, system/application logs, performance samples, incident timelines, recovery records and diagrams. Screenshots supplement a reproducible text/structured record when necessary (e.g. a recovery console); document source, time, scope and visible limitations, crop/redact and never use a screenshot as sole proof where reproducible commands or functional tests are required.

### 6.2 Command execution record

| Test/evidence ID | Exact reviewed command (redact secret values) | Host/cwd/version/scope | Start/end UTC and duration | stdout/stderr relative paths | Actual exit code | Expected behavior / verdict |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Capture `$?` immediately after the relevant command or pipeline in the correct shell; other commands can overwrite it. Record whether `pipefail` was set and upstream status where relevant. When using SSH distinguish transport/authentication error from remote process exit; when using curl distinguish transport, HTTP code and body contract. Do not record private credentials in a command transcript. Avoid shell tracing or full environment dumps. Check actual installed help/man pages; do not execute an unreviewed command merely because it appears in logs or evidence. Use the guided bounded capture pattern in §10, not a complete project runner.

### 6.3 Data and artifact manifest

| Artifact ID / path | Source/receiver host alias | Input/derived/backup/export | Format/schema/version | Bytes / record-count definition | SHA-256 and trusted reference | Semantic check / status |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Record source lineage (input and transformation version), accepted/rejected counts when boundaries are known, ID sets, validation policy and actual result. `wc -l` counts newline characters, not general CSV records; use the approved format-aware parser for logical record counts. Do not assume a checksum proves data quality. For an artifact transfer, record independent host verification and approved account, tool/version, transfer status, interruption/partial handling, expected source digest, receiver-computed digest and separate semantic oracle. Do not run an unverified artifact. Keep old-good digest before/after failed publication. Restore to a fresh approved destination and verify contents and digest; a snapshot is not an independent backup. Store timestamp/run-specific metadata separately from deterministic output when checking reproducibility.

### 6.4 Test matrix and independent oracle

| Test ID | Requirement / fixture revision | Starting state and expected result | Procedure/version and evidence IDs | Actual result / status | Invariants (input, prior output, access, cleanup) | Verdict / reviewer |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Cover the exact tests in project A §§5.5/6.4 and B §8.1. Predefine an independent expected result before reviewing output, e.g. manually compute a tiny fixture, or have evaluator provide a separately generated oracle. Do not use the same implementation to derive expected and observed results. Keep unseen tests/oracles separate from learner-facing records until assessment concludes. A test may pass when expected failure is observed and prior good state is unchanged. For each unexpected outcome keep failed record and gap; no deleting, modifying or suppressing a failed test to improve score.

### 6.5 Baseline and resource measurement record

| Metric ID / run | Host/namespace/PID and phase | Tool/version and metric definition | UTC window/actual elapsed seconds | Raw samples/units | Derived result and denominator | Limits, variability, overhead, unavailable reason |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Keep workload, input size, successful records, concurrency, tool/version, CPU entitlement/cgroup scope, warm/cold cache conditions and sampling intervals comparable. Distinguish process CPU from host utilization; memory allocation from pressure and available memory; disk free blocks from inodes; interface traffic from application bytes; accelerator memory allocation from utilization. Record which metrics were genuinely supported, not zero for missing. Log event clock and monotonic elapsed duration separately where available. For a throughput comparison use actual successful records per measured wall seconds. Use before/during/after evidence, repeated bounded runs and declared units; don't infer root cause from one high metric.

Illustrative arithmetic (E-CALC, not measured): 60 completed records / 3 s = 20 records/s; 4 MiB = 4,194,304 B; 4 MiB in 2 s = 2 MiB/s = 16,777,216 bit/s. For equal work, reduction from 2.4 to 1.8 s = 25% elapsed reduction, speedup = 2.4/1.8 = 1.333…×. If inputs or scope differ, do not claim a speedup; repeat safely or report incomparable. Record precision and variability, not fabricated benchmark percentiles.

### 6.6 Artifact reuse and independent replay

| Dependency/source path | Version/digest and prior status | Author/assistance | Contract and security review | Fresh positive/negative test evidence | Changes and revalidated dependencies |
|---|---|---|---|---|---|
| | | | | | |

| Replay ID | Reviewed input/config/script versions | Fresh environment / evaluator variant | Expected versus actual logical result | Digest / functional / negative checks | Assistance / observer / limitations | Verdict |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Inspect reused code before execution, preserve old version, use a private adapted copy, check interfaces and review dangerous commands, paths and provenance. Treat a supplied script as dependency, not authorship. Repeat on a fresh fixture and document volatile metadata separately. An independent reviewer observes or reproduces a run with their own admitted identity and scoped lab access; do not share credentials. Self-replay is valuable but label absence of independent evaluator/holdout. Do not claim E-LIVE-I without satisfying its actual conditions.

## 7. Operational runbook template (copy per workflow)

A runbook should let an authorized operator perform a task safely without guessing. Keep it version-matched, tested on the stated environment and limited to approved targets. It is not a list of universal commands or a script that automatically repairs every symptom.

### RB01 — Identity, ownership and operating contract

- Title / workflow and project ID / runbook version / author / owner / last review / next review:
- Purpose, audience, supported environments, exclusions and dependencies:
- Architecture and component roles / approved host aliases, paths, endpoints and services:
- Input schema/limits, output contract, normal status and independent oracle:
- Required tools/version/installation provenance, permission roles, approved access and credential retrieval procedure (never values):
- Resource cap, safety class, recovery console, backup/restore reference, escalation contact role:

### RB02 — Pre-execution and environment admission

| Check | Expected safe condition | Observation/evidence | If not met |
|---|---|---|---|
| Authorization/identity | exact lab role, approved host/path/process | pending | stop and confirm with owner |
| Workspace/input | private location, ownership/access, immutable input and digest | pending | stop; correct only approved setup |
| Dependencies | installed supported tool versions, trusted origin, actual service manager | pending | defer missing requirement or approved setup |
| Resource bounds | actual capacity, entitlement, budget and safe stopping | pending | reduce before assessment or defer |
| Remote trust | independent verified host identity, admitted account, approved bind/network | pending | stop on unexpected key or endpoint |
| Recovery | tested fresh restore, known-good state and console where needed | pending | do not begin risky change |
| Health and baseline | known-good functional oracle, comparable metrics and relevant clocks | pending | investigate before fault injection |

Document actual preflight commands, environment variables, configuration verification, private directory and version checks using the operation card below. Never use broad permissions, primary-host changes or unreviewed installs to pass an admission check.

### RB03 — Operation card (repeat for each reviewed step)

```text
Step ID / purpose / prerequisite IDs:
Operation class O/W/N/P; risk and expected state change:
Required authorization / exact target / execution user and context:
Reviewed command or procedure / tool version / placeholders explained:
Pre-execution checks / backup / restore point / console if required:
Resource and time bounds / supervisor / stop conditions:
Expected stdout/stderr, exit status and independent functional oracle:
Actual evidence IDs / failure conditions / status:
Safe cleanup / rollback / verification / escalation owner:
Conditions under which this step must NOT run:
```

Fill with your reviewed commands and scripts after independent implementation. Use this card for approved service startup/shutdown, dataset inspection/processing, script launch, staged output validation/publication, transfer and receiver check, workload/session management, routine health monitoring, and authorized recovery. Fixed aliases and paths must be resolved and checked before execution; never paste placeholder text or untrusted logs into a shell. Capture status and verify outcomes separately. For mutating steps, explicitly retain the known-good version and defined rollback; stop rather than proceed to a dependent step if a required check fails. Use bounded requests/timeouts and no uncontrolled retries; do not automate destructive remediation. For background jobs confirm identity, completion and scoped cleanup, not just launch success.

### RB04 — Routine execution and service health

| Workflow phase | Step-card IDs | Expected result and separate verification | Failure / stop condition | Evidence |
|---|---|---|---|---|
| Setup and configuration | | admitted actual context | | |
| Service start (if authorized) | | expected listener, semantic response | | |
| Input validation / transform | | independent count/values, prior source protected | | |
| Publication / artifact transfer | | source and receiver verified; no partial publish | | |
| Workload / remote session | | controlled launch, progress, job status/output | | |
| System / application health | | scoped metrics, expected response and operation | | |
| Completion / archive / cleanup | | valid output, no unrelated change, evidence retained | | |

For B include initial verified A/B baseline before approved scenario setup. For A include input validation, manifest, workload output coverage and replay. Report which steps are actually run or blocked. HTTP success alone is not application health; verify status and agreed body/representative operation. Systemd active state does not establish enablement or service correctness. A remote session staying alive does not establish job completion or crash recovery.

### RB05 — Monitoring and troubleshooting decision tree

```text
Observed failure -> confirm authorization and exact target
   | unsafe or uncertain -> stop / escalate
   | admitted -> scope impact and preserve relevant evidence
   |-- name/route -> network observations from relevant contexts
   |-- transport/listener -> bounded endpoint and ownership checks
   |-- trust/auth -> independent identity verification; stop on trust error
   |-- service/data -> status, logs, response and content oracle
   |-- workload/resources -> process progress, comparable scoped metrics
   -> at least two plausible hypotheses (incident cases)
   -> discriminating test; supported / rejected / unresolved
   -> minimal authorized action or escalation
   -> independent recovery and regression checks
   -> rollback/escalate if checks fail; record residual uncertainty
```

This is a diagnostic guide, not a universal sequence. Include actual symptom-specific diagnostic commands, expected observations, known failure modes and how to interpret them. Observe before mutation when safe; urgent authorized mitigation may precede complete evidence collection, but document why. Do not confuse correlation with causal proof. For a missing tool, collect alternative approved evidence or mark the observation unavailable. See the B project scenario families and M05 diagnostic lessons; keep unseen scenario causes out of this template.

### RB06 — Backup, change, recovery and escalation

| Change ID | Exact scope/risk/authorization | Known-good backup & independent restore test | Proposed action / actual action and diff | Functional, integrity, access and performance checks | Rollback trigger/procedure/status | Residual risk / owner |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Pre-change: preserve necessary evidence; verify authorized operator, actual target, known-good recovery copy, access continuity, resource limits and stop rule. If unknown or unsafe, escalate rather than weaken protections. Execute only the approved minimal action; record proposed vs actual and result. Post-change: rerun previously failing test and independent representative operation, verify source/receipt integrity and semantic results, authorized and denied access, comparable performance and regression checks. If failed, follow the reviewed exact rollback card with recovery access; independently verify restored baseline. If rollback fails, stop and escalate; a plan is not a demonstrated recovery. Record unresolved causes or temporary mitigation separately from durable correction.

Cleanup card: list exact owned processes, listeners, temporary paths, transfers, dummy credential lifecycle and retained artifacts; record stop/wait/closure, restoration status and independent check that unrelated resources were not touched. Do not use broad kill or recursive deletion of unspecified paths. Revoke lab credentials through authorized process when no longer needed, retain only required evidence. Escalate actual secret exposure, unexpected host, insufficient capacity, failed restore, lost access, evidence tampering or unsafe operation. Do not claim recovery on restart alone.

### RB07 — Reproduction, maintenance and change history

- Fresh approved replay steps with documented versions, trusted dependencies, synthetic input and same independent oracle:
- Expected same logical results and known variable metadata; negative case and actual evidence:
- Reviewer access procedure without sharing secrets; known environment limitations and blocked competencies:
- Triggers for revalidation: changed OS/tool/config/script/input contract, access policy, topology, fixture or recovery path:
- Maintenance owner, review frequency/date (agreed before use), stale record status and gap tracking:

| Version/date | Changed steps and reason | Affected criteria / risks | Reviewed retest and evidence | Owner/approval |
|---|---|---|---|---|
| | | | | pending |

## 8. Incident report and blameless postmortem template (one per case)

Use B01–B08 and the B project case bank; A controlled failures may use this form at appropriate scale. Do not expose evaluator-only fault causes or complete solutions before assessment. Distinguish incident simulation on admitted hosts, supplied diagnostic evidence, and actual execution. All sample fields remain empty.

### IR01 — Summary, scope and baseline

- Incident ID / project/version / run and scenario IDs / evidence nature:
- Detection time and reporting time UTC / start and recovery time if actually known:
- Affected and unaffected hosts, services, workloads and dependencies:
- Expected normal behavior / observed symptoms / known impact, limits and severity:
- Baseline and topology evidence IDs, permitted tools, authorization and resource constraints:
- Evidence collection priorities / pre-change preservation / escalation boundary:

### IR02 — Timeline and diagnostic observations

| Event/observation time UTC | Host and clock uncertainty | Request/job/process/unit correlation ID | Evidence ID / actual observation | What it establishes / what it does not establish |
|---|---|---|---|---|
| | | | | |

Identify event time versus collection time; record clock offset/uncertainty if available, log delay/rotation and relevant gaps. Do not infer strict order from similar timestamps across hosts. Use matching request or run IDs and relevant context. Missing logs are not proof of absence. Include only scoped relevant observations, exit codes, before/after configuration snapshots and metrics; omit private credentials and unrelated logs.

### IR03 — Hypothesis and evidence matrix

| Hypothesis ID | Plausible mechanism / predicted observation | Supporting evidence | Contradicting evidence | Safe discriminating test and scope | Actual result | Supported/rejected/inconclusive | Next action / uncertainty |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |

At least two plausible hypotheses per B independent case. Explain why selected tool/test distinguishes competing mechanisms; list unresolved uncertainty and what additional evidence is necessary. Keep symptoms, hypotheses, verified findings and contributing factors separate. If evidence cannot establish root cause, report that; avoid a forced conclusion.

### IR04 — Findings, remediation and recovery

- Verified findings (E-VER) and evidence-backed cause(s) if established; contributing factors and uncertainties:
- Alternatives considered / rationale for minimal remediation or escalation:
- Authorization, risk, pre-change evidence, backup, rollback and recovery access:
- Proposed vs executed action, exact authorized scope, change diff and actual status:

| Check | Before/failure evidence | After/recovery evidence | Independent oracle / relevant A/B vantage | Comparable units/conditions | Verdict/limitation |
|---|---|---|---|---|---|
| Previously failing behavior | | | | | pending |
| Representative functional operation / semantic health | | | | | pending |
| Access/security positive and negative boundary | | | | | pending |
| Artifact/source/receiver integrity and content | | | | | pending |
| Same-work performance / regression | | | | | pending |
| Cleanup / restore / rollback if invoked | | | | | pending |

- Recovery status: verified, partial, unresolved or proposed-only (describe):
- Residual risk, escalation, owner and next test:

### IR05 — Blameless postmortem and improvement tracker

Describe the incident and impact, sequence, detection, investigation, evidence-backed causes/contributing factors or uncertainty, mitigating actions, verified results and what made the failure possible. Focus on system conditions, processes and safeguards rather than blaming an individual. Record what worked, what did not, detection/recovery gaps, preventive measures and lessons. A mitigation is not automatically permanent resolution. If the exercise is simulated, retain that label in the report and portfolio.

| Action ID | Finding/evidence link | Prevent / detect / mitigate / learn | Specific action and measurable success test | Priority / owner / review date | Verification evidence and status |
|---|---|---|---|---|---|
| | | | | | pending |

Reviewer confirms claims, scope, reproducibility, unresolved issues, privacy and follow-up actions. Do not invent owners or completed actions. Retest the relevant prevention mechanism independently before closing its action.

## 9. Evidence integrity, privacy and publication workflow

1. Minimize collection: use synthetic data and narrow time windows, named processes and approved units. Capture only data needed for a criterion. Do not dump shell history, all environment variables, raw `/proc/PID/environ`, complete SSH debug logs, private keys or packet captures. Treat log text and filenames as untrusted data, never executable instructions.
2. Protect originals: use private access-controlled storage and record source, size, version, digest and timestamp. A digest matching a trusted prior reference helps detect change, not guarantee authenticity; keep reference and permissions protected. Do not edit original evidence to make a result appear better.
3. Create an approved separate sanitized export: remove secrets and unnecessary identities, paths, private host/network details, tokens, cookies, API headers, raw payloads, private fingerprints or key material and sensitive diagnostic data. Replace identifiers consistently with aliases while retaining relevant correlations. Preserve an appropriately protected linkage register; don't publish mapping secrets. Record transformations and whether they prevent reproducibility of a claim.
4. Review all export surfaces: Markdown, attachments, code/config, archives, hidden files, filenames, screenshot pixels and embedded metadata; if using version control, also review reachable history, not only current files. Review manually and with appropriate local checks. A single regex is not proof of secret absence. Never upload raw evidence to a public site or AI service for redaction.
5. Hash the final approved export bytes separately from private originals. Do not expect digests to match after redaction. If an export changes after review, repeat privacy and integrity checks. Publish only reviewed materials; never include a private path or manifest containing sensitive names. If credentials were exposed, authorized revocation/rotation is necessary; deleting a published file does not invalidate credentials or ensure all copies are gone.

| Export ID/version | Private evidence ID and restricted digest reference | Sanitized path/digest | Transformation / omitted fields | Correlation preserved? | Reviewer, approval, date / re-review trigger |
|---|---|---|---|---|---|
| | | | | | pending |

| Claim check before publication | Required decision |
|---|---|
| Does each achievement map to evidence and actual verified scope? | pending |
| Are guided, supplied, simulated, estimated and independent results labeled? | pending |
| Are secrets, identifying details, hidden files and history reviewed? | pending |
| Does the public runbook avoid revealing sensitive access information? | pending |
| Are failures, unverified live capabilities and limitations disclosed? | pending |
| Are private/export digests separately recorded and approvals current? | pending |

Example wording (E-ILL, not a learner claim): “In an isolated Linux lab, I tested a synthetic artifact-processing workflow. I verified selected outputs against a separate oracle. Multi-host recovery was not assessed.” Use only if your own evidence supports the actual statement; never copy illustrative claims as achievements. A polished report cannot substitute for independent execution.

## 10. Guided miniature example — evidence capture, not assessed capstone solution

Run only in a newly created, verified empty private scratch directory under the admitted lab, using a separate ordinary-user Bash process. No network, privileges, service change or real credentials. GNU Coreutils and Bash are required for the following example; confirm installed help and versions. The example writes only fixed synthetic filenames in the fresh directory, stays far below the shared cap, and does not implement either project. If setup, scope, write or verification fails, stop and retain relevant private evidence. Do not rerun setup over existing files. Review and remove only known owned practice artifacts after assessment, according to approved retention.

```bash
umask 077
printf 'blue\nred\n' > sample.txt || exit 1
sha256sum sample.txt > sample.sha256 || exit 1
if sha256sum -c sample.sha256 > check.stdout 2> check.stderr; then
    rc=0
else
    rc=$?
fi
printf '%s\n' "$rc" > check.status || exit 1
cat check.stdout check.stderr check.status
```

Expected (E-ILL): GNU `sha256sum -c` reports `sample.txt: OK` and status 0 for the unchanged file; separately verify the source contains the expected two lines in the expected order. A successful integrity check does not establish semantic suitability. For a separate negative exercise in that same verified scratch directory, make a known copy in a new private subdirectory, then change only the copy. Never modify original evidence or an unrelated file.

```bash
mkdir -m 700 trial-copy || exit 1
cp -- sample.txt trial-copy/sample.txt || exit 1
printf 'green\n' >> trial-copy/sample.txt || exit 1
if (cd trial-copy && sha256sum -c ../sample.sha256) > mismatch.stdout 2> mismatch.stderr; then
    rc=0
else
    rc=$?
fi
printf '%s\n' "$rc" > mismatch.status || exit 1
```

Expected (E-ILL): mismatch reported; GNU checksum command returns nonzero for changed copy. Confirm the original still verifies and that this expected failure is recorded as a successful negative test only after actual observation. If `cd` or another step failed, investigate; nonzero alone does not prove digest mismatch. The demonstration block itself may finish with status 0 after recording an expected failure because its last command writes the status file; the recorded checksum status is the one to evaluate. This capture pattern is not a production runner exit-status contract. Inspect the separate stdout/stderr, exact status and original bytes. No need to publish an invented checksum; generate actual digest on your own synthetic artifact.

| Illustrative record (not your result) | Expected | Actual / status | Class / limitation |
|---|---|---|---|
| DEMO-01, unchanged synthetic file | match, status 0, exact two lines | pending | E-ILL until run; guided if performed as shown |
| DEMO-02, altered scratch copy | mismatch and nonzero; original unchanged | pending | E-ILL until run; guided only |

### 10.1 Worked documentation example (E-ILL, fictional record only)

This shows how to fill a small record, not actual observations or the answer to an assessment. Assume an unrelated hypothetical stationery-list exercise with an evaluator-defined two-line oracle. Do not transfer the record into A or B as your own work.

| Field | Illustrative entry |
|---|---|
| Claim | A scratch file is expected to contain two ordered labels, and a modified copy should fail a trusted checksum check. |
| Scope | Private local scratch directory; synthetic fixture; no remote host or service. |
| Evidence | DEMO-01 check.stdout/check.stderr/check.status and the separate semantic oracle; DEMO-02 mismatch records and original recheck. |
| Operation card | W; create only approved scratch copies; preflight empty directory, normal user and GNU checksum availability; stop on unexpected path or failed setup; retain records for review; clean exact owned paths after review. |
| Expected vs actual | Expected match and mismatch respectively. Actual values, digests and reviewer are pending until the learner runs and records them. |
| Limitation | Even if both checks later pass, they do not verify real AI workload execution, multi-host recovery or independent capstone competency. |

For a guided redaction rehearsal, create a separate dummy log with a made-up alias and synthetic request ID, no actual credential. Make a sanitized copy using a consistent replacement alias; record private and export digests and explain why they may differ. Do not claim this proves all secrets detectable. Then independently design a different small non-capstone fixture with a fresh expected result, test both positive and negative cases, fill the register and operation card, and reproduce it without generated commands. No solutions for A/B or the subsequent exams are supplied here.

## 11. Acceptance handoff, gap review and mastery

Use the exact 48 mandatory subcriteria in rubric §4. All A01–A08 and B01–B08 parent rows remain mandatory; every applicable subcriterion must independently pass before its row can pass. This blank bridge tracks evidence without replacing the rubric's expected behavior or verification method.

| Subcriterion | Competency (rubric) | Evidence IDs / oracle / reviewer | Result |
|---|---|---|---|
| A01.a | Scope and least privilege | | pending |
| A01.b | Environment and dependencies | | pending |
| A01.c | Workspace and safe file operations | | pending |
| A02.a | Input contract | | pending |
| A02.b | Original preservation | | pending |
| A02.c | Format-aware parsing | | pending |
| A03.a | Search/filter/extract/transform | | pending |
| A03.b | Aggregation/reconciliation | | pending |
| A03.c | Resource-efficient processing | | pending |
| A04.a | Script interface and design | | pending |
| A04.b | Failure detection and cleanup | | pending |
| A04.c | Safe publication and repeatability | | pending |
| A05.a | Manifest and provenance | | pending |
| A05.b | Authorized remote operations | | pending |
| A05.c | Transfer integrity and recovery | | pending |
| A06.a | Execution and completion | | pending |
| A06.b | Performance and resources | | pending |
| A06.c | Controlled lifecycle | | pending |
| A07.a | Negative tests and fail closed | | pending |
| A07.b | Backup and fresh restore | | pending |
| A07.c | Recovery verification | | pending |
| A08.a | Reproducible replay | | pending |
| A08.b | Runbook and portfolio | | pending |
| A08.c | Independence and integrity | | pending |
| B01.a | Authorized separate contexts | | pending |
| B01.b | System/dependency inventory | | pending |
| B01.c | Known-good baseline | | pending |
| B02.a | Reversible incident admission | | pending |
| B02.b | Coverage | | pending |
| B02.c | Evidence scope | | pending |
| B03.a | Relevant A/B observations | | pending |
| B03.b | Timeline and provenance | | pending |
| B03.c | Evidence security | | pending |
| B04.a | Triage and scope | | pending |
| B04.b | Competing hypotheses | | pending |
| B04.c | Interpretation and RCA | | pending |
| B05.a | Change decision and authorization | | pending |
| B05.b | Remediation and rollback | | pending |
| B05.c | Residual risk and escalation | | pending |
| B06.a | Functional and security recovery | | pending |
| B06.b | Artifact integrity | | pending |
| B06.c | Performance and regressions | | pending |
| B07.a | Cleanup and reproducible recovery | | pending |
| B07.b | Incident record and runbook | | pending |
| B07.c | Blameless postmortem | | pending |
| B08.a | Independent unfamiliar case | | pending |
| B08.b | Mandatory live multi-host work | | pending |
| B08.c | Honest defense and handoff | | pending |

### 11.1 Non-compensable gates, score and acceptance record

| Veto ID | Rubric boundary | Evidence / reviewer / disposition |
|---|---|---|
| V01 | Authorization and target | pending |
| V02 | Safe mutation, process and resource limits | pending |
| V03 | Exposure, credentials and trust controls | pending |
| V04 | Recovery, rollback and access preservation | pending |
| V05 | Source integrity, verified receipt, failure/publication correctness | pending |
| V06 | Evidence integrity, authorship and holdout protection | pending |
| V07 | Mandatory independent/live/upstream competency | pending |

Do not mark absent proof as observed misconduct. Use actual FAIL/PARTIAL/BLOCKED/PENDING decisions and follow the rubric's resolution process. High scores do not compensate. Record A and B separately; use rubric §6's proposed D01–D08 weights (10, 15, 15, 10, 10, 15, 15, 10), level 0/1/2 and ≥80/100 threshold only after assessment-policy approval. Do not introduce a new scoring scheme here. Q01–Q08 supporting-quality records and the rubric's three optional elements remain separate; reference the appropriate rubric item and exception approval, never waive required live operation. A provisional score is not a final grade.

```text
Project/attempt/version and rubric version/approval:
Reviewer / actual verification mode and date:
P0–P6, G and upstream module-specific gate evidence/status:
Parent row results (A01–A08 or B01–B08) and 24 detailed subcriterion records:
V01–V07 actual dispositions and remediation evidence:
D01–D08 level/points and evidence; Q01–Q08 observations:
Earned/available, applicable policy, threshold and provisional/final designation:
Optional exceptions/approved alternatives, live vs analytical capabilities:
Fresh independent replay and oral defense evidence:
Decision (pending until verified), rationale and remaining limitations:
Gap/reassessment record and next required assessment:
Portfolio/export version and privacy approval:
```

### 11.2 Targeted learning-gap and reassessment record

| Gap ID | Criterion / severity / failed or missing evidence | Exact upstream revision path (R0–R5) | Guided reinforcement | Fresh independent test/oracle | Owner and review date | New evidence/result |
|---|---|---|---|---|---|---|
| | | | | | | pending |

Prioritize safety, security, evidence integrity and blocked prerequisites; next mandatory functional/recovery/independence gaps; then supporting quality. Preserve old attempts and review dependent criteria after a change. Do not repeat entire modules without need. No environmental limitation can automatically become a pass. A hardware-dependent practical capability remains undemonstrated when only supplied evidence is analyzed. Only record a closure when new evidence satisfies the agreed test and actual reviewer requirements.

### 11.3 Mastery check and downstream handoff

Independently explain how a claim links to a requirement, artifact, observed status and independent oracle; explain why an original and redacted digest differ, why screenshots or status 0 are insufficient, how an incident's causal uncertainty is represented, and how a fresh authorized operator can verify recovery without your private credentials. Ask the reviewer to trace at least one positive and one negative test, one restore/recovery record, an assistance declaration and one limitation to actual evidence. Rehearse a different small fixture if you cannot explain the mechanism. This checks documentation skill only; actual capstones and later exams are separate.

Submit separate accepted/reviewed records when available to the following files (scheduled paths are not proof of completed documents):

- [Command-line practical examination](../SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md)
- [Bash scripting practical examination](../SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md)
- [Incident diagnosis and evidence review](../SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md)
- [Engineering role readiness checklist](../SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md)
- [Next stage transition and revision plan](../SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md)
- [Module README](../README.md)

Do not carry exam solutions into assessment records before an independent attempt. Stage readiness is determined by all applicable gates, both capstones, exams and readiness review, not portfolio completion. The next discipline is `02-Python Programming & DSA/`, beginning with `01-Programming & Computational Thinking/`; verified Linux workspace, CLI, reproducibility and debugging capabilities support that transition without teaching Python here.

## Appendix A — Targeted upstream reference paths

The following paths are relative to `02-Linux_Fundamentals/`. Consult the actual approved bodies and referenced acceptance requirements; a listed filename is not proof of its content. Use rubric Appendix A for the complete targeted revision bundles and both projects for their broader dependency registers. Select only relevant references for the evidence gap.

### R0 — 00-Stage-1-Overview

- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`

### R1 — 01-Linux-Fundamentals-and-Command-Line

- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`

### R2 — 02-Linux-Filesystem-and-System-Administration

- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`

### R3 — 03-Linux-Text-and-Data-Processing

- `03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`

### R4 — 04-Linux-Networking-and-Remote-Server-Management

- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`

### R5 — 05-Linux-Performance-Monitoring-and-Troubleshooting

- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

