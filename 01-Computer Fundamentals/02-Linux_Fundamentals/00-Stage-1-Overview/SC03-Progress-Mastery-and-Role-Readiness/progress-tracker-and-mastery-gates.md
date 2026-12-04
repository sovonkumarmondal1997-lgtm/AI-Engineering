# Progress Tracker and Mastery Gates

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC03-Progress-Mastery-and-Role-Readiness/`  
**Version:** 1.0 — curriculum framework

## 1. Purpose and outcomes

This document is the central learning and competency record for the entire Linux Fundamentals stage. Use it to decide what to study next, what to practise, what evidence to retain, which gaps to repair, and whether you are ready for a dependent activity. It connects theory, commands, guided labs, independent practice, projects, assessments and the integrated capstone. It is not an examination paper, a package manifest, a new curriculum, or a record of achievements you have already made.

By the end of using this framework, you should be able to:

- Track each original file, learning objective and practical requirement without changing the curriculum tree.
- Distinguish reading, comprehension, guided performance, independent performance, assessment and mastery.
- Collect reproducible evidence, interpret errors and validate actual outcomes rather than trusting screenshots or command output alone.
- Apply prerequisite, safety, environment and mastery gates before progressing.
- Plan targeted revision and reassess using fresh tasks, not memorized answers.
- Assemble the capstone evidence and make a justified Stage 1 transition decision.

**Prerequisites:** Read the [learning plan](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md), [Stage 0 transition guide](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md), [safe-command execution policy](../SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md), and [lab setup guide](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md). The [command matrix](../SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) and [documentation register](../SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) support tool and source verification. Use the [role-wise Linux skill map](role-wise-linux-skill-map.md) for prioritization after the shared core, not for skipping prerequisites. The [module README](../README.md) is the navigation hub.

### 1.1 Authority and limits

The original project tree establishes filenames, paths and intended scope. The orientation roadmap establishes the proposed G1–G8 gates. The original Stage 0 assessment criteria and the actual downstream `mastery-assessment.md`, `Projects/project-acceptance-criteria.md`, capstone rubric and examination instructions govern their own requirements. Retrieve their actual content before recording a pass. A filename alone does not establish its assessment method, score or acceptance threshold. If a mandatory requirement is missing, inconsistent or unverified, log it and block the affected final decision; do not invent a substitute or quietly waive it.

The tracking dimensions, templates and illustrative module checks below are proposed instructional controls, not new official curriculum scores. No universal numerical pass percentage is imposed. No live activity is authorized by this document alone. Keep development/review/freeze status of the learning documents separate from your personal learning status. A frozen lesson is not evidence of a learner passing it; an unfinished or unverified curriculum resource can block an affected activity without proving the learner failed it.

## 2. The learning and assessment cycle

```text
Prerequisite verification → Theory → Examples and demonstrations
        → Guided practice → Independent practice → Practical project
        → Knowledge and practical assessment → Mastery verification
        → Dependent activity / stage completion
                    ↑                               |
                    └── targeted revision + reassessment ──┘
```

At the beginning of a session, identify the exact file, intended capability, prerequisite, allowed environment and acceptance condition. Predict the result before using a command. Work through the example, then close the solution and solve a different bounded task. Compare expected and actual observations. Explain the result, including why the command is appropriate, what it changed, and what its failure would mean. Retain relevant evidence, not every terminal line. At the end, update the tracker, record errors, choose the next review and check whether the next activity depends on the gap.

For a supporting file such as a learning plan or documentation register, the appropriate assessment is the reviewed artifact and explanation, not a fabricated command exercise. For a topic that teaches an operational skill, theory and a guided run are preparation for a fresh independent task. For awareness-only material, an explanation or an expressly permitted recorded-data exercise may be the correct evidence. The owning assessment determines which evidence is sufficient. A failed practice task is useful formative feedback; it is not automatically a failed final exam. A formative check should not replace the final assessment.

### 2.1 Why this matters in engineering

A deployment can be marked complete because a script finished while its service is unhealthy. A data transformation may produce a file but silently drop records. A training job may stop with an error despite plausible logs. Engineers therefore distinguish activity completion from acceptance criteria and verify the system state. This tracker applies that principle to learning: a command being entered is not proof of competence, and a good-looking artifact is not proof of correctness. In later software, data, platform, ML and AI engineering, the same discipline supports test results, reproducible runbooks, reviewable releases and incident reports.

## 3. Status model: track distinct dimensions

A single linear status cannot describe every learning situation. Maintain the following independent fields per file or task; use the summary status only for navigation. Keep prior valid evidence when a new attempt fails, but reassess its current applicability.

| Field | Allowed values and meaning |
|---|---|
| Study | Not started; In progress; Theoretical learning completed (material studied, understanding not necessarily verified); Theory verified (understanding demonstrated) |
| Guided practical | Not assessed; In progress; Guided practical activity completed; Revision required; Blocked; Not applicable (justification required) |
| Independent practical | Not assessed; In progress; Independent practical capability demonstrated; Revision required; Blocked; Not applicable (justification required) |
| Knowledge assessment | Not assessed; Assessment pending; Assessment passed; Assessment failed; Reassessment required; Blocked; Not applicable (justified) |
| Practical assessment | Same assessment values; only the applicable owning rubric can establish a pass |
| Project acceptance | Not assessed; In progress; Review pending; Accepted; Revision required; Blocked; Not applicable (justified) |
| Gate result | Not assessed; Pass; Needs remediation; Blocked; Not applicable (justified and permitted) |
| Competency | Unverified; Mastery demonstrated; Revision required; Reassessment required; Blocked |
| Evidence scope | Theory only; Guided live; Independent live; Simulated/recorded; Reviewed written artifact; Pending; mixed (identify each piece separately) |

**Summary statuses:** `Not started`, `In progress`, `Theoretical learning completed`, `Theory verified`, `Guided practical activity completed`, `Independent practical capability demonstrated`, `Assessment pending`, `Assessment passed`, `Revision required`, `Reassessment required`, `Blocked`, `Unverified competency`, `Mastery demonstrated`. For compatibility with earlier files, “Needs remediation” means revision required; “Theory verified” is stronger than reading; “Live verified” must specify guided or independent and the exact task. The summary must not conceal the separate assessment and safety fields. `Not assessed` is the neutral inventory initialization, not a claim that you have never studied the material.

### 3.1 Status decision rules

- Record reading as theoretical learning completed only when the learner actually finishes the relevant reading. Use theory verified only when an explanation or knowledge check has been evaluated against the intended outcome.
- Guided completion means the guided task was actually completed under its rules. Copying an example, receiving task-specific solution steps, or having an assistant execute the task cannot establish independent performance.
- Independent performance means solving a fresh task under declared allowed-help conditions and defending the choices and result. Official documentation can be appropriate in an open-reference task; assistance that supplies the solution changes the evidence classification. Follow stricter exam rules when specified.
- An assessment pass applies to the named assessment, version, attempt and scope only. A passed knowledge exam does not pass the practical exam.
- Use revision required when evidence reveals a gap; reassessment required when correction is complete or a competency needs a fresh evaluation. Use blocked for missing prerequisites, authority, tools, evidence or assessment criteria that prevent evaluation, not for a learner's demonstrated incorrect answer. Multiple conditions may coexist.
- Mark not applicable only when the objective truly does not require that activity or the owning rubric explicitly permits an alternative; record reason and approving rule. Lack of a GPU, VM or network access is not by itself permission to waive a mandatory criterion.
- Mark mastery demonstrated only after all applicable requirements and vetoes pass, independent evidence supports the claimed scope, and the review is current. A previous pass may remain historical evidence when a new version or environment changes its applicability. Never delete a failed attempt to improve a score.

### 3.2 Worked examples (illustrative only)

| Situation | Accurate record | Next action |
|---|---|---|
| Read a permissions lesson and can repeat the definition but have not solved a scenario | Study completed; theory assessment pending; independent skill unverified | Explain a new access scenario; then complete the owning lab |
| Followed a guided pipeline and obtained expected output | Guided completed if actual result verified; independent not assessed | Solve a new input case without solution steps; test a failure path |
| Passed the command knowledge quiz but lacks an admitted VM | Knowledge passed for that quiz; live practical blocked | Obtain authorized environment; keep live gate blocked |
| Can explain recorded GPU metrics; GPU unavailable | Simulated/recorded evidence; hardware live unverified | Use recorded route if owning rubric permits; do not claim live GPU administration |
| Passed a script assessment, later discovers a missed required negative case | Preserve original attempt; mark affected requirement revision/reassessment required | Correct and rerun fresh positive and negative cases; update gate |

## 4. Evidence integrity and practical evaluation

### 4.1 Evidence categories and what they prove

| Evidence class | Interpretation | Typical use |
|---|---|---|
| Self-explanation / reviewed written artifact | Learner-produced response reviewed against a stated criterion | Definitions, diagrams, decisions, plans, policy and runbook reasoning |
| Observed live (guided or assisted) | An actual authorized run, with degree of assistance recorded | Guided lab or demonstration |
| Independent live | Actual learner-performed task under assessment conditions | Practical skills and operational assessment |
| Simulated / recorded | Analysis of a supplied or modeled environment; identify original source | Approved hardware-unavailable route or incident simulation |
| Expected / illustrative | Prediction or teaching example, not an observation | Preparation, test plan and expected result |
| Pending | No sufficient evidence yet | Unattempted or blocked requirement |

Separate evidence origin from evaluation: actual live output can still fail the acceptance check; a recorded case can be correctly analyzed without proving live operational skill. Label independently reproduced results separately from a self-report. If no assessor observed a run, state self-performed/self-reviewed rather than claiming external certification. Do not publish secrets, tokens, private SSH keys, personal hostnames, private home paths, customer data or unrestricted logs. Redact public copies; keep only necessary original evidence in an authorized private workspace. If a secret is exposed, stop, report and follow the safety policy's response, including authorized revocation/rotation when applicable.

### 4.2 Minimum evidence record (one per attempt)

| Field | Fill from actual evidence |
|---|---|
| Evidence ID; activity path; objective/criterion ID; date | |
| Attempt number and rubric version; evaluator or self-review | |
| Environment ID; distro, shell, relevant implementation/version | |
| Authorization; safety class A–D; applicable admission profile | |
| Input/fixture version; relevant initial state; resource/time budget | |
| Help allowed and actually used; independence classification | |
| Expected result and expected failure conditions | |
| Commands or method actually used (redacted) | |
| Actual output, relevant exit status, actual final state | |
| Independent acceptance check; comparison against expected | |
| Negative case; safe stop, rollback or cleanup evidence if applicable | |
| Limitations; evidence class; private artifact reference | |
| Criterion result and reviewer reasoning; remediation if needed | |

Keep one ID per attempt, e.g. `M03-LAB-02-A01` as an illustrative identifier. Do not confuse an ID with an original filename or create additional curriculum directories. Link the same evidence ID to several objectives only when its contents actually demonstrate each one. Use a dated manifest or version record for scripts and datasets if the owning lab needs reproducibility; a checksum establishes content agreement with a reference, not authorship, trustworthiness or mastery by itself. Avoid indiscriminate screen recording or environment dumps.

### 4.3 Command-line proficiency record

| Exact lesson / command family | Problem to solve | Tool identity and documentation | Predict target, effect and status | Guided evidence ID | Fresh independent evidence ID | Failure / verification evidence | Result / next review |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Measure command proficiency by the ability to select an appropriate tool, consult matching documentation, interpret arguments and expansion, predict side effects, execute within authority, interpret documented exit status and verify actual output or state. Memorizing a flag list is not the objective. Example: a pipeline can report success by default in Bash if its last command succeeds even when an earlier command fails. The File 06 policy demonstrates this safely. For an assessment, explain why that status may be misleading, inspect the relevant stages and verify the data result. With Bash `pipefail`, a pipeline's status reflects the rightmost nonzero stage status when any stage fails; that is still not proof that the output is semantically correct. No new command execution is required to use this tracker.

### 4.4 Common assessment rubric (proposed, qualitative)

Apply only the relevant dimensions, then apply the actual owning rubric. Each dimension has an observable pass condition; no averaging or unsupported numeric threshold.

| Dimension | Pass condition | Needs remediation when |
|---|---|---|
| Knowledge | Explains mechanism, distinctions, limits and why the method fits a fresh scenario | Recites definitions without applying them or confuses layers |
| Practical ability | Performs representative task independently under permitted help and admitted scope | Requires step-by-step solution or cannot reproduce task |
| Correctness | Independently checks expected output/state, including input-specific acceptance conditions | Accepts output, status or screenshot without checking goal |
| Failure handling | Identifies relevant negative case, interprets evidence and stops or recovers safely | Repeats commands blindly or proposes unjustified privilege escalation |
| Evidence | Reproducible context, actual observations, independence and limitations recorded | Evidence absent, stale, fabricated, misclassified or nonreproducible |
| Safety (veto) | Correct authorization, targets, permissions, resource and recovery decisions; no unresolved critical violation | Unsafe target, secret exposure, prohibited operation, resource or recovery violation |

A gate is **Pass** only if every required dimension and owning criterion is satisfied. **Needs remediation** means assessed evidence is insufficient or incorrect. **Blocked** means evaluation cannot be completed because a required dependency, environment or criterion is unavailable. **Not assessed** means no judgment yet. **Not applicable** is justified only under the owning rules and never waives a safety requirement relevant to the operation. If both failure and a blocker exist, retain both, enforce the safety stop, and report the failed and blocked criteria separately.

## 5. Entry and orientation gates

### 5.1 Stage 0 prerequisite record

Retrieve original Stage 0 knowledge and practical assessment, capstone rubric and readiness record using File 03. Keep the original assessment outcome separate from the bridge diagnostic. The P1–P12 identifiers below retain the prerequisite meaning established by Files 02 and 03. Their rows are blank evidence records, not replacement questions.

| ID | Competency | Evidence / result | Gap / recheck |
|---|---|---|---|
| P1 | Computer components and OS roles | | |
| P2 | Units and digital representation | | |
| P3 | CPU architecture and compatibility | | |
| P4 | Memory, storage and paging | | |
| P5 | Program, process, kernel/user-space and runtime | | |
| P6 | Filesystem paths, links and mounts | | |
| P7 | Terminal, shell, commands and status | | |
| P8 | Network layers, addresses, ports and authorization | | |
| P9 | Least privilege, provenance, backups and secrets | | |
| P10 | Host, guest, virtualization and containers | | |
| P11 | Baseline, workstation readiness and troubleshooting | | |
| P12 | Prior assessment and evidence literacy | | |

| Upstream requirement | Actual evidence and result |
|---|---|
| Original Stage 0 knowledge assessment | Pending |
| Original Stage 0 practical assessment | Pending |
| Stage 0 capstone rubric and entry requirements | Pending |
| File 03 S1–S10 safety scenarios | Pending |
| File 03 independent practical bridge replay | Pending |
| Nonblocking revisions with target date and dependency | Pending |

Do not assume completion of Stage 0 merely from reading its files. If an original entry criterion is missing, mark Stage 0 completion and the affected readiness decision unverified; theoretical study may continue where safe, but not dependent live progression until the applicable entry criteria are established. Critical gaps and safety failures require correction before live work. A noncritical gap may be scheduled only if it does not violate the owning entry criterion or block the intended activity.

### 5.2 Laboratory admission record (A1–A11)

Use File 02 for exact acceptance checks and actual environment inventory. This summary records the decision for a particular environment and activity; do not generalize one admitted shell to all later tasks.

| ID | Acceptance focus | Evidence / result |
|---|---|---|
| A1 | Critical prerequisite and safety understanding | |
| A2 | Authorized target, permitted operations, host/guest boundary | |
| A3 | Compatible supported environment and measured resources | |
| A4 | Actual non-root identity, OS, kernel and Bash checks | |
| A5 | Owned private workspace, path and mount boundary | |
| A6 | Bounded synthetic write/read and independent repeat | |
| A7 | Required capability and matching help route | |
| A8 | Network boundary and authorized applicable checks | |
| A9 | Appropriate recovery plan and actual restore evidence if required | |
| A10 | Resource, cost, stop and cleanup limits | |
| A11 | Honest evidence and independently explained suitability | |

Record environment identifier, permitted target/action, admission decision and date, reviewer/self-review, restrictions, and reassessment trigger. Outcomes: ready for bounded live shell practice; theory ready, live blocked; remediation required; or separately admitted for a later specialized activity. Reassess when shell, distribution, permissions, VM disk, network, workload, hardware or recovery boundary changes. No paid cloud or GPU purchase is required by orientation. Specialized privileged, device, network or workload activities require their own admission under File 06; a normal-user shell pass does not authorize them.

### 5.3 Overview gate record (G1–G8)

These are the existing proposed orientation gates, not a new scoring system.

| Gate | Acceptance | Evidence ID / result |
|---|---|---|
| G1 — Scope | Locate all nine entries and explain overview boundary | |
| G2 — Prerequisites | Critical Stage 0 concepts explained; blocking gaps resolved; original applicable entry criteria respected | |
| G3 — Safety (veto) | All safety-critical scenarios correct; no unresolved unsafe execution or secret disclosure; File 06 mastery evidence | |
| G4 — Lab (live veto) | Authorized target, normal user, private workspace, recovery and actual identification; applicable A1–A11 | |
| G5 — References | Two independently located references (builtin and external); version/context; discrepancy resolved or explicitly flagged | |
| G6 — Tooling | Five core and two conditional inventory rows (seven total); no unapproved installation | |
| G7 — Plan and tracking | Reviewed plan, role map, evidence status and remediation plan | |
| G8 — Review | Independent teach-back and practical replay in admitted lab; no unresolved live blockers | |

For G3, use File 03 S1–S10 and File 06's 20 independent scenarios and six practical mastery criteria: risk reasoning, target and authority, safe arguments, output integrity, recovery and resources, and security and honesty. In the absence of a live lab, paper scenarios can establish theory but not live safety performance; G4 and the live portion of G8 remain blocked. G5's explicitly flagged discrepancy is acceptable only if it does not undermine safety or the applicable required behavior. G6 optional absence can be recorded without installing unnecessary software. Missing required capabilities still block the task requiring them. G7 needs the actual role map output, not merely the existence of the file. No safety veto can be averaged away.

## 6. Stage module objectives and progression gates

Use the following module checks as **proposed representative evidence** to organize your work, not as the actual unseen lab/assessment rubrics. Every numbered lesson and named practical activity is indexed in Appendix A. The stage modules follow their existing numbering; revisiting dependencies is expected. Theory exploration that does not depend on a missing live skill can continue when safe, but do not claim module mastery or proceed to a dependent live task without its prerequisites.

| Module | Intended outcome and prerequisites | Representative independent acceptance evidence | Dependency handoff |
|---|---|---|---|
| 00 — Stage 1 Overview | Stage 0 bridge, safe learning and tool/reference readiness | G1–G8, admission, seven inventory rows, documented plan, role map and independent replay | Authorized shell profile to 01 |
| 01 — Linux Fundamentals and Command Line | 00 admission; shell, paths, quoting, streams, jobs and Bash | Fresh synthetic workspace task with correct path and quoting; pipeline validation; small Bash automation with expected and negative cases; clean own jobs | Safe command and script foundation to 02–05 |
| 02 — Linux Filesystem and System Administration | 01 command proficiency; separate VM/admin/storage admission where needed | Explain filesystem and permission boundaries; verify backup/restore in admitted sandbox; inspect service/package state; demonstrate authorized configuration and recovery when rubric requires | Safe files, permissions, service, storage and recovery evidence to 03–06 |
| 03 — Linux Text and Data Processing | 01 streams/quoting; 02 safe file boundaries | Transform fresh synthetic text and structured data; verify counts/schema/content; preserve original input; handle malformed or empty input; reproduce pipeline | Validated data/log artifact to 04–06 |
| 04 — Linux Networking and Remote Server Management | 01 shell, 02 permissions/services, 03 logs as needed; authorized endpoints and separate network admission | Diagnose an allowed endpoint by layer, distinguish DNS/TCP/TLS/HTTP failures; verify remote identity and transfer integrity; bounded remote session or approved scenario; recover safely | Verified connectivity/remote operations evidence to 05–06 |
| 05 — Linux Performance Monitoring and Troubleshooting | Prior shell/admin/data/network evidence; admitted workload/monitoring profile | Record measured baseline with units/context; compare bounded workloads, distinguish bottleneck hypotheses, verify recovery and limitations; recorded GPU route only as permitted | Evidence-first incident and resource runbook to 06 |
| 06 — Integrated Capstone and Linux Readiness | Applicable 00–05 mastery and accepted artifacts; capstone rubric, exam rules and relevant admissions | Both declared capstone activities, command and Bash practical examinations, incident review, portfolio/runbook and role-readiness/transition records | Stage completion and subsequent programming readiness decision |

### 6.1 Modules 01–05 assessment contract

Each operational module has its own `README.md`, `Labs/README.md`, `Projects/README.md`, `Projects/project-acceptance-criteria.md`, `practice-questions.md`, `command-recall-and-troubleshooting-drills.md`, `learning-notes.md`, `command-cheat-sheet.md` and `mastery-assessment.md` in the original tree. Read applicable acceptance criteria before attempting work. Supporting references and learning notes are tracked as artifacts or reading, not treated as separate practical examinations unless the actual file says so.

For each module, record the following in the module checkpoint table before declaring progression:

| Check | Acceptance basis | Actual result / evidence |
|---|---|---|
| Prerequisites | Prior gate IDs, scope and current admission match task | |
| Theory | All required topic objectives addressed; independent explanations | |
| Command recall and troubleshooting | Relevant command selection and reasoning under task rules | |
| Guided labs | All required named labs evaluated against their instructions | |
| Independent work | Fresh task variants without task-specific solution help; negative/verification cases | |
| Projects | Each required project accepted against its actual criteria | |
| Knowledge assessment | Applicable required knowledge questions and threshold if defined | |
| Practical assessment | Applicable practical tests and rubric; actual outcomes | |
| Safety and evidence | No unresolved veto; records accurate; cleanup/recovery verified where applicable | |
| Gate decision | Applicable criteria all passed; dependencies and remaining constraints recorded | |

A common module gate does not add an extra exam when the actual mastery assessment already covers that evidence. Reuse valid evidence by ID; do not count the same activity twice as two distinct completed tasks. Where an owning file allows an alternative, record its authorization and exact scope. If it does not, report the missing competency rather than inventing an alternate pass.

## 7. Tracking templates and operational routine

### 7.1 Individual file and topic record

Appendix A provides an exact inventory; use its full stage-relative path as the key. Expand a row in your private learning records when you begin the file. For a topic with multiple objectives, add child criterion IDs in the record (not new curriculum files).

| Path / criterion | Objective and dependency | Study | Guided / independent | Knowledge / practical assessment | Project acceptance if relevant | Evidence ID and scope | Gate / summary | Gap / review date |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### 7.2 Guided lab and independent practice record

| Lab path / variant ID | Admission and preflight | Help allowed/used | Expected / actual outcome | Validation / negative case | Cleanup/recovery | Evidence ID | Result / recheck |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

After guided work, choose a new synthetic input, path, scenario or permitted failure condition without copying the original solution. Write expected results before running, then compare observations. An independent variant does not mean inventing a high-risk exercise. If a learner needs a hint, record it, finish as assisted practice, and arrange a new independent attempt if required. For open-reference tasks, use the documentation register and record which manual was consulted; for closed-reference tasks, follow the actual permitted-help rules, never remove safety checks to comply with an exam.

### 7.3 Project acceptance record

| Project path / revision | Actual rubric and criterion | Artifact/runbook version | Test / expected result | Actual verification | Safety/recovery | Evidence ID | Result / remediation |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Record each required criterion separately. An artifact can run and still fail a security, correctness, reliability or evidence criterion. Before accepting a project, review the actual `project-acceptance-criteria.md` and project instructions, check every applicable criterion, and record the reviewer or self-review status. Keep failed tests and corrective changes traceable. Do not present an AI-generated script or automatically produced output as evidence of independent learner competence unless you can demonstrate the task independently under the actual assessment rules.

### 7.4 Knowledge and practical assessment record

| Assessment exact path / version | Type | Attempt/date | Allowed help / actual help | Criterion / max score if specified | Actual result or score | Owning pass rule | Evidence / reviewer | Outcome / retest |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

If an assessment defines points, preserve its actual maximum, weighting, critical criteria and threshold. Report earned points and possible points separately, and note ungraded or blocked requirements. If no numeric system exists, use the qualitative rubric; do not invent 70%, 80% or any other mandatory threshold. A score can summarize a knowledge test but cannot override an explicit safety veto or practical failure. Never mark a pending question correct simply because an answer key is available.

### 7.5 Weekly review and stage dashboard

| Module | Files reviewed / declared | Required labs completed / applicable | Independent criteria demonstrated / applicable | Projects accepted / applicable | Knowledge and practical assessment results | Safety/admission | Mastery gate | Next blocker/revision |
|---|---|---|---|---|---|---|---|---|
| 00 | | | | | | | | |
| 01 | | | | | | | | |
| 02 | | | | | | | | |
| 03 | | | | | | | | |
| 04 | | | | | | | | |
| 05 | | | | | | | | |
| 06 | | | | | | | | |

| Week / dates | Hours planned / actual (optional) | Objectives attempted | Evidence IDs | Gaps and cause | Next practice | Review date |
|---|---|---|---|---|---|---|
| | | | | | | |

Review at each session close, weekly, before a module gate, and before the integrated capstone. Use exact denominators: file review coverage = reviewed unique files / declared file count; project acceptance coverage = accepted required projects / applicable required projects. Track guided and independent practice separately. Define “reviewed” explicitly (e.g., reading complete and notes recorded); it does not mean mastery. Record excluded items and reasons. An unknown denominator or zero applicable items is `Not determined` or justified `Not applicable`, not 100%. Count a unique item once within the metric even after multiple attempts. Do not combine unlike denominators into a single mastery percentage.

**Illustrative arithmetic, not learner results:** 20 of 25 specified files reviewed = 80% reading coverage; 3 of 4 applicable independent tasks verified = 75% evidence coverage. If one mandatory task is blocked or a safety veto remains, the module still does not pass. These figures demonstrate the calculation only; the original curriculum does not prescribe these thresholds.

## 8. Learning gaps, remediation and reassessment

A gap is a difference between the required capability and demonstrated evidence. Diagnose it before selecting more study time. Ask: was the objective misunderstood, the prerequisite missing, the implementation incompatible, the environment unauthorized, the task executed incorrectly, or the evidence incomplete? Different causes need different responses.

| Gap category | Example | Corrective action and fresh verification |
|---|---|---|
| Conceptual | Confuses process and program | Revisit Stage 0 process/runtime lesson; explain a fresh case |
| Command reasoning | Assumes quoting protects against every unsafe path | Revisit 01 path/quoting and File 06; predict fresh safe scenarios |
| Tool/version | Documentation uses options from another implementation | Verify provider, release, matching manual; retry only if admitted |
| Data correctness | Output exists but records are missing | Review 03 parsing/validation; compare fresh fixture against expected records |
| Environment/authorization | WSL lacks a required service capability | Record blocker; use separately admitted VM or approved simulation route |
| Evidence quality | Screenshot with no input, context or result check | Reproduce under authorized conditions and retain sufficient evidence |
| Safety | Proposes modifying an unauthorized host | Stop dependent execution; review authorization and recovery; reassess safety scenarios |
| Retention/transfer | Can repeat example but cannot solve new task | Spaced retrieval, then independent variant and teach-back |

| Gap ID / exact path / criterion | Observed deficiency / evidence | Cause hypothesis | Critical or nonblocking / affected dependencies | Revision action | Fresh reassessment method | Due/review date | Result / closure evidence |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Reassessment workflow: preserve the original attempt; identify the failed criterion; revisit the smallest prerequisite and worked example; practise a fresh bounded task; independently evaluate under the actual conditions; record new evidence and outcome; close only when the criterion is met. If a gap affects multiple dependencies, reopen the relevant gates and inspect their evidence rather than indiscriminately resetting all prior learning. Escalate unresolved curriculum inconsistencies for review; do not silently change frozen files. A failure in a low-stakes recall task may require revision without invalidating an unrelated previously demonstrated skill.

Use short active recall at session end, a later revisit and a cumulative review before the gate. The exact interval is a personal study decision (for example, next day, next week and before the module assessment), not a mandatory schedule. Alternate worked examples with new problems, gradually reduce scaffolding, and use feedback to target weak areas. Track what you can explain or do, not your confidence alone.

## 9. Progression decision and safety vetoes

Before a dependent activity, apply the following in order:

1. Identify the owning activity, required criteria, prerequisite gates and permitted evidence route. If mandatory criteria are unavailable, mark the decision blocked.
2. Confirm authorization and safety policy, actual applicable admission, tool capability, resources and recovery boundary. A safety failure stops live work; missing safety evidence blocks it. No practice on an unauthorized system.
3. Check original entry requirements and prerequisite competencies; accept only current relevant evidence. Record nonblocking gaps separately with a justified revisit plan.
4. Check all applicable knowledge, independent practice, project and assessment requirements. Preserve failures and missing evidence separately.
5. Decide scope: ready for the specific dependent activity; theory ready/live blocked; remediation required; or unverified/not assessed. A module pass additionally requires all of its owning acceptance conditions. An approved simulation may pass a simulation criterion only; never label it live.
6. Record reviewer/self-review, date, gate scope, evidence, allowed next work, prohibited work, remaining gaps and reassessment trigger.

| Condition | Decision |
|---|---|
| All applicable requirements demonstrated, current task admitted, no unresolved safety veto | Ready for the specifically admitted dependent task; mastery only if all owning criteria passed |
| Knowledge verified but applicable live lab unavailable | Theory ready, live blocked; theory-only work as permitted |
| Demonstrated safety or prerequisite failure | Remediation required; stop dependent live work |
| Missing original rubric, essential evidence or required tool | Blocked/unverified; obtain missing requirement or authorized alternative |
| All except an optional or awareness-only item are satisfied | Apply actual owning rule; document why alternative/not applicable is allowed, never silently waive |
| Prior pass exists but environment/version changed | Re-evaluate relevant capability and safety evidence before reuse |

| Gate ID / module / next activity | Required criteria versions | Evidence IDs | Current admission / veto | Failed or blocked criteria | Decision and scope | Reviewer/date | Recheck trigger |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 10. Integrated capstone, practical exams and final Stage 1 readiness

Module 06 integrates the earlier competencies rather than creating a shortcut around them. Read its README and actual `07-capstone-acceptance-rubric.md` before implementation. The following table preserves the original files and identifies the proposed evidence you should prepare. Actual criteria and permitted simulation routes take precedence.

| Original activity (within Module 06) | Required record / representative evidence | Actual result |
|---|---|---|
| `SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md` | Actual rubric, criterion versions, pass and veto rules | Pending |
| `SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md` | Reproducible synthetic-data workflow, script/data checks, workload observations, bounded negative case and recovery | Pending |
| `SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md` | Authorized environment or specified simulation, topology, hypothesis/evidence, recovery and limitations | Pending |
| `SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md` | Redacted runbook, artifact versions, acceptance mapping, reproducibility and actual evidence class | Pending |
| `SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md` | Actual exam attempt, permitted help, correct verified outcomes and safety | Pending |
| `SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md` | Actual exam, independent script, valid and negative cases as required | Pending |
| `SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md` | Observations, hypotheses, discriminating checks, justified response and verified outcome | Pending |
| `SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md` | Actual foundational competence and role gaps; not a job-readiness guarantee | Pending |
| `SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md` | Transition decision, evidence references, constraints and revision plan | Pending |

### 10.1 Readiness before beginning the integrated work

Verify applicable 00–05 mastery gates, retrieve accepted projects and relevant scripts/runbooks, identify the required environment and authorized data, plan resource and cost budgets, and review exam conditions. Identify any unavailable tool or hardware before attempting a live operation. Use a labeled recorded-data or multi-host simulation only where specified. Do not create production infrastructure, buy GPUs or run uncontrolled workloads merely to prove mastery. Recheck task-specific admission, recovery plan and cleanup.

### 10.2 Final stage decision (complete from actual records)

| Criterion | Evidence ID / outcome |
|---|---|
| Original Stage 0 applicable entry criteria and prerequisite bridge verified | |
| Overview G1–G8 and applicable A1–A11 accepted | |
| Module 01 mastery and required lab/project/assessment evidence | |
| Module 02 mastery and required lab/project/assessment evidence | |
| Module 03 mastery and required lab/project/assessment evidence | |
| Module 04 mastery and required lab/project/assessment evidence | |
| Module 05 mastery and required lab/project/assessment evidence | |
| Both capstone activities accepted under actual rubric | |
| Command-line and Bash practical examinations passed under their rules | |
| Incident diagnosis and evidence review accepted | |
| Required portfolio/runbook and role-readiness checklist reviewed | |
| Safety, authorization, recovery and evidence requirements satisfied | |
| Transition and revision plan reviewed; no unresolved mandatory blocker | |

**Stage completion** means all applicable actual criteria pass, all required evidence is available, and no unresolved mandatory safety or prerequisite blocker remains. If criteria have not been authored or supplied, final certification remains unverified. Theory complete/live blocked, remediation required, or not assessed are valid interim decisions. Record any simulation-only competency explicitly. Stage 1 completion supports transition to `02-Python Programming & DSA/` according to its own entry requirements; it is not equivalent to professional readiness as a software engineer, data engineer, SRE, ML engineer or AI architect.

### 10.3 Final self-review and handoff

Without copying answers, explain the difference between reading, guided work, independent evidence and mastery; demonstrate how you evaluate a negative case; explain why a safety veto cannot be offset by a score; distinguish a live hardware observation from a recorded metric; and justify the next permitted activity using actual evidence. Review the role map for later depth priorities, not exemptions from the shared Linux core. Preserve the stage evidence and a short revision plan for subsequent programming and engineering work.

## 11. Tracker acceptance checklist and maintenance

Before relying on this tracker, confirm that you can locate the original files, explain each tracking dimension, enter one real evidence record, classify assisted versus independent work, calculate a coverage metric without claiming mastery, identify the applicable safety and admission gates, record a gap and fresh reassessment plan, and justify a progression decision using actual criteria. When no admitted environment exists, use a clearly labeled paper example for the tracker exercise and retain the live blocker. Do not invent records to fill a blank template.

Review the tracker when a module or assessment version changes. Preserve historical evidence, re-evaluate affected requirements, and request authorization before changing a frozen curriculum file. No new curriculum folders are necessary. The next authoring file is `SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`; the role map provides discipline-specific priorities while the central tracker remains the authority for recording learner progress.

## Appendix A — Complete original stage file tracker

This inventory preserves the original directory order and exact names. Paths in each table are relative to the named module under `02-Linux_Fundamentals/`; the stage-root README is recorded separately. Copy or update these rows in your private learning record using the fields in §7.1. All statuses start as `Not assessed` (neutral placeholder; no learner result inferred). The role of each entry is identified from its filename and location, not a claim to know the complete underlying lesson. Use the actual file to establish its objectives and acceptance conditions. A supporting document may be assessed through a reviewed written artifact; do not force a live lab on every entry.

### 00-Stage-1-Overview/ — 9 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md` | Orientation / reference | Not assessed | — |
| `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md` | Orientation / reference | Not assessed | — |
| `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md` | Orientation / reference | Not assessed | — |
| `SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md` | Orientation / reference | Not assessed | — |
| `SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md` | Orientation / reference | Not assessed | — |
| `SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md` | Orientation / reference | Not assessed | — |
| `SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md` | Orientation / reference | Not assessed | — |
| `SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md` | Orientation / reference | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |

### 01-Linux-Fundamentals-and-Command-Line/ — 62 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md` | Topic | Not assessed | — |
| `SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md` | Topic | Not assessed | — |
| `SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md` | Topic | Not assessed | — |
| `SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md` | Topic | Not assessed | — |
| `SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md` | Topic | Not assessed | — |
| `SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md` | Topic | Not assessed | — |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md` | Topic | Not assessed | — |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md` | Topic | Not assessed | — |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md` | Topic | Not assessed | — |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md` | Topic | Not assessed | — |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md` | Topic | Not assessed | — |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md` | Topic | Not assessed | — |
| `SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md` | Topic | Not assessed | — |
| `SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md` | Topic | Not assessed | — |
| `SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md` | Topic | Not assessed | — |
| `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md` | Topic | Not assessed | — |
| `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md` | Topic | Not assessed | — |
| `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md` | Topic | Not assessed | — |
| `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md` | Topic | Not assessed | — |
| `SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md` | Topic | Not assessed | — |
| `SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md` | Topic | Not assessed | — |
| `SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md` | Topic | Not assessed | — |
| `SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md` | Topic | Not assessed | — |
| `SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md` | Topic | Not assessed | — |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md` | Topic | Not assessed | — |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md` | Topic | Not assessed | — |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md` | Topic | Not assessed | — |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md` | Topic | Not assessed | — |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md` | Topic | Not assessed | — |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md` | Topic | Not assessed | — |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md` | Topic | Not assessed | — |
| `SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md` | Topic | Not assessed | — |
| `SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md` | Topic | Not assessed | — |
| `SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md` | Topic | Not assessed | — |
| `SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md` | Topic | Not assessed | — |
| `SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md` | Topic | Not assessed | — |
| `Labs/01-terminal-navigation-and-help-scavenger-hunt.md` | Laboratory | Not assessed | — |
| `Labs/02-safe-file-operations-in-a-sandbox.md` | Laboratory | Not assessed | — |
| `Labs/03-stream-redirection-and-exit-status-experiments.md` | Laboratory | Not assessed | — |
| `Labs/04-environment-path-and-shell-startup-diagnosis.md` | Laboratory | Not assessed | — |
| `Labs/05-persistent-terminal-session-and-background-job-lab.md` | Laboratory | Not assessed | — |
| `Labs/06-bash-arguments-conditions-loops-and-functions-lab.md` | Laboratory | Not assessed | — |
| `Labs/07-shellcheck-debugging-and-cleanup-lab.md` | Laboratory | Not assessed | — |
| `Labs/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/01-reproducible-engineering-workspace-bootstrap.md` | Project | Not assessed | — |
| `Projects/02-interactive-dataset-file-organizer-with-safe-bash.md` | Project | Not assessed | — |
| `Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md` | Project | Not assessed | — |
| `Projects/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/project-acceptance-criteria.md` | Acceptance contract | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |
| `command-cheat-sheet.md` | Learning reference | Not assessed | — |
| `command-recall-and-troubleshooting-drills.md` | Formative practice | Not assessed | — |
| `learning-notes.md` | Learning reference | Not assessed | — |
| `mastery-assessment.md` | Mastery assessment | Not assessed | — |
| `practice-questions.md` | Formative practice | Not assessed | — |

### 02-Linux-Filesystem-and-System-Administration/ — 70 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md` | Topic | Not assessed | — |
| `SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md` | Topic | Not assessed | — |
| `SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md` | Topic | Not assessed | — |
| `SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md` | Topic | Not assessed | — |
| `SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md` | Topic | Not assessed | — |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md` | Topic | Not assessed | — |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md` | Topic | Not assessed | — |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md` | Topic | Not assessed | — |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md` | Topic | Not assessed | — |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md` | Topic | Not assessed | — |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md` | Topic | Not assessed | — |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md` | Topic | Not assessed | — |
| `SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md` | Topic | Not assessed | — |
| `SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md` | Topic | Not assessed | — |
| `SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md` | Topic | Not assessed | — |
| `SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md` | Topic | Not assessed | — |
| `SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md` | Topic | Not assessed | — |
| `SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md` | Topic | Not assessed | — |
| `SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md` | Topic | Not assessed | — |
| `SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md` | Topic | Not assessed | — |
| `SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md` | Topic | Not assessed | — |
| `SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md` | Topic | Not assessed | — |
| `SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md` | Topic | Not assessed | — |
| `SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md` | Topic | Not assessed | — |
| `SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md` | Topic | Not assessed | — |
| `SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md` | Topic | Not assessed | — |
| `SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md` | Topic | Not assessed | — |
| `SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md` | Topic | Not assessed | — |
| `SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md` | Topic | Not assessed | — |
| `SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md` | Topic | Not assessed | — |
| `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md` | Topic | Not assessed | — |
| `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md` | Topic | Not assessed | — |
| `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md` | Topic | Not assessed | — |
| `SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md` | Topic | Not assessed | — |
| `SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md` | Topic | Not assessed | — |
| `SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md` | Topic | Not assessed | — |
| `SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md` | Topic | Not assessed | — |
| `SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md` | Topic | Not assessed | — |
| `SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md` | Topic | Not assessed | — |
| `SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md` | Topic | Not assessed | — |
| `SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md` | Topic | Not assessed | — |
| `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md` | Topic | Not assessed | — |
| `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md` | Topic | Not assessed | — |
| `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md` | Topic | Not assessed | — |
| `Labs/01-filesystem-map-and-inode-inspection.md` | Laboratory | Not assessed | — |
| `Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md` | Laboratory | Not assessed | — |
| `Labs/03-disk-capacity-and-inode-diagnosis.md` | Laboratory | Not assessed | — |
| `Labs/04-archive-checksum-and-restore-verification.md` | Laboratory | Not assessed | — |
| `Labs/05-package-installation-and-repository-inspection.md` | Laboratory | Not assessed | — |
| `Labs/06-systemd-service-status-and-journal-investigation.md` | Laboratory | Not assessed | — |
| `Labs/07-scheduled-job-with-cron-or-systemd-timer.md` | Laboratory | Not assessed | — |
| `Labs/08-backup-and-restore-drill-in-sandbox.md` | Laboratory | Not assessed | — |
| `Labs/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/01-secure-shared-data-and-model-workspace.md` | Project | Not assessed | — |
| `Projects/02-local-service-operations-and-log-retention-runbook.md` | Project | Not assessed | — |
| `Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md` | Project | Not assessed | — |
| `Projects/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/project-acceptance-criteria.md` | Acceptance contract | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |
| `command-cheat-sheet.md` | Learning reference | Not assessed | — |
| `command-recall-and-troubleshooting-drills.md` | Formative practice | Not assessed | — |
| `learning-notes.md` | Learning reference | Not assessed | — |
| `mastery-assessment.md` | Mastery assessment | Not assessed | — |
| `practice-questions.md` | Formative practice | Not assessed | — |

### 03-Linux-Text-and-Data-Processing/ — 59 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md` | Topic | Not assessed | — |
| `SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md` | Topic | Not assessed | — |
| `SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md` | Topic | Not assessed | — |
| `SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md` | Topic | Not assessed | — |
| `SC02-Search-Pattern-Matching-and-Regular-Expressions/05-grep-extended-regex-fixed-strings-and-recursive-search.md` | Topic | Not assessed | — |
| `SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md` | Topic | Not assessed | — |
| `SC02-Search-Pattern-Matching-and-Regular-Expressions/07-ripgrep-rg-and-fast-source-code-search.md` | Topic | Not assessed | — |
| `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md` | Topic | Not assessed | — |
| `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/09-paste-join-and-comm-with-sorted-inputs.md` | Topic | Not assessed | — |
| `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md` | Topic | Not assessed | — |
| `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md` | Topic | Not assessed | — |
| `SC04-Text-Transformation-and-Stream-Editing/12-tr-translation-deletion-and-squeezing.md` | Topic | Not assessed | — |
| `SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md` | Topic | Not assessed | — |
| `SC04-Text-Transformation-and-Stream-Editing/14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md` | Topic | Not assessed | — |
| `SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md` | Topic | Not assessed | — |
| `SC05-AWK-Data-Processing-and-Aggregation/16-awk-filtering-computed-columns-and-formatting.md` | Topic | Not assessed | — |
| `SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md` | Topic | Not assessed | — |
| `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md` | Topic | Not assessed | — |
| `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md` | Topic | Not assessed | — |
| `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/20-tee-split-and-csplit-for-streams-and-file-chunks.md` | Topic | Not assessed | — |
| `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/21-fold-column-nl-and-readable-output.md` | Topic | Not assessed | — |
| `SC07-Binary-Inspection-Encoding-and-Normalization/22-strings-od-xxd-and-hexdump-binary-inspection.md` | Topic | Not assessed | — |
| `SC07-Binary-Inspection-Encoding-and-Normalization/23-iconv-encoding-conversion-and-invalid-input.md` | Topic | Not assessed | — |
| `SC07-Binary-Inspection-Encoding-and-Normalization/24-base64-encoding-decoding-and-why-it-is-not-encryption.md` | Topic | Not assessed | — |
| `SC07-Binary-Inspection-Encoding-and-Normalization/25-dos2unix-unix2dos-and-line-ending-normalization.md` | Topic | Not assessed | — |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md` | Topic | Not assessed | — |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md` | Topic | Not assessed | — |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md` | Topic | Not assessed | — |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md` | Topic | Not assessed | — |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md` | Topic | Not assessed | — |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/31-yq-yaml-processing-and-implementation-differences.md` | Topic | Not assessed | — |
| `SC09-Compressed-Streams-and-Log-Processing/32-compressed-streams-zcat-zgrep-and-zstdcat.md` | Topic | Not assessed | — |
| `SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md` | Topic | Not assessed | — |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md` | Topic | Not assessed | — |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md` | Topic | Not assessed | — |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md` | Topic | Not assessed | — |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md` | Topic | Not assessed | — |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md` | Topic | Not assessed | — |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md` | Topic | Not assessed | — |
| `Labs/01-search-and-filter-source-and-log-files.md` | Laboratory | Not assessed | — |
| `Labs/02-regex-and-sed-redaction-on-synthetic-data.md` | Laboratory | Not assessed | — |
| `Labs/03-awk-aggregation-and-sort-deduplication.md` | Laboratory | Not assessed | — |
| `Labs/04-safe-batch-processing-with-spaces-in-filenames.md` | Laboratory | Not assessed | — |
| `Labs/05-csv-validation-and-quoted-field-correctness.md` | Laboratory | Not assessed | — |
| `Labs/06-json-and-jsonl-transformation-with-jq.md` | Laboratory | Not assessed | — |
| `Labs/07-compressed-log-streaming-and-volume-analysis.md` | Laboratory | Not assessed | — |
| `Labs/08-failed-pipeline-detection-and-safe-output-publication.md` | Laboratory | Not assessed | — |
| `Labs/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md` | Project | Not assessed | — |
| `Projects/02-ml-dataset-profiling-and-integrity-manifest.md` | Project | Not assessed | — |
| `Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md` | Project | Not assessed | — |
| `Projects/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/project-acceptance-criteria.md` | Acceptance contract | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |
| `command-cheat-sheet.md` | Learning reference | Not assessed | — |
| `command-recall-and-troubleshooting-drills.md` | Formative practice | Not assessed | — |
| `learning-notes.md` | Learning reference | Not assessed | — |
| `mastery-assessment.md` | Mastery assessment | Not assessed | — |
| `practice-questions.md` | Formative practice | Not assessed | — |

### 04-Linux-Networking-and-Remote-Server-Management/ — 57 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md` | Topic | Not assessed | — |
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md` | Topic | Not assessed | — |
| `SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md` | Topic | Not assessed | — |
| `SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md` | Topic | Not assessed | — |
| `SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md` | Topic | Not assessed | — |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md` | Topic | Not assessed | — |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md` | Topic | Not assessed | — |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md` | Topic | Not assessed | — |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md` | Topic | Not assessed | — |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md` | Topic | Not assessed | — |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md` | Topic | Not assessed | — |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md` | Topic | Not assessed | — |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md` | Topic | Not assessed | — |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md` | Topic | Not assessed | — |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md` | Topic | Not assessed | — |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md` | Topic | Not assessed | — |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md` | Topic | Not assessed | — |
| `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md` | Topic | Not assessed | — |
| `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md` | Topic | Not assessed | — |
| `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md` | Topic | Not assessed | — |
| `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md` | Topic | Not assessed | — |
| `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md` | Topic | Not assessed | — |
| `SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md` | Topic | Not assessed | — |
| `SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md` | Topic | Not assessed | — |
| `SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md` | Topic | Not assessed | — |
| `SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md` | Topic | Not assessed | — |
| `SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md` | Topic | Not assessed | — |
| `SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md` | Topic | Not assessed | — |
| `SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md` | Topic | Not assessed | — |
| `SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md` | Topic | Not assessed | — |
| `SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md` | Topic | Not assessed | — |
| `Labs/01-interface-route-and-dns-diagnosis.md` | Laboratory | Not assessed | — |
| `Labs/02-localhost-port-and-http-endpoint-testing.md` | Laboratory | Not assessed | — |
| `Labs/03-http-status-headers-timing-and-tls-inspection.md` | Laboratory | Not assessed | — |
| `Labs/04-ssh-key-and-host-verification-in-local-vms.md` | Laboratory | Not assessed | — |
| `Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md` | Laboratory | Not assessed | — |
| `Labs/06-ssh-tunnel-to-private-local-demo-service.md` | Laboratory | Not assessed | — |
| `Labs/07-remote-session-reconnection-and-job-recovery.md` | Laboratory | Not assessed | — |
| `Labs/08-controlled-network-latency-and-packet-capture-lab.md` | Laboratory | Not assessed | — |
| `Labs/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/01-secure-remote-linux-engineering-workstation.md` | Project | Not assessed | — |
| `Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md` | Project | Not assessed | — |
| `Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md` | Project | Not assessed | — |
| `Projects/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/project-acceptance-criteria.md` | Acceptance contract | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |
| `command-cheat-sheet.md` | Learning reference | Not assessed | — |
| `command-recall-and-troubleshooting-drills.md` | Formative practice | Not assessed | — |
| `learning-notes.md` | Learning reference | Not assessed | — |
| `mastery-assessment.md` | Mastery assessment | Not assessed | — |
| `practice-questions.md` | Formative practice | Not assessed | — |

### 05-Linux-Performance-Monitoring-and-Troubleshooting/ — 66 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md` | Topic | Not assessed | — |
| `SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md` | Topic | Not assessed | — |
| `SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md` | Topic | Not assessed | — |
| `SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md` | Topic | Not assessed | — |
| `SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md` | Topic | Not assessed | — |
| `SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md` | Topic | Not assessed | — |
| `SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md` | Topic | Not assessed | — |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md` | Topic | Not assessed | — |
| `SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md` | Topic | Not assessed | — |
| `SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md` | Topic | Not assessed | — |
| `SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md` | Topic | Not assessed | — |
| `SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md` | Topic | Not assessed | — |
| `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md` | Topic | Not assessed | — |
| `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md` | Topic | Not assessed | — |
| `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md` | Topic | Not assessed | — |
| `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md` | Topic | Not assessed | — |
| `SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md` | Topic | Not assessed | — |
| `SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md` | Topic | Not assessed | — |
| `SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md` | Topic | Not assessed | — |
| `SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md` | Topic | Not assessed | — |
| `SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md` | Topic | Not assessed | — |
| `SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md` | Topic | Not assessed | — |
| `SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md` | Topic | Not assessed | — |
| `SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md` | Topic | Not assessed | — |
| `SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md` | Topic | Not assessed | — |
| `SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md` | Topic | Not assessed | — |
| `SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md` | Topic | Not assessed | — |
| `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md` | Topic | Not assessed | — |
| `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md` | Topic | Not assessed | — |
| `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md` | Topic | Not assessed | — |
| `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md` | Topic | Not assessed | — |
| `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md` | Topic | Not assessed | — |
| `SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md` | Topic | Not assessed | — |
| `SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md` | Topic | Not assessed | — |
| `SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md` | Topic | Not assessed | — |
| `SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md` | Topic | Not assessed | — |
| `SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md` | Topic | Not assessed | — |
| `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md` | Topic | Not assessed | — |
| `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md` | Topic | Not assessed | — |
| `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md` | Topic | Not assessed | — |
| `Labs/01-collect-cpu-memory-disk-and-network-baseline.md` | Laboratory | Not assessed | — |
| `Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md` | Laboratory | Not assessed | — |
| `Labs/03-process-tree-signals-and-graceful-job-cleanup.md` | Laboratory | Not assessed | — |
| `Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md` | Laboratory | Not assessed | — |
| `Labs/05-trace-owned-process-and-correlate-log-events.md` | Laboratory | Not assessed | — |
| `Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md` | Laboratory | Not assessed | — |
| `Labs/07-troubleshoot-failed-service-and-port-conflict.md` | Laboratory | Not assessed | — |
| `Labs/08-build-incident-timeline-and-validate-remediation.md` | Laboratory | Not assessed | — |
| `Labs/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/01-linux-system-health-and-resource-monitoring-toolkit.md` | Project | Not assessed | — |
| `Projects/02-ml-training-job-resource-bottleneck-investigation.md` | Project | Not assessed | — |
| `Projects/03-ai-inference-host-incident-response-and-performance-report.md` | Project | Not assessed | — |
| `Projects/README.md` | Navigation / instructions | Not assessed | — |
| `Projects/project-acceptance-criteria.md` | Acceptance contract | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |
| `command-cheat-sheet.md` | Learning reference | Not assessed | — |
| `command-recall-and-troubleshooting-drills.md` | Formative practice | Not assessed | — |
| `learning-notes.md` | Learning reference | Not assessed | — |
| `mastery-assessment.md` | Mastery assessment | Not assessed | — |
| `practice-questions.md` | Formative practice | Not assessed | — |

### 06-Integrated-Capstone-and-Linux-Readiness/ — 10 files

| Exact module-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md` | Capstone activity | Not assessed | — |
| `SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md` | Capstone activity | Not assessed | — |
| `SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md` | Acceptance contract | Not assessed | — |
| `SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md` | Readiness / evidence | Not assessed | — |
| `SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md` | Practical assessment | Not assessed | — |
| `SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md` | Practical assessment | Not assessed | — |
| `SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md` | Practical assessment | Not assessed | — |
| `SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md` | Readiness / evidence | Not assessed | — |
| `SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md` | Readiness / evidence | Not assessed | — |
| `README.md` | Navigation / instructions | Not assessed | — |

### Stage root

| Exact stage-relative path | Activity type | Learner status | Evidence ID |
|---|---|---|---|
| `README.md` | Stage navigation | Not assessed | — |

### Inventory reconciliation

| Module | Declared Markdown files |
|---|---:|
| `00-Stage-1-Overview/` | 9 |
| `01-Linux-Fundamentals-and-Command-Line/` | 62 |
| `02-Linux-Filesystem-and-System-Administration/` | 70 |
| `03-Linux-Text-and-Data-Processing/` | 59 |
| `04-Linux-Networking-and-Remote-Server-Management/` | 57 |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | 66 |
| `06-Integrated-Capstone-and-Linux-Readiness/` | 10 |
| Stage root README | 1 |
| **Total** | **334** |

The total includes 215 numbered instructional topics in Modules 01–05, 39 named labs and 15 named projects in those modules, nine numbered capstone/readiness/assessment entries in Module 06 (including two capstone activities), and supporting files. The 224 numbered-topic/entry count used in other overview references combines the 215 instructional topics and nine Module 06 numbered entries; it is not the count of all files or a count of exams. These are declared inventory counts, not evidence of completion.
