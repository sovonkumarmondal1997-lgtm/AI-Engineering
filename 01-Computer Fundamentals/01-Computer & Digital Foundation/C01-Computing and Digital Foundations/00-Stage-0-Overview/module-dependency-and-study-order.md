# Module Dependency and Study Order

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `00-Stage-0-Overview/`  
**File:** `module-dependency-and-study-order.md`  
**Version:** 1.0 | **Audience:** Complete beginner | **Learning session:** D

## 1. Purpose and learning objectives

A dependency is a relationship in which one activity needs knowledge, a skill or an artifact from another activity. For example, reading a storage specification is easier when you know what a byte is and can distinguish memory from storage. A study-order map makes these relationships visible so that you can prepare for a topic rather than simply follow the order of folders in a file manager.

This file is your navigation and prerequisite reference for the **entire Stage 0**, not a lesson on all its technical subjects. You will use it throughout the stage to decide what to study, what evidence to retain, what to review when blocked, and when you are ready for the next module. It also describes the transition to the Linux stage without attempting to teach Linux administration here.

### 1.1 Entry requirements

- Read `README.md` and be able to locate a module in the curriculum tree.
- Use `stage-prerequisites-and-learning-objectives.md` to establish your readiness baseline.
- Complete or remediate the arithmetic diagnostic in `beginner-diagnostic-and-basic-arithmetic-refresher.md`.
- For hands-on work, satisfy the safety requirements in `safe-lab-environment-and-tooling-guide.md` and practice on your selected platform using `windows-linux-macos-command-equivalence-guide.md`.
- Recognize introductory terms such as file, folder, processor, memory, operating system and shell. Detailed mastery of those concepts comes later.

If a requirement is not yet met, record it and revisit its owner. You may read the map on paper without a computer, but cannot claim that a practical requirement has been demonstrated without the appropriate evidence. This file does not require installing software, writing code, buying a GPU or creating a cloud account.

### 1.2 Observable learning objectives

By the end of this file, you should be able to:

1. Distinguish folder classification from pedagogical study order.
2. Interpret a directed prerequisite arrow and distinguish a required prerequisite from a useful supporting skill.
3. Locate all 20 Stage 0 modules (including the overview) in their original categories and follow the recommended sequence.
4. Explain at least five selected dependency relationships, using the upstream knowledge and downstream task rather than reciting numbers.
5. Identify evidence needed for a module transition and diagnose a missing prerequisite.
6. Explain what blocks the integrated capstone and the Stage 0 to Stage 1 transition.
7. Use the map to plan a revisit without renaming, moving or skipping a curriculum entry.

## 2. How dependency-based learning works

### 2.1 Classification, sequence and prerequisites

A **category** groups related technical subjects. A **module number** identifies a module. The **recommended study sequence** determines when to study a module so that earlier knowledge can be reused. A **prerequisite** is a capability or artifact needed for a particular task. An **exit gate** is a check of the evidence that you have achieved an expected outcome. These are different ideas.

| Concept | Example from this stage |
|---|---|
| Classification | Module 16 belongs to C02 because accelerators are computer hardware. |
| Study order | Study 16 after 15 in the recommended sequence, not immediately after 07 just because both are in C02. |
| Required prerequisite | Data representation in 02 supports the digital logic work in 03. |
| Useful supporting skill | Performance reasoning in 17 helps with workstation decisions in 18; it is not an additional hard prerequisite of 18 in this map. |
| Exit evidence | The instruction trace from 04 shows more than recognition of the term CPU. |

Required prerequisites in this document describe the curriculum's intended learning path, not universal laws about what any person must study before encountering a concept. A learner can look ahead for motivation; that does not waive mastery checks. For the prescribed complete-beginner path, follow the recommended sequence even when a graph would permit some independent topics to be studied earlier. Do not convert a useful supporting skill into a new compulsory gate.

### 2.2 Reading a directed dependency map

```text
02 (data representation) --> 03 (digital logic) --> 04 (CPU execution)
```

The arrow points from a provider of knowledge to the module that uses it. Module 03 directly needs knowledge from 02; 04 needs several earlier modules, including 03. An **indirect prerequisite** is inherited through a chain. For example, if 03 depends on 02 and 04 depends on 03, 02 also supports 04 indirectly. The roadmap can still list 02 explicitly for 04 when that skill matters directly to the task.

A **node** is a module; an **edge** is a dependency relationship. A **cycle** would mean a module needs another which eventually needs the first before either can be started. Such a contradiction must be resolved at the learning-design level; you should not silently omit an edge. A valid dependency order places each required provider before its consumer. It does not imply that only one valid order is mathematically possible.

```text
Required:    provider --> consumer
Supporting:  provider ...> consumer

Example:
10 --> 11 --> 12 --> 18
14 -----------------> 18
17 ..................> 18
```

This is a partial illustration, not the complete set of dependencies. In particular, 18 also depends directly on 10 and 11. The full map is given in Section 4.

### 2.3 Evidence and transition decisions

Reading provides exposure; independently explaining and doing a task provides evidence of learning. An artifact is an inspectable output such as a diagram, a command transcript, a calculation or a project report. The downstream module should reuse the relevant artifact, but check whether its assumptions, environment or results still apply. For example, a hardware inventory from 01 may need refreshing if your machine changes before 19.

Use the existing module acceptance criteria and mastery records rather than a new universal passing percentage. Record the actual status as not started, in progress, needs remediation, passed or deferred with owner. For each core skill, use the existing 0/1/2 scale: unable to explain or perform, guided performance, independent performance with explanation. Safety is separately mandatory; it cannot be averaged away.

## 3. Original hierarchy and recommended order

The following category index preserves the existing hierarchy. It is not a proposal to move folders.

| Category in original source order | Modules as placed in the tree |
|---|---|
| `C01-Computing and Digital Foundations/` | 00, 01, 02 |
| `C02-Computer Hardware and Processor Architecture/` | 03, 04, 05, 06, 07, 16 |
| `C03-Operating Systems, Runtimes and Virtualization/` | 08, 09, 10, 12, 15 |
| `C04-Networking, Security and Reliability/` | 13, 14 |
| `C05-Developer Tools and Programming Readiness/` | 11, 18 |
| `C06-System Performance Engineering and Integrated Assessment/` | 17, 19 |

Notice that the tree groups 16 under C02, 11 under C05, 15 under C03 and 17 before 19 under C06. The study path deliberately returns to earlier categories as new prerequisites become available. Keep every existing name, number and directory placement unchanged.

### 3.1 Study path at a glance

```text
00 --> 01 --> 02 --> 03 --> 04 --> 05 --> 06 --> 07
                                                |
  +---------------------------------------------+
  v
08 --> 09 --> 10 --> 11 --> 12 --> 13 --> 14 --> 15
                                                |
  +---------------------------------------------+
  v
16 --> 17 --> 18 --> 19 --> Stage 1 entry review
```

Read each line left to right, then continue at the start of the next line. The arrows here indicate **study sequence**, not individual prerequisite edges. In the following section, arrows and prerequisite lists instead represent actual learning dependencies. Stage 1 is reached only when the Stage 0 gate and applicable Stage 1 entry criteria are satisfied.

## 4. Complete module dependency register

This table is the primary reference for study-order decisions. Module numbers refer to **Stage 0**, except where explicitly labeled Stage 1. The intended outputs describe what the indexed modules are designed to teach and assess, not results already demonstrated by you. Safety applies to every hands-on module; an absence of a repeated safety entry in a row does not exempt that module.

| Step | Category / exact module | Prior knowledge (module numbers) | Intended outcome and project evidence |
|---:|---|---|---|
| 0 | C01 — `00-Stage-0-Overview/` | None | Readiness, study plan, safety, references and evidence tracker |
| 1 | C01 — `01-Computer-Systems-and-Digital-Literacy/` | 00 | Identify components, read specifications, map your computer |
| 2 | C01 — `02-Number-Systems-and-Digital-Data-Representation/` | 00 arithmetic, 01 | Decimal/binary/hex, integers, floating-point and encoding; decode a binary/hex data sheet |
| 3 | C02 — `03-Digital-Logic-and-Computer-Building-Blocks/` | 02 | Gates, truth tables, sequential logic and datapaths; simulate adder/register/mini-datapath |
| 4 | C02 — `04-CPU-Organization-and-Instruction-Execution/` | 01–03 | Instruction execution, CPU organization; trace a tiny instruction sequence |
| 5 | C02 — `05-Memory-Architecture-and-Hierarchy/` | 02, 04 | Memory hierarchy, cache and locality; map hierarchy and predict locality |
| 6 | C02 — `06-Storage-Devices-and-Data-Persistence/` | 01, 02, 05 | Storage properties, persistence and I/O; compare specifications and safe observations |
| 7 | C02 — `07-Motherboard-Buses-Devices-and-System-Boot/` | 01, 04–06 | Buses, device I/O and boot; draw I/O and boot sequence |
| 8 | C03 — `08-Operating-Systems-and-Process-Management/` | 04–07 | Processes, threads, scheduling and concurrency; inspect processes and resources |
| 9 | C03 — `09-Operating-System-Memory-Management/` | 05, 08 | Address spaces, paging, memory pressure; interpret memory metrics |
| 10 | C03 — `10-Filesystems-Files-and-Data-Formats/` | 02, 06, 08–09 | Paths, formats, permissions and persistence; organize and verify sample dataset |
| 11 | C05 — `11-Terminal-Shell-and-Linux-Fundamentals/` | 08, 10, overview safety | Shells, paths, streams, basic permissions, inspection; investigate sandbox files/logs/streams |
| 12 | C03 — `12-Programs-Languages-and-Runtime-Foundations/` | 04, 08–11 | Program execution, interpreter/compiler, runtime; trace a supplied program from file to process |
| 13 | C04 — `13-Computer-Networks-and-Internet-Fundamentals/` | 01, 08, 11 | IP, DNS, ports, HTTP/TLS and metrics; trace authorized localhost/public test request |
| 14 | C04 — `14-Computer-Security-Privacy-and-Reliability/` | 10, 11, 13 | Identity, permission, secrets, backups; safe workstation security and backup audit |
| 15 | C03 — `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | 08–09, 13–14 | Host/guest, isolation, quotas and compute options; compare local/VM/container/remote options |
| 16 | C02 — `16-GPU-and-AI-Accelerator-Architecture/` | 04–05, 12, 15 | Accelerator concepts and memory/capability constraints; audit GPU or compare supplied specs |
| 17 | C06 — `17-System-Performance-Measurement-and-Troubleshooting/` | 05–06, 08–11, 13, 16 | Resource metrics, baselines, bottlenecks and safe triage; diagnose supplied incident |
| 18 | C05 — `18-Developer-Workstation-and-Programming-Readiness/` | 10–12, 14; 17 useful | Trusted tooling, interpreter, environments, Git and reproducibility; verify clean Python workspace |
| 19 | C06 — `19-Integrated-Capstone-and-Programming-Readiness/` | 01–18 and relevant evidence | End-to-end system investigation, incident simulation/recovery, AI workstation capacity case study; final knowledge and practical assessments |

### 4.1 Complete prerequisite representation

The following compact map lists each required incoming module relationship. Ranges in the preceding table are inclusive. The special 00 relationship for module 11 means the overview safety prerequisite. The optional supporting edge 17 to 18 is not part of the required graph. Module 19 needs 01–18 and their relevant evidence; overview completion is also inherited through the earlier modules.

```text
Consumer : Required prior modules
00       : None
01       : 00
02       : 00, 01
03       : 02
04       : 01, 02, 03
05       : 02, 04
06       : 01, 02, 05
07       : 01, 04, 05, 06
08       : 04, 05, 06, 07
09       : 05, 08
10       : 02, 06, 08, 09
11       : 00, 08, 10
12       : 04, 08, 09, 10, 11
13       : 01, 08, 11
14       : 10, 11, 13
15       : 08, 09, 13, 14
16       : 04, 05, 12, 15
17       : 05, 06, 08, 09, 10, 11, 13, 16
18       : 10, 11, 12, 14
19       : 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18

Supporting relationship: 17 ...> 18
Cross-cutting rule: overview safety before every hands-on lab
```

To read `09 : 05, 08`, first learn the hardware memory model and the process model; then study operating-system memory management. Do not read the colon as a chronological list of every module you must study in the entire curriculum. The complete recommended sequence still includes all modules.

## 5. Why the sequence is designed this way

Use the following reasoning guide to connect each module's purpose to its prerequisites. The examples below clarify the relationships; the full labs, implementation details and assessment rubrics belong to the corresponding modules.

### 5.1 Module 00 — Orientation before implementation

Establish your safe environment, arithmetic baseline and study process. A learner who cannot locate a disposable file or identify a permission boundary is not ready to run unfamiliar commands. Retain the readiness packet and note any remediation needed.

### 5.2 Module 01 — Computer components and digital literacy

Learn what a computer contains and how hardware, software and data interact. A component map and a specification reading exercise give concrete objects to refer to in later hardware and OS lessons. Do not open a device or modify it to identify components.

### 5.3 Module 02 — Data representation after digital literacy

Information is represented by numerical patterns. Before interpreting binary or hexadecimal values, understand ordinary arithmetic and the difference between data and the physical device holding it. The representation exercises provide the vocabulary for gates, instruction encodings, memory sizes and data formats.

### 5.4 Module 03 — Logic after representation

Digital logic operates on represented values. Truth tables allow you to reason about outputs for possible inputs; combining simple logic can express arithmetic and state. A simulated adder or register is enough to explore the model. No electronics purchases or circuit construction are needed for the overview.

### 5.5 Module 04 — Processor execution after components, representation and logic

A CPU executes instructions using mechanisms that include registers and operations on data. Earlier concepts let you trace a small instruction sequence instead of treating the processor as a black box. The trace is a simplified model and does not represent every implementation detail of modern processors.

### 5.6 Module 05 — Memory hierarchy after representation and CPU execution

A processor needs instructions and data. Different levels of memory offer different capacity and access-time trade-offs; locality describes patterns of reuse or nearby access. Prior knowledge allows you to reason about why caches can help without prematurely implementing a cache.

### 5.7 Module 06 — Persistence after components, data sizes and memory

Persistent storage retains data across ordinary power cycles, unlike typical volatile RAM. Read and write behavior, capacity and latency become meaningful after you understand bytes and memory. Compare safe observations and specifications without formatting disks or running destructive tests.

### 5.8 Module 07 — Devices and boot after CPU, memory and storage

A computer’s components must communicate, and startup must initialize hardware and load software. The earlier modules provide the roles that appear in the boot and I/O diagrams. The goal is to explain the model, not modify firmware or boot settings.

### 5.9 Module 08 — Processes after hardware and boot

The operating system manages resources for running programs. A process can own resources such as address space and open files; threads are execution flows within a process. CPU, memory, devices and storage knowledge helps explain why scheduling, resource ownership and concurrency matter.

### 5.10 Module 09 — OS memory after memory hierarchy and processes

Hardware memory and process address spaces are related but different. An OS can use virtual memory to manage and protect mappings. Recognizing this abstraction helps you interpret memory metrics; a single number for used memory is not by itself a diagnosis of a memory leak.

### 5.11 Module 10 — Filesystems after storage, representation and OS mechanisms

Filesystems organize access to persistent data and metadata. Paths, access permissions, data encodings and integrity require an understanding of storage, operating-system abstractions and representation. Keep sample dataset evidence for later data and backend work.

### 5.12 Module 11 — Shell fundamentals after processes and filesystems

A shell provides a way to run programs, navigate paths and handle input and output. Earlier understanding of files and processes makes command behavior explainable. Basic safe observations were introduced in 00; this later module deepens them. Follow the safety contract even when a command looks familiar.

### 5.13 Module 12 — Runtime foundations after processor, OS, filesystem and shell

A source file is not itself a running process. Depending on the language implementation, code may be interpreted, compiled or use a combination of mechanisms. The execution trace connects stored files to the runtime and OS without requiring a full programming course here.

### 5.14 Module 13 — Networking after components, processes and shell

A network request can involve a client process, a server process, network interfaces, naming and protocols. Prior concepts make it possible to explain a simple request trace. DNS can resolve names to addresses; HTTP defines application-level exchanges. Use only authorized targets.

### 5.15 Module 14 — Security after filesystem, shell and network concepts

Security reasoning requires understanding which identity attempts which operation, on which resource, across which boundary. Authentication establishes an identity; authorization determines permitted actions. File permissions and network communication supply concrete examples. Basic safety remains required from 00; do not wait until 14 to apply it.

### 5.16 Module 15 — Virtualization after OS, memory, networking and security

Virtual machines and containers provide different forms of abstraction and isolation. A VM presents a virtualized machine environment; containers commonly isolate processes while sharing a kernel within their execution environment. Deployment details vary. Earlier OS and security knowledge lets you compare environments without assuming all forms offer identical isolation.

### 5.17 Module 16 — Accelerator architecture after CPU, memory, runtime and virtualization

GPU workloads involve computation and data movement. A CPU, accelerator, memory capacity and compatible software environment can all constrain what runs. The later module connects these concepts; it does not require CUDA programming or owning an accelerator. Supplied specifications can support a clearly labeled analysis.

### 5.18 Module 17 — Performance after the major resource and execution models

A bottleneck is a limiting resource or condition in a workload. CPU, memory, disk, network and accelerator measurements need context. Compare a baseline with observations, form hypotheses and verify a safe remediation. High utilization alone is not proof that a resource caused an incident.

### 5.19 Module 18 — Programming readiness after filesystem, shell, runtime and security

A repeatable workspace identifies the interpreter, relevant dependencies and configuration. Virtual environments can separate Python package installations, but do not provide a general security sandbox or automatically guarantee reproducibility. Performance knowledge from 17 is helpful when choosing tooling and diagnosing resource limits; its relationship to 18 is supportive, while 17 remains part of Stage 0.

### 5.20 Module 19 — Integration after all earlier technical modules

The capstone combines inventory, representation, execution, memory, file integrity, network, security, resource reasoning, incident recovery and programming environment evidence. Missing required evidence must be addressed in the owning module before claiming the integrated gate passed.

## 6. Prerequisite exceptions, scope boundaries and safe alternatives

A prerequisite relationship does not require every detail of the provider module for every exploratory activity. There is a difference between learning enough to understand an example and passing the entire module gate. Use the following rules to maintain that distinction.

| Situation | Appropriate action | What not to claim |
|---|---|---|
| You need to list files during module 01 | Use the safe introductory commands already practiced in 00. | That you completed module 11 early. |
| You need to explain an accelerator concept in 05 | Learn a brief hardware/memory contrast; return for depth in 16. | That accelerator engineering is mastered. |
| No GPU is available | Use supplied specifications or recorded metrics where the later exercise permits; label evidence accordingly. | Measured GPU performance on your machine. |
| A managed device restricts a practical activity | Stop, use approved material or request authorized access; defer live evidence until possible. | That a simulated activity proves independent live operation. |
| A command or tool differs from an example | Check its installed version and documentation; record the platform and outcome. | That identical names imply identical behavior across platforms. |
| An earlier concept seems familiar | Take the relevant independent check and remediate gaps; keep the prescribed module coverage. | That recognition is equivalent to mastery. |

There is no conflict between early safety and later formal security. Safety is an admission rule for work; the security module teaches the underlying mechanisms in greater depth. Likewise, hardware awareness in early modules is not a requirement to own specific hardware. The later module's acceptance criteria determine when alternative evidence is sufficient; do not invent permission to substitute simulation for a live gate that requires live evidence.

## 7. Guided practice — build your dependency diagram

This is a planning exercise. Use a sheet of paper or your authorized note-taking workspace. No program, shell script or diagramming software is required.

1. Write the 20 node identifiers from 00 through 19.
2. Draw the following starter chains. The arrow denotes a prerequisite, not merely the next numbered module.

```text
01 --> 02 --> 03 --> 04
04 --> 05 --> 09
06 --> 10 --> 11
08 --> 12
13 --> 14 --> 15
16 --> 17
18 --> 19
```

3. Expand the diagram using Section 4. Add all omitted required arrows, including 00 to 11 for overview safety. The compact register is acceptable as the complete representation if drawing every edge becomes unreadable.
4. Mark the 17-to-18 supporting relationship with a different line style or the word supporting. Include a legend explaining the difference.
5. Check that every required arrow points from an earlier module in the recommended order to a later one. Check specifically that none is reversed.
6. Annotate five arrows with the capability or artifact transferred. For example, `06 --> 10: persistence concepts support filesystem reasoning`.
7. Explain why command memorization alone cannot reliably diagnose network security, memory pressure or file permissions. A command exposes some observation; knowing the relevant protocol, memory model or authorization rule helps interpret it.

### 7.1 Worked dependency example

Suppose a learner can list a file but cannot explain why it is inaccessible to a different user. The visible command result is not sufficient to explain the access decision. Modules 10 and 11 supply file and command concepts; module 14 develops security reasoning. The learner should revisit the relevant owner and inspect authorized examples, not change permissions merely to make the error disappear.

Now suppose a learner studying 09 reports that memory use is high. Module 05 explains hardware memory and hierarchy; module 08 explains processes. Module 09 provides the OS memory abstractions required to interpret the observation. Module 17 later brings measurements, hypotheses and verification together. The immediate remediation is to clarify the missing memory/process concept, not begin performance stress testing.

### 7.2 Independent practice — without looking at the register first

For each scenario, identify the module to revisit, at least one relevant prerequisite, the missing capability and a safe piece of evidence that would demonstrate readiness. Then check your answer against Section 4.

| Scenario | Your answer |
|---|---|
| You cannot explain how a binary value becomes an input to a logic gate. | |
| You confuse an application's running process with its saved source file. | |
| You can navigate directories but cannot distinguish data content from file metadata. | |
| You can read a GPU capacity figure but cannot explain where model data might be stored. | |
| You observe a slow workload but have no baseline or explanation of its limiting resource. | |
| You have a working environment but cannot describe which interpreter runs the program. | |

**Answer guidance (after attempting):** The first points to 02 and 03; the second to 08 and 12, supported by file concepts in 10; the third to 10 and safe inspection from 11; the fourth to 05 and 16, with runtime and environment concepts from 12 and 15; the fifth to 17 and the applicable resource modules; the sixth to 12 and 18. More than one earlier module may help, but the explanation should identify the actual missing capability, not list every previous module.

## 8. Operating the map during study

### 8.1 Repeatable module-transition workflow

```text
Identify next module and required prerequisites
  |
  v
Check prior evidence and safety conditions
  |
  +-- Blocking gap? YES --> Revisit owner and retest
  |                         --> Return to prerequisite check
  |
  +-- Blocking gap? NO ---> Study current module
                              |
                              v
                            Verify its gate
                              |
                              +-- FAIL --> Remediate and retest gate
                              |
                              +-- PASS --> Record evidence and continue
```

The remediation arrow returns to the prerequisite check, not to automatic admission. If the current module's assessment fails, repeat its relevant learning and independent assessment before moving on. The diagram is a learning workflow, not an automated approval system.

For each module, use its README and listed assessments to identify required outcomes. Capture evidence only in authorized contexts. Write what you observed, what you expected, what assumption you used, and what you have not verified. Retain the artifact for future modules. If you discover a gap, document the smallest missing capability and its owner. Do not restart the whole curriculum for a narrow misconception, but do not skip a blocking prerequisite either.

### 8.2 Reusable transition record

Use this template in the existing progress tracker when it is available, or keep a private temporary note. It does not create a mandatory new curriculum file.

| Field | Example (illustrative, not your result) |
|---|---|
| Next module | 09 — OS memory management |
| Required prior knowledge | 05, 08 |
| Evidence references | Memory hierarchy diagram; process observation notes |
| Gap | Confusing process address space with physical RAM |
| Remediation owner | 08 for process abstraction; 05 for hardware hierarchy |
| Retest | Explain distinction with a fresh diagram and example |
| Evidence class | Diagram / conceptual exercise; actual metrics not yet collected |
| Decision | Needs remediation until required evidence is sufficient |
| Date and environment | Record actual values when assessed |

Keep all learner-result fields unfilled until you actually do the work. A hypothetical example is not a personal achievement.

## 9. Integrated capstone admission and completion

The Stage 0 capstone is module `19-Integrated-Capstone-and-Programming-Readiness/`. It is not the introductory overview assignment. It tests whether knowledge from earlier modules can be combined into coherent system investigations. Required prior modules are 01–18, with relevant evidence and the applicable module gates.

The indexed projects are:

- `01-end-to-end-computer-system-investigation.md`
- `02-workstation-incident-simulation-and-recovery.md`
- `03-ai-workstation-capacity-planning-case-study.md`

They are located in module 19's existing `Projects/` folder, alongside its `capstone-acceptance-rubric.md`. These are intended deliverables. Do not assume that the indexed filenames establish completed or tested implementations.

| Evidence area | Main upstream owners | Why it matters at integration |
|---|---|---|
| Hardware/OS inventory and system diagram | 01, 04–08, 16 | Connect physical resources to the system being investigated. |
| Representation and instruction trace | 02–04 | Explain how information is represented and processed. |
| Memory, files and runtime evidence | 05–06, 08–12 | Relate program execution, storage and resource behavior. |
| Network and trust-boundary trace | 13–15 | Explain authorized communication, permissions and isolation assumptions. |
| Resource and incident analysis | 16–17 and relevant earlier owners | Identify evidence-supported hypotheses, safe remediation and verification. |
| Reproducible Python workspace | 18 | Demonstrate a suitable environment rather than assume a successful setup. |

The final knowledge assessment, practical assessment and entry/remediation review are explicitly indexed as `11-stage-0-final-knowledge-assessment.md`, `12-stage-0-practical-assessment.md`, and `13-stage-1-entry-criteria-and-remediation-plan.md`. Use their own requirements and the capstone acceptance rubric when their instructional content is available. This guide does not invent a numerical pass threshold for those assessments.

**Examples of blockers:** an incomplete module 16 capability analysis (using approved supplied evidence if needed); missing module 14 security boundary evidence; an unverified module 18 environment; a missing required capstone project; or an unresolved final assessment or safety issue. Return to the responsible module, remediate and collect valid evidence. Do not declare a project shipped or production-ready merely because its folder exists or a simulation succeeded.

## 10. Stage 0 to Stage 1 — Linux handoff

The next stage of this discipline is `02-Linux_Fundamentals/`, called Stage 1. Stage 0 develops the conceptual model and introductory system skills; Stage 1 deepens operational Linux practice. Stage 1 here is not the same as module 01 or a stage in a separate discipline. Preserve this distinction when referencing other roadmaps.

| Exact Stage 1 module | Intended progression |
|---|---|
| `00-Stage-1-Overview/` | Transition, role-wise readiness, command register, safe execution and mastery gates |
| `01-Linux-Fundamentals-and-Command-Line/` | Linux distribution/shell identity, navigation, streams, Bash, error handling and reproducible job runners |
| `02-Linux-Filesystem-and-System-Administration/` | Users, permissions, storage, packages, systemd, logging, backups and recovery |
| `03-Linux-Text-and-Data-Processing/` | Text/structured data, regex, pipelines, integrity, safe ETL and inference-log analysis |
| `04-Linux-Networking-and-Remote-Server-Management/` | Connectivity, DNS, SSH, transfer, authorized networking and remote service health |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | CPU, memory, disk, networking, accelerators, baselines and incident response |
| `06-Integrated-Capstone-and-Linux-Readiness/` | End-to-end data/AI workload operations, multi-host recovery simulation, practical exams and transition |

### 10.1 What to carry forward

Retain a sanitized system inventory, hardware and memory diagrams, representation exercises, authorized shell transcripts, file/permission observations, network and security diagrams, performance and incident reasoning, the verified programming environment, and final assessment evidence. The Linux overview will determine role-specific readiness and safe execution requirements. Revalidate platform-sensitive observations rather than assuming a command or metric transfers unchanged from Windows or macOS.

### 10.2 What to defer

Full Bash scripting, system administration, package/service management, advanced Linux troubleshooting, remote server operations and multi-host recovery belong to Stage 1. You do not need to perform unauthorized administration, install a new OS or configure remote infrastructure merely to finish this overview file. The next immediate module after completing the **entire overview** is `01-Computer-Systems-and-Digital-Literacy/`, not the Linux stage.

## 11. Common mistakes and engineering relevance

| Mistake | Correction |
|---|---|
| Following folder classification as the study order | Use the prescribed numerical sequence; keep category membership unchanged. |
| Treating all arrows as an identical type | Distinguish direct prerequisites, indirect dependencies, supporting relationships and sequence arrows. |
| Memorizing the module list without explaining relationships | Annotate arrows with the actual knowledge or evidence that transfers. |
| Skipping earlier topics because a later title seems familiar | Use independent checks and complete the required curriculum gates. |
| Treating helpful knowledge as an absolute barrier to exploration | Label supporting depth and revisit it at the correct owner; do not waive required gates. |
| Treating an earlier successful lab as proof of a later capability | Confirm that the downstream task actually exercises that capability and revalidate stale evidence. |
| Confusing a simulated observation with a live measurement | Label evidence honestly and follow the destination assessment rules. |
| Moving folders to match the sequence | A learning plan changes your activity order, not the original project tree. |

In engineering work, dependency reasoning appears in build systems, data pipelines, infrastructure deployments and ML workflows. For example, a model evaluation may depend on a prepared dataset, a compatible runtime and an identified model version. If the dataset preparation has failed, simply starting evaluation may lead to invalid results. This analogy explains why evidence-backed prerequisites matter; the tools and architecture of such systems are studied later, not implemented here.

## 12. Knowledge assessment and mastery verification

Answer without consulting the register first. Then verify your responses using Sections 2–10.

1. What is the difference between a category and a study sequence?
2. What does an arrow `05 --> 09` mean? What would the reverse arrow imply?
3. Why are 02 and 03 studied before 04?
4. Why does 11 come before 12 even though it is located in a different category?
5. Why does 16 remain in C02 but appear after 15 in the sequence?
6. Is 17 a hard prerequisite of 18? Is 17 still part of the required Stage 0 sequence and capstone prerequisites?
7. Why must safety be applied before module 14?
8. Why is memorizing commands insufficient for diagnosing a permission error, network security issue or memory pressure?
9. What evidence could block admission to, or completion of, module 19?
10. What is the difference between passing this file, passing the overview and completing Stage 0?
11. What is the next module after the overview? What is the next stage after Stage 0?

### 12.1 Answer guidance

1. Categories group technical subjects; sequence arranges learning around prerequisites. The original hierarchy is preserved.
2. Memory hierarchy knowledge supports OS memory management. Reversing it would incorrectly make 09 the prerequisite for 05.
3. Representation and logic provide the conceptual building blocks for instruction and data operations.
4. Shell, file and process reasoning supports tracing a program to its execution environment. Category placement does not define the learning sequence.
5. Accelerators belong to hardware, but runtime and virtualization concepts help explain the environment in which they operate.
6. No: 17 is useful for 18, not a direct hard prerequisite in the map. Yes: it remains in the recommended path and 19 requires 01–18.
7. Safety is a condition for practical activity, not something postponed until the dedicated security lesson.
8. Observations need interpretation using the resource, protocol or authorization model; command output alone is insufficient to establish causes.
9. Required upstream competencies or artifacts may be missing, safety issues unresolved, capstone evidence incomplete, or final knowledge/practical requirements not met.
10. This file verifies dependency reasoning; the overview also requires its other artifacts and gates; Stage 0 includes modules 01–19 and integrated assessments.
11. `01-Computer-Systems-and-Digital-Literacy/`; later, `02-Linux_Fundamentals/` after Stage 0 completion and applicable entry checks.

### 12.2 Independent dependency-pair assessment

Write the provider and consumer in the correct order and explain the relationship. These six pairs are suggested practice instances of the roadmap's requirement to correctly order at least five selected pairs. Choose at least five; use a fresh selection if retesting.

| Unordered pair | What to explain |
|---|---|
| 03 / 02 | Representation and logic |
| 05 / 04 | CPU execution and memory |
| 09 / 08 | Processes and OS memory |
| 11 / 10 | Filesystems and shell |
| 15 / 14 | Security and virtualization |
| 17 / 16 | Accelerator understanding and performance diagnosis |

Answer key: 02→03, 04→05, 08→09, 10→11, 14→15, 16→17. A correct order without the associated explanation is not sufficient evidence of independent reasoning. The six pairs are practice choices, not an additional numerical mastery standard.

### 12.3 Completion checklist

| Required outcome | Evidence to record | Status |
|---|---|---|
| Identify the next module | Exact name and category | Not assessed |
| Correctly order at least five selected dependency pairs | Independent answers and reasoning | Not assessed |
| Identify capstone blockers | Example missing prerequisite/evidence and remediation route | Not assessed |
| Explain Stage 0 to Stage 1 transition | Distinction between overview, Stage 0 and Linux entry gates | Not assessed |
| Supporting practice evidence | Diagram/register with appropriate labels and scenario responses | Not assessed |
| Preserve structure and evidence quality | Original paths unchanged; distinguish intended, simulated and observed outcomes | Not assessed |

The first four rows are the roadmap’s explicit completion outcomes; the final two support practice and evidence quality. If blocked, reread the relevant section, redraw the affected dependency and explain it in a new scenario. Retest independently rather than copying the answer key. Use the existing tracker and mastery scale. The file is complete when the roadmap's stated completion outcomes are demonstrated and the relevant evidence is recorded. No learner assessment is marked as passed in advance.

## 13. Next learning action

Continue to `core-prerequisite-vs-deferred-depth-mastery-matrix.md` in Session D after completing this file. That matrix defines the depth of learning needed now versus what belongs to later owner modules. The dependency register answers **when and in what relationship** to study; the mastery matrix answers **how deeply** to study at each gate.

The remaining overview files and overview exit requirements still apply. Only after all overview requirements are met should you enter `01-Computer-Systems-and-Digital-Literacy/`. Do not modify the existing curriculum tree to follow the study sequence.
