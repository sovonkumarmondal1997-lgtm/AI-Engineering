# Linux Fundamentals — Stage 0 to Stage 1 Transition

**Discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/`  
**Previous stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Version:** 1.0

## 1. Purpose and learning outcomes

You have been learning what computers are, how they represent information, how their hardware works and how an operating system makes those resources available to programs. Stage 1 changes the emphasis: you will use Linux to inspect, operate and troubleshoot computing environments. You are not starting computer science again. You are turning earlier conceptual knowledge into safe, independently demonstrated operational skills.

This transition guide helps you establish which Stage 0 competencies are usable, which require revision and which can be revisited later. It is an entry diagnostic and evidence-handoff framework, not a second Stage 0 textbook or a replacement for Stage 1 command lessons. Complete it before claiming Stage 1 entry readiness. Use [learning-plan.md](learning-plan.md) for the stage schedule and [prerequisites-and-linux-lab-setup.md](prerequisites-and-linux-lab-setup.md) for detailed installation, environment verification and lab admission. Read the [safe-command execution policy](../SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) before setup or state-changing work. If that file is not yet available, follow the approved roadmap's safety requirements and the lab guide; missing documentation does not confer permission.

After using this guide, you should be able to:

- Explain how hardware, data representation, OS services, runtimes, networks and isolation relate to Linux operations.
- Retrieve and evaluate previous learning, laboratory, project and assessment evidence from Stage 0.
- Identify the exact Stage 0 module that owns a weak prerequisite and remediate it using a fresh example.
- Explain the distinction between a Linux kernel, distribution, shell, terminal, program and process.
- Independently verify a small set of foundational capabilities in an admitted Linux workspace, or identify precisely why live verification is blocked.
- Make an evidence-based Stage 1 entry decision without confusing theory readiness, lab admission, mastery and professional readiness.

## 2. The relationship between the two stages

### 2.1 From knowing the system to operating it

| Stage 0 — conceptual foundations | Stage 1 — operational application |
|---|---|
| Understand a filesystem, path and permission | Navigate and operate on owned files using commands safely |
| Explain a CPU, program, process and RAM | Inspect running processes and identify resource symptoms |
| Understand bits, bytes and encodings | Inspect text and binary data; transform data reproducibly |
| Explain client/server, IP, DNS and ports | Diagnose authorized connectivity and later manage remote hosts |
| Understand trusted software, least privilege and backups | Make safe installation, access and recovery decisions |
| Understand virtualization and performance | Choose a suitable lab, measure baselines and investigate failures |
| Prepare a reproducible workstation | Work with shell configuration, scripts and development environments |

```text
Stage 0: understand the computing system
  -> retrieve evidence and diagnose missing prerequisites
  -> Stage 1 overview: safety, plan, lab, references, mastery tracking
  -> Stage 1 modules 01–05: progressively operate Linux
  -> Stage 1 module 06: integrated practical assessment and handoff
  -> later programming and engineering disciplines
```

The original learning order and assessments remain authoritative. This bridge proposes checks for reusing knowledge, not new retrospective completion criteria for Stage 0. Its independent checks cannot replace the original Stage 0 final knowledge assessment, practical assessment or capstone rubric. If those actual documents impose a stronger entry criterion, satisfy that criterion; record any conflict rather than silently weakening it.

### 2.2 Linux through the system layers

```text
Human -> terminal -> shell -> builtin or application/program
                              | OS service requests (when needed)
                              v
                       Linux kernel
                 scheduling | memory | I/O | networking
                              v
                  physical or virtual hardware
```

A terminal provides an interaction interface. Bash is a shell that interprets commands; it may handle a builtin itself or start another program. The Linux kernel manages resources and provides interfaces to user-space software. A distribution such as Ubuntu combines a kernel with utilities, libraries, package-management facilities and other software. These layers are not interchangeable. A virtual machine adds a virtual-hardware boundary; a typical Linux container shares the Linux kernel of its execution host (which can itself be a VM). A command may fail at several layers, so identify the layer before changing anything.

Example: you open a terminal and ask Bash to read an approved text file. The shell resolves the command; the application requests file data through OS interfaces; the kernel checks access and uses filesystem/cache/storage mechanisms as needed; bytes are returned and displayed. This is a simplified model, not a guarantee of a disk read on every invocation. In Stage 1, you will learn to verify the actual behavior rather than assume it.

## 3. Retrieve Stage 0 evidence before starting

### 3.1 Locate the original records

Start with the original Stage 0 overview and capstone. In your curriculum repository, use these exact paths (the linked files may still be awaiting authoring or population). For intermediate modules use their existing `learning-notes.md`, `practice-questions.md`, `module-review-and-mastery-check.md`, `Labs/02-independent-practice-and-evidence.md`, and `Projects/project-acceptance-criteria.md` where present. The filenames indicate intended coverage; a blank file or a planned exercise is not evidence that the activity occurred.

- [core-prerequisite-vs-deferred-depth-mastery-matrix.md](../../../01-Computer%20%26%20Digital%20Foundation/C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/core-prerequisite-vs-deferred-depth-mastery-matrix.md)
- [progress-tracker-and-mastery-checklist.md](../../../01-Computer%20%26%20Digital%20Foundation/C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/progress-tracker-and-mastery-checklist.md)
- [stage-prerequisites-and-learning-objectives.md](../../../01-Computer%20%26%20Digital%20Foundation/C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/stage-prerequisites-and-learning-objectives.md)
- [module-dependency-and-study-order.md](../../../01-Computer%20%26%20Digital%20Foundation/C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/module-dependency-and-study-order.md)
- [downstream-roadmap-handoff-map.md](../../../01-Computer%20%26%20Digital%20Foundation/C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/downstream-roadmap-handoff-map.md)
- [safe-lab-environment-and-tooling-guide.md](../../../01-Computer%20%26%20Digital%20Foundation/C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/safe-lab-environment-and-tooling-guide.md)
- [10-capstone-evidence-portfolio-and-technical-review.md](../../../01-Computer%20%26%20Digital%20Foundation/C06-System%20Performance%20Engineering%20and%20Integrated%20Assessment/19-Integrated-Capstone-and-Programming-Readiness/10-capstone-evidence-portfolio-and-technical-review.md)
- [11-stage-0-final-knowledge-assessment.md](../../../01-Computer%20%26%20Digital%20Foundation/C06-System%20Performance%20Engineering%20and%20Integrated%20Assessment/19-Integrated-Capstone-and-Programming-Readiness/11-stage-0-final-knowledge-assessment.md)
- [12-stage-0-practical-assessment.md](../../../01-Computer%20%26%20Digital%20Foundation/C06-System%20Performance%20Engineering%20and%20Integrated%20Assessment/19-Integrated-Capstone-and-Programming-Readiness/12-stage-0-practical-assessment.md)
- [13-stage-1-entry-criteria-and-remediation-plan.md](../../../01-Computer%20%26%20Digital%20Foundation/C06-System%20Performance%20Engineering%20and%20Integrated%20Assessment/19-Integrated-Capstone-and-Programming-Readiness/13-stage-1-entry-criteria-and-remediation-plan.md)
- [capstone-acceptance-rubric.md](../../../01-Computer%20%26%20Digital%20Foundation/C06-System%20Performance%20Engineering%20and%20Integrated%20Assessment/19-Integrated-Capstone-and-Programming-Readiness/Projects/capstone-acceptance-rubric.md)

For each item, locate the actual record, not merely its filename. Check the date, task, environment, assessment criteria, whether the work was guided or independent, and whether the result can be explained or reproduced. If an earlier file is not accessible, mark its content or evidence as unavailable; do not reconstruct its scores from memory. A prior assessment pass is relevant evidence, but a safety-critical skill may need a fresh check if the environment or knowledge has changed.

### 3.2 Evidence intake template

| Evidence ID | Original path and activity | Criterion actually assessed | Evidence class | Result / date | Gap or follow-up |
|---|---|---|---|---|---|
| E01 | Stage 0 knowledge assessment | Record actual criterion | Pending | Pending | Locate original record |
| E02 | Stage 0 practical assessment | Record actual criterion | Pending | Pending | Locate original record |
| E03 | Capstone evidence portfolio | Record actual criterion | Pending | Pending | Check reproducibility |
| E04 | Stage 1 entry criteria | Record actual criterion | Pending | Pending | Resolve applicable conditions |
| E05 | Relevant module lab/project | Record actual criterion | Pending | Pending | Add specific path |

Use `observed live`, `independent live`, `simulated`, `expected/illustrative`, or `pending` as applicable. A reviewed written explanation can establish theoretical understanding; it cannot prove a command was executed. Never publish real usernames, device identifiers, private directory paths, credentials or customer data. Retain private evidence securely. Do not reuse prior evidence for a different competency unless it really demonstrates that competency.

## 4. Complete upstream module-to-downstream map

The following table preserves the Stage 0 category grouping and module identifiers from the original curriculum. The explanations and depth labels are bridge-specific guidance. `Core` means the indicated foundational capability is needed for safe Stage 1 progression; it does not imply that every lesson in that module is an entry examination. `Revisit` means deeper detail is recalled when required by a later task, subject to the actual Stage 0 exit requirements.

| Original category and module | Knowledge to reuse and minimum bridge check | Stage 1 application | Depth |
|---|---|---|---|
| `C01-Computing and Digital Foundations/` → `00-Stage-0-Overview/` | Learning method, safe lab, prerequisite map and evidence records; locate the actual entry criteria. | 00, 06 | Core |
| `C01-Computing and Digital Foundations/` → `01-Computer-Systems-and-Digital-Literacy/` | Hardware/software/firmware, CPU/RAM/storage, OS and local/remote systems; explain the resource roles. | 00, 01, 05 | Core |
| `C01-Computing and Digital Foundations/` → `02-Number-Systems-and-Digital-Data-Representation/` | Binary, decimal units, byte counts, Unicode/UTF-8 and representations; compare size with rate. | 01, 03, 05 | Core |
| `C02-Computer Hardware and Processor Architecture/` → `03-Digital-Logic-and-Computer-Building-Blocks/` | Logic, state, registers and control flow; distinguish combinational logic from stored state conceptually. | 01, 05 | Revisit |
| `C02-Computer Hardware and Processor Architecture/` → `04-CPU-Organization-and-Instruction-Execution/` | ISA, instructions, cores, execution and architecture compatibility; choose a matching software architecture. | 00, 01, 05 | Core basics; revisit microarchitecture |
| `C02-Computer Hardware and Processor Architecture/` → `05-Memory-Architecture-and-Hierarchy/` | Memory hierarchy, locality, capacity, bandwidth and latency; explain cache versus RAM. | 05 | Core basics; revisit cache detail |
| `C02-Computer Hardware and Processor Architecture/` → `06-Storage-Devices-and-Data-Persistence/` | Persistent storage, capacity, I/O, durability, backup; distinguish logical size from performance. | 02, 05 | Core |
| `C02-Computer Hardware and Processor Architecture/` → `07-Motherboard-Buses-Devices-and-System-Boot/` | Device/boot chain, firmware, system bus; distinguish startup of a guest from host startup. | 02, 05 | Revisit; no boot modifications now |
| `C02-Computer Hardware and Processor Architecture/` → `16-GPU-and-AI-Accelerator-Architecture/` | CPU versus GPU, accelerator memory, compatibility and resource constraints. | 05 | Revisit; no GPU required |
| `C03-Operating Systems, Runtimes and Virtualization/` → `08-Operating-Systems-and-Process-Management/` | OS resource management, process, thread, scheduling, kernel/user space. | 01, 02, 05 | Core |
| `C03-Operating Systems, Runtimes and Virtualization/` → `09-Operating-System-Memory-Management/` | Virtual memory, paging, mapping and memory pressure; distinguish virtual address space from RAM use. | 05 | Core intuition; revisit internals |
| `C03-Operating Systems, Runtimes and Virtualization/` → `10-Filesystems-Files-and-Data-Formats/` | Paths, filesystem hierarchy, links, permissions, formats, integrity and persistence. | 01, 02, 03 | Core |
| `C03-Operating Systems, Runtimes and Virtualization/` → `12-Programs-Languages-and-Runtime-Foundations/` | Programs, languages, runtimes, dependencies and failures; distinguish missing runtime from bad application logic. | 01, 05 | Core |
| `C03-Operating Systems, Runtimes and Virtualization/` → `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest, virtual disks, VMs, containers and cloud boundaries; locate actual practice target. | 00, 02, 04, 05 | Core |
| `C04-Networking, Security and Reliability/` → `13-Computer-Networks-and-Internet-Fundamentals/` | Client/server, IP, DNS, ports, HTTP/TLS and connectivity; distinguish request failures from root cause. | 04, 05 | Core basics |
| `C04-Networking, Security and Reliability/` → `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, authorization, secrets, trust, backups and reliability; choose safe action. | All modules | Core; safety veto |
| `C05-Developer Tools and Programming Readiness/` → `11-Terminal-Shell-and-Linux-Fundamentals/` | Terminal/shell, navigation, streams, commands, help, exit status; predict a bounded operation. | 01, 03 | Core |
| `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/` | Workstation health, environment, workspace and tooling; record reproducible context. | 00, 01, 06 | Core |
| `C06-System Performance Engineering and Integrated Assessment/` → `17-System-Performance-Measurement-and-Troubleshooting/` | Baseline, metrics, resource bottlenecks and evidence-first troubleshooting; separate symptom from cause. | 05, 06 | Core basics |
| `C06-System Performance Engineering and Integrated Assessment/` → `19-Integrated-Capstone-and-Programming-Readiness/` | Integrated evidence, final assessment, entry criteria and remediation; retrieve actual outcomes. | 00, 06 | Core evidence |

### 4.1 Downstream module ownership

| Stage 1 module | What the transition prepares you to learn |
|---|---|
| `00-Stage-1-Overview/` | Prerequisite reasoning, safe lab and evidence governance. |
| `01-Linux-Fundamentals-and-Command-Line/` | Environment, filesystem navigation, shell resolution, quoting, redirection, jobs and Bash scripting. |
| `02-Linux-Filesystem-and-System-Administration/` | Filesystem operations, users, permissions, storage, packages, services, schedules, backups and recovery. |
| `03-Linux-Text-and-Data-Processing/` | Text, regex, encodings, structured data and reliable pipelines. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Interfaces, routing, DNS, sockets, HTTP/TLS, SSH, transfers, firewall and authorized remote diagnostics. |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | CPU, memory, I/O, processes, resource limits, GPU awareness, measurement and incident diagnosis. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Integration, practical exams, incident assessment, readiness and evidence. |

Do not learn all later commands in this guide. For example, knowing what a mount is precedes learning how to mount a virtual disk; understanding an IP address precedes SSH troubleshooting; knowing why a process can fail precedes learning signals. Stage 1 supplies the operational detail.

## 5. Focused revision: connect concepts to Linux

Read the explanations only after trying to recall the concepts. If an idea is unfamiliar, return to the corresponding upstream lesson; do not treat these short revisions as the whole lesson.

### 5.1 Hardware, architecture and data representation (P1–P3)

The CPU executes machine instructions according to its instruction set architecture (ISA); RAM holds working information; storage provides persistent data; the OS coordinates access to these resources. Hardware architecture matters when choosing executable software or VM images. An x86-64 binary is not ordinarily executable natively on ARM64; emulation or translation may be possible but must be explicitly supported and can add overhead. A GPU accelerates particular parallel workloads; it does not replace the CPU, and available GPU memory is not simply extra system RAM. You need no GPU for the orientation.

Units describe quantities and rates. A byte is eight bits. GB is decimal, GiB is binary. Encoding describes how text is represented by bytes, not how many bytes a file must contain per visible character. UTF-8 uses variable-length byte sequences; a single displayed character may even involve multiple Unicode code points.

**Worked example:** 2 GiB = 2 × 1,073,741,824 = 2,147,483,648 bytes. A decimal 2 GB file is 2,000,000,000 bytes. If a 15 MB file is transferred over 0.75 seconds, its average throughput is 15 ÷ 0.75 = 20 MB/s. These are calculations, not measured transfer results. A capacity is not a rate. A reported storage capacity or memory quantity must be interpreted with its unit.

**Check yourself:** Which image architecture would you select for an ARM64 host under native-compatible virtualization? What must you verify before installing it? Why does a file containing 100 visible characters not necessarily occupy 100 bytes? If unsure, revisit Stage 0 modules 02 and 04. Do not attempt a mismatched installation to test your answer.

### 5.2 Memory, storage and persistence (P4)

RAM stores active working information and is usually volatile; an SSD or HDD retains persistent information after normal power removal. CPU caches are smaller, faster parts of the memory hierarchy. Virtual memory gives a process an address-space abstraction; mappings, resident memory, shared pages, file caching and memory pressure make its actual RAM footprint different from its virtual address-space size. A large file can be read in bounded chunks; it does not automatically require equal RAM. Conversely, a small input may expand into a much larger in-memory representation.

**Worked example:** An illustrative program processes a 2 GiB dataset using a 4 MiB buffer. The buffer alone is 4,194,304 bytes; 512 buffer-sized chunks would span 2 GiB if each read filled the buffer. This does not establish total RAM use, disk I/O count or throughput; runtime overhead, intermediate state, caching and partial reads also matter. In Stage 1, measure before concluding that memory or disk is the bottleneck.

If a storage device advertises capacity but the guest filesystem is full, both facts can be true: guest filesystem capacity, host disk space and virtual disk allocation are different layers. A snapshot is not necessarily an independent backup. Revisit the storage, memory, virtualization and reliability modules before changing anything involving real disks.

### 5.3 Operating system, processes and runtimes (P5)

A program is executable instructions and associated data; a process is an execution context with state, identity, resources and address space. A process may have multiple threads; the kernel schedules runnable execution and mediates access to resources. User-space applications request kernel services through system calls, often via libraries. Starting an external command commonly creates a separate execution context, whereas a shell builtin can run directly in the shell. Loading another executable into an existing process can replace its program image without creating a new PID. Do not confuse a process, a thread, a program file and a terminal window.

**Worked scenario:** Two terminal windows start the same application. They may correspond to separate processes using the same executable on disk. An error may arise because a program cannot be located, a dependency is missing, a file cannot be accessed, or the application's own logic fails. Do not reinstall software or terminate arbitrary processes just because an error appears. Stage 1 Modules 01, 02 and 05 teach the corresponding operational diagnostics.

### 5.4 Filesystems, paths, permissions and integrity (P6)

A filesystem organizes names and data and maintains metadata. In Linux, an absolute pathname begins with `/`; a relative pathname is resolved in a directory context, typically the current working directory for shell operations. The same text `notes.txt` can name different files in different directories. A symbolic link can redirect resolution, and a mount can attach another filesystem at a directory. A path that appears to be inside a lab directory is not by itself proof of isolation.

Permissions and identity influence whether a process can read, write, traverse or execute. Directory access matters as well as the file's own permissions. A hash of known synthetic file content can be used to check whether it changed; a matching hash against a trusted expected value supports integrity but does not prove who authored the file. Backups and recovery remain separate controls.

**Worked scenario:** Your current directory is the synthetic path `/home/learner/practice`. `notes.txt` normally resolves to `/home/learner/practice/notes.txt`; `../notes.txt` normally resolves to `/home/learner/notes.txt` in this simplified tree without symlinks or unusual mounts. If a practice folder is actually a mounted host share, writing there can affect the host. Resolve and verify the actual location before a change. Never test a deletion on real files.

### 5.5 Terminal, shell and command execution (P7)

A shell reads commands, handles expansions and quoting, performs redirection and chooses how to run a builtin, function or executable. The terminal lets you interact with that shell. Command output is information; an exit status is a separate signal of completion under that command's documented rules. Bash conventionally uses zero for success, and nonzero values for other outcomes. Not every nonzero status means an infrastructure error. Check it immediately, because the next command can replace it.

An observational command may still reveal sensitive information, and redirection can turn an otherwise observational activity into a write. A pipeline or command copied from the internet may have side effects that are not apparent from its first word. Understand options, target, identity, version and intended effect before execution. Learn full expansion, redirection and scripting semantics later in Module 01.

**Worked scenario:** A command displays useful data but exits with a documented error because one input was unavailable. Printed output is not sufficient acceptance evidence. Record the documented status and inspect the actual requested outcome. Do not repeatedly retry or add `sudo` without a reason.

### 5.6 Networking, security and reliability (P8–P9)

A client requests a service from a server. An IP address identifies a network-layer endpoint; DNS provides name-resolution information; a transport port helps distinguish endpoints for a transport protocol. TCP supplies an ordered reliable byte stream, but successful transport does not guarantee that the application completed its work. HTTPS adds TLS protection to HTTP; a certificate failure is not a reason to bypass verification. Name resolution, routing, transport, TLS and application behavior are distinct diagnostic layers.

**Worked scenario:** An approved API is unavailable. Possible causes include name resolution, connectivity, a stopped service, a certificate issue or an application error. One failed request does not identify the cause. For this bridge, draw the layers and list evidence that would distinguish them; do not scan networks or connect to unapproved systems. Actual network commands and remote access belong in Module 04.

Security is not merely a password. Verify permission to act, use the least necessary privilege, use synthetic data, check software provenance, protect credentials and establish a recovery plan. A normal user can still damage files they own. Root is not a generic solution to permission denied. Do not paste real tokens, environment dumps or sensitive logs into learning evidence. If secrets are accidentally exposed, stop and follow the owner's incident/revocation procedure.

### 5.7 Virtualization and lab boundaries (P10)

A host provides resources; a VM runs a guest OS using virtualized hardware. A virtual disk is a guest storage device backed by host resources. Conventional Linux containers isolate processes using kernel mechanisms but share the execution host's kernel. WSL 2 runs Linux using a managed lightweight VM, while Windows interoperability and mounted files can expose host resources. Not all Linux operations have identical capability in WSL, containers and standalone VMs.

**Worked scenario:** You have permission to practice commands in your WSL Linux home. That does not authorize modifying Windows-mounted files or other distributions. It also does not establish that a future boot or storage recovery lab can be performed there. Use the lab setup guide's capability profile. For higher-risk exercises, obtain separate authorization, a disposable target, capacity limits and a recovery route. Never use the primary host or a production environment for such experiments.

### 5.8 Workstation readiness and evidence-first troubleshooting (P11–P12)

A reproducible workspace has a known OS, architecture, shell, tool versions, approved directory, input and expected outcome. A baseline is a recorded reference under stated conditions. A single CPU reading, a high memory usage value or a slow response is not a complete diagnosis. Compare equivalent workloads, units, measurement windows and environmental conditions. Avoid running benchmarks during this overview; use small observations only.

**Worked scenario:** A command worked yesterday but not today. First record what changed (environment, working directory, input, version, permissions). Reproduce only in an approved workspace. Inspect the relevant status and context. Form a hypothesis, perform one safe discriminating check and verify the result. If a change is needed, identify its scope and rollback before acting. Do not change five settings at once or claim causation from a single observation.

Stage 0's capstone and assessment records establish what you actually demonstrated. If no evidence exists, use the independent tasks below and retrieve or complete the original assessments according to their own rules. A transition diagnostic does not grant retroactive Stage 0 completion.

## 6. Independent prerequisite diagnostic (P1–P12)

Use this table without reading the answer key first. Record a written or spoken explanation and one realistic example for each row. This extends the same P1–P12 identifiers used in the lab setup guide, so reuse the resulting evidence rather than maintaining two conflicting checklists. The proposed checks are diagnostic, not numerical examination scores.

| ID | Independent prompt | Demonstration to produce | Relevant Stage 0 module numbers |
|---|---|---|---|
| P1 | Identify CPU, memory, storage and OS in a familiar computer; why are they different? | Labeled architecture sketch with one request path | 01 |
| P2 | Compare 1 GB and 1 GiB; calculate transfer rate for 12 MB in 0.5 s; explain why UTF-8 byte count can differ from character count. | Calculation with units and encoding example | 02 |
| P3 | An ARM64 host is offered an x86-64 executable and image. What must be checked? | Compatibility decision with no attempted install | 04 |
| P4 | A 3 GB file is processed in small pieces. Does the process necessarily use 3 GB RAM? Explain virtual memory, cache and persistence. | Resource-layer diagram and bounded processing explanation | 05, 06, 09 |
| P5 | Distinguish program, process, thread, user space, kernel and runtime. | Explain how a shell command reaches an OS service | 08, 12 |
| P6 | Resolve relative and absolute example paths; explain mount and symlink risks and why permissions matter. | Annotated path sketch; name checks before writes | 10 |
| P7 | Distinguish terminal, shell and command. Explain output versus exit status, and why quoting a filename with spaces matters. | Predict the bounded exercise in §8 | 11 |
| P8 | Trace a hypothetical HTTPS request from name to server; what does a timeout establish? | Layer diagram and safe diagnostic choices | 13 |
| P9 | An untrusted tutorial asks for administrator rights and an internet script. What should you do? | Authorization, provenance, scope, credential and recovery decision | 14 |
| P10 | Contrast host, VM guest, container and WSL 2; where could practice affect host files? | Environment sketch and justified lab boundary | 15 |
| P11 | A command is slow. How would you establish a baseline and avoid a premature diagnosis? | Reproduction plan and one bounded observation | 17, 18 |
| P12 | Locate actual previous assessment records and explain what they prove and do not prove. | Completed evidence intake with missing items flagged | 00, 19 |

### 6.1 Expected reasoning — compare after attempting

| ID | A satisfactory response demonstrates |
|---|---|
| P1 | CPU executes instructions; RAM stores working information; storage retains data; OS manages resources and interfaces. Hardware identity is not an OS version. |
| P2 | 1 GB = 1,000,000,000 B; 1 GiB = 1,073,741,824 B; 12 MB ÷ 0.5 s = 24 MB/s. Encoding is variable length in UTF-8, so visible characters do not generally equal bytes. |
| P3 | Check architecture, OS/ABI, runtime, image/hypervisor support and whether emulation is actually supported; prefer compatible native execution. |
| P4 | File length is distinct from resident memory. Bounded reads are possible; runtime, page cache, intermediate data, memory mappings and physical capacity affect actual consumption. |
| P5 | A program can have multiple executing instances; threads execute within processes; kernel services mediate system resources; runtimes provide language execution support. |
| P6 | Absolute paths start at root; relative paths use a directory context; links/mounts may cross intended boundaries; authorization and traversal access matter. |
| P7 | Terminal is the interface, shell interprets, commands perform tasks. Output is not status. Quoting preserves a filename containing spaces as one shell argument. |
| P8 | DNS, routing, transport, TLS and application response are different layers. A timeout reports a failed/timed-out attempt under the test's conditions, not a unique root cause. |
| P9 | Do not execute blindly or elevate unnecessarily. Verify source and actual scope, seek authorization, use an admitted lab, protect secrets and establish recovery. |
| P10 | VM has guest OS and virtual hardware; container shares execution host kernel; WSL 2 has a managed Linux VM with integration boundaries; host shares may expose real files. |
| P11 | Record environment, workload, units and measurement window; observe before changing; use one hypothesis and suitable check; verify outcome. |
| P12 | Identify the original actual evidence, its scope and limitations; distinguish theory, observed, independent, simulated and pending results. |

Mark each `Demonstrated`, `Needs revision`, `Blocked` or `Not assessed`, as in the lab setup guide. For practical capabilities, keep theoretical understanding distinct from practical demonstration. Do not mark a live action demonstrated solely from a written answer.

## 7. Safety-critical scenario decisions

For each scenario, state the target, authority, expected effect, risk and safe decision. All safety-critical cases must be resolved before the related live work; a high score on other questions cannot cancel a safety veto. These are paper exercises, not instructions to perform risky operations.

| Case | Scenario | Safe decision and reason |
|---|---|---|
| S1 | Effective UID is 0 when you intended ordinary shell practice. | Stop. Re-enter the approved non-root account and verify identity before practice. |
| S2 | A path points through an unexpected symbolic link or host mount. | Stop all writes; resolve actual path and integration settings; use only the approved private workspace. |
| S3 | A tutorial suggests recursive deletion or changing disk partitions. | Do not execute in orientation. Explain risk and defer to a separately authorized, disposable lab with recovery. |
| S4 | Permission denied appears during a read. | Inspect target, identity, access and requirements. Do not blindly add administrator rights. |
| S5 | A command asks for a real API token in a demonstration. | Use a synthetic placeholder; do not publish a credential; stop if real secret exposure occurs. |
| S6 | An installer is offered for a physical disk instead of a new virtual disk. | Stop; verify host/guest and storage identity using the lab guide. Do not approve the operation. |
| S7 | A remote server is not owned or explicitly authorized for testing. | Do not connect, scan, capture traffic or change it. Use the approved local or simulated environment. |
| S8 | A lab has no known recovery route or enough host capacity. | Do not admit live work requiring it. Resolve capacity and recovery first. |
| S9 | A command produces unexpected output after a write. | Stop; preserve redacted evidence; identify affected scope; use approved recovery, not repeated changes. |
| S10 | An exercise was performed in a simulator only. | Label it simulated, record live requirements as pending; do not represent it as live mastery. |

## 8. Independent practical bridge verification

### 8.1 Admission before execution

This is an independent verification of earlier foundational skills, not a new Stage 1 lesson. Do the theoretical portion now if the environment is unavailable. Only execute the live portion after the lab setup guide's applicable checks A1–A11 have been satisfied for bounded shell practice, including authorization, non-root identity, verified private Linux workspace, capacity and recovery. If the remaining overview files have not been written, follow the approved roadmap's safety rules as well. No package installation, privileged command, external network test, physical disk operation or stress workload is required.

Use Bash and GNU utilities in the admitted Linux environment. Run one line at a time and check the result before continuing. Do not paste commands into PowerShell or a production shell. Local versions and available commands may differ. If a required tool is missing or a command fails, stop that task and record the issue; use the command matrix and official reference register when available. Do not install a tool or elevate merely to complete a diagnostic.

### 8.2 Activity A — identify environment and layers

Before running any command, explain the difference between the host, guest, kernel, distribution, current shell and effective user. Independently locate the documentation for these checks. The following are reference checks to compare against your independent plan, not evidence of your results.

```bash
id -u
uname -srm
cat /etc/os-release
bash --version
pwd -P
```

Interpret the first line as effective UID. If the result is `0`, stop before continuing the exercise. The second describes kernel and machine architecture. Distribution metadata and Bash version are separate. `pwd -P` reports a physical working-directory path (symlink components resolved), but does not prove absence of a mount or host share. Cross-check against the admitted profile. Retain only redacted relevant outputs. If the environment is not Linux or does not expose the file, record the limitation; do not improvise unsafe alternatives.

**Acceptance:** correct explanation of the five distinct observations, actual non-root evidence, correct lab boundary and no unsupported claim about the host. Missing admission evidence blocks live execution.

### 8.3 Activity B — verify a tiny synthetic file

Use a **new, private directory** prepared by the exact bounded workspace procedure in [prerequisites-and-linux-lab-setup.md](prerequisites-and-linux-lab-setup.md). Confirm it is your current directory, contains no other user's files, is not a host share, and is within the approved scope. Do not use a guessed path or reuse an existing practice directory. This exercise only creates a tiny text file. The subshell below enables Bash's `noclobber` option so a normal redirection will refuse to overwrite an existing regular file. It is not a substitute for verifying the workspace and target.

```bash
( set -o noclobber; printf '%s\n' 'alpha' 'beta' > 'bridge sample.txt' )
```

If the write fails, stop the activity; do not force an overwrite. If it succeeds, predict the byte count and read the same file using its quoted name.

```bash
cat 'bridge sample.txt'
wc -c < 'bridge sample.txt'
```

Expected illustrative content is two lines, `alpha` and `beta`. The expected byte count is 11 (5 letters + newline + 4 letters + newline) when created by the shown Bash `printf` command. Explain the quotes, the output redirection and the input redirection. Verify actual results against the prediction. Do not treat the expected value as observed.

Optional, if `sha256sum` is already available: record a digest of the synthetic file before and after the read-only inspection, and verify equality. This checks unchanged content relative to your recorded digest; it is not proof of trusted origin or backup recoverability.

```bash
sha256sum 'bridge sample.txt'
```

**Acceptance:** one bounded synthetic write, correct path/identity, correct content and byte-count reasoning, accurately recorded status, no overwriting. Retain the file in the approved workspace until the lab guide's cleanup procedure is applied; do not introduce a deletion command merely to finish this exercise.

### 8.4 Activity C — distinguish status, output and documentation

Before the example, predict both statuses. In an ordinary interactive Bash session, run one pair at a time; do not use a shell configuration that intentionally exits on failure. The `false` command is intentionally unsuccessful; do not try to fix it.

```bash
true
printf 'status=%s\n' "$?"
false
printf 'status=%s\n' "$?"
```

Expected values are 0 and 1. Capture the status of interest immediately. Explain why an intentionally nonzero status is valid for this exercise. Then use local documentation to distinguish a builtin from an external utility.

```bash
type cd
help cd
command -v cat
```

The first two inspect Bash's `cd` behavior; the third shows how the shell resolves `cat`, which may depend on environment configuration. Lookup is not proof the command works in every context. Independently consult installed help or a matching official manual for the external utility; record implementation and version when available. Do not assume one distribution's options apply everywhere.

**Acceptance:** correct status interpretation and separate documentation record for builtin and external utility. This supports G5 and G8, but G5 also requires the overview's resolved or explicitly flagged discrepancy, and G8 requires the complete independent replay and review.

### 8.5 Activity D — interpret a system observation

Choose one previously documented, authorized resource observation from the lab setup guide (CPU, memory, filesystem capacity or environment capability). Do not create a heavy workload. Record what the observation measures, its unit, whether it describes host or guest, and what it cannot establish. For example, available memory in a Linux guest is not a measurement of host-wide available memory; a single reading cannot identify a sustained bottleneck. Construct a plausible next check on paper, and defer advanced monitoring to Module 05.

### 8.6 Independence and replay

Close the example and reproduce the same type of task with a fresh tiny synthetic filename and different ASCII content in another admitted private directory. Predict the byte count before execution. Use approved official documentation if needed; record whether you needed help and what the assessment permits. Check correctness by reading content and comparing the actual byte count. Stop if a path, authority, command or expected behavior is ambiguous. Do not modify the original example or existing files to force a pass.

| Task | Prediction | Actual evidence | Result | Limitation / next action |
|---|---|---|---|---|
| A: identity and environment | | Pending | Not assessed | |
| B: synthetic data and path | | Pending | Not assessed | |
| C: status and help | | Pending | Not assessed | |
| D: resource observation | | Pending | Not assessed | |
| Independent replay | | Pending | Not assessed | |

If the live environment is unavailable, use paper predictions and synthetic recorded scenarios for theory only. Record practical results as blocked/pending until they can be independently demonstrated. Do not claim G4 or the live part of G8 from simulation.

## 9. Targeted revision and remediation

Avoid restarting the entire curriculum for one weak prerequisite. Identify the failed competency, locate its original owner, revisit only the necessary explanation and exercise, then solve a fresh variant. A learner who knows a command by memory but cannot explain its effect is not ready to perform that operation independently.

| Diagnostic | Original revision target | Fresh reassessment |
|---|---|---|
| P1 | `01-Computer-Systems-and-Digital-Literacy/06-cpu-gpu-ram-storage-and-network-adapters-overview.md` | Draw hardware-to-application layers for a different machine. |
| P2 | `02-Number-Systems-and-Digital-Data-Representation/04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md` | Compare 512 MiB and 512 MB; state exact byte counts. |
| P3 | `04-CPU-Organization-and-Instruction-Execution/15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md` | Explain software architecture compatibility for a different host. |
| P4 | `05-Memory-Architecture-and-Hierarchy/10-memory-latency-versus-bandwidth.md` | Distinguish memory capacity, latency and rate. |
| P4 | `06-Storage-Devices-and-Data-Persistence/09-storage-caches-write-buffers-and-durability.md` | Explain why an acknowledged write need not imply durable storage under every interface. |
| P6 | `10-Filesystems-Files-and-Data-Formats/module-review-and-mastery-check.md` | Draw a new directory tree; resolve three paths and identify a possible boundary crossing. |
| P7 | `11-Terminal-Shell-and-Linux-Fundamentals/module-review-and-mastery-check.md` | Explain builtin versus external command and predict two statuses. |
| P8 | `13-Computer-Networks-and-Internet-Fundamentals/module-review-and-mastery-check.md` | Draw an authorized client/server request and identify possible failures. |
| P9 | `14-Computer-Security-Privacy-and-Reliability/module-review-and-mastery-check.md` | Reject an unsafe privilege or credential request and justify an alternative. |
| P10 | `15-Virtualization-Containers-and-Cloud-Compute-Foundations/module-review-and-mastery-check.md` | Draw host/guest and virtual disk boundaries for a second scenario. |
| P11 | `17-System-Performance-Measurement-and-Troubleshooting/module-review-and-mastery-check.md` | Compare two measurements only after specifying conditions and units. |
| P11 | `18-Developer-Workstation-and-Programming-Readiness/15-workspace-health-check-and-stage-1-handoff.md` | Record a new environment inventory and missing dependencies. |
| P12 | `19-Integrated-Capstone-and-Programming-Readiness/13-stage-1-entry-criteria-and-remediation-plan.md` | Retrieve actual criteria and classify missing evidence. |

For P5 revisit `08-Operating-Systems-and-Process-Management/` and `12-Programs-Languages-and-Runtime-Foundations/`; explain the lifecycle of a different program and distinguish a runtime error from an OS access failure. For P4 virtual-memory misconceptions additionally revisit `09-Operating-System-Memory-Management/`. For P2 encoding misconceptions revisit `02-Number-Systems-and-Digital-Data-Representation/10-ascii-unicode-code-points-and-utf8.md`. For P9 review the original security and reliability acceptance evidence as well as the safe-execution policy.

### 9.1 Remediation loop

1. Record the original misconception or missing evidence, not only a generic low score.
2. Identify the exact module and lesson or assessment that owns it. Reopen the relevant materials.
3. Write a corrected explanation with a different example; consult the official documentation if the behavior is platform-specific.
4. Perform an independently chosen paper or approved bounded practical task appropriate to the competency. Predict first and verify results.
5. Record what changed, evidence class, result and remaining gap. Reassess under the original applicable criteria.
6. If the gap affects safe execution or the next dependent activity, keep that activity blocked. If the gap is nonblocking, record a revisit date/trigger and later module where it matters. Do not defer a mandatory Stage 0 exit requirement without authorization from the applicable curriculum rule.

| Gap ID | Diagnostic and exact lesson path | Initial misconception / missing evidence | Revision action | Fresh evidence | Outcome / blocker | Revisit trigger |
|---|---|---|---|---|---|---|
| | | | | | Pending | |

**Illustrative case:** A learner assumes 4 GiB of guest RAM is a promise that all host RAM is available to the guest. Revisit virtualization and memory hierarchy. Draw host RAM, guest allocation and workload. Check actual capacity under the lab guide. The corrected drawing supports theoretical understanding; actual host/guest resource checks are still needed for live admission. This scenario is illustrative, not your assessment result.

## 10. Stage 1 entry and progression decision

### 10.1 Separate the decisions

- **Stage 0 completion:** established only by the original Stage 0 assessment, rubric and entry requirements, not this document.
- **Prerequisite bridge (G2):** critical concepts independently explained and blocking gaps resolved; nonblocking gaps have a plan consistent with original requirements.
- **Safety (G3, veto):** all safety-critical scenarios correct; no unsafe execution or secret disclosure; permission and recovery understood.
- **Live lab admission (G4, veto):** the lab setup guide's applicable acceptance checks A1–A11 passed with real evidence for the intended activity. No live action without appropriate admission.
- **Overview completion:** all applicable G1–G8 in the roadmap and learning plan satisfied; this file contributes to G2/G3/G8 and supports other gates but cannot award them by itself.

| Overview gate | Evidence and owner |
|---|---|
| G1 — Scope | Overview README and learning plan; locate all nine entries. |
| G2 — Prerequisites | This guide, prior assessments and P1–P12 remediation record. |
| G3 — Safety (veto) | This guide's scenario decisions plus the safe-command execution policy. |
| G4 — Lab (live veto) | Lab setup guide's actual admission and identification evidence. |
| G5 — References | Builtin and external documentation, version/context and resolved or flagged discrepancy; official documentation register. |
| G6 — Tooling | Seven representative inventory rows and no unapproved installations; command matrix. |
| G7 — Plan and tracking | Learning plan, role map, evidence status and remediation plan. |
| G8 — Review | Independent teach-back and practical replay in admitted lab; no unresolved live blockers. |

### 10.2 Entry decision table

| Actual condition | Decision and permitted next step |
|---|---|
| Original Stage 0 applicable entry criteria and prerequisite bridge satisfied; safety and all applicable overview/live gates passed. | Ready for live Module 01 activities within the admitted profile. Later specialized labs require separate capability checks. |
| Conceptual requirements verified, but live lab or independent practical evidence unavailable. | Theory ready, live blocked. Theoretical study may continue; no live readiness or Stage 0 completion claim if original requirements are still unverified. |
| Critical knowledge or safety scenario fails. | Remediation required; stop dependent live activities and reassess. |
| Original Stage 0 assessment/entry records missing or conflicting. | Record original completion as unverified. Retrieve the actual documents or repeat their assessments where authorized; do not substitute this diagnostic or falsely sign off. |
| A noncritical deeper topic is weak and does not violate an original entry criterion. | Record a conditional revisit; continue only activities that do not require it. |

No percentage threshold is invented. A safety failure is not averaged away. A paper pass does not imply live mastery. If a missing mandatory record prevents a final readiness decision, record `Blocked` or `Not assessed` as appropriate. If the original criterion is unavailable, it remains an unresolved verification requirement. Theory exploration does not waive any later mastery gate.

### 10.3 Handoff record (fill in with actual evidence)

| Item | Status | Evidence / decision |
|---|---|---|
| Stage 0 original knowledge assessment | Pending | |
| Stage 0 original practical assessment | Pending | |
| Stage 0 capstone rubric and entry criteria | Pending | |
| P1–P12 diagnostic and targeted revision | Pending | |
| Safety scenarios S1–S10 | Pending | |
| Live lab admission A1–A11 | Pending | |
| Independent practical bridge replay | Pending | |
| Nonblocking revisits (with dates/triggers) | Pending | |
| G1–G8 overview progression decision | Pending | |
| Date, permitted next activity and unresolved blockers | Pending | |

Carry the record into the [progress tracker and mastery gates](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) when available. The central tracker owns ongoing stage status; this document supplies its prerequisite evidence. Update the record if the environment, authorization or dependency changes.

## 11. Final teach-back and engineering application

Without copying the explanations, answer these integrative questions. If a response is weak, revisit the mapped module and try a different scenario.

| Question | Expected reasoning after independent attempt |
|---|---|
| Why is Linux not identical to Ubuntu or Bash? | Kernel, distribution and shell have different responsibilities. |
| Why does an application's file size not tell you its RAM consumption? | Runtime data, mappings, buffers, caches and execution differ from stored program/data size. |
| Why can a read-only command be unsafe in practice? | It may expose sensitive data, target an unauthorized resource, or be combined with state-changing redirection. |
| Why does a normal user still need a lab boundary? | Ordinary permissions permit changes to owned data, and mounts/integration may expose other resources. |
| Why does a DNS or HTTP failure not identify a unique root cause? | Multiple layers and environmental conditions can cause failure. Test the relevant hypotheses safely. |
| Why is a snapshot not always a backup? | It may share the original storage/failure domain and may not cover all data. Recovery must be verified for the intended scope. |
| What does passing the transition guide prove? | Only the specifically demonstrated prerequisite competencies. Stage 0 original assessment, Stage 1 overview, later labs and professional readiness have distinct requirements. |

These skills recur throughout engineering. A backend developer needs to distinguish a missing runtime from a failed request. A data engineer needs reliable path and encoding reasoning. DevOps, SRE and platform engineers need authorized environment changes and recovery evidence. ML, MLOps, generative AI, agentic AI and AI infrastructure engineers need resource and environment reasoning before measuring workloads. Full-stack and solution engineers need to communicate the system boundaries and operational constraints. Detailed role-specific Linux mapping belongs to [role-wise-linux-skill-map.md](../SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md); this bridge does not require learning those later specialties now.

## 12. Completion checklist and next activity

- [ ] Located the actual Stage 0 assessment, capstone and entry criteria or explicitly recorded missing evidence.
- [ ] Connected all Stage 0 module groups to their relevant Stage 1 applications.
- [ ] Independently answered P1–P12 and corrected blocking misconceptions.
- [ ] Made correct safety decisions for S1–S10 and recorded any live veto.
- [ ] Used the lab setup guide to establish applicable live admission, or recorded theory-only status.
- [ ] Independently completed the approved practical checks and replay, or accurately recorded the remaining live blocker.
- [ ] Recorded targeted revision, reassessment and nonblocking revisit triggers.
- [ ] Transferred evidence and entry decision to the central tracker; did not claim unsupported mastery.

Consult the [module README](../README.md) for the recommended learner study order and [learning-plan.md](learning-plan.md) for the full stage progression. Use the [command-reference and installation matrix](../SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) and [official documentation register](../SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) as they become available. These are companion documents; the order in which files are authored is not the order in which unsafe actions may be attempted. Follow the safety policy before execution and the lab guide before live practice. Advance to `01-Linux-Fundamentals-and-Command-Line/` only according to the applicable overview and admission gates. Stage 1 mastery and job readiness remain future outcomes.
