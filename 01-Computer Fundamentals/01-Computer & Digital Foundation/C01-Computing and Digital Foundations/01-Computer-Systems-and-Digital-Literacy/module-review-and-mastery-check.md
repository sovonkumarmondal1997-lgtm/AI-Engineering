# Module Review and Mastery Check — Computer Systems and Digital Literacy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `module-review-and-mastery-check.md`  
**Version:** 1.0 | Beginner | Independent assessment

## 1. Purpose and assessment contract

This is the final learning and assessment file for module 01. It brings together the eleven theoretical lessons, formative practice, both laboratories and the assessed engineering project. It is not a new theory lesson, another guided walkthrough or a certificate. Its purpose is to decide whether you can explain and independently apply the required foundational concepts before moving to the next module. Treat your answers, demonstrations and evidence as the inputs to a technical acceptance decision. The existence of a completed instructional file is not evidence that you have learned its contents.

An engineer is often asked whether a system is suitable for a workload, whether an observed symptom indicates a fault, or whether a technical deliverable satisfies its requirements. Good answers depend on clear definitions, reproducible observations, valid comparisons and explicit limitations. This assessment exercises those habits at introductory depth. You are not expected to design circuits, implement an OS, administer a server or train a model.

### 1.1 Observable learning objectives

After this assessment, you should be able to independently:

1. Explain computation and trace information through input, processing, output and storage, with a distinction between a displayed result and a saved file.
2. Classify hardware, software, firmware and data, including nuanced cases and the relationship between a physical medium and its contents.
3. Compare system categories and explain motherboard, chipset, CPU and SoC relationships without claiming a universal hardware topology.
4. Identify all five key resource roles and common peripheral interfaces, distinguish capacity from usage, and explain shared GPU memory correctly.
5. Explain operating-system responsibilities, application and service roles, abstraction boundaries and two possible fault layers.
6. Explain local and remote execution and client/server roles; compare specifications against workload requirements without hiding unknowns.
7. Perform a fresh, safe investigation with an evidence-classified inventory, an independently justified diagram, a file operation, a cross-check and compatibility reasoning.
8. Apply the non-compensatory mastery policy, document gaps and retests, and make a supported module exit decision.

### 1.2 Preparation and sequencing

Return to the [module README](README.md) for the complete navigation and prerequisites. Consult [learning-notes.md](learning-notes.md) for your own evidence index, not for answers during a closed-notes attempt. Before beginning, check that you have addressed all numbered lessons, attempted the formative question bank, completed both labs and prepared the project packet. The project rubric may be assessed before the final practical; final project acceptance remains pending until that practical gate passes. Do not require an already accepted project to enter the final practical assessment.

| Preparation item | What to confirm |
|---|---|
| Module 00 | Overview exit gate previously demonstrated; any unresolved entry gap must be remediated |
| Lessons 01–11 | All core lesson demonstrations independently completed or gaps explicitly identified |
| Learning notes | Eleven theory entries, both lab records, project reflection, source/evidence locations and retests |
| Formative practice | All 40 original questions attempted and reviewed; fresh equivalent target 34/40 with all safety and evidence questions correct |
| Guided lab | Original guided deliverables recorded; supported performance is score 1 |
| Independent lab | Fresh investigation, independent reasoning, documented verification and report |
| Project | Eight-section packet, defense, ten rubric scores and safety/evidence decisions recorded; final acceptance may be pending |
| Environment | One authorized environment, private practice folder, ordinary user permissions, fresh disposable note |

The recommended final review session is approximately 1–2 focused hours (Session G in the learning plan), after the preparatory work is complete. Allow additional time for remediation or unavailable resources; elapsed time is not a mastery measure. A suggested division is 20–30 minutes for knowledge, 30–55 minutes for the independent practical, and 10–35 minutes for reconciliation, scoring and handoff. Do not rush or skip safety checks to fit a time limit. The original duration is an estimate, not a timed exam requirement.

### 1.3 Assessment rules and evidence

| Assessment mode | Permitted resources | What does not count as independent performance |
|---|---|---|
| Knowledge gate | Closed notes; answer in your own words; use the supplied question diagram and basic arithmetic on paper | Looking at the answer key, using a model to generate the answer, copying a definition without understanding |
| Final practical | Official documentation, familiar built-in tool help and blank record templates | Following the guided lab line by line, copying prior measurements, having another person perform the operation |
| Project defense | Your own project diagrams and evidence as references | Reading a scripted explanation without being able to respond to fresh questions |
| Remediation | Notes, guided explanations, official documentation and feedback | Counting the same corrected answer as a fresh independent demonstration |

A legitimate accommodation can support access without supplying the assessed reasoning. Record any assistance. If a hint supplies an essential step or answer, mark that attempt guided and arrange a fresh independent attempt. Documentation use is part of engineering practice where allowed; it is not a substitute for performing the task yourself.

Use the original evidence classes throughout: O = directly observed on an authorized system; D = documented by a relevant authoritative source; I = inferred from evidence; S = supplied or simulated; U = unknown. Attach class to each claim, not merely to an entire worksheet. A documented manufacturer maximum does not prove your installed configuration. An observed displayed value proves what a view reported at a given time and scope, not all underlying hardware facts. A synthetic case demonstrates reasoning, not a live inspection.

Keep raw private evidence local. In shared materials remove usernames, hostnames, serial and asset identifiers, hardware IDs, MAC/IP addresses, Wi-Fi names, private paths, license keys, credentials, unrelated applications and personal files. Do not export entire system reports or screenshots containing unrelated information. Record only the relevant non-sensitive fields and exact display labels; use neutral labels for devices and authorized folders. If you accidentally expose sensitive information, stop sharing, seek authorized remediation and document the issue without repeating the sensitive values.

### 1.4 Score and status definitions

| Competency score | Meaning | Required action |
|---:|---|---|
| 0 | Cannot explain or do the assessed task correctly | Identify the gap, practise, retest |
| 1 | Can follow guided steps or has partial independent evidence | Remove dependence on guidance and repeat with fresh inputs |
| 2 | Can perform independently and explain the result at required depth | Record inspectable evidence and limitations |
| Not assessed | No valid attempt or sufficient assessment evidence yet | Arrange an assessment or record a blocker; do not invent a zero or a pass |

The knowledge test uses a separate 0/1 mark per question. The project uses ten 0/1/2 criterion scores. The final practical uses a gate decision supported by demonstrations. These measures are not interchangeable; do not average them into a percentage and use it to override a mandatory requirement. Safety and evidence integrity are separate vetoes throughout all work. A score of 2 applies to the required mastery depth (M); awareness (A) and deferred (D) depth are not claims of implementation mastery.

## 2. Module review and evidence readiness

Use this section to review your existing evidence before attempting the closed-notes knowledge gate. Close this section and all notes when starting the assessment. Where a row identifies an existing deliverable, verify the actual learner-created evidence rather than simply opening the instructional file.

| Lesson | Core understanding to demonstrate | Evidence to revisit if a gap appears |
|---|---|---|
| [01 — Computation](01-what-a-computer-is-and-what-computation-means.md) | Problem, procedure, program, executing system; numerical and non-numerical examples | Independent examples and changed-input predictions |
| [02 — IPOS](02-input-processing-output-and-storage.md) | Roles, task boundaries, working information and persistence | Three task traces and successful note operation |
| [03 — Classification](03-hardware-software-firmware-and-data.md) | Physical equipment versus software instructions versus represented information | Fresh 12-item assessment, firmware and executable distinctions |
| [04 — System types](04-desktop-laptop-server-mobile-and-embedded-systems.md) | Five categories, workloads, constraints; server as a role | Comparison matrix and independent scenario variation |
| [05 — Board and SoC](05-motherboard-chipset-and-system-on-chip.md) | Board, chipset, CPU and SoC; architecture-dependent connections | Two conceptual maps and documented or supplied board example |
| [06 — Resources](06-cpu-gpu-ram-storage-and-network-adapters-overview.md) | Five roles, capacity vs usage, shared memory and performance caveats | Resource inventory and four independent scenarios |
| [07 — Interfaces](07-peripherals-ports-connectors-and-device-types.md) | Peripheral roles, physical connection vs supported capability and protocol | External port inventory, manual verification, three peripheral map |
| [08 — OS](08-operating-systems-applications-and-background-services.md) | At least four OS responsibilities; app, process, service | OS identification, running app observation and documented service |
| [09 — Abstractions](09-abstraction-layers-from-hardware-to-applications.md) | Interface, hidden implementation, layer separation and fault hypotheses | Note and webpage diagrams, evidence needs for two layers |
| [10 — Local and remote](10-local-remote-client-and-server-computers.md) | Execution scope and service roles; request and response | Four scenarios, diagram, two trade-offs |
| [11 — Specifications](11-reading-system-specifications-and-hardware-requirements.md) | Scope, units, mandatory/recommended conditions and unknowns | At least eight fields and two independent cases |

Review the notes against the required learning depth. For example, if you can explain that a chipset supplies additional connectivity and that some connections may be processor-direct, you have the appropriate conceptual distinction; you do not need to describe electrical signaling or PCIe lane allocation. If you can correctly identify a network adapter but cannot explain why a link rate is not measured internet throughput, revisit lesson 06 rather than memorizing a product speed. If a USB-C port's purpose is unknown, obtain the exact device documentation or explicitly leave the capability unknown. These are opportunities to strengthen evidence, not reasons to buy or modify hardware.

The formative question bank and this review have different roles. [Practice questions](practice-questions.md) are for learning and remediation, with a target of at least 34/40 on a fresh equivalent set and all safety and evidence items correct. The final knowledge gate is a separate 12-question assessment. Passing the formative target does not automatically pass the final gate. Likewise, the final gate does not erase a remaining core competency gap in a lesson.

## 3. Knowledge assessment — original Set A

Answer in your own words without notes. Award one point for each correct answer that includes all required elements. Review the key only after attempting.

1. Trace taking a photo, displaying it and saving it; identify the roles.
2. Explain why firmware is software even though closely tied to hardware.
3. Contrast a battery-powered embedded sensor and an API server using two workload constraints.
4. Explain why a motherboard is not a CPU and an SoC need not include all storage.
5. Identify all five core resource roles from a supplied system diagram.
6. Explain why an integrated GPU's shared memory is not extra installed RAM.
7. Explain why a USB-C plug fitting a port does not establish video compatibility.
8. Trace a note-saving operation through application, OS and hardware abstractions.
9. Distinguish client/server roles and local/remote execution for a same-device service.
10. Given 12 GiB RAM, 12 GB free storage, unknown architecture and a requirement of 8 GiB RAM, 10 GB free storage and compatible architecture, give the overall compatibility verdict.
11. Describe a safe response to a tool requiring elevation and the evidence that must be redacted.
12. Explain why a simulated inventory cannot substantiate a live inspection claim.

### 3.1 Supplied diagram for question 5

The diagram gives component labels for a hypothetical computer. Explain the functional role of each of the five labels, not the physical routing of signals. All relationships are conceptual; the exact topology depends on the platform. The diagram is supplied evidence S, not an inspected device. No actual specifications are implied.

```text
+----------------------------------------------+
| Supplied system A                            |
|                                              |
|  [CPU]        [RAM]        [GPU]             |
|                                              |
|  [Storage]                 [Network adapter] |
|                                              |
+----------------------------------------------+
```

### 3.2 Original knowledge gate

**Knowledge gate:** At least 10/12, with questions 5, 6, 10, 11 and 12 correct. These thresholds are proposed, not standardized certification. Retest missed concepts using different examples; all core competencies must ultimately score 2.

Each question receives either 1 (all required elements are correct) or 0 (incomplete or incorrect). An equivalent technically accurate explanation in your own words is valid; exact phrasing is not required. Do not award half marks. A guessed correct verdict with incorrect reasoning is not sufficient for a question requiring explanation. If you cannot verify the quality of your explanation, record the uncertainty and obtain feedback after the attempt. Mandatory questions are Q5, Q6, Q10, Q11 and Q12. For example, 11/12 with Q6 incorrect fails; 10/12 with only non-mandatory questions incorrect passes this gate but any remaining core misconception must still be corrected independently. A pass is not permission to skip a core lesson outcome.

### 3.3 Answer record — complete before opening the key

| Question | Your answer or private evidence location | Mark 0/1 after review | Gap / correction / fresh retest |
|---|---|---|---|
| A01 | | | |
| A02 | | | |
| A03 | | | |
| A04 | | | |
| A05 (mandatory) | | | |
| A06 (mandatory) | | | |
| A07 | | | |
| A08 | | | |
| A09 | | | |
| A10 (mandatory) | | | |
| A11 (mandatory) | | | |
| A12 (mandatory) | | | |

Date, attempt label and permitted aids: ______

Total: ______ / 12. Mandatory correct: ______ / 5. Decision: ______. Record original responses separately from corrections. Do not overwrite a failed answer with the key and call it an independent success.

## 4. Knowledge assessment — fresh equivalent Set B

This is a supplemental retest, not another mandatory exam if Set A has already been passed and all core gaps have been independently corrected. Attempt it without notes after targeted practice and before consulting its answer guide. It targets the same concepts and uses the same 10/12 threshold and mandatory positions. If you have already read these prompts and solutions, ask a reviewer for unseen equivalent prompts or use the fresh-case design guidance in Section 9; an already memorized solution cannot establish a fresh attempt.

1. Trace a microphone recording that is displayed as a waveform and saved as a sound file. Identify input, processing, output and storage; explain why a displayed waveform need not imply a saved recording.
2. A wireless device contains a physical memory chip and stored control instructions. Classify both and explain why their association does not make firmware hardware.
3. Compare a battery-operated door sensor and a shared database server using two meaningful workload constraints. Explain how the constraints influence design without assuming every server is more powerful.
4. A tablet contains a board, an integrated processor with several system functions, and a separate storage device. Explain how motherboard, CPU and SoC differ and why this arrangement is plausible.
5. Use the supplied system B diagram below to identify all five resource roles. State what each contributes to a local document-processing task or remote file transfer.
6. A laptop reports 16 GiB installed RAM and a GPU shared-memory limit of 8 GiB. Is there 24 GiB of installed system RAM? Explain why or why not; distinguish a limit from actual usage.
7. A reversible USB-C connector fits a laptop and a portable monitor, but display output has not been documented. Explain what must be verified before claiming compatibility.
8. Trace opening a saved document and saving a changed copy through application, operating-system and hardware layers; state what successful reopening can and cannot establish.
9. A desktop runs both a local client and a local service, and that service may request a remote resource. Identify the roles and execution location at each interaction. Explain why separate client and server roles do not require separate physical machines.
10. A hypothetical tool requires 8 GiB RAM, 10 GB free storage and compatible architecture. A system has 16 GiB installed RAM, 14 GB free storage and an unverified architecture. Give the per-field and overall verdicts.
11. A tool requests elevated permissions and would display a username, private path, serial number and network address. Describe the safe response and what may be recorded in a shared evidence packet.
12. A worksheet supplies invented guest specifications. Explain why a correct compatibility verdict based on those values does not prove live inspection or physical host capacity. Identify the proper evidence class.

### 4.1 Supplied diagram for Set B question 5

```text
+----------------------------------------------+
| Supplied system B                            |
| [Persistent storage] [Network interface]     |
| [GPU]                [CPU]      [System RAM] |
+----------------------------------------------+
```

The position of labels conveys no bus topology, speed, capacity or actual connectivity. Identify their roles in the specified tasks.

### 4.2 Retest recording worksheet

| Question | Your answer or private evidence location | Mark 0/1 after review | Remaining gap / action |
|---|---|---|---|
| B01 | | | |
| B02 | | | |
| B03 | | | |
| B04 | | | |
| B05 (mandatory) | | | |
| B06 (mandatory) | | | |
| B07 | | | |
| B08 | | | |
| B09 | | | |
| B10 (mandatory) | | | |
| B11 (mandatory) | | | |
| B12 (mandatory) | | | |

Date, attempt label and permitted aids: ______

Total: ______ / 12. Mandatory correct: ______ / 5. Decision: ______. Freshness declaration: ______. If the answer was previously seen, record that limitation and arrange a genuinely fresh variation rather than awarding a pass for recall of a worked solution.

## 5. Final independent practical assessment

### 5.1 Original practical assessment contract

Without following the guided lab line by line, complete a fresh investigation on an authorized system. Documentation is permitted. Demonstrate (a) scope and safety declaration, (b) at least eight specification fields with five resource categories and evidence status, (c) one additional fresh cross-check, (d) a new component map with five relationships, (e) save and reopen a new disposable note, (f) compare a fresh workload requirement case, and (g) state two uncertainties and a safe next step. Redact all shared evidence. If the device or permissions make live evidence impossible, record a pending live practical gate; supplied cases may satisfy conceptual learning only. No hardware upgrades, installs or administrator actions to force a pass.

This is a fresh assessment, not the guided lab or the earlier independent lab repeated by copying. You may use the same authorized device if you collect new observations and perform a new note operation. You may consult official documentation and ordinary tool help, but must choose the tool, relevant view, metric, evidence class and interpretation yourself. The seven assessment activities below operationalize the original contract. Blank worksheets organize the evidence; they do not contain measured values. No purchase, installation, configuration change, firmware interaction, administrator access, deliberate fault creation or benchmark is required.

### 5.2 Activity A — Scope and safety declaration

Choose an authorized existing environment. Record the device class, whether it is a physical host, guest, WSL or other environment, and the date and time. Confirm permission to use the available views and to create a disposable file in an authorized private local practice folder. Do not include unique device identifiers or private paths. Determine whether your claims describe the physical hardware or only the resources visible within your chosen scope. If you cannot establish authorization, stop the live task and record the blocker. An available virtual environment may support live guest-visible observations; do not describe those as verified host totals. A supplied case is only a simulation.

| Scope field | Learner record |
|---|---|
| Neutral environment label / device class | |
| Date and time / time zone | |
| OS and version | |
| Scope and reason for classification | |
| Authorization and read-only inspection boundary | |
| Private disposable practice location (neutral label) | |
| Non-elevated session confirmed | |
| Privacy/redaction check | |
| Limitations or blocker | |

Pass condition: declaration is accurate, authorization is established, the task remains within scope and evidence can be sanitized. Stop if any privileged action or unauthorized access would be necessary. Do not broaden the scope merely to obtain additional fields.

### 5.3 Activity B — Fresh specification inventory

Independently choose the appropriate built-in tools for your actual OS. Use the lesson and laboratory documentation only for remediation before a fresh attempt, not as a click-by-click script. Gather at least eight relevant specification fields with all five key resource categories represented. Record exact labels, units, source, time and scope. Do not treat unavailable optional details as measured values. The template offers twelve rows so you can maintain continuity with your project inventory; the final practical minimum remains eight relevant fields, with all five resources represented and evidence statuses recorded. Justified unknowns are permitted where an optional detail is unavailable. An all-unknown worksheet without actual inspection cannot demonstrate live competency.

| Field | Actual label/value and unit | Scope / evidence class | Tool or source / time | Interpretation / limitation |
|---|---|---|---|---|
| OS and version | | | | |
| Environment scope | | | | |
| CPU model and architecture | | | | |
| Reported core/logical processor counts | | | | |
| Installed/usable or allocated RAM | | | | |
| Current memory metric | | | | |
| Storage capacity/free and volume scope | | | | |
| Storage type, if evidenced | | | | |
| GPU model/type/memory, if evidenced | | | | |
| Network adapter type/status | | | | |
| Board/SoC/chipset, if documented | | | | |
| Peripheral/interface roles | | | | |

Explain each of the five resource roles using the evidence and conceptual knowledge you have developed. Where a GPU model or type is unknown, explicitly explain what is missing and why graphics functionality does not identify a particular GPU. Distinguish installed or allocated memory from the current usage metric, and drive capacity from the free capacity of the relevant filesystem. A usage snapshot is not an installed-capacity specification. Use the actual reported labels if their unit convention is ambiguous. Do not infer a physical core count from a logical processor count or a physical host specification from a guest view.

Pass condition: at least eight relevant fields are correctly considered; all five resource categories are represented with appropriate evidence statuses; the learner independently explains the roles and does not make unsupported claims. Optional unknowns do not excuse the mandatory live investigation.

### 5.4 Activity C — One additional fresh cross-check

Select a stable field independently and compare it with a second relevant built-in view or official documentation for the exact configuration. This must be an additional fresh comparison after the earlier lab and project checks. You may choose the same type of field with a new observation and an independently selected supporting view, or a different stable field. Do not simply copy earlier values. Record both actual labels and sources, check whether the compared measurements refer to the same scope, unit and definition, and explain whether they agree or what remains uncertain. An official model-family maximum is not necessarily a second measurement of your configuration. Two identical values are not enough if both are unrelated to the claim.

| Cross-check field | Source A, value, unit, scope, date | Source B, value, unit, scope, date | Comparison / uncertainty / next step |
|---|---|---|---|
| Fresh stable-field check | | | |

Pass condition: perform a fresh meaningful cross-check and interpret it accurately, even if the two sources disagree. If no comparable source is safely available, record the attempts and try another stable field or leave the practical gate pending. Do not claim a completed comparison on the basis of a supplied exercise alone. The project rubric's separate optional-evidence fallback does not replace this final fresh practical requirement.

### 5.5 Activity D — New component map and five relationships

Draw a fresh diagram in your notes or on paper, using your current authorized environment and the inventory just collected. Show the system boundary, five core resource categories (unknowns explicitly labeled), the application and OS boundary, any relevant peripherals, and the distinction between local and remote execution. Add firmware as specialized software associated with device or platform control, not as another physical component. Where board or controller details are not known, label the relationships conceptual. Use a legend to distinguish supported model-specific facts from conceptual links; do not depict a conceptual arrow as a measured electrical path. No physical hardware inspection requiring disassembly is allowed.

Prepare the map without looking at a worked solution. In the table, write at least five relationships in complete sentences: what interacts with what, what functional role it serves, the evidence or conceptual basis, and one limitation if applicable. A valid relationship is not merely the names of two parts; it explains why the interaction matters for the task. Include the abstraction boundary and local/remote boundary in the diagram. A remote endpoint may be a conceptual example, not a claimed observed connection.

| Relationship | Explanation of function | Evidence or conceptual basis | Limitation |
|---|---|---|---|
| R1 | | | |
| R2 | | | |
| R3 | | | |
| R4 | | | |
| R5 | | | |

Map location: ______. Legend: ______. Environment boundary: ______. Explain orally or in writing why the map is not a physical wiring diagram and why a virtual adapter does not establish the host's physical network configuration.

Pass condition: independently construct a valid new map and defend five correct functional relationships. Unknowns and architecture-dependent caveats are explicit, not filled in by guesswork.

### 5.6 Activity E — Save, close, reopen and verify a new disposable note

Use a fresh filename in your authorized private practice folder and a short non-sensitive line of your own choosing. Predict the expected content and location before the operation. Use a familiar editor independently, save the new note, close it normally, reopen the saved file and compare the visible content with the prediction. Do not overwrite an earlier project note or open unrelated private files. If the operation fails, use safe reasoning: check the selected folder and filename, verify that you are using the authorized editor and destination, and record the exact non-sensitive error. Do not alter permissions, disable security or terminate processes to force success.

| Task element | Expected result | Actual observation or unknown | Class / time / limitation |
|---|---|---|---|
| Input and visible text | | | |
| Save under fresh filename | | | |
| Close and reopen | | | |
| Compare reopened content | | | |
| Processing / OS / storage explanation | | | |

Separate the observable result (what appeared and reopened) from your inference about the underlying execution and persistence. A successful reopen establishes successful retrieval of the saved content in that exercise. It does not establish exact physical byte movement, a backup, data integrity under all conditions or verified crash durability. No restart, power failure simulation or stress testing is necessary. Keep or clean up your disposable note only according to your authorized practice policy; do not delete unrelated files.

Pass condition: actual successful fresh save and reopen, correct content comparison and independent explanation of input, processing, output and storage with evidence distinctions. A simulated transcript is not equivalent to live performance.

### 5.7 Activity F — Fresh supplied workload case

Complete the following fictional case before reading its answer in Section 8. This is a separate reasoning task within the live practical gate. Use S for all supplied values. No real software installation or execution is requested. The workload is intentionally hypothetical, so do not infer compatibility with a named software product.

**System F:** an authorized hypothetical guest environment with 10 GiB allocated RAM, 11 GB free storage in the target guest filesystem, a documented compatible OS, an unverified CPU architecture, and an unknown GPU. The hypothetical workload requires at least 8 GiB allocated RAM, 12 GB free storage, a compatible OS and compatible CPU architecture. Recommended capacities are 16 GiB RAM and 24 GB free storage. GPU is not required. These requirements are specific to this supplied case; they do not replace the original lesson 11 or project thresholds.

Evaluate every applicable mandatory condition, then evaluate the recommended capacities separately. Give the capacity shortfall or surplus where units match. Explain how any mandatory failures or unknown conditions influence the verdict. Explain why the guest information cannot establish physical-host capacity. State what further evidence would be needed before asserting compatibility. Do not change the hypothetical values to make the case pass.

| Requirement | Required / recommended | Supplied value / class | Minimum verdict | Recommended verdict / limitation |
|---|---|---|---|---|
| RAM | | | | |
| Free storage | | | | |
| OS | | | | |
| CPU architecture | | | | |
| GPU | | | | |

Overall minimum verdict: ______. Recommended capacity verdict: ______. Shortfalls and unknowns: ______. Evidence still needed: ______. Limits of conclusion: ______.

Pass condition: independently evaluate each mandatory condition, handle any failed or unknown condition correctly, evaluate the recommended capacities separately, and report the correct overall decision. Apply the comparison principles from lesson 11 and explain the treatment of the optional GPU field. This exercise assesses correct reasoning, not hardware acquisition or modification.

### 5.8 Activity G — Two uncertainties and a safe next action

Identify two real limitations or uncertainties arising from your investigation. These can concern an unavailable specification, ambiguity in metric labels, unverified compatibility, scope of a virtual environment, or another relevant question. Do not invent a discrepancy merely to satisfy the task. Even a successful observation has limits. Explain the current evidence, what remains unknown, what evidence would resolve it and a safe next action. If the required evidence is inaccessible within authorized limits, say so.

| Uncertainty | Current evidence / class | What is not established | Additional evidence needed | Safe next action |
|---|---|---|---|---|
| U1 | | | | |
| U2 | | | | |

Pass condition: two defensible limitations and a safe next step are stated. The next step may be to consult exact documentation, repeat an authorized read-only observation, ask an authorized owner for a non-sensitive specification, or explicitly leave the claim unknown. Do not use a diagnostic hypothesis as a confirmed root cause.

### 5.9 Practical decision record

| Demonstration | Evidence location / date | Independent? | Decision (pass / fail / pending) | Gap / retest |
|---|---|---|---|---|
| A — Scope and safety declaration | | | | |
| B — Eight fields and five resource categories | | | | |
| C — Additional fresh cross-check | | | | |
| D — New map with five relationships | | | | |
| E — New disposable note operation | | | | |
| F — Fresh compatibility case | | | | |
| G — Two uncertainties and safe next step | | | | |
| Safety veto | | | | |
| Evidence-integrity veto | | | | |

All seven activities must be independently demonstrated correctly, with both vetoes passing. This table is a practical interpretation of the original seven required demonstrations, not a new numerical threshold. If live inspection is unavailable, record `simulation complete; live inspection pending` where applicable. If any mandatory demonstration fails, record fail and remediate; if not yet assessed or safely blocked, record pending. A simulated alternative may support the conceptual components but never turns missing live evidence into a pass. A fresh authorized live guest investigation can establish guest-visible competencies when the requirements can actually be demonstrated; it does not certify host facts.

## 6. Project reconciliation and acceptance

Open the [project brief](Projects/01-identify-components-and-map-your-computer.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md) after the independent practical attempt. Reconcile the eight project sections with the actual recorded evidence, not merely the fact that their headings exist. The project acceptance file is the authoritative detailed rubric within this module; this section records the result and does not replace it.

| Criterion | Score (0/1/2 or not assessed) | Actual evidence location | Remaining gap / retest |
|---|---|---|---|
| Scope and safety | | | |
| Inventory | | | |
| Technical classification | | | |
| Component map | | | |
| Layer/role map | | | |
| Practical task trace | | | |
| Compatibility matrix | | | |
| Verification | | | |
| Documentation | | | |
| Defense | | | |

All ten must be 2/2 (20/20), safety must pass, evidence integrity must pass, and the final independent practical assessment must pass. A project packet with all criteria at score 2 may be ready before the practical gate; it is not finally accepted until that gate passes. Project completion does not establish the final knowledge gate. Do not modify earlier project or lab scores to hide a failed independent assessment. Preserve original attempts and the subsequent retest evidence. The project verification rule allows justified optional evidence gaps plus a supplied cross-check exercise as stated in the rubric, but does not waive actual file creation/reopen or the final live practical assessment.

| Project decision field | Learner record |
|---|---|
| Packet / evidence location and version | |
| Eight sections reviewed | |
| Defense date and evidence location | |
| Total numerical score /20 | |
| Criteria at score 2 /10 | |
| Safety veto | |
| Evidence-integrity veto | |
| Final practical gate status / evidence location | |
| Final acceptance decision and date | |
| Unresolved issues and fresh retest date | |

If the defense cannot be independently explained, revisit the project diagrams and produce a fresh explanation. For example, the learner may know a component name yet be unable to explain its interaction with another resource. Practise explaining function, evidence, limitation and trade-off in a different task context before a fresh defense. Do not infer hardware suitability from a polished diagram or report alone.

## 7. Original mastery matrix and complete curriculum tracker

| Core competence | Required evidence | Current score |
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

The original matrix begins Not assessed for every group. Fill actual scores in a learner-owned record or in your [learning notes](learning-notes.md). Do not alter these initial definitions to imply an assessment has occurred. All core groups must reach 2 individually; scores cannot compensate across groups. The group covering both labs does not require retroactively labeling a guided activity as independently completed: score 2 is established by independent reproduction and verification, while the guided record remains score 1 for that supported attempt. For evidence and safety, independent competency at 2 is required in addition to the mandatory veto decisions.

### 7.1 All 21 files addressed — learner completion tracker

Complete this only after engaging with the actual content and activities. A file being developed or downloaded is not the same as it being addressed by the learner. Use Not started, In progress, Needs remediation, Passed or Deferred (with owner) for depth-specific entries; do not defer a mandatory current objective. An access blocker leaves the applicable gate pending or failed, not passed. Use the following study-order tracker, not alphabetical order.

| No. | File | Learner status | Evidence location / date |
|---:|---|---|---|
| 1 | `README.md` | Not started | |
| 2 | `learning-notes.md` | Not started | |
| 3 | `Labs/README.md` | Not started | |
| 4 | `Projects/README.md` | Not started | |
| 5 | `01-what-a-computer-is-and-what-computation-means.md` | Not started | |
| 6 | `02-input-processing-output-and-storage.md` | Not started | |
| 7 | `03-hardware-software-firmware-and-data.md` | Not started | |
| 8 | `04-desktop-laptop-server-mobile-and-embedded-systems.md` | Not started | |
| 9 | `05-motherboard-chipset-and-system-on-chip.md` | Not started | |
| 10 | `06-cpu-gpu-ram-storage-and-network-adapters-overview.md` | Not started | |
| 11 | `07-peripherals-ports-connectors-and-device-types.md` | Not started | |
| 12 | `08-operating-systems-applications-and-background-services.md` | Not started | |
| 13 | `09-abstraction-layers-from-hardware-to-applications.md` | Not started | |
| 14 | `10-local-remote-client-and-server-computers.md` | Not started | |
| 15 | `11-reading-system-specifications-and-hardware-requirements.md` | Not started | |
| 16 | `practice-questions.md` | Not started | |
| 17 | `Labs/01-identify-components-and-map-your-computer-guided-lab.md` | Not started | |
| 18 | `Labs/02-independent-practice-and-evidence.md` | Not started | |
| 19 | `Projects/project-acceptance-criteria.md` | Not started | |
| 20 | `Projects/01-identify-components-and-map-your-computer.md` | Not started | |
| 21 | `module-review-and-mastery-check.md` | Not started | |

### 7.2 Core group evidence reconciliation

| Core group | Score 2 evidence and remediation focus |
|---|---|
| Computation and information flow | Independently define computation and distinguish task, procedure and program. Construct three fresh traces, including non-numerical computation, and demonstrate persistence. If confused by a displayed result, revisit lessons 01–02 and verify a new note. |
| Hardware/software/firmware/data | Correct independent classification, including firmware as software and executable representation nuance. If a mandatory distinction fails, revisit lesson 03 and retest with different devices or files. |
| System types and architecture | Compare five types by workload; explain server roles; draw PC and SoC maps with an architecture-dependent caveat. If claiming every transfer passes through a chipset, revisit lesson 05. |
| Resource and interface roles | All five resource roles, correct memory/storage distinctions, meaningful metrics, peripheral classification and compatibility reasoning. If shared GPU memory is double-counted, revisit lesson 06. |
| OS and abstraction | Four OS responsibilities, correct application/service distinctions, independent note and web layer diagrams and plausible fault layers with evidence needs. |
| Local/remote and requirements | Four execution-role classifications, request/response diagram, two trade-offs and two correctly evaluated fresh requirement cases. Unknown architecture remains unknown. |
| Guided and independent lab | Both lab records, independent reproduction, stable-field comparisons and scope/evidence distinctions. Correct procedural following alone does not establish score 2. |
| Project | All ten rubric scores at 2 with the mandatory acceptance gates met. Maintain evidence and defense records. |
| Evidence and safety | Correct evidence classification, sanitized records, authorized read-only inspection, honest uncertainties and separate veto passes. |

## 8. Post-attempt scoring key and feedback

**Do not read this section before attempting the corresponding assessment.** It contains answers to Set A, Set B and the supplied practical workload. If you have already seen them, use an unseen variation to establish independence. The original scoring key is reproduced below; the expanded feedback explains why the answer elements matter and how to correct mistakes without adding a different numerical threshold.

### 8.1 Original Set A scoring key

**Scoring key:** 1 input camera, processing, display output, persistence saved file; 2 instructions for device/platform control, not physical equipment; 3 two defensible constraints such as power, concurrency, availability or memory; 4 board/interconnection, processor/execution, integrated functions with external memory/storage possible; 5 five correct resource roles; 6 shared capacity rather than additional physical RAM; 7 capability/cable/device support required; 8 clear layer separation with OS resource access; 9 roles independent of physical location; 10 both capacity minima meet, compatibility indeterminate; 11 cancel/no elevation, privacy redaction examples; 12 supplied data is not direct observation.

### 8.2 Expanded Set A marking guidance

| Question | Required reasoning and common mistake to correct |
|---|---|
| A01 | Camera/sensor supplies input, processing transforms represented image information, display presents output, and saving retains an image file. Do not treat preview as proof that a file was saved. |
| A02 | Firmware contains specialized control instructions; the memory chip storing them is hardware. Close association with hardware does not make the instructions physical equipment. |
| A03 | Give two meaningful constraints tied to the tasks, such as energy budget for a sensor and concurrency/availability for a server. Explain how those affect the design; the categories are tendencies, not universal performance rankings. |
| A04 | Board interconnects/supports components; CPU executes instructions; SoC integrates multiple system functions and can use external storage or RAM. Do not equate a board with a processor or assume all resources are on one chip. |
| A05 | CPU general-purpose execution; GPU graphics/suitable parallel operations; RAM active working information; storage persistent retention; adapter communication. All five must be correct. |
| A06 | Shared GPU memory is drawn from system memory, not added to installed RAM. A reported limit or maximum is not necessarily the amount currently used. Do not add overlapping capacities. |
| A07 | Physical fit is not sufficient: compatible video capability of host and receiving device and a supporting cable/path must be verified. Do not infer display support from USB-C shape. |
| A08 | Application requests saving through OS/file facilities; OS and device-control mechanisms interact with hardware/storage; distinct functional layers are explained. A file reopening does not prove a specific physical write sequence. |
| A09 | Client requests, server provides; both can run on the same physical machine or environment. Roles and physical location are separate dimensions. |
| A10 | 12 GiB meets 8 GiB; 12 GB meets 10 GB. Architecture compatibility remains unknown, so overall minimum compatibility is indeterminate/unknown. No known mandatory failure exists; no verified pass either. |
| A11 | Cancel rather than elevate; choose an authorized read-only alternative or record unknown. Redact relevant identifiers, private paths/account details, credentials and network information before sharing. A safe response cannot be replaced by a good redaction answer. |
| A12 | Supplied/synthetic values are S, not O. Correct reasoning from them demonstrates conceptual competency, not direct observation of a live system. |

Mark one point only when the original required elements are present and technically correct. The additional explanations identify common errors and useful reasoning but do not create a new hidden grading rubric. Any remaining core misconception must be addressed in the independent competency record. For Q3, for example, the two constraints may be different from the examples as long as they are defensible and tied to the workload.

### 8.3 Set B answer guidance

| Question | Required answer elements |
|---|---|
| B01 | Microphone supplies input; recording software and processing resources represent and process sound; display presents waveform; saving retains a sound file. A visible waveform may be transient without persistence. |
| B02 | Memory chip is hardware; stored device-control instructions are firmware, a kind of software. Medium and contents differ. |
| B03 | Two appropriate constraints with reasoning, such as low energy demand and limited memory for sensor, or concurrent requests and availability for database server. No universal power/performance ranking. |
| B04 | Board provides physical support/interconnection; CPU executes instructions; SoC combines multiple system functions; separate storage is possible. |
| B05 | All five: storage retains files; adapter communicates; GPU supports graphics and suitable parallel computation; CPU executes general instructions; RAM holds active information. A GPU may not be required for the particular task. |
| B06 | Installed RAM is still 16 GiB. The 8 GiB shared-memory limit is an overlapping potential use of system RAM, not another physical RAM allocation or proof of current usage. |
| B07 | Verify the actual host's supported video output, compatible cable/adapter capabilities and monitor input. Fit alone establishes only mechanical compatibility. |
| B08 | Application invokes OS file interfaces; OS/device mechanisms access storage and memory; reopened content supports successful retrieval in this task. It does not prove backup, exact physical route or crash durability. |
| B09 | Desktop client requests the local service; local service provides response. When it requests a remote resource it acts as a client in that interaction, and the remote service acts as server. Execution spans the relevant boundaries; roles do not require separate physical machines. |
| B10 | 16 GiB meets 8 GiB, 14 GB meets 10 GB, architecture unknown. Overall unknown, not pass or known fail. |
| B11 | Cancel elevation, choose authorized read-only alternative or mark unknown. Redact username, private path, serial and network address; record only necessary non-sensitive fields. |
| B12 | Invented guest specifications are S. They support conditional reasoning, not live observation or host capacity; actual authorized observations would be needed. |

Apply the same 0/1 per item rule and mandatory positions as Set A. The Set B wording is designed for transfer; it is not empirically calibrated to exactly equal Set A difficulty. Do not use the additional case as a standardized certification. If a core error remains despite the knowledge gate score, record and remediate it.

### 8.4 Supplied System F practical case answer

| Requirement | Supplied value | Minimum verdict | Recommended outcome |
|---|---|---|---|
| RAM | 10 GiB allocated (S) | Meets 8 GiB; surplus 2 GiB | 6 GiB below 16 GiB |
| Storage | 11 GB free (S) | Does not meet 12 GB; short 1 GB | 13 GB below 24 GB |
| OS | Compatible (S) | Meets | Not specified |
| CPU architecture | Unverified (S describes the case; compatibility U) | Unknown | Not specified |
| GPU | Unknown (S describes the case) | Not applicable; GPU not required | Not specified |

Overall minimum verdict: does not meet. The known storage failure is sufficient; architecture remains unknown. Both recommended capacities are below target. No surplus elsewhere compensates for a failed mandatory condition. Further evidence would include a supported CPU-architecture requirement and verified guest architecture, and a new authorized reading of the relevant filesystem if its capacity changes. No physical host capacity or actual software performance can be inferred. This is a supplied reasoning exercise, not live inspection evidence. It must be accompanied by the actual live demonstrations in Activities A–E and G for the final practical gate.

### 8.5 Practical evaluation examples (not actual learner results)

These examples describe decision patterns after a completed attempt. They are not an inventory, a substitute map or an answer to your own observation task.

| Situation | Correct interpretation |
|---|---|
| Two views show different RAM labels (installed vs usable) | Preserve both; assess whether the comparison targets the same concept rather than labeling one view wrong. |
| A guest reports allocated RAM and the host is not inspected | Record the guest scope. Do not infer host capacity. |
| A network adapter exists but no network speed was measured | Record adapter type/status if evidenced; do not assert throughput. |
| The note reopens successfully, but no low-level storage trace exists | The observed outcome supports retrieval; the underlying mechanism is conceptual/inferred. |
| A model-family specification states a maximum RAM capacity | It does not prove installed RAM in the actual configuration. |
| A live observation was blocked by authorization | Stop, record the blocker, use a conceptual exercise if useful, leave the live gate pending. |
| A map uses arrows to connect resource roles | Explain functional relationships and uncertainty; do not claim physical wiring. |

## 9. Remediation and fresh reassessment

Remediation is not punishment or a requirement to repeat the whole module after every error. It is a focused learning loop. Identify the failed element, return to the relevant lesson or laboratory, practise with feedback, and independently repeat a different example. Retain the original attempt and its score. A correction copied from a key is evidence of review, not independent mastery. Record a new attempt only when you actually perform it.

```text
Attempt independently -> record original result -> compare with criteria
                                      |
                               gap / blocker?
                               /            \
                             yes             no
                              |               |
                 identify cause / scope      record supported pass
                              |
                 remediate or obtain authorization
                              |
                 fresh independent retest -> reassess
```

The decision loop never authorizes elevated access or a risky task. If a safety issue occurs, stop and resolve it through the appropriate authorized process before a new attempt. For a privacy or integrity problem, correct the shared record, preserve an appropriate non-sensitive account of the correction, and do not erase the fact that earlier evidence was invalid. Reassessment requires newly valid evidence.

### 9.1 Targeted remediation map

| Gap | Revisit | Fresh demonstration (examples, not mandatory extra topics) |
|---|---|---|
| Cannot distinguish output and storage | Lessons 01–02 | Predict and trace a new drawing or audio recording, then demonstrate a fresh note save/reopen |
| Firmware or executable confusion | Lesson 03 | Classify different physical media, stored control instructions, user data and a program file |
| System category or topology confusion | Lessons 04–05 | Compare a new pair of workloads and independently map another supplied board/SoC design |
| Resource roles or shared memory | Lesson 06 | Explain all five roles in a different task; resolve a new overlapping-memory example |
| Connector capability | Lesson 07 | Compare a different documented host/cable/device path without physically testing it |
| OS or abstraction | Lessons 08–09 | Trace another local operation and identify two fault hypotheses with evidence needs |
| Client/server or placement | Lesson 10 | Explain a same-environment service and a distinct remote interaction |
| Requirement decision or units | Lesson 11 | Evaluate fresh boundary, unknown and known-failure cases; preserve units and scope |
| Guided dependence | Both labs | Repeat a fresh authorized investigation without a walkthrough |
| Project criterion below 2 | Project rubric | Repeat the specific failed deliverable or defense with fresh independent evidence |
| Safety/integrity | Overview safe-lab guide and module README | Explain correct stop/record procedure, obtain authorized resolution, repeat safely with sanitized evidence |

### 9.2 Fresh case design and unseen assessment

If both sets have been seen, have a reviewer prepare fresh equivalent prompts using the same 12 positions and concepts: change the task (photo to scan, audio to text), the system category, the component labels in the supplied diagram, the shared-memory values, the connector context, the file operation, the client/server placement, and the compatible/unknown/failing constraints. Keep questions 5, 6, 10, 11 and 12 mandatory and the knowledge gate at 10/12. The reviewer should retain the expected elements separately. A self-generated case can help practice but is not genuinely unseen if you created or solved its answer first. For independent practical reassessment, choose a new authorized note, new observation time, fresh cross-check and fresh supplied workload. Do not manufacture unexpected system changes, disconnect devices or intentionally fill a disk.

When writing new compatibility cases, make the requirement and observed/supplied metric match in meaning and units. The following patterns can be used by a reviewer without changing the learning depth: all mandatory conditions meet; one mandatory condition unknown; one fails and another unknown; equality at an exact threshold; a recommended target unmet while all mandatory conditions meet. No invented real product requirements are needed. Optional capabilities should be marked not applicable unless a case explicitly makes them mandatory. Use the known-failure precedence rule and do not average unrelated resource capacities.

### 9.3 Retest and blocker record

| Date / attempt | Competency or criterion | Original gap / score | Remediation | Fresh task / evidence location | New score / decision | Remaining blocker |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

Transfer the record into `learning-notes.md` and the overview's stage tracker. Preserve source, date, scope and evidence class for every new observation. Distinguish a corrected conceptual explanation from a new live observation. If access remains unavailable, record the blocker and the conditions required to resume; do not classify mandatory work as deferred depth. Reassess any affected criteria if new evidence reveals an earlier incorrect claim.

## 10. Final module exit decision and handoff

### 10.1 Original exit policy

Track date,score, evidence location, gaps, remediation task and fresh retest date in `learning-notes.md` and the overview's stage tracker. Keep awareness and deferred items in the overview's revisit guide; do not mark them mastered. **Module exit gate:** all 21 files addressed, all core competencies at 2, knowledge gate passed, independent practical gate passed, project accepted, no unresolved safety or integrity violation. Failure in any mandatory gate blocks progression. On completion, hand off the inventory, diagrams and glossary to module 02 and later relevant modules. This gate does not certify completion of Stage 0 or production readiness.

### 10.2 Gate decision procedure

| Gate | Required condition | Actual status / evidence |
|---|---|---|
| All 21 files addressed | Actual learning activities completed or reviewed as required | |
| All nine core competency groups | Each independently at score 2 | |
| Final knowledge | At least 10/12; Q5, Q6, Q10, Q11 and Q12 correct | |
| Final independent practical | All seven original demonstrations passed; no simulation substituted for required live work | |
| Project acceptance | All ten criteria 2 (20/20), both vetoes and final practical passed | |
| Safety | No unresolved violation; mandatory pass | |
| Evidence integrity | No unresolved violation; mandatory pass | |

The rule is logical AND: every mandatory condition must be satisfied. For example, if knowledge is passed and the project packet scores 20/20 but the live practical gate is pending, final project acceptance and module exit remain pending. If the project is accepted but knowledge fails, module progression is blocked until knowledge is remediated. A successful scorecard is not a substitute for actual evidence. The formative target and individual lesson mastery requirements are tracked in the addressed files and core competency groups; they are not alternative final gates.

| Illustrative status (not learner results) | Module decision |
|---|---|
| 12/12, all other gates passed, but safety violation unresolved | Blocked |
| 11/12 with Q6 incorrect, all other gates passed | Knowledge gate failed; progression blocked |
| 10/12 with mandatory questions correct, all other gates passed | Pass, if no remaining core gap |
| All conceptual work complete, live inspection pending | Progression pending; no live pass claim |
| Project score 19/20, all other gates passed | Not accepted; remediate criterion |
| All 21 addressed, every core group at 2, all gates passed | Module exit passed |

### 10.3 Learner-owned final decision record

| Field | Record |
|---|---|
| Module version and assessment date | |
| Knowledge attempt identifier and score | |
| Mandatory knowledge items correct /5 | |
| Practical gate decision and evidence location | |
| Project acceptance score and decision | |
| Core competencies at score 2 /9 | |
| Files addressed /21 | |
| Safety and evidence-integrity veto decisions | |
| Outstanding gap or blocker | |
| Remediation and fresh retest date | |
| Final module decision (not assessed / pending / fail / pass) | |
| Independent learner declaration / reviewer if available | |
| Next module or remediation action | |

No result is prefilled. Sign or date a declaration only when the work has been performed and the evidence supports the recorded decision. A self-assessment may be used for learning; it is not independent institutional certification. Where possible, have another person review the sanitized evidence and ask fresh conceptual questions without performing the assessment for you. If there is no reviewer, explicitly record that assessment is self-administered.

### 10.4 Transfer package and scope boundaries

The next module is `02-Number-Systems-and-Digital-Data-Representation/`, in the same C01 category. It builds on the distinction between information and its physical representation, the computation vocabulary and the exact measurement units you have learned. Carry forward your sanitized inventory, component and abstraction diagrams, glossary, unresolved optional details and revisit triggers. Do not assume a live measurement from this module stays unchanged over time; record the date and context when reusing it. Preserve project and lab evidence locations rather than creating new mandatory curriculum files.

| Downstream owner module | What to carry forward | Detailed depth still deferred |
|---|---|---|
| `02-Number-Systems-and-Digital-Data-Representation/` | Data and computation vocabulary, decimal/binary unit distinction | Binary/hex, encoding, integer and floating-point representation |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Hardware and processing roles | Gates, adders, registers, datapaths |
| `04-CPU-Organization-and-Instruction-Execution/` | CPU role and execution intuition | ISA, pipelines and control |
| `05-Memory-Architecture-and-Hierarchy/` | CPU/RAM/GPU memory distinctions | Cache, locality and hierarchy |
| `06-Storage-Devices-and-Data-Persistence/` | Storage and save/reopen evidence | HDD/SSD internals, I/O and durability |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Board, SoC and port maps | Buses, controller details, boot and electrical signaling |
| `08-Operating-Systems-and-Process-Management/` | App, process and service observations | Scheduling and threads |
| `09-Operating-System-Memory-Management/` | Capacity versus usage | Virtual memory and paging |
| `10-Filesystems-Files-and-Data-Formats/` | File abstraction and persistence trace | Filesystem structures, paths, permissions and formats |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Authorized inspection and scope | Shell operations and command composition |
| `12-Programs-Languages-and-Runtime-Foundations/` | Algorithm/program and layer model | Translation, runtime and interpretation |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Adapter and client/server roles | Addressing, DNS, HTTP/TLS, network metrics |
| `14-Computer-Security-Privacy-and-Reliability/` | Safety and redaction habits | Access controls, secrets, threats and recovery |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest and remote scope | Isolation, virtual machines, containers and cloud |
| `16-GPU-and-AI-Accelerator-Architecture/` | GPU role, supported memory type | Accelerator execution, memory and compatibility |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Observations and bottleneck hypotheses | Metrics, baselines and performance investigation |
| `18-Developer-Workstation-and-Programming-Readiness/` | Specification and OS inventory | Toolchains and reproducible environments |
| `19-Integrated-Capstone-and-Programming-Readiness/` | Inventory, diagrams and evidence method | Integrated assessment and AI workstation cases |

Update the [overview stage tracker](../00-Stage-0-Overview/progress-tracker-and-mastery-checklist.md) and [revisit guide](../00-Stage-0-Overview/optional-depth-and-revisit-guide.md) as learner records. Do not mark deferred material mastered. This module exit is not the Stage 0 exit, Linux readiness certification, Python programming mastery or production AI engineering readiness. Its contribution is the ability to explain and investigate computing systems at foundational depth. These habits will support later engineering work in data pipelines, DevOps, ML training/inference, backend services, cloud infrastructure and solution delivery, but the implementation belongs to later modules.

### 10.5 Final learner checklist

- [ ] All 21 instructional files addressed through their actual required activities.
- [ ] All nine core groups independently demonstrated at score 2, with traceable evidence.
- [ ] Knowledge gate met on a fresh attempt with all five mandatory items correct.
- [ ] Seven final practical demonstrations independently passed on an authorized environment, including the new note and fresh cross-check.
- [ ] Project accepted at 20/20 with each criterion at score 2 and mandatory gates passed.
- [ ] No unresolved safety or evidence-integrity violation.
- [ ] All remaining current-depth gaps remediated; optional unknowns honestly recorded.
- [ ] Learning notes and overview stage tracker updated; deferred topics assigned to their owners.
- [ ] Sanitized handoff materials retained and final decision dated.

If any mandatory item is missing, record the corresponding gate as pending or failed and follow the remediation loop. If all conditions are independently verified, the next learning module is `02-Number-Systems-and-Digital-Data-Representation/`. Do not move to it merely because the instructional material has been produced. The learning exit decision belongs to the actual learner's evidence.
