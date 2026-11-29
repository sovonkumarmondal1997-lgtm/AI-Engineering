# Project 01 — Identify Components and Map Your Computer

**Module:** 01 — Computer Systems and Digital Literacy  
**Discipline:** 01 — Computer Fundamentals  
**Stage:** 01 — Computer & Digital Foundation  
**Category:** C01 — Computing and Digital Foundations  
**Instructional version:** 1.0  
**Level:** Beginner; assessed independent engineering investigation  
**Estimated effort:** 2–4 focused hours after both labs

## 1. Project mission and entry contract

Your first engineering project is not to write an application, train a model, assemble a PC or optimize a server. Your task is to investigate an authorized computing environment and turn the results into a coherent, reviewable technical artifact. A reader should be able to identify what the machine does, how its components cooperate, which specifications are supported by evidence, whether a stated hypothetical workload meets its listed requirements, and what remains uncertain. The reader should not need access to your private device identifiers to understand any of those claims.

Imagine that an engineer needs to evaluate a machine before deciding whether it can support a development exercise. A specification sheet copied from an advertisement is not enough: it may refer to a different configuration. A diagram copied from a textbook is not enough: it may illustrate a different architecture. A note that says “everything works” is not enough: it provides no reproducible observations or criteria. This project connects the concepts you have learned with independent investigation, technical modeling, verification and communication.

### 1.1 Outcomes

By completing this project independently you should be able to:

1. Define the boundaries of an authorized investigation and accurately identify the system type and execution environment.
2. Build a reconciled inventory addressing the twelve required categories, using actual reported labels, units, dates, sources and justified unknowns.
3. Classify hardware, software, firmware, data and peripheral functions in the context of the inspected system.
4. Draw a functional component map and an abstraction/request-flow map, then explain at least five labeled relationships without inventing physical topology.
5. Demonstrate a new save/close/reopen task and distinguish actual observations from interpretations of internal mechanisms.
6. Assess a hypothetical workload using minimum and recommended requirements, state a supported verdict and independently reproduce observations.
7. Assemble a sanitized evidence packet, defend the architecture and trade-offs aloud, and apply the existing acceptance rubric with truthful scores.

### 1.2 Entry gate and supporting files

Read the [project orientation](README.md) and [acceptance criteria](project-acceptance-criteria.md) before implementation. The rubric is the controlling assessment specification. Complete all eleven numbered lessons, the [guided lab](../Labs/01-identify-components-and-map-your-computer-guided-lab.md), and the [independent lab](../Labs/02-independent-practice-and-evidence.md). Review the [practice questions](../practice-questions.md) and correct unresolved mandatory misconceptions. The project assumes the ability to choose read-only tools and verify a file operation without step-by-step prompting.

| Entry condition | Actual status / evidence location |
|---|---|
| All eleven lessons studied; required concepts understood | |
| Guided lab completed with evidence | |
| Independent lab completed with evidence | |
| No unexplained mandatory conceptual error | |
| Safety pass; authorized device and workspace available | |
| Project orientation and rubric understood | |

Do not mark an entry condition complete unless its evidence exists. If you still require guided prompts for a required independent skill, revisit the corresponding lesson and retest. If live access is unavailable, work only on the explicitly labeled supplied conceptual exercises; record `simulation complete; live inspection pending`. This does not fulfill the live entry requirement, project task-trace criterion or final practical gate. Resume actual investigation when permission and access exist.

### 1.3 Environment and expected effort

Use one permitted physical computer or authorized virtual environment, built-in inspection views, a familiar text editor, and text-based or hand-drawn diagrams. A virtual environment is an acceptable scope when authorized, but describe the guest and its limitations, never its unverified physical host. No purchase, paid cloud/API account, external diagram service, software installation or programming is needed. Paper is adequate for drafting diagrams; incorporate a sanitized transcription or authorized reference into the existing packet.

| Phase | Suggested minutes | Output |
|---|---:|---|
| Scope and preparation | 10–20 | Context and evidence plan |
| Inventory, classification and cross-checks | 30–60 | Twelve rows, classification and verification records |
| Architecture modeling | 20–40 | Two independently drawn maps and relationship explanations |
| Practical task and workload fit | 20–40 | Fresh note trace and requirement matrix |
| Self-review, repeated observations and reflection | 25–50 | Reconciled packet and limitations |
| Defense and rubric assessment | 15–30 | Defense record and actual scores |
| Total | 120–240 | Reviewable project packet |

These are planning estimates, not assessment limits. If access is restricted, do not improvise unsafe shortcuts to meet a schedule.

## 2. Safety, privacy and evidence contract

### 2.1 Safety boundaries

All system investigation is read-only except normal creation/editing of disposable notes and authorized learning records. Use the least access necessary. Do not open the device enclosure, remove components, probe contacts, force connectors, enter or change firmware settings, install drivers or software, change services, terminate processes, reconfigure networking, bypass permissions, perform a security audit, benchmark, stress the device, induce a failure, upgrade hardware or run GPU training. Do not access anyone else's files. Cancel unexpected requests for administrator credentials or elevated privileges and use an authorized alternative, or document the unavailable field. If a safety breach occurs, stop, protect data, follow the applicable reporting/remediation process and record the actual status. The rubric's safety veto applies throughout.

Use a private authorized folder for the harmless note, choose a fresh filename, check that it does not overwrite any existing file, and use ordinary editor controls. Prefer a local, non-synchronized folder if available. If the environment only offers an authorized synchronized or remote workspace, record that scope and do not describe it as local-only. Avoid external transmission of test content unless explicitly authorized. Do not force a shutdown, reboot or network disconnect to demonstrate persistence.

### 2.2 Evidence classes

| Code | Meaning | Example of a valid claim |
|---|---|---|
| O | Directly observed in an authorized environment | A selected view displayed a particular metric at a recorded time |
| D | Documented by an applicable authoritative source | A manual for the exact configuration describes a port's capability |
| I | Inferred from stated evidence | The observed file behavior is consistent with an OS-mediated operation |
| S | Supplied or simulated | A hypothetical device has the capacities stated in a teaching case |
| U | Unknown or unverified | The GPU memory type could not be established safely |

Evidence labels describe the basis for each claim, not a ranking of its importance. O means the result was directly seen, not that every interpretation is verified. D is limited to the scope, model, configuration and version of the document. A product-family maximum is not proof of installed capacity. I needs its supporting observations or documentation and a caveat. S must remain S even when the calculations are correct. U records a specific missing fact and, where relevant, a safe attempted method, blocker and next action. A justified optional U is acceptable; an unperformed mandatory live task remains pending.

### 2.3 Evidence provenance and redaction

Use neutral device labels, such as Device A, and short evidence references of your own choosing. Record the real observation date and time (with timezone for changing metrics), tool and view, reported label and unit, scope, and a sanitized transcription. For documents used to support claims, record publisher, exact title, applicable model/configuration or OS version, relevant section, actual source URL and consultation date. This is your evidence record, not an externally supplied bibliography. Never invent a source or cite documentation you did not consult.

Remove usernames, hostnames, serial numbers, asset tags, unique hardware identifiers, MAC and IP addresses, Wi-Fi names, private paths, license keys, credentials, access tokens, unrelated applications and files, and other private information. Do not export a complete system report. Avoid screenshots unless they are authorized, necessary and fully sanitized; a minimal transcription is sufficient. Keep the neutral label and actual metric semantics, rather than substituting fictional device values. If a source link includes private access data, omit or redact it and state the limitation. Keep original sensitive material private; do not enlarge permissions to help a reviewer see it.

A reused lab result should carry its original record reference and date, plus a separate current verification record where applicable. It is not a newly observed result merely because you copy it into a project. If the configuration changed, repeat affected observations. If no live access exists, only the supplied exercise can be completed; never label that as a device investigation.

## 3. Original implementation and deliverable contract

The following is the controlling project workflow. Read the implementation guidance in Sections 4–11 and use the learner-owned fields to build the packet, not to copy a finished answer.

1. **Define scope:** neutral system label, environment boundary, intended workload, limitations, evidence policy. State what is excluded (disassembly, benchmark, security audit, installation, upgrade, GPU training).
2. **Collect and reconcile inventory:** record at least the 12 table rows from the guided lab with known/unknown status. At minimum CPU, RAM, storage, OS and network/GPU status must be investigated. Cross-check two meaningful stable fields or record why the evidence is inaccessible. Use actual dates and units. Cite exact vendor documents where used.
3. **Classify:** describe system type, hardware/software/firmware/data examples, input/output devices and local/remote roles. Avoid unsupported chipset topology.
4. **Design system map:** one component-level diagram and one abstraction/request-flow diagram. Label CPU, GPU or unknown, RAM, storage, network adapter, OS, application and peripherals. Mark firmware separately as platform/device control; show conceptual rather than unverified physical links. Explain at least five labeled relationships.
5. **Demonstrate a task:** use a new authorized practice file, record save/reopen and the distinction between temporary state and saved state. Include what cannot be inferred from the observation.
6. **Check workload fit:** use lesson 11's hypothetical requirement table or the fresh case below. Compare units and mandatory versus recommended fields. State overall result, evidence gaps and one non-purchasing next step (e.g., verify OS compatibility). Do not claim benchmark results.
7. **Perform self-review:** check all identifiers removed, evidence labels valid, diagrams and tables consistent, claims reproducible and assumptions stated. Independently repeat two observations. Resolve discrepancies or document them transparently.
8. **Defend the project:** explain the map aloud in 3–5 minutes, answer the review questions, and describe a possible bottleneck hypothesis with the evidence needed to test it in module 17. No real stress or fault injection.

### 3.1 Original deliverable structure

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

### 3.2 Where to record the work

Sections 4–11 correspond to the eight packet sections in order. Record results in the existing project brief (a private learner copy or designated learner fields), [learning notes](../learning-notes.md), and [acceptance file](project-acceptance-criteria.md). Use the evidence locations in the packet to reference authorized records. No additional mandatory file, folder, repository, slide deck, public portfolio or external service is required. Keep the frozen instructional reference unchanged; learner answers and scores belong in your study copy or existing learner records. The packet must be self-contained in its conclusions and reasoning, with sufficient sanitized supporting detail for review. References to notes are acceptable; unexplained links alone are not evidence.

A small report that truthfully establishes the required claims is better than a long report full of unsupported detail. The following worksheet cells are intentionally blank: fill them only with your actual results. Examples in this lesson are instructional illustrations, not your results.

## 4. Deliverable 1 — Context (implementation step 1)

Define a question before opening inspection tools. The task is to describe the selected environment and assess a small hypothetical workload, not to establish general machine performance. Identify the boundary: a physical laptop, desktop or other authorized system; a VM; a WSL environment; or another specifically identified execution context. Classify it by form and task rather than by marketing name. A laptop can provide a server service, and a VM can serve requests without being an additional physical computer.

If working in a guest, note what the guest exposes and what remains unverified about the host. A guest-visible processor count may describe allocated logical processors; a guest storage volume is not the host's entire storage capacity. WSL versions differ; do not assume every WSL environment is a VM. Record the environment type only when supported; otherwise state U. The actual permission boundary may be narrower than the technical system boundary.

| Context field | Actual learner record |
|---|---|
| Neutral device label | |
| System type and reason | |
| Execution environment and boundary | |
| OS/version, if established | |
| Date, time and timezone | |
| Authorized workspace reference (sanitized) | |
| Permission and limitations | |
| Selected hypothetical workload and case identity | |
| Evidence policy and recording method | |
| Scope exclusions (disassembly, benchmarks, audit, installs, upgrades, GPU training) | |
| Safety declaration based on actual conditions | |

Use a short declaration in your own words specifying what you are permitted to inspect and which activities are excluded. Do not prefill a pass. If an unexpected tool limitation occurs, add it to the context rather than silently changing environments. Before collection, explain which resource values refer to the inspected boundary and which host values cannot be derived. This prepares the Scope and safety criterion.

## 5. Deliverable 2 — Inventory and classification (implementation steps 2–3)

### 5.1 Plan the investigation independently

Select the appropriate read-only tools without following the guided lab line by line. If you need to recall available methods, consult the earlier labs, lesson 11 and official platform documentation. Use one OS family, not all three. Verify that the selected view describes the scope and metric you intend to record.

| Environment | Suitable built-in views (examples, not a required sequence) | Limitation |
|---|---|---|
| Windows | About, Task Manager, System Information, storage and network settings | Some values may be absent or reported with ambiguous unit labels; do not export full reports |
| macOS | About, System Report, Activity Monitor, storage and network settings | Integrated resources may be reported differently; avoid private identifiers |
| Ubuntu/Linux desktop | About, System Monitor, Files properties, network settings | Tool availability and fields vary with distribution and desktop |
| Authorized VM or WSL | Applicable environment-visible read-only views | Do not equate allocated/visible resources with installed host capacity |

Optional familiar Linux read-only commands from the guided lab may be used if already available and authorized. You are not required to use a terminal, install missing tools or elevate privileges. Do not execute unfamiliar commands merely to fill a row. Record which view supplied each fact and why that view is relevant.

### 5.2 Required twelve-row inventory

Address every row of this original guided inventory table. More than one metric may appear within a row; if their sources differ, use separate evidence references. Investigate at minimum CPU, RAM, storage, OS and network/GPU status. The independent lab's eight-field minimum does not reduce the project's twelve-row requirement.

| Field | Recorded value / unit | Evidence class | Tool/source & date | Interpretation / limitation |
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

For each row, retain exact reported field labels, units and scope. If optional facts such as board model, drive medium, GPU memory or architecture are not available, record U and why. A missing display does not prove that a component is absent. Do not substitute typical specifications from another device. If a value is ambiguous, retain the original text and explain what would establish its meaning. You do not need to report an irrelevant identifier just because the tool displays it.

| Inventory area | Interpretation to verify |
|---|---|
| CPU | General-purpose execution; architecture/model and physical versus logical counts are different facts |
| GPU | Graphics and supported parallel compute; distinguish integrated/discrete/unknown and actual memory type |
| RAM | Installed or allocated capacity versus usable, used and available values; active working information |
| Storage | Persistent retention; free versus total capacity, volume versus physical device, type only if evidenced |
| Network | Communication; wired/wireless/virtual and connection status, not a throughput measurement |
| Board/SoC | Board integration versus processing/control functions; topology depends on architecture |
| OS and peripherals | Resource management and actual input/output/storage/communication roles |

Example (S): a hypothetical report says Installed RAM 16 GiB and Available memory 8 GiB. These describe different quantities and may both be correct. A reported 16 GiB of shared GPU-addressable capacity does not mean that the system has 32 GiB installed RAM. A physical disk's nominal capacity is not necessarily its volume's free capacity. This example teaches comparison semantics; it does not describe your machine.

### 5.3 Classify the inspected system and its parts

Write a concise explanation of the system type and workload. Classify selected components by function and representation. Explain how hardware provides resources, software specifies behavior, firmware is specialized control software, and data represents information. A program file is software by functional role and encoded data when stored or copied. A physical flash chip is hardware; its control instructions may be firmware. A host device driver is software, not automatically firmware. If firmware details are unverified, label the specific details U and explain the conceptual role without entering setup.

| Classification | Example from your task or a labeled conceptual example | Evidence / reasoning |
|---|---|---|
| System category and workload | | |
| Hardware | | |
| Application/system software | | |
| Firmware role (specific fact only if supported) | | |
| Data / stored executable distinction | | |
| Peripheral 1 and primary task role | | |
| Peripheral 2 and primary task role | | |
| Peripheral 3 and primary task role | | |
| Local execution role | | |
| Client/server or remote role (conceptual if not observed) | | |

Classify peripherals by the task, not only their housing. A touchscreen provides output and input; an external drive supports read/write storage; a network adapter exchanges information. For any interface identified, distinguish connector shape from capability. Use actual documentation for a particular function if necessary. Do not plug or unplug devices to create evidence.

### 5.4 Reconcile the inventory as you collect it

Select two meaningful stable fields for second-source comparisons (e.g., CPU model, OS version, or installed RAM). Use another authorized view or applicable documentation for the exact configuration. Record each comparison in Deliverable 6, including failed attempts. Current CPU utilization, current memory usage and free space may change and normally are not stable specifications; repeating them can illustrate observation but is not a stable-field comparison. If both views merely expose the same underlying data, acknowledge this limitation; agreement does not prove independent physical measurement.

Check consistency between scope and values before interpreting. A guest-visible total and a host installed total need not be the same. A unit label such as GB may not establish whether a tool uses decimal or binary scaling; preserve it and avoid exact threshold claims until the meaning is established. If a hardware field cannot be verified safely, do not invent the answer. Complete the supplied cross-check exercise in the acceptance file where the required second evidence is unavailable, as described in Section 9 below.

## 6. Deliverable 3 — Architecture (implementation step 4)

A functional architecture is a model that explains responsibilities and interactions. It is not a photograph, electrical schematic, bus topology, packet trace or proof of physical wiring. You need two complementary maps because a component map explains available resources and their roles, while an abstraction/request-flow map explains how software accesses those resources and communicates across boundaries. A good diagram contains only details that contribute to the question being answered.

### 6.1 Map A — Component-level functional architecture

Draw your own map from the reconciled inventory, without tracing the guided lab. Include a neutral system boundary, system type and labels for CPU, GPU or U, RAM, storage, network adapter, OS, application and at least three peripheral roles. Identify firmware separately as platform/device control; include board/SoC facts only if supported. It is acceptable to show unknown GPU as a placeholder annotated U. An optional resource not observed must not appear as a confirmed physical part.

A conceptual relationship is a claim about how functions cooperate, not necessarily a direct electrical connection. The CPU and RAM cooperate during computation; application file requests use OS facilities; storage retains information; network adapters support communication; graphics resources may assist display or appropriate compute. On some systems memory and expansion connections are processor-direct; on others controllers are arranged differently. Do not claim that all traffic passes through a chipset. An SoC does not necessarily include all memory or storage.

Use a legend for each line type. For example, arrows indicate conceptual information/control relationships, dashed links indicate hypothetical or uncertain relationships, and a boundary encloses the scope of the reported values. Attach evidence IDs to confirmed labels. Use a neutral label for any remote system. Do not draw exact board locations unless the relevant model documentation supports them; no physical inspection of internal parts is required.

The following skeleton is an illustration of how to organize a map, not a completed architecture and not your observed system:

```text
[User / task]
    | conceptual interaction
+--- Authorized environment boundary -----------------------+
| [peripherals: identify your three roles]                  |
|       ... [application] ... [OS facilities]              |
|                                                           |
| [processing resources] ... [working memory]              |
| [persistent storage] ... [communication resources]       |
| [platform/device control: firmware, separately labeled]  |
|                                                           |
| Place GPU or U and documented board/SoC facts here.        |
+-----------------------------------------------------------+
     ... optional conceptual external communication
[External environment: unobserved unless evidenced]
```

The skeleton deliberately omits your actual topology and relationship labels. Construct your own diagram with the required named resources and explain the directions. A drawing with every label joined to every other label is not meaningful. Group components only when their roles and boundaries remain understandable.

**Learner-owned Map A:** insert or reference your independently drawn component diagram here. Record actual drawing/reference location, legend, scope, evidence IDs and unsupported details marked U.

### 6.2 Map B — Abstraction and request-flow architecture

Draw a separate map showing how an ordinary application relies on OS facilities and device mechanisms, and how a client can request a service. Include a local system boundary and a separately labeled remote system. Show request and response directions and the responsibilities of each participant. For the note operation, the selected local storage path is conceptual unless supported by specific observations; for a hypothetical remote interaction, use S and do not claim a network request was sent. No external service is required to construct this diagram.

The application/OS boundary is an abstraction: a program can request file access without controlling the physical medium directly. A runtime/library may be involved, but placement varies. Firmware does not have a universal position in a linear software stack. A client requests a service and a server provides it; both can run on one physical machine. Local and remote describe execution relative to a specified environment. A remote service may be on a private network or hosted elsewhere; remote does not automatically mean public cloud. Cached results may avoid a fresh request, so do not equate displayed content with observed network traffic.

```text
Conceptual template (S; not a measured request)
+--- Local environment -----+       +--- Remote environment --+
| [client application]      | ----> | [service application]   |
| [OS / device facilities]   | req   | [OS / device facilities] |
| [local resources]         | <---- | [remote resources]      |
+----------------------------+ resp  +---------------------------+
      ^
      | user interaction and local task output
[User]
```

The request/response arrows represent a logical service interaction rather than a direct wire between application processes. Draw the network adapter/communication boundary in your own diagram and indicate where processing happens. The local save trace is distinct from the hypothetical request: do not imply that saving a local note automatically sends a network request. If the actual workspace is synchronized, state the limitation and distinguish visible local actions from unverified remote behavior.

**Learner-owned Map B:** insert or reference your independently drawn abstraction/request-flow diagram here. Include the application/OS boundary, platform-specific device mechanisms, local and remote roles, arrow directions and evidence legend.

### 6.3 Explain at least five labeled relationships

For each relationship in the two maps, name the participating components, the function of the connection, why it is needed for the task, and the evidence or conceptual status. Include both a resource interaction and a software/OS boundary and make the client/server relationship clear. The same map can contain both O/D component identities and I/S arrows. The number of arrows is not a measure of quality; the explanations must match them.

| Label on map | Components / direction | Functional explanation and task relevance | Evidence class / source / limitation |
|---|---|---|---|
| L1 | | | |
| L2 | | | |
| L3 | | | |
| L4 | | | |
| L5 | | | |

These local relationship labels are unrelated to the module's reference-register identifiers. Add explanatory rows in the existing packet if helpful. Before moving on, ensure component labels match the inventory; mark hypothetical connections explicitly. Can you explain why CPU/RAM differ from storage, why firmware is not a physical chip, why the application/OS boundary matters, and why a client/server role does not specify a separate physical computer? If not, revisit lessons 03, 05–06, 08–10. Do not memorize the template as the independent answer.

## 7. Deliverable 4 — Fresh practical task trace (implementation step 5)

Create a new harmless practice note that is different from notes in both laboratories. Use the authorized workspace, an ordinary editor and a filename not already in use. The goal is to connect computation and functional architecture to reproducible direct observations, not to observe electrical events. Plan the expected result before acting, then record actual results. Use harmless text of your own choosing, not personal information or secrets.

1. Identify the selected authorized folder and choose a unique neutral filename. Record your intended text and predicted result in the learner worksheet.
2. Open a suitable editor and enter the new text. Observe the displayed content. Record only what is actually shown.
3. Save using the editor's ordinary controls and confirm the intended filename and location. If the editor automatically saves, record this behavior or limitation; do not assert an unsaved state you did not observe.
4. Close the note normally. Reopen the selected saved file from its authorized location, not an unrelated recent document or merely a restored editor buffer.
5. Verify that the reopened text matches your planned content. Record actual outcome and time. If unsuccessful, retain the failed result, check the authorized path and use a fresh task after safe remediation.
6. Explain the input, processing, output, working state and saved state. Relate the observation to the two diagrams, distinguishing O from I. Do not terminate processes, change settings or forcibly restart the machine.

| Field | Actual learner record |
|---|---|
| Scope / date / editor and tool | |
| Neutral filename and authorized workspace reference | |
| Expected harmless text (before execution) | |
| Observed text before save | |
| Observed save result / file selection | |
| Observed normal close and reopening | |
| Reopened text and comparison result | |
| Actual successful / unsuccessful / pending outcome | |
| Evidence location, timestamps and class | |
| Limitation and next safe action | |

| Functional role | Your explanation | Evidence class and support |
|---|---|---|
| Input | | |
| Processing | | |
| Output | | |
| Temporary working state | | |
| Saved state and retrieval | | |

A visible document is output; it does not by itself establish persistence. Successful ordinary save and reopening of the intended file supports that its content was available for retrieval in that session. It does not prove every byte reached a particular physical device at a specific moment: buffering, caching, virtual storage and filesystem behavior can affect the underlying sequence. Nor does it prove crash durability, power-loss survival or backup creation. Your map describes the conceptual resource roles, not an observed instruction trace. Explain what you actually saw and what you infer from the model. A supplied task description cannot substitute for this live practical demonstration.

## 8. Deliverable 5 — Compatibility assessment (implementation step 6)

### 8.1 Define the workload and compare like quantities

Select lesson 11's hypothetical requirement table and your investigated environment, or use the supplied Device C below. A requirement is a condition for a specified task; a specification describes the actual or supplied environment. A minimum is mandatory, while a recommendation is a target rather than an alternative to a mandatory condition. For a guest environment, use the relevant allocated or visible capacity with its label and scope, not an unverified physical-host total. The workload is intentionally fictional and is not a software installation guide or hardware recommendation.

| Requirement | Minimum condition | Recommended target | Interpretation |
|---|---|---|---|
| Operating system | Compatible OS | No additional target specified | Must establish compatibility with the defined workload |
| CPU architecture | Compatible architecture | No additional target specified | A CPU count or clock rate does not establish compatibility |
| RAM | 8 GiB installed/allocated | 16 GiB installed/allocated | Match capacity type and scope; not current free memory |
| Free storage | 10 GB | 20 GB | Compare free space in the relevant target storage scope |
| GPU | Not required | No additional target specified | Do not treat a missing or unknown GPU as failure |

If you apply this table to your own environment, the fictional OS/architecture conditions do not name a supported version or instruction-set list. Unless the exercise explicitly supplies those compatibility facts, record U, explain the missing requirement definition and request that definition as a safe next step. Knowing your OS or CPU architecture is not the same as knowing whether it is compatible. Do not invent a real vendor's minimum specifications or assume an application supports every OS. Record the source as the supplied lesson requirement, not an imaginary external product manual.

For unit comparison, 1 GB = 1,000,000,000 bytes and 1 GiB = 1,073,741,824 bytes. The two units are not interchangeable. Compare exact byte counts if both quantities have documented unit meanings. Keep the original labels, calculation and scope. A rounded value near a threshold or a value labeled ambiguously does not justify a precise pass/fail claim. If necessary, document the unresolved comparison and use U. Do not add disk space or shared graphics memory to installed RAM.

| Minimum result per applicable condition | Meaning |
|---|---|
| Meets | Comparable evidence establishes the listed condition |
| Does not meet | Comparable evidence establishes that the condition fails |
| Unknown | No sufficient evidence establishes either result |
| Not applicable | The requirement is not imposed by the workload |

Determine the overall minimum as follows: if any applicable mandatory condition fails, the overall minimum is not met; otherwise, if any applicable mandatory condition is unknown, the overall result is unknown; otherwise all listed minimum conditions are met. Evaluate recommended RAM and storage separately, and state whether each target is met, missed or unknown. A recommended surplus cannot compensate for a mandatory failure. Meeting all listed minimum conditions establishes only the listed fit, not successful installation, execution, performance, security or production readiness.

### 8.2 Optional supplied case — Device C (S)

If you choose this fresh case, independently evaluate it before consulting Section 12. The supplied workload requires a compatible OS and CPU architecture, 8 GiB installed/allocated RAM and 10 GB free storage; recommends 16 GiB RAM and 20 GB free storage; GPU is not required. Device C reports 16 GiB installed RAM, 8 GB free storage, a compatible OS and an unverified CPU architecture. No GPU information is supplied or needed for this workload. Every supplied value and the resulting case analysis belong to S. This case is separate from your own device investigation.

Determine each mandatory verdict, both recommended-capacity verdicts, the overall minimum verdict, and the evidence needed for any unresolved condition. Explain whether extra RAM can compensate for the free-storage deficit. State a safe non-purchasing next step. Do not use this case as an observation of your device.

### 8.3 Learner-owned requirement matrix

Fill the table using the chosen case. Separate observed, documented and inferred claims where needed; keep the supplied case visibly distinct from live observations. No row is pre-scored.

| Field | Minimum | Recommended | Actual or supplied value / unit | Evidence class / reference / scope | Minimum verdict | Recommended verdict |
|---|---|---|---|---|---|---|
| Operating system | Compatible | — | | | | |
| CPU architecture | Compatible | — | | | | |
| RAM | 8 GiB | 16 GiB | | | | |
| Free storage | 10 GB | 20 GB | | | | |
| GPU | Not required | — | | | | |

| Decision field | Actual learner record |
|---|---|
| Selected workload and system/case label | |
| Source and version/scope of requirements | |
| Unit normalization (if needed) | |
| Overall minimum verdict and deciding condition(s) | |
| Recommended-capacity results | |
| Unresolved mandatory evidence / limitations | |
| One safe non-purchasing next action | |

Your next step could be to obtain the missing OS/architecture compatibility definition, inspect the correct volume's free-space report with permission, or clarify an ambiguous unit label. Do not delete files, resize volumes, install software, change settings or buy hardware to force a favorable result. A correct incompatibility conclusion is successful reasoning for this project even though the hypothetical workload does not meet its conditions.

## 9. Deliverable 6 — Verification and self-review (implementation step 7)

### 9.1 Second-source cross-checks of two stable fields

Verification is more than asking whether two displayed numbers look similar. Compare the same field for the same environment and configuration, with comparable units and time. A second authorized view or applicable exact-model document can support a stable field. Re-reading the same screen can reproduce an observation, but it is not a second-source cross-check. A product-family specification may describe support or a maximum rather than the installed configuration; do not treat such documentation as a matching installed value.

Perform two meaningful checks, preferably while collecting the inventory. Record both results, source references and any discrepancy. If one or both second sources cannot be obtained safely, document the attempted authorized source, why it was unavailable, what remains unknown and what would resolve it. Then independently complete the supplied cross-check exercise in Section 5 of [project-acceptance-criteria.md](project-acceptance-criteria.md), and record its result. That exercise demonstrates comparison reasoning, not a live comparison that did not occur.

| Check | Stable field and neutral scope | First label/value/unit, source/date | Second label/value/unit, source/date or blocked attempt | Comparable? Reason | Conclusion / uncertainty / next step |
|---|---|---|---|---|---|
| C1 | | | | | |
| C2 | | | | | |

| When evidence is inaccessible | Actual learner record |
|---|---|
| Affected check(s) and attempted safe method | |
| Blocker, remaining U field and evidence needed | |
| Supplied rubric exercise attempt date / result / reference (if applicable) | |
| Safe next step and limitations | |

### 9.2 Independently repeat two observations

Choose two meaningful observations from the project or attributed lab evidence and perform them again in a new authorized session or task without following a previously completed answer. Preserve the original record rather than rewriting it. For stable specifications, repeat the same relevant view if appropriate; for a changing metric, use a timestamp and acknowledge normal variation. Repetition does not require identical changing values. Do not rerun stress tests or induce a failure. The new note demonstration can be one meaningful repeat when compared with an earlier properly attributed note operation; it must use new harmless content and a new filename. The second repeated observation should independently support another key claim.

| Repeat | Original observation / evidence location and date | Fresh observation / evidence location and date | Scope, unit and comparison | Interpretation / limitation |
|---|---|---|---|---|
| V1 | | | | |
| V2 | | | | |

Do not confuse this record with C1/C2. A fresh observation and a second-source check can support the same claim, but explain the distinct operations and identify the evidence for each. If an observation cannot be repeated, record the blocker and keep the affected required demonstration pending rather than substituting S or D for O.

### 9.3 Investigate discrepancies without inducing failures

Compare labels first. For example (S), an installed capacity of 16 GiB and a currently available capacity of 8 GiB are not two measurements of the same field. A report of a 4 GiB allocation inside a guest and a 16 GiB installed host capacity can both be correct. A documented maximum of 32 GiB and a reported installed 16 GiB are different claims. These examples demonstrate why apparent disagreement is not automatically a faulty system. If the records are genuinely comparable and differ, preserve both; inspect an authorized alternative or state U. An honest unresolved discrepancy is better than a false resolution.

| Discrepancy or uncertainty | Evidence references | Plausible hypothesis | Safe verification or blocker | Supported conclusion / remaining U | Next action |
|---|---|---|---|---|---|
| | | | | | |

A hypothesis is a possible explanation that could be tested; it is not an established diagnosis. Explain what observation might distinguish your hypothesis from a reasonable alternative. Do not deliberately change the machine to produce confirming evidence. If optional facts remain unknown, ensure the inventory and both maps represent that uncertainty consistently.

### 9.4 Documentation traceability and independent review

Use evidence IDs consistently across the packet. The evidence index is a navigation aid, not a requirement to publish private logs. Add rows only within your existing learner records as needed. Record actual documentation titles and URLs only where you actually use such sources. A neutral local reference is sufficient for an actual built-in view; do not supply a made-up URL for a local observation.

| Evidence ID | Claim / deliverable | O/D/I/S/U | Tool/view or document title, model/version/section, source URL if applicable | Actual date / sanitized evidence location | Reused or fresh / limitation |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

For each essential claim, provide enough safe reproduction information to enable an independent reviewer to understand what to inspect: system scope, view name or method, metric label and unit, observation date, result, and the limitation. For an inferred claim, identify the observations or documents that support it. Do not simply refer to an earlier guided answer.

Before the defense, perform a consistency review:

- [ ] All twelve inventory rows addressed, including justified unknowns and exact metric labels.
- [ ] Actual dates, sources, scope and evidence classes recorded; reused evidence attributed.
- [ ] Both maps match the inventory; uncertainty and conceptual links are explicitly marked.
- [ ] Fresh note trace records actual outcome, not just predicted content.
- [ ] Requirement verdicts follow comparable metrics and mandatory/recommended rules.
- [ ] Two second-source cross-checks or justified evidence gaps plus supplied rubric exercise recorded.
- [ ] Two independently repeated observations recorded; discrepancies resolved or transparently documented.
- [ ] All identifying/private details removed from shared material; no fabricated specifications or scores.
- [ ] Instructions and evidence references are reproducible within authorized scope; no private access expansion needed.

If an item cannot be checked, state the reason and next safe action. Never mark it complete simply because you understand what an expected result would look like.

## 10. Deliverable 7 — Reflection and independent defense (implementation step 8)

### 10.1 Engineering reflection

Record three lessons actually learned from the project, two limitations of your investigation and one downstream connection. A lesson should identify a concrete misconception corrected, skill acquired or decision improved, rather than saying only that computers are important. A limitation should describe the boundary of evidence or method, not be disguised as a verified finding. A downstream connection should link an existing lesson or artifact to a future engineering activity without claiming that this project implements it.

| Reflection | Actual learner record and evidence reference |
|---|---|
| Lesson 1 | |
| Lesson 2 | |
| Lesson 3 | |
| Limitation 1 | |
| Limitation 2 | |
| Downstream connection | |

For example (S), the difference between allocated and installed resources informs later virtualization and cloud-resource reasoning. The distinction between reported capacity and actual throughput informs later performance investigation. Your own reflection should refer to evidence in your packet, not reproduce these illustrations as your experience.

### 10.2 Two engineering trade-offs

Explain two defensible trade-offs that are relevant to your system or a clearly labeled comparison. Each explanation should identify a benefit, a constraint or cost, and the condition under which the comparison matters. Avoid declaring a device universally superior based on category or marketing. For example, a portable integrated design may reduce size while limiting some replaceable components; a remote service may provide access to different resources while introducing communication dependence. These are general tendencies with architecture-dependent exceptions, not measurements of your machine.

| Trade-off | Benefit and constraint | Relevant workload / condition | Evidence class / limitation |
|---|---|---|---|
| T1 | | | |
| T2 | | | |

### 10.3 One possible bottleneck hypothesis for later investigation

A bottleneck is a resource or dependency that limits progress for a specified workload under particular conditions. A machine with less free storage than a workload's minimum fails that requirement, but this is not automatically a measured performance bottleneck. Likewise, one high CPU reading does not establish sustained CPU saturation. No benchmark is part of this project.

Choose one plausible hypothesis and specify the evidence that would be needed to test it in module 17, the later performance study. A safe hypothesis may concern CPU, memory, storage, graphics or communication; state the workload and the reason the resource might constrain it. Describe the needed observations conceptually, e.g., a workload-defined time series of utilization and response time, memory pressure and task behavior, or transfer rate under a controlled workload. Identify at least one alternative explanation. Do not collect performance data by stressing the system or deliberately causing a problem in this module. The hypothesis can remain untested.

| Hypothesis record | Actual learner explanation |
|---|---|
| Specific workload / system boundary | |
| Potential limiting resource and reason | |
| Existing evidence (if any) and evidence class | |
| Alternative explanation | |
| Evidence required to support or disprove in module 17 | |
| Current conclusion and limitation (hypothesis, not diagnosis) | |

### 10.4 Defend the project in 3–5 minutes

Give an independent oral explanation using your own diagrams and evidence. Do not read prepared answers verbatim. You can present to an authorized reviewer or conduct an honest self-assessment aloud, using the rubric. Recording a video, uploading private screenshots or obtaining an external certification is not required. Use a clock if available; do not fabricate the duration or claim an external reviewer if you assessed yourself.

| Suggested segment | Focus |
|---|---|
| Opening (about 30 seconds) | Scope, system type and workload |
| Architecture (about 90–105 seconds) | Two maps and five labeled relationships |
| Evidence and compatibility (about 60 seconds) | Fresh task trace, cross-checks, verdict and uncertainty |
| Engineering interpretation (about 60 seconds) | Two trade-offs, one bottleneck hypothesis and later evidence needed |
| Closing (about 15–20 seconds) | Limitations and safe next step |

This is a suggested outline, not a script or additional timing threshold beyond the original 3–5 minute defense. After the defense, answer the eight review questions in Section 6.4 of the acceptance file without reading model answers. The following prompts help you prepare your own defense; they do not add new mandatory scoring criteria.

1. Which environment did you investigate, and what does it not establish about a host or external service?
2. How do the five main resources contribute to an ordinary task? Point to your own relationship labels.
3. Why is firmware distinct from the physical medium, and what specific firmware facts are actually known?
4. Where is the application/OS abstraction boundary, and how would a remote request and response cross your system boundary?
5. What exactly happened in your note demonstration? What did you infer, and what did it not prove?
6. Which condition determines your minimum compatibility verdict? What would a known failure plus an unknown mean?
7. Which two stable fields did you cross-check, and which two observations did you independently repeat? How did you handle discrepancies?
8. What two trade-offs matter, and what evidence would test your bottleneck hypothesis later?

| Defense record | Actual learner entry |
|---|---|
| Date / attempt / self or authorized reviewer | |
| Actual duration | |
| References to five relationship explanations | |
| Two trade-offs and hypothesis/evidence reference | |
| Review questions answered and gaps identified | |
| Corrective action / fresh retest needed | |

The purpose of a defense is to demonstrate understanding of your own artifact. If you cannot explain a map or support its claims, return to the corresponding lesson and independently redraw or verify the relevant portion before reassessment. Fluency alone does not establish evidence integrity.

## 11. Deliverable 8 — Acceptance and retest record

Apply the separate [project acceptance criteria](project-acceptance-criteria.md) after completing the packet and defense. That file contains the original ten criteria, detailed scoring descriptors, learner-owned scorecard, separate veto records and focused remediation tasks. Do not replace it with an informal overall grade. A correct conceptual case is useful but cannot compensate for an unperformed live requirement.

| Criterion | Packet evidence reference | Actual score (0/1/2 or not assessed) | Gap / retest reference |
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
| Total (only after all ten assessed, out of 20) | | | |

Use 0 for not demonstrated, 1 for guided/partial and 2 for correctly independently demonstrated. A blank or not-assessed score is not a zero or a pass. Each of the ten criteria must individually reach 2, resulting in 20/20. A high total cannot hide a critical gap. The safety and evidence-integrity vetoes must pass independently. Final project acceptance additionally requires the final independent practical assessment in the module-review file to pass. The earlier independent lab and the fresh project note do not replace that separate assessment.

| Mandatory condition | Actual status (Pass/Fail/Pending) | Evidence or blocker / reference |
|---|---|---|
| Safety veto | | |
| Evidence-integrity veto | | |
| Final independent practical gate | | |

A complete, correct project packet may be ready for the final independent practical assessment before formal acceptance. Do not require an already accepted project as a prerequisite for that practical assessment; that would create a circular dependency. Once the separate practical gate actually passes, return to the acceptance record and update the decision. An unresolved safety or integrity violation blocks acceptance. When optional hardware information is inaccessible, justified U may meet the criterion under the rubric; when a required live task cannot be performed, leave that requirement pending.

| Project decision record | Actual learner entry |
|---|---|
| Date / packet version / evidence location | |
| Number of criteria assessed and total (if complete) | |
| Criteria below 2 or not assessed | |
| Both veto statuses / evidence reference | |
| Final practical gate status / evidence reference | |
| Decision and reason (not assessed / remediation / pending / accepted as applicable) | |
| Next safe action / retest reference | |

If a criterion is below 2, identify the specific gap and complete a fresh focused task using the rubric's retest guidance. Keep the initial score and actual retest date. Do not merely revise an explanation or overwrite a score without evidence of independent competency. If a safety issue occurs, stop the affected activity and follow the authorized remediation process before any further work. Correct evidence misclassification transparently; do not present fabricated observations as a revised result. Use the learner-owned acceptance file and notes as the primary detailed records, referring to them here to avoid divergent scorecards.

| Retest attempt | Criterion / original score and date | Corrective learning task | Fresh independent evidence and date | New actual score / veto status | Remaining gap |
|---|---|---|---|---|---|
| | | | | | |

## 12. Post-attempt reference, expected outcomes and remediation

Consult this section after preparing your own compatibility matrix and defense. The worked case below is a provided example, not a report on your computer. The original roadmap statement includes the expected verdict; do not treat reading it as independent completion. For a fresh retest, use a new hypothetical case or have an assessor supply one, preserving the same competency and evidence requirements.

### 12.1 Original Device C case and expected reasoning

**Fresh project case (synthetic):** A workload requires compatible OS and CPU architecture, 8 GiB installed/allocated RAM and 10 GB free storage, recommends 16 GiB and 20 GB, and does not require a GPU. Device C reports 16 GiB installed RAM, 8 GB free storage, a compatible OS and an unverified architecture. RAM meets recommended; free storage fails minimum; architecture remains unknown; overall minimum is not met. Excess RAM cannot compensate for missing free storage. If you use this case, label it S and separate it from your own device assessment.

| Requirement | Supplied actual (S) | Minimum verdict | Recommended verdict | Reason |
|---|---|---|---|---|
| Compatible OS | Compatible | Meets | Not applicable | Compatibility explicitly supplied |
| Compatible CPU architecture | Unverified | Unknown | Not applicable | No supported compatibility determination |
| RAM | 16 GiB installed | Meets | Meets | 16 is at least 8 and equals 16 |
| Free storage | 8 GB | Does not meet | Does not meet | 8 is below 10 and 20 |
| GPU | Not supplied | Not applicable | Not applicable | No GPU requirement |

RAM exceeds the minimum by 8 GiB and meets the recommended RAM exactly. The free-storage shortfall is 2 GB relative to the minimum and 12 GB relative to the recommended target. These differences compare like quantities; they cannot be added together or offset against one another. The overall minimum is not met because free storage fails, even though architecture is unknown. A safe non-purchasing next step is to establish the architecture requirement and confirm the free-space scope with an authorized read-only view if assessing a real device. For Device C, the evidence remains supplied and no actual inspection is claimed.

### 12.2 Additional conceptual variations (S; use only after a first attempt)

These supplemental cases use the same hypothetical workload. They support remediation, not extra mandatory project deliverables. Attempt each without reading the answer table, compare each mandatory condition, state the overall verdict, then explain the recommended targets separately.

| Case | OS compatibility | CPU architecture compatibility | RAM | Free storage |
|---|---|---|---|---|
| D | Compatible | Unknown | 12 GiB | 15 GB |
| E | Compatible | Compatible | 8 GiB | 10 GB |
| F | Compatible | Compatible | 16 GiB | 20 GB |
| G | Incompatible | Unknown | 24 GiB | 30 GB |
| H | Compatible | Compatible | 16 GiB | 9 GiB (exact binary unit established) |

The GPU is not required for any case. Case H specifically requires unit normalization: 9 GiB = 9,663,676,416 bytes, which is less than 10,000,000,000 bytes. A raw comparison of 9 and 10 without checking their units is not sufficient reasoning, even when the final direction happens to agree.

| Case | Overall minimum | Recommended RAM / storage | Explanation |
|---|---|---|---|
| D | Unknown | Misses / misses | Both minimum capacities pass; architecture remains unknown |
| E | Meets | Misses / misses | Both capacities equal the listed minima; mandatory compatibility supplied |
| F | Meets | Meets / meets | All mandatory conditions pass and both capacity targets are met |
| G | Does not meet | Meets / meets | Known mandatory OS failure overrides unknown architecture and excess capacity |
| H | Does not meet | Meets / misses | Exact converted free space fails the decimal minimum and recommendation |

Once you have read the answers, these cases are not fresh independent retests. Generate a different set of supplied values, preserve the known/unknown distinction, predict each verdict independently and then evaluate it. The actual project's chosen case must have a traceable explanation.

### 12.3 Original expected outcome and troubleshooting contract

**Expected outcome.** A reader should be able to understand the machine's functional architecture and the basis of each specification without seeing any private identifier. A supplied case may demonstrate reasoning; it cannot replace live evidence for a claim of physical device inspection. The project does not certify performance, security or production readiness.

**Troubleshooting.** If a tool reports guest-visible resources, annotate scope rather than equating them to host specifications. If a storage medium cannot be identified, record unknown. If a screenshot contains private data, omit it and use a redacted transcription. If a requirement source is not versioned or clear, do not force a verdict. If a diagram implies a universal topology, correct labels and state architecture dependence.

The following diagnostic examples give additional guidance without requiring unsafe changes.

| Problem or observation | Safe action | Claim to avoid |
|---|---|---|
| Unexpected administrator prompt | Cancel; choose authorized alternative or record blocker | Claiming an inspection occurred when it did not |
| Missing optional GPU or chipset field | Use relevant documentation or justify U | Treating missing display as proof of absence |
| Guest and host resource labels differ | Retain both scopes and compare like metrics only | Equating allocated guest memory with physical host RAM |
| Storage type or exact capacity not confirmed | Retain reported label and uncertainty | Inferring SSD/HDD type from drive letter or capacity |
| Ambiguous GB/GiB display | Preserve label; establish unit semantics or record U | Converting silently or rounding across a threshold |
| Two views disagree | Check scope, label, units, time and applicability; retain discrepancy | Choosing the larger number because it looks better |
| Note reopened with unexpected text | Record actual failure; check the permitted filename and perform a fresh harmless task | Claiming successful persistence without content verification |
| Screenshot contains private identifiers | Omit it; use minimal redacted transcription | Sharing full reports or widening access |
| Diagram implies universal wiring | Redraw conceptual links with architecture caveat | Claiming all traffic crosses a particular chipset |
| Requirement unclear or unversioned | State unresolved condition and request clarification | Assuming compatibility because the OS seems common |
| Oral explanation depends on prepared answers | Revisit concept and retest with a fresh map or task | Claiming score 2 solely because the written packet looks complete |

### 12.4 Final pre-submission review

Before submitting or self-assessing, ensure another reader could reconstruct the reasoning without private identifiers. Check that the following artifacts exist in the existing packet or authorized references: context, all twelve inventory rows, classification explanation, two maps with at least five labeled relationships, actual note trace, workload matrix, two stable-field comparisons (or documented gaps plus the rubric exercise), two fresh repeated observations, discrepancy reasoning, reflection, defense and actual score/retest record. The checklist cannot replace the controlling rubric. A technically correct and honest unknown should remain unknown; a missing required demonstration should remain pending until it is actually performed.

## 13. Engineering relevance, depth boundaries and next learning action

The project introduces practices used throughout engineering: define the investigation boundary, collect traceable evidence, separate specification from workload requirement, use a functional architecture to communicate dependencies, compare claims at the same scope, preserve uncertainties, and verify a deliverable against explicit acceptance conditions. These practices become more sophisticated in later modules, but the underlying discipline remains the same.

| Downstream application | Reusable project artifact | Detail deferred |
|---|---|---|
| Software and backend engineering | Application/OS map, request/response boundaries, fresh task trace | Programming, API implementation, service deployment |
| Data engineering | Resource inventory, storage and memory distinctions | Data pipelines, distributed processing, production capacity |
| DevOps and SRE | Context, read-only observations, discrepancies and reproducibility | Operational monitoring, incident response, controlled changes |
| ML and AI infrastructure engineering | CPU/GPU roles, memory/compute boundaries and compatibility matrix | Model training, GPU architecture, profiling, accelerator allocation |
| Cloud and platform engineering | Host/guest distinction, scope and allocated resources | Virtualization implementation, cloud provisioning, isolation |
| Solution engineering and architecture | Requirement traceability, two maps, acceptance criteria and defense | Enterprise design, security assessment, production certification |

M (master now): independently investigate, classify, map, compare, verify and defend the project at the specified foundational depth. A (awareness): identify platform and controller terms, possible resource constraints, and why more detailed evidence would be needed. D (deferred): instruction execution internals, electrical and bus signaling, boot mechanisms, driver implementation, full network protocol details, virtualization implementation, GPU architecture, performance benchmarking, security auditing and production AI deployment. A valid project does not certify production readiness, security or performance; it also does not establish completion of all Stage 0 modules.

**Next learning action:** After completing the project packet and recording its current rubric and veto statuses, proceed to [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) for the final knowledge and independent practical assessments. Return to the project acceptance file after the practical gate to record the actual decision. Update [learning-notes.md](../learning-notes.md) with reflections, evidence references and reassessment records. On successful module exit, retain the sanitized inventory, maps and glossary for module 02 (Number Systems and Digital Data Representation) and later relevant modules. No progression is authorized by a self-scored project alone.
