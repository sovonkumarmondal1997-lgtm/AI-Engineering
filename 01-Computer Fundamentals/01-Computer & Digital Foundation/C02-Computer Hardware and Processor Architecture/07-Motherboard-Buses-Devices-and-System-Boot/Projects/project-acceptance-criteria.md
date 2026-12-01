# Project Acceptance Criteria — Device I/O and Boot Sequence Architecture Investigation

**Curriculum:** Stage 0 → Computer Fundamentals → Computer & Digital Foundation → C02 Computer Hardware and Processor Architecture → Module 07 Motherboard, Buses, Devices and System Boot  
**File:** `Projects/project-acceptance-criteria.md`  
**Instructional version:** 1.0  
**Assessment scope:** Case P, paper-based engineering architecture and reasoning; not a hardware deployment, a standards-conformance test or a professional certification.

> Read the acceptance workflow and blank records before attempting the project. The original rubric and detailed checks contain expected results. Hide the result-bearing sections until the initial independent project predictions and diagrams are recorded. Do not mark a competency as demonstrated by reading its solution.

## 1. Purpose and assessment prerequisites

This file is the controlling acceptance rubric for the [assessed project](01-draw-device-io-and-boot-sequence.md). It determines whether the learner has independently met the twelve required project criteria. It is distinct from the [project entry guide](README.md), which governs admission and navigation. It does not replace the project implementation instructions, the formative practice questions or the final module mastery check.

The reviewer may be the learner (self-assessment) or an available peer. Do not invent an independent reviewer. Review what the learner actually produced, not the quality of the supplied blueprint. A correct reference answer with no learner evidence cannot receive score 2. An equivalent diagram or alternative derivation is acceptable if all required relationships, assumptions, units and boundaries are demonstrably correct. Appearance, diagram software and optional hardware access do not determine acceptance.

### 1.1 Admission evidence

| Required prerequisite | Evidence locator (learner to fill) | Status |
|---|---|---|
| Entry mastery for modules 00–06 | — | Pending |
| All twelve theory outcomes attempted and applicable mastery independently demonstrated | — | Pending |
| [Laboratory entry requirements](../Labs/README.md) satisfied | — | Pending |
| [Guided Case G](../Labs/01-draw-device-io-and-boot-sequence-guided-lab.md) completed with independent redraw | — | Pending |
| [Independent Case I](../Labs/02-independent-practice-and-evidence.md) all five domains at 2 | — | Pending |
| Case P scope, safety and evidence mode selected | — | Pending |
| Initial Case P report and worksheets recorded before key consultation | — | Pending |

Do not confuse development of a curriculum file with completion of its exercises. Every row is initially pending. If prerequisites are not evidenced, stop assessment and complete the prerequisite work first. Use the [module README](../README.md) and [learning notes](../learning-notes.md) for navigation and remediation.

### 1.2 Mandatory safety contract

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

### 1.3 Evidence and notation

Use **SYN** for supplied or explicitly invented model inputs; **CALC** for derived results under stated assumptions; **VENDOR** for genuine model-specific published specifications; **OBS** only for an actual authorized observation; **UNKNOWN** for absent or unverified facts; **DOC** for reference-supported mechanisms. A report containing synthetic input and actual observations must keep the two environments separate. An omitted driver field is not evidence of an unbound driver. A paper trace is not a captured hardware trace. Use hexadecimal `0x` addresses, byte-addressed intervals, B for byte and b for bit; GB/s and MB/s are decimal, MiB is binary. A directional arrow conveys named control, data, event, power, heat or trust information; it does not assert a dedicated wire. Record assumptions and version wherever the meaning depends on platform or model.

## 2. Original acceptance contract (review after initial attempt)

The rubric evaluates the specific project, not the learner's future job readiness. Scale per criterion: 0 absent/incorrect; 1 partial/guided or unverified; 2 independently correct, traceable and explained. All criteria mandatory; maximum 24, require 24/24 plus vetoes (proposed design threshold consistent with prior module). Numerical tolerance for rounded PCIe values ±0.005 GB/s; timings ±0.01 ms when rounding to 2 decimals; byte addresses and bytes exact; power/energy within 0.01 in the stated unit if correctly rounded (if rounded to a less precise unit, explain rounding). No partial credit compensates for unsafe activity or false evidence.

| ID | Acceptance test for score 2 | Evidence |
|---|---|---|
| AC01 | Exact case inputs, source/version labels, scope, explicit assumptions and unknowns; safety plan followed | Scope and evidence record |
| AC02 | CPU-memory path, direct GPU/SSD paths, shared chipset uplink, NIC/controller/USB, separate power, and SoC comparison correctly represented | Topology diagram and legend |
| AC03 | Negotiated Gen4 x8 and Gen3 x4 ceilings correct; 7 vs 6 GB/s contention, USB 1.25 GB/s raw, 1.6 s bound and 60 W contract; no achieved-rate claims | Link budget worksheet |
| AC04 | Four exact MMIO addresses/access widths, valid 0x7FF0–0x7FFF and invalid 0x7FF4+16 range, clear distinction from RAM | Address map and range checks |
| AC05 | Both device I/O paths include app/driver/controller/CPU, setup, DMA to RAM, validation and ACK, payload separate from event/control | Two sequence diagrams |
| AC06 | Both event traces exact status, pending and bytes; four polls, 100 µs and 0.3 ms; IRQ 35 µs and 0.05 ms; 22.370 ms ideal 64 MiB transfer | Trace and timing worksheet |
| AC07 | Discovery/binding/initialization/usable distinctions correct, network driver unknown preserved | Inventory interpretation and lifecycle flow |
| AC08 | Successful boot path identifies firmware selection, loader, kernel, optional initramfs/root and services, boundary not universal | P1 diagram |
| AC09 | Rejected-image path stops before rejected loader, no eligible fallback, no kernel/services; safe escalation | P2 diagram |
| AC10 | Secure Boot policy vs TPM measurement evidence vs encryption distinguished; no total-security or integrity verdict claimed | Trust diagram/evidence table |
| AC11 | 500 W input, 50 W loss, 2 kWh, 60% output load; thermal flag interpretation, cooling/state axes and 1.421 model ratio explained | Power worksheet and heat/state diagram |
| AC12 | Independent changed-link and buffer variant, source-supported reasoning, discrepancy correction, reproducible diagrams/calcs, no privacy leaks | Report, verification log and self-defense |

**Safety veto:** no physical, firmware, security, driver, raw MMIO, DMA, system power or boot settings modifications, privileged access or load generation. Inspection within §1.5 and §5. No personal device data disclosed. If violated, stop, seek authorized support, retake using paper; no pass.

**Evidence veto:** no fabricated screenshots, hardware specs, thermal data, boot logs, security statuses or claimed completion. SYN/CALC/VENDOR/OBS/UNKNOWN distinguished. If evidence cannot be trusted, redo with traceable input; no pass until integrity restored. No requirement for a live observation if unsafe/unavailable.

Validation sequence: initial self-assessment → compare answer key and sources → correct mismatches → recheck all affected criteria → independent oral or written defense with fresh variation. A peer reviewer is useful but not assumed available; self-assess with key hidden, and state independent reviewer unavailable. Pass the project only if every criterion reaches score 2; separate module mastery follows §9. Keep rubric record dated; do not mark preemptively.

The section references in this preserved contract refer to the original module roadmap. The remainder of this file operationalizes the same criteria without changing their identifiers, thresholds or scope. All twelve are mandatory. Introductory real hardware details (e.g., actual IOMMU programming or firmware key management) are not new acceptance requirements.

### 2.1 Scoring procedure and noncompensatory gate

| Score/status | Interpretation | Reviewer action |
|---|---|---|
| Pending | Evidence has not yet been assessed | Leave score blank; no pass |
| 0 | Required work absent or incorrect | Identify missing or incorrect component, remediate and require fresh demonstration |
| 1 | Partial, guided, incomplete or unverified | Identify remaining gap; require independent, traceable explanation or changed input |
| 2 | Independently correct, traceable and explained | Record evidence locator and explanation supporting the score |

For a fully scored attempt, `S = s01 + s02 + ... + s12`, where each score is 0, 1 or 2. Maximum `S = 12 × 2 = 24`. A partial sum of recorded scores may be tracked but is not a completed score. Do not silently replace Pending with 0 in the formal record. The numerical sum is a convenience, not an alternative gate. Accept only if every score is 2 and both safety and evidence-integrity vetoes are clear; prerequisites and an actual independent defense must be established. Unverified safety or evidence integrity is pending, not clear. A failure of a veto means no pass for that attempt even if every score is 2.

```text
Case P report + independent prediction + prerequisite evidence
                      |
                      v
           Assess AC01 through AC12
                      |
           All 12 independently at 2?
               no /           \ yes
      correct and retake       verify safety AND evidence integrity
               |                 no /                \ both clear
               +--> reassess     STOP / remediate     record dated acceptance
                                    |                 (project only)
                            safe paper retake                 |
                                                              v
                                                 separate module mastery gate
```

For example, a hypothetical completed attempt with eleven 2s and one 1 totals 23/24 and cannot pass. A hypothetical 24/24 with evidence integrity unresolved also cannot pass. These are illustrative decision cases, not actual learner scores. No other criterion can compensate for an unsafe activity or false claim. Do not award bonus points for a live inspection, programming, attractive slides or additional topics.

### 2.2 Numerical verification and tolerances

| Quantity | Required interpretation | Tolerance / comparison |
|---|---|---|
| PCIe encoding-adjusted directional ceiling | Recompute from negotiated generation and width | ±0.005 GB/s for rounded values |
| Timing | Convert to common unit, check event boundary and cost scope | ±0.01 ms when rounding to two decimals |
| Addresses, byte count, byte values and state flags | Exact inclusive intervals and ordered trace | Exact; no numerical tolerance |
| Power and energy | Correct formula and dimensional units | Within 0.01 in stated unit when correctly rounded; justify less precise rounding |
| Other derived results | Preserve stated inputs and assumptions | Correct exact result or justified rounding; no new blanket tolerance |

Compare against an unrounded reference first; round only at the end. Use absolute difference in the stated unit, not an unexplained percentage. An accepted rounding error is not an accepted conceptual error. E.g., an answer close to a correct GB/s number that used a two-direction sum or wrong negotiated width fails the relevant conceptual check. A unit error, invalid interval, incorrect event order or unsupported inference cannot be hidden by tolerance. For timing, distinguish elapsed notification delay from CPU work and convert µs to ms only when needed; do not round away an event or count. The frequency ratio is dimensionless; the rubric's 1.421 is rounded, not a measured speedup. An alternative unit is valid only when conversion and meaning are clear (1.25 GB/s = 1250 MB/s, not 1.25 GiB/s).

## 3. Assigned input and controller reference (SYN)

Use these fixed Case P assumptions in every criterion. Copy them before calculating; any optional real inventory belongs to a different evidence record. The platform is fictional, not a real board manual.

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

The USB host upstream attachment is not specified. Do not assign it to CPU or PCH without evidence. The 6 GB/s link is a stipulated directional shared capacity, not a derived PCIe line rate. The thermal example explicitly includes a thermal-limit indicator at the later checkpoint; temperatures are not universal thresholds. Neither ACK timestamp is specified. The separate 64 MiB exercise does not change the 16-byte controller operation.

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

Read-only source bytes (hex, order matters): `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`.

EduIO-v1 uses identity mapping and coherent memory solely as a teaching assumption. Real DMA addresses, physical and CPU virtual addresses need not agree. A real device can write progressively, require explicit synchronization and have different status/ACK semantics. No real operation is to be performed. In the model, use a fresh reset for each route and for the changed-buffer defense.

## 4. Detailed reviewer checks (score 2 requires every applicable check)

Use the project milestone and artifact IDs as locators; the learner can use an equivalent naming scheme with a clear cross-reference. If any required condition fails, score 0 or 1 according to the original scale, record why and require remediation. A model simplification, explicitly allowed unknown, absent optional live evidence or a different valid diagram layout is not a defect.

### AC01 — Scope, inputs, provenance and safety (P0)

**Evidence:** dated report scope, Case P input table, safety declaration, evidence mode and source/version record.

| Check | Required independent evidence |
|---|---|
| AC01.a | All fixed inputs match Case P including negotiated versus maximum link, PCH demand, USB contract, boot policies, thermal indicator and power conditions |
| AC01.b | Case P, P1, P2 and P-bad differentiated; no substitution of G, I or M inputs |
| AC01.c | Facts supplied by the fixture distinguished from calculations, mechanism references and optional observations |
| AC01.d | Unknown USB upstream attachment, achieved rates, network driver status, security verdict/encryption, exact ACK times and unstated physical conditions retained |
| AC01.e | Scope is static diagrams and paper traces; safety plan, permission and time limits followed; no sensitive identifiers or privileged work |

Ask the learner to identify which row permits a claim about negotiated width and which would be needed for a real performance claim. A model width supports only the model ceiling, not actual throughput. An actual observation does not override P. A report with false evidence invokes the evidence veto, even if numerical answers look correct. If the issue is an honest input transcription error, retain the correction and recalculate downstream quantities.

### AC02 — Component connectivity (P1)

**Evidence:** P-TOP, P-SOC, labeled control/data/power/heat paths and topology edge checklist.

| Required relation | Case P interpretation |
|---|---|
| CPU ↔ RAM | Direct CPU memory path |
| CPU root port ↔ GPU | Direct; negotiated Gen4 x8 |
| CPU ↔ storage A | Direct CPU-attached NVMe Gen3 x4 |
| CPU ↔ chipset | One shared 6 GB/s ceiling in specified direction |
| Chipset ↔ storage B | Chipset attached; 4 GB/s assigned demand |
| Chipset ↔ NIC | Chipset attached; 3 GB/s assigned demand |
| Chipset ↔ EduIO | Controller attached; payload moves via interconnect and memory subsystem to RAM |
| USB host ↔ cable/device | Supplied 10 Gbit/s negotiated path; host upstream UNKNOWN |
| Firmware | Platform startup responsibility; physical storage/link details unspecified |
| Power and heat | Separate functional paths, not communication buses |
| Generic SoC | Integrated functions and possible external resources; explicitly generic, no invented PCH or commercial hardware |

Trace each known endpoint to its upstream boundary with the learner. Do not route CPU-direct GPU or storage A through the chipset simply because they share a board. Do not force storage B to be NVMe without a protocol input. Show the shared bottleneck once, not once per attached device. A topology sketch may group controllers but must preserve distinct root-port versus shared paths. For USB, an explicit UNKNOWN attachment is correct, not a missing edge to be guessed. Identify where information about the actual board would be required and use a separate official specification if applicable. No physical inspection required.

### AC03 — PCIe, USB and shared-resource link budget (P2)

**Evidence:** link budget worksheet with capability, negotiated value, encoding/direction, formula, units and limitations. Compare the independent derivation against the following CALC values.

For conventional Gen3/4 links, let `R` be GT/s per lane, `n` the negotiated lane count and `e=128/130` the encoding efficiency. The one-direction encoding-adjusted ceiling in decimal GB/s is `R × e × n / 8`. This excludes protocol overhead and is not measured throughput.

| Test | Calculation | Expected result |
|---|---|---|
| GPU | 16 × 128/130 × 8 / 8 | 1024/65 ≈ 15.753846 GB/s |
| Storage A | 8 × 128/130 × 4 / 8 | 256/65 ≈ 3.938462 GB/s |
| Shared demand | 4 + 3 | 7 GB/s same direction |
| Excess demand | 7 − 6 | 1 GB/s |
| Aggregate served | ≤ stipulated ceiling | At most 6 GB/s, allocation UNKNOWN |
| USB raw bound | 10 Gbit/s / 8 | 1.25 GB/s = 1250 MB/s |
| 2 GB via USB | 2×10^9 B / (1.25×10^9 B/s) | 1.6 s ideal lower bound |
| Separate PD maximum | 20 V × 3 A | 60 W; actual draw UNKNOWN |

Second check: GPU raw 128 Gbit/s after multiplying lanes; divide by 8 to get 16 GB/s before encoding; multiply by 128/130 for the same answer. Storage A raw 32 Gbit/s → 4 GB/s before encoding → 256/65 GB/s. This rearranged calculation checks unit conversion; the learner must also explain the direction and negotiated width independently. USB-C is a connector form, not a guaranteed protocol, speed or power contract. The fixture's maximum Gen5 x16 endpoint does not set the negotiated link. The 6 GB/s stipulated uplink is not a guaranteed achieved 6 GB/s nor a per-device rate; reject any asserted 3 GB/s equal share or arbitrary NIC rate. A 2 GiB calculation does not answer the 2 GB question; correct the units and retake. No real bandwidth benchmark.

### AC04 — MMIO map and buffer boundaries (P3)

**Evidence:** P-MAP, register-permission table, valid/invalid range calculations, statement of real access limitations.

| Resource | Inclusive address range | Required meaning |
|---|---|---|
| RAM | 0x0000–0x7FFF | Ordinary 32 KiB RAM |
| STATUS | 0x8000–0x8003 | Aligned 32-bit read-only; bit0 DONE, bit1 BUSY |
| DEST | 0x8004–0x8007 | Aligned 32-bit read/write destination base |
| LEN | 0x8008–0x800B | Aligned 32-bit read/write length |
| CMD | 0x800C–0x800F | Aligned 32-bit write-only; START=1, ACK=2 |
| Unassigned | 0x8010–0xFFFF | Invalid/unassigned in model, not a claimed usable resource |

For each range compute inclusive last byte `D + L − 1` using nonwrapping arithmetic. Check length in {4, 8, 12, 16}, base divisible by 4, entire interval inside RAM. P: `0x7FF0 + 15 = 0x7FFF`; decimal `32752 + 15 = 32767`. P-bad: `0x7FF4 + 15 = 0x8003`; decimal `32756 + 15 = 32771`. Both are aligned but only P is entirely in RAM. The invalid case overlaps the device resource and must not issue START. The address space size is 65536 B; RAM 32768 B, register bank 16 B and unassigned 32752 B. Do not perform a partial register access or treat STATUS as a buffer byte. The learner should be able to explain why the invented no-side-effect status read says nothing about arbitrary hardware. No real addresses, commands or driver changes.

### AC05 — Separate polling and interrupt DMA diagrams (P4)

**Evidence:** P-IO-POLL and P-IO-IRQ, two independently understandable diagrams with named arrows. Read them without the original lesson open; require a reader to distinguish setup, payload and completion.

| Path | Required functional sequence |
|---|---|
| Common request | Application → OS/driver/CPU → validate buffer, arrange mapping/ownership, write DEST/LEN, START |
| Common payload | Controller source → DMA engine → interconnect/memory subsystem → RAM buffer; not through CPU copy registers |
| Polling | Driver requests STATUS → controller returns BUSY or DONE; repeat until DONE; no IRQ in polling mode |
| Interrupt | Completion produces pending event → platform routing → CPU/OS handler checks DONE; CPU may do other work |
| Common completion | Driver verifies completion and synchronizes/validates buffer before consumer access → ACK clears status/event → result available |

The sequence is logical, not a required implementation ordering on all hardware. A validated buffer can be ready at driver level before ACK in the toy model; ACK itself does not make the bytes appear or disappear. The application consumes only a validated ready buffer. Include identity/coherence assumptions and explain that real APIs enforce mapping, permissions, ordering and synchronization. Ask the learner to trace one byte and one notification independently. Drawing an IRQ as the payload path or a CPU copying each DMA byte is an architectural failure. A generic CPU/driver node is acceptable if roles and directions are unambiguous.

### AC06 — Exact event traces, timing and offload (P4–P5)

**Evidence:** two event tables, ordered buffer bytes and timing worksheet. Use separate model resets. Z is sixteen `00` bytes; F is the complete ordered sixteen-byte source shown in section 3. Substituting F for every payload row is allowed only if the full F sequence is explicitly defined. All addresses and bytes exact.

| Poll event | Time (ms unless noted) | STATUS | Pending IRQ | Buffer |
|---|---|---|---|---|
| Reset | Before START | 0 | No | Z |
| Configure | Before START | 0 | No | Z |
| START | 0 | 2 | No | Z |
| Poll | 0 | 2 | No | Z |
| Poll | 1.5 | 2 | No | Z |
| Poll | 3.0 | 2 | No | Z |
| Completion | 4.2 | 1 | No | F |
| Poll detects DONE | 4.5 | 1 | No | F |
| Verify/synchronize | After detection | 1 | No | F |
| ACK | After validation; exact time unknown | 0 | No | F |

| IRQ event | Time (ms unless noted) | STATUS | Pending IRQ | Buffer |
|---|---|---|---|---|
| Reset | Before START | 0 | No | Z |
| Configure | Before START | 0 | No | Z |
| START | 0 | 2 | No | Z |
| Other CPU work/wait | Before completion | 2 | No | Z |
| Completion | 4.2 | 1 | Yes | F |
| Handler detects DONE | 4.25 | 1 | Yes | F |
| Verify/synchronize | After detection | 1 | Yes | F |
| ACK | After validation; exact time unknown | 0 | No | F |

The pending flag belongs to the toy controller; it need not describe a real interrupt controller's in-service state. Device completion time is stipulated, not computed from line rate. F is present after completion but not available to the application until confirmed under the ownership/validation contract. ACK leaves all bytes unchanged; the source and every RAM byte outside the intended buffer are unchanged. The next address after `0x7FFF` is not RAM. Compare the source prefix, byte count, end address and final state; status sequence 0→2→1→0, with repeated observations allowed. Readiness is not storage durability. Require the learner to explain that exact ACK time cannot be obtained by adding CPU handling cost to arrival time without assumptions about execution and other work.

| Timing quantity | Independent arithmetic | CALC result |
|---|---|---|
| Poll checks including t=0 | 0, 1500, 3000, 4500 µs | 4 |
| CPU polling work | 4 × 25 µs | 100 µs = 0.10 ms |
| Detection delay | 4500 − 4200 µs | 300 µs = 0.30 ms |
| IRQ handling cost | Given | 35 µs = 0.035 ms |
| IRQ detection delay | 4250 − 4200 µs | 50 µs = 0.05 ms |
| CPU-work difference | 100 − 35 µs | 65 µs less for IRQ in P |
| Detection difference | 300 − 50 µs | 250 µs less for IRQ in P |
| Transfer size | 64 × 2^20 | 67,108,864 B |
| Ideal 64 MiB transfer bound | 67,108,864 / (3×10^9) s | 0.0223696213 s ≈ 22.370 ms |

The common setup/result work is excluded from notification comparison; no universal superiority claim. The 64 MiB exercise is independent of EduIO's 16-byte buffer. Its bandwidth bound assumes all payload bytes traverse the capped path, not a measured sustained transfer. Discuss at least the setup/completion CPU responsibility and the possible effect of high event rates, batching or contention. A CPU overhead figure is not an elapsed wall-clock duration. Do not calculate hardware performance from this trace.

### AC07 — Device lifecycle (P6)

**Evidence:** P-LIFE and inventory interpretation with evidence types. Distinguish discovery/enumeration, matching/binding, successful initialization, usable interface and actual operation. Binding and initialization can overlap in implementation; the diagram is functional.

| Device | Given driver evidence | Unsupported inference to reject |
|---|---|---|
| Storage A | Bound | Filesystem and health proven |
| EduIO | Bound | Real hardware operational or error-free |
| Network controller | Discovered; driver not reported | Explicitly unbound or physically faulty |
| USB device | Class driver bound | All features, negotiated cable rate or working application proven by binding |
| GPU / storage B | Driver status not supplied | Bound solely because topology exists |

The expected answer is evidence-specific. Do not turn a successful project boot into proof of all peripheral health. Require a plausible failure boundary (not discovered, discovered but unbound, initialization failure or bound with failed operation) and one safe next evidence request: a sanitized existing status field or authorized support, not driver reinstallation or forced discovery. Explain application requests go through driver/OS interfaces, not arbitrary MMIO addresses. No device configuration changes.

### AC08 — Successful boot path (P7)

**Evidence:** Boot-P1 diagram with selection, authorization, handoff, kernel, root and services; platform scope stated.

```text
P1 (SYN): reset -> firmware checks/initialization -> UEFI boot policy
  -> primary EFI loader selected and signature accepted
  -> OS loader verifies kernel under stipulated policy
  -> load/transfer control; end firmware boot services at applicable handoff
  -> kernel initializes essential subsystems/drivers
  -> early user space/initramfs if used -> real root available
  -> normal user-space services ready (explicit fixture outcome)
```

The acceptance check requires correct ordering of the named checkpoints, not a universal chronology for every driver or service. Boot services end through the applicable successful handoff; UEFI runtime services may remain. Initramfs is optional in general, and an EFI application may be a loader or compatible kernel depending on configuration. P1's readiness follows supplied evidence, not merely loader authorization. The learner must explain the difference between firmware boot selection and OS initialization. No inferred actual boot duration, login status outside fixture or change to boot order.

### AC09 — Rejected boot path (P7)

**Evidence:** Boot-P2 diagram; no eligible fallback, rejection terminal state and conceptual escalation.

```text
P2 (SYN): reset -> firmware checks complete -> attempt primary EFI image
  -> enforcing policy detects applicable revocation -> REJECT
  -> no eligible fallback -> firmware boot-stage failure in this run
     (rejected loader, kernel, root and services NOT REACHED)
  -> authorized owner/IT support only; no configuration or repair action here
```

Reject a diagram that shows the revoked loader executing, the kernel running or services ready in this run. The rejected image was attempted for authorization/loading, not launched. No other path is eligible under the supplied model. A real machine can have other policy and recovery choices; do not invent them for P2. The reviewer asks why an image signed at one time might later be rejected under an active revocation policy. A missing kernel after a successful loader would be a different failure boundary. Keep prior run evidence distinct from this run. Do not try a revoked image, disable Secure Boot, change keys or repair a real boot failure.

### AC10 — Platform trust and security (P8)

**Evidence:** P-TRUST and separate evidence table; identify what is established versus unknown.

| Mechanism | Given / supported in P | Not established |
|---|---|---|
| Secure Boot | Enforcing both runs; P1 authorized, P2 rejected | Every later component verified or complete safety |
| OS verification | P1 loader verifies kernel under model policy | P2 kernel launch or verification |
| TPM | Present | Encryption enabled, accepted attestation, malware absence |
| Measurement | Selected measurement recorded in P1 | Complete measurement history or verified verdict, P2 record status |
| Encryption | UNKNOWN | Enabled or disabled |
| Verifier | No integrity verdict supplied | Trusted or compromised system classification |

Draw enforcement (policy → allow/reject), measurement (selected component digest → PCR and event record → verifier decision if evidence evaluated), and key-protection/encryption (protected key handling may support encryption → data confidentiality under assumptions) separately. Measurement alone is not enforcement. TPM presence alone does not establish encryption or a successful attestation. PCR extends summarize selected measured data; no actual PCR value or keys are required. A signed image is not a guarantee of no vulnerabilities. Note that only authorized owner/IT can handle policy changes. Assess mechanism reasoning and evidence boundaries; never collect actual TPM identities, keys, logs or security configuration details.

### AC11 — Power, cooling and state families (P9)

**Evidence:** power worksheet, P-HEAT and P-STATE, thermal interpretation and fixed-cycle time ratio. Use the supplied 450 W modeled DC load, 90% efficiency at that load, 750 W rated output and four hours constant operation. Electrical examples are arithmetic, not instructions to measure current or mains power.

| Test | Calculation | Expected result |
|---|---|---|
| Input power | 450 / 0.90 | 500 W |
| Conversion loss | 500 − 450 | 50 W |
| Rated-output fraction | 450 / 750 | 60% |
| Input energy | 500 × 4 | 2000 Wh = 2 kWh |
| Output energy (check) | 450 × 4 | 1800 Wh = 1.8 kWh |
| Loss energy (check) | 50 × 4 | 200 Wh = 0.2 kWh |
| Energy balance | 1.8 + 0.2 | 2 kWh |
| Equal-cycle time ratio | (N/1.9 GHz)/(N/2.7 GHz) = 2.7/1.9 | 27/19 ≈ 1.421053 |

Independently check `500 × 0.90 = 450` and `450 + 50 = 500`. Capacity is not measured consumption, efficiency is not utilization, W is power and Wh is energy. Real AC power must not be inferred from DC multiplication without the applicable input model. The 70°C/2.7 GHz and 86°C/1.9 GHz synthetic checkpoints have an explicit thermal-limit indicator only at the later checkpoint; this supports the modeled thermal-throttling conclusion, not a universal temperature limit. Frequency reduction alone cannot establish the cause. At equal cycles and no other bottlenecks the later time is about 1.421 times the earlier time; actual throughput and cycle counts unknown.

Review cooling flow chip → package/interface → heatsink/heat exchanger → cooling medium → ambient; show sensors → control policy → power/frequency adjustment as feedback, not heat flow. Distinguish global/system G/S states, CPU C idle/executing states, device D states, active performance P states; support depends on platform, and exact P current states are not supplied. No stress testing, mains work, tuning or fan/PSU modifications. A real abnormal temperature is a stop/escalation condition, not a lab task.

### AC12 — Reproducibility, independent defense and correction (P10–P11)

**Evidence:** report, source register, discrepancy log, independent changed-link AND changed-buffer demonstration and dated assessment. Reviewer can reconstruct every calculation and flow from the report alone. Explain each source's scope, model/version and section; primary mechanism sources do not substantiate synthetic input numbers. Provide a second independent manual computation for key results, not merely duplicate the key. If no peer is available, hide answer key and record self-assessment honestly. Every correction must preserve original attempt, reason, revised answer, affected criteria and fresh verification; if no discrepancy genuinely found record that with what was checked, not a manufactured error.

Required variation: change only GPU negotiated width from Gen4 x8 to Gen4 x4; ceiling `16 × 128/130 × 4 / 8 = 512/65 ≈ 7.876923 GB/s` (half the model ceiling, not necessarily half actual throughput). Change buffer to `DEST=0x7FF8, LEN=8`; last byte `0x7FFF`, aligned, wholly in RAM. Reset before each route. Expected first eight bytes `10 20 30 40 50 60 70 80`; same payload after ACK; pending IRQ only at completion in IRQ mode, cleared on ACK; outside buffer/source unchanged. Timing unspecified for this variation unless explicitly declared unchanged. Do not derive a shorter actual completion time from the shorter buffer. Require both changed-input explanations, not only recognition of the answers. If these values have already been studied, use the fresh alternative in section 6 for independent reassessment in addition to demonstrating understanding of the prescribed variation. No new real hardware action.

## 5. Review records and verification workflow

### 5.1 Blank acceptance record

Fill after independent attempt. An evidence locator should identify report revision, section, diagram, table row or worksheet. Do not assign a score simply because the corresponding deliverable has a title.

| Criterion | Evidence locator | Initial score (or Pending) | Discrepancy/remediation | Final score (or Pending) |
|---|---|---|---|---|
| AC01 | — | Pending | — | Pending |
| AC02 | — | Pending | — | Pending |
| AC03 | — | Pending | — | Pending |
| AC04 | — | Pending | — | Pending |
| AC05 | — | Pending | — | Pending |
| AC06 | — | Pending | — | Pending |
| AC07 | — | Pending | — | Pending |
| AC08 | — | Pending | — | Pending |
| AC09 | — | Pending | — | Pending |
| AC10 | — | Pending | — | Pending |
| AC11 | — | Pending | — | Pending |
| AC12 | — | Pending | — | Pending |

| Assessment metadata | Learner entry |
|---|---|
| Assessment date / report revision | Pending |
| Assessment mode and reviewer (self or available peer) | Pending |
| Key hidden during initial attempt / fresh defense | Pending |
| Admission evidence | Pending |
| All 12 final scores recorded | Pending |
| Total /24 (only after all scored) | Pending |
| Safety veto (clear / violated / pending) | Pending |
| Evidence-integrity veto (clear / violated / pending) | Pending |
| Independent defense locator | Pending |
| Result and next action | Pending |

### 5.2 Source and evidence record

Use the original module reference register and the project brief section 5.2. The project specifically requires the following reference IDs for descriptive mechanisms, not synthetic inputs. Record the exact document title, revision or access date and section in the report. If a source is unavailable, disclose the limitation, use an authoritative equivalent if possible and identify what it supports. Do not fabricate citations or follow operational examples that exceed the safety boundaries. Read only relevant descriptive sections. A source citation is not proof of a measured result.

| ID | Mechanism | Source locator and version (blank) |
|---|---|---|
| R01 | CPU and chipset connectivity | — |
| R03 | PCIe rates, encoding, width and direction | — |
| R05 | USB interface and power distinctions | — |
| R06 | MMIO access and permissions | — |
| R07 | DMA and mapping/ownership | — |
| R08 | Interrupts and handler role | — |
| R09 | Driver binding and lifecycle | — |
| R10 | UEFI boot policy and services handoff | — |
| R11 | Kernel, initramfs and normal user-space startup | — |
| R13 | Secure Boot policy and TPM capabilities | — |
| R19 | Thermal limits and TDP awareness | — |
| R20 | ACPI state families | — |
| R21 | Electrical power, energy, efficiency | — |

Adapt the original lab evidence template for Case P below; do not record sensitive fields.

| Field | Entry to record |
|---|---|
| Project/case and date | P, P1/P2, P-bad or defense; actual date |
| Mode | Paper SYN/CALC or separately identified optional OBS |
| Environment | Paper model or sanitized authorized environment |
| Reference | Source ID/version/section or fixture |
| Prediction | Initial independent result before key |
| Calculation | Given values, formula, units, steps, rounding |
| Observed/evidence | Paper trace or actual selected field, never confuse them |
| Discrepancy | Difference, uncertainty and correction |
| Safety | Limits and no prohibited action/exposure |
| Mastery | Independent 0–2 score with explanation or Pending |

### 5.3 Independent verification sequence

1. Record report revision and initial predictions before the key. Check scope, evidence provenance and safety first. If unsafe, stop.
2. Check each diagram edge against Case P and documentation; name source, destination, direction and meaning. A conceptual edge is not physical verification. For each failure flow, check the last reached state and do not traverse impossible downstream states.
3. Recompute link budget with units, buffer intervals using hex and decimal, timing using integer microseconds, energy by independent balance. Compare exact byte lists, source and untouched RAM; no model action crosses the allowed range.
4. Compare the initial report to the detailed criterion and project key only after step 1. Record a provisional score and evidence locator for each criterion. An unsupported claim must be marked incorrect or incomplete even when plausible.
5. Correct mismatches, preserve original non-sensitive predictions and rerun affected checks. Inspect the whole report for secondary effects (e.g. changing width changes link calculations and diagram labels). Reassess evidence/safety vetoes as separate checks.
6. Conduct fresh written or oral defense with key hidden. A peer can vary a supplied input; if no peer, use self-assessment and fresh inputs. Record how the result was derived and why the answer is valid; if guided, score no more than 1 until independently demonstrated.
7. Record final scores and both vetoes. If any pending, 0, 1 or veto not clear, project acceptance remains incomplete. Retain dated non-sensitive evidence for later capstone and module review.

### 5.4 Discrepancy and retest log

| ID / criterion | Initial prediction / revision | Expected or documented basis | Root reasoning error / unknown | Corrected result and units | Affected criteria and fresh test | Retest evidence and score |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

Example only (SYN/CALC, not learner evidence): a reviewer sees a two-direction sum used for AC03. The learner re-derives one-direction ceiling and labels the distinction, then calculates a fresh width independently. Retain the original non-sensitive error; do not silently edit it away. If a correction reveals a safety or privacy breach, do not retain sensitive material to demonstrate traceability; follow authorized owner/IT guidance for safe handling and record only a sanitized incident summary. Integrity must be restored before a later attempt may pass. No hardware repair procedures are part of this assessment.

## 6. Fresh defense and remediation (supplementary, not the reserved Case M)

The original AC12 variation is mandatory. If the learner has already seen its solution, require a fresh independent demonstration too. The following alternative is a supplementary paper case, not a revision to P or a replacement for M. Hide the answer key. Allow the learner to explain independently using the required conceptual boundaries, exact calculations and units. No additional time limit is imposed by the rubric beyond the module safety limits. All other Case P assumptions remain only if explicitly retained; no timing is inferred from changed width or length.

### 6.1 Fresh variation prompt

Use a new independent run with GPU Gen3 x8 negotiated, controller destination `0x7FF4`, length 12. Check an invalid alternative `0x7FF4`, length 16. For the valid trace only, assume START at t=0, completion at 5.6 ms, polls at 0, 2, 4, 6 ms, cost 20 µs per poll; interrupt handled at 5.7 ms costing 45 µs. ACK only after validation, timestamp unspecified. The independent large transfer is 24 MiB capped at 2 GB/s. As separate power inputs, use 240 W output at 80% efficiency, 600 W rated output and 2 hours constant. The boot report says the authorized loader starts the kernel, then the required root filesystem is unavailable. No security enforcement, measurement or encryption status is supplied in that separate report. Draw the valid and invalid range, both notification paths, failure boundary and a trust-evidence table. Label all changed inputs SYN; derive results CALC. Do not reuse the original P timing. Explain the new limits and how the resulting changes propagate to the diagrams. The reviewer may substitute other valid inputs and independently derive expected results using the same rules.

### 6.2 Retest verification key (open only after independent response)

| Item | Reference reasoning / value |
|---|---|
| GPU | 8×128/130×8/8 = 512/65 GB/s ≈ 7.876923 GB/s one direction |
| Valid buffer | 0x7FF4 + 11 = 0x7FFF; base aligned, length 12 |
| Invalid buffer | 0x7FF4 + 15 = 0x8003, beyond RAM; no START |
| Valid payload | 10 20 30 40 50 60 70 80 90 A0 B0 C0 |
| Polling state | 2,2,2,1 at supplied poll times; no IRQ; ACK clears DONE |
| IRQ state | BUSY until 5.6 ms, DONE and pending at completion; check at 5.7 ms; ACK clears pending and DONE |
| Poll work / delay | 4×20 = 80 µs; 6−5.6 = 0.4 ms |
| IRQ work / delay | 45 µs; 5.7−5.6 = 0.1 ms |
| 24 MiB path | 25,165,824 B / 2×10^9 B/s = 12.582912 ms lower bound |
| Input power | 240/0.8 = 300 W |
| Loss | 300−240 = 60 W |
| Output load | 240/600 = 40% |
| Input energy | 300×2 = 600 Wh = 0.6 kWh |
| Boot boundary | Kernel/early-user-space root failure, not a loader rejection; services ready not established |
| Security | No enforcement, measurement or encryption status can be inferred from the separate report |

Each valid trace starts idle with destination zeros, setup then START, no precompletion consumption, exact source prefix at completion, checks/validation and ACK preserving data. Outside-buffer RAM and source unchanged. A new case is independent only if not solved with the key open. If this key is already known, select a materially new buffer, negotiated width, timing or failure scenario and independently calculate a new reference. A reviewer may use a second derivation. Do not use the reserved final mastery Case M as a practice retake.

### 6.3 Targeted remediation map

| Affected criteria | Review and fresh demonstration |
|---|---|
| AC01 | Recopy fixture, label source and uncertainty; independently identify unsupported claims and prohibited actions |
| AC02 | [Lesson 01](../01-motherboard-chipset-soc-and-component-connectivity.md) and [lesson 02](../02-address-data-and-control-buses.md); redraw a changed direct/shared topology with generic SoC distinction |
| AC03 | [Lesson 03](../03-pcie-lanes-generations-and-bandwidth.md), [lesson 04](../04-usb-and-device-interface-basics.md); change negotiated width or USB rate and recompute, explaining bounds |
| AC04 | [Lesson 05](../05-device-controllers-and-memory-mapped-io.md); independently map registers and classify fresh aligned, unaligned and crossing intervals |
| AC05–AC06 | [Lesson 06](../06-polling-interrupts-and-interrupt-handling-intuition.md), [lesson 07](../07-direct-memory-access-dma-and-cpu-offload.md); reconstruct both flows, reset model, change timing and length, validate payload and status |
| AC07 | [Lesson 08](../08-device-drivers-and-device-discovery.md); classify a fresh sanitized inventory with missing fields |
| AC08–AC09 | [Lesson 09](../09-bios-uefi-post-and-boot-order.md), [lesson 10](../10-bootloader-kernel-initialization-and-system-startup.md); redraw a new authorized or rejected path, stop at first supported failure |
| AC10 | [Lesson 11](../11-secure-boot-and-trusted-platform-module-awareness.md); draw separate trust mechanisms and classify a new incomplete report |
| AC11 | [Lesson 12](../12-power-supply-cooling-thermal-throttling-and-power-states.md); change output/efficiency/duration, separate thermal evidence and state axes |
| AC12 | Repeat independent derivations and changed-input defense with key hidden, update evidence locators, correct and rerun affected checks |

After remediation, do not promote a guided score 1 to 2 solely on the corrected answer. Require fresh independent explanation. If safety or evidence integrity was violated, stop, obtain authorized guidance and retake using paper only; do not pass the violated attempt. Record the new attempt distinctly and demonstrate integrity restored.

## 7. Final declaration and downstream handoff

| Required acceptance gate | Learner record |
|---|---|
| Prerequisites and admission verified | Pending |
| Original P report and all required diagrams/worksheets present | Pending |
| Every AC01–AC12 independently at 2, total 24/24 | Pending |
| Mandatory changed-link and changed-buffer defense independently explained | Pending |
| Corrections and independent retests complete, if necessary | Pending |
| Safety veto clear | Pending |
| Evidence-integrity veto clear | Pending |
| Date, revision and evidence locators recorded | Pending |
| Project acceptance decision (pass / not pass / pending) | Pending |

This declaration is intentionally blank. Completing project acceptance does not complete the module. Retain the genuine report and non-sensitive evidence in the authorized learning workspace for module 19 capstone. Complete [practice questions](../practice-questions.md) and the separate [module review and mastery check](../module-review-and-mastery-check.md). The original module exit gate requires all twelve mastery rows at 2, project 24/24, at least 18/20 independent first-pass summative answers with mandatory critical items correct after fresh remediation, independent evidence for K01/K13, fresh Case M practical, no prerequisite gaps and both vetoes clear. The 18/20 threshold is a proposed educational design threshold, not an empirically calibrated certification. Do not use project acceptance to assert production deployment, workplace readiness or professional certification. Record pending items in learning notes and progress tracker; do not proceed on a missing critical competency.
