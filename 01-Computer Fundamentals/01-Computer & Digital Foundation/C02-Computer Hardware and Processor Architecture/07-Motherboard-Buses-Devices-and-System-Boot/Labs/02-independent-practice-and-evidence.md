# Independent laboratory 02 — Independent practice and evidence

**Module:** 07-Motherboard-Buses-Devices-and-System-Boot  
**Curriculum:** 01-Computer Fundamentals / 01-Computer & Digital Foundation / C02-Computer Hardware and Processor Architecture  
**Version:** 1.0  
**Assigned case:** I — fictional PC-compatible system on a chip (SoC) and UEFI root failure  
**Mode:** Paper SYN / CALC; optional separately recorded OBS  
**Focused learning allocation:** 2–3 hours, excluding remediation

## 1. Purpose and independent entry gate

You have already practiced a discrete CPU/chipset PC in Case G. This exercise changes the topology, negotiated endpoint capability, controller destination, transfer length, event times, power assumptions and boot outcome. Your job is to reconstruct the architecture and validate the new evidence without copying the G diagrams or consulting the I key. This is not a new hardware experiment. A correct independent paper solution is sufficient for every assessed competency. Do not use real drivers, firmware settings or boot logs to try to reproduce the failure.

Read the [laboratory README](README.md), [module README](../README.md), and the [guided laboratory](01-draw-device-io-and-boot-sequence-guided-lab.md). Record actual completion and corrections in [learning notes](../learning-notes.md). Module 00–06 prerequisite checks must have reached score 2; all twelve theory lessons must have been attempted, and relevant master-now (M) outcomes demonstrated independently. Complete guided lab G and its independent redraw before beginning I. If these are not established, stop and remediate. No prefilled scores imply completion.

| Entry requirement | Evidence to supply | Status |
|---|---|---|
| Earlier prerequisites | Independently correct entry checks, modules 00–06 | Pending |
| Theory lessons 01–12 | Own explanations and relevant M checks | Pending |
| Lab admission | Safety, permitted tools, blank evidence table | Pending |
| Guided laboratory | All required G deliverables checked | Pending |
| Independent redraw | Reconstructed named G diagram and explanation | Pending |
| Evidence integrity | Honest provenance, no identifiers, no invented results | Pending |

### 1.1 Learning outcomes and scope

Independently draw an integrated SoC with external RAM and known external links; distinguish rated and negotiated data capability; calculate directional encoding-adjusted PCIe and raw USB ceilings and power-contract maximum; decode the EduIO register map and validate complete buffers; trace the two DMA notification routes without inventing times; classify driver-state and boot-failure evidence; separate enforcement, measurement, key protection and confidentiality; calculate PSU power/energy and interpret missing thermal evidence. Demonstrate independent verification and record discrepancies and uncertainty. I-level concepts (IOMMU, cache ownership, firmware services and platform security) require explanation only. D-level implementation (drivers, firmware modifications, real register access, IOMMU programming, live diagnostics) is excluded.

| Lesson | Application to I | Revisit if unable to explain |
|---|---|---|
| [01](../01-motherboard-chipset-soc-and-component-connectivity.md) | SoC integration and external links | Board versus integrated functions |
| [02](../02-address-data-and-control-buses.md) | Logical control/address/data | Meaning and direction of a request |
| [03](../03-pcie-lanes-generations-and-bandwidth.md) | Gen4 x4 encoding-adjusted ceiling | Lane count, GT/s, direction |
| [04](../04-usb-and-device-interface-basics.md) | USB-C versus data and power | Rated versus negotiated contract |
| [05](../05-device-controllers-and-memory-mapped-io.md) | Register address map | Word width, alignment, side effects |
| [06](../06-polling-interrupts-and-interrupt-handling-intuition.md) | New notification timing | Count, detection delay, CPU work |
| [07](../07-direct-memory-access-dma-and-cpu-offload.md) | 12-byte transfer and ownership | Data path vs CPU setup and completion |
| [08](../08-device-drivers-and-device-discovery.md) | Explicit unbound vs bound | Discovery, binding, usability |
| [09](../09-bios-uefi-post-and-boot-order.md) | Valid UEFI boot entry | Firmware vs OS loading |
| [10](../10-bootloader-kernel-initialization-and-system-startup.md) | Stop at root failure | Kernel and early user space |
| [11](../11-secure-boot-and-trusted-platform-module-awareness.md) | TPM and missing security fields | Enforcement vs measurement vs encryption |
| [12](../12-power-supply-cooling-thermal-throttling-and-power-states.md) | Power and thermal evidence | W, Wh, efficiency, state scope |

### 1.2 Session plan

The recommended 2–3 focused hours are a guide, not a deadline or a requirement to run live tests. Use pen/paper or Markdown diagrams and a basic calculator. Suggested distribution: 10–15 min setup and read fixture; 25–35 min topology, link and discovery analysis; 35–50 min register map, DMA and timing; 25–35 min boot, trust and power; 25–40 min independent checking, correction and evidence. These ranges sum to 120–175 minutes, within the planned window. Pause for remediation if necessary. Optional live work has a separate strict safety cap below.

For this lab, use only the input and blank worksheets in sections 2–5 until the initial submission is recorded. Hide the worked key (section 6 onward) and avoid looking at the G solution. You may recall concepts and write formulas in your own words; if you need help, record which step required it and plan a fresh independent retake. Do not rewrite the first attempt after seeing the answer. No screenshots required.

## 2. Safety, units and evidence

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

No real register reads/writes, interrupt generation, DMA mapping, boot tests or driver changes. START and ACK in this file are symbolic paper labels. If optional observations are appropriate, select at most one already available approved route from the lab README and at most three non-sensitive fields as a conservative exercise limit. Never copy raw inventory, PCR values, boot logs, serials or device instance paths. Observations must be separate from I. For a missing tool or unsupported field, record UNKNOWN and use paper only; never install or elevate. Stop on permission prompts or unexpected behavior. No live observation earns extra credit or substitutes for any I deliverable.

| Label | Meaning in this laboratory |
|---|---|
| SYN | Assigned fictional input, paper diagram or stipulated event |
| CALC | Result calculated or traced from specified model |
| VENDOR | Real published capability with specific model and source |
| OBS | Actual permitted learner observation with scope and date |
| UNKNOWN | Unavailable, unsupported or unverified evidence |
| DOC | Reference-supported general mechanism, not a hardware observation |

CPU = central processing unit; GPU = graphics processing unit; RAM = random-access memory; SoC = system on a chip; PCH = platform controller hub; PCIe = Peripheral Component Interconnect Express; USB = Universal Serial Bus; PD = Power Delivery; MMIO = memory-mapped input/output; DMA = direct memory access; IRQ = interrupt request; IOMMU = input/output memory management unit; UEFI = Unified Extensible Firmware Interface; TPM = Trusted Platform Module; PCR = Platform Configuration Register; PSU = power supply unit; ACPI = Advanced Configuration and Power Interface; OS = operating system. `0x` indicates hexadecimal. `B` is byte and `b` bit. GB and MB are decimal (10^9 and 10^6 bytes); MiB is binary (2^20 bytes). One millisecond equals 1,000 microseconds (µs). Arrows identify logical information movement; they are not necessarily dedicated wires. A connection marked bidirectional does not by itself establish simultaneous symmetric throughput.

## 3. Assigned input — Case I (SYN)

The following two paragraphs are the original fixture. Treat them as assigned facts, not an actual specification or a real report. No P or M key belongs in this exercise.

A fictional PC-compatible SoC integrates CPU, graphics, memory controller, USB controller and one PCIe root port; RAM is external. No separate PCH in this fixture. An external accelerator supports Gen 5 x8, root capability Gen 4 x4, negotiated Gen 4 x4. Internal storage is connected via another unspecified SoC interface (do not label it PCIe without evidence). USB-C port rated USB 20 Gbit/s and cable 10 Gbit/s, attached device 5 Gbit/s, negotiated 5 Gbit/s. Power contract 9 V × 2 A max, actual draw unknown. Accelerator is enumerated, driver explicitly unbound; built-in graphics driver bound. This example does not assert that a particular commercial SoC uses UEFI; **this synthetic SoC does**. UEFI boot entry valid; loader starts kernel; kernel reports required root filesystem unavailable; no service-ready evidence. Secure Boot state not exposed; TPM reported present; measured boot not exposed. Output DC load 180 W, efficiency 80%, supply rated 300 W output, constant 2 h; no thermal flag.

EduIO-v1 independent paper controller exercise is a functional attachment to this model, with same contract, destination 0x0200, LEN=12; completion t=6.1 ms; polls at 0,2,4,6,8 ms, 15 µs/check; interrupt accepted at 6.2 ms, handler cost 40 µs; common setup/processing excluded. In both modes ACK after status confirmation (exact ACK time not specified; record event order rather than inventing timestamp). Boundary alternative DEST=0x7FF8 with LEN=12. Invalid operations remain paper predictions, do not perform or simulate a real invalid hardware request.

### 3.1 Shared controller contract (SYN)

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

The fictional read-only source is `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01` (hexadecimal bytes). Model address mapping is identity and memory coherent for this exercise. Copy occurs at the modeled completion event; this atomic simplification is not a claim about real DMA progress. Reset parameters, pending state and buffer independently for each mode. The destination bytes are initialized to zero. Outside the destination no change is authorized. The interrupt configuration is a case setting, not an extra register. The functional EduIO attachment is separate from the reported external accelerator; do not equate the unbound accelerator with this modeled controller or assume an unspecified physical EduIO route is PCIe or USB. CPU/driver actions are stipulated in the paper model, not evidence of a real driver.

### 3.2 What to preserve and what not to invent

Make a local worksheet from the input. Keep each integration relationship, rate, length, timing and power field intact. The SoC's instruction-set architecture, model, RAM capacity and speed, physical accelerator slot, internal storage protocol, USB controller generation, physical EduIO attachment and link rate, complete power-delivery capabilities, boot image path, boot duration, exact root failure cause, actual service readiness and thermal state are not supplied. Do not substitute a motherboard model or an observed field from your computer. The USB power contract is separate from the nominal link rate and whole-system output: do not add the calculated contract maximum to the supplied PSU load without a separately defined accounting boundary. The input describes a root filesystem failure, not an experiment that must be performed. The case does not name a real operating system distribution or establish a particular initramfs or init implementation.

## 4. Independent implementation tasks — do not consult the key

### Task 1 — SoC topology and component inventory (I1)

Draw an integration boundary labeled fictional SoC. Place only assigned integrated blocks inside. Draw external endpoints for RAM, accelerator and the attached USB device; draw a separate logical storage attachment with physical placement relative to the die UNKNOWN. Mark root-port and USB path capabilities and the unspecified internal-storage interface. Indicate external RAM even though the memory controller is integrated. Show the EduIO functional attachment with an unspecified physical route. Annotate the absence of a separate PCH only for I. Do not draw G's chipset uplink or claim every SoC omits an external chipset. Draw a logical power path separately (source/conversion → modeled DC load) without wiring or rail assumptions. Include a legend for data/control, logical connections and unknowns. Record any missing field in the inventory rather than manufacturing it.

| Component / block | Inside or outside SoC? | Connection/function | Given capability or evidence | Unknown or limitation |
|---|---|---|---|---|
| CPU | ___ | ___ | ___ | ___ |
| Integrated graphics | ___ | ___ | ___ | ___ |
| Memory controller | ___ | ___ | ___ | ___ |
| RAM | ___ | ___ | ___ | ___ |
| PCIe root port | ___ | ___ | ___ | ___ |
| External accelerator | ___ | ___ | ___ | ___ |
| USB host controller | ___ | ___ | ___ | ___ |
| Port/cable/device | ___ | ___ | ___ | ___ |
| Internal storage | ___ | ___ | ___ | ___ |
| EduIO-v1 | ___ | ___ | ___ | ___ |
| Firmware/boot target | ___ | ___ | ___ | ___ |
| PSU / power conversion | ___ | ___ | ___ | ___ |

Prediction prompt: For a hypothetical accelerator-to-memory transfer, which known interface and memory-controller functions would participate? Which physical routes cannot be established from the fixture? Explain why a topology of integrated blocks is not a wiring schematic. Add a small conceptual read/control/data inset using a symbolic CPU request to a controller; distinguish address selection, command value, returned status and payload. Do not treat PCIe as three parallel physical buses.

### Task 2 — Independent link budget and USB power

Copy the advertised endpoint maximum, root-port capability and explicitly negotiated generation and width from I. Derive a one-direction encoding-adjusted ceiling using the Gen1–5 non-FLIT model; write units at each step. Use the actual negotiated generation, not the endpoint maximum. Keep transmit and receive directions distinct and state why no application throughput can be derived. For USB, distinguish connector, host rating, cable, peripheral and actual data rate. Compute a raw bound in MB/s; do not apply the PCIe encoding factor. Use the stated voltage/current limit to derive the contract maximum, not actual draw.

| Quantity | Given value(s) | Formula / unit reasoning | Result before key |
|---|---|---|---|
| Accelerator maximum Gen/width | ___ | Capability only | ___ |
| Root port capability | ___ | Capability only | ___ |
| Negotiated Gen/width | ___ | Explicit fixture evidence | ___ |
| Transfer rate per lane | ___ | GT/s, applicable generation | ___ |
| Encoding factor | ___ | Bits per encoded block | ___ |
| One-way PCIe ceiling | ___ | ___ | ___ |
| USB host/cable/device rates | ___ | Separate capabilities | ___ |
| USB negotiated raw byte-rate bound | ___ | ___ | ___ |
| USB power-contract maximum | ___ | ___ | ___ |
| Actual USB draw | ___ | ___ | ___ |

Additional reasoning: name two independent factors that could reduce achieved payload throughput below a ceiling, and describe where each acts. Explain why neither a higher endpoint maximum nor a USB-C connector establishes actual speed. If a real observation is unavailable, what evidence would be needed to identify an actual negotiated configuration? Do not propose forcing a link speed.

### Task 3 — Device discovery and driver evidence

Build a discovery report with separate columns for hardware visibility, matching, binding, initialization and operation. Classify each statement as explicitly supplied SYN, reasoned CALC/DOC, or UNKNOWN. The accelerator is not the same as integrated graphics. An explicit unbound report is stronger than an omitted driver field; neither proves physical failure. Binding alone does not prove complete device health. Draw the four lifecycle checkpoints (discovery/enumeration → match/bind → initialize → usable interface) with a conceptual branch for a device that does not bind. State that exact OS matching and probing order can vary. Identify two types of additional evidence that would narrow the failure boundary, without changing the system.

| Function | Discovery evidence | Driver evidence | Initialization/operation evidence | Defensible conclusion | Unsupported inference |
|---|---|---|---|---|---|
| External accelerator | ___ | ___ | ___ | ___ | ___ |
| Integrated graphics | ___ | ___ | ___ | ___ | ___ |
| EduIO-v1 paper attachment | ___ | ___ | ___ | ___ | ___ |
| USB peripheral | ___ | ___ | ___ | ___ | ___ |

Write a short report to a hypothetical infrastructure engineer: distinguish known state from suspected cause, identify the affected interface and say what additional authorized evidence would be useful. Do not prescribe driver installation, forced binding, rescan or reboot.

### Task 4 — Register map, buffer, DMA and completion (I2, I3a, I3b)

#### 4.1 Register map and inclusive range checks (I2)

Draw the 16-bit byte-addressable space and mark RAM, controller resource and unassigned addresses. Compute each register's start address from base plus offset and final occupied byte from its width. Annotate permissions and purpose. Explain why the number in DEST is a RAM address, whereas the address of DEST selects a controller register. Calculate total addressable positions and RAM capacity; a mapped register region is not RAM. Mark 32-bit access, alignment and valid length set. No actual address must be accessed.

| Register | Offset | Start | Last byte | Width | Access | Meaning |
|---|---|---|---|---|---|---|
| STATUS | ___ | ___ | ___ | ___ | ___ | ___ |
| DEST | ___ | ___ | ___ | ___ | ___ | ___ |
| LEN | ___ | ___ | ___ | ___ | ___ | ___ |
| CMD | ___ | ___ | ___ | ___ | ___ | ___ |

For I and its boundary alternative, compute final address as start + length − 1, then verify alignment, allowed length, complete containment and arithmetic without wrap. Independently convert the start, end and RAM limit to decimal. Identify which byte first violates the allowed interval if applicable. An invalid case stops before START; no simulated real request, no assumed hardware response.

| Variant | DEST | LEN | Inclusive end | Alignment | Length allowed? | Contained in RAM? | Decision |
|---|---|---|---|---|---|---|---|
| I | 0x0200 | 12 | ___ | ___ | ___ | ___ | ___ |
| I-bad | 0x7FF8 | 12 | ___ | ___ | ___ | ___ | ___ |

#### 4.2 DMA control, payload and event paths (I3a, I3b)

Construct two diagrams from a blank page, one for polling and one for IRQ. Both must show application request, driver validation/preparation, abstract register setup, START, controller, fictional read-only source, DMA engine, interconnect and memory controller, destination RAM, completion status, validation/synchronization, ACK and application result. Use different arrow types for control, payload and notification, and label each arrow direction. In the IRQ version show a logical platform interrupt mechanism, then a handler; do not imply every completion interrupts every core. In polling show the driver issues status-read requests and receives status values. The payload never has to pass through CPU registers byte by byte. Explain CPU responsibilities before and after transfer and why an application cannot hand an arbitrary pointer to hardware. Describe the difference between CPU virtual, CPU physical and device-visible addresses; the I model uses identity mapping and coherent buffers, whereas real systems require authorized mappings, ownership and synchronization.

#### 4.3 Predict both state traces independently

Draw the status bit interpretation and predict idle, active, complete, confirmed and acknowledged stages. STATUS reads are harmless in this fictional model; real MMIO reads may have side effects. Use a fresh reset for each notification mode. Record every scheduled poll, including t=0, and only the supplied completion/handler times. Treat the ACK timestamp as UNKNOWN; order it after status confirmation. CPU work duration is not necessarily an elapsed timestamp. Do not create a second transfer or notification. Until completion, the atomic model has unchanged destination bytes; until the driver confirms readiness, do not expose them to the application.

| Polling event | Time (ms or order) | STATUS | IRQ pending | Destination bytes / readiness |
|---|---|---|---|---|
| Reset | Before setup | ___ | ___ | ___ |
| Configure | Before START | ___ | ___ | ___ |
| START | t=0 reference | ___ | ___ | ___ |
| Poll | 0 | ___ | ___ | ___ |
| Poll | 2 | ___ | ___ | ___ |
| Poll | 4 | ___ | ___ | ___ |
| Poll | 6 | ___ | ___ | ___ |
| Completion | ___ | ___ | ___ | ___ |
| Poll and confirm | 8 | ___ | ___ | ___ |
| ACK | After confirmation, time UNKNOWN | ___ | ___ | ___ |

| Interrupt event | Time (ms or order) | STATUS | IRQ pending | Destination bytes / readiness |
|---|---|---|---|---|
| Reset | Before setup | ___ | ___ | ___ |
| Configure | Before START | ___ | ___ | ___ |
| START | t=0 reference | ___ | ___ | ___ |
| Other CPU work or idle | While BUSY | ___ | ___ | ___ |
| Completion | ___ | ___ | ___ | ___ |
| Handler checks and validates | ___ | ___ | ___ | ___ |
| ACK | After confirmation, time UNKNOWN | ___ | ___ | ___ |

Use a separate byte-by-byte worksheet; each destination address must have its own row. Record initial, polling final and IRQ final byte values. Check one neighboring byte below and above the valid interval as unchanged (value unspecified unless explicitly initialized in a checking model). Mark source unchanged. Do not invent a value for unspecified RAM. Distinguish completed bytes from ready-for-application bytes.

| Offset (decimal) | Destination address | Initial | Final polling | Final IRQ |
|---:|---|---|---|---|
| 0 | ___ | ___ | ___ | ___ |
| 1 | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ |
| 9 | ___ | ___ | ___ | ___ |
| 10 | ___ | ___ | ___ | ___ |
| 11 | ___ | ___ | ___ | ___ |

#### 4.4 Timing and CPU notification work

Construct a timeline on paper showing submission, busy checks, completion, detection and ACK order. Calculate poll count (include zero), first check at or after completion, detection delay and total CPU checking time. Calculate interrupt detection delay and handler CPU work. Verify the time differences again using microseconds. Do not add common setup or payload-processing time, assume the CPU was idle for the whole operation, or claim a measured performance improvement.

| Quantity | Polling | Interrupt |
|---|---|---|
| Device completion | ___ | ___ |
| Successful detection begins | ___ | ___ |
| Detection delay | ___ | ___ |
| CPU work per notification/check | ___ | ___ |
| Number of checks | ___ | Not applicable |
| Total CPU notification work | ___ | ___ |
| ACK timestamp | UNKNOWN | UNKNOWN |
| Final payload identity | ___ | ___ |

Explain one scenario where busy polling could be useful, and one reason interrupt delivery may be delayed or coalesced in real systems. These are DOC concepts, not new events in I. A lower notification delay does not imply a faster DMA engine; both routes use the same completion time.

### Task 5 — Failed startup path (I4)

Draw a fictional UEFI PC-compatible startup from reset through enough firmware initialization, valid boot entry, loader, kernel and root lookup. Indicate the UEFI boot-services handoff conceptually; do not specify the exact implementation. Show optional early user space only as a possible branch; the fixture does not state whether it exists. Stop at the explicit unavailable root filesystem. Mark later real-root services as not established; there is no service-ready evidence. Use a dashed conceptual branch for a successful path only if clearly labeled not reached/contrasting path. Do not add a fallback entry or claim Secure Boot verification succeeded simply because an entry is valid. Do not conclude storage hardware failure, missing driver, corrupted filesystem, encryption failure or firmware failure from the report alone.

| Checkpoint | Given or inferred under model? | Evidence label | Reached, failed, unknown or not established | Reason |
|---|---|---|---|---|
| Reset and sufficient firmware startup | ___ | ___ | ___ | ___ |
| UEFI entry selection / OS loader | ___ | ___ | ___ | ___ |
| Kernel entry | ___ | ___ | ___ | ___ |
| Optional early user space | ___ | ___ | ___ | ___ |
| Required root filesystem | ___ | ___ | ___ | ___ |
| Normal service readiness | ___ | ___ | ___ | ___ |

Compare this to a separate conceptual failure where a bootloader cannot locate a kernel. Identify the last established checkpoint and next missing stage in each. Write the strongest supported conclusion and at least two unknowns. Explain how an infrastructure incident report could distinguish stage localization from root-cause diagnosis. No repairs, reboot, logs or actual failure reproduction required.

### Task 6 — Trust, power, cooling and reliability (I5)

#### 6.1 Security evidence table

Draw separate paths for image authorization, measurement/evidence evaluation and protected-key handling/encryption. Use dashed or conditional arrows for mechanisms not established in I. Label TPM presence as supplied and all unexposed statuses as UNKNOWN. A valid boot entry and kernel entry do not establish enforcing Secure Boot, nor a successful verifier verdict. For each row give one unsupported inference. Explain what a trusted verifier would need beyond measurement presence (scope, authenticity/freshness, baseline and policy), without calculating actual PCR values or accessing the TPM.

| Security item | Reported evidence | Defensible conclusion | Unsupported inference |
|---|---|---|---|
| TPM | ___ | ___ | ___ |
| Secure Boot | ___ | ___ | ___ |
| Measured boot | ___ | ___ | ___ |
| Integrity verdict | ___ | ___ | ___ |
| Storage encryption | ___ | ___ | ___ |

#### 6.2 Electrical reasoning worksheet

Write the given modeled output load, efficiency fraction, rated output and elapsed hours. Treat input as modeled average real electrical input power (if AC-fed, real power; not apparent power). Compute input, conversion loss, input/output/loss energy and output load fraction; use both Wh and kWh. Verify that input = output + loss for power and for energy. Do not compute mains current or add the USB contract maximum to the whole-system load. Real efficiency varies with conditions. The supplied rated capacity is not constant draw and cannot establish real PSU suitability.

| Quantity | Formula or given | Units | First result |
|---|---|---|---|
| DC output | ___ | W | ___ |
| Efficiency | ___ | Fraction | ___ |
| Rated output | ___ | W | ___ |
| Input real power | ___ | W | ___ |
| Conversion loss | ___ | W | ___ |
| Duration | ___ | h | ___ |
| Input energy | ___ | Wh and kWh | ___ |
| Output energy | ___ | Wh and kWh | ___ |
| Loss energy | ___ | Wh and kWh | ___ |
| Rated-output load fraction | ___ | Fraction and % | ___ |

#### 6.3 Cooling and power-state reasoning

Draw a generic heat path from active chip to package/interface/heatsink, air or liquid and ambient, with thermal sensor → control policy → power/performance feedback as a separate arrow. Mark it DOC (generic mechanism), not evidence of I's actual cooling design. The fixture has no thermal flag. Explain why a frequency drop without an explicit cause cannot establish thermal throttling; name alternative mechanisms such as workload, idle or electrical/power policy. No sensor values or exact thresholds are supplied. Distinguish a system S-state, a processor C-state, a device D-state and active performance P-state by scope. Do not assume any actual I state or support for a specific ACPI state. No temperature reading is necessary.

### Task 7 — Independent verification before consulting the key

Finish all diagrams and worksheets first. For each numeric result show an independent checking method: hexadecimal via decimal, rate conversion in base units, timing in microseconds, energy from watt-hours and conservation. Count the number of payload bytes and address positions. Review each arrow and node against the input; isolate the parts of the diagrams that are general mechanisms. For notification traces, replay the contract from reset; check that all state and pending flags match and ACK clears only completion. Review boot flow for any step improperly claimed reached. Identify every UNKNOWN and explain its effect on the conclusion. Record your initial results, time/date actually worked, and whether you used assistance. Only then uncover section 6.

| Independent check | Method used | Initial result | Second result | Difference and action |
|---|---|---|---|---|
| PCIe ceiling | ___ | ___ | ___ | ___ |
| USB raw ceiling and contract | ___ | ___ | ___ | ___ |
| Register addresses | ___ | ___ | ___ | ___ |
| Valid and invalid intervals | ___ | ___ | ___ | ___ |
| Both payloads and states | ___ | ___ | ___ | ___ |
| Detection delay and CPU work | ___ | ___ | ___ | ___ |
| Input/output/loss energy | ___ | ___ | ___ | ___ |
| Topology, boot and trust arrows | ___ | ___ | ___ | ___ |

## 5. Initial independent submission and evidence

### 5.1 Deliverable checklist

- [ ] I1: SoC topology with component table, bus inset, power path and explicitly unknown links.
- [ ] Independent link budget with generation/width, raw USB conversion, contract power and limitations.
- [ ] Discovery report distinguishing explicit unbound from bound and unknown.
- [ ] I2: controller map, four register spans, alignment, permission and both range decisions.
- [ ] I3a and I3b: separate control/data/notification diagrams; both traces and byte table.
- [ ] Timing comparison with CPU work and exact supplied versus unknown timestamps.
- [ ] I4: failed boot path ending at the root boundary, with conceptual loader-failure comparison.
- [ ] I5: trust paths and evidence table, power worksheet and cooling/power-state explanation.
- [ ] Independent second-method verification, initial predictions and discrepancy log.
- [ ] Genuine evidence record and independently explained results.

### 5.2 Evidence template (original module contract)

Use one record per case and optionally additional rows per deliverable. Do not prefill the actual date, observations or self-score. The fixture and worked output must stay distinct from real observation. Use source IDs where relevant and record the exact section/version consulted, not a claim to have read an entire specification.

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

Blank independent record (fill only after genuine work):

| Field | Learner entry |
|---|---|
| Lab/case and actual date | I / ___ |
| Mode | ___ |
| Environment | ___ |
| Reference | ___ |
| Prediction | ___ |
| Calculation | ___ |
| Observed/evidence | ___ |
| Discrepancy | ___ |
| Safety | ___ |
| Mastery | Pending / ___ |

If optional observations were chosen, make a second record with date, scope, approved tool, selected non-sensitive field, label OBS and limitation. If no live observation is performed, say “paper-only; no live observation.” A real OS-visible function or missing field does not identify I's wiring, actual security policy, or power consumption. Optional observation does not remove the need for any worksheet. Stop before any prohibited operation.

---

## 6. Worked verification key — open only after recording your initial submission

The following original roadmap key is CALC/SYN, not a live measurement. Compare it with your own reasoning rather than copying it. Supplementary diagrams are illustrative acceptable solutions, not the only valid layout. Your final deliverables must explain every conclusion in your own words.

**Expected key (hide before attempt):** Gen4 x4 =7.877 GB/s; USB raw 625 MB/s; contract max 18 W, actual unknown. Enumerated/unbound ≠ broken; do not infer internal storage protocol. Buffer ends 0x020B with first 12 bytes through C0; STATUS 0,2,1,0; pending interrupt yes on completion only in IRQ mode, cleared on ACK. Alternative ends 0x8003 invalid. Poll five checks, cost 75 µs, delay 1.9 ms; IRQ delay 0.1 ms, cost 40 µs. Root failure boundary is kernel/early userspace, not proof of device failure or firmware failure. TPM evidence alone says neither Secure Boot enforcement nor encryption. Input 225 W, losses 45 W, energy 450 Wh=0.45 kWh, output load fraction 60%. If ordinary frequency drops with no thermal flag, cause unknown.

### 6.1 Topology and evidence solution

```text
I1 (SYN) — logical placement, not a wiring schematic
+--------------------- fictional SoC ---------------------+
| CPU and integrated graphics                            |
|             |                                          |
|       conceptual internal interconnect                 |
|         |          |          |            |           |
|       memory      PCIe       USB         other         |
|       controller  root port  host        storage       |
|         |          |          |          interface     |
+---------|----------|----------|------------|-----------+
          |          |          |            |
      external     Gen4 x4   USB-C port    internal storage
      RAM          actual    20 Gbit/s     (protocol and die
                     |          |            placement UNKNOWN)
               accelerator   cable 10 Gbit/s
               max Gen5 x8      |
                             device 5 Gbit/s
                             actual path 5 Gbit/s

EduIO functional attachment <-> system memory/control paths
    (physical attachment and link capacity UNKNOWN)
Power conversion -> modeled DC system load (separate power path)
No separate PCH in I. Exact physical links and firmware storage UNKNOWN.
```

This abstract drawing places the five specified integrated functions within the SoC and external RAM and accelerator outside it. Internal storage is a system storage component connected via an unspecified interface; its physical placement relative to the die is not established, so the separate box means a logical attachment, not proven package placement. The USB-C port is a connector, not an integrated protocol generation. Its specified host capability is 20 Gbit/s; cable 10; device 5; explicitly negotiated rate 5. The internal interconnect is conceptual; no particular arbitration, fabric topology, memory channels or bandwidth is given. A CPU request includes address information to select a target and control information indicating the operation; the status read returns a value. Data movement for DMA is separate from the CPU register access. The absence of PCH is stated for this fixture only.

### 6.2 Link budget solution and second method

For conventional Gen4 use 16 GT/s per lane and 128/130 encoding efficiency, and four actual lanes. For this generation one transfer conveys one raw bit before encoding. Dividing by eight converts bits to bytes:

$$
B_{PCIe} = \frac{16\times 128}{130}\times\frac{4}{8}
=\frac{512}{65}\ \mathrm{GB/s}\approx 7.876923\ \mathrm{GB/s}.
$$

Second method: 16×10^9 transfers/s × 4 = 64×10^9 raw bits/s for the specified direction. The encoding-adjusted rate is (64×10^9)×128/130 bit/s; divide by eight and by 10^9 for decimal GB/s. This is 7,876.923076… MB/s, rounded only at the end. Neither the Gen5 x8 endpoint maximum nor an aggregate two-direction number is the correct path ceiling. Actual throughput is lower or equal under comparable boundaries; packet overhead, device behavior, memory bandwidth and contention may constrain it further. No individual cause or throughput is measured here. Gen6/7 use different framing/encoding and are not part of this calculation.

For USB use the explicit 5 Gbit/s rate. Convert to 5×10^9 bit/s and divide by 8 = 625,000,000 B/s = 625 MB/s = 0.625 GB/s. The raw bound precedes encoding and protocol overhead. Do not treat it as measured copy performance or infer negotiated power from data rate. The contract maximum is 9 V × 2 A = 18 W under the DC arithmetic assumption; actual consumption is UNKNOWN. Do not infer which party sources power or whether other profiles are supported. No actual connection or charging test is authorized.

| Field | SYN input or CALC result | Reasoning boundary |
|---|---|---|
| Accelerator maximum | Gen5 x8 | Capability, not current mode |
| Root capability | Gen4 x4 | Given platform limit |
| Actual negotiated | Gen4 x4 | Explicitly supplied |
| PCIe one-way ceiling | 7.876923 GB/s | Encoding-only, not packet payload |
| USB host/cable/device | 20 / 10 / 5 Gbit/s | Ratings, not throughput |
| USB negotiated rate | 5 Gbit/s | Explicit input |
| USB raw bound | 625 MB/s | No encoding/protocol adjustment |
| USB contract maximum | 18 W | DC voltage × max current |
| Actual USB draw | UNKNOWN | No consumption evidence |
| Storage protocol / memory path ceiling | UNKNOWN | No assigned values |

A faster accelerator or cable rating cannot override the actual reported negotiation. In a real system, an approved diagnostic that explicitly reports negotiated values for the identified function and context could establish its reported operating mode; a vendor datasheet alone establishes capability, not observed state. No inspection is required here.

### 6.3 Discovery solution

| Function | Evidence | Supported conclusion | Not established |
|---|---|---|---|
| External accelerator | Enumerated; explicitly unbound (SYN) | Visible in report, no bound driver in that report | Physical damage, cause, runtime compatibility or readiness |
| Integrated graphics | Driver bound (SYN) | Driver association reported; device represented | Complete initialization, health, successful application work |
| EduIO-v1 | Functional paper attachment (SYN) | Model can be traced under assigned driver actions | Physical link, actual OS binding, actual hardware |
| USB peripheral | Negotiated path stipulated (SYN) | Given link-mode evidence | OS enumeration details, driver association, throughput |

A general lifecycle is discovery/enumeration → matching/binding → device preparation → usable interface; failure of a prerequisite can prevent later progress. Specific matching and probing stages can overlap in real OS implementations. For the unbound accelerator the current driver association is absent according to the given report; it is not an assertion about a missing compatible software package. An authorized compatibility matrix and an existing non-sensitive status/error category could help narrow the explanation; no specific cause can be claimed. Use this distinction in later GPU infrastructure inventories: a visible accelerator is not equivalent to a ready inference worker. Do not run a workload or modify the driver to test this lesson.

### 6.4 Register map and boundary calculations (I2)

```text
0xFFFF  +-----------------------------------+
        | unassigned in EduIO-v1            |
0x8010  +-----------------------------------+
0x800C  | CMD    0x800C–0x800F  WO, 32 bits |
0x8008  | LEN    0x8008–0x800B  RW, 32 bits |
0x8004  | DEST   0x8004–0x8007  RW, 32 bits |
0x8000  | STATUS 0x8000–0x8003  RO, 32 bits |
0x7FFF  +-----------------------------------+
        | RAM, includes 0x0200–0x020B       |
0x0000  +-----------------------------------+
```

RO = read only, RW = read/write, WO = write only. The addresses denote register starts, and each word occupies four consecutive byte positions. This diagram is not to scale. 2^16 = 65,536 addressable byte positions (64 KiB); RAM contains 0x8000 = 32,768 bytes (32 KiB). The controller resource contains 16 byte positions. The remaining 32,752 positions are unassigned in the fictional model. Decode using base 0x8000 + offset and last byte = start + 3.

| Register | Offset | Start | Last byte | Access |
|---|---|---|---|---|
| STATUS | 0x0 | 0x8000 | 0x8003 | RO, DONE bit 0, BUSY bit 1 |
| DEST | 0x4 | 0x8004 | 0x8007 | RW, RAM buffer base |
| LEN | 0x8 | 0x8008 | 0x800B | RW, permitted byte count |
| CMD | 0xC | 0x800C | 0x800F | WO, START=1, ACK=2 |

The destination of a DMA transfer is an address value placed in DEST. It is not the address of that register. The model uses 32-bit word accesses at four-byte aligned register starts. A partial read at a byte inside a register is invalid in this model even though the whole word covers that byte. Access rights and meanings depend on the device contract. Real MMIO may have different ordering, permissions and side effects.

Valid I: 0x0200 + 12 − 1 = 0x020B. In decimal 0x0200 = 512, length 12, end 523 = 0x020B. Start 512 mod 4 = 0; length is allowed; 0 ≤ 512 ≤ 523 ≤ 32,767 = 0x7FFF. Thus valid.

Invalid I-bad: 0x7FF8 = 32,760; plus 12 − 1 = 32,771 = 0x8003. Alignment passes and length passes, but last address exceeds 32,767. The first eight positions are 0x7FF8–0x7FFF, while the remaining four would be outside modeled RAM (0x8000–0x8003, the status word's address span). The entire destination must be contained; this is not permission to touch those bytes. Do not START, and do not invent an error code or hardware outcome. A valid interval does not imply a real device would accept an address with the same numeric value.

### 6.5 DMA and two notification diagrams

```text
I3a (polling, IRQ disabled)
Application --request--> Driver/CPU
Driver --validate buffer, arrange mapping/ownership--> RAM resource
Driver --control: DEST, LEN, START--> EduIO controller
Read-only source --payload--> DMA engine --via interconnect/memory controller--> RAM
Driver --STATUS read request--> Controller
Controller --STATUS value--> Driver   (repeat while not DONE)
Controller completes: DONE=1, IRQ pending=no
Driver --check DONE, verify/sync/ownership, ACK--> Controller
Ready RAM --payload consumed by application under driver contract--> Result
```

```text
I3b (interrupt enabled as fixture setting)
Application --request--> Driver/CPU
Driver --prepare authorized RAM buffer and metadata--> RAM resource
Driver --control: DEST, LEN, START--> EduIO controller
Read-only source --payload--> DMA engine --via interconnect/memory controller--> RAM
Controller completes: DONE=1, IRQ pending=yes
Controller --completion IRQ--> Platform interrupt mechanism --> CPU/OS handler
Handler --STATUS read/confirmation--> Controller --STATUS value--> Handler
Driver --verify/sync/ownership, ACK--> Controller (DONE/pending cleared)
Ready RAM --payload consumed by application under driver contract--> Result
```

The modeled driver arranges parameters and permission before START, verifies status and ownership after completion, acknowledges and exposes a ready result. These control actions do not copy each data byte through CPU registers. CPU virtual and device-visible addresses can differ from CPU physical addresses; an IOMMU may translate and restrict device access when configured. Real DMA may require synchronization for cache visibility, memory ordering and ownership; even coherent DMA does not remove all ordering requirements. Only the paper contract assumes identity mapping, coherent memory and atomic completion. No real physical EduIO interface is specified. Interrupt notifications may be routed, delayed or coalesced in real systems; none of those extra events is assumed in I.

### 6.6 Complete independent state trace

STATUS bit 1 is BUSY, bit 0 DONE. Values 0 (00), 2 (10), 1 (01), 0 (00) follow reset, START, completion and ACK. The 32-bit word has other bits zero. In the following tables Z = twelve zero bytes and P12 = `10 20 30 40 50 60 70 80 90 A0 B0 C0`. These abbreviations refer only to the assigned paper buffer. The t=0 START reference and first poll follow the same convention as G: START precedes the first poll at that time. Configuration occurs before START; no setup duration is given.

| Poll event | Time/order | STATUS | IRQ pending | Buffer / readiness |
|---|---|---:|---|---|
| Reset | Before setup | 0 | no | Z, not ready |
| Configure | Before START | 0 | no | Z, not ready |
| START | 0 reference | 2 | no | Z, not ready |
| Poll | 0 ms | 2 | no | Z, not ready |
| Poll | 2 ms | 2 | no | Z, not ready |
| Poll | 4 ms | 2 | no | Z, not ready |
| Poll | 6 ms | 2 | no | Z, not ready |
| Completion | 6.1 ms | 1 | no | P12, awaiting validation |
| Poll confirms DONE and validates | 8 ms check begins | 1 | no | P12, ready after validation |
| ACK | After confirmation, exact time UNKNOWN | 0 | no | P12, retained |

| IRQ event | Time/order | STATUS | IRQ pending | Buffer / readiness |
|---|---|---:|---|---|
| Reset | Before setup | 0 | no | Z, not ready |
| Configure | Before START | 0 | no | Z, not ready |
| START | 0 reference | 2 | no | Z, not ready |
| CPU may do other work | While BUSY | 2 | no | Z, not ready |
| Completion | 6.1 ms | 1 | yes | P12, awaiting validation |
| Handler begins and confirms DONE | 6.2 ms accepted | 1 | yes | P12, ready after validation |
| ACK | After confirmation, exact time UNKNOWN | 0 | no | P12, retained |

The handler acceptance timestamp is not the end of handler work or the exact acknowledgement time. Even if one adds 40 µs arithmetically to 6.2 ms, that is not an assigned ACK timestamp. The fixture gives CPU work, not a complete elapsed-time schedule. The same applies to poll check duration. The source remains unchanged; no second completion or IRQ occurs in the model.

| Offset | RAM address | Initial | Final polling | Final IRQ |
|---:|---|---|---|---|
| 0 | 0x0200 | 00 | 10 | 10 |
| 1 | 0x0201 | 00 | 20 | 20 |
| 2 | 0x0202 | 00 | 30 | 30 |
| 3 | 0x0203 | 00 | 40 | 40 |
| 4 | 0x0204 | 00 | 50 | 50 |
| 5 | 0x0205 | 00 | 60 | 60 |
| 6 | 0x0206 | 00 | 70 | 70 |
| 7 | 0x0207 | 00 | 80 | 80 |
| 8 | 0x0208 | 00 | 90 | 90 |
| 9 | 0x0209 | 00 | A0 | A0 |
| 10 | 0x020A | 00 | B0 | B0 |
| 11 | 0x020B | 00 | C0 | C0 |

The adjacent positions 0x01FF and 0x020C must retain their respective initial values, which are not assigned in the fixture. The remaining four source bytes D0 E0 F0 01 are not transferred and no source byte changes. ACK changes completion state but preserves the twelve data bytes. Replaying from reset independently in both modes must produce identical payloads. In the invalid case no START or byte movement is permitted.

### 6.7 Timing verification

Polling at 0, 2, 4, 6 and 8 ms: five checks. Completion visible at 6.1 ms, so 6 ms check remains BUSY and first successful detection begins at 8 ms. Delay = 8 − 6.1 = 1.9 ms = 1,900 µs. CPU checking work = 5 × 15 µs = 75 µs. In interrupt mode notification accepted at 6.2 ms, delay = 6.2 − 6.1 = 0.1 ms = 100 µs; CPU handler work = 40 µs.

Independent microsecond method: completion 6,100 µs; check times 0, 2,000, 4,000, 6,000, 8,000 µs; first detection 8,000. Subtract 6,100 from 8,000 = 1,900; subtract 6,100 from 6,200 = 100. The first successful check index is 4 when indexing from zero, so count is 5. The difference in checking/handler CPU work is 35 µs and detection delay difference is 1,800 µs (supplementary CALC). Compare like cost boundaries only: these figures exclude common setup and processing, and do not imply the device transfer was accelerated. Exact ACK times are UNKNOWN in both modes.

| Metric | Polling | IRQ |
|---|---:|---:|
| Completion | 6.1 ms | 6.1 ms |
| Detection begins | 8 ms | 6.2 ms |
| Delay | 1,900 µs | 100 µs |
| CPU work | 75 µs | 40 µs |
| Checks | 5 | Not applicable |
| ACK | UNKNOWN (after confirmation) | UNKNOWN (after confirmation) |

Polling may suit a dedicated low-latency context; interrupts may save checking work for sparse events, but actual trade-offs depend on rate, overhead and scheduling. No claim is made that either method universally wins.

### 6.8 Failed boot path solution (I4)

```text
SYN case I; conventional UEFI PC abstraction, not a measured timeline
[Reset -> sufficient platform initialization]  inferred from later evidence
        |
[UEFI entry valid -> loader starts kernel]     supplied outcome
        |  firmware/OS handoff; exact component/timing UNKNOWN
[Kernel entry]                                 reached
        |
[Root lookup (kernel or optional early user space)]
        |
[Required root filesystem unavailable]         explicit failure
        X  stop the successful-path trace here
[Real-root services / normal readiness]        NOT ESTABLISHED
```

In this fixture, the kernel is reported started and the required root is unavailable. Firmware and loader progressed far enough to reach the kernel. Exact initialization details, loader identity, handoff implementation, optional initramfs use, actual security enforcement and boot time remain unknown. A root filesystem failure may arise at kernel/early-user-space stage; its cause is not given. It is not proof of bad storage or firmware. Some recovery or early user-space services might be present; do not assert that absolutely no code or service can execute. There is no evidence that normal real-root services became ready. The alternative conceptual bootloader failure (kernel file unavailable) stops before kernel entry if the report explicitly says no kernel launched. These are different failure boundaries. In a real incident, safe authorized status/error evidence may support further localization; this lesson uses no actual logs or repair actions.

### 6.9 Trust and cooling reasoning (I5)

```text
Authorization: firmware policy ? -> boot image authorization ? -> OS verification ?
Measurement:  measuring component ? -> digest ? -> TPM PCR/event log ? -> verifier ?
Key handling: TPM present (reported capability) -> possible key protection ?
              -> encryption system ? -> confidentiality under assumptions ?
? = UNKNOWN for this fixture; not disabled and not proven successful.
```

| Evidence item | Status | What can be said | What cannot be inferred |
|---|---|---|---|
| TPM | Reported present | Presence in synthetic report | Secure Boot enabled, measurement or encryption active |
| Secure Boot | Not exposed / UNKNOWN | No enforcement conclusion | Disabled or enabled |
| Measured boot | Not exposed / UNKNOWN | No measurement conclusion | Recorded history or blocked execution |
| Integrity verdict | UNKNOWN | No accepted verifier result supplied | Platform trustworthy or compromised |
| Encryption | UNKNOWN | No encryption status supplied | Encrypted or unencrypted storage |

TPM provides protected cryptographic operations and measurement capabilities; its presence alone does not prove use or security. Secure Boot authorizes covered images under policy. Measured boot records selected measurement evidence. Evaluation requires authentic evidence, relevant reference/policy and freshness where applicable. Encryption protects data confidentiality under stated conditions. A valid boot entry and kernel launch do not establish any of those unknown status fields. No keys, TPM identifiers or actual evidence logs are required.

Power arithmetic: efficiency 80% = 0.80; input = 180 W / 0.80 = 225 W. Loss = 225 − 180 = 45 W. Output fraction = 180/300 = 0.60 = 60%. For two hours, input energy = 225 W × 2 h = 450 Wh = 0.45 kWh. Output energy = 360 Wh = 0.36 kWh, loss = 90 Wh = 0.09 kWh. Check 225 = 180 + 45 and 450 = 360 + 90. Independent check: 0.45 kWh × 0.80 = 0.36 kWh; loss is remaining 0.09 kWh. These are average real input power and modeled energy under the constant-load assumption; not mains current, apparent power or a bill. The PSU rated output of 300 W is not its input consumption. Real efficiency/load/rail requirements are platform-dependent. USB maximum 18 W is a separate contract, not additional known system consumption.

```text
Generic DOC cooling path, not a measured I design:
Chip activity -> heat -> package/interface -> heatsink/heat exchanger
              -> air or liquid -> ambient
Thermal sensors -> hardware/OS policy -> power/performance adjustment
                (feedback to chip activity; not a heat flow)
```

A lower frequency alone does not prove throttling because idle/workload, active performance policy, power limits and other factors can change it. There is no supplied thermal flag or actual temperature; thermal cause UNKNOWN. S-state = system condition, C-state = processor idle/activity, D-state = device power condition, P-state = active processor performance capability. Support and transitions vary; no actual case I state is inferred. Do not compare them as one ordered scale or treat soft-off as a safe electrical condition.

## 7. Discrepancy log, verification and remediation

Compare all predictions and drawings to section 6. Check every critical fact and calculation. Preserve the initial answer, revised value, evidence label, cause of error and a prevention rule. The original learning-notes categories are address vs data, lane rate vs aggregate, setup vs payload, firmware vs kernel, measure vs enforce, W vs Wh; also use its supplementary categories where relevant. Mark no discrepancy only after comparison, not in advance. If your answer was guided, a correct copied result is score 1, not score 2. Retake with a changed example and key hidden.

| Deliverable / field | Initial attempt | Corrected result | Evidence label | Error category and cause | Prevention rule | Fresh retake outcome |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | Pending |
| ___ | ___ | ___ | ___ | ___ | ___ | Pending |
| ___ | ___ | ___ | ___ | ___ | ___ | Pending |

### 7.1 Targeted remediation routes

| Problem in your paper work | Revisit / safe correction |
|---|---|
| Used PCH from G or labeled storage PCIe | Lesson 01: draw the exact given SoC boundary, label unspecified protocol |
| Used max Gen5 x8 or doubled one-way result | Lesson 03: identify negotiated Gen4 x4; calculate in bit/s then byte/s |
| Treated USB connector or rating as measured speed | Lesson 04: separate connector, rating, actual mode, contract and draw |
| Off-by-one interval or invalid START | Lesson 05: compute inclusive end and check every byte is RAM; stop invalid case |
| Payload routed through CPU registers | Lesson 07: separate setup, hardware movement and completion |
| Wrong count, IRQ flag or guessed ACK time | Lesson 06: reset, count t=0, use µs, separate event order and time |
| Unbound assumed broken or bound assumed healthy | Lesson 08: separate association from working operation |
| Drew services as ready after root failure | Lessons 09–10: stop at explicit failure; distinguish loader from kernel |
| TPM presence interpreted as encryption/enforcement | Lesson 11: classify evidence separately |
| PSU rating treated as consumption, frequency drop as heat | Lesson 12: input/output balance, W vs Wh, explicit thermal evidence |
| Missing tool or unsafe prompt | Stop and use paper; consult owner/IT if needed |

### 7.2 Fresh retake variation R-I (supplementary, not P or M)

Use only if needed for remediation. Ask a reviewer to hide the answer below; if no reviewer is available, record that fact and self-test with the key hidden. This is a new fictional SoC with CPU, integrated graphics, memory and USB controllers, one PCIe root port and external RAM. No separate chipset is stipulated. Storage protocol not supplied. Endpoint supports Gen4 x8; negotiated Gen3 x2 under a Gen3 x2 root port. USB host, cable and device support 10, 10 and 5 Gbit/s; actual 5 Gbit/s. A separate DC contract is 5 V × 2 A maximum; draw unknown. Accelerator discovered, driver state not reported. Built-in graphics driver bound. UEFI loader starts the kernel; root available, one required service reports failure. TPM presence unknown, Secure Boot enforcing, measurement evidence not exposed, encryption unknown. Model supply rated 400 W, output 240 W at 80% efficiency for 2.5 h, no thermal flag. EduIO DEST=0x0308, LEN=8; alternative DEST=0x7FFC, LEN=8; completion 5.2 ms, polls at 0, 1.5, 3, 4.5, 6 ms, 12 µs per check, IRQ accepted at 5.3 ms and handler work 25 µs. Exact ACK times not supplied. Reset for each route. Make new diagrams and calculations independently for every criterion that remained at 0 or 1. The full model still applies. Do not use this as a project or final mastery answer.

Retake self-check (after completing the fresh attempt): Gen3 x2 = 128/65 ≈ 1.969231 GB/s one-way encoding-adjusted; USB raw 625 MB/s; contract max 10 W, actual draw UNKNOWN. Unreported driver state is UNKNOWN rather than unbound; bound graphics does not prove successful operation. Valid 0x0308–0x030F, 8 bytes through 80; alternative 0x7FFC–0x8003 invalid (outside RAM). STATUS 0→2→1→0; pending only at completion in IRQ mode, cleared by ACK. Poll five checks, 60 µs CPU work, 800 µs detection delay; IRQ 100 µs delay, 25 µs CPU work, ACK exact times UNKNOWN. Required-service failure is at the normal user-space boundary after root availability, not proof of complete hardware failure. Secure Boot enforcement is the reported field, not proof of every application's integrity; TPM, measurement, encryption and verdict unknown. Input 300 W, loss 60 W, input energy 750 Wh = 0.75 kWh, output 600 Wh, loss 150 Wh, output load 60%; no thermal diagnosis. If any retake was guided, change values again with a reviewer or independently design a bounded new paper variant with a hidden key. Do not award independent credit based on this self-check alone.

## 8. Competency and progression gate

Score 0 = unable or incorrect, 1 = with help or incomplete, 2 = independently correct and explained. Pending is not a score. Record the first attempt and each retake rather than overwriting. All five competency domains below must reach 2 on an independent correct first attempt or a fresh retake. All critical fields and diagrams must match the assigned case; optional observation does not affect eligibility. Safety and evidence integrity are independent vetoes, not averaged scores. If either fails, stop, seek appropriate authorized support when necessary, restore honest evidence and repeat in paper mode. No pass until both vetoes are clear.

| Domain | Required independent evidence | Score / reference |
|---|---|---|
| Topology | I1 correct integration/external RAM, no separate PCH, storage protocol unknown, logical arrow meanings | Pending / ___ |
| Bandwidth and USB | Negotiated Gen4 x4 one-way ceiling, correct USB raw rate and 18 W contract maximum, distinct actual draw and limitations | Pending / ___ |
| Controller, notification and DMA | Four register spans and rights, both range decisions, correct 12-byte traces and pending flags, timing and ACK ordering, data/control paths and ownership | Pending / ___ |
| Boot and security | Discovery report (including explicit unbound), I4 ends at root failure, security table and distinct paths, no unsupported cause or trust claims | Pending / ___ |
| Power and cooling | Input/loss/energy and output fraction, W vs Wh, no thermal diagnosis without evidence, scope of states | Pending / ___ |

Discovery reasoning, included in the boot/security domain here, must also match the controller/driver explanations; it is not optional. Final evidence record and discrepancy log are required across all domains. Do not use an average or compensate for an incorrect safety-critical item. If no external reviewer is available, state that fact and verify with an independent redraw/explanation after hiding the key. The guided lab is not evidence of independent work. A correct independent retake demonstrates the missed competency but does not authorize changing the original fixture; keep both submissions and corrected I result.

### 8.1 Reference register pointers

Use the original module reference register and the corresponding lessons. Consult descriptive sections only, not repair or implementation procedures. Record source ID, version or scope and relevant section in your evidence. The following source IDs are inherited from the roadmap, not new citations embedded in a lesson.

| Source IDs | Appropriate use |
|---|---|
| R01–R02 | SoC and board distinctions, platform-specific resource mapping |
| R03–R04 | PCIe rates, encoding, one-way calculations and later-generation awareness |
| R05 | USB connector, data rates and power contracts |
| R06–R08 | Device I/O, DMA addresses/mappings and interrupt handling |
| R09 | Discovery and binding evidence |
| R10–R12, R18 | Firmware policy, boot path, kernel and platform comparisons |
| R13–R14 | Secure Boot, TPM and measured boot |
| R15–R18, R21 | Approved optional read-only inspection, only as allowed by lab README |
| R19–R21 | Thermal limits, ACPI classifications, power and energy |

### 8.2 Final independent submission record

- [ ] All I diagrams, link/power worksheets, address and byte tables, both notification traces and discovery report present.
- [ ] Initial reasoning retained and checked by a second method before consulting the key.
- [ ] No invented link, security, timing, thermal or failure-cause evidence.
- [ ] Corrected original I result and fresh retake evidence retained where needed.
- [ ] All five domains at independently demonstrated score 2; no pending critical field.
- [ ] Safety and evidence-integrity vetoes clear; no personal identifiers or real register/firmware access.
- [ ] Dated evidence and discrepancy log recorded in existing learning workspace and learning notes.

Once all gates pass, proceed to [Projects/README.md](../Projects/README.md). Do not reuse G or I as the Case P project output, and do not open the reserved Case M mastery answer before the final assessment. This lab is independent architectural reasoning, not professional hardware certification or live device testing.
