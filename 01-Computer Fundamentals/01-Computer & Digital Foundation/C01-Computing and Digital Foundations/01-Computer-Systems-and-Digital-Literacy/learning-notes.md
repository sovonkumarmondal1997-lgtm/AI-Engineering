# Learning Notes — Computer Systems and Digital Literacy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `learning-notes.md`  
**Instructional baseline:** Version 1.0 | Beginner | Local-first

## 1. Purpose and notebook contract

This is your living engineering notebook, not a textbook or a completed assessment. Use it from lesson 01 onward to develop the habit of explaining concepts, predicting outcomes, observing systems, tracing claims to evidence and correcting mistakes. A good note answers a question and leaves enough context for you or a reviewer to check the answer. A long note copied from a lesson is not evidence of competence.

The fixed instructional guidance is the reference baseline. Complete the blank learner fields in your authorized private study copy or append dated learning records in the designated sections. Never replace an earlier failed attempt with a passing one; retain the correction and retest. Do not create additional required curriculum files. The notebook complements `README.md`, the overview lesson template, glossary, resource register and tracker; the individual labs and project files own their full execution instructions and assessment rubrics.

### Before starting

- Complete the module 00 entry gate (14 deliverables, fresh arithmetic at least 13/16 with mandatory core items and two independent explanations, overview knowledge at least 8/10 with questions 7, 8 and 10 correct, five independent shell operations, safe failure recovery, safety and core competencies at 2).
- Verify permission, a non-elevated environment and a private workspace. Use one existing Windows, macOS or Linux environment, not three. No hardware purchase, installation, cloud account or GPU is necessary.
- Use the root `README.md` for the exact tree, session plan, outcomes and source register. Read the two subfolder READMEs early. A blocked prerequisite is a reason to remediate before the relevant practical task, not to invent evidence.

### Starting record (learner-owned; fill only actual information)

```text
Date:
Overview gate result / evidence location:
Neutral system label:
OS and version (if known):
Scope (physical host / VM / WSL / unknown):
Permission and private workspace confirmed:
Current session and next action:
Outstanding prerequisite or blocker:
```

## 2. How to take an engineering note

Before a lesson, write the question and recall the prerequisite without notes. During study, build a plain-language explanation, then add a diagram or example at the required technical depth. After the worked example, predict a result for a different input before checking it. Close the worked solution and perform a fresh variation. Record what occurred, what you infer and what remains unknown. Finally decide the next action based on evidence, not confidence alone.

```text
Question → prerequisite check → concept → prediction
     → safe attempt → actual result → interpretation
     → independent variation → score and next action
```

Use a diagram to show components, roles, boundaries and relationships. Label arrows with meanings such as “requests service” or “conceptual data relationship”; avoid treating conceptual arrows as physical wires or measured traffic. Record whether a map is a generic teaching model or an exact-model diagram. A sketch is enough when the intended learning objective is conceptual understanding.

The notebook should be short enough to revisit. Keep only useful definitions, one or more original examples, evidence and a concise explanation of errors. When a topic is unfamiliar, use the overview's M/A/D depth rules: M is independent demonstration at the appropriate gate, A is awareness and D is deeper study reserved for a later owner. Do not confuse D (deferred depth in the learning plan) with D (documented evidence in the evidence table below); label the context explicitly.

### Evidence classification and safety

| Label | Meaning | Example of how to use it |
|---|---|---|
| O | Directly observed on an authorized system | Record the exact field label and value actually displayed, with date and scope |
| D | Documented by an authoritative source (including official manufacturer/OS documentation) | Record a textbook concept or a supported feature from exact-model documentation, not an observed device value |
| I | Inferred from observation | Explain a plausible mechanism and the evidence that would be needed to verify it |
| S | Supplied/simulated | Use a hypothetical configuration or paper case; explicitly label it |
| U | Unknown | Record what could not be confirmed and the safe next step |

These labels describe provenance, not certainty scores. An observed interface value may be scoped to a guest or a volume; a vendor manual may describe an optional configuration. Preserve the source label and unit. Record a separate O statement and I statement when a result suggests an internal mechanism. An expected result is a prediction, not O. An unperformed experiment is pending, not zero unless an actual assessment supports zero.

Keep system inspection read-only; the only planned writes are disposable practice notes and learning records. No elevation, disassembly, BIOS/UEFI changes, firmware or driver updates, service termination, stress tests, partitioning, network scans, remote login, unknown removable media or paid resources. Cancel if a tool requests elevation; use another authorized view or record U. Never deliberately break a real system to collect evidence. A normal practice folder is not enforced isolation.

Before sharing, remove usernames, hostnames, serial numbers, asset tags, hardware identifiers, MAC/IP addresses, Wi-Fi names, private paths, license keys, credentials, unrelated applications and personal files. Prefer a sanitized transcription to exporting an entire report. Use neutral labels (Lab-A, Practice-01); do not paste private screenshots. A simulation can support conceptual reasoning but not a live inspection claim. In a VM or WSL record guest-visible scope; do not equate those resources with physical host totals.

### Recording a source

For every externally checkable claim, identify a suitable source and record its relevant section, version/date if available, access date, claim supported and limitation. The root README's R1–R20 register belongs to **module 01**; the overview register has different identifiers. Prefix references with `M01/R` or `Overview/R` to avoid confusion. The suggested source IDs below are reading pointers, not proof that you personally read them. Fill in actual references after checking them. Use R19 for installed help or exact-model manuals and record which document you used. Consult another source or safe observation if a claim is significant or conflicting; keep disagreement visible. If a page is unavailable, record that and use an appropriate alternative. External research links are maintained in the existing register; the blank template below is for your own traceable records, not a prefilled bibliography.

| Claim ID / claim | Module source ID, publisher and section | URL or private local help reference | Version / access date | Scope and limitation |
|---|---|---|---|---|
| | | | | |
| | | | | |

### Self-assessment convention

| Score | Meaning | Next action |
|---|---|---|
| Not assessed | No valid attempt yet | Complete the task and record evidence |
| 0 | Cannot explain or perform the task | Revisit prerequisites; use a guided example |
| 1 | Can follow instructions or demonstrate partially | Repeat with new inputs without copying the solution |
| 2 | Can independently perform and explain the required result | Preserve evidence; revisit if later work reveals a gap |

Safety and evidence integrity are separate pass/fail vetoes, not points that can be traded off. A score 2 is scoped to the present learning outcome; it is not advanced system-engineering competence. Documentation may be consulted for independent practical work, but closed-note recall must follow the relevant assessment instructions. Do not infer a passing score from watching a tutorial or completing the guided lab.

## 3. Canonical reusable lesson note template

The following is the original roadmap template. It is repeated for each of the eleven lessons below. Write in your own words and add claim references, diagrams and evidence as needed. Use the overview lesson-template guidance for the teaching/learning method; this shorter record is for tracking your own learning.

```text
Exact lesson filename:
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### Worked example — lesson 06 (illustration, not learner evidence)

The example demonstrates how to document a RAM/storage distinction. Imagine a supplied system-information example lists 8 GiB installed RAM and a 100 GB storage volume. These are invented example values (S), not specifications of your machine. In a real session you may write an O record only after actually observing the field, its scope, unit and tool.

| Part | Illustrative record |
|---|---|
| Question | Why are RAM and storage not interchangeable? |
| Concept | RAM usually holds active working information; persistent storage retains saved information across ordinary shutdown. |
| Key terms | RAM: active memory; storage: persistent retention; capacity: reported amount, distinct from usage. |
| Expected | A successfully saved disposable note should be reopenable. |
| Observation | Not performed. Supplied values are S; no O is claimed. |
| Interpretation | Active editing uses working state; internal memory transfers would be an inference, not something a file reopening directly proves. |
| Documented concept | M01/R2, Computer Systems Organization, relevant memory sections; read and record your own access date. |
| Unknown | Storage medium type and exact write/durability behavior are not confirmed. |
| Independent variation | Select a fresh note, predict save/reopen, inspect safely and record actual result. |
| Score | Not assessed — illustrative only. |

```text
Editor / application <-- conceptual working state --> RAM
          |
          +-- OS-mediated save / reopen --> persistent storage
```

This is a functional diagram, not a literal wiring diagram or measured data flow. Do not infer from an editor's display that bytes reached a particular physical device, or that a save operation created a backup. A useful real note would include the actual view, field label, date, environment and a source supporting the explanation. If no observation is available, preserve the distinction between S and O rather than completing a fictional transcript.

## 4. Eleven theoretical lesson records

Each section below is a dedicated entry with prompts and a blank copy of the original template. The prompts are reminders of the lesson scope and original acceptance criteria, not completed notes or substitute theory lessons. You may add more dated attempts under an entry. Complete one original independent example, one self-assessment and a traceable reference for each lesson. For practical demonstrations use only an authorized environment.

### 4.1 Lesson 01 — What a computer is and what computation means

**Study file:** `01-what-a-computer-is-and-what-computation-means.md`

**Focus question:** What makes a task a computation, and what distinguishes a problem, algorithm, program and computer?

**Prompts:** Computer; computation; algorithm; program. Distinguish the procedure from the device and from its expression in instructions. Draw a problem → represented input → procedure → output trace. Identify the program and the system separately.

**Independent variation:** Create three task examples including a non-numerical one. Predict two changed inputs before verifying them with paper or an ordinary calculator where appropriate.

**Acceptance reminder:** All four definitions and both changed-input predictions correct independently; inputs and outputs identified in three examples.

**Suggested module 01 reading:** R1–R3. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 02 for encoding and 12 for program execution; revisit when translating a procedure into a representation or executable.

```text
Exact lesson filename: 01-what-a-computer-is-and-what-computation-means.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.2 Lesson 02 — Input processing output and storage

**Study file:** `02-input-processing-output-and-storage.md`

**Focus question:** How does information move through a system, and what does saving change?

**Prompts:** Input; processing; output; storage. Recognize bidirectional devices and distinguish temporary state from persistent files. Draw the functional roles in a note-saving task; label storage and working state separately.

**Independent variation:** Use a new disposable note, save and reopen it; trace three different tasks and mark whether saving is necessary. Separate what you see from internal steps you infer.

**Acceptance reminder:** Three accurate flow diagrams, independent save/reopen, correct observation/inference distinction and explanation of a multi-role device.

**Suggested module 01 reading:** R2–R4. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 05, 06 and 10 for memory, persistence and files; revisit when examining their actual mechanisms.

```text
Exact lesson filename: 02-input-processing-output-and-storage.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.3 Lesson 03 — Hardware software firmware and data

**Study file:** `03-hardware-software-firmware-and-data.md`

**Focus question:** How do physical equipment, instructions and represented information differ?

**Prompts:** Hardware; software; firmware; data; driver. Firmware is software; distinguish representation from functional role. Map an editor, saved document, processor, driver and firmware without implying a fixed boot sequence.

**Independent variation:** Classify a fresh set of 12 examples, including firmware and an executable stored as data; explain one fault-layer implication.

**Acceptance reminder:** At least 11/12 correct on a fresh set, including firmware and executable nuance, and one defensible troubleshooting implication.

**Suggested module 01 reading:** R4–R6. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 07 for boot and device interaction; 12 for executable/runtime details; revisit at those topics, not through firmware updates.

```text
Exact lesson filename: 03-hardware-software-firmware-and-data.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.4 Lesson 04 — Desktop laptop server mobile and embedded systems

**Study file:** `04-desktop-laptop-server-mobile-and-embedded-systems.md`

**Focus question:** How do workload and constraints guide system choice?

**Prompts:** Desktop; laptop; server; mobile; embedded. Server describes a service role as well as a hardware category. Compare five system types using workload and constraints rather than enclosure or brand.

**Independent variation:** Construct a five-scenario matrix using a new workload for each type, two reasons and an alternative. No shopping required.

**Acceptance reminder:** All five types identified and compared on at least two criteria each; server role and scenario choices explained.

**Suggested module 01 reading:** R3–R4, R7, R15. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 15 and 17 for virtual/remote compute and performance; revisit when evaluating specific workload constraints.

```text
Exact lesson filename: 04-desktop-laptop-server-mobile-and-embedded-systems.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.5 Lesson 05 — Motherboard chipset and system on chip

**Study file:** `05-motherboard-chipset-and-system-on-chip.md`

**Focus question:** How do system components connect, and how can integrations differ?

**Prompts:** Motherboard; chipset; CPU; SoC; controller. Architecture-specific layouts are not universal. Draw a representative PC topology and an integrated SoC example; mark assumptions and external resources.

**Independent variation:** Draw two fresh conceptual maps using a supplied example or exact-model documentation. Unknown topology remains unknown; no disassembly.

**Acceptance reminder:** Distinguish motherboard, chipset, CPU and SoC; explain both maps and one architecture-dependent caveat.

**Suggested module 01 reading:** R4, R8–R9. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 07 for bus and device mechanisms; revisit when learning documented topology and boot.

```text
Exact lesson filename: 05-motherboard-chipset-and-system-on-chip.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.6 Lesson 06 — Cpu gpu ram storage and network adapters overview

**Study file:** `06-cpu-gpu-ram-storage-and-network-adapters-overview.md`

**Focus question:** Which resources enable computing, persistence and communication, and what do their reported metrics mean?

**Prompts:** CPU; GPU; RAM; storage; network adapter. Capacity differs from usage; logical counts and shared memory require careful interpretation. Draw conceptual resource relationships; label optional GPU and distinguish active data from saved data.

**Independent variation:** Classify fresh resource scenarios; safely record reported fields and distinguish values from claims about internal transfers or performance.

**Acceptance reminder:** Explain five roles, RAM/storage and capacity/usage distinctions, interpret four scenarios and complete an evidence-backed inventory.

**Suggested module 01 reading:** R2–R4, R10, R16–R19. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 04–06, 13, 16 and 17 for processor, memory, storage, network, GPU and performance details; revisit with relevant measured workload.

```text
Exact lesson filename: 06-cpu-gpu-ram-storage-and-network-adapters-overview.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.7 Lesson 07 — Peripherals ports connectors and device types

**Study file:** `07-peripherals-ports-connectors-and-device-types.md`

**Focus question:** How do devices connect, and why does a fitting connector not establish a supported feature?

**Prompts:** Peripheral; port; connector; protocol. Physical interface differs from a network transport port. Draw three peripheral relationships and distinguish input/output/bidirectional roles.

**Independent variation:** Classify six peripherals and verify one interface using exact-model documentation; no plugging in unknown devices. Explain two compatibility failures.

**Acceptance reminder:** Six defensible classifications, correct port/connector/protocol contrast, two compatibility reasons and one physical/network-port contrast.

**Suggested module 01 reading:** R11–R12, R19. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 07 and 13 for buses and numbered network ports; revisit when learning communication and enumeration.

```text
Exact lesson filename: 07-peripherals-ports-connectors-and-device-types.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.8 Lesson 08 — Operating systems applications and background services

**Study file:** `08-operating-systems-applications-and-background-services.md`

**Focus question:** How does system software enable application execution and resource access?

**Prompts:** OS; application; process; background service; driver. A background process need not be a fault or an OS service. Trace opening and saving a note through application and OS resources.

**Independent variation:** Open your practice editor, observe its running presence with an authorized built-in monitor where available, close normally; identify a documented service without modifying it.

**Acceptance reminder:** Four OS responsibilities, correct distinctions and trace, and safe identification of one running application.

**Suggested module 01 reading:** R5, R13–R14, R16–R19. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 08–09 and Stage 1 for processes, memory and services; revisit when learning lifecycle and administration.

```text
Exact lesson filename: 08-operating-systems-applications-and-background-services.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.9 Lesson 09 — Abstraction layers from hardware to applications

**Study file:** `09-abstraction-layers-from-hardware-to-applications.md`

**Focus question:** How do interfaces hide selected implementation details while exposing useful operations?

**Prompts:** Abstraction; interface; API; runtime; driver. A teaching layer map is not a universal implementation. Draw an application → optional runtime → OS → device mechanisms → hardware model; mark conceptual arrows and firmware separately.

**Independent variation:** Independently draw a note-save and webpage layer trace. Identify two possible layers for a supplied save failure and the safe evidence needed; do not cause a failure.

**Acceptance reminder:** Two correct layer diagrams, interface and abstraction definitions, and two plausible fault layers with evidence requirements.

**Suggested module 01 reading:** R2, R13–R14. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 10 and 12 for files and runtimes; 08–09 for OS internals; revisit when examining actual interfaces.

```text
Exact lesson filename: 09-abstraction-layers-from-hardware-to-applications.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.10 Lesson 10 — Local remote client and server computers

**Study file:** `10-local-remote-client-and-server-computers.md`

**Focus question:** Where does work occur, and which participant requests or provides a service?

**Prompts:** Local; remote; client; server. Roles are not equivalent to distinct physical computers. Draw request and response arrows with both local and remote boundaries; include same-machine possibility.

**Independent variation:** Classify four scenarios: local calculator, remote website, same-machine client/server and hosted AI API. Use a conceptual example if offline; do not infer a network transfer from cached content.

**Acceptance reminder:** All four classifications, correct request/response diagram, two trade-offs and explanation of same-machine roles.

**Suggested module 01 reading:** R15. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 13 and 15 for network protocols and remote compute; revisit when examining authorized requests and isolation.

```text
Exact lesson filename: 10-local-remote-client-and-server-computers.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

### 4.11 Lesson 11 — Reading system specifications and hardware requirements

**Study file:** `11-reading-system-specifications-and-hardware-requirements.md`

**Focus question:** How do you compare a documented requirement against actual or supplied system evidence?

**Prompts:** Specification; requirement; minimum; recommended; capacity; usage; unknown. Use matched units and scope. Create a requirement table with field, evidence, units, minimum, recommended, verdict and uncertainty.

**Independent variation:** Record at least eight fields or justified unknowns; compare two cases, including a failing requirement and an unknown compatibility field. Do not infer benchmark or buying advice.

**Acceptance reminder:** Eight accurately recorded fields or justified unknowns, two correct requirement cases, minimum/recommended distinction and no performance guarantee.

**Suggested module 01 reading:** R16–R20. Record the precise section and actual access details in your own record.

**Deferred depth / revisit owner:** 17–18 for profiling and workspace fit; 16 for GPU specifics; revisit with a defined workload and supported software version.

```text
Exact lesson filename: 11-reading-system-specifications-and-hardware-requirements.md
Date / environment / source version:
Question this lesson answers:
Concept in my own words:
Three key terms and examples:
Mechanism or conceptual diagram:
Expected result:
Actual observation / evidence class:
Interpretation and uncertainty:
Misconception corrected:
Independent variation and outcome:
What is core now / deferred and revisit trigger:
Self-score (0/1/2), evidence location, retest date:
```

## 5. Practical investigation notes

Keep full lab execution in the designated lab files or your authorized private evidence records. Use these sections to summarize observations, trace them to their source and track independent skill. Do not begin the guided investigation before the numbered lessons and lab entry requirements are met. The lab READMEs and procedures govern all platform-specific actions.

### 5.1 Guided lab record

**File:** `Labs/01-identify-components-and-map-your-computer-guided-lab.md`

Record context; five resource categories (CPU, GPU or justified unknown, RAM, storage, network adapter); three peripheral roles; component diagram; fresh save/reopen result; one stable-field cross-check; requirement comparison; three-sentence known/unknown summary. Guided performance is not independent mastery. Use the supplied lab inventory table, or the compact evidence index below to link to it. Use actual values, not the worked examples.

```text
Date / environment / authorization:
Tool and version (where available):
Inventory evidence location:
Three peripheral roles / evidence:
Diagram location / scope and legend:
Expected save/reopen result:
Actual result / evidence class:
Cross-check (field, first source, second source, units, discrepancy):
Requirement comparison / verdict / unknowns:
Three-sentence known/unknown summary:
Safety / integrity result:
Score / remediation / retest:
```

### 5.2 Independent lab record

**File:** `Labs/02-independent-practice-and-evidence.md`

Close the guided worksheet and repeat the investigation independently on an authorized system or a new evidence session. Record at least eight fields, all five categories, two stable-field cross-checks or documented evidence gaps, a fresh map with three relationships and abstraction and local/remote boundaries, a new note task, supplied workload case, discrepancy investigation and concise report. A supplied case is not a substitute for live skill. If live work is blocked, record `simulation complete; live inspection pending` where appropriate, with the blocker and next safe action.

```text
Date / neutral device / scope / authorization:
Independent tool selection and why:
Fresh inventory (at least eight fields) / evidence location:
Cross-check 1 / result and limitation:
Cross-check 2 / result and limitation:
Fresh diagram / three relationships and boundaries:
New note expected result / actual result / evidence class:
Supplied case / requirement verdict / S evidence:
Discrepancy or uncertainty / hypothesis / safe verification:
Concise observation, interpretation, source, uncertainty, next action:
Safety / integrity result:
Independent score / remediation / retest:
```

### 5.3 Inventory evidence index and cross-check worksheet

Use the same field labels as the labs. Add rows if necessary. An unknown field must not be filled with guessed values. Do not copy private identifiers. This is an index, not a substitute for the lab's full table.

| Field or claim | Value and original unit | O/D/I/S/U | Tool/source, date, scope | Limitation / evidence location |
|---|---|---|---|---|
| OS and version | | | | |
| Environment scope | | | | |
| CPU model / architecture | | | | |
| Core/logical count if displayed | | | | |
| Installed/usable RAM | | | | |
| Current memory metric if available | | | | |
| Storage total / free / scope | | | | |
| Storage type if evidenced | | | | |
| GPU model/type/memory if evidenced | | | | |
| Network adapter type/status | | | | |
| Motherboard/SoC/chipset if documented | | | | |
| Three peripheral/interface roles | | | | |

| Stable field | First view / value / unit | Second view or exact-model source | Same scope and units? | Resolution or U and next step |
|---|---|---|---|---|
| | | | | |
| | | | | |

Compare what each view actually measures. For a live metric, note timestamps; a different value over time is not automatically a contradiction. For a stable field, compare scope and definition before interpreting disagreement. A product-family maximum is not the installed configuration. Do not turn a missing field into an administrator task.

### 5.4 Requirement comparison notebook worksheet

Record the workload, version (or label as hypothetical), mandatory and recommended requirements, and evidence scope. Use `meets`, `does not meet`, `unknown`, or `not applicable` per field. A failed mandatory requirement means the minimum is not met even if another field exceeds its requirement. If no required field fails but one is unknown, compatibility is indeterminate. A capacity match alone does not guarantee performance.

| Requirement | Minimum / recommended | Evidence, scope and unit | Field verdict | Uncertainty / next step |
|---|---|---|---|---|
| OS and architecture | | | | |
| RAM | | | | |
| Free storage | | | | |
| GPU if applicable | | | | |

Overall verdict:  
Reasoning and remaining evidence:  
No performance claim or purchase recommendation:

## 6. Project reflection and acceptance evidence

**Project:** `Projects/01-identify-components-and-map-your-computer.md`  
**Rubric:** `Projects/project-acceptance-criteria.md`

After both labs, use the project brief and rubric to build a reviewable packet. The notebook holds a concise reflection and evidence references, not a fabricated finished project. Consider all 12 inventory rows, two diagrams and five relationship explanations, a fresh save/reopen trace, compatibility judgment, two cross-checks, independently repeated observations, limitations and the defense. Keep reused evidence attributed and distinguish your new verification. The project is an investigation, not a benchmark, security audit or AI training exercise.

| Deliverable section | Evidence location / reflection |
|---|---|
| Context | |
| Inventory | |
| Architecture | |
| Task trace | |
| Compatibility | |
| Verification | |
| Reflection | |
| Acceptance | |

```text
Date / context / workload:
Three lessons learned:
1.
2.
3.
Two limitations:
1.
2.
One downstream connection:
Five relationships defended (evidence location):
Two trade-offs explained:
Possible bottleneck hypothesis (not a diagnosis):
Evidence needed to test it later in module 17:
Defense date / outcome:
Safety and integrity results:
Project rubric location / actual result / retest:
```

Project acceptance requires all ten rubric criteria at score 2 (20/20), separate safety and evidence-integrity passes and the independent practical gate. Do not mark the project accepted from a completed notebook alone.

## 7. Misconception, correction and revisit log

Use a new example to test whether an incorrect belief is corrected. Keep the initial attempt and its date; append the corrected explanation and independent retest. A claim you were unsure about is not automatically a mistake. If a fresh test reveals no misconception, record the test and its evidence rather than inventing one. The following is an illustrative correction pattern (S): “A reported 100 GB storage volume means 100 GB RAM” → compare the two field labels → explain that persistent capacity is distinct from installed working memory → test on a different supplied configuration. It is not a record of your own mistake.

| Date / lesson | Initial claim or gap | Evidence / corrected explanation | New independent test | Result / score / retest date |
|---|---|---|---|---|
| | | | | |

For deeper topics, use the overview optional-depth and revisit guide. Record why the topic is deferred, which module owns it, a concrete trigger and whether it is blocking present learning. Do not defer a prerequisite needed to complete a current task safely.

| Topic | Core now / awareness / deferred | Owner and trigger | Priority and evidence status |
|---|---|---|---|
| | | | |

## 8. Progress and mastery record

Update after each session. Use Not started, In progress, Needs remediation, Passed, or Deferred (with owner) as appropriate. Only deferred depth may be postponed without passing; do not treat a mandatory current competency as optional. The file development status and learning status are different. All learner records below begin unassessed.

| Lesson | Date / environment | Independent example and reference location | Score (0/1/2) | Status / gap / remediation / retest date |
|---|---|---|---|---|
| 01 `01-what-a-computer-is-and-what-computation-means.md` | | | Not assessed | Not started |
| 02 `02-input-processing-output-and-storage.md` | | | Not assessed | Not started |
| 03 `03-hardware-software-firmware-and-data.md` | | | Not assessed | Not started |
| 04 `04-desktop-laptop-server-mobile-and-embedded-systems.md` | | | Not assessed | Not started |
| 05 `05-motherboard-chipset-and-system-on-chip.md` | | | Not assessed | Not started |
| 06 `06-cpu-gpu-ram-storage-and-network-adapters-overview.md` | | | Not assessed | Not started |
| 07 `07-peripherals-ports-connectors-and-device-types.md` | | | Not assessed | Not started |
| 08 `08-operating-systems-applications-and-background-services.md` | | | Not assessed | Not started |
| 09 `09-abstraction-layers-from-hardware-to-applications.md` | | | Not assessed | Not started |
| 10 `10-local-remote-client-and-server-computers.md` | | | Not assessed | Not started |
| 11 `11-reading-system-specifications-and-hardware-requirements.md` | | | Not assessed | Not started |

| Core competence | Required evidence | Actual score / date / evidence / remediation / retest |
|---|---|---|
| Computation and information flow (01–02) | Definitions and three task traces | Not assessed |
| Hardware/software/firmware/data (03) | Classification plus nuanced cases | Not assessed |
| System types and architecture (04–05) | Comparison matrix and conceptual board/SoC maps | Not assessed |
| Resource and interface roles (06–07) | Inventory and peripheral map | Not assessed |
| OS and abstraction (08–09) | Layer diagram and fault-layer reasoning | Not assessed |
| Local/remote and requirements (10–11) | Request diagram and two compatibility cases | Not assessed |
| Guided and independent lab | Both records; fresh reproduction and cross-check | Not assessed |
| Project | Ten acceptance criteria at score 2 | Not assessed |
| Evidence and safety | Honest classes, privacy and authorized read-only behavior | Not assessed |

### Assessment summary (do not fill before actual assessment)

| Gate | Required outcome | Actual result / evidence / date |
|---|---|---|
| Formative practice | Attempt 40; fresh equivalent at least 34/40 with all safety and evidence items correct | |
| Final knowledge | At least 10/12; questions 5, 6, 10, 11 and 12 correct | |
| Final independent practical | All seven demonstrations in the module-review file | |
| Project | Each criterion 2; 20/20 and required practical gate | |
| Core competencies | All nine groups at score 2 | |
| Safety | Separate mandatory pass | |
| Evidence integrity | Separate mandatory pass | |
| All learning deliverables | All 21 addressed | |

The final independent practical is fresh, not copied from the guided lab: scope/safety, at least eight fields covering five resource categories, one additional cross-check, new map with five relationships, new note save/reopen, fresh requirement case, two uncertainties and safe next action. The dedicated review file defines assessment details. If live observation is unavailable, the live gate remains pending. No averaging can override a failed gate. Record actual dates and evidence in the existing overview tracker too.

### Reassessment record

```text
Failed or pending criterion:
Attempt date / environment / evidence location:
Expected vs actual outcome:
Specific misconception or blocker:
Safe remediation task:
Fresh example or independent retest:
Retest date / evidence / score:
Remaining uncertainty / next action:
```

## 9. Notebook completion checklist and next action

This file is complete as a learner deliverable only after these checks are supported by actual evidence. An empty template is ready for study, not a completed notebook.

- [ ] Eleven dated theory entries, one per exact theoretical lesson, using the repeated template.
- [ ] Each entry contains at least one original independent example, self-assessment and traceable reference; externally checkable claims have a source.
- [ ] Diagrams and explanations distinguish conceptual models from observations and identify uncertainty.
- [ ] Both guided and independent lab sessions are recorded, with actual evidence or explicitly pending live requirements.
- [ ] Project reflection, evidence references and actual rubric result are recorded when performed.
- [ ] Notes reviewed for consistency; at least one misconception corrected, or a fresh test documented that found none.
- [ ] Evidence is accurately classified and sanitized; no invented observation or premature pass.
- [ ] Actual score, date, evidence path, gap, remediation and retest recorded for each assessed competency; overview tracker updated.
- [ ] Next action is identified; all required module gates must pass before advancing to module 02.

During learning, open the early orientation files and begin lesson 01 only after entry readiness. The next development file is `Labs/README.md`; it establishes the lab contract before the subsequent project README and theory lessons. Do not execute the full labs until their prerequisites are met.

After passing this module's actual exit gate, carry your inventory, diagrams, terminology and verified evidence forward to `02-Number-Systems-and-Digital-Data-Representation/` and later owner modules. Preserve the distinction between module 01 literacy, Stage 0 readiness and production engineering competence.
