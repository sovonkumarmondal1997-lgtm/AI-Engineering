# 07 — Motherboard, Buses, Devices and System Boot

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `README.md` (root navigation and learning contract)  
**Version:** 1.0

## 1. Start here

This module connects the knowledge of digital logic, processors, memory and storage acquired in modules 00–06. A complete computer must not only compute; it must connect components, move data, communicate with devices, initialize itself, establish a platform trust boundary and operate within power and temperature constraints.

The central engineering question is: **how does a request move through hardware and software, from a running program or a power-on event to a usable result?**

This README is the entry point, not a substitute for the twelve lessons. Read it now and before starting each study block. Use the links below to locate the exact instructional file, its prerequisite and its checkpoint. Keep the module roadmap supplied with this curriculum available as the design and source reference. The paths in the navigation are the prescribed original paths; during staged file development, a link may refer to a file not yet delivered. Do not treat the existence of a filename or this README as completion of a lesson.

### What to do first

1. Read the mandatory safety policy in section 4 before any practical activity.
2. Independently answer the prerequisite checks in section 3. Remediate any gap in modules 00–06; do not presume that having the files means you have mastered them.
3. Open [learning-notes.md](learning-notes.md), prepare the learning record, and start lesson 01 when the entry gate is clear.
4. Follow the numerical lesson order. Attempt each topic exercise and its formative questions before reading solutions.
5. Complete the guided and independent laboratories, then the assessed project and fresh module assessment. Do not move ahead with unresolved required competencies.

Paper, pencil and a basic calculator (optional) are sufficient for every required assessment. Markdown text diagrams can replace hand drawings. No new software, hardware purchase, administrator privileges, firmware access or programming is required.

## 2. Learning outcomes and scope

At the end, you should be able to demonstrate these outcomes independently, with reasoning and evidence:

| ID | Outcome | Evidence of understanding |
|---|---|---|
| O1 | Explain CPU, RAM, PCIe, chipset/SoC and peripheral connectivity. | Labeled topology with shared links, separate power paths and explicit unknowns. |
| O2 | Distinguish address, data and control information. | Read/write trace and comparison with packet-based serial links. |
| O3 | Calculate PCIe Gen 1–5 one-way encoding-adjusted ceilings; recognize the changed Gen 6/7 model. | Link budget showing generation, negotiated width, encoding, direction and units; no application-throughput guarantee. |
| O4 | Distinguish USB connector, protocol, negotiated data rate, power contract, controller and driver. | Capability and limitation comparison. |
| O5 | Explain memory-mapped I/O (MMIO), polling, interrupt requests (IRQ) and direct memory access (DMA). | Paper transaction trace, data/control/notification paths, address-domain and CPU-offload reasoning. |
| O6 | Distinguish discovery, enumeration, driver binding, initialization and usable interface. | Lifecycle diagram and bounded interpretation of inventory evidence. |
| O7 | Explain firmware-to-services startup, including UEFI, legacy BIOS and platform variants. | Successful and failed boot paths, with boot manager, loader and kernel clearly separated. |
| O8 | Distinguish Secure Boot authorization, measured boot, Trusted Platform Module (TPM) functionality and encryption. | Trust diagram and unsupported-inference analysis. |
| O9 | Calculate direct-current power, energy and simple PSU efficiency; distinguish cooling, throttling and power-state families. | Power worksheet and thermal/state explanation under stated assumptions. |
| O10 | Integrate all concepts in guided, independent and assessed activities. | Separate traceable evidence sets, corrections and fresh mastery demonstration. |

### Depth contract

- **M — Master now:** explain, calculate, draw, trace or verify independently. All safety rules are M.
- **I — Introductory awareness:** explain why the mechanism exists and identify its limitations; no implementation required.
- **D — Deferred:** recognize the topic and return to it in the dedicated later module.

This is foundational computer hardware and architecture education. It is not motherboard circuit design, PCB layout, signal-integrity analysis, device-driver or interrupt-handler programming, firmware development, kernel programming, physical electrical testing, platform security administration or performance benchmarking. Detailed interconnect protocols, vector/accelerator execution, operating-system internals and advanced hardware security belong to subsequent modules. The teaching diagrams describe functional relationships, not manufacturer board schematics.

## 3. Prerequisite readiness gate

Required prior modules and skills:

| Module | Required recall | Closed-notes entry check |
|---|---|---|
| `00-Stage-0-Overview/` | Study method, safety, evidence and mastery scale. | Explain why unknown commands and privileged changes are forbidden. |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU/GPU, RAM, storage, motherboard, operating system, local and remote systems. | Draw a five-component computer and label inputs and outputs. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary, hexadecimal, byte and bit units, bit fields. | Convert 0x20 to decimal, 1 GiB to bytes, and 8 Gbit/s to GB/s before overhead. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Signals, registers, clocks, control and state. | Explain why a register stores state and a signal does not necessarily do so. |
| `04-CPU-Organization-and-Instruction-Execution/` | Load/store, addresses, instruction execution and cycles. | Explain the distinction between a load's address and the data returned. |
| `05-Memory-Architecture-and-Hierarchy/` | Addressability, caches, latency, bandwidth, alignment. | Explain why a CPU address is not installed RAM capacity and why caches can hold copies. |
| `06-Storage-Devices-and-Data-Persistence/` | NVMe/SATA, logical blocks, completion and durability. | Distinguish SSD protocol from connector; explain why completion need not mean durable media. |

Review fractions, percentages, multiplication and division, powers of two, time conversion, power and energy. No electrical laboratory or programming background is assumed beyond earlier modules.

### Check your own answers after attempting

For module 00, unauthorized or unknown actions can alter configuration, expose data, disrupt service or damage equipment; the safe alternative is a documented paper case or authorized read-only inspection. For 01, an acceptable diagram distinguishes CPU computation, RAM working storage, persistent storage, input and output, with a board/interconnect and OS context. For 02: 0x20 = 2 × 16 = 32; 1 GiB = 2^30 B = 1,073,741,824 B; 8 Gbit/s ÷ 8 bits per byte = 1 GB/s before overhead. For 03, a register retains a value across the appropriate state transitions; a combinational signal may merely represent the current value. For 04, an address identifies a location, while a returned value is the contents or device response under the relevant mapping. For 05, address spaces may include mapped/unmapped locations and device regions; cache copies accelerate access. For 06, physical shape does not establish protocol, and an acknowledged write can still be buffered unless the relevant persistence contract is satisfied.

Rate each entry check independently: 0 = unable or incorrect, 1 = correct only with help or incomplete, 2 = independently correct and explained. Entry requires every check at 2 and no outstanding prerequisite gap. A copied answer is not independent evidence. If you read the key first, demonstrate a fresh equivalent case. Keep dated notes and actual earlier completion evidence; leave unknown results pending rather than assigning yourself a score.

## 4. Mandatory safety and operational boundaries

**Every MMIO, interrupt, DMA, electrical, firmware-variable, security-policy and boot-change example is paper-only.** A fictional register address is not a command, pointer or instruction to access your computer. The supplied controller and boot cases are invented educational models. Optional observations are read-only and never required to pass.

| Permitted | Not permitted |
|---|---|
| Paper calculations, diagrams and controlled synthetic traces. | Opening or disassembling a computer or power supply unit (PSU), touching energized parts, rewiring, connecting unfamiliar peripherals or measuring live rails/mains. |
| Reading official specifications and already exposed non-sensitive system information on an authorized machine. | Firmware flashing, changing BIOS/UEFI values or boot order, rebooting for this exercise, modifying EFI partitions, bootloaders, kernel parameters or critical files. |
| Existing approved utilities in normal user mode only; skip unavailable tools. | Driver/module installation or removal, sysfs writes, raw MMIO/physical-memory access, DMA programming, privilege escalation, arbitrary commands. |
| Optional passive temperature field during normal idle/use, if already available. | Stress tests, deliberately causing faults, forcing link speed, overclocking, undervolting, fan or power-limit changes. |
| Paper trust and boot-failure scenarios. | Clearing TPM, changing keys, disabling Secure Boot, suspending encryption or altering any security policy. |

Do not use a corporate/managed machine without authorization. Do not download or install utilities. Do not inspect other processes, restricted resources, or production infrastructure. Do not reproduce a failure on real hardware merely to illustrate it.

### Observation limits and stop rule

- At most one inventory pass per tool and one repeat to confirm a non-sensitive field; each attempt under 2 minutes; overall optional live work under 15 minutes. No workload generation.
- Keep small text/diagram evidence in an existing authorized Stage 0 workspace (suggested total under 5 MiB). Do not export complete system reports.
- Omit serial numbers, service tags, usernames, MAC addresses, unique device paths, hardware/TPM identities, recovery keys, confidential settings and network details. Prefer broad hardware class and the specific safe field needed for the exercise.
- Stop if a permission prompt/error, unexpected security warning, unusual heat, smell, noise, instability or another unexpected issue occurs. Do not attempt repair; save work if safe and follow the owner/IT escalation process. Electrical and hardware problems require qualified support.
- If a field is hidden, a utility is missing or access is not authorized, mark it UNKNOWN and use the supplied paper case. The paper path satisfies every assessed competency equally; do not invent an observation or infer host topology from a virtual machine or container.

The [laboratory README](Labs/README.md) is the detailed admission and safe-observation guide. Do not start an optional inspection before reading it and passing its safety gate. The normal course can be completed without performing any live inspection.

## 5. Original project tree

The module has 22 Markdown files in three learning pathways (theory, laboratory, assessed project) plus root navigation, notes and assessment. This is the original tree, reproduced unchanged.

```text
07-Motherboard-Buses-Devices-and-System-Boot/
├── 01-motherboard-chipset-soc-and-component-connectivity.md
├── 02-address-data-and-control-buses.md
├── 03-pcie-lanes-generations-and-bandwidth.md
├── 04-usb-and-device-interface-basics.md
├── 05-device-controllers-and-memory-mapped-io.md
├── 06-polling-interrupts-and-interrupt-handling-intuition.md
├── 07-direct-memory-access-dma-and-cpu-offload.md
├── 08-device-drivers-and-device-discovery.md
├── 09-bios-uefi-post-and-boot-order.md
├── 10-bootloader-kernel-initialization-and-system-startup.md
├── 11-secure-boot-and-trusted-platform-module-awareness.md
├── 12-power-supply-cooling-thermal-throttling-and-power-states.md
├── Labs/
│   ├── 01-draw-device-io-and-boot-sequence-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-draw-device-io-and-boot-sequence.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

## 6. Study order and navigation

Follow the learning sequence, not the alphabetical directory listing. The times are suggested focused hours for study, exercises and review, not deadlines. Allow additional remediation time. The suggested total is 33–52 hours.

| Block | Files/activity | Focused hours | Checkpoint before advancing |
|---|---|---:|---|
| Entry | Root README, prerequisite recall, learning notes | 1–2 | Every entry check at 2; safety understood. |
| Connectivity | 01–04 | 6–9 | Topology, bus trace, PCIe and USB interpretation. |
| Device I/O | 05–08 | 7–10 | Controller, MMIO, polling, IRQ, DMA and driver trace. |
| Startup and trust | 09–11 | 5–8 | Boot and trust diagrams; bounded failure scenarios. |
| Power and reliability | 12 | 2–3 | Power, energy, thermal and state distinctions. |
| Laboratories | All Labs files | 4–7 | Separate guided and independent evidence sets. |
| Assessed project | All Projects files | 5–8 | All twelve acceptance criteria at 2. |
| Review | Practice bank, fresh assessment and notes | 3–5 | All mandatory exit gates cleared. |

Use this dependency map; arrows indicate study prerequisites, not physical links:

```text
Modules 00–06 → 01 connectivity → 02 signals → 03 PCIe / 04 USB
                                     ↓
                          05 controller and MMIO
                                     ↓
                       06 polling/IRQ → 07 DMA → 08 driver
                                     ↓
                       09 firmware → 10 loader/kernel → 11 trust
                                     ↓
                           12 power and thermal constraints
                                     ↓
                    guided lab → independent lab → project → fresh gate
```

### 6.1 Root resources

| File | Function | When to use |
|---|---|---|
| [README.md](README.md) | Entry, navigation and module-wide contract. | Now and at every block boundary. |
| [learning-notes.md](learning-notes.md) | Personal engineering record, evidence and correction log. | Start next; update continuously. |
| [practice-questions.md](practice-questions.md) | 36 formative questions, three per lesson, with feedback. | After each lesson and before final review. |
| [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | Fresh knowledge and practical assessments, mastery tracker and handoff. | After theory, laboratories and accepted project. |

### 6.2 Theory pathway (study in numerical order)

| Lesson | File | Primary study deliverable |
|---|---|---|
| 01 | [01-motherboard-chipset-soc-and-component-connectivity.md](01-motherboard-chipset-soc-and-component-connectivity.md) | PC and SoC maps, component roles, shared uplink reasoning. |
| 02 | [02-address-data-and-control-buses.md](02-address-data-and-control-buses.md) | Address/data/control read-write trace, address-space and ideal beat-rate calculations. |
| 03 | [03-pcie-lanes-generations-and-bandwidth.md](03-pcie-lanes-generations-and-bandwidth.md) | Gen 1–5 link budget, negotiated width/rate, one-way ceiling and Gen 6/7 awareness. |
| 04 | [04-usb-and-device-interface-basics.md](04-usb-and-device-interface-basics.md) | Connector/protocol/power capability comparison and raw rate/time bounds. |
| 05 | [05-device-controllers-and-memory-mapped-io.md](05-device-controllers-and-memory-mapped-io.md) | EduIO-v1 address map, permissions, valid buffers and status trace. |
| 06 | [06-polling-interrupts-and-interrupt-handling-intuition.md](06-polling-interrupts-and-interrupt-handling-intuition.md) | Two completion flows, polling cost and detection delay. |
| 07 | [07-direct-memory-access-dma-and-cpu-offload.md](07-direct-memory-access-dma-and-cpu-offload.md) | Buffer, data/control paths, CPU work and address-domain limitations. |
| 08 | [08-device-drivers-and-device-discovery.md](08-device-drivers-and-device-discovery.md) | Discovery, matching, binding, initialization and interface lifecycle. |
| 09 | [09-bios-uefi-post-and-boot-order.md](09-bios-uefi-post-and-boot-order.md) | Firmware initialization and boot-policy decision diagram. |
| 10 | [10-bootloader-kernel-initialization-and-system-startup.md](10-bootloader-kernel-initialization-and-system-startup.md) | Loader-to-kernel-to-services success and failure paths. |
| 11 | [11-secure-boot-and-trusted-platform-module-awareness.md](11-secure-boot-and-trusted-platform-module-awareness.md) | Authorization, measurement, TPM and encryption trust distinctions. |
| 12 | [12-power-supply-cooling-thermal-throttling-and-power-states.md](12-power-supply-cooling-thermal-throttling-and-power-states.md) | DC power, energy, efficiency, thermal and state reasoning. |

### 6.3 Laboratory pathway

| Order | File | Purpose and checkpoint |
|---|---|---|
| L0 | [Labs/README.md](Labs/README.md) | Read safety/admission guide; choose paper mode or permitted read-only observation; prepare evidence table. |
| L1 | [Labs/01-draw-device-io-and-boot-sequence-guided-lab.md](Labs/01-draw-device-io-and-boot-sequence-guided-lab.md) | Case G: predict, draw, calculate, compare and independently reconstruct a diagram. |
| L2 | [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) | Case I: new topology and boot failure, independent trace and evidence, no copied guided key. |

Start laboratory work after the theory attempt and required M-level checks. Use the guide before both labs. A guided first success is score 1 until independently demonstrated. Keep the two lab evidence sets distinct. Neither substitutes for the assessed project.

### 6.4 Assessed project pathway

| Order | File | Purpose and checkpoint |
|---|---|---|
| P0 | [Projects/README.md](Projects/README.md) | Project orientation, admission, experiment and submission contract. |
| P1 | [Projects/01-draw-device-io-and-boot-sequence.md](Projects/01-draw-device-io-and-boot-sequence.md) | Case P: integrated hardware, I/O, boot, security, power and performance reasoning. |
| P2 | [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | AC01–AC12 rubric, required evidence and independent defense; consult before starting assessed work and at submission. |

Complete both laboratories before beginning the assessed work. Do not submit Cases G or I as project evidence. Use the project brief and rubric together, then submit independently understandable diagrams, calculations, trace tables, evidence and corrections. Every criterion must be scored 2; the project is not the final module examination.

## 7. Shared terminology and evidence contract

CPU = central processing unit; GPU = graphics processing unit; RAM = random-access memory; SSD = solid-state drive; I/O = input/output; SoC = system on a chip; PCH = platform controller hub; PCIe = Peripheral Component Interconnect Express; USB = Universal Serial Bus; OS = operating system; PSU = power supply unit; BIOS = Basic Input/Output System; UEFI = Unified Extensible Firmware Interface; POST = Power-On Self-Test. Later lessons expand their own abbreviations.

`B` is a byte and `b` is a bit; one byte is eight bits. GB/s and MB/s are decimal rates; GiB and MiB are binary units. `0x` denotes hexadecimal. A labeled arrow represents the direction of the specified data, request or event; it is not necessarily a dedicated wire. A double arrow represents two directions of communication, not guaranteed equal throughput. Do not infer negotiated speed, device power contract or actual performance from a connector or rated maximum alone.

| Evidence label | Meaning | Example of a proper record |
|---|---|---|
| SYN | Synthetic supplied specification/fixture. | Case G's fictional chipset uplink ceiling. |
| CALC | Derived result under explicit assumptions. | 8 Gbit/s ÷ 8 = 1 GB/s before overhead. |
| VENDOR | Genuine published specification with model/revision and source. | Documented port capability, not current negotiated rate. |
| OBS | Actual learner observation, with date, context and safe evidence. | Selected non-sensitive field actually read on an authorized system. |
| UNKNOWN | Unavailable, unsupported or unverified, with reason. | Negotiated rate not exposed by approved tool. |
| DOC | Reference-supported conceptual mechanism. | Documented distinction between a boot manager and loader. |

Never relabel SYN or CALC as OBS. A vendor capability is not an observed state. The physical machine, virtual machine and container can expose different views. A paper trace describes the model, not actual hardware. If you cannot establish a fact safely, write UNKNOWN.

### 7.1 Controlled practical cases

The attached module roadmap's section 6 supplies four fictional cases. The individual lab/project/assessment files will present the appropriate inputs and instructions. Do not read the answer key until you have made your own prediction. The shared EduIO-v1 model is defined in lesson 05 and extended by 06–07; it is invented, not real hardware, and never executed against devices.

| Case | Learning role | Key distinction |
|---|---|---|
| G | Guided laboratory | Fictional UEFI PC and PCIe device I/O; guided comparison after prediction. |
| I | Independent laboratory | Different SoC topology and failure scenario; independent transfer of method. |
| P | Assessed project | Two boot paths and DMA completion routes, with independent verification. |
| M | Final fresh practical | New evidence, calculations and diagrams without copying project solutions. |

The cases are independent. Reset the paper model between runs, preserve the supplied assumptions, and distinguish control, payload, power and notification paths. No real device access or reboot is required. Paper-only evidence is acceptable for all four cases.

### 7.2 Learning cycle and personal record

For each lesson, predict → explain → calculate → draw → check against the relevant reference → practice → correct → retest independently. Record one dated entry in learning-notes with your explanation, diagram/trace, formula or key distinction, assumptions, units, first attempt, correction, source ID/version/section, evidence label, unknowns, self-score and revisit condition. Keep your original mistake and corrected reasoning instead of overwriting the record. Review after 1–3 days and before the integrated capstone.

For each practical case, record the assigned input, evidence mode, prediction, actual paper result or separately labeled optional observation, comparison, discrepancy, reason, independent verification and safety status. Small Markdown tables or handwritten worksheets are sufficient. Never copy expected answers into the observation column. No learner scores or observations are prefilled here.

## 8. Source navigation

Use section 11 of the supplied `07-Motherboard-Buses-Devices-and-System-Boot(1).md` roadmap as the authoritative learning-resource and source-ID register. It contains R01–R21 with direct links, version context and coverage. Keep this attached roadmap available beside the curriculum for reference; it is not an additional file in the original module tree. Consult the relevant descriptions, not implementation commands or procedures that violate section 4.

| Study area | Roadmap reference IDs |
|---|---|
| Motherboard/chipset/SoC and buses | R01, R02, R03, R06 |
| PCIe and USB | R03, R04, R05, R18 |
| MMIO, polling, IRQ, DMA and device drivers | R06, R07, R08, R09 |
| Firmware, boot manager and OS startup | R10, R11, R12, R18 |
| Secure Boot, measured boot and TPM | R13, R14, R18 |
| Read-only observations and platform limitations | R15, R16, R17, R18, R21 |
| Electrical power, cooling and power states | R19, R20, R21 |

For a vendor claim, select the exact model and revision, read the relevant conditions and footnotes, and draw only explicitly supported connections. For a numerical case, use the assigned synthetic inputs and verify units independently. Do not interpret a standards reference as a guarantee that every product implements every feature. Do not follow real register, firmware, boot-repair or security-configuration recipes.

## 9. Assessment and noncompensatory mastery

| Score | Interpretation |
|---|---|
| 0 | Unable or incorrect. |
| 1 | Guided, incomplete or not independently explained. |
| 2 | Independently correct, explained and supported by appropriate evidence. |
| Pending | Not yet assessed or required evidence is unavailable; not a numerical score. |

Safety and evidence integrity are separate mandatory vetoes. A high score cannot compensate for a failed veto, missing prerequisite or unresolved M competency. The module is an educational foundation, not a professional certification.

| Gate | Required demonstration |
|---|---|
| Entry | Every prerequisite check independently correct (2); safety understood. |
| Theory | All twelve lesson-specific M outcomes independently correct, required notes complete; formative errors remediated with fresh questions. |
| Guided lab | Required G diagrams, traces, calculations and evidence, independent redraw/explanation and cleared vetoes. |
| Independent lab | Correct I diagrams, calculations, state trace and independent explanation, with correction log and cleared vetoes. |
| Assessed project | All AC01–AC12 at 2 (24/24), independent defense and both vetoes clear. |
| Fresh knowledge | At least 18/20 independently correct on first pass; K02–K12 and K14–K20 critical questions correct after fresh remediation. K01 and K13 must also be demonstrated independently through retake or practical evidence. |
| Fresh practical | Case M independently correct, including invalid buffer/failure boundaries and a second check; no required live inspection. |
| Final exit | All twelve final mastery tracker rows at 2, project and fresh assessments passed, no outstanding prerequisite gaps, safety and evidence-integrity vetoes cleared. |

The 18/20 cutoff is the roadmap's instructional-design threshold, not an externally calibrated examination standard. Do not pass based on 90% alone. If a criterion is unmet, revisit the specific lesson, explain the error, solve a new case and record the result before reassessment. A missing optional OBS field is not a failed gate when the equivalent paper case is completed honestly.

## 10. Downstream engineering relevance and handoff

This module prepares you to reason about the whole system rather than isolated components. The following topics are handoff boundaries, not additional requirements now.

| Later module | Knowledge carried forward |
|---|---|
| 08 — Operating Systems and Process Management | Driver/kernel/user-space boundaries, interrupt and startup intuition. |
| 09 — Operating System Memory Management | CPU virtual/physical and device-visible addresses, DMA synchronization awareness. |
| 10 — Filesystems, Files and Data Formats | Storage/controller path, boot storage and root filesystem. |
| 11 — Terminal, Shell and Linux Fundamentals | Safe existing observations and command boundaries. |
| 12 — Programs, Languages and Runtime Foundations | Hardware, OS, driver and application layers. |
| 13 — Computer Networks and Internet Fundamentals | Network controller, DMA, IRQ and shared-link intuition. |
| 14 — Computer Security, Privacy and Reliability | Trust, authorization, measurement, confidentiality and evidence hygiene. |
| 15 — Virtualization, Containers and Cloud Compute Foundations | Virtual device visibility and platform startup differences. |
| 16 — GPU and AI Accelerator Architecture | Host/accelerator link, DMA, lane budgets, power and cooling. Remains in C02. |
| 17 — System Performance Measurement and Troubleshooting | Specified ceilings versus measured results, bottleneck and thermal evidence. |
| 18 — Developer Workstation and Programming Readiness | Hardware/driver/runtime compatibility and safe inventory. |
| 19 — Integrated Capstone and Programming Readiness | Integrated topology, I/O, boot, power and trust reasoning. |

Stage 1 Linux Fundamentals later develops command-line skills, filesystem/system administration, text processing, network and remote management, performance monitoring and capstone practice. Do not perform those administrative operations here.

In software engineering and backend systems, the device-to-application path helps explain I/O latency and resource contention. In data engineering, storage and network links influence ingestion throughput. In DevOps, SRE and platform engineering, startup stages and driver compatibility help isolate service-readiness failures. In ML, MLOps, generative AI and AI infrastructure, a GPU server's computation can be constrained by host data movement, shared I/O, memory, driver compatibility or power and cooling. An architecture map identifies possible bottlenecks; it is not a measured diagnosis. Agentic systems and full-stack AI applications also depend on bounded permissions, actual evidence and safe escalation. AI solution architecture uses these distinctions when comparing performance, reliability, security and cost under stated workload constraints.

## 11. README navigation and readiness self-check

Before opening lesson 01, answer independently:

1. Where is the personal learning record, and what will you write in it?
2. Locate all 22 original entries in section 5 and their corresponding links in section 6. Which three README files have different responsibilities?
3. What is the next numbered lesson? Why do controller and MMIO concepts precede polling, DMA and drivers?
4. Name five forbidden operations and explain why the paper route is sufficient.
5. Explain SYN, CALC, VENDOR, OBS, UNKNOWN and DOC with your own examples.
6. If a USB device is detected but negotiated link rate is not reported, what can you conclude and what remains unknown?
7. Explain why a project score of 24/24 alone does not satisfy the final exit gate.
8. If you solve 18 knowledge questions but still misunderstand a critical boot-security distinction, what must happen before advancement?

**Check after attempting:** The root README defines the module-wide contract; the Labs README defines safe laboratory admission/workflow; the Projects README defines the assessed project contract. Learning-notes is next, followed by lesson 01. Device status and control are prerequisites for reasoning about notifications and DMA. Paper cases have complete supplied inputs, so no device operation is needed. Evidence labels distinguish given data, calculation, documentation and observation; unreported information stays UNKNOWN. Neither a project score nor 18 correct answers removes the obligation to complete the independent practical, remediate critical gaps, demonstrate all twelve final competencies and clear both vetoes. Re-answer independently using new examples if you consulted these explanations before attempting.

Completion of this README means you can locate the original paths, explain the three pathways, state the safety limits, identify the next activity and independently satisfy the prerequisite gate. Checkboxes and scores are not prefilled; record the actual result in your learning notes. Planned files are not presumed to exist until delivered.

**Next instructional file:** [learning-notes.md](learning-notes.md). After setting up your notes and satisfying entry readiness, study [01-motherboard-chipset-soc-and-component-connectivity.md](01-motherboard-chipset-soc-and-component-connectivity.md).

**Next module after verified mastery:** `08-Operating-Systems-and-Process-Management/` in C03, with the later C02 accelerator module preserved at its original location. Do not advance on document completion alone.
