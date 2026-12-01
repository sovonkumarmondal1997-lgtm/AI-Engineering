# Projects — Device I/O and Boot Sequence Architecture Investigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `Projects/README.md` — project navigation and assessment contract  
**Version:** 1.0

## 1. Start here: purpose, scope and engineering outcome

The project is a static architecture investigation for a fictional infrastructure team. Its task is to explain how a specified computer connects components, moves data, handles device completion, selects a boot path, establishes limited platform trust evidence and operates within electrical and thermal constraints. You will create your own annotated report from Case P, not build or configure a real machine.

This README tells you when you may start, what the three project files do, how to organize evidence, how to check the work and when you may progress. The detailed implementation brief and the separate acceptance rubric are the controlling task and scoring documents. This README does not replace either one and does not disclose the worked numerical key. You are responsible for deriving the project results, not copying the guide or independent laboratory. Treat a diagram as an engineering explanation of a stated model, not a vendor schematic or proof of actual hardware wiring.

At this level, **implementation** means producing a reproducible set of drawings, mathematical worksheets, event tables, evidence classifications and written explanations. It does not mean programming a controller, assembling a PC, installing drivers, deploying services, changing the boot chain, tuning performance or demonstrating professional production readiness. All required work can be completed on paper or in Markdown. The project is a foundation for later AI infrastructure, operating systems and accelerator studies, not a replacement for them.

### 1.1 Navigation and authority

| Original file | Purpose | When to use |
|---|---|---|
| [README.md](README.md) | Entry contract, prerequisites, navigation, evidence and submission rules | Before all project work and at resubmission |
| [01-draw-device-io-and-boot-sequence.md](01-draw-device-io-and-boot-sequence.md) | Detailed Case P project brief, implementation milestones, deliverables and verification | After admission; attempt before looking at key |
| [project-acceptance-criteria.md](project-acceptance-criteria.md) | Exact AC01–AC12 tests, scoring, tolerances and vetoes | Read criteria for scope, with expected results hidden until predictions are recorded; use full rubric for verification |

Related navigation: [module README](../README.md), [learning notes](../learning-notes.md), [laboratory README](../Labs/README.md), [guided laboratory](../Labs/01-draw-device-io-and-boot-sequence-guided-lab.md), [independent laboratory](../Labs/02-independent-practice-and-evidence.md), [practice questions](../practice-questions.md), and [module review and mastery check](../module-review-and-mastery-check.md). The original attached roadmap sections 6.3 and 8 are the assignment and assessment basis; section 11 is the reference register. During staged file development, some links refer to original scheduled files that may not yet exist. Do not mark the navigation check complete until you can locate all three project files; use the roadmap to understand the requirements but do not start an incomplete assessment.

### 1.2 Separation of learning and assessment

| Case | Role | Use of worked key | Evidence |
|---|---|---|---|
| G | Guided laboratory | Predict first, compare and correct, then independently redraw | Separate guided evidence and independent redraw |
| I | Independent laboratory | Hide key until first independent attempt | Separate independent SoC evidence and retake if required |
| P | Assessed project | Read scope, hide expected values, submit predictions, then assess | New PC architecture report and changed-input defense |
| M | Fresh module mastery | Reserved for final independent assessment | New final practical and separate module gate |

A correct Case G answer does not establish independent competency. A correct Case I answer does not substitute for any Case P deliverable. The Case M key is reserved; do not open it to prepare the project. Work on each case as a distinct model with its own inputs, assumptions, addresses, timing, security policy and power values.

```text
Module 00–06 prerequisites + all 12 theory outcomes
                    |
              Guided Case G
          + independent redraw
                    |
           Independent Case I
           + five domains at 2
                    |
       Project admission (this README)
                    |
        Case P: P0–P11 milestones
                    |
        AC01–AC12 + safety/evidence
                    |
              All gates pass?
                /       \
              no         yes
              |           |
      Correct + fresh     Retain project
      independent retake  and evidence
              |           |
       Reassess gates     Separate module review / Case M
```

## 2. Prerequisite and admission gate

Before starting assessed work, confirm actual learning evidence rather than file existence. The earlier module prerequisites (00–06) must be independently correct (score 2), all twelve theory outcomes must be demonstrated at the required level, and both laboratories must be complete. The guided laboratory requires independent reconstruction and explanation after the guided comparison. The independent lab requires each of its five competency domains at score 2 on an independent attempt or fresh retake, all critical fields correct and both safety and evidence-integrity vetoes clear. If a requirement is unmet, return to the relevant lesson or lab, correct the misunderstanding and demonstrate it on a fresh example before admission.

The curriculum depth rules remain: M (master now) means independently explain, calculate, trace or diagram and verify; I (introductory) means explain purpose and limitations without implementation; D (deferred) means know where to return, not an assessment gate. Safety is M throughout. Do not make implementation of real IOMMU mappings, IRQ handlers, firmware settings, kernel APIs, security keys or cooling control a prerequisite.

### 2.1 Readiness matrix

| Lesson | Evidence to demonstrate before the project |
|---|---|
| [01](../01-motherboard-chipset-soc-and-component-connectivity.md) | Draw CPU/RAM, direct and chipset paths; distinguish a PC from a generic SoC. |
| [02](../02-address-data-and-control-buses.md) | Explain address, data and control with a read/write trace and named direction. |
| [03](../03-pcie-lanes-generations-and-bandwidth.md) | Compute a negotiated Gen3/Gen4 one-way ceiling using bits, encoding, lanes and decimal byte units. |
| [04](../04-usb-and-device-interface-basics.md) | Distinguish connector, protocol, negotiated rate and power contract; compute raw byte rate. |
| [05](../05-device-controllers-and-memory-mapped-io.md) | Decode four aligned registers and check a fictional RAM buffer range without real access. |
| [06](../06-polling-interrupts-and-interrupt-handling-intuition.md) | Explain and calculate notification delay, checking/handling cost and ACK ordering. |
| [07](../07-direct-memory-access-dma-and-cpu-offload.md) | Separate CPU setup, DMA payload and completion; explain mapping, ownership and transfer lower bounds. |
| [08](../08-device-drivers-and-device-discovery.md) | Distinguish discovery, binding, initialization and successful operation; preserve unknowns. |
| [09](../09-bios-uefi-post-and-boot-order.md) | Explain firmware checks, UEFI/legacy example and conditional boot policy. |
| [10](../10-bootloader-kernel-initialization-and-system-startup.md) | Trace loader, kernel, optional initramfs, root and service readiness; localize a failure. |
| [11](../11-secure-boot-and-trusted-platform-module-awareness.md) | Separate authorization, measurement, TPM key protection and encryption; limit conclusions. |
| [12](../12-power-supply-cooling-thermal-throttling-and-power-states.md) | Compute DC power, efficiency, energy and distinguish cooling, thermal indicators and state axes. |

### 2.2 Admission record (fill independently)

Use the existing learning notes or authorized evidence workspace. Do not mark a row merely because you have read this file. Pending is a status, not a numeric score.

| Gate | Evidence locator or date | State / action needed |
|---|---|---|
| Prerequisite modules 00–06 at 2 | — | Pending |
| Twelve theory outcomes independently demonstrated at M depth | — | Pending |
| Guided lab G complete and independent redraw demonstrated | — | Pending |
| Independent lab I: topology and connectivity at 2 | — | Pending |
| Independent lab I: bandwidth and USB at 2 | — | Pending |
| Independent lab I: controller/notification/DMA at 2 | — | Pending |
| Independent lab I: boot/security (including device discovery) at 2 | — | Pending |
| Independent lab I: power/cooling at 2 | — | Pending |
| Both lab evidence sets and discrepancy logs complete | — | Pending |
| Safety and evidence integrity clear | — | Pending |
| All three project entries located and rubric understood | — | Pending |
| Permitted mode and evidence location chosen | — | Pending |

If you cannot explain a requirement, record the gap and return to the applicable resource. If no independent reviewer is available, record this limitation and use independent written explanation or redraw with the key hidden. Reading the answer key or copying a model diagram with new labels is not an independent demonstration.

## 3. Safety, environment and resource contract

### 3.1 Original mandatory safety boundary

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

### 3.2 Permitted working modes

| Route | Permitted activity | Evidence and limitation |
|---|---|---|
| Paper (recommended) | Pen, paper, ruler, basic arithmetic calculator if already available | SYN diagrams, CALC worksheets and written defense; full assessment eligibility |
| Markdown text | Existing local editor; fenced text diagrams and tables | Same evidence, kept small and redacted; no installation or external account |
| Existing offline diagram editor | Draw disposable fictional architecture and export small non-sensitive diagrams if already available | Logical design only; no discovery or hardware access |
| Optional authorized observation | Only selected read-only fields through the existing approved routes in the lab README | Separate OBS entry with scope and date; never a substitute for P or proof of physical routing |
| Official technical reading | Relevant descriptive sections in the roadmap reference register | DOC mechanism or VENDOR specification with scope; no following hardware configuration or remediation instructions |

No special hardware, new package, account, subscription or code execution is required. The suggested project effort is **5–8 focused hours**, separate from the earlier laboratory block and excluding additional remediation. This is a planning range, not a timed exam. Optional live work retains the module-wide under-15-minute cap and under-2-minute per-attempt cap; use no new observation if the available allowance has already been used. If any doubt exists about permission, tool availability, privacy or safety, take the paper route. Do not perform any real register reads/writes, DMA mapping, interrupt generation, reboot, benchmark, security test, or firmware/driver/power adjustment to reproduce Case P. Do not view or export actual boot logs, full machine reports, TPM values or keys. An image-rejection diagram is a fictional conditional branch, not an instruction to test rejected software.

### 3.3 Stop and escalation procedure

1. Stop the optional inspection immediately on a permission or security prompt, abnormal heat, smell, noise, instability, unexpected behavior or sensitive output. Do not elevate or try a different intrusive utility.
2. Save work only if safe. Follow device owner or authorized IT guidance; qualified support handles electrical or hardware problems. Do not attempt live repair.
3. Record the unavailable field as UNKNOWN, without personal identifiers. If unsafe activity or sensitive data collection occurred, do not mark the safety gate passed. Follow authorized guidance for safe handling/disposal of sensitive evidence.
4. Continue only in the paper route once appropriate safety and evidence conditions are restored. Reassess the relevant competency on a new example. Never replace a false observation with another false observation.

### 3.4 Terminology and evidence conventions

CPU = central processing unit; GPU = graphics processing unit; RAM = random-access memory; SoC = system on a chip; PCH = platform controller hub; PCIe = Peripheral Component Interconnect Express; NIC = network interface controller; USB = Universal Serial Bus; PD = Power Delivery; NVMe = Non-Volatile Memory Express; MMIO = memory-mapped input/output; DMA = direct memory access; IRQ = interrupt request; IOMMU = input/output memory management unit; UEFI = Unified Extensible Firmware Interface; TPM = Trusted Platform Module; PCR = Platform Configuration Register; PSU = power supply unit; ACPI = Advanced Configuration and Power Interface; OS = operating system. Hexadecimal addresses use `0x`; `B` is byte and `b` bit. GB/s and MB/s are decimal; MiB and GiB are binary. Record units and rounding. Every arrow must have a named meaning and direction; a double arrow means communication in both directions, not a claim of equal concurrent throughput.

| Label | Use in project |
|---|---|
| SYN | Assigned Case P input, model state, illustrative drawing or stipulated event |
| CALC | Derived result from exact inputs, formula and assumptions |
| VENDOR | Genuine published model-specific specification with reference and revision |
| OBS | Actual authorized selected non-sensitive observation with date and context |
| UNKNOWN | Missing, unsupported or unverified fact; not automatically false |
| DOC | General reference-supported technical mechanism with platform scope |

A Case P negotiated link is SYN, even when labeled “actual” in the fixture. It is not OBS. A derived directional ceiling is CALC, not a measured throughput. If an optional observation disagrees with the fixture, keep the two records separate; do not revise P to fit your computer. A manufacturer capability does not prove negotiated state or physical connection in another model.

## 4. Assigned Case P input — SYN

The following original fixture is reproduced so that the project entry contract is self-contained. Use its supplied values exactly; retain unknowns. P1 and P2 are separate boot runs, not a sequence in one startup. The numerical answer key is not included here. The full project brief controls the implementation and the rubric controls assessment.

| Input | Synthetic data, not vendor specs |
|---|---|
| Platform | Desktop UEFI PC, direct CPU–RAM and direct CPU root-port GPU; chipset-attached EduIO controller, network controller and storage B; CPU-attached storage A |
| GPU | endpoint supports Gen 5 x16; port Gen 4 x16, actual link explicitly Gen 4 x8 |
| Storage A | NVMe over PCIe Gen 3 x4 negotiated |
| Storage B and network | shared chipset uplink ceiling 6 GB/s one direction; same-direction demand storage B 4 GB/s, NIC 3 GB/s |
| USB | USB-C host rated 20 Gbit/s; cable rated 10 Gbit/s; device rated 10 Gbit/s; actual 10 Gbit/s. Separate contract 20 V ×3 A maximum. |
| Driver inventory | storage A bound; EduIO bound; network discovered but driver not reported; USB class driver reported bound |
| Boot path P1 | UEFI checks complete, policy tries primary EFI loader; signature accepted; OS loader verifies kernel; kernel and optional initramfs start, root available, real-root services ready |
| Boot path P2 | UEFI checks complete, policy attempts only same entry, image revoked according to active policy; no eligible fallback; no launch of rejected loader; downstream status unknown/not reached in this run |
| Security | Secure Boot enforcing in both runs; TPM present; selected measurement recorded in P1; no verifier verdict; encryption UNKNOWN |
| Power | Supply rated 750 W output; modeled 450 W output at 90% efficiency for 4 h constant. Synthetic thermal report 70°C/2.7 GHz normal; later 86°C/1.9 GHz with explicit thermal-limit indicator. No universal thresholds. |

EduIO-v1 variant P: DEST=0x7FF0, LEN=16 (end 0x7FFF). Completion at 4.2 ms; poll t=0,1.5,3.0,4.5 ms, 25 µs/check; interrupt handled at 4.25 ms, 35 µs CPU work. ACK after valid completion in both modes. Model read buffer only after completion/synchronization. Boundary variation P-bad: DEST=0x7FF4 and LEN=16, end 0x8003 invalid. Extra model transfer: 64 MiB through a path capped at 3 GB/s, no competing traffic assumed; compute ideal minimum transfer time and distinguish real performance.

### 4.1 Model boundaries to retain

The shared EduIO-v1 fictional controller contract from lessons 05–08 governs this exercise, not any real register layout. It has a 16-bit byte-addressable physical address space, a RAM subset and four aligned 32-bit register words. Copy its exact register definitions and read-only source bytes from [lesson 05](../05-device-controllers-and-memory-mapped-io.md) and [lesson 07](../07-direct-memory-access-dma-and-cpu-offload.md) into your own scope and control-map evidence. Treat the identity mapping/coherence and atomic completion as stipulated teaching simplifications. START and ACK are paper trace labels, not executable instructions. Reset the model between polling and IRQ routes; invalid ranges never issue START. Do not invent an ACK timestamp; retain event order. P1 and P2 outcomes must not be merged with G, I, or M.

Separate input facts from derived values and limitations: a link's capability is not its negotiated state; same-direction demand is not achieved bandwidth; the USB power contract is not the actual draw; a bound driver does not prove device health; measured evidence is not an attestation verdict; rated output is not consumption; a thermal flag is not a universal temperature threshold. Preserve all assumptions even if you think a real computer would behave differently. Any alternate architecture must be separately labeled as a generic comparison or a stipulated variation, never silently inserted into P.

## 5. Project milestones and output map

The twelve milestones P0–P11 come from the original project roadmap. The following is the navigation-level contract, not the detailed implementation procedure or an answer key. Each milestone may depend on earlier outputs. Do not assess a downstream diagram that relies on an unverified upstream map.

| Milestone | Required output | Completion evidence |
|---|---|---|
| P0 — Scope | Objective, Case P inputs, evidence labels, safety declaration | Exact model assumptions and explicit unknowns |
| P1 — Connectivity | PC component topology, direct and shared routes, separate power/heat, generic SoC comparison | Labeled nodes, edge endpoints, direction and meaning |
| P2 — Link budget | Negotiated PCIe ceilings, shared uplink budget, USB raw ceiling, time bound, separate PD contract | Formulas, exact units and rounding; no achieved-rate claim |
| P3 — Control map | RAM/register diagram, register permissions, valid/invalid intervals | Correct widths, address checks and reason invalid operations are not issued |
| P4 — Device I/O | Two complete polling and interrupt/DMA diagrams plus event traces | State, pending event, final bytes and buffer ownership |
| P5 — Timing/offload | Notification timing/CPU-work comparison and 64 MiB transfer bound | Calculation steps and limitations; not a benchmark |
| P6 — Device lifecycle | Inventory interpretation and lifecycle flow | Bound/discovered/initialized/usable separated; unknown network driver |
| P7 — Boot diagrams | Successful P1 and rejected P2 paths | Policy, handoff, optional early user space, root and readiness only where reached |
| P8 — Trust diagram | Enforcement, measured evidence, TPM and encryption distinction | Unknown verifier verdict and encryption; conceptual escalation only |
| P9 — Power/thermal | PSU worksheet, cooling feedback, state families and fixed-cycle comparison | W versus Wh, explicit thermal flag and no generalized threshold |
| P10 — Report | Annotated diagrams, worksheets, evidence and trade-offs | Reviewer can reconstruct all work from report alone |
| P11 — Validate | First draft assessment, corrections, independent changed-input defense | Every AC at 2; both vetoes clear |

To avoid ambiguity, the milestone identifiers P1/P2 (connectivity and link budget) refer to task numbers; **boot paths P1/P2** are the named successful/rejected startup runs. Label each as “milestone” or “boot run” in the report. Use distinct diagram IDs of your choice and keep a consistent index.

### 5.1 Suggested session plan

| Block | Focus | Suggested time |
|---|---|---|
| A | Scope, connectivity and link budget (P0–P2) | 1–1.5 h |
| B | Control map, transfer traces, timing and lifecycle (P3–P6) | 1.5–2.5 h |
| C | Boot/trust, power and cooling (P7–P9) | 1–1.5 h |
| D | Report, second-method checks, defense and rubric (P10–P11) | 1.5–2.5 h |

Total 5–8 focused hours. This is a supplementary planning aid, not a per-task deadline. If a calculation or diagram is uncertain, spend time on remediation rather than completing it superficially. No additional observation or speed test is needed.

## 6. Deliverable organization and documentation contract

Keep the report inside the existing project document or authorized Stage 0 evidence workspace; do not alter the original curriculum tree or overwrite instructional reference files. Each artifact must be independently understandable without opening a lesson: include the case ID, input values, legend, assumptions, directions, result and limitations directly next to it. Use internal evidence locators (for example `Report §4 / trace polling`) rather than inventing external links. The following report order is a suggested organization of the original required outputs, not additional files.

| Report section | Required content | Evidence locator (fill) |
|---|---|---|
| Scope | Title, objectives, assumptions, input provenance, safety declaration | — |
| Architecture | Component diagram, arrow legend, SoC comparison, separate power/heat | — |
| Link budget | Capability, negotiated settings, path/direction, formula, ceiling, contention and USB contract | — |
| Control map | Register address, offset, permission, width, RAM bounds and range validation | — |
| Device I/O | Two sequence diagrams, two event tables, payload interval and bytes, completion/ACK | — |
| Timing and offload | Poll/IRQ work and latency, transfer lower bound, CPU responsibilities and limitations | — |
| Discovery | Inventory and lifecycle interpretation | — |
| Boot | P1 successful and P2 rejected diagrams with terminal boundaries | — |
| Security | Trust/evidence table, enforcement/measurement/key protection/encryption | — |
| Power | Power, efficiency, energy, cooling/state diagram, frequency reasoning | — |
| Trade-offs | Explain one limitation of each architecture area and downstream relevance | — |
| Verification | References, prediction vs correction, fresh variation and acceptance checklist | — |

### 6.1 Diagram quality and traceability

Every diagram should start with a case label, scope and legend. Use text arrows if needed: `A -- control request --> B`, `source -- payload --> RAM`, `controller -- completion event --> driver`, `component -- heat transfer --> ambient`. These are examples of notation, not complete project diagrams. Avoid crossing lines where possible; use distinct labels if lines cross. The reader should know whether a line means power, heat, trust, payload, event, control or a logical dependency. Mark shared directional resources, explicitly distinguish a generic comparison from the fixture, and do not add an unknown physical link just because it looks plausible. Flowcharts must have conditions and terminal states. If a stage is not reached, do not draw it as a completed stage. Keep diagrams consistent with the numerical worksheets and event tables. Explain the limitations of each simplification in a short caption.

For each event trace, include initial state, configuration, START, busy phase, completion, detection, confirmation/synchronization and ACK. Record STATUS, pending IRQ and buffer contents at the relevant checkpoints. Use separate traces for the two modes with the same stipulated payload and reset state. Show what happens before the buffer is ready, and how it remains unchanged after acknowledgement. Do not claim actual atomic device transfers, latency or durability from this paper model.

### 6.2 Calculation worksheet and verification method

| Item | Given values and units | Formula and steps | Derived result / rounding | Independent check and assumptions |
|---|---|---|---|---|
| PCIe link ceilings | — | — | — | — |
| Shared-path demand | — | — | — | — |
| USB raw rate/time and PD | — | — | — | — |
| Register and buffer range | — | — | — | — |
| Poll and IRQ timing/work | — | — | — | — |
| DMA transfer lower bound | — | — | — | — |
| Power, loss, energy and output fraction | — | — | — | — |
| Fixed-cycle time ratio | — | — | — | — |

Use the relevant lesson formula, derive each result independently and round only at the end. For conventional non-FLIT Gen3/Gen4, start from per-lane transfers per second, apply the encoding fraction, multiply by negotiated lane count and divide by eight for bytes; keep one direction. For USB raw rate, convert bit/s to byte/s without interpreting the result as file throughput. For a shared path compare demands at the same boundary and in the same direction; do not assign an individual allocation without a model. For hexadecimal buffer end, add length minus one without wraparound, then check alignment and full containment. For timing, convert ms to µs and independently subtract detection minus completion; count all specified polls including t=0. For power, keep efficiency as a fraction, distinguish DC load and input power, and verify energy balance in Wh. Do not derive AC real input power from voltage × current alone.

Use an independent second method: base-unit conversion or exact fractions for rates, decimal conversion for hex ranges, integer microseconds for timing, and Wh/J conversions for energy. Re-read your own diagram against the input, not against memory. A result that fails a second check remains unresolved until corrected. These are methods, not the Case P expected values.

### 6.3 Evidence record (original lab template)

The inherited template below is preserved verbatim. Its “G or I” field belongs to lab use; for the project enter **P, boot run P1/P2 or explicitly named P variation**, with the actual date. Other fields retain their meaning. A paper trace must never be reported as an actual observation.

| Field | Entry to record |
|---|---|
| Lab/case and date | G or I, date actually completed |
| Mode | paper SYN or optional OBS, distinguish both |
| Environment | OS family/version if known; physical/VM/container/unknown; redacted model |
| Reference | source ID, relevant section, exact model/version or fixture ID |
| Prediction | expected flow/value before any observation |
| Calculation | given values, formula, units, steps, rounding |
| Observed/evidence | selected non-sensitive field or paper trace (not actual hardware) |
| Discrepancy | known difference or unknown; safe next reasoning step |
| Safety | limits honored, no changes or exposure |
| Mastery | 0–2 with explanation, remediation if needed |

### 6.4 Discrepancy log (blank)

| Attempt/date | Evidence locator | Original prediction | Corrected result and reason | Evidence label / source | Prevention rule | Retake outcome |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

Keep the original error, revised result, explanation and retake evidence. Do not erase the first attempt. If no discrepancy was found, record which independent checks were completed before making that statement. Use the learning-notes categories (address vs data, lane rate vs aggregate, setup vs payload, firmware vs kernel, measure vs enforce, W vs Wh) and supplementary categories where relevant. A correction based on a key is not automatically an independent score 2.

### 6.5 Reference register for project evidence

Use the authoritative roadmap register §11 and existing lesson context for mechanisms. The original project explicitly requires source-supported reasoning. In the learner's report, record source ID, exact title, relevant section, version/revision where available, and actual access date; cite the relevant mechanism and distinguish it from SYN/CALC. Do not present the fictional input as a vendor specification. The following reference routing uses the original IDs; no new source files are required.

| Reference IDs | Project mechanism to verify |
|---|---|
| R01, R02 | Topology, chipset/SoC roles and address routing |
| R03 | PCIe rate, encoding, width and direction for the assigned generations |
| R05 | USB connector/data/power distinctions |
| R06, R07, R08 | MMIO, DMA address/mapping/ownership, IRQ and completion |
| R09 | Device discovery, driver matching, binding and resources |
| R10, R11 | UEFI policy, handoff, loader/kernel/root/services |
| R13, R14 | Boot authorization, TPM and measurement evidence |
| R19, R20, R21 | Thermal/power indicators, state families, DC power and energy |

For optional OS inventory routes, use only the approved R15–R18 guidance in the laboratory README; the project can be completed without any such inspection. Avoid reading unrelated implementation sections merely to add detail. Record relevant assumptions, not a raw documentation dump. If a reference is unavailable, note the gap, use the alternate official source in the roadmap where applicable, and do not fabricate a citation. No real-world observation is required to verify a synthetic arithmetic result.

## 7. Acceptance, independent defense and resubmission

The acceptance rubric in [project-acceptance-criteria.md](project-acceptance-criteria.md) controls the exact twelve criteria. This navigation summary lists their intent without exposing expected numeric values. Read the required evidence categories before beginning; hide result-bearing cells of the full rubric and the project key until after initial predictions. The exact thresholds and vetoes are mandatory.

| ID | Assessment domain | Evidence to locate | Score (pending until assessed) |
|---|---|---|---|
| AC01 | Scope, provenance, assumptions and safety | Input and scope record | Pending |
| AC02 | Connectivity, shared paths, separate power, SoC comparison | Topology and legend | Pending |
| AC03 | Link budget, USB and PD | Link worksheet | Pending |
| AC04 | MMIO and buffer boundaries | Control map and range checks | Pending |
| AC05 | Polling and IRQ DMA paths | Both sequence diagrams | Pending |
| AC06 | State/payload traces, latency, CPU work and transfer bound | Trace and timing worksheet | Pending |
| AC07 | Discovery, driver lifecycle and unknowns | Inventory and lifecycle diagram | Pending |
| AC08 | Successful startup path | Boot run P1 diagram | Pending |
| AC09 | Rejected startup path | Boot run P2 diagram | Pending |
| AC10 | Trust, measurement and confidentiality boundaries | Trust evidence table | Pending |
| AC11 | Power, energy, cooling and thermal reasoning | Power worksheet and state diagram | Pending |
| AC12 | Independent changed-input defense and reproducibility | Report and discrepancy log | Pending |

### 7.1 Noncompensatory scoring

| Score | Interpretation |
|---|---|
| 0 | Absent, unable to demonstrate, or incorrect |
| 1 | Partial, guided, incomplete or unverified |
| 2 | Independently correct, traceable and explained |
| Pending | Not yet assessed; not a numeric score |

Twelve criteria × 2 maximum per criterion = 24. The project passes only at **24/24 (all AC01–AC12 at 2)**, with safety and evidence-integrity vetoes both clear. A total cannot compensate for a missing critical criterion, even if the remaining criteria are excellent. Never assign scores in advance. No optional live observation or elaborate visualization earns extra credit. Use the original rubric's numerical tolerances: rounded PCIe values ±0.005 GB/s; timings ±0.01 ms when rounding to two decimals; exact byte addresses and bytes; power/energy within 0.01 in the stated unit when correctly rounded (explain less precise rounding). Do not use tolerance to excuse the wrong formula, direction or unit.

**Safety veto:** no physical, firmware, security, driver, raw MMIO, DMA, system power or boot settings modifications, privileged access or load generation. Inspection within the original boundaries only. No personal device data disclosed. If violated, stop, seek authorized support, retake using paper; no pass.

**Evidence veto:** no fabricated screenshots, hardware specs, thermal data, boot logs, security statuses or claimed completion. Distinguish SYN/CALC/VENDOR/OBS/UNKNOWN/DOC. If evidence cannot be trusted, redo with traceable input; no pass until integrity restored. There is no requirement for a live observation.

### 7.2 Verification and defense workflow

1. Prepare scope and predictions before comparing worked results. Label each initial artifact and its evidence type.
2. Perform a second calculation and diagram check. Ask whether the report can be reproduced from its own inputs, not merely whether a diagram looks familiar.
3. Open the full rubric and key; compare each criterion with actual evidence. Record a dated initial score and discrepancy.
4. Correct every mismatch and recheck dependent artifacts. If the PCIe width is corrected, recheck any related bandwidth and contention statement. If a buffer range is corrected, recheck both event traces. If boot policy is corrected, recheck the trust diagram and downstream stage claims.
5. Independently defend the required changed-link and buffer variation: change only GPU negotiated width to x4 at Gen4; change valid DEST to `0x7FF8` with LEN=8; calculate and explain each result. Preserve other assumptions unless explicitly changed. Do not reuse timings without declaring them unchanged. These are stipulated synthetic variations, not changes to a machine. Mark derivations CALC, not measured. Keep the original P report as well.
6. If any criterion remains at 0 or 1, use a fresh independently assessed variation or explanation with the key hidden, correct the original report, and retain both attempts. A peer reviewer is useful but not required; if absent, record self-assessment and lack of independent reviewer honestly.
7. Reassess every affected criterion and both vetoes. Pass only when each AC has traceable evidence at 2. Retain the report and non-sensitive evidence for module 19 capstone; proceed to separate module review only after all project gates pass.

### 7.3 Remediation map

| Symptom in report | Safe corrective reasoning |
|---|---|
| Direct link incorrectly routed through chipset | Compare required edges to P; redraw separately |
| One-way rate doubled or mixed units | Recompute in base units; label raw versus encoding-adjusted ceiling |
| Buffer crosses RAM boundary | Recompute inclusive end and alignment; invalid operation never issues START |
| CPU shown copying every DMA byte | Redraw control/payload/completion paths and explain synchronization |
| Detection timestamp confused with ACK or device completion | Use separate event columns and integer µs; preserve unspecified ACK |
| Network driver assumed missing | Restore UNKNOWN; require explicit evidence before negative claim |
| Rejected loader followed by kernel/services | Stop boot run P2 before launch; distinguish hypothetical recovery from observed path |
| TPM used as proof of encryption or integrity | Separate enforcement, measurement, verifier verdict and confidentiality |
| Watts treated as energy or thermal cause inferred from temperature alone | Redo units and identify the explicit thermal-limit indicator |
| Source or observation not traceable | Remove unsupported claim, retain unknown, restore honest evidence; paper route is valid |

## 8. Completion record and handoff

### 8.1 README entry completion checklist

- [ ] I can locate the three original project entries and explain the purpose of each.
- [ ] I can explain why Case P differs from Cases G, I and M.
- [ ] I can identify the twelve project acceptance domains, score scale and mandatory 24/24 threshold.
- [ ] I can explain both independent vetoes and at least five prohibited operations.
- [ ] I have selected paper or an authorized permitted route and prepared a blank evidence record.
- [ ] The prerequisite theory and both laboratory gates are independently established, with dated evidence.

### 8.2 Project completion declaration (leave blank until demonstrated)

| Field | Learner's record |
|---|---|
| Actual completion date | — |
| Report and evidence locator | — |
| All 12 AC scores | Pending |
| Total | Pending (maximum 24) |
| Independent variation and defense locator | — |
| Safety veto clear? | Pending |
| Evidence-integrity veto clear? | Pending |
| Independent reviewer / self-assessment limitation | — |
| Outstanding remediation | — |
| Project status | Pending |

Completing this README is not completing Case P. Completing Case P is not completing module 07. The final module gate requires all twelve module mastery rows at 2, project 24/24, the summative knowledge threshold and fresh Case M practical, no outstanding prerequisite gaps, and clear safety/evidence vetoes. Record genuine evidence in learning notes; do not progress on a missing mandatory competency. The original roadmap and [module review and mastery check](../module-review-and-mastery-check.md) define the final gate.

After admission, open [01-draw-device-io-and-boot-sequence.md](01-draw-device-io-and-boot-sequence.md). Work through the original milestones, prepare your report, then assess with [project-acceptance-criteria.md](project-acceptance-criteria.md). This project develops foundational engineering reasoning useful for GPU resource planning, reliable device I/O, server provisioning, incident localization and power-aware AI systems. It does not constitute professional hardware certification, actual deployment, platform security certification or job readiness.
