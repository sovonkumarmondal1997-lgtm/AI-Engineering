# Practice questions — Motherboard, buses, devices and system boot

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document version:** 1.0 — formative practice bank; learner competency unassessed.

## 1. Purpose and study instructions

This is formative, not a graded certification. It helps you retrieve knowledge, calculate with correct units, draw hardware and startup paths, distinguish evidence from inference, and correct misconceptions before the final module assessment. Work through each set immediately after its corresponding theoretical lesson; return to difficult sets after 1–3 days. Do not wait until every lesson is finished to begin practice. The questions in Section 4 and their concise key in Section 6 preserve the original roadmap; Section 7 develops the reasoning. Section 5 provides changed-input remediation questions with a separate key in Section 8. These supplementary questions do not replace the original 36 or the independent summative assessment.

Start with the [module README](README.md) and [learning notes](learning-notes.md). Modules 00–06 provide prerequisite knowledge; consult the relevant lesson when you cannot independently explain a prerequisite. For the final review, complete the guided and independent labs and assessed project according to their own gates; formative question scores are not project acceptance scores.

### How to attempt each set

1. Read the question and identify the named model, inputs, unit conventions and required output. Write a prediction before consulting answers. For concept and arithmetic questions use closed notes initially; a basic calculator or paper arithmetic is sufficient. For a diagram, draw from a blank page with named endpoints, arrow meanings and scope.
2. For a numerical question, write the formula, substitute units, retain precision until the final rounding, and state what the result bounds. For an evidence question, distinguish what the report says, what follows under assumptions and what remains UNKNOWN. Do not change the given inputs to force a conclusion.
3. Consult the concise key only after committing the attempt. Then compare the worked reasoning. Equivalent clear diagrams and explanations are acceptable. Use the relevant authoritative documentation through the module reference register to check version-specific details; do not execute example configuration commands from a manual.
4. For each error, record the misconception and original attempt in learning-notes. Correct the reasoning, then solve a fresh changed-input question without the key. If that is still guided or incorrect, revisit the lesson and construct another variation. Recompute dependent results instead of copying a number from the first attempt.
5. Record a score only after demonstrating the competency. A 2 means independent correctness plus explanation, not familiarity with a printed solution. Do not award a 2 merely for correcting an answer with help. Recheck both safety and evidence integrity; neither is compensable.

### Scope and notation

- M = master now: independently explain, calculate, draw or trace; I = introductory awareness; D = deferred implementation. The bank assesses M skills and appropriate introductory explanation, not driver implementation or firmware/security configuration.
- B = byte; b = bit; 1 B = 8 b. MB/s and GB/s use decimal powers of ten; KiB and MiB use powers of 1024. `0x` indicates hexadecimal. Rates are one-way where specified; no doubling for duplex unless an aggregate in both directions is explicitly requested.
- An arrow describes the direction of named information or energy, not necessarily a separate physical wire. Label the path, e.g. command, payload, status, IRQ or power. All numerical cases are SYN and calculated results CALC. These are not live observations, hardware performance claims or certification tests.

| Evidence label | Meaning |
|---|---|
| SYN | Assigned fictional input or model trace |
| CALC | Derived result under stated assumptions |
| VENDOR | Genuine published specification, with model and source |
| OBS | Actual authorized learner observation, with scope |
| UNKNOWN | Missing, unsupported or unverified information |
| DOC | Documentation-supported mechanism |

## 2. Mandatory safety contract

All practice questions are paper-only, including address validation, security authorization and electrical arithmetic. No hardware inspection is necessary. The following module-wide safety contract remains applicable.

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

## 3. Topic index and common model

The original question numbering is stable. The changed-input sets `Retake-01` through `Retake-12` are supplementary formative exercises; their labels are distinct from the roadmap reference-register IDs.

| Lesson | Original questions | Retake set | Main competency |
|---|---|---|---|
| [01 — motherboard chipset soc and component connectivity](01-motherboard-chipset-soc-and-component-connectivity.md) | Q01–Q03 | Retake-01 | Topology and shared resources |
| [02 — address data and control buses](02-address-data-and-control-buses.md) | Q04–Q06 | Retake-02 | Address, data and control |
| [03 — pcie lanes generations and bandwidth](03-pcie-lanes-generations-and-bandwidth.md) | Q07–Q09 | Retake-03 | PCIe directional ceilings |
| [04 — usb and device interface basics](04-usb-and-device-interface-basics.md) | Q10–Q12 | Retake-04 | USB data versus power |
| [05 — device controllers and memory mapped io](05-device-controllers-and-memory-mapped-io.md) | Q13–Q15 | Retake-05 | Register semantics and bounds |
| [06 — polling interrupts and interrupt handling intuition](06-polling-interrupts-and-interrupt-handling-intuition.md) | Q16–Q18 | Retake-06 | Completion timing |
| [07 — direct memory access dma and cpu offload](07-direct-memory-access-dma-and-cpu-offload.md) | Q19–Q21 | Retake-07 | DMA paths and mapping |
| [08 — device drivers and device discovery](08-device-drivers-and-device-discovery.md) | Q22–Q24 | Retake-08 | Driver lifecycle evidence |
| [09 — bios uefi post and boot order](09-bios-uefi-post-and-boot-order.md) | Q25–Q27 | Retake-09 | Firmware boot selection |
| [10 — bootloader kernel initialization and system startup](10-bootloader-kernel-initialization-and-system-startup.md) | Q28–Q30 | Retake-10 | Kernel and service startup |
| [11 — secure boot and trusted platform module awareness](11-secure-boot-and-trusted-platform-module-awareness.md) | Q31–Q33 | Retake-11 | Enforcement and evidence |
| [12 — power supply cooling thermal throttling and power states](12-power-supply-cooling-thermal-throttling-and-power-states.md) | Q34–Q36 | Retake-12 | Power, cooling and state categories |

### Common EduIO-v1 contract for Questions 13–21

Review this supplied model, not a real address map. For Question 15 assume a valid DEST/LEN configuration and choose either notification mode explicitly. For Questions 16–17 the device completes at the stipulated time and completion is immediately visible; checks occur exactly at the named timestamps. Count the check at time zero and the successful check. Handler start or successful poll start is the detection boundary, not the end of the CPU work or ACK. The CPU work excludes common setup and result-processing work. No exact ACK timestamp is implied by these questions.

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

Source bytes (hexadecimal, read-only): `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`. Assume identity mapping and coherence only within this fictional model. Each fresh transfer begins from reset and zeroed destination bytes. The whole inclusive destination interval must fit in ordinary RAM; compute it without address wrapping. A valid address in the CPU address space is not necessarily a valid RAM destination. Use symbolic trace labels only; invalid cases are predictions, never requests to a device.

### Calculation conventions supplied for checking after first attempt

For Questions 07–09 use conventional non-FLIT PCIe Gen1–5 encoding-adjusted ceilings: Gen1 2.5 GT/s and Gen2 5 GT/s, both with 8b/10b; Gen3 8 GT/s, Gen4 16 GT/s and Gen5 32 GT/s, with 128b/130b. Multiply the per-lane rate by encoding efficiency and negotiated lanes, then divide by 8 to obtain GB/s in one direction. This excludes further protocol overhead and does not apply unchanged to Gen6 FLIT mode. For USB use the explicitly negotiated raw rate divided by eight, without assuming payload efficiency. The PSU cases assume constant DC output and specified conversion efficiency at that load; no AC electrical measurement is implied. Use these same conventions for the supplementary cases.

## 4. Original formative questions (36)

Answer three questions after each topic. All answers below the divider in Section 6 should remain hidden until you complete your attempt. Drawings can be handwritten or plain text; no specialized software is required.

| Q | Lesson | Practice question |
|---|---|---|
| 01 | 01 | Explain motherboard, chipset, SoC and how an SoC may still require RAM and a board. |
| 02 | 01 | Draw CPU→RAM and CPU→chipset→USB paths, including a distinct power path. |
| 03 | 01 | Two chipset devices demand 2.5 and 3.5 GB/s in one direction over a 5 GB/s modeled uplink. What is known? |
| 04 | 02 | In a toy read from 0x25 returning 0xA0, label address, data and control and draw the directions. |
| 05 | 02 | 10-bit byte-addressed space, 32-bit data path, one transfer per beat at 25 million beats/s. Find addressable size and ideal throughput. |
| 06 | 02 | Why is a PCIe link not three literal parallel address/data/control buses? |
| 07 | 03 | Calculate Gen1 x4 and Gen2 x8 one-way ceilings. |
| 08 | 03 | Calculate Gen3 x8 and Gen4 x4. Compare. |
| 09 | 03 | Endpoint max Gen5 x16, actual Gen4 x4. Which ceiling applies? Why is Gen6 different? |
| 10 | 04 | A Type-C port has no documented data/power specs. What can be inferred? |
| 11 | 04 | Negotiated 10 Gbit/s USB raw ceiling in GB/s; ideal lower time for 5 GB. |
| 12 | 04 | 15 V×3 A contract, actual 2 A constant. Compare max vs modeled actual power. |
| 13 | 05 | Find EduIO LEN address and permission; distinguish it from a RAM destination. |
| 14 | 05 | DEST=0x7FF4 LEN=12; last address and validity? Change LEN to 16. |
| 15 | 05 | Draw STATUS bits and trace reset→START→complete→ACK. Why not access real MMIO? |
| 16 | 06 | Poll at 0,2,4,6 ms; completion 4.5 ms; cost 12 µs/check. Detection delay and CPU cost? |
| 17 | 06 | An IRQ is handled at 4.6 ms for Q16; 35 µs handler. Compare delay/cost. |
| 18 | 06 | Explain one reason polling might be useful and one reason interrupts need not have one event per transfer. |
| 19 | 07 | Draw a DMA read including CPU setup and completion but data directly into authorized RAM. |
| 20 | 07 | Compute ideal lower bound for 8 MiB at 2 GB/s; give two reasons actual time differs. |
| 21 | 07 | Why are CPU virtual and DMA addresses not necessarily equal? Explain IOMMU at awareness level. |
| 22 | 08 | Discovered, bound, initialized, usable: explain each stage. |
| 23 | 08 | Report: device visible, driver not reported. Can you say unbound or broken? |
| 24 | 08 | Compare device firmware and OS driver. Name safe observation and prohibited changes. |
| 25 | 09 | Draw example legacy BIOS vs UEFI PC boot selection. What is POST? |
| 26 | 09 | Entry A missing, B authorized, fallback allowed. Trace expected firmware path. |
| 27 | 09 | Linux EFI directory not visible inside a container. What boot mode is established? |
| 28 | 10 | Draw UEFI Linux/systemd from firmware to user space with optional initramfs. |
| 29 | 10 | Loader starts kernel; root unavailable. Identify reported failure boundary and unknown cause. |
| 30 | 10 | Stages 1.5 s, 0.5 s, 2 s serial, then independent services 2 and 4 s parallel. Ideal total? |
| 31 | 11 | Secure Boot vs measured boot vs TPM vs encryption: explain four roles. |
| 32 | 11 | Image revoked, active enforcing policy. What happens in the modeled attempted launch? |
| 33 | 11 | TPM present and measured boot recorded; no integrity verdict or encryption field. Which claims unsupported? |
| 34 | 12 | 12 V and 4 A constant, 3 hours: W, Wh, kWh? |
| 35 | 12 | 240 W output, 80% efficiency, 600 W rated PSU, 2 h: input, losses, output fraction, energy? |
| 36 | 12 | Distinguish C-, D-, P- and S-state categories. Does a frequency decrease alone establish thermal throttling? |

## 5. Changed-input remediation bank (12 supplementary sets)

Attempt these only after completing and diagnosing errors in the corresponding original set. Each combines a fresh input or report with a concept check. Do not copy the original diagram without adapting it. For a further retake, change the inputs again and verify the result independently using the same method. The expected solutions are separated in Section 8; do not use Case M or the final summative questions as practice retakes.

| Set | Fresh task (SYN) |
|---|---|
| Retake-01 | A modeled PC has a CPU-integrated memory controller, a CPU-direct accelerator and two chipset devices demanding 1.8 and 3.0 GB/s in the same direction over a 4 GB/s uplink. Draw independent branches and a separate power path; calculate aggregate demand, excess and bound; explain why per-device allocation is unknown. |
| Retake-02 | A toy byte-addressed memory has 12 address bits and a 16-bit data path at 40 million beats/s, one transfer per beat. Find capacity and ideal throughput. Draw a write of 0xB7 to byte address 0x3C with request, data and completion directions (a separate 8-bit toy access, not a specified access mode of the 16-bit path). |
| Retake-03 | An endpoint supports Gen5 x8 but is explicitly negotiated at Gen3 x4. Compare its one-way ceiling with a separate Gen4 x2 link. Compute the ideal lower time for 2 decimal GB over the Gen3 path. Explain why endpoint maximum and full-duplex aggregate do not answer this question. |
| Retake-04 | An explicitly negotiated USB rate is 5 Gbit/s; transfer 1.5 decimal GB. A separate 9 V, 3 A contract supplies a modeled constant 1 A load. Calculate raw ceiling, time bound, maximum and modeled load power. What can Type-C shape alone establish? |
| Retake-05 | Under EduIO-v1, check DEST=0x7FF8 with LEN=8 and LEN=16; calculate both inclusive ends and classify. Then assess DEST=0x0212, LEN=4. Identify CMD address, permission and symbolic meaning of ACK; trace the valid case only. |
| Retake-06 | Poll at 0, 1.5, 3.0, 4.5 ms. Completion at 3.2 ms; 18 µs CPU work per check. Interrupt handling begins at 3.28 ms with 42 µs CPU work. Calculate detection delays, poll count and notification work. Explain one condition where polling could be preferable despite this example. |
| Retake-07 | A 24 MiB payload crosses a 6 GB/s device ceiling, a 4 GB/s interconnect and a 3 GB/s memory-path ceiling. Compute the optimistic bound and draw CPU setup, authorized DMA payload and completion. Explain why data visibility and ownership still matter. |
| Retake-08 | A fictional inventory reports storage controller bound, camera explicitly unbound, network driver not reported; a candidate GPU module is listed without active-driver evidence. Classify each driver state and list one conclusion that cannot be drawn. |
| Retake-09 | Essential initialization succeeds. UEFI entry X is missing; Y is rejected by enforcing policy; Z is authorized. This fictional policy allows fallback after missing entries but not after rejected images. Draw the attempted path and terminal boundary. Explain why Z authorization alone is insufficient. |
| Retake-10 | Three non-overlapping startup stages last 1.2, 0.6 and 2.2 s. After root readiness two independent services require 1.5 and 2.5 s. A final readiness task of 0.4 s depends on both. Calculate the ideal total and contrast a serial service schedule; locate a reported root discovery failure in the boot sequence. |
| Retake-11 | Report A says Secure Boot enforcing and loader revoked under the active policy; TPM present, measurements recorded, no verifier verdict, encryption unknown. Report B says only TPM present. Draw three distinct security paths and state permitted conclusions for both. |
| Retake-12 | Fictional PSU delivers 270 W at 90% efficiency, rated 500 W, for 2.5 h. Compute input, loss, load fraction and energy. A reported clock drops from 3 to 2 GHz with no thermal evidence; for a fixed 6 billion cycles calculate both ideal times, and classify the thermal cause and C/D/P/S axes. |

---

**Stop here until your first attempts are recorded.** The remainder of the file contains answers, worked reasoning and retake solutions.

## 6. Original formative answer key

Expected reasoning, not measured results. Short answers are preserved verbatim; Section 7 explains the assumptions and derivations. A correct number alone does not establish competency.

| Q | Expected explanation or result |
|---|---|
| 01 | Board connects/powers components; chipset supplies system I/O/control roles; SoC integrates functional blocks into chip, not necessarily all RAM/storage or power. |
| 02 | RAM via memory controller; USB via chipset/host controller and link in stated PC model; power through conversion/regulation separate from logical data. |
| 03 | Demand 6>5 GB/s, aggregate at most 5 under model; individual rates unknown. |
| 04 | CPU emits address 0x25 and read request; target returns data 0xA0 and completion. |
| 05 | 2^10=1024 B=1 KiB; 32/8=4 B/beat; 4×25e6=100 MB/s. |
| 06 | Address, data, operation represented in protocol transactions; serial lanes and routing, not dedicated parallel bundles. |
| 07 | 2.5×0.8×4/8=1 GB/s; 5×0.8×8/8=4 GB/s. |
| 08 | Both ≈7.877 GB/s; different widths/generations, other limits may differ. |
| 09 | Gen4 x4≈7.877 GB/s before higher-layer overhead; Gen6 PAM4/FLIT/FEC differs, no 128/130 extrapolation. |
| 10 | Connector family only; data rate, USB4/video/PD capability and current contract unknown. |
| 11 | 10/8=1.25 GB/s raw; 5/1.25=4 s ideal lower bound before overhead. |
| 12 | Max 45 W; modeled actual 30 W, not a measurement. |
| 13 | 0x8008, read/write 32-bit word in fictional map; RAM address denotes stored buffer bytes. |
| 14 | 0x7FF4+12−1=0x7FFF valid and aligned; +16−1=0x8003 crosses mapped range, invalid. |
| 15 | bit1 BUSY, bit0 DONE; 0→2→1→0. Actual MMIO may trigger hardware effects; prohibited. |
| 16 | First DONE at 6 ms, 1.5 ms delay; 4×12=48 µs. |
| 17 | 0.1 ms delay, 35 µs handler vs 48 µs checks under model. No universal performance claim. |
| 18 | Dedicated high-rate event loop may prefer polling; coalescing/batching or shared IRQ may alter correspondence. |
| 19 | CPU prepare/map and submit → controller; device→DMA→RAM; event/status→CPU; driver sync/check/ACK then app. |
| 20 | 8×2^20/2e9=0.004194304 s≈4.194 ms; setup, memory/link contention, overhead etc. |
| 21 | Device may use bus/DMA address via translation different from CPU virtual/physical; IOMMU can translate/restrict if configured. |
| 22 | Detect/record; match driver; configure resources; interface usable after successful initialization. |
| 23 | No; known visible, driver state UNKNOWN, no health conclusion. |
| 24 | Firmware runs in/near device, driver in OS; existing inventory only; no install/disable/flash. |
| 25 | Platform checks/init, select target; BIOS example bootstrap from disk MBR; UEFI boot manager selects EFI application. POST platform-specific startup checks. |
| 26 | Try A, missing; try B, accepted if model conditions satisfied; no real action. |
| 27 | No host boot mode established; EFI directory absence in container insufficient. |
| 28 | Firmware→boot manager→loader→kernel, optional early user space→root→real-root init/services; optional handoff boundary. |
| 29 | Root discovery/early OS boundary; cause not established; no firmware diagnosis. |
| 30 | 1.5+0.5+2+max(2,4)=8 s, under stated assumptions. |
| 31 | Authorization; record measurements; protected security operations/registers; confidentiality of data. |
| 32 | Rejected image not executed under stated policy; alternative path depends on policy. |
| 33 | Cannot infer encryption enabled, verified integrity, Secure Boot enabled merely from TPM, or whole-system safety. |
| 34 | 48 W; 144 Wh; 0.144 kWh. |
| 35 | 300 W input, 60 W loss, 40% rated output, 600 Wh=0.6 kWh. |
| 36 | CPU idle/active; device power; active performance; system sleep/working/off. No, lower frequency has multiple possible causes. |

## 7. Worked reasoning and common failure modes

Use the following as feedback, not as a script to memorize. For each topic, compare your own reasoning, not just the final number.

### Lesson 01 — topology (Q01–Q03)

**Q01.** A motherboard is the physical board and interconnection/power distribution platform. A chipset (often a platform controller hub, PCH, in a conventional PC) provides additional I/O functions. A system on a chip (SoC) integrates multiple functional blocks in one chip. It can still rely on external RAM, storage, power regulation, connectors and a board. Integration changes the boundaries, not the need for memory and power. Avoid claiming all modern PCs contain a separate chipset or that every SoC includes all system RAM.

**Q02.** One permissible diagram for the stated PC, not a claim about a specific machine:

```text
CPU / integrated memory controller <--> RAM        (memory requests/data)
CPU <--> chipset <--> USB host controller <--> USB device (I/O traffic)
Power source -> conversion/regulation -> CPU, RAM, chipset, controller (power)
```

The memory and I/O paths are independent logical branches; the USB host controller may be integrated within the chipset. A power arrow is not a bus carrying CPU addresses.

**Q03.** Same-direction aggregate demand = 2.5 + 3.5 = 6 GB/s. The shared capacity is 5 GB/s, so combined demand exceeds it by 1 GB/s. At most 5 GB/s crosses the specified resource in that direction; both demands cannot be satisfied simultaneously at full rate. Arbitration, scheduling and competing traffic are not specified. Neither 2.5 GB/s each nor an exact proportional allocation is justified. This is a capacity argument, not a measurement.

### Lesson 02 — buses and transactions (Q04–Q06)

**Q04.** The target receives the address 0x25 and a READ operation, returns 0xA0 and a conceptual completion. In a byte-addressed toy model this is one byte from the selected location. In actual hardware the request and response may be encoded into transactions rather than separate parallel wires.

```text
CPU -- address 0x25, control READ --> target
CPU <-- data 0xA0, completion ------- target
```

**Q05.** Capacity follows address count, not data-path width. Ten address bits select 2^10 = 1024 byte locations = 1 KiB. Data path 32 bits = 4 B per beat. 25,000,000 beats/s × 4 B/beat = 100,000,000 B/s = 100 MB/s. This assumes one full-width transfer each beat and no overhead or stalls. Do not multiply address count by four in a byte-addressed system; capacity and throughput have different units.

**Q06.** PCIe uses serial point-to-point lanes with protocol transactions containing request type, address where applicable, payload and related fields. The logical address/data/control distinction remains useful; it does not imply three separate physical parallel buses. Do not draw three bundles of parallel wires as the PCIe physical layer.

### Lesson 03 — PCIe (Q07–Q09)

Use the simplified conventional encoding-adjusted ceiling:

$$
B_{\max}=\frac{R\,e\,n}{8}\quad\text{GB/s (one direction)}
$$

Here R is the numeric rate in GT/s per lane, e is the coding efficiency, and n is the negotiated lane count. The division by eight converts the effective bit-rate units to decimal byte-rate units. This convention is for the conventional Gen1–5 cases in the question, not all PCIe modes.

| Q | Substitution | Result (GB/s, one direction) |
|---|---|---:|
| 07 Gen1 x4 | 2.5 × 8/10 × 4 / 8 | 1 |
| 07 Gen2 x8 | 5 × 8/10 × 8 / 8 | 4 |
| 08 Gen3 x8 | 8 × 128/130 × 8 / 8 | 7.876923… |
| 08 Gen4 x4 | 16 × 128/130 × 4 / 8 | 7.876923… |
| 09 Gen4 x4 | 16 × 128/130 × 4 / 8 | 7.876923… |

**Q07–08.** Encoding-adjusted Gen3 x8 and Gen4 x4 have equal modeled ceilings (exactly 512/65 GB/s), not necessarily equal application performance. Width and rate are different properties. Additional packet overhead, controller/memory limits and workload can change delivered throughput.

**Q09.** The explicit negotiated Gen4 x4 is the relevant ceiling, not the Gen5 x16 maximum endpoint capability. PCIe Gen6 uses PAM4 signaling, FLIT-based operation and forward error correction; the conventional 128/130 factor is not a valid substitute for its framing and overhead accounting. Do not multiply by two for bidirectionality or PAM4 again. No Gen6 payload calculation is required.

### Lesson 04 — USB (Q10–Q12)

**Q10.** Connector shape does not establish supported USB protocol, USB4, alternate mode, negotiated rate, cable capability or power contract. The valid conclusion is the connector family; any other missing capability remains UNKNOWN. A manufacturer's port rating is not a measured negotiated link.

**Q11.** 10 Gbit/s ÷ 8 = 1.25 GB/s raw. For 5 decimal GB the optimistic lower time = 5 GB ÷ 1.25 GB/s = 4 s. Overhead and bottlenecks can increase actual time. Do not use GiB for the specified decimal GB.

**Q12.** A 15 V × 3 A contract has a maximum of 45 W under the stated model. Actual modeled constant 2 A at 15 V gives 30 W. The difference is 15 W of contract headroom, not a measured conversion loss or proof of future draw. Data rate cannot be inferred from power.

### Lesson 05 — MMIO (Q13–Q15)

**Q13.** Base 0x8000 + offset 0x0008 = 0x8008. LEN is one read/write aligned 32-bit register, occupying bytes 0x8008–0x800B. Ordinary RAM stores payload bytes; the register describes transfer length. The full word access rule applies to this model, not every device.

**Q14.** DEST=0x7FF4 is four-byte aligned. The inclusive end is DEST+LEN−1. In decimal 0x7FF4=32756. For LEN=12: 32756+11=32767=0x7FFF, valid. For LEN=16: 32756+15=32771=0x8003, invalid because it crosses the end of RAM into the controller resource. Both lengths are permitted individually; the full range is the deciding condition here. Checking only the starting address would miss the invalid case.

**Q15.** Other STATUS bits are zero; bit1=BUSY and bit0=DONE. With valid DEST/LEN and a zeroed buffer:

| Event | BUSY | DONE | STATUS decimal | Pending in polling mode | Pending in IRQ mode |
|---|---:|---:|---:|---|---|
| Reset, then valid setup | 0 | 0 | 0 | no | no |
| START | 1 | 0 | 2 | no | no |
| Device completes | 0 | 1 | 1 | no | yes |
| Confirm completion, ACK | 0 | 0 | 0 | no | no |

On completion only the destination interval receives the first LEN source bytes; ACK does not erase it. STATUS=3 is not a defined reachable state of this contract. Real MMIO reads and writes can trigger hardware actions or fail with incorrect permissions or widths. Do not try them. Device ACK and an interrupt-controller end-of-interrupt operation are not universally identical.

### Lesson 06 — polling and interrupts (Q16–Q18)

**Q16.** Polls at 0, 2 and 4 ms precede completion at 4.5 ms, so the first poll seeing DONE starts at 6 ms. There are four checks, including time zero and the successful check. Detection delay = 6−4.5 = 1.5 ms = 1500 µs. Checking CPU time = 4×12 µs = 48 µs. Neither is the full operation duration. No ACK timestamp follows from these inputs.

**Q17.** IRQ handler begins at 4.6 ms; detection delay = 4.6−4.5 = 0.1 ms = 100 µs. CPU handler work = 35 µs. In this fixture it saves 13 µs of notification work and 1.4 ms of detection delay relative to polling. Both compare the same stipulated completion and exclude common costs. Do not claim that interrupts always improve latency or CPU availability.

**Q18.** Dedicated high-rate polling can avoid repeated notification overhead and reduce detection delay under suitable resource assumptions; polling need not be busy waiting. Interrupt coalescing can group several completions into one notification, and shared interrupt delivery can require identifying the source. An event is not the payload itself. A handler may defer work; actual latency depends on platform scheduling and device policy.

### Lesson 07 — DMA (Q19–Q21)

**Q19.** A device-to-memory DMA read in this model has distinct request, data and notification paths:

```text
CPU/driver -- prepare buffer, mapping, submit --> controller
Device source -- payload --> DMA engine --> interconnect --> authorized RAM
Controller -- completion event or status --> CPU/driver
CPU/driver -- verify, synchronize as required, ACK --> controller
Application <-- validated ready buffer -- RAM (via supported OS interface)
```

The CPU prepares and validates the transfer, arranges permissions/mapping, manages synchronization and handles completion. It does not copy each byte in the DMA path. Real cache visibility and ownership depend on platform and driver contract; coherence is not a substitute for ordering or synchronization.

**Q20.** 8 MiB = 8×1,048,576 = 8,388,608 B. At 2 GB/s = 2,000,000,000 B/s, t = 8,388,608 / 2,000,000,000 s = 0.004194304 s = 4.194304 ms. Setup, contention, packet overhead and device behavior can increase duration. A ceiling is a lower time bound only if the given path is required and its cap applies to the entire payload.

**Q21.** CPU virtual addresses are interpreted through CPU memory-management mechanisms; a DMA address is what the device uses for a mapped buffer. Physical addresses may differ from both. An IOMMU (input/output memory management unit) can translate and restrict device access if configured appropriately. Arbitrary user pointers are not safe device addresses. This is conceptual only; do not attempt mapping or driver programming.

### Lesson 08 — driver lifecycle (Q22–Q24)

**Q22.** Discovery/enumeration detects and records device identity and resources. Matching/binding associates a suitable driver. Initialization prepares resources and device-specific operation. A usable interface is exposed when applicable initialization succeeds. These stages can overlap in real implementations. Even a successful probe or one completed request is not a comprehensive health guarantee.

**Q23.** A visible device establishes that it is represented in the supplied report. A missing driver field establishes neither bound nor unbound; write UNKNOWN. Physical health, reason for missing information and application readiness are not established. Do not replace or reinstall the driver based on omission alone.

**Q24.** Device firmware runs in or close to hardware and supplies device behavior. An OS driver is host-side software mediating operation, lifecycle and access. An existing approved Device Manager category or sanitized `lspci -nnk` field is a possible optional observation route; no tool is needed for this practice. Never install, update, disable, uninstall, flash or rescan hardware for the exercise. If unavailable, use the fictional inventory.

### Lesson 09 — firmware and boot policy (Q25–Q27)

**Q25.** POST means Power-On Self-Test; it refers to platform-specific initialization/checks and need not be a single universal stage. Two illustrative conventional PC routes:

```text
Power/reset -> firmware initializes/checks sufficient hardware -> selection
    legacy BIOS example -> select disk -> MBR bootstrap code -> OS loading
    UEFI example -> boot manager selects entry -> EFI application -> OS loading
```

BIOS and UEFI are firmware environments/interfaces, not operating systems. MBR and GPT are partitioning-related concepts; partition layout alone is not conclusive evidence of actual boot mode. The EFI application is not necessarily a separate loader on every system.

**Q26.** Under the stipulated policy, firmware attempts A, cannot find its image, then tries B. B is authorized and can load/launch if all other requirements hold. This does not alone establish kernel entry or service readiness. If an eligible fallback cannot load, do not invent a successful launch or universal recovery sequence. No real boot order changes.

**Q27.** No host boot mode is established. A container can expose only part of a host's environment, and missing `/sys/firmware/efi` visibility is insufficient to infer legacy BIOS. Do not inspect more sensitive fields or escalate privileges; record UNKNOWN.

### Lesson 10 — OS startup (Q28–Q30)

**Q28.** A typical UEFI Linux/systemd path:

```text
Firmware -> UEFI boot manager -> OS loader
        -> kernel + optional initramfs loaded; handoff
        -> kernel initializes essential resources
        -> optional early user space (initramfs) OR supported direct-root path
        -> real root available -> normal init/systemd -> dependent services
        -> selected ready condition
```

UEFI boot services end at the successful handoff by the appropriate loader/kernel component; supported runtime services may remain available. An initramfs is optional, not a mandatory separate stage on every OS. Drivers and services may initialize concurrently. A login is not evidence of every service's health.

**Q29.** The loader has started the kernel; the first reported failed boundary is root discovery or availability during kernel/early user-space initialization. The underlying reason may involve configuration, devices, access or another dependency, but cannot be established from the report. Do not diagnose failed firmware or broken storage. Record the symptom and safe escalation to owner/IT.

**Q30.** Serial prefix 1.5+0.5+2=4 s. With two independent services both eligible to start after the prefix, both required for readiness and enough resources, their ideal shared elapsed time is max(2,4)=4 s. Total = 4+4=8 s. Adding 2+4 for the parallel block would assume a serial schedule; real contention and dependencies may change timing. This is not a benchmark and does not require rebooting.

### Lesson 11 — security (Q31–Q33)

**Q31.** Secure Boot authorizes covered boot images under policy. Measured boot records evidence about selected components. A TPM supplies protected cryptographic operations, including measurement registers and potentially key protection. Encryption protects confidentiality under its threat model. Their functions complement one another, but none proves total safety. Separate the three paths:

```text
Enforcement: firmware policy -> allow/reject loader -> OS policy for kernel
Measurement: measuring component -> digest -> PCR + separate event record
             TPM evidence + log + trusted policy -> verifier decision
Confidentiality: protected key handling -> encryption -> protected stored data
```

**Q32.** Under the given active enforcing policy, the revoked image is rejected and not executed for that attempted launch. Whether another entry is tried depends on policy. Never test rejection by running untrusted software or altering firmware/security settings.

**Q33.** TPM presence and recorded measurement evidence do not establish an accepted integrity verdict, Secure Boot enforcement, encryption or whole-system safety. A verifier decision and its scope must be explicitly supplied; encryption needs separate evidence. Missing security fields are UNKNOWN, not disabled. Do not collect real PCR values, keys, event logs or recovery material.

### Lesson 12 — power and thermal (Q34–Q36)

**Q34.** Constant DC power P=VI=12 V × 4 A = 48 W. Energy for 3 h = 48×3=144 Wh = 0.144 kWh. In joules: 144×3600=518,400 J. Watts measure power, watt-hours energy. These are arithmetic inputs, not a live electrical experiment.

**Q35.** Efficiency 80% = 0.80. Input=240/0.8=300 W. Conversion loss=300−240=60 W. Rated-output fraction=240/600=0.4=40%. Input energy=300 W×2 h=600 Wh=0.6 kWh; output 480 Wh plus loss 120 Wh gives the same input total. Capacity is not actual draw; efficiency is not rated-output fraction. Do not infer AC real power from a voltage-current product without appropriate conditions.

**Q36.** C-states refer to processor active/idle conditions; D-states to device power; P-states to active performance capabilities; S-states to system working/sleep/soft-off categories where supported. They are separate axes, not a universal ordered scale. A frequency decrease may arise from idle, policy, electrical constraints or thermal limits. Thermal throttling requires supporting evidence (e.g., an explicit model thermal-limit indicator), not one frequency or temperature. No universal thermal threshold is asserted.


## 8. Supplementary retake verification key

Open this section only after attempting Section 5. Each solution specifies the conclusion and its boundaries. To demonstrate transfer, explain the formula or mechanism without reading the solution again.

| Set | Expected calculation or classification |
|---|---|
| Retake-01 | 1.8+3.0=4.8 GB/s demand, 0.8 GB/s excess, aggregate at most 4 GB/s in the stated direction. CPU-direct accelerator does not traverse this specified chipset path. Per-device allocation unknown. |
| Retake-02 | 2^12=4096 B=4 KiB; 16/8=2 B/beat, 2×40,000,000=80 MB/s. Separate toy byte write: CPU sends 0x3C, WRITE and 0xB7; target returns completion. |
| Retake-03 | Gen3 x4 = Gen4 x2 = 256/65≈3.938462 GB/s. 2 GB / (256/65 GB/s) = 0.5078125 s=507.8125 ms. No duplex doubling; use negotiated path. |
| Retake-04 | 5/8=0.625 GB/s raw; 1.5/0.625=2.4 s lower bound. Contract max 27 W, modeled actual 9 W. Shape alone gives connector family. |
| Retake-05 | 0x7FF8+8−1=0x7FFF valid; +16−1=0x8007 invalid. 0x0212 is not divisible by 4, invalid even though its interval ends at 0x0215 inside RAM. CMD=0x800C, write-only full 32-bit word; ACK code 2 after DONE clears event and retains payload. |
| Retake-06 | Four checks; first DONE at 4.5 ms, delay 1.3 ms=1300 µs; cost 72 µs. IRQ delay 0.08 ms=80 µs, work 42 µs. Dedicated high-rate polling can be useful under different conditions. |
| Retake-07 | Required path capped by min(6,4,3)=3 GB/s. 24 MiB=25,165,824 B; lower bound 0.008388608 s=8.388608 ms. CPU maps, submits, validates and synchronizes as required; engine moves payload. |
| Retake-08 | Storage bound; camera unbound; network UNKNOWN; GPU active binding UNKNOWN (candidate is not active evidence). Physical health and application readiness not established. |
| Retake-09 | Attempt X (missing), fallback to Y (rejected), stop at firmware image-authorization boundary. Z is not attempted under this particular policy; no kernel launch established. |
| Retake-10 | Prefix 4 s; parallel block max(1.5,2.5)=2.5 s; final task 0.4 s; total 6.9 s. Serial service alternative 4+1.5+2.5+0.4=8.4 s. Root failure is kernel/early-user-space boundary, cause unknown. |
| Retake-11 | A: reject covered image under enforcing policy; TPM present and measurements recorded, verdict and encryption unknown. B: TPM presence alone; no enforcement, verdict or encryption inference. Neither proves total safety. |
| Retake-12 | Input 270/0.9=300 W, loss 30 W, fraction 270/500=54%, input energy 750 Wh=0.75 kWh, output 675 Wh, loss 75 Wh. Fixed cycles: 6e9/3e9=2 s, 6e9/2e9=3 s. Thermal cause unknown; C processor, D device, P active performance, S system. |

### Retake diagram and trace self-checks

For Retake-01, draw two independent CPU-direct branches to RAM and accelerator and a third branch through the chipset to its two devices. Only the latter demands share the specified uplink. Draw power from conversion/regulation separately. For Retake-02, the separate byte-write transaction must not imply that all 16-bit hardware supports arbitrary partial writes. For Retake-05, the valid eight-byte destination receives `10 20 30 40 50 60 70 80` at 0x7FF8–0x7FFF upon completion; before completion the modeled bytes stay zero, and after ACK they are unchanged. STATUS is 0→2→1→0, with a pending event only after completion in IRQ mode and cleared on ACK. Neither invalid alternative reaches START. Retake-07 has the same control/data separation as Q19, with the 3 GB/s memory path as the model bottleneck. For Retake-11, the measurement and confidentiality paths remain separate from the image rejection branch. Do not convert missing evidence into a negative claim.

## 9. Independent practice record and targeted remediation

The following records are templates. No score, date or observation is assigned by this file. Record the original attempt before reading answers. Copy records into your existing learning workspace or [learning-notes](learning-notes.md); do not alter the frozen teaching file. If a question is not assessed, mark pending rather than scoring it zero.

| Field | Learner entry |
|---|---|
| Date, lesson and question IDs | ___ |
| First attempt (own explanation or diagram location) | ___ |
| Inputs, assumptions, units, evidence label | ___ |
| Expected formula, path or distinction | ___ |
| First-pass score (0/1/2/pending) | ___ |
| Discrepancy and underlying misconception | ___ |
| Corrected reasoning and relevant reference-register ID/section | ___ |
| Fresh retake ID, independently generated result | ___ |
| Retake score and independent explanation evidence | ___ |
| Remaining uncertainty and revisit date | ___ |
| Safety and evidence-integrity status | ___ |

### Progress record (three original questions per topic)

| Lesson | Q1 score | Q2 score | Q3 score | Changed-input retake | Remaining gap |
|---|---|---|---|---|---|
| 01 (Q01–Q03) | pending | pending | pending | pending | ___ |
| 02 (Q04–Q06) | pending | pending | pending | pending | ___ |
| 03 (Q07–Q09) | pending | pending | pending | pending | ___ |
| 04 (Q10–Q12) | pending | pending | pending | pending | ___ |
| 05 (Q13–Q15) | pending | pending | pending | pending | ___ |
| 06 (Q16–Q18) | pending | pending | pending | pending | ___ |
| 07 (Q19–Q21) | pending | pending | pending | pending | ___ |
| 08 (Q22–Q24) | pending | pending | pending | pending | ___ |
| 09 (Q25–Q27) | pending | pending | pending | pending | ___ |
| 10 (Q28–Q30) | pending | pending | pending | pending | ___ |
| 11 (Q31–Q33) | pending | pending | pending | pending | ___ |
| 12 (Q34–Q36) | pending | pending | pending | pending | ___ |

### Misconception-to-revisit map

| Error | Revisit | Independent repair test |
|---|---|---|
| All devices assumed chipset-attached | 01 | Draw a fresh topology with a stated CPU-direct path and unknown interface. |
| Address count multiplied by data width | 02 | Change both widths; explain byte addressing and B/beat separately. |
| Lane maximum, negotiated link and aggregate mixed | 03 | Recompute a changed generation and width in one direction. |
| Connector shape equated with protocol or power | 04 | Classify separate connector, rate and contract evidence. |
| Register address treated as normal RAM or range wraps | 05 | Check both inclusive end and alignment; describe permissions. |
| Detection delay treated as CPU cost or ACK time | 06 | Use a new poll schedule; count the successful check and retain unknown ACK time. |
| DMA drawn through CPU registers or mapping omitted | 07 | Draw three distinct paths and explain CPU responsibilities. |
| Missing driver field treated as unbound | 08 | Classify missing, explicit and candidate-driver evidence. |
| UEFI assumed to launch every entry | 09 | Trace a fresh fallback policy with a failed target. |
| Loader, kernel, root and service failure conflated | 10 | Draw the latest supported boundary and a parallel service calculation. |
| TPM equated with encryption or measured integrity | 11 | Separate enforcement, measurement, key protection and confidentiality. |
| W confused with Wh or thermal cause inferred from frequency | 12 | Recalculate a fresh load/efficiency case and label thermal evidence UNKNOWN. |

### Verification and scoring rules

Use a second method for calculations where useful: decimal-to-hex cross-check for memory ends, multiply the computed transfer duration by the bandwidth to recover payload size, multiply efficiency by input power to recover output, and add output/loss energy to recover input. For diagrams, follow every arrow to its source and destination; explain the arrow without the diagram in front of you. For evidence claims, ask whether the supplied field explicitly supports the conclusion. Record scope and unknowns. Equivalent diagrams with correct boundaries and arrows are acceptable. If you identify a new ambiguity, document it rather than fabricating a precise value.

| Score | Criterion |
|---|---|
| 0 | Attempted but incorrect or unable to explain |
| 1 | Partially correct, guided or reliant on key |
| 2 | Independently correct, with mechanism, assumptions and units explained |
| Pending | Not yet attempted or insufficient evidence to score |

There are 36 original practice questions. If you choose to track a total, its maximum is 72, but it is only a formative learning indicator. Do not use a numerical average as the final mastery gate. Record individual weak topics and demonstrate them again independently; a score of 1 on a critical safety or technical distinction cannot be compensated by stronger arithmetic elsewhere. Safety violations and evidence-integrity violations are separate vetoes. Stop unsafe work, record the issue honestly, seek authorized guidance if necessary and complete an equivalent safe fresh paper task. Do not erase the initial discrepancy or relabel copied work as independent.

## 10. Completion and handoff

Complete each original set after its lesson; retain an initial attempt and corrected explanation. For incorrect or guided responses, use the corresponding retake set or a further fresh variation and record independent evidence. Revisit after 1–3 days and before module 19 as relevant. Follow the existing sequence through [laboratory governance](Labs/README.md), [guided lab](Labs/01-draw-device-io-and-boot-sequence-guided-lab.md), [independent lab](Labs/02-independent-practice-and-evidence.md), [project governance](Projects/README.md), [project brief](Projects/01-draw-device-io-and-boot-sequence.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md). The assessed project requires its own AC01–AC12 gate. This bank is not the module's summative assessment and does not replace it.

Proceed to [module review and mastery check](module-review-and-mastery-check.md) only under that file's admission requirements. The separate summative knowledge questions and fresh Case M are reserved for final independent assessment; no answer key or new mastery result is supplied here. Keep all learner-specific outcomes pending until actually demonstrated.
