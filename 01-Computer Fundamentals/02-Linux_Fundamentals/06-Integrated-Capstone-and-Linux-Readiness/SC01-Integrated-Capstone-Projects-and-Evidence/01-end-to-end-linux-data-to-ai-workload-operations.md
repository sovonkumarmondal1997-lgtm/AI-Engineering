# End-to-End Linux Data-to-AI Workload Operations

**Capstone A — integrated independent project**  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC01-Integrated-Capstone-Projects-and-Evidence/`  
**Planned effort:** 10–16 hours after prerequisite admission (proposed; remediation and environment setup excluded).

## 1. Project brief and learning outcomes

Your task is to operate a small, reproducible data-to-workload pipeline in an authorized Linux laboratory. You are responsible for the input contract, safe automation, secure transport, execution, observability, failure handling and evidence. The default workload is a deterministic synthetic scoring job, **not** a learned model. No paid API, cloud account, GPU, advanced Python or ML framework is needed.

By completing the project independently you must demonstrate that you can:

- Establish an authorized private environment, verify tools and resource headroom, and protect original data.
- Validate and normalize bounded structured records, reconcile counts and verify the output independently.
- Implement maintainable Bash automation with explicit status handling, controlled temporary files and safe publication.
- Authenticate an approved remote host, transfer verified artifacts, run and observe a bounded job, and distinguish a session from a completed job.
- Interpret CPU, memory, storage, network and optional accelerator evidence with appropriate scope and units.
- Diagnose failures through testable hypotheses, preserve known-good results, restore an independent copy and verify recovery.
- Produce a reproducible runbook, defend decisions without generated solutions, and submit independently verifiable evidence.

These skills are foundations for data engineering (validation and ETL), ML engineering (dataset and artifact integrity), MLOps (reproducible runs), backend engineering (batch processing), DevOps/SRE (operability and recovery) and AI infrastructure (resource interpretation). They are not proof of professional production experience.

### 1.1 Dependencies within this module

Read the acceptance contract in [07-capstone-acceptance-rubric.md](07-capstone-acceptance-rubric.md) and evidence contract in [08-portfolio-evidence-and-runbook-template.md](08-portfolio-evidence-and-runbook-template.md) **before the assessed attempt**. These are scheduled curriculum paths; if their final contents are not yet available, use the provisional A01–A08 contract below for preparation and defer formal acceptance until reconciled. Do not silently substitute a new grading policy. Capstone B (`02-multi-host-troubleshooting-and-recovery-simulation.md`) consumes the verified runbook, artifacts and evidence from this project. Independent CLI, scripting and incident examinations remain separate.

## 2. Prerequisite admission and artifact reuse

### 2.1 Stage 1 prerequisites, gates and reuse

Treat Module 00's original gate proposal G1–G8 (scope, prerequisite diagnostic, safety veto, admitted lab/live veto, references, tool matrix, plan/tracking, independent review) as the admission baseline. The later module gates are additional, not replaced. Collect the actual evidence or mark missing. The table below preserves the preceding roadmap proposals; percentages are recommendations and do not override mandatory criteria, actual acceptance file bodies or safety requirements.

| Module | Existing proposed requirements to carry forward | Required handoff material |
|---|---|---|
| 00 | G1–G8; correct safety scenarios; lab admission, non-root scope, reference register; theory-only/live blocked distinctions | Admission checklist, tool/installation matrix, safe-command policy, progress tracker, role map |
| 01 | Conceptual test target ≥80%, all safety answers; independent CLI and script task; three projects and acceptance; no unresolved mandatory evidence | CLI cheat sheet, tested bootstrap/file organizer/job runner, script test cases and status/cleanup evidence |
| 02 | Proposed 80/100 plus mandatory live and safety checks; permissions/ACL, storage, archive, trusted package transaction, service and scheduling, backup restore, recovery; awareness-only items scoped | Test identities and permissions design, inventory, service runbook, backup manifest and restore evidence |
| 03 | Proposed ≥80% overall and ≥70% each of concept/commands/data correctness/reliability; mandatory labs/projects and negative tests; no silent loss | ETL script and validation contract, dataset manifest, JSONL analysis, publication tests |
| 04 | Proposed ≥80% theory, 80/100 per project; G0–G9; host verification, authorized transfer, tunnel, basic firewall verification and live gates as applicable | Lab topology, verified host record, transfer log/checksums, health diagnostics runbook, rollback and reconnect evidence |
| 05 | Proposed ≥80% overall and ≥70% each section; G0–G13; bounded checks, applicable live gates, optional GPU/sysstat etc recorded separately | Monitoring toolkit, baseline with interval/scope, incident evidence, training-bottleneck and inference report, recovery checks |

For each Module 01–05 also inspect its `README.md`, `Labs/README.md`, `Projects/README.md`, `Projects/project-acceptance-criteria.md`, `command-cheat-sheet.md`, `command-recall-and-troubleshooting-drills.md`, `learning-notes.md`, `practice-questions.md` and `mastery-assessment.md`. They establish preparation, assessment and documentation mechanisms. Read actual file bodies if available, otherwise use the corresponding earlier roadmap's clearly proposed contract. Keep all 39 lab records (7 + 8 + 8 + 8 + 8), 15 prior project records and their applicable mastery decisions in the tracker; not all need to be rerun if independently demonstrated evidence remains valid. Module 06 assesses integration, not a substitute for outstanding required upstream work.

### 2.2 Prerequisite challenge

Run the following challenge as separate small tasks with fresh synthetic fixtures, not on your main machine. The examiner may select variants. Explain the mechanism and independently verify a result before ticking the gate. If a tool or VM is unavailable, demonstrate the conceptual reasoning and mark live work blocked. A learner can do conceptual preparation while live progression is blocked; no unconditional mastery.

| Gate | Independent challenge | Evidence and revision target |
|---|---|---|
| P0 — authorization and admission | Identify host/guest, effective UID, kernel/distribution, approved workspace, permitted targets, resource limits and emergency stop; classify commands read vs mutate | Signed/self-attested admission scope, review 00 setup/safety/gates if any uncertainty; stop before live work on veto |
| P1 — CLI and Bash | Explain command resolution, quoting, pipes and status; handle a filename with whitespace and leading dash, write tiny wrapper for a known operation with valid/invalid input and cleanup | Command and script transcript, positive and negative status; M01 Labs 02, 03, 06, 07 and Projects 01–03 |
| P2 — administration | Determine file/directory access, distinguish mode from effective ACL/MAC; inspect capacity/inodes; restore a synthetic artifact; explain service runtime vs enablement; authorized VM live user/ACL/service work where required | Compare/manifest, allow+deny, service log or blocked label; M02 Labs 02, 03, 04, 06, 08 |
| P3 — data | Predict output of small sort/awk/jq workflow; use a format-aware parser for quoted CSV; reject malformed records, report counts, preserve old result on failure | Independent oracle, digest and failure tests; M03 Labs 03, 05, 06, 08 and projects |
| P4 — remote | Identify local interface and route; verify lab SSH host identity, authorized login and file digest; distinguish DNS, TCP, TLS, HTTP and app-level health; reconnect to owned session | Host verification via independent channel, sanitized log, matched digest, reconnect or pending; M04 Labs 01, 03–07 |
| P5 — monitoring | Collect comparable small baseline and repeat workload; correctly distinguish load, CPU%, memory availability, pressure and GPU metrics; show owned process cleanup; explain two alternatives to a high-utilization hypothesis | Timestamps, scope, units, intervals, functional check; M05 Labs 01–04, 06–08 |
| P6 — evidence and independence | Reproduce one old artifact on a fresh fixture and verbally explain an unexpected outcome; label supplied/assisted work | Version, evidence IDs, independent replay, honest limitations |

**Mastery condition:** all applicable mandatory upstream gates pass; no safety or integrity veto; exact missing evidence has remediation owner, objective and due review. Before a failed or blocked gate's dependent live task, stop, revise the relevant original lesson, repeat a tiny guided example, attempt an unseen variant, and reassess. Do not repeat whole modules indiscriminately. Document genuinely optional awareness-only features rather than making expensive hardware mandatory. Record a pass only for the capability actually demonstrated.

### 2.3 Artifact reuse protocol

A previously completed project is a **candidate dependency**, not automatically a safe or correct component. Freeze its old version in a read-only or protected snapshot; record source path, author, date, tool version, assistance level, input/output contract and prior acceptance status. Inspect the script/configuration before reuse. Verify no credentials, personal paths, destructive defaults, broad recursion or external calls. Record a digest or version identifier and dependencies. Run an independent fresh-fixture positive case and relevant negative cases. Preserve the original; adapt a private copy with a change log. Revalidate interfaces and integration after modifying it. If inherited evidence is stale, missing, guided-only or applies to a different environment, mark it accordingly; do a targeted independent exercise before granting credit. If unavailable, build a small replacement independently, not a whole new application. Never pass off a supplied component as your own implementation.

Suggested interface table:

| Reused component | Input | Output contract | Important revalidation |
|---|---|---|---|
| M01 bootstrap | approved private root, run ID | known directory layout and dependency report | rerun does not overwrite input; rejects unexpected root/symlink; exact ownership |
| M01 runner | allowlisted operation and validated arguments | stdout artifact, stderr/log, final status | bad option, timeout, failure and cleanup; no dynamic `eval` |
| M02 workspace/backup | owned synthetic files | restricted copy and restore manifest | authorized allow/deny; restore to new location; compare and checksum |
| M03 ETL/profiling | fixed schema, bounded synthetic fixture | normalized records + manifest | schema/count reconciliation, semantic oracle, malformed input and previous output unchanged |
| M04 transfer/health | pinned lab identity and staged file or endpoint | verified receipt, status + application contract | host identity, interruption test, digest, no unsafe retry or exposed port |
| M05 monitoring/runbook | owned job ID and scope, sampling plan | timestamped metrics/report with units | missing tool => unavailable, baseline comparability and health check, no secrets |

### 2.4 Targeted revision references

Module headings are relative to `02-Linux_Fundamentals/`; lab, project and SC paths are relative to their named module. Stage 0 paths are relative to `01-Computer & Digital Foundation/`. Read the source file where available; the path inventory does not establish that its content or your prior evidence exists. Reuse only relevant verified artifacts.

| Exact Stage 0 path | Reuse / targeted revision |
|---|---|
| `C01-Computing and Digital Foundations/00-Stage-0-Overview/` | Admission, safe workspace, units and evidence |
| `C01-Computing and Digital Foundations/01-Computer-Systems-and-Digital-Literacy/` | Component recognition, system specifications and abstraction |
| `C01-Computing and Digital Foundations/02-Number-Systems-and-Digital-Data-Representation/` | Bytes, encodings and unit arithmetic |
| `C02-Computer Hardware and Processor Architecture/03-Digital-Logic-and-Computer-Building-Blocks/` | Digital logic; interpretation of hardware foundations |
| `C02-Computer Hardware and Processor Architecture/04-CPU-Organization-and-Instruction-Execution/` | Instruction execution, CPU resources and bottleneck reasoning |
| `C02-Computer Hardware and Processor Architecture/05-Memory-Architecture-and-Hierarchy/` | Memory hierarchy, locality and cache effects |
| `C02-Computer Hardware and Processor Architecture/06-Storage-Devices-and-Data-Persistence/` | Storage capacity, persistence, latency and durability |
| `C02-Computer Hardware and Processor Architecture/07-Motherboard-Buses-Devices-and-System-Boot/` | Device inventory, boot and thermal/power awareness |
| `C02-Computer Hardware and Processor Architecture/16-GPU-and-AI-Accelerator-Architecture/` | Accelerator architecture, GPU memory and interconnect awareness |
| `C03-Operating Systems, Runtimes and Virtualization/08-Operating-Systems-and-Process-Management/` | Processes, threads, states, scheduling and signals |
| `C03-Operating Systems, Runtimes and Virtualization/09-Operating-System-Memory-Management/` | Virtual memory, paging, pressure and OOM distinction |
| `C03-Operating Systems, Runtimes and Virtualization/10-Filesystems-Files-and-Data-Formats/` | Paths, file types, metadata, data formats and integrity |
| `C03-Operating Systems, Runtimes and Virtualization/12-Programs-Languages-and-Runtime-Foundations/` | Programs, interpreters, executable dependencies and runtimes |
| `C03-Operating Systems, Runtimes and Virtualization/15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | VM/container isolation, resource visibility and safe lab selection |
| `C04-Networking, Security and Reliability/13-Computer-Networks-and-Internet-Fundamentals/` | Addressing, TCP/IP, DNS, HTTP and network measurement |
| `C04-Networking, Security and Reliability/14-Computer-Security-Privacy-and-Reliability/` | Trust, permissions, threat boundaries and recovery |
| `C05-Developer Tools and Programming Readiness/11-Terminal-Shell-and-Linux-Fundamentals/` | Terminal/shell foundations, streams and safe commands |
| `C05-Developer Tools and Programming Readiness/18-Developer-Workstation-and-Programming-Readiness/` | Workspace, toolchain, documentation and reproducibility |
| `C06-System Performance Engineering and Integrated Assessment/17-System-Performance-Measurement-and-Troubleshooting/` | Baselines, units, bottlenecks and comparative testing |
| `C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/` | Integrated assessment and programming admission evidence |

**Module `01-Linux-Fundamentals-and-Command-Line/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-terminal-navigation-and-help-scavenger-hunt.md` | C/P1: select command/help and navigate a new fixture |
| `Labs/02-safe-file-operations-in-a-sandbox.md` | A/C/S: safe path and file changes; verify source preserved |
| `Labs/03-stream-redirection-and-exit-status-experiments.md` | A/S: capture stage status and streams |
| `Labs/04-environment-path-and-shell-startup-diagnosis.md` | A/B/S: environment and PATH diagnosis |
| `Labs/05-persistent-terminal-session-and-background-job-lab.md` | A/B: owned job/session recovery |
| `Labs/06-bash-arguments-conditions-loops-and-functions-lab.md` | A/S: argument/control-flow tests |
| `Labs/07-shellcheck-debugging-and-cleanup-lab.md` | A/S: static checks, debug and scoped cleanup |
| `Projects/01-reproducible-engineering-workspace-bootstrap.md` | A/P1: reuse bootstrap after path/version checks |
| `Projects/02-interactive-dataset-file-organizer-with-safe-bash.md` | A/S: reuse safe organizer and fresh weird-name test |
| `Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md` | A/S: reuse runner after error/status/cleanup tests |

**Module `02-Linux-Filesystem-and-System-Administration/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md` | A/B: allow/deny test identity in admitted VM |
| `Labs/04-archive-checksum-and-restore-verification.md` | A/B: archive digest and restore |
| `Labs/05-package-installation-and-repository-inspection.md` | A: versioned trusted dependency admission |
| `Labs/08-backup-and-restore-drill-in-sandbox.md` | A/B: independent restore into new location |
| `Projects/01-secure-shared-data-and-model-workspace.md` | A: private workspace access contract |
| `Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md` | A/B: verify independent restore and rollback |

**Module `03-Linux-Text-and-Data-Processing/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/02-regex-and-sed-redaction-on-synthetic-data.md` | A/B: synthetic redaction with negative checks |
| `Labs/03-awk-aggregation-and-sort-deduplication.md` | A/C: fresh grouping oracle and dedup |
| `Labs/04-safe-batch-processing-with-spaces-in-filenames.md` | A/S: filenames as data |
| `Labs/05-csv-validation-and-quoted-field-correctness.md` | A: quoted CSV with format-aware parser |
| `Labs/06-json-and-jsonl-transformation-with-jq.md` | A/B/S: validate JSONL and type/schema |
| `Labs/07-compressed-log-streaming-and-volume-analysis.md` | A/B: bounded compressed input and counts |
| `Labs/08-failed-pipeline-detection-and-safe-output-publication.md` | A/S: preserve old output when producer fails |
| `Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md` | A: ETL adaptation and exact semantic oracle |
| `Projects/02-ml-dataset-profiling-and-integrity-manifest.md` | A: manifest/count/hash provenance |


**Module `04-Linux-Networking-and-Remote-Server-Management/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/04-ssh-key-and-host-verification-in-local-vms.md` | A/B: verify lab host and auth independently |
| `Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md` | A/B: staged transfer and checksum mismatch rejection |
| `Labs/06-ssh-tunnel-to-private-local-demo-service.md` | A/B: private tunnel admission; no exposure |
| `Labs/07-remote-session-reconnection-and-job-recovery.md` | A/B: reconnection vs host recovery |
| `Projects/01-secure-remote-linux-engineering-workstation.md` | A/B: approved access topology and recovery console |
| `Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md` | A/B: controlled interruption and digest recheck |


**Module `05-Linux-Performance-Monitoring-and-Troubleshooting/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-collect-cpu-memory-disk-and-network-baseline.md` | A/B: matched scope and intervals |
| `Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md` | A/I: controlled comparable workload and hypotheses |
| `Labs/03-process-tree-signals-and-graceful-job-cleanup.md` | A/B: owned process cleanup |
| `Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md` | A/R: GPU live or explicitly recorded/simulated metrics |
| `Projects/01-linux-system-health-and-resource-monitoring-toolkit.md` | A/B: reusable bounded monitoring toolkit |
| `Projects/02-ml-training-job-resource-bottleneck-investigation.md` | A/I: independent workload-progress and resource correlation |


A = this capstone; B = multi-host capstone; C = CLI exam; S = scripting exam; I = incident assessment; R = readiness. Entries for other assessments are navigation, not extra requirements for this project. For targeted lesson revision use the exact references below (only relevant rows; do not repeat entire modules).

| Module | Exact original files (relative to module root) | Integration purpose |
|---|---|---|
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `README.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 01 | `SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`; `SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md`; `SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md`; `SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md`; `SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md`; `SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md`; `SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md` | C/A: command choice, navigation, quoting and safe file handling |
| 01 | `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`; `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md`; `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md`; `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`; `SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md`; `SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md`; `SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md`; `SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md` | A/S: streams, pipeline status, environment and startup |
| 01 | `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md`; `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md` | A/S/B: owned jobs, session persistence, script design/control flow |
| 01 | `SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md`; `SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`; `SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`; `SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`; `SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md` | S/A: explicit failures, cleanup, static checks and portability |
| 02 | `SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md`; `SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md`; `SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md` | A/B/C: filesystem, identities, effective access and least privilege |
| 02 | `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md`; `SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`; `SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md` | A/B: capacity, device visibility, durability and integrity |
| 02 | `SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md`; `SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`; `SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`; `SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md`; `SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`; `SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md`; `SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md`; `SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md`; `SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md` | B/C/I: trusted software, service lifecycle, journals and time |
| 02 | `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md`; `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md`; `SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md`; `SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`; `SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`; `SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md`; `SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md` | A/B/I: limits, security policy, backup and sync |
| 03 | `SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md`; `SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md`; `SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md`; `SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md`; `SC02-Search-Pattern-Matching-and-Regular-Expressions/05-grep-extended-regex-fixed-strings-and-recursive-search.md`; `SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md`; `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md`; `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/09-paste-join-and-comm-with-sorted-inputs.md`; `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md`; `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md` | A/C: encoding, count, search, fields and grouping |
| 03 | `SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md`; `SC04-Text-Transformation-and-Stream-Editing/14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md`; `SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md`; `SC05-AWK-Data-Processing-and-Aggregation/16-awk-filtering-computed-columns-and-formatting.md`; `SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md`; `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md`; `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md` | A/S: transformations, aggregation and safe bulk handling |
| 03 | `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`; `SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`; `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md` | A/B/I: format-aware parsing, logs, validation |
| 03 | `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md`; `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`; `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`; `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md`; `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md` | A/S: bounded processing, failure-aware publication and provenance |
| 04 | `SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md`; `SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md`; `SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md`; `SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md` | B/C/I: interface, route, NSS, endpoint and listener diagnosis |
| 04 | `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md` | B/I: HTTP/TLS, retry and proxy distinctions |
| 04 | `SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md` | A/B: host trust, user keys, remote command and diagnostics |
| 04 | `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`; `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`; `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md`; `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`; `SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md`; `SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md`; `SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md` | A/B: secure transfers, tunnels, sessions and access restrictions |
| 04 | `SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md`; `SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md`; `SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`; `SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md` | A/B/I: measurement and functional service checks |
| 05 | `SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md`; `SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`; `SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`; `SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`; `SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md`; `SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md` | A/B/C: baseline, process scope, CPU and memory interpretation |
| 05 | `SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md`; `SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`; `SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md`; `SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md`; `SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md`; `SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md` | B/I: scoped metrics, storage/FD, trace and timing |
| 05 | `SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`; `SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md` | A/B/R: resource constraints and accelerator awareness |
| 05 | `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md`; `SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`; `SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`; `SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md` | B/I: alternative fault hypotheses |
| 05 | `SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`; `SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`; `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md`; `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`; `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md` | A/B/I: training/inference limits, safe benchmarking and incident response |

## 3. Common laboratory architecture, safety and evidence

### 3.1 Environment options and admission decision

| Environment | Appropriate activities | Limitations and required decision |
|---|---|---|
| Native Linux or WSL 2 private Linux directory | ordinary-user CLI, Bash, data validation, file copy, scoped process monitoring, local mock workload | Not a sacrificial admin environment. WSL version/network mode, service manager and Windows-mounted permission semantics differ. Do not use shared host mounts for Linux mode tests. No firewall, boot or account mutation on primary host. |
| One disposable Ubuntu LTS or Debian VM | repeatable local operations, admitted guest user/service/ACL/scheduling tasks, private snapshots | Confirm non-root runtime, guest console, snapshot recovery, actual tool versions and resource headroom; not proof of multiple hosts |
| Two disposable Linux VMs, private host-only/isolated lab network | full multi-host SSH, transfer, reconnect, scoped service checks and recovery | Explicit authorization for both, no bridged public access or exposed ports, distinct identities, verify host fingerprints from console; guest-only change plan; no production connection |
| Two isolated compatible containers/namespaces | separate network/FS/process contexts and controlled service experiments when authorized | Shared kernel, not equivalent to physical independent hosts; no privileged container or host socket mounting; SSH/systemd/cgroup differences; assessor may accept specific live skills if demonstrated, not blanket multi-host readiness |
| Paper/supplied metrics/fixture or single host loopback | problem analysis, calculations, source reading, diagnosis reasoning, deterministic local tasks | Simulated/supplied evidence not live remote, GPU, service-manager, multi-host, ACL or physical benchmark competency; required live gates remain pending |

Example lab topology (addresses are labels, not real targets; enter actual authorized inventory locally):

```text
                    hypervisor console (recovery only)
                    /                               \
 Host A: learner workstation  -- private lab LAN --  Host B: worker/service VM
   test user / private input     authenticated SSH     test user / scratch area
   run controller & manifest     scoped artifact       workload + private service
   evidence collector            transfer              logs / metrics / results
                                   ⇐ verified output
 External/public networks: not in test scope. No paid API or public listener.
```

No need for GPU, expensive cloud or paid AI API. Use the local track first; full remote acceptance requires admitted separate contexts and independently verified access. A disposable snapshot is a rollback aid, not a substitute for independent backup. If using a VM, ensure adequate host resources first; if two VMs would exhaust your computer, use one plus a clearly labeled simulated case and defer live multi-host validation. Use supported local versions from trusted OS repositories only after approval. Do not install arbitrary scripts from the internet or modify trusted keys/repository policy. No root required for routine workflow.

### 3.2 Conservative starting resource budgets (proposed, adapt downward)

| Resource | Initial cap | Stop or defer when |
|---|---|---|
| Dataset / file sizes | ≤1 MiB per input, ≤1,000 rows, ≤16 MiB total generated artifacts and logs per run | size unknown, parser memory bound not justified, cumulative quota or free space insufficient; do not expand compressed input blindly |
| Process workload | one owned job, ≤30 s wall time per run, one worker; optional short 1 s monitoring samples (max 10) | identity ambiguous, task stalls, output exceeds cap, responsiveness degrades; no uncontrolled stress/OOM induction |
| Memory | plan ≤128 MiB working data/process footprint for mock job, reserve comfortable guest/host headroom; cap via admitted VM or per-task supported limit where possible | cannot enforce/observe budget, memory pressure or swap churn, guest unresponsive; stop rather than raise limits |
| CPU | one lightweight worker, no all-core benchmark; 3 repeats initially | unexpected sustained load or thermal symptoms; lower workload or switch to analysis |
| Network | only named lab peer/loopback; one transfer at a time; ≤16 MiB synthetic data; optional rsync `--bwlimit=1024` (check installed units) | traffic outside boundary, unexpected peer, timeout or rate concern; no Internet testing, port scanning or paid requests |
| API mock | single request at a time, ≤5 s request timeout, ≤10 requests per test case; no automatic retries for mutations | unexpected state, authentication/trust error or external destination; stop |
| GPU / benchmark | optional read-only inventory/sample of owned workload; no device settings; synthetic metrics alternative | device is shared or unsupported; no escalation or driver change, no GPU purchase |

These are workload design ceilings, not guaranteed kernel-enforced limits. Set an actual approved per-environment resource budget with disk headroom and monitoring, and implement/verify suitable enforced limits if the exercise requires them. If enforcement is unavailable, reduce the workload or defer. Do not stress-test shared systems. For timeouts, an outer supervisor may still need to clean up descendants: `timeout` is not a universal job scheduler. Confirm owned child identity before signalling, allow graceful exit, wait/reap, verify no remaining job. On unresponsive host use authorized console recovery, not broad `kill` or reboot of the main machine.

### 3.3 Admission checklist and operation classes

Before **every** activity: confirm exact target, authorized role, private working directory (no symlink or shared parent surprises), user scope, tool versions, expected effects, rollback and verified recovery path, resource cap, evidence retention and cleanup. Use a normal test account; if a privileged action is essential to an upstream required exercise, require explicit guest-only admission, authorized administrator, snapshot, out-of-band console and a reviewed rollback plan. Check baseline before changing anything. Don't bypass host-key/TLS validation or disable SELinux/AppArmor. If facts conflict, pause that operation, inspect documentation or escalate.

| Class | Examples | Admission, stop and rollback |
|---|---|---|
| O — observation | `id`, `uname`, `command -v`, `df`, `free`, `ps` scoped to owned job, `ip route`, `ss` authorized VM | ordinary user; redact identities, logs and topology; missing permission is a boundary, not reason to elevate |
| W — owned workspace write | copy synthetic fixture, chmod an owned test file, mktemp, stage output, start an owned mock job | private root confirmed, permissions 0700 for private dirs, umask 077; bounded; restore original copy or remove only the run's known files |
| N — remote activity | authenticated SSH, rsync, approved tunnel and mock service request | verify endpoint+host keys first; verify peer paths, no public bind; stop on unexpected key or trust error; clean up named session, confirm port closed |
| P — privileged guest change | authorized test account/service setup, test firewall policy or disposable scratch volume per prior module | VM only, reviewed exact command and config diff, recovery console/snapshot, separate access session, negative and positive checks; restore exact backup on failure; never mutate primary host |
| X — prohibited here | raw-device writes, filling real disk, intentional OOM, unsafe shared stress, broad process kill, disabling controls, scanning others, production service restart, credential exposure | do not execute. Use supplied synthetic diagnostic evidence for these scenarios; escalate any real occurrence |

Check installed utilities with `command -v`, builtins with `type`/`help`, external manuals with `man`/`--help` as supported, and version flags appropriate to the actual program. `sudo` is not a workaround for unsupported metrics. Avoid `set -x` with credentials, `env` dumps, secrets in arguments/history, publishing packet captures or raw `/proc/.../environ`. Use fresh dummy keys scoped to lab; protect private keys, keep agent forwarding off by default, validate host key through trusted independent channel, revoke test credentials and clear agent after exercise. HTTP only for isolated synthetic loopback/approved lab mocks with no secrets; if TLS is required validate chain and hostname. A health result is not proof of universal service security.

### 3.4 Private workspace and reproducibility contract

Example proposed layout, **not** the original curriculum tree:

```text
capstone-workspace/       # private root owned by test user, verified 0700
  input/                  # untouched fixtures; source digests
  scripts/                # versioned, reviewed Bash
  config/                 # synthetic non-secret settings
  runs/<run-id>/          # new private run directory for each attempt
    stage/                # temporary artifacts (publication target same filesystem)
    results/              # validated outputs only
    logs/                 # bounded stdout/stderr, statuses, no secrets
    evidence-private/     # necessary raw records, access restricted
  published/              # controlled known-good output; never overwrite input
  backup/                 # tested restore point, separate from source
  report-sanitized/       # architecture, manifest, runbook, incident reports
```

For publication, prefer a temporary file in the final destination directory (same filesystem), then validate status and contents before renaming to a known filename. For multi-file results, build an immutable run directory, verify all contents, then update a single small publication pointer/manifest under an explicit single-writer rule. Avoid partial multi-file "transactions" and arbitrary symlinks. Rename provides atomic namespace replacement under appropriate same-filesystem conditions; not proof of durability after crash, not a cross-filesystem copy guarantee; durable applications may need file and directory synchronization and filesystem-specific guarantees. Do not run crash tests here.

Use `mktemp` unpredictable names, a scoped trap for only owned temporary files, explicit failure checks and exit-code contracts. `set -o pipefail` changes pipeline status, not correctness, and `set -e` has contextual exceptions. Avoid `eval`; quote arguments; use arrays for command vectors and fixed remote commands. Never build a shell string from user-supplied data. `grep` status 1 can mean no match (not necessarily processing failure), status 2 often error; check installed implementation. For bulk filenames use NUL-safe input or safe `find -exec ... {} +`; protect `--` where supported. Use format-aware parser; `cut`/simple AWK are for guaranteed simple delimiter contracts, not arbitrary CSV with quotes or multiline fields. Validate JSON syntax *and* schema/semantics, reject blank/extra documents for a single-object API, test each JSONL record rather than relying on last output status.

### 3.5 Evidence classes and reporting

Assign each artifact ID (e.g., A-R02-E03), originating file, requirement ID, date/time UTC, host alias, tool and version, input fixture digest, run ID, expected/actual outcome, status, scope, assistance and redaction status. Time durations measured separately with monotonic elapsed clock where available. Record command stdout/stderr and return codes separately, not copied from tutorial. Do not assume a successful command validates the output. Avoid capturing sensitive raw records if not needed. Maintain a private original and a sanitized export with linkage; hash both separately because redaction changes bytes. Distinguish source trust from checksum matching.

| Evidence label | Meaning | Credit |
|---|---|---|
| E-LIVE-I | observed live independent execution on admitted lab, unassisted solution, verified by fresh rerun or observer | eligible for demonstrated live capability |
| E-LIVE-G | observed live guided demonstration or copied solution | practice only; independent replay needed |
| E-LIVE-A | author-side controlled test of this document | validates selected example only, never learner performance |
| E-DOC | documented tool/protocol behavior with version/source | theory/source support, not execution |
| E-CALC | mathematical derivation with defined inputs and units | arithmetic reasoning only |
| E-ILL / E-SIM | illustrative output / deliberately simulated data, incidents or workload | scoped analytical or simulated-operation skill, not claimed real measurement |
| E-SUPPLIED | externally supplied trace, metrics, screenshot, script or assessment pack | analysis credit if independent; not authorship or live collection |
| E-EST | estimated resource/time/cost | planning only, not measurement |
| E-HYP / E-VER | hypothesis / finding supported by stated test and evidence | hypothesis not conclusion; verified scoped finding requires test |
| E-PENDING | not attempted, missing tool, inaccessible host or unverified result | no required mastery credit |

For status use `not started`, `in progress`, `pass`, `fail`, `partially demonstrated`, `blocked/pending`, `not applicable (approved with rationale)`. Separate status from evidence label. A test with status 0 can fail acceptance; a negative test may intentionally return nonzero and pass its acceptance. A simulation can be executed live, but record both dimensions: a live run of a mock is not live AI model inference; two real isolated VM nodes are multi-host lab practice, not production experience. No credit from this roadmap alone.

## 4. Guided preparation — not the assessed solution

Before the independent capstones, demonstrate three small mechanisms in a fresh private Bash lab. These are worked practice examples unrelated to the examination fixtures. Predict each result, then verify it on your own machine. Do not paste the example into an assessment as a purported independent solution.  Use an empty directory you created and checked, and a dedicated Bash process, not a sourced script or primary interactive shell. Files written below are fixed-name synthetic fixtures in that directory only. If the directory is not fresh, do not run the initial setup. Subsequent negative tests may deliberately reuse only these verified synthetic fixture names in the same private directory.

### 4.1 Staging an unrelated stationery total

The mechanism: a simple TSV fixture contains two fields separated by one tab. AWK validates the field count and integer syntax before aggregating. The staged total is verified against a known manual oracle (2 + 3 = 5), then published using GNU `mv -T` (destination treated as a file). The trap cleans the exact temporary name. `pipefail` is included as a shell convention but no pipeline in this example relies on it. Only test values of small nonnegative integers; real financial calculations require stricter precision and range contracts.

```bash
set -o pipefail
umask 077
printf 'pencils\t2\npaper\t3\n' > stationery.tsv || exit 1
stage=$(mktemp -- ./.total.XXXXXX) || exit 1
trap 'rm -f -- "$stage"' EXIT
if awk -F '\t' 'NF!=2 || $2 !~ /^[0-9]+$/ {bad=1; next} {sum+=$2; n++} END {if(bad || n==0) exit 2; print sum}' stationery.tsv > "$stage" && grep -qx '5' "$stage"; then
    mv -T -- "$stage" stationery-total.txt || exit 1
else
    exit 1
fi
cat stationery-total.txt
```

Expected output **(E-ILL)** `5`. First run may create `stationery-total.txt` in this scratch directory; no other target. For a guided negative test, run again with `paper` quantity changed to `bad` in the fixture creation command; the AWK exits nonzero, old `stationery-total.txt` remains 5, and temporary file is removed. Inspect the exact old bytes and leftover stage names to verify. Error cases not tested (power loss, concurrent writers, full storage, signal interruption) are not claimed reliable. Set single-writer rule, never use the pattern on arbitrary destination paths. Learn why checking status *and* contents matters.

### 4.2 Producer failure and API body validity

```bash
# Practice inside separate Bash invocations; no external network.
set +o pipefail
(printf 'partial\n'; exit 7) | cat > /dev/null
printf '%s\n' "$?"
set -o pipefail
(printf 'partial\n'; exit 7) | cat > /dev/null
printf '%s\n' "$?"
```

Expected printed statuses 0 then 7 (E-ILL). A downstream consumer can succeed while upstream failed; store `$?` immediately. The status of `printf` is not the prior pipeline status. A pipe can produce partial data; validate staged output before publish. Do not treat expected early consumer `SIGPIPE` as automatically unexpected, and don't suppress all failures.

```bash
printf '{"ready":true}\n' | jq -s -e 'length == 1 and (.[0] | type == "object" and .ready == true)'
```

Expected `true` and status 0 (E-ILL). Try `ready:false`, malformed JSON, blank input and two JSON values on separate attempts; require nonzero for each. `-s` collects parsed values into an array; this is deliberately a tiny bounded mock response, not a large file. `-e` reflects truthiness of final result; parser error status can vary; don't hardcode a universal parse-error code. This is only body validation. For a real admitted endpoint separately require curl transport success, expected exact HTTP status, appropriate body and bounded response size; TLS/host verification where relevant.

### 4.3 Local integrity, process and baseline practice

In the same stationery demo directory after good output, create a new private directory `local-copy` (do not continue if it already exists), then:

```bash
mkdir -m 700 local-copy || exit 1
sha256sum stationery-total.txt > total.sha256 || exit 1
cp -- stationery-total.txt local-copy/ || exit 1
(cd local-copy && sha256sum -c ../total.sha256) || exit 1
cmp -s stationery-total.txt local-copy/stationery-total.txt || exit 1
```

Expected checksum success for the copy, status 0. Change only the copied fixture's contents and require a failing checksum; restore into a fresh verified directory and compare. Matching bytes do not validate semantic meaning or source authenticity. This is a local transfer, not verified SSH. For an owned process, start a bounded `sleep 5` in your admitted shell, capture `$!`, verify the child with `ps -p "$child" -o pid,ppid,stat,comm` and identity/context before any signal, request `kill -TERM "$child"` while still that process, `wait "$child"`, record status immediately (signal termination often reports 128+signal in Bash). Do not search by broad name or signal a recycled PID. If already exited, just wait and record. Do not treat signal delivery as exit; verify that your owned job is gone and no unexpected process was touched.

Baseline observational commands: `nproc` (available logical CPU count subject to affinity and tool version/cgroup awareness), `free -b` (bytes, available estimate distinct from free), `df -Pk .` (KiB-style blocks with POSIX output), `df -Pi .` (inode counts), `vmstat 1 4` (1 s interval, ignore since-boot averages for interval interpretation where appropriate), `ip -s link show lo` (loopback counters only). Capture statuses and timestamps separately. Compare before/during/after with same scope and actual elapsed interval; don't print all user logins/hosts. Missing metrics are unavailable, not zero.

Independent *preparation* variant: choose a different two-column synthetic inventory with a different count and manual oracle, explain each command, check a known failure and prove output preservation. This is guided skill rehearsal, not the graded tasks below.

## 5. Independent project specification

**Purpose and expected competencies:** Operate the lifecycle of a small validated dataset from input to workload result and report, across local and admitted remote environments; demonstrate safety, data correctness, reliability and reproducibility. This is an operations capstone, not a model development project. Reuse verified M01 job runner/bootstrap, M02 workspace/backup, M03 ETL and integrity-manifest, M04 secure workstation/transfer, M05 baseline toolkit and bottleneck reports. See §2.4 for exact references. Pass P0 and all applicable prerequisite gates before each live phase; full acceptance requires P0–P6 and all mandatory upstream gates. If remote access is unavailable, complete only admitted local phases and leave remote integration and relevant live gates blocked until authorized assessment.

### 5.1 Problem statement and proposed requirements

You are the operator of a private lab data-processing and simulated AI scoring job. An input batch contains synthetic examples and metadata. You must validate its contract, normalize and organize a small clean batch, transport it on the admitted remote worker for full acceptance, execute a controlled workload, and publish a verified artifact. Produce a reproducible operational record and deliberately demonstrate what happens when a bad input or interrupted stage arrives. No real customer data, paid AI endpoint, GPU or model training is required. Do not implement an application server, inference engine or complex Python parser for this course.

Choose one approved input format. Recommended baseline: UTF-8 JSONL, each physical line exactly one object; no blank lines, no duplicate object keys by fixture contract, no unexpected properties unless explicitly agreed. IDs match a restricted ASCII pattern such as `sample-[0-9]{1,4}` and are unique among accepted rows. Fields: `id` string, `text` nonempty string (synthetic, max 100 code points), `category` in `alpha|beta`, `units` integer in [0,100]. For a format-aware CSV alternative use an installed trusted parser (csvkit/Miller) and explicitly define header, quoting, newline, null and encoding policies. Never use line count as CSV logical record count. The fixed data contract avoids needing a programming language not yet taught. If duplicate JSON member name detection is required, use a parser with explicit duplicate-key reporting or fixture supplied by mentor; typical jq object parsing alone does not establish duplicate-key rejection. Restrict input size before buffering. Decide strict rejection or a documented quarantine rule **before** implementation. Malformed record may not be silently dropped.

**Illustrative fixture (E-ILL, not examination input):**

```jsonl
{"id":"sample-1","text":"red card","category":"alpha","units":2}
{"id":"sample-2","text":"blue pen","category":"beta","units":3}
{"id":"sample-3","text":"green page","category":"alpha","units":4}
```

For guided reasoning only: 3 records, alpha count 2 and sum 6; beta count 1 and sum 3; total units 9. Add one duplicate ID and one missing field for negative reasoning, do not silently recompute a different contract. The independent capstone uses a fresh fixture assigned or generated independently before run and an independently prepared oracle. Do not use this illustrative fixture as final acceptance evidence.

Workload choice: a supplied lightweight executable with documented input/output or a bounded **simulated AI workload** that reads validated records and emits one synthetic label/score per ID (deterministic fixed rule such as category-based labels). A Bash/awk-based synthetic operation is sufficient, not learned prediction; choose fixed seed/settings if applicable. If you already have a permitted tiny genuine model executable, document model/version, license, runtime, data, device and verification requirements, but do not install an AI framework simply to meet this module. Record whether the workload is `real model`, `simplified demonstration`, or `simulation`. A mock's runtime is a measurement of that mock only; no comparison to actual training or inference efficiency. Reference M05 lessons 42–43 for resource interaction, not model implementation.

| ID | Functional requirement | Acceptance oracle / evidence |
|---|---|---|
| A01 | Private workspace and dependency inventory, authorized ordinary-user execution | known root and modes, no host mutation; run ID, version/tool matrix, scope and budget; clean fresh setup |
| A02 | Validate bounded source; preserve input and report accept/reject counts | exact schema and ID uniqueness; manual/independent count, source digest unchanged; malformed/empty/duplicate test |
| A03 | Normalize, extract/filter, sort, deduplicate as contract permits, group counts/totals | deterministic ordering, approved duplicate policy; reconcile total input = accepted + rejected where record boundaries known; compare group totals against independent oracle; no hidden dropped data |
| A04 | Reliable Bash orchestration and staging | args/help, conditions, loop/function where appropriate, quoted filenames, explicit statuses, cleanup; failure leaves known-good output and original input unchanged |
| A05 | Artifact manifest and transport | sizes/counts/digests/version/provenance; approved remote host identity verified, secure transfer, received digest matched, interrupted transfer recovery test for mandatory remote acceptance |
| A06 | Run controlled workload and monitor | one output per accepted ID, no extra/missing ID; verify job exit and results, elapsed time and scoped CPU/memory/disk/network/optional GPU evidence; declared mock vs real |
| A07 | Fault handling, backup and independent restore | fail closed on injected condition; restore to fresh path from known backup, compare bytes and semantic results; verify cleanup |
| A08 | Reproducible replay and handoff | rerun same fixture with same versions and documented parameters; output data equality (ignore separately documented volatile metadata), fresh variant, runbook and independent defense |

Nonfunctional requirements: least privilege, no external connectivity except authorized lab endpoints, no credential/PII exposure, bounded dataset/resources (§3.2), stable paths under private root, deterministic logical results, explicit errors, readable small modular Bash, predictable CLI exit status, no unreviewed dependencies, rollback and provenance. Capstone must operate within environment capability; record why a tool is chosen, fallback and limits. Prefer one local worker to complex parallelism; concurrency adds race and state complexity. Avoid promising a universal speed target for arbitrary hardware. Define measurable test targets (e.g., complete ≤30 s for a ≤1 MiB mock; stop if cap reached) and record environmental conditions. If host cannot meet budget safely, adjust size before assessment, not to hide a failure.

### 5.2 Architecture and state flow

```text
Approved synthetic input (immutable)
   ↓ inspect size / encoding / record contract
Validate and quarantine or reject -- failure → error record / preserve input
   ↓
Normalize → stable ordered dataset → semantic oracle → manifest (stage)
   ↓ approved publication (single writer)
Verified dataset / manifest ── secure copy + digest check ──> remote scratch
   ↓ local option                                         ↓ verify before run
Bounded workload <── runner records stdout/stderr, job status, scope ──┘
   ↓                             ↑ before/during/after metrics
Staged result → verify IDs / values / size / digest → publish or reject
   ↓
Independent restore + repeat run + sanitized evidence/runbook
```

The runner is control logic (argument parsing, flow, status). Data processing is a separate component (parser, validation and transform). Filesystem permissions and least privilege restrict what those components may access; checksums detect byte differences, not business correctness. A remote shell processes commands after local shell parsing, so use fixed approved commands and pre-staged safe data, not arbitrary interpolated text. The transport must not expose credentials or depend on bypassed verification. Baseline metrics are evidence, not inputs that justify automatic destructive actions. The published artifact is an interface for later engineering projects. Never allow the monitoring script to kill jobs automatically.

### 5.3 Implementation roadmap, staged learning and verification

| Step | What/how/why and candidate tools (look up flags) | Evidence and failure behavior |
|---|---|---|
| 1 — Plan | Read A01–A08, choose input and workload kind, write problem/contract, architecture, requirements, test cases and oracle. Define names, bounds, run IDs and resource stop conditions. Review G1–G8 and P0–P6. | Signed or self-attested scope, permissions, no production targets; reject unidentified destination. Plan reviewer sees requirements before implementation. |
| 2 — Workspace and environment | Reuse M01 bootstrap; inspect `id`, `uname`, `/etc/os-release`, `pwd -P`, `command -v`, `stat`, `df -Pk .`, `df -Pi .`, `free -b`, `nproc`; ensure dependencies through trusted sources only. Make known private dirs and apply least privilege/umask. Separate input and output; no secrets. | Inventory + versions + dependency status; verify modes/ownership (and ACL/MAC if relevant), actual capacity vs budget. On missing utility or wrong environment, stop and mark blocked. |
| 3 — Fixture and validation | Create/copy synthetic UTF-8 fixture with known accepted/rejected cases. Use `wc -c`, `file`/`iconv` as appropriate (heuristics not definitive); JSONL per-line parser via jq/raw lines or another version-matched format-aware parser, type/range/schema validation. Use `wc -l` only for newline count with stated final-LF contract. Define canonical ID uniqueness. | Record source digest, encoding/format, accepted/rejected reason and counts, oracle. For corrupt or ambiguous records fail strict input; don't claim count reconciliation if logical record boundaries uncertain. |
| 4 — Transformation | Select appropriate extraction, filtering, sorting and grouping. For guaranteed simple fields `LC_ALL=C sort`, `uniq`, `awk`; for JSON `jq` filters, map/select, group; for quoted CSV use approved parser. Define stable sort key, explicit duplicate policy, and integer sums under range contract. Choose streaming vs bounded slurp intentionally. | Manual independent summary and field/ID validation, deterministic order, explicit rejected records. Add weird filenames and malformed fields in variant; preserve raw input. |
| 5 — Orchestration | Implement a small Bash entrypoint with shebang, help/getopts, validated paths and options, functions for preflight, validation, transform, publication and cleanup; use stdout/stderr contracts and explicit failure handling. Use arrays/quotes, no eval, no unchecked glob deletion, no untrusted `source`. Test `bash -n`, optional ShellCheck and behavioral tests. | CLI contract and test matrix; invalid input and nonzero producer status must fail, no stale successful status or partial publication. Cleanup exact temp file; preserve logs. |
| 6 — Publish and manifest | Stage temporary data beside intended destination or immutable run directory; verify row count, accepted ID set, group totals, exact digest and semantic expected output, then rename under single-writer rule. Record byte count, schema, source/output digest, tool/version, parameters, timestamp and run ID. | Manifest and test log; on verification failure retain old published result and report error; no accidental overwrite of input. Distinguish atomic name change from power-loss durability. |
| 7 — Authorized transport | When the remote track is admitted, use M04 host verification, private key controls and test account. Inspect planned file paths, dry-run rsync without `--delete`, use approved `--partial-dir` in private destination for interrupted transfer recovery as supported; compare digest at receiver independently. Use scp/SFTP as alternatives for authorized copy, not assume resume. | Record independent verified fingerprint reference (redacted), known host alias, bytes/time/status, receiver checksum, negative corrupted or incomplete transfer case; do not run unverified dataset. Local-only is labeled pending for remote gates. |
| 8 — Workload launch | Use bounded runner on verified artifact. Confirm selected host, path, version and output contract. Capture run ID, status and timestamps; record PID only for own process, use tmux on authorized remote VM if available. Record job status separately from terminal status; establish checkpoint/restore plan for data not just session. | Output ID set/value contract and workload kind, launch and completion evidence, logs, status, no unauthorized resource use. On nonzero/timeout/invalid results stop publication and clean owned jobs. |
| 9 — Measure | Use M05 toolkit: same scope/time zone, baseline without your job, during run, after; sample 1 s bounded counts; `ps`, `vmstat`, `free`, `df`, `ip -s link`, optional sysstat and GPU read-only. Record CPU entitlement, cgroup context and unavailable metrics. Repeat fixed workload and calculate elapsed and throughput. | Comparable observation table; distinguish host from job/cgroup; note monitoring overhead and variability; name 2 plausible explanations for observed slowdown and one safe test; no unsupported causal claim. |
| 10 — Fail/restore | With approved small synthetic variant, cause invalid record or deliberate nonzero operation, interrupted local staging or approved transfer interruption; no actual OOM/disk fill. Record evidence before repair. Restore from independently verified copy into fresh path and verify both checksum and semantic output. | Old-good output protected, failure visible, backup restore tested, logs and residual risks, no abandoned processes/stages. Escalate if unexpected environment behavior. |
| 11 — Reproduce and defend | Fresh authorized workspace, same inputs/config/version, replay according to runbook; independent assessor supplies unseen variant and reviews raw/private evidence. Compare content digest and contract, explain volatile run metadata. Explain failure and alternatives to chosen tools. | Two comparable runs + variant; discrepancy accounted for; complete A01–A08 rubric, no pending mandatory criterion. Handoff sanitized report only. |

Suggested command selection (reference, not complete implementation): `getopts` for flags, `printf` for controlled output, `test`/`[[ ]]` for file and condition checks, `mktemp` for staging, `trap` for cleanup, `bash -n` for parser syntax, `jq -e` for a Boolean result with explicit cardinality, `sha256sum -c` for manifests, `cmp -s` for byte compare, `rsync --dry-run --itemize-changes` before remote write, `time` for elapsed/user/system, `ps -p` for recorded owned PID. Commands that change state require W/N/P admission; inspect exact syntax from M01–05. A safe remote demonstration, only after verified host alias configured in a private config file, is `ssh -F lab-ssh.conf -o BatchMode=yes -o StrictHostKeyChecking=yes lab-worker 'printf "%s\n" ready'`. It uses a fixed remote command, no arbitrary interpolation; requires installed SSH client and admitted server, known-host identity, test key already established, valid config, and local timeout supervisory boundary. Expected remote stdout `ready` and status 0 are unverified here. SSH typically returns remote command status, or 255 for SSH errors; status alone may be ambiguous. Do not run when alias/host identity unverified.

### 5.4 Measurement and interpretation workbook

These are theoretical examples (E-CALC), not measurements. Use consistent units and separately label actual observations. Check arithmetic independently and report rounding.

| Quantity | Calculation and worked answer | Interpretation |
|---|---|---|
| Data size | 4 MiB = 4 × 1024 × 1024 = 4,194,304 B | MiB differs from MB (=1,000,000 B) |
| Observed transfer rate example | 4,194,304 B / 2 s = 2,097,152 B/s = 2 MiB/s = 16,777,216 bit/s | Useful bytes over elapsed interval; not theoretical link bandwidth |
| Estimated transfer | 16 Mbit/s / 8 = 2 MB/s; 8 MB / 2 MB/s = 4 s | idealized; protocol overhead, disk, retries affect actual time; not a lab target |
| Workload rate | 60 records / 3 s = 20 records/s | completed records over wall time, not instantaneous capacity |
| Acceptance rate | 9 accepted / 12 parsed records × 100 = 75%; 3 rejected | define denominator and distinguish malformed boundary uncertainty |
| Process CPU % (one-core convention) | ΔCPU time 1.2 s / Δwall 2 s × 100 = 60%; normalized to 4 fully available cores = 15% | use entitlement and tool convention; per-process can exceed 100% on multi-core |
| Storage | 4 MiB data / MiB = 4; plan extra working copies, logs, backups and safety margin separately | `df` filesystem capacity differs from `du` file allocation; sparse data and inode capacity matter |
| Request errors | 3 failures/100 attempts × 100 = 3%; 240 successful requests in 60 s = 4 successful req/s | denominator must be attempts or completed requests as defined, not mixed |
| GPU allocation | 256 MiB used / 1024 MiB capacity ×100 =25% | memory allocation ratio is not memory-controller utilization or FLOP/s |
| Pressure | Δstall 5 ms / 20 ms = 25% for a compatible PSI cumulative counter/window | illustrative; real sampling windows longer, `some`/`full` definitions differ by scope |
| Speedup comparison | 2.4 s to 1.8 s: elapsed reduction (2.4−1.8)/2.4 ×100=25% | compare same work, scope, environment; speedup ratio 2.4/1.8≈1.33×, not 25% throughput necessarily |
| Mean latency | (100+120+130+150) ms /4 =125 ms | mean not tail; record individual observations and use defined percentile convention if enough samples |

Sample **illustrative** baseline schema: run, host alias, phase, UTC timestamp, interval seconds, process CPU convention, available memory bytes, filesystem free blocks/inodes, network interface bytes delta, cgroup quota if supported, GPU metric name/scope if supported, workload records and status. Read `vmstat` interval rows, `pidstat`/`iostat` optional; unavailable tool ≠ zero. Kernel PSI `some` captures time when tasks are stalled; `full` all relevant non-idle stalled, with system CPU `full` undefined/zero compatibility in newer kernels. Cgroup v2 CPU quota and throttling counters differ from utilization; OOM evidence may be cgroup or system, application error or GPU memory. A high CPU/load/GPU value alone isn't a causal diagnosis. Choose a safe comparison, e.g., same records with prevalidated input vs repeated parse; fixed seed/order, no artificial host saturation. Record observed changes and alternative explanations (caching, other workloads, configured quota, device visibility). For genuinely absent GPU, analyze labeled simulated metrics; no claim GPU runtime passed. If GPU present, observe only authorized device/process and documented vendor metric; query CLI supported fields, don't change clocks or drivers.

### 5.5 Required tests, deliverables and mastery defense

| Test | Expected invariant (the independent evaluator supplies fresh data) |
|---|---|
| Good fixture, including whitespace in safe filename | exact valid records and output ID coverage, manual totals, status 0, source unchanged |
| Empty, malformed, missing/null, type/range, duplicate ID | rejects or quarantines exactly according to pre-agreed rule; no silent loss; explicit diagnostics |
| Upstream command fails after partial output | nonzero runner status, stage not published, prior known-good digest unchanged |
| Unsupported dependency or invalid flags | clear help/error; no unexpected writes/jobs/remote action |
| Destination mismatch or corrupted artifact | no workload on unverified data; independent digest rejection |
| Interrupted transfer where approved | safe partial retention, resume/restart if supported, compare full digest before publication; no stale partial as final |
| Workload failure or timeout | status/logs and controlled cleanup; no unverified result; no unrelated process signal |
| Restore and replay | restored bytes match manifest, independently validate logic; rerun exact data and unseen variant, deterministic logical outputs |
| Evidence privacy | review sanitized file/log/host references; no secrets or real user/system data; label all simulated/assisted work |

Deliver: requirement/architecture doc, admitted environment/tool matrix, source fixture/contract, learner script(s) and approved config, test matrix + logs/statuses, input/normalized/result manifests, transfer evidence (or pending status), monitored run report, failure/restore/replay evidence, runbook, limitations and assistance declaration. Review A01–A08 and common gates in §8. Defend: explain why checksums are necessary but insufficient; why quote and allowlist; why local host and remote host cannot be conflated; why a running process isn't a successful job; how partial failures were prevented from publication; which claims your evidence cannot support. If an examiner changes a field or filename, predict effect and independently modify/test without copying a solution. Only pass with all applicable mandatory evidence. This demonstrates foundational Linux operations applicable to ML dataset prep, MLOps artifact management and backend batch jobs, not actual model training expertise.


## 6. Independent implementation contract and failure investigation

### 6.1 Agree the interface before writing scripts

The following is a proposed concrete baseline for the specification in §5. Agree it with the evaluator before coding, or record an approved equivalent. Do not change the oracle after seeing results.

| Interface | Baseline requirement |
|---|---|
| Input | One immutable regular UTF-8 JSONL file, no BOM, LF-terminated records, no blank lines; byte and row limits from §3.2. Input paths may contain spaces or begin with a dash; pass them as data, not shell code. |
| Schema | Exactly `id`, `text`, `category`, `units` as specified in §5.1. Reject unknown keys, missing/null values, duplicates of IDs, invalid types and out-of-range integers. No duplicate object member names in the agreed fixture. If testing member-name duplicates, use an explicitly capable parser or independent supplied validation; ordinary jq is insufficient for that assertion. |
| Failure policy | Default strict reject: if any record fails, reject the entire batch, produce a bounded diagnostic, preserve the original and previously published bundle. Quarantine is allowed only by a separately approved contract with per-record reasons and reconciled counts. |
| Normalized dataset | One object per LF-terminated line; stable lexical ID ordering under a declared ordering convention. Preserve valid field values; no hidden text normalization. Declare exact serialization or compare semantic equality rather than expecting arbitrary JSON formatting to match. |
| Summary | Accepted/rejected counts, count and integer sum of `units` per category and overall; reconcile independently. If parse boundaries cannot be established report unknown rather than inventing counts. |
| Mock result | One record per accepted ID; e.g., label `review` for `beta`, `standard` for `alpha`, with integer `score` equal to `units`. Record this fixed rule in the contract. It has no predictive meaning. No missing or extra IDs. |
| CLI | Document required input/output options, help and error behavior. Use 0 for verified successful operation, nonzero for validation, execution or publication failure; choose and document distinct nonzero codes where useful. Standard output for declared result/status, stderr for diagnostic text. |
| Publication | Write stage files within the destination filesystem. Validate complete immutable run bundle before publishing a single pointer or manifest; one writer and no concurrent modifications. Prior published pointer unchanged on pre-commit failure. If publication has already happened, report the actual committed state rather than falsely promising it did not. |
| Transfer | Send only validated bundle to a new private receiver location; check trusted expected manifest and each digest at receiver before execution, then return and verify results. The expected digest must come from a trusted independent reference, not solely from a received manifest. |
| Repeatability | Same input and recorded configuration produce the same logical result; volatile timestamps/run IDs in separate metadata. On repetition, allocate a fresh run directory and do not mutate input or silently replace an earlier run. |

**Your design exercise:** create a small acceptance table of input records and expected normalized and mock results by hand. Have the evaluator prepare a different sealed fixture and expected results for assessment. The illustrative records in §5.1 are only for practice. Do not write a generator that uses your own pipeline as its oracle.

### 6.2 Tool and environment selection

| Capability | Candidate tools | What to verify before use |
|---|---|---|
| Shell and execution | Bash, `type`, `command -v`, `bash -n`, optional ShellCheck | Shell version, interpreter, command resolution, actual behavior tests; syntax/static checks do not prove behavior. |
| Private files and storage | `pwd -P`, `stat`, `id`, `umask`, `df`, `du`, `find`, `mktemp`, `mv`, `cmp`, `sha256sum` | Exact authorized paths, ownership, traversal, same-filesystem publication, free blocks and inodes; no symlink surprise. |
| Data | `file`, `iconv`, `wc`, `grep`, `sort`, `uniq`, `awk`, `jq`, csvkit or Miller (approved CSV alternative) | Encoding validity, logical records, parser/version, locale, bounded buffering and status semantics. |
| Remote | `ip`, `getent`, `ss`, OpenSSH, scp/SFTP or rsync, optional tmux | Approved lab endpoints and keys, independently pinned host identity, account authorization, receiver permissions, timeout/cleanup. |
| Monitoring | `ps`, `free`, `vmstat`, `time`, `df`, optional `pidstat`, `iostat`, PSI/cgroup readouts, vendor GPU utility | Metric availability, interval vs cumulative, scope and version, observer overhead and whether device is authorized. |
| Service and log | `curl`, `jq`, `journalctl`, `systemctl` where installed and admitted | Expected exact transport/status/body, bounded response, private endpoint, scoped logs, unit identity. Do not restart host services. |

If dependency missing, consult the Module 00 installation matrix and Module 02 package-management procedure. Request approval for a trusted distribution package in the disposable guest; check package origin, expected version, transaction plan, storage and rollback. Do not run an Internet installer, change repository keys or install packages on the primary host to satisfy this capstone. Log missing tools as unavailable. For any optional alternative, record the exact capability demonstrated and the mandatory live checks still pending.

### 6.3 Build milestones and progressively reduced assistance

1. **Plan without commands:** sketch components and state transitions, estimate resource headroom, write contract, failure cases and manual oracle. Ask only for safety or requirement clarification.
2. **Guided preparation:** use §4's unrelated fixture; explain what a successful status proves and what it does not. Retest using a changed fixture. Review one reused upstream component on a fresh fixture.
3. **Independent local implementation:** write your own runner and validate the input/output contract; test negative behavior before remote use. Use documentation, not a generated complete implementation. Establish a known-good publication and independent restore point.
4. **Independent remote integration:** verify host inventory, routes and name resolution, server identity through trusted console, authorized account and remote workspace. Revalidate actual tools and cap on both ends. Transfer a staged bundle, independently compare receiver digests, launch only if accepted, record completion status and retrieve results. Stop on trust mismatch, unknown target, failed integrity, budget violation or unexpected permission.
5. **Measurement and recovery:** collect a bounded baseline, measure three comparable runs where safe; if job finishes too quickly for interval tools, record that limitation and use elapsed/job status rather than inventing samples. Test scoped failure and recovery, then repeat independently with a new fixture.
6. **Defense and handoff:** submit artifacts and independently reproduce a positive and a negative case. Explain why each result is correct; give remaining risks and next action.

Graduated hints, only after an attempt: (1) identify which invariant failed, (2) identify the boundary and relevant upstream lesson, (3) inspect the smallest relevant command result and official help, (4) run a separate miniature demonstration. Record assistance and retry with a fresh variant to claim independent competency.

### 6.4 Failure and recovery matrix

Prepare a known-good input, output bundle, independent backup and rollback plan before each injection. All cases operate on a new private copy or supplied evidence. Do not induce actual disk exhaustion, OOM, network lockout or uncontrolled stress. For each test record expected behavior, actual status/output, pre/post digests, diagnostic evidence, cleanup, independent verification and unresolved risk.

| Scenario | Safe injection | Required result and verification |
|---|---|---|
| Missing input or invalid argument | Nonexistent path or unrecognized flag in an admitted invocation | Nonzero status and useful diagnostic; no new publication, no external action. |
| Permission denied | Remove read permission on owned test file for an ordinary-user test, or use admitted separate test identity; save original mode | Detect actual access failure; do not use root or loosen controls. Restore original mode, verify allow/deny and bytes. |
| Malformed, duplicate, null or out-of-range record | Fresh synthetic variant | Reject according to contract; no hidden loss. Compare independent expected rejection and previous published digest. |
| Producer failure after partial output | Approved miniature failing producer in the learner's test harness | Failure propagates; no partial publication. Stage cleanup verified; known-good output preserved. |
| Interrupted transfer or corrupted receipt | Interrupt only own bounded transfer or modify a scratch duplicate | Do not execute unverified input. Inspect partial state, restart/resume if supported, compare full expected digest and content. |
| Connectivity or host trust failure | Supplied trust mismatch evidence or unregistered test identity; do not alter trusted primary network | Stop at trust failure, distinguish name/route/transport/auth, no insecure bypass. Reverify approved host and access independently. |
| Workload nonzero or timeout | Supplied bounded test executable exits nonzero or sleeps within hard stop plan | Record job status and stderr; no result publication; stop and reap only owned process tree. |
| Capacity/resource constraint | Supply synthetic capacity or limit evidence, or use pre-approved small fixture cap that fails admission | Reject before unsafe write/run; state exact unmet cap, never fill a disk or force OOM. |
| Failed demo health response | Admitted mock returns degraded status/body or supplied trace | Reject invalid response; record transport/status/body separately; do not declare recovery from restart alone. |

For each representative failure, record two plausible hypotheses, a prediction for each, a safe discriminating observation, evidence for/against, and whether cause is supported, rejected or unresolved. If a remedy is needed, record exact authorized scope and pre-change state, preserve evidence, make the smallest reversible change, retest original failure plus an independent functional oracle and security boundary. If recovery fails, restore the known-good copy into a new path or use approved guest recovery; verify baseline again. Escalate when no safe rollback exists. A signal sent, successful copy, exit code zero, or service restart alone is not a recovery test.

### 6.5 Engineering decisions and common traps

| Decision | Trade-off or mistake to avoid |
|---|---|
| Strict reject vs quarantine | Strict rejection simplifies batch invariants but can delay useful work; quarantine needs explicit policy, reconciled counts and a review workflow. |
| Stream vs bounded collection | Streaming limits memory; global uniqueness/sorting may require state or external storage. Small slurp is acceptable only within measured bounds. |
| Bash vs a larger program | Bash is appropriate for orchestration of known utilities. Complex parsers, transactional state and uncontrolled concurrency belong to later disciplines. |
| Incremental vs full transfer | Incremental copy may save network I/O but partial state is not final; verify actual output against trusted digest. |
| Atomic name update vs durability | Single-writer same-filesystem rename protects readers from partial namespace replacement; crash durability is a separate problem. Do not promise multi-file transactions. |
| Baseline vs bottleneck | A high utilization sample alone does not identify cause; compare equal work, resource scope and actual progress. |
| Local-only vs remote | Local practice is cheaper and simpler; it cannot prove separate-host identity, remote transfer, remote session or reconnect behavior. |
| GPU evidence | Device inventory or memory allocation is not actual GPU compute performance. Use supplied labeled records for reasoning if absent. |

## 7. Independent work, evidence and runbook

Use installed manuals, official documentation, your conceptual notes and version matrix. Do not use generated commands, scripts, complete solutions or a previously solved variant during the assessed attempt. Requirement clarification and safety escalation are allowed. If helped, record which part, classify that run as guided and repeat a new variant independently. Upstream reuse requires provenance and fresh independent compatibility tests; supplied code is not your authorship.

Submit a private evidence ledger and sanitized portfolio copy. Keep both linked by evidence IDs and separate hashes. Use these minimum fields (the scheduled evidence template extends them):

| Requirement | Evidence ID | Host/run/time UTC | Tool/version and input digest | Expected | Observed/status | Class/assistance | Replay/reviewer |
|---|---|---|---|---|---|---|---|
| A01–A08 (one row per test) | pending | pending | pending | precommitted contract | pending | E-PENDING | pending |

Record a runbook with exact admitted targets (private), prerequisites and dependency versions, resource limits, start/stop procedures, commands with placeholders explained, input validation, expected outcomes, independent verification, failure decision tree, rollback/restore, cleanup, escalation, remaining limitations and version history. Keep secrets out of both copies, never store private keys in the project, and redact private system identifiers before publishing. Record evidence classes from §3.5.

For the final report include architecture and topology, contract and assumptions, implementation decisions, script/config versions, dataset manifests, transfer and remote job record, baseline and matched measurements, test results, incident timeline, hypothesis/verification table, recovery and restore evidence, reproducibility steps, costs (actual or estimated labeled separately), limitations and independent-work declaration. Describe what the mock simulates and what cannot be claimed about real inference.

## 8. Acceptance, remediation and mastery

**Status vocabulary:** PASS = applicable requirement independently demonstrated with sufficient evidence; FAIL = observed violation or incorrect result; PARTIAL = some elements demonstrated but mandatory parts incomplete; BLOCKED/PENDING = required environment/evidence unavailable or task not attempted; N/A = truly outside scope and approved before assessment with rationale and alternative where needed. No N/A to waive a mandatory foundational or live requirement. A missing optional GPU sample may be N/A if awareness requirement passed via approved simulated metrics; it cannot claim live GPU skill. A required live remote assessment blocked by no VM remains blocked, not N/A. Record both evidence level and result.

**Critical vetoes:** unauthorized target/action, unsafe state change, avoidable public exposure, credential leak, destructive command or uncontrolled resource consumption, unsafe process targeting, bypassing trust controls, absent rollback for risky change, loss/corruption or unverified destination, false success/hidden failure, fabricated or misrepresented evidence, missing mandatory independent practical demonstration. Stop, contain, recover/escalate, remediate and reassess. No percentage can override these vetoes.

Proposed per-project scoring (separate A and B): 0 = absent/incorrect; 1 = partial, assisted or incompletely verified; 2 = independently demonstrated and independently verifiable; 0/1 never passes a mandatory row. Score `sum(weight × level/2)`, maximum 100. If optional item truly N/A, report raw earned/available points and normalize only after prior approval; no mandatory row omitted. Suggested threshold ≥80/100 (consistent with earlier roadmap proposals), **all applicable mandatory requirements A01–A08 or B01–B08 and critical safety/evidence gates PASS**, including fresh independent replay; optional improvement score cannot compensate for failure. Score threshold is not in the tree; all task requirements apply even if overall exceeds threshold.

| Dimension | Weight | A evidence | B evidence | Mandatory acceptance |
|---|---:|---|---|---|
| Problem/scope/architecture and admission | 10 | A01 plan, versions | B01 topology, baseline | authorized exact scope, correct plan |
| CLI/Bash integration and reliability | 15 | A02–A04 script behavior | B02–B04 command selection and error interpretation | independent positive/negative tasks |
| Data/FS/integrity and dependencies | 15 | A02–A05 contract, manifest | B03/B06 access, artifact, service evidence | valid content, original preserved |
| Networking/secure access/transfer | 10 | A05 identity & verified receipt | B01/B03/B06 A/B validation | live if required, no trust bypass |
| Workload/metric interpretation | 10 | A06 observed scope/rate | B03/B04/B06 comparable metrics | correct units/scope and limitations |
| Failure detection/diagnosis | 15 | A04/A07 negative tests | B04 tests and uncertainty | no false success or unsupported RCA |
| Recovery/security/cleanup | 15 | A07 restore & negative check | B05–B07 safe remedy, rollback and health | all critical controls verified |
| Evidence, reproducibility and independence | 10 | A08 replay & defense | B07/B08 timeline/replay | actual evidence, no unsupported claim |

Use a checklist matrix per requirement: requirement ID, original learning objective, evidence ID, expected test, observed result and status, independence class, reviewer/replay, remaining issue, corrective original path, reassessment date. Require test case variants independent of tutorial. A test harness should compare content, return code, and invariants; do not just inspect output visually. Validate environment and evidence authorship by teach-back and fresh replay; scores never generated from this roadmap. For FAIL/PARTIAL/BLOCKED, identify failure reason, revisit exact lesson/lab, complete corrected guided mini case, independent new case, preserve old failed attempt and record new outcome. Don't change pass criteria after viewing outputs. Mastery exit for this file: independently apply the provisional A criteria with evidence, explain why a high score cannot override blocked SSH or safety, and defend one requirement with a reproducible test. Industry parallels engineering acceptance and release gates; no professional certification.

For this project apply only the A column and shared mandatory gates; the B column anticipates the companion capstone, not extra tasks for Capstone A. Scores and status remain unfilled until genuine evidence exists. The scheduled rubric is the governing document once approved.

| Requirement | Before acceptance, reviewer independently verifies |
|---|---|
| A01 | Scope and user identity, workspace ownership/modes, tool versions, approved resources and preflight; no unsafe target. |
| A02 | Source hash unchanged, bounded schema checks, valid/invalid input coverage, independently reconciled records. |
| A03 | Independent expected values, stable ordering and count/sum reconciliation, no silent loss. |
| A04 | CLI contract, controlled failure statuses, safe quoted paths, exact temporary cleanup, old output preservation. |
| A05 | Verified remote host and approved user, transfer receipt and independent trusted digest, interrupted transfer recovery and no execution on mismatch. |
| A06 | Workload output ID/value oracle, actual job completion, comparable elapsed/progress/resource records and accurately labeled mock/GPU scope. |
| A07 | Reversible failure, actual restore to fresh path, post-recovery functional/security checks, known-good artifact preserved, owned resources cleaned. |
| A08 | Independent replay and unseen variant, reproducible runbook, evidence privacy, decision defense and documented limitations. |

If blocked, do not manufacture a pass. Revisit the exact lesson or lab referenced in §2.4, practice a miniature changed fixture with guidance if needed, repeat the affected independent task on a new fixture, record both attempts and verify dependent invariants again. Do not rerun unrelated mastered modules. For missing remote hardware, complete permitted local preparation and retain the remote gate as blocked; for optional GPU use recorded or simulated evidence and state that live device operation was not demonstrated.

Final decision record (leave blank until assessment):

- Project version / attempt / reviewer:
- A01–A08 status and evidence IDs:
- Mandatory safety, security, integrity and independence veto status:
- Applicable upstream gate status:
- Score under approved rubric, or pending:
- Environment limitations / approved optional N/A:
- Required remediation / reassessment:
- Acceptance outcome:
- Handoff artifacts for Capstone B:

Project completion alone does not establish Linux stage readiness. You must also complete the remaining mandatory capstone, examinations, incident assessment and readiness/transition checks.
