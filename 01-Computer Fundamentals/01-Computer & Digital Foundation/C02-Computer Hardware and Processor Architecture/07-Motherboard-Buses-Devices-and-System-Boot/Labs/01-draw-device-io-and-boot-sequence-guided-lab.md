# Guided laboratory 01 — Draw device I/O and the system boot sequence

**Module:** 07-Motherboard-Buses-Devices-and-System-Boot  
**Curriculum:** 01-Computer Fundamentals / 01-Computer & Digital Foundation / C02-Computer Hardware and Processor Architecture  
**Version:** 1.0  
**Assigned case:** G — fictional UEFI PC and PCIe device I/O  
**Mode:** paper SYN / CALC; optional separate status-only OBS  
**Focused learning allocation:** 2–4 hours, excluding remediation

## 1. Purpose, entry gate and expected outcomes

This laboratory connects the twelve lessons into one inspectable engineering model. You will reason from supplied facts, draw data/control/event paths, compute link ceilings, trace a small hardware controller, explain startup and trust boundaries, and check a power budget. This is a guided lab, not a hardware benchmark, driver implementation, electrical experiment or assessed project. A paper solution earns the same credit as one supplemented by safe observations. Do not move to the independent case until you can explain and redraw the guided result without copying.

Read [the laboratory README](README.md), [module README](../README.md) and [learning notes](../learning-notes.md). The module 00–06 entry checks must be independently correct (score 2); all twelve lessons attempted and all relevant M outcomes independently demonstrated. If any required result is still at 0 or 1, revisit the indicated lesson before the corresponding activity. I means introductory awareness; D means deferred. Neither requires implementing advanced interfaces. Safety is always M.

| Lesson | Required application in this lab |
|---|---|
| [01](../01-motherboard-chipset-soc-and-component-connectivity.md) | Distinguish CPU-direct paths, memory controller, PCH and shared uplink |
| [02](../02-address-data-and-control-buses.md) | Distinguish address, data and control information |
| [03](../03-pcie-lanes-generations-and-bandwidth.md) | Use negotiated Gen 3/4 lanes and one-way encoding-adjusted ceilings |
| [04](../04-usb-and-device-interface-basics.md) | Separate connector, link data rate, hub sharing and power |
| [05](../05-device-controllers-and-memory-mapped-io.md) | Decode register locations, widths, permissions and allowed states |
| [06](../06-polling-interrupts-and-interrupt-handling-intuition.md) | Compare notification paths, delay and CPU work |
| [07](../07-direct-memory-access-dma-and-cpu-offload.md) | Trace payload movement, buffer validity and ownership |
| [08](../08-device-drivers-and-device-discovery.md) | Interpret binding versus unknown state |
| [09](../09-bios-uefi-post-and-boot-order.md) | Firmware selection and permitted fallback |
| [10](../10-bootloader-kernel-initialization-and-system-startup.md) | Loader, kernel, optional early user space, root and services |
| [11](../11-secure-boot-and-trusted-platform-module-awareness.md) | Separate authorization, measurement and confidentiality |
| [12](../12-power-supply-cooling-thermal-throttling-and-power-states.md) | Input power, efficiency, energy, thermal evidence and states |

Use pen/paper or small Markdown text diagrams, with an existing calculator if desired. No programming environment, devices or downloads are required. Use the existing learning workspace; store a dated G submission and correction log there, not in additional curriculum files. Keep the answer section hidden until initial predictions and calculations are recorded.

### Completion target

Create diagrams G1, G2, G3a, G3b, G4 and G5 (six named diagrams), including specified insets; a component table, link budget, both traces, timing worksheet, lifecycle and trust reasoning, power worksheet, evidence table and discrepancy log. Verify all critical values and arrows. Redraw at least one diagram independently from a blank page, with explanation. Record the score only after performing the activity; no learner completion is presumed.

## 2. Mandatory safety and evidence contract

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

No real address dereference, MMIO access, DMA mapping, interrupts or boot trials. The words START, ACK, read and write in G are abstract paper events. For optional observation choose **one** approved existing tool from the lab README, record at most three non-sensitive fields, and follow its documented route in normal user mode. Record the environment (native, VM, container or unknown), context and actual date. Do not capture raw reports, identify exact hardware paths, or use actual observations to silently alter the G specification. If the field is absent, record UNKNOWN, then return to the paper route. A real system is not a substitute for the synthetic case.

| Label | Meaning and application |
|---|---|
| SYN | Assigned model, diagram or example, never actual hardware |
| CALC | Mathematical or model-derived result, with assumptions |
| VENDOR | Published product capability tied to genuine model and source |
| OBS | Actual permitted learner observation, separately recorded |
| UNKNOWN | Unavailable, unsupported or unverified information |
| DOC | Reference-supported mechanism, not device-specific observation |

CPU means central processing unit; GPU graphics processing unit; RAM random-access memory; PCH platform controller hub; PCIe Peripheral Component Interconnect Express; USB Universal Serial Bus; SSD solid-state drive; NVMe Non-Volatile Memory Express; MMIO memory-mapped input/output; DMA direct memory access; IRQ interrupt request; IOMMU input/output memory management unit; UEFI Unified Extensible Firmware Interface; TPM Trusted Platform Module; PCR Platform Configuration Register; PSU power supply unit; ACPI Advanced Configuration and Power Interface. `0x` marks hexadecimal. B is byte, b bit; GB/s and MB/s are decimal, MiB and GiB binary. Arrow meaning must be stated; arrows show logical information flows, not necessarily individual wires.

## 3. Assigned input — Case G (SYN)

Copy the following fixture as the immutable input. All numbers and statuses are fictional; do not look for a commercial PC with these exact properties.

| Field | Supplied model assumption |
|---|---|
| Platform | Fictional desktop PC, CPU-integrated memory controller, RAM, PCH via one shared 4 GB/s directional uplink (separate from PCIe link formula) |
| GPU | CPU root-port connected; endpoint max Gen 4 x16; port electrical capability Gen 3 x8, explicitly negotiated Gen 3 x8 |
| SSD | CPU root-port connected; NVMe over PCIe Gen 4 x4, negotiated Gen 4 x4 |
| Peripheral | EduIO controller connected via PCH; USB host via PCH, hub with 10 Gbit/s rated upstream; peripheral/cable 5 Gbit/s negotiated path (synthetic) |
| Driver evidence | GPU and storage drivers reported bound; EduIO driver known available; USB peripheral driver status not reported |
| Boot | UEFI, Linux/systemd; entry A missing, B authorized, policy permits fallback to B, kernel and optional initramfs available, root available, services ready |
| Security | Secure Boot enforcing; entry B authorized/not revoked, loader verifies kernel under stated OS policy; TPM present; measured-boot evidence assumed recorded; encryption unknown |
| Power | 300 W modeled DC output, 90% efficiency, 650 W rated output, 3 h constant load; thermal condition unknown; ACPI S0 active |

EduIO-v1 contract in 4.5 and source bytes in 4.7. G uses destination 0x0100, LEN=8; reset RAM buffer to zeros, IRQ pending=false. In both modes completion visible at t=3.4 ms, transfer starts t=0. For polling mode no IRQ; check at 0,1,2,3,4 ms (20 µs CPU work each). At t=4 ms the driver begins the check that sees DONE, verifies the buffer and ACKs at t=4.1 ms (ACK time supplied, not derived). Interrupt mode: handler notification begins t=3.45 ms, handler work 30 µs, check and ACK by t=3.48 ms in simplified model. No extra notification. The read-only source is always unchanged. A comparison of completion paths uses detection/notification time, not end-to-end handler completion, and ignores common setup/work. No event may be observed before the model completion.

In the copied fixture, section numbers 4.5 and 4.7 refer to the module roadmap; the complete relevant contract appears below. The 4 GB/s uplink is a stipulated one-direction capacity, not a PCIe-generation calculation. Physical slot shape, USB connector shape, actual cable power capabilities, exact firmware storage attachment, real performance, memory rate and thermal values are not given. Record these as UNKNOWN rather than guessing. The case is a functional model: the driver availability field is not evidence of actual binding, but the paper I/O trace stipulates the driver actions as a separate exercise assumption.

### 3.1 EduIO-v1 contract (SYN)

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

The device's read-only source bytes (hex) are `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`. Each run starts fresh. The destination is zeroed initially; completion copies the requested prefix atomically **in this teaching model only**. Mapping is identity and the buffer coherent in this fictional example. Real systems can require non-identity mappings, DMA access permissions, memory ordering, cache synchronization and ownership transitions. Do not infer actual MMIO addresses or implement a driver.

### 3.2 Working method and time plan

| Step | Activity | Suggested minutes |
|---|---|---:|
| 1–3 | Copy fixture, topology and link calculations | 35–65 |
| 4–6 | Memory map, two I/O diagrams and trace calculations | 40–75 |
| 7–8 | Lifecycle and firmware-to-services diagram | 20–35 |
| 9 | Trust paths, power and cooling | 15–35 |
| 10 | Check, correction log and independent redraw | 10–30 |

Total 120–240 minutes. Flexible learning allocation, not a deadline. Optional live inspection limits remain separate. Start a row in the evidence worksheet before each group of steps. Record input facts and predictions, then perform calculations; consult the worked key only after an initial attempt. If you cannot draw a complete diagram, first write nodes and edges as a table, then convert it to a diagram. A readable text diagram is sufficient.

## 4. Implementation — prediction and construction worksheets

### Step 1 — Component inventory and scope

Copy the table from section 3. Build a component inventory using the blank template. For each row distinguish its role, physical connector (if specified), logical path, and evidence. Include firmware storage and the PSU without inventing a bus or rail. Write which links are direct versus shared. Mark exact physical slot shape and USB power contract UNKNOWN. Optional observation, if chosen, must be recorded in a separate section and does not change any G inputs.

| Component | Role | Physical connector / package | Logical connection | Provenance |
|---|---|---|---|---|
| CPU and memory controller | ___ | ___ | ___ | ___ |
| RAM | ___ | ___ | ___ | ___ |
| GPU | ___ | ___ | ___ | ___ |
| NVMe SSD | ___ | ___ | ___ | ___ |
| PCH | ___ | ___ | ___ | ___ |
| EduIO controller | ___ | ___ | ___ | ___ |
| USB host controller / hub | ___ | ___ | ___ | ___ |
| USB peripheral / cable | ___ | ___ | ___ | ___ |
| Firmware storage | ___ | ___ | ___ | ___ |
| PSU / regulators | ___ | ___ | ___ | ___ |

### Step 2 — G1 topology, bus inset and PCIe lane inset

Draw CPU and its integrated memory controller, RAM, two distinct CPU root ports, GPU and SSD; then PCH with one shared directional uplink, EduIO and USB host/hub/peripheral. Annotate the paths, negotiated rates and the scope of the 4 GB/s limit. Add firmware as a functional startup block, with physical attachment unknown. Use a separate power inset, not a data bus. Draw both directions where requests and responses flow, but never imply simultaneous equal bandwidth. Label every edge with its meaning and evidence.

For the address/data/control inset use the simple eight-bit bus teaching model from lesson 02, not the actual EduIO bus wiring. Show read and write direction, request validity and completion. Predict the returned value when `0x2A` initially holds `0x15`, then the result after the fictional write of `0xC3`. For the PCIe inset show lane 0 and lane 1, each with one transmit and one receive path, and note that the rest of xN lanes operate together. Draw the GPU link as x8, not x16 simply because of endpoint rating. Check that the SSD is not connected behind the PCH in G.

### Step 3 — Link budget and contention

Use only the assigned operating modes. For conventional Gen 1–5 binary-signaling non-FLIT links, with R in GT/s/lane, line-encoding efficiency e and negotiated lane count n, one-way ceiling in decimal GB/s is `R × e × n / 8`. For Gen 3 and 4, e = 128/130; their R values are 8 and 16 respectively. Retain exact fractions until the final rounding. This does not include all packet overhead or device limitations. For USB nominal rate r Gbit/s, raw byte-rate conversion is r/8 GB/s, before additional overhead. Use min of required path ceilings where applicable; a shared resource limits aggregate demand in the modeled direction, not each device's individual share.

| Path | Endpoint capability | Port/cable capability | Negotiated rate or width | Encoding / direction | Ceiling with units | Limitations |
|---|---|---|---|---|---|---|
| GPU | ___ | ___ | ___ | ___ | ___ | ___ |
| SSD | ___ | ___ | ___ | ___ | ___ | ___ |
| USB peripheral | ___ | ___ | ___ | ___ | ___ | ___ |
| PCH shared path | ___ | ___ | ___ | ___ | ___ | ___ |

Compute GPU and SSD independently. Compute ideal lower time bound for a **decimal 1 GB** GPU payload in the stated direction, assuming the same link and all bytes traverse it. Explain why the GPU rating is not its negotiated mode and why the PCH cap is not automatically on the GPU/SSD paths. In a separate supplementary SYN example, suppose two simultaneous requests on the PCH need 3 and 2 GB/s in the same direction. Compute aggregate demand and excess; do not assign a per-device rate. Explain why an advertised USB hub uplink of 10 Gbit/s does not establish a 10 Gbit/s peripheral transfer. Do not infer connector or power from speed. State how later PCIe generations change the calculation model (awareness only).

### Step 4 — G2 address map and buffer validation

Draw the 16-bit byte-addressable space. Compute capacity, RAM range size and controller resource size. Mark the unassigned range as unspecified/unusable in the model. Label the four word addresses, offsets, byte spans and permissions. Make the address arithmetic visible: `register address = resource base + offset`; `last byte = start + width in bytes − 1`. Compare a RAM byte at `0x0100` with the 32-bit STATUS word at `0x8000`; numerical addresses require an address-map context.

| Register | Offset | Word address | Inclusive last address | Width / permissions | Role |
|---|---|---|---|---|---|
| STATUS | ___ | ___ | ___ | ___ | ___ |
| DEST | ___ | ___ | ___ | ___ | ___ |
| LEN | ___ | ___ | ___ | ___ | ___ |
| CMD | ___ | ___ | ___ | ___ | ___ |

Compute `DEST + LEN − 1`, test four-byte alignment, allowed lengths and RAM containment. For the practice variation `DEST=0x7FF8, LEN=12`, state invalidity without issuing START. No partial register access or invalid action is executed. Write the destination byte addresses in order and initially zero contents. Identify which bit means DONE and which means BUSY. Distinguish a register write being accepted from completion of the payload transfer.

### Step 5 — G3a polling and G3b interrupt-driven DMA

Draw two diagrams from the same reset state. Both must show app request to OS driver; preparation/mapping; abstract DEST, LEN and START; controller source -> DMA engine -> PCH -> CPU-side memory subsystem -> RAM buffer; completion; driver validation/synchronization; ACK; result to app. Explicitly label logical direction/type on each arrow. Keep the payload off the CPU instruction-by-instruction copy path; distinguish the interconnect from CPU registers. Include the CPU's setup and completion work, mapping lifetime, memory ownership, verification and synchronization. In G the buffer is assumed coherent and the mapping identity; real APIs and hardware vary.

G3a: status checks from driver to controller, status response back; repeat while BUSY, first DONE after completion; no pending interrupt. G3b: controller raises one pending IRQ only at completion, platform routes it to CPU/OS, handler checks DONE and acknowledges; no periodic checks needed for the assumed run. A notification does not carry the payload. Do not imply the CPU must be idle while DMA runs, or that an interrupt stops every CPU core. Use separate logical arrows for app result and payload movement. Explicitly mark ACK as clearing the event/state, not erasing RAM.

### Step 6 — Trace and timing prediction

For each mode start anew with zeroed buffer, no pending IRQ and unset parameters. Use the state table as a worksheet, retaining event order at t=0: START before first polling check. The polling check begins at the stated time; the first DONE check is at t=4 ms. Record the exact supplied ACK time rather than deriving it from check cost. For IRQ mode record 3.45 ms notification start and the simplified 3.48 ms ACK point; do not assume real hardware handler duration equals elapsed time.

| Phase | Time (if supplied) | STATUS decimal / BUSY / DONE | Pending IRQ | Buffer bytes | Ready for app? |
|---|---|---|---|---|---|
| Reset | ___ | ___ | ___ | ___ | ___ |
| Configuration | ___ | ___ | ___ | ___ | ___ |
| START | ___ | ___ | ___ | ___ | ___ |
| Busy phase | ___ | ___ | ___ | ___ | ___ |
| Completion | ___ | ___ | ___ | ___ | ___ |
| Detection / validation | ___ | ___ | ___ | ___ | ___ |
| ACK | ___ | ___ | ___ | ___ | ___ |

Duplicate this table for IRQ mode. For the grouped BUSY row, also record each polling timestamp individually. Calculate detection delay as first successful notification/check time minus completion time. Calculate CPU notification work from the number of checks times cost per check, and compare with stated handler work. Convert milliseconds to microseconds explicitly (1 ms = 1000 µs). Exclude common setup and processing from both paths. State whether final bytes match, whether the source changes, and whether ACK modifies the payload. Explain why these results do not establish real-world performance or a universal preference for interrupts. If desired, use the earlier lesson 07 2 GB/s engine example only as a theoretical 8 B transfer component, never derive the given 3.4 ms from it.

| Metric | Polling prediction | Interrupt prediction |
|---|---|---|
| Completion | ___ | ___ |
| Check timestamps or handler start | ___ | ___ |
| Detection delay (ms and µs) | ___ | ___ |
| CPU notification cost (µs) | ___ | ___ |
| ACK time | ___ | ___ |
| Final STATUS / IRQ pending | ___ | ___ |
| Final payload | ___ | ___ |

### Step 7 — Driver lifecycle mini-flow

Draw discovery/enumeration -> matching -> binding/initialization -> usable interface if successful -> application operation. These stages are conceptual; matching and initialization details differ by OS. Classify GPU, SSD, EduIO and USB peripheral from G. Explain why driver available does not equal bound, and why bound does not prove successful operations. Invent a clearly labeled separate SYN failure example at initialization, not a real incident. Name the boundary and an unsupported causal inference. No rescan, driver reinstall, unbinding or firmware update is required.

### Step 8 — G4 firmware-to-services boot sequence

Draw reset, firmware initialization/checks, firmware boot manager selecting A, A missing, permitted fallback to B, B authorization and launch, loader loading kernel and optional initramfs, kernel/early user space locating root, systemd service readiness. Draw a failure branch with no eligible fallback. Label boot-services handoff by the applicable loader/kernel component (successful ExitBootServices ends boot services; runtime services may remain). Mark optional early user space, not a mandatory step for all Linux systems. Do not assign time to any stage because none is specified. Explain the difference between selecting an EFI application and loading a kernel. Add a small legacy BIOS comparison: conventional disk bootstrap via MBR, not the same as a UEFI application path. Source IDs R10–R12 support the abstract mechanism. No boot testing or real changes.

### Step 9 — G5 trust, power and cooling

Draw three separate trust paths: firmware image enforcement -> allowed EFI image -> OS verifies kernel under its stipulated policy; measurement of selected objects -> TPM PCR extension and separate event record -> verifier decision (not supplied); protected keys may support encryption, whose status is unknown. Add a rejected-image hypothetical branch with no execution of that image under enforcing policy. Explain that A is missing, not revoked in G. TPM presence is not evidence of disk encryption; measured evidence does not establish a verifier verdict or total security.

Use the stated 300 W DC output, 90% efficiency, 650 W rated output, 3 h duration. Compute input, loss, energy in Wh and kWh, and fraction of rated output. Show input = output + loss. Do not infer wall power from AC voltage × current, or use rated watts as input watts. Add a power/cooling inset: source -> PSU -> regulators -> components; heat -> package/interface -> heatsink -> air/liquid -> environment; sensors -> policy -> performance/power. Mark S0 as system working, with processor C/P and device D states unspecified. Explain why no thermal flag or sensor result means thermal status UNKNOWN. No stress test or electrical measurements.

### Step 10 — Check and independent redraw

Complete all prediction worksheets before reading section 5. Compare each value and arrow with the key, keeping original work and correction log. Check each edge against assigned topology, calculate link ceilings in the correct direction, check buffer endpoints and payload, verify state transitions and pending IRQ, distinguish boot failure boundaries and separate trust/power claims. If a discrepancy exists, find its earliest cause rather than copying an answer. Ask a reviewer or, after a break, review your own diagrams without the original explanation. Rebuild one diagram from a blank page, including its key labels and limitations; explain it aloud or in writing. Follow section 7's noncompensatory gate.

## 5. Worked verification key — read only after prediction

All below are worked SYN/CALC reference results, **not** learner evidence. Use the original expected values and trace preserved at the end of this section as a consistency anchor.

### 5.1 Component map, G1 and bus/lane insets

| Component | Functional connection | What remains unspecified |
|---|---|---|
| CPU / integrated memory controller | CPU-side controller to RAM; root ports to GPU and SSD | Exact processor model, wiring and memory bandwidth |
| RAM | CPU-integrated memory controller | Physical modules, channels, rate |
| GPU | CPU root port, negotiated Gen 3 x8 | Connector length, actual application throughput |
| NVMe SSD | CPU root port, negotiated Gen 4 x4 | SSD form factor, storage media performance |
| PCH | Shared 4 GB/s one-direction uplink to CPU side | Reverse capacity, protocol and arbitration policy |
| EduIO | PCH-attached synthetic controller | Physical connector or specific real protocol |
| USB host / hub | PCH USB host, 10 Gbit/s rated hub upstream | Current hub upstream negotiated rate |
| USB peripheral / cable | Negotiated 5 Gbit/s peripheral path | Connector, power contract and payload rate |
| Firmware storage | Persistent platform startup code, functional association | Exact storage interface and physical placement |
| PSU / regulators | Modeled DC supply and distribution | Rail/connector design, transient limits, real measurements |

```text
G1 — functional data topology (SYN)
[CPU-side interconnect]
    +-- [root port 1] <== Gen3 x8 ==> [GPU endpoint max Gen4 x16]
    +-- [root port 2] <== Gen4 x4 ==> [NVMe SSD]
    +-- [integrated memory controller] <--> [external RAM]
    +-- <--> [PCH] (shared uplink; cap specified for one direction)
                  +-- [EduIO controller]
                  +-- [USB host] <--> [hub] <--> [cable/peripheral]

CPU-side interconnect <-> PCH: one shared 4 GB/s directional cap;
USB hub upstream rated 10 Gbit/s; peripheral path negotiated 5 Gbit/s.
Firmware storage -> platform startup (functional; attachment UNKNOWN).
Source -> PSU -> board/device regulators -> components (power only).
```

The CPU root-port branches do not traverse the PCH uplink in the supplied topology. Draw PCH-to-CPU path constraints only on traffic that must cross that link. The RAM controller is integrated in the CPU, not the PCH. The diagram shows functional relationships, not a physical motherboard plan.

```text
G1 inset A — separate 8-bit bus teaching model
             address A[7:0] --->
[CPU/master] data    D[7:0] <--> [address decoder + selected target]
             control R/W, valid --->
                     ready/completion <---
```

For the simple RAM example: 8 address bits give 256 byte positions, RAM 0x00–0x7F gives 128 B, read returns `15`, write replaces it with `C3`, next read returns `C3`. The data bus carries the value in the applicable direction. These addresses belong to lesson 02's separate example, not EduIO's 16-bit resource map. PCIe packet fields can encode address/data/control information; do not draw the conceptual bus inset as actual PCIe wiring.

```text
G1 inset B — two of xN PCIe lanes
Root port                         Endpoint (GPU / NVMe)
    TX lane 0 =====================> RX lane 0
    RX lane 0 <===================== TX lane 0
    TX lane 1 =====================> RX lane 1
    RX lane 1 <===================== TX lane 1
    ... xN lanes operate together ...
```

Each lane has differential TX and RX pairs. Generation is distinct from width; full duplex does not double a one-way result.

### 5.2 Link budget and bandwidth verification

| Path | Endpoint | Port/cable or assigned link | Negotiated | Efficiency and direction | Ceiling (CALC) |
|---|---|---|---|---|---|
| GPU | Gen4 x16 | Gen3 x8 | Gen3 x8 | 128/130, one way | 7.876923 GB/s |
| SSD | Gen4 x4 path stipulated; separate endpoint maximum UNKNOWN | Gen4 x4 path | Gen4 x4 | 128/130, one way | 7.876923 GB/s |
| USB | Separate maximum UNKNOWN | Cable/peripheral path 5 Gbit/s; hub upstream rated 10 Gbit/s | 5 Gbit/s | Raw conversion, one direction | 625 MB/s |
| PCH | Not a PCIe formula | Shared modeled directional capacity | Not specified | Given cap | 4 GB/s (SYN) |

GPU: `8 × (128/130) × 8 / 8 = 512/65 ≈ 7.876923 GB/s`. SSD: `16 × (128/130) × 4 / 8 = 512/65 ≈ 7.876923 GB/s`. They are equal because twice the nominal rate and half the width cancel in this model. GPU endpoint maximum theoretical Gen4 x16 = 2048/65 ≈ 31.507692 GB/s, not the active link. USB: `5/8 = 0.625 GB/s = 625 MB/s`. Neither raw nor encoding-adjusted rate is application throughput. Ideal 1 GB GPU payload lower bound = `1/(512/65) = 65/512 s = 0.126953125 s`, about 126.953 ms. More constraints may lengthen actual elapsed time. Gen6/7 use PAM4 and FLIT operation; do not reuse this older encoding formula or double the quoted rate.

In the supplementary PCH case, 3 + 2 = 5 GB/s demand, exceeds 4 by 1 GB/s; both cannot reach those rates simultaneously in that direction through the stipulated shared resource. No unique split is inferable. The hub's rated upstream and a negotiated peripheral link are distinct. Other USB traffic, protocol overhead, controller and storage limits may reduce achieved throughput; exact upstream operating rate and connector/power remain unknown.

### 5.3 G2 memory and register map

```text
G2 — EduIO-v1 fictional byte-addressable space (not to scale)
0xFFFF +---------------------------------------+
       | Unassigned; no valid accesses in model|
0x8010 +---------------------------------------+
0x800C | CMD    4 B: 0x800C–0x800F  WO          |
0x8008 | LEN    4 B: 0x8008–0x800B  RW          |
0x8004 | DEST   4 B: 0x8004–0x8007  RW          |
0x8000 | STATUS 4 B: 0x8000–0x8003  RO          |
0x7FFF +---------------------------------------+
       | RAM: 0x0000–0x7FFF                     |
       | G buffer: 0x0100–0x0107                |
0x0000 +---------------------------------------+
```

| Register | Offset | Word start | Last byte | Access | Width |
|---|---|---|---|---|---|
| STATUS | 0x0 | 0x8000 | 0x8003 | Read only | 32 bits |
| DEST | 0x4 | 0x8004 | 0x8007 | Read/write | 32 bits |
| LEN | 0x8 | 0x8008 | 0x800B | Read/write | 32 bits |
| CMD | 0xC | 0x800C | 0x800F | Write only | 32 bits |

Total = 2^16 = 65,536 B = 64 KiB. RAM = 32,768 B = 32 KiB. MMIO = 16 B; unassigned = 65,536 − 32,768 − 16 = 32,752 B. The four aligned word spans are adjacent, disjoint and exactly cover the resource. For LEN, base + 0x8 = 0x8008; last byte = 0x800B. DEST 0x0100 = 256 decimal, divisible by 4; LEN = 8 is permitted; end = 0x0107 = 263 decimal, inside RAM. Variation 0x7FF8 + 12 − 1 = 0x8003, invalid despite alignment. Do not START. STATUS bit 0 DONE, bit 1 BUSY. State sequence decimal 0,2,1,0 (binary low bits 00,10,01,00). STATUS reads are harmless only by this model contract; actual device reads can have side effects.

| Buffer address | Initial byte | Completed byte | After ACK |
|---|---|---|---|
| 0x0100 | 00 | 10 | 10 |
| 0x0101 | 00 | 20 | 20 |
| 0x0102 | 00 | 30 | 30 |
| 0x0103 | 00 | 40 | 40 |
| 0x0104 | 00 | 50 | 50 |
| 0x0105 | 00 | 60 | 60 |
| 0x0106 | 00 | 70 | 70 |
| 0x0107 | 00 | 80 | 80 |

The device's 16-byte source stays unchanged; no bytes outside the interval are written by this modeled transfer. Little-endian word byte layout is not an instruction to read/write bytes individually; this transfer copies byte order as specified.

### 5.4 G3a and G3b — two I/O diagrams

```text
G3a — POLLING (SYN)
App -- request --> driver (CPU)
Driver -- buffer preparation / mapping; DEST, LEN, START --> EduIO
Device source -- payload --> DMA engine -- data --> PCH
              -- shared uplink --> CPU-side memory controller --> RAM
Driver -- status request (periodic) --> EduIO
EduIO -- status response BUSY ... DONE --> driver
  at completion: payload copied; STATUS=1; no pending IRQ
Driver -- validate + synchronize/ownership; ACK --> EduIO
Driver/app -- consume confirmed ready RAM --> result
```

```text
G3b — INTERRUPT (SYN; independent reset)
App -- request --> driver (CPU)
Driver -- buffer preparation / mapping; DEST, LEN, START --> EduIO
Device source -- payload --> DMA engine -- data --> PCH
              -- shared uplink --> CPU-side memory controller --> RAM
CPU may perform other work; no periodic checking in this run
At completion: payload copied; STATUS=1; pending IRQ=yes
EduIO -- IRQ notification --> platform interrupt mechanism --> CPU/OS
Handler -- status request --> EduIO -- DONE response --> handler
Driver -- validate + synchronize/ownership; ACK --> EduIO
  ACK clears DONE and pending IRQ, not RAM
Driver/app -- consume confirmed ready RAM --> result
```

Control and notification arrows are logical; they may travel via the same interconnect as payload. DMA uses memory bandwidth but CPU does not copy each byte. In real systems driver must manage permissions, mappings, memory ordering, cache synchronization as needed, buffer lifetime, errors and completion. Coherence is not ownership. In G these mechanics are simplified. App access is after validation; neither a submitted command nor an IRQ alone establishes payload readiness. The model stipulates that the driver actions occur; driver availability in the inventory alone does not prove those actions occurred on hardware.

### 5.5 Timing and state trace

| Poll start (ms) | STATUS | BUSY | DONE | Pending IRQ |
|---|---:|---:|---:|---|
| 0 | 2 | 1 | 0 | no |
| 1 | 2 | 1 | 0 | no |
| 2 | 2 | 1 | 0 | no |
| 3 | 2 | 1 | 0 | no |
| 4 | 1 | 0 | 1 | no |

Completion at 3.4 ms is between the 3 and 4 ms polls; the first DONE check starts at 4 ms. Delay = 4 − 3.4 = 0.6 ms = 600 µs. Five checks × 20 µs = 100 µs CPU checking work. ACK at 4.1 ms is stipulated. For IRQ: notification begins at 3.45 ms, delay 3.45 − 3.4 = 0.05 ms = 50 µs; handling cost 30 µs, ACK by 3.48 ms in model. The two routes have the same completion time and payload. In this one model the IRQ route reduces notification work by 70 µs (70%) and detection delay by 550 µs; not general hardware timing. Busy polling can be useful at high event rates; interrupts, batching, scheduling and device design affect results.

| Phase (IRQ run) | Time | STATUS | IRQ pending | Buffer | Readiness |
|---|---|---:|---|---|---|
| Reset | before t=0 | 0 | no | all zero | not ready |
| Configure | before START | 0 | no | unchanged | not ready |
| START | 0 ms | 2 | no | unchanged | not ready |
| Busy | before completion | 2 | no | unchanged | not ready |
| Device completes | 3.4 ms | 1 | yes | 10 20 30 40 50 60 70 80 | awaiting validation |
| Handler checks DONE | begins 3.45 ms | 1 | yes | same | after confirmation/sync |
| ACK | by 3.48 ms | 0 | no | same | ready |

The separate 2 GB/s engine illustration from lesson 07 gives 8/(2×10^9) = 4 ns ideal transfer component, not the 3.4 ms complete operation. It is not an assigned G link rate.

### 5.6 Driver lifecycle

```text
Function discovered -> device object -> compatible driver match
                     -> binding/probe/initialization -> usable interface
                     -> authorized app operation (success or failure)
```

GPU/storage reported bound; actual health and individual operations unknown. EduIO driver known available; binding unknown from that statement alone. USB peripheral driver not reported: UNKNOWN, not unbound. An independent synthetic failure example: a discovered function has a compatible driver, but initialization reports failure; this localizes the failure to initialization, not necessarily damaged silicon. No repair instruction follows.

### 5.7 G4 boot diagram

```text
G4 — UEFI Linux/systemd (SYN)
Reset -> firmware initialization and platform checks
      -> firmware boot policy -> try A (missing image)
                               -> permitted fallback -> B authorized
                               -> if no eligible target: firmware-stage failure
B -> EFI loader -> load kernel + initramfs if used, pass parameters
  -> firmware boot-services handoff (appropriate loader/kernel component)
  -> kernel initializes essential resources and drivers
  -> optional initramfs / early user space, or supported direct-root path
  -> real root available -> systemd startup (dependent services may overlap)
  -> stipulated services ready

Comparison inset: conventional legacy BIOS disk selection -> MBR bootstrap
                  -> OS loading; not UEFI EFI application selection.
```

A is missing, not rejected under security policy. B is authorized and the assigned case stipulates downstream success. The original expected key illustrates the initramfs path, while the input marks it optional; the diagram explicitly allows either and does not claim which is used by an actual system. No real boot duration is known. Successful ExitBootServices ends boot services; supported runtime services can persist. If all eligible images fail, stop at firmware boundary, do not draw later steps as reached. Windows and Apple silicon use platform-specific loading and service mechanisms; the comparison is not an observation. Driver initialization failure after kernel entry is distinct from no bootable image.

### 5.8 G5 trust and power reasoning

```text
G5 — independent security paths (SYN)
Enforcement: firmware policy -> B authorized/not revoked -> loader
             -> stated OS kernel verification -> kernel may execute
Alternative: prohibited image -> rejected launch under enforcing policy
Measurement: selected object -> digest -> TPM PCR extension
                             -> separate event log
             TPM evidence + log + baseline -> verifier decision UNKNOWN
Encryption: protected key handling (TPM may help) -> encryption system
            -> confidentiality under assumptions; G encryption UNKNOWN
```

TPM reported present and measured evidence stipulated recorded. No integrity verdict, encryption status or malware absence follows. `PCR_new = H(PCR_old || digest)` denotes ordered concatenation and hash, not Boolean OR. No real PCR calculation, keys or logs needed. Secure Boot enforcement and measured boot serve different purposes.

Power: efficiency `η = Pout/Pin = 0.9`. Hence `Pin = 300/0.9 = 1000/3 W ≈ 333.333 W`; `Ploss = 1000/3 − 300 = 100/3 W ≈ 33.333 W`. Output + loss equals input exactly. Energy = `(1000/3) × 3 h = 1000 Wh = 1 kWh`; output energy = 900 Wh, loss energy = 100 Wh. Rated output fraction = `300/650 = 6/13 ≈ 46.15%`; this is not efficiency. If converting to joules, 1 kWh = 3,600,000 J. No actual electricity consumption measured; no inference about rail or connector suitability. The model's input is real power as stipulated by efficiency; do not use AC apparent power in its place.

```text
Power / cooling inset (SYN conceptual)
source -> PSU -> board regulators -> CPU/GPU/RAM/I/O
             -> conversion loss (heat)
component activity -> heat -> package/interface -> heatsink
                   -> air/liquid -> environment
sensors -> control policy -> performance/power adjustment
System S0: working; CPU C/P-state and device D-state UNKNOWN.
```

Unknown temperature/thermal indicator means unknown thermal condition, not normal and not throttled. ACPI S0 is the system working state, not a processor C-state. Device D-state, processor C-state and performance P-state are separate dimensions. A reduced clock alone would not prove thermal throttling. Do not produce workload or change power state to verify this.

### 5.9 Original roadmap reference key (preserved)

**Expected values (CALC, not observations):**

- GPU and SSD one-way line ceilings both 7.876923 GB/s (Gen3 x8, Gen4 x4); 4 GB/s PCH uplink not automatically on these CPU-connected paths. USB path raw ceiling 625 MB/s; if PCH uplink demand exceeds 4 GB/s, contention on PCH only is inferred from model.
- DEST, LEN, CMD addresses 0x8004, 0x8008, 0x800C. Valid interval 0x0100–0x0107. Final bytes `10 20 30 40 50 60 70 80`, unchanged by ACK. STATUS sequence 0→2→1→0. Before completion bytes still zero in this atomic model; do not treat this as real-device atomicity.
- Poll timeline STATUS at 0,1,2,3,4 ms = 2,2,2,2,1; 5 checks, 100 µs check cost, 0.6 ms detection delay. Interrupt path notification at 3.45 ms; delay 50 µs, handler cost 30 µs; pending cleared by ACK. Poll path pending never set.
- Firmware initializes and selects A then B; B accepted; loader loads kernel and initramfs, kernel/early user space finds root, systemd services start, ready. No inference about real boot duration. TPM present and measurements recorded in case does not establish encryption or integrity verdict; report unknown encryption.
- P_in≈333.333 W; 33.333 W losses; 1.0 kWh over 3 h; 46.15% of rated output. No temperature or actual energy measurement implied.

Example trace for polling (IRQ disabled):

| Step | Abstract event | STATUS | IRQ pending | buffer (first 8 B) |
|---|---|---|---|---|
| 0 | Reset, idle | 0 | no | 00 00 00 00 00 00 00 00 |
| 1 | CPU config DEST/LEN | 0 | no | unchanged |
| 2 | CPU START | 2 | no | unchanged |
| 3 | CPU polls at 0,1,2,3 ms | 2 | no | unchanged |
| 4 | Device completes at 3.4 ms | 1 | no | 10 20 30 40 50 60 70 80 |
| 5 | CPU polls at 4 ms | 1 | no | same, now ready for use under model |
| 6 | CPU ACK at 4.1 ms | 0 | no | same |

IRQ mode differs only in notification path and ACK timing: step 3 CPU may do other work, step 4 pending=yes, step 5 handler at 3.45 ms reads DONE, step 6 ACK at 3.48 ms clears pending. No second transfer. Real device ordering and synchronization require driver-defined behavior; model deliberately simplifies.

## 6. Evidence and discrepancy record

Copy the original template once per group of related deliverables. Leave learner fields empty until doing the work; date and observations must be genuine. Reference IDs are the module's R01–R21 register in the module README and roadmap section 11; use these IDs and relevant sections rather than copying web research notes. Record G as SYN, calculations as CALC; no fabricated OBS. For optional OBS, record only the selected safe field with scope, no full output.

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

| Item / diagram | Original prediction | Reference result | Discrepancy / cause | Corrected reasoning | Fresh verification / date |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ |

Use categories from learning notes: unit conversion, capability vs negotiated, wrong path/direction, address arithmetic or alignment, model state/ordering, and unsupported inference; choose the applicable original notebook categories, not a new scoring system. If there is no discrepancy, explicitly say so only after comparing. If a field is unavailable, mark UNKNOWN and state how it affects the conclusion. Do not overwrite the initial prediction with the key. Record why the correction is valid and demonstrate a new equivalent variation independently.

| Source IDs | Mechanism to consult (descriptive portions only) |
|---|---|
| R01–R02 | Motherboard and chipset topology / address map |
| R03–R04 | PCIe generation, encoding, directional ceiling and later-generation caveat |
| R05 | USB data/connector/power capabilities |
| R06–R08 | MMIO semantics, DMA mappings, IRQ handling |
| R09 | Driver binding and discovery |
| R10–R12, R18 | Firmware, loader, kernel and platform-specific boot paths |
| R13–R14 | Secure Boot, TPM and measured evidence |
| R15–R18, R21 | Approved optional observations (lab README boundaries) |
| R19–R21 | Thermal limits, ACPI states, power and energy |

## 7. Verification, remediation and completion gate

Review each diagram independently of the explanatory prose. A reviewer must be able to follow nodes, edges, type/direction, assumptions and failure boundaries. Test values against formula and unit dimensions; compare original fixture key. If the key was used to produce the initial solution, mark score 1 and do a fresh independent redraw. Do not count optional real inspection as an extra competency or require it to pass. Safety and evidence integrity are vetoes, never averaged away.

| Required deliverable | Independent verification criterion | Score / evidence |
|---|---|---|
| Component table + G1 | Correct CPU-direct GPU/SSD, CPU RAM, PCH shared path, bus/lane insets, power path, unknowns | Pending / ___ |
| Link budget | Correct two PCIe ceilings, USB raw rate, 1 GB lower bound, shared capacity and assumptions | Pending / ___ |
| G2 + address worksheet | Four word spans, permissions, valid buffer, invalid boundary, correct status bits | Pending / ___ |
| G3a + G3b | Control/data/notification paths, CPU setup and completion, ACK, ownership/mapping caveats | Pending / ___ |
| Both state and byte traces | Same final eight bytes, correct status/pending events, unchanged source and outside buffer | Pending / ___ |
| Timing worksheet | Five polls, 100 µs vs 30 µs CPU work, 600 vs 50 µs detection, supplied ACK times | Pending / ___ |
| Lifecycle mini-flow | Distinguishes discovery, availability, binding and successful operation | Pending / ___ |
| G4 + comparison inset | A missing, B permitted, no-fallback failure, handoff/root/ready, optional early user space | Pending / ___ |
| G5 + power/cooling | Separate trust paths, unknown encryption and thermal, correct power/energy/state reasoning | Pending / ___ |
| Evidence + discrepancy log | Provenance, units, assumptions, initial and corrected entries, genuine dates, no secrets | Pending / ___ |
| Independent redraw | One complete named diagram from blank page, explained without key | Pending / ___ |

Score 0 = unable or incorrect; 1 = guided or incomplete; 2 = independently correct and explained. Pending is not a score. A guided first attempt is not proof of mastery. All required deliverables must exist, all critical calculations and flows must be correct after correction, and the independent redraw/explanation must succeed. Relevant M competencies must be demonstrated at 2; if uncertain, repeat fresh demonstration. A failure of either safety or evidence integrity prevents progression regardless of score. Do not invent results or award completion for simply reading this file.

### Troubleshooting without hardware changes

| Symptom in paper work | Check and remedy |
|---|---|
| Incorrect link rate | Start from negotiated generation/width, verify encoding factor and divide by 8; round at end |
| Incorrect bottleneck | Trace mandatory links; avoid applying PCH cap to direct GPU/SSD |
| Incorrect memory interval | Recalculate inclusive end, alignment, allowed length and RAM containment |
| Invalid state or changed source | Reset paper state; check START, completion, readiness, ACK; never submit invalid real access |
| Wrong notification delay | Use completion-to-detection rather than handler finish; count t=0 check |
| Incorrect boot sequence | Separate firmware selection from loader/kernel; stop at stated failure boundary |
| Unsupported security claim | Separate authorization, measurement, verifier decision and encryption |
| Incorrect power result | Divide by efficiency fraction, check input = output + loss, W × h and kWh conversion |
| Tool unavailable or unsafe | Stop and use G; do not install, elevate, change settings or capture full reports |

### Fresh guided-lab transfer check (not case I or M)

Before opening the self-check, use a new paper variation with a fictional CPU-direct Gen3 x4 endpoint, a 2 Gbit/s nominal peripheral path for arithmetic only (not a standardized USB mode), EduIO DEST=0x0300 and LEN=4. In a separate timing model completion is 2.6 ms, checks at 0,1,2,3 ms at 15 µs each; IRQ accepted at 2.7 ms and handler work 25 µs. A fictional supply outputs 200 W at 80% efficiency for 2 hours. Draw one fresh I/O path, calculate the ceilings, address/bytes, detection delays, checking cost, power input/loss/energy. State unknown ACK time (only order after confirmation). This supplementary practice is not a replacement for any original fixture or assessment.

Self-check after attempt: Gen3 x4 ≈ 3.938462 GB/s; 2 Gbit/s raw arithmetic = 250 MB/s; valid interval 0x0300–0x0303, payload 10 20 30 40; four checks ×15 = 60 µs, 0.4 ms = 400 µs delay; IRQ 0.1 ms = 100 µs delay and 25 µs work; input 250 W, loss 50 W, energy 500 Wh = 0.5 kWh. ACK times UNKNOWN; no state change other than stated contract. If any answer was guided, redo with a different legal input and document it.

### Final lab submission check

- [ ] All six diagrams and required insets present, labeled SYN/CALC and readable without explanation.
- [ ] Link, register, address, byte, timing and power worksheets checked and corrected.
- [ ] Both notification routes use identical payload and fresh reset; no invalid operations.
- [ ] Boot and trust paths reflect given evidence, no unsupported failure cause.
- [ ] Evidence table and discrepancy log complete and sanitized.
- [ ] At least one independently reconstructed diagram and explanation verified.
- [ ] Relevant M competencies independently demonstrated; safety and evidence vetoes clear.

Record actual completion in [learning notes](../learning-notes.md). If any item is incomplete, remediate before beginning [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md). Case I is an independent transfer exercise with different assumptions and failure boundaries. Do not reuse G calculations unchanged, do not read the I key before its prediction, and do not open the project or final mastery keys prematurely.
