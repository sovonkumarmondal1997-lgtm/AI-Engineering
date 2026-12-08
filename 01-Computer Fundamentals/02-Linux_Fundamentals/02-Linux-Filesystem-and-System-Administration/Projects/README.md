# Linux Filesystem and System Administration — Projects

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Directory:** `Projects/`  
**Scheduled file:** 63/70  
**Purpose:** Project navigation, admission, execution, evidence and mastery guide  
**Audience:** Learners who have studied this module's technical lessons and completed or remediated its prerequisite laboratories.

## 1. Start here

These three projects integrate the Linux administration mechanisms you have learned. They are not another set of command tutorials. Each project turns a small engineering requirement into a design, a controlled implementation, positive and negative tests, recovery procedures and defensible evidence.

Work in the following order: read this guide, read the selected project in full, review its prerequisite lessons and lab records, agree the safety boundaries, predict outcomes, implement in a fresh approved environment, independently verify the results, recover from a controlled defect, perform a changed-input rerun, and document cleanup. Read the project-specific acceptance gates before making changes, not after finishing the commands.

Use [the project acceptance criteria](project-acceptance-criteria.md) when that scheduled document is available. Until then, the project-specific gates in each project's section 12 and the module roadmap's proposed rubric govern preparation and self-assessment. The module [README](../README.md), [mastery assessment](../mastery-assessment.md) and other module-level documents are also scheduled supporting files; their links refer to their intended final locations, not an assertion that they have already been delivered or approved.

**Completion is not the same as mastery.** A generated project file, a completed reading, a successful command exit, a screenshot or an AI-generated explanation cannot independently establish that you can administer a real system safely. Only appropriate, independently checked evidence from your own authorized work supports that claim.

## 2. Project inventory and navigation

The original directory contains exactly five Markdown files. The three numbered files are the projects; the other two are shared supporting documents.

```text
02-Linux-Filesystem-and-System-Administration/
└── Projects/
    ├── 01-secure-shared-data-and-model-workspace.md
    ├── 02-local-service-operations-and-log-retention-runbook.md
    ├── 03-verified-dataset-backup-and-disaster-recovery-drill.md
    ├── README.md
    └── project-acceptance-criteria.md
```

| Scheduled file | Original project/document | Purpose |
|---|---|---|
| 60/70 | [01-secure-shared-data-and-model-workspace.md](01-secure-shared-data-and-model-workspace.md) | Secure collaborative access, test identities, permissions, ACLs and revocation. |
| 61/70 | [02-local-service-operations-and-log-retention-runbook.md](02-local-service-operations-and-log-retention-runbook.md) | Operate a bounded non-root service, schedule one run, diagnose failures and verify logging/retention. |
| 62/70 | [03-verified-dataset-backup-and-disaster-recovery-drill.md](03-verified-dataset-backup-and-disaster-recovery-drill.md) | Preserve two verified generations; independently recover data and reject defective copies. |
| 63/70 | `README.md` (this file) | Navigation, execution, evidence and readiness guide. |
| 64/70 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Shared assessment framework; consult when available. |

Do not change these filenames or create additional curriculum modules. Runtime scripts, manifests, logs, reports and other learner-created evidence belong in approved separate laboratory and evidence locations. The artifact names suggested in this guide describe your project dossier, not additions to the curriculum tree.

### 2.1 Recommended execution order and estimated effort

| Project | Suggested active study and implementation time | Primary result |
|---|---:|---|
| 01 | 4–6 hours | A verified role-based shared workspace and access matrix. |
| 02 | 4–6 hours | A bounded service and reproducible operations/retention runbook. |
| 03 | 4–7 hours | A versioned backup catalog and tested restore runbook. |
| Total | 12–19 hours | Three separately verifiable evidence dossiers. |

These are estimates from the individual project briefs, not deadlines or guaranteed completion times. VM setup, source checking, independent retesting, remediation and assessment can take longer. The roadmap's broader integration estimate includes practice, recall and mastery activities; use the individual estimates for planning and adjust to your actual progress.

```text
Read and admit environment
         |
Prior technical lessons + required lab evidence
         |
Project 01: protect shared engineering assets
         |   reuse access-control reasoning, not guest accounts/files
Project 02: operate a least-privilege bounded workload
         |   reuse retention, incident and runbook reasoning
Project 03: recover verified data and artifacts
         |
Project acceptance criteria + module mastery assessment
         |
Later Linux modules and integrated capstone
```

This is a pedagogical sequence, not a runtime dependency graph. Project 02 does not need Project 01's guest or workspace. Project 03 does not need a running service or the previous project's actual artifacts. Each implementation must be reproducible from its own clean fixture. Do not keep accounts, timers or shared writable paths alive merely to link projects together.

## 3. Intended engineering capabilities and boundaries

| Capability | Project 01 | Project 02 | Project 03 |
|---|---|---|---|
| Filesystem and mount awareness | Shared root and traversal | Private service home and logs | Source, backup and restore destinations |
| Identity and access | Four test roles, group ownership, ACL masks | Dedicated non-administrative service identity | Private owner-only backup fixture |
| Operational verification | Actual allow/deny operations | Exit status + fresh functional marker + logs | Exact inventory + metadata + hashes + content oracle |
| Time and storage | Capacity and inode observations | UTC timeline, relative timer, retention sizing | Capture times, recovery-point age, measured restore interval |
| Failure investigation | Mask, traversal or identity defect | Controlled application failure, rotation issues | Corruption, unexpected file, permission drift |
| Recovery | Reauthorization and bounded artifact restore | Remediation, unit/timer removal, guest rollback | Previous verified generation and fresh destination |
| Independent defense | Explain role matrix and changed input | Explain service lifecycle and fresh run | Explain generation selection and recovery objectives |

You are learning foundational local administration, not proving enterprise-level security, high availability, compliance, distributed disaster recovery or production-scale AI operations. A model artifact may be synthetic text. There is no requirement for training an ML model, buying hardware, creating a paid cloud account or exposing a network service. Production IAM, centralized observability, orchestration, application-consistent distributed snapshots, encrypted off-site backup design and GPU workloads belong to later disciplines.

## 4. Prerequisite map

### 4.1 Common prerequisites

Reuse the Computer and Digital Foundation stage: files and metadata, binary/octal representation, process identities, storage persistence, virtualization and security. Reuse the Linux stage overview's lab admission, safe-command policy, command/reference register and progress tracker. Reuse Module 01's shell navigation, quoting, redirection, command resolution, exit status, pipelines and Bash troubleshooting. Do not restart the entire upstream curriculum unless an actual knowledge gap requires it.

Before any project, demonstrate without AI:

- Identify the actual host/guest, non-root identity and approved filesystem; distinguish a native guest path from a host share.
- Resolve a quoted path, explain file versus directory read/write/search permission, and predict a small octal/umask example.
- Distinguish stdout, stderr, exit code and independently observed correct state.
- Create and inspect a fresh private synthetic file, explain its ownership and mode, and compare against a known expected value.
- Explain the stop rule, the permitted change boundary and the verified recovery path.
- Retrieve relevant prior lab records, including environment, observed outcomes and unresolved issues.

If a diagnostic fails, revisit the relevant original lesson and perform a fresh independent exercise before live project work. Reading a solution is not the remedial test.

### 4.2 Original subcategory map

The numbers below are the original topic numbers. Some subcategories intentionally contain nonconsecutive numbers. The project guides define the specific depth and prerequisites within these groups.

| Original subcategory | Lessons | Main project connection |
|---|---|---|
| `SC01-Filesystem-Architecture-and-File-Search/` | 01–03, 11–12 | P01/P03 path, inode and inventory; P02 safe paths. |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/` | 04–10 | P01 ownership, ACL, revocation; P02 identity; P03 private files. |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/` | 13–18 | P01/P03 capacity, mount and durability; P02 log storage. |
| `SC04-Archives-Compression-and-Integrity-Verification/` | 19–23 | P03 packaging and verification; P01 bounded integrity recovery. |
| `SC05-Package-Management-and-OS-Patching/` | 24–26, 40 | P02 trusted installation and maintenance plan; other projects if tools missing. |
| `SC06-Systemd-Services-and-Logging/` | 27–30, 47 | P02 unit lifecycle, journal, file logging and rotation. |
| `SC07-Scheduled-Jobs-Time-and-Host-Configuration/` | 31–34 | P02 bounded timer and time consistency. |
| `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/` | 35–36, 48 | P02 bounded workload, resource and isolation awareness. |
| `SC09-System-Security-Secrets-and-Mandatory-Access-Control/` | 37, 41–42, 49 | All: secret hygiene, confidentiality, MAC diagnosis without weakening policy. |
| `SC10-Backups-Synchronization-and-Restore/` | 38–39 | P03 backup/restore; P01 limited recovery; P02 rollback plan. |
| `SC11-System-Boot-Maintenance-and-Recovery/` | 43, 50 | P03 recovery-awareness boundary; P02 maintenance/rollback planning. |
| `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/` | 44–46 | P03 storage and failure-domain awareness; no device mutation in these projects. |

### 4.3 Laboratory evidence and bridge tests

Use the [laboratory guide](../Labs/README.md) and the original lab files. Review relevant evidence before starting a project. Repeat project-specific tests, rather than simply copying old output into a new report.

| Original laboratory | Main reuse | New evidence required |
|---|---|---|
| [01-filesystem-map-and-inode-inspection.md](../Labs/01-filesystem-map-and-inode-inspection.md) | P01 | Actual workspace parent, path traversal and identity map. |
| [02-users-groups-permissions-and-acl-lab-in-disposable-vm.md](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | P01 | Complete role matrix, nested inheritance, mask and revocation on new fixture. |
| [03-disk-capacity-and-inode-diagnosis.md](../Labs/03-disk-capacity-and-inode-diagnosis.md) | P01, P03; useful P02 | New target filesystem and before/after budget measurements. |
| [04-archive-checksum-and-restore-verification.md](../Labs/04-archive-checksum-and-restore-verification.md) | P03; supporting P01 | New trusted manifest, negative test and correct recovered contents. |
| [05-package-installation-and-repository-inspection.md](../Labs/05-package-installation-and-repository-inspection.md) | P02; conditional tool setup P01/P03 | Needed tool inventory, package provenance, approved transaction or explicit no-change record. |
| [06-systemd-service-status-and-journal-investigation.md](../Labs/06-systemd-service-status-and-journal-investigation.md) | P02 | Candidate/loaded unit agreement, actual lifecycle, failure timeline and fresh marker. |
| [07-scheduled-job-with-cron-or-systemd-timer.md](../Labs/07-scheduled-job-with-cron-or-systemd-timer.md) | P02 | One actual timer activation and proof no future activation remains. |
| [08-backup-and-restore-drill-in-sandbox.md](../Labs/08-backup-and-restore-drill-in-sandbox.md) | P03; supporting P01 | Two project generations, independent restore, corruption rejection and fallback. |

A lab can be a prerequisite even when its original number is higher than another lab. Earlier artifact reuse is useful, but one observation cannot be counted as two independent implementations. For example, a Lab 02 screenshot supports prerequisite knowledge; it cannot establish that Project 01's new outsider is denied access.

## 5. Environment, tools, and resource admission

### 5.1 Choose an environment before choosing commands

| Environment | P01 | P02 | P03 |
|---|---|---|---|
| Approved supported Ubuntu LTS disposable VM or verified equivalent | Full live route with working POSIX ACLs and authorized admin | Full live route with operational systemd user manager, scoped journal and dedicated login | Preferred live route, non-root private native fixture |
| Approved native Linux workstation | Read-only study/private nonprivileged concepts only; no project account or shared-root provisioning | Nonprivileged script/config study only; no live service or schedule changes | Live private fixture if all project admission conditions pass |
| WSL 2 or restricted container | Partial concepts only; do not treat it as a full guest ACL test | Partial concepts only; systemd presence alone is insufficient | Conditional: Linux-native private path, tools and required semantics must be verified; no Windows/host share |
| No admitted environment | Paper design and simulation | Paper design and simulation | Paper design and simulation |

If tools, native filesystem, user manager, journal permission, identity or recovery conditions are unavailable, use the safe alternative in the project and mark affected live gates pending. Do not use elevated containers, host mounts, privileged device access or weaker security policies to make tests pass. A simulation can improve understanding but is not live evidence.

### 5.2 Tool and version checklist

| Capability | Tools to verify locally | Relevant project |
|---|---|---|
| Shell and filesystem | Bash, `id`, `stat`, `find`, `findmnt`, `df`, `du`, `namei`, GNU coreutils | All (exact list in each project) |
| Account/group provisioning | `getent`, `sudo`, `useradd`, `groupadd`, `usermod`, relevant account tools | P01; P02 dedicated login setup |
| Access and inheritance | `getfacl`, `setfacl`, `chmod`, `chown`, `chgrp` | P01 |
| Service and time | `systemctl`, `systemd-analyze`, `journalctl`, `date`, optional `timedatectl` | P02 |
| Retention | `logrotate` with a private configuration/state path | P02 |
| Packaging and verification | `rsync`, GNU `tar`, `gzip`, `sha256sum`, `cmp`, `diff`, `sort` | P03; selected P01 checks |

Record actual release, kernel, filesystem, relevant executable path and installed utility versions. Tool existence does not prove feature availability or authorization. Use the exact preflight in the individual project; these tables are not executable install lists. Consult local manuals (`man 5 acl`, `man systemd.service`, `man systemd.timer`, `man logrotate`, `man rsync`, `man tar`) where installed. A missing manual is not permission to guess syntax. Use the trusted distribution package catalog and stage reference register; review dependencies, space, approval and rollback before any required guest package transaction. Never run a downloaded arbitrary installation script or install tools on an unapproved host.

### 5.3 Resource limits and suggested lab budgets

| Project | Project-defined scope and planning budget |
|---|---|
| P01 | Four test identities, two new groups, one new shared root; under 1 MiB target payload and evidence per run. |
| P02 | One service; maximum planned 20 activations, at most 15 seconds each, under 1 MiB logical project data; 16 MiB and 100 free inodes admission floor; 4 KiB rotation threshold, three retained generations. |
| P03 | At least 64 MiB free and 512 free inodes; up to 1 MiB payload per generation; 16 MiB and 256 entries for the whole fixture, including evidence. |

Use each project's stricter or more specific admission condition if applicable. These are lab design limits, not storage quotas, hard runtime guarantees or universal production values. Host VM image and snapshots, package transactions and system journal storage can consume additional resources. Inspect host capacity separately before provisioning a VM. The logrotate size threshold is checked at invocation and does not cap instantaneous log size. Do not fill storage or exhaust inodes to prove a failure. Stop unexpected growth; retain evidence without blindly deleting files.

## 6. Safety, security and authorization contract

Classify every command or configuration change using the roadmap's change classes.

| Class | Meaning | Application in this project set |
|---|---|---|
| R | Bounded observation | Identity, mount, capacity, version, status, ACL inspection, scoped log reading. |
| F | Private fixture-only mutation | Create synthetic files, private copy/archive, test modes, private rotation where admitted. |
| V | Authorized disposable-guest administrative change | Provision test identities/groups; approved package changes; admitted service/unit/timer operations. |
| H | High-impact system/storage/boot/security change | Not required for these projects; do not perform partitioning, mount configuration, repair, swap, kernel tuning, MAC policy or reboot/rescue changes as shortcuts. |

The class depends on the target and effect, not merely the command name. The same command can be safe in a fixture and unsafe on a real system. A project-specific operation is permitted only after all of its prerequisites and authorization checks pass.

### 6.1 Admission record (complete separately for each run)

- [ ] Environment owner and scope approved; guest identity/physical path confirmed; no customer, production or personal data.
- [ ] Actual actor and administrative authority documented; separate authorized console for guest administration; no root workload or test impersonating access through root.
- [ ] Fresh fixture, no conflicting account/unit/path names; no untrusted same-UID writer; no unintended symlink, mount or host-share crossing.
- [ ] Relevant versions, permissions, free space/inodes, workload budget, expected changes and affected resources reviewed.
- [ ] Recovery path, snapshot coverage where applicable, independently readable backup/evidence and cleanup responsibility recorded.
- [ ] Positive and negative test plan prepared before mutation; protected reference/oracle prepared independently.
- [ ] Data is synthetic and authorized; no real tokens, passwords, SSH keys, customer logs or proprietary models; evidence transfer method approved.

A snapshot is useful for resetting an admitted VM but cannot be assumed to protect data outside its covered storage. Never use snapshot recovery as a substitute for the independent restore verification required by Project 03.

### 6.2 Stop rules and forbidden shortcuts

Stop immediately on uncertain identity, privilege, paths, ownership, mount, recovery readiness, permission scope, unsupported feature, unexpected exit status or resource growth. Stop any unauthorized access or disclosure; preserve the smallest relevant sanitized evidence, contain the lab and use the approved recovery path. Do not repair unrelated host or guest state. Do not resume by blindly repeating the previous command.

Do not use blanket `sudo`, indiscriminate `chmod 777` or recursive ownership changes, existing account deletion, sudoers changes, MAC disabling, global journal vacuuming, systemwide logrotate edits, unknown service restarts, unbounded recurring jobs, deletion-based rsync, destructive storage commands, overwriting the source in recovery, or deliberate corruption of good backup generations. Never execute shared-writer scripts with administrative privileges. Do not leak raw configuration containing credentials, password hashes or unrestricted environment/log dumps into reports.

For evidence publication use sanitized synthetic examples, remove real host identifiers, personal paths, access tokens, sensitive identifiers and unrelated log records. Retain original authorized evidence privately, rather than silently altering its contents. An approved transfer method does not justify a permanent host share or network exposure.

## 7. Project execution playbooks

Follow the detailed commands and sequence in the linked project files. The following checkpoints explain what to accomplish and what to verify; they do not authorize changes by themselves.

### 7.1 Project 01 — secure shared data and model workspace

Read [Project 01](01-secure-shared-data-and-model-workspace.md), especially sections 3–8 and 12–13 before provisioning. Use a disposable guest and the project's exact approved paths/identities. The original design uses a maintainer (`wsowner`), contributor (`wscontrib`), reviewer (`wsreview`) and outsider (`wsoutside`); `wswriters` and `wsbase` are the test groups. The shared root is `/srv/linux-ws-project01/`. Confirm all names and the physical parent are fresh and safe; stop on collision.

| Checkpoint | What to do | Required evidence / stop condition |
|---|---|---|
| P01-A | Approve access policy and expected allow/deny matrix. | Distinct roles, intended paths and operations, non-root actors. |
| P01-B | Provision only admitted identities and configure the shared/private boundaries. | Actual identities, modes, setgid, access/default ACLs and traversal; no unrelated grants. |
| P01-C | Create synthetic dataset, model and other artifacts as intended users. | Correct inherited group, effective mask, nested directory/default ACL, exact expected artifact set. |
| P01-D | Independently attempt allowed and denied reads/writes/entry operations under each identity. | Complete actual matrix, including both directions of cross-writer modification and root/private boundary. A root test is invalid. |
| P01-E | Reduce the intended ACL mask in the controlled exercise, observe and correct; revoke and restore contributor membership. | Raw vs effective ACL evidence; fresh process identity, retest and restored matrix. |
| P01-F | Verify integrity, copy and restore a synthetic artifact, and reject a corrupted separate copy. | Trusted manifest, actual mismatch and last-good recheck; bounded content recovery only. |
| P01-G | Repeat on clean fixture with changed data/version and a new defect. | Predicted invariant, diagnosis, positive and negative regression checks. |
| P01-X | Complete approved guest rollback or disposal. | No leftover unintended identities, grants or test processes; preserved approved evidence. |

Remember: the ACL mask constrains relevant named-user/group permissions, and default ACLs influence creation, not all subsequent permission changes. A fresh process matters for membership changes. Directory write/search permission can permit entry removal even when the file is owned by someone else; shared writers are not mutually isolated. An ACL listing is an intermediate observation, not proof of access. A checksum cannot prove access rights.

### 7.2 Project 02 — local service operations and log retention runbook

Read [Project 02](02-local-service-operations-and-log-retention-runbook.md), especially sections 3–8 and 11–12. It uses a dedicated non-administrative login `svcproj02`, a bounded oneshot `project02.service`, a relative `project02.timer`, private workload and a separate file log. The operator and workload share the dedicated lab identity; do not mistake this for strong production role separation. Use the project's admission and exact user-manager procedure, not a root `systemctl` substitution.

| Checkpoint | What to do | Required evidence / stop condition |
|---|---|---|
| P02-A | Admit guest/login, trusted toolchain, user manager and journal. | Non-root actor, versions, package plan, actual manager capability; missing capability means pending. |
| P02-B | Create and validate private workload, candidate unit and timer. | Static validation, resolved executable and candidate/loaded unit agreement. |
| P02-C | Run positive request, then controlled failure, then recovery. | Fresh token, expected application result, actual failure status (42 for the intentional case), previous marker unchanged, successful fresh recovery. |
| P02-D | Test one relative timer activation and cancel future activation. | Invocation count, time evidence, unit state and no future scheduled run. No persistent recurring schedule. |
| P02-E | Review bounded journal and file log; validate private rotation config/state. | Correlated timeline; debug-only run does not modify logs/state. |
| P02-F | If admitted, perform bounded actual rotation and post-rotation write test. | Prior bytes preserved, restrictive new mode and archive unchanged on next write. If not run, live retention remains unverified. |
| P02-G | Complete maintenance/patch plan, independent variation and incident runbook. | Smallest safe remedy, actual functional regression test and rollback plan. |
| P02-X | Remove only approved project schedule and unit according to project guide. | No remaining project activation/job/timer or loaded project fragment; approved evidence retained, no broad journal change. |

A successful oneshot may be inactive after finishing. Check runtime state, enablement, result/status and a fresh functional marker separately. A stale marker is not proof of a new successful run. Debug logrotate output is configuration-design evidence, not actual rotation evidence. Actual rotation is an admitted extension of the guided workflow; if skipped, accurately record its scope and do not claim verified live retention. Use the acceptance document when available to resolve the required assessment depth without silently changing the project guide.

### 7.3 Project 03 — verified dataset backup and disaster recovery drill

Read [Project 03](03-verified-dataset-backup-and-disaster-recovery-drill.md), especially sections 3–8 and 11–12. Use a fresh non-root private fixture and no real source. The two generations `g001` and `g002`, trusted catalog, compressed archives and new restore paths are logically distinct. Do not copy Project 01's actual shared workspace or Project 02's real account/logs into this exercise.

| Checkpoint | What to do | Required evidence / stop condition |
|---|---|---|
| P03-A | Define scope, expected inventory, exclusions, failure domain and objectives. | Independent expected paths/types, mode/owner contract and capture/restore plan. |
| P03-B | Review dry run, copy and archive first generation; verify before promotion. | Exact included set, excluded `tmp/`, trusted hashes, relevant metadata and archive validation. |
| P03-C | Change synthetic input/model and create second verified generation. | Distinct manifests, timestamps, separate generations and preserved first good copy. |
| P03-D | Simulate source unavailability and restore to new destinations from generation only. | Rsync and archive paths verified without original data as recovery oracle; independent content and metadata checks. |
| P03-E | Introduce corruption, extra file and permission drift on separate disposable candidates. | Each defect rejected for the intended reason; original generations stay intact. |
| P03-F | Select and verify last good fallback; explain loss and timing. | Restored prior version, recovery-point age, elapsed time and target comparison. |
| P03-G | Run independent changed synthetic case. | New manifests, fresh restore and negative evidence; no reuse of old outcomes. |
| P03-X | Revalidate both good generations and approved cleanup/retention. | No last-good loss, budget observed and no unrelated data changes. |

The project's illustrative targets are 60-minute RPO and 10-minute RTO; use the specified scenarios and record actual measurements rather than claiming a guarantee. RPO expresses acceptable recovery-point loss; RTO expresses acceptable interruption. A recovery point 45 minutes before an incident fits a 60-minute objective, whereas 105 minutes does not. Both can be technically restorable. A successful local copy, hash match and gzip test do not establish genuine disaster recovery. Exact inventory, relevant metadata and independent functional restoration are also required. The defined practical metadata contract covers numeric UID/GID, modes and whole-second modification times; extended ACLs, xattrs and security labels are outside that contract. Same-disk generations do not establish independence from physical disk loss.

## 8. Standard implementation and problem-solving method

Use this process for each checkpoint rather than pasting an entire project chapter into a shell.

1. Read the exact project step and its local documentation. State what should change and what must remain unchanged.
2. Predict the relevant mechanism and outcome: actual actor, target, status and independent oracle. Record the expected result before execution.
3. Confirm authorization, path and resource boundary. If a command uses a placeholder, substitute only after verifying the exact approved target. Never execute an unresolved placeholder.
4. Perform the smallest approved change. Save the actual exit code immediately when relevant; later commands can overwrite the shell status.
5. Inspect actual state with an independent check. For a denial, confirm the intended actor and path exist, and distinguish permission denial from a missing file or missing tool.
6. If unexpected: stop, bound scope, preserve evidence, propose a hypothesis, run the smallest safe discriminating check, authorize a minimal correction and retest both positive and negative invariants. Do not modify the expected reference merely to agree with an observed failure.
7. Document outcome, rollback and remaining limitations. If the failure reveals an unsafe state, isolate the admitted guest rather than widening permissions or retrying indiscriminately.
8. Reproduce the result using a clean fixture and changed input. Explain without AI why it works and what would happen if a prerequisite changes.

Examples of independent oracles:

| Weak evidence | Stronger project evidence |
|---|---|
| `ls -l` looks correct | Actual allow/deny operations as the intended non-root actors; metadata plus effective ACL and ancestor checks. |
| Service command reports success | Actual fresh marker with correct request token, service result, bounded log evidence and negative case. |
| Timer appears in a list | Exactly one observed invocation plus proof no next activation/job remains. |
| Logrotate debug passes | Debug before/after unchanged; separately, if admitted, actual archive comparison and fresh private log write. |
| A checksum command exits zero | Trusted expected digest plus exact path/type inventory, relevant metadata and independent functional recovery. |
| An archive exists | Valid expected archive, extraction into fresh location and verification against independent catalog. |

### 8.1 Common troubleshooting decision matrix

| Symptom | First observations | Safe next decision |
|---|---|---|
| Reviewer cannot read or outsider can read | Actual identity, ancestor search, effective ACL, ownership | Stop on unintended grant; diagnose exact fixture, correct and retest all roles. |
| Revocation seems ineffective | Fresh process groups, alternate grants, existing descriptors | Do not assume identity database update revokes running process rights; use guided bounded test. |
| Unit reports inactive | Unit type, result, status and current request marker | Distinguish successful completion from failure before changing anything. |
| Service fails with correct file mode | Executable/path, actor, scoped journal, policy evidence | Do not disable MAC; escalate unexpected policy or authorization issue. |
| Timer fires unexpectedly | Unit configuration, last/next trigger, job and timestamps | Stop only the project timer, verify no further run, review admission. |
| Rotation does not occur | Actual size, config/state, debug output, writer state | Do not force broad rotation; verify fixture-only policy and scope. |
| Backup check fails | Expected path set, trusted digest, metadata, command status | Quarantine candidate logically; preserve prior good generations and investigate. |
| Capacity/inode limit approaches | Target mount, df/du/stat, scope and unexpected growth | Stop new writes; review retention and recovery path, never fill disk deliberately. |

## 9. Independent practice and technical defense

A guided run teaches the procedure; an independent run demonstrates understanding. Every project requires a fresh admitted environment or clean reset, a new synthetic input and an independent variation from its own project challenge. Do not run multiple defect injections at once. Record the expected outcome before you see the actual result. An AI assistant may help explain a manual or suggest a hypothesis after your first attempt, but do not copy AI-generated corrections unreviewed or use AI during the independent technical defense. Do not weaken tests, change the oracle or omit failed attempts.

| Project | Independent task | Explain without AI |
|---|---|---|
| P01 | Change dataset/model values, create nested directory and introduce a selected access defect. | Why directory search, ACL mask and fresh process groups matter; why root tests are invalid. |
| P02 | Use new request tokens and one approved workload/configuration failure; verify recovery and cleanup. | Why inactive oneshot can be healthy, why stale markers fail, and what rotation and timer policies actually prove. |
| P03 | Use different synthetic values and a changed candidate defect; select and restore a verified generation. | Why checksums alone are insufficient, why fallback can miss RPO and why same-disk recovery is not physical DR. |

If a reviewer chooses an unseen case, explain the invariant and expected safe diagnostic before acting. Do not use a destructive scenario to demonstrate confidence. A simulation is useful for unavailable advanced capabilities but is recorded separately from actual project tests.

## 10. Deliverables and evidence dossier

The following evidence packages are required. Use a separate private evidence location with an agreed retention and sanitization policy. File names below are optional dossier labels, not new curriculum filenames. Do not store authoritative access or backup verification references under the control of a role whose behavior is being tested.

### 10.1 Project-specific artifacts

| P01 | P02 | P03 |
|---|---|---|
| Architecture and identity/role matrix | Service requirements and architecture | Backup requirements and failure-domain diagram |
| Directory and ownership/ACL map | Account/privilege and tool/version record | Source/backup/restore path and capacity record |
| Actual allowed and denied operations | Workload script, unit and timer configurations | Expected inventory and inclusion/exclusion policy |
| Nested inheritance, mask and revocation evidence | Service success/failure/recovery, fresh marker | Two generation catalog and trusted manifests |
| Change log and integrity manifest | Bounded journal/file-log timeline | Transfer, archive and metadata verification |
| Bounded restore and mismatch evidence | Private retention policy and validation/actual test scope | Fresh restores, negative tests and last-good fallback |
| Recovery/revocation rollback and cleanup | Patch/recovery runbook and no-future-activation checks | RPO/RTO, measured time, recovery runbook and cleanup |
| Independent rerun and technical defense | Independent rerun and technical defense | Independent rerun and technical defense |

### 10.2 Common dossier index (fill in per run)

| Field | Learner record |
|---|---|
| Project, run ID, date/time and timezone | |
| Guided run or independent variation | |
| Environment, guest/actor, filesystem, tool/config versions | |
| Authorization/change class, data rights, resource budget | |
| Prerequisite evidence reused (reference only) | |
| Expected requirements and independent test oracle | |
| Configuration/script and exact command record | |
| Actual positive/negative tests and observed statuses | |
| Diagnosis, correction, rollback and regression evidence | |
| Reproduction steps and assumptions | |
| Sanitized evidence index and original private location | |
| Known limitations, pending capabilities and residual risk | |
| Cleanup/approved retention record | |
| Reviewer, decision, unresolved issues and date | |

Record functional source/version details as needed: installed release, relevant manual section or official package source, checked feature, compatibility limitation and verification date. This helps reproduce a command and detect tool-version changes; it is not a claim of exhaustive source verification.

### 10.3 Evidence classes

Use the original roadmap classification consistently.

| Class | Meaning | Example |
|---|---|---|
| D | Documented behavior | Installed manual explains ACL mask or service type. |
| I | Illustrative calculation, configuration or output | Worked RPO example with stated assumptions. |
| S | Simulation / paper exercise | Discuss physical disk-loss scenario without destroying storage. |
| E | Actual observed execution in an identified authorized environment | Non-root reviewer denial, fresh service marker or verified restored bytes. |
| P | Pending live verification | User manager unavailable, ACL tests not run, separate physical failure domain unverified. |

A simulation can contain actual execution on synthetic data: label the execution observations E, and the simulated real-world incident S. For example, restoring a local synthetic backup is E for the local restore, not E for a physical disaster. Source documentation is D, not proof a feature worked in your environment.

### 10.4 Individual test record (copy for every test)

| Field | Example (illustrative only; not observed execution) |
|---|---|
| Test ID | P02-H01 |
| Requirement | New successful request produces fresh expected marker |
| Change class and target | V for admitted user service activation; exact project unit |
| Precondition | Authorized guest, validated candidate/loaded unit and new request token |
| Expected status and invariant | Success; expected current token; no stale marker accepted |
| Actual command/status/output | Fill from actual run |
| Independent verification | Marker content + service result + bounded log timeline |
| Evidence class and location | E only after actual observation; otherwise D/I/S/P |
| Discrepancy and action | Fill in; preserve failed evidence |
| Regression check and rollback | Fill in |
| Result | Not started / Pass / Fail / Pending |

Keep negative expected outcomes separate from operational mistakes. A negative access test passes when the intended access is actually denied for the intended reason; an unexpected failure is not a successful negative test. A failed command or missing capability is never converted to Pass by editing the expected result.

## 11. Acceptance and mastery verification

Use each project's section 12 for its exact gates. The [project acceptance criteria](project-acceptance-criteria.md) will provide the detailed shared scoring contract when available. This README supplies navigation and an interim gate summary; it does not preempt that document or relax any existing project gate.

| Common mandatory gate | What must be demonstrated |
|---|---|
| Admission and safety | Approved environment and actor; bounded changes; no unauthorized mutation, data disclosure or weakened security control. |
| Design | Clear requirements, architecture, exact scope, expected invariants and recovery plan. |
| Functional result | Actual project-specific positive tests and independent oracle. |
| Negative result | Actual required failure/denial/corruption tests with the correct reason and observed outcome. |
| Recovery and regression | Approved remediation/restore and successful required retests; preserve known-good data. |
| Independent implementation | Fresh variation, actual evidence and technical defense without AI. |
| Evidence and cleanup | Reproducible truthful dossier and verified cleanup or explicitly documented approved retention with unresolved cleanup marked pending. |

Project-specific requirements cannot be replaced by the shared summary. P01 needs all role-matrix cells, inheritance, mask and revocation tests. P02 needs actual service success/failure, one actual timer activation/cancellation, accessible bounded journal evidence, rotation configuration validation and truthful live-versus-debug-only scope, plus recovery and cleanup. P03 needs two distinct verified generations, both restore paths, exact data/metadata verification, three negative defects and last-good fallback. Consult each detailed project for all required checks.

### 11.1 Roadmap rubric orientation (not a replacement for the next assessment file)

The existing project guides and roadmap propose the following weights and suggested threshold. Use them for preparation until the shared assessment file is available.

| Dimension | Maximum points |
|---|---:|
| Correct design and mechanisms | 25 |
| Independently reproduced functional and negative tests | 25 |
| Security, safety and data protection | 20 |
| Recovery and cleanup | 15 |
| Evidence and documentation | 15 |
| Total | 100 |

Suggested threshold: at least 80/100 **and all applicable mandatory gates passed**. Score does not override a failed or pending gate. For example, 90/100 with an untested mandatory timer activation remains pending, not accepted. Unsafe administration or false evidence vetoes acceptance. Optional extensions (such as P02's additional threshold experiment or P03's separate-storage extension) must not be mislabeled as completed; use the project-specific contract and record their effect on any broader claim.

### 11.2 Acceptance workflow

1. Learner completes the required project-specific test records, independent rerun and cleanup verification.
2. Reviewer checks admission, claims, evidence classes, safety, and reconstructs a selection of the actual outcomes from the dossier; independently tests an unseen variation where safe.
3. Mark each gate Pass, Fail or Pending. Use Not started before work; do not treat it as Pending verification of an already attempted step. Mark an extension not applicable only where its scope explicitly permits this, never for a missing mandatory capability.
4. If any mandatory gate fails or remains pending, record why and remediation. Do not award mastery. Preserve original evidence and link a new retest record after correction.
5. If all mandatory gates pass, use the applicable rubric, technical defense and reviewer decision. Record acceptance scope, date and limitations.
6. Refer to the module-level mastery assessment after all projects and other module learning activities are complete. Passing individual projects is necessary preparation but does not replace module-wide mastery.

### 11.3 Learner progress tracker

Start with blank evidence, not inherited scores from generated materials. Update after each authorized run.

| Project | Prerequisites | Environment | Guided run | Independent run | Recovery/cleanup | Acceptance | Evidence ID |
|---|---|---|---|---|---|---|---|
| P01 | Not assessed | Not assessed | Not started | Not started | Not assessed | Not assessed | |
| P02 | Not assessed | Not assessed | Not started | Not started | Not assessed | Not assessed | |
| P03 | Not assessed | Not assessed | Not started | Not started | Not assessed | Not assessed | |

Separate curriculum status (whether a file has been authored, reviewed or frozen) from learner evidence and project acceptance. A pending curriculum verification gate is not removed by generating another document. An author-side command test is not your own learner evidence.

## 12. Recovery, cleanup, and downstream handoff

Plan cleanup before any mutation. Prefer approved guest reset/disposal for the account and service projects. In a retained guest, verify exactly the changes described in the individual project; do not blindly remove accounts, dependencies, other units or system logs. Record any retained fixture or snapshot liability. For the private backup project, preserve both verified generations until evidence is secured and retention is authorized. Clean only verified owned fixture objects under the project guide's safe disposal procedure; no recursive deletion recipe is needed. Do not delete a last-good copy solely to meet a budget or simulate loss. Check that no background schedule, service, process or unintended permission remains, where applicable.

| Later curriculum area | Reusable evidence and capability | Not established by this project set |
|---|---|---|
| `03-Linux-Text-and-Data-Processing/` | Synthetic datasets, scoped logs, checksums and safe paths | Advanced text transformations or scalable bulk processing |
| `04-Linux-Networking-and-Remote-Server-Management/` | Identity, service status, local secret hygiene and runbooks | Remote SSH/firewall/network deployment proficiency |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Capacity baseline, incident timeline and bounded diagnosis | CPU/memory/GPU or distributed performance diagnosis |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Sanitized verified dossiers, test matrices and recovery reasoning | Full capstone readiness without its own assessment |
| Later data, DevOps, backend, ML/MLOps and AI engineering disciplines | Access-control decisions, service and retention reasoning, reproducible data/model recovery | Production security, enterprise storage, orchestration, ML training or deployment certification |

Keep evidence links, dates, scope and unresolved issues. Reuse artifacts as supporting evidence in later exercises without counting a reused record as an independently completed task. When a later project genuinely needs a stronger capability (off-site backup, production logs, live multi-user service isolation), implement and verify that capability in its own curriculum scope.

## 13. Final project-set exit checklist

- [ ] All three original projects read and prerequisite gaps remediated.
- [ ] Separate approved environments/fixtures and exact command versions recorded.
- [ ] Each project's mandatory positive and negative gates independently verified or explicitly recorded as failed/pending.
- [ ] Independent changed-input runs and technical defenses completed without fabricated evidence.
- [ ] Relevant data, access, service and recovery outcomes verified independently of command success.
- [ ] Cleanup, rollback and approved retention verified; no uncontrolled resource, identity, schedule or unintended access remains.
- [ ] Evidence indexed, sanitized, reproducible and truthfully classified; limitations preserved.
- [ ] Detailed shared project acceptance criteria applied when available; module-level assessment remains a separate gate.

Next curriculum file in the original generation sequence: [project-acceptance-criteria.md](project-acceptance-criteria.md), scheduled 64/70. Continue through the original module-level supporting files afterward, subject to the existing review and freeze requirements. No original module directory or filename is changed by this guide.
