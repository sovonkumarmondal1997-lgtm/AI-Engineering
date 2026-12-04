# Linux Fundamentals — Learning Plan

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/`  
**File:** `learning-plan.md`  
**Version:** 1.0

## 1. Purpose and learning outcomes

This plan tells you how to study the entire Linux Fundamentals stage, what to practise, how to demonstrate competence and when to advance. It is a working learning guide, not a command encyclopedia or a replacement for the lessons, laboratories, project acceptance criteria and assessments in subsequent modules.

In `01-Computer & Digital Foundation/` (Stage 0), you learned how computers represent data, execute instructions, manage memory and storage, run programs, communicate and protect resources. In Stage 1, you will apply that understanding to a Linux environment. You will progress from interpreting commands to completing bounded operational tasks, building reliable shell scripts and diagnosing failures using evidence.

Linux is a kernel that manages hardware resources and provides interfaces to programs. A Linux distribution combines a kernel with user-space software and other components. Bash is one possible shell, which interprets commands; a terminal provides an interaction interface. Learning Linux operations therefore means understanding the system you are acting on, not simply remembering command syntax.

By the end of Stage 1, you should be able to:

- Identify an authorized Linux environment, its capabilities, user identity and safety boundaries.
- Navigate and manage files in a controlled workspace; interpret permissions, ownership, paths and command results.
- Find implementation-appropriate documentation and resolve missing-tool or version issues without unnecessary installation.
- Compose commands using streams, pipelines and redirection; write, test and troubleshoot Bash scripts.
- Perform authorized administration tasks involving users, services, packages, scheduling, storage, backups and restoration.
- Inspect, validate and transform text, structured data and logs with reproducible results.
- Investigate network connectivity and manage authorized remote sessions and transfers.
- Collect resource baselines, distinguish competing failure hypotheses, verify remediation and document incidents.
- Complete the integrated projects and examinations, identify residual gaps and prepare for the next programming stage.

These are foundational engineering capabilities. They do not constitute professional production administration experience or complete readiness for an AI engineering job.

## 2. Why this stage matters

| Discipline or work | Representative application of Linux skills |
|---|---|
| Software and backend engineering | Run programs, configure development environments, read logs, reason about permissions and service failures. |
| Data engineering | Inspect datasets, validate file formats, process logs, manage transfers and verify pipeline output. |
| DevOps, SRE and platform engineering | Automate repeatable tasks, operate services, observe system health, recover from controlled faults. |
| ML and deep learning engineering | Manage datasets and training jobs, investigate CPU/memory/I/O or accelerator resource pressure. |
| MLOps and ML platform engineering | Maintain model artifacts, inspect serving environments and collect operational evidence. |
| Generative AI, LLM and agentic AI engineering | Inspect inference logs, API connectivity, tool execution environments and job failures. |
| AI infrastructure engineering | Reason about compute capacity, memory, storage, network limits, device visibility and safe benchmarking. |
| Full-stack AI engineering | Diagnose local development and application deployment environments. |
| AI solution engineering and architecture | Identify deployment constraints, explain operational trade-offs and assess evidence of recoverability. |

For example, a model-serving API that stops responding may have a service, permissions, network, storage or resource problem. You should learn to distinguish these possibilities instead of restarting services or changing configuration blindly. The detailed model, API and distributed-system architecture belongs to later disciplines.

## 3. Curriculum boundaries and prerequisites

### 3.1 Entry diagnostic

Use the [Stage 0 to Stage 1 transition guide](stage-0-to-stage-1-transition.md) to locate previous work and perform the prerequisite assessment. Do not assume that reading all Stage 0 files proves mastery.

| Prerequisite | Independent check | If you cannot explain or perform it |
|---|---|---|
| Hardware and software layers | Distinguish CPU, RAM, storage, kernel, application and user space. | Revisit `01-Computer-Systems-and-Digital-Literacy/` and `08-Operating-Systems-and-Process-Management/`. |
| Data representation and units | Explain the difference between file bytes, memory consumption and transfer rate. | Revisit `02-Number-Systems-and-Digital-Data-Representation/`. |
| Memory and persistence | Explain why a file's size need not equal a running program's RAM usage. | Revisit `05-Memory-Architecture-and-Hierarchy/`, `06-Storage-Devices-and-Data-Persistence/` and `09-Operating-System-Memory-Management/`. |
| Files and paths | Explain an absolute path, relative path, current working directory and why deletion may be irreversible. | Revisit `10-Filesystems-Files-and-Data-Formats/`. |
| Terminal and processes | Distinguish the terminal, shell, program, process, command output and exit status. | Revisit `11-Terminal-Shell-and-Linux-Fundamentals/` and `12-Programs-Languages-and-Runtime-Foundations/`. |
| Networking | Describe client, server, address, name resolution and port. | Revisit `13-Computer-Networks-and-Internet-Fundamentals/`. |
| Safety and isolation | Explain least privilege, synthetic data, backup, host versus guest and why a lab must be authorized. | Revisit `14-Computer-Security-Privacy-and-Reliability/` and `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`. |
| Evidence and readiness | Explain baseline versus observation, and identify prior independent work. | Revisit `17-System-Performance-Measurement-and-Troubleshooting/`, `18-Developer-Workstation-and-Programming-Readiness/` and `19-Integrated-Capstone-and-Programming-Readiness/`. |

The remaining Stage 0 hardware depth (digital logic, CPU organization, motherboard/boot and accelerator architecture) is valuable background; revisit it when needed, rather than adding a new orientation examination. Follow the original Stage 0 acceptance requirements if they specify a stronger prerequisite.

For each gap, record the exact source lesson, your mistaken explanation, a corrected explanation and a new independent check. A safety-critical gap blocks live practice. A noncritical gap may be revisited later only if it does not obstruct the next activity and has a recorded remediation plan.

### 3.2 Theory readiness versus live lab readiness

You may read and reason about Linux before an environment is installed. You may not execute live activities until an authorized lab has been admitted for that activity.

Use the [lab setup guide](prerequisites-and-linux-lab-setup.md) to verify compatibility, resources, account, workspace and recovery boundary. Read the [safe execution policy](../SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) **before** any setup or command that changes state. If these companion files are not yet available, use the safety and setup requirements in the module roadmap; do not interpret a missing file as permission to execute.

## 4. Complete stage learning sequence

The default dependency order is:

```text
Stage 0 evidence
       |
       v
00 Orientation, readiness and safe laboratory admission
       |
       v
01 Command line and Bash
       |
       v
02 Filesystem and system administration
       |
       v
03 Text and data processing
       |
       v
04 Networking and remote server management
       |
       v
05 Performance monitoring and troubleshooting
       |
       v
06 Integrated capstone and Linux readiness
       |
       v
Programming & Computational Thinking
```

This is a learning sequence, not a strict assertion that every lesson requires every preceding topic. Revisit earlier knowledge when needed; never skip a blocking prerequisite. The original module, subcategory and lesson numbering remains unchanged.

| Module (original directory) | Intended learning scope | Entry dependency and handoff |
|---|---|---|
| `00-Stage-1-Overview/` | Planning, prerequisites, lab admission, safety, command/documentation references, evidence and role mapping. | Stage 0 diagnostic; produce an admission decision and learning records. |
| `01-Linux-Fundamentals-and-Command-Line/` | Linux environment, navigation, quoting, streams, shell configuration, jobs, Bash control flow, secure and portable scripting. | Approved live lab and relevant orientation gates; hand off safe command and scripting competence. |
| `02-Linux-Filesystem-and-System-Administration/` | Filesystem/search, users, permissions, storage, archives, packages, services, scheduling, limits, security, backups, boot and recovery. | Module 01 command competence; use disposable VM for approved risky tasks. Hand off admin and recovery evidence. |
| `03-Linux-Text-and-Data-Processing/` | Text/encoding, regex, extraction, transformation, AWK, bulk work, CSV/JSON/YAML, compressed logs and pipeline correctness. | Module 01 streams/quoting and Module 02 safe file/storage knowledge. Hand off reproducible data and validation evidence. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Interfaces, routing, DNS, sockets, HTTP/TLS, SSH, transfers, tunnels, firewall, authorized captures and service checks. | Prior shell, permission and service competence; reuse data-processing skills for logs. Hand off connectivity and remote-operation evidence. |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Baselines, processes, CPU/memory/I/O, hardware, tracing, pressure, accelerator awareness, bottleneck analysis, benchmarking and incident recovery. | Prior system, data and network evidence. Hand off resource diagnosis and verified recovery records. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Integrated operations, multi-host recovery simulation, command/Bash exams, incident review, role readiness and next-stage transition. | Applicable upstream mastery gates; combine and independently defend the evidence. |

## 5. Learning inside the overview module

You are currently in the planning module. Its nine files are used in this recommended study order (different from their authoring order):

| Step | File | Result to retain |
|---:|---|---|
| 1 | [README.md](../README.md) | Scope summary |
| 2 | [stage-0-to-stage-1-transition.md](stage-0-to-stage-1-transition.md) | Prerequisite diagnostic |
| 3 | [safe-command-execution-policy.md](../SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) | Safety decisions and stop rules |
| 4 | [learning-plan.md](learning-plan.md) | Personalized schedule and revision plan |
| 5 | [prerequisites-and-linux-lab-setup.md](prerequisites-and-linux-lab-setup.md) | Lab admission record |
| 6 | [official-linux-reference-and-documentation-register.md](../SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) | Version-aware source register |
| 7 | [command-reference-and-installation-matrix.md](../SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) | Tool availability inventory |
| 8 | [progress-tracker-and-mastery-gates.md](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) | Mastery tracker |
| 9 | [role-wise-linux-skill-map.md](../SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) | Role-specific skill priorities |
| 10 | Revisit [README.md](../README.md) | Final orientation decision |

The linked paths are part of the original tree; some files may not yet be authored. Record unavailable content as pending. Do not create replacement curriculum directories or assume that a referenced exercise has been completed.

Allow roughly 6–10 active study hours for orientation, excluding installation delays and prerequisite remediation. This is the roadmap's suggested estimate, not a mandatory duration.

## 6. How to study every lesson

### 6.1 The repeatable learning cycle

Follow this cycle within the scope of each file:

1. **Prerequisite verification:** Recall the concepts the lesson depends on. Resolve blocking gaps first.
2. **Theoretical understanding:** Identify the object being studied (file, process, shell, network socket, etc.), its purpose, how it behaves and what it depends on.
3. **Examples and demonstrations:** Predict each step of a worked example before looking at its result. Explain the command, flags, operands, environment and side effects.
4. **Guided practical learning:** Follow the appropriate lab only after admission. Compare observations with expectations.
5. **Independent practice:** Change the input, scenario or constraint and solve a similar problem without copying the solution. Use documentation when allowed.
6. **Practical projects:** Integrate several skills against the declared project acceptance criteria.
7. **Knowledge assessment:** Answer practice questions and explain concepts without notes before checking answers.
8. **Mastery verification:** Demonstrate correct behavior, handle an appropriate failure case, reproduce the result and explain your decisions.
9. **Stage completion:** Complete all applicable module gates and the integrated assessment; assemble the evidence and revision plan.

Not every individual orientation file has a lab or project. Apply only the activities relevant to its function. Projects normally follow the relevant set of lessons, not every single lesson.

### 6.2 Theory: learn mechanisms, not just definitions

For each concept, make a short note answering:

- What does it represent, and why is it useful?
- What inputs, state and outputs are involved?
- Which layer controls its behavior: shell, user-space program, kernel, filesystem or remote service?
- What must already be true for it to work?
- What could go wrong, and what evidence would distinguish the causes?
- Which actions are observational and which change state?
- Where will this capability be useful in future engineering work?

Example: a path is a way to identify a location in the filesystem. A relative path is interpreted from a working directory in ordinary shell file operations. Before acting on a path, identify the target, ownership and potential symlinks or mounts. The detailed navigation and filesystem semantics belong to Modules 01 and 02.

### 6.3 Command learning: inspect → predict → execute → verify

A command is a request to perform an operation. Bash can resolve a command to a builtin, function or executable, among other shell resolution mechanisms. The same command name may behave differently across implementations, and permissions and target state matter.

Build a command card for each new command:

| Field | What to record |
|---|---|
| Command / implementation | Name, shell or external utility, installed version when relevant |
| Purpose | Problem it solves |
| Syntax | Relevant options and arguments in your own words |
| Target and safety class | Exact approved target, observations versus changes |
| Expected result | Output, status and expected state |
| Evidence | Actual result; discrepancy and explanation |
| Independent variation | New task solved with the same concept |
| Reference | Local manual/help and matching official documentation |

**Worked planning example — `pwd`**

This is a preview of Module 01, not a substitute for its full lesson. Only perform it in an admitted normal-user Bash lab. Otherwise use the example on paper.

1. Confirm the shell, account and approved workspace.
2. Inspect `help pwd` in Bash to understand the builtin; use matching documentation if unavailable.
3. Predict that the result will identify your current working directory.
4. Run `pwd`, then immediately inspect its status with the next command:

```bash
pwd
printf 'status=%s\n' "$?"
```

Illustrative output (not a recorded learner result):

```text
/home/learner/linux-stage1.example
status=0
```

Your actual path will differ. `pwd` reports the current directory; it does not by itself prove that a directory is safe for writes or isolated from the host. The `printf` command prints the preceding status, then itself sets the last-command status. A nonzero result needs interpretation using the relevant command documentation.

Independent variation: identify the current directory in a different already-approved workspace and explain how relative paths would be interpreted there. Use no destructive actions.

### 6.4 Guided practice versus independent competence

During a guided lab, you may follow instructions and compare your output with a worked solution. During independent practice, start from the problem statement and acceptance conditions. Form your own approach, inspect help, verify the target, run the experiment and check the result. Do not copy the complete solution.

If you use AI assistance, treat suggestions as untrusted until verified. Ask for explanations or hints before solutions; do not let AI run or approve commands on your behalf. For an independent assessment, follow its permitted-help rules. If assistance was used, record it; do not label assisted work independent.

Example: after learning text filtering, use a fresh synthetic log fixture containing different messages and count a specified event. Verify against a small manually counted subset, including zero-match and malformed-input cases where applicable. A correct-looking output is not enough if the command selected the wrong records.

### 6.5 The troubleshooting method

When an expected result does not appear:

1. Stop additional changes. Record the error without exposing secrets.
2. Restate what you expected and what you actually observed.
3. Check environment, command resolution, arguments, paths, authority and inputs.
4. Form at least two plausible hypotheses when the evidence is ambiguous.
5. Select the smallest safe test that distinguishes them.
6. Make a bounded change only if authorized and justified.
7. Recheck the original condition, verify no unintended effects and document cleanup.

Do not randomly rerun commands, install packages or use administrative privileges to silence errors. A permission error may indicate a legitimate boundary, not a problem to bypass.

## 7. Practical learning plan and milestones

Modules 01–05 each provide numbered topic files, `Labs/`, `Projects/`, `learning-notes.md`, `command-cheat-sheet.md`, `command-recall-and-troubleshooting-drills.md`, `practice-questions.md`, `mastery-assessment.md` and `Projects/project-acceptance-criteria.md`. Use the module README and actual activity instructions once available. Topic counts below count numbered entries inside subcategories; the orientation has eight unnumbered supporting files plus its README. The capstone has nine numbered activities directly in its subcategories.

| Module | Subcategories | Topic/support entries* | Named labs** | Named projects** |
|---|---:|---:|---:|---:|
| 00 | 3 | 8 | 0 | 0 |
| 01 | 8 | 43 | 7 | 3 |
| 02 | 12 | 50 | 8 | 3 |
| 03 | 10 | 39 | 8 | 3 |
| 04 | 8 | 37 | 8 | 3 |
| 05 | 12 | 46 | 8 | 3 |
| 06 | 3 | 9 | 0 | 0 |

*Excludes module root supporting files; counts for 00 and 06 describe the entries within their subcategories, not conventional lessons.  
**Counts entries within dedicated Labs/Projects folders, excluding README and acceptance criteria; Module 06 contains two capstone projects directly in SC01 and other integrated assessments. Do not omit them.

### 7.1 Module-level practice and evidence

| Module | Guided-to-independent progression | Milestone and verification examples |
|---|---|---|
| 00 | Diagnostic, safety scenarios, admitted environment, command help, inventory, teach-back. | Scope explained; all applicable G1–G8 gates reviewed; live work blocked if admission is pending. |
| 01 | Navigation/help → safe file operations → quoting/streams → environment/jobs → Bash → cleanup and debugging. | Recreate a workspace and test a job runner with known success and failure cases; explain exit status and cleanup. |
| 02 | Inspect files/permissions/storage → authorized VM administration → services and scheduling → backup and restore. | Verify intended access and denied access, service state, restored content and integrity; do not use primary system disks. |
| 03 | Inspect/search → transform → aggregate → structured data → safe staging and reproducibility. | Check known records and counts, quoted fields, malformed input and partial-output handling. |
| 04 | Inspect interface/route/DNS → local service checks → SSH and transfers → private tunnel → authorized network failure. | Distinguish network layers, verify peer identity and transferred content; document recovery and teardown. |
| 05 | Baseline → process/resource observation → controlled workload comparison → diagnose service failure → validate recovery. | Use matched workloads and units; distinguish evidence from hypotheses and show improvement or unresolved limitations. |
| 06 | Integrate prior artifacts → independent exams → incident review → role readiness and handoff. | Reproduce results, explain failures and defend claims using the capstone rubric. |

These are planning-level milestones and examples of evidence, not a replacement for the corresponding assessment files.

### 7.2 Exact subcategory, lab and project inventory for planning

Use the subcategories in the original tree to plan learning blocks. Follow the module's prerequisite guidance and do not reorder lesson numbers merely because they are nonconsecutive in a subcategory. The activity filenames are planning pointers, not statements that the corresponding content has been delivered.

#### `01-Linux-Fundamentals-and-Command-Line/`

Subcategories:

- `SC01-Linux-Architecture-Environment-and-Command-Basics/`
- `SC02-Filesystem-Navigation-and-Safe-File-Operations/`
- `SC03-Command-Resolution-Expansion-and-Quoting/`
- `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/`
- `SC05-Shell-Environment-Configuration-and-Productivity/`
- `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/`
- `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/`
- `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`

Activities in `Labs/`:

- `01-terminal-navigation-and-help-scavenger-hunt.md`
- `02-safe-file-operations-in-a-sandbox.md`
- `03-stream-redirection-and-exit-status-experiments.md`
- `04-environment-path-and-shell-startup-diagnosis.md`
- `05-persistent-terminal-session-and-background-job-lab.md`
- `06-bash-arguments-conditions-loops-and-functions-lab.md`
- `07-shellcheck-debugging-and-cleanup-lab.md`

Activities in `Projects/`:

- `01-reproducible-engineering-workspace-bootstrap.md`
- `02-interactive-dataset-file-organizer-with-safe-bash.md`
- `03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`

#### `02-Linux-Filesystem-and-System-Administration/`

Subcategories:

- `SC01-Filesystem-Architecture-and-File-Search/`
- `SC02-Users-Groups-Permissions-and-Privilege-Management/`
- `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`
- `SC04-Archives-Compression-and-Integrity-Verification/`
- `SC05-Package-Management-and-OS-Patching/`
- `SC06-Systemd-Services-and-Logging/`
- `SC07-Scheduled-Jobs-Time-and-Host-Configuration/`
- `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/`
- `SC09-System-Security-Secrets-and-Mandatory-Access-Control/`
- `SC10-Backups-Synchronization-and-Restore/`
- `SC11-System-Boot-Maintenance-and-Recovery/`
- `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/`

Activities in `Labs/`:

- `01-filesystem-map-and-inode-inspection.md`
- `02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `03-disk-capacity-and-inode-diagnosis.md`
- `04-archive-checksum-and-restore-verification.md`
- `05-package-installation-and-repository-inspection.md`
- `06-systemd-service-status-and-journal-investigation.md`
- `07-scheduled-job-with-cron-or-systemd-timer.md`
- `08-backup-and-restore-drill-in-sandbox.md`

Activities in `Projects/`:

- `01-secure-shared-data-and-model-workspace.md`
- `02-local-service-operations-and-log-retention-runbook.md`
- `03-verified-dataset-backup-and-disaster-recovery-drill.md`

#### `03-Linux-Text-and-Data-Processing/`

Subcategories:

- `SC01-Text-Data-Fundamentals-and-File-Inspection/`
- `SC02-Search-Pattern-Matching-and-Regular-Expressions/`
- `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/`
- `SC04-Text-Transformation-and-Stream-Editing/`
- `SC05-AWK-Data-Processing-and-Aggregation/`
- `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/`
- `SC07-Binary-Inspection-Encoding-and-Normalization/`
- `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`
- `SC09-Compressed-Streams-and-Log-Processing/`
- `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`

Activities in `Labs/`:

- `01-search-and-filter-source-and-log-files.md`
- `02-regex-and-sed-redaction-on-synthetic-data.md`
- `03-awk-aggregation-and-sort-deduplication.md`
- `04-safe-batch-processing-with-spaces-in-filenames.md`
- `05-csv-validation-and-quoted-field-correctness.md`
- `06-json-and-jsonl-transformation-with-jq.md`
- `07-compressed-log-streaming-and-volume-analysis.md`
- `08-failed-pipeline-detection-and-safe-output-publication.md`

Activities in `Projects/`:

- `01-linux-etl-pipeline-for-synthetic-transaction-data.md`
- `02-ml-dataset-profiling-and-integrity-manifest.md`
- `03-ai-inference-jsonl-log-analysis-and-error-summary.md`

#### `04-Linux-Networking-and-Remote-Server-Management/`

Subcategories:

- `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`
- `SC02-Sockets-Ports-and-Connectivity-Testing/`
- `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/`
- `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`
- `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/`
- `SC06-Firewalls-and-Remote-Access-Hardening/`
- `SC07-Network-Capture-Performance-and-Container-Networking/`
- `SC08-API-and-Remote-Service-Health-Diagnostics/`

Activities in `Labs/`:

- `01-interface-route-and-dns-diagnosis.md`
- `02-localhost-port-and-http-endpoint-testing.md`
- `03-http-status-headers-timing-and-tls-inspection.md`
- `04-ssh-key-and-host-verification-in-local-vms.md`
- `05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`
- `06-ssh-tunnel-to-private-local-demo-service.md`
- `07-remote-session-reconnection-and-job-recovery.md`
- `08-controlled-network-latency-and-packet-capture-lab.md`

Activities in `Projects/`:

- `01-secure-remote-linux-engineering-workstation.md`
- `02-resumable-dataset-and-model-artifact-transfer-workflow.md`
- `03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`

#### `05-Linux-Performance-Monitoring-and-Troubleshooting/`

Subcategories:

- `SC01-Performance-Fundamentals-and-System-Baselines/`
- `SC02-Process-Inspection-Signals-and-Scheduling/`
- `SC03-CPU-Memory-and-System-Activity-Monitoring/`
- `SC04-Storage-IO-Open-Files-and-File-Descriptors/`
- `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/`
- `SC06-System-Call-Tracing-Profiling-and-NUMA/`
- `SC07-Resource-Limits-and-Pressure-Monitoring/`
- `SC08-GPU-Monitoring-and-Accelerator-Compatibility/`
- `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`
- `SC10-Application-Network-and-Service-Troubleshooting/`
- `SC11-ML-Training-and-AI-Inference-Performance/`
- `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/`

Activities in `Labs/`:

- `01-collect-cpu-memory-disk-and-network-baseline.md`
- `02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `03-process-tree-signals-and-graceful-job-cleanup.md`
- `04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`
- `05-trace-owned-process-and-correlate-log-events.md`
- `06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md`
- `07-troubleshoot-failed-service-and-port-conflict.md`
- `08-build-incident-timeline-and-validate-remediation.md`

Activities in `Projects/`:

- `01-linux-system-health-and-resource-monitoring-toolkit.md`
- `02-ml-training-job-resource-bottleneck-investigation.md`
- `03-ai-inference-host-incident-response-and-performance-report.md`

#### `06-Integrated-Capstone-and-Linux-Readiness/`

**`SC01-Integrated-Capstone-Projects-and-Evidence/`**

- `01-end-to-end-linux-data-to-ai-workload-operations.md`
- `02-multi-host-troubleshooting-and-recovery-simulation.md`
- `07-capstone-acceptance-rubric.md`
- `08-portfolio-evidence-and-runbook-template.md`

**`SC02-Practical-Examinations-and-Incident-Assessment/`**

- `03-command-line-practical-examination.md`
- `04-bash-scripting-practical-examination.md`
- `05-incident-diagnosis-and-evidence-review.md`

**`SC03-Engineering-Readiness-and-Stage-Transition/`**

- `06-engineering-role-readiness-checklist.md`
- `09-next-stage-transition-and-revision-plan.md`

## 8. Personal schedule and study budget

A calendar is a planning tool, not a pass criterion. Set a realistic weekly budget and revise it after your first two study blocks.

The following is an optional planning example for a learner with approximately 10 active study hours each week. Estimates include reading, practice, projects and assessment, but exclude major setup delays and additional remediation. The overview estimate is inherited from the roadmap; the remaining ranges are planning suggestions, not curriculum-mandated durations.

| Learning block | Estimated active hours | Approximate weeks at 10 hours/week* |
|---|---:|---:|
| 00 — Orientation | 6–10 | 0.6–1 |
| 01 — Command line and Bash | 40–60 | 4–6 |
| 02 — System administration | 45–70 | 4.5–7 |
| 03 — Text and data | 35–55 | 3.5–5.5 |
| 04 — Networking and remote work | 35–55 | 3.5–5.5 |
| 05 — Monitoring and troubleshooting | 40–65 | 4–6.5 |
| 06 — Integrated capstone | 25–45 | 2.5–4.5 |
| **Total** | **226–360** | **22.6–36** |

*Arithmetic conversion: divide active hours by 10. These figures are not deadlines or promises of mastery. Allow a separate contingency for failed labs, setup, competing obligations and review.

### 8.1 A sample weekly routine

| Day | Activity | Time |
|---|---|---:|
| Monday | Recall prerequisites and study concepts | 90 min |
| Tuesday | Worked examples and command cards | 90 min |
| Wednesday | Guided practice | 120 min |
| Thursday | Independent variation and error analysis | 90 min |
| Friday | Retrieval practice and notes | 60 min |
| Saturday | Project or lab milestone and evidence | 120 min |
| Sunday | Review gaps and plan next week | 30 min |
| **Total** | | **600 min (10 hours)** |

Adjust the mix: early lessons may require more conceptual work, whereas later labs and projects require longer practical sessions. Do not spend all your time reading or all your time typing commands.

### 8.2 Fill in your own learning plan

| Date | Exact file path | Learning objective | Practical task / permitted environment | Evidence to retain | Planned review | Blocker |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

Personal study budget: ___ hours/week. Paid infrastructure budget: zero by default; any exception must be explicitly approved before resource creation. Record the actual time used, not only the intended time.

For each week, select a small number of observable outcomes rather than a fixed number of files to finish. For example, “independently explain and verify relative paths in two approved directories” is a stronger objective than “read three lessons.”

## 9. Revision and retention

Use retrieval practice: close the notes, explain the concept, predict behavior and then check your answer. Use spaced review instead of attempting to memorize everything in one sitting. Combine worked examples with independent variants; gradually reduce the amount of guidance.

A suggested review cadence is immediately after study, the next day, after one week and after approximately one month. Adjust according to performance; these intervals are not a required scientific optimum.

At each review:

- Recall the purpose and safety constraints before syntax.
- Reconstruct a command or identify the correct manual without copying.
- Predict the outcome of a new scenario, including a failure case.
- Compare against evidence or documented behavior.
- If recall fails, revisit the specific concept, practise it and schedule reassessment.

Keep an error notebook with the original hypothesis, evidence, corrected mental model and a new independent check. Maintain short command cards and use the existing module cheat sheets; avoid a separate competing curriculum.

## 10. Lab safety, resources and cost

The detailed setup and execution rules belong to the lab setup guide and safety policy. The following constraints apply to planning every session.

| Environment | Appropriate learning use | Boundary |
|---|---|---|
| Supported Ubuntu LTS VM | Broad Linux practice; disposable guest for approved administration and recovery | Confirm host capacity, isolated virtual disk, approved networking and recovery method. Do not expose host shares unnecessarily. |
| Ubuntu on WSL 2 | Command-line, Bash and text/data tasks on supported Windows | Host integration can expose Windows files; use the approved Linux filesystem workspace. Check systemd and other capabilities before relevant tasks. |
| Authorized native Linux | Read-only observations and bounded user-owned work | No experiments on real storage, boot, shared services or production configuration. |
| Simulation / recorded metrics | Preparation or hardware-dependent exercises where permitted | Label as simulated. Cannot replace required live evidence unless the applicable assessment explicitly allows it. |

A supported Ubuntu LTS with Bash and GNU tools is the roadmap's recommended default, not the only valid distribution. A container is not automatically an adequate substitute for a full guest OS; kernel, boot, storage and service capabilities can differ. Confirm actual suitability rather than relying on the environment's name.

Plan safe practice before installing tools:

1. Identify the target, owner, authority, current user, data classification and exact approved workspace.
2. Check the relevant command documentation and classify its potential side effects. Never assume a dry-run feature exists.
3. For a state-changing operation, confirm scope, reversibility and recovery. Use the disposable VM when the applicable lab requires it.
4. Use synthetic data and bounded workloads. Set time, memory, CPU, disk and network limits appropriate to the host. Avoid running several heavy experiments concurrently.
5. For remote/network tasks, use only approved local or explicitly authorized targets. Do not scan unknown hosts, capture unrelated traffic or expose credentials.
6. Verify the intended result and cleanup. Stop if the target, permissions, capacity or recovery state becomes uncertain.

No GPU or paid cloud account is necessary for orientation. Later accelerator-specific work may use recorded metrics where permitted. Do not purchase hardware just to satisfy an awareness topic. Check whether an existing environment can satisfy the actual acceptance criteria first. If paid services are needed later, identify maximum exposure and teardown procedures, obtain approval, and reconcile final usage; do not assume that a budget alert prevents further charges.

Trade-offs: a VM provides a more complete guest operating environment at the cost of host resources; WSL 2 is convenient for supported workflows but shares host integration boundaries; simulations save resources but do not demonstrate live operational skill. Choose based on the required evidence, not convenience alone.

## 11. Tracking, assessment and progression

Use the [progress tracker and mastery gates](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) as the central record once available. The following template is for planning and does not replace that file.

| Exact path / activity | Objective | Evidence class | Evidence location | Status | Gap and remediation | Next review |
|---|---|---|---|---|---|---|
| | | | | Not started | | |

Use separate statuses for not started, in progress, theory verified, guided practice completed, independent practice demonstrated, assessment pending/passed, needs remediation/reassessment, blocked and mastery demonstrated. The status must reflect the strongest relevant evidence, not simply the last activity attempted. Use the authoritative tracker terminology once established.

Evidence classes:

- **Observed live:** an actual run in an admitted environment, with its context recorded.
- **Independent live:** the learner performs the task independently under its assessment rules.
- **Simulated:** an intentionally modeled or recorded scenario; not an actual live run by the learner.
- **Expected / illustrative:** predicted output or teaching example.
- **Pending:** not yet demonstrated.

A planning document can be verified through review of its written output. Practical competence requires suitable practical evidence. Keep actual inputs, relevant version and environment information, expected and observed outcomes, exit status where relevant, negative cases and cleanup verification. Redact personal usernames, host identifiers, paths and secrets in public material. Preserve private evidence securely when necessary.

### 11.1 Orientation gates

Use the roadmap's proposed G1–G8 orientation gates:

| Gate | Evidence required |
|---|---|
| G1 — Scope | Locate all nine overview entries and explain the module boundary. |
| G2 — Prerequisites | Explain critical Stage 0 concepts and resolve blocking gaps. |
| G3 — Safety (veto) | Correct safety decisions; no unsafe execution or secret disclosure. |
| G4 — Lab (live veto) | Authorized target, normal user, approved workspace, recovery boundary and actual identification record. |
| G5 — References | Independently locate builtin and external command documentation; record version/context and one resolved or flagged discrepancy. |
| G6 — Tooling | Seven representative inventory rows; no unapproved installs. |
| G7 — Plan and tracking | Written plan, role map, evidence status and remediation plan. |
| G8 — Review | Teach-back and independent practical replay in the admitted lab; no unresolved live blockers. |

If the live environment is unavailable, G4 and the live part of G8 remain blocked; theoretical study may continue. Safety failures cannot be offset by high scores elsewhere. Do not declare live progression readiness before the applicable gates are met.

### 11.2 Module mastery and remediation

Before advancing from Modules 01–05, consult `mastery-assessment.md` and the project's `project-acceptance-criteria.md`. The actual file-specific requirements take precedence over the planning examples below.

A proposed common gate requires:

| Dimension | Observable check |
|---|---|
| Knowledge | Explain relevant mechanisms and limitations without copying. |
| Practical ability | Complete representative tasks independently, with authorized documentation if allowed. |
| Correctness | Verify expected results with suitable independent checks. |
| Failure handling | Recognize a relevant negative case and recover or stop safely. |
| Evidence | Retain reproducible, accurately classified and redacted records. |
| Safety | No unresolved critical safety or authorization violation. |

Do not invent a numerical pass score. If a criterion is unmet, mark the specific competency, identify its prerequisite, revise the relevant lesson, perform a fresh variant and reassess. Record remaining gaps. If a missing capability blocks a dependent task, defer that task rather than silently omitting it.

## 12. Integrated capstone and final Stage 1 completion

The integrated capstone is not an extra unrelated project; it combines what you have learned in Modules 01–05.

1. Read the Module 06 README and `07-capstone-acceptance-rubric.md` in SC01 before beginning.
2. Identify the required upstream artifacts (workspace/bootstrap, scripts, safe data handling, service/remote diagnostics and resource baselines). Reuse proven components and record their versions and limitations.
3. Plan the two declared capstone activities: `01-end-to-end-linux-data-to-ai-workload-operations.md` and `02-multi-host-troubleshooting-and-recovery-simulation.md`. Use an admitted environment or the simulation route defined by the activity; do not invent a live multi-host deployment.
4. Define the expected outcomes, authorized targets, input data, resource budget, failure cases and recovery before implementation.
5. Complete the activities and retain the runbook, relevant outputs, acceptance checks and evidence using `08-portfolio-evidence-and-runbook-template.md`.
6. Take the declared command-line and Bash practical examinations and incident diagnosis assessment in SC02 according to their permitted-help and evidence rules.
7. Complete the role readiness and next-stage transition files in SC03. Address gaps and reassess failed competencies.

Stage completion requires the applicable module gates, capstone rubric, practical exams, incident assessment, safety and evidence requirements and a documented transition decision. If an assessment file has not yet been authored, that requirement remains pending until its actual criteria can be applied. A completed checklist without supporting evidence is not a stage pass.

Example integrated scenario: prepare a synthetic dataset in an authorized workspace, validate its content and manifest, run an approved local workload, inspect logs and resource use, investigate a controlled failure, verify recovery and document the outcome. This is a planning illustration; the actual capstone specifications determine the required implementation.

## 13. Common learning mistakes

| Mistake | Correction |
|---|---|
| Memorizing flags without understanding targets | Explain the problem, inputs, state and intended outcome; consult the matching manual. |
| Running a command copied from the internet or an AI assistant | Inspect syntax, implementation, target and authorization before execution. |
| Treating every failure as a reason to use sudo | Diagnose identity, permissions, path and tool availability; respect the authority boundary. |
| Reading all lessons before practising | Pair manageable theory blocks with admitted practical work. |
| Repeating only the guided example | Solve a different problem and verify its result independently. |
| Installing every tool in advance | Inventory first; install only an approved dependency that is needed. |
| Ignoring failure cases | Include a bounded negative case and recovery or safe stop. |
| Mistaking expected output for live evidence | Label the evidence according to how it was obtained. |
| Measuring progress by hours or file count alone | Track observable competency, assessments and blockers. |
| Trying to complete advanced AI infrastructure projects early | Build the Linux foundation; defer specialist implementation to its owning roadmap. |

## 14. Handoff to subsequent engineering disciplines

After Stage 1, transition to `02-Python Programming & DSA/`, starting with its `01-Programming & Computational Thinking/` stage according to that roadmap's prerequisites. Use your Linux workspace, file/data literacy, command help, process and error-handling knowledge to run and troubleshoot programs.

Later roadmaps build on different parts of this foundation:

| Downstream discipline | Reuse from Linux Fundamentals |
|---|---|
| `03-Data Engineering & Architecture/` | File and data processing, reproducible pipelines, server access and resource observations. |
| `04-DevOps/` | Shell automation, service lifecycle, networking, permissions, recovery and monitoring. |
| `05-Machine Learning Foundation/` and `06-Machine Learning Specialization/` | Dataset integrity, runtime environments, training/inference logs and resource diagnosis. |
| `07-Backend & Distributed Systems/` and `08-Full Stack AI Engineering/` | Processes, service/API connectivity, logs, configuration and development environments. |
| `09-Cloud AI Services for Enterprise/` | Environment boundaries, permissions, networking, compute cost and evidence discipline. |
| `10-Solution Engineering and Customer Delivery/`, `11-AI Product & Business Strategy/`, `12-Shipped Projects Portfolio/` and `13-Agentic Workflow Integration Supplement/` | Operational feasibility, safety, reproducibility, deployment evidence and limitations as applicable. |

The [role-wise Linux skill map](../SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) provides deeper role-specific priorities. Do not skip the common core because a role emphasizes certain modules.

## 15. Learning-plan acceptance checklist

Before using this plan to advance:

- [ ] I can explain the purpose and limits of Stage 1.
- [ ] I have located the seven modules and all nine overview files.
- [ ] I have recorded my prerequisite diagnostic and remediation needs.
- [ ] I understand that live practice requires safety and lab admission.
- [ ] I have a weekly study and revision plan for the next module.
- [ ] I have defined measurable learning outcomes, independent exercises and evidence.
- [ ] I have recorded resource and spending boundaries.
- [ ] I know how to interpret module gates, the capstone and the final examinations.
- [ ] I understand that reading or planning does not demonstrate practical mastery.

Revisit the plan whenever a prerequisite gap, environment limitation or new evidence changes the next safe learning activity. Keep the original curriculum structure unchanged.

**Next learning activity:** follow the recommended overview study order in Section 5. Begin `01-Linux-Fundamentals-and-Command-Line/` live practice only after the applicable orientation and admission gates have passed.
