# Stage 0 Final Knowledge Assessment

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**File:** `11-stage-0-final-knowledge-assessment.md`

## 1. Purpose and learning outcomes

This assessment determines whether you can independently explain, calculate, compare and reason about the foundational computer systems concepts studied throughout Stage 0. It is not a programming examination, a hardware benchmark, a Linux administration examination or a certificate of production engineering competence. It tests the knowledge needed to understand what happens when software executes, why failures occur, and what evidence is needed to justify an engineering conclusion.

By the end of the assessment and any required remediation, you should be able to:

- Explain a computer as an integrated system of hardware, firmware, operating system, runtime, applications and data.
- Interpret fixed-width digital representations, use elementary numerical conversions and relate logic to instruction execution.
- Trace CPU state, memory hierarchy, address spaces and persistence without confusing conceptual models with implementation details.
- Distinguish a file from a running process, explain shell and runtime behavior, and reason about integrity, recovery and reproducible environments.
- Trace a network request, distinguish failure layers, and apply authorization, least privilege, privacy and reliability principles.
- Explain virtualization boundaries, resource constraints, GPU memory, hardware/software compatibility and basic workload capacity.
- Interpret performance metrics in context, compare competing explanations and verify whether supplied evidence supports a recovery claim.
- Communicate assumptions, reasoning, units, limitations and uncertainty without inventing observations.

A correct numerical result without the mechanism or reasoning is incomplete. An unsupported guess, even if it happens to be correct, cannot earn full credit. A written explanation of a practical procedure does not establish that the procedure has been independently executed.

### 1.1 Assessment boundaries

This file assesses conceptual understanding and mathematical/diagnostic reasoning. The actual execution of file, process, network and workspace tasks belongs to `12-stage-0-practical-assessment.md` and the capstone projects. The results of both assessments, project acceptance and independent evidence are considered in `13-stage-1-entry-criteria-and-remediation-plan.md`. A high knowledge score cannot waive a missing practical capability.

The immediate next stage is `02-Linux_Fundamentals/`. Interpreter and workspace knowledge prepares you for later programming; this examination does not require writing Python, shell scripts, assembly programs, kernel code or machine learning models. No cloud service, GPU hardware, downloads, credentials, privileged commands or network requests are required.

All timings, scores and thresholds in this file follow the roadmap's **proposed** assessment design. Confirm the actual Stage 0 and Stage 1 policies before treating them as binding curriculum rules. Additional question variants, marking conventions and templates below are instructional design decisions, not new official requirements.

## 2. Prerequisite review and integrated coverage

Use this table before practice, not during the closed-notes attempt. Review only the gaps you identify; do not reread the entire stage automatically. Module names are the original directory names. Form domains are D01–D10; question identifiers are A01–A20 for practice and B01–B20 for the illustrative parallel form.

| Module | Required conceptual capability | Domain / capstone connection |
|---|---|---|
| `00-Stage-0-Overview/` | Safe study, prerequisites, arithmetic, mastery and escalation | All domains; 01 charter and 10 portfolio |
| `01-Computer-Systems-and-Digital-Literacy/` | Input, computation, output, storage, hardware/software/firmware, client/server | D01; 01, 02, 04 |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary, decimal, hexadecimal, signed values, bytes, encoding and units | D02, D04, D10; 03, 07 |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Truth tables, combinational versus sequential logic, sum/carry, registers | D02; 03 |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, PC, registers, ALU, load/add/store and state transitions | D03; 03, 04 |
| `05-Memory-Architecture-and-Hierarchy/` | Registers, cache, RAM, locality, bandwidth and latency | D03, D10; 04, 07 |
| `06-Storage-Devices-and-Data-Persistence/` | Storage device versus volume, persistence, capacity versus I/O performance | D04; 02, 05, 07 |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Firmware, bootloader, kernel, device interfaces and PCIe | D01; 02, 04 |
| `08-Operating-Systems-and-Process-Management/` | Program, process, thread, scheduler, resources and system calls | D05; 04, 05 |
| `09-Operating-System-Memory-Management/` | Virtual/physical addresses, pages, faults and paging | D03, D05; 04, 07 |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, byte content, file metadata, encoding and checksums | D04; 05 |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Shell resolution, relative/absolute paths, streams, exit status and safe inspection | D06, D05; 05, 09 |
| `12-Programs-Languages-and-Runtime-Foundations/` | Program loading, interpreter/runtime, execution, dependencies and errors | D05, D06; 04, 09 |
| `13-Computer-Networks-and-Internet-Fundamentals/` | DNS, IP, ports, TCP, HTTP, TLS, loopback and latency | D07; 06 |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, authentication, authorization, CIA, redaction, backups and recovery | D04, D08; 01, 05, 06, 08, 10 |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | VM, container, host/guest, quotas, remote resources and billing awareness | D09; 02, 04, 07 |
| `16-GPU-and-AI-Accelerator-Architecture/` | CPU/GPU roles, VRAM, host transfers, precision and compatibility | D09; 02, 04, 07 |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Utilization, pressure, latency, throughput, baselines, hypotheses and escalation | D10; 07, 08 |
| `18-Developer-Workstation-and-Programming-Readiness/` | Interpreter selection, virtual environments, dependencies, Git and documentation | D06; 09 |
| `19-Integrated-Capstone-and-Programming-Readiness/` | Combine all the preceding concepts, defend claims, evaluate supplied evidence | All domains; 01–10 and Projects 1–3 |

The primary module assignments in the scored blueprint remain those in Section 3. Cross-domain prerequisites in the table above are not additional scoring domains.

### 2.1 Readiness to attempt the scored form

Before arranging the scored attempt:

- [ ] Review the Stage 0 overview's `stage-prerequisites-and-learning-objectives.md`, `module-dependency-and-study-order.md`, `progress-tracker-and-mastery-checklist.md` and `core-prerequisite-vs-deferred-depth-mastery-matrix.md` when available.
- [ ] Complete the preceding modules and the relevant remediation activities.
- [ ] Work through Module 19 components 01–09, complete the three capstone projects under their respective acceptance contract, and conduct component 10's evidence portfolio review in the roadmap's learning sequence.
- [ ] Attempt Form A independently and review the answer guide only after submission of the practice attempt.
- [ ] Resolve practice misconceptions, especially unsafe reasoning; use new examples rather than memorizing answers.
- [ ] Arrange a reviewer-selected fresh form and confirm permitted tools, time and assessment conditions.

You may use this document for preparation before all projects are finished, but do not infer that the final portfolio, assessment admission or stage readiness has been achieved. If an original curriculum rule conflicts with this proposed sequence or timing, record the difference and apply the actual rule.

### 2.2 Integrated reasoning model

The following is an orientation map, not a device-specific wiring schematic or a required response to every question.

```text
              Boot: firmware -> loader -> OS kernel
                                    |
Input data -> file / request -> application + runtime (process)
                                    |
                       controlled OS interfaces
                    /               |               \
        CPU execution          memory mapping        device I/O
       registers + ALU       cache / DRAM / pages    storage / NIC / GPU
                    \               |               /
                          outputs and evidence
                                    |
                 verify correctness, scope and safety
                                    |
                       interpret performance metrics
                                    |
                hypothesis -> safe test -> verification
```

The OS interface line is a logical view: not every CPU or cache access crosses a system call. Cache and DRAM are physical resources; virtual pages are an address-space abstraction, not another physical component. During an assessment, draw the particular viewpoint requested and label what each arrow means. A diagram that merely lists terms without relationships is insufficient.

## 3. Assessment blueprint and administration

### 3.1 Fixed blueprint from the roadmap

| Domain | Primary modules | Question IDs | Points | Required capabilities |
|---|---|---|---:|---|
| D01 — System model, boot and devices | 01,07 | 01–02 | 10 | Software/hardware/firmware, boot path, buses |
| D02 — Digital data and logic | 02,03 | 03–04 | 10 | Base conversion, signed values, truth tables, encoding |
| D03 — CPU and memory | 04,05 | 05–06 | 10 | Architectural state, locality, memory hierarchy |
| D04 — Storage/files/integrity | 06,10,14 | 07–08 | 10 | Units, persistence, filesystem/device, hash and backup |
| D05 — OS/process/runtime | 08,09,12 | 09–10 | Address spaces, paging, program/process, interpreter/exit |
| D06 — Shell and workspace | 11,18 | 11–12 | Paths, streams, environment, venv, Git and recovery |
| D07 — Networking | 13 | 13–14 | DNS, transport, port, HTTP/TLS and latency |
| D08 — Security/reliability | 14 | 15–16 | Least privilege, credentials, authorization, backup/redaction |
| D09 — Virtualization and accelerators | 15,16 | 17–18 | Host/guest, isolation, quota, GPU memory and compatibility |
| D10 — Performance/incident reasoning | 17,19 | 19–20 | Rates, utilization, bottlenecks, evidence and recovery |
| **Total** | | **20 questions** | **100** | **Two questions per domain, five points each** |

Every question uses the same 2 + 2 + 1 scoring pattern. Conceptual questions assess a correct distinction or answer (2), explanation or mechanism (2), and application or limitation (1). Computational questions assess the answer (2), calculation or mechanism (2), and assumptions/limitations (1). A mixed scenario uses the same pattern; assess the requested conclusion, reasoning and evidence boundary.

### 3.2 Assessment conditions

**Proposed duration:** 75–90 minutes. Use an ordinary timer, blank paper or an approved offline editor and, if permitted, a simple calculator for arithmetic. No terminal or shell, Internet, AI assistance, notes, previous answers, external references, programming tools or live system inspection during the scored attempt, unless the actual policy explicitly allows an accommodation. Record approved exceptions before starting. No actual secrets, identifying workstation details or customer information belong in answers.

A possible 90-minute budget is five minutes to read the form, 75 minutes to answer (an average of 3 minutes 45 seconds per question), and ten minutes to check units, assumptions and skipped responses. A 75-minute session can allocate five minutes to reading, 65 minutes to answering (3 minutes 15 seconds each) and five minutes to review. These are planning suggestions, not mandatory sectional timers.

Write your own answers. Use clear short paragraphs, annotated diagrams, state tables and calculations where appropriate. Show enough working for a reviewer to distinguish a correct mechanism from a lucky guess. If uncertain, state the assumption or missing evidence, rather than inventing a fact. Mark unanswered questions explicitly; do not silently omit them. Ask the reviewer to clarify ambiguous wording, not to teach the solution during the attempt. Record disruptions and any authorized timing adjustment.

### 3.3 Form selection and assessment integrity

```text
Review prerequisites -> attempt Form A (practice) -> review practice key
        -> targeted remediation -> reviewer selects fresh parallel form
        -> independent scored submission -> mark -> remediate/reassess
```

- **Form A:** the roadmap's practice questions. Its answer guide appears at the end of this file. These are never the confidential final scored questions, even if you previously avoided the key.
- **Form B:** a newly authored complete parallel form with different numbers and scenarios. It contains questions only. It is an illustrative candidate assessment, suitable for a closed-notes rehearsal if independently attempted before studying its content. Since it is delivered to you in this file, it is not presumed unseen. If it has been viewed, practiced or discussed, do not use it as the official independent scored form.
- **Final scored form:** a reviewer selects or constructs a fresh form of equivalent scope and difficulty using Section 7. The reviewer prepares the marking key before administration and retains it separately. The learner receives only the selected questions, timing, rules and generic rubric. Solutions are not disclosed before submission. If no independent reviewer is available, use a fresh closed-notes form and record the result as provisional self-assessment, not independent certification.

The roadmap already contains worked answers; familiarity with those answers is expected during practice, not evidence that a fresh assessment has been passed. Do not upload a live confidential form to an AI tool during the assessment. After submission, keep the original response and subsequent corrections distinct.

### 3.4 Answer construction and mathematical reasoning

Use this response pattern when applicable:

1. Identify what is being asked (a distinction, numerical result, mechanism, comparison or diagnostic decision).
2. State the answer or tentative conclusion directly.
3. Explain the mechanism, or write the formula and substitute values with units.
4. Show an intermediate state table or annotated path if the question calls for it.
5. State assumptions, limitations or a safe discriminating observation.

For preparation only, consider an unrelated rate example: a job completes 120 items in 15 seconds. Throughput is completed items divided by elapsed time: 120 / 15 = 8 items/s. This is the average over the stated interval; it does not prove that the job produces exactly eight results in every second. The engineering use is to compare achieved work rates across equivalent intervals and workloads. The numerator is completed items and the denominator is time in seconds.

A different revision example uses eight logical CPUs and one continuously busy logical CPU, with the rest idle. Under equal-time aggregate accounting, total busy capacity is approximately (1 / 8) × 100 = 12.5%. This does not prove equal physical-core performance, a CPU bottleneck, or eight CPU-equivalents of quota. A single-thread limit remains possible; per-thread activity, waiting and workload behavior are relevant evidence. These examples are not reference sheets permitted during the scored attempt.

## 4. Form A — roadmap practice questions (100 points)

Attempt every question independently before opening Section 10. The original twenty practice prompts are preserved below. Assign five points to each and use the domain mapping in Section 3. For questions with more than one subpart, answer all subparts, not just the easiest one.

1. Explain differences among hardware, firmware, operating system and application. What starts before the OS?
2. Why does PCIe connect devices without itself being a storage filesystem? Give a CPU/GPU example.
3. Convert decimal 173 to eight-bit binary and hex; interpret the same bits as signed two's complement.
4. Give the truth table for XOR/AND for addition with no carry-in. Why can UTF-8 text occupy more bytes than characters?
5. In the RV32I example, change values to 9 and 4. What happens to the PC and the destination memory after four instructions?
6. Why can a cache hit reduce latency? Does a page fault always require a disk read?
7. Convert 256 GB to GiB. Explain why that figure is not necessarily filesystem free space.
8. A copied file has the same SHA-256 as the original. What does this support? Does it prove a backup will be available after a storage failure?
9. Explain a program versus process versus thread, and why a process uses virtual addresses.
10. What does exit code 0 imply? If expected text is `OK` but output is `BAD`, has the task passed?
11. What is the difference between PATH and the Python package environment? How can you verify the selected interpreter?
12. Explain Git working tree, staging and commit. Does adding `.env` to `.gitignore` erase previously committed secrets?
13. Trace an ordinary HTTPS request over TCP from hostname to HTTP response. Does loopback need an external route?
14. Distinguish HTTP 404, certificate verification failure and connection refusal. What would you investigate first?
15. Explain authentication, authorization and least privilege. Why are passwords and SSH private keys never evidence artifacts?
16. A synthetic restored file differs from its known-good digest. What should you do, and what should you avoid?
17. Compare a VM and a Linux container. Can eight visible logical CPUs prove eight CPU-equivalents of quota?
18. A discrete GPU has 8 GiB VRAM and 16 GiB host RAM. Can a 10 GiB device allocation be assumed to fit? What other compatibility questions matter?
19. A job completes 750 operations in 25 seconds and transfers 150 MB in 3 seconds. Calculate throughput in operations/s, MB/s and Mbit/s. Does high CPU busy time prove CPU bottleneck?
20. In Project 2, memory available falls and disk latency increases. What hypothesis is supported? What would falsify it? What constitutes recovery evidence?

**Clarifications for practice administration:** Q5 refers to the abstract RV32I sequence from component 03. Start PC=0, x10=100, word[100]=9, word[104]=4; use `lw x5,0(x10)`, `lw x6,4(x10)`, `add x7,x5,x6`, `sw x7,8(x10)`. Use aligned words, ordinary four-byte instructions, no exceptions and no compressed instructions. Trace changed state and PC at every step. For Q19 use decimal MB and Mbit, and report average rates. For Q20, use the Project 2 packet below. All values are supplied synthetic information, not live results. These clarifications do not change the question's scoring weight.

| Metric (same 60 s offered workload) | Baseline | Incident | Recovery |
|---|---:|---:|---:|
| Offered operations/s | 100 | 100 | 100 |
| Successful operations/s | 99 | 64 | 98 |
| Failed operations/s | 1 | 36 | 2 |
| p95 completed-operation latency (ms; same definition) | 95 | 420 | 110 |
| Host CPU busy (%) | 38 | 46 | 39 |
| Available RAM (GiB, OS estimate) | 6.0 | 0.5 | 5.8 |
| Swap-in rate (MiB/s) | 0 | 32 | 0 |
| Disk mean I/O latency (ms) | 3 | 48 | 4 |
| Disk throughput (MiB/s) | 40 | 90 | 42 |
| Network RTT (ms) | 18 | 19 | 18 |
| Network payload throughput (Mbit/s) | 12 | 11 | 12 |
| GPU memory (GiB used / 8 GiB total; synthetic discrete GPU) | 1/8 | 1/8 | 1/8 |
| GPU busy (%) | 4 | 4 | 4 |

Supplied sequence: revision A used two workers; revision B used 12 workers; synthetic timeouts appeared after the change; an authorized simulation restored revision A. Targets: at least 90 successful operations/s, p95 at most 120 ms and error rate at most 2%. Use the same measurement definitions. Do not reproduce this as an actual resource exhaustion experiment.

For additional preparation, review component 04's two diagram viewpoints, component 05's byte-level restore and component 09's two-environment reconstruction after practice. These practical activities are not scored in Form A.

## 5. Form B — illustrative parallel assessment (questions only)

**Stop if this form has been assigned for an independent attempt.** Use it only under Section 3.3. Do not read the marking guidance for the practice form while attempting this form. All cases, hardware profiles, command outputs, counts and system behaviors below are supplied hypothetical information for written analysis. They are not actual observations, and no execution is required. Each question is five points. Answer the requested result/distinction, mechanism/calculation, and limitation/application. No solutions for this form are included in this document.

### D01 — System model, boot and devices (10 points)

**B01 — Boot and system boundaries (5 points).** A laptop opens a text viewer after starting from a powered-off state. Draw a conceptual chain from firmware initialization to the application. Identify the responsibilities of firmware, bootloader, OS kernel and application. Explain one reason the exact boot sequence can differ across systems without invalidating your model.

**B02 — Device interfaces and abstraction (5 points).** A workstation has a CPU, system RAM, an NVMe SSD and a discrete GPU connected through a PCIe-capable platform. Explain why the filesystem, the SSD and PCIe are different abstractions. Draw an annotated path for reading a file and then optionally transferring data to the GPU; identify the OS or driver responsibility. State one limitation of the diagram as evidence of the physical topology.

### D02 — Digital data and logic (10 points)

**B03 — Fixed-width representation (5 points).** Convert decimal 201 to an eight-bit binary value and hexadecimal. Interpret the same eight bits as a two's-complement signed integer. Show place-value working and explain why changing the interpretation does not change the stored bits.

**B04 — Logic and text encoding (5 points).** A one-bit adder has inputs A and B, with no carry-in. Construct the four-row sum and carry truth table, identify the two logic operations, and explain the difference between a combinational result and a register holding state. A text file contains one ASCII code point and one non-ASCII code point; explain why character/code-point count alone may not determine its UTF-8 byte size. Exact non-ASCII bytes are not required.

### D03 — CPU and memory (10 points)

**B05 — Architectural trace (5 points).** Use a simplified RV32I model with four-byte instructions, aligned 32-bit words, no exceptions and no compressed instructions. Initially PC=32, x10=200, word[200]=18, word[204]=7, and word[208]=0. The sequence is:

```text
lw  x5, 0(x10)
lw  x6, 4(x10)
add x7, x5, x6
sw  x7, 8(x10)
```

Make a four-row table with the PC before and after, register or memory read, and updated state. Report final x5, x6, x7 and word[208]. Explain why the trace cannot establish the actual execution time or CPU pipeline behavior.

**B06 — Cache and paging (5 points).** A program repeatedly reads a small data structure in memory. Later it touches a valid virtual page whose mapping is not yet established. Explain how locality and a cache hit can affect memory-access latency, and distinguish a CPU cache miss from a page fault. Explain why a page fault does not by itself prove a disk read or faulty hardware.

### D04 — Storage, files and integrity (10 points)

**B07 — Storage capacity and file system (5 points).** A disk is marketed as 750 GB (decimal). A filesystem reports 500 GiB total capacity and 160 GiB available. Convert the marketed capacity to GiB to two decimal places. Explain the difference between physical capacity, filesystem total and available space, and state why none of these numbers alone determines storage throughput or durability.

**B08 — Recovery and byte integrity (5 points).** A file and a copy on the same SSD have matching SHA-256 digests when compared against a known-good reference. A subsequent copy has a different digest after being saved by a text editor. Explain the significance of the matching and differing digests, give a safe byte-level verification approach that preserves the original, and state why these copies do not prove recovery after loss of the SSD or the authenticity of an untrusted reference.

### D05 — OS, processes and runtime (10 points)

**B09 — Execution resources and address spaces (5 points).** Two instances of the same program are open; one uses multiple threads. Distinguish the program, each process and its threads. Explain how the OS and hardware cooperate to map virtual addresses and why separate processes can use the same virtual address without necessarily sharing the same physical memory. State one resource that threads of a process commonly share.

**B10 — Runtime and correctness (5 points).** A supplied Python program is expected to print `READY`. A trusted execution record shows stdout `NOT_READY`, empty stderr and exit status 0. Explain the role of the interpreter and process, distinguish runtime success from the stated behavioral requirement, and propose one additional safe check that would help diagnose the mismatch without changing the global Python installation.

### D06 — Shell and workspace (10 points)

**B11 — Interpreter selection and streams (5 points).** A project has a local `.venv`, but a terminal launches a different base interpreter when the learner types `python`. The program reports a missing package on stderr. Explain the relationship between shell command resolution, working directory, interpreter selection and environment packages. Describe how to verify the intended interpreter and environment using an explicit executable path and runtime information. Explain why installing packages globally or suppressing stderr would not establish that the project environment is correct. No command execution or exact platform-specific syntax is required.

**B12 — Reproducibility and version control (5 points).** A project uses only supplied standard-library programs. A copied virtual environment fails on a different path, and the learner has staged a file named `.env` containing sensitive configuration (no actual values are supplied). Explain a safe environment reconstruction strategy, distinguish Git working tree, staging area and commit, and explain the limits of adding `.env` to `.gitignore`, including what to do if credentials were already exposed. Do not include real credentials or describe destructive history changes.

### D07 — Networking (10 points)

**B13 — Request architecture (5 points).** An authorized browser opens an ordinary HTTPS resource over TCP, with no pre-existing connection. Draw or describe the request path from a hostname through name resolution, IP address and port, transport, TLS and HTTP response. Explain the role of two different layers and state how a request to numeric IPv4 loopback differs with respect to external routing and name resolution.

**B14 — Failure-layer reasoning (5 points).** Three supplied records concern authorized services: (a) HTTP 403 from an HTTPS request after successful TLS; (b) failure to verify the server certificate; (c) a refused TCP connection to an own local server. Classify each failure layer and identify a safe, relevant first observation for each. Explain why turning off certificate verification or a firewall is not an acceptable default response. Do not actually issue requests.

### D08 — Security and reliability (10 points)

**B15 — Access and privacy (5 points).** An authenticated learner is allowed to read one synthetic log but not to inspect other users' processes or copy real authentication tokens. Explain authentication, authorization and least privilege in this scenario, and relate confidentiality and integrity to evidence handling. State a safe way to prepare a review copy without claiming that the copy is a complete raw log.

**B16 — Verified recovery (5 points).** A learner restores a synthetic dataset to a fresh path, but the observed digest differs from the trusted baseline. A teammate proposes overwriting the only original with the mismatching restore and recording the task as complete. Explain the appropriate recovery decision and safe verification steps, and identify when escalation or a pending status is necessary. Include what should be retained as evidence.

### D09 — Virtualization and accelerators (10 points)

**B17 — Virtual resources (5 points).** A Linux container sees six logical CPUs, but the supplied resource policy grants a CPU-time quota equivalent to two fully busy CPUs over a long interval. Compare the usual Linux-container and VM kernel boundaries, explain why visibility and sustained CPU entitlement are different, and state why neither number alone guarantees application throughput. Do not change quotas.

**B18 — Workload fit and compatibility (5 points).** A hypothetical discrete GPU has 8 GiB usable device memory and the host has 24 GiB RAM. A model has 3 billion parameters, stored at two bytes each. Assume an additional 1.5 GiB of device working memory and a planning reserve of 20% of usable device capacity; decimal parameter count is exact, and 1 GiB = 2^30 bytes. Calculate the estimated device requirement and compare with the allowed allocation under the reserve. Explain why host RAM is not automatically additional allocatable VRAM, and identify at least two relevant software compatibility or workload-dependent factors. This is an inference-memory planning case, not a benchmark or training requirement.

### D10 — Performance and incident reasoning (10 points)

**B19 — Work rate and utilization (5 points).** In a matched 40-second interval a job completes 960 successful operations; in a separate stated interval it transfers 240 MB of payload in six seconds. Use decimal MB and Mbit. Calculate successful operations/s, MB/s and Mbit/s. Explain why a high CPU busy percentage or high network line rate alone cannot establish the limiting resource.

**B20 — Integrated diagnostic case (5 points).** The following records are supplied synthetic measurements under the same offered rate and input size, in three 60-second windows. The target is at least 75 successful operations/s, p95 at most 180 ms and error rate at most 5%.

| Metric | Baseline | Incident | Recovery candidate |
|---|---:|---:|---:|
| Offered operations/s | 80 | 80 | 80 |
| Successful operations/s | 79 | 55 | 77 |
| Failed operations/s | 1 | 25 | 3 |
| p95 latency of completed operations (ms) | 140 | 500 | 200 |
| CPU busy (%) | 34 | 36 | 35 |
| Available RAM (GiB) | 7 | 1 | 6.5 |
| Swap-in (MiB/s) | 0 | 20 | 0 |
| Disk mean I/O latency (ms) | 5 | 45 | 6 |
| Network RTT (ms) | 22 | 23 | 22 |
| GPU busy (%) | 5 | 5 | 5 |

A concurrency setting changed before the incident and was reportedly restored before the recovery candidate window; independent confirmation of the restored setting is missing. Calculate the recovery candidate error rate and decide whether all three targets are met. Identify a plausible resource mechanism, a competing hypothesis and one observation that would distinguish them. Explain why a supported hypothesis or a single recovered metric is insufficient to declare verified underlying cause or full recovery. No system changes or load generation are required.

**End of Form B.** Submit your original response before receiving a reviewer-prepared key. Mark unanswered questions. The worked solutions in Section 10 apply only to Form A.

## 6. Scoring, evaluation and mastery gates

### 6.1 Common five-point analytic rubric

This rubric operationalizes the roadmap's 2/2/1 allocation. Use whole points (a proposed marking convention to make the decision reproducible). Record the reason for each deduction. Do not invent a subscore when an answer is unavailable.

| Dimension | Full credit | Partial credit | No credit |
|---|---|---|---|
| Answer or distinction (0–2) | 2: correct requested conclusions/results and key distinctions; all major subparts addressed | 1: some correct results or distinctions, but significant error or omission | 0: missing, fundamentally incorrect or irrelevant |
| Mechanism or calculation (0–2) | 2: coherent explanation, correct steps or state trace, relevant evidence and units where applicable | 1: meaningful reasoning but incomplete, with a consequential omission or localized error | 0: no defensible reasoning, copied assertion or incorrect mechanism |
| Assumptions, application or limitations (0–1) | 1: relevant limitation, safe application, condition, scope or evidence boundary | No half point under this convention | 0: missing, unsupported, unsafe or contradictory |

Award calculation reasoning independently of a final arithmetic slip where the formula and method are correct. Do not count a downstream arithmetic error twice solely because it propagated; evaluate the later explanation consistently with the stated result and record the initial error. If the final answer is correct but has no supporting explanation or limitation, do not automatically award the remaining three points. Equivalent valid explanations, alternate notations and correctly labelled diagrams are acceptable; exact wording of the guide is not required.

For multi-part questions, evaluate the dimension holistically against the subparts in the question, not by giving each subpart a new five-point weight. The reviewer should set a consistent allocation within the 2-point dimensions before administration and document it. An unresolved unsafe recommendation is flagged separately even when other parts of that question earn points.

### 6.2 Generic marking focus by question position

This is a blueprint-level rubric, not the solution key for Form B or the confidential form. The reviewer prepares a specific answer key independently before the scored attempt. The learner should not use this table as a reference sheet during the attempt.

| Question positions | Answer / distinction (2) | Mechanism / calculation (2) | Application / limitation (1) |
|---|---|---|---|
| 01–02 | Correct component and interface roles | Coherent boot or data path, labelled relationships | Platform or scope caveat |
| 03–04 | Correct representations or logic results | Place value, state or truth-table reasoning | Interpretation, width or encoding caveat |
| 05–06 | Correct state or memory distinction | Stepwise trace or memory mechanism | ISA/implementation or evidence limitation |
| 07–08 | Correct capacity or integrity conclusion | Unit derivation or verification reasoning | Capacity/performance, provenance or backup limitation |
| 09–10 | Correct process/runtime and outcome distinctions | Explain resources, mapping, execution or behavior | Appropriate scope or next observation |
| 11–12 | Correct shell/environment/Git distinctions | Explain selection, reconstruction or staging | Safe handling or reproducibility limitation |
| 13–14 | Correct path or failure classification | Layer responsibilities and targeted reasoning | Safe diagnostic or protocol-scope limit |
| 15–16 | Correct security or recovery decision | Permission, preservation and validation reasoning | Privacy, stop or escalation boundary |
| 17–18 | Correct resource/virtualization or fit result | Mechanism and relevant calculations | Compatibility or capacity limitation |
| 19–20 | Correct rates or recovery decision | Units, comparative reasoning and hypotheses | Causal uncertainty and safe next evidence |

### 6.3 Domain totals and decision rule

For each domain, add its two question scores. Total = sum of all ten domain scores; maximum 100. Since the maximum is 100, the total points are also the percentage score. Domain percentage = domain points / 10 × 100. Do not average only completed questions or round a failing domain up.

The roadmap proposes all of the following conditions for the knowledge gate:

1. Overall score at least 80/100.
2. Every domain at least 7/10, without compensation from stronger domains.
3. All safety-critical misconceptions corrected and re-demonstrated on fresh questions.
4. Actual independent answers and marking evidence available; where review is not independent, record provisional self-assessment rather than a confirmed independent pass.

A score of 80 and a domain minimum of 7 are inclusive thresholds. A missing scored response has no awarded points; a missing entire attempt has no actual score and is pending, not a fabricated zero. A score meeting the thresholds cannot compensate for an unresolved safety issue or lack of valid independent assessment. Where official policies or an independent reviewer are unavailable, keep their verification status explicit. Do not treat a knowledge pass as a practical or Stage 1 pass.

### 6.4 Safety-critical misconceptions

Safety corrections are a separate mastery gate, not an extra point total. The following are illustrative, non-exhaustive review triggers:

- Treating permission denial as a reason to bypass controls, or proposing inspection of unrelated systems.
- Treating TLS verification failure as a reason to disable certificate validation or security controls by default.
- Sharing real secrets, raw private logs or credentials as portfolio evidence; assuming `.gitignore` erases exposure.
- Overwriting the sole known-good file, concealing a digest mismatch or claiming an unverified restoration succeeded.
- Deliberately exhausting resources or modifying a real system to reproduce a synthetic incident.
- Representing supplied telemetry, expected results or copied answers as actual learner evidence.

Record the exact answer and criterion, explain the issue after submission, revise the relevant upstream content and require a fresh response demonstrating safe reasoning. An integrity breach may also invalidate the independence of the attempt; the reviewer must assess it under the applicable policy rather than silently award a pass.

### 6.5 Worked scoring scenarios (illustrative, not learner results)

| Case | Domain scores in D01–D10 order | Total | Safety status | Knowledge decision under proposed rubric |
|---|---|---:|---|---|
| S1 | 8,8,8,8,8,8,8,8,8,8 | 80 | Clear | Meets numerical and safety gates; independent evidence still required |
| S2 | 10,10,9,9,8,8,8,6,8,8 | 84 | Clear | Does not meet domain minimum (D08=6) |
| S3 | 7,8,8,8,8,8,8,8,8,8 | 79 | Clear | Does not meet overall threshold |
| S4 | 9,9,9,9,9,9,9,9,9,9 | 90 | Unresolved | Knowledge gate blocked until correction and fresh demonstration |
| S5 | No valid response record | Not assessed | Not assessed | Pending; no learner score inferred |

In S2, D08 is 6 / 10 × 100 = 60%, below 70%, despite an overall score of 84%. Remediation targets the weak domain; additional marks elsewhere do not repair it. In S4, numerical performance does not remove a safety block. These examples explain the decision rule and do not create a different scoring system.

## 7. Reviewer procedure — preparing a fresh parallel form

The reviewer is responsible for a new assessment, not for teaching answers during the attempt. No confidential form or key is embedded here. The public Form B is a model of task difficulty, not the unseen final test.

### 7.1 Form construction rules

- Maintain ten domains, two five-point items per domain, the same 2/2/1 rubric, proposed time and mastery thresholds.
- Assess the same capabilities and approximately the same reasoning load. Do not introduce new syntax, advanced math, vendor-specific facts that must be memorized, or practical execution requirements.
- Choose new numbers, examples, and scenarios not previously shown to the learner. Check the time burden of multi-part items; trial the form with an independent reviewer if available, shortening wording or reducing redundant subparts without changing tested capabilities. Timing and equal difficulty are design targets, not established psychometric properties. For a trace, provide starting PC, base register, memory words, initial destination if needed, instruction sequence, alignment and instruction length assumptions. Keep the sequence within the taught ISA subset.
- For resource calculations supply units, timing, exact workload and required assumptions; distinguish decimal and binary units explicitly. Use equal measurement windows and compatible definitions for comparisons. Include an alternative hypothesis and an incomplete-evidence case.
- For security and recovery cases require an explanation of the safe decision. No real secret, unsafe command or live system action is needed. If an endpoint is mentioned, make it conceptual or synthetic.
- Set the expected answers, acceptable variants, point allocation and safety flags before the assessment. Independently recalculate every numerical key; verify the state transition and assumptions. Do not make the test impossible through missing essential inputs. If uncertainty is the target, tell the learner which evidence is absent and assess the bounded conclusion.
- Give the learner the fresh question form only at the start. Retain the key separately until the original response is submitted. Do not simply change the label of an already-visible question set.

### 7.2 Parallel-form specification (not a secret question bank)

| Domain | Change safely between forms | Maintain equivalent difficulty |
|---|---|---|
| D01 | Change everyday device/app and I/O task | Same roles, boot path and interface distinctions |
| D02 | Pick another eight-bit value and logic/text example | Same radix conversion, signed interpretation, simple truth table |
| D03 | Vary aligned addresses, initial PC and operand values | Same four instruction effects and cache/page reasoning |
| D04 | Change decimal disk capacity and copy/restore context | Same unit conversion and integrity/backup limitations |
| D05 | Change process/thread scenario and output mismatch | Same address-space and runtime/exit reasoning |
| D06 | Change interpreter path situation and Git workflow | Same environment selection, streams, reconstruction and secret handling |
| D07 | Change response path and failure combination | Same DNS/transport/TLS/HTTP layer diagnosis; no live requests |
| D08 | Change authorized asset and synthetic recovery issue | Same least privilege, privacy, safe restoration and escalation |
| D09 | Change visible CPUs/quota and model memory assumptions | Same host/guest, device-fit arithmetic and compatibility reasoning |
| D10 | Change rates, baseline, incident and recovery values | Same units, target comparison, competing hypotheses and uncertainty |

Use this form register privately before administration:

| Field | Reviewer record |
|---|---|
| Form ID/version | |
| Domain mapping complete (20 questions) | |
| Number/weight verification (2 × 5 each) | |
| Independent key completed and checked | |
| Learner has not seen the selected form | |
| Assessment conditions and approved accommodations | |
| Safety-critical criteria | |
| Reviewer alias and review date | |

### 7.3 Marking and review after submission

1. Preserve the original response, form ID and timing. Record whether the attempt conditions were satisfied.
2. Compare each answer against the pre-established key and common rubric. Accept equivalent correct reasoning. Separate factual mistakes, arithmetic errors, missing mechanisms and unsupported conclusions.
3. Record each deduction against a question and rubric dimension. Identify the evidence for any safety flag. If a question was genuinely ambiguous, document the issue and arrange an equivalent fresh item rather than selectively changing the score to obtain a pass.
4. Calculate domain scores and overall score; apply the gates independently. Check official policy separately if it differs from the proposed roadmap.
5. Return feedback and the key only after the submission has been preserved. Ask the learner to explain one correct and one incorrect answer. This is post-assessment review, not an opportunity to retroactively rewrite the original answer.
6. Create a gap and retest record for deficient domains, unresolved safety misconceptions and any missing evidence. Retain previous results and fresh reassessment results.

The reviewer should not mark the author's automated checks, practice answer key or the mere existence of this educational file as learner performance. A provisional self-review is useful for learning but is not independent review.

## 8. Assessment evidence and portfolio documentation

Use the evidence index and claim-to-artifact mapping established in `10-capstone-evidence-portfolio-and-technical-review.md`. Store the form and original answers privately; a shared portfolio can use minimized score summaries and reviewer comments rather than the full confidential form. Keep identifying information and credentials out of all artifacts. Do not publish future assessment variants.

### 8.1 Attempt record (blank — fill only with actual results)

| Field | Record |
|---|---|
| Attempt ID / form ID / version | |
| Practice, scored, reassessment or provisional self-assessment | |
| Start/end time and timezone / elapsed minutes | |
| Permitted tools and actual conditions | |
| Reviewer alias / independent or self-review | |
| Original response artifact ID and private location | |
| Any interruption or accommodation | |
| Original policy confirmed / unresolved | |
| Current status | Not assessed until actual evidence is supplied |

### 8.2 Question-level marking sheet

Use one row per question. A, M and L mean answer (0–2), mechanism (0–2), and limitation/application (0–1), respectively. Keep the individual fields blank until marked; blank does not mean zero. Mark a missing answer as zero only after an actual valid attempt. Preserve evidence and reviewer rationale.

| Q | Domain | A /2 | M /2 | L /1 | Total /5 | Evidence ID / deduction / safety flag |
|---|---|---:|---:|---:|---:|---|
| 01 | D01 | | | | | |
| 02 | D01 | | | | | |
| 03 | D02 | | | | | |
| 04 | D02 | | | | | |
| 05 | D03 | | | | | |
| 06 | D03 | | | | | |
| 07 | D04 | | | | | |
| 08 | D04 | | | | | |
| 09 | D05 | | | | | |
| 10 | D05 | | | | | |
| 11 | D06 | | | | | |
| 12 | D06 | | | | | |
| 13 | D07 | | | | | |
| 14 | D07 | | | | | |
| 15 | D08 | | | | | |
| 16 | D08 | | | | | |
| 17 | D09 | | | | | |
| 18 | D09 | | | | | |
| 19 | D10 | | | | | |
| 20 | D10 | | | | | |

### 8.3 Domain scorecard

| Domain | Question IDs | Points /10 | At least 7? | Gap ID / reviewer note |
|---|---|---:|---|---|
| D01 | 01, 02 | | | |
| D02 | 03, 04 | | | |
| D03 | 05, 06 | | | |
| D04 | 07, 08 | | | |
| D05 | 09, 10 | | | |
| D06 | 11, 12 | | | |
| D07 | 13, 14 | | | |
| D08 | 15, 16 | | | |
| D09 | 17, 18 | | | |
| D10 | 19, 20 | | | |

| Overall | 01–20 | /100 | ≥80? | |

**Safety-critical correction status:** not assessed / pending / corrected and freshly demonstrated.  
**Independence:** independent review / provisional self-assessment / not assessed.  
**Knowledge decision:** pending / not met / proposed numerical gates met with unresolved verification / knowledge gate met under applicable policy.  
**Practical assessment and Stage 1 readiness:** separate decisions; not inferred from this record.

### 8.4 Evidence handling

Use the roadmap's evidence labels where applicable: the supplied assessment scenarios are SUP; learner calculations are CALC with their own inputs and working; authored hypothetical examples are SYN; expected outcomes are EXP; observations from authorized execution elsewhere are OBS/RUN only when actually obtained. Reviewer-confirmed conclusions may be marked REV when tied to the original response and scoring record. Assessment answers and scores are actual learner assessment records only after administration. A correct explanation of a command does not justify a RUN label. The practice key is not learner evidence.

Record references consulted during post-assessment study in your private remediation notes if useful; no source consultation is permitted during the closed-notes attempt unless the official rules allow it. Keep original submission, feedback, remediation and reassessment as separate records. Do not amend the original submission to make it appear that the corrected answer was given before feedback.

## 9. Gap identification, remediation and reassessment

### 9.1 Classify the gap before choosing revision

| Gap type | Typical symptom | Targeted action |
|---|---|---|
| Recall | Cannot name an essential component or distinguish two terms | Retrieve concept from memory, review relevant lesson, explain again in own words |
| Unit / arithmetic | Mixes GB/GiB, bits/bytes, rates or percentages | Re-derive with units; solve new numbers, then verify independently |
| Mechanism | Correct label but incorrect explanation of how it works | Redraw causal or architectural path; trace state change |
| Scope | Treats guest as host, memory capacity as speed, or conceptual result as live evidence | Compare two scopes and explain what the evidence does not establish |
| Procedural safety | Bypass control, overwrite source, expose secrets or omit stop conditions | Revisit safety guidance, practice safe alternatives using synthetic data, demonstrate fresh reasoning |
| Causal reasoning | Declares root cause from correlation or recovery from one metric | Construct competing hypotheses, identify missing evidence and compare matched targets |

The gap can span multiple domains. Record all relevant question IDs and the primary remediation owner. Do not assume every wrong answer has the same underlying cause.

### 9.2 Domain-targeted revision and fresh proof

| Domain | Focused revision (original module IDs and capstone components) | Fresh demonstration |
|---|---|---|
| D01 | Modules 01 and 07; components 02 and 04 | Draw a new boot sequence and file/device path, label the responsibilities and caveats |
| D02 | Modules 02 and 03; component 03 | New signed eight-bit conversion, logic truth table and encoding explanation |
| D03 | Modules 04, 05 and 09; components 03 and 04 | Trace new register/memory state; distinguish cache miss and page fault |
| D04 | Modules 06, 10 and 14; components 02 and 05 | New capacity conversion and safe known-good restore reasoning |
| D05 | Modules 08, 09 and 12; components 04, 05 and 09 | New program/process/thread scenario, address-space explanation and functional-result interpretation |
| D06 | Modules 11 and 18; components 05 and 09 | New interpreter mismatch and staging scenario; explain safe reconstruction |
| D07 | Module 13; component 06 | New secure request trace and failure classification with safe next check |
| D08 | Module 14; components 01, 05, 08 and 10 | Fresh authorization and recovery/redaction decision; demonstrate all flagged safety corrections |
| D09 | Modules 15 and 16; components 02, 04 and 07; Project 3 | New quota and GPU memory worksheet with compatibility limits |
| D10 | Modules 17 and 19; components 07 and 08; Project 2 | New metric calculation, hypothesis comparison and recovery decision |

Use the actual upstream `practice-questions.md` and `module-review-and-mastery-check.md` where present, alongside the relevant topic file(s). Do not rely on a filename alone as proof that you have completed or mastered that content.

### 9.3 Remediation record

| Field | Record |
|---|---|
| Gap ID / original question(s) / domain | |
| Original score and dimension deduction | |
| Evidence of misconception or missing capability | |
| Relevant upstream topic(s) and reason | |
| Conceptual revision plan | |
| Practical reinforcement, if needed outside the scored knowledge attempt | |
| Fresh question or task ID and acceptance requirement | |
| New response artifact and reviewer decision | |
| Remaining limitations or safety flags | |
| Status and date | |

Example (synthetic): a learner correctly calculates throughput but asserts that high CPU busy time proves CPU is the bottleneck. The gap is causal reasoning and scope, not arithmetic. Revisit Module 17 and component 07, compare two different hypothetical workloads with the same CPU busy metric, and explain what additional waiting, latency and throughput evidence is needed. Retest with a different scenario, not the previously answered question. The example does not imply that any actual learner made this error.

### 9.4 Reassessment and mastery decision

- Review the affected concept, perform a new example and explain it without notes. When the gap concerns hands-on capability, reinforce it separately in the appropriate practical activity; conceptual remediation alone cannot certify execution.
- Retest affected domains using two fresh five-point questions per domain of equivalent scope. Retest every safety-critical misconception using new questions even if its domain score already meets the minimum. Do not reuse known answers.
- Preserve the original full assessment and record the retest separately. The roadmap requires retesting the affected domain; if official score-replacement or aggregation rules are unavailable, do not silently substitute a later domain score into the old total. Record both results and use a new complete parallel form if needed to establish an unambiguous overall score. This is a proposed administration convention, not a new curriculum threshold.
- Apply the same overall, domain and safety gates under the applicable original policy. If several domains are weak or the first attempt was not independent, a full fresh form is appropriate. Do not invent an improved score for revision alone.
- Keep unresolved blockers pending, including absence of an independent review or unavailable official policies. A verified knowledge assessment is one requirement for the stage, not a substitute for the practical assessment, accepted projects, portfolio review or approved Linux lab plan.

## 10. Form A practice answer guide — read only after the practice attempt

**Stop here if you have not finished Form A.** The following roadmap answers are for learning and self-correction only. They are not Form B solutions or the scored form's key. The original concise answer guide is retained, followed by additional worked reasoning and marking guidance.

1. Hardware is physical; firmware is device initialization/control code; OS manages execution/resources; application delivers user behavior. Firmware boot path precedes OS startup.
2. PCIe is an interconnect; the OS filesystem names/manages files. A discrete GPU can exchange data with host memory via an interconnect; the bus does not provide file semantics.
3. 173 = 128+32+8+4+1 = 10101101₂ = 0xAD. Signed 8-bit value 173−256=−83.
4. For inputs 00,01,10,11, XOR = 0,1,1,0; AND = 0,0,0,1. UTF-8 encodes a code point in one to four bytes; user-perceived characters may include multiple code points.
5. x5=9, x6=4, x7=13, word[108]=13, PC=16 under the stated aligned 32-bit instruction assumptions.
6. A cache hit can avoid accessing a slower level. Page faults may be resolved without disk I/O (e.g. demand-zero or other resident mapping behavior); not all are major faults.
7. 256×10^9/2^30≈238.42 GiB. Partitions, metadata, reserved and allocated space affect filesystem capacity/free space.
8. Matching digests support byte identity relative to a known-good digest. Recovery requires an independently available copy and tested restoration; provenance is separate.
9. Program is instructions/data; process is running execution context; threads share many process resources. Virtual addresses allow controlled per-process mappings.
10. Zero conventionally signals normal success to the caller, but functional output is wrong; task fails.
11. PATH affects command lookup. Python's package environment controls available packages. Explicit interpreter path, version and prefix checks show the selected environment.
12. Working tree holds current files; index stages a snapshot; commit records history. Ignore rules do not remove tracked secrets; revoke/rotate actual exposed credentials and follow approved cleanup.
13. Resolve hostname (possibly cached), connect to IP/port, verify TLS, send HTTP, receive response. Loopback remains local. HTTP/3 differs from this TCP example.
14. 404: HTTP-layer missing resource; certificate failure: TLS trust/identity; refusal: transport endpoint/listener. Check path/authorization, trust/time/hostname, or own listener respectively; do not bypass TLS.
15. Identity, allowed action, minimum required privileges respectively. Secret disclosure creates access risk; use fake examples and redact.
16. Stop relying on the restore; verify source/destination, algorithm and bytes, restore from trusted copy to new location, compare again. Never overwrite unique originals or hide mismatches.
17. A VM normally has a guest kernel over virtual hardware; a Linux container shares the relevant host kernel. Quotas and scheduling may restrict visible CPU resources.
18. No: host RAM is not automatically device allocation space; offloading/unified memory is workload/backend-specific. Check driver, runtime, OS, hardware support, model precision and overhead.
19. 750/25=30 operations/s; 150/3=50 MB/s; 50×8=400 Mbit/s. High utilization alone is not proof; compare latency, waiting, throughput and workload scope.
20. Worker concurrency may cause pressure/paging contributing to disk wait. Evidence of unchanged memory demand with independently slow disk or persistent latency after verified rollback would weaken that account. Verify matched workload, recovery targets, known-good config and sustained behavior; label supplied evidence.

### 10.1 Worked reasoning for practice calculations and state transitions

**A03 — Eight-bit representation.** The unsigned place values are 128, 64, 32, 16, 8, 4, 2 and 1. Select the values 128, 32, 8, 4 and 1 to sum to 173. The binary groups `1010` and `1101` correspond to hexadecimal A and D. With eight-bit two's complement, the leading 1 indicates a negative signed interpretation; subtract 2^8 from the unsigned value, giving 173 − 256 = −83. The bit pattern has not changed. This reasoning depends on the explicitly specified width and signed representation.

**A04 — Truth table.** A one-bit half-adder has no carry-in. XOR is the sum; AND is the carry into the next higher bit. UTF-8 uses variable-length code-point encodings; the number of user-perceived characters is not necessarily the number of code points or bytes.

| A | B | Sum (XOR) | Carry (AND) |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**A05 — Instruction trace.** Address offsets are bytes, and each load or store is a 32-bit word operation. The example assumes sequential four-byte instructions, no exception and aligned addresses.

| PC before | Instruction | Read | Changed data state | PC after |
|---:|---|---|---|---:|
| 0 | `lw x5,0(x10)` | x10=100; word[100]=9 | x5=9 | 4 |
| 4 | `lw x6,4(x10)` | x10=100; word[104]=4 | x6=4 | 8 |
| 8 | `add x7,x5,x6` | x5=9; x6=4 | x7=13 | 12 |
| 12 | `sw x7,8(x10)` | x10=100; x7=13 | word[108]=13 | 16 |

The final architectural state is not a cycle-level trace; no CPU timing, native assembly execution or hardware experiment is implied. The store does not change the source register. The initial destination word need not be known to establish the final stored value.

**A07 — Storage units.** Convert 256 GB decimal to bytes: 256 × 10^9 = 256,000,000,000 B. Divide by bytes per GiB (2^30 = 1,073,741,824 B/GiB): 256,000,000,000 / 1,073,741,824 ≈ 238.42 GiB. This is a capacity-unit conversion, not a free-space query. The actual filesystem capacity depends on partitioning and other allocation details; available space also depends on usage, reservations and filesystem accounting.

**A19 — Rates.** Successful operation throughput = count / seconds = 750 / 25 = 30 operations/s. Payload throughput = 150 MB / 3 s = 50 MB/s. With eight bits per byte and decimal prefixes, 50 MB/s × 8 = 400 Mbit/s. These are interval averages; neither line rate nor utilization alone proves where the workload waits.

**A20 — Recovery interpretation.** In the supplied Project 2 packet, throughput drops from 99 to 64 operations/s, a relative reduction (99−64)/99 ×100 ≈35.35%. Incident latency is 420/95 ≈4.42 times baseline. Incident error fraction is 36/100 = 36%; the recovery fraction is 2/100 = 2%. Recovery successful throughput 98 is at least 90, p95 of 110 ms is at most 120 and 2% equals the allowed error limit. The supplied window therefore meets all three teaching targets. Increased concurrency, low available RAM, swap-in and elevated disk latency support memory pressure as a plausible mechanism. Other possibilities include independent storage delays or dependency delays. Matched longer-window recovery, verified configuration and targeted attribution evidence would be needed for a real recovery claim. A synthetic data packet cannot establish that you have performed actual remediation.

**A14 — HTTP scope clarification.** A 404 means that the server did not find a current representation or is unwilling to disclose that one exists. It does not by itself prove that a file is absent on disk, nor is it a transport failure. A certificate-verification error indicates that the secure peer verification did not succeed; investigate the hostname, clock and trust configuration within authorized scope. A refused local connection calls for checking the intended listener and address, not changing security controls.

### 10.2 Practice marking focus

Use the generic 2/2/1 rubric rather than copying the answer guide verbatim. The table helps identify why an answer was incomplete.

| Practice question | Answer focus | Reasoning focus | Limit/application focus |
|---|---|---|---|
| A01 | Roles and boot order | Responsibilities and relationship | Platform variation / scope |
| A02 | Interconnect vs filesystem | CPU/GPU path | Bus is not file semantics |
| A03 | All three numerical interpretations | Place values and signed width | Same bits, different interpretation |
| A04 | Complete truth table | Sum/carry and variable-length encoding | Code points vs user-perceived characters |
| A05 | Correct final PC and data state | Four state transitions | Abstract aligned instruction model |
| A06 | Hit benefit, page fault distinction | Locality and possible fault resolution | No inevitable disk I/O |
| A07 | Correct GiB value | Decimal-to-binary unit derivation | Not filesystem available space |
| A08 | Correct integrity and recovery distinction | Known-good comparison and restoration | Independent backup and provenance |
| A09 | Program/process/thread distinction | Resource sharing and virtual mapping | Controlled sharing / scope |
| A10 | Correct judgment of failed behavior | Exit status versus expected output | Verify function independently |
| A11 | PATH vs package environment | Interpreter identity and prefix check | Shell/editor selection caveat |
| A12 | Working tree/index/commit and ignore limitation | Snapshot and tracking semantics | Credential exposure response |
| A13 | Correct HTTPS sequence | DNS/transport/TLS/HTTP roles | Loopback and protocol variant |
| A14 | Correct three-layer classifications | Targeted first observations | Do not bypass protection |
| A15 | Three security concepts | Apply least privilege and secret risk | Privacy-safe evidence |
| A16 | Do not accept mismatch | Verify trusted source and fresh restore | Preserve original and escalate if needed |
| A17 | VM vs container and quota distinction | Kernel boundaries, visibility/entitlement | Visible CPUs do not prove throughput |
| A18 | No automatic VRAM fit | Host/device and compatibility | Backend-specific offloading / overhead |
| A19 | All three rates | Formula, substitution and units | Utilization does not prove bottleneck |
| A20 | Supported hypothesis and recovery claim | Competing explanations and matched evidence | Uncertainty, no actual execution claim |

### 10.3 Common preparation errors

- Memorizing a definition without being able to apply it in a new scenario.
- Changing bit width or decimal/binary unit conventions mid-calculation.
- Treating a cache miss, page fault, memory pressure and disk failure as synonymous.
- Confusing a successful exit with verified behavior or a matching digest with authenticated provenance.
- Assuming visible CPU count is guaranteed quota or adding host RAM directly to dedicated VRAM.
- Declaring a cause from simultaneous metric changes or recovery from a single improved metric.
- Giving an unsafe remediation instead of explaining an authorization or evidence limitation.
- Treating practiced answers or a generated educational file as evidence of actual mastery.

## 11. Assessment completion and downstream handoff

- [ ] Original assessment policy checked or limitation explicitly recorded.
- [ ] Fresh assessment form selected without prior learner exposure; original answers preserved.
- [ ] All 20 questions marked with actual response evidence and 2/2/1 scores.
- [ ] Overall and ten domain scores calculated and checked against proposed or applicable official criteria.
- [ ] Safety-critical misconceptions identified, corrected and demonstrated on fresh questions.
- [ ] Gaps linked to specific upstream modules; reassessment evidence recorded where necessary.
- [ ] Independent reviewer status or provisional self-assessment stated accurately.
- [ ] Portfolio updated with actual knowledge outcome, not fabricated project or practical results.

After this assessment, the next learning component is `12-stage-0-practical-assessment.md`. It requires independently verified application, not just written explanations. The stage handoff component `13-stage-1-entry-criteria-and-remediation-plan.md` integrates the knowledge assessment, practical assessment, all three accepted projects and mandatory prerequisite evidence. Consult the actual Stage 1 policies under `02-Linux_Fundamentals/00-Stage-1-Overview/` before any final readiness decision. In the supplied tree these include `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`, `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`, `SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md` and `SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`.

**Learner status:** not assessed by this educational file. Complete the actual assessment, review, remediation and evidence verification before claiming mastery. The goal is reliable understanding that transfers to later Linux, programming, software, data, infrastructure and AI engineering work, not simply obtaining a numerical score.
