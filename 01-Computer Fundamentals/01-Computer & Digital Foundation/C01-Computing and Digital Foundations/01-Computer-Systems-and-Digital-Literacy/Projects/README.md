# Projects — Computer Systems and Digital Literacy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Location:** `Projects/README.md`  
**Instructional version:** 1.0 | Beginner | Local-first

## 1. Purpose and learning objectives

Welcome to the project directory. Read this guide during module orientation, before studying the numbered lessons, and return to it before starting Session F. You are preparing to investigate a computer, document what you can establish about it and explain how its parts work together. You are not being asked to assemble a computer, develop a software application or deploy an AI system.

The project, **Identify Components and Map Your Computer**, integrates the eleven theoretical lessons and both laboratory investigations into a self-contained, reviewable engineering deliverable. A reviewer should be able to understand the system's functional architecture, the origin of its reported specifications and the reasoning behind a compatibility judgment without seeing private device identifiers or relying on unsupported assumptions.

A deliverable is a concrete result that can be inspected. Here it is a written evidence packet: structured tables, conceptual diagrams, a small reproducible task trace, a requirement comparison and a defense. The project is important because technical decisions depend on knowing what a system can do, what is actually known about it and what still needs verification. A diagram alone does not prove that the physical machine is wired as drawn, and a list of specifications does not prove that a workload performs well.

By the time you are ready to begin project work, you should independently be able to:

1. Locate the project brief, acceptance criteria, both labs and learning notes by their exact paths.
2. Explain how guided learning, independent investigation and assessed project evidence differ.
3. Identify the prerequisites, permitted environment and prohibited actions.
4. Describe the eight required deliverable sections and the evidence needed for each.
5. Distinguish direct observation, documentation, inference, supplied evidence and unknown information.
6. Explain how project acceptance, safety, evidence integrity and the final practical gate interact.
7. Plan a reproducible project within the existing directory tree, without inventing implementation evidence or new mandatory files.

This README teaches how to prepare and navigate the project. Actual execution instructions belong to the project brief; detailed scoring decisions belong to the acceptance file. Do not mark the project complete merely because you can explain this guide.

## 2. Directory navigation and responsibilities

```text
01-Computer-Systems-and-Digital-Literacy/
├── README.md
├── learning-notes.md
├── Labs/
│   ├── README.md
│   ├── 01-identify-components-and-map-your-computer-guided-lab.md
│   └── 02-independent-practice-and-evidence.md
├── Projects/
│   ├── README.md                              <-- you are here
│   ├── 01-identify-components-and-map-your-computer.md
│   └── project-acceptance-criteria.md
├── practice-questions.md
└── module-review-and-mastery-check.md
```

This is a navigation excerpt, not a replacement for the full 21-entry tree in the module README. Lessons 01–11 are in the module root. There are exactly three project files and only one assessed project in this module. The eight deliverable sections are sections of a report, not eight new files.

| Path relative to this directory | Responsibility | When to use |
|---|---|---|
| `README.md` | Project orientation and learning contract | Now and before Session F |
| [Project brief](01-identify-components-and-map-your-computer.md) | Scope, implementation workflow, deliverable structure and defense | Session F, after entry requirements pass |
| [Project acceptance criteria](project-acceptance-criteria.md) | Detailed rubric, evidence standards and reassessment | Read before project work; apply during review |
| [Module README](../README.md) | Module outcomes, full tree, source register and learning sequence | Throughout |
| [Learning notes](../learning-notes.md) | Learner-owned observations, sources, reflections and retests | Throughout |
| [Lab orientation](../Labs/README.md) | Lab safety and evidence contract | Before either lab |
| [Guided lab](../Labs/01-identify-components-and-map-your-computer-guided-lab.md) | Supported system investigation | Session D |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | Fresh investigation and transfer | Session E |
| [Practice questions](../practice-questions.md) | Formative recall and reasoning | Throughout |
| [Module review](../module-review-and-mastery-check.md) | Final knowledge, practical and mastery checks | Session G |

Some linked files are developed later in the prescribed sequence. If a target is not yet available, record it as planned, not completed, and return when it is available. Do not create substitute files or start the project early to resolve a missing link.

## 3. Learning sequence and project entry gate

```text
Module 00 readiness and safety
        |
        v
Module 01 orientation + lessons 01–11 (Sessions A–C)
        |
        v
Guided lab (D) --> independent lab (E)
        |
        v
Entry checks + read the project acceptance rubric
        |
        v
Assessed project preparation and defense (F)
        |
        v
Final independent practical assessment (G)
        |
        v
Project acceptance + remaining module mastery gates
        |
        v
Module 02, only after the full module exit gate passes
```

The project takes an estimated **2–4 focused hours after both labs**, excluding additional remediation. This is a planning range, not a deadline or industry standard. A completed project packet may be ready for review in Session F while final acceptance remains pending until the final independent practical gate in Session G passes. Do not require final project acceptance before allowing the final practical assessment; that would create a circular dependency.

### 3.1 Before starting the project

Complete the following checks. Mark them only after actual evidence exists. At initial orientation, leave results unfilled.

- [ ] The Stage 0 overview exit gate has passed, including its arithmetic, knowledge, practical and safety requirements.
- [ ] All eleven Module 01 theory lessons have been studied and required learning activities completed.
- [ ] The guided lab is complete, with its required evidence and cross-check.
- [ ] The independent lab is complete, with fresh evidence and appropriate independent competency.
- [ ] The safe, authorized private workspace remains available; safety has passed.
- [ ] No unexplained mandatory conceptual error remains.
- [ ] The project brief and acceptance rubric have been read and understood.
- [ ] You can identify every deliverable, its evidence rules and its acceptance conditions.

If a device is unavailable or permission is insufficient, use supplied examples for conceptual practice and record `simulation complete; live inspection pending` where appropriate. Do not claim the live investigation or entry gate has passed. Do not acquire a new device, install software or bypass a restriction to make a checklist item pass.

### 3.2 Three different kinds of learning evidence

| Activity | Main purpose | Example | What it establishes |
|---|---|---|---|
| Guided learning exercise | Learn a procedure with support | Follow the guided lab to locate an installed-memory field | Can follow the procedure; not independent mastery by itself |
| Independently reproduced observation | Demonstrate transfer on authorized inputs | Choose a read-only view without procedural prompts and record the memory field again with its scope | Independent observation and reasoning for the specific task |
| Project acceptance claim | Integrate and defend all required evidence against a rubric | Submit an inventory, diagrams, compatibility matrix and verification records and satisfy every criterion and veto | Acceptance of this introductory project only, once all gates pass |

One observed field cannot establish an entire project. For example, correctly reading installed RAM does not prove that you understand CPU/GPU roles, can classify peripherals, or can compare a workload's requirements. Conversely, a good theoretical explanation does not prove a physical observation was performed. Each claim must be supported by evidence suited to the claim.

You may reuse the guided and independent lab records where appropriate. Clearly identify the original record, its date and scope, and verify key claims independently. Do not copy a guided answer and relabel it as a fresh independent result. The project requires independently repeating two observations and documenting discrepancies or limitations.

## 4. Minimum environment, boundaries and safety

Use one authorized Windows, macOS or Linux system, its existing system-information facilities, a built-in text editor or existing Markdown editor, and your private practice workspace. Paper or plain-text diagrams are sufficient. Use the platform selected in the lab orientation; no three-platform demonstration is required. The project is local-first. Internet access may be useful for reading documentation but is not required for live observation of local information. If a reference cannot be reached, document the gap instead of inventing a source.

### 4.1 What you may do

- Inspect non-sensitive specification fields using authorized built-in tools without elevation.
- Read official documentation for the exact OS, tool or device configuration.
- Create a fresh disposable text note in the authorized practice folder, save it, close it normally and reopen it.
- Observe the practice application's ordinary behavior without altering unrelated processes.
- Record sanitized findings and compare them with supplied hypothetical requirements.
- Draw functional diagrams and explain architecture-dependent uncertainty.

Read-only investigation refers to system inspection; creating a new disposable note and maintaining your report are deliberate, limited writes inside the authorized workspace. A practice folder is a safety convention, not a security isolation boundary.

### 4.2 What you must not do

No administrator/root escalation, BIOS/UEFI changes, firmware updates, driver changes, physical disassembly, electrical probing, disk formatting/partitioning, deliberate resource exhaustion, stress tests, process termination, disabling security controls, unknown removable media, unauthorized network scanning or remote access, production investigation, unnecessary installations, hardware upgrades, paid services or GPU training. No actual security audit or benchmark is required or claimed.

If a tool requests elevated permissions, cancel it and choose an authorized alternative or mark the field unknown. If the system is managed by a school, employer or another owner, follow their policy. Never assume that physical access grants permission to change the system.

### 4.3 Check the environment boundary

A physical host and a virtual guest are not necessarily reporting the same resource totals. A virtual machine can expose allocated memory, virtual disks and virtual network interfaces. A WSL session is not a complete inventory of its Windows host; WSL versions also differ in architecture. Record the context as physical host, virtual guest, WSL or unknown, based on available evidence. Do not silently convert a guest-reported value into a physical-host specification.

Use a neutral identifier such as `Lab-A`. Record OS/version, environment scope and observation date. A tool may report total capacity, usable capacity, current usage or available space; keep the exact label and unit. A storage volume's free space does not necessarily describe an entire physical device. Integrated GPU shared memory is not additional installed RAM. If a field is unavailable, retain the uncertainty.

## 5. Evidence and documentation contract

Use the same evidence classes as the labs and learning notes:

| Code | Classification | Appropriate use |
|---|---|---|
| O | Directly observed | A specific field or behavior you observed in an authorized environment |
| D | Documented | A claim supported by relevant authoritative manufacturer or OS documentation |
| I | Inferred | An interpretation of evidence; explain the reasoning and uncertainty |
| S | Supplied/simulated | A provided case or illustrative example; not your own live observation |
| U | Unknown | A value, capability or relationship not currently established |

An observed system-information display is evidence that the tool reported a value. It is not a guarantee that the label describes a physical device, that the value is perfectly accurate or that a workload can use the full capacity. A manufacturer may list several configurations; product-family specifications do not establish the installed configuration. Cross-check using a second authorized view or applicable documentation, and compare scope, units and time before resolving discrepancies.

### 5.1 Worked evidence example (supplied, not actual learner results)

Suppose a hypothetical guest system reports 4 GiB allocated RAM and 30 GB free guest storage. A workload requires at least 8 GiB RAM and 10 GB free storage. RAM does not meet the minimum; storage meets the minimum. If required CPU/OS compatibility has not been checked, mark it unknown. The overall minimum is not met because RAM fails. There is no justification for reporting the physical host's installed RAM from that guest value.

All values in this illustration are S. In a live investigation, an actual recorded tool result may be O, while your explanation of the guest boundary is I or D depending on its support. Keep the raw reported labels in your notes. A gigabyte (GB) is 1,000,000,000 bytes; a gibibyte (GiB) is 1,073,741,824 bytes. Compare like quantities and units; if a displayed label is ambiguous, retain it and document the ambiguity rather than inventing a conversion.

### 5.2 A reusable evidence record

Copy this structure into your existing learning notes or the appropriate project section; repeat it for each significant claim. The reference register in the root README supports technical claims. Fill in the actual source title, section, version/date and URL where relevant; the learner's source records are required evidence, not a prefilled bibliography.

```text
Claim / question:
Neutral system label and environment scope:
Observation date / time and tool version if available:
Evidence class (O/D/I/S/U):
Exact reported field, value and unit:
Source or sanitized evidence location:
Expected result (if an exercise):
Actual result (if performed):
Interpretation and assumptions:
Cross-check method and result:
Uncertainty / limitation:
Safe next action:
```

For a reused lab record, include its original location and date and identify the fresh validation separately. Do not erase an earlier discrepancy; record its resolution or why it remains unresolved. If machine configuration changes, refresh any affected evidence before reusing it. Evidence should enable a reviewer to understand how you arrived at a conclusion, not necessarily reproduce the same numerical values on a different system.

### 5.3 Privacy and minimal collection

Keep sensitive local evidence private. Share only the minimum relevant sanitized fields. Remove usernames, hostnames, serial numbers, asset tags, hardware identifiers, MAC and IP addresses, Wi-Fi names, private paths, license keys, credentials, unrelated applications and personal files. Avoid full system report exports and unredacted screenshots; a short manual transcription is enough. Preserve the units and meaning of any redacted field. Never include real personal data or API secrets in the disposable note. If you cannot safely share a record, describe its scope and limitation rather than exposing it. Do not invent replacement specifications to make a report appear complete.

## 6. Project deliverables and work plan

The detailed project brief owns the step-by-step workflow. The following is the canonical report structure from the roadmap. Use the existing project brief, acceptance file and notes to hold your results (or link to authorized evidence). Work in a private study copy or designated learner fields so that the frozen instructional content remains intact. No additional mandatory folder, repository, attachment, tool or public portfolio is required.

| Section | Required output |
|---|---|
| 1. Context | Scope, device class, environment, date, safety declaration |
| 2. Inventory | Fields, units, evidence labels, sources, unknowns |
| 3. Architecture | Two diagrams, legends and five relationship explanations |
| 4. Task trace | Input/process/output/storage and direct observation |
| 5. Compatibility | Requirements, evidence, verdict and uncertainty |
| 6. Verification | Two cross-checks, discrepancies, reproduction notes |
| 7. Reflection | Three lessons, two limitations, one downstream connection |
| 8. Acceptance | Self-scored rubric and retest record |

### 6.1 What a reviewer expects in each section

**Context:** A clear device class, neutral label, environment boundary, date and safety declaration. State the intended hypothetical workload and exclusions so a reader cannot mistake this for a benchmark or security assessment.

**Inventory:** Address all twelve inventory rows from the guided lab, including the five resource categories CPU, GPU, RAM, storage and network adapter, plus OS and context. Include units, original labels, sources and justified unknowns. A field may be unknown without invalidating an optional hardware detail. Do not use an unknown as a substitute for an unperformed mandatory live observation.

**Architecture:** Provide two diagrams: a component-level model and an abstraction/request-flow model. Label their boundaries and arrows. Explain at least five relationships. Show CPU, RAM, storage, GPU or unknown, network adapter, OS, application and peripherals, with firmware identified separately. The diagram is functional rather than a verified physical schematic. Label conceptual connections and do not invent chipset details.

**Task trace:** Create a new practice note and record its save/reopen behavior. Explain input, processing, output and persistence. Distinguish the displayed result from saved content and avoid claiming direct observation of memory transfers or power-loss durability.

**Compatibility:** Compare the stated requirements with the recorded system information. Separate minimum and recommended capacity, check architecture and OS compatibility, and identify unknowns. State the overall judgment and a safe non-purchasing next step. If a mandatory requirement fails, the overall minimum is not met; if none fails but a mandatory item is unknown, compatibility is indeterminate. Meeting listed minima is not a benchmark or guarantee.

**Verification:** Cross-check two meaningful stable fields using appropriate second evidence; independently repeat two observations. When second evidence is inaccessible, document attempts and justified gaps, and complete the supplied cross-check exercise required by the rubric. Record disagreement, scope, units, time and resolution or next action.

**Reflection:** Record three lessons, two limitations and one downstream connection. For example, inventory scope may help later cloud capacity reasoning, but this project does not size a production workload. Identify a possible bottleneck as a hypothesis and state what evidence would be needed to test it in module 17; do not induce it.

**Acceptance:** Apply the separate rubric and record actual scores, safety and integrity decisions and retest evidence. Prepare an independent 3–5 minute explanation of the project, including five labeled relationships, two trade-offs and one hypothesis/evidence need. Acceptance remains pending until the final practical gate passes.

### 6.2 Suggested work order

| Phase | Activity | Exit evidence |
|---|---|---|
| Prepare | Check entry gate; read rubric; define scope | Safety declaration and report plan |
| Investigate | Reconcile inventory, classify system and cross-check fields | Traceable values and uncertainties |
| Model | Draw component and abstraction/request diagrams | Labeled relationships and legends |
| Demonstrate | Create/save/reopen a new note | Sanitized direct observation and interpretation |
| Compare | Assess hypothetical workload requirements | Field-by-field verdict and limitations |
| Verify and defend | Repeat observations, check redaction, reflect, explain | Self-contained packet and self-review |
| Accept | Apply rubric and confirm final practical gate | Actual scores and acceptance decision |

Do not perform these phases during orientation. They are a preview of Session F and the later acceptance decision, not a substitute for the project brief.

## 7. Acceptance at a glance

The project rubric uses the existing 0/1/2 scoring model: 0 means not demonstrated; 1 means guided or partial; 2 means independently demonstrated at the required level. The exact ten criteria below are preserved from the roadmap. Read the dedicated acceptance file for the detailed application.

| Criterion |Score-2 evidence |
|---|---|
| Scope and safety | Authorized read-only investigation, correct host/guest context, sanitized evidence |
| Inventory | All required fields considered with units and source; unknowns explicitly justified |
| Technical classification | Correct system type, component roles, firmware/data distinction and peripheral roles |
| Component map | Correct conceptual relationships, GPU uncertainty handled, no invented physical wiring |
| Layer/role map | OS/application boundary and local/remote client/server relationships correctly explained |
| Practical task trace | Fresh file creation/save/reopen, output vs persistence explained |
| Compatibility matrix | Correct comparisons, minimum/recommended distinction, unknown and fail handling |
| Verification | Two independent stable-field cross-checks or justified evidence gaps plus supplied cross-check exercise |
| Documentation | Evidence classes, dates, source URLs, limitations and reproducible instructions |
| Defense | Independent explanation of five relationships, two trade-offs and one hypothesis/evidence need |

**Project acceptance:** each of the ten criteria must score 2 (20/20), both safety and evidence-integrity vetoes must pass, and the final independent practical assessment must pass. A score of 19/20 is not sufficient. A project packet that is ready before the final practical gate is pending acceptance, not a completed project. A high score cannot compensate for unsafe actions, dishonest evidence or absent required live observations.

| Situation | Decision |
|---|---|
| Ten criteria at 2, both vetoes pass, final practical gate passes | Project accepted at this module's instructional level |
| One criterion at 1 even though all other criteria score 2 | Needs remediation and fresh evidence |
| Ten criteria at 2 but final practical gate not yet performed | Project acceptance pending |
| Safety or integrity violation unresolved | Block acceptance regardless of rubric score |
| Optional chipset or GPU detail unknown, justified and properly recorded | Assess the criterion using the remaining required evidence; no automatic failure merely for optional unknown |
| Supplied cases complete but mandatory live demonstration absent | Simulation complete; live inspection pending |

The project gate is not the module exit gate. The module additionally requires all 21 files addressed, all nine core competency groups at score 2, the final knowledge gate (at least 10/12 with questions 5, 6, 10, 11 and 12 correct), the final independent practical gate, project acceptance and no unresolved safety or integrity issues. Attempt all 40 formative questions and target at least 34/40 on a fresh equivalent set with safety and evidence questions correct, as specified by the roadmap. Formative work supports readiness, not replacement of the final assessment.

If a criterion fails, identify the gap, consult the relevant lesson and practice on fresh inputs; record the retest instead of editing a score without evidence. Safety and evidence-integrity decisions are separate from numerical scoring. The rubric is a proposed instructional standard, not an independently calibrated certification or a claim of production readiness.

## 8. Common mistakes and engineering relevance

| Mistake | Better engineering practice |
|---|---|
| Treating a lab transcript as a finished project | Reuse with attribution, independently verify, and assemble all deliverables |
| Recording a product-family maximum as installed memory | Check the exact configuration and observation scope |
| Claiming a diagram shows actual circuit wiring | Identify abstraction, conceptual relationships and unknown topology |
| Treating one resource snapshot as a benchmark | Record the snapshot and limitations; defer performance measurement to module 17 |
| Equating a passed minimum requirement with fast execution | Separate compatibility, capacity and measured performance |
| Filling unknown fields with guesses | Record U, reason and next safe verification step |
| Sharing a full hardware report to prove effort | Use sanitized, minimal evidence |
| Treating project acceptance as external certification | State only the competencies actually demonstrated |

In software engineering, a scoped environment record can help reproduce a problem. In data engineering, memory and storage distinctions help reason about dataset handling. In DevOps, system context and evidence support incident triage. In ML and AI infrastructure, compute capability and resource boundaries are starting points for later workload sizing. In solution engineering, a requirements matrix and explicit uncertainty support transparent acceptance decisions. These connections explain why the habits matter; none requires implementing the later discipline now.

## 9. Orientation practice and mastery checklist

Perform this short exercise now without inspecting system details beyond the authorized workspace. Read the answers only after attempting the questions.

1. Locate the project brief and acceptance criteria using their relative paths. Identify where to maintain learner observations and where the final assessment lives.
2. Explain in your own words the difference between a guided learning exercise, an independently reproduced observation and a project acceptance claim. Use an example other than the memory example above.
3. Name all eight deliverable sections and describe the evidence required for each.
4. State the project entry conditions and the acceptance rule. Explain why the final practical gate may remain pending after the packet is prepared.
5. Classify these hypothetical statements: a supplied device has 8 GiB RAM; a tool reports 8 GiB on your authorized system; a relevant manual documents a supported port mode; you infer a resource limit; a chipset is not identified. Explain why the supplied and observed values are different evidence classes even if numerically identical.
6. Identify three prohibited actions and explain what you would do if an inspection tool requests elevation. Explain how to share an inventory without revealing private identifiers.
7. Identify the next required activity in the prescribed file sequence; do not start the project now.

**Answer guidance:** The project brief is `01-identify-components-and-map-your-computer.md` and the rubric is `project-acceptance-criteria.md` in this folder. Notes are in `../learning-notes.md`; final assessment is `../module-review-and-mastery-check.md`. Sections 3, 5, 6 and 7 explain the differences, evidence labels (S, O, D, I, U), entry checks, eight deliverables and the non-compensatory acceptance rule. Cancel an elevation request and use an authorized alternative or record unknown. Redact identifiers and share only necessary fields. At initial orientation the next file is lesson 01 in the module root. If any answer is unclear, revisit the relevant section and repeat with an original example.

### Orientation completion record (learner-owned)

| Requirement | Evidence location / explanation | Status |
|---|---|---|
| Identify all deliverables | | Not assessed |
| Identify evidence rules and privacy boundaries | | Not assessed |
| Identify all project entry and acceptance conditions | | Not assessed |
| Explain guided exercise versus independent observation versus acceptance claim | | Not assessed |
| Locate project brief, rubric and supporting files | | Not assessed |
| Identify the next action | | Not assessed |

Record date, actual result, self-score (0/1/2), gap, remediation and retest in the learning notes. Orientation is complete when you can accurately identify all deliverables, evidence rules and gate conditions independently. This is not a new numeric project threshold, and orientation completion does not imply project entry or project acceptance. Do not prefill the project rubric, claim a passed practical gate or fabricate observations.

## 10. Next learning action

You have now reached the end of the project's orientation material. At the beginning of the module, proceed next to [01-what-a-computer-is-and-what-computation-means.md](../01-what-a-computer-is-and-what-computation-means.md) when it is available and you have been instructed to continue. Study lessons 01–11, complete the guided and independent investigations, and return to this README before Session F. Read the dedicated acceptance file before implementing the project. Advance beyond Module 01 only after the full module mastery gate is satisfied.
