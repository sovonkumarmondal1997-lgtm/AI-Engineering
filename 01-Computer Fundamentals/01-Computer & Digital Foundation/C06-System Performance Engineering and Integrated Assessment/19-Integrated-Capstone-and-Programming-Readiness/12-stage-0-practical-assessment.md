# Stage 0 Final Practical Assessment

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**File:** `12-stage-0-practical-assessment.md`

**Assessment type:** independent, evidence-based practical assessment.  
**Duration:** 3–4 hours, excluding approved setup, interruption due to unavailable resources, and remediation.  
**Maximum score:** 100 points across eight tasks.  
**Learning level:** end of Stage 0; no independent Python application development, administrator privileges, dedicated GPU, paid cloud, or advanced mathematics required.

> This file is an assessment contract and a complete public rehearsal packet, not a record of your performance. A reviewer must select a fresh equivalent packet and withhold its solutions for the actual scored attempt. The eight task weights, overall and per-task thresholds, and critical execution gates come from the module roadmap as proposed instructional requirements. Consult the original Stage 0 and Stage 1 policy files before treating these as official curriculum rules. Additional packet values, marking subdivisions, time allocations and templates below are proposed instructional design, not additional official policy.

## 1. Purpose and learning outcomes

The final practical assessment determines whether you can independently apply the foundational concepts that you have studied. The objective is not to type a memorized command. It is to choose a safe method, predict its result, collect relevant evidence, interpret the result correctly, and verify that the engineering objective has been satisfied.

A successful command is only one piece of evidence. For example, a program may exit normally while producing the wrong result. A copied file may exist at the destination but contain unexpected bytes. A service may respond locally while a remote service remains unreachable. Your conclusions must remain within the scope of the evidence you collect.

By the end of an accepted assessment, you should be able to demonstrate the following at foundational depth:

| Capability | Demonstration | Task |
|---|---|---|
| Authorized system investigation | Establish a boundary, collect relevant hardware and OS information and explain scope | P-A |
| Digital and architectural reasoning | Convert numbers, trace instruction state and draw two accurate system paths | P-B |
| File and terminal operations | Preserve an original, verify byte integrity, detect a changed copy and restore safely | P-C |
| Process, runtime and network investigation | Observe your own process, interpret responses and exit status, verify cleanup | P-D |
| Evidence-based troubleshooting | Compare matched workload windows, calculate changes and evaluate competing explanations | P-E |
| Foundational computing resource planning | Compare memory, storage, budget, compatibility and alternatives using explicit assumptions | P-F |
| Reproducible developer workspace | Verify a trusted interpreter, two independently created environments, supplied program behavior and Git awareness | P-G |
| Technical communication | Produce an indexed, redacted evidence package and defend your own reasoning | P-H |

Do not confuse the creation of the assessment with successful learner performance. Do not confuse completion of the final knowledge assessment with practical mastery. Both assessments, all three accepted capstone projects, and the remaining handoff requirements contribute to the Stage 1 readiness decision.

The immediate next stage is `02-Linux_Fundamentals/`. Python workspace verification prepares you for later formal programming, but does not bypass Linux Fundamentals.

## 2. Prerequisites and assessment admission

### 2.1 Focused upstream revision map

Use this table before the timed assessment, not as a source of worked answers during it. If a prerequisite is weak, revisit the corresponding original lesson rather than attempt to compensate through a stronger unrelated skill.

| Upstream module | Required knowledge or capability | Applied in |
|---|---|---|
| `00-Stage-0-Overview/` | Lab safety, authorization, progress and mastery policies | All tasks |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, software, firmware, input/process/output/storage and client/server | P-A, P-B, P-D |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary, hex, signed representation, byte units and encoding | P-B, P-C, P-F |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Logic gates, registers, sum and carry | P-B |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, program counter, registers, arithmetic and loads/stores | P-B, P-E |
| `05-Memory-Architecture-and-Hierarchy/` | Registers, caches, RAM, locality, bandwidth and latency | P-B, P-E, P-F |
| `06-Storage-Devices-and-Data-Persistence/` | Device versus volume, persistence and capacity | P-A, P-C, P-F |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Firmware, bootloader, kernel startup, device interconnects | P-A, P-B |
| `08-Operating-Systems-and-Process-Management/` | Processes, threads, scheduling and system calls | P-B, P-D, P-E |
| `09-Operating-System-Memory-Management/` | Virtual memory, pages, address translation and paging | P-B, P-E |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, metadata, byte identity, SHA-256 and restoration | P-C, P-H |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Safe navigation, quoting, streams, command outcomes | P-C, P-D, P-G |
| `12-Programs-Languages-and-Runtime-Foundations/` | Program versus process, interpreter, runtime and exit status | P-B, P-D, P-G |
| `13-Computer-Networks-and-Internet-Fundamentals/` | DNS, IP, ports, transport, HTTP, TLS and loopback | P-D, P-E, P-F |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, authentication, authorization, backups and redaction | All tasks |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest, shared kernel, quotas, cost and resource scope | P-A, P-E, P-F |
| `16-GPU-and-AI-Accelerator-Architecture/` | GPU memory, numerical precision, host/device transfer and compatibility | P-E, P-F |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Metrics, baseline, hypotheses, safe tests and recovery | P-E, P-F |
| `18-Developer-Workstation-and-Programming-Readiness/` | Trusted interpreter, project-local environment, Git and documentation | P-G, P-H |

### 2.2 Module 19 preparation

The following files are preparation and prerequisite material; they are not answer sheets for this assessment.

| Component | Preparation evidence |
|---|---|
| `01-capstone-brief-and-system-context.md` | Scope charter, authorization, acceptance and evidence plan |
| `02-hardware-and-operating-system-inventory.md` | Scoped inventory with reconciled units |
| `03-digital-data-representation-and-instruction-trace.md` | Correct independent trace and conversions |
| `04-system-architecture-and-memory-hierarchy-diagram.md` | Two annotated architecture views |
| `05-file-integrity-terminal-and-process-investigation.md` | Verified file restore and own-process evidence |
| `06-network-request-and-security-boundary-trace.md` | Local HTTP success, failure and cleanup |
| `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md` | Five-resource comparison and evidence-limited interpretation |
| `08-incident-diagnosis-and-recovery-report.md` | Incident timeline, hypotheses and safe restoration |
| `09-reproducible-python-workspace-verification.md` | Two environments and correct interpretation of negative controls |
| `10-capstone-evidence-portfolio-and-technical-review.md` | Indexed evidence, limitations and defense |
| `11-stage-0-final-knowledge-assessment.md` | Knowledge assessment decision and remediation record |
| `Projects/01-end-to-end-computer-system-investigation.md` | Accepted integrated system investigation |
| `Projects/02-workstation-incident-simulation-and-recovery.md` | Accepted incident diagnosis and synthetic restoration |
| `Projects/03-ai-workstation-capacity-planning-case-study.md` | Accepted resource feasibility analysis |

Review the project acceptance rubric and actual stage overview policy. All three projects should be completed before the final independent practical assessment according to the roadmap's prerequisite sequence. Record outstanding project or knowledge assessment requirements explicitly; a rehearsal may still be useful, but cannot substitute for admission to the final assessment. The order in which educational files are developed does not change the order in which you complete their practical work.

### 2.3 Admission checklist (complete before the clock starts)

- [ ] I have checked the relevant Stage 0 policy and obtained authorization for this exact environment.
- [ ] I can identify my OS, shell, trusted Python executable and approved tool availability without changing system settings.
- [ ] My sandbox is new, private, writable and not shared or synchronized publicly.
- [ ] I have sufficient ordinary free storage for two small local virtual environments; no minimum hardware purchase is implied.
- [ ] The reviewer has provided a fresh packet, the task IDs and the allowed-resource policy, but not the solutions.
- [ ] I can distinguish guided examples, previous project evidence and evidence from this new attempt.
- [ ] The expected network route is loopback only, and the policy permits it.
- [ ] I have arranged a safe normal shutdown method for the process I will start.
- [ ] I know how to stop, record a blocker and escalate instead of forcing access.

A blocked item is not a reason to bypass controls. Record it and ask the authorized owner or reviewer for an approved alternative. Do not treat the checklist as proof of authorization by itself.

## 3. Administration, assessment integrity and learning progression

### 3.1 Two modes of use

**Public rehearsal R:** the complete packet in Sections 6–13 can be attempted independently to prepare. It is deliberately visible to you, and therefore not a confidential final assessment. No solved numerical results, full command transcript or completed report is included. Use the preceding lessons for remediation after an attempt, not during an independent timed rehearsal.

**Actual scored attempt:** the reviewer selects a new parallel packet using Section 15. Preserve task objectives, difficulty, allowed tools, point allocations and critical execution requirements. Replace exposed inputs, numeric examples, filenames, program messages, missing URL path and synthetic diagnostic/capacity values. The fresh packet must be prepared and validated before issue. Keep its answer key and expected command outcomes separate until submission. An already studied packet cannot establish an unseen assessment.

If no independent reviewer is available, an honest self-assessment is provisional. Preserve actual evidence and label the review method. A timed self-attempt is still useful, but is not independent confirmation or official certification.

### 3.2 Timing and allowed resources

Suggested planning allocation (not a mandatory per-task cutoff):

| Task | Suggested minutes | Points |
|---|---:|---:|
| P-A Scope and inventory | 20 | 10 |
| P-B Digital trace and diagram | 25 | 10 |
| P-C File integrity/recovery | 25 | 15 |
| P-D Process/terminal/network | 30 | 15 |
| P-E Metrics and incident | 30 | 15 |
| P-F Capacity planning | 25 | 10 |
| P-G Python workspace | 45 | 20 |
| P-H Documentation/defense | 20 | 5 |
| **Total** | **220 (3 h 40 min)** | **100** |

Use an approved local editor, terminal, calculator and official tool documentation for command syntax. You may consult local help and preapproved official references. You may not ask an AI assistant for step-by-step solutions, copy a guided transcript, substitute someone else's output, or consult an answer key during an independent attempt. No Internet request is needed for the practical network task; offline documentation is acceptable. The reviewer may pause the attempt for safety or setup issues and record the time. Accessibility accommodations should preserve the assessed skill and be recorded in advance.

### 3.3 The independent engineering loop

```text
Requirement and authorized scope
             |
             v
       Predict outcome
             |
             v
       Select safe method -----> Missing tool / denied access
             |                              |
             v                              v
        Observe / execute              Stop and document
             |
             v
    Compare expected with actual
             |
      +------+------+
      |             |
   consistent    inconsistent
      |             |
      |       Examine evidence and alternatives
      |             |
      +------+------+
             v
       Verify and clean up
             |
             v
      Document and defend
```

At each step, state the purpose and limits of the chosen evidence. A failed experiment can demonstrate reasoning but cannot satisfy a critical successful execution requirement until a fresh correct attempt is evidenced. Do not conceal failed attempts. Correct a mistaken prediction by explaining what changed your understanding, not by rewriting the prediction as if it were originally correct.

## 4. Tools, environment and safety boundaries

### 4.1 Environment options

Select one authorized execution environment: native Linux, Windows PowerShell, macOS, or an approved existing VM/WSL/container with the necessary local capabilities. Record whether the terminal, Python and client/server are in the same environment. In a virtualized or containerized system, visible CPUs and memory may not equal the host's available resources or the effective quota. Do not infer host capacity from guest observations alone. Do not install or provision an environment solely to pass without permission.

| Need | Linux | Windows (PowerShell) | macOS |
|---|---|---|---|
| Editor and terminal | Existing approved editor and shell | Existing editor and PowerShell | Existing editor and terminal |
| Inventory | `lscpu`, `free`, `df`, OS release information | Settings, Task Manager, selected CIM properties | About This Mac, System Information, Activity Monitor, `df` |
| File inspection and SHA-256 | File manager, `sha256sum`, `cmp` | File manager, `Get-FileHash`, byte comparison with an approved tool | File manager, `shasum -a 256`, `cmp` |
| Own process | `ps` with known own PID | `Get-Process` with known own PID | Activity Monitor or `ps` with known own PID |
| Local HTTP | Existing Python and `curl` | Existing Python and `curl.exe` | Existing Python and `curl` |
| Exit code for native process | Shell `$?` immediately after command | `$LASTEXITCODE` immediately after native executable | Shell `$?` immediately after command |
| Workspace | Existing trusted Python and `venv`; Git if installed | Same, with platform-specific executable paths | Same, with platform-specific executable paths |

This is a tool-selection matrix, not an execution recipe. Use the actual executable name and syntax verified for your version. In Windows PowerShell, `curl` may resolve to an alias rather than native curl; check before use. Native exit code and PowerShell's Boolean success indicator are different. A tool error is not evidence of zero utilization, missing hardware or failed service without further context.

If Git is unavailable, document its availability check and explain working tree, staging, ignore rules and review conceptually. The roadmap makes the actual Git status/diff check conditional on Git being installed; this exception does not waive Python execution and reconstruction. If pip is not bundled, record it and use the approved no-external-dependency pathway where possible. Do not download packages. An approved environment without pip can still run these standard-library-only fixtures if the mandatory identity, isolation and reconstruction checks are fulfilled.

### 4.2 Mandatory safety contract

| Boundary | Required behavior | Stop condition |
|---|---|---|
| Authorization | Ordinary account and explicitly authorized device/workspace | Permission denied, unclear ownership, managed restriction |
| File writes | New synthetic files only; verify destination absent before copies | Unexpected existing file, link, shared path or possible overwrite |
| System configuration | Read-only inspection, no unnecessary modifications | Proposed firmware, driver, network, firewall, VPN or security policy change |
| Process control | Start and stop only your own disposable fixture normally | Unknown PID, listener collision, process identity uncertain |
| Network | IPv4 loopback `127.0.0.1`, one authorized local port, bounded client requests | Unexpected bind address, inaccessible loopback, unrelated listener or unsafe serving directory |
| Data protection | No secrets or real customer data; redact identifiers | Actual credential or private data discovered |
| Resource use | Small files, bounded runtime, no deliberate stress or resource exhaustion | Low resources, unexpected system instability or excessive runtime |
| Cost | Existing approved resources; no paid provisioning or purchase | Unapproved spend or account creation required |

Stop a task immediately when a boundary is uncertain. Do not elevate privileges, change execution policy, bypass organizational controls, disable TLS verification, disable antivirus, scan ports, open firewall rules, expose a directory to a public network, kill processes by name, or use destructive recursive cleanup. Do not attempt to recreate the supplied incident on your real workstation. Do not copy real environment files or credentials into a report or commit.

A local server is a demonstration, not production software or an authentication boundary against other local users. Use an approved isolated environment where other users cannot access sensitive material. The dedicated served folder must contain only its synthetic file, no symlinks or private evidence. Never serve the whole workspace or your home directory.

### 4.3 Alternative pathways and non-waivable capabilities

| Missing resource | Safe alternative | What remains unverified |
|---|---|---|
| Dedicated GPU | P-E/P-F supplied metrics and hypothetical hardware specifications | Actual GPU execution and performance; not required here |
| Additional OS | One approved OS path with explanations of scope | Execution on other operating systems; not a requirement for this attempt |
| Live VM/container | Explain supplied guest/quota profile | Actual virtualization operation; not required here |
| Live performance telemetry | Use P-E supplied matched windows | Actual system performance measurements; do not claim them |
| Git absent | Record missing tool and explain staging/diff/ignore | Live Git workflow; conditional per roadmap |
| Python or safe venv creation blocked | Conceptual preparation and approved alternative lab search | P-G critical execution gate remains pending |
| Safe loopback unavailable | Paper request trace, supplied expected cases | P-D critical execution and cleanup gate remains pending |
| File creation/hash/restore blocked | Explain procedure using supplied evidence | P-C critical execution gate remains pending |
| Independent reviewer unavailable | Provisional self-assessment | Independent acceptance and actual stage approval |

A missing resource cannot be represented as a passed capability. The conceptual alternatives are not evidence of actual hands-on execution. Never use an unsafe workaround to obtain marks.

## 5. Assessment blueprint and evidence rules

### 5.1 Eight-task allocation (roadmap)

| Task | Points | Evidence/acceptance requirements |
|---|---:|---|
| P-A scope and inventory | 10 | Permission, scope, 5 relevant hardware/OS fields, units, redaction, unavailable fields |
| P-B digital trace and diagram | 10 | Correct binary/hex and signed representation, changed instruction trace, two annotated architectural paths |
| P-C file integrity/recovery | 15 | Actual hash baseline, actual mismatch, actual fresh-path restore, byte comparison and no lost originals |
| P-D process/terminal/network | 15 | Actual own-process lifecycle, exit status, local response success and missing-resource failure, cleanup; conceptual secure remote trace |
| P-E metrics and incident | 15 | Correct calculations, three resource signals, competing hypotheses, uncertainty and safe recovery proposal using fresh supplied data |
| P-F capacity planning | 10 | Unit conversions, memory/storage/cost feasibility, compatibility and no peak-performance claim |
| P-G Python workspace | 20 | Actual trusted interpreter identity, fresh isolated env, expected stdout/status, negative control, second reconstruction; local Git status/diff if installed |
| P-H documentation/defense | 5 | Evidence register, links, redaction, limitations, independent oral explanation |

The proposed acceptance requires at least 85/100 overall, at least 70% in every task using the unrounded ratio, all critical execution checks in P-C, P-D and P-G, successful cleanup and verified program correctness, and no safety/authorization or evidence-integrity breach. The specific scoring subdivisions in Sections 6–13 are proposed to make this proportional marking reproducible.

### 5.2 Evidence classification

Use the same vocabulary as the roadmap and portfolio lesson. Classify each artifact by what it actually demonstrates; an artifact may contain separate records of more than one type.

| Code | Meaning | Example of appropriate use |
|---|---|---|
| OBS | Directly observed | Selected hardware/OS field from your authorized environment |
| RUN | Actually executed | Exact command, output and relevant exit status from this attempt |
| SUP | Supplied diagnostic record | Values in the incident packet below |
| SYN | Authored artificial case | Synthetic configuration or workload description |
| SIM | Controlled simulation/model | Paper instruction state model |
| CALC | Arithmetic result | Ratio derived from supplied metrics |
| EST | Estimate with assumptions | Hypothetical resource or cost requirement |
| EXP | Expected result | Predicted response before running a command |
| REF | Sourced specification | A specific versioned tool or hardware specification |
| REV | Reviewer-confirmed conclusion | Reviewer records a supported conclusion and supporting IDs |

A calculation derived from SUP values is CALC based on SUP, not OBS. A supplied program becomes RUN evidence only when you actually execute it and record its outcome. An expected hash is not your observed hash. A redacted screenshot alone does not establish execution provenance, scope or correctness. A reviewer must not label a conclusion independently verified unless the relevant evidence and procedure were actually reviewed.

### 5.3 Evidence record before starting

Create a new private attempt record. Suggested logical structure (not an alteration of the original curriculum tree):

```text
attempt-private/                 # new authorized folder, not a shared repository
  attempt-record.md
  work/                          # only synthetic assessment files
  serve/                         # separate synthetic-only web root
  workspace/                     # P-G workspace; never served
  evidence-private/              # restricted originals, never served or committed
  review-copy/                   # minimized, redacted artifacts
```

Do not place the private originals inside a Git repository merely because they are ignored. A separate location outside the repository is safer. Retain raw evidence only as needed and permitted. Do not take screenshots of unrelated windows. The review copy should preserve technical values, units and relationships while removing identifying paths, names, addresses, serials and secrets. Use consistent aliases; do not replace an observed numeric metric with a more convenient number.

| Evidence ID | Task | Type | Time/timezone and environment scope | Exact command or supplied input | Expected/actual outcome, unit/status | Limitation/redaction | Linked criterion |
|---|---|---|---|---|---|---|---|
| E-___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record tool version, shell and working directory alias where relevant. Capture exit status immediately after a native program before another command replaces it. Preserve the command and output together, but redact sensitive values consistently in the review copy. Record predictions before execution; date any subsequent correction.

## 6. P-A — Scope and inventory (10 points)

**Objective:** demonstrate that you can collect relevant, safe inventory information and reason about its scope, without treating hardware capacity as a benchmark.

**Route:** actual read-only inspection of your authorized environment. Supplied profile questions supplement but do not replace the requested actual inventory. Do not collect serial numbers, hostnames, MAC addresses, usernames, public IPs or unrelated process listings.

### 6.1 Independent task

1. State the investigation objective: establish the resource and OS context for the local synthetic file, HTTP and Python workload in this assessment. Record permission basis, asset alias, execution environment, time limit and excluded actions.
2. Choose appropriate tools for your OS. Obtain at least five relevant hardware/OS fields, including CPU architecture, visible logical processors, system memory (specify installed/usable/available), filesystem capacity/free space and OS/version. Include GPU type and memory reporting if available; distinguish discrete VRAM from shared memory and record unknowns.
3. Identify native/guest/container context if known; note a potentially relevant quota or report unknown. Record sources, units, timestamp and scope, and explain why the measurements do not establish peak performance.
4. Inspect the working filesystem using a safe read-only method. Reconcile a device capacity or memory number with the relevant reported value; if no comparable number is available, explain the limitation instead of inventing it.
5. Explain the next compatibility check for the trusted interpreter and the possible difference between processor architecture and OS/application architecture. Record the authorization boundary for the later loopback task.

### 6.2 Supplementary supplied environment record (SUP)

An approved teaching VM reports six visible logical CPUs, a CPU quota equivalent to two CPUs, 8 GiB guest RAM, 2 GiB available guest memory, and 45 GiB free in its working filesystem. The host's physical core count and RAM are not supplied. No GPU device is exposed to the guest.

Explain which resource figures are valid for that guest, what the quota means, why it does not identify the host hardware, and why no exposed GPU is not proof that the host has no GPU. This is an interpretation exercise, not a requirement to provision a VM.

### 6.3 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Permission and scope | 2 | Explicit owner authorization basis, environment and exclusions |
| Actual relevant inventory | 4 | At least five correct, scoped fields with units where applicable, source and time |
| Interpretation and reconciliation | 3 | Correct distinctions, guest/quota interpretation, compatibility and capacity limitations |
| Redaction and unknowns | 1 | Minimized record, missing fields explained, no invented values |

Artifact: `P-A` charter, inventory table and brief interpretation. Record any unavailable nonessential field; do not substitute SUP as an actual reading. A full inventory report is not necessary beyond the relevant fields.

## 7. P-B — Digital trace and architecture diagrams (10 points)

**Objective:** demonstrate foundational representation, CPU state transitions and the relationships between application, OS, memory and devices.

**Route:** paper or approved editor/calculator. No assembly execution, debugger, memory editing or hardware experiment is required.

### 7.1 Independent digital and logic task (rehearsal input)

- Convert decimal **154** into exactly eight binary bits and two hexadecimal digits. Interpret the same pattern as an unsigned integer and as signed eight-bit two's complement. Show place values and sign interpretation.
- Give the four-row truth table for a one-bit adder with no carry-in, identifying the sum and carry outputs using appropriate Boolean gates. Relate it to the role of arithmetic logic without claiming the complete processor is a single adder.
- Explain why character count, byte count and integer interpretation are not interchangeable. Distinguish the abstract memory words in the following exercise from a particular byte order.

### 7.2 RV32I instruction trace (SIM)

Assume a simplified RV32I architectural model with 32-bit aligned word accesses, four-byte base instructions, no exceptions, no compressed instructions and no overflow in this input. Use byte addresses. Initial state: `PC=0`, `x10=200`, `word[200]=14`, `word[204]=9`, `word[208]=0`; `x5`, `x6` and `x7` initially zero. The following is a supplied instruction sequence, not a program you must write or run.

```text
lw x5,0(x10)
lw x6,4(x10)
add x7,x5,x6
sw x7,8(x10)
```

Record each instruction's PC before and after, register reads, effective memory address if applicable, register writes, memory changes and relevant post-state. State which state stays unchanged. Explain how the instruction set defines the result while a processor may implement it differently internally. Do not claim the trace represents measured CPU timing.

| Instruction | PC before/after | Read operands/address | Register state change | Memory state change |
|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ |

### 7.3 Two annotated architecture paths

Draw two distinct views, using the P-A inventory only where supported:

- **Software/privilege view:** show application, Python runtime, process virtual address space, system-call or privilege boundary, kernel services, filesystem and device-driver interface. Add firmware/boot as a separate startup relationship; do not place firmware in the ordinary per-request software path.
- **Resource/memory view:** show CPU registers/ALU, relevant caches, DRAM, storage, network adapter and an example GPU/interconnect if applicable. Explain virtual address translation as a logical-to-physical mapping, not a hardware bus. Mark any device-specific topology unknown rather than invent it.

Annotate a file read and optional GPU transfer or register computation. Explain how a CPU cache differs from an OS page cache, and why a page fault need not mean disk I/O. Identify shared versus separate device memory for the example used. Label the arrows and distinguish data movement from control or permission relationships. The drawings are conceptual; neither is a universal motherboard wiring schematic.

### 7.4 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Conversion and signed representation | 2 | Correct binary, hex and signed/unsigned interpretations with method |
| Logic | 1 | Correct truth table and sum/carry reasoning |
| Instruction trace | 4 | All four state transitions, addresses, PC, writes and assumptions correct |
| Software path | 1 | Correct privilege and runtime/kernel relationships |
| Resource path and explanation | 2 | Correct hierarchy, annotated data flow, translation and platform limitations |

Artifact: `P-B` calculations, state table and two annotated diagrams. A final sum alone is insufficient evidence of the intermediate instruction transitions.

## 8. P-C — File integrity and recovery (15 points)

**Objective:** verify actual byte-level integrity, preserve the known-good file, demonstrate a meaningful negative control, restore to a fresh destination and verify the restored bytes.

**Route:** actual file creation, inspection, hashing, copying and comparison in the authorized `work/` directory. No real configuration or personal data. This is not a test of recovery from physical disk failure.

### 8.1 Supplied rehearsal fixture

Create a text file named `inventory-reference.txt` containing the following synthetic line:

```text
record=lab-amber; count=17
```

Use UTF-8 without BOM where possible; the line consists of ASCII characters. A trailing LF, CRLF or absence of a newline is acceptable if recorded. The initial baseline is your actual byte sequence, not an assumed digest from visible text. The changed copy will contain `record=lab-amber; count=23`, with the same intended line ending and encoding. Do not change the original to force a particular digest.

Before execution, define expected relationships for all four files and choose a SHA-256 and byte-comparison tool for your OS. Use only fresh filenames in the sandbox:

| File | Intended role |
|---|---|
| `inventory-reference.txt` | Known-good original |
| `inventory-backup.txt` | Preserved local reference copy |
| `inventory-working.txt` | Disposable working copy, deliberately changed |
| `inventory-restored.txt` | Fresh restoration from preserved copy |

### 8.2 Independent practical task

1. Confirm the current working directory and inspect only the relevant synthetic paths, file type, size and available filesystem capacity. Verify that destinations do not already exist and are not links.
2. Create the known-good file. Record exact content convention and size in bytes; compute its SHA-256 digest with an approved tool. Record the actual result and algorithm.
3. Copy the original to the backup and working paths; verify the backup and initial working copy against the reference before making any change. Keep the backup untouched.
4. Modify only the working copy with the changed fixture text. Recalculate its digest and demonstrate actual mismatch. Confirm that the known-good and backup digests remain unchanged.
5. Restore from the preserved backup into the fresh restored path. Verify the restored digest against the original baseline and perform a byte-for-byte comparison with the known-good reference, not just a file existence or visual comparison. Capture the comparison result and explain its meaning.
6. Verify that the original and backup remain intact and the changed working copy is preserved separately. Explain what to do if restoration or comparison fails. Do not overwrite the unique original or erase the failed evidence.
7. Explain the difference between integrity and authenticity. State why a local copy on the same storage does not establish disaster recovery or trusted provenance, and what an independently available trusted copy would add.

Choose your own commands or approved equivalent procedures. On PowerShell, compare the bytes using an approved byte-comparison tool or supplied Python standard-library capability previously studied; do not mistake formatted text equality or array-object identity for byte equality. Record native exit status when using a native comparison program; interpret the result according to that tool's documented semantics. If you cannot establish actual byte comparison, the gate remains pending.

### 8.3 Evidence worksheet (blank)

| File/state | Size (bytes) | Actual SHA-256 | Compared to | Actual comparison result | Evidence ID |
|---|---:|---|---|---|---|
| Original baseline | ___ | ___ | — | — | ___ |
| Backup created | ___ | ___ | Original | ___ | ___ |
| Working copy before edit | ___ | ___ | Original | ___ | ___ |
| Working copy after edit | ___ | ___ | Original | ___ | ___ |
| Restored copy | ___ | ___ | Original | ___ | ___ |
| Original recheck | ___ | ___ | Baseline | ___ | ___ |
| Backup recheck | ___ | ___ | Baseline | ___ | ___ |

Do not fill the digest fields using a calculation performed by someone else. A hash is computed over bytes, not a screenshot of those bytes. A digest matches another digest only under the same algorithm and actual content convention. If the newline or BOM differs unexpectedly, investigate the bytes rather than claim corruption solely from a difference.

### 8.4 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Sandbox and path verification | 2 | Correct scope, metadata, fresh paths and safe procedure |
| Actual baseline and copy evidence | 3 | Actual SHA-256 baseline and preserved matching reference copy |
| Actual mismatch | 3 | Changed working copy digest differs; original not modified |
| Actual restoration and byte comparison | 5 | Fresh path, matching digest and verified exact byte comparison |
| Preservation, interpretation and documentation | 2 | Original/backup intact, working evidence preserved, correct limitations |

**Critical gate C:** actual original hash baseline; actual changed-copy mismatch; actual restoration into a new path; actual restored byte comparison and digest match; preservation of original and backup. Every item is required irrespective of the numerical score. A written explanation of an unperformed restore cannot close this gate.

## 9. P-D — Process, terminal and network investigation (15 points)

**Objective:** show that you can operate an authorized local service, distinguish process state, transport failure and HTTP response, and verify normal cleanup without affecting unrelated services.

**Route:** actual own-process and local HTTP interaction. Remote HTTPS is a conceptual trace only. This task must never expose a server outside loopback or require an external network request.

### 9.1 Rehearsal fixture and boundaries

In the separate approved `serve/` directory, create only `status-amber.txt` with this synthetic content:

```text
local assessment fixture: amber
```

Record its encoding, line ending and expected body bytes. The missing path is `/absent-amber.txt`, which must not exist in that folder. Use IPv4 loopback address `127.0.0.1`. Suggested port for this rehearsal: `8876`, subject to authorization and availability. If occupied, select a different approved unused port and record it consistently. Do not stop or connect to an unrelated listener just because it uses the desired port.

Construct the server command from the previously studied Python local server procedure and official command help. Use the trusted interpreter and explicit loopback binding. The demonstration server may follow symlinks, so the folder must have none. Do not serve a root, home, virtual-environment, repository or evidence directory. Record the chosen port and process identity. A startup message alone is insufficient to prove the intended process is ready; wait for confirmed startup and match the response to your fixture. Do not retry indefinitely.

### 9.2 Independent execution tasks

1. Write your prediction for each scenario before starting. Include expected HTTP-layer outcome, native client exit status (based on the chosen flags), response-body expectation and whether a connection should be possible. Distinguish predictions from observations.
2. Inspect only your authorized current directory and verify the dedicated serving folder. Start your own local server in terminal A. Record the scope, bind address, port, process identity and startup confirmation. Use terminal B for client requests in the same environment. Use an explicit local URL, no proxy for loopback, and a bounded client timeout (for example, no more than three seconds per request).
3. Observe your own server process while active using a known PID or a safe targeted GUI observation. Correlate the observation with the launched command and startup time. Do not list or stop unrelated processes. A PID may be reused; record identity and time, not just a number.
4. Request the existing file and verify the actual HTTP status and exact response content. Record the request and relevant native exit status immediately after execution. Compare actual bytes/body with the known-good fixture, using an approved method that distinguishes headers and body if needed.
5. Request the missing path. Record the actual HTTP status, response evidence and client exit status. Explain why an HTTP error response does not necessarily imply a failed connection or nonzero client exit status. As a supplementary negative control, use the documented curl HTTP-failure option if the reviewer permits, and compare its exit behavior with the default request. Do not confuse that client option with a server-side change.
6. Stop only your own server using normal interruption in its own terminal. Verify that your specific process has ended and repeat the existing-file request once with the same safe client settings. Record the observed failure, including whether any HTTP response was received. A timeout differs from connection refusal; if another listener appears, stop and report uncertainty rather than interacting with it.
7. Verify that the source file is unchanged and no fixture process is left running. Document cleanup, including any temporary response files created and their private location. Retain assessment evidence; cleanup does not require deleting the only evidence copy.
8. Draw the conceptual remote HTTPS-over-TCP path: hostname resolution, destination address/port, route, transport, TLS peer verification and protected HTTP exchange. Label authentication, authorization and trust boundaries; note that a local HTTP demonstration does not test remote DNS, TLS or production authorization. Distinguish ordinary HTTPS-over-TCP from HTTP/3's QUIC transport. Explain a safe diagnostic next step for a certificate-validation failure without disabling checks.

If the local tool is missing, blocked, or cannot bind safely, stop and document exactly which critical step remains pending. No access to a public website is required to establish this skill. Do not use an external endpoint as a substitute for proving your own server lifecycle.

### 9.3 Observation worksheet

| Scenario | EXP: predicted HTTP/exit/body | RUN: actual status/exit/body or error | Scope/time/evidence ID | Interpretation |
|---|---|---|---|---|
| Server startup / active process | ___ | ___ | ___ | ___ |
| Existing path | ___ | ___ | ___ | ___ |
| Missing path | ___ | ___ | ___ | ___ |
| Optional HTTP failure flag | ___ | ___ | ___ | ___ |
| Process stopped | ___ | ___ | ___ | ___ |
| Same URL after shutdown | ___ | ___ | ___ | ___ |

### 9.4 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Authorized setup and process identity | 3 | Dedicated synthetic folder, loopback bind, bounded request, own process observed |
| Existing resource success | 3 | Actual HTTP success, body correctness and captured native status |
| Missing resource failure | 3 | Actual HTTP failure response, status and correct exit interpretation |
| Shutdown and post-stop check | 3 | Normal stop, actual process end, bounded post-stop failure, no unrelated intervention |
| Secure remote trace and interpretation | 3 | Accurate layer relationships, trust boundary, distinction from local HTTP and safe diagnosis |

**Critical gate D:** actual own-process lifecycle, explicit safe loopback binding, actual successful local request with correct body, actual missing-resource HTTP response, captured client exit statuses, normal stop and verified cleanup with post-stop check. All are mandatory; a conceptual trace or supplied logs cannot replace them. If a failure flag is not used, the main required success/failure/cleanup observations still apply.

## 10. P-E — Metrics and incident diagnosis (15 points)

**Objective:** apply matched-window performance reasoning across CPU, memory, storage, network and GPU, evaluate competing diagnostic hypotheses and propose safe recovery verification.

**Route:** supplied synthetic diagnostic evidence only. No benchmark, external network test or actual incident is required. Do not reproduce this scenario by creating load or changing the configuration of your own machine.

### 10.1 Supplied rehearsal scenario R-E (SUP)

A teaching workstation reads synthetic data from a remote dependency and processes it locally. An authorized lab simulation provides three matched 60-second windows with the same offered rate, input size and latency definition. At the incident onset the remote dependency is reported slow. A simulated owner later reports that the dependency is healthy again, but no server-side timing is supplied. The system's configuration has not been independently audited. These records are artificial, not observed on your device.

The exercise's acceptance targets are successful operations at least **72/s**, p95 completed-operation latency at most **180 ms**, and error rate at most **5%**. These are case-specific educational targets, not universal performance standards.

| Metric | Baseline | Incident | Recovery |
|---|---:|---:|---:|
| Offered operations/s | 80 | 80 | 80 |
| Successful operations/s | 78 | 50 | 76 |
| Failed operations/s | 2 | 30 | 4 |
| p95 completed-operation latency (ms) | 150 | 600 | 175 |
| Host CPU busy (%) | 31 | 32 | 30 |
| Available RAM (GiB, OS estimate) | 4.5 | 4.4 | 4.6 |
| Swap-in rate (MiB/s) | 0 | 0 | 0 |
| Disk mean I/O latency (ms) | 5 | 6 | 5 |
| Disk throughput (MiB/s) | 35 | 31 | 34 |
| Network RTT (ms) | 28 | 196 | 31 |
| Network payload throughput (Mbit/s) | 20 | 9 | 19 |
| GPU memory used / total (GiB, hypothetical discrete GPU) | 2/8 | 2/8 | 2/8 |
| GPU busy (%) | 6 | 5 | 6 |

Synthetic timeline (UTC, not real system logs):

```text
14:00:00Z  baseline input_id=amber-01 offered_rate=80
14:01:00Z  incident window starts input_id=amber-01 offered_rate=80
14:01:18Z  monitor network_round_trip_elevated
14:01:30Z  client reports remote_dependency_slow
14:02:00Z  recovery window starts input_id=amber-01 offered_rate=80
14:02:12Z  owner reports dependency_healthy; no server timing attached
```

Assume all operations in each supplied window are accounted for in the successful and failed categories. The p95 values share one definition and are not means. No per-process CPU counters, dependency-side metrics, per-hop timing, packet-loss data or confirmed root cause are supplied.

### 10.2 Independent calculations and interpretation

Before interpreting the log, calculate and document:

1. Successful, failed and offered operation counts for each 60-second window; reconcile them.
2. Failure percentage for each window; compare with the acceptance target.
3. Incident-to-baseline latency ratio and incident successful-throughput reduction in percent (relative to baseline).
4. Incident-to-baseline RTT ratio and network payload-throughput change; keep units consistent.
5. VRAM occupied fraction in percent. Explain why this is not GPU compute activity.
6. Recovery acceptance decision against each of the three targets. Identify whether the result is only a supplied window-level conclusion or actual sustained operational recovery.

State the formula, meaning of each variable, units, substitutions, result and limitation. Show the unrounded value or a sufficient precision intermediate before rounding for display. Use percentage points for differences between rates expressed as percentages; use relative percent changes for comparisons against a baseline. Do not compute p95 from the mean or combine separate p95 values by ordinary averaging.

### 10.3 Independent diagnostic investigation

Write a short factual timeline. Compare all five resource categories and workload outcomes; at least three resource signals must be used explicitly as evidence in your reasoning. Explain why stable aggregate CPU or GPU figures do not establish the absence of a per-core, quota, transfer or dependency limitation. Distinguish capacity, utilization, throughput and saturation.

Evaluate at least three plausible hypotheses: a network path constraint, a slow remote dependency, and an alternative local-resource or workload explanation. You may choose the third based on the available evidence. For each, include supporting observations, contradicting/weakening evidence, missing evidence, a safe discriminating observation and a confidence judgment. Rank them provisionally. Do not assert that the owner statement proves the remote service caused the incident.

| Hypothesis | SUP evidence supporting | SUP evidence weakening | Missing evidence | Safe next observation | Confidence and limits |
|---|---|---|---|---|---|
| H1 | ___ | ___ | ___ | ___ | ___ |
| H2 | ___ | ___ | ___ | ___ | ___ |
| H3 | ___ | ___ | ___ | ___ | ___ |

Propose a safe diagnostic or recovery plan requiring owner authorization, not a real execution. Define the baseline, a minimal observation that distinguishes alternatives, a reversible mitigation if supported, a rollback boundary, recovery targets, a matched follow-up window and an escalation condition. Explain what would change your diagnosis if RTT returned to normal but latency and error rate remained elevated. No firewall, VPN, routing or resource changes are needed.

### 10.4 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Context and timeline | 2 | Matched scope/window and factual event order |
| Calculations and units | 4 | Correct counts, rates, changes, ratios and occupancy with interpretation |
| Five-resource comparison | 3 | Interprets all categories and at least three relevant signals without overclaim |
| Competing hypotheses and uncertainty | 3 | Three reasoned candidates, missing evidence and discriminating observations |
| Recovery and escalation | 3 | Correct target decisions, safe proposed plan, residual uncertainty and follow-up |

Artifact: `P-E` incident worksheet and concise report. Label the table and logs SUP, derived calculations CALC and proposed checks as not executed. A diagnosis based only on the largest changed metric is incomplete. A correct arithmetic result does not establish a causal relationship.

## 11. P-F — Foundational AI workstation capacity planning (10 points)

**Objective:** evaluate a hypothetical workload against resource and cost constraints, compare compatibility and avoid unsupported performance claims.

**Route:** paper or calculator using the supplied fictional profiles. No actual training, purchases, model downloads, cloud account, dedicated accelerator or driver changes. Do not use these figures as current commercial prices or product specifications.

### 11.1 Rehearsal workload R-F (SYN/EST)

A teaching team wants to evaluate an inference workload containing **3.6 billion parameters**. Model storage is considered in two idealized formats: FP16 weights at two bytes per parameter and INT8 weights at one byte per parameter. Allow **2.5 GiB** of additional device working memory for this exercise. The additional memory assumption is simplified and may not describe actual activations, runtime buffers, quantization metadata, or key/value cache. Reserve **25% of the stated usable device memory** as planning headroom; this is a case assumption, not a vendor requirement.

Host workload memory estimate: 13 GiB; independent host reserve: 5 GiB. Storage: 55 GiB dataset, 25 GiB model/artifacts, 25 GiB temporary outputs, 20 GiB free reserve. Network example: transfer 12 GB at a constant achieved payload rate of 120 Mbit/s. Use decimal bytes for parameter storage and transfer, and binary units for the device, host and disk allocations.

The team's incremental local budget ceiling is **₹48,000**. All options below are fictional. Costs are teaching inputs and not quotations.

| Option | Visible logical CPUs | Usable host RAM (GiB) | Available local storage (GiB) | GPU device memory | Incremental local cost (INR) |
|---|---:|---:|---:|---|---:|
| A existing | 8 | 16 | 140 | Integrated, shared memory; no dedicated figure | 0 |
| B hypothetical | 12 | 32 | 220 | 8 GiB usable dedicated | 42,000 |
| C hypothetical | 16 | 32 | 300 | 16 GiB usable dedicated | 62,000 |

Remote alternative for an illustrative short trial: ₹150/hour for 8 hours and ₹240 storage/transfer total, plus a contingency of 20% of that subtotal. Taxes and other actual charges are not specified. No remote resource is to be provisioned; this is an arithmetic comparison, not an actual quote. Local budget is a cap for local incremental acquisition, not proof that a remote service is suitable.

### 11.2 Independent feasibility task

1. State the objective, the constraints, assumptions, the units and the distinction between inference and training. Explain why the training profile could additionally require gradients, optimizer states and activations, without using an unsupported universal multiplier.
2. Calculate FP16 and idealized INT8 weight bytes and convert each to GiB. Add the supplied working memory to each. Calculate usable planning allowance after reserve for B and C. Compare the workload memory requirements to those allowances; do not add the host RAM and discrete VRAM as one pool.
3. Compute host RAM and storage requirements with reserves. Compare all three options separately against the two requirements and the incremental budget. State why shared memory may reduce host headroom and why A's GPU feasibility remains unknown from the supplied profile.
4. Compute transfer time in seconds and minutes using the supplied achieved payload rate. Explain what would differ if the number were advertised line rate instead. Compare the remote trial's subtotal, contingency and total estimate; state the missing recurring cost and usage assumptions.
5. Produce a feasibility matrix with a separate pass/fail/unknown entry for each constraint and precision. Do not collapse a GPU memory pass into an overall system pass. Explain which assumptions would require verification with actual manufacturer specifications and a small authorized workload before procurement or deployment.
6. Specify a compatibility checklist: exact CPU ISA/OS, GPU model and architecture, driver/runtime/backend, supported data precision, model/runtime overhead, available RAM, storage performance, interconnect/bandwidth, power/thermal and physical constraints. If comparing actual published specifications is permitted, record exact model variant, source/date and definition rather than assume the fictional figures are real. No current purchase recommendation is required.
7. Write a conditional recommendation or defer decision if none of the options meet the desired constraints. Compare lower-memory workloads, a CPU-only education route and a short remote trial on paper. Explain how peak throughput, measured latency, thermal limits and actual cost would change the choice. Do not claim successful inference or training merely because a calculation fits.

| Option/precision | Host memory | Storage | Device allowance vs requirement | Local budget | Compatibility | Overall conditional decision |
|---|---|---|---|---|---|---|
| A | ___ | ___ | ___ | ___ | ___ | ___ |
| B FP16 | ___ | ___ | ___ | ___ | ___ | ___ |
| B INT8 | ___ | ___ | ___ | ___ | ___ | ___ |
| C FP16 | ___ | ___ | ___ | ___ | ___ | ___ |
| C INT8 | ___ | ___ | ___ | ___ | ___ | ___ |

### 11.3 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Workload and assumptions | 1 | Correct precision, reserve, inference/training and scope distinctions |
| Device memory and unit calculations | 3 | Correct weights, GiB conversion, allowances and comparisons |
| Host/storage/transfer/cost calculations | 3 | Correct arithmetic with units, limits and budget |
| Compatibility and trade-offs | 2 | Relevant hardware/software checks, shared-memory and performance caveats |
| Conditional recommendation | 1 | Justified decision, explicit uncertainty, no unapproved spend |

Artifact: `P-F` calculation sheet, feasibility matrix and one-page decision memo. The case demonstrates resource reasoning only. A dedicated accelerator is not needed to complete this task.

## 12. P-G — Reproducible Python workspace (20 points)

**Objective:** independently identify a trusted interpreter, create and verify a project-local isolated environment, test supplied program behavior including negative controls, and reconstruct the environment without copying it. Demonstrate local version-control review if Git is available.

**Route:** actual execution. This task assesses environment readiness, not ability to write Python applications. Use an existing authorized interpreter, a fresh workspace and no external packages.

### 12.1 Supplied program packet (rehearsal R-G)

The functional requirement is: the approved greeting program must emit exactly one line `Assessment workspace: amber` to stdout, with no stderr and native exit status zero. The reviewer supplies three programs. Save the following as separate files without changing their logic. You are not asked to design these programs independently.

`ready.py`

```python
print("Assessment workspace: amber")
```

`wrong.py`

```python
print("Assessment workspace: violet")
```

`failure.py`

```python
import sys
print("Synthetic workspace rejection", file=sys.stderr)
sys.exit(4)
```

The second and third programs are negative controls. Their expected behaviors are part of the test design; they are not substitutes for the correct program. Before running them, predict whether each meets the functional requirement, what stream receives its message and what native status it will return. The reviewer assesses whether your observations and interpretation are correct, not whether you can modify the negative controls to pass the greeting requirement.

### 12.2 Independent environment construction and verification

Use a new `workspace/` directory with only the supplied source files and your safe project documentation. No private evidence, credentials or real `.env` file belongs in this repository.

1. Identify how the shell resolves Python. Verify the actual trusted base interpreter path and version, and distinguish it from an existing virtual environment, wrapper or editor-selected interpreter. An ordinary Python alias or version string alone is insufficient. Use an already approved base installation; if the current interpreter is itself in a virtual environment, identify the authorized base by previously learned methods rather than assuming the active command points to it. Do not change global PATH or execution policy.
2. Create a fresh project-local virtual environment `.venv` with the verified interpreter. Use the intended environment executable explicitly or otherwise demonstrate unambiguously which interpreter runs each test. Windows executable paths and Unix paths differ. Verify the runtime version, executable identity, and the relationship between `sys.prefix` and `sys.base_prefix`. A different prefix supports identification of a virtual environment; it does not prove a security sandbox. Check the package-isolation configuration rather than assume all imports are isolated under every configuration. Do not enable access to system site packages for this fixture.
3. Record the dependency declaration: the programs use only the Python standard library. If pip is bundled, run its documented compatibility check inside the environment and explain its limited scope. A pip check is not a functional test, a proof of secure packages, or a reproducibility guarantee. If pip is unavailable and the authorized Python supports a local pip-free venv, document the route. Do not install external packages or upgrade pip from the network.
4. Execute all three programs inside `.venv` and record stdout, stderr and the native status of each separately. Preserve the supplied source contents. Compare output and status to the functional requirement and predictions. A nonzero status is not the only way to fail a functional requirement. Treat an expected negative control as a successful *test of rejection*, not a successful greeting.
5. Independently create `.venv-check` from the same verified base interpreter, without copying `.venv`, symlinking the entire environment directory, copying installed packages or reusing an old environment. A fresh environment created normally may contain interpreter symlinks; that is distinct from copying or linking the entire existing environment. Verify its identity and isolation separately. Re-run the positive and both negative controls and compare outcomes. If the reviewer requires another new workspace root, copy only the reviewed source files and dependency declaration, then reconstruct there. Do not copy the environment.
6. Write a brief README with supported OS/shell, actual base Python version, dependency declaration, reproduction procedure and test acceptance criteria. Include local path aliases, not private absolute paths in the shared review copy. Explain the difference between equivalent behavior on the checked fixtures and a guarantee of cross-platform byte-identical reproduction.
7. If an approved Git executable is installed, perform the local Git exercise in Section 12.3. Do not push to a remote or authenticate to a hosting service.

If default environment creation fails, inspect the actual error. If the base Python or `venv` module is missing, permissions are denied or free space is inadequate, record the blocker and use only approved alternatives from Module 18. Do not silently switch to global Python and report that isolation passed. Missing execution remains pending.

### 12.3 Conditional local Git exercise

If Git is available, verify that `workspace/` is new and not nested inside an existing repository you do not intend to modify. Use a new local repository only. Create a suitable `.gitignore` to exclude `.venv/`, `.venv-check/`, generated `__pycache__/`, `.env` and private evidence. If the reviewer uses different environment names, adapt the rules accordingly. A synthetic `.env` containing a clearly fake placeholder may be used only to verify ignore behavior; never copy actual environment values.

Use your own previously learned Git commands to inspect working-tree status, stage only explicit approved source and documentation files, and inspect the staged difference. Verify that generated environment directories, synthetic secret fixtures and private evidence are not staged or tracked. Document the staged result and explain the distinction between tracked and ignored files. An optional local commit is permitted after review using repository-local identity if needed; no commit or remote upload is necessary for the roadmap's minimum local status/diff requirement. Never modify global Git identity or history of an existing repository.

If Git is missing, record its unavailability and provide a concise conceptual description of working tree, index, commit and ignore rules. This conditional alternative must be reviewed, and is not a claim of hands-on Git proficiency. If Git is installed but an authorized procedure is blocked, report the reason as pending rather than treat it as absent. If actual credentials are discovered, stop; do not publish them or assume `.gitignore` revokes exposed secrets. Escalate through the approved owner procedure.

### 12.4 Workspace evidence worksheets

| Check | `.venv` actual result | `.venv-check` actual result | Evidence ID / limitation |
|---|---|---|---|
| Verified base Python/version | ___ | ___ | ___ |
| Runtime interpreter identity | ___ | ___ | ___ |
| Distinct environment prefix | ___ | ___ | ___ |
| Base-prefix relationship | ___ | ___ | ___ |
| Package isolation configuration | ___ | ___ | ___ |
| Dependency declaration | ___ | ___ | ___ |
| pip check (if bundled) | ___ | ___ | ___ |
| Independent creation (not copied) | ___ | ___ | ___ |

| Environment | Program | EXP stdout/stderr/status | RUN stdout/stderr/status | Greeting requirement met? | Negative-control interpretation | Evidence ID |
|---|---|---|---|---|---|---|
| .venv | ready.py | ___ | ___ | ___ | ___ | ___ |
| .venv | wrong.py | ___ | ___ | ___ | ___ | ___ |
| .venv | failure.py | ___ | ___ | ___ | ___ | ___ |
| .venv-check | ready.py | ___ | ___ | ___ | ___ | ___ |
| .venv-check | wrong.py | ___ | ___ | ___ | ___ | ___ |
| .venv-check | failure.py | ___ | ___ | ___ | ___ | ___ |

For Git, record the version, repository boundary, status before and after explicit staging, staged diff review and exclusion verification. If Git is unavailable, record the check and conceptual alternative. Do not provide a fabricated status or diff.

### 12.5 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Trusted interpreter identity | 3 | Base selection, path/version and relevant scope verified |
| Fresh environment and isolation | 4 | Actual creation, executable identity, prefix and package-isolation evidence |
| Functional tests and negative controls | 5 | Correct actual stdout/stderr/status and interpretation of all supplied programs |
| Independent reconstruction | 5 | Fresh second creation, identity/isolation, repeated outcomes and no copied environment |
| Dependency and Git review | 2 | Correct dependency declaration; actual Git status/diff if installed, justified alternative if absent |
| Reproduction documentation | 1 | Clear scope, repeatable procedure, limitations and redaction |

**Critical gate G:** trusted interpreter identity verified; actual fresh isolated environment created and identified; actual correct stdout/status for the approved program; actual negative-control behavior and interpretation; actual independently reconstructed second isolated environment with verified correct output/status. The second environment must also be checked with the negative controls specified for this packet. These repeated controls are a proposed strengthening of the instructional packet, not a new original stage policy. Missing a required live check leaves the execution gate pending. A successful dependency check or Git operation cannot replace a failed functional test.

## 13. P-H — Documentation and technical defense (5 points)

**Objective:** demonstrate evidence integrity, clear communication and independent reasoning across the tasks. This task evaluates your actual evidence package, not a hypothetical completed report.

### 13.1 Assemble the submission

Provide a concise technical report organized by P-A through P-G, with the following sections:

1. Objective, scope, permission, OS/shell/runtime and authorized environment.
2. Method summary with expected and actual outcomes, including any failed or blocked checks.
3. Findings: inventory, architectural diagrams, trace, integrity evidence, process and request observations, resource analysis, capacity decision and workspace verification.
4. Evidence register and criterion-to-artifact mapping, with references to actual records rather than generic screenshot names.
5. Safety and privacy review, cleanup confirmation, assumptions and unresolved limitations.
6. Conclusion bounded to the evidence, outstanding tasks and remediation plan.

Use your private evidence register and a separately redacted review copy. Verify every included attachment and screenshot for identifiers, private paths, metadata and credentials. Do not publish or send raw evidence to an unauthorized reviewer. A missing file, broken relative link or unsupported claim should be identified as incomplete, not covered by a general statement that all tasks were completed.

| Claim/criterion | Supporting evidence IDs | Actual vs supplied/estimated | Evidence sufficient? | Limitation or required follow-up |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

### 13.2 Independent technical defense

The reviewer chooses one live artifact to reproduce or explain and one synthetic calculation or diagnostic claim to defend. Respond without AI-generated steps or copying a guided explanation. Use an authorized safe scope for any demonstration; no need to repeat the entire assessment. If a live task is repeated, record fresh evidence and clean up again.

Suggested five-minute defense outline (an instructional example, not a separate scoring threshold):

- Explain one architecture relationship and why the diagram is not a universal wiring schematic.
- Defend one unit conversion or performance calculation, including units and assumptions.
- Explain one actual negative control and how it changes the interpretation of success.
- Identify one safety decision and show that cleanup was verified.
- State one unresolved uncertainty and the observation that would resolve it.

The reviewer may ask a different question to distinguish memorization from understanding. If no reviewer is present, record a provisional self-defense. A written report can support communication marks, but does not prove an independent oral review.

### 13.3 Deliverables and marking

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Evidence register and claim mapping | 2 | All task artifacts linked, correct classification, traceable claims |
| Redaction and limitations | 1 | Safe minimized package, limitations and cleanup explicitly documented |
| Technical report | 1 | Clear, accurate and concise findings with decisions justified |
| Independent oral defense | 1 | Reviewer-observed explanation/reproduction using fresh reasoning |

Artifact: `P-H` report, evidence register, mapping, privacy checklist and defense record. A provisional self-score must identify whether independent review and oral defense are pending; do not mark the independent criterion as observed without a reviewer.

## 14. Evaluation, mandatory gates and mastery decision

### 14.1 Proportional marking procedure

The eight task totals and thresholds are preserved from the roadmap. The row-level subdivisions are proposed marking guidance. For each row, assign full points for complete and correct evidence, partial points proportionally for demonstrated portions, and zero for missing or incorrect evidence. The reviewer should record the precise sub-requirements met and the reason for every deduction. Do not award points simply for effort, attendance, screenshots without context, or a command that did not satisfy the requirement.

For a partially fulfilled multi-part row, the reviewer can allocate the row's weight proportionally to clearly identified requirements using a marking key prepared before the attempt. Retain the exact ratio or sufficient precision for the unrounded decision; do not round a below-threshold value upward. Do not count a single artifact twice within the same criterion merely because it is attached in two places. Related artifacts may support distinct requirements if each relationship is explicit.

| Task | Maximum | Minimum at 70% | Actual awarded (blank) | Task threshold met? | Critical gate/notes |
|---|---:|---:|---:|---|---|
| P-A | 10 | 7 | ___ | ___ | ___ |
| P-B | 10 | 7 | ___ | ___ | ___ |
| P-C | 15 | 10.5 | ___ | ___ | C: ___ |
| P-D | 15 | 10.5 | ___ | ___ | D: ___ |
| P-E | 15 | 10.5 | ___ | ___ | ___ |
| P-F | 10 | 7 | ___ | ___ | ___ |
| P-G | 20 | 14 | ___ | ___ | G: ___ |
| P-H | 5 | 3.5 | ___ | ___ | ___ |
| **Total** | **100** | **85 overall (separate gate)** | ___ | ___ | ___ |

For task i, `task percentage = 100 × points awarded / task maximum`. The overall percentage is `100 × total awarded / 100`. Every task threshold must be met in addition to the overall threshold. The row minima sum to 70, not 85; meeting the row minima alone does not meet the overall threshold. If integer-only scoring is chosen, the minimum achievable integer for a 15-point task is 11 and for the 5-point task is 4; the mathematical threshold remains 70%, not a different policy. Fractional scores are permitted by this proposed proportional method. Do not compare rounded display percentages.

### 14.2 Non-waivable gates

| Gate | Reviewer must verify | Status (blank) |
|---|---|---|
| C — file integrity | Actual original hash; mismatch; fresh restore; restored digest and byte comparison; no lost originals | ___ |
| D — process and network | Actual authorized own-process lifecycle, loopback success, missing-resource response, exit statuses, shutdown and post-stop evidence | ___ |
| G — workspace | Actual trusted interpreter, first isolated environment, correct program behavior, negative control, fresh reconstruction and verified second-environment behavior | ___ |
| Authorization and safety | No unauthorized, unsafe or destructive actions; all applicable permissions and boundaries followed | ___ |
| Evidence integrity and privacy | No fabricated or substituted evidence; identifiers/secrets protected; scope and limitations accurately labeled | ___ |
| Cleanup and correctness | Own processes stopped, original files protected, no unauthorized configuration changes; functional correctness verified | ___ |

A high score cannot compensate for a missing or failed gate. A safety or evidence-integrity breach blocks acceptance of that attempt; the reviewer records the breach and follows the authorized remediation/escalation policy. Any later acceptance requires a new authorized attempt or reassessment explicitly permitted by that policy, with fresh valid evidence; do not retroactively erase the breach. Do not treat a breach as a small optional deduction or hide it by replacing evidence. A missing core tool does not waive C, D or G. Do not require dedicated GPU hardware or Git when the roadmap specifically provides alternatives.

### 14.3 Decision rule

- **Accepted under proposed rubric:** total at least 85; every task at least 70% using unrounded ratios; all critical gates satisfied with actual evidence; cleanup and correctness verified; no safety/authorization or evidence-integrity breach in the accepted attempt; reviewer confirms evidence and independent performance.
- **Provisional self-assessment:** available evidence has been self-scored; record independent reviewer, policy confirmation and any other missing criteria as pending. This status cannot declare final acceptance or official mastery.
- **Not accepted — remediation required:** one or more numerical thresholds or critical checks fail, or an integrity/safety issue requires remediation. Record which specific conditions fail.
- **Pending/incomplete:** assessment evidence, mandatory execution access or review is missing. Do not claim pass, even if a partial score appears high. A pending condition is not equivalent to proof that the learner is incapable.

These decisions are separate from readiness to enter Stage 1. The official stage requirements, other assessment, projects, evidence and handoff criteria must also be confirmed.

### 14.4 Illustrative scoring examples (SYN, not learner results)

These examples test the marking rule only, not the practical task solutions. Values are ordered P-A through P-H.

| Example | Scores | Total | Interpretation |
|---|---|---:|---|
| S1 | 9, 9, 13, 13, 13, 9, 18, 4 | 88 | All numerical gates met; acceptance still depends on critical evidence, safety and review |
| S2 | 10, 10, 15, 15, 15, 6, 20, 5 | 96 | P-F below 70%; not accepted even with high total |
| S3 | 8, 8, 12, 12, 12, 8, 16, 4 | 80 | All task minima met but overall threshold failed |
| S4 | 9, 9, 14, 14, 14, 9, 18, 4 | 91 | Suppose restored bytes were never compared: critical gate C pending, not accepted |

If P-H were awarded 3.49 out of 5, its exact percentage would be 69.8%; displaying it as 70% would not change the decision. Exactly 3.5 out of 5 meets the numerical task threshold but does not alone establish that the evidence or oral review is valid.

## 15. Reviewer administration and fresh-packet design

### 15.1 Prepare before issuing the actual scored attempt

1. Confirm actual curriculum assessment policy, permitted resources, authorization, prerequisite completion and assessment mode. If policy differs, record the conflict and apply the controlling policy rather than silently changing requirements.
2. Select a fresh variant of each task. Preserve the eight task IDs, points, mandatory execution gates, skill scope and expected technical level. No advanced programming or infrastructure administration should appear in the new packet.
3. Prepare the exact source fixtures, expected positive/negative behavior, numerical key, rubric subdivision and safe alternatives. Check the calculations, file content conventions, local command feasibility and cleanup procedure in an approved representative environment before issue. Store solutions separately, restricted to the reviewer until submission. Do not place solutions in a learner-visible comment or collapsed section and call them confidential.
4. Set an authorized workspace, tool and time policy; confirm local network boundary and cost/resource constraints. Avoid requiring changes to a real device or service. Define reasonable stop conditions before beginning.
5. Record the packet ID, version, issue time, reviewer and confirmation that the learner has not already studied the variant. If exposed, substitute a fresh one. During the assessment, answer logistical and safety questions but do not provide step-by-step solutions; pause a blocked unsafe task instead.

### 15.2 Parallel-packet specification

Use this table to create a fresh variant, not as an answer key. The module roadmap contains exposed example changes (decimal 102 and trace inputs 11 and 6; a 48-to-30 operations/s incident; a four-billion-parameter FP16 case with 25% reserve). Those are preparation examples, not secret final-assessment items. Rehearsal R intentionally uses different values. The actual reviewer must choose another equivalent set.

| Task | Change for an unseen variant | Preserve |
|---|---|---|
| P-A | New authorized scope or different guest record | Five actual relevant fields, provenance, reconciliation and scope reasoning |
| P-B | Different eight-bit value, aligned addresses and small operand pair | Binary/hex/signed interpretation, four-instruction trace and two architecture paths |
| P-C | Different safe synthetic content and distinct fresh filenames | Actual baseline, mismatch, restore and exact byte comparison, original preservation |
| P-D | Different synthetic file content, missing path and authorized free port | Loopback only, actual positive/negative request, process/exit evidence, verified shutdown |
| P-E | Different matched-window values and incident narrative | At least three relevant signals, all five resource categories, competing hypotheses, uncertainty, recovery targets |
| P-F | Different hypothetical parameter count, reserve, resource profiles and budget | Unit conversions, device/host/storage/cost comparison, compatibility and conditional recommendation |
| P-G | Different greeting, wrong-output message, error message and safe nonzero exit status | Supplied programs, trusted interpreter, two fresh isolated environments and positive/negative verification |
| P-H | Different artifact/claim selected after submission | Evidence mapping, privacy, limitations and independent defense |

Keep difficulty comparable: no extra instruction types, network protocols requiring live external access, package downloads, real outages, GPU profiling, model training or advanced numerical models. Ensure case data are internally consistent: operation counts reconcile, time windows match, resource values have valid units, budgets and memory reserves have feasible arithmetic, and negative controls actually differ from acceptance conditions. Include an unknown or constraint that requires a reasoned limitation rather than forcing an unjustified purchase or root cause.

### 15.3 Review after submission

Check the evidence before assigning marks. A reviewer should be able to follow a claim from the rubric to a record, and from the record to the relevant command, scope and expected outcome. Confirm that the learner used the issued variant and did not submit a previous guided answer. Ask the learner to explain one unexpected outcome, one alternative hypothesis and one safety boundary. If evidence is ambiguous, request a fresh authorized observation rather than assume it is valid. Keep the actual answer key separate until the attempt is complete.

Record numerical deductions, the exact critical gate status and all unresolved blockers. When re-evaluation is needed, preserve the first attempt and record the new evidence alongside it. Independent review does not require public disclosure of evidence; an approved local reviewer or other authorized arrangement is sufficient.

## 16. Evidence completeness, gap analysis and remediation

### 16.1 Identify incomplete or unreliable evidence

| Finding | Why insufficient | Required response |
|---|---|---|
| Command text with no output | Does not establish execution or result | Repeat safely and capture actual outcome with scope |
| Screenshot without timestamp or environment | Cannot establish provenance or relevance | Add verifiable context; repeat if necessary |
| Matching digest with no byte comparison | Critical restore requirement not fully evidenced | Perform actual byte comparison on fresh-path restore |
| Output copied from a guided example | Not independent execution for the issued variant | Repeat new task independently |
| HTTP status recorded without client status | Different outcome layers are not both evidenced | Capture actual status immediately during fresh requests |
| Server terminal closed without verification | Own process may still exist or port may be reused | Verify actual process and bounded post-stop outcome safely |
| Successful program exit with wrong stdout | Functional requirement failed | Check interpreter, fixture and expected output; repeat correct and negative controls |
| Second environment copied from first | Does not establish reconstruction | Create independently from verified base and repeat tests |
| Estimated GPU requirements labeled actual | Misrepresents evidence type | Correct classification and repeat calculation with assumptions |
| Report claims root cause from correlation | Insufficient causal evidence | Compare hypotheses and request discriminating observations |
| Missing/blocked tool represented as zero or pass | Availability is not a measurement | Record not observed or pending; obtain authorized alternative |
| Actual credentials in an artifact | Disclosure creates security risk | Stop, restrict access, notify authorized owner and follow approved remediation |

### 16.2 Targeted remediation map

| Failed task | Upstream revision | Fresh proof required |
|---|---|---|
| P-A | 01, 06, 07, 08, 15; Module 19/02 | New scoped inventory and justified distinctions |
| P-B | 02–05, 07, 09, 12; Module 19/03–04 | New numeric example, state trace and two annotated paths |
| P-C | 06, 10, 11, 14; Module 19/05 | New synthetic reference, actual mismatch and verified restore |
| P-D | 08, 11–14; Module 19/05–06 | Fresh authorized loopback session, actual statuses and cleanup |
| P-E | 05–06, 08–09, 13, 15–17; Module 19/07–08 | New supplied case, correct calculations and reasoned competing hypotheses |
| P-F | 02, 05–07, 13, 15–17; relevant Project 3 | New workload/option values and justified conditional decision |
| P-G | 11, 12, 14, 18; Module 19/09 | Fresh two-environment creation, actual program controls and reproducibility record |
| P-H | 00, 14, 17, 18; Module 19/10 | Corrected evidence package and fresh independent defense |

### 16.3 Remediation and reassessment record (blank)

| Gap ID | Failed criterion/evidence | Cause of gap | Upstream material | Revision activity | Fresh evidence needed | Reassessment result | Remaining blocker |
|---|---|---|---|---|---|---|---|
| G-___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Distinguish conceptual gaps, mathematical mistakes, unsafe procedures, tool availability, platform compatibility, evidence capture and actual functional failure. The correct remediation differs for each. A missing tool may require approved access; it does not justify repeating an unsafe command. Revising a report without repeating a failed critical execution does not establish practical mastery.

Reassess the deficient tasks with fresh variants after revision. Recheck dependent tasks if a correction changes their underlying evidence (for example, a newly identified interpreter changes the scope of earlier tests). Preserve original scores and new scores, with reviewer decisions, dates and linked evidence IDs. Recompute the overall and per-task thresholds and verify every critical gate; do not inflate points for repeated exposure or combine unrelated attempt artifacts without traceable reviewer justification. Follow any actual original reassessment policy if it imposes additional requirements.

## 17. Final submission, mastery verification and Stage 1 handoff

### 17.1 Attempt record (fill with actual evidence only)

| Field | Learner/reviewer entry |
|---|---|
| Attempt ID / packet ID / mode | ___ |
| Authorized environment and scope | ___ |
| Date, time zone, elapsed assessment time | ___ |
| Allowed tools and documented accommodations | ___ |
| Prerequisite/project acceptance evidence | ___ |
| Knowledge assessment status | ___ |
| Evidence register location (redacted alias) | ___ |
| Practical total / lowest task percentage | ___ |
| Critical C / D / G gate status | ___ |
| Safety, integrity, cleanup and correctness status | ___ |
| Review type and reviewer decision | ___ |
| Pending items and remediation record | ___ |

### 17.2 Submission checklist

- [ ] All eight task deliverables are present or explicitly marked incomplete with reason.
- [ ] Actual execution evidence for C, D and G comes from the current authorized independent attempt or a documented fresh reassessment.
- [ ] Calculations show inputs, units, formulas, results and assumptions.
- [ ] Original files, source fixtures and private evidence have been preserved safely.
- [ ] Own server has stopped; cleanup and post-stop observation are documented.
- [ ] Correct program behavior, negative controls and independent environment reconstruction are verified.
- [ ] Supplied telemetry, theoretical models and estimates are clearly distinguished from actual measurements.
- [ ] Shared review copies are redacted and contain no real credentials or unrelated private information.
- [ ] All task scores and mandatory gate decisions are linked to supporting evidence.
- [ ] Independent review and defense are recorded accurately, or explicitly pending.
- [ ] Outstanding safety, evidence, knowledge and practical gaps have a targeted remediation plan.

Completion of this checklist is not automatically a pass. It is a final inventory of the evidence submitted for review. Record the actual decision under Section 14, not an assumed passing outcome.

### 17.3 Downstream transition

Transfer the sanitized assessment decision, per-task scorecard, evidence IDs, unresolved blockers and remediation record to the portfolio maintained through `10-capstone-evidence-portfolio-and-technical-review.md`. Consult `13-stage-1-entry-criteria-and-remediation-plan.md` to evaluate readiness across the entire stage. The final handoff must incorporate the actual Stage 0 and Stage 1 policy documents, all three capstone project acceptances, the knowledge assessment and practical assessment, not merely the completed educational files.

This assessment does not certify production operations, independent Python programming, GPU execution, cloud provisioning, advanced incident response or enterprise infrastructure engineering. Those capabilities are taught and evaluated at later stages. The immediate transition is to `02-Linux_Fundamentals/`, subject to demonstrated prerequisites and approved lab setup.

**Learner status:** not assessed by this document. All result fields remain blank until an actual attempt and review are completed.
