# 01 — Confidentiality, Integrity, Availability and Threat Models

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**File:** `01-confidentiality-integrity-availability-and-threat-models.md`  
**Level:** Foundational — beginner to applied foundational reasoning  
**Suggested study time:** 90–120 minutes, adjusted to understanding.

## 1. Introduction and learning objectives

A computer may run correctly and still be unsafe. Imagine an AI engineer using a laptop to prepare a dataset. The program works, but someone who should not see the dataset can read it. Another person can change its labels. If the laptop fails, the only copy of the dataset may be lost. These are different security problems, even though they concern the same file.

Security engineering begins by identifying what matters, understanding what might go wrong, and selecting controls that address specific risks. In this lesson, you will learn the CIA triad and how to construct a small threat model for a computer system. Later lessons explain how individual controls work in more detail.

By the end, you should be able to:

- Explain confidentiality, integrity and availability (CIA), including their differences and interactions.
- Identify assets, owners, threat sources, threat events, vulnerabilities, impacts and security controls.
- Explain likelihood, impact, risk and residual risk without inventing precise probabilities.
- Trace data flows through a workstation and identify trust boundaries.
- Construct a qualitative risk register covering accidental and adversarial events.
- Distinguish preventive, detective and recovery controls, select relevant controls and specify how their effectiveness could be evaluated.
- Explain a control's limitations and identify an appropriate owner for unresolved risk.

### 1.1 Prerequisite knowledge

Read [README.md](README.md) first. Recall the concepts from the following earlier modules; these are readiness references, not new mandatory courses.

| Earlier module | Recall before studying this lesson |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Users, programs, devices, data and services |
| `06-Storage-Devices-and-Data-Persistence/` | Persistent data, storage failure and copies |
| `08-Operating-Systems-and-Process-Management/` | Accounts, running processes and OS responsibilities |
| `10-Filesystems-Files-and-Data-Formats/` | Files, folders, permissions and file contents |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Clients, services, ports and data transfer |

**Readiness check:** Can you explain the difference between a saved file and a running process? Why might two accounts have different access to a file? What happens when the only storage device containing a file fails? How does a client exchange information with a service?

If an answer is unclear, review the related earlier concept. You do not need to know Python, advanced mathematics, cryptographic algorithms or cybersecurity tools.

## 2. What is computer security?

Computer security concerns protecting computer systems, information and their operations against unacceptable harm, including unauthorized access or disclosure, improper changes and disruption. It involves people, procedures, software, hardware and physical safeguards, not just security applications.

Consider a laptop with a file containing fictional student marks. Its owner should decide who can read or change the file. The storage system must preserve it, and the owner must be able to retrieve it when required. These expectations become security requirements.

Three related but distinct engineering concerns are introduced here:

| Concern | Main question | Example |
|---|---|---|
| Security | How do we protect information and systems against unacceptable harm? | Restrict access to a private file. |
| Privacy | How do we manage risks to people arising from information processing? | Avoid sharing unnecessary personal details, even with an authorized recipient. |
| Reliability | Can a system perform its required function under stated conditions over time? | A program consistently produces its expected output. |

Reliability and security can support each other. A hardware failure may disrupt availability even when no attacker is involved. Privacy is broader than confidentiality: information can be protected from unauthorized disclosure yet still be collected or used in ways that create privacy risks. This lesson focuses on CIA and basic risk reasoning; privacy and recovery receive dedicated treatment later.

## 3. The CIA triad

CIA stands for **Confidentiality, Integrity and Availability**. These are three foundational security objectives, not three specific technologies. A system must balance the objectives according to its purpose, the data it handles and the harm that failures could cause.

```text
                Confidentiality
                  (disclosure)
                   /        \
                  /          \
                 /  Protected \
                /     asset    \
               /________________\
          Integrity          Availability
       (proper changes)     (timely access)
```

*Conceptual illustration:* The triangle does not represent a measurement scale or imply that all three objectives always have equal priority.

### 3.1 Confidentiality — protecting against unauthorized disclosure

**What it means:** Information should be accessible or disclosed only to entities that are authorized to receive it. An entity might be a person, application or service.

Imagine a notebook kept in a locked drawer. The lock limits access to its contents, but the notebook can still be disclosed if someone who has a key shares a photograph. In a computer, confidentiality must be considered across the entire path of information: storage, processing, transmission and output.

**How it works in a computer:** An operating system can check whether the identity associated with a process is permitted to read a file. An application can check whether a requester is allowed to see a record. Encryption can make protected information unreadable without the necessary key under its applicable threat model. These mechanisms address different boundaries; they do not automatically protect every copy of the data.

```text
Request to read private information
                |
                v
     Applicable access decision
          /             \
    Permitted          Denied
        |                 |
        v                 v
  Data returned     No data returned
```

This is an idealized access decision, not an assertion about every operating system or application. Authentication and authorization are developed in Lesson 02.

**Example:** An engineer is allowed to view a private dataset, but an unrelated visitor is not. If the dataset becomes publicly visible, confidentiality has been violated even if the contents are unchanged and the file remains available.

| Possible control | What it contributes | Important limitation |
|---|---|---|
| Access restrictions | Limit which identities may read data | An authorized reader may still disclose it improperly. |
| Encryption | Protects readability under specified conditions | Does not prevent all access by software using already decrypted data. |
| Data minimization | Reduces information unnecessarily retained or shared | Does not itself enforce access rules. |

**Engineering takeaway:** A password, lock or encryption status indicator is not proof that all sensitive information is confidential.

### 3.2 Integrity — protecting against improper modification or destruction

**What it means:** Information and system state should be protected from unauthorized or otherwise improper changes or destruction. Authorized changes are often necessary; integrity does not mean that data must remain unchanged forever.

Suppose a synthetic marks file initially contains:

```text
Student-A, 80
Student-B, 75
```

The recorded marks total 155. Now consider two cases:

- An authorized teacher corrects an incorrectly entered mark from 75 to 78, following an approved process. A legitimate correction can preserve integrity.
- An unauthorized person changes 75 to 95. The new total is 175, but the modification is improper. This is an integrity failure.

**How it works in a computer:** Write permissions can restrict changes. Applications may validate proposed values and enforce allowed operations. Version history can provide records of changes. A trusted expected digest (a value derived from file bytes) can help detect a difference in file content. A digest comparison alone cannot tell whether an authorized change was appropriate or whether the original data were factually correct.

```text
Proposed change
      |
      v
Permission and application checks
      |
      +---- Rejected: preserve existing state
      |
      +---- Accepted: apply change according to rules
                       |
                       v
             Record or verify as appropriate
```

**Example in AI engineering:** A mislabeled training sample may produce poor training outcomes. An unauthorized modification to training labels is an integrity concern. However, a dataset can contain incorrect labels from the moment it is created; protecting its bytes against modification does not prove that its labels are accurate. Data quality and security integrity overlap but are not identical.

| Possible control | What it contributes | Important limitation |
|---|---|---|
| Write permissions | Limits unauthorized modification | An allowed process may still write incorrect data. |
| Validation rules | Rejects some invalid operations or values | Cannot identify every factually incorrect value. |
| Trusted version or digest comparison | Helps identify unexpected changes | Depends on the trustworthiness of the reference and method. |
| Versioned backup | Helps recover an earlier known version | May preserve an already corrupted version. |

Lesson 06 develops hashing and integrity verification. Lesson 11 develops backup and recovery verification.

### 3.3 Availability — timely and dependable authorized use

**What it means:** Authorized users and processes should be able to access and use required information and services within the necessary time and operating conditions.

Imagine a library whose books are protected from theft but whose doors are always locked, even when readers are entitled to enter. The collection may remain confidential and unaltered, yet the service is unavailable to its intended users.

**How it works in a computer:** Applications depend on running processes, CPU and memory resources, storage, network connectivity and sometimes other services. A failure anywhere along a required dependency path may interrupt operation. Recovery procedures and redundant resources can reduce the duration or impact of certain failures.

```text
Authorized user
      |
      v
Client or local application
      |
      v
Required running process
      |
      v
Required storage and data

A failure along the required path may interrupt service.
```

**Example:** A learner stores the only recoverable copy of a dataset on a drive. The drive becomes unreadable. The data may not have been disclosed, but the learner cannot use them. Availability is affected; permanent destruction also affects integrity.

A backup can support recovery, but it does not by itself keep a service continuously running. Availability requirements depend on the acceptable duration of interruption. A personal note may tolerate hours of downtime; a time-critical service may not.

| Possible control | What it contributes | Important limitation |
|---|---|---|
| Monitoring | Helps identify interruptions | Detecting a failure is not repairing it. |
| Backup and tested restoration | Supports data recovery | Restoration takes time and depends on usable copies. |
| Redundant resources | May preserve service despite component failure | Shared dependencies can cause simultaneous failures. |

### 3.4 Worked availability calculation

Suppose a fictional local service is expected to operate continuously during an 8-hour observation window. It is unable to deliver its required service for 12 minutes. For this simplified time-based measurement, assume no excluded periods and no other interruptions.

```text
Observation window = 8 × 60 = 480 minutes
Unavailable time   = 12 minutes
Available time     = 480 − 12 = 468 minutes

Observed time-based availability = (468 / 480) × 100
                                 = 97.5%
```

This describes only that fictional observation window. It is not a forecast, a production service-level agreement, or a universal availability metric. Some services measure successful eligible requests instead of time; later performance and reliability topics will develop measurement methods.

### 3.5 Comparing the three objectives

| Scenario (fictional) | Confidentiality | Integrity | Availability |
|---|---|---|---|
| Unauthorized reader copies a private file; no other effect stated | Violated | No violation established | No violation established |
| Unauthorized change to a dataset; it remains readable | No violation established | Violated | No violation established |
| Temporary power interruption prevents service use; saved data remain intact | No violation established | No violation established | Violated |
| Only copy of a file is permanently destroyed | No disclosure established | Violated | Violated |

A single event can affect multiple objectives. Do not mark additional objectives as affected without explaining the consequence or acknowledging uncertainty. A restored file may recover availability and integrity for a known version, but it cannot reverse a disclosure that already occurred.

## 4. Security vocabulary and risk reasoning

Understanding a risk requires more than saying that a computer is unsafe. Separate the thing of value, possible harmful events, weaknesses, consequences and responses.

| Term | Meaning in this lesson | Example |
|---|---|---|
| Asset | Something valuable to protect | Dataset, program, credential, device, service or working time |
| Asset owner | Person or organizational role accountable for decisions about an asset | Fictional project owner responsible for dataset access |
| Threat source | Actor, circumstance or origin capable of causing harm | Malicious person, accidental human error or hardware failure |
| Threat event | Potential harmful occurrence | Unauthorized disclosure, accidental overwrite or disk failure |
| Vulnerability | Weakness in design, implementation, configuration or procedures that could contribute to harm | Excessive permissions or absence of a recoverable copy |
| Impact | Consequence if the event occurs | Loss of privacy, incorrect analysis or interrupted work |
| Likelihood | Assessment of how plausible the specified event or harmful outcome is within a defined context | Medium, based on frequent shared-folder use in a fictional scenario |
| Risk | Assessment of possible harm considering its likelihood and consequences | Possibility of losing important work through disk failure |
| Security control | Safeguard intended to manage risk | Access restrictions, change review or tested backups |
| Residual risk | Risk remaining after controls are applied | Loss of work created since the last usable backup |

A threat is not necessarily an attacker. An accidental mistake or environmental event can also cause harm. A vulnerability is not necessarily a software bug; weaknesses in how a system is operated can contribute to a risk. A potential event is not proof that it has occurred.

### 4.1 A complete risk scenario

Consider a fictional laptop containing the only copy of a model-training dataset:

```text
Asset: synthetic training dataset
            |
Threat event: storage device fails
            |
Weakness: no independent recoverable copy
            |
Possible consequence: loss of data and interrupted work
            |
Risk assessment: consider likelihood and impact
            |
Proposed control: protected, versioned backup + restore test
            |
Residual risk after effective implementation:
    changes since last valid backup, shared failures,
    or inability to restore within the required time
```

The arrows express a reasoning sequence, not a guaranteed causal chain. A backup reduces the consequences of certain storage failures; it does not prevent the original device from failing.

### 4.2 Threat versus vulnerability versus risk

A shared folder is not automatically vulnerable merely because it is shared. If a folder is intended to be public, public access may be appropriate. If it contains confidential information and allows unintended readers, the excessive access is a weakness. A possible unauthorized disclosure is the threat event; the resulting privacy and business harm, considered with its likelihood, is the risk.

An engineer must know the intended policy before judging whether an observed state is a weakness. An unknown setting is not proof of a vulnerability, and a potential vulnerability is not proof of an incident.

## 5. Assessing and prioritizing risk

Risk prioritization helps decide which issues deserve attention first. Likelihood and impact must be assessed for a specified scenario, timeframe and environment. Real risk assessments may consider other factors and use different scales.

For this lesson, use a simple **qualitative** three-level teaching rubric. Do not interpret the labels as measured probabilities or universal standards.

| Level | Likelihood over the fictional next 30 days | Impact if the scenario occurs |
|---|---|---|
| Low | Limited opportunity given the stated conditions | Minor, easily reversible disruption or harm |
| Medium | Plausible given the stated conditions | Meaningful loss, incorrect results or recoverable interruption |
| High | Substantial opportunity given the stated conditions | Severe disclosure, irreversible loss or major disruption |

Record `Unknown` when information is insufficient to justify a rating. Unknown is not equivalent to Low.

### 5.1 Illustrative risk matrix

| Likelihood ↓ / Impact → | Low | Medium | High |
|---|---|---|---|
| High | Medium | High | High |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |

Read the matrix by choosing the row and column. For example, medium likelihood and high impact produce high priority in this classroom matrix. This matrix is a proposed decision aid, not a prescribed industry threshold. A severe potential consequence can require escalation even when the likelihood is low or unknown.

### 5.2 Before and after controls

A fictional folder has excessive sharing permissions. Assume medium likelihood of unintended disclosure and high impact. Its initial priority is High. A proposed control restricts the folder to authorized users. If correctly implemented and validated, it may reduce likelihood to Low while the impact of a future disclosure remains High. The illustrative residual priority would then be Medium.

Do not report the residual rating as observed simply because the control is proposed. Until implementation and verification, it is a **target or conditional estimate**. The actual remaining risk must be reassessed using evidence and relevant assumptions.

Possible risk responses include reducing risk through controls, avoiding the risky activity, sharing or transferring certain consequences where appropriate, and accepting residual risk through an accountable decision. A learner does not authorize acceptance of an employer's or customer's risk.

## 6. Security controls and defense in depth

Controls can involve technical safeguards, procedures and physical protections. Their intended function can be grouped in several ways. The following three categories are useful for this lesson; some controls serve more than one function.

| Control function | Main purpose | Example |
|---|---|---|
| Preventive | Reduce the chance that an unwanted event succeeds | Restrict write access to approved roles. |
| Detective | Reveal an unwanted event or suspicious state | Review authorized change records for unexpected edits. |
| Recovery | Restore an acceptable state after harm | Recover a verified earlier version of a file. |

Corrective or response activities can also address an ongoing problem, such as an authorized owner revoking a compromised credential. Recovery is not the same as prevention. An alert does not stop an incident by itself, and a backup cannot undo information disclosure.

**Defense in depth** means using complementary layers rather than depending entirely on one safeguard.

```text
Fictional private dataset
  |-- Access restrictions: limit who reads and writes
  |-- Validation: reject some inappropriate changes
  |-- Protected change records: support detection
  |-- Protected versioned backup: support recovery
```

The layers address different failure modes. They can also share weaknesses: if one identity can alter the dataset, its records and every backup, several layers may fail together. Additional controls introduce costs and complexity; choose them to address specific risks instead of adding features indiscriminately.

### 6.1 How to distinguish control presence from effectiveness

Suppose a settings screen indicates that a feature is enabled. This is limited evidence of a reported configuration state. It does not prove that all relevant assets are covered or that the mechanism works under every threat scenario.

For each control, ask:

1. What specific risk is it intended to address?
2. What scope and assumptions are required for it to work?
3. What evidence would support the intended protection?
4. What could remain unprotected, and who is responsible for that risk?

Evidence can include a permitted configuration observation, a controlled test with fictional data, or a documented recovery verification. This lesson uses paper-based tests and expected outcomes only; it does not test a live system.

## 7. Threat modeling: understanding what can go wrong

A **threat model** is a structured description of a system, its relevant assets and boundaries, possible harmful events, and ways to address those events. **Threat modeling** is the process of creating and maintaining that description.

It can be performed before building a system or revisited after changes. Its purpose is to improve decisions, not guarantee that every possible threat has been identified. It complements risk assessment: threat modeling identifies meaningful scenarios; risk assessment helps prioritize them.

### 7.1 Essential elements of a small system model

| Element | Description |
|---|---|
| Scope | What is included and excluded from the analysis |
| Actor | A person, process or external system that interacts with the system |
| Process | A running component that handles information |
| Data store | A location where information is retained |
| Data flow | A movement of information between components |
| Trust boundary | A point where authority, control or security assumptions change |
| Assumption | A condition believed or stipulated to hold, requiring validation when relevant |

A trust boundary is not necessarily a physical wall or network boundary. An application changing from an ordinary user context to a privileged operation may cross an authority boundary on the same computer. A file transfer from a private workspace to an external recipient crosses a different boundary. Trust boundaries identify where assumptions require attention; drawing a line does not enforce a control.

### 7.2 A repeatable modeling method

```text
1. Define scope and required behavior
               |
2. Identify assets and owners
               |
3. Draw actors, processes, data stores and flows
               |
4. Mark changes in authority or trust assumptions
               |
5. Identify accidental and adversarial scenarios
               |
6. Assess impact, likelihood and uncertainty
               |
7. Select controls and specify verification evidence
               |
8. Document residual risk, responsibility and review triggers
               |
               +-- Revisit when the system or assumptions change
```

This is a beginner-friendly method for this module, not the only valid threat-modeling methodology. Advanced threat taxonomies and automated security testing are outside the current scope.

## 8. Worked example — an AI engineer's fictional workstation

### 8.1 Scope and assets

An engineer called `Owner-A` uses a local program to prepare a synthetic training dataset. The program reads the dataset and writes a result. The engineer wants to keep the data private, avoid unauthorized changes and preserve a recoverable version. A colleague may receive only an approved summary.

All information is invented. No real customer data, credentials, systems or network targets are involved. Scope includes the account, program, local files, proposed backup and approved summary-sharing process. It excludes real network testing, cloud services and system configuration changes.

| Asset | Accountable fictional owner | Why it matters |
|---|---|---|
| Training dataset | Owner-A | Input must remain protected and recoverable. |
| Local processing program | Owner-A | Unauthorized changes could affect output. |
| Result file | Owner-A | Required for subsequent analysis. |
| Backup copy | Owner-A | Supports recovery after loss of a working copy. |
| Approved summary | Owner-A | Should contain only permitted information. |

### 8.2 Data-flow and boundary diagram

```text
                 Workstation / private workspace
         +------------------------------------------------+
         |                                                |
Owner-A  |  [Account context]                             |
   ------B1-------->|                                     |
         |          v                                     |
         |     [Local program]                            |
         |        |          |                            |
         |        | read     | write                      |
         |        v          v                            |
         |    (Dataset)   (Result file)                   |
         |        |          |                            |
         |        |          v                            |
         |        |    [Prepare approved summary]        |
         |        |          |                            |
         +--------|----------|----------------------------+
                  |          |
            copy / restore  | approved summary only
                  B2         B3
                  |          |
                  v          v
          (Protected backup)  [Authorized colleague]
```

**Legend:** Square brackets identify actors or processing components; parentheses identify data stores or stored artifacts. The outer rectangle marks the workstation scope, not a firewall. B1–B3 mark logical trust boundaries. Arrows represent intended data movement. The copy/restore label represents both copy toward backup and potential restore toward the workspace; no actual execution is implied.

- **B1:** Entry to the account context; identity and access policy matter.
- **B2:** Movement to a separately controlled backup destination; access, recovery and failure-domain assumptions matter. Its physical independence is not established by the diagram.
- **B3:** Movement outside the private workspace to a recipient; disclosure permission and data minimization matter.

Operating system and application access checks also apply inside the workspace. The simplified drawing does not specify their implementation.

### 8.3 Identify scenarios and select controls

Assume the following fictional conditions: sharing is frequent, the proposed access restrictions have not yet been checked, several edits occur each week, and there is no validated independent backup. No actual configuration information is being asserted.

| ID | Asset / threat event | Stated or assumed weakness | CIA impact and consequence | Likelihood / impact / initial priority |
|---|---|---|---|---|
| R01 | Dataset disclosed to unintended recipient | No confirmed separation of private data and shareable summary | C — private information disclosed | Medium / High / High |
| R02 | Unauthorized person modifies training labels | Hypothetical excessive write permission | I — training input can be altered | Medium / High / High |
| R03 | Device failure prevents access to dataset | No validated independent recoverable copy | A and potentially I — interruption and possible permanent destruction | Low (assumed for exercise only) / High / Medium |
| R04 | Owner accidentally overwrites the result file | Hypothetical lack of versioned copies | I and potentially A — earlier result lost or unusable | Medium / Medium / Medium |

The ratings are illustrative judgments, not real incident rates. In an actual assessment, lack of evidence for a disk failure probability might instead require an Unknown likelihood. High-impact R03 deserves attention despite its Medium matrix rating.

### 8.4 Control-to-evidence mapping and residual risk

| ID | Proposed controls and function | Evidence to seek in an authorized future exercise | Conditional residual risk |
|---|---|---|---|
| R01 | Separate approved summary from private data; restrict access (preventive) | Fictional permission matrix; inspect every field in a synthetic summary | Authorized recipient may redistribute it. |
| R02 | Limit write privileges (preventive); compare with trusted reference and review change records (detective) | Paper allow/deny cases; expected digest equality or mismatch in a later isolated test | An allowed process may still write incorrect labels. |
| R03 | Protected versioned backup and verified restoration (recovery) | Restore synthetic version into a different path; verify expected contents; check independence separately | Recent changes may be missing; backup or keys may also become unavailable. |
| R04 | Preserve earlier versions (recovery); require deliberate changes (preventive) | Demonstrate on disposable files that an earlier version remains recoverable | Latest work may be lost before a new version is saved. |

**Owner for all four:** Owner-A in the fictional scenario. In an organization, different people might own data, infrastructure and security decisions. No remediation or risk acceptance is actually performed here.

This threat model establishes relationships between controls and risks. It does not establish that the controls are configured, effective, or sufficient on a real device.

## 9. Guided practical activity — create your own threat model

**Purpose:** Apply CIA and risk reasoning to a simple workstation scenario. This is a lesson-level activity, not the later laboratory or assessed project.

**Materials:** Paper or an existing private plain-text editor. A personally owned or explicitly authorized workspace is sufficient. No network access, administrator access, software installation, account login, command execution or purchases are required. Use only fictional information.

**Safety:** Do not inspect real credentials, files belonging to others, account settings, logs, recovery keys or security tools. Do not run scans, start listeners, change permissions or disable protection. Stop if an activity would require access beyond your authority. If you encounter a real security concern, stop the exercise and follow the owner's reporting process.

### 9.1 Procedure

1. Imagine a local program that reads a synthetic document and writes a summary. Define who may read, edit and receive each artifact.
2. List at least three assets, including the original document and result. Assign a fictional owner.
3. Draw the actor, program, input store, output store and optional backup or recipient. Label arrows with the direction and purpose of data flow.
4. Mark at least one trust boundary and explain what changes there. Identify relevant boundaries not drawn if needed.
5. Create at least three risk scenarios, including an accidental event and an adversarial event. For each, identify the relevant weakness, harm and affected CIA properties.
6. Use the qualitative matrix in Section 5. Record a rationale or mark uncertainty. Do not guess real probabilities.
7. Propose preventive, detective and recovery controls across the scenarios. Specify what evidence would support each control's intended behavior and one limitation or residual risk.
8. Review your diagram and register for consistency. Check that each proposed control addresses the associated risk, and that each risk has an owner.

### 9.2 Evidence template

Record the following in your private learning notes as a logical artifact, not a new curriculum file:

```text
Scenario and scope:
Assets and fictional owners:
Data-flow diagram and trust boundaries:
Assumptions and unknowns:

Risk ID:
Asset:
Threat source / event:
Weakness:
CIA impact and consequence:
Likelihood and rationale:
Impact and rationale:
Priority:
Proposed control(s):
Expected verification evidence:
Conditional residual risk:
Accountable owner:
Evidence type: simulated / paper exercise
```

Repeat the risk entry for each scenario. Keep the output fictional and sanitized. If you use paper, mark the diagram and judgments as simulated. Completing a paper exercise is an actual learning activity, but the modeled system and risk ratings remain synthetic. Expected tests are not executed results.

### 9.3 Expected outcome and self-check

You should produce a readable diagram, asset list and register with three or more risk scenarios. For every entry, you should explain the causal relationship between a threat event, weakness and potential harm. At least one control should reduce likelihood, another should help detect a problem, and another should support recovery. These are proposed controls only; no actual protection is demonstrated.

If a risk statement merely says “hackers” or “computer unsafe,” rewrite it as a specific event and consequence. If a control says “enable security,” name the property and intended effect instead.

## 10. Independent practice

Complete these tasks before reading the checkpoints in Section 12.

**Exercise A — CIA classification:** A fictional engineer experiences (a) an unauthorized copy of a file, (b) an improper modification to a result, (c) a temporary service interruption with no data change, and (d) destruction of the only copy of a file. Identify the affected properties and state what is not established.

**Exercise B — Different domain:** Create a new threat model for a fictional local expense-report program using invented amounts and no personal data. Identify three assets, a trust boundary, four distinct risk scenarios and a combination of controls. Include at least one accidental and one adversarial scenario. Record conditional residual risk and verification evidence for each.

**Exercise C — Risk priority:** In the classroom matrix, evaluate a High-likelihood/Medium-impact scenario and a Low-likelihood/High-impact scenario. Explain why a serious low-likelihood risk should not automatically be ignored. What should you do if likelihood is unknown?

**Exercise D — Availability calculation:** In a fictional 2-hour window, a service is unavailable for 6 minutes. Assuming no other downtime and continuous required operation, calculate the time-based availability. State one limitation of your result.

## 11. Common misconceptions, engineering trade-offs and applications

| Misconception | Correct reasoning |
|---|---|
| A secure computer cannot fail. | Controls reduce defined risks; accidental failures and residual risks remain. |
| Confidentiality means nobody can access data. | Authorized access is often essential; disclosure restrictions reflect policy. |
| Integrity means data never change. | Authorized and appropriate changes can preserve integrity. |
| A file with intact bytes must be factually correct. | Data correctness also depends on the source, meaning and quality checks. |
| Availability means unrestricted public access. | It concerns authorized use under required conditions. |
| Every risk requires a malicious attacker. | Errors, equipment failures and environmental events can cause harm. |
| A backup prevents information leaks. | It supports recovery and may itself need confidentiality protection. |
| An enabled security feature proves protection. | Scope, configuration, assumptions and appropriate evidence matter. |
| A threat model proves a system is safe. | It identifies and organizes scenarios; omissions and uncertainty remain. |

Security engineering involves trade-offs. Tight access restrictions can protect confidentiality while making legitimate work harder if access and recovery are poorly designed. Additional backups can support availability but create more copies to protect and maintain. Detailed logs may help detection while increasing privacy risk. Appropriate controls balance these concerns against the asset's value, expected harm, authorized requirements and resource constraints.

### 11.1 Why this matters in later engineering work

| Engineering discipline | Example of CIA and threat-model reasoning |
|---|---|
| Software engineering | Decide who may read or modify application resources. |
| Data engineering | Protect datasets from inappropriate disclosure and transformation; plan recovery. |
| DevSecOps and SRE | Protect delivery credentials and artifacts; assess failure and recovery scenarios. |
| Cloud computing | Identify authority boundaries and dependencies across services. |
| MLOps and AI infrastructure | Protect model versions, training inputs and compute availability. |
| Generative AI and agentic AI engineering | Identify sensitive prompts, tool permissions, generated outputs and dependencies. |

These are future applications, not implementation requirements for this lesson. The same questions apply even as the system becomes larger: what needs protection, what can go wrong, what controls address it and what evidence supports the conclusion?

## 12. Knowledge assessment and mastery verification

Answer the questions without looking at the explanations. Then compare your reasoning with the checkpoints.

| # | Question |
|---|---|
| 1 | Expand CIA and explain each objective using a separate example. |
| 2 | Can an authorized correction preserve integrity? Why? |
| 3 | Is a public file automatically a confidentiality violation? |
| 4 | Explain the difference between a threat source, threat event, vulnerability and risk. |
| 5 | Why can accidental deletion be a security-relevant event? |
| 6 | What two factors are considered in the lesson's risk assessment? |
| 7 | What is residual risk? Why is a proposed control insufficient to establish actual residual risk? |
| 8 | Name a preventive, detective and recovery control for a fictional dataset. |
| 9 | What is a trust boundary? Give an example within a single computer. |
| 10 | Why can a successful restore not undo a previous disclosure? |
| 11 | Why does an enabled control not prove that a system is secure? |
| 12 | How does threat modeling differ from testing a live system? |

### 12.1 Answer checkpoints

| # | Expected reasoning |
|---|---|
| 1 | Confidentiality: prevent unauthorized disclosure; integrity: protect against improper change or destruction; availability: enable timely authorized access and use. Supply your own distinct examples. |
| 2 | Yes. Appropriate changes authorized and performed under the applicable rules need not violate integrity. |
| 3 | No. If the intended policy permits public disclosure, public access is not itself a violation. |
| 4 | Source: potential origin of harm; event: what could happen; vulnerability: contributing weakness; risk: possible harm assessed with likelihood and consequences. |
| 5 | It can destroy information or prevent required access even when no adversary exists. |
| 6 | Likelihood and impact, assessed for the defined scenario. |
| 7 | Remaining risk after controls. An unimplemented or unverified control supports only a conditional estimate. |
| 8 | Restrict write access; review authorized change records or compare with trusted reference; restore a verified earlier version. Other justified controls are acceptable. |
| 9 | A change in authority, control or security assumptions; for example, a request from an ordinary process to a privileged service. |
| 10 | Recovery can restore lost or modified content, not retract copies already obtained by unauthorized parties. |
| 11 | Configuration state is limited evidence; actual coverage, correct operation, assumptions and limitations still need evaluation. |
| 12 | Modeling identifies potential scenarios and controls; live testing requires separate authority, safe methods and actual evidence. |

**Independent exercise checkpoints:** A: C, I, A, I+A respectively, assuming no unstated effects. B: evaluate using the evidence template and the mastery checklist below; multiple well-reasoned models are valid. C: High and Medium respectively under the specified matrix; severe consequences and uncertainty can warrant escalation; record Unknown rather than invent a rating. D: 120 minutes total, 114 minutes available; 114 ÷ 120 × 100 = 95%. This is limited to the stated interval and definition of availability.

### 12.2 Lesson mastery gate

Use this formative checklist; it is not the final module project rubric. Mark each item only when you can demonstrate it independently.

- [ ] Explain all three CIA properties and correctly classify separate and overlapping failures.
- [ ] Distinguish asset, owner, threat, vulnerability, impact, likelihood, risk and control.
- [ ] Draw a small data-flow diagram and explain a trust boundary.
- [ ] Identify at least three meaningful risks, including accidental and adversarial scenarios, with justifiable ratings or explicit unknowns.
- [ ] Choose relevant controls, explain how to evaluate them and state one residual risk for each scenario.
- [ ] Distinguish proposed controls, expected outcomes, simulated evidence and observed results.
- [ ] Complete the independent scenario and calculations, explain mistakes and correct them.
- [ ] Follow the safety contract without inspecting or changing an unauthorized system or exposing sensitive information.

If a required item is unclear, return to its section and repeat it using a different fictional example. Do not mark the lesson mastered solely because you read the file. All critical distinctions and the independent threat model should be correct before continuing.

Record your results, misconceptions, limitations and revisit actions in `learning-notes.md` when available. Until then, use private temporary notes. Do not include real device identifiers or confidential information.

## 13. Summary and next lesson

- CIA provides three core objectives: authorized disclosure, proper changes and timely authorized use.
- Security risk depends on possible harm and its likelihood in a defined context.
- Threat models connect assets, system behavior, trust boundaries, threat events, weaknesses, controls and evidence.
- Complementary preventive, detective and recovery controls can reduce risk, but residual risks and uncertainty remain.
- Safe engineering requires authorization, evidence-based conclusions and honest reporting of limitations.

You have now established the vocabulary and reasoning framework used throughout this module. The next lesson examines how a computer or application determines who is requesting access and what that identity may do:

[02-accounts-authentication-authorization-and-mfa.md](02-accounts-authentication-authorization-and-mfa.md)

Proceed only after completing the current lesson's mastery check and receiving the next authorized learning instruction.
