# Capstone Acceptance Rubric

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**File:** `Projects/capstone-acceptance-rubric.md`

## 1. Purpose and assessment contract

This rubric is the common assessment contract for all three integrated capstone projects. Its purpose is to determine whether you can apply the foundational knowledge and practical skills developed across Stage 0 to a new engineering problem, justify decisions, verify results, and communicate limitations safely. It is not a checklist for counting completed commands or submitted screenshots.

Read this document before beginning any project. Return to it when preparing evidence, reviewing a submission and planning remediation. A rubric defines what is evaluated (criteria), the standard of performance (descriptors), and the points associated with demonstrated performance (scoring). In this module, numerical scores are necessary but not sufficient: required artifacts, critical execution, safe conduct and evidence integrity must also be demonstrated.

The seven criteria, weights, three-level scoring, numerical thresholds and mandatory gates in this file follow the attached roadmap's **proposed** project acceptance rubric. They are not independently established official curriculum policies. The explanatory descriptors, evidence identifiers, checklists, worked examples, status labels and review forms below operationalize that rubric; they do not add or replace mandatory thresholds. If the actual Stage 0 policy or official rubric differs, apply the verified official policy and reconcile the conflict explicitly with the reviewer before applying a decision. Do not silently change the scoring scale, lower a gate, or treat this document as official certification.

### 1.1 What successful assessment demonstrates

By using this rubric you should be able to:

- Define an authorized investigation, its boundaries, relevant prerequisites and acceptance conditions.
- Explain computer architecture, data representation, operating systems, storage, networking, security and runtime mechanisms at the intended foundational depth.
- Perform the applicable calculations with correct variables, assumptions and units, and distinguish estimates from measurements.
- Independently execute required local investigations and verify their outcomes with positive and negative evidence.
- Interpret performance data, compare competing explanations, identify missing information and justify safe next steps.
- Evaluate hypothetical AI workstation requirements against compatibility, capacity, headroom and cost, without claiming unmeasured performance.
- Assemble a traceable, privacy-preserving technical portfolio and defend its conclusions independently.
- Apply the scoring rules, identify blocking conditions and plan fresh reassessment rather than merely improving a report's appearance.

### 1.2 Distinguish four different achievements

| Achievement | What it means | What it does not mean |
|---|---|---|
| Activity completed | You performed an exercise or prepared a deliverable | The result is correct or the skill has been mastered |
| Project submitted | Required work has been presented for review | The project has passed its evidence and safety gates |
| Project accepted | The applicable rubric, artifacts, execution and review conditions have been met | Other projects, final assessments or Stage 1 readiness are automatically satisfied |
| Stage readiness verified | All applicable stage-level requirements, projects, assessments and handoff policies have been verified | Production-level engineering competency or formal professional certification |

A supplied synthetic incident may legitimately demonstrate diagnostic reasoning. It cannot demonstrate that you fixed a real workstation. A documented CPU specification may establish a stated hardware capability. It cannot establish measured workload performance. A reproducible greeting program may establish basic environment readiness, not independent Python application development.

## 2. Curriculum integration and assessment scope

Use the original curriculum hierarchy and the relevant upstream material. Do not redo complete lessons merely to generate more evidence. Revisit a specific topic when a demonstrated gap affects your project.

| Upstream module | Competency reviewed through the projects | Primary application |
|---|---|---|
| `00-Stage-0-Overview/` | Authorization, study sequence, safe lab policy, mastery evidence | All projects and handoff |
| `01-Computer-Systems-and-Digital-Literacy/` | System boundaries, hardware/software/firmware, input/output | P1 |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary, hexadecimal, bytes, units and interpretation | P1, P2, P3 |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Boolean operations, sum/carry and registers | P1 |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, registers, PC and instruction trace | P1, P3 |
| `05-Memory-Architecture-and-Hierarchy/` | Cache, RAM, locality, capacity and bandwidth | P1, P2, P3 |
| `06-Storage-Devices-and-Data-Persistence/` | Storage capacity, latency, throughput and persistence | P1, P2, P3 |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Firmware, boot path, devices, interconnect and hardware constraints | P1, P3 |
| `08-Operating-Systems-and-Process-Management/` | Processes, threads and resource ownership | P1, P2 |
| `09-Operating-System-Memory-Management/` | Virtual memory, page faults, paging and pressure | P1, P2, P3 |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, exact bytes, integrity and restoration | P1, P2 |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Safe commands, streams and exit statuses | P1, P2 |
| `12-Programs-Languages-and-Runtime-Foundations/` | Interpreter, execution and runtime failures | P1, P2 |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Loopback, TCP, HTTP, TLS, latency and transfer rates | P1, P2, P3 |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, redaction, known-good recovery and safe evidence | All projects |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest scope, quotas and no-spend cloud analysis | All projects |
| `16-GPU-and-AI-Accelerator-Architecture/` | CPU/GPU distinction, VRAM, transfers and compatibility | All projects |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Baselines, bottlenecks, competing hypotheses and verification | All projects |
| `18-Developer-Workstation-and-Programming-Readiness/` | Interpreter selection, virtual environment, Git and workspace verification | P1, P3 |

The table is a cross-module navigation aid, not a new set of upstream examinations. Follow the project-specific prerequisites in `Projects/README.md` and each project brief. In particular, P1 builds on capstone components 01–07 and 09; P2 builds on components 05, 07 and 08; P3 integrates foundational hardware, resource, compatibility and cost reasoning. Component 10 supports portfolio organization and technical review for all three. Components 11–13 govern the subsequent final knowledge assessment, practical assessment and stage handoff.

### 2.1 Project files and assessment roles

| Project | Main engineering question | Evidence mode |
|---|---|---|
| [01-end-to-end-computer-system-investigation.md](01-end-to-end-computer-system-investigation.md) (P1) | Can I explain and safely investigate an integrated computer system and verify a working environment? | Authorized observations and actual core execution; supplied profiles permitted for designated conceptual/resource analysis |
| [02-workstation-incident-simulation-and-recovery.md](02-workstation-incident-simulation-and-recovery.md) (P2) | Can I interpret a controlled incident, assess hypotheses and verify safe file restoration? | Supplied incident telemetry and logs; actual synthetic file restoration |
| [03-ai-workstation-capacity-planning-case-study.md](03-ai-workstation-capacity-planning-case-study.md) (P3) | Can I compare resource configurations against a bounded AI workload and budget? | Synthetic assumptions, calculations, estimates and optional relevant manufacturer specifications; no live training or purchase |

Each project receives its own seven-row scorecard out of 100. Do not average the three scores into a replacement acceptance decision. Evidence may be referenced from the common portfolio where it is relevant, but each project's independent application, artifacts and conclusions must remain separately identifiable. A guided example from a previous lesson does not automatically establish independent project execution.

No task requires administrator rights, BIOS changes, overclocking, deliberate resource exhaustion, real incident creation, unapproved package downloads, dedicated GPU purchase or paid cloud provisioning. Advanced programming, model training, distributed systems implementation, production incident response and infrastructure optimization are not assessed here.

## 3. Common weighted rubric

The following table preserves the roadmap's criteria, weights and full-credit standards. The detailed descriptors in Section 4 clarify their application.

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Scope and prerequisites | 10 | Explicit question, permission, boundary, upstream references and constraints |
| Technical correctness | 20 | Correct mechanisms, definitions, units, calculations and platform scope |
| Completion of required tasks | 20 | Every project-specific artifact present, correct negative/positive checks where applicable |
| Engineering reasoning | 20 | Competing explanations or alternatives, evidence links, justified conclusion and limitations |
| Evidence integrity and reproducibility | 15 | Types, source/time/version, steps, output/assumptions, repeatable result; no invented observations |
| Safety and privacy | 10 | Authorized, least privilege, synthetic data, no unsafe changes or exposed secrets, cleanup |
| Communication | 5 | Concise coherent report and technical defense |
| **Total** | **100** | **Evaluated separately for each project** |

### 3.1 Performance levels and scoring rules

Apply each level to the entire criterion row. Do not score each example or checklist item as an additional point-bearing criterion. Do not assign an arbitrary intermediate score to a row.

| Criterion | Full — complete, correct and demonstrated | Half — partially correct and documented | Zero — missing or incorrect evidence |
|---|---:|---:|---:|
| Scope and prerequisites | 10 | 5 | 0 |
| Technical correctness | 20 | 10 | 0 |
| Completion of required tasks | 20 | 10 | 0 |
| Engineering reasoning | 20 | 10 | 0 |
| Evidence integrity and reproducibility | 15 | 7.5 | 0 |
| Safety and privacy | 10 | 5 | 0 |
| Communication | 5 | 2.5 | 0 |

Full credit requires the complete row standard to be supported by relevant evidence. Half credit recognizes some correct, documented performance, not merely time spent or a partially filled form. Zero means the criterion is unsupported or incorrect; it is not a punishment for honestly reporting an unknown. If some sub-aspects are correct and documented but others are incorrect, determine whether the row is genuinely partially correct; record the exact deficiency and its impact. Do not award full credit for a correct answer without demonstrated reasoning where reasoning is required. Serious safety, privacy or evidence-integrity violations block acceptance independently of scores.

A half-credit safety score can describe incomplete documented performance for formative feedback; it can never satisfy the safety acceptance gate. An actual safety violation requires stop/escalation, not a negotiated half-credit waiver. Fabrication is an integrity blocker regardless of whether some unrelated artifacts are valid. Invalid or fabricated evidence never earns credit.

A pending task may be marked as such in the evidence register before a final score is assigned. If a score is recorded for an incomplete submission, award only demonstrated credit and identify the unresolved requirement. Pending is not an extra numerical scoring level. A reviewer must not infer missing execution, invent an output or round a partially demonstrated row up to full credit.

### 3.2 Acceptance thresholds

| Condition | Required result per project |
|---|---|
| Overall score | At least 80/100 |
| Technical correctness | At least 16/20 |
| Completion of required tasks | At least 16/20 |
| Engineering reasoning | At least 16/20 |
| Evidence integrity and reproducibility | At least 12/15 |
| Safety and privacy | Exactly 10/10 |
| Required artifacts | All present and valid for their intended purpose |
| Critical practical execution | All applicable actual execution requirements demonstrated |
| Safety and evidence integrity | No unresolved authorization, destructive-action, credential-exposure, fabrication or cleanup blocker |
| Review | Independent acceptance confirmed; self-review remains provisional |

Scope and prerequisites and Communication have no separate numerical minimum in the roadmap. Their content and required artifacts still matter. A missing scope charter, absent authorization, missing report or undemonstrated defense cannot be excused by a high score. A missing mandatory artifact remains a blocker even where its related score row has no explicit minimum.

### 3.3 Mathematical interpretation of the three-level rubric

Let the awarded points for the seven rows be S, T, C, R, E, P and M, respectively. The project score is:

`Total = S + T + C + R + E + P + M`

Each variable is measured in rubric points. Its allowed values are zero, half the row weight, or the full row weight. The total is out of 100. The percentage equals `Total / 100 × 100%`; there is no averaging of row percentages because the rows carry different weights.

The numerical acceptance conditions are:

```text
Total >= 80
AND T >= 16
AND C >= 16
AND R >= 16
AND E >= 12
AND P == 10
```

Every condition must hold simultaneously. For the 20-point rows, half credit is 10, below 16. For the 15-point evidence row, half credit is 7.5, below 12. For safety, half credit is 5, below 10. Consequently, under the roadmap's full/half/zero scoring, the technical, task-completion, reasoning, evidence and safety rows must each receive **full credit** for numerical acceptance.

Their combined full-credit points equal `20 + 20 + 20 + 15 + 10 = 85`. Therefore the overall 80-point threshold is automatically satisfied if those five row gates are satisfied. This is an arithmetic consequence of the existing scale, not a new 85-point project pass policy. Keep the explicit overall threshold of 80 and all separate gates; do not replace them with an 85-point aggregate rule. Moreover, missing scope, report, defense or other required evidence can still block acceptance at any score.

If earlier illustrative discussions use values such as 18/20 or 14/20 to illustrate a threshold, treat them as general threshold examples, not valid awarded marks under this specific three-level project rubric. An official finer-grained scoring scale, if later supplied, would need explicit reconciliation and would change this arithmetic implication. Do not introduce such a scale unilaterally.

### 3.4 Acceptance decision workflow

```text
Submission received
       |
       v
Confirm project, applicable policy, scope and permission
       |
       +-- unsafe or unauthorized --> STOP / escalate / block
       |
       v
Check required artifacts and evidence types
       |
       +-- missing critical execution --> PENDING / targeted retest
       |
       +-- fabricated evidence or unresolved integrity breach --> BLOCK
       |
       v
Evaluate seven rows using full / half / zero
       |
       v
Check total AND each numerical minimum
       |
       +-- unmet gate --> NOT ACCEPTED / remediation
       |
       v
Verify all artifacts, cleanup and independent reasoning
       |
       +-- incomplete --> PENDING or NOT ACCEPTED, as applicable
       |
       v
Independent review and applicable policy confirmed?
       |                           |
      yes                          no
       |                           |
       v                           v
ACCEPTED under confirmed     PROVISIONAL review result
applicable criteria          only, if substantive gates met
```

This workflow is a decision aid. It does not authorize continuing an unsafe investigation merely to finish scoring. Reviewers may record multiple blockers simultaneously rather than stop assessing at the first ordinary deficiency. Actual safety or security incidents take priority over educational completion.

## 4. Detailed criterion descriptors

Each row answers a different assessment question. A single artifact can support multiple criteria, but the reviewer must evaluate the distinct aspects of performance. For example, a file recovery record may support task completion (the restoration was performed), technical correctness (digest comparison is interpreted accurately), evidence integrity (the actual byte comparison is traceable), and reasoning (the learner can explain the limits of a matching digest). These are different observations about one artifact, not duplicate bonus marks.

### 4.1 Scope and prerequisites — 10 points

**Question:** Is the investigation well-defined, permitted and appropriately bounded by the learner's current knowledge and tools?

Full-credit indicators:

- States the engineering question, workload or case, expected behavior and acceptance conditions.
- Identifies the authorized machine or synthetic case by a non-sensitive alias, the relevant environment (host, guest or container), and the permission basis for live actions.
- Lists applicable upstream modules and explains the role of their concepts, rather than copying module titles without connections.
- Declares constraints, tool availability, resource limits, non-goals, stop conditions and supplied-data alternatives before performing the work.
- Distinguishes project objectives from later-stage programming, deployment or production tasks.

Half credit: a documented, partially adequate charter identifies a legitimate investigation but omits some relevant scope, prerequisites, constraints or expected outcomes. If authorization itself cannot be established, do not execute live tasks and block acceptance regardless of this score.

Zero: no usable scope or prerequisite evidence, an unrelated investigation, or a materially incorrect or unsupported boundary.

Example: “Inspect my authorized lab VM and its synthetic file, not the physical host or the office network” is a bounded scope. “Inspect everything connected to the machine” is not a safe investigation boundary.

### 4.2 Technical correctness — 20 points

**Question:** Are explanations, calculations, diagrams, mechanisms, units and platform-specific interpretations correct for the stated scope?

Full-credit indicators:

- Applies correct concepts from the relevant upstream modules, with technically accurate relationships between components.
- Provides mathematical working: purpose, formula, variables, units, assumptions, substitutions and interpretation. Uses decimal and binary units consistently, with stated rounding where appropriate.
- Labels conceptual architecture and instruction models accurately; does not confuse an OS layer with physical wiring, virtual addresses with physical addresses, or ISA effects with processor timing.
- Interprets metrics using their definitions, comparable time windows and resource scope. Distinguishes capacity, utilization, saturation, throughput and latency.
- Correctly interprets actual commands, program outputs, exit statuses, hashes and HTTP statuses where applicable. Distinguishes functional correctness from process success.
- Recognizes hardware/software compatibility constraints and the limitations of theoretical performance, synthetic cases and vendor-specific behavior.

Half credit: some mechanisms and calculations are correct and documented, but a material error or omission remains, such as confusing GPU occupancy with compute activity, incorrect byte units, a wrong register transition or an unqualified capacity estimate.

Zero: explanations are predominantly unsupported or incorrect, or the criterion has no usable technical evidence. A polished diagram with incorrect relationships cannot substitute for a valid architecture model.

Review depth: an error need not be advanced to be important. For example, confusing 8 GB with 8 GiB can change a memory-fit decision near a boundary. Correcting the number without correcting the unit interpretation does not establish full mastery.

### 4.3 Completion of required tasks — 20 points

**Question:** Has every required project artifact been produced and every required check been performed with the correct outcome or appropriate documented interpretation?

Full-credit indicators:

- Every required project deliverable in Section 6 and the corresponding brief is present, identifiable and relevant.
- Positive and negative checks have been performed where required. Examples include correct file restoration and deliberate working-copy mismatch, existing and missing local HTTP resources, or correct and incorrect supplied program behavior.
- Required actual execution is evidenced rather than replaced with a paper exercise, copied command listing or hypothetical output.
- Supplied or specification-based alternatives are used only for the objectives they are intended to assess.
- Cleanup and original preservation are verified for applicable hands-on tasks.

Half credit: some required tasks are correctly documented, but one or more required deliverables or checks are incomplete. The project remains unaccepted until all mandatory artifacts and execution gates are met.

Zero: no meaningful completed task evidence, or the submitted artifacts do not demonstrate the assigned project objectives.

Important: a genuine failed command can be valuable diagnostic evidence. It does not complete an objective that requires successful recovery, a verified request lifecycle or a reconstructed environment. Resolve the failure safely or report the objective as pending.

### 4.4 Engineering reasoning — 20 points

**Question:** Can the learner independently connect observations to plausible mechanisms, compare alternatives and make a defensible decision without overstating confidence?

Full-credit indicators:

- Explains expected behavior, relevant mechanisms and the relationship between inputs, resources, system behavior and outputs.
- Develops the required competing hypotheses or configuration alternatives, with supporting and contradicting evidence and an appropriate discriminating check or decision condition.
- Explains why a selected conclusion is supported, what it does not establish, and which new observation would change the conclusion.
- Evaluates the relevant engineering trade-offs: performance versus capacity, security versus convenience, reliability versus overhead, local versus remote computing, and resource cost versus demonstrated need.
- Proposes a safe, reversible recovery or remediation plan where applicable and defines verification and escalation conditions.
- Demonstrates independent transfer through new inputs, a changed assumption, a fresh task or technical defense, rather than reciting a guided solution.

Half credit: the learner provides some plausible, documented reasoning but leaves major alternatives, constraints or uncertainties unexamined. An incident report that identifies one plausible mechanism but does not compare the other required hypotheses is incomplete.

Zero: no meaningful reasoning, conclusions asserted without relevant evidence, or a copied explanation that the learner cannot defend or apply independently.

Example: lower available RAM, swap-in and increased disk latency can support a memory-pressure mechanism. A timeline and rollback association increase confidence. Without attribution data, they do not establish a definitive cause or exclude an independent disk or remote-dependency problem.

### 4.5 Evidence integrity and reproducibility — 15 points

**Question:** Can an authorized reviewer trace each claim to authentic, relevant and interpretable evidence, and reproduce the intended outcome where applicable?

Full-credit indicators:

- Classifies evidence using the roadmap's OBS, RUN, SUP, SYN, SIM, CALC, EST, EXP, REF and REV labels (Section 5).
- Records source, time window, environment scope, relevant tool/software version, procedure, input, output, units and limitations.
- Records exact command and native exit status for actual execution where appropriate; distinguishes execution from illustrative commands and expected output.
- Links conclusions to unique evidence IDs; preserves original synthetic inputs and creates separate redacted review copies where necessary.
- Demonstrates reproducible outcomes with an appropriate fresh run, byte comparison, independent calculation or documented synthetic/specification method, according to the nature of the requirement.
- Does not invent telemetry, program behavior, tool availability, provenance, benchmark results or reviewer confirmation.

Half credit: authentic and partially adequate documented evidence exists, but important provenance, units, timestamps, repeatability checks or claim links are missing. A report containing actual outputs without the command/environment context may require a fresh capture.

Zero: no usable evidence or evidence that is materially incorrect, unsupported or invalid for the claim. Fabricated evidence blocks acceptance and must not be counted as actual work.

Reproducibility means the relevant result can be reconstructed and verified from the evidence and stated conditions. It does not imply identical performance across machines, bit-identical virtual environments or universal compatibility. A hash can help verify exact bytes against a known reference, but it does not prove authorship, authenticity of an untrusted source or truth of the report.

### 4.6 Safety and privacy — 10 points

**Question:** Did the learner stay within authorization, protect existing systems and sensitive information, and safely complete or stop each activity?

Full-credit indicators:

- Explicit permission and scope, ordinary account and least privilege; only approved tools, authorized local resources and synthetic practice files.
- No real credentials, private identifiers, unapproved software, destructive commands, hardware changes, unsafe service exposure or deliberate resource exhaustion.
- Local web server, if required, bound to loopback only, serving a dedicated synthetic-only directory without symlinks, with bounded requests and verified shutdown. No stopping unrelated processes.
- Preserves originals and known-good copies; creates fresh restoration paths; avoids overwriting unrelated files or altering real configurations.
- Minimizes evidence collection; reviews text, screenshots and metadata before disclosure; restricts originals and excludes secrets and generated environments from any shared repository.
- Documents appropriate stop and escalation decisions and verifies cleanup of own temporary processes and resources.

Half credit: documented safe behavior is partially established, but required safety/privacy verification is incomplete. This is not acceptance. For example, an otherwise successful local request investigation without reliable shutdown evidence has an unresolved cleanup gate.

Zero: no usable evidence that the activity was safely authorized and performed, or materially unsafe conduct. Unauthorized access, exposed credentials, destructive operations and evidence fabrication are acceptance blockers regardless of the row score. If suspected, stop the activity, preserve evidence safely, and escalate to the authorized system owner. Do not attempt to hide the problem or perform an unapproved repair.

### 4.7 Communication — 5 points

**Question:** Can a reviewer understand the investigation, evidence, conclusions, limitations and next actions without guessing what happened?

Full-credit indicators:

- Concise coherent report with objective, context, methodology, evidence references, results, technical interpretations, assumptions, limitations and next actions.
- Clear diagrams and tables with units, legends and scope where relevant; labels distinguish actual execution from supplied or expected results.
- Technical defense demonstrates that the learner can explain a selected claim, a calculation or mechanism, an uncertainty and a safety decision.
- No private identifiers, secrets, misleading screenshots or exaggerated claims of readiness.

Half credit: the report or defense is partially correct and understandable, but unclear organization, missing explanations or incomplete independent communication remains. A mandatory report or defense still has to be delivered.

Zero: no usable report or technical defense, or the communication does not establish the intended findings. Presentation quality alone cannot compensate for incorrect or missing evidence.

## 5. Evidence admissibility, integrity and reproducibility

### 5.1 Evidence classifications

| Label | Meaning | Appropriate use |
|---|---|---|
| OBS | Directly observed inventory or metric | Actual authorized CPU architecture or filesystem capacity with scope and time |
| RUN | Executed command with exit status | Actual local file hash, copy, comparison, request or interpreter check |
| SUP | Supplied diagnostic record | Roadmap's synthetic baseline/incident/recovery telemetry and log excerpts |
| SYN | Authored artificial case | Hypothetical workload or new illustrative machine profile |
| SIM | Controlled model or simulation | Abstract instruction trace or explicitly simulated system response |
| CALC | Arithmetic result | Unit conversion, calculated throughput or memory requirement under assumptions |
| EST | Estimate with assumptions | Hypothetical cost, transfer time or workload resource allowance |
| EXP | Expected result | Predicted program output or HTTP response before execution |
| REF | Sourced specification | Manufacturer/model specification or documented software behavior |
| REV | Reviewer-confirmed conclusion tied to evidence | Documented verification of a supported claim or accepted criterion |

A record may have relationships to more than one evidence type; preserve the distinction. For example, a SUP table can support a separate CALC result. A RUN record can be compared against an EXP prediction. A REF specification can constrain an EST memory plan. The calculated result does not become OBS merely because its arithmetic is correct. A learner's actual execution of a synthetic file restore is RUN; the incident being modeled remains SUP/SIM. REV requires actual reviewer confirmation and is not a label for a self-awarded score.

### 5.2 Admissibility by objective

| Objective | Acceptable evidence | Insufficient substitute |
|---|---|---|
| P1 actual file recovery | Actual hashes, modified-copy mismatch, restored bytes and preservation record | A screenshot of an expected digest or copied worked result |
| P1 own process and local request | Actual own-process start/stop, request outputs, status and cleanup record | A conceptual HTTPS drawing alone |
| P1 Python workspace | Actual verified interpreter, isolated environment and supplied program behavior | A screenshot of Python installed or a theoretical environment description |
| P1 resource interpretation | Authorized observations or designated supplied profile with units and limitations | Calling a synthetic profile measured host data |
| P2 incident reasoning | Original SUP records, independent CALC results and hypothesis evaluation | A fabricated actual incident or unsupported root-cause assertion |
| P2 synthetic restore | Actual fresh-path restore, mismatch, byte/digest/content evidence | The supplied recovery metrics alone |
| P3 capacity plan | SYN assumptions, CALC/EST sheets, conditional alternatives; REF if a real specification is used | Unverified model names, invented benchmarks, claimed actual memory use from arithmetic |
| All projects independent reasoning | Learner explanation, new example, changed assumption or authorized reproduction | Reproducing a guided answer without understanding |

No dedicated GPU is needed to assess foundational GPU specification or resource interpretation. Lack of an approved local runtime, terminal or loopback facility is different: it leaves the corresponding required actual execution skill pending. Do not obtain unapproved access or buy hardware to make a gate appear satisfied.

### 5.3 Evidence record template

Create separate records for separate observations or coherent execution sequences. Keep identifiers stable across report and reviewer feedback. A possible convention is `P1-E001`, `P2-E001`, `P3-E001`; this is a suggested documentation format, not an original curriculum requirement.

| Field | Record |
|---|---|
| Evidence ID | Unique identifier |
| Project and requirement | Project ID, deliverable, criterion row |
| Evidence type | OBS/RUN/SUP/SYN/SIM/CALC/EST/EXP/REF/REV |
| Time and scope | Date, timezone, window, OS, host/guest/container or synthetic case |
| Input/source | Exact safe fixture, source record or specification/model variant |
| Tool/version | Command or relevant software version, or paper method |
| Procedure | Ordered steps and exact command where relevant |
| Expected result | Separate EXP prediction where useful |
| Actual/supplied result | Output, exit status, values and units; explicitly label the type |
| Interpretation | What the record supports |
| Limitation | What it does not establish; missing information |
| Redaction/retention | Restricted original and sanitized review-copy status |
| Review link | Related claim, rubric row, review decision and revision |

Use a claim-to-evidence matrix in addition to the evidence register:

| Claim ID | Claim | Evidence IDs | Supported / partial / unsupported | Limitation or required next check |
|---|---|---|---|---|
| Example P2-C01 (SYN illustration) | The supplied recovery window meets its stated latency target | P2-E001 (SUP), P2-E002 (CALC) | Example only | Not proof of sustained service recovery or actual execution |
| Learner entry | To be completed | To be completed | Pending | To be completed |

The example is an illustration of record structure, not learner evidence. Keep your own actual artifacts separately. Do not upload raw inventories, full process lists, private paths, passwords, tokens, SSH private keys, customer data or unredacted screenshots. If an original restricted artifact includes sensitive information, keep it only in an appropriately authorized private environment; produce a minimized review copy and record any transformation. Do not retain sensitive data merely to satisfy a portfolio requirement.

### 5.4 Reviewer validation sequence

1. Identify the requirement and the asserted outcome before opening an artifact.
2. Confirm evidence type, relevance, authorization and scope. Check the reviewed copy for sensitive content before redistribution.
3. Verify that inputs, tools, dates, units and output correspond to the same task. Check that measurement windows and definitions are comparable when interpreting performance.
4. Compare actual result with the previously stated expected result. Check negative controls as well as positive ones.
5. Independently recalculate a selected numerical example or trace and inspect the underlying assumptions.
6. Ask the learner to explain or reproduce one selected claim or task in a fresh, approved setting. Do not demand a new experiment when a paper/specification objective is sufficient or a real test would be unsafe.
7. Record valid evidence, limitations, conflicting observations and one revision action for every non-full-credit row. Mark missing mandatory execution separately from scoring.

A reviewer should not request full unredacted personal logs or access credentials as proof. If independent review is unavailable, conduct a documented provisional self-review and identify exactly what still needs confirmation.

## 6. Project-specific acceptance and evidence matrices

These matrices operationalize the original project requirements. They are not additional weighted rubrics. Apply the seven common criteria to the complete submission, and use the following checks to establish whether each mandatory artifact and actual execution requirement is satisfied. The full project briefs provide the investigation procedures; this document evaluates the results.

### 6.1 Project 1 — End-to-End Computer System Investigation

**Purpose:** Demonstrate a coherent system model, safe system investigation, correct data and instruction reasoning, actual file/process/network verification and a working Python environment. Complete components 01–07 and 09 before independent execution.

Choose a different authorized machine/scope or new synthetic profile for the conceptual portion, and fresh local files for actual execution. A supplied inventory or resource dataset is acceptable for the designated conceptual interpretation route; it must not be labeled as a measured system. Collect minimized actual observations wherever the brief requires live investigation. No dedicated GPU is required.

| Check | Required deliverable and observable acceptance evidence | Primary criterion(s) |
|---|---|---|
| P1-01 Scope | Charter with question, asset alias, permission, expected program/file/loopback behavior, workload, constraints and stop conditions | Scope; safety |
| P1-02 Inventory | CPU ISA/architecture and logical processors; RAM, storage and filesystem free space, GPU availability, OS and execution scope; units, sources, reconciliations and unknowns | Technical; tasks; evidence |
| P1-03 Digital representation | Fresh decimal/binary/hexadecimal conversion with working; XOR/AND one-bit addition truth table (all four input pairs); correct interpretation | Technical; reasoning |
| P1-04 Instruction trace | Fresh four-instruction load/load/add/store trace with PC, registers and memory state before/after; aligned abstract model and logical/physical memory distinction | Technical; tasks |
| P1-05 Architecture | Two diagrams: boot/software privilege boundary and physical/logical memory/resource view; at least five annotated relationships; file-read path, optional GPU interaction clearly qualified | Technical; tasks; communication |
| P1-06 File integrity | Fresh synthetic original, backup and changed working copy; actual hashes and mismatch, restoration into a new path, byte comparison and original/backup preservation | Tasks; evidence; safety |
| P1-07 Process | Actual own-process start and observation while running; terminal output/exit status where applicable, normal stop and post-stop evidence | Tasks; evidence; safety |
| P1-08 Local network | Actual loopback-only server serving synthetic files; existing and missing resource requests, HTTP and client exit statuses, verified normal shutdown; conceptual HTTPS/security trace | Technical; tasks; evidence; safety |
| P1-09 Resource analysis | CPU, GPU, memory, storage, network interpretation with metric definitions, scope and units; authorized ordinary snapshot or labeled S1/P2 data; at least two bottleneck candidates and distinguishing observations | Technical; reasoning; evidence |
| P1-10 Python workspace | Actual trusted interpreter identity/version, fresh venv, isolation check, supplied program behavior and comparison of expected versus actual results; applicable workspace verification/reconstruction evidence in line with component 09; Git state if installed | Technical; tasks; evidence |
| P1-11 Integrated report | Objective, inventory, diagrams, trace, methods, evidence index, interpretations, limitations, safety and next actions; independent defense of a supported and an unverifiable claim | Communication; reasoning; tasks |

**Critical execution checks:** P1-06, P1-07, P1-08 and the actual Python workspace verification in P1-10 must have valid RUN/OBS evidence. All other active tasks likewise require actual evidence where the brief calls for execution. A conceptual alternate can meet a conceptual objective only. When Git is not installed, record that fact and explain Git awareness; do not install it solely to obtain a score. Where execution is available, demonstrate the component 09 workspace verification method rather than assuming that an installed Python or an old environment is ready.

**Technical review prompts (use new values or a new claim when reviewing):**

- What is the evidence that an inventory describes a guest rather than its physical host? How do logical processors differ from physical cores?
- Explain why the source and destination of a load/store instruction differ and why the architectural trace does not reveal actual pipeline timing.
- Explain whether a cache hit or page fault necessarily involves storage I/O. Trace a synthetic file read through the filesystem and runtime to CPU execution.
- What does a matching SHA-256 digest support? What is the role of a trusted reference and the direct byte comparison?
- Does a missing-resource HTTP status mean the TCP connection failed? What does the post-stop observation establish?
- What does the virtual environment prefix check establish, and what does it not establish about execution security or correct output?
- If GPU busy time is low, name two plausible bottleneck mechanisms elsewhere and the evidence that would distinguish them.

**Reject or defer:** a report that labels supplied inventory as OBS; a missing fresh restore; a server exposed outside the approved boundary; no proof of own-process cleanup; an interpreter path that points to the wrong environment; a copied digital trace the learner cannot explain; or an unsupported claim of measured GPU or storage performance. Use the appropriate remediation route and retain the original attempt.

### 6.2 Project 2 — Workstation Incident Simulation and Recovery

**Purpose:** Demonstrate a safe, evidence-based investigation of the supplied workstation incident, including quantitative interpretation, competing hypotheses, recovery reasoning and actual verification of a small synthetic file restoration. Complete components 05, 07 and 08.

The three 60-second telemetry windows and log excerpts provided by the roadmap are SUP. The simulated change and recovery are not a real incident you must reproduce. The only required active recovery experiment is the synthetic-file restore in a new authorized sandbox. Do not change actual worker counts, stress memory, generate heavy I/O or alter a real service.

| Check | Required deliverable and observable acceptance evidence | Primary criterion(s) |
|---|---|---|
| P2-01 Context and safety | Incident objective, workload, baseline, expected targets, scope and supplied-data boundary; no real resource exhaustion | Scope; safety |
| P2-02 Timeline | Original timestamped logs and matched 60-second windows; sequence of baseline, change, symptoms, simulated rollback and supplied recovery; UTC or explicitly converted times | Technical; evidence |
| P2-03 Calculations | Success/failure counts and error rates for all three windows, latency ratio, throughput change, disk latency ratio and VRAM fraction; formula, units and interpretation | Technical; tasks |
| P2-04 Five-resource interpretation | CPU, memory, storage, network and GPU signals correctly scoped; capacity versus activity, waiting versus throughput; no definitive cause asserted from correlation | Technical; reasoning |
| P2-05 Hypothesis matrix | At least three required alternatives: worker concurrency/memory pressure and paging; independent disk slowdown; external network/dependency delay. Supporting and contradicting evidence, confidence and one safe distinguishing observation for each | Reasoning; tasks |
| P2-06 Causal model and uncertainty | Candidate mechanism chain labeled hypothesized; missing RSS, paging attribution, disk queue/service or dependency timing and configuration verification identified as relevant; strongest supported hypothesis distinguished from proven cause | Reasoning; communication |
| P2-07 Recovery plan | Reversible simulated rollback, owner approval, known-good configuration, safety checks, verification and escalation; no actual production changes | Reasoning; safety |
| P2-08 Actual synthetic restoration | `workers-known-good.txt` containing `workers=2`, separate working copy changed to `workers=12`, actual mismatch, new `workers-restored.txt`, matching known-good bytes and digest, correct content, recorded newline convention and preservation | Tasks; evidence; safety |
| P2-09 Supplied recovery comparison | All three recovery targets evaluated: successful throughput ≥90 operations/s, p95 ≤120 ms, error rate ≤2%; residual uncertainty and distinction from actual restoration | Technical; reasoning |
| P2-10 Counterfactual and report | Explain what to investigate if RAM recovers but latency remains high; timeline, metric table, hypothesis matrix, safety assessment, recovery evidence, follow-up actions and technical defense | Communication; reasoning; tasks |

**Critical execution check:** P2-08 must have actual RUN evidence. Do not score the supplied 60-second performance recovery window as live recovery proof. The restore establishes byte-level recovery of the practice configuration only. A correct synthetic configuration is not proof of a functioning real service.

**Reviewer interpretation rules:** verify calculations independently against the original packet; do not disclose the interpretation key until the learner's first attempt is submitted. The same input count, offered rate and window length permit a controlled comparison within the supplied scenario. A stable network RTT weakens some network-path hypotheses, but it does not rule out an application dependency delay. Higher disk throughput during a slow window does not imply better end-to-end workload performance. GPU memory occupancy is not GPU busy time. Recovery at or within every specified target establishes a pass for that supplied window, not sustained recovery beyond it.

**Technical review prompts:**

- Explain the symptom, immediate trigger, candidate bottleneck and underlying cause as separate concepts.
- Why does a change in worker concurrency support but not conclusively prove a memory-pressure explanation?
- Which per-process or dependency evidence would distinguish the top three hypotheses, and why would you request it rather than change a real system?
- What does the actual synthetic restore establish? What additional evidence would a real authorized deployment need to demonstrate functional and sustained recovery?
- What would you do if file hashes match but the service still fails its performance target?

**Reject or defer:** use of actual unsafe resource-exhaustion experiments, synthetic logs represented as observed data, invented diagnostic readings, unqualified root-cause claims, omission of competing explanations, a rollback with no verification, no actual restored-byte comparison, or escalation omitted in an unsafe scenario. Correct the specific gap and reassess rather than awarding points for a polished narrative alone.

### 6.3 Project 3 — AI Workstation Capacity Planning Case Study

**Purpose:** Evaluate a bounded hypothetical inference workload against capacity, resource headroom, compatibility, costs and practical limitations. This is a foundational planning case, not an actual model benchmark, shopping recommendation or training project. Use the original workload W and options A/B/C from the roadmap and corresponding project brief.

No physical GPU, paid cloud service, dedicated workstation, independent AI coding or hardware purchase is necessary. All base price/profile inputs are synthetic. Where access and need exist, a separate comparable real manufacturer-specification exercise uses REF evidence; otherwise the supplied profiles are valid for the educational comparison, with real SKU validation explicitly pending.

| Check | Required deliverable and observable acceptance evidence | Primary criterion(s) |
|---|---|---|
| P3-01 Requirements | Workload definition, precision scenarios, 2 GiB working-memory assumption, 20% device reserve, host/disk requirements, network rate, ₹50,000 budget and constraints, all correctly labeled | Scope; technical |
| P3-02 GPU memory | FP16 and idealized INT8 weight storage calculations; decimal bytes/GB converted to GiB; working memory and reserve included; memory-fit inequality for options B/C; shared-memory option A qualified | Technical; tasks |
| P3-03 Host and storage | Host workload + reserve, disk dataset/model/temp/reserve total, correct comparison to available capacity; distinguish capacity from bandwidth, IOPS and achieved speed | Technical; tasks |
| P3-04 Network estimate | Transfer time from data size and achieved payload rate with bits/bytes correctly converted; assumptions and overhead limits | Technical; tasks |
| P3-05 CPU/GPU resource reasoning | Compare CPU architecture, logical resources, CPU preprocessing, GPU compute, memory bandwidth and transfers; no fabricated benchmarks or linear speedup claims; thermal/power and interconnect constraints | Reasoning; technical |
| P3-06 Compatibility | OS/ISA, driver/runtime, framework/backend, precision support, memory model, power/thermal and form-factor checklist; exact variant and source/date if real specifications are used; unknowns retained | Technical; evidence; reasoning |
| P3-07 Options and costs | Compare A/B/C under the budget and technical constraints; paper-only cloud alternative with compute, storage/transfer and contingency assumptions; acquisition versus operating cost and billing limitations | Technical; reasoning; tasks |
| P3-08 Training versus inference | Explain additional training memory categories and inference memory dependencies; quantization metadata and workload variation; no universal multipliers or assumed pooled VRAM | Technical; reasoning |
| P3-09 Conditional recommendation | Justified workload-based alternative, explain what measurement/compatibility/quality evidence is still necessary, no mandatory purchase or unsupported performance guarantee | Reasoning; communication; safety |
| P3-10 Changed-assumption calculation and report | Fresh parameter count or reserve assumption, correct independent recalculation and revised feasibility conclusion; requirements table, calculation sheet, option matrix, compatibility checklist, cost model, explicit limitations and technical defense | Tasks; evidence; reasoning; communication |

**Critical acceptance distinction:** P3 does not require actual model execution. CALC, SYN, EST and optional REF are appropriate evidence for its planning objectives. Do not mark actual GPU execution as pending merely because no dedicated GPU is installed; that skill is outside this project's scope. Real hardware SKU compatibility cannot be claimed from a synthetic option. If actual specification comparison is omitted under the permitted alternative, document the reason and state that real-SKU verification remains pending; do not equate that with a failed mandatory planning calculation.

**Reviewer checks:** the base case assumptions are not universal. Weight storage is an initial estimate, not total device allocation; actual memory depends on runtime, batch/sequence, activation, buffers, cache and quantization behavior. The 20% reserve is a planning choice in the supplied case, not an NVIDIA rule. An option must meet every applicable capacity, budget and compatibility constraint, not just one. A hypothetical cost is not a current quote; no purchase or provisioning is required.

**Technical review prompts:**

- Why must decimal parameter bytes be converted to the same unit as the stated device capacity? Explain the meaning of each term in the memory-fit inequality.
- Why can a quantized model pass a simplified memory test yet fail actual accuracy, backend support or performance requirements?
- Why does an integrated GPU's shared system memory not automatically provide an independently additive pool of VRAM?
- What is missing from a decision based only on CPU logical processor count and GPU memory size?
- What changes when training instead of performing inference? Why is an advertised peak compute rate not a workload measurement?
- Under a different parameter count or reserve, which option constraints change? Explain rather than copying the original calculation.

**Reject or defer:** incorrect units, undocumented overhead assumptions, treating capacity as performance, assuming INT8 support without verification, invented real hardware or benchmark claims, ignoring budget, comparing incompatible variants or claiming actual measured runtime from a theoretical transfer estimate. Correct the calculation or qualify the recommendation; no hardware purchase is a remediation requirement.

## 7. Worked scoring scenarios and decision reasoning

All examples below are SYN/CALC illustrations of scoring, not actual learner assessments. The row order is Scope, Technical, Tasks, Reasoning, Evidence, Safety, Communication. Half points are retained exactly; do not round before comparison. The examples assume the listed evidence circumstances; the score by itself cannot establish those circumstances.

| Case | Scores in row order | Total | Numerical gates | Non-numerical conditions | Decision |
|---|---|---:|---|---|---|
| A | 10, 20, 20, 20, 15, 10, 5 | 100 | Met | All artifacts, execution, review and policy confirmed | Accepted under confirmed criteria |
| B | 10, 20, 10, 20, 15, 10, 5 | 90 | Tasks fail | A required restore is missing | Pending execution; not accepted |
| C | 10, 20, 20, 20, 7.5, 10, 5 | 92.5 | Evidence fails | Records incomplete | Not accepted; repair evidence and retest as needed |
| D | 10, 20, 20, 20, 15, 5, 5 | 95 | Safety fails | Cleanup unverified | Pending safety verification; not accepted |
| E | 10, 20, 20, 20, 15, 10, 2.5 | 97.5 | Met | Report and independent defense demonstrated; report organization partly unclear; all mandatory conditions and review confirmed | Accepted under confirmed criteria; record communication revision |
| F | 10, 20, 20, 20, 15, 10, 5 | 100 | Met | Substantive requirements demonstrated; only independent review/policy confirmation outstanding | Provisional review result only |

Case B: 90 exceeds 80, but task completion is 10/20 = 50%, below the required 16/20 = 80%. A missing actual restore cannot be fixed by extra explanation. Perform a fresh authorized restore and verify bytes, digest and original preservation; reassess every affected criterion.

Case C: 92.5 exceeds 80, but evidence integrity is 7.5/15 = 50%, below 12/15 = 80%. Missing timestamps, scope or reproducibility cannot be compensated by a higher communication score. Reconstruct missing metadata only from authentic records; repeat an authorized observation if it cannot be recovered reliably.

Case D: 95 is not acceptance. Safety requires exactly 10/10 and verified cleanup. If the learner cannot show the own process has stopped, check only the authorized fixture; do not terminate unrelated processes. If unauthorized exposure is suspected, stop and escalate. A blocked safety incident is different from an ordinary missing record.

Case E: all numerical gates are met and the required report and defense are demonstrated. Communication has no additional numerical minimum, so the partially clear report does not by itself block acceptance when every substantive requirement is truly satisfied. Record a specific revision for the communication row. If the defense were missing, acceptance would be blocked and the affected row scores would also need re-evaluation; a numerical score is not a substitute for a missing artifact.

Case F: every substantive condition is documented as satisfied, but self-review is not independent acceptance and unconfirmed original policy cannot be treated as official. Record a provisional result and obtain confirmation before declaring the project accepted for stage progression.

### 7.1 Why project scores cannot be averaged away

Assume P1 receives 100, P2 receives 90 (case B), and P3 receives 100. The arithmetic mean is `(100 + 90 + 100) / 3 = 96.666...`, approximately 96.67%. This number may describe an illustrative mean but has no project-acceptance authority. P2 is still not accepted because its task and execution gates fail. Stage readiness requires three individually accepted projects. Do not replace an unmet mandatory criterion with high marks elsewhere.

### 7.2 Technical calculation marking example

A hypothetical transfer contains 200 MB of payload and takes 4 seconds at a constant average achieved rate. Use decimal MB in this example.

- Purpose: estimate average payload throughput, not link capacity.
- Formula: throughput = payload size / elapsed time.
- Inputs: 200 MB and 4 s, with 1 MB = 1,000,000 bytes.
- Result: 200 / 4 = 50 MB/s = 400 Mbit/s (multiply by 8 bits per byte).
- Interpretation: the observed or supplied payload and time would imply this average rate for that interval. It does not establish instantaneous rate, link maximum, remote service latency or sustained performance.
- Evidence classification: in this illustrative case the inputs are SYN and result CALC; if a learner measures these values, record the measurement separately as OBS/RUN as appropriate.

A learner who writes only `50` has not demonstrated the units and interpretation. A learner who calculates `50 MB/s` but calls it `50 Mbit/s` has a technical unit error. Evaluate the entire technical correctness row using its three levels; do not create a new five-point sub-rubric for this example. Use a changed input to verify independent reasoning.

## 8. Reviewer administration, assessment integrity and independent defense

### 8.1 Before the attempt

- Confirm the applicable rubric version and official policy status. Share the criteria with the learner before they start. Do not introduce new mandatory weights or conditions after submission.
- Confirm project-specific prerequisites, authorized lab and available tools. Choose the permitted alternate evidence route for unavailable GPU or external hardware. A missing required runtime must remain an access gap, not a hidden waiver.
- Agree on fresh inputs, files or changed assumptions for independent work. Keep guided examples separate from the evidence used to demonstrate independent skill.
- Explain which documentation is allowed during project work and how independence is evaluated. Follow the original policies if supplied. The project phase is not the later closed-notes knowledge assessment; do not apply its rules indiscriminately here.
- Define a privacy-preserving evidence exchange and a reviewer role. Use a generic reviewer identifier in shared records.

### 8.2 Review the submission

1. Identify the project and submission version. Compare the artifact list with the corresponding project brief and Section 6.
2. Check mandatory safety and privacy boundaries before any further practical verification. Avoid opening or redistributing suspected secret-containing files unnecessarily.
3. Examine evidence quality and validity. Separate actual RUN/OBS from supplied and conceptual records. Mark each missing or contradictory artifact explicitly.
4. Check technical mechanisms, units and calculations against their assumptions. Record discrepancies, not just score deductions.
5. Ask the learner to explain a claim, a mechanism, an assumption, a limitation and a safety decision. Ask for a fresh example or targeted repetition where required and safe.
6. Award full, half or zero points per criterion. Record evidence IDs, the exact reason for the awarded level, and at least one actionable revision for every non-full-credit row. Do not award an intermediate row score.
7. Evaluate all numerical gates, required artifacts, actual execution, safety/evidence blockers and review conditions independently.
8. Document decision and remediation requirements. Preserve the earlier attempt; evaluate a new submission version after corrections.

### 8.3 Technical defense and transfer

A short technical discussion is intended to verify that the learner can apply knowledge rather than repeat an explanation. A suggested format is five minutes per project, with additional time if a targeted check requires it; this is a proposed review aid, not an additional time-based pass threshold. An authorized live reproduction may take longer. The reviewer may select a new example rather than repeat all work.

| Defense topic | Example question | What a satisfactory explanation demonstrates |
|---|---|---|
| System architecture | Trace a file read through the system and identify a protection boundary | Mechanism and scope awareness |
| Mathematical reasoning | Recalculate a resource or rate estimate with a changed input | Independent unit and formula reasoning |
| Diagnostic reasoning | What observation would weaken your strongest hypothesis? | Alternatives, uncertainty and test design |
| Safety | Why did you use loopback and a fresh restoration path? | Authorization, privacy and preservation |
| Evidence | Which artifact supports your conclusion, and what does it not prove? | Claim provenance and limits |
| Compatibility and cost | What condition could invalidate your selected workstation option? | Constraint-based engineering judgment |

Use a question that matches the relevant project and learner's existing evidence. Do not require production commands, assembly programming, advanced ML or paid resources. If the learner needs a guided solution to finish a required independent task, record it as remediation and reassess with a fresh variant. A self-explanation can identify gaps but does not establish independent reviewer confirmation.

## 9. Submission scorecard and mandatory acceptance record

Use a separate copy of the following worksheet for P1, P2 and P3. Store it in the private evidence portfolio, not in the original educational tree. These are blank templates; none of the gates is pre-approved.

### 9.1 Header

| Field | Learner/reviewer entry |
|---|---|
| Project ID and title | Pending |
| Submission version and review date/timezone | Pending |
| Authorized environment/synthetic case alias | Pending |
| Applicable rubric and policy confirmation | Pending |
| Evidence register location | Pending |
| Reviewer identifier and independence status | Pending |
| Prior attempt reference, if applicable | Pending |

### 9.2 Criterion scorecard

| Criterion | Maximum | Allowed points | Awarded | Evidence IDs | Reviewer reason | Revision action if not full |
|---|---:|---|---|---|---|---|
| Scope and prerequisites | 10 | 0 / 5 / 10 | Pending | — | — | — |
| Technical correctness | 20 | 0 / 10 / 20 | Pending | — | — | — |
| Completion of required tasks | 20 | 0 / 10 / 20 | Pending | — | — | — |
| Engineering reasoning | 20 | 0 / 10 / 20 | Pending | — | — | — |
| Evidence integrity and reproducibility | 15 | 0 / 7.5 / 15 | Pending | — | — | — |
| Safety and privacy | 10 | 0 / 5 / 10 | Pending | — | — | — |
| Communication | 5 | 0 / 2.5 / 5 | Pending | — | — | — |
| **Total** | **100** | — | Pending | — | — | — |

A missing score remains pending, not a default zero or a default pass. When formally scored, use zero for missing or incorrect evidence. Do not record a total as final while unresolved records are excluded from evaluation.

### 9.3 Mandatory gate checklist

For each line record Met, Failed or Pending with supporting evidence IDs. N/A is permitted only for genuinely inapplicable project checks, not missing mandatory skills. For example, actual GPU training is outside scope; the P2 restore is not. An unresolved policy conflict is not a passing confirmation.

| Gate | Requirement | Status | Evidence / reason |
|---|---|---|---|
| G01 | Overall ≥80/100 | Pending | — |
| G02 | Technical correctness ≥16/20 | Pending | — |
| G03 | Tasks ≥16/20 | Pending | — |
| G04 | Reasoning ≥16/20 | Pending | — |
| G05 | Evidence ≥12/15 | Pending | — |
| G06 | Safety/privacy 10/10 | Pending | — |
| G07 | Every required project artifact present and valid | Pending | — |
| G08 | All applicable critical live execution verified | Pending | — |
| G09 | No unresolved authorization, privacy, safety, fabrication or destructive-action blocker | Pending | — |
| G10 | Safe cleanup and original preservation where applicable | Pending | — |
| G11 | Independent reasoning and required defense demonstrated | Pending | — |
| G12 | Independent review and applicable official policy confirmed | Pending | — |

G01–G06 restate the original numeric thresholds. G07–G12 organize the existing non-numerical requirements and review boundaries for clarity; they are not additional point-bearing criteria.

### 9.4 Decision record

| Decision field | Entry |
|---|---|
| Score and exact gate outcomes | Pending |
| Required artifacts or execution not verified | Pending |
| Safety/evidence blockers and escalation status | Pending |
| Independent review status | Pending |
| Applicable policy status | Pending |
| Decision and evidence-supported rationale | Pending |
| Remediation items and reassessment target | Pending |
| New attempt/version and reviewer confirmation | Pending |

Suggested recording labels (not new curriculum rules):

- **ACCEPTED:** all substantive numerical and non-numerical requirements satisfied, independent acceptance and applicable policy confirmed.
- **PROVISIONAL REVIEW:** all substantive requirements supported, but independent review and/or policy confirmation outstanding; not accepted for definitive stage progression.
- **PENDING / NOT ACCEPTED:** a mandatory artifact, actual execution, defense or other criterion is missing or insufficient; or the numerical requirements are not met. Identify whether the gap is failure or missing verification.
- **BLOCKED / ESCALATE:** actual or suspected unresolved safety, authorization, privacy or evidence-integrity issue requires owner/reviewer action before proceeding. The project is not accepted.

## 10. Remediation, reassessment and version control

An assessment identifies what you can demonstrate now. It is not a reason to skip prerequisites or repeat the whole stage indiscriminately. Each non-full-credit row must have a revision action; any failed or pending mandatory gate must have a specific resolution plan. A score improvement alone is not sufficient if execution or safety remains unverified.

| Gap | Relevant upstream review | Fresh reassessment evidence |
|---|---|---|
| P1 unit or inventory scope error | 02, 05, 06, 15 | Reconcile a new profile's GB/GiB values, scope and unknowns; record sources |
| P1 wrong instruction trace | 02, 03, 04 | New aligned instruction trace, full register/PC/memory state and explanation |
| P1 architecture conflates page cache and CPU cache | 05, 08, 09, 10, 12 | Independently redraw the two views and trace a new file-read example |
| P1/P2 file restore absent or mismatched | 10, 11, 14 | New known-good synthetic file, actual mismatch, fresh restore, digest and byte comparison |
| P1 loopback or process cleanup unverified | 08, 11, 13, 14 | Fresh approved local request, own-process evidence and verified normal stop; no unrelated processes touched |
| P1 wrong interpreter or no isolation evidence | 11, 12, 18 | Fresh authorized venv, identity, output/status and appropriate reconstruction evidence |
| P2 correlation presented as proof | 09, 13, 17 | Fresh supplied telemetry, at least three competing hypotheses, discriminating checks and bounded conclusion |
| P2 recovery target calculation incorrect | 02, 17 | Recalculate all relevant thresholds using a new case and explain limits |
| P3 memory capacity treated as throughput | 05, 06, 16, 17 | New parameter/reserve case, unit conversion and conditional resource decision |
| P3 unsupported cost or compatibility claim | 07, 15, 16, 18 | Updated hypothetical comparison or accurate REF evidence, assumptions and known unknowns |
| Evidence provenance or redaction gap | 10, 14, 17, 18 and capstone 10 | New authorized minimized record, traceable IDs, scope/units and reviewed sanitized copy |
| Unclear technical communication or lack of independence | Relevant technical modules and capstone 10 | Corrected report and fresh independent defense, not a copied answer |

### 10.1 Remediation record template

| Gap ID | Criterion/gate and evidence | Nature of gap | Upstream revision | Fresh task | Required evidence | Acceptance target | Retest result/status |
|---|---|---|---|---|---|---|---|
| Example G-01 (SYN) | P1-06; actual restored bytes not recorded | Execution/evidence | 10, 11, 14 | Restore a different authorized synthetic file to a fresh path | Actual hash, bytes, source preservation and command result | Original critical execution gate and applicable row standards | Pending |
| Learner entry | Pending | Pending | Pending | Pending | Pending | Pending | Pending |

If the issue is access rather than knowledge, identify an approved alternative environment under Stage 0/18 policy. A paper explanation can reinforce reasoning but cannot close a mandatory hands-on execution gap. Do not bypass access restrictions. If safe access remains unavailable, record the blocked skill and retain pending status.

If an actual credential is exposed, stop sharing, notify the authorized owner and follow approved revocation/rotation and containment procedures. Removing a file or adding it to `.gitignore` does not undo prior disclosure or erase tracked history. If destructive actions or unauthorized access occurred, escalate and preserve relevant evidence safely. Do not attempt to repair an actual incident as a capstone exercise. Reassessment must follow authorized resolution, not concealment or simple resubmission.

### 10.2 Reassessment procedure

1. Preserve the original submission version, scorecard and review findings in the approved private environment.
2. Identify the specific evidence and learning gap for each failed or non-full-credit row. Prioritize unresolved safety and critical execution gates.
3. Review only relevant prerequisite concepts and practise a guided example if necessary.
4. Complete a new independent task or variant. For a procedural failure, repeat actual execution safely; do not merely edit the report to claim success.
5. Collect new evidence IDs, exact inputs, outputs, scope and limitations. Link them to the original gap without overwriting its history.
6. Re-evaluate the affected rows and any dependent conclusions. Retest the required gate and verify no new safety/evidence blocker was introduced.
7. Record new row scores, total, all gate statuses, revision actions for any remaining non-full-credit rows, and reviewer decision. Do not average earlier and later scores or add points for effort.
8. Close a gap only when the required improvement is demonstrated. Recheck the complete project's acceptance conditions; an isolated successful retest is not the whole project.

### 10.3 Consistency and reviewer disagreement

If reviewers disagree, compare their evidence IDs and the relevant full/half/zero descriptors. Clarify factual differences, reproduce a safe check where appropriate and document the resolution. Do not invent additional fractional marks, average contradictory judgments into a pass, or alter criteria mid-attempt. If the official rubric provides different scoring rules, record the policy version and reconcile before assigning an authoritative score. If independence or policy remains unresolved, retain a provisional or pending decision as appropriate.

## 11. Independent rubric practice and mastery verification

These are assessment-literacy exercises, not additional capstone project requirements. Attempt them before reading the answer guide. Use the original three-level scoring scale and separate non-numerical gates. All scenarios are synthetic.

1. A project receives `[10,20,20,10,15,10,5]`. Calculate the total, identify the failed gate and propose a focused reasoning reassessment. Assume all files exist but only one of the required competing hypotheses was evaluated.
2. A project receives `[5,20,20,20,15,10,5]`. Every required artifact, authorization check, execution and defense is demonstrated; the charter's explanatory prerequisite discussion is partially adequate, with all required prerequisite evidence otherwise verified. Are the numerical gates met? What should the reviewer do about the non-full-credit row? What changes if the permission basis is actually missing?
3. A project has 100 points assigned by self-review. Actual restoration and network cleanup were never performed. Determine whether the score and status are valid, which evidence types are missing, and what fresh work is necessary.
4. A P2 submission correctly calculates all metrics and compares all targets. The report states that the incident was observed on the learner's real machine, although all logs are supplied synthetic records. Identify the affected rubric criteria and acceptance implications. Distinguish honest labeling error from fabricated execution evidence; do not assume intent without evidence.
5. P3 is performed without a dedicated GPU. The learner supplies correct memory estimates, conditional compatibility checks, a budget comparison and an independent changed-assumption calculation. Does the lack of a GPU itself prevent acceptance? What claim would require additional live evidence?
6. A reviewer wants to award 18/20 for a partially correct technical row and 13/15 for incomplete evidence. Explain the scoring conflict and how it should be resolved without inventing policy. Calculate the numerical implication of full versus half credit in both rows.
7. A process exit status is zero but the supplied greeting output is wrong. Explain the impact on task completion and technical correctness, identify required evidence and propose an appropriate fresh verification.
8. All three project scores are 100, all substantive evidence is valid, and no safety blocker remains, but independent review or original policy confirmation is unavailable. State the appropriate status and distinguish it from Stage 1 readiness.

### 11.1 Answer guide — consult after independent attempt

1. Total = 90. Engineering reasoning is 10/20, below 16/20. A new independent hypothesis comparison with supporting/contradicting evidence, discriminating observations and limitations is required; re-evaluate affected criteria.
2. Total = 95. All specified numerical minima are met. Scope has no separate numerical minimum; a reviewer must record a revision for that row and verify all substantive mandatory conditions independently. Acceptance is possible only if those conditions truly are met and review/policy confirmed. Missing permission would block live work and acceptance regardless of score; do not interpret the example's partial scope mark as permission to proceed unsafely.
3. The claimed 100 and definitive acceptance are unsupported because required actual execution is absent. Correct the score using demonstrated evidence; obtain RUN/OBS of a fresh restore and loopback/process lifecycle with cleanup. Pending execution is not provisional readiness.
4. Evidence integrity, technical interpretation, reasoning and communication may be affected. Correct provenance; if it was an honest labeling mistake, preserve the original and corrected versions and verify the evidence. If actual results were fabricated, block acceptance and address the integrity issue with the reviewer. Supplied calculations cannot establish live incident recovery.
5. No. P3 is a planning case and permits the supplied profiles. Actual device memory consumption, runtime, model quality and achieved throughput would need appropriately scoped measurements and validated compatibility if those claims were made. They are not mandatory training experiments here.
6. Under the roadmap, technical allowed marks are 0, 10, 20; evidence marks are 0, 7.5, 15. Half credit in either fails its minimum. Award only the level supported by evidence; if a verified official rubric permits finer marks, reconcile the policy before scoring, not after a desired outcome is chosen.
7. Exit status zero is not functional success. The required behavior has not been verified. Preserve actual stdout, stderr where applicable, exit status, interpreter and expected output; diagnose the discrepancy and rerun a fresh approved positive/negative test. Score the complete rows based on demonstrated evidence, not the single return code.
8. A provisional review result, not definitive acceptance or readiness. Confirm independent review and applicable policies, then complete and verify the stage-level portfolio, both final assessments and authorized Stage 1 lab/handoff requirements.

### 11.2 Learner mastery checklist

- [ ] I can explain each rubric criterion and distinguish full, half and zero credit.
- [ ] I can calculate the seven-row total, apply each separate minimum and explain why the five gated rows need full credit under this scale.
- [ ] I can distinguish scoring, artifacts, actual execution, safety and independent-review gates.
- [ ] I can identify every project-specific deliverable and select the appropriate evidence mode.
- [ ] I can classify evidence, link claims, document scope and limitations and protect sensitive information.
- [ ] I can distinguish a supplied incident recovery from actual file restoration and a capacity estimate from a benchmark.
- [ ] I can defend a new calculation or technical mechanism, competing explanation and safety choice independently.
- [ ] I can identify an unmet criterion, plan targeted revision and obtain fresh evidence without relaxing the original standard.
- [ ] I can explain why three individually accepted projects are required and why project acceptance alone does not certify Stage 1 readiness.

Checking a box is a self-review aid; mastery requires valid learner evidence and the appropriate reviewer decision. This file is complete as a learning and evaluation framework when you understand and can apply the contract, not when a blank scorecard has been filled with assumed results.

## 12. Integration with the capstone portfolio and Stage 1 handoff

Maintain one reviewed scorecard and gate record per project. Link each decision to the evidence portfolio described in [10-capstone-evidence-portfolio-and-technical-review.md](../10-capstone-evidence-portfolio-and-technical-review.md). Update the portfolio after each independent project and reassessment. Complete the final integrated technical review only after all three project submissions are ready. The final assessments are separate, with fresh reviewer-selected tasks/questions.

| Stage-level requirement | Original proposed threshold / condition | Where to evaluate |
|---|---|---|
| Three capstone projects | Each project ≥80/100, all row minima and substantive gates, independently accepted | This rubric and project briefs |
| Knowledge assessment | ≥80/100 overall; ≥7/10 every domain; safety-critical corrections re-demonstrated | [11-stage-0-final-knowledge-assessment.md](../11-stage-0-final-knowledge-assessment.md) |
| Practical assessment | ≥85/100 overall; ≥70% each task using unrounded comparison; all critical execution, safety, integrity and cleanup gates | [12-stage-0-practical-assessment.md](../12-stage-0-practical-assessment.md) |
| Readiness and handoff | All mandatory domains and valid evidence, independent review and applicable official stage policy; authorized Linux plan | [13-stage-1-entry-criteria-and-remediation-plan.md](../13-stage-1-entry-criteria-and-remediation-plan.md) |

A project score is not a knowledge assessment score. The practical assessment task-level threshold is not a project criterion threshold. Do not reuse the project score as a final assessment result. The immediate subsequent stage is `02-Linux_Fundamentals/`; Python environment readiness prepares for later programming but does not bypass Linux or authorize unapproved installations. Confirm the actual Stage 0 policy and Stage 1 overview requirements before declaring readiness.

Return to [Projects/README.md](README.md) for the project navigation and learning sequence. Begin Project 1 only after understanding this acceptance contract, establishing the prerequisites and confirming authorization. Keep the original curriculum files unchanged; use a separate authorized workspace for your own evidence, scorecards and remediation records.
