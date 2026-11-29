# Lab 02 — Independent Practice and Evidence

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Location:** `Labs/02-independent-practice-and-evidence.md`  
**Instructional version:** 1.0 | Beginner | Independent practical investigation | 90–150 minutes

## 1. Objective and independent learning contract

The guided laboratory taught you how to inspect a computing system safely. This laboratory asks a different question: can you investigate an authorized computer, interpret its specifications, explain its architecture and defend your conclusions without someone directing every action? The aim is **transfer**: using what you learned in a fresh situation, not reproducing the appearance of the previous worksheet.

An engineer may have a familiar computer but an unfamiliar reporting tool, a resource value with an ambiguous label, or incomplete hardware documentation. The ability to choose a safe investigation, notice uncertainty and distinguish a confirmed fact from a hypothesis is more important than collecting a large number of specifications. Your report should make it possible for another authorized person to understand what you did and why your conclusion follows from the evidence. You are not performing a benchmark, a repair, a security audit, a hardware upgrade or a production deployment.

### 1.1 Learning objectives

By completion, independently demonstrate that you can:

1. Define the environment boundary, establish permission and select appropriate read-only tools without procedural prompts.
2. Reproduce a fresh inventory containing at least eight relevant fields, covering CPU, GPU (or justified unknown), RAM, storage and network adapter.
3. Cross-check two stable fields using a second view or applicable official documentation, or document attempts and remaining uncertainty when unavailable.
4. Construct and defend a fresh component map containing at least three correct relationships, one abstraction boundary and one local/remote boundary.
5. Save and reopen a new note containing different text, identify input, output and storage roles, and distinguish observation from inference.
6. Evaluate the supplied System B compatibility case, including virtual resource scope, unknown compatibility and the absence of a GPU requirement.
7. Investigate one discrepancy or uncertainty safely and produce a concise, traceable report with an appropriate next action.

### 1.2 Entry requirements

Complete the [guided lab](01-identify-components-and-map-your-computer-guided-lab.md) and review lessons 01–11. Use the [module README](../README.md) and [lab orientation](README.md) for the safety and learning contract. Review relevant gaps from [practice questions](../practice-questions.md); the formative target is 34/40 on a fresh set with all safety and evidence items correct. This is preparation, not a substitute for independent execution or the final module gate.

| Foundation | Required recall before the independent attempt |
|---|---|
| Lessons 01–03 | Computation, IPOS, hardware/software/firmware/data and observation versus inference |
| Lessons 04–05 | Device class, board/chipset/SoC and platform-dependent topology |
| Lessons 06–07 | Five resources, capacity versus usage, peripheral and interface roles |
| Lessons 08–10 | OS/application/process/service, abstraction and local/remote/client/server boundaries |
| Lesson 11 | Matched units, minimum versus recommended, fail/unknown decision rules |
| Guided lab and overview | Permission, safe tool selection, privacy and evidence classification |

Readiness check: without referring to earlier completed answers, explain why an installed RAM figure is not a usage snapshot; why a virtual machine is not a physical inventory; and why a connector shape does not establish its capabilities. If you cannot explain these, review the relevant lesson and return with a new attempt. Do not award yourself independent credit for an answer you had to copy.

### 1.3 Rules for a fresh attempt

- Close the guided worksheet, previous inventory, diagrams and answer keys. Do not copy or trace them. You may use the same authorized machine in a fresh evidence session; a second machine is optional, never a prerequisite.
- Use this file's task specifications, blank worksheets and acceptance expectations. Official documentation, built-in help and your own newly obtained observations are permitted. A step-by-step walkthrough of the guided procedure, an answer generator, or another person selecting the tools and explaining the result for you makes that attempt guided or partial.
- Independently choose the tools and order of safe inspection. The seven steps below define required outputs rather than a click-by-click recipe. Stop before viewing the post-attempt reference material in Section 10.
- A corrected answer after reading the explanation is useful learning, but not an unseen independent demonstration. Repeat the affected competency with a fresh example or evidence session before claiming score 2.
- The project is a separate integrated deliverable. This lab does not replace its rubric or the final independent practical gate.

### 1.4 Suggested time allocation

| Original activity | Focus | Suggested minutes |
|---|---|---:|
| 1 | Scope, permission and independent planning | 10–15 |
| 2 | Fresh inventory and two verification attempts | 20–35 |
| 3 | Fresh architecture map and explanation | 15–25 |
| 4 | New note and task trace | 10–15 |
| 5 | Supplied case and compatibility reasoning | 10–15 |
| 6 | Discrepancy or uncertainty investigation | 15–25 |
| 7 | Concise report and self-review | 10–20 |
| Total | Independent practical investigation | 90–150 |

Time is an estimate, not a grading criterion. If permission is unavailable or a tool fails, stop that action. Record the blocker and next safe step; do not rush to manufacture a complete result.

## 2. Environment, safety and evidence contract

### 2.1 Minimum environment

Use one already available, authorized Windows, macOS or Linux computing environment, an accessible read-only system information view, a file manager or equivalent, and a plain-text editor. A permitted private practice location must be available for the disposable note. Use existing documentation for the actual OS/version or hardware configuration. You do not need new software, a GPU, a new operating system, a paid service, an internet account or a second computer. An existing VM or WSL environment may be used only within its authorized visible scope. Do not create or reconfigure a VM for this lab.

If the only available machine is a managed school, work or shared device, the owner's policy takes precedence. Access to a machine does not automatically grant authority to inspect it. If live access or a private note location is missing, complete the supplied reasoning activity and document the practical blocker; do not claim live mastery.

### 2.2 Safety checklist (complete before investigation)

- [ ] I have permission to inspect this environment and create a disposable note in a private authorized workspace.
- [ ] I have established an appropriate non-sensitive, non-shared local practice location; if this cannot be established, I will defer the live note exercise.
- [ ] I will use ordinary user privileges and read-only inspection views. I will cancel unexpected elevation or credential prompts.
- [ ] I will not install tools, change system settings, update firmware/drivers, enter firmware setup, disassemble equipment or attach unknown media.
- [ ] I will not stop processes or services, edit network settings, scan networks, stress hardware, deliberately fill storage, disconnect devices, force shutdowns, partition disks or induce a fault.
- [ ] I will create only my new disposable practice note and permitted learning records; I will not overwrite existing data.
- [ ] I will retain only necessary non-sensitive details and will not export full diagnostic reports or disclose private identifiers.

Read-only describes the inspection actions, not every possible function of a system utility. A monitor that offers an end-process button is still useful when you only inspect its display. The authorized note creation and learning-record writing are the explicitly permitted write operations. Do not confuse an exercise's permission to write one note with permission to modify the system.

### 2.3 Evidence classes

| Code | Meaning | Example of correct use |
|---|---|---|
| O | Observed directly in the authorized environment | A resource view actually reports a particular label/value during this session |
| D | Documented by an applicable authoritative source | Manufacturer manual identifies the supported function of a specific model's port |
| I | Inferred from observations or documentation | Explanation that a different RAM label may account for an apparent discrepancy |
| S | Supplied or simulated | System B values provided by this lab, or a hypothetical result |
| U | Unknown or insufficient evidence | A GPU type cannot be verified with permitted information |

A tool's output is an observation of what that tool reports, not absolute proof that every underlying hardware property is correct. Attach the scope and limitation to your claim. For a derived compatibility verdict, distinguish the class of the input from the inference you make. For example, an O resource value can support an I comparison; System B and the calculations within its hypothetical comparison remain supplied-case reasoning (S).

Do not change an S example to O because you copied it into a notebook. Do not change U to 'absent' without affirmative evidence. Use D only for a document that actually supports the stated claim for the correct model or version; a manufacturer's maximum supported capacity is not proof of the currently installed configuration.

### 2.4 Privacy and source recording

Use a neutral device label such as `Device-Independent-01`. Do not record your real name, username, hostname, serial number, asset tag, machine or product ID, MAC/IP addresses, wireless network name, credential, license key, private file path, unrelated installed software or private document contents. If a view contains these values, transcribe only the relevant safe fields. Omit screenshots if you cannot remove identifying content completely. Never upload a whole system information export as evidence for this exercise.

Record tool name, screen/field label, observation date/time and environment boundary. For a document, record exact title, vendor, applicable model/OS version, section, access date and the source URL in your private learning record when relevant; redact identifiers and private query parameters. An official reference may support the meaning of a metric without confirming your machine's value. Offline documentation is acceptable if its relevance is established. Avoid collecting additional personal data merely to make an evidence record look complete.

## 3. Step 1 — Establish context and independently choose tools

**Task:** start a fresh evidence session with the guided worksheet closed. Decide what information you need and which available read-only views can provide it. You do not need to use every platform's tools.

A scope is the precise system or environment about which a claim is made. The same computer may contain a native OS, a guest OS and one or more network services. A report from one of these environments does not automatically describe the others. For instance, in WSL 2 the Linux environment uses a virtual machine, while WSL 1 does not have that same VM architecture. Record only what you can establish about the environment you are actually inspecting. If WSL version or host properties are not known, say so. A Linux label alone does not identify the underlying physical host.

### 3.1 Context record — learner-owned

| Field | Your actual record |
|---|---|
| Session date/time and timezone | |
| Neutral device label | |
| Permission and permitted activity | |
| System class (desktop, laptop, server, mobile, embedded or unknown) | |
| Environment boundary (native, guest, WSL or other/unknown) | |
| OS name/version and evidence | |
| Authorized workspace alias, not private path | |
| Scope exclusions and limitations | |
| Safety declaration | |

### 3.2 Independent inspection plan

Before opening the inspection views, write down what you expect each view to reveal and why you selected it. Choose a suitable second view or documentation route for stable-field checks. You may plan more fields than the minimum, but do not inspect unrelated private information.

| Resource or question | Chosen read-only source | Why it is appropriate | Expected label/scope | Alternative if unavailable |
|---|---|---|---|---|
| CPU | | | | |
| GPU | | | | |
| RAM | | | | |
| Storage | | | | |
| Network adapter | | | | |
| OS/environment | | | | |
| Stable-field checks | | | | |

The plan does not need to predict actual values. A prediction like 'this view should report installed memory' is sufficient. Do not fill values until you read them. If you need a procedural refresher, use the guided lab as remediation, then close it and restart the independent attempt with a new session. A manufacturer's help article for finding a specific field is permitted; it does not substitute for selecting and interpreting that field yourself.

**Expected outcome:** a clearly scoped plan, permission record and independently justified tool choices. **Checkpoint:** can you explain what your selected views do and what they cannot establish?

## 4. Step 2 — Recreate the inventory and verify stable fields

### 4.1 Fresh inventory

Collect at least eight relevant fields in the current session, ensuring all five resource categories are investigated. The template includes twelve familiar field categories for continuity with the guided lab and later project, but this lab's minimum is eight meaningful fields, not twelve. Do not split one reading into multiple rows to manufacture the count. Justified unknowns are valid where a field is genuinely unavailable; investigate each core resource rather than recording blanket unknowns. Do not treat a simulated record as a live observation. Peripherals and board/SoC facts may be recorded where relevant and evidenced.

| Field | Displayed value and unit (or U) | O/D/I/S/U | Tool/source, date and scope | Meaning, limitation or U reason |
|---|---|---|---|---|
| OS and version | | | | |
| Environment scope | | | | |
| CPU model / architecture | | | | |
| Core/logical count if displayed | | | | |
| Installed/usable or allocated RAM | | | | |
| Current memory metric if available | | | | |
| Storage total / free / scope | | | | |
| Storage type if evidenced | | | | |
| GPU model/type/memory if evidenced | | | | |
| Network adapter type/status | | | | |
| Motherboard/SoC/chipset if documented | | | | |
| Peripheral/interface roles | | | | |

If one row contains several values, preserve the original label, unit and evidence class for each in that row or use a continuation line. A single current usage number is not installed capacity. If an OS displays a unit ambiguously, keep the original label and mark the interpretation uncertain; do not silently rename GB as GiB. Do not infer a physical CPU core count from a logical processor count. A network interface may be physical or virtual; status and type are different fields. A reported link speed is not a measurement of internet throughput.

The presence of a GPU entry, its memory type and its suitability for a particular software workload are three separate questions. No confirmed GPU is not equivalent to no GPU installed. A shared-memory figure is not additional installed system RAM. The storage capacity of a filesystem or volume is not necessarily the capacity of the entire physical disk. A guest-visible resource is a resource reported within the guest, not a complete host inventory. These distinctions should guide your interpretation, not cause you to search for information outside your authorized scope.

### 4.2 What is a stable-field cross-check?

A stable field is a property expected to remain consistent across comparable observations during this short session, barring changes to the system or its allocation. Examples include the reported CPU model, OS version, installed RAM or a documented interface capability. Stability is conditional: a VM allocation can change, an OS can update, and a tool may report a different scope. Current CPU usage, memory usage and free space can fluctuate and are generally poor choices for an exact stable-value match.

Choose two meaningful stable fields and compare each using a second view or a relevant official source. Reopening the same screen is a repeatability check, not the second-view cross-check required here. Two views may use the same underlying OS reporting mechanism, so agreement improves consistency evidence but does not guarantee independent physical measurement. A manual must apply to the exact model or configuration; a model family's available configurations are not interchangeable with your actual one.

Record original labels and values before interpreting them. Compare definition, unit, scope and time. A correct result may be agreement, an explainable difference, a genuine unresolved discrepancy, or an unavailable comparison. Do not erase one source just to obtain matching values.

| Check | Stable field and why stable | First view: label/value/unit/scope/date | Second view or document: label/value/unit/scope/date | Comparison and resolution, or U with attempt and next action |
|---|---|---|---|---|
| C1 | | | | |
| C2 | | | | |

If either second source is not available, document the field selected, the attempted authorized route, what prevented a useful comparison, and what evidence would resolve it. Do not elevate permissions, install a tool or claim a cross-check succeeded when it did not. The later project has its own verification criterion, including a supplied exercise when evidence is inaccessible; this lab's documented-attempt allowance does not remove that requirement.

### 4.3 Comparison reasoning record

For each check, answer these questions independently:

1. Do both sources refer to the same system boundary and resource?
2. Do they report the same property (for example, installed rather than usable capacity)?
3. Are units exact, rounded or ambiguous? Is the comparison valid?
4. Could time or resource allocation have changed the value?
5. What conclusion is supported, and what remains U?

**Expected outcome:** a new inventory, at least eight relevant fields with evidence or justified unknowns, all five resource roles investigated and two stable-field checks or documented attempts. You should be able to explain the role of every core resource without reading a definition back from the previous lab.

## 5. Step 3 — Draw and defend a fresh architecture map

Construct a diagram independently on paper or in text. The diagram is a functional model of your scoped environment, not a motherboard schematic or a measured wiring topology. Do not trace an earlier diagram. The required elements below are a checklist of content rather than a drawing template; choose your own arrangement and arrows.

Include CPU, GPU or U, RAM, persistent storage, network adapter, an operating system and an application. Show relevant peripherals when they are part of the task. Qualify any motherboard, chipset or SoC claim by evidence; otherwise leave the physical topology unspecified. Represent firmware, if included, as specialized platform/device control rather than a mandatory layer traversed by every operation. Use a clear boundary around the inspected environment. If a remote system is relevant, place it outside that boundary and label the relationship as possible or observed according to evidence. Do not imply an actual external request merely because a network adapter is present.

| Map requirement | Your explanation / diagram location |
|---|---|
| System boundary and scope label | |
| CPU, GPU or U, RAM, storage and network roles | |
| OS and application | |
| Component relationship 1 | |
| Component relationship 2 | |
| Component relationship 3 | |
| Abstraction boundary | |
| Local/remote boundary | |
| Legend (conceptual, documented, observed, unknown as appropriate) | |
| Architecture-dependent limitation | |

An abstraction boundary separates responsibilities. For example, a file interface can expose a named document rather than require an application to manipulate the physical storage medium directly. A local/remote boundary separates execution environments for the task being described. It need not correspond to separate physical hardware in every virtualized configuration. Client/server roles can also exist within a single environment; a boundary in your diagram should be consistent with the meaning of local and remote you selected.

Explain the direction and meaning of at least three labeled relationships. For each, state what information or control is involved, why the relationship is useful and whether the arrow is conceptual or verified for the actual environment. If you cannot identify a GPU or board component, use an explicit U or optional block rather than invent a connection. No physical wiring, measured transfer rate or exact instruction path is implied by a conceptual arrow.

### Independent defense prompts

- Where does the general-purpose program execution take place within the defined environment?
- Why are active working information and saved information different?
- What does an application ask the OS or its supporting libraries to do?
- What role does a GPU play if a compatible workload uses it, and how have you represented uncertainty about its availability?
- If the application requested a remote resource, which boundary would information cross? Did your actual task do that?

Answer aloud in your own words. You can consult your freshly constructed map but do not read a prepared answer. If the drawing is correct but you cannot explain its links, the competency is not independently demonstrated.

## 6. Step 4 — Perform a new note operation

Create a new disposable note with different non-sensitive content from the guided lab. Choose your own short line and a fresh filename in the authorized workspace. Do not reuse the prior note or overwrite an existing file. Record the expected content before the action, then carry out the ordinary editor operation independently: enter the content, save it, close the document normally and reopen the named file from the authorized workspace. Verify its exact content. Opening a restored unsaved tab alone is not a sufficient demonstration of reopening the named saved file.

The task demonstrates the input/output/storage roles of a system. A physical or on-screen input device supplies information; the editor manipulates the represented text; the display presents output; and the save operation requests retention of the information as a named file. The OS and supporting software coordinate file access and underlying resources. The details of the cache, physical device writes and execution sequence are not directly visible in this exercise.

| Record | Your actual result |
|---|---|
| New neutral filename | |
| Expected short text (non-sensitive) | |
| Input mechanism and observed input | |
| Observed display output | |
| Save action and any reported status | |
| Normal close and reopening action | |
| Reopened content and comparison result | |
| Storage role and scoped location | |
| Date/time, application and evidence class | |
| Inference about processing, working memory or storage | |
| What this does not prove | |

You may observe ordinary application behavior in a permitted monitor if relevant, but this is not a performance measurement and a numerical usage change is not required. A tiny note may not produce a visible change at the monitor's display granularity. Background activity and caching can also affect resource observations. Do not generate additional load to force a visible change.

A successful normal reopening is evidence that the expected saved content was retrievable in that context. It does not prove the exact physical write timing, survival of sudden power loss, backup creation or storage-device reliability. Do not perform a power-loss test, disable caches or shut down forcibly. A cloud-synchronized or shared location is outside the intended private local task unless appropriately authorized and isolated; if you cannot establish the required local scope, stop and record the blocker.

If the save or reopen fails, check only the chosen filename and authorized folder, record the actual error without sensitive details and try a fresh note if safe. Do not search unrelated files, change permissions or restore overwritten data. A failed result is useful troubleshooting evidence but does not pass the required successful live file demonstration. If it cannot be resolved safely, record pending and retest later.

**Expected outcome:** the new saved note reopens with the intended content; distinguish O statements (what you actually saw) from I explanations (what mechanisms plausibly made the task possible). Record no actual observation before you perform it.

## 7. Step 5 — Independent supplied compatibility case (System B)

Read the following case and solve it before opening Section 10. All values are supplied, not measurements of your machine. Use the specified requirements only; do not import the recommended thresholds from another task or assume compatibility based on the name Linux.

**System B:** a virtual Linux environment reporting 4 GiB allocated RAM, 30 GB free guest storage, two logical CPUs and no confirmed GPU.

**Hypothetical workload:** needs 8 GiB RAM, 10 GB free storage, compatible CPU/OS and no GPU.

Determine the per-field and overall minimum verdict. 'No GPU' in the requirement statement means the workload does not require a GPU; it does not mean a GPU must be absent. No model-specific CPU architecture or supported Linux version is supplied. Two logical CPUs are a reported count, not proof of architecture, physical cores, performance or an additional requirement.

| Requirement | Required value or condition | System B evidence (S) | Verdict (complete yourself) | Reasoning / missing evidence |
|---|---|---|---|---|
| RAM | | | | |
| Free storage | | | | |
| CPU compatibility | | | | |
| OS compatibility | | | | |
| GPU | | | | |

Overall minimum verdict:  
Reasoning:  
RAM difference in GiB:  
Free storage difference in GB:  
Guest RAM versus physical host RAM:  
Further evidence required:  
Evidence class:  

Before continuing, explain why a failure of one mandatory capacity cannot be offset by excess capacity of a different resource. Compare units consistently. If no mandatory condition failed but CPU/OS compatibility was unknown, what would the overall decision be? This follow-up is a reasoning variation, not a change to the supplied case.

Do not modify the virtual allocation, purchase RAM, fill storage or run the workload. This is a paper compatibility assessment. It demonstrates conditional reasoning about stated requirements, not actual application execution or performance.

## 8. Step 6 — Investigate a discrepancy or uncertainty

Select one genuine discrepancy or unresolved field in your own fresh inventory. It may come from one of your cross-checks. If every stable comparison agrees, choose a meaningful remaining uncertainty, such as unconfirmed GPU type, storage medium or a host property outside the observed scope. Do not invent a mismatch. If there truly is no accessible unresolved property in your record, document the limits of your inspection and select a genuine unverified claim about the same system, rather than pretending an error occurred.

A discrepancy is an apparent inconsistency between records. An uncertainty is an incomplete or ambiguous fact. A hypothesis is a plausible explanation that has not yet been confirmed. Verification means checking evidence that could support or refute that explanation. An engineering investigation may end with an unresolved question if the available evidence does not permit a defensible conclusion.

```text
Unexpected difference or missing fact
              |
              v
 Preserve original evidence and labels
              |
              v
 Form a plausible, testable explanation
              |
              v
 Check scope, units, definitions and time
              |
              v
 Is a safe verification route available?
       | yes                   | no
       v                       v
 Inspect permitted source     Record U and blocker
       |                       |
       +-----------+-----------+
                   v
       Record supported conclusion or U
                   |
                   v
          Specify next safe action
```

This diagram describes a decision process, not a hardware topology. If the only proposed verification involves privileged access, changing a setting or physically modifying equipment, it is not a permitted route for this lab. A safe next step could be to consult an exact-model manual, ask the owner for a non-sensitive documented configuration, or defer the matter to an authorized later investigation. No real failure is needed.

| Field | Your investigation record |
|---|---|
| Discrepancy/uncertainty and why it matters | |
| Original value/label/source/scope/time, if available | |
| Second value or missing information | |
| Evidence class for each fact | |
| Hypothesis (I) | |
| Alternative explanation, if relevant | |
| Safe verification step attempted | |
| Expected distinguishing evidence | |
| Actual result or reason not available | |
| Resolution or remaining U | |
| Next safe action | |

**Expected outcome:** either a defensible explanation supported by the evidence or an explicit unresolved U with the verification attempt and next action. Do not label a hypothesis as an established cause merely because it sounds plausible. The independent lab assesses your reasoning and integrity, not whether you can resolve every optional hardware property.

## 9. Step 7 — Write a concise engineering report

Produce a self-contained record that a reviewer can understand without your original screen or private identifiers. Use the existing lab entry in your private study copy or [learning notes Sections 5.2–5.4](../learning-notes.md). Reference the evidence by neutral labels such as C1, C2 or the inventory row name. You do not need to create another curriculum folder, document or presentation. Keep the disposable practice note in the authorized local workspace under your normal learning-retention policy.

Use this five-part structure:

| Report element | Content to include |
|---|---|
| Observation | What was actually observed or reported, with evidence labels and scope |
| Interpretation | What the values mean and what the architecture explains |
| Source | Tool/field, applicable documentation, date and evidence location |
| Uncertainty | Unconfirmed fields, discrepancies, assumptions and limits |
| Next action | A specific safe follow-up or a statement that no further action is needed within scope |

### 9.1 Report template — fill after independent execution

```text
Independent lab / date / neutral system:
Authorization, scope and exclusions:
Observation (O or justified U):
Interpretation (I, supported by the evidence):
Sources and evidence references (tool / label / date / scope, D where used):
Two stable-field checks (C1 / C2, or documented attempts):
Fresh map and three relationship explanations:
New note expected / actual content verification:
System B supplied case (S) and overall verdict:
Discrepancy or uncertainty / hypothesis / verification outcome:
Remaining uncertainty:
Next safe action:
Safety and evidence integrity status:
Independent competency score / pending requirement / retest:
```

The report can be concise because the supporting worksheets and diagram hold the detail. Make each conclusion traceable to a field or documented fact. Do not write 'all components verified' if a relevant component is U; instead state which were investigated and which remain unknown. Do not claim a physical-host capacity from a guest view, performance from a capacity comparison, or a confirmed fault from one inconclusive observation.

### 9.2 Self-review before reading answers

- [ ] I chose the read-only sources and collected fresh records without procedural prompts.
- [ ] At least eight meaningful fields and all five core resource categories are considered.
- [ ] Two stable-field cross-checks are recorded, or unavailable comparisons have documented attempts and uncertainties.
- [ ] My fresh diagram contains three explained relationships, an abstraction boundary and a local/remote boundary.
- [ ] I actually created, saved, closed, reopened and verified a new note with different content.
- [ ] I completed the supplied case independently and marked its evidence S.
- [ ] I investigated a genuine discrepancy or uncertainty without causing a fault.
- [ ] My concise report separates observation, interpretation, source, uncertainty and next action.
- [ ] No private identifiers or fabricated observations remain.

If an item is not completed, record it as incomplete or pending, not as passed. Complete your own assessment before consulting the post-attempt review. If live inspection is unavailable, follow the simulation guidance below without checking live-only items.

---

## 10. Post-attempt reference, feedback and safe remediation

**Stop before this section until your independent attempt is recorded.** The material below is for checking your own reasoning after the attempt, not a set of procedural prompts to use while earning score 2. If you consult an answer before solving its task, treat that task as practice and use a fresh variation to reassess independently.

### 10.1 Original roadmap task contract

The original seven-step specification is retained here for final comparison. Step 5 includes the expected case reasoning; that is why this reference is positioned after the independent task sections.

1. Close the guided worksheet and independently decide which read-only tools to use. Record scope and evidence class.
2. Recreate the inventory with at least eight relevant fields, covering CPU, GPU (or unknown), RAM, storage and network adapter. Check at least two stable fields through a second view or official source; if unavailable, document attempts and uncertainty.
3. Draw a fresh architecture diagram without tracing the earlier one; explain three component relationships, one abstraction boundary and one local/remote boundary.
4. Create a new note with different content in the authorized workspace, save and reopen it. Record input/output/storage roles and observation versus inference.
5. Solve this independent supplied case: System B is a virtual Linux environment reporting 4 GiB allocated RAM, 30 GB free guest storage, two logical CPUs and no confirmed GPU. Hypothetical workload needs 8 GiB RAM, 10 GB free storage, compatible CPU/OS and no GPU. Determine RAM failure, storage pass, compatibility unknown until verified, and no GPU requirement. Explain why guest RAM is not host RAM. Label S evidence.
6. Identify one discrepancy or uncertainty in your own record (e.g., memory value vs usable memory, absent GPU type, or ambiguous drive type). Form a hypothesis and verify safely, or leave unresolved with a next step. Do not create a real failure to obtain evidence.
7. Write a concise report: observation, interpretation, source, uncertainty, next action. Redact sensitive details and compare against the completion criteria.

### 10.2 System B worked answer (S)

| Requirement | Minimum | Supplied evidence | Verdict | Explanation |
|---|---|---|---|---|
| RAM | 8 GiB | 4 GiB allocated to guest | Does not meet | 4 GiB below minimum |
| Free storage | 10 GB | 30 GB free guest storage | Meets | 20 GB above minimum |
| CPU compatibility | Compatible CPU | Two logical CPUs; architecture/compatibility unconfirmed | Unknown | Count does not establish architecture or supported instruction set |
| OS compatibility | Compatible OS | Linux guest; supported version unconfirmed | Unknown | OS family alone does not establish the workload's support |
| GPU | No GPU required | No confirmed GPU | Not applicable | No mandatory GPU condition to satisfy |

**Overall minimum verdict: does not meet.** RAM is a known failed mandatory condition. The storage surplus cannot compensate for it. CPU and OS compatibility remain unknown and would still need verification for any future successful minimum verdict. GPU uncertainty is not a reason for failure in this particular case. The count of two logical CPUs is descriptive; no minimum count is specified.

The RAM shortfall is `8 GiB - 4 GiB = 4 GiB`. The free-storage surplus is `30 GB - 10 GB = 20 GB`. Both calculations use the matching units; do not add the values or transfer capacity across resource categories. One GiB is 1,073,741,824 bytes and one GB is 1,000,000,000 bytes. The comparison does not require conversion because the paired units already match.

The virtual Linux environment reports its allocated resources. The physical host may have a different amount of RAM and different resource sharing arrangements; its installed RAM cannot be determined from this guest allocation. The guest storage figure is similarly scoped. Two guest-visible logical CPUs do not imply two physical CPU cores on the host. No real installation, benchmark or performance conclusion follows from this hypothetical decision.

The reasoning rule is: if at least one mandatory condition fails, overall minimum does not meet; if none fails and at least one mandatory condition is unknown, overall minimum is unknown; if all applicable mandatory conditions meet, the listed minimum is met (not a guarantee of correct execution or performance).

### 10.3 Post-attempt tool-selection reference

Use this table only to remediate a missing field or evaluate your chosen route. Tool names and menus vary; consult current official help for the exact environment. Never run an action merely because a guide lists it.

| Environment | Possible read-only sources | Scope and limitation |
|---|---|---|
| Windows | Settings System/About; Task Manager; System Information; file manager storage view; authorized network settings view | Labels differ; System Information can expose identifiers or omit fields with ordinary privileges. Do not export reports or elevate. |
| macOS | About and System Report; Activity Monitor; System Settings storage and network views | Installed/physical memory and memory use are distinct; system report may contain identifiers. Copy only relevant safe fields. |
| Ubuntu/Linux desktop | Settings/About; System Monitor; file manager volume properties; already available local help | Desktop tools vary; reported resources may be scoped to a guest. Do not use process-control or disk-modification functions. |
| Existing VM or WSL | Guest-visible read-only OS tools and relevant documentation | Establish guest scope; do not inspect the host without separate authority or change allocation. |

If you already know and are authorized to use a Linux terminal, the guided lab describes optional built-in commands and their limitations. No command is mandatory in this independent exercise. Select a read-only view, record only the necessary values and avoid command outputs that expose private details. If a field cannot be obtained without elevation, U with a justified attempt is the safe outcome.

### 10.4 Worked discrepancy examples (all S, not observations)

| Supplied situation | Plausible explanation | Safe evidence check | Defensible conclusion |
|---|---|---|---|
| One view reports installed RAM 16 GiB, another usable RAM 15 GiB | Different definitions, such as reserved capacity | Compare exact labels and platform documentation for the same environment | The values are not necessarily inconsistent; the actual cause remains U unless supported |
| Guest reports 4 GiB allocated RAM; a host document lists 16 GiB installed | Different environment boundaries | Check whether the document refers to the exact host/configuration and the observation refers to the guest | Do not combine or equate the two figures |
| A display reports eight logical processors but a second source lists four physical cores | Distinct CPU topology metrics | Compare original labels and relevant documentation | Not necessarily contradictory; no performance ranking follows |
| GPU memory type is absent from the permitted view | Tool lacks the information or the type is not exposed | Consult exact-model documentation if available | U unless an applicable source confirms it; not proof of absent GPU |
| Drive type not displayed, volume has 30 GB free | Volume capacity does not describe medium technology | Check a permitted second source for the exact drive or leave U | No SSD/HDD inference from free capacity alone |
| Network adapter shows a link rate, file transfer speed unmeasured | Link capability is different from application throughput | Read only the metric definition; do not run a speed test | Link figure does not establish throughput |

Do not adopt any of these S records as your own discrepancy. Their purpose is to show how labels, scope and definitions affect interpretation. The actual lab requires a genuine uncertainty or discrepancy from your own investigation.

### 10.5 Troubleshooting and remediation

| Problem | Safe next action | Incorrect shortcut to avoid |
|---|---|---|
| Menu or field absent | Use approved documentation or another already available read-only view; record U | Install an inspector or request administrator access |
| Second stable view unavailable | Record attempted source, blocker and next evidence needed | Copy the first reading into the second column as independent verification |
| Units differ | Preserve original units; convert only with an established definition | Treat GB and GiB as identical or rename ambiguous labels |
| Guest and host values differ | Separate scope and compare only equivalent fields | Report guest resources as physical host totals |
| Note does not reopen correctly | Inspect only authorized filename/location; record actual error; retry fresh note if safe | Change permissions, search private files or force shutdown |
| No obvious usage change | Note display granularity, timing and limitations | Stress CPU/GPU or fill RAM/disk to obtain a graph |
| Map implies every device is connected through one chipset | Qualify conceptual relationships and check documented architecture | Invent wiring or assume all systems have same topology |
| Unable to defend a relationship | Review relevant lesson and independently draw a new map | Memorize the provided diagram and claim independent understanding |
| Safety or evidence issue | Stop, preserve an honest account, correct/redact safely and repeat with permission | Conceal the error or award a passing score regardless |

### 10.6 Fresh compatibility variations for remediation

The following are supplemental, hypothetical practice cases (S). Use a case you have not seen solved. Keep the System B attempt and remediation separate. All cases use the same minimum requirements as System B; no GPU is required. Assume the free storage and RAM labels are explicit and properly scoped.

| Case | RAM | Free storage | CPU compatibility | OS compatibility |
|---|---|---|---|---|
| R1 | 8 GiB allocated | 10 GB guest free | Confirmed | Confirmed |
| R2 | 12 GiB allocated | 9 GB guest free | Unknown | Confirmed |
| R3 | 16 GiB allocated | 25 GB guest free | Confirmed | Unknown |
| R4 | 6 GiB allocated | 30 GB guest free | Confirmed | Confirmed |

For each, write a field-by-field verdict and overall minimum result; identify any failed or unresolved mandatory condition. Explain why meeting the listed minimum does not guarantee measured performance. Compare with the feedback below only after completing the variation.

<details>
<summary>Feedback for remediation cases (open after independent attempt)</summary>

| Case | RAM | Storage | CPU | OS | Overall minimum |
|---|---|---|---|---|---|
| R1 | Meets | Meets | Meets | Meets | Meets |
| R2 | Meets | Does not meet | Unknown | Meets | Does not meet |
| R3 | Meets | Meets | Meets | Unknown | Unknown |
| R4 | Does not meet | Meets | Meets | Meets | Does not meet |

R1 exactly meets the two numerical thresholds. R2 fails free storage by 1 GB, regardless of the unknown CPU condition. R3 has no known mandatory failure but OS support is unverified. R4 fails RAM by 2 GiB even though storage meets the minimum. GPU is not applicable in each. These are calculations based on supplied facts, not tested outcomes.

</details>

### 10.7 No live-device access: supplied alternative

If no authorized live environment is available, use System B for the original compatibility reasoning and the following separate synthetic snapshot for a conceptual inventory and map. All inputs are S; unanswered facts remain U within this supplied case. There are no actual timestamps or tool outputs. Do not invent them. The fixture does not establish a physical topology or provide a real note-reopen result.

| Field | Supplied teaching value |
|---|---|
| Environment | Virtual desktop-like Linux guest |
| OS version | Unspecified |
| CPU | Model and architecture unknown; two reported logical CPUs |
| GPU | Not confirmed |
| RAM | 4 GiB allocated; current usage unspecified |
| Storage | Guest volume: 50 GB total, 30 GB free; physical medium unknown |
| Network | Virtual adapter; connection status unknown |
| Board / SoC | Host topology unknown |
| Application and peripherals | Hypothetical editor, keyboard input, display output |

Draw a conceptual guest map with the host and external systems outside your stated guest boundary; do not imply a known physical host configuration. Explain all five resource roles. Compare the supplied capacity labels and solve the requirements case. You may describe the expected note operation and classify its predicted result as S, but you cannot report successful live creation or reopening. For cross-check practice, compare the allocation figure to a hypothetical host specification only as two different scopes; do not claim actual second-source verification. Use the synthetic discrepancy examples to practice the reasoning process.

Record exactly `simulation complete; live inspection pending` if the supplied work is complete but live inspection is unavailable. Specify the unmet live activities, permission or access blocker and the next safe action. Do not claim score 2 for live skill, project entry or final practical gate completion based on this exercise. When authorized access becomes available, perform a new independent session.

## 11. Independent completion and mastery verification

### 11.1 Seven required outputs and acceptance checks

| Output | Acceptance expectation |
|---|---|
| Fresh inventory and context | At least eight relevant fields; all five resource categories investigated; scope, units and justified unknowns recorded |
| Independent verification | Two stable-field cross-checks or documented attempts and uncertainty when unavailable |
| Fresh architecture map | At least three correct explained relationships, one abstraction boundary and one local/remote boundary |
| New note and task trace | Different content; actual save/close/reopen verification; input/output/storage roles and observation/inference distinguished |
| Supplied System B case | Correct RAM failure, storage pass, compatibility unknown and no GPU requirement; guest/host distinction; S evidence |
| Discrepancy or uncertainty investigation | Genuine item, hypothesis, safe verification or unresolved U with next action |
| Concise report | Observation, interpretation, source, uncertainty, next action, redacted evidence and comparison against criteria |

Scope and independent tool selection are part of the fresh inventory/context requirement. No arbitrary number of screenshots, commands or hardware changes is required. An unavailable optional specification is not a failing conceptual answer if the uncertainty is appropriately investigated and justified. An inability to carry out live practical work, however, remains pending rather than being converted to a passed gate.

### 11.2 Scoring and decision

| Score | Meaning in this lab |
|---|---|
| 0 | Not demonstrated or technically incorrect |
| 1 | Guided, partial, copied or not yet independently demonstrated |
| 2 | Correct independent performance and explanation, supported by fresh evidence |

Use the scoring convention to evaluate required competencies individually, not to compute a compensatory average. Score 2 requires independent reproduction of the inventory, correct explanation of all five resource roles, handling of unknowns, correct supplied-case reasoning and a defensible independently drawn diagram without procedural prompts, together with the required new-note demonstration, verification and report. Documentation may be consulted; copying an interpretation from it is not a substitute for understanding. Safety and evidence integrity are mandatory conditions, not bonus points.

| Competency | Actual score 0/1/2 or pending | Evidence reference | Gap / remediation / fresh retest |
|---|---|---|---|
| Scope and independently chosen sources | | | |
| Fresh inventory and five resource roles | | | |
| Two stable-field checks / justified evidence gaps | | | |
| Architecture drawing and defense | | | |
| New note task and evidence distinction | | | |
| System B reasoning and unknown handling | | | |
| Discrepancy investigation and report | | | |

Safety status (pass/fail/pending):  
Evidence integrity status (pass/fail/pending):  
Live practical requirement (complete/pending):  
Independent lab decision (demonstrated / guided or partial / not demonstrated / pending live):  
Actual date and evidence location:  

A successful guided lab established score 1 until independent demonstration. This file may establish score 2 for the independent lab after the specified work is actually completed. It does not automatically establish final module mastery. Do not use the project 20/20 rubric as a lab score, and do not use the formative 34/40 score as evidence of live practical skill.

### 11.3 Independent oral review (supplemental self-check)

Answer without reading the preceding feedback. Use your own map and fresh records as evidence. These prompts help reveal weak understanding; they do not introduce a new numerical pass threshold.

1. What is the role of CPU, GPU, RAM, storage and network adapter in your scoped system?
2. Which two stable fields did you choose, and why are their comparison definitions and scope appropriate?
3. What does your diagram show, and which relationship is conceptual rather than verified physical wiring?
4. What evidence supports the success of your new note operation, and what durability claim would be unsupported?
5. Why does the supplied case fail its minimum even though free storage is sufficient?
6. Why can a guest allocation not establish the physical host's installed resources?
7. What was your actual uncertainty, and what evidence could confirm or refute your hypothesis?
8. Why is a documented gap preferable to a fabricated observation or an unauthorized inspection?

Expected qualities: correct resource roles; meaningful scope and unit comparisons; a clear functional diagram; honest task evidence and limits; correct mandatory-failure logic; guest/host distinction; testable hypotheses; and permission-aware handling of unknowns. Review the affected lesson if your explanation is incomplete. A strong answer is defensible, not necessarily identical to the wording in this file.

### 11.4 Remediation and fresh attempt record

| Gap | Revisit | Fresh verification action |
|---|---|---|
| Resource role or installed/used confusion | Lessons 02 and 06 | Explain a different workload and independently collect relevant metric labels |
| Board topology or device classification | Lessons 03, 05 and 07 | Redraw an independently reasoned generic map, using U appropriately |
| OS or boundary misunderstanding | Lessons 08–10 | Trace a new local task and a hypothetical remote request separately |
| Requirement or unit error | Lesson 11 | Solve a previously unseen equivalent case with matched units |
| Evidence or safety error | Module 00 and Labs README | Restate rules, obtain authorization if needed, repeat with sanitized fresh records |
| Guided dependence | Guided lab for relearning only | Close all worked examples and repeat a fresh independent session |

Retest record:

| Date | Competency | New task/session | Actual result and evidence | Independent score / remaining limitation |
|---|---|---|---|---|
| | | | | |

Do not erase the original unsuccessful attempt. Record learning and corrections, then score the actual new performance. If all pre-written cases have been studied, construct a new equivalent scenario or have an instructor supply one without revealing its answer; use the same requirement and scoring rules. A learner may independently solve a new problem but self-assessment is not external certification. No result is pre-filled here.

## 12. Engineering relevance, boundaries and next action

| Downstream discipline | Why the independent skill matters |
|---|---|
| Software Engineering | Reproducing environment details and separating behavior from assumptions when reporting a defect |
| Data Engineering | Distinguishing working memory and storage limits, recording data-processing environment scope |
| DevOps, SRE and Platform Engineering | Read-only inventory, reproducible operational evidence, safe discrepancy handling |
| Backend and Distributed Systems | Identifying execution boundaries and local versus remote service dependencies |
| Machine Learning and MLOps | Checking CPU/GPU availability and reproducible model execution environments without unsupported acceleration claims |
| AI Infrastructure Engineering | Distinguishing host from allocated resources and investigating capacity requirements |
| AI Solution Architecture | Traceable requirements, verified constraints and defensible acceptance decisions |

The engineering trade-off here is between depth of information and safe, relevant evidence collection. More inspection is not always better. A second report can improve consistency but may share the same underlying source; precise-looking values can hide ambiguous scope or rounding. A conceptual diagram improves communication but does not establish a board schematic. An unresolved field makes the limits explicit and helps plan the next investigation. These are appropriate foundational skills, not production readiness claims.

Detailed benchmarking, kernel internals, virtualization implementation, hardware modification, network testing, infrastructure sizing, GPU programming and incident response remain deferred to dedicated modules. Do not attempt them to make this lab look advanced.

Update [learning-notes.md](../learning-notes.md), especially the independent lab, evidence index, requirement comparison and remediation records. If independent completion is achieved, safety passes and no mandatory conceptual error remains unexplained, review [Projects/README.md](../Projects/README.md) and read `Projects/project-acceptance-criteria.md` before starting the assessed project. If that planned entry has not yet been delivered, wait for its availability; do not invent a substitute rubric. Reuse lab evidence only with clear attribution and fresh verification where required by the project. The later module-review file establishes its own knowledge, practical and project gates.

**Next required instructional entry:** `Projects/project-acceptance-criteria.md`. Do not begin the assessed project before reviewing its acceptance criteria. Do not claim the final practical gate or the module exit gate has passed simply because this independent lab is complete.
