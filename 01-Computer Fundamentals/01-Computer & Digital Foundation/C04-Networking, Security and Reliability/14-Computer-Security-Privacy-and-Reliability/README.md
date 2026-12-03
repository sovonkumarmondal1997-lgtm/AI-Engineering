# Module 14 — Computer Security, Privacy and Reliability

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Current file:** `README.md`  
**Learning level:** Foundational — beginner  
**Suggested study time:** 22–32 focused hours for the entire module, adjusted to mastery.

## 1. Welcome and purpose

A computer that performs a calculation correctly is useful only if the right people can access it, its information remains trustworthy, and the system can be used and recovered when needed. Security, privacy and reliability are therefore engineering responsibilities, not merely settings to switch on.

This module introduces the defensive principles needed to work safely with a computer, data, accounts, applications and local services. You will learn to identify risks, select appropriate controls, understand their limitations, and collect evidence without damaging a system or exposing private information.

Imagine that an AI engineer keeps a dataset, a program and an API credential on a laptop. Accidentally sharing the dataset, modifying it without authorization, losing the credential or losing the laptop can each cause a different kind of harm. A secure design must address these possibilities together.

This is the module's orientation and navigation document. Read it before Lesson 01. It introduces the concepts and learning contract; the numbered lessons, labs and project develop them in detail.

## 2. Where this module fits

```text
01-Computer Fundamentals/
└── 01-Computer & Digital Foundation/
    └── C04-Networking, Security and Reliability/
        └── 14-Computer-Security-Privacy-and-Reliability/
            └── README.md
```

You are moving from understanding how computers execute programs, store information and communicate to understanding how those capabilities can be used safely.

### 2.1 Prerequisite knowledge

The following is a readiness guide, not a replacement for the stage's official dependency map.

| Earlier module | Knowledge to recall |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, software, user, device, data and service |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, data representation and hexadecimal notation |
| `06-Storage-Devices-and-Data-Persistence/` | Persistent storage, device failure and backup awareness |
| `08-Operating-Systems-and-Process-Management/` | Accounts, processes and operating system responsibilities |
| `10-Filesystems-Files-and-Data-Formats/` | Files, directories, paths, permissions and storage |
| `12-Programs-Languages-and-Runtime-Foundations/` | Executable programs, dependencies, process environments and configuration |
| `13-Computer-Networks-and-Internet-Fundamentals/` | IP addresses, ports, localhost, clients, servers and HTTPS |

Supporting knowledge from `05-Memory-Architecture-and-Hierarchy/`, `07-Motherboard-Buses-Devices-and-System-Boot/` and `09-Operating-System-Memory-Management/` helps explain data in use, boot trust and isolation. If already studied, `11-Terminal-Shell-and-Linux-Fundamentals/` helps with reading commands; command execution is not required for this orientation. Consult the relevant `00-Stage-0-Overview/` guidance for approved workspaces, learning order and evidence practices.

### 2.2 Readiness diagnostic

Answer in your own words before Lesson 01:

1. What is a file, and where does it persist after an application closes?
2. What is a process, and how is it different from a program saved on disk?
3. Why can two accounts have different access to the same file?
4. What are an IP address and a port? What does localhost refer to?
5. What is an environment variable? Why might an application read one?
6. What is a byte? How can a file change even if its name remains the same?
7. Sketch how a browser sends a request to a local service.
8. What happens to files stored only on a drive if that drive fails and cannot be recovered?

**Self-check:** You should be able to explain persistent storage, the distinction between a program and its running process, account-based access, addressing versus service endpoints, process configuration and byte-level data. Localhost identifies the local networking host context; a local service must also be listening for the browser to connect. If a failed drive contains the only recoverable copy, the files may be lost.

If any answer is unclear, revisit the corresponding prerequisite and try a new example. You do not need to know cryptography, cybersecurity tools or Python programming before beginning.

## 3. The foundational mental model

### 3.1 Security, privacy and reliability

| Concept | Beginner meaning | Example |
|---|---|---|
| Security | Managing the risk of unauthorized disclosure, change, access or disruption | Prevent an unauthorized user from modifying a dataset. |
| Privacy | Managing risks to people arising from how their information is collected, used, shared and retained | Share only necessary diagnostic details rather than a customer's entire record. |
| Reliability | The ability of a system to perform its required function under stated conditions over time | A program continues to produce correct results and its data can be recovered after a failure. |

These concepts overlap but are not interchangeable. A service can be available while disclosing private information. An encrypted file can be lost permanently. A system can have strong access restrictions but fail frequently.

### 3.2 The CIA triad

CIA stands for **confidentiality, integrity and availability**.

| Property | Question | Example of failure |
|---|---|---|
| Confidentiality | Is information disclosed only to authorized parties? | A private dataset becomes publicly visible. |
| Integrity | Is information protected against improper change or destruction? | A dataset's labels are changed without authorization. |
| Availability | Can authorized users access required information and services when needed? | A failed disk prevents the user from accessing the only copy. |

One event can affect more than one property. A destructive incident may damage both integrity and availability. A backup can help restore lost data but cannot reverse an unauthorized disclosure.

### 3.3 Risk-based reasoning

An **asset** is something worth protecting. A **threat** is a potential source or event of harm. A **vulnerability** is a weakness that can contribute to harm. A **risk** concerns the possibility and consequences of harm. A **control** is a measure used to reduce or manage risk. **Residual risk** is what remains after controls are applied.

For example, a synthetic training file is an asset. Accidental overwriting is a threat event; the absence of an independent recoverable copy is a weakness. The risk is loss of work. A protected versioned backup and a tested restore can reduce that risk; failures affecting both the original and backup can remain possible.

A threat model helps organize these questions:

```text
What are we protecting?
        |
        v
What could go wrong, and across which boundary?
        |
        v
What controls could reduce the risk?
        |
        v
How can we safely check the controls?
        |
        v
What risk or uncertainty remains?
```

You will learn the detailed method in Lesson 01.

### 3.4 How the controls fit into a computer system

The following is a conceptual model, not a diagram of a specific operating system.

```text
Network client
      |
      v
Network filtering / service binding
      |
      v
Application <---- Account authentication
      |                  |
      |          Authorization decision
      v                  |
Process and OS access checks
      |
      v
Filesystem ----> Stored data
                      |
              At-rest protection
                      |
        Controlled backup and restore

Across the system: software trust, safe secret handling,
privacy-aware logging, monitoring and recovery.
```

A firewall filters network traffic; it does not establish whether a person is allowed to read a particular record. Authentication checks identity claims; authorization decides permitted actions. Operating system and application checks constrain access at different layers. Encryption protects data under particular conditions; it is not a backup. Backup and restoration address recoverability. Logging can help investigate events, but logs must themselves be protected.

Using complementary controls is called **defense in depth**. It reduces dependence on a single protective mechanism, but does not eliminate all risk.

## 4. Learning objectives

By the end of this module, you should independently be able to:

- Explain CIA, threat modeling, trust boundaries, preventive and detective controls, recovery controls and residual risk.
- Distinguish identity, account, authentication, authorization, permissions and MFA; explain least privilege and administrative boundaries.
- Explain safe password and credential handling, secret leakage and the limits of environment variables.
- Select suitable concepts for corruption detection, confidentiality and authenticity; distinguish checksums, hashing, encryption, password hashing and signatures without implementing cryptographic algorithms.
- Explain at-rest protection, recovery-key custody, software updates, trusted downloads and the limits of package provenance.
- Recognize fictional phishing and unsafe files or commands; describe verification and authorized reporting.
- Explain local service exposure through binding, routing, filtering and authorization.
- Distinguish backups, snapshots, restore points and synchronization; verify a synthetic restoration and detect a changed copy.
- Produce sanitized synthetic diagnostic evidence and recognize privacy and reidentification risks.
- Perform a bounded, authorized workstation assessment without changing protection settings and report observations, limitations and appropriate next steps.

## 5. Complete module project tree

```text
14-Computer-Security-Privacy-and-Reliability/
├── 01-confidentiality-integrity-availability-and-threat-models.md
├── 02-accounts-authentication-authorization-and-mfa.md
├── 03-least-privilege-admin-root-and-access-boundaries.md
├── 04-password-managers-and-safe-credential-handling.md
├── 05-secrets-api-keys-environment-variables-and-leak-prevention.md
├── 06-hashing-checksums-encryption-and-digital-signatures.md
├── 07-disk-encryption-and-data-at-rest.md
├── 08-software-updates-trusted-downloads-and-package-provenance.md
├── 09-malware-phishing-and-untrusted-files-or-commands.md
├── 10-firewall-basics-and-safe-local-service-exposure.md
├── 11-backups-restore-points-and-recovery-verification.md
├── 12-personal-data-redaction-and-safe-sharing-of-logs.md
├── Labs/
│   ├── 01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-perform-a-safe-workstation-security-and-backup-audit.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

## 6. Learning sequence and topic map

Follow the sequence below rather than treating the filesystem display order as the study order. The project acceptance criteria must be read before undertaking the project.

### Phase A — Risk, identity and credential protection (5–7 hours)

| Lesson | Focus | Evidence to produce |
|---|---|---|
| [01 — CIA and threat models](01-confidentiality-integrity-availability-and-threat-models.md) | Assets, threats, weaknesses, boundaries, impact and controls | Synthetic threat model |
| [02 — Accounts, authentication, authorization and MFA](02-accounts-authentication-authorization-and-mfa.md) | Identity, factors, sessions, recovery and access decisions | Fictional login and access decision diagram |
| [03 — Least privilege, admin/root and access boundaries](03-least-privilege-admin-root-and-access-boundaries.md) | Ordinary versus elevated authority, minimum access | Role-resource-action matrix |
| [04 — Password managers and credential handling](04-password-managers-and-safe-credential-handling.md) | Unique passwords, vaults and safe recovery | Mock credential handling checklist |
| [05 — Secrets, API keys and environment variables](05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Secret lifecycle, leakage and revocation awareness | Dummy secret lifecycle and exposure map |

### Phase B — Cryptographic awareness, storage and software trust (5–7 hours)

| Lesson | Focus | Evidence to produce |
|---|---|---|
| [06 — Hashing, checksums, encryption and signatures](06-hashing-checksums-encryption-and-digital-signatures.md) | Different mechanisms, trust in keys and expected digests | Mechanism comparison and synthetic integrity example |
| [07 — Disk encryption and data at rest](07-disk-encryption-and-data-at-rest.md) | Offline storage protection, unlocked-system limitations and recovery | Data protection scenario comparison |
| [08 — Updates, trusted downloads and package provenance](08-software-updates-trusted-downloads-and-package-provenance.md) | Patching, origin, integrity and trust | Mock software verification checklist |
| [09 — Malware, phishing and untrusted files or commands](09-malware-phishing-and-untrusted-files-or-commands.md) | Social engineering, execution risk and defensive response | Fictional message and command safety assessment |

### Phase C — Network safety, recovery and privacy (4–6 hours)

| Lesson | Focus | Evidence to produce |
|---|---|---|
| [10 — Firewall basics and local service exposure](10-firewall-basics-and-safe-local-service-exposure.md) | Local versus broader binding, traffic filtering and application access | Local service boundary diagram |
| [11 — Backups, restore points and recovery verification](11-backups-restore-points-and-recovery-verification.md) | Versions, independent failure domains, RPO/RTO awareness, restore checks | Synthetic restore evidence |
| [12 — Personal data redaction and safe sharing of logs](12-personal-data-redaction-and-safe-sharing-of-logs.md) | Data minimization, sensitive fields, masking and linkage risks | Sanitized mock log and negative disclosure check |

### Phase D — Practical laboratories (3–5 hours)

1. [Labs/README.md](Labs/README.md): understand the laboratory scope, admission rules, resources and evidence requirements.
2. [Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md](Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md): work through the guided synthetic and read-only assessment.
3. [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md): repeat the workflow using a different scenario without copying the guided results.

### Phase E — Project and assessment (5–7 hours)

1. [Projects/README.md](Projects/README.md): understand the integrated project and milestones.
2. [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md): read the mandatory evidence, safety and assessment requirements before starting.
3. [Projects/01-perform-a-safe-workstation-security-and-backup-audit.md](Projects/01-perform-a-safe-workstation-security-and-backup-audit.md): carry out the original, bounded audit and synthetic verification project.
4. [practice-questions.md](practice-questions.md): answer independently and revisit weak areas.
5. [module-review-and-mastery-check.md](module-review-and-mastery-check.md): demonstrate integrated understanding, review evidence and remediate gaps.

Maintain [learning-notes.md](learning-notes.md) throughout all phases. The links identify the scheduled curriculum files; they become usable when those files are placed in their original paths. This README does not imply that their educational content has already been developed.

## 7. How to study each lesson

Use the following method:

1. Recall the prerequisites and identify what you do not understand yet.
2. Read the explanation and define the new terminology in your own words.
3. Trace the internal mechanism with a small diagram.
4. Predict the outcome of a worked example before reading its explanation.
5. Complete a guided demonstration within the approved safety boundary.
6. Solve a different example independently.
7. Answer the mastery questions without notes.
8. Record the result, limitations and any misconception in your learning journal.

Use only the necessary level of technical depth. For example, understand why a signature depends on a trusted verification key before studying advanced cryptographic protocols in later modules.

### 7.1 Orientation activity — identify risks on paper

**Purpose:** connect previous computer knowledge to the new module, without inspecting a real system.

**Scenario:** A fictional learner stores a synthetic text file on a laptop and uses a local application. The file contains invented values only.

| Event | Likely CIA impact | Possible control | Remaining limitation |
|---|---|---|---|
| The file is shared with the wrong person | Confidentiality | Limit sharing to authorized recipients | A recipient may already have copied it. |
| A different value is saved accidentally | Integrity | Versioning and a trusted integrity check | A digest alone does not establish author identity. |
| The drive becomes unreadable | Availability; possibly integrity | Independent protected backup and verified restoration | Recovery depends on a valid backup and access to it. |

Draw your own diagram containing the user, application, process, file, storage and backup. Replace one event with a different fictional incident and explain which control could reduce the risk. Identify a second control and why it cannot guarantee complete protection.

**Expected learning evidence:** a paper diagram and a short risk table. No real system inspection, network request, command or configuration change is required. The table above is an illustrative answer, not evidence about your workstation.

## 8. Mandatory practical safety contract

### 8.1 Before any laboratory or project

- Use only a personally owned or explicitly authorized device, with the permitted operations clearly established.
- Work in a new, private, synthetic workspace. Ensure files are not automatically shared through a public or organizational synchronization folder.
- Use ordinary user permissions. Do not elevate to administrator/root or request permission exceptions to finish a learning task.
- Use fictional credentials, names, logs and datasets. Never enter real passwords, API keys, tokens, SSH private keys, MFA recovery codes or disk recovery keys in a learning document or chat.
- Read the procedure before executing it; skip a step if you cannot establish that it is safe.
- Do not purchase equipment, subscriptions, cloud resources or software for this module.

### 8.2 Prohibited actions

Do not perform vulnerability scans, packet captures, external target testing, malware execution, suspicious link visits, credential dumps, real account changes or attempts to bypass access controls.

Do not change firewall rules, disable protections, enable or disable disk encryption, initiate operating system updates, install software, alter recovery settings or restart a device for the lab. Ordinary maintenance outside the lab must follow the device owner's authorized process; the lab restriction is not advice to neglect security updates.

Do not restore over actual files, delete real data or deliberately damage a computer. All modifications in exercises must be confined to newly created disposable synthetic files.

### 8.3 Stop conditions and safe alternatives

Stop if authorization is uncertain, a tool requests elevation, a dialog requests a key or real credential, a setting may change, or a step could disclose private data. Mark the check `Restricted / not observed`. Do not interpret an inaccessible setting as disabled.

If actual compromise is suspected, discontinue the exercise and use the device owner's authorized reporting and incident procedure. Do not investigate independently beyond the permitted scope.

| Available environment | Learning approach |
|---|---|
| Authorized Windows, macOS or Linux workstation | Use approved read-only observations in the later lab, plus synthetic activities. |
| Managed workstation with restrictions | Skip restricted observations; use the paper scenario and approved synthetic exercises. |
| No suitable device | Complete paper exercises or analyze supplied synthetic evidence; mark execution pending. |
| Existing Python 3 interpreter, if approved | Optional synthetic fixture in the later lab. No installation or programming prerequisite. |
| No interpreter | Use the later GUI restoration alternative; if a digest cannot be checked, record it as pending. |

Operating system editions, versions, permissions and policies differ. Do not assume a feature exists, is enabled or behaves identically across all platforms. No command-line activity is needed for this README.

## 9. Evidence and privacy rules

Evidence has two important dimensions: the environment or data being examined, and how a result was obtained. An actually executed synthetic test is real evidence of that synthetic test, not evidence of a real production environment.

| Classification | Meaning |
|---|---|
| Illustrative | Example designed to explain a concept |
| Expected | A prediction or required behavior, not yet checked |
| Synthetic | Invented data or artifacts used for safe testing |
| Simulated | A modeled scenario, rather than the real system |
| Supplied | Evidence provided by someone else, with known or unknown provenance |
| Observed | A status or behavior directly seen within the approved scope |
| Executed | A procedure actually run and its result recorded |
| Independently reproduced or verified | Repeated or checked separately using a stated method |
| Restricted, unknown or pending | Insufficient access or evidence for a conclusion |

Use a private record such as:

| Test | Expected | Actual | Environment/evidence type | Status | Limitation |
|---|---|---|---|---|---|
| Example: synthetic restore | Restored version equals original | Not yet performed | Synthetic; expected only | Pending | No result yet |
| Example: firewall status | Approved status visible | Not yet inspected | Real device; expected only | Pending | No effectiveness test |

Do not upload raw screenshots, raw logs, real identifiers, personal file paths or secret values. Use manually transcribed, minimal status labels and fictional identifiers. Sanitized output should be checked for both unexpected fields and identifying values. Removing a name does not necessarily make information anonymous.

A feature being available, a feature being configured, and a feature functioning effectively are separate claims. A visible encryption or firewall status does not prove that all data or network paths are protected.

## 10. Common misconceptions to avoid

| Misconception | Correct starting point |
|---|---|
| A successful login permits every action. | Authorization is a separate decision. |
| Two passwords make MFA. | Two knowledge secrets alone do not represent distinct factor types. |
| All MFA prevents phishing. | Resistance depends on the authentication method and its implementation. |
| Deleting an exposed credential removes its access. | Exposure may require authorized revocation or replacement. |
| A hash encrypts a file. | A hash produces a digest; encryption is a different operation. |
| Disk encryption protects every action on an unlocked system. | Processes with suitable permissions may still access readable data. |
| Signed software must be harmless. | Origin and integrity evidence do not guarantee safe behavior. |
| A firewall replaces application access checks. | Network filtering and resource authorization solve different problems. |
| A backup success message proves recovery. | Restore and verify the required data. |
| A same-device copy protects against loss of the device. | It shares the device failure domain. |
| A log without names is anonymous. | Other information can still identify or link people. |

The numbered lessons explain these distinctions in depth.

## 11. Practical project and mastery standard

The integrated project is a **safe workstation security and backup audit**. Its goal is to demonstrate risk reasoning and bounded evidence collection, not to certify or modify a workstation.

You will assemble a scope statement, data-flow diagram, threat model, access matrix, fictional secret response, cryptographic and provenance comparison, local service exposure diagram, synthetic restore results, privacy-safe evidence, and findings with responsible owners and authorization boundaries.

A passing practical demonstration requires the applicable positive and negative tests. For the synthetic restoration, show that the correct version and content can be recovered, then detect an intentional change made only to a disposable copy. Digest checks are limited to the byte-integrity question and require a trustworthy expected value. Same-device synthetic restoration is not proof of recovery from device loss.

For this roadmap, the proposed assessment targets are **85/100** on the project and **23/26** on the formative questions, with safety requirements and critical distinctions mandatory. The dedicated acceptance and mastery files specify the detailed rubrics. A numerical score cannot override a safety violation or missing mandatory practical evidence.

Before completing this module, confirm:

- [ ] I can explain all 12 lessons independently, using new examples.
- [ ] I have a learning note or explicit pending status for each original file path.
- [ ] I completed the guided and independent laboratory requirements, or identified specific unavailable evidence.
- [ ] I read and applied the project acceptance criteria before starting.
- [ ] I can explain which conclusions are supported by the restore and redaction evidence.
- [ ] I correctly distinguished observations, predictions, simulations and verified results.
- [ ] I met the applicable assessment and safety gates.
- [ ] I recorded remediation actions for weak or pending areas.

These are learner completion checks, not pre-completed results. If an item fails, revisit the related lesson, practice with a fresh synthetic case and reassess. Restricted observations may be omitted from real-device claims with justification; mandatory practical evidence that is missing remains pending.

## 12. Connection to your AI engineering journey

| Later learning area | Foundation carried forward |
|---|---|
| Virtualization and Linux fundamentals | Isolation, file access, permissions and safe system inspection |
| Python Programming & DSA | Secret-safe configuration, validation and error reporting |
| Data Engineering & Architecture | Data integrity, access boundaries, privacy-safe processing and recovery |
| DevOps and SRE | Trusted software delivery, safe credential handling, incident and restore evidence |
| Machine Learning Foundation and Specialization | Protection of datasets, models, evaluation records and artifacts |
| Backend & Distributed Systems | Authentication, authorization, network exposure and resilient service design |
| Full Stack AI Engineering | Browser and API trust boundaries and safe diagnostic evidence |
| Cloud AI Services for Enterprise | Identity, key custody, data protection and controlled access |
| Solution Engineering and Customer Delivery | Authorized customer assessments and evidence-based claims |
| AI Product & Business Strategy | Security and privacy risk in product decisions |
| Shipped Projects Portfolio | Reproducible, sanitized verification and honest release claims |
| Agentic Workflow Integration Supplement | Bounded agent authority, approval, trace privacy and safe recovery |

The later disciplines deepen these ideas. This module does not require penetration testing, malware development, cryptographic primitive implementation, enterprise security architecture, cloud IAM setup or production incident response. Those are outside its foundational scope.

## 13. Your next learning step

After reading this README, complete the readiness diagnostic and orientation paper activity. Keep the safety contract available for every later activity.

Begin the first theoretical lesson when ready:

[`01-confidentiality-integrity-availability-and-threat-models.md`](01-confidentiality-integrity-availability-and-threat-models.md)
