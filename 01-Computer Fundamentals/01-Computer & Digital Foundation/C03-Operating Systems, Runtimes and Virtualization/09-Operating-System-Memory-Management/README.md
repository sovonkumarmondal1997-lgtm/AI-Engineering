# Module 09 — Operating System Memory Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**File:** `README.md` (module root)  
**Purpose:** Entry, navigation, readiness, safety and completion contract.

## 1. Welcome and purpose

RAM is limited, yet many applications may need memory at the same time. An operating system (OS) coordinates their use of memory, establishes rules for access and sharing, and manages physical resources as workloads change. The processor's memory management unit (MMU) cooperates with OS-managed mappings to translate addresses and enforce access permissions.

This module connects the physical memory hierarchy studied in Module 05 to the processes and threads studied in Module 08. You will learn to reason about a program's memory from its virtual address space to the physical pages that back it, and to interpret memory usage, pressure and failures without confusing them.

For example, an AI service may map a large model file without immediately loading the whole file into RAM. Several workers may share some physical pages. A memory monitor may count those shared pages in more than one process. Before deciding that more memory is needed, an engineer must understand the metric, workload, measurement scope and resource limits. The lessons develop the foundations for that reasoning.

This is an introductory systems module, not a kernel-development, production tuning or GPU programming course. Hardware registers, SRAM, DRAM, CPU data caches, memory channels, NUMA and ECC remain the responsibility of Module 05. Here, an OS page cache holds file data, while a translation lookaside buffer (TLB) caches address translations. Do not conflate these mechanisms.

### 1.1 Learning outcomes

By the end, you should independently be able to:

- Distinguish physical and virtual addresses, calculate theoretical address-space capacities, and translate permitted addresses in a stated educational paging model.
- Draw process address spaces and protection boundaries; explain pages, frames, page tables, MMUs, TLBs, demand paging, and recoverable versus invalid accesses.
- Identify code, data, stack, heap and mapped regions; distinguish object lifetime, allocator ownership and physical residency.
- Explain shared libraries, intentional shared mappings and private copy-on-write (COW); calculate unique resident memory, resident set size (RSS), proportional set size (PSS) and unique set size (USS) in a specified model.
- Distinguish swap capacity, occupancy and activity; interpret memory availability, pressure, page cache, virtual size, commitment and residency using platform-specific definitions.
- Perform safe read-only observations or equivalent supplied-case analysis; compare consistent measurement intervals and identities.
- Diagnose supplied memory-allocation failures and out-of-memory (OOM) incidents, separate observations from hypotheses, propose cause-specific bounded mitigation and identify evidence needed to verify it.

### 1.2 Conceptual map

The following is an orientation diagram of an ordinary user-mode memory access on an MMU-equipped system. It is not a literal processor implementation.

```text
 Application / process
        |
        | virtual address + requested access
        v
 CPU + MMU (translation and permission enforcement)
        ^                 |
        |                 +-- permitted resident translation
        |                 |       |
        |                 |       v
        |                 |   Physical memory subsystem
        |                 |   (including CPU caches and RAM)
        |                 |
        |                 +-- fault --> OS kernel
        |                                |
        |                                +-- legal and resolvable:
        |                                |   update mappings; retry
        |                                |
        |                                +-- invalid or unresolved:
        |                                    report failure as applicable
        |
        +--- OS-managed mappings / translation metadata

 OS also manages residency, sharing, reclamation and backing storage.
 A translated physical address need not always designate installed RAM.
```

## 2. Prerequisites and readiness

Complete the preceding modules' mastery gates before starting. Receiving a roadmap or reading a lesson is not evidence that you have mastered it.

| Prior module (original path basename) | Required recall / observable evidence |
|---|---|
| `00-Stage-0-Overview/` | Safe lab, source evaluation, 0–2 mastery scale, evidence labels and stop rules |
| `01-Computer-Systems-and-Digital-Literacy/` | Identify CPU, RAM, storage, OS and application; record OS and capacity without sensitive identifiers |
| `02-Number-Systems-and-Digital-Data-Representation/` | Powers of 2, division with remainder, binary/hex conversion, bytes/KiB/MiB/GiB, unsigned ranges |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Registers, state, control and logic; explain why permission checks can block an operation |
| `04-CPU-Organization-and-Instruction-Execution/` | CPU load/store, address operands, instruction execution and privilege awareness |
| `05-Memory-Architecture-and-Hierarchy/` | RAM versus cache/storage, addressability, latency, locality, memory hierarchy |
| `06-Storage-Devices-and-Data-Persistence/` | Persistent data, read/write costs, buffers, capacity and durability |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Kernel boot handoff, device controllers, MMIO and DMA awareness; do not confuse MMIO and virtual address translation |
| `08-Operating-Systems-and-Process-Management/` | Process identity, address spaces, threads, system calls, fork/exec, IPC, synchronization and resource observations |

No programming, administrator privileges, advanced Linux administration, GPU hardware, CUDA or knowledge of Module 16 is required. Recall the distinction between host RAM and device memory only at the introductory level. Use paper or an ordinary document, a calculator, and optionally a built-in memory monitor. The supplied-case route requires no installation or paid compute.

### 2.1 Entry diagnostic

Attempt these questions closed notes. A calculator is permitted. Record the answers before checking the key.

1. Convert 4 KiB into bytes.
2. Convert hexadecimal `0x2A` to decimal.
3. How many byte addresses exist in a 12-bit byte-addressed model?
4. Divide 12345 by 4096; give the quotient and remainder.
5. Distinguish a CPU data cache, RAM and an SSD.
6. Why is a process different from its executable file?
7. Can two threads share process resources?
8. What does a PID identify, and why does reuse matter?
9. Why are hardware operations privileged?
10. Distinguish a normal file read from accessing an arbitrary physical address.
11. Calculate 25% of 8 GiB.
12. Why is a single snapshot insufficient to establish a trend?
13. What must you do if a read-only utility asks for elevation?
14. Why is deliberately filling RAM prohibited?

### 2.2 Answer key and admission gate

Open the key only after making an independent attempt.

<details>
<summary>Entry diagnostic answers</summary>

1. 4096 bytes.
2. 42 decimal.
3. 4096 addresses (`2^12`).
4. Quotient 3, remainder 57: `3 × 4096 + 57 = 12345`.
5. A CPU data cache holds copies of data for low-latency processor access; RAM holds working data; an SSD provides persistent storage.
6. A process is a live execution instance with resources; an executable is stored instructions and associated data.
7. Yes, normally threads share a process address space and other resources but have separate execution state.
8. A process identifier is scoped to the OS context and can be reused; compare process identity rather than assuming an unchanged PID means the same process.
9. Privilege controls protect resources and enforce access boundaries.
10. A normal file read is an OS-mediated operation on an authorized file; arbitrary physical memory access is restricted.
11. 2 GiB.
12. A trend requires comparable samples over time and workload context.
13. Cancel and use the supplied-case route.
14. Deliberate exhaustion risks paging, application failure, system instability and loss of work.

</details>

**Admission:** At least 12 of 14 answers correct, including every one of questions 1, 3, 4, 8, 13 and 14. Previous mastery gates must also be complete. If not, revisit the relevant prerequisite, correct the mistake, and attempt a fresh question independently before continuing.

## 3. Exact module project tree

There are 21 Markdown files: 11 numbered lessons, three lab files, three project files and four root support files. The names below are the intended paths; a listed path does not establish that the corresponding document has already been delivered.

```text
09-Operating-System-Memory-Management/
├── 01-physical-versus-virtual-addresses.md
├── 02-process-address-spaces-and-isolation.md
├── 03-pages-page-tables-mmu-and-tlb.md
├── 04-page-faults-demand-paging-and-memory-mapping.md
├── 05-stack-heap-code-and-data-segments-conceptual.md
├── 06-allocation-deallocation-and-object-lifetime-intuition.md
├── 07-shared-libraries-and-shared-memory-mappings.md
├── 08-swap-pagefile-and-memory-pressure.md
├── 09-resident-memory-virtual-memory-and-page-cache.md
├── 10-copy-on-write-and-memory-sharing-awareness.md
├── 11-out-of-memory-failures-and-safe-diagnosis.md
├── Labs/
│   ├── 01-interpret-memory-metrics-and-memory-pressure-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-interpret-memory-metrics-and-memory-pressure.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

## 4. Study sequence and navigation

Read this README at entry and again before assessment. Use [learning-notes.md](learning-notes.md) from the beginning, and use [practice-questions.md](practice-questions.md) for formative practice throughout, not just at the end.

The following sequence is the learning order, not an alphabetical file listing.

| Block | Study order | Focused hours | Exit evidence |
|---|---|---:|---|
| Preparation | README, diagnostic, safety | 1–2 | Readiness and route selection |
| Addressing | Lessons 01–03 | 5–8 | Translation calculations and permission matrix |
| Residency and allocation | Lessons 04–07 | 6–9 | Fault flow, region map, ownership and sharing ledger |
| Pressure and metrics | Lessons 08–09 | 4–6 | Pressure timeline, metric dictionary and accounting |
| Sharing and diagnosis | Lessons 10–11; revisit 07–09 | 4–6 | COW ledger and incident report |
| Guided lab | Labs README, G | 2–4 | Guided worksheet and safe monitoring or supplied-case interpretation |
| Independent lab | I | 2–3 | Independent worksheet without copying G |
| Assessed project | Projects README, rubric, P | 4–6 | Project report and review |
| Mastery | Ongoing notes/practice; fresh review last | 3–5 | Independent knowledge and practical gates |

**Total planning estimate: 31–49 focused hours.** This is an estimate, not a deadline or a substitute for mastery.

### 4.1 Theory files in order

| Lesson | Focus | Required evidence summary |
|---|---|---|
| [01-physical-versus-virtual-addresses.md](01-physical-versus-virtual-addresses.md) | Addresses and capacity | Distinguish virtual and physical labels; calculate capacity and range. |
| [02-process-address-spaces-and-isolation.md](02-process-address-spaces-and-isolation.md) | Isolation | Draw process mappings and verify R/W/X permissions. |
| [03-pages-page-tables-mmu-and-tlb.md](03-pages-page-tables-mmu-and-tlb.md) | Paging and translation | Calculate VPN, offset and physical address; distinguish TLB hits, misses and faults. |
| [04-page-faults-demand-paging-and-memory-mapping.md](04-page-faults-demand-paging-and-memory-mapping.md) | Faults and mappings | Explain legal demand paging versus invalid access; classify mappings and residency. |
| [05-stack-heap-code-and-data-segments-conceptual.md](05-stack-heap-code-and-data-segments-conceptual.md) | Process regions | Identify code, data, heap, stacks and mapped regions; compute interval sizes. |
| [06-allocation-deallocation-and-object-lifetime-intuition.md](06-allocation-deallocation-and-object-lifetime-intuition.md) | Allocation and lifetime | Trace ownership and release without equating deallocation with falling RSS. |
| [07-shared-libraries-and-shared-memory-mappings.md](07-shared-libraries-and-shared-memory-mappings.md) | Sharing | Explain libraries and shared mappings; calculate shared and private page use. |
| [08-swap-pagefile-and-memory-pressure.md](08-swap-pagefile-and-memory-pressure.md) | Pressure | Interpret swap capacity versus activity, reclamation and pressure. |
| [09-resident-memory-virtual-memory-and-page-cache.md](09-resident-memory-virtual-memory-and-page-cache.md) | Memory metrics | Compare residency, virtual size, commitment, shared accounting and page cache. |
| [10-copy-on-write-and-memory-sharing-awareness.md](10-copy-on-write-and-memory-sharing-awareness.md) | Copy-on-write | Trace private writes and count unique frames; revisit lessons 07 and 09. |
| [11-out-of-memory-failures-and-safe-diagnosis.md](11-out-of-memory-failures-and-safe-diagnosis.md) | OOM diagnosis | Classify failures, assess scope and evidence, propose safe mitigation. |

Each lesson contains its own mastery gate. The table is a navigation summary, not a replacement for those gates. Do not advance until the current core competency is independently demonstrated.

### 4.2 Labs, project and final assessment

1. Read [Labs/README.md](Labs/README.md) after completing theory.
2. Complete G: [Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md](Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md).
3. Complete I: [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) using fresh inputs without copying the guided answer key.
4. Read [Projects/README.md](Projects/README.md), then [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) before attempting the project.
5. Complete P: [Projects/01-interpret-memory-metrics-and-memory-pressure.md](Projects/01-interpret-memory-metrics-and-memory-pressure.md). Independently verify your calculations and report.
6. Finish the notes and formative questions; attempt K (fresh practical) and the knowledge assessment in [module-review-and-mastery-check.md](module-review-and-mastery-check.md).

G, I, P and K are distinct evidence artifacts: guided, independent, project and fresh mastery tasks. A supplied case is not a live observation. Keep them distinct even when optional live observations use the same authorized session.

### 4.3 Learning method and depth

| Code | Meaning | Required action |
|---|---|---|
| M | Mastery | Explain and demonstrate independently. |
| A | Awareness | Explain the purpose and boundary without implementing it. |
| D | Deferred | Recognize the topic and return in its dedicated downstream module. |

All numerical exercises are mastery-level unless explicitly specified otherwise.

For each lesson: recall prerequisites, explain the idea in your own words, redraw a diagram, work an example manually with intermediate steps, check independently, attempt a fresh exercise, log mistakes and retest closed notes. Revisit after one day and one week. Follow the lesson's stated scope rather than jumping into kernel internals.

## 5. Shared notation and educational model E

All model calculations use binary units unless explicitly specified: `B` = byte; `1 KiB = 1024 B`; `1 MiB = 1024 KiB`; `1 GiB = 1024 MiB`. Decimal `GB = 10^9 B`. `0x` denotes hexadecimal.

| Model property | Value |
|---|---|
| Addressability | One byte per address |
| Virtual addresses | 16 bits, 0x0000–0xFFFF |
| Physical addresses | 15 bits, 0x0000–0x7FFF |
| Modeled physical RAM | 32 KiB |
| Page/frame size | 256 B (2^8) |
| Virtual pages | 256, numbered 0–255 |
| Physical frames | 128, numbered 0–127 |

Model E is deliberately small and not a specification for x86, Arm or RISC-V. It uses a single-level abstract table, one-byte user-mode accesses, no aliases within a process, no huge pages, no kernel mappings, no ASLR and no dirty/accessed-bit accounting unless stated. Entries represent logical permission and residency; real nonresident mappings may require additional OS metadata.

- `V` = virtual address; `P` = page size in bytes; `VPN` = virtual page number; `PFN` = physical frame number; `PA` = physical address.
- `VPN = floor(V / P)`; `offset = V mod P` (remainder); `PA = PFN × P + offset` for permitted resident mappings.
- Offset bits = `log2(P)` for a power-of-two page size. Check `0 ≤ offset < P`, reconstruct `V = VPN × P + offset`, and check that PA fits its range.
- `R`, `W`, `X` mean read, write and execute; `—` means no access. Unspecified VPNs are unmapped. Do not produce a PA for a denied, unmapped or nonresident access at that step. A legal nonresident access may be resolved and retried.
- TLB fixtures state their initial entries. Key entries by process identity and VPN; populate on a permitted resident lookup after a miss. Check permissions on hits too. Invalidate affected cached entries when mappings change before reuse. No timing or replacement assumptions unless stated.

For orientation, a 16-bit byte-addressed space has `2^16 = 65,536 B = 64 KiB` of theoretical address coverage. This is not a claim that 64 KiB of RAM has been allocated. Detailed translations belong in lessons 01–03.

## 6. Safety and evidence contract

**Default route: supplied data and paper calculations.** All prescribed sample exercises remain required. Live monitoring is optional, carries no extra credit, and may be skipped entirely. Do not create memory pressure to observe it.

### 6.1 Before any optional live observation

- Use only an authorized workstation, built-in read-only monitoring views and ordinary user permissions. Follow local organizational policy. Cancel any elevation prompt.
- If available, use Windows Task Manager (Memory), macOS Activity Monitor (Memory), or a supported Linux system monitor/ordinary shell following the lab's exact procedures. Resource Monitor is an optional alternative, not a second concurrently launched monitor. If a tool or field is unavailable, mark it UNKNOWN and use supplied cases. No installation or shell proficiency is required.
- Do not launch even a blank owned editor if usable headroom is uncertain, available memory is below 512 MiB, the system is under pressure, or policy forbids it. This is a conservative lab stop threshold, not an OS health standard. On Windows also avoid near-commit-limit conditions; on macOS require green pressure and adequate headroom or use the sample route.
- Limit the activity to one existing built-in monitor or ordinary shell and at most one disposable blank learner-owned application. No deliberate workload, new threads, workload batches or extra processes beyond these.
- Collect five samples at ten-second intervals per series, at most 60 seconds per series, at most two series per session and at most 15 minutes in total. Stop earlier if needed. Use the specified lab procedure for exact fields.
- Test payload allocation = 0 B, intentional swap activity = 0, test-file size = 0. Built-in monitor and ordinary application overhead is not covered by these numbers and has no enforceable byte or CPU ceiling. Use the sample route if these operational bounds are insufficient.

### 6.2 Prohibited activities and stop conditions

No root/admin operations, memory dumps, page-table or pagemap access, arbitrary physical or restricted mapping access, deliberate large allocations, persistent memory leaks, OOM reproduction, memory stress testing, swap/pagefile changes, cache dropping, overcommit tuning, page-size changes, disabling security, driver/kernel changes, test-file writes, network transfers or termination of other processes.

Abort immediately if responsiveness degrades, a pressure warning appears, resources unexpectedly fall, a utility asks for privilege or you are uncertain about safety. Close only your disposable blank application normally, with no important unsaved work; never stop critical services or someone else's application. Do not retry unsafe operations. If instability persists, seek local IT support. Switch to the supplied-case route.

### 6.3 Evidence labels and privacy

| Label | What it represents |
|---|---|
| THEORY | Explanation of a mechanism. |
| MODEL | Explicit assumptions for a simplified architecture. |
| CALC | Your calculation with intermediate steps. |
| SAMPLE | Supplied fictional educational observations. |
| LIVE | An observation actually made by you. |
| UNKNOWN | Unavailable or unverified information. |

Record OS/version and tool, scope (host, VM, container or process), timestamp or relative time, interval, units, workload and limitations. Use anonymized aliases such as A and B. Never collect actual memory addresses, memory contents, command-line arguments, private paths, usernames, credentials, environment variables, PID dumps or unrelated screenshots. The fictional addresses in E are not actual addresses.

Do not invent measurements or label answer keys as LIVE. Do not compare intervals across different identities or incompatible metric definitions, or derive rates from invalid intervals. In a diagnosis, distinguish observation, hypothesis, supporting or missing evidence, conclusion and proposed validation. No root-cause claim solely from a high memory percentage.

## 7. Mastery and completion

Use the 0–2 mastery scale inherited from Module 00.

| Score | Meaning |
|---|---|
| 0 | Unable to demonstrate or incorrect. |
| 1 | Partial or requires guidance. |
| 2 | Independently correct and reproducible. |

Do not average away core errors. Complete the following checklist based on your actual evidence.

- [ ] Entry diagnostic: ≥12/14, all six required core items correct, prior readiness verified.
- [ ] All eleven theory lesson gates independently at level 2.
- [ ] Formative assessment: ≥27/33, all core errors corrected and independently retested.
- [ ] G and I reports complete and distinct; valid outputs and rejected comparisons correct.
- [ ] P project: AC01–AC12 each at level 2, with safety and evidence vetoes clear.
- [ ] Summative knowledge: ≥16/20, every starred item correct.
- [ ] Fresh practical K1–K8 each at level 2, both vetoes clear.
- [ ] Eleven independently written notes, G/I/P/K reflections, remediation and Module 10 handoff evidence complete.

The **safety veto** applies to unauthorized or privileged inspection/modification, deliberate pressure, arbitrary memory access, prohibited process termination or sensitive-data collection. Stop, address the safety or privacy problem, seek appropriate local support if needed, and repeat using paper cases. The **evidence veto** applies to invented observations, mislabelled fixtures, omitted known limitations or unsupported root-cause conclusions. Correct and re-evaluate. Neither can be overridden by a high score.

For a score of 0 or 1, revisit the relevant file, redo a fresh example without its key, record the correction, and retest the failed competency. Repeat cross-topic assessment if needed. Do not advance merely because a numerical average passes.

### 7.1 Navigation self-check (not an additional graded theory test)

Before starting, answer in your own words:

1. Which prerequisite skills must be demonstrated before lesson 01?
2. Which file do you open after this README to begin keeping study records?
3. What should you do if the live monitor does not expose a required metric?
4. Which rubric must be read before the assessed project?
5. What evidence is needed before proceeding to Module 10?

Check: entry and prior mastery gates; learning-notes.md (then lesson 01); mark UNKNOWN and use the supplied case; Projects/project-acceptance-criteria.md; all completion items and both vetoes clear.

## 8. Downstream engineering relevance and handoff

| Domain | What this module prepares you to reason about |
|---|---|
| Software engineering / Python & DSA | Object lifetime, ownership, allocation and retention. |
| Data engineering | Dataset mappings, page cache, batch memory budgets and later spill-to-storage decisions. |
| Backend / distributed systems | Worker isolation, shared/private residency and concurrency-related memory demand. |
| DevOps / SRE / platform engineering | Correct metric scope, workload limits, OOM evidence, capacity and safe observability. |
| ML / deep learning | Host-side dataset loading and preprocessing, worker memory and separation of host and device resources. |
| MLOps / ML platforms | Model serving replicas, worker accounting and resource-aware failure diagnosis. |
| Generative AI / LLM engineering | Host memory requirements of loading models and processing requests; detailed device allocation and KV caches later. |
| Agentic AI | Concurrent workflow memory, retained state and bounded resource use. |
| AI infrastructure | Memory capacity planning, scoped resource failures and later optimization. |
| Full-stack AI and solution architecture | Resource assumptions, isolation, reliable services and evidence-led cost/capacity decisions. |

The immediate next module is `10-Filesystems-Files-and-Data-Formats/`. Carry forward your page-cache diagram, file-backed mapping explanation and distinction between sharing/visibility and persistence. Preserve your E traces, process maps, ownership and sharing ledgers, platform metric dictionary and G/I/P/K diagnostic evidence.

Later modules teach terminal use (11), runtimes and executable/library internals (12), networking (13), security/privacy (14), virtualization and container limits (15), GPU and accelerator architecture (16), system performance (17), workstation readiness (18), and integrated assessment (19). Detailed Linux administration is taught later in `02-Linux_Fundamentals/`. These are downstream uses, not additional prerequisites.

## 9. Reference and next step

Use the module roadmap's §11 authoritative reference register (R01–R23) for targeted technical reading and source IDs in learning notes. The roadmap and preceding Modules 00–08 define the curriculum scope and learning requirements. Verify platform-specific tool labels against documentation for the actual version used; a missing field is not a failure of the learner.

**Next study-support file:** [learning-notes.md](learning-notes.md). Set up your personal reasoning and progress log, then begin [01-physical-versus-virtual-addresses.md](01-physical-versus-virtual-addresses.md) once the entry gate is satisfied.

Do not advance to a new module until all mastery and evidence requirements are met.
