# Device I/O and Boot Sequence Architecture Investigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `Projects/01-draw-device-io-and-boot-sequence.md`  
**Version:** 1.0 — assessed project brief, not a completed learner report

## 1. Engineering assignment

A fictional infrastructure team needs a beginner-friendly, technically defensible explanation of a desktop computer with a GPU, two storage paths, a chipset-connected device controller and network I/O. Your task is to produce a static architecture investigation: show what connects to what, how data and notifications travel, what can limit transfer rates, how startup progresses or stops, which trust claims are supported, and how power and heat affect operation. The team must be able to reproduce every calculation and reconstruct every diagram without having the theory lessons open.

The deliverable is an engineering report comprising annotated diagrams, calculations, event traces, evidence classifications and written defense. No real machine is to be built, modified, booted, benchmarked or deployed. All required facts are assigned in Case P. The project integrates the twelve lessons; it is not a new driver, firmware, security or electrical-engineering implementation course. Use G and I only as prior learning; do not submit their diagrams or answers as P. Case M is reserved for the final independent module assessment.

**Effort:** 5–8 focused hours, excluding remediation, not a deadline. Paper or an existing local Markdown editor is sufficient. No special hardware, new tools, external accounts, external datasets, programming or privileged operations are necessary. The project assesses foundational architectural reasoning, not professional production competence.

### 1.1 Navigation and prerequisites

Read [project README](README.md) before starting, retain evidence in [learning notes](../learning-notes.md) or the authorized existing workspace, and use [project acceptance criteria](project-acceptance-criteria.md) for the final scoring process. The [module README](../README.md) governs scope; [laboratory README](../Labs/README.md) governs observation and evidence. Complete [guided lab G](../Labs/01-draw-device-io-and-boot-sequence-guided-lab.md) and [independent lab I](../Labs/02-independent-practice-and-evidence.md), including the guided independent redraw and all five independent lab domains at score 2. Earlier modules 00–06 require independent prerequisite evidence. A file being present or read does not establish learner competence.

| Lesson | Required independent project ability |
|---|---|
| [01](../01-motherboard-chipset-soc-and-component-connectivity.md) | Distinguish CPU-direct, chipset and SoC paths. |
| [02](../02-address-data-and-control-buses.md) | Name control, address and data directions. |
| [03](../03-pcie-lanes-generations-and-bandwidth.md) | Derive directional encoding-adjusted ceilings. |
| [04](../04-usb-and-device-interface-basics.md) | Separate connector, negotiated rate and power contract. |
| [05](../05-device-controllers-and-memory-mapped-io.md) | Decode register map and validate buffer bounds. |
| [06](../06-polling-interrupts-and-interrupt-handling-intuition.md) | Trace completion and calculate notification work and delay. |
| [07](../07-direct-memory-access-dma-and-cpu-offload.md) | Separate DMA data path, CPU setup and synchronization. |
| [08](../08-device-drivers-and-device-discovery.md) | Interpret discovery, binding, initialization and operation. |
| [09](../09-bios-uefi-post-and-boot-order.md) | Distinguish initialization, selection and authorization. |
| [10](../10-bootloader-kernel-initialization-and-system-startup.md) | Explain loader, kernel, optional early user space, root and services. |
| [11](../11-secure-boot-and-trusted-platform-module-awareness.md) | Distinguish enforcement, measurement, protected keys and encryption. |
| [12](../12-power-supply-cooling-thermal-throttling-and-power-states.md) | Compute power and energy and reason about thermal evidence and state families. |

Record actual prerequisite evidence before starting: module gates 00–06, twelve theory outcomes, guided redraw, five I domains, both lab evidence records, admission check and mode. If not satisfied, remediate and retest. M (master now) means independent correct explanation, calculation or trace; I (introductory) means purpose and limitations; D (deferred) is not a gate. Safety is M. Do not implement introductory or deferred mechanisms.

### 1.2 Workflow and time budget

| Session | Milestones | Suggested focused time |
|---|---|---:|
| A | P0–P2: scope, topology and links | 1–1.5 h |
| B | P3–P6: map, data paths, traces and lifecycle | 1.5–2.5 h |
| C | P7–P9: boot, trust, power and heat | 1.5–2 h |
| D | P10–P11: report, verification and defense | 1–2 h |
| Total | All milestones | 5–8 h |

Write the initial predictions before consulting the key in section 7 or the expected results in the acceptance rubric. The original supplied fixture itself states a few expected bounds; independently derive them rather than merely transcribing them. If the rubric file is not yet developed, use this brief to plan but do not declare final acceptance. Mark each evidence artifact with case, revision, actual completion date, assumptions and status. A suggested session boundary is not a required stopwatch measurement.

## 2. Safety and evidence contract

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

Use only pen/paper or an existing local editor, calculator, and relevant descriptive official documentation. A separately authorized observation is optional, never substitutes for Case P and must be recorded separately, not merged into the synthetic topology. Do not reproduce the rejection case by loading untrusted software, examine real security keys, generate interrupts, access raw addresses or measure electrical rails. The paper route needs no device access at all. If an observation is unsafe, unavailable or not authorized, mark UNKNOWN and continue with P. Follow the stop and escalation procedure in the lab README; do not attempt repair. All required project outputs can be produced offline from the assigned inputs and previously studied reference material. Reference reading is permitted without new accounts or uploading device data.

### 2.1 Evidence and notation

| Label | Meaning | Example of correct use |
|---|---|---|
| SYN | Assigned fictional input or paper model | Case P link and boot policy |
| CALC | Derived result under stated assumptions | Computed link ceiling or buffer end |
| VENDOR | Genuine manufacturer specification for an identified model | Separate documented component capability, not Case P |
| OBS | Actual authorized learner observation | Optional redacted field from an existing status view |
| UNKNOWN | Not supplied, not observable or not verified | Network driver binding and encryption |
| DOC | Reference-supported mechanism | DMA mapping and UEFI boot manager roles |

Do not relabel a simulation as OBS, or an assumed topology as VENDOR. CPU = central processing unit; GPU = graphics processing unit; RAM = random-access memory; SoC = system on a chip; PCH = platform controller hub (use as a conceptual chipset label here); NIC = network interface controller; PCIe = Peripheral Component Interconnect Express; NVMe = Non-Volatile Memory Express; USB = Universal Serial Bus; PD = Power Delivery; MMIO = memory-mapped input/output; DMA = direct memory access; IRQ = interrupt request; IOMMU = input/output memory management unit; UEFI = Unified Extensible Firmware Interface; OS = operating system; TPM = Trusted Platform Module; PCR = Platform Configuration Register; PSU = power supply unit; ACPI = Advanced Configuration and Power Interface. Expand any extra abbreviation on first use in your report.

Use `B` for bytes, `b` for bits, 1 B = 8 bits, GB/s and MB/s decimal, MiB binary (1 MiB = 2^20 B), `0x` for hexadecimal. Record precise units and round only at the end. Every diagram must have a title, scope (SYN or DOC conceptual), named endpoints, labels for control/address, data, event, power, heat or trust, and meaningful direction. A double arrow denotes two-way communication, not a measured simultaneous rate. For unknown edges, use a dashed line with an explicit label; do not guess a bus protocol, wiring or link capacity. Use one directional boundary per bandwidth calculation.

## 3. Assigned inputs — Case P (read before prediction)

The following original model is the controlling input. Boot paths P1 and P2 are two separate runs; do not confuse those labels with implementation milestones P1 and P2. Reset the controller before each notification route or variation. No result from G or I may be carried over without justification.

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

The USB host/device path is specified, but the host controller's attachment to CPU versus chipset is not explicitly given. Mark it UNKNOWN; do not add its raw rate to the storage B/NIC uplink demand. The protocols, individual link rates and achieved throughput of storage B and NIC are not given; the shared ceiling and same-direction demands are given. GPU maximum and port maximum are capabilities, not actual negotiated values. Firmware storage, PSU/regulator connections and thermal path can be drawn as generic functional insets, not an exact physical schematic. Do not invent a motherboard model, storage B protocol, cable identifier, device health, TPM verdict, active ACPI state, boot time or ACK timestamp. The 64 MiB hypothetical transfer is a separate performance exercise, not a legal EduIO transfer length.

### 3.1 Original controller contract

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

Read-only source bytes (hexadecimal, in transfer order): `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`. The paper model uses identity address mapping and a coherent buffer; the transfer is modeled as atomic at completion. Do not infer these properties for real devices. The real driver is responsible for valid DMA mappings and permissions, cache and ordering requirements, ownership and completion. Polling mode has no pending interrupt; IRQ mode raises one pending event on completion; no separate IRQ configuration register exists. Time zero denotes START accepted before the first status observation. For both modes, ACK follows confirmation; its exact time is unspecified. Keep the buffer unavailable to the consumer until completion and validation/synchronization, then ACK and expose the result in your trace. A status read is harmless only in this teaching model. Invalid cases are rejected on paper before START; no invented register error behavior.

## 4. Functional requirements and implementation milestones

The original milestone contract is reproduced below. The numbered worksheets after it explain how to produce independent evidence. Use the milestone P0–P11 identifiers as stable report sections; use Boot-P1 and Boot-P2 for the two startup diagrams.

| Milestone | Implementation procedure | Verification |
|---|---|---|
| P0 Scope | Write objective, model assumptions, safety checklist, input table with synthetic vs actual classification | Case P matches inputs; no made-up inventory |
| P1 Connectivity | Draw PC topology: CPU, RAM, direct GPU and storage A, shared chipset link, storage B, NIC, EduIO, USB host/device, firmware and separate power/heat paths. Provide small SoC comparison from lesson 01, labeled generic. | Trace each device to CPU/RAM, distinguish direct vs shared; all unknowns explicit |
| P2 Link budget | Calculate GPU and storage A one-way ceilings, shared-path demand vs ceiling, USB raw throughput and separate PD maximum. Calculate 2 GB USB lower-bound time. | Show exact formulas, generation/encoding/width, units and direction; distinguish observed capability, negotiated in model, and achieved unknown |
| P3 Control map | Draw fictional RAM and four 32-bit MMIO registers with offsets, access, states; compute valid P range and P-bad invalid range. | No invalid operation; all addresses and lengths match contract |
| P4 Device I/O diagrams | Draw separate complete polling and interrupt/DMA sequences, with CPU setup, model mapping/sync, controller, memory buffer, event/driver and ACK. Include status timeline and payload bytes. | Two independent traces; byte interval and state/pending values match; no CPU copy of each DMA data unit |
| P5 Timing/offload | Compute polling/IRQ detection delay and CPU work from P. Compute 64 MiB transfer lower bound. Compare with CPU involvement trade-offs, not universal speed gain. | Explain shared path, setup overhead and difference between notification vs completion/durability |
| P6 Device lifecycle | Interpret inventory, show discovery, binding, initialization, usable state. Add explicit UNKNOWN for network driver. | Correctly distinguish discovered, bound, initialized and functioning |
| P7 Boot diagrams | Draw successful path P1 and rejection path P2. Include firmware checks, policy, loader authorization, boot services handoff, kernel/early user space, root, service readiness only if reached. | P2 stops before rejected loader, no kernel or services claimed. Explicit model fallback assumption. |
| P8 Trust diagram | Distinguish enforcement, measured boot evidence, TPM and encryption. Show absence of verdict and unknown encryption; describe authorized escalation for failure, no remediation instructions. | No security guarantee or unsupported inference |
| P9 Power/thermal | Compute output fraction, input/losses, energy; draw cooling path and power-state families. Interpret explicit thermal flag and compare ideal same-work frequency ratio. | W vs Wh correct; no threshold generalized; no stress or adjustment |
| P10 Report | Package annotated diagrams and worksheets; cite primary documentation, explain trade-offs, known/unknown evidence and downstream GPU/OS relevance. | Reviewer can reproduce all calculations and reconstruct flows from supplied inputs |
| P11 Validate | Run acceptance rubric on first draft, compare key only after predictions, record corrections and rerun; independently explain a changed link or buffer case. | All critical criteria at 2 and both vetoes clear; no false observed results |

### P0 — Scope, provenance and safety

Write a short project objective in your own words, then copy the Case P input table with SYN labels. Identify source and model version (Case P from roadmap section 6.3; EduIO-v1 from section 4.5), purpose, boundaries, chosen paper or Markdown mode, actual date and evidence location. Record known versus unknown at every relevant layer. A good scope statement explains that the report concerns a specified fictional machine and cannot establish a real machine's throughput, physical wiring, health, security or energy consumption.

| Scope item | Your declaration / evidence locator |
|---|---|
| Purpose and audience | — |
| Input provenance, model version, revision/date | — |
| Prior lab gates and independent evidence | — |
| Chosen working mode and safe toolset | — |
| Five prohibited actions and safe alternatives | — |
| Optional observation (none is acceptable) | — |
| Unknown fields and assumptions register | — |

Before moving on, explain why an official motherboard manual might support a mechanism but cannot provide the fictional P values. Explain why the project needs no real boot changes. Record safety and evidence status as pending until you actually review the completed work.

### P1 — Connectivity and generic SoC comparison

Draw **P-TOP** (PC topology). Place CPU, RAM, direct GPU and storage A, separate chipset and shared uplink, storage B, NIC, EduIO, USB host and peripheral, firmware and power/heat inset. Draw independent direct edges from CPU/root complex to GPU and storage A, rather than a serial chain through RAM or the chipset. Use the generic CPU memory subsystem label for CPU/RAM, and name the chipset uplink direction for the budget. For storage B/NIC, identify both demands as sharing the same directional boundary. Trace EduIO payload toward RAM through the chipset and CPU memory subsystem; its detailed link protocol is not given. The RAM bus is not a PCIe link. Draw the USB host/device edge and mark upstream attachment unknown. Firmware is execution/boot infrastructure, not another runtime payload lane; indicate a conceptual boot-access relationship, not a claimed board connection. Draw power and heat as separate axes.

Draw **P-SOC** (DOC conceptual comparison), with a box representing an integrated SoC containing CPU, graphics, memory controller and I/O controller(s), external RAM and an example external device. Do not copy I's exact rates or assert all SoCs integrate the same components. Explain what integration changes and what it does not: external communication still needs interfaces, and SoC status does not imply a specific boot firmware or absence of every external controller. Explain why the PC diagram may contain a distinct chipset whereas the illustrative SoC groups functions in one chip.

| Node or edge to verify | Relationship / direction you drew | Given, generic or unknown? | Evidence ID |
|---|---|---|---|
| CPU–RAM | — | — | — |
| GPU root port | — | — | — |
| Storage A root port | — | — | — |
| CPU–chipset shared uplink | — | — | — |
| Storage B–chipset | — | — | — |
| NIC–chipset | — | — | — |
| EduIO–chipset | — | — | — |
| USB host–cable–device | — | — | — |
| USB host upstream placement | — | — | — |
| Firmware conceptual access | — | — | — |
| Power and heat axes | — | — | — |
| SoC integration comparison | — | — | — |

Test the diagram by following data from storage A to RAM and storage B to RAM independently. Explain which crosses the shared 6 GB/s boundary. Trace the GPU path separately; do not label the chipset ceiling as a GPU ceiling. A reviewer should be able to find all nodes and reconstruct all paths from your legend. No board-specific assumption without evidence.

### P2 — PCIe and USB link budget

First distinguish endpoint capability, port capability and actual negotiated setting. For the conventional Gen3 and Gen4 non-FLIT links in P, use 8 and 16 GT/s per lane respectively, 128b/130b encoding and one bit per transfer on these generations. The one-direction encoding-adjusted ceiling in decimal GB/s is:

$$
B_{\mathrm{PCIe}} = \frac{R\,(128/130)\,n}{8}
$$

Here R is the numerical rate in GT/s per lane and n the negotiated lane count. Do not multiply by two for full duplex, treat GT/s as GB/s, or use the maximum supported lane count in place of the negotiated one. Encoding adjustment is not full protocol payload efficiency. The shared uplink ceiling is a supplied model value rather than a PCIe calculation. Sum only same-direction demands crossing that boundary. If their sum exceeds the ceiling, you may derive aggregate contention and excess demand, not a per-device allocation or achieved performance. Use the stipulated actual USB bit rate, divide by eight for its raw byte-rate ceiling, then divide 2 decimal GB by that ceiling for the ideal lower time bound. PD maximum is voltage times maximum current under the given contract. Actual draw is UNKNOWN. Do not add USB power to the whole-machine DC output without a defined energy boundary.

| Path | Endpoint/host/cable capability | Negotiated setting / supplied demand | Encoding / units | Formula and result | Limitation |
|---|---|---|---|---|---|
| GPU | — | — | — | — | — |
| Storage A | — | — | — | — | — |
| Storage B | — | — | — | — | — |
| NIC | — | — | — | — | — |
| Shared chipset uplink | — | — | — | — | — |
| USB | — | — | — | — | — |
| USB 2 GB transfer | — | — | — | — | — |
| Separate PD maximum | — | — | — | — | — |

Recompute PCIe values using exact fractions or decimal bit/s first, then convert to GB/s. For USB, repeat using bytes and seconds rather than mixed units. Write the exact numerator and denominator before rounding. Explain why a benchmark could show lower throughput due to packet/protocol overhead, flow control, storage, memory, software and competition. Do not claim any measured performance or infer that the 3 GB/s hypothetical DMA path is the chipset uplink.

### P3 — Fictional MMIO map and boundary validation

Draw **P-MAP** covering the complete 16-bit byte-addressable space. Distinguish RAM, device register resource and unassigned space. Expand each register into its four consecutive byte addresses; annotate start address, base+offset, access direction, allowed values and state semantics. Check full-word aligned access only; no executable instructions. Use separate labels for DEST as a register address and the destination value stored in it. The inclusive end of a buffer is `D + L − 1`, calculated without address wrapping. A valid buffer must have an allowed length, nonnegative four-byte-aligned base and every byte within RAM. The controller's register resource is not an extension of RAM. The register has a 32-bit field but the model does not authorize arbitrary 32-bit addresses.

| Register | Offset | Base + offset | Four-byte range | Permission / semantics |
|---|---|---|---|---|
| STATUS | — | — | — | — |
| DEST | — | — | — | — |
| LEN | — | — | — | — |
| CMD | — | — | — | — |

| Buffer case | D (hex) | L (B) | D mod 4 | Inclusive end (hex) | Full interval contained? | Valid / reason |
|---|---|---:|---|---|---|---|
| P valid | 0x7FF0 | 16 | — | — | — | — |
| P-bad | 0x7FF4 | 16 | — | — | — | — |
| Independent variation | 0x7FF8 | 8 | — | — | — | — |

For each interval, independently count bytes by converting endpoints to decimal and taking `end − start + 1`. In P-bad identify the first address outside RAM and why even an aligned base and permitted length are insufficient. Do not trace a START on the invalid case. Label any unassigned address as invalid/unassigned in this fictional model, not proof of how a real system decodes it.

### P4 — Two complete device I/O paths and event tables

Create **P-IO-POLL** and **P-IO-IRQ** independently. In each show application request to driver, CPU setup (validate buffer, prepare identity-mapped/coherent model destination, configure DEST/LEN, submit START), controller and read-only source, DMA payload through chipset and CPU memory subsystem to RAM, status/event notification, validation/synchronization, ACK and application consumption. Use distinct control, payload and notification arrows. In polling, CPU checks STATUS on the supplied schedule; in IRQ mode, CPU may run other work or sleep and notification is delivered through platform interrupt routing to an OS handler. Do not draw DMA payload through CPU registers. Actual IRQ acknowledgement, EOI, caching, DMA mapping and memory ordering are architecture-specific. The fictional ACK changes completion state, not buffer data. Label the modeled pending event separately from CPU delivery and handler entry.

For each run start at reset, with destination bytes zero, no pending event, status idle. Record one row for configuration and START, each busy poll where applicable, device completion, detection, validation and ACK. For IRQ, record other work as an abstract interval; do not invent exact schedule or completion time for common processing. The following templates are intentionally blank except for event names and supplied times. Fill status, pending flag, byte values (or a defined reference to an explicit byte row) and readiness. Use all 16 byte positions, not just a checksum.

| Polling event | Supplied timing | STATUS | Pending IRQ | Buffer bytes / row ID | Consumer ready? |
|---|---|---|---|---|---|
| Reset | Before START | — | — | — | — |
| Configure | Before START | — | — | — | — |
| START | 0 ms | — | — | — | — |
| Poll | 0 ms | — | — | — | — |
| Poll | 1.5 ms | — | — | — | — |
| Poll | 3.0 ms | — | — | — | — |
| Completion | 4.2 ms | — | — | — | — |
| Poll | 4.5 ms | — | — | — | — |
| Validate / synchronize | After DONE observed | — | — | — | — |
| ACK | After validation; exact time UNKNOWN | — | — | — | — |

| IRQ event | Supplied timing | STATUS | Pending IRQ | Buffer bytes / row ID | Consumer ready? |
|---|---|---|---|---|---|
| Reset | Before START | — | — | — | — |
| Configure | Before START | — | — | — | — |
| START | 0 ms | — | — | — | — |
| Other CPU work or waiting | Before completion | — | — | — | — |
| Completion | 4.2 ms | — | — | — | — |
| Handler / check DONE | 4.25 ms | — | — | — | — |
| Validate / synchronize | After DONE observed | — | — | — | — |
| ACK | After validation; exact time UNKNOWN | — | — | — | — |

| Byte offset (hex) | Destination (hex) | Reset | Completed polling | Completed IRQ | After ACK (both) |
|---|---|---|---|---|---|
| 00 | — | — | — | — | — |
| 01 | — | — | — | — | — |
| 02 | — | — | — | — | — |
| 03 | — | — | — | — | — |
| 04 | — | — | — | — | — |
| 05 | — | — | — | — | — |
| 06 | — | — | — | — | — |
| 07 | — | — | — | — | — |
| 08 | — | — | — | — | — |
| 09 | — | — | — | — | — |
| 0A | — | — | — | — | — |
| 0B | — | — | — | — | — |
| 0C | — | — | — | — | — |
| 0D | — | — | — | — | — |
| 0E | — | — | — | — | — |
| 0F | — | — | — | — | — |

Compare each result to the specified source sequence, and confirm the source and every modeled RAM byte outside the valid interval are unchanged. Because the valid interval ends at the RAM boundary, the immediately following address is a device resource, not a RAM byte; do not read or write it. There is no evidence of an actual hardware transfer. Explain why setting BUSY does not mean data is ready, and why a valid ACK does not erase payload. If your diagrams have no application/driver relationship, or confuse the device's completion event with OS handler work, redraw them before continuing.

### P5 — Timing and CPU offload

Use microseconds for the CPU costs and milliseconds for event timestamps. Compute the polling detection delay as the first DONE observation time minus actual synthetic completion time. Include the initial check at t=0 in the count. CPU checking cost equals count times per-check cost. IRQ detection delay is handler notification start minus device completion, not the handler finish or ACK time. Use 35 µs as the given handler CPU work, excluding common setup and processing. Never add CPU cost to the elapsed detection delay to assert the exact ACK time; neither route specifies that timestamp. Compute the ideal 64 MiB transfer lower bound by converting to bytes and using the given 3 GB/s path ceiling in B/s. It does not follow from the EduIO trace timing or represent a 64 MiB command to EduIO.

| Quantity | Polling | Interrupt |
|---|---|---|
| Device completion time | — | — |
| Detection time | — | — |
| Detection delay, ms and µs | — | — |
| Number of scheduled checks through detection | — | Not applicable |
| CPU notification work, µs | — | — |
| Exact ACK time | — | — |
| Final bytes and STATUS equivalence | — | — |

| Transfer bound item | Your independent calculation |
|---|---|
| Size in MiB and bytes | — |
| Ceiling in GB/s and B/s | — |
| Ideal lower bound in seconds and milliseconds | — |
| Assumptions and omitted costs | — |

Compare polling and IRQ for P only, then describe one dense workload where batch polling may be beneficial and one sparse workload where interrupts may reduce repeated checks. Explain four remaining CPU responsibilities: setup, permission/mapping, synchronization/ownership, completion/error handling. Distinguish completion into RAM from persistence on a storage device (module 06). A lower notification cost does not establish a universal faster transfer; DMA itself uses memory/interconnect resources and setup can dominate small requests. Explain why a device-visible DMA address need not be a CPU virtual pointer, and why an IOMMU is helpful only with appropriate isolation/configuration.

### P6 — Device lifecycle and evidence interpretation

Draw **P-LIFE**: discovery/enumeration → OS device representation → matching/binding → initialization/probe → usable interface if successful → authorized application operation. Use conditional failure branches rather than claiming every discovered device works. Some OS implementations combine matching and probe; the conceptual order distinguishes responsibilities, not a mandatory sequence of every kernel callback. Identify firmware code separately from the OS driver. Match each inventory field to what it actually supports.

| Function | Supplied driver evidence | Supported conclusion | Unknown or unsupported inference | Safe next reasoning step |
|---|---|---|---|---|
| Storage A | Bound | — | — | — |
| EduIO | Bound | — | — | — |
| Network | Discovered; not reported | — | — | — |
| USB device | Class driver bound | — | — | — |
| GPU | Driver not specified | — | — | — |
| Storage B | Driver not specified | — | — | — |

Explain why a missing report is not an explicit unbound state and why binding is not a device-health certificate. Keep the Case P functional controller trace separate from an actual operating system inventory. If an accelerator runtime cannot use a device, possible boundaries include driver support, initialization, permissions and runtime compatibility; no specific cause is established without evidence. Do not reinstall, disable, rescan, change or test drivers. An authorized support matrix or selected normal-use error evidence may support a later diagnosis; this project does not require it.

### P7 — Boot paths: success and rejection

Draw **Boot-P1** and **Boot-P2** separately. In the success case, show power/reset → firmware checks and enough initialization → boot manager applies policy → authorized primary EFI image → loader verifies kernel under stated OS policy → kernel and optional initramfs → root available → real-root services ready. Indicate the successful UEFI boot-services termination boundary at the applicable loader/kernel handoff; supported runtime services may remain. The fixture does not identify an exact loader product or OS distribution, so do not assume GRUB or systemd merely because G uses them. Use generic labels and mark an optional initramfs path without claiming all OSs need it.

For rejection, show the same firmware preparation and the attempted image check; stop before execution of the revoked loader. No eligible fallback is stipulated. Mark kernel, root and services as not reached in this run; do not infer their condition. Add a conceptual escalation terminal (authorized owner/IT, no action instructions), not an automatic fallback or security bypass. Separate image loading/authorization from executing the image. The model does not specify exact firmware recovery behavior outside these branches. There is no timing evidence for either run.

| Checkpoint | Boot-P1: evidence and state | Boot-P2: evidence and state |
|---|---|---|
| Power/reset and sufficient firmware initialization | — | — |
| Selected primary boot entry | — | — |
| Authorization decision | — | — |
| Loader execution | — | — |
| Kernel verification and entry | — | — |
| Boot services handoff | — | — |
| Optional early user space | — | — |
| Real root filesystem | — | — |
| Required services | — | — |
| Terminal boundary and known/unknown | — | — |

For each stage write one input and one output. Explain how an accepted image differs from a completed OS startup, and how a missing root after kernel entry differs from P2's firmware authorization failure. Draw only authorized branches; a successful firmware decision is insufficient to infer application readiness without the later explicit fixture evidence. Do not obtain real boot logs or enter firmware setup.

### P8 — Trust architecture and bounded claims

Draw **P-TRUST** with three labeled paths: enforcement (firmware trust policy to covered image authorization, loader's OS policy to kernel); measurement (measuring component → digest → TPM PCR plus separate event log → verifier's scoped decision if supplied); confidentiality (protected key handling may involve TPM → encryption system → stored-data protection under assumptions). The trusted key and revocation mechanism is conceptual; no actual key data or cryptographic implementation is requested. Show P2 rejection as a branch off enforcement. Do not draw measured boot as automatically blocking the rejected image or treating TPM presence as disk encryption. P1 has selected measurement evidence but no verifier verdict. P2 measurement details are not supplied. Do not conclude complete security from acceptance, signature or TPM.

| Security evidence | P1 | P2 | What it establishes | What it does not establish |
|---|---|---|---|---|
| Secure Boot enforcement | — | — | — | — |
| Image authorization / revocation | — | — | — | — |
| OS kernel verification | — | — | — | — |
| TPM presence | — | — | — | — |
| Selected measurement record | — | — | — | — |
| Verifier integrity verdict | — | — | — | — |
| Encryption state | — | — | — | — |

Explain how a verifier would need trusted policy/reference evidence and appropriate freshness to evaluate measurements, not merely their presence. State why boot security contributes to trustworthy AI host provisioning but cannot replace application authorization, model safety, data governance or workload isolation. Record escalation in conceptual terms only.

### P9 — Power, thermal and state families

Draw **P-HEAT** with separate power supply/conversion, board regulation and component loads; thermal path from chip/package through thermal interface and heatsink or heat exchanger to environment; sensor→policy→power/frequency adjustment feedback. These are generic functional paths, not wiring diagrams. Mark modeled DC output, rated output and efficiency as different fields. For constant modeled output and efficiency, derive input power, conversion loss and input energy, and verify energy balance. Use watts for power, hours for duration, watt-hours/kWh for energy. Do not infer AC real power from voltage × current alone. Contract maximum for USB is not an additional measured load. State actual wall consumption, thermal limits, fan settings and cooling performance unknown.

$$
\eta=P_{\mathrm{out}}/P_{\mathrm{in}},\quad P_{\mathrm{in}}=P_{\mathrm{out}}/\eta,\quad P_{\mathrm{loss}}=P_{\mathrm{in}}-P_{\mathrm{out}}
$$

$$
E_{\mathrm{in}}=P_{\mathrm{in}}\,t,\qquad L=P_{\mathrm{out}}/P_{\mathrm{rated}}
$$

| Item | Given inputs / formula | Your result and units | Independent check |
|---|---|---|---|
| Rated-output load fraction | — | — | — |
| Input power | — | — | — |
| Conversion loss | — | — | — |
| Input energy | — | — | — |
| DC output energy | — | — | — |
| Conversion-loss energy | — | — | — |
| Energy balance | — | — | — |
| Ideal fixed-cycle time ratio | — | — | — |

Use the later explicitly asserted thermal-limit indicator as evidence of thermal throttling in the synthetic report. A temperature value alone or a lower frequency is insufficient to diagnose throttling in a real system. Assume an identical cycle count N solely for the ideal comparison. With clock rates f_early and f_late, t=N/f; t_late/t_early=f_early/f_late. Explain why changed workload, memory and interconnect stalls, frequency variation and architecture can invalidate a real-workload speed ratio. Do not perform load tests.

Add **P-STATE** inset: global/system G and S states; processor C idle/execution; device D states; active performance P-states. State that these are distinct families, with S0/G0 working, C0 executing, D0 on and supported performance levels applying within active states; sleep/idle support depends on platform. Do not assign a particular state to P unless given, or claim that shutdown is safe for opening electrical hardware. Explain one latency/energy trade-off and one reliability consideration. For AI infrastructure, relate power and time to energy per successful request only if the workload and success counts are available; P supplies no such counts.

### P10 — Assemble a reproducible engineering report

Use the existing project document or authorized evidence workspace, not a new curriculum directory. Label diagrams and tables with stable evidence IDs (e.g., P-TOP, P-CALC-02). Include an executive summary written after verification, distinguishing facts, calculations and unknowns. Include the required deliverables listed in section 5. Explain at least one trade-off each for shared links, notification strategy, DMA setup, device lifecycle, boot policy, trust and energy/thermal behavior. Tie those explanations to later GPU/OS/AI infrastructure work without claiming actual service performance or production readiness. Record relevant official documentation IDs and precise sections; the supplied fictional numbers are sourced from the roadmap, not manufacturers. Avoid copying source text or whole system output. The report should be understandable without needing this lesson open: include all input values, legend, derivation steps, conditions and failure terminals.

### P11 — Validate and independently defend

Freeze a copy of your initial predictions with date/revision before opening section 7. Self-assess against AC01–AC12, then compare with key and documentation. For each mismatch retain original and corrected value, identify whether the issue is a unit, input, arithmetic, topology, event ordering, evidence or safety problem, explain the repair, and rerun affected checks. Reassess all criteria after correction, with a fresh independent variation if score 0 or 1. Do not erase the first attempt. If unsafe or sensitive work occurred, stop, seek owner/IT guidance on safe handling, and redo on paper. Both safety and evidence-integrity vetoes are mandatory.

**Required changed-input defense (after P):** run two separate paper variations, holding other relevant facts fixed unless explicitly changed. First change only the actual negotiated GPU link width from x8 to x4 at Gen4; compute the new ceiling and its ratio to P, explain why maximum endpoint capability is unchanged. Second change only the buffer base and length to DEST=0x7FF8 and LEN=8; verify alignment, containment, end and first eight source bytes. Reconstruct STATUS/pending transitions in both modes, reset before each run, keep exact ACK time UNKNOWN. This variation need not repeat timing; if you use P timestamps, explicitly stipulate unchanged timing as a separate synthetic assumption and justify that it is not predicted by length. The changed buffer is a new case, not P-bad. Do not claim any physical negotiation or measured bandwidth.

For independent defense, hide the key and explain the reasoning in writing or aloud to an available reviewer. Reconstruct a diagram and derive one chosen result from inputs without help. If no reviewer exists, write an independent explanation after a break and record the limitation. Do not record score 2 for guided work. A fresh remediation variation should change materially relevant inputs and have its own independently verified answer, not simply repeat the known result; use a permitted length/aligned address, fixed negotiated generation and valid width, explicit timestamps if timing is involved, and preserve the model rules. No real hardware exercise is permitted.

## 5. Submission and evidence package

| Deliverable | Required contents | Evidence locator / status |
|---|---|---|
| Scope and input provenance | P table, controller contract, unknowns, safety declaration | Pending |
| Connectivity | P-TOP and P-SOC with legend and edges | Pending |
| Link budget | Exact formulas, units, directional ceilings, demand, USB and PD | Pending |
| Control map | P-MAP, four register spans and both bounds | Pending |
| Device I/O | P-IO-POLL and P-IO-IRQ, two independent event tables | Pending |
| DMA/timing worksheet | Full byte table, validation, both delays/costs, 64 MiB bound | Pending |
| Lifecycle | P-LIFE and inventory classification | Pending |
| Boot | Boot-P1 and Boot-P2, authorization and explicit termination | Pending |
| Trust | P-TRUST, measurement/encryption evidence and limitations | Pending |
| Power and thermal | P-HEAT/P-STATE, calculations, thermal flag, ratio | Pending |
| Report | Trade-offs, reference register, discrepancy log, initial and final revisions | Pending |
| Defense and acceptance | Changed-link and buffer traces, AC01–AC12 record, both vetoes | Pending |

### 5.1 Evidence record

The original laboratory evidence template is reused as the basis. For the project, the lab/case field is P or a named P variation, with actual completion date, rather than G or I. Fill separate records for each deliverable or related evidence set. Do not prefill observations, dates, scores or review results.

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

| Evidence ID | Case/revision/date | SYN/CALC/DOC/VENDOR/OBS/UNKNOWN | Reference or input | Claim and limitation | Locator |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

### 5.2 Reference register for your report

The source IDs below refer to section 11 of the original module roadmap and its reference register. They support mechanisms, not synthetic values. Record the exact document title/version or access date, relevant section and what it supports. The project explicitly requires source-supported reasoning; use descriptive sections only and do not follow configuration instructions. Include precise primary-source citations in your own report; keep this brief's references restricted to the assigned source IDs and required technical pointers. If a source is unavailable, record that limitation, use an authoritative equivalent with scope and do not claim verification you did not perform.

| ID | Mechanism to verify | Report locator / exact section read |
|---|---|---|
| R01 | CPU/chipset connectivity and generic SoC | — |
| R03 | Gen3/Gen4 rates, encoding, lanes and direction | — |
| R05 | USB connector, transfer rates and PD | — |
| R06 | MMIO semantics and access width | — |
| R07 | DMA address mapping, ownership, PCI device role | — |
| R08 | Interrupt handling and notifications | — |
| R09 | Device matching/binding and probe | — |
| R10 | UEFI boot manager and handoff | — |
| R11 | Kernel, optional initramfs and startup | — |
| R13 | Secure Boot policy and TPM mechanisms | — |
| R19 | Thermal limits and TDP awareness | — |
| R20 | ACPI state families | — |
| R21 | Electrical power/energy and supported states | — |

### 5.3 Discrepancy log and second-method verification

| Evidence ID / criterion | Original prediction | Reference or independent check | Difference / cause | Corrected result | Retest evidence / date |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Recompute without copying the worked key: convert bit rates to B/s before scaling lanes; check range endpoints in decimal; enumerate all 16 bytes; calculate notification delays again in integer µs; use 3×10^9 B/s, not 3 GiB/s; check power by multiplying input by efficiency, and input energy equals output plus loss. For boot and trust, test each diagram edge against the supplied state and policy. Ask whether downstream nodes are reachable; check if an uncertainty was accidentally converted to a known failure or success. Review the source-based mechanisms separately from the fictional model. A peer can check traceability, but independent expert review is not a prerequisite for paper self-assessment; state reviewer limitations.

## 6. Acceptance workflow (not the detailed rubric)

Use the separately scheduled [project acceptance criteria](project-acceptance-criteria.md) as the controlling scoring file. Its original twelve identifiers and tests must be used; the following checklist only locates evidence, not a substitute for the detailed score-2 tests. Record all scores as pending until actually assessed.

| Criterion | Evidence to locate | State / score |
|---|---|---|
| AC01 | Scope, provenance, safety | Pending |
| AC02 | Connectivity and SoC comparison | Pending |
| AC03 | Link budget and USB PD | Pending |
| AC04 | Register map and buffer bounds | Pending |
| AC05 | Two I/O diagrams | Pending |
| AC06 | Both event tables, timing, DMA bound | Pending |
| AC07 | Lifecycle and driver evidence | Pending |
| AC08 | Successful boot diagram | Pending |
| AC09 | Rejection diagram | Pending |
| AC10 | Trust evidence and limitations | Pending |
| AC11 | Power, heat, state axes and ratio | Pending |
| AC12 | Reproducibility, independent changed-input defense and corrections | Pending |

Score 0 = absent/incorrect; 1 = partial/guided or unverified; 2 = independently correct, traceable and explained. All twelve must reach 2 (24/24) and both safety and evidence-integrity vetoes must be clear. Numerical tolerances from the original rubric: rounded PCIe ±0.005 GB/s; timings ±0.01 ms when rounded to two decimal places; byte addresses and bytes exact; power/energy within 0.01 in stated unit when correctly rounded (explain less precise rounding). These tolerances are not permission to use a wrong model, unit or unsupported inference. A pending item is not an earned score or a failure result. A high total cannot compensate for a missing required criterion, unsafe activity or false evidence.

| Frequent defect | Corrective reasoning and retest |
|---|---|
| GPU routed through PCH | Trace CPU-direct branches and the actual shared boundary. Redraw with known edges. |
| Full-duplex aggregate used for one direction | Recompute from one lane direction and negotiated width. |
| USB raw byte rate claimed as achieved file rate | Label raw ceiling, explain overhead and unknown achieved rate. |
| Aligned P-bad accepted | Independently compute inclusive end and full containment. Reject before START. |
| CPU registers in DMA payload route | Separate setup and completion from controller-to-RAM path. |
| DONE or pending cleared before ACK | Rebuild reset/setup/START/completion/validation/ACK sequence. |
| ACK time invented | Use only stipulated ordering, mark exact time UNKNOWN. |
| Omitted network driver treated as unbound | Preserve UNKNOWN and distinguish explicit absence. |
| Revoked loader executed in P2 | Terminate at authorization failure; no eligible fallback. |
| Root/service success inferred from loader | Draw explicit separate evidence gates. |
| TPM implies encryption or integrity verdict | Separate security evidence columns and scoped verdict. |
| Rated PSU output treated as draw | Recompute load fraction, efficiency, input and loss separately. |
| Temperature alone treated as universal limit | Use explicit thermal indicator and distinguish model assumptions. |
| Unsafe operation or fabricated observation | Stop; follow owner/IT guidance, use traceable paper evidence and clear veto before pass. |

After acceptance, retain the report and non-sensitive evidence for module 19 capstone. Continue to [practice questions](../practice-questions.md) and [module review and mastery check](../module-review-and-mastery-check.md) according to the module sequence. Do not open the Case M key in preparation. The project pass is distinct from module mastery, and neither constitutes professional certification. If the scheduled rubric or review file is not yet present, do not invent its contents or report completion.

---

## 7. Verification key — open only after recording your independent attempt

The following is instructor/self-check material, not a learner submission. The roadmap's original key is retained, then expanded into reference reasoning and traces. Hide this section during the independent attempt and changed-input defense. Results are CALC or SYN; no live performance, hardware evidence or learner result is implied. Do not copy these diagrams as a completed project. Use them to identify discrepancies and independently reconstruct your own work.

**Reference key (instructor or self-check after attempt):**

- GPU Gen4 x8: 15.753846 GB/s one-way encoding-adjusted ceiling; storage A Gen3 x4: 3.938462 GB/s; storage B and NIC demand 7>6 GB/s shared uplink, at most 6 aggregate in specified direction, no individual rate inference. USB raw 10/8=1.25 GB/s, 2 GB ideal lower bound 1.6 s; 60 W contract maximum, actual consumption unknown.
- Valid interval 0x7FF0–0x7FFF inclusive; 16 bytes full source including final 01. Invalid case crosses RAM/controller boundary, do not START. CPU control arrows DEST/LEN/START and check/ACK; payload arrow from controller to RAM, not through CPU registers. Same final bytes for both notification modes. Poll STATUS 2,2,2,1; 4 checks ×25 µs=100 µs CPU checking, delay 4.5−4.2=0.3 ms; interrupt delay 0.05 ms=50 µs, 35 µs CPU handling cost; comparison excludes common work. For 64 MiB: 67,108,864 B /3×10^9 B/s=0.0223696213 s≈22.370 ms lower bound.
- P1 boot success follows specified firmware→loader→kernel→early userspace if used→root→services. P2 cannot execute revoked EFI image under the modeled enforcing policy and has no eligible fallback; do not draw kernel or later services as reached. Draw possible recovery/escalation as a conceptual separate branch, no action instructions.
- Secure Boot enforcement distinct from measured evidence and TPM, no assertion of measured integrity, encryption or total security. Network driver state UNKNOWN, not unbound; no diagnosis from enumeration alone.
- Input=450/.9=500 W, losses=50 W, 4 h→2 kWh, rated output load=450/750=60%. Explicit thermal limit indicator supports throttling in fixture; temperature alone would not. At equal clock cycles, ratio of ideal modeled times at 1.9 GHz vs 2.7 GHz is 2.7/1.9≈1.421, actual workload performance not known.

### 7.1 Reference topology edge check

```text
P-TOP (SYN logical topology; communication directions labeled)
 CPU / root complex / memory subsystem <--> RAM (memory access)
         |<--> GPU (direct root port; actual Gen4 x8)
         |<--> Storage A (direct; NVMe PCIe Gen3 x4)
         |<--> Chipset (shared directional ceiling 6 GB/s)
                   |<--> Storage B (protocol not specified)
                   |<--> NIC (protocol not specified)
                   |<--> EduIO controller (functional attachment)

 USB host <--> cable <--> USB device (10 Gbit/s actual link)
 USB host - - - upstream CPU/chipset attachment UNKNOWN

 Firmware storage - - > initial platform execution (generic boot access)
 Power source --> conversion/PSU --> board regulators/components (power)
 Components --> thermal interface/cooling --> environment (heat)
```

The storage B and NIC demands are at the same directional uplink boundary. Direct GPU and storage A do not traverse it. The USB upstream host attachment, storage B/NIC individual protocols, and many physical details remain unknown. This diagram is not a specific board layout. A generic SoC may integrate processing, graphics, memory control and I/O logic in one chip with external RAM/devices; compare integration without importing P's or I's exact rates. The payload path for EduIO to RAM is through controller, chipset, shared interconnect and CPU memory subsystem, not CPU copy instructions. The CPU still prepares and validates transfers.

### 7.2 Link calculations and independent verification

| Item | Exact derivation | Rounded result / scope |
|---|---|---|
| GPU | 16 × (128/130) × 8 / 8 = 1024/65 GB/s | 15.753846 GB/s one direction |
| Storage A | 8 × (128/130) × 4 / 8 = 256/65 GB/s | 3.938462 GB/s one direction |
| Shared uplink demand | 4 + 3 = 7 GB/s | 1 GB/s over stipulated 6 GB/s ceiling |
| Shared uplink aggregate | At most 6 GB/s in specified direction | Allocation UNKNOWN; no individual achieved rate |
| USB raw ceiling | 10 Gbit/s / 8 | 1.25 GB/s = 1250 MB/s |
| 2 GB transfer | 2×10^9 B / 1.25×10^9 B/s | 1.6 s ideal lower bound |
| PD contract maximum | 20 V × 3 A | 60 W maximum; actual draw UNKNOWN |

Alternative PCIe check: Gen4 x8 raw 128 Gbit/s, multiply by 128/130 gives 126.030769 Gbit/s, then divide by 8. Gen3 x4 raw 32 Gbit/s, after encoding 31.507692 Gbit/s, then divide by 8. Neither number is a guaranteed sustained payload rate. Shared 7 GB/s is demand, not simultaneous achieved throughput. Excess is 7−6=1 GB/s; if all demand must use that boundary, the demand cannot all be served simultaneously at those rates. Do not assume equal sharing, priority or starvation. Actual GPU endpoint maximum Gen5 x16 and port maximum Gen4 x16 do not change the model's negotiated Gen4 x8.

### 7.3 Register and boundary checks

| Resource | Inclusive byte range | Interpretation |
|---|---|---|
| RAM | 0x0000–0x7FFF | 32 KiB ordinary modeled memory |
| STATUS | 0x8000–0x8003 | 32-bit read-only |
| DEST | 0x8004–0x8007 | 32-bit read/write |
| LEN | 0x8008–0x800B | 32-bit read/write |
| CMD | 0x800C–0x800F | 32-bit write-only |
| Unassigned | 0x8010–0xFFFF | No modeled usable resource |

Case P: 0x7FF0 + 16 − 1 = 0x7FFF; 32752 + 15 = 32767, count 16. 32752 mod 4 = 0. Case P-bad: 0x7FF4 + 15 = 0x8003; 32756 + 15 = 32771, outside RAM at 0x8000. Its base is aligned but full containment fails; do not START. For the changed buffer 0x7FF8 + 8 − 1 = 0x7FFF; 32760 + 7 = 32767. All arithmetic is nonwrapping. The 16-byte register bank is separate from RAM. A 16-bit address space has 65,536 byte addresses; 32,768 RAM bytes + 16 register bytes + 32,752 unassigned bytes = 65,536. A register word's access permission applies to the whole aligned word in this model; no partial byte reads.

### 7.4 Device I/O reference traces

```text
P-IO-POLL (SYN)
 application -- request --> driver / CPU
 driver -- validate/prepare mapped buffer; DEST/LEN/START --> controller
 controller source -- DMA payload via chipset/interconnect/memory subsystem --> RAM
 driver -- STATUS check --> controller -- BUSY or DONE --> driver
 after DONE: driver -- validate/synchronize buffer --> RAM
 driver -- ACK --> controller
 driver -- result --> application (ready buffer)
```

```text
P-IO-IRQ (SYN)
 application -- request --> driver / CPU
 driver -- validate/prepare mapped buffer; DEST/LEN/START --> controller
 controller source -- DMA payload via chipset/interconnect/memory subsystem --> RAM
 controller -- pending event / IRQ --> platform routing --> CPU / OS handler
 handler -- check DONE; validate/synchronize --> controller / RAM
 driver -- ACK --> controller
 driver -- result --> application (ready buffer)
```

Let Z denote `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00`; F denote `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`. These are full ordered bytes in destination 0x7FF0–0x7FFF. The model completion copies atomically; this is not a general real-device guarantee. Readiness below means available for application consumption after the depicted validation and ACK; a validated buffer can be ready at driver level before ACK, which does not modify bytes.

| Polling event | Time | STATUS | Pending | Bytes | Driver validation / application exposure |
|---|---|---:|---|---|---|
| Reset | Before START | 0 | No | Z | No |
| Configure | Before START | 0 | No | Z | No |
| START | 0 ms | 2 | No | Z | No |
| Poll | 0 ms | 2 | No | Z | No |
| Poll | 1.5 ms | 2 | No | Z | No |
| Poll | 3.0 ms | 2 | No | Z | No |
| Completion | 4.2 ms | 1 | No | F | Not yet validated |
| Poll DONE | 4.5 ms | 1 | No | F | Validation pending |
| Validate / sync | After detection | 1 | No | F | Driver ready |
| ACK / return | After validation | 0 | No | F | Expose result |

| IRQ event | Time | STATUS | Pending | Bytes | Driver validation / application exposure |
|---|---|---:|---|---|---|
| Reset | Before START | 0 | No | Z | No |
| Configure | Before START | 0 | No | Z | No |
| START | 0 ms | 2 | No | Z | No |
| Other work / wait | Before completion | 2 | No | Z | No |
| Completion | 4.2 ms | 1 | Yes | F | Not yet validated |
| Handler checks DONE | 4.25 ms | 1 | Yes | F | Validation pending |
| Validate / sync | After detection | 1 | Yes | F | Driver ready |
| ACK / return | After validation | 0 | No | F | Expose result |

| Offset | Address | Reset | After completion in both modes | After ACK |
|---|---|---|---|---|
| 00 | 0x7FF0 | 00 | 10 | 10 |
| 01 | 0x7FF1 | 00 | 20 | 20 |
| 02 | 0x7FF2 | 00 | 30 | 30 |
| 03 | 0x7FF3 | 00 | 40 | 40 |
| 04 | 0x7FF4 | 00 | 50 | 50 |
| 05 | 0x7FF5 | 00 | 60 | 60 |
| 06 | 0x7FF6 | 00 | 70 | 70 |
| 07 | 0x7FF7 | 00 | 80 | 80 |
| 08 | 0x7FF8 | 00 | 90 | 90 |
| 09 | 0x7FF9 | 00 | A0 | A0 |
| 0A | 0x7FFA | 00 | B0 | B0 |
| 0B | 0x7FFB | 00 | C0 | C0 |
| 0C | 0x7FFC | 00 | D0 | D0 |
| 0D | 0x7FFD | 00 | E0 | E0 |
| 0E | 0x7FFE | 00 | F0 | F0 |
| 0F | 0x7FFF | 00 | 01 | 01 |

Final STATUS=0; source unchanged; preceding RAM address 0x7FEF and all other RAM outside destination remain unchanged. The first address after destination, 0x8000, is STATUS, not a RAM neighbor. Neither route accesses it as a payload byte. Reading STATUS does not modify it in this model. No further payload movement during ACK. STATUS=3 is not reachable under the given contract. ACK time is unspecified in both routes. IRQ delivery can be delayed or routed in real systems; the pending state here remains until the model ACK, not necessarily the behavior of a real interrupt controller.

### 7.5 Timing and transfer check

| Quantity | Calculation | Result |
|---|---|---|
| Poll checks | 0, 1.5, 3.0, 4.5 ms | 4 |
| Poll CPU work | 4 × 25 µs | 100 µs |
| Poll detection delay | 4.5−4.2 ms | 0.3 ms = 300 µs |
| IRQ CPU work | Stipulated | 35 µs |
| IRQ detection delay | 4.25−4.2 ms | 0.05 ms = 50 µs |
| Difference in modeled CPU notification work | 100−35 µs | 65 µs less for IRQ |
| Difference in modeled detection delay | 300−50 µs | 250 µs less for IRQ |
| 64 MiB | 64×2^20 B | 67,108,864 B |
| Ideal minimum transfer time | 67,108,864 / (3×10^9) s | 0.0223696213 s ≈ 22.370 ms |

Independent timing check in integer µs: completion 4200; successful poll 4500; handler notification 4250; differences 300 and 50. Common setup and result processing excluded. The device completion occurs at the same 4.2 ms in both synthetic modes; it is not computed from the 64 MiB path exercise. A handler CPU cost is not necessarily elapsed wall time. No real end-to-end latency or performance improvement is measured. Payload transfer does not establish persistence on storage. In high event rates, polling/batching may reduce notification overhead at the cost of CPU work and latency; at sparse rates IRQ may avoid repeated checks. No universal winner.

### 7.6 Lifecycle, boot and security reference boundaries

Storage A, EduIO and USB class driver binding are explicitly reported. Network is discovered with driver state UNKNOWN; GPU and storage B binding are not supplied. Binding does not establish health, filesystem availability, runtime compatibility, or success of every operation. A candidate driver, if reported, is not necessarily active. Explain matching and initialization independently of actual application success.

```text
Boot-P1 (SYN success)
 reset --> sufficient firmware checks --> boot policy selects primary
       --> image authorized --> EFI loader executes --> kernel verified by OS policy
       --> applicable boot-services handoff / kernel entry
       --> kernel initialization --> optional early user space if used
       --> root available --> real-root services ready (stipulated)

Boot-P2 (SYN failure)
 reset --> sufficient firmware checks --> boot policy selects only primary
       --> image revoked under enforcing policy --> reject launch
       --> no eligible fallback --> firmware-stage failure / authorized escalation
       X loader execution, kernel, root and services not reached in this run
```

The precise handoff may be performed by the applicable loader/kernel component; this is a conceptual path, not a timed specification. UEFI firmware can load EFI applications; a compatible OS loader can verify/load its kernel, and an optional initial filesystem can help find the normal root. The fixture names no specific distribution or service manager. P2 establishes image rejection, not a diagnosis of storage or kernel corruption. Later components are not reached; their intrinsic condition remains unknown. P1 explicitly stipulates service readiness; authorization by itself would not suffice.

| Evidence | P1 | P2 | Bound on inference |
|---|---|---|---|
| Secure Boot | Enforcing | Enforcing | Specified firmware image policy, not all application integrity |
| Loader | Authorized / launched | Revoked / not launched | Covered image decision in each run |
| Kernel verification | Stipulated | Not reached | Separate OS policy |
| TPM | Present | Present | Security component reported; no encryption implication |
| Measurement | Selected record | Not specified | Measurement history evidence, not an integrity verdict |
| Verifier verdict | Not supplied | Not supplied | No attestation result |
| Encryption | UNKNOWN | UNKNOWN | No confidentiality claim |

```text
Enforcement: firmware policy --> authorize/reject covered image
             authorized loader --> OS kernel policy (P1)
             reject --> stop (P2)
Measurement: selected digest --> TPM PCR extension + separate event log
             evidence + trusted policy --> verifier (verdict UNKNOWN)
Confidentiality: protected key handling (TPM may assist) --> encryption
                 --> data confidentiality under stated threat model (status UNKNOWN)
```

The cryptographic measurement path can record a selected component without blocking execution. Attestation requires a verifier and appropriately scoped/fresh evidence. No TPM configuration, keys, PCR values or encryption recovery information are needed. No inference that the entire system is safe or unsafe from the provided evidence alone.

### 7.7 Power, cooling and performance check

| Quantity | Calculation | Result |
|---|---|---|
| Rated-output load | 450/750 | 0.60 = 60% |
| Input power | 450/0.9 | 500 W |
| Conversion loss | 500−450 | 50 W |
| Input energy | 500×4 | 2000 Wh = 2 kWh |
| Output energy | 450×4 | 1800 Wh = 1.8 kWh |
| Loss energy | 50×4 | 200 Wh = 0.2 kWh |
| Energy balance | 1800+200 | 2000 Wh |
| Ideal time ratio at equal cycles | 2.7/1.9 = 27/19 | ≈1.421053 |

Check 500 W×0.90=450 W, 450+50=500 W, 1.8+0.2=2.0 kWh. The 750 W label is rated output capacity, not consumption. The thermal flag at the later checkpoint supports throttling in the model; 86°C alone does not establish a universal limit. At identical cycles and no other bottleneck the later ideal duration is about 1.421 times the earlier duration (42.1% longer); actual workload performance UNKNOWN. Lower frequency alone may reflect idle, power limits or other causes. No assumptions about ambient temperature, actual heat rejection or TDP of a particular product.

```text
Power: source --> conversion/PSU --> board regulation --> CPU/GPU and devices
Heat: chip activity --> package/interface --> heatsink/cooling medium --> ambient
Feedback: sensors --> control policy --> permitted power/frequency adjustment

Separate state axes (DOC conceptual; P's exact state not supplied)
 system: G0/S0 working <--> supported sleep/hibernate --> soft off
 CPU:    C0 executing <--> supported idle states
 device: D0 on <--> supported lower-power D states
 active performance: supported P states / other platform controls
```

### 7.8 Changed-input defense check (after independent variation)

GPU Gen4 x4: 16 × (128/130) × 4 / 8 = 512/65 GB/s ≈ 7.876923 GB/s, exactly half the Gen4 x8 encoding-adjusted ceiling. No assertion of half actual throughput. Buffer 0x7FF8/LEN=8: aligned and wholly in RAM, last 0x7FFF. Payload `10 20 30 40 50 60 70 80`; initial zeros, STATUS 0→2→1→0, IRQ pending only at completion in IRQ mode, cleared on ACK. All other RAM bytes and the read-only source unchanged; ACK retains payload. Exact timing UNKNOWN unless separately stipulated, and unchanged timing would be an explicit model choice, not a measured or predicted consequence. A new invalid variation can be constructed on paper by choosing a range crossing RAM or an unaligned base, but do not issue START. If you used the key before deriving these results, choose a fresh variation for independent reassessment.

## 8. Final learner declaration (blank until actually completed)

| Requirement | Record |
|---|---|
| Report version and actual date | — |
| All deliverables and references traceable | Pending |
| Initial attempt and correction record retained | Pending |
| AC01–AC12 independent scores and rubric locator | Pending |
| Independent defense and fresh variation evidence | Pending |
| Safety veto clear? | Pending |
| Evidence-integrity veto clear? | Pending |
| Reviewer or self-assessment limitation | — |
| Project result | Pending |

Do not declare acceptance until every AC score is 2 and both vetoes are clear. If a criterion is unmet, correct, demonstrate a fresh variation independently and reassess. This file supplies the project blueprint and verification key only; the learner has not been assessed merely by receiving it. Keep the final non-sensitive report and proceed to the remaining module review in the prescribed sequence.
