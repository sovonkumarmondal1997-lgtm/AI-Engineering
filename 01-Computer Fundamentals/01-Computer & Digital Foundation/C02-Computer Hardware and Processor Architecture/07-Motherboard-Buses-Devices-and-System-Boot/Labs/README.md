# Laboratory guide — Motherboard, Buses, Devices and System Boot

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `Labs/README.md`  
**Instructional version:** 1.0  
**Purpose:** Laboratory admission, safe working environment, repeatable practice, evidence collection, verification and progression.

## 1. Start here

Read this guide before either laboratory, even if you choose paper only. The aim is to use the twelve theory lessons together: follow a request through hardware and software, explain data/control/notification paths, trace startup boundaries and justify calculations and conclusions. A lab here is a controlled reasoning exercise, not an electrical bench, a firmware configuration tutorial or an operating system administration task. You do not have to own a particular machine, reveal its specifications, run a command, buy hardware or install anything.

The entire required practical pathway is possible with paper and pencil or plain Markdown diagrams in your existing authorized learning workspace. Optional read-only observation is supplementary: it cannot replace the assigned synthetic model, nor does a learner who chooses paper receive a lower score. Read the [module README](../README.md) for the module gate, source navigation and study order; keep your own dated records in [learning-notes.md](../learning-notes.md). The two lab task files provide the detailed assigned fixtures and expected results. Do not read a case's answer key before recording your own predictions.

### Laboratory navigation

| File | Role | Entry condition | Suggested focused time |
|---|---|---|---|
| `Labs/README.md` (this file) | Admission and procedure contract | Earlier module prerequisites; theory attempt 01–12; safety and evidence rules | Within lab allocation |
| [01-draw-device-io-and-boot-sequence-guided-lab.md](01-draw-device-io-and-boot-sequence-guided-lab.md) | Guided case G | Admission complete, relevant M competencies independently demonstrated | 2–4 h |
| [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md) | Independent case I | Guided deliverables verified, independent redraw successful | 2–3 h |

Total suggested focused lab time is 4–7 hours, plus remediation; this is not a deadline. The guide is read within that allocation. Optional live work, if chosen, is bounded separately and never occupies these full hours. Links to subsequent files are curriculum navigation and may become available as the module is developed.

```text
Modules 00–06 readiness + lessons 01–12 attempted
                |
       Lab admission and safety gate
                |
        G: guided paper exercise
                |
        Correct + independent redraw
                |
        I: fresh independent exercise
                |
       Verify / remediate / fresh retest
                |
       Project orientation -> P project
                |
       Practice + fresh module mastery M
```

Guided work is practice with a key after prediction. Independent work tests transfer to a different platform and failure scenario. Project P is an assessed artifact with its own acceptance criteria; the fresh final practical M is reserved for the final module assessment. Do not treat these as interchangeable submissions or copy outputs between them.

## 2. Admission and prerequisites

### 2.1 Earlier foundations

Return to the module README prerequisite table. For modules 00–06 you must independently demonstrate the required recall at score 2: study/safety/evidence conventions; component roles and OS; number systems and bit/byte units; signals and state; CPU loads/stores and cycles; cache/addressability/alignment; storage interface and persistence. No outstanding gaps are allowed. Review fractions, percentages, powers of two, time conversions and power/energy arithmetic. If a prerequisite is missing, do a fresh example with the earlier material rather than guessing.

### 2.2 Theory readiness record

All twelve theory lessons must have been attempted with at least guided understanding. Before starting a lab, every relevant master-now (M) outcome must be independently correct and explained. Both integrated labs draw on all twelve lessons, so review the entire table. I (introductory) outcomes require purpose and limits, not implementation; D (deferred) content is not an admission gate. Safety is always M. The table is deliberately blank: completing a file or reading a solution is not proof of competence.

| Lesson | Readiness demonstration (independent for relevant M topics) | Score / evidence |
|---|---|---|
| [01 — motherboard chipset soc and component connectivity](../01-motherboard-chipset-soc-and-component-connectivity.md) | Connectivity, chipset/SoC, shared links | Pending / ___ |
| [02 — address data and control buses](../02-address-data-and-control-buses.md) | Address/data/control information and abstract bus trace | Pending / ___ |
| [03 — pcie lanes generations and bandwidth](../03-pcie-lanes-generations-and-bandwidth.md) | Negotiated Gen 1–5 ceilings and later-generation caveat | Pending / ___ |
| [04 — usb and device interface basics](../04-usb-and-device-interface-basics.md) | Connector, rate, hub and power contract | Pending / ___ |
| [05 — device controllers and memory mapped io](../05-device-controllers-and-memory-mapped-io.md) | EduIO-v1 register map, permissions, range and state | Pending / ___ |
| [06 — polling interrupts and interrupt handling intuition](../06-polling-interrupts-and-interrupt-handling-intuition.md) | Polling, IRQ, detection delay and checking cost | Pending / ___ |
| [07 — direct memory access dma and cpu offload](../07-direct-memory-access-dma-and-cpu-offload.md) | DMA control/data/event arrows, bounds and ownership | Pending / ___ |
| [08 — device drivers and device discovery](../08-device-drivers-and-device-discovery.md) | Discovery, binding, initialization and uncertainty | Pending / ___ |
| [09 — bios uefi post and boot order](../09-bios-uefi-post-and-boot-order.md) | Firmware, POST and boot policy | Pending / ___ |
| [10 — bootloader kernel initialization and system startup](../10-bootloader-kernel-initialization-and-system-startup.md) | Loader, kernel, root and service readiness | Pending / ___ |
| [11 — secure boot and trusted platform module awareness](../11-secure-boot-and-trusted-platform-module-awareness.md) | Enforcement, measurement, TPM and encryption | Pending / ___ |
| [12 — power supply cooling thermal throttling and power states](../12-power-supply-cooling-thermal-throttling-and-power-states.md) | DC power, energy, efficiency, cooling and states | Pending / ___ |

For each row, locate your prior independent answer or draw a fresh example without the key. Record its date and notebook reference. If a row remains at 0 or 1 for a required M outcome, return to that lesson before continuing. Do not average away missing prerequisites.

### 2.3 Quick readiness rehearsal

Before accessing the lab key, demonstrate the following on an unrelated small paper example: mark the CPU, memory and device on a diagram; distinguish address, data and control; convert 8 Gbit/s to 1 GB/s before overhead and explain why it is a bound; describe the difference between a port shape and an operating rate; locate a fictional aligned four-byte register; distinguish notification from data movement; explain driver binding versus a successful operation; place firmware, loader, kernel and user space in a possible order; separate trust, measurement and confidentiality; explain why watts multiplied by hours give watt-hours. Use the lesson assessment questions for deeper testing. This rehearsal does not replace individual M outcomes or either assessed lab.

## 3. Mandatory safety contract

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

### 3.1 Permitted action categories

| Category | Permitted scope | Boundary |
|---|---|---|
| Paper work | Calculations, labeled diagrams, synthetic trace and failure predictions | No real device access or fault reproduction |
| Existing offline workspace | Small text and disposable diagrams, basic calculator if already available | No new curriculum files necessary; no confidential information |
| Documentation | Read relevant public specification and descriptive sections | Documentation's repair or privileged procedures are not lab permissions |
| Optional observation | Approved existing utilities, selected already exposed fields, authorized ordinary-user environment | Read only, stop at prompts or unexpected conditions |
| Paper fallback | All required work, any machine or no machine | Label SYN/CALC, never OBS |

Use no actual register reads or writes, no device reset, no driver bind/unbind, no firmware setup entry for this exercise, no security tests, no live electrical measurement and no boot-failure reproduction. No new tools are required. Do not use a corporate device without permission; an administrator account is not authorization to make changes. Do not follow repair suggestions from utility output or documentation. A synthetic invalid destination is analyzed on paper, not submitted to a device.

### 3.2 Stop, record, escalate

```text
Choose paper or approved observation route
  | paper -> use assigned case, label SYN/CALC
  | optional -> permission and existing tool confirmed?
       no / unknown -> paper
       yes -> one bounded read-only attempt
                  | unexpected prompt / warning / fault / time limit
                  |    -> stop, save only safe notes, contact owner/IT if needed
                  | available safe field -> record selected value and scope
                  | absent/uncertain -> UNKNOWN; choose paper fallback
```

If an inspection attempt approaches the two-minute limit, stop rather than waiting indefinitely or elevating. If a utility is absent, do not install it. If a permission error, security warning, heat, smell, noise or instability occurs, end live inspection; do not try a different invasive tool. Save work only if safe. Follow owner/IT guidance and seek qualified support for electrical or hardware concerns. Do not diagnose from a single symptom or change settings in an attempt to create evidence. You may continue paper work later when safe.

### 3.3 Admission evidence and vetoes

Write the date, selected route, earlier prerequisite records and theory readiness references. Explain at least five prohibited operations, why they are outside the lab and their safe alternative. Locate G and I and state where you will keep a separate evidence record for each. Create the blank template in section 7 and explain the stop rule and time limits. Score these independently. If any admission task is incomplete, remediate it before optional inspection. The paper pathway remains available; safety and evidence integrity are mandatory even there. A safety or evidence-integrity violation blocks completion regardless of technical scores.

## 4. Environment and resource limits

| Item | Requirement |
|---|---|
| Paper / Markdown | Primary medium for all required work |
| Calculator | Optional existing basic calculator; show units and intermediate steps |
| Graphical editor | Optional existing offline editor, only disposable non-sensitive diagrams |
| Hardware | No special device, peripherals or purchase required |
| Operating system | Use the OS already running; do not install another OS or boot a different environment |
| Access | Ordinary-user mode, owned/authorized machine, no elevation |
| Observation attempts | At most one inventory pass per tool and one repeat to confirm a non-sensitive field |
| Attempt duration | Under 2 minutes per attempt |
| Overall live inspection | Under 15 minutes total optional live work; not a target to exhaust |
| Evidence storage | Small text/diagram notes in existing authorized Stage 0 workspace; suggested total under 5 MiB |

For guided case G, if optional observation is chosen, select one existing approved tool and record at most three non-sensitive fields, separately from G. A real field can illustrate a distinction; it cannot change the fictional platform or satisfy a missing model calculation. For independent case I, no real observation is necessary. Do not generate workload even for a passive temperature reading. If the field is not already visible during ordinary idle/use, use UNKNOWN.

## 5. Approved existing observation tools

The following is the module roadmap's tool matrix. References to §5/§6 and the R identifiers are to the module roadmap, not extra prerequisites to access real hardware. Availability depends on operating system, hardware, permissions and version. These tools are optional; paper is sufficient. Never export full reports, use sensitive fields, copy raw command output or change configuration.

| Environment | Existing read-only route | Fields to record | Limits / fallback |
|---|---|---|---|
| Windows desktop | Start → search `System Information` (msinfo32); view System Summary | OS/CPU family, BaseBoard Product only if non-sensitive and exposed, BIOS Mode, Secure Boot State | Do not export NFO or reveal serial, machine name, BIOS version if policy forbids it. Not all fields on all systems. |
| Windows | Start → Device Manager; inspect existing device categories (Display adapters, Storage controllers, USB controllers) | Device class, broad model, driver status if exposed | Do not click Update/Disable/Uninstall/Scan, change properties, or view unique instance paths. Driver status not proof of physical link width. |
| Windows | Windows Security → Device security overview (if visible); optional ordinary user `powercfg /a` | TPM/security processor presence only if shown, available system sleep states | No key/TPM management, do not change security settings. `powercfg /a` lists support, not active state. |
| Linux native/VM | `lspci -nnk` if already installed; optional `lspci -t` topology | broad class, driver currently handling device if reported, topology relationship where clear | Do not use sudo, config writes, detailed dump flags or arbitrary addresses. VM/container reports exposed view, not host board. |
| Linux native | `test -d /sys/firmware/efi` using conditional below | EFI directory visible or not visible | Absence is UNKNOWN on VM/container/restricted OS. Presence not proof Secure Boot enabled. |
| Linux | optional `lsusb` if present; read-only broad inventory | USB device class or model, no serial | Cannot infer current power contract, endpoint throughput, exact port or cable capability; fallback fixture. |
| macOS | Apple menu → System Settings → General → About → System Report (or Option + Apple menu → System Information) | Chip/CPU family, hardware class, USB/Thunderbolt category if exposed | Avoid hardware serial/UUID and detailed report export; no Startup Security Utility, no recovery/reboot. Apple silicon boot is not a generic PC UEFI path. |
| Any | Existing passive health UI if already available without privilege | Optional reported temperature, named sensor/unit, ordinary workload context | No new thermal software, stress or settings. If no field, record UNKNOWN; use synthetic thermal fixture. |
| Paper fallback | Case G/I/P/M in §6 | synthetic hardware, control/data flows, calculations | fully satisfies assessed competency; no actual hardware observation implied. |

### 5.1 Windows route (optional)

On an authorized Windows desktop, use Start search for System Information or Device Manager, or Windows Security's Device security overview. Read only the selected existing values. In Device Manager, a broad class and a reported status are sufficient; do not view unique instance paths or interact with actions. If a field says the device is working, record only the reported status, not a conclusion that every use case is healthy. A firmware mode field is scoped to the running environment; it does not prove every boot stage succeeded historically. Secure Boot status does not prove TPM use, measured integrity or encryption. A security processor shown is not evidence that encryption is enabled. If already familiar with the ordinary-user terminal, the only power query approved here is `powercfg /a`, which reports available sleep states, not the current power state. Never change a power plan, initiate a sleep transition, run a diagnostic report or restart to demonstrate a state. If permission is requested or the expected field is unavailable, stop and select the paper route.

### 5.2 Linux route (optional)

Use only already available commands, one at a time. Read the following examples first; do not paste the whole block as an automatic collection script. If the shell is unfamiliar, choose paper. No elevated access or installation. The conditional only tests directory visibility; it does not read or alter firmware variables.

```sh
command -v lspci >/dev/null && lspci -nnk
command -v lspci >/dev/null && lspci -t
command -v lsusb >/dev/null && lsusb
if test -d /sys/firmware/efi; then
  printf '%s\n' 'EFI directory visible in this environment'
else
  printf '%s\n' 'EFI directory not visible; boot mode not established'
fi
```

| Expression | Meaning | Evidence limitation |
|---|---|---|
| `command -v` | Checks command resolution in the current shell | Does not establish authorization or suitability |
| `>/dev/null` | Discards availability-check standard output using the null device | Not a write to a physical storage resource |
| `&&` | Runs the right command only if the left succeeds | Missing tool is a stop condition, not a reason to install |
| `lspci -nnk` | Lists PCI functions with names/codes and available driver information | A current driver is different from a candidate module; omit codes and paths in notes |
| `lspci -t` | Shows the exposed PCI bus/bridge tree | Does not prove physical motherboard wiring, negotiation or host topology in a guest |
| `lsusb` | Lists exposed USB devices | Does not establish cable capability, negotiated power or achieved throughput |
| `test -d` | Checks whether the supplied path resolves to a directory | Negative result may reflect visibility restrictions; not proof of legacy boot |
| `printf` | Displays the specified text | Output is a label for the check, not a new firmware measurement |

`lspci -nnk` can show the driver currently handling a device and candidate kernel modules. Do not equate the latter with an active driver. Missing information is UNKNOWN unless a reliable report explicitly establishes absence. An EFI directory is evidence of an exposed EFI environment, not an enforcement verdict. Avoid raw sysfs reads/writes, configuration dumps, real device addresses, firmware variables and logs. No script needs access to those resources. Do not run these commands on behalf of the learner as a test of the fictional fixtures.

### 5.3 macOS route (optional)

On the Mac already running, inspect the System Information categories through the approved menu path in the matrix if exposed. Record only broad chip/CPU family and an authorized device class or interface category. Avoid serials, hardware UUIDs, account identifiers and report exports. A connector category is not proof of a negotiated rate. Apple silicon has a platform-specific startup path; do not label it as a PC UEFI path merely because a similar term appears. Do not enter recovery or security utilities, change startup policy, reboot or inspect secrets.

### 5.4 Select an evidence route

Choose one route before working: paper only (recommended when unfamiliar), or paper plus a bounded authorized observation. State which specific field you intend to record and what it would and would not demonstrate. If the route is not available, record UNKNOWN with reason, then use the assigned case. A passive health reading is optional only if already visible, safe and appropriate; no new sensor software, stress or changing controls. A temperature or frequency alone is not a thermal diagnosis. If observing a VM or container, label the exposed environment and do not infer the physical host topology. Paper cases are independent of your OS and hardware.

## 6. Case selection and repeatability

| Case | Purpose | Evidence rule |
|---|---|---|
| G | Guided UEFI PC and PCIe device I/O | Predict first, consult G key after attempting; independently redraw at least one diagram |
| I | Independent SoC and root-failure variation | Use I inputs; new diagrams and trace; no copying G values or key |
| P | Assessed project with two boot paths and DMA routes | Separate deliverables and rubric; do not submit lab artifacts as P |
| M | Fresh module practical | Reserved for final independent mastery; do not preview its key |

The full assigned inputs and keys belong to their task files and the shared case pack in the module roadmap §6. This guide deliberately does not duplicate the case keys, so that you can attempt the later tasks honestly. Locate G in the guided lab and I in the independent lab when those files are available. Use the specified case's own topology, link capabilities, buffer and timing, firmware policy, trust evidence and power values. Do not transfer assumptions from G into I, or use a live observation to fill a missing synthetic field. The cases are SYN, their calculated outputs CALC, and none represents a particular manufactured platform.

### 6.1 Repeatability protocol

1. Record case ID and model version, input assumptions, mode and attempt number.
2. Start with a fresh copy of the case and reset the fictional controller/RAM/IRQ state as specified. Use EduIO-v1 from lessons 05–08 without adding registers, changing permissions or inventing completion times.
3. Predict register offsets, buffer validity, event sequence and diagrams before comparing to the key. Never START an invalid destination in a real or modeled valid trace; describe why the invalid request must be rejected on paper.
4. Calculate using exact values and convert units before rounding. Record both arithmetic and assumptions.
5. Verify every node and arrow against input facts. Compare polling and interrupt traces; distinguish detection from completion and handler work. Verify the final payload and ACK state without treating paper results as measurements.
6. Check boot path and failure boundary; distinguish stages reached from those not reached or unknown. Separate trust enforcement, evidence and encryption. Check power balance and thermal evidence.
7. Preserve your first attempt; locate first divergence, document corrections and repeat the relevant task independently with a fresh case or values. If you read the answer first, it is guided work, not independent evidence.

Use the exact 16-bit EduIO-v1 address map, register contract and source bytes from lessons 05 and 07, including the fictional identity mapping/coherence assumptions. Real DMA ownership and synchronization requirements differ. No executable register or hardware manipulation is permitted.

## 7. Evidence integrity and recording

### 7.1 Evidence vocabulary

| Label | Meaning | Example of legitimate use |
|---|---|---|
| SYN | Supplied synthetic specification or exercise | Assigned G link width or controller state |
| CALC | Derived result under explicitly stated assumptions | Computed line ceiling or paper byte trace |
| VENDOR | Genuine published specification with exact model and source | Rated interface capability from official model documentation |
| OBS | Learner's actual, authorized selected observation | An explicitly visible driver-status field, if actually inspected |
| UNKNOWN | Not exposed, unsupported or unverified | Unreported driver or cable capability |
| DOC | Reference-supported mechanism | General host-driver or boot-manager role |

An expected result is not an observation. A capability is not a negotiated state. An omitted field is not a negative assertion. A generic reference describes mechanism, not your board or OS. A calculated bound is not a benchmark. In a mixed worksheet attach the correct label to each field, not a blanket label to every result. Never fabricate dates, scores, data, reports, screenshots or hardware evidence.

### 7.2 Original lab evidence template

Copy this template to your existing learning notes or authorized worksheet. Fill genuinely, not by copying the expected key as OBS.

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

### 7.3 Blank worksheet for predictions and checks

| Evidence ID | Case / task | Input and label | Prediction / CALC | Key or permitted OBS (label) | Difference and scope | Correction / retest |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Keep expected/calculated values separate from actual observations. If paper only, the observed/evidence field is a paper trace, not OBS; write "paper only; no host inspection". The optional OBS field may remain UNKNOWN or not applicable. A discrepancy may be a calculation error, a different assumption, a different direction, a model mismatch, or missing evidence. Do not force agreement by changing inputs or converting UNKNOWN into a value.

### 7.4 Diagram and trace annotation

For each diagram write case, attempt, legend, model assumptions and endpoints. Distinguish physical and functional topology; arrows describe the named request/data/event direction, not necessarily dedicated wires. Use distinct labels for control, payload, IRQ/notification, power and trust. Separate supported evidence from inferred edges. Include a named shared path and its direction if assigned. For an invalid branch show the failure boundary, not a successful downstream operation. A plain text diagram is acceptable; use a reader or independent redraw to check clarity.

| Step / time (if given) | Initiator → target | Action and data | Before state | After state / pending event | Evidence / assumption |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Do not invent times where only event order is specified. Use consistent labels and exact supplied state semantics. The trace is symbolic, not runnable device code.

### 7.5 Example of a bounded record (illustrative only)

A new hypothetical example, not G or I: a synthetic link is specified as 2 Gbit/s raw in one direction and a 250 MB payload must cross it once. The calculation is 2 Gbit/s divided by 8 = 0.25 GB/s = 250 MB/s before overhead; ideal lower transfer-time bound is 1 s. It is not an actual USB mode assertion or measured device performance. No observation was performed; actual throughput is UNKNOWN. A learner should record the exact given values, unit conversion, direction and scope, then compute the duration independently in bytes and seconds. If a real tool reported a different rate, do not substitute that rate into the synthetic example. The purpose is to illustrate evidence labels, not provide a case key.

### 7.6 Source and evidence navigation

Use the module roadmap §11 source register and [module README source navigation](../README.md#8-source-navigation). Preserve source IDs and exact assumptions. For each checked claim record the public document title, revision/model, relevant section, date actually accessed, and what it supports; do not imply that a document proves a learner observation. For optional routes the relevant reference IDs are R15–R18 and R21; read descriptive sections only. For technical work use R01–R02 connectivity, R03–R04 PCIe, R05 USB, R06 MMIO, R07 PCI/DMA, R08 IRQ, R09 driver binding, R10–R12 startup, R13–R14 security, R19–R21 thermal/power. The source register is navigation, not a new task to configure hardware. If a reference is inaccessible, record UNKNOWN and use another approved descriptive reference or revisit later. Do not follow commands beyond the approved lab boundary.

## 8. Guided lab G — deliverable orientation

Open [the guided lab](01-draw-device-io-and-boot-sequence-guided-lab.md) only after admission. The complete procedure and fixture are there; the following table is a navigation checklist, not the expected answer key.

| Required artifact | Purpose and review focus |
|---|---|
| G1 | Component topology, CPU/direct and chipset paths, named shared resource, power and bus/lane insets |
| Link budget | Capability vs negotiated value, encoding, direction, unit, ceiling and limitations |
| G2 | Controller resource and RAM, four register widths/permissions, valid destination interval |
| G3a and G3b | Polling and interrupt flows, separate DMA payload, control and notification paths |
| Address/byte trace and timing worksheet | Reset, START, busy, completion, detection, ACK; timing and cost boundaries |
| Lifecycle classification | Discovery, binding, initialization and limited evidence |
| G4 | Boot policy, fallback, loader, kernel/optional early user space, root and readiness; failure branch and platform-specific inset |
| G5 | Trust enforcement, measurement and TPM, unknown encryption, power calculations and cooling/state inset |
| Evidence / discrepancy record | Separate dated predictions, calculations, scope, corrections and verification |
| Independent redraw | Rebuild at least one diagram from a blank page, explain arrows and assumptions without reference |

Check the detailed lab file for all required deliverables. A correct guided first attempt is score 1 until independently explained/redrawn. Do not proceed merely because the key matches; demonstrate independent understanding and clear both vetoes. Ask a reviewer or yourself after a break to read the diagrams without your explanation. If unclear, revise labels and repeat the redraw. No real hardware action is needed.

## 9. Independent lab I — deliverable orientation

Open [the independent lab](02-independent-practice-and-evidence.md) only after G completion and independent redraw. Make a fresh record and keep I's key hidden until predictions and checks are complete. I differs in integration, hardware interfaces, driver evidence, buffer and timing, and startup failure boundary. Do not assume the same chipset or storage protocol.

| Required artifact | Purpose and review focus |
|---|---|
| New SoC topology | Identify integrated and external components, known and unknown edges |
| Link and power worksheet | Negotiation, direction, ceiling, contract vs actual draw, efficiency and energy |
| Discovery evidence report | Explicitly bound/unbound vs UNKNOWN; no hardware-health inference |
| Register and I/O diagrams | Correct fictional map, valid/invalid buffer, separate payload and notification |
| Event trace | Case-specific state, pending event, final data and timing; do not invent ACK time |
| Failed boot diagram | Stop at reported failed boundary; mark later stages not reached or unknown |
| Trust and thermal reasoning | Distinguish evidence and absent fields; no invented diagnosis |
| Evidence / discrepancy log | First predictions, second checks, corrections and independent retest |

Completion requires score 2 in topology, bandwidth, controller/notification/DMA trace, boot/security and power, on the first correct independent attempt or a fresh retake. Every critical field must match the case and calculations, with no unsupported physical claims. No screenshots required. Real observation is not required. Do not copy G's diagrams with only names changed; start from I's facts.

## 10. Verification and correction procedure

Use at least one independent check for each calculation or trace where feasible. A second method should be meaningfully independent, not the same arithmetic pasted twice. The following is a review method, not a replacement for the task-file acceptance criteria.

| Area | Verify | If wrong, safe correction |
|---|---|---|
| Topology | All named edges and shared paths match case, unknowns marked | Redraw from input list; no physical inspection |
| PCIe | Gen 1–5 conventional formula, width, encoding, decimal units, direction; Gen 6/7 caveat | Recalculate exact fractions, compare one-way vs aggregate; no forced negotiation |
| USB | Rated vs negotiated rate, raw bits-to-bytes, separate power contract | Recompute in base units; no plugging in devices |
| Address map | Base + offset, width, alignment, inclusive end and RAM containment | Convert hex to decimal and check end independently; no real MMIO |
| Controller and DMA | Correct source prefix, unchanged neighbors, status and pending transitions, ownership | Reset paper case, find first divergence; no executable device requests |
| Notification | Poll count, first visible DONE, detection vs CPU cost, event order | Convert all times to µs and recompute; no interrupt generation |
| Drivers | Discovery/binding/operation evidence distinct | Correct unsupported statements to UNKNOWN; no driver changes |
| Boot | Actual attempted entries, authorized/rejected path, reached vs not reached | Trace from reset with correct branch; no firmware changes or reboot |
| Trust | Enforcement, measured evidence, key protection and encryption separate | Remove unsupported integrity verdict; no security tests |
| Power / cooling | DC assumption, capacity vs consumption, efficiency balance, Wh/kWh, thermal flag | Check W × h and input = output + losses; no measurement or stress |

### 10.1 Discrepancy record

| Attempt | First incorrect statement / value | Error category | Explanation | Revised result | Fresh check / evidence |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Keep original and revised values. Describe the prevention rule in your own words. The [learning notes](../learning-notes.md) include the module's error register and remediation protocol. Examples of errors include mixed units, wrong address/range, wrong topology or sequence, unsupported assumption, and evidence/safety boundary violation. On any safety violation stop the relevant activity and follow escalation; remediation is not retroactive permission to perform a prohibited action. On any evidence-integrity failure correct the record explicitly and repeat honestly.

## 11. Mastery, completion and progression

The scale is noncompensatory: 0 = unable or incorrect; 1 = with help or incomplete; 2 = independently correct and explained. Pending is not a numeric score. Assess yourself only after demonstration, not after reading a key. Safety and evidence integrity are independent vetoes, not marks to average. Guided work must be followed by independent explanation/redraw. Independent work must be based on fresh inputs. Paper-only meets the same competency requirements.

| Admission competency | Evidence required | Status / score |
|---|---|---|
| Prerequisites | Earlier recall and relevant M outcomes independently correct | Pending / ___ |
| Permitted/prohibited actions | Explain boundary, identify at least five prohibited operations and safe alternatives | Pending / ___ |
| Fixture navigation | Locate G and I, distinguish project P and reserved M | Pending / ___ |
| Evidence template | Create blank record and explain SYN/CALC/VENDOR/OBS/UNKNOWN/DOC | Pending / ___ |
| Safe route and stop rule | Choose paper or authorized observation, explain limits and escalation | Pending / ___ |

### Completion checklist (fill after work)

- [ ] Entry prerequisites and applicable theory M outcomes independently demonstrated.
- [ ] Lab admission explained independently; blank evidence template prepared; selected safe route recorded.
- [ ] Guided G deliverables exist and required calculations/flows are correct after correction.
- [ ] Independent guided redraw/explanation successful.
- [ ] Independent I attempted before key, separate records and new diagrams complete.
- [ ] I required competencies scored 2; critical fields correct; second checks documented.
- [ ] Discrepancies corrected with a fresh retest where required.
- [ ] Evidence labels, assumptions, sources and dates recorded honestly; unknowns retained.
- [ ] No unauthorized operations or sensitive disclosures; safety and evidence integrity vetoes checked separately.
- [ ] Both labs completed before proceeding to assessed project orientation.

If any required item is pending, do not claim lab completion. Record the next remediation task in learning notes. No final module score or project acceptance is awarded by this README. After both labs are complete, proceed to [Projects/README.md](../Projects/README.md), [project acceptance criteria](../Projects/project-acceptance-criteria.md) and [project task](../Projects/01-draw-device-io-and-boot-sequence.md) in the prescribed project sequence; consult the root module's navigation for exact order. Later, use [practice questions](../practice-questions.md) and [module review and mastery check](../module-review-and-mastery-check.md). Final mastery requires its own fresh demonstration; do not preview the M key here.

### Admission self-check — explain before consulting the answer

1. Can a paper-only learner obtain score 2? Why?
2. What must you do if a command is not available or needs elevation?
3. What is the difference between a synthetic link rate, a published capability and a genuinely observed negotiated link?
4. Why is a reported bound driver not proof of complete health?
5. Why should you not read the independent case's key before the first prediction?
6. What are the per-tool, per-attempt and overall optional inspection limits?
7. Why can a missing EFI directory in a restricted environment not establish legacy BIOS?
8. Identify at least five prohibited operations and explain a safe alternative for each.

**Self-check guidance (after attempting):** Paper is fully valid if independently explained and verified; stop at unavailable tools or permission prompts, no install/elevation. SYN is assigned, VENDOR is a real published rated capability, OBS requires an actual authorized field. Binding is a limited lifecycle fact. Reading the key first makes the attempt guided. The limits are at most one pass and one confirmation repeat, under two minutes per attempt, under fifteen minutes overall. Restricted visibility is not proof of firmware mode. For example, do not open a PSU (draw the power path), change boot order (trace policy on paper), clear TPM (draw trust paths), install a driver (classify inventory), or use raw MMIO (trace EduIO-v1). Use a fresh question or example if you saw these answers before testing yourself.

## Next learning activity

[01-draw-device-io-and-boot-sequence-guided-lab.md](01-draw-device-io-and-boot-sequence-guided-lab.md) — Case G. Begin only when the admission gate is clear. Keep this guide available during both labs; do not treat it as permission to exceed the mandatory boundaries.
