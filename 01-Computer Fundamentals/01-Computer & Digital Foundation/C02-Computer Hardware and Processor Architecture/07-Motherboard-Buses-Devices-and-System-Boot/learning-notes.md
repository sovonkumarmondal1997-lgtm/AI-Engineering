# Learning notes — Motherboard, buses, devices and system boot

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document version:** 1.0 — learning notebook template. Learner completion is unassessed.

## 1. Purpose and how to begin

This is your personal engineering record, not a copy of the theoretical lessons and not an answer key. Use it to make your reasoning visible: what you knew, what you predicted, what you checked, what you learned from a mismatch, and what you can now explain independently. Begin after the [module README](README.md), before lesson 01. Keep the supplied curriculum unchanged; make your own working copy of the notebook in the existing Stage 0 learning workspace. The filenames of working notes are your choice, not extra entries in the curriculum tree.

An engineering note should let you reconstruct a conclusion without relying on memory alone. For example, the fact that a connector is physically long does not determine an electrical lane count. A useful note names the connector, the actual known electrical capability, the negotiated state if reported, the source, and the limits of the conclusion. Do not fill blanks with plausible guesses.

**Learning loop:** retrieve prerequisites → predict in your own words → draw or calculate → consult relevant authoritative material → compare and correct → independently solve a fresh case → revisit after 1–3 days and before module 19. For each lesson use one index row and one detailed entry. Add a separate dated entry for each guided lab, independent lab, assessed project and final practical. Do not assign scores before demonstrating them.

### Start-of-module record (learner fills in)

| Field | Your record |
|---|---|
| Date and notebook revision | ___ |
| Workspace-relative evidence location | ___ |
| Prior module 00–06 readiness evidence | ___ |
| Unresolved prerequisites / revisit plan | ___ |
| Study route (paper-only or paper plus optional approved observations) | ___ |
| Safety boundaries explained independently | ___ |
| Entry gate (0/1/2 or pending) | ___ |

## 2. Safety, privacy and evidence contract

All addresses, controller registers, DMA buffers, interrupt handlers, firmware variables, boot changes and electrical operations in this module are fictional, paper-only models. Use paper, a local text editor or simple drawing software already available. No special hardware, download, installation, reboot or elevated access is required. The complete paper route is equally valid for laboratory, project and final practical mastery; optional live observation never replaces the supplied case or its calculations.

Do not open a computer or power supply, touch energized parts, rewire or connect unfamiliar devices, change firmware or boot order, edit EFI partitions, change bootloaders, clear TPM, alter keys or encryption, disable Secure Boot, install drivers, write to sysfs, access real MMIO/physical memory, force link modes, change power or cooling settings, stress test or perform privileged operations. No actual electrical measurements. Follow the root README and [lab admission rules](Labs/README.md). Stop on a permission error, unexpected prompt, security warning, abnormal heat, smell, noise or instability; do not repair or bypass controls. Follow the owner/IT/support guidance.

If you choose an authorized optional inspection, use only approved existing normal-user utilities; one inventory pass per tool and one repeat of a non-sensitive field, under two minutes per attempt and under fifteen minutes total. Optional temperature reading is passive at ordinary idle/use, never a generated load. Keep notes and diagrams under the suggested 5 MiB total. Do not export a full report, expose serial numbers, unique device paths, usernames, service tags, MAC addresses, recovery keys, TPM identities, network details or proprietary settings. Record only selected nonsensitive values and source context. If unavailable, write UNKNOWN with reason and use the paper case.

### Evidence labels (use on each claim, not just each file)

| Label | Meaning | Example of a properly bounded statement |
|---|---|---|
| SYN | Synthetic specification or worked example | In the supplied model, one shared directional path has a 4 GB/s ceiling. |
| CALC | Derived result under stated assumptions | Given demand 5 GB/s and ceiling 4 GB/s, the excess demand is 1 GB/s. |
| VENDOR | Published specification with product/model and source | Record a documented supported port rate for the identified model; it is not a measured rate. |
| OBS | Actual learner observation in an authorized setting | Fill in only after seeing the selected nonsensitive field; record tool, date, scope and evidence. |
| UNKNOWN | Unavailable, unsupported or unverified | Exact lane routing not reported by the chosen inventory view. |
| DOC | Reference-supported mechanism | UEFI boot-manager policy is described by a versioned specification. |

One row may need multiple labels: SYN inputs, CALC output, DOC mechanism and UNKNOWN actual host state. A paper trace remains SYN/CALC even if you personally calculate it correctly. Do not label a theoretical rate, model timestamp or supplied status as OBS. VENDOR describes a capability, not necessarily the installed configuration or negotiated link. UNKNOWN does not mean false, absent or broken. If two sources disagree, keep both statements with their scope and version; write what additional evidence is needed instead of silently choosing one.

## 3. Notation and quick reasoning checks

Use `B` for byte, `b` for bit, decimal GB/s and MB/s for link rates, binary GiB and MiB for memory capacities, and `0x` for hexadecimal. Label arrow directions and distinguish power, requests/control, payload and notifications. State whether a rate is one-way or aggregate and raw, encoding-adjusted, or application throughput. Identify address spaces rather than using an unqualified “address”. Write assumptions before substituting numbers. Keep units through each step and round only at the end. For energy, distinguish W (power) from Wh or kWh (energy). These conventions support reproducibility across all notes.

A correction should not overwrite the first attempt. Preserve the original reasoning, note the first divergent step, correct it, then independently repeat on changed inputs. A correct final number without correct reasoning is insufficient for score 2.

## 4. Theory notebook index — twelve required entries

Every row is blank until you actually perform the work. `Pending` is an administrative state, not a numerical score. Use a new dated entry if you revisit a topic; do not erase the original. Links resolve as the corresponding files are developed.

| Lesson and exact file | Date / detailed entry ID | Explanation / diagram / calculation reference | Source and evidence labels | Unknowns / correction ID | Score / next review |
|---|---|---|---|---|---|
| 01 — [01-motherboard-chipset-soc-and-component-connectivity.md](01-motherboard-chipset-soc-and-component-connectivity.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 02 — [02-address-data-and-control-buses.md](02-address-data-and-control-buses.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 03 — [03-pcie-lanes-generations-and-bandwidth.md](03-pcie-lanes-generations-and-bandwidth.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 04 — [04-usb-and-device-interface-basics.md](04-usb-and-device-interface-basics.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 05 — [05-device-controllers-and-memory-mapped-io.md](05-device-controllers-and-memory-mapped-io.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 06 — [06-polling-interrupts-and-interrupt-handling-intuition.md](06-polling-interrupts-and-interrupt-handling-intuition.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 07 — [07-direct-memory-access-dma-and-cpu-offload.md](07-direct-memory-access-dma-and-cpu-offload.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 08 — [08-device-drivers-and-device-discovery.md](08-device-drivers-and-device-discovery.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 09 — [09-bios-uefi-post-and-boot-order.md](09-bios-uefi-post-and-boot-order.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 10 — [10-bootloader-kernel-initialization-and-system-startup.md](10-bootloader-kernel-initialization-and-system-startup.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 11 — [11-secure-boot-and-trusted-platform-module-awareness.md](11-secure-boot-and-trusted-platform-module-awareness.md) | ___ | ___ | ___ | ___ | Pending / ___ |
| 12 — [12-power-supply-cooling-thermal-throttling-and-power-states.md](12-power-supply-cooling-thermal-throttling-and-power-states.md) | ___ | ___ | ___ | ___ | Pending / ___ |

## 5. Reusable detailed entry template

Copy this block once for each theory file (at least twelve entries) and for subsequent independent retests. For diagrams, use your own arrows or a workspace-relative reference. For a topic without a numerical problem, record an important technical distinction or logical trace instead of inventing a formula.

```text
Entry ID / date / revision:
Exact topic filename:
Prerequisites retrieved and unresolved gaps:
Master-now (M) outcome being checked:
Introductory (I) understanding / deferred (D) depth:
My own-language explanation (what, why, how):
Diagram or trace (label arrows, inputs, state, result and assumptions):
Formula or distinction / all symbols and units:
Given inputs and provenance (SYN/VENDOR/DOC/OBS as applicable):
Initial independent attempt before key or guidance:
Expected result and intermediate reasoning (CALC if derived):
Source ID / document title / version / section / date accessed:
What the source actually supports, and its platform or model limits:
What is synthetic or simplified:
Optional observation, scope, authorized tool and evidence reference (or UNKNOWN):
First mismatch / original error / corrected reasoning:
Fresh independent problem and result (reference, date, explanation):
Remaining unknowns and why; what evidence would resolve them:
Engineering application and later module handoff:
Self-score (0/1/2 or Pending), evidence and reason:
Revisit condition / date (1–3 days; before module 19):
```

### How to record a calculation

| Quantity | Given value and unit | Label/source | Operation and result | Scope/limit |
|---|---|---|---|---|
| Inputs | ___ | ___ | ___ | ___ |
| Formula and variables | ___ | ___ | ___ | ___ |
| Intermediate values | ___ | ___ | ___ | ___ |
| Final result | ___ | ___ | ___ | ___ |
| Independent check (unit, bound or inverse) | ___ | ___ | ___ | ___ |

### How to record a diagram or trace

Write a title identifying the exact model and scenario. Use a legend: request/control, data/payload, completion/event, power, and dependency. Different arrow types can be written as text labels if you have no drawing tool. Include a starting state, intermediate states, completion condition and one limitation. If a path is unreported, mark it UNKNOWN instead of drawing a guessed edge as fact. For a failure diagram, stop the successful path at the first failed boundary and explain which later stages cannot be inferred.

| Step | Initiator and target | Input/address/control | Before state | Expected change and data/event direction | After state | Label / evidence |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

## 6. Topic-specific retrieval and notebook prompts

These prompts help you generate original notes. They do not replace the exercises or mastery gate in each numbered lesson. Attempt first with the relevant key closed. Source IDs below are navigation cues to the original module roadmap §11; record the actual version, section and access date when you consult a source. Do not execute commands from driver, firmware or electrical documentation.

### 01. Motherboard, chipset, SoC and component connectivity

- **Theory:** [01-motherboard-chipset-soc-and-component-connectivity.md](01-motherboard-chipset-soc-and-component-connectivity.md).
- **Own explanation and diagram:** Draw a conventional PC and an integrated SoC. Label eight component roles, including CPU, RAM, memory controller, GPU, storage, chipset or integrated fabric, firmware and power delivery. Separate data and power arrows. Trace CPU→RAM and CPU→chipset→device.
- **Calculation or reasoning:** For two devices demanding 2 and 3 GB/s in one direction over a 4 GB/s shared link, derive the excess demand and bound. What cannot be inferred about fairness?
- **Boundary and misconception check:** Do not infer lane routing from a device list. Which board-specific document would be needed?
- **Source navigation:** R01, R02, R03.
- **Later connection:** 16, 17 — accelerator topology and bottlenecks.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 02. Address, data and control buses

- **Theory:** [02-address-data-and-control-buses.md](02-address-data-and-control-buses.md).
- **Own explanation and diagram:** Draw the abstract eight-bit bus and trace an address, returned value, write and acknowledgment. Compare shared parallel signals with point-to-point packet fields.
- **Calculation or reasoning:** Calculate byte-address space for 8 and 12 address bits and ideal 32-bit beats at 100 MHz. Explain why address width and data width differ.
- **Boundary and misconception check:** Distinguish clock frequency from transfers/s, and address from contents.
- **Source navigation:** R02, R03, R06.
- **Later connection:** 09, 16 — address spaces and interconnects.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 03. PCIe lanes, generations and bandwidth

- **Theory:** [03-pcie-lanes-generations-and-bandwidth.md](03-pcie-lanes-generations-and-bandwidth.md).
- **Own explanation and diagram:** Draw transmit/receive directions, root port, endpoint and a possible shared uplink. Record maximum, wired and negotiated generation/width separately.
- **Calculation or reasoning:** Derive one-way Gen 1–5 ceilings for Gen 2 x8, Gen 3 x4, Gen 4 x8 and Gen 5 x4. Use the exact encoding fraction. Compare with a Gen 6/7 advertised aggregate figure without reusing the old formula.
- **Boundary and misconception check:** What changes if the connector is x16 but negotiation is Gen 3 x8? Avoid treating line ceiling as observed payload.
- **Source navigation:** R03, R04, R02.
- **Later connection:** 16, 17 — host/accelerator transfers.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 04. USB and device interfaces

- **Theory:** [04-usb-and-device-interface-basics.md](04-usb-and-device-interface-basics.md).
- **Own explanation and diagram:** Sketch host, controller, hub, cable and device. Distinguish enumeration, connector, data protocol and separate power contract.
- **Calculation or reasoning:** For a supplied negotiated 5 Gbit/s path, convert raw rate to MB/s and bound the time for 2 GB. For a fictional 20 V, 3 A contract, calculate maximum DC power.
- **Boundary and misconception check:** Connector alone establishes neither speed nor charge power. Keep actual negotiation UNKNOWN unless explicitly supported.
- **Source navigation:** R05, R18.
- **Later connection:** 18 — device compatibility.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 05. Device controllers and MMIO

- **Theory:** [05-device-controllers-and-memory-mapped-io.md](05-device-controllers-and-memory-mapped-io.md).
- **Own explanation and diagram:** Draw CPU/driver→address decoder→EduIO-v1 registers and a separate RAM buffer. Record register offsets, access permissions and fictional state transitions.
- **Calculation or reasoning:** Derive base+offset addresses and inclusive buffer endpoints. Classify valid and invalid requests under the supplied model; check range, length and alignment.
- **Boundary and misconception check:** A register access may have a side effect unlike ordinary RAM. Never attempt actual MMIO.
- **Source navigation:** R06, R02, R07.
- **Later connection:** 09 — mapped regions.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 06. Polling, interrupts and interrupt handling

- **Theory:** [06-polling-interrupts-and-interrupt-handling-intuition.md](06-polling-interrupts-and-interrupt-handling-intuition.md).
- **Own explanation and diagram:** Draw polling and IRQ notification routes with separate completion and acknowledgment. Explain driver/handler responsibilities without writing code.
- **Calculation or reasoning:** Using the supplied G completion at 3.4 ms and polling schedule, derive detection delay and CPU checking cost; compare the stipulated interrupt path. State common costs excluded.
- **Boundary and misconception check:** An interrupt is a notification, not the payload; polling is not universally worse.
- **Source navigation:** R08, R06, R07.
- **Later connection:** 08, 13 — scheduling and device events.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 07. DMA and CPU offload

- **Theory:** [07-direct-memory-access-dma-and-cpu-offload.md](07-direct-memory-access-dma-and-cpu-offload.md).
- **Own explanation and diagram:** Draw CPU setup, DMA-capable controller, payload path to RAM, notification and completion verification. Distinguish CPU virtual, physical and device-visible addresses.
- **Calculation or reasoning:** Trace the supplied eight-byte EduIO transfer and valid interval. Compute the ideal transfer component at 2 GB/s, then explain why it is not the full completion time.
- **Boundary and misconception check:** No buffer use before required completion/synchronization. Offload does not mean zero CPU work.
- **Source navigation:** R07, R06.
- **Later connection:** 09, 16 — memory mapping and data movement.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 08. Device drivers and device discovery

- **Theory:** [08-device-drivers-and-device-discovery.md](08-device-drivers-and-device-discovery.md).
- **Own explanation and diagram:** Draw detection→enumeration→matching→binding/initialization→usable service, with possible failure or UNKNOWN boundaries.
- **Calculation or reasoning:** Compare discovered+bound, discovered+not reported and explicitly unbound reports. Identify what is known in each.
- **Boundary and misconception check:** Bound does not prove health; an unreported field does not prove driver absence.
- **Source navigation:** R09, R07, R15–R18.
- **Later connection:** 08, 12, 18 — OS and runtime dependencies.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 09. BIOS, UEFI, POST and boot order

- **Theory:** [09-bios-uefi-post-and-boot-order.md](09-bios-uefi-post-and-boot-order.md).
- **Own explanation and diagram:** Draw a cold PC firmware path and a separate legacy or SoC variation. Show firmware initialization, entry selection and fallback under explicit policy.
- **Calculation or reasoning:** Use the synthetic A-missing/B-valid case; identify first failed entry, allowed fallback and the outcome when no eligible entry succeeds.
- **Boundary and misconception check:** Do not infer OS launch from POST, or universal fallback from the label UEFI. No reboot or setup changes.
- **Source navigation:** R10, R12, R18.
- **Later connection:** 08, 14, 15 — startup and trust.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 10. Bootloader, kernel initialization and system startup

- **Theory:** [10-bootloader-kernel-initialization-and-system-startup.md](10-bootloader-kernel-initialization-and-system-startup.md).
- **Own explanation and diagram:** Draw firmware→loader→kernel/early userspace→root→service readiness. Mark optional initramfs and platform/OS variation.
- **Calculation or reasoning:** Sum the supplied non-overlapping stage durations; distinguish concurrent dependency paths from serial sums. Interpret the supplied root-filesystem-not-found case.
- **Boundary and misconception check:** Kernel entry is not service readiness. Identify the first failed boundary, not an invented root cause.
- **Source navigation:** R10, R11, R12.
- **Later connection:** 08, 10, 17 — initialization and troubleshooting.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 11. Secure Boot and TPM awareness

- **Theory:** [11-secure-boot-and-trusted-platform-module-awareness.md](11-secure-boot-and-trusted-platform-module-awareness.md).
- **Own explanation and diagram:** Draw an authorization chain and a separate measured-boot evidence path. Mark the role of TPM-backed operations and encryption separately.
- **Calculation or reasoning:** Explain the synthetic authorized and revoked image outcomes and what a changed measured state can or cannot imply.
- **Boundary and misconception check:** TPM present does not prove encryption, Secure Boot enforcement or absence of malware. Never read keys or change security policy.
- **Source navigation:** R13, R14, R10.
- **Later connection:** 14, 15 — platform trust.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

### 12. Power supply, cooling, thermal throttling and power states

- **Theory:** [12-power-supply-cooling-thermal-throttling-and-power-states.md](12-power-supply-cooling-thermal-throttling-and-power-states.md).
- **Own explanation and diagram:** Draw power source→conversion→components→heat removal. Distinguish system, processor and device power-state families.
- **Calculation or reasoning:** Compute 12 V × 5 A, energy for two hours, 300 W output at 90% efficiency and input energy for three hours. Compare rated output to actual load.
- **Boundary and misconception check:** Temperature alone does not establish throttling; use stated limit evidence and distinguish power, energy and capacity.
- **Source navigation:** R19, R20, R21.
- **Later connection:** 16, 17 — thermal and capacity reasoning.

**My entry reference / date:** ___ · **Evidence labels:** ___ · **Score:** Pending · **Revisit:** ___

## 7. Worked notebook entry — illustrative only, not your result

This is the roadmap’s Gen 4 x4 example of correcting a direction error. It demonstrates record quality rather than a completed learner exercise. Do not copy it as your own competency evidence.

| Field | Illustrative entry |
|---|---|
| Topic | 03 — PCIe lanes, generations and bandwidth |
| Own-language explanation (sample) | A negotiated link combines lanes. Encoding uses some of the transmitted bits; a one-way ceiling is not an application transfer measurement. |
| Given | Gen 4, four lanes, conventional non-FLIT binary signaling, one direction (SYN); 16 GT/s/lane and 128b/130b encoding (DOC). |
| Initial error (fictional) | Mistakenly doubled the calculated result for bidirectional transfer. |
| Corrected reasoning | The direction was one-way; do not add the reverse direction to the rate available to this payload. |
| Formula and calculation | 16 × 128/130 × 4 / 8 = 7.876923… GB/s (CALC). Divide bits by 8 to obtain bytes; round to 7.877 GB/s. |
| Check | Per-lane rate is 1.969230… GB/s; multiply by four. Gen 3 x4 has half the ceiling under the same encoding assumptions. |
| Source navigation | R03, PCI-SIG Gen 3 encoding and Gen 4 rate descriptions; record actual section and access date in your own entry. |
| Unknown | Actual link rate on my PC is not established (illustrative UNKNOWN, not a real host observation). |
| Fresh retest | Try a different generation/width independently; show one-way and aggregate as distinct quantities only if the question requests both. |
| Learner score | Pending — example is supplied, not personal evidence. |

```text
SYN: one-way Gen 4 x4 link
host/root port == four lanes, outbound ==> endpoint
host/root port <== four lanes, inbound === endpoint
CALC: 7.876923... GB/s ceiling in each direction, separately.
Actual payload rate: UNKNOWN without a scoped measurement.
```

The notebook's sample calculation is restricted to conventional Gen 1–5 non-FLIT operation. No physical throughput, negotiated state, or real link observation has been made. The same record structure can be applied to a fictional controller trace or a DC power calculation.

## 8. Error register and remediation

The following categories are prelisted reminders, not observed learner errors. Fill the remaining columns only when an error occurs or a fresh check establishes understanding. Add new rows as needed. Record old attempts and later corrections separately. The fresh test should change inputs or scenario, not merely repeat a memorized answer.

| ID / category | Initial mistake and date | Why it was wrong / corrected reasoning | Source / lesson | Fresh case and evidence | Score / revisit |
|---|---|---|---|---|---|
| E01 Address vs data | ___ | ___ | 02, 05 | ___ | ___ |
| E02 Lane rate vs aggregate direction | ___ | ___ | 03 | ___ | ___ |
| E03 Setup/control vs payload | ___ | ___ | 05–07 | ___ | ___ |
| E04 Firmware vs kernel | ___ | ___ | 09–10 | ___ | ___ |
| E05 Measure vs enforce | ___ | ___ | 11 | ___ | ___ |
| E06 W vs Wh | ___ | ___ | 12 | ___ | ___ |
| E07 Capability vs actual negotiation | ___ | ___ | 03–04 | ___ | ___ |
| E08 Discovered vs usable | ___ | ___ | 08 | ___ | ___ |
| E09 Model prediction vs actual observation | ___ | ___ | All | ___ | ___ |
| E10 Completion vs readiness/synchronization | ___ | ___ | 06–07, 10 | ___ | ___ |

### Correction protocol

1. Retain the first attempt, including the wrong step and assumptions.
2. Find the first incorrect premise, unit, edge, state change or inference. Classify the cause rather than only changing the final value.
3. Revisit the relevant theory and reference section. Explain in your own words why the correction works.
4. Solve a fresh example independently; record its date, inputs, intermediate steps and result.
5. Update the score only after checking the fresh evidence. If still incomplete, keep the gap open and schedule another revisit. Never invent a successful retest.

## 9. Laboratory and project evidence notebook

Complete these notes separately from the theory index. All required practical cases can be done on paper. The supplied fixtures use fictional platforms and controller state. Preserve independent first predictions before reading keys; a paper execution is a valid practical model trace, not a live machine observation.

| Activity | Date / attempt ID | Required artifact references | Evidence labels | Score / correction / retest |
|---|---|---|---|---|
| [Lab admission](Labs/README.md) | ___ | Safety choice, tool/route, prerequisites | ___ | Pending / ___ |
| [Guided lab G](Labs/01-draw-device-io-and-boot-sequence-guided-lab.md) | ___ | Topology, link worksheet, controller/event/DMA trace, boot/trust, power, independent redraw | ___ | Pending / ___ |
| [Independent lab I](Labs/02-independent-practice-and-evidence.md) | ___ | Independent SoC and boot variation, calculations, trace, discovery/uncertainty record | ___ | Pending / ___ |
| [Project orientation](Projects/README.md) | ___ | Entry gate, project contract, selected safe route | ___ | Pending / ___ |
| [Assessed project P](Projects/01-draw-device-io-and-boot-sequence.md) | ___ | Architecture, two boot paths, DMA routes, calculations, report, independent defense | ___ | Pending / ___ |
| [Project rubric](Projects/project-acceptance-criteria.md) | ___ | AC01–AC12 evidence and veto checks | ___ | Pending / ___ |
| [Fresh mastery case M](module-review-and-mastery-check.md) | ___ | Independent fresh practical, invalid buffer/failure boundaries, second check | ___ | Pending / ___ |

Use a separate dated record per attempt and per practical case. Do not use G output to claim independent I or project P completion. Do not read the fresh M key before assessment.

```text
Practical entry ID / date / case / attempt:
Required task and safe route (paper or optional authorized observation):
Source fixture/version and assumptions (SYN):
Initial state / reset or fresh copy confirmed:
Independent predictions and diagram/worksheet refs (CALC):
Trace of requested steps / valid and invalid boundaries:
Reference comparison and second independent check:
Optional selected OBS field, date, tool, scope (or UNKNOWN + reason):
Differences / first divergence / correction / fresh retest:
Deliverables and workspace-relative evidence references:
Safety veto / evidence-integrity veto (unassessed until checked):
Independent explanation / score / remaining work:
```

### Evidence index (optional working copy; no extra curriculum files required)

| Evidence ID | Case/lesson, date | Artifact or notebook section | Label | Assumptions and scope | Verification / limits |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Keep source/model, expected, calculated and actual observed information distinct. An OBS record is unnecessary if paper-only; use UNKNOWN for unavailable host fields. For a repeated paper run, reset the fictional state and independently check the same trace or changed inputs specified by the task. Record unexpected differences honestly. Do not manufacture screenshots or a real boot log. A correct diagram and model trace are legitimate evidence for the paper route.

## 10. Source register worksheet

Consult the existing authoritative register in §11 of the module roadmap rather than copying lengthy documentation here. These are navigation IDs, not a claim that you have read the sources. When checking a source, write the exact document title/version (or access date if unversioned), relevant section, what claim it supports and what remains uncertain. If you cannot access the source, write UNKNOWN and use another approved reference or record a revisit. Do not follow privileged command or repair procedures from documentation.

| Source ID | Document title/version/section | Date accessed | Claim supported and context | Uncertainty or conflicting source | My note ID |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

R01–R02 cover connectivity/platform examples; R03–R04 cover PCIe; R05 USB; R06 MMIO; R07 DMA/PCI; R08 IRQ; R09 driver binding; R10–R12 boot and OS startup; R13–R14 security; R15–R18 optional platform inspection and platform-specific context; R19–R21 thermal, power-state and electrical concepts. Follow the topic prompts and roadmap for exact source selections. In your own private notebook, record a public documentation URL if it helps locate the source; never store a secret or private system URL.

## 11. Formative practice and spaced retrieval

Use [practice-questions.md](practice-questions.md) after each topic. The original formative bank contains three questions per lesson (36 in total). Attempt before looking at the key, then record any correction and fresh retest. A formative answer is not a completed practical activity.

| Question / lesson | First independent attempt date and reference | Score | Error ID | Fresh question and evidence | Updated score / date |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Schedule a revisit 1–3 days after each first note, and another before module 19 (Integrated Capstone and Programming Readiness). Draw one map from memory, reproduce one calculation without the key, trace one state/event sequence, and explain one limitation. Reopen only the material needed to correct the gap. Record the explanation rather than merely memorizing the answer.

| Review ID | Original entry | Planned date | Actual date | Retrieval task | Result / new gap / next action |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

## 12. Mastery and completion record

Score 0 = unable or incorrect; 1 = guided, partial or not independently explained; 2 = independent, correct and explained with appropriate evidence. Pending means not assessed or unavailable required evidence, not a numerical score. A high score cannot hide an unresolved M requirement or a failed veto. Missing optional OBS does not prevent mastery when the paper case is completed honestly. Introductory (I) awareness and deferred (D) depth must not be mistaken for advanced implementation requirements.

The notebook itself is complete when at least twelve topic entries contain your original explanations, calculations or diagrams where relevant, assumptions and units, sources, uncertainties, initial attempts and corrections; dated lab/project notes and genuine evidence labels are present; errors have a traceable fresh remediation/revisit; and you can independently explain your reasoning. No learner score is prefilled. Completion of the notebook does not certify practical or final module mastery.

| Completion check | Learner evidence / date | Status |
|---|---|---|
| Twelve theory entries with original explanations and diagrams/traces | ___ | Pending |
| Formulas/distinctions, assumptions and units verified | ___ | Pending |
| Source ID, title/version, section and evidence label recorded | ___ | Pending |
| Unknowns and limitations documented without guesses | ___ | Pending |
| Initial attempts and correction history retained | ___ | Pending |
| Dated guided and independent lab notes | ___ | Pending |
| Dated project record and acceptance evidence | ___ | Pending |
| Fresh independent retests for errors | ___ | Pending |
| 1–3-day and pre-module-19 revisits planned/recorded when due | ___ | Pending |
| Safety and evidence integrity demonstrated | ___ | Pending |

For module exit, use [module-review-and-mastery-check.md](module-review-and-mastery-check.md): all twelve mastery tracker rows at 2; project AC01–AC12 all at 2 (24/24); fresh knowledge at least 18/20 with critical requirements and all gaps remediated; fresh practical M independently correct; no prerequisite gaps and both vetoes clear. Do not advance on document completion or average scores alone.

### Readiness to use this notebook

Before lesson 01, demonstrate that you can distinguish each evidence label, describe the safety boundary, prepare a blank entry, explain the one-way example without copying it, and identify how to record a fresh correction. If uncertain, return to the root README and try a different example. Record the date and evidence for the readiness check in your own notebook.

**Next file:** [01-motherboard-chipset-soc-and-component-connectivity.md](01-motherboard-chipset-soc-and-component-connectivity.md). Use this notebook throughout the module and revisit it before module 19. Do not advance past an unresolved required competency.
