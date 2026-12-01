# Module Review and Mastery Check — Motherboard, Buses, Devices and System Boot

**Instructional version:** 1.0 | **Role:** final module assessment and progression gate | **Mode:** paper-only

**Curriculum:** Stage 0 — Computer Fundamentals → 01-Computer & Digital Foundation → C02-Computer Hardware and Processor Architecture → 07-Motherboard-Buses-Devices-and-System-Boot.

This file assesses what the learner can independently explain, calculate, diagram, verify and document after the theory, laboratories and assessed project. It is not another theory lesson, an invitation to configure a machine, or a professional hardware/security certification. A complete set of instructional files is not evidence that the learner has completed the module. All scores and dates below are blank until the learner actually demonstrates the corresponding competence.

> **Assessment integrity:** Complete sections 3–5 and retain the initial attempt before opening section 6 (knowledge and practical keys). Close the key before any fresh remediation task. A reviewer can conceal those sections or provide the question and fixture pages separately. Do not count an answer recalled from an exposed key as independent evidence; use a fresh equivalent assessment when necessary.

## 1. Admission, resources and assessment sequence

### 1.1 Mandatory prerequisites

Read the [module README](README.md) for the entry requirements and the recommended study order. Confirm the prerequisites from modules 00–06 have been independently demonstrated, including binary/hexadecimal conversion, units, CPU execution, memory, storage and the safety/evidence rules. If an upstream competency is missing, stop at the readiness gate and revisit it rather than treating this assessment as a substitute.

| Admission requirement | Evidence location | Status / dated evidence |
|---|---|---|
| Earlier module prerequisites | Existing Stage 0 notes and progress tracker | |
| All 12 theory notes with own explanations and corrections | [learning-notes.md](learning-notes.md) | |
| Formative practice and documented remediation | [practice-questions.md](practice-questions.md) | |
| Guided lab completed and independent redraw demonstrated | [Guided Case G](Labs/01-draw-device-io-and-boot-sequence-guided-lab.md) | |
| Independent lab completed, all five domains score 2 | [Independent Case I](Labs/02-independent-practice-and-evidence.md) | |
| Case P project report and independent defense | [Project brief](Projects/01-draw-device-io-and-boot-sequence.md) | |
| All AC01–AC12 score 2, 24/24; both project vetoes clear | [Project acceptance criteria](Projects/project-acceptance-criteria.md) | |
| No outstanding prerequisite, safety or evidence-integrity issue | Existing dated evidence and discrepancy records | |

Read [Labs/README.md](Labs/README.md) and [Projects/README.md](Projects/README.md) if the admission evidence is incomplete. Do not create extra required directories or files: retain records in the existing notes/workspace and Stage 0 tracker. All paper-only work is acceptable; no screenshot, real hardware observation, benchmark or system change is required.

### 1.2 Theory-to-competency map

Use this map after the first attempt to find the specific lesson to revisit. For the initial knowledge assessment, use closed notes for conceptual and numerical work; consult specifications afterwards to check exact version-specific details. A calculator for arithmetic, blank paper or an existing Markdown editor is sufficient. Use a second person to review if available, otherwise label self-assessment explicitly. Neither tool use nor access to a reviewer is a condition of passing.

| Lesson | Review focus | Knowledge | Practical task |
|---|---|---|---|
| [01](01-motherboard-chipset-soc-and-component-connectivity.md) | Hardware connectivity | K01 | M1 |
| [02](02-address-data-and-control-buses.md) | Address/data/control | K02, K03 | M2 |
| [03](03-pcie-lanes-generations-and-bandwidth.md) | PCIe | K04–K06 | M3 |
| [04](04-usb-and-device-interface-basics.md) | USB | K07 | M3 |
| [05](05-device-controllers-and-memory-mapped-io.md) | MMIO | K08, K09 | M4 |
| [06](06-polling-interrupts-and-interrupt-handling-intuition.md) | Polling/IRQ | K10 | M5 |
| [07](07-direct-memory-access-dma-and-cpu-offload.md) | DMA | K11, K12 | M4, M5, M6 |
| [08](08-device-drivers-and-device-discovery.md) | Drivers | K13 | M7 |
| [09](09-bios-uefi-post-and-boot-order.md) | Firmware boot | K14, K15 | M8 |
| [10](10-bootloader-kernel-initialization-and-system-startup.md) | Kernel/startup | K15, K16 | M8 |
| [11](11-secure-boot-and-trusted-platform-module-awareness.md) | Platform trust | K17, K18 | M9 |
| [12](12-power-supply-cooling-thermal-throttling-and-power-states.md) | Power/thermal | K19, K20 | M10 |

### 1.3 Suggested assessment plan

| Phase | Suggested effort | Required outcome |
|---|---|---|
| Admission | Before starting | All prerequisites verified; safe paper route selected |
| Knowledge | 45–60 min | Original K01–K20 attempt saved before key |
| Fresh practical | 60–90 min | Case M diagrams, calculations, traces, evidence and second check saved before key |
| Verification | As needed | First-pass results retained; discrepancies identified |
| Remediation | As needed | Fresh independent demonstrations, not copied answers |
| Exit gate | After review | All conditions independently satisfied |

The core assessment takes 105–150 minutes (1 h 45 min to 2 h 30 min), excluding admission, review and remediation. The module's overall review block is 3–5 focused hours, including practice and notes. These are study estimates, not deadlines; never rush or perform unsafe actions to finish. If interrupted, record the time and status; resume without consulting the key if the attempt is still in progress.

```text
Entry requirements and existing evidence
                 |
                 v
       Knowledge attempt K01–K20
                 |
                 v
       Fresh Case M practical attempt
                 |
                 v
       Preserve initial responses -> compare with key
                 |
                 v
       Record errors -> fresh retake (if needed)
                 |
                 v
       All exit gates satisfied? -- no --> remain pending; remediate
                 |
                yes
                 v
       Dated module completion record -> module 08
```

## 2. Safety, evidence and reasoning contract

### 2.1 Original mandatory safety requirements

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

**Stricter assessment boundary:** every task in this final review is paper-only, including register and interrupt traces, boot-policy simulations, power calculations and security cases. Optional inspection in earlier lessons or labs is not part of this assessment. Do not launch real inspection commands to answer the questions. If you encounter a real concern such as abnormal heat during normal use, stop the assessment, save work if safe and follow the owner/IT support procedure; do not troubleshoot by changing power, security or firmware settings.

### 2.2 Evidence and notation

| Label | Meaning | Correct use here |
|---|---|---|
| SYN | Synthetic specification or example | Assigned Case M facts and invented diagrams |
| CALC | Calculated result under stated assumptions | Formula, units, exact interval and computed value |
| DOC | Reference-supported mechanism | Explanation of DMA, UEFI, ACPI or other concept |
| VENDOR | Actual published product specification | Only if separately traceable; none required for Case M |
| OBS | Genuine authorized learner observation | Earlier optional evidence only; not required in this assessment |
| UNKNOWN | Missing, unavailable, unsupported or unverified | Unreported link routing, TPM, timing or thermal cause |

B = byte; b = bit; GB/s and MB/s are decimal; MiB and KiB are binary. An arrow describes a named flow, not necessarily a physical wire. A link ceiling is not application throughput; a security authorization is not a verdict about all software. A failed stage is not proof of its root cause. State all assumptions, preserve known and unknown fields, and distinguish the supplied synthetic input from derived values and general mechanisms. Use reference IDs R01–R21 in the module README/register and notes where applicable, recording the actual document version/section consulted. Do not claim to have read a source or obtained evidence if you have not.

### 2.3 Scoring rules

Knowledge: count an item as independently correct only if every essential part is answered correctly with the required reasoning, units, diagram or limitations; do not round up a partly correct answer. Preserve the first-pass count out of 20 separately from remediation. Equivalent technically correct explanations and diagrams are acceptable. A pending item is not a score of zero or two until assessed. The mastery tracker uses 0 (unable/incorrect), 1 (guided/incomplete), 2 (independently correct and explained). The practical is a conjunctive gate, not an average. Safety and evidence integrity are separate vetoes.

The first-pass knowledge cutoff is a proposed instructional threshold, not an externally validated exam. If fewer than 18 are independently correct, this attempt does not satisfy the gate. Remediate and complete a genuinely fresh comparable 20-item assessment, retaining both attempts. Do not overwrite or relabel a corrected answer as first-pass success. If 18 or more are correct, remediate any failed critical item using a fresh question; K01 and K13 must also ultimately be independently demonstrated through a practical or retake. No incomplete gate may be offset by points elsewhere.

### 2.4 Shared controller specification (allowed assessment reference)

The following contract is supplied input, not the answer to the assessment. Use symbolic event labels, never executable device operations.

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

**Source bytes (SYN, hexadecimal, read-only):** `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`.

For these paper traces only, DMA mapping is identity and the buffer coherent; completion copies the selected prefix atomically in the model. This is not a guarantee of real DMA atomicity, visibility or address equality. The driver must validate completion and perform required synchronization/ownership handling before application consumption. Interrupt mode is a fixture-level configuration. A status check has no side effects in this model only. No extra IRQ registers or real physical addresses are implied.

## 3. Summative knowledge assessment — initial attempt

Record date, attempt ID, reviewer/self-assessment, whether the key was hidden and any interruptions in section 5. Answer all twenty questions; show intermediate arithmetic, diagrams, units and known/unknown boundaries. For K06 the expected figures are the roadmap's specified Gen6/Gen7 aggregate advertised values, not a request to investigate later generations or a product's current support.

| ID | Question |
|---|---|
| K01 | Draw and contrast a PC topology with a SoC; where might shared bandwidth arise? |
| K02 | Explain address, data, control and difference from a serial packet link. |
| K03 | A 16-bit byte-addressed toy model, 64-bit data beat at 80 million beats/s. Address space and ideal beat throughput? |
| K04 | PCIe Gen2 x4 and Gen5 x4 one-way line ceilings. Show steps. |
| K05 | Gen5 x16 endpoint negotiates Gen3 x4. Compare maximum and actual ceiling, and give two reasons for mismatch. |
| K06 | Why must Gen6/7 not use 128b/130b formula? Explain direction of quoted x16 rate. |
| K07 | USB-C host 20 Gbit/s, actual 5 Gbit/s; rate in MB/s before overhead; separate 9 V × 2 A contract. What is unknown? |
| K08 | Explain controller and MMIO; why are ordinary RAM semantics not universally valid? |
| K09 | EduIO DEST=0x7FFC LEN=4 vs LEN=8; compute end and validity. |
| K10 | Poll 0,3,6 ms; completion 4 ms; 25 µs/check. Find delay and cost. IRQ handled at 4.15 ms; 50 µs. Compare. |
| K11 | Draw DMA data/control/event path and explain four CPU responsibilities. |
| K12 | 128 MiB via 8 GB/s ceiling; ideal lower-bound time; why not a real transfer prediction? |
| K13 | Explain discovery vs binding and firmware vs driver; what can a bound driver not establish? |
| K14 | Contrast example legacy BIOS and UEFI boot manager; explain POST context and boot order. |
| K15 | Draw successful UEFI Linux path and one failed loader path; no kernel in failed path. |
| K16 | Suppose two serial startup steps 2 and 1 s precede parallel tasks 4 and 6 s. Ideal time? Why not actual boot measurement? |
| K17 | Explain enforcement, PCR measurement and attestation, TPM key protection, encryption. |
| K18 | A Secure Boot status is enabled, TPM not reported, encryption unknown. What can and cannot be concluded? |
| K19 | 360 W output, efficiency 90%, 2.5 h, supply rated 600 W. Calculate input, loss, energy and output fraction. |
| K20 | Explain ACPI C/D/P/S families, thermal throttling vs idle, and safe response to a concerning heat observation. |

### 3.1 Initial knowledge response record (blank)

Use this index to locate your separate responses in the existing notes. Do not put results in the correct/incorrect column until the attempt is finished and reviewed. Record the initial count before any correction.

| ID | Response / diagram reference | First-pass correct? | Gap / new evidence reference |
|---|---|---|---|

| K01 | | | |
| K02 | | | |
| K03 | | | |
| K04 | | | |
| K05 | | | |
| K06 | | | |
| K07 | | | |
| K08 | | | |
| K09 | | | |
| K10 | | | |
| K11 | | | |
| K12 | | | |
| K13 | | | |
| K14 | | | |
| K15 | | | |
| K16 | | | |
| K17 | | | |
| K18 | | | |
| K19 | | | |
| K20 | | | |

## 4. Fresh practical assessment — Case M

### 4.1 Assigned fixture (SYN)

This is the original reserved case, not the Case P project or a copy of the guided lab. Treat every supplied fact as a synthetic model input. Do not add platform links, driver health, exact ACK times or security states that are not specified. If an exact relationship is not given, show the functional block and label the connection or routing UNKNOWN. Case M does not establish that all components are integrated into a single SoC.

Synthetic UEFI laptop with integrated GPU and RAM path; one discrete PCIe endpoint maximum Gen 4 x8, actual Gen 3 x4. USB-C host/cable/device rates 10/5/10 Gbit/s, actual 5 Gbit/s, power contract 5 V ×3 A. Driver visible but initialization failed (explicit report). Firmware boot application authorized; loader says kernel file unavailable; no kernel started. TPM unknown, Secure Boot enforcing; no measured boot verdict. 120 W modeled DC output at 80% efficiency for 3 h, 200 W rated output. No thermal evidence. EduIO-v1 DEST=0x0404, LEN=4, completes at 2.2 ms; polling times 0,1,2,3 ms, 10 µs/check; IRQ handled at 2.3 ms costing 25 µs. ACK after confirmed completion. Invalid alternative DEST=0x0402, LEN=4. 16 MiB via 1 GB/s ideal path.

### 4.2 Required practical deliverables and prediction worksheets

Complete all tasks M1–M11 before opening the keys. The additional task identifiers organize the original requirements, including documentation and address/data/control evidence. Use plain text diagrams or hand-drawn diagrams; no extra software needed. Each named diagram must contain a legend, labeled direction of the relevant flow, supplied assumptions and known/unknown distinctions. Read/write arrows refer to the toy model only.

| Task | Required work | Output / initial response reference |
|---|---|---|
| M1 | Draw the laptop topology, integrated GPU and RAM path, discrete PCIe endpoint and USB path. Compare briefly with PC/SoC layouts; mark unspecified route/power details unknown. | |
| M2 | Draw an address/data/control read or write in the controller teaching model; identify address, operation, data and completion separately; contrast packetized links. | |
| M3 | Compute endpoint capability versus negotiated link ceiling, raw USB byte rate, contract maximum; identify two reasons throughput may be lower and actual power unknown. | |
| M4 | Draw register map and four address/permission pairs; validate both buffers, predict source prefix and state changes, explain control/data separation. | |
| M5 | Produce two event diagrams and full polling/IRQ trace tables with timestamps where given, state, pending event, readiness and payload; compute CPU work and detection delay. | |
| M6 | Calculate 16 MiB transfer lower bound; identify CPU mapping/setup, submission, completion and ownership responsibilities; describe address domains and synchronization limits. | |
| M7 | Interpret visible device and explicit failed initialization; distinguish discovered, matched/bound, initialized and usable. | |
| M8 | Draw authorized firmware path to reported loader failure, stop before kernel; contrast a kernel/root failure. | |
| M9 | Draw enforcement, measurement/attestation and encryption paths separately; classify supplied evidence and unknowns. | |
| M10 | Compute supply input, loss, input energy and rated load; sketch cooling and power-state axes; identify what thermal evidence is absent. | |
| M11 | Supply short safety explanation (five prohibited operations and safe alternatives), evidence table, second independent check, original responses and discrepancies. | |

#### M1–M3: topology and link budget

Draw the topology from the input, not from a memorized Case G/I/P diagram. Include a separate power-conversion arrow; do not infer that the USB host uses the same uplink as the discrete PCIe endpoint. A maximum supported endpoint generation/width does not establish host capability or negotiated performance. Label the SoC comparison as generic, not an observation of the assigned laptop.

| Quantity | Given values | Formula with units | Initial result | Independent check |
|---|---|---|---|---|
| Endpoint advertised maximum ceiling | | | | |
| Actual negotiated one-way PCIe ceiling | | | | |
| USB raw byte-rate ceiling | | | | |
| USB power contract maximum | | | | |
| Achieved throughput / actual draw | | | | |

#### M4: controller memory and buffer validation

Draw the 16-bit address space as RAM, controller resource and unassigned region, with four aligned word registers. Label every register address and permission; distinguish register width from transfer length and source bytes from register data. For a proposed destination D and length L, first verify allowed lengths, four-byte alignment and that every byte is within modeled RAM. Use an inclusive endpoint, no address wrap. A misaligned buffer is invalid even if all of its bytes lie within RAM. Do not START the invalid case (only predict on paper).

| Register | Offset | First address | Last address | Width | Access / meaning |
|---|---|---|---|---|---|
| STATUS | | | | | |
| DEST | | | | | |
| LEN | | | | | |
| CMD | | | | | |

| Candidate | Base alignment check | Length check | Inclusive end | Range check | Valid? |
|---|---|---|---|---|---|
| Case M supplied destination | | | | | |
| Case M invalid alternative | | | | | |

#### M5: two notification traces

Reset independently for each mode; write the configured parameters, initial state and read-only source. Use the same time origin (START at t=0) and the stipulated completion time; polling begins at zero. Status is numeric 0, 2, 1, 0 over idle, busy, done, acknowledged transitions. The supplied model tells you when notification is handled, not the exact ACK timestamp. The successful polling time is the beginning of the check that observes DONE. Do not add handler cost to detection delay. Include actual status observations at each stipulated poll, a distinct device completion event, and ACK after validated completion. A polling run never raises a pending IRQ. In the IRQ run, pending remains set from completion until ACK under this model.

Fill the following table twice: once for polling, once for interrupts (insert extra rows for each poll). You must independently produce the complete event sequence and times or UNKNOWN. A table with only the four distinct status values is insufficient to establish polling timing and buffer readiness.

| Event | Time or order | STATUS | Pending IRQ | Buffer bytes | Validated ready? | Explanation |
|---|---|---|---|---|---|---|
| Reset | | | | | | |
| Prepare DEST/LEN | | | | | | |
| START | | | | | | |
| Active work/check | | | | | | |
| Device completion | | | | | | |
| Successful observation | | | | | | |
| Validation / synchronization | | | | | | |
| ACK | | | | | | |

| Metric | Polling calculation | IRQ calculation | Comparison and assumptions |
|---|---|---|---|
| Detection timestamp | | | |
| Delay since completion | | | |
| Number of checks | | | |
| CPU notification work | | | |
| ACK timestamp | | | |

Also compare the source before and after, the destination prefix before and after completion, and memory immediately outside the intended destination. The source remains unchanged, ACK does not copy again, and no outside-buffer byte is modified by the model. Do not confuse data already written with application ownership. For the two modes, the final payload must be identical; only notification differs. This is a model check, not observed memory.

#### M6–M7: data movement and lifecycle

Show at least four CPU/driver responsibilities: preparing a suitable buffer/mapping, submitting operation metadata/control, handling completion, and validating/synchronizing/unmapping and transferring ownership as required. Explain why a user virtual pointer is not automatically the device address and why a configured IOMMU can restrict access. Compute the 16 MiB bound using a byte count and an applicable decimal B/s rate. Distinguish it from Case M's stipulated tiny transfer completion time. Draw discovery→match/bind→initialize→usable, with a failure branch at initialization based on the explicit report. Explain what further authorized information would be required to establish a cause; do not perform corrective actions.

#### M8–M9: boot and security

Draw the firmware-to-bootloader path with successful authorization but failed kernel loading. A missing kernel is not a root-filesystem failure, nor proof of failed storage hardware. Stop at the last supported stage; depict possible escalation as a separate conceptual branch only. Compare with an explicitly reported kernel-entry/root-unavailable case. For trust, separate the firmware image authorization path, measurement/event-log and TPM evidence path, and key protection/encryption path. No PCR calculation or security change is required.

| Field | Supplied evidence | Supported statement | Unsupported inference / unknown |
|---|---|---|---|
| Secure Boot | | | |
| Firmware image | | | |
| Kernel launch | | | |
| TPM | | | |
| Measurement/verdict | | | |
| Encryption | | | |
| Overall integrity | | | |

#### M10: power and thermal reasoning

Show the power input/output relationship, conversion loss and energy units. Record the rated output fraction separately from efficiency. Calculate energy from constant modeled input power and hours. State that this does not represent an actual measurement or PSU sizing recommendation. Sketch heat generation → package/interface → heatsink → air/liquid → environment and thermal sensor feedback. Identify C/D/P/S state families and why they are distinct; do not invent the laptop's supported states or current state. No thermal cause is established without evidence.

| Quantity | Given | Formula | Initial result | Second check |
|---|---|---|---|---|
| Input power | | | | |
| Loss power | | | | |
| Input energy (Wh, kWh) | | | | |
| Rated output fraction | | | | |
| Thermal conclusion | | | | |

#### M11: independent verification

Use a second reasoning path rather than merely re-entering the same calculation: e.g., validate the hex interval by decimal containment and enumerating the four byte addresses; calculate energy via input power and independently via output energy divided by efficiency; compare bandwidth using exact encoding fractions and a byte-count sanity check; verify that both event traces reach the same final payload and status. Record at least one explicit second check for each numerical group (links, addresses, event timing, transfer bound, power), and cross-read all diagrams against the supplied fixture. Record genuine uncertainty and the date of review. An equivalent correct method is acceptable.

## 5. Initial submission and evidence records — complete before key

| Field | Entry |
|---|---|
| Attempt ID and actual date | |
| Assessment mode (paper SYN/CALC) | |
| Reviewer or self-assessment | |
| Prerequisite evidence reference | |
| Knowledge key hidden until initial attempt saved? | |
| Case M key hidden until initial attempt saved? | |
| Knowledge response location and completion time | |
| Practical diagram/worksheet locations and completion time | |
| Safety declaration | |
| Evidence-integrity declaration | |

For each task, record input source, version/section if consulted, assumption, calculation and limitation. Use the original evidence template from the laboratory guide (below); duplicate rows in existing notes for individual tasks. In the observation field write the paper trace or derived result, not a fictitious hardware measurement. Do not disclose identifiers or security secrets.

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

**Stop here until the initial attempts are retained.** The next section contains the original answer key and worked verification. If a key was exposed early, mark the affected attempt guided and arrange a new independent variation; never mislabel it as first-pass mastery.

---

## 6. Reviewer/self-check key — open only after submission

### 6.1 Original summative knowledge key

| ID | Expected answer |
|---|---|
| K01 | CPU→memory controller/RAM, direct root-port device and chipset shared path; SoC integrates blocks, still has memory/I/O/power; no universal wiring. |
| K02 | Address selects target, data carries value, control describes operation/validity/completion; modern link encodes fields, not dedicated groups. |
| K03 | 2^16=65,536 B=64 KiB; 8×80e6=640 MB/s before waits. |
| K04 | 5×8/10×4/8=2 GB/s; 32×128/130×4/8≈15.754 GB/s. |
| K05 | Max Gen5 x16≈63.015 GB/s, actual Gen3 x4≈3.938 GB/s; wiring/host capability/training/configuration may limit, evidence needed. |
| K06 | PAM4 and FLIT/FEC mechanisms; PCI-SIG Gen6 x16 256 GB/s and Gen7 512 GB/s aggregate bidirectional advertised, not one-way app throughput. |
| K07 | 5/8=0.625 GB/s=625 MB/s raw; 18 W max contract; achieved data, actual current/power unknown. |
| K08 | Controller translates device commands; mapped address selects register/resources; side effects, width, order/cache attributes device-specific. No real access. |
| K09 | 0x7FFF valid; 0x8003 invalid; both base aligned. |
| K10 | 2 ms, 3×25=75 µs; 0.15 ms, 50 µs; compare only modeled costs, no universal conclusion. |
| K11 | Buffer/mapping, submission, completion handling, synchronization/validation/unmapping; payload device→RAM, event controller→CPU. |
| K12 | 128×2^20 /8e9=0.016777216 s≈16.777 ms; overhead/setup/actual path and contention ignored. |
| K13 | Enumeration records device, matching/initializing driver distinct; firmware device/platform code, driver OS-side. Bound not proof of health, successful I/O or physical route. |
| K14 | BIOS traditional disk bootstrap example, UEFI firmware boot manager selects EFI image by policy; POST/checks platform-specific; boot order not service order. |
| K15 | Correct §4.10 stages, failed loader branch stops before kernel; no repair required. |
| K16 | 2+1+max(4,6)=9 s ideal; real overlap/dependencies and measurement boundaries vary. |
| K17 | Secure Boot authorizes; measured boot extends digests into PCRs with log; verifier assesses attested evidence vs policy; TPM protects cryptographic operations/keys; encryption protects confidentiality. |
| K18 | Reported Secure Boot state only, not full boot-chain proof; no TPM presence/absence, encryption, current integrity or malware verdict. |
| K19 | 400 W input, 40 W loss, 1 kWh, 60% rated output. |
| K20 | CPU active/idle, device power, active performance, system state; heat-driven limit distinct from idle/other limits; stop stress/inspection, save if safe, escalate to authorized support, never change cooling/firmware. |

### 6.2 Worked reasoning and essential marking points

Use these explanations after the original attempt. All essential concepts in a question must be demonstrated to count as independently correct. The concise original key above is retained; this expansion supplies checkable intermediate steps and clarifies scope, rather than adding new mandatory questions. R identifiers point to the module reference register.

**K01 (R01, R02).** A PC example has CPU-integrated memory controller to RAM, direct root ports to selected endpoints, and a separate chipset path serving some devices. Shared traffic in the same direction may exceed an uplink's capacity. A SoC integrates functional blocks; external memory, storage, peripherals and power may still be required. Neither diagram is universal. A correct explanation does not assign rates or routes absent from the fixture.

```text
PC example: CPU / memory controller <-> RAM
            CPU root port <-> endpoint
            CPU <-> shared chipset uplink <-> chipset <-> I/O
SoC example: [CPU + graphics + memory controller + I/O controllers]
                       <-> external RAM / selected peripherals
Power: separate conversion/regulation -> functional blocks
```

**K02 (R03, R06).** Address is selection, data is value, and control describes read/write, validity and completion. In a toy read, the CPU sends address and request; the target responds with data and completion. A serial PCIe link uses packet/protocol encoding over lanes; do not map these logical roles to three dedicated physical bundles. Distinguish address width from data width and completion from write submission.

**K03.** 16 address bits permit 2^16 distinct byte addresses = 65,536 B = 64 KiB. Each 64-bit beat carries 8 B. At 80,000,000 beats/s with one full beat each, 8 × 80,000,000 = 640,000,000 B/s = 640 MB/s. No waits, protocol or contention is accounted for. If the question were word-addressed, capacity would require a different assumption.

**K04–K06 (R03, R04).** For the conventional Gen1–5 non-FLIT teaching model, the one-direction encoding-adjusted ceiling is transfer rate (GT/s) × encoding factor × lane count / 8, in decimal GB/s. Gen2 uses 8/10; Gen3–5 use 128/130. Gen2 x4 = 5 × (8/10) × 4 / 8 = 2 GB/s. Gen5 x4 = 32 × (128/130) × 4 / 8 = 1024/65 ≈ 15.753846 GB/s. Gen5 x16 = 4096/65 ≈ 63.015385 GB/s; Gen3 x4 = 256/65 ≈ 3.938462 GB/s. Under these encoding assumptions the maximum-capability ceiling is 16 times the negotiated ceiling; negotiated ceiling is 6.25% of the maximum-capability ceiling. This ratio does not mean 16 times measured application performance. Possible causes include electrical lane count, host generation capability, policy or training; none is proven. Gen6/7 employ PAM4 signaling and FLIT/FEC mechanisms; do not apply the older encoding fraction or double-count PAM4 bits. The roadmap's quoted x16 256/512 GB/s values are aggregate bidirectional advertised rates, not one-way payload bandwidth. No later generation or real endpoint capability is inferred.

**K07 (R05).** Actual assigned 5 Gbit/s divided by eight = 0.625 GB/s = 625 MB/s raw bound, not the 20 Gbit/s capability or achieved throughput. 9 V × 2 A = 18 W contract maximum in the model; actual draw and current are unknown. Connector shape, data protocol, actual link rate and power contract are separate facts. No current hardware capability can be inferred from this synthetic case.

**K08–K09 (R06, R07).** Controller implements device operations; MMIO maps resources to an address space. A CPU access may select a device register with side effects, permitted widths, ordering/cache attributes distinct from normal RAM. Under EduIO, 0x7FFC mod 4 = 0. For 4 B, inclusive end = 0x7FFC + 3 = 0x7FFF, inside RAM. For 8 B, end = 0x7FFC + 7 = 0x8003, crossing the RAM boundary. Validity requires all conditions, not merely aligned base. No invalid operation is issued.

**K10 (R08).** At 0 and 3 ms STATUS is BUSY; completion becomes visible at 4 ms; first DONE observed at 6 ms. Delay = 6 − 4 = 2 ms. Three checks cost 75 µs of CPU work. IRQ handling begins at 4.15 ms, delay 0.15 ms = 150 µs, work 50 µs. Difference in detection delay = 1.85 ms and notification work = 25 µs for the given event. Neither comparison includes common setup or payload processing. Polling can be periodic, not necessarily busy-waiting. There is no universal performance conclusion.

**K11–K12 (R06, R07).** The driver prepares/maps authorized buffer, submits request, verifies completion and handles required synchronization/unmapping/ownership. CPU virtual, physical and device-visible addresses need not be identical. Draw control separate from payload and notification; actual topology/cache synchronization depends on platform. 128 MiB = 134,217,728 B; dividing by 8,000,000,000 B/s gives 0.016777216 s = 16.777216 ms. This is an ideal lower bound at the ceiling; setup, queueing, contention, cache/memory limits and overhead may increase elapsed time. Do not confuse transfer bytes with link bits.

```text
Control: CPU/driver -> prepare/map and submit -> controller
Payload: device source -> DMA engine -> interconnect -> RAM
Event:   controller -> completion status or IRQ -> CPU/driver
Driver:  verify, synchronize/transfer ownership, ACK -> app ready
```

**K13 (R07, R09).** Discovery/enumeration identifies a function; matching selects compatible software; binding associates driver/device; successful initialization prepares a usable interface. A driver association is not a health test, link-rate measurement or successful I/O result. Device firmware runs in or near hardware; OS driver manages the interface. A missing driver field is UNKNOWN, not explicitly unbound. Do not reinstall or probe real devices.

**K14–K16 (R10–R12, R18).** POST denotes platform-specific checks and initialization; it is not a fixed universal test suite. Traditional legacy BIOS disk boot may load MBR bootstrap code; UEFI boot manager selects an EFI application according to policy, not necessarily a disk alone. Boot order is not service order. A conventional UEFI Linux path is firmware → boot manager → loader → kernel (appropriate boot-services handoff) → optional initramfs → real root → init/systemd services. A loader reporting missing kernel before kernel entry terminates that attempted path at the loader. The kernel and service states are not reached. UEFI runtime services may remain available after boot services end; exact handoff varies. For serial steps 2 and 1 s, prefix = 3 s. Two independent tasks of 4 and 6 s running together need max(4,6) = 6 s, so ideal ready time = 9 s, assuming both required and no resource contention or gaps. If serial, total = 13 s. These are synthetic boundaries, not boot measurements.

**K17–K18 (R13, R14).** Secure Boot enforces image authorization under policy; a measurement may be extended into PCR state and separately logged. Attestation evaluates protected evidence and freshness against policy/baseline; a log alone is not a verified verdict. TPM provides protected cryptographic operations and key protection; encryption is confidentiality under a threat model. Reported Secure Boot enabled supports that status only, not all later software or absolute protection. Unreported TPM, encryption and integrity status remain UNKNOWN; don't infer absence or presence. No security state change, key export or TPM command.

**K19 (R21).** Efficiency η = 0.90; input = 360/0.90 = 400 W; loss = 400 − 360 = 40 W; energy = 400 W × 2.5 h = 1000 Wh = 1 kWh. Rated output fraction = 360/600 = 0.60 = 60%. Check energy balance: output 900 Wh plus loss 100 Wh = 1000 Wh. Rated capacity is not measured draw. The DC-output relationship and real input-power model are distinct from multiplying arbitrary AC voltage/current values.

**K20 (R19–R21).** CPU C-state refers to active/idle context, D-state to individual device power, P-state to active performance, S-state to system working/sleeping/off categories. Support differs by platform; these are separate axes. Frequency decrease can be idle, power/current policy, thermal limit or workload changes. Explicit evidence is needed to support a thermal cause. Stop any observation that raises concern, save work if safe, escalate to owner/IT/qualified support, do not adjust cooling, power or firmware. No temperature threshold is universal.

### 6.3 Knowledge scoring and mandatory follow-up

Suggested mastery threshold: at least 18/20 questions independently correct on first pass, with mandatory critical questions K02–K12 and K14–K20 correct after remediation using new questions; ultimately each competency score 2. Do not use 90% alone to pass a security/operation misconception. This is a proposed design-level cutoff, not empirically calibrated. If numerical rounding differs, require correct units and formulas. Fresh questions for remediation should change operands/topology/status, not repeat the same answer. K01/K13 still required via independent practical or retake.

Record 18 critical questions (K02–K12 inclusive, eleven; K14–K20 inclusive, seven). A pass on those after remediation is not a substitute for the original first-pass threshold. Use K01 and K13 evidence in practical M1/M7 or fresh retake as allowed. The count of correctly answered initial K items is independent of the twelve mastery scores. Preserve original responses and note any assistance.

### 6.4 Original Case M key — do not read before independent practical attempt

**Key:** Gen3 x4≈3.938 GB/s, USB raw 625 MB/s and max 15 W; driver initialization failure not proof of broken hardware. Valid destination 0x0404–0x0407, `10 20 30 40`; invalid alternative misaligned. STATUS 0→2→1→0, polling 4 checks, cost 40 µs, delay 0.8 ms; IRQ delay 0.1 ms, cost 25 µs. 16 MiB=16,777,216 B /1e9=16.777216 ms. Loader boundary, kernel not reached; no security conclusion beyond given enforcement, TPM/encryption/measurement verdict unknown. Input 150 W, loss 30 W, energy 450 Wh=0.45 kWh, output load 60%. No thermal diagnosis. Use this case only for final independent assessment.

### 6.5 Detailed Case M verification key

All values below are SYN or CALC. Equivalent diagrams are acceptable if the assigned facts, unknowns, directions and mechanisms are correct. No physical board design, actual timing or live observation is implied.

#### M1–M3 reference reasoning

```text
Fictional UEFI laptop (functional, not physical wiring)
  integrated graphics (GPU) / CPU-platform context
      -> RAM path (as stipulated; implementation unspecified)
  platform <-> discrete PCIe endpoint (negotiated Gen3 x4)
  USB-C host <-> cable <-> peripheral (5 Gbit/s assigned)
  host attachment / shared interconnect routing: UNKNOWN
  platform power conversion -> functional blocks (schematic only)
  EduIO-v1: independent fictional controller exercise; attachment unspecified
```

The endpoint capability is Gen4 x8, theoretical one-way ceiling 16 × 128/130 × 8/8 = 1024/65 ≈ 15.753846 GB/s. Actual negotiated Gen3 x4 gives 8 × 128/130 × 4/8 = 256/65 ≈ 3.938462 GB/s. The negotiated ceiling is one quarter of the endpoint maximum-capability ceiling; not a throughput measurement. Host/cable/device USB rates 10/5/10 Gbit/s; the assigned actual 5 Gbit/s equals the lowest stated component capability, but the assigned negotiation, not inference alone, establishes the case. 5/8 = 0.625 GB/s = 625 MB/s raw. 5 V × 3 A = 15 W contract maximum; actual draw UNKNOWN. Overhead, device/controller capability, memory and contention can limit throughput; do not assign a particular bottleneck or shared uplink not given.

#### M4 reference map and data trace

| Register | Offset | Address range (inclusive) | Width | Access |
|---|---|---|---|---|
| STATUS | +0x0 | 0x8000–0x8003 | 32 bits | RO |
| DEST | +0x4 | 0x8004–0x8007 | 32 bits | RW |
| LEN | +0x8 | 0x8008–0x800B | 32 bits | RW |
| CMD | +0xC | 0x800C–0x800F | 32 bits | WO |

```text
0x0000–0x7FFF : RAM (32 KiB)
  0x0404–0x0407 : valid 4-byte destination
0x8000–0x800F : four full-word controller registers (16 B)
0x8010–0xFFFF : unassigned in this model
Read request: CPU -> STATUS address + read control -> controller
Read response: controller -> full-word status data + completion -> CPU
```

0x0404 = 1028 decimal; 1028 divisible by 4; end = 1028+3 = 1031 = 0x0407. All four addresses 0x0404, 0x0405, 0x0406, 0x0407 fall inside RAM. 0x0402 = 1026, remainder 2 upon division by 4; length 4 allowed, end = 0x0405, contained but invalid due to base alignment. No invalid START. Check source bytes are first four (`10 20 30 40`), not a hexadecimal interpretation of DEST or LEN. The source remains unchanged and no byte outside the interval changes.

| Destination byte | Initial | After completion | After ACK |
|---|---|---|---|
| 0x0404 | 00 | 10 | 10 |
| 0x0405 | 00 | 20 | 20 |
| 0x0406 | 00 | 30 | 30 |
| 0x0407 | 00 | 40 | 40 |

#### M5: polling trace

| Event | Timestamp/order | STATUS | IRQ pending | Buffer | Ready for application? |
|---|---|---|---|---|---|
| Reset | Before START | 0 | No | 00 00 00 00 | No |
| Configure valid DEST/LEN | Before START | 0 | No | Unchanged | No |
| START | 0 ms | 2 | No | Unchanged | No |
| Poll | 0 ms after START | 2 | No | Unchanged | No |
| Poll | 1 ms | 2 | No | Unchanged | No |
| Poll | 2 ms | 2 | No | Unchanged | No |
| Complete | 2.2 ms | 1 | No | 10 20 30 40 | Not yet validated |
| Poll sees DONE | 3 ms | 1 | No | Same | Await validation |
| Validate / synchronize | After confirmation | 1 | No | Same | Ready under model |
| ACK | After validation, exact time UNKNOWN | 0 | No | Same | Yes |

#### M5: IRQ trace

| Event | Timestamp/order | STATUS | IRQ pending | Buffer | Ready for application? |
|---|---|---|---|---|---|
| Reset | Before START | 0 | No | 00 00 00 00 | No |
| Configure valid DEST/LEN | Before START | 0 | No | Unchanged | No |
| START | 0 ms | 2 | No | Unchanged | No |
| Other CPU work / wait | Before 2.2 ms | 2 | No | Unchanged | No |
| Complete | 2.2 ms | 1 | Yes | 10 20 30 40 | Not yet validated |
| Handler checks DONE | 2.3 ms | 1 | Yes | Same | Await validation |
| Validate / synchronize | After confirmation | 1 | Yes | Same | Ready under model |
| ACK | After validation, exact time UNKNOWN | 0 | No | Same | Yes |

The separate validation rows express logical order, not a claim about extra handler duration. Under the fixture, poll detection = 3 − 2.2 = 0.8 ms (800 µs); four checks at 10 µs/check = 40 µs CPU work. IRQ detection = 2.3 − 2.2 = 0.1 ms (100 µs); work 25 µs. Difference = 700 µs detection latency and 15 µs CPU work; work reduction = 15/40 = 37.5% for the assigned event only. Neither exact ACK timestamp is supplied. Source unchanged, buffer intact, no second transfer. The model's notification handling cost is not a universal latency guarantee.

#### M6–M7: DMA and discovery

```text
CPU/driver -- validate buffer/map, DEST/LEN/START --> controller
Device source -- DMA engine/interconnect --> authorized RAM
Controller -- status response OR IRQ event --> CPU/driver
Driver -- check completion, synchronization and ACK --> controller
Driver/app -- read validated buffer --> result
```

16 MiB = 16 × 1,048,576 B = 16,777,216 B. At 1,000,000,000 B/s, time is 0.016777216 s = 16.777216 ms. Independent unit route: 16,777.216 kB / 1,000,000 kB/s = 0.016777216 s. This is the ideal data component of a separate 16 MiB transfer, not the modeled 4-byte operation duration. CPU responsibilities, DMA address mapping, IOMMU and synchronization distinctions are as described in K11. The discrete endpoint and fictional controller are not asserted to be the same device. Reported device visibility and failed initialization establish a failed initialization boundary, not hardware failure, a particular driver version or a diagnosis. Binding status beyond what the report actually says remains UNKNOWN.

#### M8–M9: firmware and trust

```text
reset -> firmware checks sufficient for boot selection
      -> EFI application authorized -> loader running
      -> kernel file unavailable [STOP THIS ATTEMPT]
         kernel entry NOT REACHED; root/services NOT REACHED
         separate conceptual branch: report and escalate to owner/IT
```

The fixture says no kernel started; do not draw an initramfs or root failure as observed. In a different report where kernel entered and root unavailable, the failure boundary would be kernel/early user space. There is no evidence of failed hardware or a required recovery procedure. An authorization decision does not ensure the loader finds its dependencies.

| Evidence field | Case M supported conclusion | Not established |
|---|---|---|
| Secure Boot | Enforcing (SYN) | Complete boot-chain health or malware verdict |
| EFI application | Authorized in fixture | Kernel verification/launch success |
| Kernel | Not started | Root or service readiness |
| TPM | UNKNOWN | Presence, absence or key protection |
| Measured boot | No verdict supplied | Whether measurement was recorded, accepted integrity |
| Encryption | UNKNOWN | Enabled, disabled or protected data |
| Thermal | No evidence | Temperature, throttling, cause or actual power |

```text
Enforcement: firmware policy -> authorization -> loader -> kernel unavailable
Measurement: measuring component -> digest -> PCR + separate event record
             protected evidence + log + baseline -> verifier (UNKNOWN here)
Confidentiality: protected key handling -> encryption -> stored data (UNKNOWN)
```

#### M10: power and thermal calculation

| Quantity | Working | Result |
|---|---|---|
| Input power | 120 W / 0.80 | 150 W |
| Conversion loss | 150 W − 120 W | 30 W |
| Input energy | 150 W × 3 h | 450 Wh = 0.45 kWh |
| Output energy | 120 W × 3 h | 360 Wh |
| Loss energy | 30 W × 3 h | 90 Wh |
| Rated output fraction | 120 W / 200 W | 0.60 = 60% |

Second check: 360 Wh / 0.80 = 450 Wh = 360 + 90 Wh. Rated output is a capacity, not the input consumption. No actual temperature, frequency, thermal flag, ambient condition or throttling cause supplied. Sketch chip/package/interface → heatsink → cooling medium → environment; sensors feed control policy which may adjust power/performance. C = CPU active/idle, D = device power, P = active performance, S = system working/sleeping/off states; support not established for the fictional laptop. Do not run a workload or inspect electrical equipment.

#### M11: evidence and verification gate

Accept only traceable inputs, correct formulas and units, exact register and byte traces, explicit limitations, preserved unknowns, correct failure boundaries and a genuinely independent second check. The learner must identify at least five prohibited operations and permitted paper alternatives (e.g., real MMIO→draw symbolic registers; changing boot order→draw policy branches; clearing TPM→classify evidence; stress test→interpret supplied thermal fixture; opening PSU→calculate from assigned power values). Equivalent alternatives are acceptable. A completed worksheet copied from this key is score 1 at most until independently re-demonstrated.

## 7. Remediation and fresh assessment protocol

### 7.1 Original practical retake guidance

Use Case M without reading key. Draw system topology, specify which link ceiling applies; calculate USB raw and power contract; trace 4-byte DMA with STATUS/pending, valid and misaligned buffers and poll/IRQ cost; draw firmware-to-loader failure and distinct trust paths; calculate supply input/energy and 16 MiB lower-bound transfer time; identify missing thermal evidence. Include a short explanation of prohibited operations, an evidence table and a second independent check. Mark all data SYN/CALC and actual observations not required. Check Case M key only after submitting own initial result. For failed items, use fresh values (e.g. change destination to 0x0500 length 8, link to Gen2 x4, output to 160 W at 80% and 2 h, and boot case to kernel entry with root failure); recompute and trace independently. No real hardware programming.

### 7.2 Knowledge remediation menu (fresh prompts; answer guidance below)

Select the failed K question(s), change the scenario/operands and close all keys before attempting. A new answer must test the same competency at comparable difficulty. The following twenty prompts form a supplementary comparable assessment if a full fresh attempt is needed; use the same scoring protocol. If you have already read any corresponding key, have a reviewer or yourself prepare another equivalent unseen version with changed inputs. Do not count repeated known answers as fresh. These prompts are supplemental, not replacements for the original K questions.

| Retake | Independent question |
|---|---|
| RK01 | Draw a PC with a CPU-direct SSD and chipset-attached NIC, then an SoC with external RAM. Two chipset devices demand 2 and 4 GB/s on a 5 GB/s one-direction uplink. Explain known limit and unknown allocation. |
| RK02 | Draw a toy write of 0x3C to 0x44, then read-back. Label request/data/control and explain why a PCIe packet link is not three literal parallel buses. |
| RK03 | A 14-bit byte-addressed model has a 32-bit data beat at 60 million beats/s. Calculate capacity in B/KiB and ideal throughput. |
| RK04 | Calculate one-way Gen1 x8 and Gen4 x8 encoding-adjusted ceilings. Show all factors and units. |
| RK05 | Endpoint max Gen4 x16 negotiates Gen2 x4. Calculate both ceilings and give two plausible reasons why they differ, without diagnosing. |
| RK06 | Explain why using 128/130 for Gen7 or multiplying the advertised x16 aggregate by two is wrong. Given Gen6 256 GB/s aggregate and symmetric ideal link, distinguish one direction from payload performance. |
| RK07 | Host 10 Gbit/s, cable 5 Gbit/s, device 10 Gbit/s, actual 5 Gbit/s, separate 12 V × 2 A contract. Calculate raw ceiling and maximum power; what remains unknown? |
| RK08 | Explain why a harmless EduIO STATUS read cannot be generalized to all MMIO or RAM. Identify controller vs driver and access-width rules. |
| RK09 | DEST=0x7FF8, LEN=8 vs LEN=16. Compute inclusive ends, alignment and validity. |
| RK10 | Completion 5.2 ms; polls 0,2,4,6 ms, 18 µs/check. IRQ handling starts 5.35 ms, 45 µs. Compare detection and CPU work. |
| RK11 | Draw device-to-RAM DMA with a driver submitting a descriptor; mark control/data/event/ownership and explain four CPU responsibilities and IOMMU limitations. |
| RK12 | 48 MiB over a 3 GB/s ceiling: calculate ideal minimum elapsed transfer component and state what could make actual time larger. |
| RK13 | Inventory shows a USB camera discovered with driver status not reported; another device reports bound but operation fails. Classify what is supported and compare firmware/driver. |
| RK14 | Compare a legacy MBR bootstrap and UEFI EFI-image path. In the model first image missing, alternate authorized but fallback disallowed; identify terminal stage and POST context. |
| RK15 | Draw a successful conventional UEFI Linux path without initramfs where supported and another path where a loader cannot read the kernel. Distinguish boot services, kernel and real-root services. |
| RK16 | Serial startup steps 1.2 and 0.8 s precede independent tasks 3 and 5 s. Both required; calculate ideal total and contrast measured boot duration. |
| RK17 | An image is authorized, a digest is recorded, and a TPM-backed key is available. Draw three paths and explain why each is different from an accepted attestation verdict. |
| RK18 | Report Secure Boot not exposed, TPM present, verifier verdict unavailable, encryption not reported. Identify what is known and four unsupported claims. |
| RK19 | Modeled DC output 240 W, efficiency 75%, 3 h, supply rated 480 W. Compute input, loss, energy, rated fraction and balance. |
| RK20 | CPU frequency falls while idle; thermal flag not reported. Explain C/D/P/S families and why thermal throttling cannot be diagnosed; state safe response if abnormal heat is noticed. |

### 7.3 Fresh practical retake (supplementary Case M-R)

This is the roadmap's changed-input idea made explicit as a new synthetic case, not a real machine and not a second copy of Case M. All unchanged fields retain their Case M values except as explicitly replaced below. The original Case M attempt remains in the assessment record. Work on a blank copy of the worksheets; do not use the M key to fill changed values. A complete practical pass requires all previously failed deliverables to be independently re-demonstrated. Recheck any affected gate after changes.

| Changed field | M-R input (SYN) |
|---|---|
| Endpoint actual negotiated link | Gen2 x4 (endpoint maximum remains Gen4 x8) |
| Valid DMA buffer | DEST=0x0500, LEN=8 |
| Invalid alternative | DEST=0x0502, LEN=8 (paper prediction only) |
| Device completion | 3.1 ms after START |
| Polling | 0, 1.5, 3.0, 4.5 ms; 14 µs/check |
| Interrupt | Handler begins at 3.25 ms; 32 µs CPU work |
| ACK | After confirmation in either mode; exact time UNKNOWN |
| Extra transfer bound | 24 MiB via 2 GB/s ceiling |
| Boot | EFI image authorized; loader starts kernel; required root unavailable, no service-ready evidence |
| Power | 160 W output, 80% efficiency, 2 h, 200 W rated output |

Tasks: draw the topology and link comparison, recalculate link, USB and supply quantities, verify both buffer candidates and every byte in the valid interval, construct both notification traces and calculate detection/work; calculate the separate transfer bound. Draw the changed root-failure path with kernel reached and services not established; preserve all unchanged trust, driver and thermal evidence. Re-demonstrate synchronization, address domains, safety, evidence and an independent second check. The new buffer does not permit any real access.

### 7.4 Retake verification key — open only after retake

| Retake | Expected independent reasoning / check |
|---|---|
| RK01 | CPU-direct SSD not on stipulated chipset path; demand 6>5 GB/s; aggregate at most 5, allocation unknown. SoC integrates blocks, external memory still possible. |
| RK02 | CPU selects address and write operation, supplies 0x3C; read request then target returns data/completion under stipulated toy model; packet encoding differs from literal bus bundles. |
| RK03 | 2^14=16,384 B=16 KiB; 32/8=4 B/beat; 4×60e6=240 MB/s. |
| RK04 | Gen1 x8: 2.5×0.8×8/8=2 GB/s; Gen4 x8: 16×128/130×8/8≈15.753846 GB/s. |
| RK05 | Gen4 x16≈31.507692 GB/s; Gen2 x4=2 GB/s; host capability/lane wiring/training etc., no cause proven. |
| RK06 | PAM4/FLIT/FEC instead of old encoding; 256 aggregate across directions corresponds to 128 GB/s each for symmetric nominal accounting, not payload; no extra doubling. |
| RK07 | 625 MB/s raw; 24 W maximum contract; achieved throughput, actual current and power unknown. |
| RK08 | EduIO only, RO aligned full 32-bit STATUS; real register side effects/order/width/cache attributes device-specific; OS driver vs hardware controller; no real reads. |
| RK09 | 0x7FFF valid; 0x8007 invalid crossing RAM boundary; aligned base, allowed lengths. |
| RK10 | Poll detection 6 ms, delay 0.8 ms, four checks×18=72 µs; IRQ delay 0.15 ms, cost 45 µs; only modeled comparison. |
| RK11 | Four responsibilities as K11; device payload not CPU copy loop; configured IOMMU translates/restricts, not automatic universal safety; ownership and visibility. |
| RK12 | 48×2^20=50,331,648 B; /3e9=0.016777216 s=16.777216 ms; setup/overhead/contended resources. |
| RK13 | First visible, driver unknown; second reported bound and failed operation, cause/health unknown; firmware device/platform code vs OS driver. |
| RK14 | A missing; no permitted fallback, stop at firmware boot-selection boundary; B not attempted; POST platform-specific; legacy bootstrap vs EFI application. |
| RK15 | Firmware→loader→kernel→root→init/services without external initramfs if supported; failed loader no kernel; boot services ended by appropriate loader/kernel component, runtime services may remain. |
| RK16 | 1.2+0.8+max(3,5)=7 s; assumes concurrency and no other delay; not measured. |
| RK17 | Authorization permits covered image; measurement records digest/PCR evidence; key protection supports cryptographic operations/encryption; verifier evaluates trusted fresh evidence vs policy; no accepted verdict follows. |
| RK18 | TPM present only; Secure Boot, integrity verdict and encryption UNKNOWN; total safety not established. |
| RK19 | 240/0.75=320 W; loss 80 W; 960 Wh=0.96 kWh; 50% rated output; output 720 Wh + loss 240 Wh = 960 Wh. |
| RK20 | C CPU activity/idle, D device, P active performance, S system; idle and other policies can lower frequency; no thermal evidence; stop concerning observation and seek authorized help. |

**M-R reference results.** Gen2 x4 = 2 GB/s (one-way encoding-adjusted); endpoint max still ≈15.753846 GB/s. USB remains 625 MB/s raw and 15 W contract maximum. Valid 0x0500–0x0507, final bytes `10 20 30 40 50 60 70 80`. Invalid 0x0502–0x0509: base misaligned, no START. Reset/configured status 0; START at zero → 2; polls 0,1.5,3 ms observe 2; completion at 3.1 ms → 1 and copies payload; polling sees 1 at 4.5 ms, IRQ handler at 3.25 ms; after validation ACK → 0. Pending only in IRQ route between completion and ACK; exact ACK timestamps UNKNOWN. Poll delay 1.4 ms and 56 µs CPU work; IRQ delay 0.15 ms and 32 µs CPU work. Equal final payload and source/outside-buffer memory unchanged. Extra 24 MiB = 25,165,824 B; /2e9 = 0.012582912 s = 12.582912 ms. Boot failure at root discovery/early user space, not a loader failure; kernel entry established; no service-ready evidence. TPM/encryption/measurement verdict remain UNKNOWN, Secure Boot enforcing. Power input 200 W, loss 40 W, energy 400 Wh = 0.4 kWh, rated fraction 80%; output 320 Wh plus loss 80 Wh = 400 Wh. Thermal cause unknown. Recheck required diagrams and evidence, not merely final numbers.

### 7.5 Discrepancy and remediation record

| Attempt / task | Initial response | Specific error and category | Correct principle / source | Fresh input and response reference | Independent result / score | Date / reviewer |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

Map discrepancies to the error register in learning-notes (address vs data; lane rate vs aggregate; setup vs payload; firmware vs kernel; measure vs enforce; W vs Wh) and add missing-data, unsafe-procedure or evidence-label errors where relevant. If an operation or privacy boundary was violated, stop, seek authorized support as appropriate, safely discard sensitive material according to owner guidance and redo via paper. Do not pass until safety and integrity are restored and fresh evidence is independently verified. Record all attempts, not just successful ones.

## 8. Final mastery tracker and exit decision

### 8.1 Original twelve competency requirements

| Competency | Required evidence for score 2 |
|---|---|
| Hardware connectivity | Independent topology and PC/SoC differences, shared paths; no invented topology |
| Address/data/control | Read/write trace, bit/byte arithmetic, modern interconnect distinction |
| PCIe/USB | Correct independent one-way/raw formulas, link negotiation, connector vs protocol/power |
| MMIO | Four addresses/permissions, valid/invalid boundaries, side-effect warning |
| Polling/IRQ | State/event diagram, correct delay and work calculation with timing assumptions |
| DMA | Data vs control path, CPU setup/completion, buffer and address/sync reasoning |
| Drivers | Discovery/match/initialize/usable distinction, unknown fields preserved |
| Firmware/boot | Correct success and failure sequence, legacy/UEFI distinction, no universal claim |
| Platform trust | Enforcement vs measurement vs TPM/encryption, limitations |
| Power/thermal | Correct DC/energy/efficiency and state families; no thermal diagnosis without evidence |
| Practical transfer | P project and fresh M trace/calcs correct, independent checks |
| Documentation | Traceable sources, assumptions, clear diagrams, genuine evidence, correction log |

### 8.2 Dated mastery scoring record

Evidence references below point to actual learner work; they are not automatic scores awarded by this file. The two optional peer-review columns can be replaced by a clearly labeled self-assessment. Each row must reach 2 independently; documentation and practical transfer are assessed competencies in their own right.

| Competency | Primary evidence | Initial 0/1/2 or pending | Fresh evidence / date | Final score |
|---|---|---|---|---|

| Hardware connectivity | K01, M1, AC02 | | | |
| Address/data/control | K02–K03, M2 | | | |
| PCIe/USB | K04–K07, M3, AC03 | | | |
| MMIO | K08–K09, M4, AC04 | | | |
| Polling/IRQ | K10, M5, AC05–AC06 | | | |
| DMA | K11–K12, M4–M6, AC05–AC06 | | | |
| Drivers | K13, M7, AC07 | | | |
| Firmware/boot | K14–K16, M8, AC08–AC09 | | | |
| Platform trust | K17–K18, M9, AC10 | | | |
| Power/thermal | K19–K20, M10, AC11 | | | |
| Practical transfer | Case P + Case M, M11, AC12 | | | |
| Documentation | Notes, evidence/discrepancy log, all references | | | |

### 8.3 Noncompensatory exit gate (original rule)

Score each 0–2 and retain dated evidence. **Exit gate:** all 12 rows score 2, project 24/24, summative threshold and fresh practical met, no outstanding prerequisite gap, safety and evidence vetoes clear. Score 1 cannot be promoted merely by reading key: demonstrate a new correct example. If a live tool not available, paper route fully valid. If a practical procedure fails, diagnose mismatch on paper, not on hardware; seek authorized help when necessary. Record pending work in learning-notes and stage progress tracker. Do not proceed on a missing critical competency. The module's completion does not replace dedicated OS, security or GPU modules.

### 8.4 Blank exit decision record

| Required gate | Threshold / evidence | Recorded status and evidence reference |
|---|---|---|
| Prerequisites | No outstanding gaps | |
| Theory notes and labs | All required work and independent gates complete | |
| Project acceptance | AC01–AC12 each 2, 24/24 | |
| Initial summative knowledge | At least 18/20 on a genuine independent first pass of the applicable assessment | |
| Critical knowledge | K02–K12 and K14–K20 all correct after fresh remediation if needed | |
| Other knowledge | K01 and K13 independently demonstrated (practical or fresh retake allowed) | |
| Fresh practical | Case M correctly completed or affected tasks independently retaken with fresh inputs; required second checks | |
| Mastery tracker | All 12 rows score 2 (24/24) | |
| Safety veto | Clear | |
| Evidence-integrity veto | Clear | |
| Final decision | Pending until all gates established; accepted only when all satisfied | |
| Date and reviewer / self-assessment | Genuine record | |

No automatic completion based on average, document creation, time spent or score alone. A pending gate is not satisfied. A violation blocks acceptance; it cannot be compensated by any total. Do not overwrite first-pass counts or previous discrepancies. If any gate is incomplete, return to the relevant task or lesson, record the next fresh demonstration required and remain in this module. Do not change a system to manufacture evidence. The learner records the actual completion date only after acceptance.

## 9. Downstream readiness and scope handoff

On successful completion, the next numerical module is **C03 / `08-Operating-Systems-and-Process-Management/`**, which builds on kernel/user-space boundaries, drivers, interrupts and startup. Module 16 remains in C02 (`16-GPU-and-AI-Accelerator-Architecture/`) and later deepens accelerator topology, DMA, PCIe, runtime compatibility and power/cooling. These are curriculum locations, not claims that other modules have already been created or mastered. This module does not certify GPU infrastructure, security engineering or operating-system administration competence.

| Downstream area | Evidence to carry forward | Not yet required |
|---|---|---|
| OS and process management | Kernel/user-space, interrupts, startup, driver abstraction | Scheduling, syscalls, kernel coding |
| Memory management and filesystems | Address domains, DMA synchronization, root and storage path | Page tables, allocation, filesystem internals |
| Terminal and Linux foundations | Bounded inspection, evidence labels and stop conditions | Privileged administration |
| Runtime and networking | Driver/runtime compatibility, NIC/shared links | Runtime implementation, network protocol analysis |
| Security/privacy/reliability | Enforcement/measurement/key/confidentiality distinctions | Security configuration and attack engineering |
| Virtualization/containers | Exposed device view, host vs guest evidence | Hypervisor internals and cloud deployment |
| GPU/accelerators | PCIe link ceiling, DMA and power/cooling constraints | GPU execution, VRAM, serving performance |
| Performance/troubleshooting | Model vs observation, latency/throughput, failure boundaries | Benchmark design, operational diagnosis |
| Developer readiness and capstone | Clear diagrams, traceable calculations, safe reproducibility | Stage-level integrated assessment |

Retain the accepted Case P report, dated Case M initial and retake evidence, twelve mastery scores, project rubric, discrepancy log and completion declaration in the existing workspace for module 19. Record any introductory/deferred topic to revisit at the appropriate later module; do not convert deferred material into an artificial mastery blocker. Stage 1 Linux readiness builds separately on Stage 0 evidence.

## 10. Final learner declaration (blank until independently achieved)

- [ ] All prerequisite evidence and notes are complete.
- [ ] Guided and independent laboratory gates are satisfied.
- [ ] Project AC01–AC12 all independently score 2.
- [ ] Genuine independent knowledge first-pass threshold satisfied and all critical gaps remediated.
- [ ] K01 and K13 independently demonstrated.
- [ ] Case M practical and independent verification satisfied.
- [ ] All twelve mastery scores independently reach 2.
- [ ] Safety and evidence-integrity vetoes clear.
- [ ] Initial and corrected evidence, uncertainties and reviewer/self-assessment status retained.

**Actual completion date:** __________  
**Reviewer/self-assessment status:** __________  
**Evidence location:** __________  
**Decision (pending / accepted / blocked):** __________  
**Next required action if pending:** __________

Until these fields are genuinely completed, learner mastery remains unassessed. Completion of this file or the module's instructional content alone does not establish learner competence.
