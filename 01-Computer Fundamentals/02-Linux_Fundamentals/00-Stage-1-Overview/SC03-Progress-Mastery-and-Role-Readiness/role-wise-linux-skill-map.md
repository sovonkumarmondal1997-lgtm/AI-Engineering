# Role-wise Linux skill map

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC03-Progress-Mastery-and-Role-Readiness/`  
**File:** `role-wise-linux-skill-map.md`  
**Version:** 1.0

## 1. Purpose and learning outcomes

This file connects the Linux Fundamentals stage to the engineering disciplines you will study later. It is a navigation and competency-planning reference, not a substitute for the operational lessons, an employment standard, a list of mandatory new tools, or a claim that a Linux learner is an experienced engineer. Linux is a common environment for engineering workloads, not the only possible operating system for every job. Many organizations use managed services, Windows, macOS or other Unix-like systems; responsibilities vary by team and deployment model.

Use this file to answer five questions: What does this role operate? Which Linux skills support that work? Which original lessons and projects teach those skills? What evidence would demonstrate the capability? Which deeper capabilities belong to a later discipline?

After studying this file you should be able to explain the common Linux foundation, compare the 14 engineering disciplines, select role-specific revision priorities, trace a realistic task to the original module and topic, design an evidence record, explain security/reliability/performance trade-offs, and identify what you are not yet ready to do. You will need to revisit the map after Module 06 and when beginning a subsequent engineering discipline. The map is not a separate professional certification or an additional set of required projects.

### 1.1 Prerequisites and study method

You should know the difference between a computer, OS, program, process, terminal, shell, filesystem and network service from Stage 0. Use the transition diagnostic to remediate gaps. No specialist AI, programming, Kubernetes, cloud or GPU knowledge is assumed. Read the role descriptions conceptually now; return to their practical evidence examples after completing the corresponding modules. Do not perform a command just because it appears in a role map.

Navigation: [Learning plan](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md) · [Lab admission](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) · [Stage 0 transition](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md) · [Command matrix](../SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) · [Documentation register](../SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) · [Safety policy](../SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) · [Progress tracker](progress-tracker-and-mastery-gates.md) · [Module README](../README.md). Some destination files in the original tree are planned learning materials; a valid path does not establish that its content is available. Use verified local documentation and resolve uncertainties before executing any operation.

## 2. Readiness levels — what the words mean

| Level | Meaning | Representative evidence | What it does not establish |
|---|---|---|---|
| Foundational Linux knowledge | Explain the OS, shell, files, users, processes, data and networking concepts | Independent explanation with fresh examples and correct safety decisions | Ability to operate a real system |
| Practical Linux proficiency | Complete bounded tasks independently in an admitted environment and verify output/state | Reproducible work with expected and failure cases, redacted actual evidence and cleanup | Permission to administer shared or production systems |
| Role-specific Linux competency | Apply the common core to tasks relevant to a particular engineering discipline | Accepted role-relevant artifacts, fresh task variants and reasoning about constraints | Full competency in the entire engineering discipline |
| Advanced Linux engineering expertise | Design, diagnose and optimize complex operating environments and workloads | Later curriculum projects and independently evaluated complex cases | Automatic authority or expertise in every Linux subsystem |
| Production-level professional experience | Operate within real organizational ownership, access controls, SLOs, incident response and change management | Authorized, sustained delivery and operational outcomes under actual team requirements | Something that can be claimed merely by completing a course |

Within each role, **foundational** means entry concepts and shared Stage 1 skills; **intermediate/applied** means a bounded integration of Stage 1 skills after prerequisites; **advanced/later** means further study beyond this stage. The levels are qualitative and not a scoring ladder. The actual owning lesson, lab, project and assessment criteria take precedence. All roles complete the common Stage 1 core and integrated assessment; role emphasis means additional revision and practice, never a waiver. Production-level work requires separate access, approval, experience and review.

## 3. Shared Linux foundation and module ownership

The following module sequence is common to all 14 roles. Topics are identified as `module.lesson`, for example `05.42` means lesson 42 within Module 05, not a lesson number in Module 01. The original lesson numbering and subcategories remain unchanged. Role references are selected navigational pointers, not an exhaustive list of what a role must learn.

| Module | Core capability | Common independent evidence |
|---|---|---|

| [00-Stage-1-Overview](../README.md) | Stage 0 bridge, safe execution, documentation, planning and admission | P1–P12 diagnostic, A1–A11 admission and G1–G8 gates with role map and replay |
| [01-Linux-Fundamentals-and-Command-Line](../../01-Linux-Fundamentals-and-Command-Line/README.md) | Shell, paths, command identity, quoting, streams, exit status, jobs and Bash | Independent synthetic workspace/script task with correct negative-case handling and cleanup |
| [02-Linux-Filesystem-and-System-Administration](../../02-Linux-Filesystem-and-System-Administration/README.md) | Filesystem, permissions, packages, services, logs, storage and recovery | Authorized permission/service inspection and sandbox backup/restore with actual acceptance evidence |
| [03-Linux-Text-and-Data-Processing](../../03-Linux-Text-and-Data-Processing/README.md) | Text and structured data, validation, streaming and safe publication | Fresh synthetic data transform with count/content reconciliation and failed-pipeline decision |
| [04-Linux-Networking-and-Remote-Server-Management](../../04-Linux-Networking-and-Remote-Server-Management/README.md) | Networking layers, endpoint health, authorized SSH and transfers | Allowed endpoint diagnosis and transfer verification; approved recovery or simulation as required |
| [05-Linux-Performance-Monitoring-and-Troubleshooting](../../05-Linux-Performance-Monitoring-and-Troubleshooting/README.md) | CPU, RAM, disk, network, GPU awareness and incident diagnosis | Timed baseline, bounded test, competing hypotheses, safe remediation and verified outcome |
| [06-Integrated-Capstone-and-Linux-Readiness](../../06-Integrated-Capstone-and-Linux-Readiness/README.md) | Integrated operations, examinations, role readiness and transition | Both declared capstone activities, examinations, incident review and evidence packet under original rubric |

### 3.1 Reusable reasoning model

```text
User-visible engineering objective
        |
Application / script / model-serving process
        |  logs, exit codes, request or job identifiers
Runtime and dependencies / execution identity
        |  permissions, command resolution, environment
OS resources: CPU / RAM / storage / network / devices
        |  sampled counters, filesystem state, sockets
Host / guest / isolation and authorization boundary
        |  allowed target, budget, recovery plan
Independent outcome verification and evidence
```

This is a conceptual diagnostic map, not a literal execution stack for every workload. For example, an API client can run locally while its model is hosted by a provider; client latency cannot reveal provider GPU utilization. A kernel metric describes a specific host or isolation context, not the whole service. Start from the observed symptom, identify the relevant layer, predict a bounded check, consult documentation, inspect the result and compare against an independent acceptance criterion. If the observation is insufficient, record uncertainty rather than expanding privileges or guessing a root cause.

### 3.2 Safety and evidence contract (all roles)

Use the A–D classification and ten-step preflight from the safety policy. A = authorized observation; B = bounded state change in an admitted workspace; C = privileged/system-wide or service/remote changes requiring separate admission; D = high-impact/untrusted operations prohibited in overview practice. The complete invocation and target determine risk. Even read-only checks can disclose information, trigger network traffic or consume resources. All tool names in this file are reference vocabulary, not executable instructions or installation requirements. Check exact implementation, release, permission, compatible environment and expected behavior using Files 04 and 05; unresolved provider/documentation issues must be settled before use. Do not use `sudo` as a generic troubleshooting method.

Never inspect unrelated processes, customer datasets, private service logs or endpoints without authorization. Keep synthetic inputs replaceable, use bounded workload/time/storage budgets, protect credentials and confirm recovery. WSL 2 can support many shell activities; an independently admitted disposable VM is preferred for privileged administration/recovery, and specialized hardware/network tasks need additional authorization. An absent GPU or optional utility is not a reason to purchase hardware, install software without approval, or claim an activity was completed. Use a recorded alternative only where the actual owning activity permits it, labeling the evidence precisely. No paid cloud or model API is required by this overview.

### 3.3 Technical vocabulary for this map

These short definitions are enough for orientation. The detailed implementations belong to the original lessons or later disciplines.

| Term | Beginner-level meaning |
|---|---|
| Runtime / dependency | The environment that executes a program / a component it needs to work. |
| CI/CD | Continuous integration and continuous delivery or deployment: automate verification of changes and preparation or release of software. |
| Service / endpoint | A running capability offered to clients / the address and interface through which a client accesses it. |
| API | Application programming interface: the contract for requesting a capability and receiving a result. |
| DNS, TCP, TLS, HTTP | Name resolution; reliable byte-stream transport; encrypted/authenticated connection protection when configured and verified correctly; application-level request/response semantics. These are distinct layers; some HTTP versions use other transports. |
| Dataset / schema / manifest | A collection of data / its expected structure / a record of included files, counts, versions or hashes. |
| ETL / idempotency | Extract, transform, load / repeating an operation without unintended additional effects. |
| JSON / JSONL / CSV | Structured JSON values / one JSON value per line / comma-separated values with quoting and dialect rules. |
| Artifact / checksum | A produced file or versioned output / a computed value used to check content against a trusted reference. |
| Telemetry / trace | Operational observations such as metrics and logs / linked observations describing the path of an operation. |
| SLI / SLO / SLA | Measured service indicator / target for that indicator / agreement defining service commitments. A lab baseline does not establish an SLA. |
| Cgroup / namespace | Linux resource-control grouping / mechanism that gives processes an isolated view of particular system resources. Neither is a complete security policy on its own. |
| NUMA | Non-uniform memory access: memory access characteristics can depend on where CPUs and memory are located. |
| ML / deep learning / LLM | Machine learning: models fitted from data; deep learning: ML using multi-layer neural networks; large language model: a model for language and related token sequences. |
| Model serving / inference | Making a trained model available for requests / using the model to produce predictions or generated outputs. |
| Accelerator / CUDA / ROCm | Hardware for specialized computation / NVIDIA's compute software platform / AMD's compute software ecosystem. Compatibility depends on the hardware and runtime. |
| RAG / embedding / KV-cache | Retrieval-augmented generation: provide retrieved context to a generator / a numeric representation of an input / retained attention key-value data used by many autoregressive model-serving systems. These are later AI topics. |
| Agent / bounded autonomy | An application that can choose and request actions through tools / limiting those actions by policy, authority, scope and budget. |
| PoC / FinOps | Proof of concept: a scoped feasibility demonstration / collaborative management of technology cost and value. |

### 3.4 Tool-purpose quick map (representative, not an execution guide)

These groups explain the tool names used in the role profiles; File 04 owns detailed installation, implementation and availability, File 05 owns reference navigation, and the operational modules 01–06 own detailed procedures. Consult their exact scope and use the safety policy. The observation-oriented purpose below does not classify every possible invocation as read-only.

| Tool or tool group | What it helps you understand or do | Interpretation or safety boundary |
|---|---|---|
| `pwd`, `ls`, `stat`, `realpath` | Current directory, directory entries, file metadata, resolved path | A path string or single metadata check is not authorization; confirm target and mount boundary. |
| `type`, `command -v`, `bash`, `printf`, `time` | Shell resolution, interpreter execution, formatted output, execution timing | Check actual provider and invocation; shell timing and external timing utilities may differ. |
| `id`, `getent`, `getfacl` | Identity/groups, configured name-service records, access-control entries | Read only authorized records; ACL display alone does not settle every access-control layer. |
| `find`, `grep`, `wc` | Select paths, search text, count newlines/words/bytes | Limit scope; newline counts are not always record counts; find actions may mutate. |
| `sort`, `uniq`, `awk`, `jq` | Sort, collapse/count adjacent duplicates, record-oriented text processing, JSON transformation | Know input format and sort keys; use a proper CSV parser for quoted fields; bound output and temporary storage. |
| `sha256sum`, `rsync` | Calculate/check SHA-256 digest, copy/synchronize local or remote files | Verify trusted expected hash and destination; synchronization can overwrite or remove data depending on options. |
| `df`, `du`, `lsblk`, `findmnt` | Filesystem capacity, file-tree space usage, block devices and mount relationships | Different scopes and units; never assume device names identify safe targets for writes. |
| `lsns`, `lscpu`, `lspci`, `uname` | Namespace inventory, CPU topology, PCI device inventory, kernel/system details | Visible host/device inventory does not guarantee workload access or runtime compatibility. |
| `ps`, `top`, `uptime`, `free`, `vmstat`, `pidstat`, `iostat` | Process snapshots/live samples, load averages, memory estimates, scheduling/paging and I/O statistics | Use bounded sampling with timestamps, units and context; no single value proves a bottleneck. |
| `systemctl`, `journalctl`, `crontab` | Service manager inspection/control, journal query, scheduled job management | Need actual applicable service/runtime and permission; modifying service or jobs needs separate admission. |
| `ss`, `lsof`, `ip` | Socket states, open files/connections, network interface/routing observations | Limit to admitted scope; `ip` has mutating subcommands, and other users' details may be restricted. |
| `curl`, `getent` | Request/transfer a resource, consult configured name services | Network and data handling need authorization; inspect documented timing/status semantics; never disable TLS verification to mask failure. |
| `tmux` | Manage terminal sessions that can outlast a client disconnect | Does not guarantee job completion, persistence across reboot or permission to operate on a remote host. |
| `perf` | Collect supported kernel/hardware performance-counter data | Kernel/CPU support, privileges, measurement overhead and workload budget matter. |
| `nvidia-smi`, `amd-smi`, `rocm-smi` | Vendor-specific GPU/device observations and management functions | Hardware, drivers, tool/version and metric support vary; only authorized read-oriented queries in the appropriate lab. |

## 4. Role-to-skill priority matrix

The matrix is a proposed study-priority map based on typical tasks, not measured job-market demand or a mandatory hiring standard. **E** = emphasize with extra review when the role benefits; **C** = complete common core. Modules 00 and 06 are common mandatory progression points for all roles. The applied role descriptions below identify additional subtopic priorities even within common modules; every required topic and practical assessment remains applicable.

| Engineering discipline | 00 | 01 Shell | 02 Admin | 03 Data | 04 Network | 05 Performance | 06 | Primary emphasis |
|---|---|---|---|---|---|---|---|---|

| Software Engineering | C | E | E | C | E | E | C | 01, 02, 04, 05 |
| Data Engineering | C | E | E | E | E | E | C | 01, 02, 03, 04, 05 |
| DevOps Engineering | C | E | E | C | E | E | C | 01, 02, 04, 05 |
| Site Reliability Engineering | C | E | E | C | E | E | C | 01, 02, 04, 05 |
| Platform Engineering | C | E | E | C | E | E | C | 01, 02, 04, 05 |
| Machine Learning Engineering | C | E | C | E | E | E | C | 01, 03, 04, 05 |
| Deep Learning Engineering | C | E | C | E | E | E | C | 01, 03, 04, 05 |
| MLOps and ML Platform Engineering | C | E | E | E | E | E | C | 01, 02, 03, 04, 05 |
| Generative AI and LLM Engineering | C | E | C | E | E | E | C | 01, 03, 04, 05 |
| AI Agent and Agentic AI Engineering | C | E | C | E | E | E | C | 01, 03, 04, 05 |
| AI Infrastructure Engineering | C | E | E | C | E | E | C | 01, 02, 04, 05 |
| Backend Engineering and Distributed Systems | C | E | E | C | E | E | C | 01, 02, 04, 05 |
| Full-Stack AI Engineering | C | E | E | E | E | E | C | 01, 02, 03, 04, 05 |
| AI Solution Engineering and Architecture | C | E | E | E | E | E | C | 01, 02, 03, 04, 05 |

A role can use every skill cluster even when it is not marked E. The distinction is how often you might revisit an operational problem, not a claim that a role never uses another module. For instance, ML engineers need permissions even when the map emphasizes data and performance; SREs need text processing to interpret logs. No role-specific priority changes the original stage order.

## 5. Role-specific competency profiles

Read the profiles in the original requested discipline order. Each includes representative Stage 1 lesson pointers and existing projects. Project names are original; the suggested evidence below is a planning interpretation, not the actual unseen acceptance rubric. A practical task described here should be fulfilled by a corresponding owning lab or an approved independent variant, not by creating a new required curriculum file. Role-specific evidence is collected only after the applicable prerequisites, permissions and assessment rules are satisfied.

### 5.1 Software Engineering

**Role of Linux and why it matters.** Developers use Linux to build, run, test and debug applications in reproducible environments. A program can fail before its own logic runs because the shell selected a different executable, a dependency is missing, or a file is inaccessible. Understanding the OS boundary makes troubleshooting more precise and reduces machine-specific fixes.

**Foundational competency.** Navigate a repository, use command help, distinguish paths and shell variables, interpret exit codes, inspect file ownership and identify the running environment. Understand why a Python virtual environment isolates Python packages but is not an OS security boundary.

**Intermediate/applied competency within Stage 1.** Use a reproducible workspace and bounded Bash job runner; separate standard output and errors; inspect source and logs, service status and occupied ports; identify dependency or configuration drift. Reproduce a failure with fresh inputs before modifying code.

**Representative Linux tools and operational capabilities.** `pwd`, `ls`, `type`, `command -v`, `bash`, `printf`, `grep`, `stat`, `ps`, `ss`, `time`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.04 — command syntax options arguments and exit status](../../01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md)
- [01.13 — which type command whereis and path](../../01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)
- [01.15 — single double quotes escaping and whitespace](../../01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md)
- [01.20 — shell variables export env printenv and unset](../../01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)
- [01.38 — bash set options pipefail and error handling](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)
- [02.06 — ownership chown chgrp and permissions chmod](../../02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md)
- [04.08 — ss listening sockets connections and port inspection](../../04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md)
- [05.39 — permission denied path not found and executable errors](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md)

**Representative engineering scenario (illustrative, not an observed incident).** A test runner works in one terminal but fails in another. Compare working directory, command resolution, installed version and the specific environment variable names without dumping secret values. If a different executable is selected, explain the discrepancy and validate the intended runner using the documented project environment.

**Evidence of foundational role competency (proposed).** In the admitted lab, reproduce a small script with spaces in an input filename, preserve the input, capture expected and negative exit statuses, explain which executable ran, and record an independent repeat. Link the workspace bootstrap or job runner acceptance evidence. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [01-reproducible-engineering-workspace-bootstrap.md](../../01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md), [03-reliable-command-line-job-runner-with-logs-and-exit-codes.md](../../01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md).

**Security, reliability, performance and operational trade-offs.** Avoid running tests with elevated privileges to mask missing permissions. Global package changes can break another project; shell tracing can disclose credentials. Reproducibility costs some setup time but reduces recurring diagnosis time.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: Python packaging and test automation, CI workflows, container build and release engineering, application profiling and secure dependency lifecycle. A developer need not administer production hosts to prove software engineering competency.

Related later curriculum disciplines: `02-Python Programming & DSA/`; `04-DevOps/`; `07-Backend & Distributed Systems/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.2 Data Engineering

**Role of Linux and why it matters.** Data engineers move, validate, transform and publish data reliably. Linux streams, file formats, permissions and storage limits affect whether an ingestion or transformation job is complete and repeatable. Workflow systems later organize dependent tasks; they do not remove the need to understand the underlying data and process failures.

**Foundational competency.** Read paths and file metadata, inspect small synthetic inputs, distinguish rows from bytes, check encoding and delimiters, verify counts and trusted reference checksums. Understand sorted-input requirements and the difference between text splitting and proper CSV parsing.

**Intermediate/applied competency within Stage 1.** Combine streaming tools for bounded transformation, validate schema and malformed inputs, stage output before publication, use approved transfer tools and diagnose disk space, inode pressure and I/O bottlenecks. Understand retries and idempotency: reruns must not silently duplicate published results.

**Representative Linux tools and operational capabilities.** `wc`, `grep`, `sort`, `uniq`, `awk`, `jq`, `sha256sum`, `df`, `du`, `rsync`, `iostat`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [03.02 — wc line word byte counts and data volume](../../03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md)
- [03.26 — csv tsv delimiters headers and quoted field pitfalls](../../03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md)
- [03.27 — csvkit or miller for structured csv processing](../../03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md)
- [03.30 — jq grouping aggregation and jsonl processing](../../03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md)
- [03.34 — data validation empty files missing values and schema awareness](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md)
- [03.36 — pipeline failures sigpipe pipefail and partial output](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md)
- [03.37 — safe output staging atomic rename and idempotency](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md)
- [03.39 — reproducible data manifests counts checksums and provenance](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md)
- [02.13 — df du filesystem capacity and inode usage](../../02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)
- [04.23 — rsync over ssh incremental transfer and resume](../../04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md)
- [05.15 — iostat device latency utilization and throughput](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)

**Representative engineering scenario (illustrative, not an observed incident).** A synthetic transaction pipeline produces fewer rows than expected while the final command succeeds. Compare source counts, validation rejects and output counts; examine pipeline stages and the documented exit behavior. Decide whether publication must be blocked; reconcile accepted plus rejected records rather than trusting a success flag.

**Evidence of foundational role competency (proposed).** Use a fresh synthetic input containing a quoted delimiter and a malformed record. Record parser choice, count reconciliation, output integrity, failed-run behavior and repeatability. Preserve the source and demonstrate no publication of invalid output. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [01-linux-etl-pipeline-for-synthetic-transaction-data.md](../../03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md), [02-ml-dataset-profiling-and-integrity-manifest.md](../../03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md), [03-verified-dataset-backup-and-disaster-recovery-drill.md](../../02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md).

**Security, reliability, performance and operational trade-offs.** Avoid naive delimiter splitting for quoted CSV, unbounded sorting on a full disk, bulk destructive changes and real customer data in logs. Streaming may reduce memory but can require staging or temporary disk; measure both.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: SQL, batch and stream processing, Airflow or other orchestration, distributed storage, data lineage, data contracts and recovery at scale. Production data access, retention and pipeline SLA ownership require separate authorization.

Related later curriculum disciplines: `03-Data Engineering & Architecture/`; `02-Python Programming & DSA/`; `04-DevOps/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.3 DevOps Engineering

**Role of Linux and why it matters.** DevOps engineering connects development and operations through repeatable delivery, configuration, verification and recovery. Linux is a common execution substrate for build runners and service hosts; a workflow runs in a particular environment with real filesystem, process and network constraints.

**Foundational competency.** Read Bash scripts and documented options, identify runner identity, environment and versions, interpret status, know service versus process, inspect authorized logs and verify artifacts.

**Intermediate/applied competency within Stage 1.** Write small reliable scripts, capture logs, inspect approved service units and timers, verify packages and release files, diagnose connectivity and plan reversible configuration changes. Validate a change in a disposable VM before wider rollout.

**Representative Linux tools and operational capabilities.** `bash`, `type`, `sha256sum`, `systemctl`, `journalctl`, `crontab`, `curl`, `ss`, `df`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.30 — bash scripts shebang execution and arguments](../../01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md)
- [01.38 — bash set options pipefail and error handling](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)
- [01.39 — bash trap cleanup and temporary files](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md)
- [01.40 — bash debugging bash n bash x and shellcheck](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md)
- [02.24 — apt apt cache dpkg and debian package management](../../02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md)
- [02.26 — package repositories signatures updates and pinning](../../02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md)
- [02.27 — systemd service units and systemctl status start stop](../../02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md)
- [02.29 — journalctl filtering boot unit time and priority](../../02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)
- [02.40 — os patching service restart and rollback planning](../../02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md)
- [04.34 — api endpoint health checks with curl and jq](../../04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)
- [05.46 — safe remediation rollback verification and postmortems](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md)

**Representative engineering scenario (illustrative, not an observed incident).** A release job completes but the demo service is unhealthy. Separate the job exit status from actual service and endpoint state. Check the documented unit status and redacted logs, compare the intended artifact and test a known-good rollback only under the approved VM exercise.

**Evidence of foundational role competency (proposed).** Provide a reliable command-line job runner with a controlled failure, log and exit-code checks, then an admitted local service runbook with pre/post state and a verified recovery step. Reuse actual project rubrics. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [03-reliable-command-line-job-runner-with-logs-and-exit-codes.md](../../01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md), [02-local-service-operations-and-log-retention-runbook.md](../../02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md), [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

**Security, reliability, performance and operational trade-offs.** Restrict runner tokens and service accounts; do not echo secrets, expose broad host mounts or rerun an unknown destructive deploy. Faster automation increases potential blast radius; use reviewed targets and explicit stop conditions.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: CI/CD design, infrastructure as code, configuration management, containers, Kubernetes, signed artifacts, progressive delivery and rollback orchestration. Stage 1 teaches the substrate, not these platforms or production release authority.

Related later curriculum disciplines: `04-DevOps/`; `07-Backend & Distributed Systems/`; `09-Cloud AI Services for Enterprise/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.4 Site Reliability Engineering

**Role of Linux and why it matters.** SRE applies engineering to service reliability, including measuring user-visible behavior, diagnosing incidents and reducing operational toil. Linux observations are necessary context but do not replace application-level latency, error and availability evidence.

**Foundational competency.** Distinguish process health, endpoint health and user-visible correctness. Learn baseline units, timestamps, resource usage, process state, network layers and log boundaries.

**Intermediate/applied competency within Stage 1.** Correlate bounded CPU/memory/I/O observations with logs and a known request, test one hypothesis at a time, identify safe remediation and verify recovery. Record incident scope, timeline and evidence instead of guessing root cause.

**Representative Linux tools and operational capabilities.** `uptime`, `ps`, `top`, `free`, `vmstat`, `iostat`, `pidstat`, `ss`, `curl`, `journalctl`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 04, 05 (all modules still required).

**Relevant original lessons:**

- [05.02 — measurement baselines units sampling and observer overhead](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md)
- [05.03 — uptime w load average and linux pressure](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md)
- [05.11 — vmstat memory paging run queue and io wait](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md)
- [05.15 — iostat device latency utilization and throughput](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)
- [05.25 — proc pressure cpu memory io and pressure stall information](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md)
- [05.37 — high load low cpu and blocked io diagnosis](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md)
- [05.40 — port conflicts dns failures and connection timeouts](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md)
- [05.45 — incident triage hypothesis evidence and root cause analysis](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)
- [05.46 — safe remediation rollback verification and postmortems](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md)
- [04.13 — curl timeouts retries timing and safe credential handling](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [02.29 — journalctl filtering boot unit time and priority](../../02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)

**Representative engineering scenario (illustrative, not an observed incident).** A local API responds slowly. Compare baseline and affected intervals, check process/socket state and resource pressure, then compare request timings and errors. High load alone does not prove CPU saturation; the service may be blocked on I/O or a dependency.

**Evidence of foundational role competency (proposed).** Create a controlled incident timeline with one plausible hypothesis and a falsifying observation, show bounded baseline versus changed state, verify a successful request and safe cleanup or rollback. Use original Module 05 incident lab and project criteria. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [01-linux-system-health-and-resource-monitoring-toolkit.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md), [03-ai-inference-host-incident-response-and-performance-report.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md), [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

**Security, reliability, performance and operational trade-offs.** Protect customer data in logs and traces. Avoid unbounded sampling, restarts without evidence, and interpreting one host metric as whole-service health. More telemetry can add collection overhead and cost.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: service-level indicators and objectives (SLIs/SLOs), error budgets, on-call incident management, alerting design, capacity modeling, distributed tracing and resilience exercises. Linux metrics alone do not establish an SLO.

Related later curriculum disciplines: `04-DevOps/`; `07-Backend & Distributed Systems/`; `09-Cloud AI Services for Enterprise/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.5 Platform Engineering

**Role of Linux and why it matters.** Platform engineers design reusable environments and operational interfaces that help other engineers deliver safely. Linux primitives such as identities, files, namespaces and resource controls influence the behavior of the platforms built above them.

**Foundational competency.** Identify host and guest, users and groups, filesystem mounts, processes, network namespaces conceptually, and the difference between a tool and its provider. Learn repeatable environment inventory.

**Intermediate/applied competency within Stage 1.** Create a bounded, reproducible workspace, verify permission boundaries and compatible tool versions, explain resource-limit observations, compare expected and actual service behavior. Document an approved onboarding path that another learner can replay.

**Representative Linux tools and operational capabilities.** `id`, `getent`, `stat`, `getfacl`, `findmnt`, `command -v`, `lsns`, `ip`, `free`, `lscpu`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.13 — which type command whereis and path](../../01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)
- [01.21 — path home shell and locale configuration](../../01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md)
- [02.04 — users groups uids gids and id groups getent](../../02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md)
- [02.07 — symbolic and octal permissions and umask](../../02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md)
- [02.09 — access control lists getfacl and setfacl](../../02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)
- [02.36 — cgroups namespaces and container resource awareness](../../02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md)
- [02.48 — kernel parameters and sysctl awareness](../../02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md)
- [04.33 — network namespaces and container networking awareness](../../04-Linux-Networking-and-Remote-Server-Management/SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md)
- [05.24 — cgroup resource limits cpu memory and oom events](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)
- [05.33 — gpu driver runtime compatibility and device visibility](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md)

**Representative engineering scenario (illustrative, not an observed incident).** Two demo workspaces differ in tool versions and one cannot create an output file. Compare the environment inventory, resolved executable and directory ownership. Propose a minimal versioned change with verification rather than granting every user administrator access.

**Evidence of foundational role competency (proposed).** Produce a repeatable workspace bootstrap and a secure shared-workspace exercise in its admitted VM, with permission checks, version inventory and negative access case. Ask a second learner or independently replay with fresh inputs; label the evidence honestly. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [01-reproducible-engineering-workspace-bootstrap.md](../../01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md), [01-secure-shared-data-and-model-workspace.md](../../02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md), [01-linux-system-health-and-resource-monitoring-toolkit.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md).

**Security, reliability, performance and operational trade-offs.** Prefer least privilege and clearly documented compatibility. Convenience via global installations, shared directories or privileged execution can increase cross-workload impact. Distinguish actual isolation from a naming convention.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: developer portals, self-service workflows, platform APIs, Kubernetes scheduling and policy, workload identity, multi-tenant isolation and fleet upgrades. Containers share kernel resources unless a stronger isolation boundary is added; Stage 1 is not tenant-isolation certification.

Related later curriculum disciplines: `04-DevOps/`; `07-Backend & Distributed Systems/`; `09-Cloud AI Services for Enterprise/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.6 Machine Learning Engineering

**Role of Linux and why it matters.** ML engineers build and evaluate models and their supporting data/runtime workflows. Linux skills help make training inputs, experiment executions and model artifacts reproducible, and help distinguish software or resource failure from model-quality issues.

**Foundational competency.** Understand datasets as files, manifests, encoding, disk and memory capacity, environment and process identity. Distinguish a training program from a running training process and a model artifact from its dataset.

**Intermediate/applied competency within Stage 1.** Validate dataset counts and trusted checksums; run and observe a bounded synthetic job; capture exit status, logs and resource baseline; transfer an approved artifact and verify integrity. Diagnose why a job stopped before considering algorithm changes.

**Representative Linux tools and operational capabilities.** `wc`, `sha256sum`, `jq`, `find`, `df`, `free`, `ps`, `time`, `rsync`, `tmux`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.25 — jobs bg fg nohup disown and terminal sessions](../../01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md)
- [01.38 — bash set options pipefail and error handling](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)
- [02.22 — sha256sum sha512sum and checksum verification](../../02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)
- [03.34 — data validation empty files missing values and schema awareness](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md)
- [03.39 — reproducible data manifests counts checksums and provenance](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md)
- [04.23 — rsync over ssh incremental transfer and resume](../../04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md)
- [04.26 — remote tmux and long running training jobs](../../04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md)
- [05.10 — free available memory page cache and swap](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md)
- [05.34 — cpu bound memory bound io bound and network bound workloads](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md)
- [05.42 — training job slowdown gpu starvation and data loading bottlenecks](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md)

**Representative engineering scenario (illustrative, not an observed incident).** A training-like task fails after reading an input file. Inspect the expected path, data manifest, permissions, available storage/memory and redacted error log. Decide whether the evidence supports a malformed dataset, a runtime problem or a resource limit; do not claim an ML metric without a model evaluation.

**Evidence of foundational role competency (proposed).** Produce a validated synthetic dataset manifest and a bounded job log with a negative case. Record environment, input version, checksums, actual result and limitations; replay with a different dataset. No model training is required for this foundational claim. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [02-ml-dataset-profiling-and-integrity-manifest.md](../../03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md), [02-resumable-dataset-and-model-artifact-transfer-workflow.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md), [02-ml-training-job-resource-bottleneck-investigation.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md).

**Security, reliability, performance and operational trade-offs.** Avoid exposing datasets or model weights, trusting unverified artifacts and increasing resources blindly. Training reproducibility includes environment and input versions; hashes alone do not prove provenance or correctness.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: mathematics, feature engineering, model evaluation, experiment tracking, training/serving pipelines, model versioning and drift analysis. A successfully executed job does not establish model quality or fairness.

Related later curriculum disciplines: `05-Machine Learning Foundation/`; `06-Machine Learning Specialization/`; `03-Data Engineering & Architecture/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.7 Deep Learning Engineering

**Role of Linux and why it matters.** Deep learning workloads often use accelerators and large datasets. Linux connects the application process to host memory, storage, driver/device visibility and remote job sessions. Accelerator telemetry can identify symptoms but does not by itself explain a training bottleneck.

**Foundational competency.** Distinguish CPU RAM, device memory, storage, utilization, device inventory and kernel/driver compatibility. Learn process and log inspection and safe handling of large artifacts; no accelerator purchase is required.

**Intermediate/applied competency within Stage 1.** Interpret bounded CPU, memory and I/O observations together with time-aligned recorded or authorized GPU samples. Identify whether the input pipeline, host limits, device visibility or another cause might explain a slowdown. Learn safe job cleanup rather than killing unrelated processes.

**Representative Linux tools and operational capabilities.** `lscpu`, `free`, `vmstat`, `iostat`, `pidstat`, `ps`, `nvidia-smi`, `amd-smi`, `rocm-smi`, `tmux`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [04.26 — remote tmux and long running training jobs](../../04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md)
- [05.08 — lscpu nproc and cpu topology](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md)
- [05.10 — free available memory page cache and swap](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md)
- [05.15 — iostat device latency utilization and throughput](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)
- [05.29 — nvidia smi gpu inventory utilization memory and temperature](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md)
- [05.30 — nvidia smi processes query gpu and sampling](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md)
- [05.31 — nvidia smi topology and gpu interconnect awareness](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md)
- [05.32 — rocm smi amd smi and vendor specific gpu tool awareness](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md)
- [05.33 — gpu driver runtime compatibility and device visibility](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md)
- [05.42 — training job slowdown gpu starvation and data loading bottlenecks](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md)

**Representative engineering scenario (illustrative, not an observed incident).** Recorded metrics show low sampled GPU utilization while host disk throughput varies and training steps slow. This suggests several hypotheses, including input starvation, synchronization or measurement artifacts. Compare time windows, sample meaning and data-loading evidence; do not conclude that low utilization proves GPU starvation.

**Evidence of foundational role competency (proposed).** Use Module 05 GPU sampling lab or its explicitly permitted recorded-metrics path. Provide sample timestamps, units, device/tool identity, known limitations, a competing hypothesis and a proposed bounded verification. If recorded, mark analysis only and do not claim live GPU skill. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [02-ml-training-job-resource-bottleneck-investigation.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md), [02-resumable-dataset-and-model-artifact-transfer-workflow.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md).

**Security, reliability, performance and operational trade-offs.** Accelerator memory allocated by a framework can differ from device-level reported usage; occupancy, utilization and throughput are not interchangeable. Shared GPUs require ownership checks, no resets or driver changes, and approved compute budgets.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: tensors, neural networks, PyTorch or TensorFlow, CUDA/ROCm runtime compatibility, profiling, mixed precision, multi-GPU and distributed training, memory optimization. Stage 1 does not teach those implementation mechanisms or certify GPU administration.

Related later curriculum disciplines: `05-Machine Learning Foundation/`; `06-Machine Learning Specialization/`; `04-DevOps/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.8 MLOps and ML Platform Engineering

**Role of Linux and why it matters.** MLOps engineers build reliable mechanisms for training, tracking, packaging, deploying and operating models. ML platform engineers provide repeatable shared services and runtime environments for these workflows. Both depend on trustworthy artifacts and observable, bounded Linux workloads.

**Foundational competency.** Identify model/data files, permissions, execution context, process status, checksums and logs. Distinguish experiment metadata from the model file and OS/runtime state from model evaluation results.

**Intermediate/applied competency within Stage 1.** Build a reproducible job execution record with versioned inputs, bounded runtime and validation; observe service health, manage authorized artifact transfers and restore a test backup. Diagnose a service startup problem by separating artifact, runtime, access and resource causes.

**Representative Linux tools and operational capabilities.** `sha256sum`, `stat`, `rsync`, `systemctl`, `journalctl`, `curl`, `jq`, `df`, `ps`, `free`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.38 — bash set options pipefail and error handling](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)
- [02.22 — sha256sum sha512sum and checksum verification](../../02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)
- [02.29 — journalctl filtering boot unit time and priority](../../02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)
- [02.38 — backup copy rotation restore and verification](../../02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)
- [03.37 — safe output staging atomic rename and idempotency](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md)
- [03.39 — reproducible data manifests counts checksums and provenance](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md)
- [04.23 — rsync over ssh incremental transfer and resume](../../04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md)
- [04.34 — api endpoint health checks with curl and jq](../../04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)
- [05.24 — cgroup resource limits cpu memory and oom events](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)
- [05.41 — systemd failed service and log correlated troubleshooting](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md)
- [05.43 — inference latency throughput and resource saturation basics](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)

**Representative engineering scenario (illustrative, not an observed incident).** A candidate model artifact is copied to a demo host but the service fails to load it. Compare expected artifact identity and transfer verification, check access permissions and runtime logs, and distinguish missing dependencies from corrupted data. Do not register or publish an unverified artifact.

**Evidence of foundational role competency (proposed).** Link the dataset manifest, resumable artifact transfer and local-service runbook. Provide evidence of pre/post identity, a known negative case, independent replay and a safe rollback or restore as required by the owning rubric. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [02-local-service-operations-and-log-retention-runbook.md](../../02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md), [02-ml-dataset-profiling-and-integrity-manifest.md](../../03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md), [02-resumable-dataset-and-model-artifact-transfer-workflow.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md).

**Security, reliability, performance and operational trade-offs.** Do not expose model weights, tracking credentials or customer input. Immutable artifacts and verified publication can improve repeatability but increase storage and metadata-management overhead. Separate deployment readiness from model acceptance.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: experiment tracking, model registries, feature/data versioning, pipeline orchestration, model serving, CI/CD for ML, rollback, drift monitoring, tenancy and GPU scheduling. A host health check is not a model quality gate.

Related later curriculum disciplines: `05-Machine Learning Foundation/`; `06-Machine Learning Specialization/`; `04-DevOps/`; `09-Cloud AI Services for Enterprise/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.9 Generative AI and LLM Engineering

**Role of Linux and why it matters.** GenAI engineers integrate language models and retrieval or generation services using hosted APIs or self-hosted runtimes. Linux helps diagnose request failures, manage input/output artifacts and understand local inference resource limits. An API-only application does not require access to a provider’s underlying GPUs.

**Foundational competency.** Understand shell execution, JSON/JSONL, endpoint requests, DNS/TCP/TLS/HTTP layers, bounded logs and credential hygiene. Distinguish host RAM and GPU memory, network timeout and model response error.

**Intermediate/applied competency within Stage 1.** Analyze redacted synthetic inference logs; compare request IDs, error categories, response timing and known service state. For authorized self-hosted demos, correlate host resource measurements and device samples with application-serving metrics; avoid reading secrets or real prompts.

**Representative Linux tools and operational capabilities.** `jq`, `grep`, `awk`, `curl`, `getent`, `ss`, `ps`, `free`, `nvidia-smi`, `journalctl`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [03.28 — jq json types selectors and pretty printing](../../03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md)
- [03.30 — jq grouping aggregation and jsonl processing](../../03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md)
- [03.33 — log parsing timestamps levels and request identifiers](../../03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md)
- [03.34 — data validation empty files missing values and schema awareness](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md)
- [04.13 — curl timeouts retries timing and safe credential handling](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [04.15 — http https tls certificates and openssl s client](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md)
- [04.34 — api endpoint health checks with curl and jq](../../04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)
- [05.29 — nvidia smi gpu inventory utilization memory and temperature](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md)
- [05.43 — inference latency throughput and resource saturation basics](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)
- [05.45 — incident triage hypothesis evidence and root cause analysis](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)

**Representative engineering scenario (illustrative, not an observed incident).** An LLM-backed service becomes slow. If hosted, collect safe client timing and documented service errors, without inferring provider GPU load. If self-hosted and admitted, compare queue/serving metrics, CPU, GPU and memory data with the same time interval. Explain which layer owns each measurement.

**Evidence of foundational role competency (proposed).** Use the synthetic inference JSONL analysis project and API diagnostics runbook. Reconcile counts and timing units, preserve request-ID linkage, document failures and privacy safeguards; use recorded metrics where permitted. No paid API calls or actual model serving required. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [03-ai-inference-jsonl-log-analysis-and-error-summary.md](../../03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md), [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md), [03-ai-inference-host-incident-response-and-performance-report.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md).

**Security, reliability, performance and operational trade-offs.** Never put keys or private prompts in shell history, command arguments, logs or exported evidence. Retry limits and response-time trade-offs matter for both latency and cost; more concurrency may worsen queuing.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: LLM APIs, embeddings, RAG, evaluation, fine-tuning, model-serving engines, batching, KV-cache and token/inference economics. Token counts, time to first token, inter-token latency and output quality require application instrumentation; Linux host tools do not directly measure all of them.

Related later curriculum disciplines: `05-Machine Learning Foundation/`; `06-Machine Learning Specialization/`; `07-Backend & Distributed Systems/`; `08-Full Stack AI Engineering/`; `09-Cloud AI Services for Enterprise/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.10 AI Agent and Agentic AI Engineering

**Role of Linux and why it matters.** Agents may request tools that read files, invoke services or execute actions. Linux knowledge is necessary to understand what an action really does, its authority and side effects. Model-generated text or a claimed success is not execution evidence or permission.

**Foundational competency.** Understand exact arguments, quoting, paths, shell expansion, standard streams, documented exit status, process identity and least privilege. Recognize untrusted instructions in tool output and logs; an assistant suggestion must be verified.

**Intermediate/applied competency within Stage 1.** Use a narrow, predetermined action in a private workspace, check the target and expected state, review a proposed command before approval, and reconcile the observed result with the claim. Practice negative cases with paper scenarios or synthetic fixtures, not unrestricted autonomous execution.

**Representative Linux tools and operational capabilities.** `type`, `command -v`, `id`, `stat`, `realpath`, `bash`, `printf`, `sha256sum`, `jq`, `curl`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.13 — which type command whereis and path](../../01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)
- [01.15 — single double quotes escaping and whitespace](../../01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md)
- [01.38 — bash set options pipefail and error handling](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)
- [01.39 — bash trap cleanup and temporary files](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md)
- [01.41 — safe shell scripting quoting untrusted input and no eval](../../01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md)
- [02.10 — sudo su least privilege and safe visudo concepts](../../02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md)
- [02.37 — ssh key file permissions and local secrets hygiene](../../02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md)
- [03.36 — pipeline failures sigpipe pipefail and partial output](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md)
- [03.37 — safe output staging atomic rename and idempotency](../../03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md)
- [04.13 — curl timeouts retries timing and safe credential handling](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [05.45 — incident triage hypothesis evidence and root cause analysis](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)

**Representative engineering scenario (illustrative, not an observed incident).** A simulated agent reports that a backup succeeded although the expected file is missing. Check the actual approved output location, recorded status and trusted manifest. Refuse any suggestion to elevate privilege or run an unreviewed downloaded command. Classify the discrepancy and define the narrowest authorized recovery.

**Evidence of foundational role competency (proposed).** Create a paper tool-action review record and independently verify a bounded synthetic job runner result; include rejected unsafe request, observed state, acceptance check and recovery decision. No live agent, untrusted code or arbitrary shell access is needed. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [03-reliable-command-line-job-runner-with-logs-and-exit-codes.md](../../01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md), [03-ai-inference-jsonl-log-analysis-and-error-summary.md](../../03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md), [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

**Security, reliability, performance and operational trade-offs.** Limit tool functionality and credentials; validate arguments and resolved targets, enforce time/resource budgets, prevent data exfiltration and require appropriate approval for consequential actions. Quoting is not sufficient authorization or isolation.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: structured tool schemas, policy enforcement, sandboxing, human-in-the-loop approval, budget limits, agent tracing, prompt-injection resistance and evaluation. OS permissions remain necessary but are not a complete agent-security system.

Related later curriculum disciplines: `06-Machine Learning Specialization/`; `07-Backend & Distributed Systems/`; `13-Agentic Workflow Integration Supplement/`; `04-DevOps/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.11 AI Infrastructure Engineering

**Role of Linux and why it matters.** AI infrastructure engineers support the compute, accelerator, storage and network environments on which training and inference run. Linux provides device inventory, process scheduling context, resource control and operational evidence for infrastructure design and troubleshooting.

**Foundational competency.** Read CPU architecture and topology, filesystem capacity, host/guest boundaries, driver/device visibility and ordinary process/resource metrics. Distinguish a device reported by the OS from one usable by a specific model runtime.

**Intermediate/applied competency within Stage 1.** Collect an admitted baseline and identify evidence for CPU, memory, storage, network or accelerator limits; compare bounded experiments with known budgets; understand cgroup restrictions and device-specific capabilities. Document uncertainty instead of tuning from a single metric.

**Representative Linux tools and operational capabilities.** `lscpu`, `lsblk`, `lspci`, `free`, `vmstat`, `iostat`, `ip`, `perf`, `nvidia-smi`, `amd-smi`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 04, 05 (all modules still required).

**Relevant original lessons:**

- [02.14 — lsblk blkid findmnt and storage device inventory](../../02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md)
- [02.36 — cgroups namespaces and container resource awareness](../../02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md)
- [05.08 — lscpu nproc and cpu topology](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md)
- [05.15 — iostat device latency utilization and throughput](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)
- [05.22 — perf stat and hardware counter awareness](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md)
- [05.23 — numactl lstopo and numa locality awareness](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md)
- [05.24 — cgroup resource limits cpu memory and oom events](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)
- [05.29 — nvidia smi gpu inventory utilization memory and temperature](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md)
- [05.31 — nvidia smi topology and gpu interconnect awareness](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md)
- [05.33 — gpu driver runtime compatibility and device visibility](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md)
- [05.44 — controlled benchmarking with fio and stress ng awareness](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md)

**Representative engineering scenario (illustrative, not an observed incident).** An inference host reports high memory usage and slow responses. Separate host memory availability, container limits, device memory, model-serving queueing and actual request throughput. Review units and interval, and propose a small admitted measurement before recommending more hardware.

**Evidence of foundational role competency (proposed).** Provide the system health toolkit and training/inference resource report; show baseline, bounded resource observations, alternative hypotheses, cleanup and safe remediation plan. Recorded GPU data is labeled as recorded, not live device operation. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [01-linux-system-health-and-resource-monitoring-toolkit.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md), [02-ml-training-job-resource-bottleneck-investigation.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md), [03-ai-inference-host-incident-response-and-performance-report.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md).

**Security, reliability, performance and operational trade-offs.** Hardware access and benchmark admission are separate from shell admission. Avoid changing power, clock, reset or kernel settings in a shared host. More accelerators may increase throughput but also power, network and idle capacity costs.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: accelerator fleet provisioning, driver/runtime matrices, container device plugins, NUMA-aware placement, high-speed interconnects, distributed training, inference scheduling, capacity and FinOps. Never install drivers or run stress tests just to satisfy overview readiness.

Related later curriculum disciplines: `04-DevOps/`; `06-Machine Learning Specialization/`; `09-Cloud AI Services for Enterprise/`; `05-Machine Learning Foundation/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.12 Backend Engineering and Distributed Systems

**Role of Linux and why it matters.** Backend engineers operate service processes, persistence and network APIs. Distributed systems add communication and partial failures across hosts. Linux helps identify the local contribution to a failure, while end-to-end application evidence establishes behavior across service boundaries.

**Foundational competency.** Understand processes, environment configuration, ports, sockets, HTTP responses, log timestamps and files/permissions. Distinguish service process running, socket listening and correct application response.

**Intermediate/applied competency within Stage 1.** Diagnose a local endpoint by network layer, inspect an authorized service and its logs, verify file/descriptor and memory availability, and compare behavior across admitted local VMs. Preserve request identifiers to connect events.

**Representative Linux tools and operational capabilities.** `ps`, `ss`, `lsof`, `getent`, `ip`, `curl`, `journalctl`, `df`, `free`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.20 — shell variables export env printenv and unset](../../01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)
- [02.27 — systemd service units and systemctl status start stop](../../02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md)
- [02.29 — journalctl filtering boot unit time and priority](../../02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)
- [04.07 — getent hosts dig host and nslookup](../../04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md)
- [04.08 — ss listening sockets connections and port inspection](../../04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md)
- [04.11 — curl http methods headers and response codes](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md)
- [04.13 — curl timeouts retries timing and safe credential handling](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [04.15 — http https tls certificates and openssl s client](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md)
- [05.18 — lsof open files deleted files and descriptors](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md)
- [05.40 — port conflicts dns failures and connection timeouts](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md)
- [05.41 — systemd failed service and log correlated troubleshooting](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md)

**Representative engineering scenario (illustrative, not an observed incident).** A demo service responds to health checks but a particular request times out. Compare request-specific status/timing, listening socket and redacted service logs; examine a dependency only within the authorized topology. Identify what remains unknown rather than treating the health check as proof of correct business behavior.

**Evidence of foundational role competency (proposed).** Use the API connectivity runbook and failed-service/port-conflict lab. Record a local request success and a controlled failure, distinguish network and application layers, verify restoration and cleanup. Do not perform uncontrolled scanning. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [02-local-service-operations-and-log-retention-runbook.md](../../02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md), [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md), [03-ai-inference-host-incident-response-and-performance-report.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md).

**Security, reliability, performance and operational trade-offs.** Avoid broad bind addresses and exposed admin ports, uncontrolled retries and logging personal data. Timeouts can leave outcome ambiguity; do not assume a failed client response means no server-side change.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: API design, database transactions, asynchronous processing, messaging, replication, consistency, distributed tracing, backpressure, resilience and load balancing. Local TCP connectivity does not prove a distributed operation succeeded.

Related later curriculum disciplines: `07-Backend & Distributed Systems/`; `04-DevOps/`; `08-Full Stack AI Engineering/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.13 Full-Stack AI Engineering

**Role of Linux and why it matters.** Full-stack AI engineers connect user interfaces, backend APIs and AI functionality. Linux is one common development and deployment environment, where configuration, files, ports, requests and resource usage can explain symptoms visible in the interface. Browser behavior also requires browser-level tools later.

**Foundational competency.** Navigate project files and environment, distinguish frontend and backend processes, understand loopback, API requests and JSON response structures, and keep server credentials separate from client-visible data.

**Intermediate/applied competency within Stage 1.** Inspect the authorized API with a bounded request, compare expected response and application log, locate conflicting ports or environment mismatch and distinguish UI symptom from backend or model failure. Preserve redacted evidence and safe service boundaries.

**Representative Linux tools and operational capabilities.** `pwd`, `type`, `ps`, `ss`, `curl`, `jq`, `grep`, `journalctl`, `free`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.13 — which type command whereis and path](../../01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)
- [01.20 — shell variables export env printenv and unset](../../01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)
- [03.28 — jq json types selectors and pretty printing](../../03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md)
- [03.33 — log parsing timestamps levels and request identifiers](../../03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md)
- [04.01 — network interfaces ip addresses subnets and loopback](../../04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md)
- [04.08 — ss listening sockets connections and port inspection](../../04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md)
- [04.11 — curl http methods headers and response codes](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md)
- [04.13 — curl timeouts retries timing and safe credential handling](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [04.34 — api endpoint health checks with curl and jq](../../04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)
- [05.40 — port conflicts dns failures and connection timeouts](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md)
- [05.43 — inference latency throughput and resource saturation basics](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)

**Representative engineering scenario (illustrative, not an observed incident).** A local AI demo displays an error. In a permitted environment, compare the endpoint response with the expected shape and time, check service binding and logs, and identify whether the issue lies in connectivity, application response, or a UI-layer issue requiring later tooling.

**Evidence of foundational role competency (proposed).** Produce a demo endpoint diagnosis with a synthetic JSON response and a negative case, redacted log and explicit layer conclusion. Reuse the original API project rather than creating a new full-stack application in this stage. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [01-reproducible-engineering-workspace-bootstrap.md](../../01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md), [03-ai-inference-jsonl-log-analysis-and-error-summary.md](../../03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md), [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

**Security, reliability, performance and operational trade-offs.** Keep API keys off the frontend, protect logs, avoid publicly exposing demo services or widening firewall rules to fix local access. Extra debugging output may compromise privacy and increase overhead.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: web engineering, frontend frameworks, backend integration, streaming interfaces, auth, accessibility, secure deployment and multi-tenant AI SaaS. Browser developer tools, CORS, frontend bundling and application security are downstream, not shell lessons.

Related later curriculum disciplines: `08-Full Stack AI Engineering/`; `07-Backend & Distributed Systems/`; `05-Machine Learning Foundation/`; `09-Cloud AI Services for Enterprise/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

### 5.14 AI Solution Engineering and Architecture

**Role of Linux and why it matters.** Solution engineers and architects translate requirements into feasible, secure, reliable deployments and measurable acceptance. Linux literacy allows them to assess operational constraints, communicate with delivery teams and recognize evidence gaps without claiming authority over every implementation detail.

**Foundational competency.** Describe host/guest, permissions, resource budgets, network layers, process/service distinction and deployment evidence. Explain which engineering owner should handle a specific operational issue.

**Intermediate/applied competency within Stage 1.** Review a demo’s environment inventory, data integrity, service health, monitoring baseline, authorization and recovery boundary. Produce a concise runbook and identify assumptions, risk, cost constraints and acceptance criteria; distinguish proof of concept from production readiness.

**Representative Linux tools and operational capabilities.** `id`, `uname`, `lscpu`, `free`, `df`, `ss`, `curl`, `sha256sum`, `journalctl`. Verify the tool/provider and relevant options in the command matrix and documentation register. Tool availability is environment-dependent; the list is not an installation checklist. Emphasis: modules 01, 02, 03, 04, 05 (all modules still required).

**Relevant original lessons:**

- [01.06 — whoami id hostname uname and os release](../../01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md)
- [02.13 — df du filesystem capacity and inode usage](../../02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)
- [02.38 — backup copy rotation restore and verification](../../02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)
- [04.13 — curl timeouts retries timing and safe credential handling](../../04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [04.35 — remote service health checks and log collection](../../04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md)
- [05.02 — measurement baselines units sampling and observer overhead](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md)
- [05.24 — cgroup resource limits cpu memory and oom events](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)
- [05.43 — inference latency throughput and resource saturation basics](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)
- [05.45 — incident triage hypothesis evidence and root cause analysis](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)
- [05.46 — safe remediation rollback verification and postmortems](../../05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md)

**Representative engineering scenario (illustrative, not an observed incident).** A customer wants an AI service to run on a constrained host. Use an illustrative workload requirement and actual admitted inventory to assess feasibility. Identify missing model/runtime capacity data, data handling, network and availability requirements; recommend a bounded validation rather than promising performance or buying hardware.

**Evidence of foundational role competency (proposed).** Prepare a role-scoped acceptance packet using existing capstone/runbook evidence: inventory, assumptions, request/service checks, resource measurements, recovery decision, limitations and owner handoff. Distinguish simulated scenarios from observed performance. Record the exact owning task and evidence ID in the progress tracker. Apply its acceptance criteria and independently verify the result; if evidence is absent, mark Not assessed or Blocked as applicable.

**Existing project references:** [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](../../04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md), [01-linux-system-health-and-resource-monitoring-toolkit.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md), [03-ai-inference-host-incident-response-and-performance-report.md](../../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md).

**Security, reliability, performance and operational trade-offs.** Do not expose customer details or promise an SLA from a lab sample. Reliability, cost, security and maintainability are trade-offs to validate with workload-specific evidence and the appropriate stakeholders.

**Advanced capabilities and downstream learning (not Stage 1 mastery requirements).** Later: enterprise AI solution architecture, system design, cloud managed services, security governance, customer discovery, commercial architecture, PoC acceptance, SLOs and cost modeling. Linux alone cannot establish compliance, business value or architecture approval.

Related later curriculum disciplines: `05-Machine Learning Foundation/`; `07-Backend & Distributed Systems/`; `09-Cloud AI Services for Enterprise/`; `10-Solution Engineering and Customer Delivery/`; `11-AI Product & Business Strategy/`; `12-Shipped Projects Portfolio/`. Follow their actual prerequisites and roadmaps when available; this is a conceptual dependency map, not a new prescribed sequence.

## 6. Compare how roles approach the same incident

### 6.1 Shared example: a data-to-AI workload becomes slow

Assume a synthetic local workload reads a dataset, calls an approved demo endpoint and produces a result file. A learner reports that processing became slower. This is a hypothetical scenario; the figures below are illustrative and are not observed performance measurements. No live model or paid API is necessary. Do not introduce real credentials or unrestricted endpoints.

| Observation | Illustrative baseline | Illustrative affected interval | Interpretation boundary |
|---|---:|---:|---|
| Completed records / measured interval | 600 / 60 s | 300 / 60 s | 10 records/s versus 5 records/s; verify the same counting definition and interval |
| Median end-to-end request latency | 100 ms | 200 ms | 2× median latency; not equivalent to tail latency or model-only time |
| Process CPU usage | 40% | 40% | Same illustrative sample value; does not prove CPU is not a bottleneck |
| GPU data | Not collected | Not collected | No inference about device utilization is justified |
| Correctness check | 600 accepted records | 300 accepted records | Counts alone do not prove semantic correctness; verify expected outputs |

Throughput = completed records / elapsed seconds. Baseline: 600 ÷ 60 = 10 records/s. Affected: 300 ÷ 60 = 5 records/s. Relative decline = (10 − 5) ÷ 10 = 50%. Latency ratio = 200 ÷ 100 = 2. These are descriptive results, not a proof of causal bottleneck. Workload mix, concurrency, caching, retries and measurement interval may differ. Check whether the numerator counts successful, unique records and whether the denominator covers the same wall-clock boundary. CPU percentages also depend on tool convention and core normalization. Do not compare host and application metrics as though they are the same quantity.

| Role | First role-relevant question | Evidence or handoff |
|---|---|---|
| Software Engineering | Did the executable, version, inputs or logic change? | Reproducible script invocation and expected result |
| Data Engineering | Are source/accepted/rejected counts and publication consistent? | Reconciled manifest and valid output |
| DevOps Engineering | Did a release or config change affect behavior? | Version, service state, logs and rollback boundary |
| Site Reliability Engineering | Is the user-visible reliability signal affected? | Request timing/error counts and incident timeline |
| Platform Engineering | Is the shared environment or resource limit different? | Inventory and isolation context |
| Machine Learning Engineering | Did data or runtime change before training/evaluation? | Dataset, run record and verified artifact |
| Deep Learning Engineering | Is data feeding, device visibility or synchronization relevant? | Time-aligned CPU/I/O/device observations; no GPU conclusion without data |
| MLOps and ML Platform Engineering | Are candidate model, dependencies and deployment consistent? | Artifact identity, version and service validation |
| Generative AI and LLM Engineering | Is network, queue or model generation responsible? | Request-layer timing and applicable serving metrics; provider visibility boundary |
| AI Agent and Agentic AI Engineering | Are repeated tool calls or claimed results inconsistent? | Approved action log, budgets and independent state check |
| AI Infrastructure Engineering | Which resource limit is supported by measured evidence? | Comparable bounded baselines and capacity assumptions |
| Backend Engineering and Distributed Systems | Which service boundary or dependency is slow? | Request-ID-correlated observations from authorized components |
| Full-Stack AI Engineering | Is the observed symptom in the UI, API or AI service? | Safe response and layer-specific evidence |
| AI Solution Engineering and Architecture | Does the evidence satisfy the intended use and acceptance conditions? | Constraint/risks, accountable owner and scoped validation plan |

Do not execute 14 separate tests or claim all roles have been mastered from this table. First select a role, identify one relevant hypothesis and describe the smallest authorized check that would discriminate it from an alternative. Apply the actual module procedure only when admitted. The shared incident evidence can be reused for several objectives if it actually meets each criterion; record the evidence ID once and link it rather than inventing duplicate achievements.

### 6.2 Worked operational trade-off: artifact transfer

Illustrative example: a 2 GiB artifact must be moved over an authorized lab link at an effective measured rate of 20 MiB/s. Since 1 GiB = 1,024 MiB, 2 GiB = 2,048 MiB. Idealized transfer time at the stated effective constant rate is 2,048 ÷ 20 = 102.4 s. This estimate excludes retries, setup, variable throughput, validation and destination publication overhead; it does not establish a network SLA. A data engineer verifies input and destination manifests, a platform engineer verifies permission/space boundaries, an ML engineer checks the expected model artifact identity, and an architect records the cost and time assumptions. A trusted expected checksum can establish byte agreement, not the source's trustworthiness or model quality. No actual transfer is required for this paper exercise.

## 7. Personal role map and evidence record

Use this section during overview to satisfy the role-map component of G7. The map is complete when your plan is reviewed, not when every skill is already mastered. Then revisit it after the common modules and capstone. The progress tracker remains the owner of actual status and gate decisions.

### 7.1 Select a primary role and one adjacent role

1. Read all 14 profiles and choose a primary role based on intended engineering work, not a perceived shortcut around core learning.
2. Select an adjacent role whose responsibilities overlap; describe one shared task and one distinct responsibility.
3. Choose three representative engineering tasks spanning the two roles. For each, trace the exact original module and lesson/project path, required competency, prerequisites and owning assessment.
4. Identify the anticipated environment, authority, tool identity, resource limits, evidence class and independent verification condition. Do not run advanced commands during orientation.
5. Mark every undemonstrated ability as Not assessed; record actual blockers and a targeted revision plan. Use the tracker status vocabulary; a planned task is not a pass.
6. Return after Module 06, compare actual evidence against the planned tasks, and update the private learning record. Do not modify a frozen curriculum file to record personal progress.

| Planning field | Learner entry |
|---|---|
| Primary role and reason | |
| Adjacent role and reason | |
| Common Linux competencies | |
| Three representative tasks (IDs in next table) | |
| Emphasis modules and exact references | |
| Current prerequisite gaps and constraints | |
| Live / recorded / simulated evidence route and applicable owner approval | |
| Planned remediation and review date | |
| Review decision (actual, not prefilled) | |

| Task ID | Role and engineering objective | Exact module/lesson/project | Prerequisite and authorized environment | Tool/implementation; risk class and limits | Expected acceptance and negative case | Evidence ID / evidence class | Status / remediation |
|---|---|---|---|---|---|---|---|
| T1 | | | | | | | Not assessed |
| T2 | | | | | | | Not assessed |
| T3 | | | | | | | Not assessed |

Example (illustrative only): primary role Machine Learning Engineering, adjacent role Data Engineering. Task T1 validates a synthetic dataset manifest using Module 03; T2 checks an approved transfer via Module 04; T3 diagnoses a bounded job through Module 05. Expected evidence includes trusted source checksums, accepted/rejected counts, actual status, time/context and independent outcome checks. Status for all three tasks remains Not assessed until demonstrated. These are references to existing tasks, not new mandated projects.

### 7.2 Independent role-competency record

| Field | Record from actual evidence |
|---|---|
| Evidence ID, task path, criterion and date | |
| Role / level / objective | |
| Prerequisites and applicable P/A/G and later module decisions | |
| Actual environment, version, provider, authorized scope and risk class | |
| Input/fixture identity, expected result, resource/time budget | |
| Actual method, output and exit status; redacted artifact | |
| Independent acceptance check, negative case and recovery/cleanup | |
| Help used, evidence classification, limitations, reviewer/self-review | |
| Actual status, smallest remediation task and next check | |

Use the qualitative rubric in the progress tracker (knowledge, practical ability, correctness, failure handling, evidence and safety). Keep guided work separate from fresh independent work. Recorded data can support analysis only within the allowed scope, not prove live operation. Never claim external certification when self-reviewing. A role-specific plan cannot pass a failed or blocked prerequisite, safety veto or admission gate. No numeric pass threshold is introduced here.

## 8. Assess understanding and role readiness

Answer without copying the profiles, then verify using the relevant owner files. Questions are planning/teach-back exercises in the overview; their practical variants belong to admitted downstream modules.

| Question | Expected reasoning |
|---|---|
| Why should an ML engineer learn shell and files even when using a managed ML platform? | Local data/runtime preparation, permissions, artifacts and client-side evidence still matter; platform-managed layers are not necessarily accessible. |
| Does `command -v` prove a tool is the intended implementation? | No. It reports resolution; verify provider, version and runtime capability. |
| Why should an SRE not infer service health from `top` alone? | Host resource samples do not establish user-visible request correctness, errors or latency. |
| A data pipeline reports status 0 but the output is incomplete. What next? | Verify individual stage behavior, count/content reconciliation and publication acceptance; stop invalid publication. |
| Is a Python virtual environment a secure OS sandbox? | No. It separates Python packages by default, not host permissions or process isolation. |
| A device reports high memory usage. Is it necessarily compute-saturated? | No. Memory occupancy and sampled utilization/throughput measure different properties. |
| If using a proprietary hosted LLM API, can local GPU metrics diagnose its server GPU? | No; provider-side telemetry requires authorized access. Use client and documented service metrics for visible layers. |
| Why should an agent not execute a generated shell command merely because it predicts success? | Authority, target, implementation, side effects, budgets and actual independent outcome must be checked; generated output is untrusted. |
| Does an open port prove a correct application response? | No. A listening socket is only one layer; verify the authorized request and expected response. |
| What makes the same evidence useful to DevOps and MLOps? | It demonstrates a specific shared skill such as artifact identity or release validation, without implying model quality or production authority. |
| Can a simulated GPU case be recorded as live practical evidence? | No. Label recorded/simulated analysis and follow the owning activity's accepted alternative. |
| Can a role emphasis allow skipping Module 02 or the capstone? | No. Every role completes the common required curriculum. |
| A stakeholder asks for production performance guarantees from a local demo. What do you say? | State the scope, limitations, workload differences and required validation; do not promise an SLA from the demo. |
| What makes a role-specific competence claim credible? | Relevant task, independently verified correct outcome, current admission and safety, accepted rubric, evidence class and limitations. |

**G7 role-map check:** locate the exact curriculum references, complete the personal role map with a primary and adjacent role, identify three representative tasks and scope/limitations, and record the reviewed plan and unresolved gaps in File 07. G7 also requires the learning plan, evidence status and remediation plan; this file alone does not pass G7. G3 safety and G4 live admission remain vetoes. G8 independent review/replay remains required where applicable.

**After Module 06:** review the original capstone acceptance rubric, command-line and Bash practical examinations, incident diagnosis, role-readiness checklist and transition plan. Use actual accepted evidence and report unresolved dependencies. The original assessment and capstone requirements take precedence; there is no additional numerical pass mark or newly mandated exam in this file.

- [06.01 — end to end linux data to ai workload operations](../../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md)
- [06.02 — multi host troubleshooting and recovery simulation](../../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md)
- [06.03 — command line practical examination](../../06-Integrated-Capstone-and-Linux-Readiness/SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md)
- [06.04 — bash scripting practical examination](../../06-Integrated-Capstone-and-Linux-Readiness/SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md)
- [06.05 — incident diagnosis and evidence review](../../06-Integrated-Capstone-and-Linux-Readiness/SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md)
- [06.06 — engineering role readiness checklist](../../06-Integrated-Capstone-and-Linux-Readiness/SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md)
- [06.07 — capstone acceptance rubric](../../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md)
- [06.08 — portfolio evidence and runbook template](../../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md)
- [06.09 — next stage transition and revision plan](../../06-Integrated-Capstone-and-Linux-Readiness/SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md)

## 9. Common mistakes, corrective strategies and next learning step

| Common misconception | Correction and revision |
|---|---|
| Memorize every command in a role profile | Learn task selection, context, safety and verification using Modules 01–05; consult matching references. |
| Role-specific skill means root privileges | Authority depends on task and environment; never substitute privileges for diagnosis. |
| Linux metrics explain every application problem | Connect host and application evidence; distinguish symptom, hypothesis and verified cause. |
| All jobs use Linux in the same way | Recognize managed services, heterogeneous platforms and different ownership boundaries. |
| Every optional tool is required now | Check the owning activity, availability and legitimate installation approval; use permitted alternatives. |
| A successful lab means job readiness | Retain the five readiness levels and complete downstream disciplines and actual professional practice. |
| Need a GPU or cloud budget to study the overview | Use admitted local practice and explicitly allowed recorded alternatives; do not purchase resources unnecessarily. |
| Reuse the same screenshot as proof of multiple competencies | Link the evidence ID only where it demonstrates the applicable criterion; repeat independently when needed. |
| A role priority is a new prerequisite or required project | The matrix is guidance; original tree and rubric own requirements. |

### 9.1 Completion checklist

- [ ] Explain the five readiness levels and why Stage 1 is foundational.
- [ ] Identify all 14 disciplines and the common seven-module sequence.
- [ ] Explain the primary and adjacent role and their shared/distinct tasks.
- [ ] Map three representative tasks to exact existing lesson/project paths and evidence requirements.
- [ ] Record prerequisite gaps, safety boundaries, platform constraints and resource limits; do not invent achievements.
- [ ] Identify relevant downstream curriculum and at least one capability that is explicitly deferred.
- [ ] Record the role-map component of G7 in the progress tracker; do not claim other gates automatically passed.
- [ ] Revisit after the integrated capstone using actual accepted evidence and the original readiness checklist.

The first downstream programming discipline after Stage 1 is `02-Python Programming & DSA/`, subject to the applicable progression requirements. Later role-specific Linux capabilities are revisited in their original engineering roadmaps. The final file of this overview module is the [module README](../README.md), which provides central navigation. Begin Module 01 only after the applicable orientation, prerequisite and safety/admission decisions; theory may continue when safe while a live blocker remains, but dependent live activities must wait for admission.
