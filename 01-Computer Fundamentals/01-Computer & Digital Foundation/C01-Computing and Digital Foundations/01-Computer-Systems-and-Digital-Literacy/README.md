# Computer Systems and Digital Literacy — Module README

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `README.md` (module root)  
**Version:** 1.0 | Beginner | Local-first

## 1. Welcome and purpose

This is your first substantive computer-systems module after the Stage 0 orientation. A computer is a system of physical or virtual resources, instructions, information and interfaces. You will learn to identify its parts, explain how they work together at a functional level, inspect an authorized system without changing its configuration and compare its reported capabilities with a workload's requirements.

This root README is the module's navigation guide and learning contract. It tells you what to study, where to record evidence and what counts as completion. The eleven numbered lessons develop the technical concepts. The guided lab teaches an investigation procedure; the independent lab tests whether you can reproduce the work yourself; the assessed project integrates the results. Notes, practice questions and the final review support those activities. Reading the README, or completing only a guided lab, does not establish module mastery.

### Why this matters for AI engineering

Imagine an application that receives a document and returns an AI-generated summary. Software executes instructions, memory holds active information, storage can retain the document and a network interface can communicate with a remote service. A failure to load the document is not automatically a processor problem. A model may need resources that the environment cannot provide. A GPU's presence does not prove that a particular program can use it. Understanding these functional boundaries helps engineers ask the right questions before diagnosing, sizing or designing systems.

```text
Input / existing information -> processing -> output
                                  |
                         OS-managed resources
                                  |
                        memory and storage
```

This is a conceptual model, not a physical wiring diagram or measured execution trace. Storage can supply inputs and retain results. For example, typing a note supplies input; the editor updates the visible content; saving and reopening provides evidence that the file remains accessible. That observation does not prove the physical route of each byte, crash durability or that a backup exists. Later lessons refine this model.

## 2. Entry readiness and prerequisites

Before the numbered lessons, verify the exit gate of `00-Stage-0-Overview/` using its [progress tracker](../00-Stage-0-Overview/progress-tracker-and-mastery-checklist.md). Completing the development of instructional files is not evidence that you have completed the learning activities.

| Entry requirement | Evidence needed |
|---|---|
| Overview deliverables | All 14 addressed |
| Arithmetic | Fresh equivalent diagnostic at least 13/16, all designated core items correct and two independent explanations |
| Knowledge | At least 8/10, with questions 7, 8 and 10 correct |
| Practical | Five independent shell operations, two cross-shell explanations and safe missing-file recovery |
| Safety | Authorized non-elevated practice, disposable data and no unresolved safety issues |
| Core competencies | All core overview competencies at score 2 |
| Readiness | Permission, private workspace, learning plan, evidence and remediation records |

You should be able to create, save and reopen a note, recognize a file path, compare basic quantities and units, and distinguish an expected result from an actual observation. If a prerequisite is missing, return to the [arithmetic refresher](../00-Stage-0-Overview/beginner-diagnostic-and-basic-arithmetic-refresher.md), [safe-lab guide](../00-Stage-0-Overview/safe-lab-environment-and-tooling-guide.md), [command guide](../00-Stage-0-Overview/windows-linux-macos-command-equivalence-guide.md) or another relevant overview file. Correct the gap and retest with a new example.

No prior programming, electronics, Linux installation, GPU ownership, cloud account or administrator access is required. Use one existing authorized Windows, macOS or Linux environment. If a physical computer is unavailable, a supplied inventory can support conceptual study; label it supplied and complete authorized live inspection when access permits. Live observations inside a virtual machine establish guest-visible facts, not automatically physical host specifications.

Record your starting point in `learning-notes.md`:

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

Do not include identifying machine or account details in shared notes. If a prerequisite is blocked, orientation is still useful, but do not claim readiness or attempt a prohibited practical task.

## 3. Module learning outcomes

At completion you can independently:

1. Explain computation as rule-based transformation of represented information and trace input, processing, output and persistence.
2. Classify hardware, software, firmware and data without confusing the physical medium with its contents.
3. Compare desktops, laptops, servers, mobiles and embedded systems using workload and constraints rather than marketing labels.
4. Describe a motherboard, chipset, SoC, CPU, GPU, RAM, storage, network adapter and common peripheral interfaces at functional depth.
5. Explain operating systems, applications, background services and abstraction boundaries with a simple system diagram.
6. Distinguish local and remote execution, and client and server roles.
7. Inspect and record system specifications, distinguish capacity from usage, compare them with workload requirements, and state uncertainties.
8. Produce a reproducible, sanitized inventory and architecture map, then defend it with evidence and complete an independent practical assessment.

These are observable outcomes. For instance, repeating the definition of RAM is not enough: you must explain its role, distinguish installed capacity from current usage and justify the evidence used to describe a specific environment. The final assessment requires transfer to fresh examples.

### Learning depth

| Label | Meaning | Example |
|---|---|---|
| M — Master now | Explain and apply independently at the required depth | Distinguish RAM from persistent storage using a task trace |
| A — Awareness | Recognize and explain introductory meaning | Recognize that processor core counts describe execution resources |
| D — Deferred depth | Learn implementation in the owner module | Instruction pipelines, page tables, GPU kernels |

Do not defer a prerequisite that blocks the current objective or safe execution. Conversely, do not require circuit design, kernel coding, programming, cloud provisioning or AI training to complete this module. Review the [overview mastery matrix](../00-Stage-0-Overview/core-prerequisite-vs-deferred-depth-mastery-matrix.md) when uncertain about the required depth.

## 4. Exact module location and project tree

```text
01-Computer Fundamentals/
└── 01-Computer & Digital Foundation/
    └── C01-Computing and Digital Foundations/
        └── 01-Computer-Systems-and-Digital-Literacy/
            └── README.md
```

These are curriculum-relative names, not absolute paths on your device. The tree preserves every original filename, folder and classification. Indentation indicates parent-child relationships; `/` at the end of a name denotes a folder and `.md` denotes a Markdown file.

```text
01-Computer-Systems-and-Digital-Literacy/
├── 01-what-a-computer-is-and-what-computation-means.md
├── 02-input-processing-output-and-storage.md
├── 03-hardware-software-firmware-and-data.md
├── 04-desktop-laptop-server-mobile-and-embedded-systems.md
├── 05-motherboard-chipset-and-system-on-chip.md
├── 06-cpu-gpu-ram-storage-and-network-adapters-overview.md
├── 07-peripherals-ports-connectors-and-device-types.md
├── 08-operating-systems-applications-and-background-services.md
├── 09-abstraction-layers-from-hardware-to-applications.md
├── 10-local-remote-client-and-server-computers.md
├── 11-reading-system-specifications-and-hardware-requirements.md
├── Labs/
│   ├── 01-identify-components-and-map-your-computer-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-identify-components-and-map-your-computer.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

**Total: 21 Markdown entries** — 11 theory lessons, 3 lab files, 3 project files and 4 root support files. There are two subdirectories, `Labs/` and `Projects/`. The separate learning roadmap is a design reference, not an additional entry in this tree. During file-by-file development, planned entries may not yet be present on your device; do not confuse the intended tree with delivered files.

### File navigation and responsibilities

| Relative path | Use |
|---|---|
| `README.md` | Module orientation and learning contract |
| `learning-notes.md` | Living notebook, observations, misconceptions and remediation |
| `practice-questions.md` | Formative exercises throughout the module |
| `module-review-and-mastery-check.md` | Final assessment and exit gate |
| `01-what-a-computer-is-and-what-computation-means.md` | Computation, algorithm, program and testable results |
| `02-input-processing-output-and-storage.md` | Information flow and persistence |
| `03-hardware-software-firmware-and-data.md` | Physical resources, instructions and information |
| `04-desktop-laptop-server-mobile-and-embedded-systems.md` | Device types, workload and constraints |
| `05-motherboard-chipset-and-system-on-chip.md` | Board, controllers and integrated functions |
| `06-cpu-gpu-ram-storage-and-network-adapters-overview.md` | Five resource categories and capacity concepts |
| `07-peripherals-ports-connectors-and-device-types.md` | Peripheral roles and interface compatibility |
| `08-operating-systems-applications-and-background-services.md` | OS responsibilities and software execution |
| `09-abstraction-layers-from-hardware-to-applications.md` | Interfaces and conceptual layers |
| `10-local-remote-client-and-server-computers.md` | Execution location and service roles |
| `11-reading-system-specifications-and-hardware-requirements.md` | Evidence-based capacity and compatibility comparison |
| `Labs/README.md` | Lab safety, environment, evidence and sequencing |
| `Labs/01-identify-components-and-map-your-computer-guided-lab.md` | Guided inspection and inventory |
| `Labs/02-independent-practice-and-evidence.md` | Fresh investigation and independent reasoning |
| `Projects/README.md` | Project entry requirements and deliverable contract |
| `Projects/01-identify-components-and-map-your-computer.md` | Assessed inventory, diagrams and compatibility investigation |
| `Projects/project-acceptance-criteria.md` | Ten acceptance criteria and safety/integrity vetoes |

The three README files have different purposes. Root `README.md` describes the whole module; `Labs/README.md` governs practical work; `Projects/README.md` governs the assessed deliverable. The guided lab and project have similar names, but the lab is a scaffolded procedure and the project is an independently defensible synthesis. Navigate by full relative path, not by filename alone.

## 5. Recommended learning sequence

Open the root README, `learning-notes.md`, `Labs/README.md` and `Projects/README.md` early. Study numbered theory lessons 01–11 in their listed order. Use the notes and practice questions throughout. Read the project rubric before beginning the project. Complete the guided lab, independent lab, assessed project and final review in sequence.

| Session | Work | Approx. hours | Exit evidence |
|---|---|---:|---|
| A | Readiness, README, lessons 01–03 | 3–4 | Computation trace and category worksheet |
| B | Lessons 04–07 | 4–5 | Device comparison, board map, component/port table |
| C | Lessons 08–11 | 4–5 | Layer diagram, client/server trace, requirement comparison |
| D | Guided lab and notes | 2–3 | Sanitized inventory with sources |
| E | Independent lab | 2–3 | Fresh observations and discrepancy report |
| F | Project | 2–4 | Evidence packet and defended architecture map |
| G | Knowledge/practical assessment and remediation | 1–2 | Mastery gate, handoff to module 02 |

The ranges total **18–26 focused hours**. Adjust for actual availability, arithmetic remediation, unfamiliar menus or restricted equipment. These are planning estimates, not mandatory hours or deadlines. The individual guided and independent labs each have a suggested 90–150 minute working range within their broader two- to three-hour sessions.

```text
Module 00 exit gate
        |
        v
Orientation and evidence contracts
        |
        v
Lessons 01–03 -> 04–07 -> 08–11
        |
        v
Guided lab -> independent lab -> project
        |
        v
Knowledge + practical + project + safety/integrity
        |
        v
Module 02 (only after all mandatory gates pass)
```

The diagram is a pedagogical sequence, not a universal engineering dependency graph. Notes, formative practice and source checks run across all sessions. Use the [overview lesson template](../00-Stage-0-Overview/lesson-template-and-learning-method.md): prerequisite assessment, plain-language explanation, conceptual model, technical detail, worked example, guided practice, independent variation, knowledge assessment and mastery verification. Predict outcomes before observing them; record discrepancies rather than silently correcting your original prediction. Documentation may support practical work, but copying a solved worksheet is not independent performance. For closed-note knowledge assessment, consult the key only after attempting the questions.

## 6. Safe local-first practical environment

Choose one authorized device, its built-in system-information/settings tools, an existing text editor and a private practice folder from module 00. Internet access is optional for local practice; if available and authorized, use it to consult official documentation. Linux command-line alternatives are optional when already familiar and permitted. You do not need to install tools or use all three operating systems.

The investigation is read-only with respect to system configuration. The only planned writes are your own disposable practice notes and learning records in an authorized workspace. A normal folder is not an enforced security isolation boundary.

| Platform | Typical read-only starting point |
|---|---|
| Windows | Settings → System → About; Task Manager for selected metrics |
| macOS | System Settings → General → About; System Report or Activity Monitor if available |
| Ubuntu desktop | Settings → About; System Monitor if present |

Menu labels vary by version and permissions. The guided lab explains the full procedures. If Windows System Information is used, note that some driver information can be stale or incomplete without elevation; do not elevate to obtain it. Use another authorized view or record an unknown. If a menu/tool requests elevation, cancel. Do not bypass restrictions.

**Mandatory safety boundaries:** No administrator/root sessions, `sudo`, disassembly, electrical probing, BIOS/UEFI configuration, firmware/driver updates, unknown removable media, service termination, startup changes, hardware stress tests, formatting/partitioning, network scans, remote login, production systems or paid resources. Do not disable security protections, change permissions or intentionally fill storage to cause a fault. Close only your own practice notes normally, not unrelated applications.

If a field is inaccessible, record unknown and explain why. A VM or WSL may report guest-visible resources rather than physical host totals. Do not claim a host inventory from a guest observation. Optional unavailable hardware facts are not grounds to install software or purchase equipment.

## 7. Evidence contract, labs and project

### Evidence labels

| Code | Meaning | Illustrative example (not observed learner data) |
|---|---|---|
| O | Directly observed on an authorized system | A system view reports installed memory |
| D | Documented by official manufacturer/OS source | An exact-model manual identifies a supported interface |
| I | Inferred from observation | Editing uses active working state |
| S | Supplied/simulated | A hypothetical guest reports 4 GiB allocated memory |
| U | Unknown | Storage type is not confirmed |

Record the date, neutral device label, environment scope, tool/source and version if available, displayed field and unit, evidence class, interpretation and limitation. Distinguish installed capacity from current usage; do not equate logical processors with physical cores, a volume's free space with the whole drive's capacity, or shared GPU memory with additional installed RAM. A family-level maximum is not an installed configuration. Cross-check stable fields with another view or exact-model documentation when required.

Remove usernames, hostnames, serial numbers, asset tags, hardware identifiers, MAC/IP addresses, Wi-Fi names, private paths, license keys, credentials, unrelated apps and personal files before sharing. Prefer a sanitized transcription over a screenshot or full inventory export. Never fabricate observations, benchmark numbers or completion claims. A supplied example tests reasoning and cannot establish live inspection skill.

### Required practical outputs

| Activity | Evidence summary |
|---|---|
| Guided lab | Context; five resource categories with evidence/justified unknowns; inventory; three peripheral roles; component diagram; save/reopen observation; one stable-field cross-check; requirement comparison; three-sentence known/unknown summary |
| Independent lab | Fresh investigation with at least eight fields, all five resource categories, two stable-field cross-checks or documented evidence gaps, fresh map with three relationships and abstraction/local-remote boundaries, new note, supplied case, discrepancy and report |
| Assessed project | At least 12 inventory rows considered, context, two diagrams, five explained relationships, new note trace, compatibility matrix, two cross-checks and reproduction notes, reflection, acceptance record and defense |
| Final independent practical | Fresh scope/safety record, at least eight fields covering five categories, one additional cross-check, fresh map with five relationships, new save/reopen task, fresh requirement case, two uncertainties and a safe next step |

The five resource categories are CPU (central processing unit), GPU (graphics processing unit, or justified unknown), RAM (random-access memory), persistent storage and network adapter. For the project **Identify Components and Map Your Computer**, use the existing project and notes files to document the investigation, not additional mandatory files. Its purpose is to produce an inspectable system inventory, functional architecture map and workload-fit assessment, not software deployment. Defend the map aloud for 3–5 minutes, explain two trade-offs and propose a bottleneck hypothesis with evidence needed for later investigation. Do not perform stress testing or deliberately create a real fault.

Begin the notebook in lesson 01. Maintain 11 theory entries, each with an independent example, self-assessment and reference; include both lab records and project reflection. Use your own words and record corrected misconceptions or document that a fresh test revealed none. Store actual dates and results, not prefilled passes.

## 8. Assessment and module mastery

Use the established 0/1/2 convention: 0 = cannot explain or perform; 1 = guided or partial performance; 2 = independently demonstrated and correctly explained at the required depth. Safety and evidence integrity are separate vetoes. The numerical criteria are instructional gates, not external certification.

### Three mandatory gates

| Gate | Acceptance requirement |
|---|---|
| Knowledge | At least 10/12 on the fresh final knowledge check, with questions 5, 6, 10, 11 and 12 correct |
| Independent practical | Independently perform the fresh authorized investigation and all required evidence elements listed in Section 7 |
| Project | Each of ten acceptance criteria at score 2 (20/20); safety and evidence-integrity vetoes pass; final practical gate passes |

Attempt all 40 formative practice questions and remediate missed concepts with new examples. Target at least **34/40** on a fresh equivalent set, including all safety and evidence questions. Formative work supports learning and does not replace the final gate. All nine core competency groups in `module-review-and-mastery-check.md` must reach score 2, and all 21 files must be addressed.

### Project acceptance rubric at a glance

| Criterion | Score-2 evidence |
|---|---|
| Scope and safety | Authorized read-only inspection, correct scope, sanitized evidence |
| Inventory | All required fields considered with units, sources and justified unknowns |
| Technical classification | Correct system type, component categories and peripheral roles |
| Component map | Functional relationships, GPU uncertainty, no invented physical wiring |
| Layer/role map | OS/application and local/remote client/server boundaries |
| Practical task trace | Fresh note creation/save/reopen, output versus persistence |
| Compatibility matrix | Comparable units, minimum/recommended distinction, unknown/fail handling |
| Verification | Two independent stable-field cross-checks or justified gaps plus supplied cross-check exercise |
| Documentation | Evidence classes, dates, source URLs, limits and reproducibility |
| Defense | Five relationships, two trade-offs and one hypothesis/evidence need |

Read `Projects/project-acceptance-criteria.md` before the project. Entry to project work requires guided and independent labs completed, safety passed and no unresolved mandatory conceptual errors. A project may be prepared before the final practical gate, but cannot be accepted until that gate passes.

### Exit decision and remediation

All 21 deliverables addressed **AND** every core competency at 2 **AND** knowledge gate passed **AND** independent practical gate passed **AND** project accepted **AND** no unresolved safety or integrity violation.

If any mandatory criterion fails or is pending, record the specific gap, evidence, expected/observed result, remediation and fresh independent retest. Do not average away a failed criterion. If live inspection is impossible, record `simulation complete; live inspection pending`; do not declare practical mastery. A justified unknown for an optional hardware fact is valid, but cannot replace the required live demonstration. Update `learning-notes.md`, the final review and the existing overview tracker with actual scores and dates. Preserve frozen instructional explanations; append learner records in designated notes or a private study copy.

## 9. Curriculum handoff and scope control

| Later Stage 0 owner | Depth reserved for that module |
|---|---|
| 02 — Digital data representation | Binary/hex, encoding, numeric ranges |
| 03 — Digital logic | Gates, adders and datapaths |
| 04 — CPU organization | ISA, instructions and execution pipelines |
| 05 — Memory architecture | Cache, locality and hierarchy |
| 06 — Storage persistence | Storage mechanisms, I/O and durability |
| 07 — Motherboard/buses/boot | Device communication and startup mechanisms |
| 08–09 — OS processes and memory | Scheduling, concurrency, virtual memory and paging |
| 10–12 — Filesystems, shell, runtimes | Paths, formats, command composition and program execution |
| 13–14 — Networking/security | Addressing, protocols, access and reliability |
| 15–16 — Virtualization/accelerators | Isolation, host/guest resources, GPU execution and memory |
| 17–19 — Performance/workstation/capstone | Measurement, reproducible environments and integrated investigation |

This module supports later Linux study, Python programming and algorithms, data engineering, DevOps, ML, AI infrastructure, backend and full-stack engineering. It builds the vocabulary for cloud resource selection, solution delivery, product feasibility, evidence-backed portfolios and safe agentic workflows. Those disciplines require their own learning and practical gates. Completing module 01 is not completing Stage 0 or achieving production readiness.

## 10. Module-specific authoritative learning resource register

The identifiers below are **module 01 / R1–R20**, distinct from the overview's R1–R11. Record the exact publisher, section, URL, version/date, your access date, claim and limitation in the [overview reference register](../00-Stage-0-Overview/authoritative-learning-resources-and-reference-register.md) or your designated notebook. Read relevant introductory sections only. For installed specifications, consult documentation for the exact device/configuration and compare with safe observations; do not treat a source as proof of a fact about your machine.

Selected entry points were checked on 2026-11-29. Readable pages were inspected for relevant content, not exhaustively certified. Indexed publisher material is distinguished from directly inspected pages.

| ID | Publisher / selected resource | Use and limitation |
|---|---|---|
| R1 | Harvard CS50x [Lecture 0 notes](https://cs50.harvard.edu/x/notes/0/) | Representation, algorithms and computation; readable page; defer coding |
| R2 | OpenStax [Computer Systems Organization](https://openstax.org/books/introduction-computer-science/pages/5-1-computer-systems-organization) | CPU, memory and instructions; readable page; introductory level |
| R3 | OpenStax [Chapter 5 introduction](https://openstax.org/books/introduction-computer-science/pages/5-introduction) | Common computing foundations; readable page |
| R4 | IBM [What is computer hardware?](https://www.ibm.com/think/topics/hardware) | Physical components and device roles; readable vendor overview |
| R5 | NIST [Firmware glossary](https://csrc.nist.gov/glossary/term/firmware) | Firmware terminology; readable page; definitions depend on source context |
| R6 | Ubuntu [Hardware and drivers](https://help.ubuntu.com/stable/ubuntu-help/hardware.html.en) | Driver role; indexed publisher material; do not install drivers |
| R7 | OpenStax [Computer Hardware and Networks](https://openstax.org/books/workplace-software-skills/pages/1-2-computer-hardware-and-networks) | General device roles; readable page; defer detailed protocols |
| R8 | Intel [How to Choose a Gaming Motherboard](https://www.intel.com/content/www/us/en/gaming/resources/how-to-choose-a-motherboard.html) | Representative PC connectivity; readable page; not universal or purchasing advice |
| R9 | Arm [SoC development](https://www.arm.com/glossary/soc-development) | Integrated functions; readable page |
| R10 | NVIDIA [CUDA Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html) | CPU/GPU and memory roles; readable page; defer CUDA coding |
| R11 | USB-IF [USB Type-C Cable and Connector Specification Release 2.5](https://www.usb.org/document-library/usb-type-cr-cable-and-connector-specification-release-25) | Official listing inspected; full specification not reviewed; no version-specific capability claim |
| R12 | VESA [DisplayPort over USB-C](https://www.displayport.org/displayport-over-usb-c/) | Example of supported video capability; readable page; not proof of every port's features or latest limits |
| R13 | OpenStax [What Is an Operating System?](https://openstax.org/books/introduction-computer-science/pages/6-1-what-is-an-operating-system) | Resource management; readable page |
| R14 | OpenStax [Computer Levels of Abstraction](https://openstax.org/books/introduction-computer-science/pages/5-2-computer-levels-of-abstraction) | Conceptual layers; readable page; simplified model |
| R15 | MDN [Client-server overview](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview) | Request/response; readable page; defer coding |
| R16 | Microsoft [System Information tool](https://support.microsoft.com/en-us/windows/experience/description-of-microsoft-system-information-msinfo32-exe-tool) | Windows inventory; readable page; do not follow elevation/export/remote examples for this lab |
| R17 | Apple [System Information User Guide](https://support.apple.com/guide/system-information/welcome/mac) | macOS inventory; official indexed material; direct retrieval rate-limited |
| R18 | Ubuntu [About](https://help.ubuntu.com/stable/ubuntu-help/about.html.en), [system hardware](https://help.ubuntu.com/stable/ubuntu-help/about-hardware.html.en) | Ubuntu inventory; official indexed material; direct hardware page unavailable |
| R19 | Installed OS help, local manual pages and exact-model device manual | Learner-specific authority; consult during lab; not verified in advance |
| R20 | NIST [Binary prefixes](https://pml.nist.gov/cuu/Units/binary.html) | Decimal/binary units; readable page |

Suggested reading: R1–R4 for 01–04; R5–R7 for classification and device examples; R8–R10 for 05–06; R11–R12 for 07; R13–R14 for 08–09; R15 for 10; R16–R20 for 11 and labs. Cross-check important claims using independent authoritative documentation or safe reproducible observations. When sources differ, inspect their version, scope and units. If inaccessible, record the limitation and choose another suitable source instead of inventing content. These references explain the technical mechanisms; they do not prescribe the curriculum's numerical gates.

## 11. Navigation exercise and README completion

Use the tree and your file manager or a written path list. Do not create placeholders, rename folders or modify system settings for this exercise.

1. Identify all 21 intended relative paths and count the four file groups.
2. Distinguish the three `README.md` files by location and explain their purposes.
3. Without copying the navigation table, locate or write the relative paths to the guided lab, independent lab, project brief and project rubric.
4. Describe the knowledge, independent practical and project gates in your own words, including the separate safety and integrity vetoes.
5. Record the actual overview entry result, starting point and next action; if blocked, identify the remediation step.

**Navigation check:** `Labs/01-identify-components-and-map-your-computer-guided-lab.md`; `Labs/02-independent-practice-and-evidence.md`; `Projects/01-identify-components-and-map-your-computer.md`; `Projects/project-acceptance-criteria.md`. If an entry has not yet been delivered, identify its intended path and mark it planned. The README locations are `README.md`, `Labs/README.md` and `Projects/README.md`.

- [ ] I can identify my exact curriculum location and distinguish the three README files.
- [ ] I can navigate all 21 entries and locate both labs, project and rubric.
- [ ] I have checked the overview prerequisites and recorded the actual result.
- [ ] I can explain the study sequence and the three gates.
- [ ] I understand the safety and evidence-integrity vetoes.
- [ ] I have recorded my starting point and next action.

The README is complete for learning when you can independently demonstrate these navigation and explanation skills. A failed overview entry gate still blocks substantive module work. Learner results remain blank until actual evidence is available.

## 12. Next learning action

During file development, the next file is `learning-notes.md`. The lab and project navigation READMEs follow as early orientation resources before the numbered theory lessons. During study, open these orientation documents early, begin the notebook and proceed to `01-what-a-computer-is-and-what-computation-means.md` after verifying readiness. Practice questions are used throughout; project acceptance criteria are read before project work.

After passing every mandatory module exit requirement, continue to [`02-Number-Systems-and-Digital-Data-Representation/`](../02-Number-Systems-and-Digital-Data-Representation/). Carry forward your sanitized inventory, diagrams, glossary and verified evidence, and refresh observations if the environment changes. This handoff prepares you to study the precise representation of the information and instructions introduced here.
