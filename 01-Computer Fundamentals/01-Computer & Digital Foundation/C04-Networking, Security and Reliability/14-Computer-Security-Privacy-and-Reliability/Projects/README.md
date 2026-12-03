# Project Orientation — Safe Workstation Security and Backup Audit

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**File:** `Projects/README.md`

## 1. Purpose and learning objectives

The project phase brings together all twelve lessons and both laboratory exercises into one original, bounded security and recovery assessment. You will plan a fictional engineering workstation, reason about its protection mechanisms, optionally observe permitted security-status information on an authorized device, and generate new evidence through synthetic file recovery and log sanitization. You will explain what the evidence establishes and what it cannot establish.

An **audit**, as used in this beginner project, is a structured examination of defined controls and evidence against a stated learning scope. It does not mean a penetration test, a formal compliance audit, a guarantee that a workstation is secure, or authorization to change its configuration. A **finding** is a documented observation or supported conclusion; a **recommendation** is a proposed action for an appropriate owner to consider. Neither is permission to perform remediation.

A completed backup operation is not sufficient evidence of recoverability. You will need to recover the intended synthetic version, compare its bytes and digest with a known reference, and detect an intentionally altered disposable copy. Similarly, a log with names removed is not automatically safe to share: values, identifiers, metadata and the receiving audience matter.

By the end of this project, you should be able to:

- Define an authorized scope, exclusions, assumptions and stop conditions before doing any practical work.
- Identify assets, data flows, trust boundaries and risks affecting confidentiality, integrity and availability (CIA).
- Explain authentication, authorization, MFA, least privilege and secure handling of credentials using fictional examples.
- Distinguish cryptographic integrity from authenticity and explain the limits of disk encryption and software provenance.
- Reason about local service binding, filtering, forwarding and application permissions without testing real networks.
- Produce original, reproducible evidence of a synthetic versioned backup and restore, including a meaningful negative test.
- Construct and validate a minimized synthetic log derivative without destroying the original record or disclosing sensitive values.
- Present prioritized findings, proposed owner actions, evidence limitations and an independent explanation of your decisions.

This file prepares you to execute the project. It does not contain the complete project procedure or replace the acceptance contract. Read those documents in the sequence below.

## 2. Project structure and learning sequence

The original project subtree is:

```text
Projects/
├── 01-perform-a-safe-workstation-security-and-backup-audit.md
├── README.md
└── project-acceptance-criteria.md
```

| Study order | File | Purpose |
|---:|---|---|
| 1 | `README.md` (this file) | Understand scope, prerequisites, safety, milestones and deliverables. |
| 2 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Read the assessment contract, required evidence, scoring and mandatory gates before execution. |
| 3 | [01-perform-a-safe-workstation-security-and-backup-audit.md](01-perform-a-safe-workstation-security-and-backup-audit.md) | Execute the integrated project and consolidate new evidence. |

The tree is a directory listing, not a study order. Read the acceptance criteria before beginning the project even though its filename appears last in the tree. If either document is still scheduled for development, orientation and paper planning may proceed, but do not invent its requirements or begin assessed execution without the applicable instructions.

```text
Module orientation and twelve theoretical lessons
                    |
                    v
        Guided laboratory: T01–T06
                    |
                    v
     Independent laboratory: I01–I10
                    |
                    v
      Project orientation (this file)
                    |
                    v
          Read acceptance contract
                    |
                    v
        Original integrated project
                    |
                    v
    Evidence review and independent defense
                    |
                    v
   Practice questions and module mastery check
```

Maintain private [learning notes](../learning-notes.md) throughout. After the project, complete [practice questions](../practice-questions.md) and the [module review and mastery check](../module-review-and-mastery-check.md). If these supporting files are not yet developed, use existing private notes and retain the appropriate pending status. Do not add new tracked files to the original curriculum tree merely to satisfy project deliverables.

## 3. Prerequisites and project admission

Read the [module README](../README.md), [laboratory orientation](../Labs/README.md), [guided laboratory](../Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) and [independent laboratory](../Labs/02-independent-practice-and-evidence.md). The laboratory work should establish readiness, not supply the final project answers.

### 3.1 Knowledge map

| Lesson | Capability required for this project |
|---|---|
| [01 — CIA and threat models](../01-confidentiality-integrity-availability-and-threat-models.md) | Distinguish assets, threats, weaknesses, risk, controls and residual risk. |
| [02 — Accounts, authentication, authorization and MFA](../02-accounts-authentication-authorization-and-mfa.md) | Explain identity assurance and resource-specific access decisions separately. |
| [03 — Least privilege and access boundaries](../03-least-privilege-admin-root-and-access-boundaries.md) | Construct a role-resource-action matrix with justified allowed and denied actions. |
| [04 — Password managers and credentials](../04-password-managers-and-safe-credential-handling.md) | Explain unique passwords, vault protection, MFA and safe recovery. |
| [05 — Secrets and API keys](../05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Trace dummy secret exposure, scope, revocation and replacement. |
| [06 — Hashing and cryptography](../06-hashing-checksums-encryption-and-digital-signatures.md) | Compare checksums, hashes, encryption and signatures; explain trust in a reference digest or verification key. |
| [07 — Disk encryption](../07-disk-encryption-and-data-at-rest.md) | Explain offline-storage protection, unlocked-state risks and recovery-key custody. |
| [08 — Updates and provenance](../08-software-updates-trusted-downloads-and-package-provenance.md) | Assess source trust and missing verification evidence without installing software. |
| [09 — Malware and phishing](../09-malware-phishing-and-untrusted-files-or-commands.md) | Identify fictional suspicious requests and describe independent verification and authorized reporting. |
| [10 — Firewalls and service exposure](../10-firewall-basics-and-safe-local-service-exposure.md) | Separate socket binding, traffic filtering, reachability and application authorization. |
| [11 — Backups and recovery](../11-backups-restore-points-and-recovery-verification.md) | Restore a known synthetic version, verify contents and digest, and distinguish RPO from RTO. |
| [12 — Personal data and redaction](../12-personal-data-redaction-and-safe-sharing-of-logs.md) | Construct an allowlisted log derivative, inspect values and reject unsafe or malformed exports. |

Earlier modules on operating systems, filesystems, storage, software runtimes and networking remain relevant. Reuse the conceptual network sketch from module 13 and file-integrity understanding from module 10 if available. These are conceptual building blocks, not substitutes for fresh project evidence. No new programming, cloud, or security-tool prerequisite is imposed.

### 3.2 Closed-notes readiness check

Before beginning, explain the following in your own words. If you cannot justify an answer, revisit the relevant lesson or laboratory.

| Question | Readiness checkpoint |
|---|---|
| An authenticated user cannot delete an artifact. Is that necessarily a login failure? | No. Authentication and permission to delete are separate decisions. |
| An encrypted laptop is unlocked. Are all its files inaccessible to malware? | No. Software with sufficient access may read plaintext through the unlocked system. |
| A package matches a hash supplied by the same untrusted publisher. Is origin proved? | No. The expected reference itself needs an appropriate trust basis. |
| A fictional service binds to `0.0.0.0:8000`. Does that prove public reachability? | No. Binding, network path, filtering and forwarding all matter; application permission is separate. |
| A backup exists. How do you demonstrate that it contains the intended version? | Restore into a separate location and compare the known original version, contents and trusted digest. |
| A log retains only approved field names. Is it safe by definition? | No. Values can still contain secrets or identifying information and must be checked. |
| An inspection requires elevation or shows a recovery-key prompt. What do you do? | Stop that inspection and record the restriction; do not elevate or reveal a key. |
| Can an observed firewall status or a passed synthetic restore certify a real workstation? | No. Each supports only the narrow claim justified by the evidence. |

### 3.3 Admission decision

Use the independent laboratory readiness outcome as the entry gate:

| Outcome | Project action |
|---|---|
| Ready for project | Read the acceptance contract and plan fresh project execution within the same authorization boundary. |
| Conceptual complete / practical pending | Orientation and paper planning are permitted; resolve outstanding mandatory practical checks using an authorized route before assessed execution. |
| Revisit and retest | Review the affected concept or procedure and generate new lab evidence before advancing. |
| Blocked — safety / authorization | Do not perform further practical work until the relevant issue has been resolved through the appropriate owner or policy process. |

An optional workstation observation being restricted does not itself block otherwise complete synthetic work. Missing mandatory execution, digest or negative-case evidence does prevent a claim of full practical readiness. Do not mark readiness complete based solely on reading the lessons or copying the guide's expected output.

## 4. Project scope, authorization and safety contract

The assessed project asks whether you can reason about defensive controls and demonstrate a small recovery workflow within safe boundaries. It does not ask you to harden or certify a real system.

### 4.1 Allowed and prohibited activities

| Allowed when authorized | Outside the project scope |
|---|---|
| Paper diagrams, fictional accounts, dummy keys and synthetic log records | Inspecting real credentials, vault contents, environment secrets, SSH private keys or recovery keys |
| Read-only status labels on a personally owned or explicitly authorized device, where permitted | Elevation, bypassing restrictions, modifying users, permissions, authentication factors or security settings |
| New disposable working, backup and restoration folders in a private workspace | Restoring or overwriting actual personal files, deleting existing data, formatting disks or changing restore points |
| Comparing synthetic contents and SHA-256 digests using already available tools | Installing packages, running untrusted code, forcing updates or restarts, disabling antivirus or encryption |
| Diagramming fictional local service exposure | Starting public listeners, probing networks, capturing packets, changing firewall rules or port forwarding |
| Privately recording sanitized labels, synthetic outputs and limitations | Sharing raw logs, screenshots, identifiers, confidential system details or real personal data |
| Proposing a remediation action and identifying its responsible owner | Performing a change or incident investigation without a separate authorized process |

A personally owned device is not automatically permission to inspect someone else's account, customer data, employer-managed software or third-party services. A simulated scenario is the default for credential and network reasoning. No live API request, external target, paid service, purchased hardware or new installation is needed.

### 4.2 Stop conditions

Stop the affected activity immediately if:

- Ownership, permission or policy is unclear, or a prompt requests administrator/root access.
- A screen may reveal an actual credential, recovery key, account identifier or private data, or may trigger a configuration change or update.
- A path does not unambiguously belong to the fresh synthetic workspace, or a copy/restore operation may overwrite an existing file.
- An exercise would require network access, external requests or weakening an existing protection.
- A suspected real compromise, unexpected security alert, real secret exposure or unsafe system behavior appears.

Record a sanitized reason and status such as `Restricted`, `Pending` or `Blocked`. If a real incident is suspected, stop the exercise and follow the authorized owner's incident process; do not attempt to gather additional evidence beyond your authority. Do not interpret a missing status as disabled protection. Do not bypass a restriction to achieve an assessment score.

### 4.3 Scope charter template

Complete this charter before assessed work. Retain it privately; use roles and generic environment descriptions, not identifying details.

| Field | Learner entry |
|---|---|
| Project case ID | Invented label, e.g. `CASE-PROJECT-01` |
| Scenario and purpose | New fictional engineering scenario and reason for the assessment |
| Authorized environment | Paper, private synthetic workspace, optional approved device status views |
| Authorization and restrictions | Ownership/permission status; what is not allowed |
| Assets in scope | Fictional artifact, account roles, dummy credentials, logs, local service |
| Allowed operations | Paper reasoning, approved observations, synthetic creation/copy/restore/validation |
| Explicit exclusions | Live systems, real data, elevation, configuration changes, external networks |
| Stop rules and escalation | When to stop; responsible owner role and approved route |
| Tools available | Existing editor, file manager, digest tool or Python; no personal paths |
| Evidence handling | Private storage, minimized output, approved audience, retention and cleanup plan |
| Admission decision | Ready, conceptual/pending, revisit or blocked; date and reason |

## 5. Resources, working environment and time planning

Use paper or an existing private text editor for planning and diagrams. An ordinary file manager is adequate for creating and restoring synthetic files. For digest verification use an already available, approved SHA-256 utility or an existing Python 3 interpreter with its standard library. Python is optional, not a prerequisite to this module. Do not install a tool solely to meet a lab requirement. If no safe digest tool is available, record the relevant test as pending and seek an authorized alternative. A visible text comparison alone is not the required digest evidence.

| Environment | Suitable route | Constraint |
|---|---|---|
| Windows | Existing file manager/editor; approved existing digest utility or Python | No elevated PowerShell, security changes or recovery-key screens |
| macOS | Existing Finder/editor; approved existing digest utility or Python | Do not open settings if they may initiate a change or expose private information |
| Linux | Existing desktop file manager/editor or permitted familiar tools | No `sudo`, package installation, firewall modifications or permission bypasses |
| Restricted device or no device | Paper scenario and approved supervised alternative if available | Record real observations as restricted; practical execution pending until actually performed |

Keep the synthetic workspace separate from existing files, shared folders and automatically synchronized locations if possible and permitted. For example, plan the following logical layout; it is not a change to the curriculum repository:

```text
fresh private synthetic workspace (unique per attempt)
├── working/      fictional artifact, version changes here only
├── backup/       retained original version; protect from accidental edits
└── restore/      isolated restored copy; negative test changes only this copy
```

Keep a separate private learning record outside temporary directories so required sanitized evidence survives cleanup. If an automated temporary-directory fixture is used, do not place real data or necessary notes in it. Do not treat a same-device backup folder as physical-device redundancy.

The roadmap suggests 5–7 focused hours for the combined project, practice questions and final review. A possible allocation is 3–4.5 hours for project orientation/execution/evidence review and 2–2.5 hours for the subsequent questions and final mastery review. These are planning estimates, not assessment deadlines; adjust for understanding and safe access. Stop and resolve uncertainty rather than rushing through a risky step. No purchases or cloud costs are anticipated.

## 6. Project milestones and expected outcomes

The five milestones below preserve the roadmap's proposed sequence. Each milestone has a distinct output and review decision. This orientation describes the destination; detailed implementation belongs in the project file.

| Milestone | Work | Exit evidence |
|---:|---|---|
| 1 — Admission and scenario selection | Read the acceptance contract; define a new fictional scenario and scope; confirm safe tools and permissions. | Scope charter, scenario description, authorization and readiness decision. |
| 2 — Threat model and access-boundary assessment | Diagram components and flows; identify CIA risks; design a role matrix, credential response and relevant controls. | Threat model, risk register, access matrix and bounded credential reasoning. |
| 3 — Read-only control observations and synthetic exercise | Observe only allowed status labels or record restrictions; compare mechanisms, publisher trust and local-service boundaries using fictional cases. | Observation/unknown table, crypto/provenance comparison, suspicious-request decision and service boundary sketch. |
| 4 — Recovery and privacy tests, including negative cases | Plan and actually perform a fresh isolated synthetic restoration and a fresh log-minimization exercise when authorized. | Predicted/actual content and digest checks, damaged-copy rejection, sanitized records, negative-case results and limitations. |
| 5 — Evidence review, recommendations, limitations and independent explanation | Link findings to evidence; identify responsible owners and proposed checks; review privacy, completeness and cleanup; defend decisions without guided answers. | Consolidated private evidence dossier, prioritized findings, sign-off checklist, reflection and readiness outcome. |

```text
Milestone output -> check against acceptance contract
                            |
                 Is evidence adequate and safe?
                    /                     \
                  Yes                      No
                   |                        |
             Next milestone          Record gap / stop
                                            |
                             Authorized correction or pending
```

Do not begin the next practical milestone while an unresolved safety issue exists. A conceptual gap may require revisiting a lesson; a failed test requires a safe correction and fresh result rather than replacing the observed failure with the expected answer. Keep the record of the original attempt and the retest distinct.

### 6.1 What the integrated scenario must connect

Select a new fictional workstation case distinct from both laboratory examples. For example, imagine a local engineer preparing an invented evaluation artifact for a model review. The following diagram is illustrative, not a completed threat model or your required project solution.

```text
Fictional user / role
        |
        | account identity and permission boundary
        v
 Local application / process ---- local service boundary ---- hypothetical client
        |
        +---- working synthetic artifact ---- retained backup copy
        |                                           |
        |                                     isolated restore
        |
        +---- fabricated diagnostic event ---- minimized derivative
                                                  |
                                          approved audience only
```

The boundaries ask different questions: Who is acting? What may that role do? Where can the service be reached? What stored information is protected? Can the correct version be recovered? What can safely be shared? Your own model should include explicit assets and owners, indicate trust boundaries and describe both accidental and adversarial risks. A threat model predicts possible failures; it is not evidence that an attack has occurred.

## 7. Expected artifacts and evidence quality

The final project dossier consists of logical artifacts within existing private notes. Do not add directories or files to the curriculum tree to match this table. Do not submit raw device information. Review the acceptance contract for the exact requirements and scoring before starting.

| Logical artifact | Minimum purpose |
|---|---|
| Scope statement | Defines what is authorized, excluded, assumed and pending. |
| Data-flow diagram and risk register | Locates boundaries, identifies at least three CIA risks, owners, controls and residual risks. Cover loss, unauthorized modification, unsafe disclosure and network exposure in your reasoning where relevant. |
| Control status table | Distinguishes actual permitted observations from restricted or unknown values. |
| Access matrix | Documents fictional roles, resources, actions, and allow/deny reasoning, including a denied action. |
| Mock credential response | Compares MFA and recovery considerations; explains dummy credential revocation/replacement without performing it. |
| Cryptographic and provenance comparison | Selects relevant mechanisms, explains trust assumptions, distinguishes source authenticity from software safety. |
| Service boundary sketch | Explains loopback versus wildcard binding, filtering, forwarding and application authorization. |
| Restore evidence | Records original expected reference, new versions, independent restore location, content and digest equality, negative mismatch and retained-version preservation. |
| Redaction evidence | Documents approved fields and values, minimized derivatives, marker/negative checks and unchanged synthetic originals. |
| Findings and sign-off checklist | Links conclusions to evidence, owners, authorization, limitations, recommendations and review status. |

The project should reuse learned methods, not the laboratory's inputs, answers or execution output. Create a fresh scenario, new synthetic artifact contents and new log records. Repeating a successful guided fixture without meaningful independent reasoning does not demonstrate project mastery.

### 7.1 Evidence labels and status

Keep three separate attributes for each result:

| Attribute | Meaning and examples |
|---|---|
| Data/context | Fictional or synthetic, simulated system, supplied example, or authorized real observation. |
| Evidence method | Predicted, directly observed, actually executed, reproduced by a new run, inferred, or not observed. |
| Test status | Pass, Fail, Restricted/unknown, Pending, or Not applicable with justification. |

A synthetic test can be actually executed and pass. A hypothetical attack or paper access matrix can be evaluated as a conceptual exercise but cannot establish that a real system enforces the decision. A test result is not independently verified merely because the learner expects it or has run it once. Reproduction means repeating the method and recording the result; describe who performed it and whether an independent reviewer was involved.

Use one row per test or observation:

| Evidence ID | Objective | Expected | Actual | Method/context | Status | Limitation / next action |
|---|---|---|---|---|---|---|
| Fill | What is being checked? | Prediction before action | Actual result or not observed | e.g. executed synthetic | Pending until checked | What remains unproven? |

Record dates and relevant non-identifying tool details; never record live passwords, recovery keys, personal paths or raw outputs containing personal information. A hash of a real private file is not a required artifact. Retain only the synthetic hash evidence and authorized minimized status descriptions needed for the learning objective.

### 7.2 Interpreting recovery and privacy evidence

Suppose a fictional original file has digest `H1`, its working copy is changed and has digest `H2`, and the separate restored version again has `H1`. These are placeholders, not real calculated hashes. Actual verification requires computing a digest over the actual synthetic bytes and comparing against the recorded original reference. An altered disposable restored copy should differ from the original digest and be rejected. This verifies content-level recovery for that particular sample, not disaster recovery, permission preservation, complete application consistency or a production recovery-time target.

For log evidence, an approved event code may be retained but a fabricated token or free-text payload may not. An allowed field can still contain an unsafe value. Check the exact approved schema, required fields, types, permitted values and marker exclusion; record negative cases. If an export fails validation, withhold that export rather than deleting the original event. Preserve original synthetic inputs for comparison until authorized cleanup. Real evidence retention is governed by the owner and is outside this exercise.

## 8. Findings, prioritization and communication

A professional finding separates the state seen from possible impact and proposed action. Avoid claiming a root cause merely from a symptom. A restricted inspection is an evidence gap, not a confirmed vulnerability. A positive synthetic test does not remove unrelated risks.

| Field | Example (fictional or illustrative) |
|---|---|
| Finding ID | F01 |
| Observation | Backup scope could not be established within permitted status views. |
| Evidence / status | Restricted observation; link to corresponding project evidence ID. |
| Potential impact | The required artifact might not be covered by the real backup policy. |
| Confidence | Unknown real coverage; hypothesis, not a verified failure. |
| Recommendation | Ask the authorized owner to review backup scope and plan a verified restore. |
| Owner and permission | Device/backup owner; separate approval needed for real configuration or testing. |
| Verification method | Owner-approved evidence of backup scope and successful recovery of an appropriate sample. |
| Current disposition | Not remediated in this project. |

Prioritize findings according to potential impact, likelihood when supportable, urgency, evidence confidence and the responsible owner's policy. Use qualitative labels if helpful, and explain them. Do not infer a numeric probability from a single observation or treat a risk score as proof. A suspected real compromise or exposed real secret is a stop-and-escalate condition, regardless of the educational risk ranking. The project does not grant authority to carry out remediation.

Before sharing any approved evidence, ask: What is the purpose? Who is the intended recipient? Is each field needed? Could a retained value or combination reveal an identity or secret? Are there hidden details? Is there explicit permission to share? If in doubt, keep it private or withhold it. For this project, do not upload actual screenshots, raw logs or identifying system inventories. Use generic status labels and synthetic evidence only.

## 9. Review, acceptance and progression

Read the separate [project acceptance contract](project-acceptance-criteria.md) before execution. It defines the actual project scoring and mandatory safety and practical evidence gates. The module roadmap proposes a threshold of at least 85/100 plus successful safety and critical recovery, identity and privacy requirements. That number is an instructional target, not a security certification standard. This orientation does not create a second rubric or authorize changing the threshold. A score cannot override an unsafe activity or substitute for missing mandatory practical evidence.

Use the following checklist for planning and final self-review; the acceptance contract remains the scoring authority.

- [ ] Admission is documented and the acceptance criteria have been read.
- [ ] The project scenario, inputs and reasoning are new rather than copied from either lab.
- [ ] All scope restrictions, stop conditions and privacy rules have been observed.
- [ ] Every claim is linked to an appropriate evidence type; unknowns and limitations are explicit.
- [ ] Identity, access, secret protection, software trust and network boundaries are justified.
- [ ] The synthetic recovery evidence includes actual content and SHA-256 verification and negative mismatch detection.
- [ ] The synthetic privacy evidence includes actual minimized derivatives, approved value checks and rejection of unsafe cases.
- [ ] Findings and recommendations identify owners and required authorization without implementing remediation.
- [ ] Required evidence is complete, reviewed, minimized and retained privately; cleanup is documented.
- [ ] The learner can independently defend the reasoning and acknowledge remaining uncertainty.

If a check is not applicable under the approved scope, justify why; do not use `Not applicable` to conceal missing mandatory practical evidence. Restricted optional real-device observations may coexist with full synthetic evidence. If practical work cannot be executed safely, record conceptual completion and practical pending; do not declare full project acceptance or module mastery. Where a mentor reviews the dossier, share only approved synthetic/minimized information. If no mentor is available, label the review self-review, not independent sign-off.

### 9.1 Reflection and next steps

Prepare to answer: What was the most important asset? Which access decision reduced risk? What did your negative restore test establish? What did your privacy validation reject? What remains unknown about the real workstation? Which recommendation needs another owner's approval? Which observation would change your conclusion? Explain using your own scenario rather than memorized guided answers.

These habits transfer to software engineering, data pipelines, DevSecOps, MLOps, AI infrastructure and model-service reliability: protecting datasets and model artifacts, limiting workload authority, controlling credentials, verifying recoverability and reducing diagnostic data exposure. Production backup policies, cryptographic implementations, enterprise incident response and formal privacy assurance are later engineering topics, not requirements of this foundation project.

**Next scheduled file:** [project-acceptance-criteria.md](project-acceptance-criteria.md).

Read that contract before starting the [integrated project](01-perform-a-safe-workstation-security-and-backup-audit.md). Proceed only after the applicable safety and readiness gates are met.
