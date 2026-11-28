# Labs — Computer Systems and Digital Literacy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Location:** `Labs/README.md`  
**Instructional version:** 1.0 | Beginner | Local-first

## 1. Purpose and learning objectives

A laboratory exercise is a controlled opportunity to apply a technical concept, predict a result, inspect what actually happens and explain the evidence. Reading about RAM is not the same as identifying a memory-capacity field on your own computer. Reading about storage is not the same as saving a disposable note and verifying that you can reopen it. Neither observation, by itself, proves every detail of the underlying mechanism.

This directory teaches the initial engineering skill of investigating an existing system safely. You will use ordinary built-in tools to identify resources, record the environment, create a functional component map, and evaluate the limits of your conclusions. You will not build a computer, change its configuration or benchmark it.

The first lab provides guidance; the second gradually removes procedural support and tests whether you can transfer the reasoning to a fresh investigation. Neither lab is the assessed engineering project. Read this contract early, then return before beginning the practical sessions.

After completing this orientation, you should be able to:

1. Locate both lab instructions, the learning notebook and the later project brief.
2. Explain the distinction between guided and independent evidence.
3. Select one authorized platform and appropriate read-only inspection tools.
4. Identify prohibited operations, establish a safe private practice workspace and explain when to stop.
5. Classify observations, documentation, inferences, supplied examples and unknowns accurately.
6. Describe how to make an observation reproducible without exposing sensitive information.
7. Identify the evidence and completion requirements of both labs and the later project handoff.

The required depth is functional computer literacy. Detailed command administration, electrical inspection, resource profiling, security auditing and deployment belong to later modules.

## 2. Directory navigation and learning sequence

```text
01-Computer-Systems-and-Digital-Literacy/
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
├── practice-questions.md
├── module-review-and-mastery-check.md
└── [11 numbered theory lessons — see module README]
```

The tree above is a navigation excerpt, not a replacement for the complete original tree. No additional mandatory curriculum files are introduced.

| File | Responsibility | When to use |
|---|---|---|
| [Module README](../README.md) | Learning objectives, sequence, resources and entry/exit gates | Before and throughout the module |
| [Learning notes](../learning-notes.md) | Learner-owned record of concepts, actual evidence, corrections and scores | From lesson 01 onward |
| `Labs/README.md` (this file) | Environment, safety, evidence and lab execution contract | Read early and review before each lab |
| [Guided lab](01-identify-components-and-map-your-computer-guided-lab.md) | Supported investigation of system components and ordinary application behavior | After lessons 01–11 |
| [Independent lab](02-independent-practice-and-evidence.md) | Fresh investigation, cross-checking, independent explanation | After guided completion |
| [Project README](../Projects/README.md) | Project scope, deliverables and entry gate | Read early; use after both labs |
| [Project acceptance criteria](../Projects/project-acceptance-criteria.md) | Ten non-compensatory assessment criteria | Before undertaking project |
| [Project brief](../Projects/01-identify-components-and-map-your-computer.md) | Assessed inventory, maps and compatibility decision | After both labs |
| [Module review](../module-review-and-mastery-check.md) | Final knowledge and independent practical verification | At module exit |

During instructional development, links to not-yet-delivered entries identify their intended destinations; they do not indicate that those files or assessments already exist. Do not attempt an unavailable lab by inventing its instructions.

### Guided-to-independent progression

```text
Module 00 entry gate
        |
        v
Read this contract + complete theory 01–11
        |
        v
Guided investigation (Session D)
        |
        v
Check evidence and correct errors
        |
        v
Independent investigation (Session E)
        |
        v
Verify independent understanding + safety + integrity
        |
        v
Assessed project (Session F)
        |
        v
Final knowledge/practical assessment (Session G)
```

The roadmap allocates approximately 2–3 hours each to sessions D and E, including documentation and review. Each lab itself is estimated at 90–150 minutes. These estimates are adjustable; unfamiliar interfaces or unresolved prerequisites may require more time. Time spent is not evidence of mastery.

### Entry readiness

Before actual lab execution, complete the overview gate, the eleven conceptual lessons, and this orientation. Be able to save and reopen a disposable note, recognize the five key resource categories (CPU, GPU, RAM, storage and network adapter), distinguish an OS from an application, understand local versus remote execution, and compare resource quantities with their units. The independent lab additionally requires guided lab completion and theory review. If a prerequisite is missing, return to the responsible lesson rather than guessing during inspection.

## 3. Minimum environment and platform selection

One authorized Windows, macOS or Linux machine is enough. Use the platform already available to you; there is no requirement to install three systems, acquire hardware, or pay for computing resources.

| Resource | Required or optional | Purpose |
|---|---|---|
| Authorized computer or approved existing virtual environment | Required for live practical work | Observe real system information within a defined boundary |
| Built-in settings/system information tool | Required or documented read-only equivalent | Identify available system fields |
| Built-in application/resource monitor | Use if available | Observe ordinary running application behavior |
| File manager and text editor | Required or accessible equivalent | Save and reopen a fresh disposable note |
| Private local practice workspace from module 00 | Required | Keep practice changes and evidence within an authorized area |
| Official documentation / local help | As needed | Verify field meanings and tool behavior |
| Existing Linux terminal | Optional, only if authorized and familiar | Additional read-only inspection; not a requirement |
| Internet access | Optional | Consult relevant documentation if authorized; offline supplied materials may be used |
| GPU, cloud account, paid service, additional software | Not required | Advanced work is outside the module scope |

Use ordinary supported tooling, subject to the device owner's policies. On a managed device, institutional authorization takes precedence over any exercise. No permission to inspect a workplace, school, customer or production system is implied by possession of the device or an account.

### Choose one platform path

This table is an orientation map. Detailed steps and alternatives are taught in the guided lab. Menu labels, available fields and permission requirements vary by OS version and desktop environment.

| Inspection goal | Windows | macOS | Ubuntu desktop (representative Linux desktop) |
|---|---|---|---|
| OS, CPU and basic system details | Settings → System → About | Apple menu → System Settings → General → About | Settings → About |
| Additional hardware details | System Information, if available without elevation; selected fields only | System Report, selected fields only | About and available read-only hardware information |
| CPU, memory, running application | Task Manager, inspection only | Activity Monitor, inspection only | System Monitor, if present |
| Storage total/free | Storage settings or File Explorer | Storage settings or Finder drive information | Files drive properties or a read-only information view |
| Network interface type/status | Network & internet settings | System Report, selected network fields | Network or Wi-Fi settings |

Do not change settings while navigating these screens. Opening an inspection application does not authorize every action exposed in its interface. In particular, do not use process termination, disk erase/partition, device uninstall, driver modification or network reconfiguration functions. Some Windows System Information driver status fields can be inaccurate without elevation; do not treat those fields as authoritative for service or driver diagnosis. Use an appropriate non-elevated alternative or record U (unknown). Do not follow administrative, report-export or remote-inventory examples from tool manuals during these labs.

The root README contains the module's resource register, including platform-specific entries R16–R19. Match documentation to the installed version and available tools. If a menu is absent, do not install another tool merely to obtain the value. Record the unavailable field or choose a permitted equivalent. Terminal syntax and commands are not interchangeable across Windows and Unix-like environments; use the earlier overview command guide if needed. Linux terminal use is optional and must be non-elevated.

### Identify the system boundary first

An environment is the context in which a program runs. A physical host is a computer providing real resources. A guest in a virtual machine may see virtual devices or a subset of resources allocated to it. Windows Subsystem for Linux (WSL) presents a Linux environment on Windows; WSL 2 uses a virtualized Linux environment. Its reported values must not be assumed to describe every physical component of the Windows host.

```text
Physical computer / host scope
  ├── Native operating system and its local inspection tools
  └── Optional existing virtual environment
         └── Guest-visible operating system and resources
```

This conceptual diagram is not a claim about the learner's hardware. State whether your observation belongs to a native host OS, a VM guest, WSL or an unknown environment. A guest observation can be genuine evidence of that guest, but not automatically of the host. Use a neutral label such as `Lab-A`, not a device name or asset identifier.

If your only access is an authorized virtual environment, record the guest scope and perform allowed live activities there; do not claim a physical host inspection that you did not perform. If no suitable live environment is available, you may practise with supplied values and diagrams, label them S, and record `simulation complete; live inspection pending`. Simulation supports conceptual learning but does not substitute for the required live practical evidence. Do not acquire access through unauthorized means.

## 4. Safety and operational boundaries

### 4.1 The read-only investigation contract

The investigation of system resources is read-only: view information, interpret it, and record selected observations. The narrow exception is ordinary creation, saving and reopening of disposable notes inside the approved workspace. Do not modify resource configuration or unrelated files. An ordinary practice directory is a working convention, not an enforced security boundary.

Least privilege means using only the permissions and resources needed for the task. For this module, ordinary non-elevated execution is sufficient for permitted actions. Being a device administrator does not make elevated execution part of the assignment.

| Allowed | Prohibited |
|---|---|
| View authorized system settings and selected specifications | Administrator/root execution, privilege escalation or bypassing access controls |
| Observe resource snapshots and the learner's practice editor | Stress tests, resource exhaustion, fault injection or ending processes |
| Inspect visible connectors without disturbing them | Physical disassembly, removing components, forcing plugs or connecting unknown media |
| Read appropriate official product documentation | BIOS/UEFI changes, firmware updates, driver installation or changes |
| Create a fresh disposable text note in the private workspace | Disk formatting, partitioning, erasing, changing permissions or modifying existing system files |
| Observe connection type/status without exposing identifiers | Network scans, unauthorized remote access, service deployment or network configuration changes |
| Use existing authorized tools | Installing packages/toolchains, downloading and executing scripts, paid resources or production-system investigation |

Do not disable antivirus, security controls, firewall protections or updates. If an interface presents an elevation request, cancel it. If a tool's action is unclear, stop before proceeding. Do not try alternatives that circumvent the original restriction. A missing field can be recorded as unknown; it is not a justification for unsafe operations.

### 4.2 Preflight checklist — complete before each lab

- [ ] Device and account use are authorized for this exercise.
- [ ] My environment is identified or explicitly recorded as unknown.
- [ ] The session is non-elevated and I will cancel elevation requests.
- [ ] I can locate the private local practice workspace established in module 00.
- [ ] I can distinguish it from shared, synchronized, production and system directories.
- [ ] Practice content is disposable and contains no credentials or real personal/customer data.
- [ ] I know which tool and view I intend to use, and which actions I will avoid.
- [ ] I can stop, record a sanitized blocker and recover without changing system configuration.
- [ ] I will record only necessary information and review it for sensitive details before sharing.

**Workspace demonstration:** Use the file manager to locate the existing authorized private directory. Show that you can identify it and distinguish a fresh disposable filename from existing work. Record a redacted location (for example, `[private workspace]/`), not a screenshot of your personal directory tree. Actual file creation and save/reopen evidence belong to the labs. If the workspace is not safe or authorized, return to the overview's safe-lab guide before proceeding.

### 4.3 Stop and recovery procedure

```text
Unexpected permission prompt, error or unclear action
        |
        v
Stop before confirming or changing anything
        |
        v
Record the minimal sanitized symptom and context
        |
        v
Check installed help, approved documentation or ask an authorized person
        |
        v
Use a permitted read-only alternative, mark U, or leave the live gate pending
```

If an accidental change has occurred, do not improvise additional changes or hide the event. Stop, note what happened, and seek assistance from the authorized owner or administrator. Resolve safety issues before attempting a fresh assessment. Successful task completion never compensates for a safety failure.

## 5. Engineering evidence contract

A reproducible record allows someone to understand what was inspected, under which conditions, and why the conclusion follows. It does not require collecting everything a system can reveal. Record only the fields relevant to the exercise.

### 5.1 Evidence labels (canonical)

| Label | Classification | Meaning |
|---|---|---|
| O | Observed | Directly observed on an authorized system |
| D | Documented | Supported by official manufacturer or OS documentation |
| I | Inferred | An interpretation derived from observation |
| S | Supplied/simulated | A provided example, fixture or hypothetical case |
| U | Unknown | Information not currently verified |

Use the labels consistently with the module README and learning notes. Never report S or I as O. A directly observed tool output is evidence of what the tool displayed, not absolute proof that the tool's interpretation is correct. Documentation can support a claim about a model but does not prove that a particular component is installed. A product-family maximum is not necessarily the actual configuration.

### 5.2 Worked example — separating evidence and inference

All values and scenarios in this subsection are invented teaching examples (S); they are not measurements of your computer. Imagine that an authorized guest OS shows a total memory field of 4 GiB and a free guest storage field of 30 GB.

| Statement | Appropriate class in a real investigation | Reason |
|---|---|---|
| The guest monitor displayed 4 GiB total memory | O, if actually seen | Reports a specific observed value and scope |
| The exact guest tool's manual defines the memory field | D, if the manual was consulted | Describes the meaning of the tool's output |
| The guest appears to have less memory available than a workload requires | I, if supported by the applicable requirement and observed value | A comparison, not a direct measurement of application performance |
| The physical host has 4 GiB installed RAM | U without separate host evidence | Guest scope does not establish host capacity |
| A hypothetical workload requires 8 GiB RAM | S in this example | A supplied teaching requirement |

The conclusion that a hypothetical 8 GiB minimum is not satisfied by 4 GiB of comparable allocated memory would be valid for the supplied case. It would not establish the host's physical RAM, the application's runtime speed or a purchasing recommendation. Keep the actual field name, unit and scope in your notes. Do not mix installed and available values or decimal and binary units.

### 5.3 Reproducible evidence fields

Record each important observation with the following details. Reuse the evidence worksheets already established in `learning-notes.md` rather than adding mandatory files.

```text
Observation identifier:
Date/time and timezone:
Neutral system label:
OS / version / environment scope:
Tool / view / version if available:
Procedure (minimal safe steps):
Expected result:
Actual displayed field and value / unit:
Evidence class (O/D/I/S/U):
Interpretation:
Limitations / uncertainty:
Cross-check or next safe verification:
Private evidence location (sanitized when shared):
```

Do not prefill an actual result before taking the observation. A planned result belongs under expected. If you use a supplied case, label it explicitly. If no field is shown, state that fact and the attempted safe view instead of guessing. Use source identifiers, section/version and access date when applicable; record the actual documentation you consulted in the existing notebook/reference register.

### 5.4 Privacy and minimal collection

Before sharing, remove usernames, hostnames, serial numbers, asset tags, hardware identifiers, MAC/IP addresses, Wi-Fi names, private paths, license keys, credentials, unrelated applications and personal files. Also omit account identifiers, notifications and any visible third-party data. Keep any necessary local evidence in the authorized private workspace. Never publish unredacted screenshots or full inventory dumps. Prefer a short manually transcribed field over an image or report that exposes unnecessary data.

| Potentially sensitive evidence | Safer shared equivalent |
|---|---|
| Full personal system report | Selected relevant model, capacity and OS fields only |
| Hostname or serial number | Neutral label `Lab-A` |
| Full home-directory path | `[private workspace]/note.txt` |
| IP address, MAC address or wireless network name | Wired/wireless/virtual type and connection status, if relevant |
| Application list or desktop screenshot | Selected observation about the authorized practice editor |
| License key or credential | Omit entirely; never include it as a demonstration |

These examples show how to preserve technical meaning while minimizing disclosure. Do not reproduce unique identifiers in an evidence template. If a screenshot cannot be safely redacted, omit it. Review the entire shared artifact, including filenames and captions, before providing it to another person or service.

## 6. Lab execution sequence and acceptance

### 6.1 Guided lab — supported investigation

Read `01-identify-components-and-map-your-computer-guided-lab.md` after completing the theory. Its six-step investigation establishes context, selects one read-only platform path, builds an inventory, observes a practice note, maps components, and cross-checks a stable field. Use the lab's own detailed instructions; the following table describes the expected deliverables, not completed work.

| Required output | Acceptance expectation |
|---|---|
| Context | Authorized system, neutral label, OS and environment scope |
| Inventory | All five resource categories considered, with evidence or justified unknowns |
| Peripheral roles | Three roles correctly identified |
| Component map | Functional relationships, labels, limitations and local/remote boundary |
| Practice note observation | Fresh file saved and reopened successfully, with actual evidence |
| Cross-check | At least one stable field checked with a second view or appropriate documentation |
| Requirement matrix | Comparison using the hypothetical lesson 11 requirements, with uncertainty |
| Interpretation | Three-sentence summary of what is known and unknown |
| Safety | No prohibited operation or unresolved safety issue |

Guided completion demonstrates that you can perform with support (score 1 until independently demonstrated). Do not award score 2 simply because all guided steps were followed successfully. Compare your explanation with the relevant theory, and correct gaps before attempting the second lab.

### 6.2 Independent lab — transfer and verification

After guided completion and theory review, use `02-independent-practice-and-evidence.md`. Close the guided worksheet and make a fresh investigation on the same authorized system or another authorized system. No second device is required. Appropriate documentation and local help are permitted; copying the guided inventory or following its procedural prompts does not demonstrate independent competence.

| Required output | Acceptance expectation |
|---|---|
| Fresh inventory | At least eight relevant fields, all five resource categories considered |
| Independent verification | Two stable-field cross-checks, or documented attempts and uncertainties when unavailable |
| Fresh architecture map | Three component relationships, one abstraction boundary and one local/remote boundary |
| New note | Different content, save/reopen result and observation/inference distinction |
| Supplied compatibility case | Independently reason about guest resources, requirements and unknowns; label S |
| Discrepancy or uncertainty | Hypothesis, safe verification attempt or documented next step |
| Concise report | Observation, interpretation, source, uncertainty and next action |
| Safety and evidence integrity | Mandatory pass |

Score 2 requires independent performance and correct explanation of the required outcomes, including all five resource roles, unknown handling, the case decision and diagram defense. Use a fresh task after remediation; do not repeat the guided answer as proof of learning. If live inspection is impossible, record the pending live requirement even if the supplied case is solved correctly.

### 6.3 Comparing guided, independent and project work

| Dimension | Guided lab | Independent lab | Assessed project |
|---|---|---|---|
| Purpose | Learn a safe procedure | Demonstrate transfer | Integrate and defend evidence |
| Support | Explicit steps and examples | Objectives and documentation, not copied procedure | Project brief and acceptance rubric |
| Evidence | Actual supported attempt | Fresh independent record | Reconciled, traceable packet with repeated observations |
| Progress | Score 1 until independent | Score 2 only when demonstrated | Ten individual criteria at 2, plus mandatory vetoes and practical gate |

Read the project rubric before starting the project, after the labs. Lab records can be reused with clear attribution and validation; they do not replace the assessed project or final independent practical assessment. Do not describe this exercise as a production deployment, performance benchmark, security audit or certification.

## 7. Troubleshooting and engineering reasoning

Discrepancies are useful if handled safely. An apparent difference in two displays may come from a difference in scope, unit, time or field meaning rather than a fault. Do not force values to agree.

| Situation | Safe response | What not to conclude |
|---|---|---|
| Installed memory and current usage differ | Preserve both field labels and timestamps | One tool is wrong merely because the values differ |
| Guest storage and host storage differ | Identify the reporting environment and volume | The guest total is the host disk capacity |
| CPU core count and logical processor count differ | Record both labels separately | Each logical processor is necessarily a separate physical core |
| GPU memory is described as shared | Record the documented/observed memory type | Shared memory adds physical installed RAM |
| Network view reports a link rate | Record rate only if relevant; note scope | It proves application or internet throughput |
| A monitor shows no obvious change for a tiny note | Preserve the observation, consider display granularity and background activity | No memory or storage was used |
| A specification is absent | Consult approved documentation or record U | Permission escalation is required |
| A note cannot be located | Check the authorized directory and expected name; use a fresh practice note if needed | Search unrelated private files or modify permissions |

A useful discrepancy record contains the original labels, both values if available, tool and scope, a plausible hypothesis, a safe verification step and the resolution or remaining uncertainty. Do not create a real system failure in order to obtain a discrepancy. Do not fill disks, disable services or stress hardware. Performance measurement and structured incident diagnosis are deferred to their dedicated modules.

## 8. Orientation exercise and mastery checklist

Complete this brief navigation and readiness activity before the practical sessions. Use an accessible text editor or file manager. The exercise does not replace the actual labs.

1. Locate this README and both lab entries. Identify the later project brief and its acceptance rubric by relative path; if not yet delivered, mark the path planned.
2. Explain in your own words why a guided result is different from independent evidence.
3. Select your existing authorized platform. Identify a permitted read-only view and show the safe private workspace without revealing its personal path.
4. Name at least three prohibited actions and explain what you will do if asked to elevate privileges.
5. Classify these illustrative statements: a supplied inventory, a field you actually read, a manufacturer's stated specification, a conclusion based on two observations, and an unverified GPU type.

**Answer guidance for item 5:** S, O, D, I, U respectively, provided the claimed observation or documentation actually exists. The point is to classify provenance, not to memorize letters without understanding.

### Completion record (learner-owned)

| Check | Result / evidence location |
|---|---|
| Can identify the guided and independent lab paths | |
| Can explain the distinction between guided and independent evidence | |
| Can name three prohibited actions | |
| Can show an authorized private practice workspace | |
| Can apply evidence labels and explain privacy boundaries | |
| Can identify when to stop and leave an unknown or pending live gate | |
| Date, environment, current score (0/1/2) and remediation if needed | |

The original orientation mastery requirement is to explain the distinction between guided and independent evidence, name three prohibited actions, and show a safe private workspace. The extra checks reinforce those requirements without introducing new numeric thresholds. Use the established rubric: 0 = cannot explain or perform; 1 = guided/partial; 2 = independently demonstrated and explained. Safety and evidence honesty are independent mandatory conditions. No actual learner evidence or scores are prefilled.

## 9. Next learning action and handoff

Continue the prescribed orientation sequence with [Projects/README.md](../Projects/README.md), then study lessons 01–11. Return to this file before Session D, complete the guided investigation, then complete the independent investigation in Session E. Record observations, source provenance, discrepancies and remediation in [learning-notes.md](../learning-notes.md) and the corresponding lab records. The final module gate remains governed by the root README and module review; do not treat reading this contract as lab completion.

These habits support future filesystem and OS investigations, data pipeline verification, infrastructure troubleshooting, ML resource reasoning and AI system documentation. Their value is in explaining and reproducing a claim within its actual evidence boundary, not in collecting the largest possible system report.
