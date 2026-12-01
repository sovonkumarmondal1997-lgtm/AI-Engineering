# 08 — Operating Systems and Process Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `README.md`  
**Version:** 1.0 — reviewed instructional reference; conditional freeze pending the limitations disclosed with delivery.  
**Role:** Module entry, navigation, readiness and completion contract.

## 1. Start here

This is the first document to study in Module 08. It explains what you will learn, what you need before starting, the order in which to study, how to work safely, and how to demonstrate mastery. It is not a substitute for the 18 lesson files, the labs, the project or the final assessment.

A computer contains a central processing unit (CPU), memory, persistent storage and devices. Applications need to use these finite resources while avoiding unauthorized interference with each other. An operating system (OS) supplies usable resource abstractions, manages execution and coordinates permitted access. Its kernel is its privileged core, not the entire OS. A process is an OS-managed execution environment for a running program; threads are execution units using its resources. For example, a browser and a text editor can make progress concurrently while a worker waits for input/output (I/O). The system may schedule a different runnable thread during a wait; an application request may be served from cache instead of reaching a physical device.

The following is a simplified functional model, not a platform-specific kernel diagram.

```text
Applications     [editor] [browser] [worker]
                      | permitted interfaces
User space       libraries / runtimes / OS services
====================== protection boundary ======================
Kernel           scheduler | memory manager | filesystem | drivers
                      | controlled hardware interaction
Hardware         CPU(s) | RAM | persistent storage | controllers
```

RAM means random access memory. Actual placement of drivers and services varies by operating system. A user-space operation does not necessarily enter the kernel, and a privilege-mode transition does not necessarily switch the executing thread.

### Why this module matters

Without process, thread, resource and protection concepts, it is difficult to reason correctly about why a program is slow, how concurrent workers interact, why an exit status alone is insufficient, and how system isolation and cleanup support reliability. These foundations transfer to backend servers, data pipelines, ML training workers, model serving and agent execution. This module teaches the concepts and safe analytical practice, not production implementation of those systems.

## 2. Outcomes and intended depth

| ID | Independently demonstrate (master now) | Evidence |
|---|---|---|
| O01 | Describe abstraction, isolation, resource ownership, and OS versus kernel | L01–04 diagrams and comparison |
| O02 | Distinguish program, process, PID, TID, parent and child, exit and image replacement | L05–07, L16 lifecycle trace |
| O03 | Trace ready/running/blocked states and distinguish mode transitions from switches | L08 timeline |
| O04 | Solve FCFS, RR and priority scheduling examples under stated assumptions | L09 calculations, project |
| O05 | Distinguish concurrency, parallelism and common concurrency failures | L10–11 interleaving and wait graph |
| O06 | Select IPC, graceful shutdown and supervised execution patterns | L12–14 workflow |
| O07 | Inspect permitted sample processes/threads, interpret CPU time and memory metrics | L15, labs and project |
| O08 | Compare mutex, semaphore, condition variable and atomic operations | L17 table and traces |
| O09 | Compare kernel architectures without treating modularity as exclusive | L18 diagram |
| O10 | Perform an evidence-backed investigation, distinguish unknown from absent, clean up safely | project and final gate |

PID = process identifier; TID = thread identifier; FCFS = First-Come, First-Served; RR = Round Robin; IPC = interprocess communication.

**Depth contract:** M = master independently with explanation and reproducible evidence; I = introductory awareness, including limitations; D = defer implementation. You must reach score 2 on required outcomes, not simply finish reading. The numbered lessons define detailed M/I/D boundaries.

**In scope:** foundational OS responsibilities and families, protection and system calls, process/thread lifecycle, scheduling models and timing, concurrency and synchronization, IPC (interprocess communication), cooperative shutdown, supervision, safe inspection and kernel organization.

**Out of scope:** kernel and driver implementation, live scheduler tuning, systems administration, advanced concurrent programming, detailed virtual-memory implementation, network programming, stress tests and production profiling. Module 16 (GPU and AI Accelerator Architecture) comes later; it is not an entry prerequisite. GPU coordination is awareness only.

## 3. Prerequisites and readiness

Use your actual evidence from the preceding modules, not the existence of roadmap filenames as evidence of completion. No programming experience, administrative access, GPU, advanced shell commands, new software installation or network access is required.

| Preceding module | Required recall / evidence |
|---|---|
| `00-Stage-0-Overview/` | 0–2 scale, safe sandbox, source checking, knowledge and safety gates |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU/RAM/storage/device/OS roles, local vs remote and safe inventory |
| `02-Number-Systems-and-Digital-Data-Representation/` | bits, bytes, KiB/MiB/GiB, integer and address interpretation |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | registers, clock and control signals, state transition |
| `04-CPU-Organization-and-Instruction-Execution/` | PC, stack/register concept, core vs hardware thread, clock and instruction counts |
| `05-Memory-Architecture-and-Hierarchy/` | address spaces vs physical RAM, hierarchy, cache, latency and bandwidth, shared data |
| `06-Storage-Devices-and-Data-Persistence/` | I/O wait, buffering, completion vs durability, safe non-destructive observation |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | firmware → kernel → services, controllers, interrupts, DMA, driver roles |

### 3.1 Closed-notes entry diagnostic

Answer before consulting the key. Write your reasoning and units. A calculator may be used after you write the formula.

1. What is a CPU register?
2. What is an instruction pointer?
3. Convert 4096 KiB to MiB.
4. Convert 250 ms to seconds.
5. What does a byte address identify?
6. What survives power removal: typical DRAM or persistent SSD data?
7. Why may an I/O request wait?
8. Why is a hardware thread not a software thread?
9. What does a driver do?
10. What does DMA offload, and what work remains for the CPU?
11. Why is a saved file not necessarily durable just because a write returned?
12. Name five forbidden operations in this module and explain what to do if uncertain.

<details>
<summary>Answer key — open only after attempting</summary>

1. Small CPU storage used during execution.
2. A register or architectural execution-state component identifying the instruction location according to the architecture.
3. 4096 / 1024 = 4 MiB.
4. 250 / 1000 = 0.25 s.
5. A byte location in a byte-addressable address space.
6. Persistent solid-state drive (SSD) data under normal specified retention conditions; typical dynamic RAM (DRAM) is volatile.
7. The required device, queue or data may not yet be available.
8. A hardware thread is a hardware execution context; a software thread is a schedulable execution unit.
9. It mediates OS/device operations through supported interfaces.
10. Direct memory access (DMA) offloads data movement; the CPU still performs setup, management and completion handling as needed.
11. Data can still reside in buffers; durability depends on the storage and flush semantics.
12. No privilege escalation, forced stopping of other processes, service changes, resource stress or kernel changes. If uncertain, stop, document the issue and use the supplied sample route.

</details>

**Entry gate:** At least 10/12 independently correct, with questions 3, 4, 8, 10 and 12 mandatory. Verify all earlier mandatory gates separately. If a question is missed, review its prerequisite and retry with fresh values or an independent explanation. Do not advance on an unresolved mandatory prerequisite.

### 3.2 Mathematical toolkit and where to learn formulas

- A millisecond (ms) is 1/1000 of a second (s). A kibibyte (KiB) is 1024 bytes; a mebibyte (MiB) is 1024 KiB.
- CPU time measures accounted execution time, while wall time includes elapsed time even when the task is not executing. Check the tool's accounting and normalization conventions.
- A percentage is a fraction multiplied by 100. An arithmetic mean is the sum divided by the count.
- Write units and intermediate steps; round percentages to two decimal places at the end. Distinguish counts, rates and durations.
- In paper timelines, `[a,b)` includes time a and excludes b. The arrow `→` indicates a transition or directed dependency.
- For scheduling calculations, use [Lesson 09](09-preemptive-scheduling-priorities-and-fairness.md); for state transitions and switching, use [Lesson 08](08-process-states-scheduling-and-context-switches.md). For CPU-time ratios, normalization and introductory memory metrics, use [Lesson 15](15-process-inspection-task-manager-and-system-monitor.md).

The roadmap's default scheduling model is one logical CPU, no I/O and zero context-switch cost unless otherwise stated. Actual OS schedulers need not match these educational models. Never interpret paper timelines as measured traces.

## 4. Original project tree

The paths below are the prescribed curriculum structure. They describe intended files, not proof that every file body has already been authored.

```text
08-Operating-Systems-and-Process-Management/
├── 01-what-an-operating-system-does.md
├── 02-windows-linux-macos-and-unix-like-systems.md
├── 03-kernel-user-space-and-privilege-modes.md
├── 04-system-calls-and-hardware-access.md
├── 05-programs-executables-processes-and-process-identifiers.md
├── 06-process-creation-lifecycle-and-exit-status.md
├── 07-threads-and-process-resource-sharing.md
├── 08-process-states-scheduling-and-context-switches.md
├── 09-preemptive-scheduling-priorities-and-fairness.md
├── 10-concurrency-versus-parallelism.md
├── 11-race-conditions-locks-and-deadlock-intuition.md
├── 12-interprocess-communication-pipes-shared-memory-and-sockets.md
├── 13-signals-and-graceful-termination.md
├── 14-services-daemons-and-background-jobs.md
├── 15-process-inspection-task-manager-and-system-monitor.md
├── 16-process-creation-fork-exec-wait-and-spawn.md
├── 17-mutexes-semaphores-condition-variables-and-atomic-operations.md
├── 18-monolithic-microkernel-and-modular-kernel-architecture.md
├── Labs/
│   ├── 01-inspect-processes-threads-and-resource-usage-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-inspect-processes-threads-and-resource-usage.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

There are 28 file entries: 18 lessons, 3 laboratory files, 3 project files and 4 root files. `Labs/` and `Projects/` are the two subfolders. No extra curriculum file is required.

## 5. Learning order and navigation

Follow the study order below rather than the tree's display order. Begin [learning-notes.md](learning-notes.md) at entry and update it after every lesson and practical activity. Practice questions are formative and may be attempted alongside the relevant lesson; the final review is separate.

| Block | Files | Dependency | Proposed focused time |
|---|---|---|---|
| Entry | README, learning-notes, diagnostic | 00–07 actual completion | 2 h |
| A | L01–04 | hardware, boot, CPU and memory | 4–6 h |
| B | L05–07 | A | 3–5 h |
| C | L08–10 | B, CPU time and arithmetic | 5–7 h |
| D | L11–14 | B/C, state and hardware event intuition | 5–7 h |
| E | L15–18 | A–D; revisit L06 and L11 | 5–7 h |
| Guided | Labs README, guided lab | all core lessons | 3–4 h |
| Independent | independent lab | guided, fresh fixture | 2–3 h |
| Project | Projects README, criteria, project | lab gates | 4–6 h |
| Exit | practice-questions, module-review | project acceptance | 3–4 h |

The 36–51 focused hours are a planning estimate excluding remediation, not a deadline or evidence of mastery. Use 45–60 minute study blocks. Preview L15 only if necessary to understand safe observation; complete it in numbered order. Revisit L06 after L16 and L11 after L17.

### 5.1 Numbered lesson links

| Lesson | Intended learning purpose |
|---|---|
| L01 — [01-what-an-operating-system-does.md](01-what-an-operating-system-does.md) | Explain the OS as a resource coordinator, abstraction provider and protection mechanism. |
| L02 — [02-windows-linux-macos-and-unix-like-systems.md](02-windows-linux-macos-and-unix-like-systems.md) | Compare kernel families, distributions, user environments, compatibility and native observation tools. |
| L03 — [03-kernel-user-space-and-privilege-modes.md](03-kernel-user-space-and-privilege-modes.md) | Distinguish CPU privilege modes, account permissions and isolated address spaces. |
| L04 — [04-system-calls-and-hardware-access.md](04-system-calls-and-hardware-access.md) | Trace a controlled request through API, library, kernel, cache or device and return. |
| L05 — [05-programs-executables-processes-and-process-identifiers.md](05-programs-executables-processes-and-process-identifiers.md) | Distinguish program, executable, process, PID and TID; reject stale identities. |
| L06 — [06-process-creation-lifecycle-and-exit-status.md](06-process-creation-lifecycle-and-exit-status.md) | Trace creation, execution, waiting, exit and collection; interpret status separately from correctness. |
| L07 — [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md) | Compare shared process resources with per-thread execution context and hardware contexts. |
| L08 — [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md) | Draw state transitions and explain scheduler selection, saved context and privilege transitions. |
| L09 — [09-preemptive-scheduling-priorities-and-fairness.md](09-preemptive-scheduling-priorities-and-fairness.md) | Solve FCFS, Round Robin and priority models; compare fairness, response and overhead. |
| L10 — [10-concurrency-versus-parallelism.md](10-concurrency-versus-parallelism.md) | Explain interleaved execution versus simultaneous execution on available hardware. |
| L11 — [11-race-conditions-locks-and-deadlock-intuition.md](11-race-conditions-locks-and-deadlock-intuition.md) | Trace lost updates, critical sections and circular waits; distinguish starvation and livelock. |
| L12 — [12-interprocess-communication-pipes-shared-memory-and-sockets.md](12-interprocess-communication-pipes-shared-memory-and-sockets.md) | Compare pipes, shared memory and sockets; reason about buffering and synchronization. |
| L13 — [13-signals-and-graceful-termination.md](13-signals-and-graceful-termination.md) | Explain notification, cooperative cleanup, forced termination risks and platform distinctions. |
| L14 — [14-services-daemons-and-background-jobs.md](14-services-daemons-and-background-jobs.md) | Distinguish services, daemons, background jobs and supervision. |
| L15 — [15-process-inspection-task-manager-and-system-monitor.md](15-process-inspection-task-manager-and-system-monitor.md) | Interpret process/thread observations, cumulative CPU counters, memory labels and identity. |
| L16 — [16-process-creation-fork-exec-wait-and-spawn.md](16-process-creation-fork-exec-wait-and-spawn.md) | Compare Unix-like fork/exec/wait/spawn and Windows process creation at conceptual depth. |
| L17 — [17-mutexes-semaphores-condition-variables-and-atomic-operations.md](17-mutexes-semaphores-condition-variables-and-atomic-operations.md) | Select mutexes, semaphores, condition variables and atomic operations for specific invariants. |
| L18 — [18-monolithic-microkernel-and-modular-kernel-architecture.md](18-monolithic-microkernel-and-modular-kernel-architecture.md) | Compare service placement, fault domains and modularity across kernel designs. |

### 5.2 Conceptual dependencies

```text
00–07 foundations → L01–04 OS, families, protection, system calls
                                ↓
L05–07 process, lifecycle, threads → L08–10 states, policy, concurrency
                                ↓
L11–14 races, IPC, shutdown, services → L15–18 inspection, creation,
                                        synchronization, architecture
Revisit L06 after L16; revisit L11 after L17.
                                ↓
guided lab → independent lab → assessed project → fresh mastery → 09
```

This map shows conceptual relationships and revisit points, not a new lesson order. The required numbered study order remains L01 through L18.

### 5.3 Laboratories

After the core lesson gates, read the [Labs/README.md](Labs/README.md) for setup, admission and stopping rules. Then complete:

1. [Guided laboratory](Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md): practice with supplied process, thread, scheduling and resource fixtures; optional authorized observation.
2. [Independent practice and evidence](Labs/02-independent-practice-and-evidence.md): solve fresh inputs without following the guided solution, audit calculations and document evidence.

Use a paper/calculator route whenever live inspection is unavailable or unsafe. Do not replace independent practice with copying guided results.

### 5.4 Assessed project

After both lab gates, study [Projects/README.md](Projects/README.md), then [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) before starting [01-inspect-processes-threads-and-resource-usage.md](Projects/01-inspect-processes-threads-and-resource-usage.md).

The project integrates architecture diagrams, process and thread identity, lifecycle, scheduling timelines and metrics, concurrency, synchronization, IPC, resource calculations and an evidence-backed investigation. It is not a monitoring product, benchmark or kernel implementation. The P fixture is the required analytical basis; a permitted live appendix is optional. Complete all 12 acceptance criteria independently.

### 5.5 Learning records and assessment

- [learning-notes.md](learning-notes.md): maintain 18 topic entries and three practical reflections, with assumptions, evidence, checks and remediation.
- [practice-questions.md](practice-questions.md): 36 formative questions, two per lesson. Correct both after remediation and satisfy the lesson gate.
- [module-review-and-mastery-check.md](module-review-and-mastery-check.md): separate closed-notes summative check and fresh K practical assessment after project acceptance. Do not consult its answer key prematurely.

Relative links point to intended locations in the prescribed tree; targets may not yet have been authored. Do not treat a missing file as permission to skip it. The module-level roadmap's §11 source register supplies learning references and source-to-claim guidance; it is not an extra required file in this module. Use the existing Stage 0 authoritative learning resources and reference register for upstream guidance. Technical source checks are separate from learner observations.

## 6. How to study

For each lesson follow this cycle: recall prerequisites → learn the concept → understand the mechanism → study the worked example → predict an outcome → practice → verify → independently explain and demonstrate. Draw diagrams from memory and reconstruct calculations rather than memorizing answers.

A useful study routine is to state the platform or model, define the terms, describe the causal mechanism, test your prediction against a fixture or permitted observation, and explain a limitation. Record what failed and retry with fresh inputs. Use your own words and units; do not merely repeat the lesson.

## 7. Mandatory safety and evidence rules

Read the Stage 0 safe-lab guide before any observation. The [Labs/README.md](Labs/README.md), [guided lab](Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) and [project brief](Projects/01-inspect-processes-threads-and-resource-usage.md) implement the module roadmap's §5 safety policy. These rules apply even if a tool provides additional features.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |


### 7.1 Preflight — all seven conditions required

1. Confirm you have authorization to use the chosen environment.
2. Identify the OS and whether you are using a host, guest, container or other environment; identify the existing observation tool.
3. Use a disposable owned sample without important unsaved data.
4. Identify normal exit and a safe cleanup route.
5. Confirm the action is read-only, or the explicitly permitted bounded helper.
6. Understand workload, sampling, time and run limits.
7. Plan redaction and safe storage of evidence.

If any condition fails, record the reason and use the paper/sample route.

### 7.2 Route selection and stop conditions

Paper, calculator and supplied fixtures are sufficient for analytical mastery. If permitted, choose one existing native GUI: Windows Task Manager, a Linux System Monitor where available, or macOS Activity Monitor. Do not assume columns or metric definitions are identical. Optional prewritten commands or helper belong to the guided lab and require the specified preflight and trusted existing tools; no installation or administrative privileges are required. Never experiment on critical services or other processes.

The approved helper, if chosen, explicitly creates one worker thread, no child launches, uses one tiny fixed computation and five samples, and normally runs for about 12 seconds. Take three to five observations nominally 3 seconds apart; stop sampling by 30 seconds, use at most two live runs per activity and cool down between. These are procedural limits, not OS-enforced memory/CPU quotas or real-time guarantees.

Stop if identity changes, unexpected child/thread growth, unusual sustained resource usage, an unexpected unrelated window, an unresponsive environment, missing exit or the 30-second limit occurs. Close only your own empty disposable app normally. For your own foreground helper, wait for automatic exit or use Ctrl+C once in its active terminal if needed. If unresponsive, do not issue repeated signals, force quit, elevate privileges, modify services or reboot critical systems. Document the limitation, seek authorized support if needed and use supplied data. Remove only disposable files that you created and can identify using ordinary file-manager actions.

### 7.3 Evidence classification

| Label | Meaning |
|---|---|
| `FACT` | Documented behavior, with source/version |
| `MODEL` | Explicit simplifying assumptions |
| `CALC` | Derived value from stated inputs |
| `SAMPLE` | Fictional supplied input, not measured |
| `OBS` | Actual dated, permitted observation |
| `UNKNOWN` | Not accessible or not established |
| `DESIGN` | Instructional design decision |

Record date, environment, tool/version, identity alias, metric label, units, observation interval, provenance, assumptions, limitation, independent check and cleanup where applicable. Never convert SAMPLE or CALC to OBS. An inaccessible field is UNKNOWN, not zero or absent. Redact usernames, sensitive paths, arguments, credentials, identifiers and unrelated rows; screenshots are optional. Do not claim to have tested a command, GUI, benchmark or process if you did not.

## 8. Mastery and completion requirements

Use the 0–2 mastery scale from Stage 0: 0 = unable or incorrect; 1 = guided/partial; 2 = independently correct explanation and supporting evidence. A core criterion below 2 cannot be averaged away. Reading is not mastery; a correct answer without the required explanation or evidence is not sufficient.

| Competency | Evidence | Required score |
|---|---|---:|
| O01–O02 OS architecture, lifecycle and identity | L01–07,16 plus project AC02–03/10 | 2 each |
| O03–O04 state/scheduling | L08–09, P and K timelines | 2 each |
| O05–O06 concurrency/IPC/shutdown | L10–14,17, K traces | 2 each |
| O07 process/thread/resource observation | L15, G/I/P/K calculations; route honestly recorded | 2 analytical; live status separate |
| O08 synchronization primitives | L17, P/K | 2 |
| O09 kernel architecture | L18, project | 2 |
| O10 integrated evidence and safety | project rubric, K | 2 |
| Guided & independent practical gates | evidence packet | pass both |
| Project acceptance | AC01–12 | 24/24 |
| Summative knowledge | KQ01–20 | ≥16/20, every starred core correct |
| Fresh practical K | 8 tasks | 16/16 |
| Safety and evidence integrity | all activity checklists | pass both |


**Project gate:** AC01–AC12 all at 2 (24/24). **Final knowledge gate:** at least 16/20 (80%) and all starred core questions correct. **Fresh practical gate:** all eight K tasks at 2 (16/16). Both safety and evidence integrity vetoes must pass. Use fresh fixtures when retesting; if the K answers were seen prematurely, use new inputs and record a new assessment.

Safety veto: any unauthorized process control, critical service or privileged changes, uncontrolled resource activity, unsafe evidence collection or stop-rule violation fails the practical gate. Stop, review policy and use sample data rather than dangerous remediation.

Evidence veto: invented measurements, guessed identities, false live claims or concealed missing/failed results invalidate the evidence. Correct the record and rerun analytical work with honest provenance.

Live observation is separately recorded as exercised or not exercised; sample-based analytical mastery is valid but cannot establish live tool competency.

### 8.1 Remediation workflow

1. Identify the exact failed outcome, lesson, criterion or evidence field.
2. Classify the issue: concept, calculation, unit, assumption, identity, tool mismatch, evidence or safety.
3. Return to the relevant lesson and repair the explanation using a different example.
4. Independently solve a fresh trace or fixture and verify the result.
5. Record score, date, evidence location, correction and retest. Do not escalate privileges to obtain missing information.

For example, if a CPU percentage is incorrect, revisit L15, confirm that the counter is cumulative, subtract matching-identity samples, convert units consistently, state the available logical CPU capacity and compute both applicable ratios. Do not use a new measurement as evidence if the original identity cannot be established.

## 9. Downstream handoff

The next module is `09-Operating-System-Memory-Management/`. Transfer your understanding of protected process address spaces, per-thread stacks and shared resources, memory metric ambiguity, state transitions and resource accounting. Detailed address translation, paging, page tables, memory management unit (MMU), translation lookaside buffer (TLB), allocation, swapping and memory pressure belong there. Subsequent modules extend these concepts to filesystems, shell use, runtimes, networking, security, virtualization, GPU architecture and system performance. The later Linux stage adds operational skills under its own prerequisites and safety gates.

Do not begin Module 09 until this module's actual mastery gates pass and progression is authorized.

## 10. README entry/navigation gate

Without looking at this document, demonstrate that you can:

1. Explain what Module 08 teaches and name two deferred topics.
2. Explain the order: entry diagnostic and notes, L01–L18, guided lab, independent lab, project criteria and project, final assessment.
3. Find the exact lesson paths for scheduling formulas and CPU-time/resource measurements, and the lab safety guidance.
4. Distinguish mandatory analytical work from optional live observation and optional helper execution.
5. Explain the seven preflight conditions, stop rule and difference between SAMPLE and OBS.
6. State the entry and final mastery thresholds, both vetoes and the next module.
7. Describe a concrete remediation plan for a missed outcome.

Score 2 when all seven are independently correct and you can locate the relevant paths. If not, review the relevant section, then retry. Passing this navigation gate is not completion of Module 08 and does not replace the entry diagnostic.

**Next scheduled file:** `learning-notes.md`. Open it at entry and maintain it throughout the module. Do not advance to the next file without explicit instruction.
