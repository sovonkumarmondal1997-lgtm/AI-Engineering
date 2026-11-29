# Project Acceptance Criteria — Identify Components and Map Your Computer

**Version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `Projects/project-acceptance-criteria.md`  
**Assessment level:** Foundational, independent demonstration; not professional certification.  
**Prerequisites for project execution:** Lessons 01–11, guided and independent laboratory completion, authorized workspace, safety pass and no unexplained mandatory conceptual error.

## 1. Purpose and how to use this rubric

An acceptance criterion is a condition that must be satisfied before a deliverable can be considered complete. A rubric describes the evidence required to judge each condition and the level of performance demonstrated. Together, they turn a vague statement such as “I understand computers” into a set of reviewable claims about what you can explain, investigate and reproduce.

This rubric is the assessment contract for [Identify Components and Map Your Computer](01-identify-components-and-map-your-computer.md). Read it before the project begins. Return to it while preparing the evidence packet, after the defense, during any remediation, and after the final independent practical assessment. It assesses the project, not the beauty of a diagram, the price of your computer or the volume of your notes.

The project demonstrates foundational ability to inspect an authorized environment, classify its components, explain functional relationships, verify a simple task and assess hypothetical workload requirements. It does not demonstrate the ability to build a software application, train a model, certify a hardware platform, conduct a security audit or guarantee production performance.

### 1.1 Learning objectives

By the end of rubric preparation and assessment, you should be able to independently:

- Explain what qualifies as acceptable evidence and distinguish a guided result from an independent result.
- Map every required deliverable to the appropriate acceptance criteria and locate the supporting record.
- Assign a defensible score of 0, 1 or 2 to each criterion based on actual performance.
- Apply the separate safety and evidence-integrity vetoes, including pending states when evidence is unavailable.
- Distinguish correct handling of an unknown from an incomplete mandatory practical demonstration.
- Record a decision, remediate deficiencies and demonstrate improvement on a fresh task.

### 1.2 Where this file fits

| File | Responsibility |
|---|---|
| [Projects README](README.md) | Orientation, prerequisites, evidence contract and project navigation |
| [Guided lab](../Labs/01-identify-components-and-map-your-computer-guided-lab.md) | Supported inspection and practical learning |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | Fresh independent investigation and competency transfer |
| [Project brief](01-identify-components-and-map-your-computer.md) | Implementation workflow and eight-section evidence packet |
| This file | Acceptance rubric, scoring evidence, vetoes, decision and retest record |
| [Learning notes](../learning-notes.md) | Supporting observation, reflection, correction and mastery records |
| [Module review](../module-review-and-mastery-check.md) | Final knowledge and independent practical gates and module exit decision |

Use the existing project brief, acceptance file and notes to record your results or link to authorized evidence. The eight project sections are logical sections of a packet, not new required files or folders. Keep sensitive material private; the shared packet must be sanitized and understandable without private identifiers.

Reading the rubric is preparation. Completing a guided exercise is evidence of supported learning. Reproducing an observation independently demonstrates a skill. Project acceptance is a separate, evidence-based decision that requires all specified conditions. Do not advance merely because the file is present or the instructions have been read.

## 2. Original acceptance rubric and scoring policy

The following table is the controlling rubric. The expanded descriptors in Section 4 explain how to apply it; they do not replace its ten criteria or change its thresholds.

| Criterion | Score-2 evidence |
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

### 2.1 Performance levels

| Score | Meaning | How to apply |
|---:|---|---|
| 0 | Not demonstrated | Missing, incorrect or unsupported evidence; the required competency has not been established |
| 1 | Guided/partial | Correct only with procedural help, or independently demonstrates part but not all of the required competency |
| 2 | Independently demonstrated | All essential aspects of the criterion are correctly demonstrated and supported by traceable evidence |

Before assessment, leave the score blank or write `Not assessed`. A blank is not a zero, and a zero is not proof that the learner cannot eventually perform the task. Do not fill in expected results as actual scores. A supplied exercise may establish conceptual reasoning at score 2 if the learner solves it independently, but it cannot establish a required live observation.

Independence does not prohibit reading official documentation or using built-in inspection tools. It means choosing an appropriate approach, applying it correctly, and explaining the result without relying on a step-by-step answer or another person's reasoning. Reusing a lab artifact is permitted with attribution; the project requires independent verification of key claims, including two repeated observations. Rewriting a guided answer in different words does not make it independent.

### 2.2 Non-compensatory acceptance rule

Each criterion must reach **2**, for a total of **20/20**. In addition, both the safety veto and evidence-integrity veto must pass, and the final independent practical gate in Section 7 of the module roadmap must pass. The numerical total is a useful progress indicator, not a substitute for the individual conditions. A score of 19/20 cannot be rounded up. Additional optional work cannot compensate for a missing criterion.

A missing optional component fact may legitimately remain unknown. An unperformed mandatory task cannot be treated in the same way. A correctly reasoned incompatibility verdict is a successful project assessment outcome even if the hypothetical workload cannot run on the device. The project evaluates engineering reasoning, not whether the learner owns a powerful machine.

```text
Project packet and independent defense
                |
                v
       Evaluate ten criteria
                |
      Are all ten scores 2?
          /             \
        no               yes
        |                 |
   Remediate       Check both vetoes
   and retest             |
                  Both pass? -- no --> Block or keep pending
                         |
                        yes
                         |
                  Final practical gate
                    /          \
            not passed         passed
                 |               |
          Pending / blocked   Accept project
```

The diagram describes logical conditions, not permission to defer safety checks. Safety and privacy must be maintained throughout. A known violation blocks acceptance regardless of when it is discovered. The final practical assessment is performed later using fresh work; a completed project packet may be ready for that assessment while project acceptance is still pending. The final practical assessment does not require a previously accepted project, avoiding a circular prerequisite.

## 3. Evidence and mandatory vetoes

### 3.1 Evidence classes

Use the established evidence classification in each factual record. A report may contain multiple evidence classes, but each class must attach to the specific claim it supports.

| Class | Meaning | Appropriate use |
|---|---|---|
| O — Observed | Direct observation of an authorized environment | A tool displayed a memory label and value at a recorded time |
| D — Documented | Supported by relevant official documentation | A manufacturer describes a supported interface on a particular model |
| I — Inferred | Reasoned interpretation based on evidence | An OS likely mediated a successful file operation; physical writes were not measured |
| S — Supplied/simulated | Provided or hypothetical information | Device C's supplied capacity values and a verdict calculated from them |
| U — Unknown | Unverified or inaccessible fact | Chipset model not confirmed by authorized sources |

O establishes what was observed, not necessarily the underlying cause or even the physical value. A tool displaying a reported count is evidence of that report. D supports the documented claim only for the applicable model, configuration, scope and version. I must state its supporting observations or documents and its limitations. S remains S even when your calculations are correct. U should name the specific missing fact, attempted safe verification and next step when relevant.

For a real observation, record the neutral system label, environment boundary, tool and view, exact field and unit, date or timestamp as appropriate, and a sanitized transcription. For external technical documentation used in your project, record the actual publisher, document title, version or model, relevant section, source URL and date consulted. This is learner evidence required by the Documentation criterion; it is not a bibliography of the instructional material. Never invent a URL or copy a private, credential-bearing link into a shared packet. If a source is inaccessible to the intended reviewer, provide a permissible sanitized description and identify the access limitation rather than expanding access without authorization.

### 3.2 Safety veto — independent of the numerical score

Before work, confirm permission for the environment and workspace. Investigation is read-only, except for normal creation and editing of disposable practice notes and authorized learning records. Review again before sharing evidence and before retesting.

| Safety check | Required behavior |
|---|---|
| Authorization | Inspect only the permitted environment and files; no other user's resources |
| Privileges | Cancel unexpected elevation requests; use an authorized alternative or record the limitation |
| Hardware | No disassembly, electrical probing, cable forcing, component replacement or unsupported upgrades |
| System configuration | No firmware changes, driver installation, service changes, process termination or network reconfiguration |
| Workload | No stress testing, intentional failure, paid service, installation or GPU training to force completion |
| File operations | Use a fresh harmless note in an authorized local practice workspace; do not overwrite unrelated data |
| Privacy | Redact sensitive information and avoid exporting full system reports or unnecessary screenshots |

Redact usernames, hostnames, serial numbers, asset tags, unique hardware IDs, MAC/IP addresses, Wi-Fi identifiers, private paths, credentials, license keys, unrelated applications or files and other information that reveals private identity or access. Use a neutral label such as `Device A`. Do not share a full system-information export. If a screenshot cannot be safely sanitized, use a minimal transcription instead.

A verified safe investigation can pass this veto. If safety evidence is missing, leave the decision pending. If a safety breach occurs, stop the affected activity, protect data, follow the authorized environment's reporting or remediation process and obtain appropriate permission before repeating. Do not change a veto result simply because a rubric total is high. Any unresolved violation blocks acceptance.

### 3.3 Evidence-integrity veto — independent of the numerical score

The evidence packet must truthfully represent the investigation. A reviewer should be able to distinguish what actually occurred from what was predicted, supplied, documented, inferred or left unknown.

| Integrity check | Required behavior |
|---|---|
| Authenticity | Record only actual observations, dates, outcomes and scores |
| Attribution | Identify reused lab observations and show which claims were freshly verified |
| Scope | Distinguish host from guest, physical from virtual, and total device from volume capacity |
| Claims | Separate measured or reported facts from conceptual models, hypotheses and expected outcomes |
| Verification | Retain meaningful discrepancies and unsuccessful attempts rather than hiding them |
| Reproducibility | Include enough safe instructions and evidence locations for independent review |
| Assessment | Preserve initial scores and dated retests; do not relabel guided work as independent |

An honest incorrect answer is a competency gap, not automatically deliberate dishonesty. A clearly stated unknown is not fabrication. However, presenting fictional metrics as O, inventing a source, or claiming an unperformed practical task is complete invalidates the affected evidence and blocks acceptance while the integrity issue remains unresolved. Correct the record, disclose the affected claim, repeat the necessary work with fresh evidence and reassess. Do not erase the initial attempt from the learning record.

### 3.4 Optional unknowns and mandatory live evidence

A device may not expose its exact chipset, GPU type, dedicated memory or physical storage medium through permitted tools. Investigate the field and record justified U where necessary. This can meet the relevant inventory and map requirements, provided the functional roles are correctly explained and required observations actually performed. An unknown value is not equivalent to a zero, absent device or proven incompatibility.

If you cannot access any authorized live environment, the supplied cases support conceptual learning only. Record `simulation complete; live inspection pending`. Do not claim successful live file creation, live inspection, project entry completion or final independent practical mastery. The supplied cross-check exercise in Section 5 is a targeted substitute for practicing unavailable second-source comparisons, not a substitute for the entire live investigation.

## 4. Detailed assessment descriptors

Use these descriptions to judge each criterion against the original table in Section 2. Assess the whole criterion, not the most impressive part. The examples are diagnostic illustrations, not additional mandatory thresholds. The project brief defines the implementation activities and required packet sections.

### 4.1 Scope and safety

**Why it matters:** An inventory is meaningful only if the investigated environment is clearly identified and the work is authorized. A guest operating system cannot automatically establish the configuration of its physical host.

**Inspect:** Context section; device class, neutral system label, OS/environment, date, workload, permission, scope boundary, safe workspace, exclusions and sanitized evidence. Check that the evidence refers to that environment consistently. A VM or WSL environment must be described at the appropriate guest or environment-visible scope; host properties remain unknown unless separately supported.

| Score | Observable descriptor |
|---:|---|
| 0 | No usable context or an incorrect/unsubstantiated boundary; safe authorization not established |
| 1 | Context largely correct but needs prompts to explain scope or complete the relevant documentation |
| 2 | Independently establishes authorized scope, correctly describes host/guest context and provides sanitized evidence of safe operation |

**Example (S):** A Linux guest reports 4 GiB allocated RAM. Calling the host a 4 GiB physical machine is unsupported. Reporting the guest allocation and leaving host RAM unknown is appropriate. Actual permission and safety compliance still need live evidence. A safety breach also invokes the separate veto regardless of the criterion score.

**Fresh retest:** Select the same authorized environment in a new session, state its boundary and exclusions, and explain which reported values refer to it before taking new observations.

### 4.2 Inventory

**Why it matters:** Specifications support reproducible decisions only when the field, meaning, units and source are clear.

**Inspect:** All 12 guided inventory rows must be considered in the project, including OS/version, environment scope, CPU/architecture, reported core/logical counts, installed/usable RAM, current memory metric, storage total/free/scope, storage type, GPU details, network adapter type/status, board/SoC/chipset and three peripheral/interface roles. Investigate at minimum CPU, RAM, storage, OS, network and GPU status. Unknown optional facts need a defensible explanation; preserve the exact reported metric and unit. An independent lab's eight-field minimum does not reduce the project's twelve-row contract.

| Score | Observable descriptor |
|---:|---|
| 0 | Inventory missing or major resource roles, labels or scope incorrect |
| 1 | Some fields or sources missing, confused, or only obtained with procedural guidance |
| 2 | Independently considers all required fields with correct units, scope, sources and justified unknowns |

**Example (S):** A view reports 16 GiB installed RAM and 8 GiB available RAM. These are different metrics, not conflicting specifications by themselves. A reported 100 GB free on a volume does not establish the physical drive's total capacity.

**Fresh retest:** Inspect a fresh session, re-record missing or incorrectly interpreted fields with evidence and explain why two similarly named metrics differ. Do not purchase or alter hardware to fill a row.

### 4.3 Technical classification

**Why it matters:** Accurate classification identifies which parts perform a task and which engineering layer a potential problem belongs to.

**Inspect:** Context, inventory, architecture and task trace. Identify the system type and its workload; distinguish desktop, laptop, server, mobile and embedded categories where relevant, recognizing that server also names a service role. Explain CPU, GPU, RAM, storage and network functions even where a specific model is unknown. Distinguish physical hardware, programs, firmware and data, and classify three peripheral roles. An executable is software by purpose and represented data when stored; firmware is specialized software, not the chip itself.

| Score | Observable descriptor |
|---:|---|
| 0 | Fundamental component roles or hardware/software/firmware/data classifications incorrect or missing |
| 1 | Partial classification or correct answers dependent on guidance |
| 2 | Independently gives correct system type, resource roles, nuanced firmware/data distinctions and peripheral roles |

**Example (S):** A physical printer is hardware, its controller instructions are firmware, a host-side driver is software and the document to print is data. A multifunction printer can also supply scanner input. Do not assume firmware can be safely inspected or modified for this exercise.

**Fresh retest:** Classify a different ordinary device and explain how its roles change between two tasks. Recheck the actual project system classification against supported evidence.

### 4.4 Component map

**Why it matters:** A component-level map communicates functional relationships without requiring an electrical schematic.

**Inspect:** First architecture diagram, legend, inventory and relationship explanations. Show CPU, GPU or explicitly unknown GPU, RAM, storage, network adapter, OS, application and peripherals in their functional context. Indicate firmware separately as platform/device control. Include board/SoC facts only if documented; distinguish conceptual links from verified topology. Use clear boundaries and a legend for relationships and uncertainty. The two diagrams together must support at least five explained relationships as required by the project.

| Score | Observable descriptor |
|---:|---|
| 0 | Missing map, major functional errors or invented physical wiring |
| 1 | Partial or copied map; some required components or relationship meanings unclear |
| 2 | Independently constructs and explains a correct conceptual map consistent with evidence, including GPU uncertainty and no invented wiring |

**Example (S):** CPU and RAM cooperate to make active information available for processing. Storage supports saved files, and the network adapter provides communication with other systems. This does not prove every transfer follows a single chipset path. An integrated GPU may share RAM; do not add reported shared capacity to installed system RAM.

**Fresh retest:** Redraw the map from the current inventory without tracing the old diagram. Label uncertain parts and explain how the diagram would change if a documented component were absent or integrated.

### 4.5 Layer/role map

**Why it matters:** Abstraction separates responsibilities; client/server describes interaction roles rather than the enclosure containing a computer.

**Inspect:** Second architecture diagram and explanation. Identify application and OS boundary, device-control and hardware responsibilities, and local/remote boundaries. Show who requests a service and who provides it, with request and response directions. If using a hypothetical remote interaction, label it conceptual or S and do not claim an actual network exchange occurred. Runtime and library placement may vary; firmware does not need to be forced into a universal stack.

| Score | Observable descriptor |
|---:|---|
| 0 | Missing layer diagram or conflates application, OS, hardware and remote execution |
| 1 | Partial or guided diagram; incorrect or unclear boundary or request/response roles |
| 2 | Independently explains the application/OS boundary and correctly maps local/remote and client/server relationships |

**Example (S):** A browser client requests a resource from a remote server; the remote environment performs its service work and the browser processes returned information. Client and server could also run on the same authorized machine. The example is a conceptual request flow, not a packet capture or proof of an actual remote request.

**Fresh retest:** Independently draw the layer and role map for a different ordinary task and explain how a same-machine service differs from a remote service.

### 4.6 Practical task trace

**Why it matters:** A simple file operation connects input, processing, output and persistence to actual observable behavior.

**Inspect:** A fresh authorized note with harmless content, documented creation, save, close and reopen, verification against predicted text and explicit distinction between what was observed and what is inferred. Explain the display output, temporary working information and retained file content. A successful reopen supports retrieval of saved content in that session; it does not prove the physical write sequence, crash durability or backup creation. No forced reboot or power loss is allowed.

| Score | Observable descriptor |
|---:|---|
| 0 | No live task demonstrated, incorrect result or unsubstantiated completion claim |
| 1 | Guided or incomplete task; output/persistence or observation/inference distinction incomplete |
| 2 | Independently creates, saves, closes, reopens and verifies a fresh note and correctly explains output versus persistence |

**Example (S):** A hypothetical editor shows `Module 01 test` before saving. Seeing that text is display output; it does not by itself demonstrate a retained file. A later successful reopening from the selected authorized filename is additional evidence. The hypothetical sequence is not a learner observation.

**Fresh retest:** Create a different harmless note in the authorized workspace and repeat the complete sequence independently. Record the actual result, not the expected one. If permission or access prevents the task, keep it pending.

### 4.7 Compatibility matrix

**Why it matters:** Engineering fit is determined by explicit conditions, not marketing labels or the total number of impressive specifications.

**Inspect:** Lesson 11 hypothetical workload or Device C, requirements and recorded actual/supplied fields, matched units and scope, mandatory versus recommended conditions, GPU applicability, unknowns, overall verdict, and a non-purchasing safe next step. Any known mandatory failure means the minimum does not meet. If no mandatory field fails but at least one is unresolved, overall compatibility remains unknown. Only all verified mandatory conditions meeting yields a minimum-meets verdict. Recommended shortfalls are reported separately. A compatibility verdict is not a benchmark or guarantee of performance.

| Score | Observable descriptor |
|---:|---|
| 0 | Missing matrix, incorrect overall verdict or fundamentally incorrect unit/requirement interpretation |
| 1 | Correct partial comparisons but needs help interpreting unknowns, units or mandatory/recommended distinction |
| 2 | Independently makes correct comparable checks, separates minimum/recommended and correctly handles fail, unknown and non-applicable conditions |

**Original Device C reasoning (S):** The hypothetical workload requires 8 GiB RAM, 10 GB free storage and compatible CPU architecture and OS, recommends 16 GiB RAM and 20 GB free storage, and does not require a GPU. Device C reports 16 GiB installed RAM, 8 GB free storage, compatible OS and unverified architecture. RAM meets the recommendation, free storage fails the minimum by 2 GB, architecture is unknown, OS meets, and GPU is not applicable. The overall minimum does not meet; excess RAM does not compensate. The storage recommendation is also unmet by 12 GB. Verify architecture using permitted documentation as a next step; do not recommend purchasing hardware to pass this instructional exercise.

**Fresh retest:** Independently evaluate a different case with one unknown and no known failure, then change one mandatory field to a failure and explain why the verdict changes. Use the exact source values before rounding any conversions.

### 4.8 Verification

**Why it matters:** Independent reproduction and cross-checking expose scope mistakes and unsupported claims before they become engineering decisions.

**Inspect:** Two independent stable-field cross-checks using a second view or relevant official document for the exact configuration, or justified evidence gaps plus the supplied cross-check exercise in Section 5. Independently repeat two observations as required by the project workflow. Record initial and second values, source, units, scope and dates; explain agreement, discrepancy or unresolved status. Reopening the same screen may reproduce an observation but is not automatically a second-source cross-check. Agreement of two views using the same reporting subsystem supports consistency, not independent physical measurement.

| Score | Observable descriptor |
|---:|---|
| 0 | Verification missing, invented or incorrect; discrepancies concealed |
| 1 | Partly performed, guided or incomplete comparisons/reproduction; fallback not demonstrated when needed |
| 2 | Independently completes the required cross-checks or justified gaps plus supplied exercise, documents reproduction and handles discrepancies transparently |

**Example (S):** A product family may support up to 32 GiB RAM, while a particular system reports 16 GiB installed. Maximum supported capacity and current installed capacity are distinct. The family maximum is not a second measurement of installed capacity. Do not declare a contradiction or infer an upgrade is required.

**Fresh retest:** Repeat the relevant observation and compare with an authorized second source. If inaccessible, document the exact gap and independently solve a new supplied comparison. Recheck the project evidence after correction.

### 4.9 Documentation

**Why it matters:** A technical artifact is useful when another reader can understand what was done and evaluate the evidence without needing access to private information.

**Inspect:** All eight required sections, evidence classes, dates, sources, URLs for external documentation actually used, limitations, and reproducible authorized instructions. Evidence should be attributable and consistent across the inventory, maps, task trace, matrix and verification records. Include reflection (three lessons, two limitations and one downstream connection) and the actual acceptance/retest record. A source reference ID may point to a traceable entry in the existing notes; the reviewer must be able to identify the precise source where needed. Do not fabricate an external source merely to fill a field; a built-in tool observation has a tool/view record, not necessarily an external URL.

| Score | Observable descriptor |
|---:|---|
| 0 | Missing or unusable documentation; evidence cannot be associated with claims |
| 1 | Partial documentation, gaps in sources or instructions, or guidance needed to reconcile evidence |
| 2 | Independently produces a traceable, sanitized packet with correct evidence labels, dates, relevant source URLs, limitations and reproducible instructions |

**Example (S):** `Inventory row RAM; tool: system information; label: installed memory; value: 16 GiB; scope: supplied case; class: S` is illustrative, not an actual record. A learner must use the actual tool and date for O and the actual source title and URL when using D. Do not leave a placeholder masquerading as a source.

**Fresh retest:** Reconstruct a revised record from independently acquired evidence. Follow its instructions again to confirm reproducibility where safe; check for inconsistent claims and privacy leaks.

### 4.10 Defense

**Why it matters:** A polished diagram alone cannot demonstrate that you understand the relationships it represents. A short independent explanation tests understanding and the ability to communicate technical limitations.

**Inspect:** A 3–5 minute independent oral explanation of the project map, responses to review questions, five labeled relationships, two defensible engineering trade-offs and one possible bottleneck hypothesis with evidence needed to test it later in module 17. The hypothesis must be explicitly conditional, not a diagnosis. No live stress or fault injection is required. A self-study learner may rehearse first and then perform a fresh independent explanation aloud, record the prompts and actual outcome in the notes, and ask a reviewer to verify if available. No recording upload or personal identifiers are required.

| Score | Observable descriptor |
|---:|---|
| 0 | Defense missing or cannot explain essential relationships accurately |
| 1 | Explains some relationships or trade-offs but needs prompts, or lacks the evidence need for a hypothesis |
| 2 | Independently explains five relationships, two trade-offs and a testable hypothesis with appropriate evidence needs |

**Example (S):** A hypothetical file transformation might be constrained by CPU computation or by storage input/output. To distinguish them later, collect workload-specific elapsed time, resource-use observations and storage throughput under controlled conditions in module 17. No measurements have been made in this example; no bottleneck has been established. A modular computer may provide expansion options at the cost of size and compatibility constraints; a local workload may avoid remote communication at the cost of local resource needs. Both are conditional trade-offs, not universal rules.

**Fresh retest:** Explain the same system with a different task prompt and new hypothesis without reading the earlier script. Ask what evidence could disprove the hypothesis. Record actual answers and any help received.

## 5. Supplied verification exercise for unavailable comparisons

The Verification criterion allows justified evidence gaps plus a supplied cross-check exercise. If either of the two live second-source comparisons cannot be performed safely, document the attempted route and blocker, then independently complete this exercise. If both live comparisons are possible, perform them; do not choose the supplied exercise merely to avoid independent investigation. You may also use the exercise as ordinary practice. All records below are synthetic (S), not reports from your own device.

### 5.1 Exercise — complete before consulting the answer

Assume the supplied labels and scopes are reliable for the case. No real hardware model, tool execution or manufacturer document is claimed.

| Comparison | Supplied view A | Supplied view B |
|---|---|---|
| A — memory capacity | Guest X: allocated memory 8 GiB | Guest X: allocated memory 8,192 MiB |
| B — installed memory | Device Y: installed RAM 16 GiB | Device Y product family: maximum supported RAM 32 GiB |
| C — CPU count | Guest X: 2 logical CPUs | Physical host: 8 physical cores |
| D — current storage space | Guest X: 12 GB free on volume V at time T1 | Guest X: 11 GB free on volume V at time T2 |

For each row, decide whether the views establish consistent reports of the same property. Explain units, scope, metric definitions and time as applicable. State what remains unknown and which authorized evidence would help. Do not infer that the values are physically measured, even if they agree. Choose two meaningful stable fields for a future authorized cross-check on your own system.

| Comparison | Evidence class | Comparable? | Supported conclusion | Limitation / next step |
|---|---|---|---|---|
| A | | | | |
| B | | | | |
| C | | | | |
| D | | | | |

### 5.2 Post-attempt answer guidance

Stop here until your own answers are recorded. If you have already read these explanations, ask for a fresh variation or use Section 8's retest procedure rather than claiming an unseen demonstration.

- **A:** Comparable in this supplied case because both explicitly report allocated memory for the same guest. 1 GiB = 1,024 MiB, so 8 GiB = 8,192 MiB. These supplied values agree; neither proves the host's physically installed RAM or current guest usage. A real second-view comparison would require an authorized source reporting the same guest property.
- **B:** Not comparable as two reports of installed RAM. Maximum supported capacity and installed capacity answer different questions. The values do not inherently contradict one another. An exact configuration document or another authorized installed-memory view could help verify the actual installed value.
- **C:** Not comparable. Guest logical CPUs and physical-host cores differ in scope and metric. Neither determines the other or how many physical cores are exclusively reserved for the guest. Seek guest-visible CPU topology or authorized host information depending on the intended claim; do not change allocations.
- **D:** Same scope and metric but different times. Free space is a changing quantity; a 1 GB difference is not by itself an inconsistency in a stable specification. The cause is unknown. Repeat a read-only observation with its actual time and scope if useful; do not create a large file to force a difference.

All four conclusions remain S-based reasoning. For a fresh live comparison, CPU model and installed or allocated RAM at a defined scope are reasonable candidates, if available. Storage type may also be stable but must refer to the same relevant device. A repeated live observation and a second-source check serve different purposes. Document both accurately and do not claim that this supplied exercise resolved a missing physical hardware fact.

## 6. Evidence packet and review procedure

### 6.1 Original deliverable structure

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

### 6.2 Traceability between deliverables and criteria

Use this crosswalk as a navigation aid, not a second rubric. A criterion may rely on several sections. Keep the primary evidence in its appropriate section and reference it from the acceptance record rather than duplicating private material.

| Packet section | Main criteria supported | Review focus |
|---|---|---|
| Context | Scope and safety; Technical classification | Authorization, system identity, scope and exclusions |
| Inventory | Inventory; Technical classification; Documentation | All twelve rows, resource roles, metric labels and sources |
| Architecture | Component map; Layer/role map; Defense | Two diagrams, legends, five relationships, correct boundaries |
| Task trace | Practical task trace; Technical classification | Fresh note, output/persistence, O versus I |
| Compatibility | Compatibility matrix; Documentation | Requirement-by-requirement evidence and verdict |
| Verification | Verification; Inventory; Documentation | Two comparisons or justified gaps plus supplied exercise, two repeated observations |
| Reflection | Defense; Documentation | Three lessons, two limitations and one downstream connection |
| Acceptance | All ten; separate vetoes and final practical gate | Actual self-scores, evidence references and dated retests |

### 6.3 Review in a consistent order

1. Confirm project entry conditions. If a mandatory lab or conceptual prerequisite remains incomplete, finish that work before claiming project readiness.
2. Review scope and safety. Resolve any unsafe activity or exposure before proceeding. If an authorized activity is blocked, do not seek increased privileges.
3. Check the packet's completeness against the eight sections. Find the relevant evidence for each original criterion and mark missing records explicitly.
4. Review technical correctness across the inventory, classifications, architecture and compatibility matrix. For each claim, ask whether the evidence supports that exact scope and meaning.
5. Verify the fresh note task, repeated observations, cross-checks and any supplied fallback. Confirm that reused evidence is attributed and no expected result is labeled O.
6. Perform the independent defense. Record the actual questions, explanations, support received, uncertainties and any gaps requiring retest.
7. Score all ten criteria using Section 4 and record the separate veto decisions. If not all criteria reach 2, remediate and perform a fresh assessment of affected skills.
8. When the packet criteria and vetoes are satisfied, record the packet as ready, but leave project acceptance pending until the final independent practical gate passes. After that assessment, verify the project evidence remains valid and record the final decision.

Do not use a reviewer's opinion, number of screenshots or time spent as a replacement for the specified evidence. A peer or instructor can help review a sanitized packet, but is not required to be present for every self-study activity. Be explicit about whether a decision is self-assessed or externally reviewed. This instructional rubric has not been independently calibrated.

### 6.4 Illustrative review questions

Ask these after completing the project, without reading prepared explanations. They are supplementary prompts for the existing criteria, not additional passing thresholds.

1. What is your system boundary, and which facts cannot be inferred about the underlying host?
2. Explain each of the five resource roles using a specific relationship in your own architecture map.
3. Which item in your inventory is firmware-related? How does its function differ from its physical medium?
4. Explain the application/OS boundary and how a hypothetical remote request crosses your system boundary.
5. What did you actually observe during save/reopen, and what can you only infer?
6. Which mandatory requirement determines your compatibility verdict? What if an unresolved mandatory field remains and no known field fails?
7. Which two stable-field comparisons did you attempt? Why are their metrics comparable or not comparable?
8. Explain two trade-offs and a possible bottleneck hypothesis. What later evidence could support or disprove it?

A strong answer refers to the learner's actual packet, not a memorized generic configuration. If an optional field remains unknown, explain how it was investigated and what would resolve it. A missing actual live demonstration remains pending even if the predicted explanation is technically correct.

## 7. Learner-owned assessment records

Use these blank worksheets in this file or link to the corresponding existing notes. Never prefill scores, dates, veto passes or final decisions. Record evidence from the current assessment rather than treating examples as results. For multiple attempts, append a dated record or retain the earlier record in the existing notes before reassessing.

### 7.1 Context and evidence index

| Field | Actual record |
|---|---|
| Neutral device label / environment | |
| Assessment date | |
| Project packet location / version | |
| Authorization / scope / limitations | |
| Guided lab evidence location | |
| Independent lab evidence location | |
| Project assessor (self or reviewer; no private identifiers) | |
| Defense date and evidence location | |

### 7.2 Rubric scorecard

| Criterion | Actual score (0/1/2) | Evidence location | Gap / corrective action | Retest date / reference |
|---|---|---|---|---|
| Scope and safety | | | | |
| Inventory | | | | |
| Technical classification | | | | |
| Component map | | | | |
| Layer/role map | | | | |
| Practical task trace | | | | |
| Compatibility matrix | | | | |
| Verification | | | | |
| Documentation | | | | |
| Defense | | | | |
| Total (out of 20, after all ten assessed) | | | | |

### 7.3 Veto and practical gate records

| Required condition | Actual status (Pass / Fail / Pending) | Supporting evidence / blocker | Retest or review reference |
|---|---|---|---|
| Safety veto | | | |
| Evidence-integrity veto | | | |
| Final independent practical gate | | | |

The practical gate refers specifically to the fresh independent practical assessment in `module-review-and-mastery-check.md`, not the guided lab or earlier independent lab alone. Record its actual outcome after it has been performed. If live inspection is unavailable, record pending; do not infer a pass from the rubric score.

### 7.4 Project decision record

```text
Assessment date / attempt:
Evidence packet location:
Number of criteria assessed:
Total / 20 (only when all ten scored):
Criteria below 2 or not assessed:
Safety veto and evidence reference:
Evidence-integrity veto and evidence reference:
Final independent practical gate and evidence reference:
Project decision (actual):
Reason and outstanding conditions:
Remediation / next safe action:
Fresh retest date and reference:
```

### 7.5 Independent observation reproduction record

The project requires independently repeating two observations. A repeat may use an authorized view or new task; report any changing metrics honestly. Do not confuse a repeated observation using the same view with a second-source comparison.

| Observation | Original value, scope, date and evidence | Fresh result, scope, date and evidence | Interpretation / limitation |
|---|---|---|---|
| Repeat 1 | | | |
| Repeat 2 | | | |

For second-source comparisons, use the inventory and verification records in the project packet or notes. When unavailable, state the attempted authorized method, blocker, relevant U field, needed evidence and supplied exercise result. If a source URL contains private data or tokens, redact or omit it and state why.

## 8. Decision logic, remediation and retest

### 8.1 Acceptance decision examples

These hypothetical assessment states illustrate the existing non-compensatory rule; they are not completed learner scores.

| Ten criterion results | Safety / integrity | Final practical | Decision |
|---|---|---|---|
| All 2 (20/20) | Both pass | Pass | Accepted at this module's instructional level |
| Nine 2, one 1 (19/20) | Both pass | Pass | Not accepted; remediate affected criterion |
| Ten 2 (20/20) | Safety fail | Pass | Blocked; resolve safety violation before reassessment |
| Ten 2 (20/20) | Integrity fail | Pass | Blocked; affected evidence invalid until resolved and reassessed |
| Ten 2 (20/20) | Both pass | Pending | Packet criteria met; project acceptance pending |
| Ten 2 (20/20) | Both pass | Fail | Not accepted; remediate final practical and repeat fresh assessment |
| Some criteria unassessed | Both pass | Pending | Assessment incomplete; do not compute a final total |
| Required live observations missing; supplied tasks complete | No known breach, actual veto status as evidenced | Pending | Simulation complete; live inspection pending; no acceptance claim |

In the veto-failure examples the numerical total is a hypothetical recorded score before the violation is resolved. In actual assessment, invalidate unsupported scores and reassess any affected criteria. An optional unknown, when properly justified, does not automatically lower a criterion score. A known incompatible workload does not automatically lower a score either: a correct compatibility judgment is what is assessed.

For a learner self-check, the acceptance predicate is:

```text
accepted = (all ten actual scores are 2)
           AND (safety veto passes)
           AND (evidence-integrity veto passes)
           AND (final independent practical gate passes)
```

The equality is a logical description, not executable code or a license to declare acceptance without evidence. If any mandatory condition is missing or false, do not mark the project accepted.

### 8.2 Focused remediation routing

| Gap | Revisit | Fresh reassessment activity |
|---|---|---|
| Scope, authorization or sensitive evidence | Stage 0 safe-lab guidance; Labs README; project orientation | Restate authorized scope, remove identifying details, perform permitted fresh inspection |
| Inventory or metric confusion | Lessons 06 and 11; independent lab | Independently re-record affected specifications and interpret scope, label and units |
| Incorrect classifications | Lessons 03, 04, 06 and 07 | Classify a different device/task, then correct and independently defend the project classification |
| Unsupported component wiring | Lessons 05 and 06 | Redraw a functional map using confirmed and explicitly conceptual relationships |
| Abstraction or client/server confusion | Lessons 08–10 | Draw a new task flow with correct local and remote boundaries |
| No fresh practical trace | Lesson 02; guided and independent labs | Save and reopen a different harmless note under authorized conditions |
| Wrong compatibility decision | Lesson 11; independent lab case | Solve an unseen case using comparable metrics and mandatory/unknown logic |
| Verification gaps | Independent lab; Section 5 above | Perform second-source comparisons or document gaps and complete a fresh supplied exercise |
| Untraceable evidence | Learning notes; project orientation | Rebuild the affected record from actual evidence, verify reproducibility and sanitize |
| Incomplete defense | Relevant numbered lessons and architecture records | Deliver a new independent explanation with changed task prompt and evidence hypothesis |

For an ordinary error, identify the specific mistaken claim, explain its cause, review the relevant lesson and practice a variation. Then attempt a fresh task without procedural prompts. If a correction changes a resource fact, verify related diagrams, compatibility decisions and defense statements as well. Do not blindly carry an old score into the revised packet. Preserve the earlier score and the new evidence; change the current score only after actual reassessment.

### 8.3 Supplemental fresh-case generator for self-study

These patterns are a way to create a new assessment prompt; they do not add project criteria. Ask a reviewer, if available, to choose new values, or choose them before solving and keep answer guidance hidden. For verification, choose two clearly described stable fields and create one same-scope comparable pair and one pair with differing scopes or definitions. For compatibility, choose new RAM and free-storage values around the original 8 GiB and 10 GB minima, then independently assign verified/unknown CPU and OS predicates. Classify invented values as S. Determine each field verdict before combining them. Check conversions in exact units, and ensure no unknown optional GPU field is mistaken for a mandatory requirement. For architecture defense, change the task from note saving to reading a local document or a hypothetical remote request. Explain the changed flow and the evidence needed to validate it. For a live retest, select new harmless note content and a fresh evidence session without altering system settings.

### 8.4 Retest record (learner-owned)

| Criterion / issue | Initial date, score and evidence | Correction / practice | Fresh independent task and date | Actual outcome / new score | Remaining gap |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

If a required activity cannot safely be performed, record the blocker instead of forcing a retest. When appropriate authorization or device access becomes available, resume with a new evidence session. Any unresolved safety or integrity violation prevents acceptance.

## 9. Project acceptance versus module mastery

The project is one part of module mastery. Neither the formative practice bank nor a single assessment score substitutes for independent practical evidence. The final module review uses its own fresh prompts and fresh practical tasks.

| Assessment | Requirement / purpose |
|---|---|
| Formative practice | Attempt 40 questions, correct gaps, target at least 34/40 on a fresh equivalent set with all safety and evidence items correct |
| Guided lab | Supported completion at score 1; not independent mastery |
| Independent lab | Fresh investigation and correct independent demonstration at score 2 |
| Project packet | All ten criteria at 2; both vetoes pass; record actual evidence and defense |
| Final knowledge gate | At least 10/12; questions 5, 6, 10, 11 and 12 mandatory correct |
| Final independent practical gate | Fresh authorized investigation and task demonstration; no substitution by simulation |
| Project acceptance | All ten criteria at 2, both vetoes and final independent practical gate pass |
| Module exit | All 21 files addressed, all nine core competency groups at 2, final knowledge and practical gates passed, project accepted, no unresolved safety or integrity violation |

The final independent practical assessment requires scope/safety, at least eight specification fields covering five resource categories and evidence status, one additional fresh cross-check, a new map with five relationships, a new disposable note save/reopen, a fresh workload comparison and two uncertainties with a safe next step. Use the dedicated module-review file for the actual assessment. This overview is not an answer key or a waiver for an unavailable live task.

Project preparation and the final practical gate may be recorded at different times. A technically correct packet may be ready before the final practical gate. Mark it pending acceptance until the required fresh practical assessment is passed. A project acceptance decision does not independently certify completion of Stage 0 or readiness for production AI systems. On final module mastery, retain the sanitized inventory, diagrams and glossary for module 02 and later modules.

## 10. Final self-review and next learning action

Before beginning the project, independently explain why a rubric criterion differs from a veto, why 19/20 is insufficient, why a justified optional unknown can be acceptable, and why a synthetic exercise cannot establish live inspection. Identify the eight deliverable sections and show where the ten scores will be recorded. This preparation confirms understanding of the acceptance contract, not completion of the project.

After project execution, use this checklist as a navigation aid to the actual assessment records:

- [ ] Guided and independent lab prerequisites completed with actual evidence and no unexplained mandatory conceptual error.
- [ ] Context, inventory, architecture, task trace, compatibility, verification, reflection and acceptance sections present and reviewable.
- [ ] Twelve inventory rows considered with proper scope, labels, sources and justified unknowns.
- [ ] Two conceptual diagrams and five relationship explanations supported by the packet.
- [ ] Fresh harmless note successfully saved, closed, reopened and verified; observations separated from inferences.
- [ ] Correct minimum/recommended comparison and safe next action; no unverified benchmark claim.
- [ ] Two stable-field comparisons or justified gaps plus supplied exercise; two independently repeated observations recorded.
- [ ] Three lessons, two limitations and one downstream connection recorded; independent 3–5 minute defense includes two trade-offs and a hypothesis/evidence need.
- [ ] All ten actual rubric scores assessed; every criterion at 2 before acceptance.
- [ ] Safety and evidence-integrity vetoes independently reviewed and passed.
- [ ] Final independent practical gate actually passed before recording project acceptance.
- [ ] Gaps, corrections and fresh retest evidence retained; final decision recorded without fabrication.

The engineering habits developed here recur in software acceptance tests, data pipeline validation, infrastructure inventories, SRE evidence collection, ML environment verification and AI solution delivery: define observable requirements, verify at the correct boundary, distinguish hypotheses from results, protect sensitive evidence and do not waive a mandatory condition simply to meet a deadline. This is an introductory application of those habits, not implementation of enterprise compliance or production readiness.

**Next learning action:** Read and complete [01-identify-components-and-map-your-computer.md](01-identify-components-and-map-your-computer.md) after satisfying project entry conditions. Use this rubric during implementation and review. Complete the [module review and mastery check](../module-review-and-mastery-check.md) when instructed, then return to the acceptance record to record the actual practical-gate result. Do not mark any assessment complete until you have demonstrated it.
