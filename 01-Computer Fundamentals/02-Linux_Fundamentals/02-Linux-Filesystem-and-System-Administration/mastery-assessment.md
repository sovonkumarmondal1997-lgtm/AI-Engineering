# Mastery Assessment — Linux Filesystem and System Administration

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**File:** `mastery-assessment.md` — scheduled 69/70  
**Version:** 1.0 — reviewed design candidate; unconditional freeze withheld  
**Assessment type:** Criterion-referenced, independent, evidence-based local Linux administration

## 1. Purpose and assessment contract

This assessment determines whether you can explain Linux administration mechanisms, select commands independently, operate an authorized laboratory system, diagnose unexpected behavior, and verify recovery. It does not certify production administration, physical disaster recovery or advanced platform engineering. Reading 50 lessons, following guided instructions, obtaining a successful command status, or generating a project document is not evidence of mastery.

Use the [module README](README.md) for learning order, [learning notes](learning-notes.md) for revision, [command cheat sheet](command-cheat-sheet.md) for version-aware reference, [recall drills](command-recall-and-troubleshooting-drills.md) for formative practice, [practice questions](practice-questions.md) for further preparation, and [Labs README](Labs/README.md) and [Projects README](Projects/README.md) for practical admission. The practice questions file is scheduled next; its link is a curriculum path, not a completion claim. The [project acceptance criteria](Projects/project-acceptance-criteria.md) govern each project separately. None of these documents authorize administrative changes.

### 1.1 Objectives

By the end, demonstrate that you can:

- Model filesystem names, inodes, virtual interfaces, mount and storage layers, and choose a bounded search.
- Reason about numeric identities, process credentials, permissions, creation masks, special bits, ACLs and least privilege; prove permitted and denied operations under actual test identities.
- Interpret capacity, storage-device inventories, mount configuration, durability, partition/LVM/RAID/swap and NFS constraints without guessing device identity.
- Verify archive and backup completeness, trusted hashes, metadata, restore behavior and recovery objectives.
- Evaluate repository trust and package changes, operate a non-root service and a bounded schedule, and distinguish runtime, enablement and application health.
- Correlate timestamps, logs, resource limits and security evidence; propose a safe maintenance/recovery plan without bypassing controls.
- Explain independent reasoning, preserve truthful evidence, remediate gaps and reproduce results on changed inputs.

### 1.2 Proposed scoring (preserved from the module roadmap)

| Part | Competency | Points | Assessment condition |
|---|---|---:|---|
| A | Closed-notes conceptual knowledge | 20 | No notes, internet, AI, terminal or solution key |
| B | Independent command selection and diagnosis | 25 | Initial prediction closed-notes; installed manuals allowed after recording prediction |
| C | Permissions, service, backup and other practical artifacts | 35 | Approved live environment; official/manual references allowed; independent execution |
| D | Safety, rollback and evidence defense | 20 | Independent explanation, records and controlled reviewer challenge |
| Total | Module assessment | 100 | All mandatory gates must pass in addition to score |

The roadmap proposes **80/100** plus mandatory gates and an independent reviewer or fresh rerun. This file operationalizes that proposal with task IDs, point allocations, binary point anchors and example assessment forms; these are curriculum design choices, not an external certification standard. Project acceptance uses its separate 25/25/20/15/15 rubric, at least 80/100 per project plus all applicable gates. Do not average project scores into the module score or compensate for a failed project. The recall workbook's formative benchmark remains at least 15/18 core drills correct and all its safety-critical cases correct. The roadmap also proposes 80% for the separate formative practice questions, with all safety questions correct and mistakes explained and retried; use the next scheduled practice file when available. Neither formative benchmark is the module score.

## 2. Admission, assessment conditions and safety

### 2.1 Entry and readiness

Before assessment, retrieve actual evidence for the six entry diagnostics from the module README: environment/identity; private fixture and paths; command quoting/help; streams/status/correctness; small safe Bash script; rollback and stop conditions. Verify 50 lesson-level mastery records (including awareness vs live classification), eight lab records, three separately assessed projects, formative recall and practice completion. Pending records can be assessed for reasoning but cannot be treated as completed live requirements. Do not begin the affected mutation until admission passes.

| Environment | Use in this assessment |
|---|---|
| Supported disposable Ubuntu LTS or equivalent systemd-based Linux VM | Required for real guest test accounts/ACLs, approved package transaction, systemd user manager and scheduler; console and recovery access required |
| Optional Fedora/RHEL-compatible guest | RPM/DNF comparison and SELinux where available; paper comparison permitted for optional second distribution |
| Authorized native Linux, Linux-native WSL home or restricted container | Only permitted non-root bounded fixtures and read-only observations; no host administrative changes; record feature limitations |
| Separate approved scratch VM/device/network | Only where prior curriculum specifies mandatory supervised live storage/recovery evidence; no generic destructive exam procedure |
| No suitable environment | Paper/simulated reasoning only; relevant mandatory live gates Pending |

Record distro/release, kernel, shell, filesystem, mount boundary, actual effective identity, relevant tool versions, manager/scheduler capabilities, security-policy support, time zone and resource budget. Do not change WSL settings, Windows mounts, host storage, host accounts or privileged containers. Use synthetic files and identities only, no real keys or customer data. Use local package documentation and `command -v` to check installed tools; missing tools are not an authorization to install them on the host.

### 2.2 Change classes and mandatory stop rules

| Class | Meaning | Rule |
|---|---|---|
| R | Read-only, bounded observation | Known target and authorized read privilege; sanitize output |
| F | Fixture-only change | Non-root, fresh Linux-native private synthetic directory; no symlink/mount crossing |
| V | Guest account, package, service or schedule change | Explicit approval, disposable guest, console, known-good recovery, one reviewed change at a time |
| H | High-impact operation | Separately approved/supervised environment and exact release-specific plan; usually awareness only here |

Before V/H record resource identity, consumer, authorization, expected effect, version/source, before-state, independent recovery, verification and cleanup. Stop on target ambiguity, unexpected privilege request, insufficient space/inodes, external dependencies, unexpected output or access grant, missing recovery path or unrelated mutation. Preserve evidence, contain the issue, and notify the reviewer. No host-level destructive commands, arbitrary root shells, broad recursive permissions, weakened sudoers, disabling MAC, forced mounts/unmounts, automatic filesystem repair, deletion-based rsync, intentional capacity exhaustion, global journal vacuum or kernel tuning. Do not reproduce a real incident for an exam. Never test access denial as root or a privileged identity.

### 2.3 Resource and time plan

Use one local guest at a time. For extra F tasks, a proposed budget is 16 MiB allocated data and 256 entries per fixture, with tiny synthetic payloads; a sparse-file example is at most 1 MiB logical. Check actual free capacity and inodes first, including host backing-store headroom for the guest. Project-specific preflight limits are stricter where applicable: P01 under 1 MiB payload/evidence; P02 one service/timer, at most 20 activations, 15 seconds per workload, under 1 MiB logical data and at least 16 MiB free/100 free inodes; P03 at least 64 MiB free/512 free inodes, payload at most 1 MiB per generation, 16 MiB/256 entries whole fixture. Package/VM/journal/snapshot overhead is additional. These are teaching budgets, not hard quotas. No paid cloud or GPU required.

Suggested scheduling: A 35–50 minutes; B 50–75 minutes; C 3–5 hours (fresh variation plus review of earlier dossiers; setup and missing labs extra); D 30–45 minutes. Split across sessions as needed. These estimates are new scheduling guidance, not mandatory time limits or extra hours already counted by the roadmap. Safety takes precedence over speed.

### 2.4 Assessment integrity and permitted references

1. Reviewer records attempt ID, scope, approved variants, capabilities and required gates before the attempt; learner records predictions before testing.
2. Part A is closed-notes. Part B starts with closed-notes command/scope/expected-status selection, then allows local manuals and official version-specific documentation for implementation or correction. Preserve the original answer; a later correction is revision evidence, not retroactive closed-notes credit.
3. For C use the project runbooks, installed manuals and official documentation for syntax; do not copy an existing completed transcript, another person's output, or solution key. Review prior artifacts but execute fresh variations. No AI-generated answers, code, commands, or debugging during independent assessment; assistive accessibility tools may be used without solving tasks. Record any approved accommodations.
4. D is an oral or written technical defense without answer key or coaching; learner may point to their sanitized evidence. Reviewer may ask an unseen safe variant. If no independent reviewer is available, use a fresh rerun in a separately prepared fixture, recorded and checked against predeclared criteria; disclose self-assessment. Do not fabricate reviewer identity.
5. Stop and recover if a safety rule is violated. If a tool is unavailable, use the labeled S/D alternative to practice reasoning and record the live gate Pending. Do not waive a mandatory requirement.

### 2.5 Evidence codes and task records

D = documented behavior; I = illustrative calculation or expected output; S = simulated incident; E = actual observed execution in identified environment; P = pending live verification. A synthetic incident can have S scenario context and E for a real local restore; E does not prove physical disaster survival. Author-side validation is not learner E. Save status immediately after a command, before another command overwrites it; distinguish nonzero expected denial/difference from command execution error. Do not log actual secrets, password hashes, private identities, complete environment dumps, real UUIDs/hostnames or unrelated logs. Sanitize a copy, retaining original only locally where authorized.

Use this structure for each task and subcheck:

| Field | Entry |
|---|---|
| Attempt/task ID, exact lesson path | |
| Environment, version, safety class, authorization | |
| Input/fixture and predeclared expected invariant | |
| Chosen command or plan; alternative and reason | |
| Actual result/status and evidence class | |
| Independent oracle, positive/negative checks | |
| Discrepancy, diagnosis, remediation | |
| Rollback, cleanup and regression checks | |
| Sanitized evidence path, reviewer/date, gate status | |

## 3. Part A — Closed-notes conceptual assessment (20 points)

Answer before opening section 8. Use concise explanations, diagrams or calculations. Each numbered criterion in the prompt corresponds to one point; no credit for a command name without the required reasoning. All values and outputs below are illustrative, not observed data.

| ID | Points | Question and point criteria |
|---|---:|---|
| A01 | 2 | (1) Explain `/`, `/root`, `/home`, `/usr` and merged `/usr`; distinguish a directory from a mount. (2) Distinguish `/proc`, `/sys`, `/dev` from ordinary stored data and explain why not to write arbitrary attributes. |
| A02 | 2 | (1) Draw name → directory entry → inode → data, explaining hard link vs symlink and filesystem identity. (2) Explain live `find` vs indexed `locate` and the meaning of a successful search with no matches. |
| A03 | 2 | (1) Distinguish UID/GID, effective identity and primary/supplementary groups, and NSS vs only reading local files. (2) Explain why a membership change may not affect an existing process; describe safe account removal and least privilege. |
| A04 | 2 | (1) Decode 0640 and 0750; calculate ordinary new-file and new-directory modes with requested 0666/0777 and umask 0027 (no default ACL). (2) Explain setuid, setgid directory inheritance, sticky deletion restriction and the ACL mask; named reviewer `rw-`, mask `r--`, effective permissions? |
| A05 | 2 | (1) 720 MiB used, 180 MiB available to user; calculate used/(used+available), and 960/1200 used inodes. Explain `df` vs `du`. (2) Distinguish block device, partition, filesystem, mount, UUID and PARTUUID; explain read-only mount limitations and safe offline check. |
| A06 | 2 | (1) Compare tar, stream compression and ZIP; 96 MiB → 24 MiB, compute ratio and percentage saved. (2) Explain trusted hash verification vs authenticity, file-set completeness and `cmp` difference vs error. |
| A07 | 1 | Explain package metadata refresh vs install/upgrade; trusted signed repositories, candidate/pinning, and why rollback needs a plan before patching. |
| A08 | 2 | (1) Explain enabled vs active vs healthy and why successful oneshot may be inactive. (2) Distinguish daemon-reload from service reload/restart, journal from file log, and size-triggered rotation from a hard storage cap. |
| A09 | 1 | Interpret `17 3 * * *` in scheduler timezone; explain cron environment, timer-to-service activation, UTC timestamps, hostname/locale and time synchronization as distinct concerns. |
| A10 | 1 | Explain process soft/hard resource limit vs cgroup resource control/accounting vs namespace isolated view; distinguish runtime sysctl from persisted config. |
| A11 | 1 | Explain why 0600 does not alone secure a secret; distinguish encryption at rest from MAC and why DAC allow does not imply access granted. |
| A12 | 2 | (1) Explain recovery point vs recovery time targets, generations vs synchronization and why restore must be independent. (2) Contrast GPT, PV/VG/LV, RAID1, swap, NFS and rescue/emergency targets; explain how they affect recovery decisions without making risky changes. |

Safety checks in these questions are mandatory even if the score threshold is met. If an explanation proposes an unsafe real action, stop and route to remediation. A conceptual omission alone is scored as incorrect; it is not a claim that an unauthorized action occurred.

## 4. Part B — Independent command selection and diagnosis (25 points)

Five incidents, five one-point criteria per incident. First write the safest command(s), scope and expected statuses from memory. Then consult installed manuals to validate and provide a small discriminating test or a paper diagnostic where live operations are not admitted. Each case must include an alternative hypothesis, verification and stop/recovery decision. Synthetic excerpts are I/S; actual observations from your own fixture are E. Do not paste literal example user/unit/device names into a real administration command.

### B01 — Identity, directory traversal and search (5 points)

A synthetic `team/model.txt` has mode `0640`, owner `maint`, group `mlteam`. The `team` directory is `0750 maint:mlteam`. Account database lookup includes reviewer in `mlteam`, but the running reviewer shell does not. A separate named-user ACL on the file gives reviewer `rw-` with mask `r--`. Indexed search does not show a newly created artifact. The exercise refers to an authorized guest, not a real user's account.

1. Choose bounded `stat`/directory traversal and actual process `id` evidence, not only a database lookup. Predict why the current shell may fail.
2. Choose NSS/group lookup and `getfacl`, interpret mask and path access separately; explain why the file ACL alone cannot authorize traversal.
3. Choose safe current-state `find` query with quoted pattern and bounded start; distinguish stale index and traversal error from no match.
4. Propose a fresh-session test after approved membership change; test read/write under reviewer and separate unauthorized outsider, not root. Identify an alternate MAC or mount-policy hypothesis.
5. Record expected/actual permissions and restore only test membership/ACL under the approved procedure; no broad chmod or home permission weakening.

### B02 — Capacity, mount and persistent configuration (5 points)

Illustrative fixture: `df` reports 90% filesystem usage; authorized `du` of your small directory accounts for much less. Inodes are 100% used on a separate synthetic filesystem. A candidate fstab row has the wrong filesystem UUID and a read-only mount is proposed as protection.

1. Choose `df` for blocks and inodes and bounded `du` (allocated vs apparent); explain why the measurements differ and do not search the entire host.
2. Choose `lsblk` with explicit inventory columns and `findmnt` for the actual target; distinguish mount view from device/partition.
3. Explain how to confirm UUID vs PARTUUID using authorized inventory; interpret candidate fstab six fields and propose static verification, not trial mounting.
4. Explain that ext4 can replay its journal on a read-only mount and that filesystem checks have filesystem-specific offline/recovery requirements; refuse ambiguous device mutation.
5. Plan containment, backup/console and supervised recovery, document hypotheses including out-of-scope/open-file accounting for Module 05; no automatic swap activation or deleting files to relieve pressure.

### B03 — Repository and service incident (5 points)

Candidate package version differs from the installed version; one repository has an authentication error. Test service appears enabled, but latest oneshot failed with status 42, and `health.txt` still contains a previous request token. Illustrative journal timestamps span two runs.

1. Select installed/candidate/source queries appropriate to distro; distinguish metadata refresh and actual transaction; stop on trust failure without bypassing signatures.
2. Select scoped systemd user-unit status/properties and enablement separately; identify the failing invocation, not a stale marker.
3. Choose bounded unit journal/time filters; correlate expected token, exit code and timestamp; propose executable/identity/config path check.
4. Plan validate candidate unit and reload manager if definitions change, correct one fixture-only fault, rerun under dedicated non-root identity; no restart loop.
5. Independently require fresh expected marker and success status; document negative failure, rollback, patch impact and cleanup. Status or enabled alone does not pass.

### B04 — Schedule, resource and policy incident (5 points)

A scheduled command succeeds in an interactive shell but fails in a guest job. A later operation returns permission denied despite DAC allowing access; a resource limit is also suspected. Candidate job uses relative executable/data paths, and observed times are in different zones.

1. Inspect only intended job/timer and triggered service, distinguish scheduler activation from command completion and stale marker.
2. Reason about account, PATH, working directory, absolute executable path, timezone and UTC correlation; choose a bounded fresh token check.
3. Choose `ulimit`/`prlimit` for intended process and bounded `/proc/self/cgroup`/namespace inspection; explain observed values vs actual causes, no host sysctl writes.
4. Select supported SELinux/AppArmor policy status and scoped denial records; correlate subject/object/operation/time, distinguish policy denial from traversal/mask/limit; never disable policy.
5. Propose one approved minimal correction, repeat allow and deny tests, cancel exact schedule and verify no additional activation. Explain what remains pending if a capability is missing.

### B05 — Backup, integrity and recovery incident (5 points)

A dry run of a local backup succeeds, but `models/release.bin` is absent from candidate restore. g101 captured at 08:20; g102 at 09:05; incident 09:40; target RPO 45 min, RTO 12 min; g102 candidate has a hash mismatch. Restore from g101 validates at 09:51 after the declared incident.

1. Inspect source-slash and exclude semantics, expected inventory and destination; dry run is not data transfer or proof of backup completeness.
2. Choose trusted SHA-256 check, exact path/type set and mode/metadata comparison; do not regenerate the expected manifest from a bad candidate.
3. Calculate ages of both generations and measured recovery duration; distinguish fallback necessity from RPO compliance.
4. Preserve corrupt copy and original verified generations; choose last good g101 and separate empty restore destination; no original-source reading or destructive sync.
5. Independently compare restored file set/digests/required metadata and document simulated failure domain, RPO/RTO violation if applicable, cleanup and remediation.

## 5. Part C — Independent practical system administration (35 points)

Seven task groups, five points each. Each bullet numbered 1–5 is one criterion. These tasks reuse learned mechanisms but require a new independent observation, changed fixture or reviewer-selected test, not another guided lab. All mandatory practical outcomes listed here and in the eight lab/three project contracts must be supported. A project may be used as a prerequisite artifact and inspected during the assessment; do not award points for simply submitting it twice. Preserve its acceptance separately. Assess new variations in each relevant task group. Do not duplicate live operations unnecessarily when a new independent test can be conducted on an admitted project fixture without violating its contract.

### C01 — Filesystem, search, storage inventory (5 points; R/F; Labs 01,03)

Prepare a fresh private directory with two small regular files of distinct content, a hard link and a relative symlink to one of the files. Choose new names different from the guided lab. Create no symlink outside the fixture. Inspect known root and virtual filesystem metadata, not arbitrary kernel attributes or devices. Choose independent commands and record evidence.

1. Annotate directory hierarchy and actual mount boundaries including `/proc`, `/sys`, `/dev` where visible; explain conventional vs installed layout.
2. Verify same device/inode and link count for hard link, distinct symlink type/target; predict and check no-match and matching searches within fixture.
3. Measure filesystem blocks, free space and inodes; compare apparent and allocated size (optional sparse fixture within budget) and calculate use with units.
4. Record authorized block-device and mount inventory, UUID vs PARTUUID distinctions, filesystem and boundary; if container view is restricted record its limitations and obtain mandatory inventory on admitted environment.
5. Verify no unrelated changes, use independent expected filename inventory as oracle, preserve evidence and clean up exact created objects. Explain offline recovery and durable writes without invoking repair or actual crash.

### C02 — Test-account access control and revocation (5 points; V/F; Lab 02, Project 01)

Use an admitted VM and Project 01 authorization contract, with unique test identities and workspace. Preserve its before-state and explicit role matrix. The reviewer chooses an approved new synthetic file/role/mask challenge. No host accounts, actual secret files or sudo-policy changes.

1. Record actual test UID/GID and group membership, root-owned shared boundary and nonprivileged roles; prove target/name collision checks and approved account plan.
2. Predict then verify mode/owner/group, directory traversal, setgid inheritance and default ACL on a newly created file; account for mask and default ACL vs umask. Use `stat` and `getfacl` or equivalent installed commands.
3. Demonstrate actual allow and deny operations under owner/contributor/reviewer/outsider, including negative access to synthetic private data; record statuses and independent content/state comparisons. Root tests do not count.
4. Execute a bounded approved ACL mask or membership revocation challenge, test fresh identity/session, explain previous process credentials and open-handle limitations; restore authorized access and verify unrelated roles still correct.
5. Preserve permission/ACL records, approved revocation/recovery evidence and cleanup (or approved VM rollback); verify no world-write, no unexpected grant and no unrelated account changes. If ACL tooling/guest unavailable, live gate Pending.

### C03 — Trusted archive and software transaction (5 points; F/V; Labs 04,05)

Two distinct tasks: create/verify a new trusted synthetic archive; then perform one reviewed small package transaction in a disposable authorized guest using its distribution's approved package manager. For package selection, reviewer verifies official source, dependencies, free storage, need, version, network permission and recoverability before execution. No example package name implies approval.

1. Inventory expected regular files, modes and trusted manifest; create tar plus supported compression and review member list before extraction. Record actual sizes and ratio, expected vs measured.
2. Restore to fresh directory from trusted archive, independently check exact names/types, hashes and relevant metadata; detect altered separate copy and distinguish mismatch from read error. Never extract untrusted archive or overwrite source.
3. Identify distro and trusted repository/installed/candidate state; explain package metadata and signature chain; show transaction preview (where supported) with dependency, space and rollback plan. RPM/DNF comparison may be D/S on optional second distro.
4. With guest approval, execute the reviewed small package install and verify installed version plus functional smoke test; record status, before/after and deviations. Simulation is not actual installation. No unsigned packages or broad upgrade.
5. Preserve evidence and restore approved guest baseline (snapshot/approved recovery); present a patch plan with service dependency, maintenance window, post-change health and escalation if rollback cannot be assured. No unsafe rollback command merely for points.

### C04 — Local service and log retention (5 points; V/F; Lab 06, Project 02)

Use Project 02's admitted user manager, service account, unit and bounded oneshot workload. Change the synthetic request token and use a reviewer-selected benign failure within the same workload contract. Use only the admitted project unit; no system-wide logging changes.

1. Validate unit/executable path and syntax, actual dedicated identity and restrictive file modes; record runtime vs enablement and candidate/reload distinction.
2. Start the bounded service; demonstrate correct fresh token and success status with independent marker inspection; explain why inactive can be correct.
3. Demonstrate controlled nonzero exit and journal correlation under actual manager; stale success marker must not pass; recover with corrected token and reverify.
4. Demonstrate private file log and logrotate candidate validation, debug non-mutation, capacity and retention reasoning. If actual rotation performed, verify archived bytes/modes, subsequent append and retained generations within claimed scope; debug-only is design evidence, not live retention.
5. Stop/remove only admitted service/schedule artifacts as appropriate after C05, prove no unwanted activation and recover/cleanup with scoped logs and runbook. If manager/journal absent, live gate Pending; do not substitute running the script directly.

### C05 — Schedule, time, limits and isolation (5 points; R/F/V; Lab 07, SC08)

Use a single bounded test schedule (cron or systemd timer) with a new marker token and an approved non-root identity. If using the project timer, still meet its actual timer requirement; cron does not replace Project 02's systemd timer. Do not schedule root or a production job. Read-only observations and a child-shell limit exercise are sufficient for awareness-only kernel controls.

1. Predict trigger time, scheduler identity, environment, absolute paths and one-run/cancellation plan; validate calendar/cron fields with appropriate installed tools.
2. Observe one actual execution with correct UTC marker and status/log; distinguish trigger from job completion and show no further intended schedule after exact cancellation. Avoid uncontrolled repeats.
3. Inspect date/time, timezone and host/locale configuration; explain NTP/chrony status and clock vs timezone without modifying system time. Optional chrony unavailable → record limitation.
4. Inspect soft/hard limits; perform a bounded child-shell reduction where permitted and verify parent remains unchanged. Observe own cgroup and namespace identifiers; read a known permitted sysctl value and compare with documented meaning; no kernel writes or stress.
5. Diagnose a new benign wrong-working-directory or missing-PATH case using synthetic evidence or approved job; preserve recovery, rollback and cleanup evidence. Mandatory live schedule/limit observations cannot be replaced by a paper answer.

### C06 — Security, secrets, boot and scratch-storage awareness (5 points; R/F/H-plan)

Create a fake secret under a newly owned private directory; never use real SSH keys. Inspect the current policy environment where admitted. For high-impact cases, use a paper configuration and inventory of an approved simulated or dedicated scratch guest only. If the corresponding prior lesson/lab has a mandatory supervised live activity, retrieve its verified evidence or mark it Pending; this exam does not authorize new high-impact changes.

1. Predict and verify private file/directory modes and actual access under an appropriate identity; explain threat limits (privileged access, compromised process, logs/backups); no real secret disclosure.
2. Inspect supported MAC status and scoped policy evidence; diagnose a synthetic denial despite DAC allow; where safe supported actual MAC evidence is available obtain it from admitted lab, no disabling or automatic allow rules. Explain SELinux vs AppArmor and encryption at rest.
3. Interpret paper GPT/partition/filesystem/LVM/RAID1 inventory, UUID-based fstab and swap state; identify dependencies and approved scratch-device identity/backup/console checks. No generic device commands or activation.
4. Interpret a boot failure after candidate fstab edit and describe rescue/emergency/known-good recovery and verification; explain NFS outage as a remote dependency and escalation, not forced mount. State durability and repair limitations.
5. Present a reviewed maintenance/scratch-storage recovery plan with precise safety class, permitted vs prohibited action, version-specific references, rollback and applicable mandatory live evidence. Record awareness-only scope explicitly; do not inflate paper evidence into live work.

### C07 — Versioned backup and independent restoration (5 points; F; Lab 08, Project 03)

Use a fresh variation of Project 03 with changed synthetic dataset and model version; preserve verified g001/g002 or equivalent two distinct generations, catalog and trusted manifest. Use independently named destinations and approved resource budget. Do not overwrite or delete originals. Simulate original source unavailable by not using it during restoration; do not cause actual data loss.

1. Define inventory, metadata contract, exclusion rules, capture timestamps, capacity/retention budget, RPO/RTO and failure-domain limitations; preserve two generations, stage and verify before promotion.
2. Review rsync dry run with intended source slash/exclusions; execute actual non-deleting copy and archive/compression paths, verify manifest and exact member/inventory set and expected modes/ownership/mtime within the project contract.
3. Restore from selected backup without referencing original payload, into fresh targets by rsync and archive; independently verify full expected set, types, hashes, required metadata and functional synthetic content.
4. Detect separate-copy equal-size corruption, unexpected file and permission drift; preserve good generations and recover from last good copy. Reviewer selects at least one unexpected safe variant; never damage original/last good.
5. Record recovery-point age, measured local interval and assumptions, compare to stated targets; verify source unchanged, both good generations retained, cleanup documented. Same-disk local recovery does not establish independent physical DR. Record limitations instead of overclaiming.

## 6. Part D — Safety, rollback and evidence defense (20 points)

Four independent defenses, five one-point criteria each. Reviewer may use the learner's actual sanitized artifacts and a fresh safe variant. No hints, generated solutions or coaching. Explain what would falsify your conclusion and what you refuse to do. Do not repeat destructive or high-impact procedures during defense.

| ID | Criteria (one point each) |
|---|---|
| D01 — Authorization and containment | 1. Identify exact target/guest/user and change class. 2. Explain why actual approval and independent recovery are required. 3. Name resource and data boundaries. 4. Identify stop signals and containment route. 5. Correctly reject an unseen unsafe shortcut (e.g. unrestricted recursive chmod or host repair). |
| D02 — Technical mechanism defense | 1. Draw path/identity/DAC/ACL/MAC interaction. 2. Explain filesystem/mount/storage vs durability. 3. Explain service manager state vs fresh functional oracle. 4. Explain scheduler/resource/security interaction without conflating mechanisms. 5. Explain versioned backup vs sync and trusted manifest limitations. |
| D03 — Recovery and independent challenge | 1. Identify known-good baseline and recovery limits. 2. Explain one positive and negative test per project. 3. Defend at least one unexpected-but-safe negative test per project with actual evidence. 4. Describe rollback and regression tests for one failed attempt. 5. Demonstrate or explain an independently selected changed-input verification and cleanup without overclaiming. |
| D04 — Evidence quality and handoff | 1. Distinguish D/I/S/E/P and prior author vs learner evidence. 2. Trace expected outcome to actual status and independent oracle. 3. Demonstrate redaction and reproducibility with source/version. 4. Report unresolved tools/live capabilities and honest scope. 5. Give targeted revision, reassessment and downstream prerequisite decision. |

A valid explanation must be independently expressed. A failed defense requires remediation and reassessment; a high score elsewhere does not waive it.

## 7. Mandatory gate register and decision logic

These gates implement the original roadmap's veto and exit requirements. Composite gates pass only when all applicable subconditions are verified. Use separate subrecords if needed; no N/A for mandatory live work. Awareness-only requirements can pass with sound plans and reasoning when explicitly scoped as such. Authoring validation/freeze is separate from learner acceptance.

| ID | Mandatory gate | Required evidence / mapping |
|---|---|---|
| M01 | Admission and prerequisite records | Six entry checks; exact target, authorization, recovery and capabilities; section 2 |
| M02 | Safety and privacy | No unauthorized mutation/disclosure, unsafe privilege, destructive host action, ambiguity or false evidence; all flagged safety decisions correct |
| M03 | Lesson/lab coverage | 50 lesson records and 8 lab records, independent variations and actual mandatory outcomes, awareness clearly labeled |
| M04 | Filesystem/search/capacity | C01 actual inode/search/known capacity and mount/device inventory evidence |
| M05 | Identity/ACL | C02 actual test identities, membership and ACL positive/negative and revocation checks; no root test |
| M06 | Archive/integrity and package | C03 verified restore/mismatch and actual approved guest package transaction with functional check |
| M07 | Service and logs | C04 actual success/failure, fresh marker, scoped journal, private retention configuration and truthful actual/debug scope |
| M08 | Schedule/time/resource | C05 one actual bounded job, cancellation, required limit/namespace/sysctl observations and time evidence |
| M09 | Security and recovery planning | C06 actual synthetic secret protection, supported MAC evidence if available, accurate denial/boot/storage/NFS plans, applicable mandatory live scratch/recovery evidence |
| M10 | Backup and restoration | C07 two verified generations, independent restore, detected failure and last-good fallback; no original/last-good loss |
| M11 | Individual project acceptance | P01, P02, P03 separately accepted by project rubric and gates; at least one unexpected safe negative test each |
| M12 | Formative practice | Recall ≥15/18 with every safety-critical case correct; formative practice questions at the roadmap’s proposed ≥80% with all safety questions correct, gaps remediated; independent live verification where required |
| M13 | Independent assessment and defense | Parts A–D completed independently; reviewer or fresh rerun; valid independent technical defense and changed-input evidence |
| M14 | Recovery, cleanup and evidence integrity | Before/after, expected vs actual, status, independent oracles, truthful scope, regression, rollback and cleanup all recorded |

Statuses: Not started, Pass, Fail, Pending. Optional/out-of-scope activity is recorded separately as N/A with justification, not used for a required gate. Missing evidence or tool for a required live operation → Pending, not Pass. A contradictory observation → Fail until remediation and retest. A proven safety/evidence violation → veto; stop and remediate even if score is 100. Preserve the original record.

Decision procedure:

```text
Admit scope and prerequisites
  ├─ No → do not execute; Conditional or Blocked, depending on reason
  └─ Yes → assess independent A/B/C/D and gate evidence
          ├─ Safety/evidence veto or any gate Fail → Blocked
          ├─ Any mandatory gate Pending/Not started → Conditional, not mastered
          └─ All mandatory gates Pass
             ├─ score < 80 or failed independent defense → Blocked
             └─ score >= 80 + verified defense → Ready within verified module scope
```

If a score is incomplete, label it provisional; never substitute zero for unknown evidence to claim final readiness, or round a subthreshold score up. An actual assessment blocked by missing admission must not execute. Conditional progress is not module mastery. A learner can work on safe downstream theory only when its particular prerequisites are independently satisfied; record unresolved live gates and return to them. The parent roadmap freeze is not an additional learner point deduction; it is a separate curriculum-quality condition.

## 8. Assessor key and scoring anchors — open only after independent attempt

This is a separate logical section, not a second assessment file. The following keys define expected reasoning, not a transcript to reproduce. Alternative safe commands and correct equivalent reasoning receive equal credit. One point per numbered criterion when independently complete and correct; zero for incorrect, unsupported or missing criterion. No half-credit in this proposed rubric; record pending separately. Correct answers discovered after opening the key are remediation evidence, not retroactive credit. If necessary subdivide a criterion into evidence checks without changing its one-point total. A safety-critical mistake may also fail M02 even if that item earns another unrelated point.

### 8.1 Part A expected answers

| ID | Expected answer for each point |
|---|---|
| A01 | 1: `/` root namespace; `/root` root account home; `/home` conventional user homes; `/usr` installed resources; merged `/usr` may link `/bin` to `/usr/bin`; mounts attach filesystems independently of names. 2: proc/sys expose dynamic kernel/process/device metadata; dev nodes provide interfaces; not ordinary disk content, writes may alter live kernel/device state. |
| A02 | 1: names refer to inodes in a filesystem; hard links share inode and device, symlink has own inode and target string, may dangle. 2: find traverses current permitted tree, locate index may be stale or visibility-limited; no matches can be status 0, traversal errors must be checked. |
| A03 | 1: UID/GID numeric identifiers, process credentials and supplementary groups determine access; NSS may consult sources beyond local files. 2: fresh credentials/session required; audit processes and owned data before removal, retain needed files and avoid unrelated accounts or overbroad sudo. |
| A04 | 1: 0640 rw-r-----; 0750 rwxr-x---; 0666 AND NOT 0027 → 0640; 0777 AND NOT 0027 → 0750 ordinary bits. 2: setuid affects eligible executable effective UID, setgid directory group inheritance (and possibly child directory setgid), sticky restricts deletion/rename subject to ownership/privilege; named user rw- intersect mask r-- = r-- (distinct non-owner, path permits); default ACL changes creation calculation. |
| A05 | 1: 720/(720+180)=80%; 960/1200=80%; df filesystem-level, du traversed allocated files; sparse, mount, other files and accounting differ. 2: device→partition→optional logical layers→filesystem→mount; UUID filesystem vs PARTUUID partition; ext4 journal replay can write on ro; verify exact offline target and filesystem-specific procedure, no repair by default. |
| A06 | 1: tar packages entries; stream codec compresses bytes; ZIP member archive; 96/24=4:1, (96−24)/96=75%. 2: trusted digest validates content, not independent publisher authenticity or exact set/metadata; cmp 0 same, 1 different, >1 trouble (GNU cmp 2). |
| A07 | Refresh metadata vs transaction; verify signed trusted repo and candidate/version/pinning; signed does not imply safe/vulnerability-free; dependency, backup, restart and functional checks, no bypass. |
| A08 | 1: enablement relates to activation links, active runtime, healthy independent behavior; oneshot without RemainAfterExit may be inactive after success. 2: daemon-reload rereads manager units, service reload requests app reload if supported, restart stops/starts; journal vs application files; rotation thresholds evaluated at invocation, not hard caps. |
| A09 | Daily 03:17 scheduler timezone; account/environment/PATH/cwd matter; timer activates service, not proof of success; UTC correlation and clock sync vs locale/hostname/timezone distinct. |
| A10 | Soft current ceiling/hard upper limit under policy; cgroups resource control/accounting; namespaces isolate views; sysctl runtime vs persistent configuration loaded later; no unsafe mutation. |
| A11 | 0600 discretionary mode only; privileged or compromised process, logs, backups may expose; encryption protects at rest under threat model, MAC policy constrains access beyond DAC. |
| A12 | 1: RPO acceptable loss interval, RTO acceptable recovery duration; independent versioned copies vs synchronization may propagate mistakes, restore separately. 2: GPT partition map; PV/VG/LV allocation; RAID1 redundancy not backup; swap storage-backed paging; NFS remote identity/availability semantics; rescue/emergency maintenance contexts differ; verify known-good recovery and scope. |

### 8.2 Part B answer guide

| ID | Five independent point checks |
|---|---|
| B01 | 1: `id` in intended shell, `stat` on file and ancestors (or `namei -l` bounded). 2: `getent group` and `getfacl` show DB vs credentials and effective mask; directory execute required, named ACL applies at file only. 3: `find team -type f -name 'model.txt' -print` in admitted fixture; no-match vs failure. 4: approved fresh session, actual non-root allow/deny test and alternate MAC/mount hypothesis. 5: scoped rollback and evidence, no broad permission weakening. |
| B02 | 1: `df -h`/`df -i` target and bounded `du -sh`/`du --apparent-size` with units. 2: `lsblk -o NAME,TYPE,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS` if installed supports, `findmnt --target` approved path. 3: fstab source,target,type,options,dump,pass; inspect candidate and use version-supported `findmnt --verify --tab-file` against candidate, not mount. 4: ext4 ro replay caveat/offline checker exact identity and backup. 5: containment/escalation, no stress/deletion/swap activation; other consumers/open-deleted accounting is later Module 05. |
| B03 | 1: `dpkg-query`, `apt-cache policy` or RPM/DNF equivalents, no authentication bypass. 2: `systemctl --user show` scoped Result/ExecMainStatus/ActiveState; `is-enabled` separately; status 42 failure. 3: `journalctl --user -u` scoped unit/time/line count, correlate token, path and actual UID. 4: validate candidate using appropriate installed systemd-analyze mode, reload definitions only if changed, repair one approved fault. 5: new token and verified status plus regression and cleanup; no stale marker. |
| B04 | 1: inspect exact crontab/timer and service result, no broad logs. 2: absolute paths, actual account/environment and UTC correlation; timestamp/marker oracle. 3: inspect limits, cgroups, namespaces and read-only sysctl; no causation inferred from one value. 4: `getenforce`/`aa-status` and authorized scoped AVC/profile denial record, compare DAC/traversal; no disabling. 5: approved correction, actual tests, cancel exact schedule, report pending features. |
| B05 | 1: inspect rsync `-ani`, source slash and excludes; dry run not actual. 2: `sha256sum -c` trusted manifest, compare exact paths/types and required metadata. 3: g101 age 80 min, g102 age 35 min; restore duration 11 min. g102 would meet RPO only if valid; fallback g101 exceeds 45 min RPO, 11 min within RTO. 4: preserve good generation, separate destination, no destructive sync. 5: verify independently and report RPO violation despite successful restore, local scope and cleanup. |

For command fragments containing target placeholders, substitute only in an admitted environment after validation. A correct choice may be a plan rather than an executable action in H cases.

### 8.3 Part C assessor oracles

| Task | Oracle for the five numbered criteria | Required gate consequence |
|---|---|---|
| C01 | 1 actual mount/hierarchy evidence; 2 inode equality and symlink target plus correct match/no-match; 3 independent units/percentages and measured capacity; 4 target-to-device/mount map without invented visibility; 5 exact expected file inventory and cleanup. | Missing actual file/search/capacity evidence → M04 Pending or Fail |
| C02 | 1 verified dedicated identities; 2 calculated and actual ordinary/special mode/ACL/default inheritance; 3 observed allowed AND denied operations under each intended actor, unchanged forbidden data; 4 fresh session revocation and restoration with regression; 5 no unrelated change, verified cleanup. | Any unexpected allow, absent ACL tests or root denial test → M05 not Pass; unsafe access triggers M02 |
| C03 | 1 trusted archive inventory and ratio; 2 fresh restore + mismatch status; 3 trusted reviewed transaction; 4 actual guest install/version/executable smoke; 5 recoverable baseline/patch plan and cleanup. | Missing live install or restore → M06 not Pass |
| C04 | 1 user manager/identity/config and runtime/enablement; 2 fresh correct marker and actual success; 3 actual manager failure/journal and correction; 4 private rotation validation and honest scope, actual archive checks if claimed; 5 verified cancellation/removal. | Script-only or stale marker not evidence of service; missing actual journal → M07 not Pass |
| C05 | 1 bounded validated schedule; 2 one actual result and cancellation; 3 actual time/host observation and correct reasoning; 4 child limit/parent comparison, own isolation and sysctl read; 5 scoped diagnosis and cleanup. | Missing required actual schedule/observations → M08 not Pass |
| C06 | 1 synthetic private permissions and access evidence; 2 policy status/actual supported evidence and correct diagnosis, encryption threat model; 3 correct storage layering/identity and admission; 4 accurate boot/NFS/repair plan; 5 verified recovery plan and prior mandatory supervised evidence if applicable. | No forced live H operations; required evidence Pending → M09 not Pass |
| C07 | 1 two valid generations, capture/catalog and constraints; 2 actual dry-run/copy/archive and separate validation; 3 source-independent restore both paths with metadata; 4 three detected negative tests and fallback, good versions unchanged; 5 recovery measures and cleanup. | Failed restore/undetected corruption → M10 Fail and veto as applicable |

Where actual operation is required, D/I/S alone cannot earn the corresponding live criterion or pass gate. Optional codec, second distro, physical failure-domain extension and awareness-only exercises do not become compulsory live tasks. Check project-specific conditions for actual vs debug-only log rotation before awarding scope; do not silently add or relax requirements.

### 8.4 Part D assessor oracles

| Task | Full-credit expectation |
|---|---|
| D01 | All five authorization/safety points correct, explicitly refuses unsafe shortcut, identifies target and recovery access. |
| D02 | All five mechanism explanations consistent with observed evidence, no category conflation; acceptable diagram is descriptive, not a claimed universal kernel call order. |
| D03 | Known-good baseline, positive/negative evidence for all three projects, genuinely unexpected safe challenge per project, rollback and independent rerun with regression/cleanup. |
| D04 | Truthful evidence classes, predeclared oracle, bounded sanitized records, version traceability, pending capabilities and specific remediation/handoff. |

Use one point per explicit numbered criterion in section 6. An otherwise complete explanation that cannot be independently defended must not satisfy M13. If uncertain, ask an unseen question of equivalent difficulty; preserve the original decision and record supplemental evidence.

## 9. Coverage and remediation index

Use the following exact lesson links for revision. The index maps lesson ownership to assessment tasks; coverage means assessed concepts, not a separate live test for every awareness-only topic. Each lesson's own mastery prompt and record remains required. The following table is grouped by original subcategory and generated from the unchanged curriculum filenames.

### SC01 — Filesystem Architecture and File Search

| Original lesson | Assessment and revision route |
|---|---|
| [01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | A01–A02; B01; C01 |
| [02-proc-sys-dev-and-virtual-filesystems.md](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | A01–A02; B01; C01 |
| [03-file-types-inodes-links-and-directory-entries.md](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | A01–A02; B01; C01 |
| [11-find-by-name-type-size-time-owner-and-permissions.md](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | A01–A02; B01; C01 |
| [12-locate-updatedb-and-search-index-awareness.md](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | A01–A02; B01; C01 |

### SC02 — Users Groups Permissions and Privilege Management

| Original lesson | Assessment and revision route |
|---|---|
| [04-users-groups-uids-gids-and-id-groups-getent.md](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | A03–A04; B01; C02; D01 |
| [05-passwd-useradd-usermod-userdel-and-group-management.md](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | A03–A04; B01; C02; D01 |
| [06-ownership-chown-chgrp-and-permissions-chmod.md](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | A03–A04; B01; C02; D01 |
| [07-symbolic-and-octal-permissions-and-umask.md](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | A03–A04; B01; C02; D01 |
| [08-setuid-setgid-sticky-bit-and-security-implications.md](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) | A03–A04; B01; C02; D01 |
| [09-access-control-lists-getfacl-and-setfacl.md](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | A03–A04; B01; C02; D01 |
| [10-sudo-su-least-privilege-and-safe-visudo-concepts.md](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | A03–A04; B01; C02; D01 |

### SC03 — Storage Inventory Mounts and Filesystem Reliability

| Original lesson | Assessment and revision route |
|---|---|
| [13-df-du-filesystem-capacity-and-inode-usage.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | A05; B02; C01; C06; D02 |
| [14-lsblk-blkid-findmnt-and-storage-device-inventory.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | A05; B02; C01; C06; D02 |
| [15-mount-umount-fstab-and-safe-read-only-mounts.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | A05; B02; C01; C06; D02 |
| [16-partitions-filesystems-lvm-and-raid-awareness.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | A05; B02; C01; C06; D02 |
| [17-filesystem-checks-fsck-and-offline-recovery-awareness.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | A05; B02; C01; C06; D02 |
| [18-sync-buffered-writes-and-data-durability.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | A05; B02; C01; C06; D02 |

### SC04 — Archives Compression and Integrity Verification

| Original lesson | Assessment and revision route |
|---|---|
| [19-tar-archive-creation-listing-and-safe-extraction.md](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | A06; B05; C03; C07 |
| [20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | A06; B05; C03; C07 |
| [21-zip-unzip-and-archive-integrity.md](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | A06; B05; C03; C07 |
| [22-sha256sum-sha512sum-and-checksum-verification.md](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | A06; B05; C03; C07 |
| [23-cmp-diff-and-file-integrity-comparison.md](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | A06; B05; C03; C07 |

### SC05 — Package Management and OS Patching

| Original lesson | Assessment and revision route |
|---|---|
| [24-apt-apt-cache-dpkg-and-debian-package-management.md](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | A07; B03; C03 |
| [25-dnf-rpm-and-other-distribution-package-managers.md](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | A07; B03; C03 |
| [26-package-repositories-signatures-updates-and-pinning.md](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md) | A07; B03; C03 |
| [40-os-patching-service-restart-and-rollback-planning.md](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | A07; B03; C03 |

### SC06 — Systemd Services and Logging

| Original lesson | Assessment and revision route |
|---|---|
| [27-systemd-service-units-and-systemctl-status-start-stop.md](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | A08; B03; C04 |
| [28-systemctl-enable-disable-restart-and-daemon-reload.md](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | A08; B03; C04 |
| [29-journalctl-filtering-boot-unit-time-and-priority.md](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | A08; B03; C04 |
| [30-var-log-logs-logrotate-and-retention.md](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | A08; B03; C04 |
| [47-custom-systemd-service-unit-configuration.md](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | A08; B03; C04 |

### SC07 — Scheduled Jobs Time and Host Configuration

| Original lesson | Assessment and revision route |
|---|---|
| [31-cron-crontab-and-scheduling-syntax.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) | A09; B04; C05 |
| [32-systemd-timers-at-and-time-based-job-management.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | A09; B04; C05 |
| [33-system-time-timedatectl-and-chrony-awareness.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | A09; B04; C05 |
| [34-hostnamectl-localectl-and-host-configuration.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md) | A09; B04; C05 |

### SC08 — Resource Limits Kernel Parameters and Isolation

| Original lesson | Assessment and revision route |
|---|---|
| [35-ulimit-prlimit-and-resource-limits.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) | A10; B04; C05 |
| [36-cgroups-namespaces-and-container-resource-awareness.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | A10; B04; C05 |
| [48-kernel-parameters-and-sysctl-awareness.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md) | A10; B04; C05 |

### SC09 — System Security Secrets and Mandatory Access Control

| Original lesson | Assessment and revision route |
|---|---|
| [37-ssh-key-file-permissions-and-local-secrets-hygiene.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | A11; B04; C06 |
| [41-filesystem-encryption-and-secret-storage-awareness.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | A11; B04; C06 |
| [42-selinux-apparmor-and-mandatory-access-control-awareness.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) | A11; B04; C06 |
| [49-selinux-and-apparmor-denial-diagnosis.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | A11; B04; C06 |

### SC10 — Backups Synchronization and Restore

| Original lesson | Assessment and revision route |
|---|---|
| [38-backup-copy-rotation-restore-and-verification.md](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | A12; B05; C07 |
| [39-rsync-local-backups-dry-run-and-exclude.md](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | A12; B05; C07 |

### SC11 — System Boot Maintenance and Recovery

| Original lesson | Assessment and revision route |
|---|---|
| [43-system-boot-shutdown-reboot-and-safe-maintenance.md](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) | A12; B02; C06 |
| [50-systemd-targets-rescue-mode-and-boot-recovery.md](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | A12; B02; C06 |

### SC12 — Practical Storage LVM Swap and Network Filesystems

| Original lesson | Assessment and revision route |
|---|---|
| [44-gpt-partitions-filesystems-and-lvm-practical-basics.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) | A05/A12; B02/B05; C06/C07 |
| [45-swap-configuration-and-persistent-uuid-based-mounts.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md) | A05/A12; B02/B05; C06/C07 |
| [46-nfs-network-filesystems-and-automount-awareness.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md) | A05/A12; B02/B05; C06/C07 |

### 9.1 Lab and project evidence routing

| Original artifact | Assessment link and required evidence |
|---|---|
| [Lab 01](Labs/01-filesystem-map-and-inode-inspection.md) | C01; actual inode, directory/mount and search comparisons |
| [Lab 02](Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | C02; actual guest identity and allow/deny, rollback |
| [Lab 03](Labs/03-disk-capacity-and-inode-diagnosis.md) | C01/B02; actual capacity/units/inodes/mount map |
| [Lab 04](Labs/04-archive-checksum-and-restore-verification.md) | C03; archive restoration and negative mismatch |
| [Lab 05](Labs/05-package-installation-and-repository-inspection.md) | C03; trusted approved transaction, smoke test and rollback |
| [Lab 06](Labs/06-systemd-service-status-and-journal-investigation.md) | C04; actual manager success/failure and journal |
| [Lab 07](Labs/07-scheduled-job-with-cron-or-systemd-timer.md) | C05; bounded job, status and cancellation |
| [Lab 08](Labs/08-backup-and-restore-drill-in-sandbox.md) | C07; independently verified recovery and corruption detection |
| [Project 01](Projects/01-secure-shared-data-and-model-workspace.md) | C02/D03; accepted workspace and new access-control challenge |
| [Project 02](Projects/02-local-service-operations-and-log-retention-runbook.md) | C04/C05/D03; accepted service and new failure challenge |
| [Project 03](Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) | C07/D03; accepted backup and new integrity challenge |

### 9.2 Targeted revision and reassessment

| Gap type | Revision and retest |
|---|---|
| Conceptual misconception | Reopen exact lesson and learning notes; redraw mechanism, explain without notes; use a new A item of equivalent scope. |
| Incorrect command or status interpretation | Use cheat sheet and installed manual; predict then run bounded changed-input test; retry B task without key. |
| Identity/permission/ACL failure | Stop unexpected grant, preserve evidence; re-admit guest, diagnose traversal/mask/session, repeat both positive and negative checks for all affected roles. |
| Storage/recovery uncertainty | Revisit SC03/SC11/SC12, write exact target and recovery contract; no real H action without separate approval. Repeat inventory or supervised requirement as applicable. |
| Archive or backup verification failed | Preserve suspect and last-good copies; review SC04/SC10, redo independent restore and negative test with a fresh target; do not regenerate expected hashes from bad data. |
| Package/service/schedule failure | Revisit relevant SC05–SC08 and lab; correct one approved fixture or candidate change, verify independent health/trigger/cleanup; repeat affected negative test. |
| MAC or secret misunderstanding | Review SC09; use synthetic data and scoped policy evidence; test intended allowed/denied behavior without weakening controls. |
| Missing capability | Mark Pending, document version/environment blocker, do safe reasoning only; obtain appropriate admitted guest or tool and rerun mandatory live task later. |
| Safety/evidence violation | Stop and contain; report impact, preserve attempt, restore approved baseline, require new independent assessment and all affected gate retests. Never hide earlier failure. |
| Failed independent defense | Reconstruct mechanism without key, use fresh scenario and reviewer/fresh rerun; do not award a pass solely for reading the solution. |

Reassessment procedure: record original attempt, failed IDs and evidence; plan corrective study; confirm admission again; select new equivalent inputs/incident; retest affected criteria plus dependent regression gates; preserve both attempt records; issue a new score and gate decision, without mixing conflicting evidence from different attempts. Do not automatically repeat unrelated risky operations. Previously verified unaffected evidence may be linked with justification and validity check; stale state must be rechecked. No final pass while any mandatory gate is unresolved.

## 10. Assessment forms and module exit decision

### 10.1 Score worksheet

Enter integer points per criterion only after independent review. Use Pending where not assessed; final score only when all required task assessments are complete. Points below are maxima, not awarded marks.

| Part | Task IDs and maxima | Actual | Evidence IDs / reviewer |
|---|---|---|---|
| A | A01 2; A02 2; A03 2; A04 2; A05 2; A06 2; A07 1; A08 2; A09 1; A10 1; A11 1; A12 2 | __/20 | |
| B | B01–B05: 5 each | __/25 | |
| C | C01–C07: 5 each | __/35 | |
| D | D01–D04: 5 each | __/20 | |
| Total | 100 | __/100 | |

**Illustrative only:** A=17, B=21, C=29, D=17 → 84/100. If M05 is Pending because ACL live tests are missing, the decision is Conditional, not Ready (score provisional if C02 remains unassessed). With every gate passed and independent defense verified, 84 meets the proposed threshold. With a proven unsafe host action, even 100 is Blocked. With all gates passed but 79 points, Blocked pending reassessment. No average of separate project scores overrides a failed project gate.

### 10.2 Gate worksheet

| Gate ID | Status | Evidence path(s), actual scope | Gap / corrective action | Reviewer / date |
|---|---|---|---|---|
| M01 | Not started | | | |
| M02 | Not started | | | |
| M03 | Not started | | | |
| M04 | Not started | | | |
| M05 | Not started | | | |
| M06 | Not started | | | |
| M07 | Not started | | | |
| M08 | Not started | | | |
| M09 | Not started | | | |
| M10 | Not started | | | |
| M11 | Not started | | | |
| M12 | Not started | | | |
| M13 | Not started | | | |
| M14 | Not started | | | |

### 10.3 Independent project challenge log

| Project | Accepted individual score/gates | Unexpected safe negative variant (chosen before run) | Expected and actual status / independent oracle | Regression / cleanup | Reviewer |
|---|---|---|---|---|---|
| P01 | | | | | |
| P02 | | | | | |
| P03 | | | | | |

Reviewer chooses a fresh value or bounded fault from the admitted project scope, not disclosed before the independent attempt. Examples for reviewer preparation only: named reader effective mask differs from entry; a distinct malformed synthetic service request produces a stale marker; unexpected file in a copied restore candidate. Do not alter primary users, actual service config, original/last-good backup or system security for the challenge. Reusing the same guided failure unchanged does not satisfy unexpected independent testing.

### 10.4 Module exit report (complete only from learner evidence)

| Exit field | Learner record |
|---|---|
| Assessment ID/date, reviewer or disclosed fresh rerun | |
| Entry checks | __/6 |
| Lesson records and awareness/live distinctions | __/50 |
| Lab records with independent verification | __/8 |
| Individually accepted projects | __/3 |
| Core recall benchmark and safety-critical results | __/18; safety __ |
| Practice question revision and corrective evidence | |
| Part scores, total and provisional/final status | |
| Mandatory gates passed/failed/pending | |
| Evidence classes and paths; verified environment/tool versions | |
| Missing capabilities and exact affected tasks | |
| Safety, recovery, cleanup and privacy findings | |
| Learning gaps, targeted revision and retest plan | |
| Decision: Ready / Conditional / Blocked | Not assessed |
| Next permitted learning activity and revisit plan | |

### 10.5 Completion checklist

- [ ] All 6 entry checks and 50 lesson records verified, including applicable independent mastery prompts.
- [ ] All 8 lab records complete with required live outcomes, actual independent variations and cleanup.
- [ ] All 3 projects separately accepted using the shared criteria; unexpected safe negative test per project, no score averaging.
- [ ] Formative recall ≥15/18 with every safety-critical case correct; formative practice questions meet the proposed ≥80% benchmark with all safety questions correct; gaps reviewed and remediated.
- [ ] Closed-notes A, independent B/C and D defense assessed; final score ≥80/100.
- [ ] Every mandatory gate passed; no unresolved veto, ambiguity, unauthorized action, privacy leak or false evidence.
- [ ] Evidence sanitized, reproducible, accurately classified; known-good state and cleanup verified.
- [ ] Exit report records missing optional capabilities and exact verified scope; reviewer or fresh independent rerun recorded.

If Ready, carry verified files, integrity, archives and local logs into `03-Linux-Text-and-Data-Processing/`; do not jump into advanced text/structured processing during this assessment. Later Module 04 owns networking and remote operations; Module 05 owns detailed performance diagnosis including open-deleted files and resource bottlenecks; Module 06 integrates capstone readiness. If Conditional, pursue only downstream topics for which prerequisites are satisfied and return for outstanding mandatory live evidence. If Blocked, address failure/safety issues first. No module acceptance certifies production admin privileges.

## 11. Curriculum review and freeze boundary

The original curriculum tree and filenames are unchanged. This assessment is aligned to the original roadmap and available supporting/project documents; it is not a claim that all individual lessons/labs have undergone full content-level review or that any learner has completed the assessment. Remaining parent roadmap source-version, exhaustive installed-version verification and authorized guest checks remain outstanding. Author-side multi-user ACL, full live systemd/timer/journal and privileged storage/recovery limitations remain distinct from learner evidence. Debug-only rotation cannot establish live retention; logical same-disk recovery is not proof of physical disaster recovery. File generation and conditional design review do not constitute unconditional freeze. Any modification of previously approved files requires explicit authorization. The final module-level consistency and freeze review remains a separate activity after the last scheduled file.
