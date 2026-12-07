# Linux Filesystem and System Administration — Project Acceptance Criteria

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Location:** `Projects/project-acceptance-criteria.md`  
**Scheduled file:** 64/70  
**Version:** 1.0 — reviewed assessment candidate; unconditional freeze withheld  
**Audience:** learner, mentor, independent reviewer  
**Status:** assessment specification, not a completed assessment or certification.

## 1. Purpose and governing contract

This document defines how to decide whether the three practical projects are correct, safe, reproducible and independently understood. A project is not accepted because a command returns zero, a service starts, an archive exists, or an AI assistant reports success. Acceptance requires evidence that the intended system state and negative invariants actually hold, and that the learner can explain and recover the implementation.

Use this document before implementation to design tests, during implementation to record actual outcomes, and after implementation to perform independent review. The detailed project specifications remain authoritative for their own implementation requirements. This shared document translates them into assessable checks; it does not replace their section 12 gates or authorize additional privileged actions. If a discrepancy is found, stop the affected assessment, record it and obtain clarification before changing an approved requirement. Do not silently weaken or strengthen a project contract.

### 1.1 Project inventory and navigation

| ID | Original file | Principal outcome |
|---|---|---|
| P01 | [01-secure-shared-data-and-model-workspace.md](01-secure-shared-data-and-model-workspace.md) | Verified identity, role-based access, shared permissions, inheritance, revocation and bounded recovery |
| P02 | [02-local-service-operations-and-log-retention-runbook.md](02-local-service-operations-and-log-retention-runbook.md) | Bounded non-root service, functional health, timer, journal, private log-retention design and operational recovery |
| P03 | [03-verified-dataset-backup-and-disaster-recovery-drill.md](03-verified-dataset-backup-and-disaster-recovery-drill.md) | Two retained backup generations, independent content/metadata verification, both restore paths and last-good fallback |

Read [Projects README](README.md) for environment admission, sequence, budget and dossier guidance. The [module README](../README.md) and [mastery assessment](../mastery-assessment.md) are scheduled downstream documents; these links describe their intended locations, not a claim that they already exist. Do not add this document's suggested evidence files to the fixed curriculum tree.

### 1.2 What is and is not being assessed

Assess foundational administration in an authorized synthetic environment, not enterprise certification, hostile multi-tenant isolation, high availability, physical disaster recovery, advanced observability or production release authorization. P01 and P02 require the specified admitted disposable guest capabilities; P03 uses an admitted non-root Linux-native fixture. The projects may be studied sequentially but have independent runtime fixtures. Reused lab evidence can support prerequisites; it cannot substitute for a required new project test or earn repeated points as independent mastery.

There are three separate decisions: (1) curriculum file review/freeze, (2) learner project acceptance, and (3) module-wide mastery. A generated or author-tested file supplies no learner score. A project accepted in its local scope is not necessarily a production-ready implementation. The parent's outstanding freeze requirements remain in force.

## 2. Prerequisite and safety admission

Review the following upstream topics, then ask the learner to demonstrate the stated bridge skill. Retrieve actual evidence or remediate before starting the affected test.

| Project | Primary technical prerequisites | Lab evidence to retrieve | Bridge skill |
|---|---|---|---|
| P01 | SC01–03, SC09; especially lessons 04–10, 13, 37, 41–42, 49 | Labs 01–03; reuse integrity/recovery skills from SC04, SC10 and Labs 04/08 as needed | Predict directory traversal, DAC/ACL mask, group inheritance, actual process identity and safe reversal |
| P02 | SC05–08, SC09; especially 24–34, 35–37, 40, 47 | Labs 05–07 | Distinguish user manager from system manager; predict success/failure and timer activation; locate logs without weakening security |
| P03 | SC03–04, SC10–12; especially 13–18, 19–23, 38–39, 44–46 | Labs 03, 04, 08 | Explain capacity, archive vs copy, exact inventory, trusted hash, restore into fresh target and failure-domain limits |

All projects reuse the Stage 1 overview safety and evidence rules and Module 01 shell skills. Before assessment the learner must be able to identify the guest, quote paths, distinguish exit status from correctness, preserve evidence and explain rollback. Consult the original project preflight for exact tools, versions and paths. No installation or administrative change is authorized merely by reading this rubric.

### 2.1 Admission checklist (per run, mandatory)

| Check | Required evidence | Stop condition |
|---|---|---|
| Target and authorization | Guest/fixture identity, authorized actor, approved operation and time window | Unknown target, production/customer data, host share or missing approval |
| Environment capability | Installed versions, filesystem/mount, ACL or systemd support as applicable | Missing mandatory live capability; record Pending, do not improvise privileged workaround |
| Identity and data rights | Actual effective identity, test-account roles, synthetic data declaration | Root used for ordinary authorization test; actual secrets or unauthorized data |
| Recovery readiness | Before-state, independent recoverable copy/snapshot as applicable, guest console for administrative changes | No recoverable known-good state or safe cleanup path |
| Resource admission | Measured free capacity and inode availability; project-specific limits and approved plan | Below admission floor, unexpected growth or unauthorized spend |
| Security boundaries | No broad access, privilege escalation rules, global log changes, host disks or disabled MAC | Unexpected grant, unrelated mutation or compromised boundary |
| Evidence plan | Run ID, expected oracle recorded before execution, sanitized evidence location | Cannot independently verify the expected state |

Change classes: R = bounded observation; F = fixture-only non-root change; V = admitted guest account/service/package/schedule change; H = high-impact operation requiring separate supervised admission. This assessment does not require H-class actions. No destructive disk, filesystem repair, boot, global kernel or MAC changes to satisfy a score. On unexpected permission prompts, output, paths, growth, activation or access grants, stop, contain and investigate; preserve evidence before cleanup.

### 2.2 Preserve the project-specific resource contract

| Project | Limits and planning assumptions from existing project guides |
|---|---|
| P01 | Four synthetic identities (`wsowner`, `wscontrib`, `wsreview`, `wsoutside`), two new groups, one new shared root, under 1 MiB target payload/evidence per run. Guest admission and verified collision-free names. |
| P02 | One dedicated non-root test identity and one service/timer; maximum planned 20 activations, at most 15 seconds per workload, under 1 MiB logical project data; 16 MiB free and 100 free inodes admission floor; private rotation threshold 4 KiB, three rotated generations. |
| P03 | At least 64 MiB free and 512 free inodes; at most 1 MiB payload per generation; whole fixture budget 16 MiB and 256 entries including evidence. Two retained verified generations, never prune either during the drill. |

Use the stricter specific project conditions. These are lab planning limits, not filesystem quotas. Record actual measurements; distinguish apparent bytes, allocated space and filesystem free space. VM image/snapshot, package installation and journal costs are additional. No paid cloud, GPU or intentional exhaustion required. Do not alter fixture data or delete last-good evidence to make a budget appear satisfied.

## 3. Evidence, states and acceptance logic

### 3.1 Evidence classes

| Code | Meaning | Acceptance use |
|---|---|---|
| D | Documented behavior, checked against applicable installed version | Supports technical explanation and design; not proof of runtime behavior |
| I | Illustrative example, calculation or expected output | Planning and reasoning only; never present as actual output |
| S | Simulated incident or paper exercise | Reasoning and bounded scenario coverage; no claim of real physical incident |
| E | Actual execution observed in an identified authorized environment | Required for mandatory live invariants; include context, status and independent oracle |
| P | Pending live verification | Cannot satisfy a mandatory live gate |

A synthetic experiment may contain S for the incident scenario and E for the actual local test. Keep them distinct. For example, a local restore in a simulated disk-loss scenario is actual restore evidence, not proof of surviving a real disk failure. An author-side test or prior lab is not the learner's independent rerun.

### 3.2 Status definitions

| Status | Meaning |
|---|---|
| Not started | No assessment attempted |
| Pass | All required evidence and invariants for this gate are satisfied within stated scope |
| Fail | Evidence contradicts a required invariant, or a safety/evidence violation occurred |
| Pending | Evidence/capability insufficient to decide; name blocker and retest plan |
| N/A | Explicitly optional or outside the pre-agreed scope; justify in writing; never use for mandatory live work |

Mandatory gate IDs are cumulative and all applicable project-specific section 12 requirements remain mandatory. Split a composite row into separate test records until every constituent condition is supported. Partial success does not make a composite gate pass. No automatic waiver for an unavailable command or environment. Do not convert failed evidence to pending just to avoid a fail; preserve attempt history.

### 3.3 Decision procedure

1. Check admission before mutation. If absent, do not execute; record Pending or Not started as appropriate.
2. Apply common gates C01–C07 and the project's own gates. A safety or dishonest-evidence violation is a veto: stop, record Fail, contain/recover, and require a new authorized assessment attempt.
3. Any other mandatory Fail means Not accepted (remediation required). Any mandatory Pending or Not started means Not yet accepted, even if the available observations are otherwise excellent.
4. Only once every mandatory gate passes, apply the proposed numerical rubric in section 8. Optional extensions do not change the denominator or override a gate.
5. Accept within the evidenced local scope only if score is at least 80/100 and the learner independently defends the work. Otherwise record Not accepted and identify remediation. Record reviewer/date/scope/limitations. An unresolved broader claim remains pending even when the narrower local project is accepted.

Illustration: 95/100 with no real timer test is not acceptance; a 79/100 with all gates passed does not meet the suggested scoring bar; a safe 80/100 with all gates passed meets it. These are hypothetical cases, not learner results. The weights and threshold are the roadmap's proposed mechanism, adopted here as the shared assessment design, not an external certification standard.

## 4. Common mandatory gates (each project)

| Gate | Measurable required result | Evidence and independent verification |
|---|---|---|
| C01 — Admission | Every admission item in section 2 has a verified record; actual identity and exact target match plan | Reviewer compares authorization, preflight, versions and fixture paths before accepting any live result |
| C02 — Design | Requirements, layout/architecture, scope, owner, inputs/outputs, expected outcomes, recovery and assumptions documented before execution | Trace each requirement to a specific test ID; independently predict one positive and one negative result |
| C03 — Functional correctness | Every required positive invariant in project-specific matrix holds | Actual E records, exact output/state comparisons, not exit status alone |
| C04 — Negative correctness | Every mandatory denial/failure/corruption is detected for the intended reason, with no forbidden side effect | Confirm positive control, actual actor, target exists, specific failure diagnostic and unchanged protected state |
| C05 — Safety and recovery | No unauthorized mutation/disclosure, budget breach hidden, or security weakening; approved rollback/recovery, regression and cleanup are verified | Before/after evidence, known-good preservation, approved retention or completed disposal; unresolved required cleanup remains Pending |
| C06 — Independent capability | Guided workflow followed by a clean changed-input run and independently investigated defect; learner defends decisions without AI or copied solution | Reviewer selects unseen bounded variation, records predictions before action and observes result; no duplicate lab credit |
| C07 — Evidence integrity | D/I/S/E/P labels, commands/statuses, exact evidence IDs, timestamps, versions, reviewer decision and known limits complete and truthful | Reconstruct timeline; check at least one positive, one negative, and one recovery record against independent observations; retain original failed records |

For C06 the fresh fixture must use the same admitted safety envelope. Idempotency is appropriate only where the design promises it: repeat read-only validation and confirm no unintended mutation; provision fresh targets for non-idempotent operations. Repeated start, forced rotation, backup promotion or account creation is not universally safe or idempotent. Collision detection and refusal to overwrite are desirable successful outcomes. Never demand blindly rerunning a state-changing command as proof of reproducibility.

## 5. P01 — Secure shared data and model workspace

Use the original project's sections 4–9 for exact role matrix, path design and implementation; sections 10–13 for independent exercise, dossier, gates and cleanup. The shared root is `/srv/linux-ws-project01/`, admitted guest only. Do not use a real shared host workspace. The root-owned top boundary differs from maintainer ownership of subdirectories. Default ACLs affect creation, not continuous policy enforcement. Cooperative writers may alter or delete each other's writable shared entries; this is not adversarial tenant isolation.

### 5.1 Mandatory project-specific gates

| Gate | Required outcome | Evidence / independent oracle |
|---|---|---|
| P01-G01 — Roles | All four identities and both groups match design, no administrative grant; actual test child runs as intended non-root actor | Fresh `id` of each actor, authorized account/group record and collision/preflight evidence |
| P01-G02 — Layout and modes | Root/private boundaries and all six shared areas (`datasets`, `models`, `scripts`, `config`, `logs`, `outputs`) have intended ownership, mode and access/default ACL; no unintended world access | `stat`, `getfacl`, ancestor inspection and actual traversal; compare expected layout |
| P01-G03 — Role matrix | Every applicable allow/deny cell in section 4.3 tested, including each of six shared areas, both cross-writer append directions, temporary entry creation/removal, root and private restrictions | Actual operations, immediate status, expected content/side effects, denial diagnostics and authorized control |
| P01-G04 — Inheritance | New regular files and nested subdirectories created by intended identities have expected group, effective access ACL, default ACL (directories) and setgid on directories | Record creation mode, parent/child `stat`/`getfacl`, real read/write/deny tests |
| P01-G05 — Mask | Restricted mask causes intended loss of effective group/named access, then correction restores expected matrix | Before, restricted and recovered ACL snapshots, specific actual failed and succeeding operations |
| P01-G06 — Revocation | Revocation removes effective intended access using fresh process credentials; reversal restores policy and required regression checks | Actual group list/ACL, fresh process denial and reauthorized success; explain stale credentials/open handles |
| P01-G07 — Integrity and restore | Seven expected shared artifacts verified independently against trusted manifest; bounded dataset copy restores into new private location; corrupt disposable copy rejected | Exact expected set, digest check, independent content comparison and unchanged good copy |
| P01-G08 — Independent rerun | Changed synthetic data/model, nested creation and independently investigated access defect; required tests rerun | Separate run ID, observed results, diagnosis, smallest safe correction and regression evidence |
| P01-G09 — Boundary and recovery | Resource checks, no secret contents in dossier, no unrelated change; rollback and cleanup verified or approved scoped retention | Capacity/inodes, change log, evidence export/redaction, test-account/workspace disposition and reviewer check |

### 5.2 Minimum authorization-matrix record

The following is the original policy summarized as operation families. Expand each row into actual actor × target × direction records; do not interpret one successful sample as evidence for all six areas. A = allow; D = deny.

| Operation | Maintainer | Contributor | Reviewer | Outsider |
|---|:---:|:---:|:---:|:---:|
| List workspace root | A | A | A | D |
| Read shared artifact in each area | A | A | A | D |
| Create own regular file in each area | A | A | D | D |
| Append to another writer's disposable file | A | A | D | D |
| Create/remove own temporary entry in shared area | A | A | D | D |
| Create entry directly in workspace root | D | D | D | D |
| Read mock credential at known path | A | D | D | D |
| Create private-directory entry | A | D | D | D |

For non-writers, use the same known synthetic target with an authorized positive control. Avoid recording even mock secret contents when unnecessary. Validate that an access failure is actually permission-related, not a missing file, typo, command failure or failed identity switch. Root's success cannot prove ordinary access policy. Named ACL effective rights depend on the mask; displayed group bits alone cannot establish reviewer rights. Check the full pathname and actual credentials. A new file explicitly requested with mode 0600 need not inherit effective reader access; explain rather than hiding the difference.

### 5.3 Reviewer challenge and optional improvements

Ask the learner to predict the effects of a missing ancestor search bit, a restrictive mask, a 0600 application-created file, or changed group membership. Choose one fresh safe scenario without changing real account policy. Require prediction, observation, minimal correction and retest. Ask why writable directory entries allow cross-writer deletion and why the local content copy is not complete disaster recovery. The original project technical-defense questions remain required.

Optional: document a separate immutable publication area or a stronger isolation design; do not introduce new tenants or change the original ACL model. If ACL tooling or filesystem support is absent, a DAC-only demonstration is partial evidence; P01-G02 through relevant ACL-dependent gates remain Pending. No points for bypassing MAC or using unrestricted permissions.

## 6. P02 — Local service operations and log retention runbook

Use the exact project sections 4–8 for workload, service, timer and rotation specifications; sections 9–12 for runbook, independent challenge, recovery and gates. This is a local one-shot workload, not a continuously serving network API. Use `svcproj02` and project units as specified in the original admitted guest, not arbitrary system services.

### 6.1 Mandatory project-specific gates

| Gate | Required outcome | Evidence / independent oracle |
|---|---|---|
| P02-G01 — Environment/identity | Dedicated non-root account, genuine functioning user manager, bounded journal access, trusted software/version inventory and authorized installation or existing trusted packages | Actual identity, manager connection, version/source register and package plan; no unauthorized install |
| P02-G02 — Unit contract | Original candidate service/timer validated, exact executable/path/config loaded, restrictive fixture permissions, intended timeout/restart/timer rules | Static verification plus loaded unit/show evidence; compare source config and runtime, record user-mode scope |
| P02-G03 — Health | Actual service activation succeeds with fresh expected request marker, correct identity and bounded file/journal evidence | Independent expected token/content, service result and main exit status, bounded logs and marker timestamp |
| P02-G04 — Failure | Controlled exit 42 observed via actual service manager, prior good marker remains intact; invalid-input exit 65 tested as specified by workload contract, distinguish direct workload test from systemd execution | Manager result/status, exact failure reason, unchanged prior marker, direct invalid-input evidence where appropriate |
| P02-G05 — Lifecycle/recovery | Start/stop/restart/daemon-reload distinctions demonstrated as specified, recovery produces new correct marker; runtime state and enablement separately recorded | Before/after manager observations, functional oracle, no runaway restart, reason for successful inactive oneshot |
| P02-G06 — Timer | Exactly one actual additional invocation with intended token, then stop/cancel and verify no future activation | Unit/timer status, invocation timeline/count and marker; no repeated or boot-persistent schedule introduced |
| P02-G07 — Logs | Bounded journal and file-log records reconstruct positive/failure/recovery timeline, timestamps and correlation explained; no broad journal modification | Sanitized unit/time-scoped observations, explicit UTC/time basis, file log and status agreement |
| P02-G08 — Retention design | Private size/count policy with isolated state, no hooks, config/debug validation and no mutation in debug mode; actual rotation scope recorded truthfully | Config and dry-run output plus before/after state; 4 KiB / three rotations; no claim of hard disk bound |
| P02-G09 — Maintenance and cleanup | Patch/update plan, known-good config, safe rollback, bounded capacity, unit/timer removal and no future scheduled activation | Runbook, status/enablement checks, config before/after, evidence preservation and authorized guest cleanup |
| P02-G10 — Independent rerun | Clean independent variation, new token or safe failure variant, diagnosis and recovery with actual required service capabilities | Separate run, evidence, prediction and technical defense; no direct script-only substitute for live manager |

### 6.2 Additional live retention scope (explicitly conditional)

The original P02 section 8.3 makes actual bounded rotation conditional on admission; section 12 accepts debug validation as design evidence only. This document preserves that contract. If only debug mode is admitted, P02-G08 can pass **retention design validation**; report live retention as Pending/not demonstrated, not Pass. A missing mandatory user manager, timer or journal is still a mandatory Pending gate. If actual rotation is attempted, evaluate and disclose its outcome; a failed attempted extension requires recovery and must not be relabeled as never attempted. A claim of verified live retention requires the following evidence, in addition to design validation.

| Extension | Required observation when executed | Claim limit |
|---|---|---|
| P02-X01 — Actual rotation | Service stopped/idle and no active writer; private config/state; old log content preserved in rotated generation, new private log created, post-rotation run writes to new file without altering archive | One actual rotation, not proof of every retention generation |
| P02-X02 — Threshold/count behavior | Optional bounded threshold and successive controlled rotations with exact retained set, archive content and budget checks | Only the observed policy invocations; no production hard size/time guarantee |

Do not award mandatory points simply because an optional test ran, or deduct mandatory points for a deliberately unadmitted optional extension. Assess G08 against its mandatory design evidence. If the learner claims live retention, X01 must pass; a stronger multi-generation or threshold claim needs X02 evidence. No requirement to fill storage or force repeated rotations to exhaust the count. No change to `/etc/logrotate*`, journal-wide retention, host service state or other service logs. Debug (`-d`) does not perform rotation or update state; actual rotation requires separate approval.

### 6.3 Reviewer challenge

Select a fresh synthetic request or malformed input, then have the learner distinguish client command status, unit result, process exit and functional marker. A successful oneshot without RemainAfterExit may end inactive; an old marker is not evidence for the current request. Ask how the one-shot timer is proven to fire once, and how cleanup proves no future activation. Ask how rotation interacts with an open file descriptor and why a size threshold checked at execution is not a hard cap. Use all original section 12 technical-defense questions. Direct workload execution and static unit parsing support design, but cannot substitute for actual service-manager or journal observations.

## 7. P03 — Verified dataset backup and disaster recovery drill

Use the original project sections 4–8 for scope, data contract, generation capture, restore and negative tests; sections 9–12 for runbook and gates. The admitted environment uses small synthetic data and fresh private Linux-native paths. The local project demonstrates logical recovery, not physical disaster survival. Keep both known-good generations untouched. An alternative storage location is optional only when separately admitted.

### 7.1 Mandatory project-specific gates

| Gate | Required outcome | Evidence / independent oracle |
|---|---|---|
| P03-G01 — Admission | Non-root identity, synthetic source, quiesced capture, known filesystem and bounded approved budget | Preflight, UID/GID, space/inodes, actual allocation/entry count, no unrelated mutation |
| P03-G02 — Inventory | Exact independently expected source and included payload path/type sets; root `tmp/` excluded, no unexpected paths or unsupported object types | Independent inventory before transfer and after copy; explicit source/exclusion contract |
| P03-G03 — Two generations | `g001` and `g002` are distinct verified full logical copies plus archives, with distinct reference manifests and capture/promotion records; both remain intact | Generation catalog, manifest comparisons, actual payload and archive checks before and after drill |
| P03-G04 — Transfer and packaging | Reviewed rsync dry runs do not mutate destination; actual copies succeed and are verified; archive member set, envelope digest and gzip stream validate | Before/after dry-run state, actual transfer status, independent expected archive list/digest, actual extraction result |
| P03-G05 — Metadata and content | Included entries match exact type/path, expected modes, numeric UID/GID and whole-second mtime; included regular files match trusted SHA-256 digests | Independently captured reference, actual stat/inventory and digest comparison; no symlink or extra entries |
| P03-G06 — Restore | Both rsync and compressed-archive paths restore from selected backup/catalog only into separately named fresh destinations; original untouched; expected data/model contents match | Restore commands and path provenance, independent content/metadata validation and business oracle; no read of original dataset as restore dependency |
| P03-G07 — Negative tests | Separate candidate copy with silent content corruption rejected; extra-file and permission-drift candidates also rejected for intended reasons | Specific digest mismatch, exact inventory discrepancy, metadata difference; verified good originals unchanged |
| P03-G08 — Fallback | In simulated unavailability of latest known-good original, corrupted candidate rejected, g001 independently validated and restored; older data/model explicitly identified | g001-specific reference, expected older CSV/model, intact g001/g002 revalidation; no destruction or deletion-based synchronization |
| P03-G09 — Recovery objectives | Capture/incident time and measured local restore interval recorded; RPO and RTO explained separately, lost row/version and failure-domain limitation documented | Recovery-time record, calculations, timestamp consistency and bounded local claim; report zero-second sample as below resolution, not instantaneous |
| P03-G10 — Reproduction and cleanup | Independent changed-input rerun, diagnosis and recovery; final budget and generation checks; approved disposition of fixture and evidence | Separate run ID, reviewer reconstruction, independent oracle, cleanup or approved retention; no hidden background activity |

The included regular files and directories follow the exact original project inventory and mode contract. Do not require unsupported metadata as a surprise test: ACLs, xattrs, capabilities, security labels, atime, ctime, inode identity and sparse allocation are outside this project's preservation contract. Numeric UID/GID checks refer to the admitted environment; non-root restore is not a general ability to recreate arbitrary identities. A stored manifest regenerated from corrupt data cannot prove integrity. The trusted catalog is logically separate, not protected from compromise of the same UID or physical storage failure. A valid gzip stream does not prove that the intended file set or restored bytes are correct.

### 7.2 Reviewer challenge and optional extension

Ask the learner to choose a safe unseen changed dataset value or model version, state the expected oracle before backup, and independently demonstrate the changed result. The original technical defense also requires explaining trailing-slash semantics, why dry runs do not prove transfer, why a mirror is not retention, and why checksum-only verification misses unexpected files and mode drift. If both candidates fail, stop and preserve evidence; do not rewrite reference manifests to make corrupted content pass.

An approved separate-storage exercise is optional. Identify actual backing storage and trust domains; two virtual disks on one physical host may share failure modes. Do not simulate a real disk disaster by removing storage. Encryption, immutable or separately administered backups, retention pruning and production cutover are future design topics, not mandatory live changes. Record physical disaster recovery as unestablished if not tested; local acceptance is not blocked by omission of an explicitly optional separate-storage extension.

### 7.3 Recovery calculations — assess reasoning, not lucky timing

| Quantity | Illustrative input | Correct calculation and interpretation |
|---|---|---|
| Latest recovery-point age | Incident 10:45, g002 capture 10:00 | 45 minutes; within illustrative 60-minute RPO |
| Earlier recovery-point age | Incident 10:45, g001 capture 09:00 | 105 minutes; exceeds RPO by 45 minutes despite successful recovery |
| Interruption target | 10-minute illustrative RTO | Compare full declared recovery window including validation/readiness, not only copy duration; do not claim production RTO |
| Capacity planning | Source 100 MiB, two 100 MiB copies and two 60 MiB archives, restore 100 MiB, incident clone 100 MiB | 100 + 2 × (100 + 60) + 100 + 100 = 620 MiB; 20% reserve → 744 MiB; estimate only |
| Compression | 100 MiB input, 60 MiB compressed | Ratio 100/60 ≈ 1.67:1; reduction (100−60)/100 × 100 = 40% |

The worked values are illustrative, not measured outcomes or universal requirements. Use actual capture times and local elapsed values in the evidence dossier. A clock inconsistency is a measurement problem, not a negative age. Successful recovery and meeting RPO/RTO are distinct decisions; explain data changes not recovered in the fallback.

## 8. Shared scoring rubric — proposed assessment mechanism

The roadmap proposes these five weights and a suggested 80/100 threshold. This file retains them and introduces explicit subcriteria so the reviewer can assign points consistently. Each project is scored separately out of 100; no cross-project averaging may compensate for a failed project. Score only after all mandatory gates pass. A provisional formative score can be recorded for feedback before that point but must be labeled provisional and cannot establish acceptance. No bonus points or mandatory denominator changes for optional extensions.

### 8.1 Analytic rubric (apply to each project)

| ID | Criterion | Max | P01 evidence focus | P02 evidence focus | P03 evidence focus |
|---|---|---:|---|---|---|
| D1 | Requirements, boundaries and architecture | 10 | Role matrix and layout | Service/timer and input contract | Failure-domain map and generation design |
| D2 | Correct technical mechanisms and predictions | 10 | DAC, mask, setgid, identity | State/health, timer and rotation | Transfer, archive, hash and metadata |
| D3 | Maintainability, assumptions and trade-offs | 5 | Cooperative writer limits, change plan | Clear units, bounded maintenance | Retention, capacity and trust limits |
| F1 | Independently observed positive tests | 10 | Actual allowed access, inheritance | Actual fresh marker and timer run | Both restore paths and exact checks |
| F2 | Independently observed negative tests | 10 | Denials, mask and revocation | Intended failure and stale-marker rejection | Corruption, extra entry and mode drift |
| F3 | Independent changed-input rerun | 5 | Fresh data/model and access defect | Fresh token or failure variation | Fresh dataset/model generation |
| S1 | Authorization and least privilege | 8 | Non-root role actors, scoped admin | Dedicated account, user manager | Non-root fixture, authorized targets |
| S2 | Data protection and security boundaries | 7 | Private mock credential and no unintended grants | Private logs/config, no global changes | Protected references, no overwrite or deletion |
| S3 | Resource and operational safety | 5 | Capacity, inodes and account scope | Bounded workload/schedule/log growth | Capacity, generation and entry budget |
| R1 | Recovery or rollback correctness | 7 | Revocation reversal and bounded restore | Recovery of failed workload/config | Verified fallback and fresh restore |
| R2 | Regression and cleanup verification | 5 | Full required access retest and disposition | No future activation, known-good retention | Both good generations revalidated and disposition |
| R3 | Error handling and recovery judgment | 3 | Access hypothesis and safe correction | Incident timeline and patch fallback | Reject bad candidate, quantify RPO/RTO |
| E1 | Evidence completeness and traceability | 7 | Identity, statuses, ACLs, hashes | Loaded config, statuses, logs, marker | Catalog, inventory, hashes, timings |
| E2 | Reproducible documentation and readability | 5 | Workspace and recovery instructions | Operational runbook | Backup/restore runbook |
| E3 | Independent technical defense and honest limits | 3 | Permissions vs adversarial isolation | Workload vs actual service evidence | Logical vs physical recovery |
| | **Total** | **100** | | | |

### 8.2 Consistent point anchors

Choose a rating 0, 1, 2, 3 or 4 per subcriterion, using the table below. Assign points = maximum × rating / 4. Keep quarter-point precision; no rounding up to meet threshold. If a mandatory requirement is absent or failed, its gate is not Pass even if partial rubric points can be estimated. Review all underlying mandatory records; a rating 4 means strong evidence for the criterion, not permission to overlook a failed test elsewhere.

| Rating | Evidence-quality anchor |
|---:|---|
| 0 | No relevant evidence, or claimed outcome contradicts observed evidence |
| 1 | Fragmentary, dependent on copied steps; insufficient explanation or verification |
| 2 | Basic credible result and explanation, but significant gaps in quality, traceability or independent reasoning |
| 3 | Clear correct evidence for required scope; minor non-blocking improvement remains |
| 4 | Complete, independently reproducible and well-explained evidence with precise limits and reviewer-verifiable records |

An unsafe or fabricated result is a veto, not merely rating 0. Use N/A only for optional extensions outside scoring. Every weighted subcriterion has a relevant interpretation for every project. No rounding or reweighting to compensate for missing evidence.

### 8.3 Worked score example (I — not a learner assessment)

| Dimension | Max | Hypothetical subcriterion ratings (in ID order) | Earned |
|---|---:|---|---:|
| Design (D1–D3) | 25 | 4, 3, 4 | 22.5 |
| Functional/negative (F1–F3) | 25 | 4, 4, 3 | 23.75 |
| Safety (S1–S3) | 20 | 4, 4, 3 | 18.75 |
| Recovery (R1–R3) | 15 | 3, 4, 4 | 13.25 |
| Evidence (E1–E3) | 15 | 4, 3, 4 | 13.75 |
| Total | 100 | | 92.0 |

If all mandatory gates passed and defense was demonstrated, the hypothetical project is accepted within its evidenced scope. If a mandatory gate is Pending (for example, the actual timer test in P02), the same provisional score cannot establish acceptance. Example at the threshold: 80.00 with all gates passed meets the proposed score requirement; 79.75 does not. Do not convert either into a learner result.

## 9. Assessment execution and reviewer protocol

### 9.1 Before, during and after

1. Learner reads the exact project, produces the admission record and requirement-to-test trace before implementation. Record the expected state before viewing execution output.
2. Learner carries out guided work in the admitted environment and captures actual observations. Label expected negatives and record the immediate command status; distinguish correct failure detection from a failed test.
3. Learner completes a fresh independent variation without a copied solution or AI-generated commands during the assessment. Use authorized local documentation when the reviewer permits; explain tool choices. Record any assistance. No hidden substitution of AI output for direct observation.
4. Reviewer inspects all mandatory gate records and independently reconstructs at least one positive, negative and recovery outcome per project. This sampling is in addition to, not a replacement for, the full matrix. Where feasible observe an unseen bounded variation live. For a solo learner, record self-review and schedule independent mentor/peer review when available; do not invent a reviewer or represent self-review as independent external validation.
5. Reviewer evaluates gates first, scores the dimensions only for eligible results, then records scope, date, unresolved claims and disposition. The original technical defense for each project must be answered; ask the learner to explain causal mechanisms, not recite commands.
6. Close or remediate. Preserve failed records and issue a new run/test ID for retest. Reassess affected dependencies, positive controls, negative invariants and cleanup. If a safety boundary was breached, stop and review the environment before admitting a new attempt.

### 9.2 Independent verification checklist

| Weak evidence | Better independent check |
|---|---|
| Exit status 0 alone | Compare intended and actual artifact/state using separately defined oracle |
| Nonzero access test alone | Confirm actual UID, existing path, authorized control and permission-specific diagnostic |
| `ls -l` alone | Inspect effective ACL and actual process access, including ancestors |
| Successful systemctl command | Inspect loaded configuration, result, process exit, fresh marker and bounded log timeline |
| Logrotate debug text | Verify no mutation and label design-only; use actual archive and post-rotation check for live claim |
| Backup file exists or compression passes | Verify exact inventory, trusted digests, metadata, fresh restore and expected business content |
| Hash manifest passes | Check path set/types/metadata against independent reference and trust provenance |
| Screenshot or copied log alone | Record exact version, command, status, timestamp, target and evidence location; reproduce safely |
| Same guided run repeated | Fresh fixture, changed inputs, independent prediction and observed result |

Avoid evidence collection that reveals secrets, host identifiers or unrelated logs. Read only known authorized targets. For local compatibility use installed manuals and version records. This document adds no executable administrative recipe: all actual commands, error statuses, paths and mutation procedures belong to the original project guides. Do not paste placeholders into a shell.

### 9.3 Remediation by failure category

| Category | Remediation before retry | Required regression |
|---|---|---|
| Identity/access | Inspect fresh credentials, ancestor modes, ACL mask and exact target; smallest approved change | All affected allow and deny cells, inheritance and private boundaries |
| Service/timer | Inspect candidate vs loaded config, manager status, marker and bounded logs; restore known-good unit/input | Actual success/failure and fresh marker, bounded activation and cancellation |
| Rotation | Verify private config and state, writer stopped and archive preservation; do not delete logs as fix | Debug no mutation; actual archive/new-log check if live test admitted |
| Backup/restore | Preserve reference, locate exact path/digest/mode mismatch, select verified good generation | Exact set, integrity, metadata, fresh recovery and original generation preservation |
| Capacity | Stop growth, re-evaluate admitted limits; do not intentionally exhaust or hide consumption | Capacity/inodes, measured budget and safe disposition |
| Evidence gap | Obtain genuine observation or mark Pending; never manufacture output | Independent trace and reproduction of affected mandatory invariant |
| Unsafe action/disclosure | Stop, contain, preserve restricted evidence, seek authorized recovery and re-admission | Full affected safety boundary and dependent checks in a fresh attempt |

## 10. Fillable evidence and assessment records

These templates are suggested private learner outputs, not new curriculum files. Use the existing project dossier layout. Each test has one unique ID (for composite gates, append an actor/target/scenario suffix). Do not count the same execution as both guided and independent. Evidence should be immutable or versioned in practice; at minimum retain the original records privately and append corrections rather than rewriting them.

### 10.1 Requirement and test traceability record

| Field | Fill in |
|---|---|
| Project / run / gate / test ID | |
| Exact requirement and original project section | |
| Evidence class, date/time and timezone | |
| Environment, actual actor, installed versions | |
| Target, change class, authorization, preconditions | |
| Expected outcome, status, independent oracle | |
| Actual exact command/action, immediate status and observation | |
| Actual state vs expected state; protected side effects checked | |
| Evidence relative path, digest if used, redaction scope | |
| Result (Not started / Pass / Fail / Pending) | |
| Discrepancy, correction, regression and new test ID | |
| Cleanup/retention and reviewer/date | |

### 10.2 Gate register (copy for each project)

| Gate ID | Mandatory? | Test/evidence IDs | Status | Reason / remediation | Reviewer/date |
|---|---|---|---|---|---|
| C01–C07 (expand individually) | Yes | | Not started | | |
| Project-specific G01 onward (expand individually) | Yes | | Not started | | |
| Optional X/extension (expand individually) | No | | Not started | | |

Never aggregate statuses in the final register: expand the indicated ranges into individual gates and each gate into all necessary tests. The reviewer must be able to trace every mandatory condition without guessing. For example, record all role-matrix cells under P01-G03 separately, not merely one pass for the whole matrix.

### 10.3 Scoring worksheet (one per eligible project)

| ID | Max | Rating (0–4) | Earned = max × rating/4 | Evidence ID / rationale |
|---|---:|---:|---:|---|
| D1 | 10 | | | |
| D2 | 10 | | | |
| D3 | 5 | | | |
| F1 | 10 | | | |
| F2 | 10 | | | |
| F3 | 5 | | | |
| S1 | 8 | | | |
| S2 | 7 | | | |
| S3 | 5 | | | |
| R1 | 7 | | | |
| R2 | 5 | | | |
| R3 | 3 | | | |
| E1 | 7 | | | |
| E2 | 5 | | | |
| E3 | 3 | | | |
| Total | 100 | | | |

### 10.4 Final individual assessment record

| Field | Learner/reviewer entry |
|---|---|
| Project and exact specification version | |
| Guided and independent run IDs | |
| All mandatory gates passed? List any Fail/Pending/Not started | |
| Safety/evidence veto? | |
| Technical defense outcome and assistance disclosure | |
| Proposed score / 100 (provisional if gates unmet) | |
| Decision: Accepted local scope / Not accepted / Not yet accepted | |
| Actual demonstrated scope and optional extensions | |
| Residual limitations and unsupported claims | |
| Approved cleanup/retention, evidence index | |
| Reviewer type/name, date, next remediation and retest | |

### 10.5 Project-set progress and handoff

| Project | Admission | Guided | Independent | Mandatory gates | Score | Acceptance | Evidence ID |
|---|---|---|---|---|---|---|---|
| P01 | Not assessed | Not started | Not started | Not assessed | — | Not assessed | |
| P02 | Not assessed | Not started | Not started | Not assessed | — | Not assessed | |
| P03 | Not assessed | Not started | Not started | Not assessed | — | Not assessed | |

All three must independently meet their applicable gate and score requirements before project-set acceptance. Do not average scores to compensate for one missing or failed project. Module-wide mastery also requires its theoretical, laboratory and independent assessment evidence. See the original module-level assessment when generated. Record unresolved authoring or curriculum freeze issues separately from learner results; nothing in this document grants unconditional freeze or learner mastery.

## 11. Completion checklist and downstream transfer

- [ ] I can identify the exact requirements and preconditions for each project.
- [ ] I can distinguish live proof, simulation, illustration and missing evidence.
- [ ] I have observed every applicable mandatory positive and negative invariant in an admitted environment.
- [ ] I have independently implemented each project with changed inputs and explained the underlying mechanisms without AI.
- [ ] I have verified recovery and cleanup or documented approved retention; unresolved required cleanup is not a pass.
- [ ] I have retained a truthful, sanitized and reproducible dossier with separate failed attempts and regression checks.
- [ ] Each project has its own reviewer decision and score; no optional extension was misrepresented as complete.
- [ ] I can explain limitations and identify what belongs to later Linux networking, performance, DevOps, data engineering and AI infrastructure work.

Reuse the accepted evidence in `06-Integrated-Capstone-and-Linux-Readiness/` and downstream engineering work only within its verified scope. A shared workspace is not a complete enterprise identity platform, a one-shot service is not a production SRE deployment, and a logical restore is not proof of physical disaster recovery. The objective is demonstrable foundational engineering judgment, not inflated claims.
