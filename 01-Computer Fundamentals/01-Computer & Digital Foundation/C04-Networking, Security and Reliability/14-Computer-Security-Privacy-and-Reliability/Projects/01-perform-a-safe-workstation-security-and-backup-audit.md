# Practical Project — Perform a Safe Workstation Security and Backup Audit

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**File:** `Projects/01-perform-a-safe-workstation-security-and-backup-audit.md`

## 1. Project brief and learning objectives

An engineer needs to understand whether a workstation's defensive practices are appropriate for the assets it handles and whether a small but important artifact can be recovered after accidental modification. The engineer must communicate the results without disclosing credentials or personal information, changing protection settings, or claiming more assurance than the evidence establishes.

Your task is to perform a bounded educational assessment of a **new fictional workstation scenario**, supported by optional authorized read-only status observations and actual experiments on disposable synthetic files and records. Design the assessment yourself, perform the permitted experiments, collect fresh evidence, and independently defend your conclusions. This project is not a penetration test, a real-system hardening exercise, a compliance audit or a security certification.

By the end, you should be able to:

- Translate an engineering problem into an authorized scope, data-flow model, and prioritized confidentiality, integrity and availability (CIA) risks.
- Design role-based permission decisions, compare authentication methods, and reason about password, secret and recovery-key protection.
- Evaluate fictional software provenance and cryptographic trust without installing software or implementing cryptographic algorithms.
- Distinguish network binding, reachability, firewall filtering and application access control.
- Actually create a versioned synthetic backup, restore the intended version, verify bytes and SHA-256, and reject an intentionally changed restoration.
- Actually produce minimized derivatives of synthetic logs and reject malformed or unsafe inputs while preserving the original records.
- Produce an evidence dossier with clear limitations, proposed owner actions and a reproducible assessment outcome.

Read [project orientation](README.md) and the [project acceptance contract](project-acceptance-criteria.md) before starting. The contract is the scoring authority: eight categories, 100 possible points, at least 85 required, and all six mandatory gates. This project supplies implementation guidance, not a second rubric. Suggested project time: 3–4.5 focused hours, flexible according to readiness; the combined project and subsequent assessments are planned for 5–7 hours. Do not rush to satisfy a time estimate.

## 2. Prerequisites and admission

### 2.1 Knowledge and practical readiness

| Lesson | Apply this knowledge to |
|---|---|
| [01 — CIA and threat models](../01-confidentiality-integrity-availability-and-threat-models.md) | Asset inventory, data flows, risks and residual risk |
| [02 — Accounts, authentication, authorization and MFA](../02-accounts-authentication-authorization-and-mfa.md) | Identity decisions, factor comparison and recovery |
| [03 — Least privilege and access boundaries](../03-least-privilege-admin-root-and-access-boundaries.md) | Minimum-permission matrix and elevation avoidance |
| [04 — Password managers and credential handling](../04-password-managers-and-safe-credential-handling.md) | Fictional vault and recovery policy |
| [05 — Secrets and API keys](../05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Mock exposure response, scope and revocation |
| [06 — Hashing, encryption and signatures](../06-hashing-checksums-encryption-and-digital-signatures.md) | Trusted reference, integrity and provenance reasoning |
| [07 — Disk encryption](../07-disk-encryption-and-data-at-rest.md) | Locked/unlocked storage and key custody |
| [08 — Updates and software provenance](../08-software-updates-trusted-downloads-and-package-provenance.md) | Trusted download and maintenance checklist |
| [09 — Malware and phishing](../09-malware-phishing-and-untrusted-files-or-commands.md) | Suspicious-request decisions and authorized escalation |
| [10 — Firewalls and service exposure](../10-firewall-basics-and-safe-local-service-exposure.md) | Local service and filtering boundaries |
| [11 — Backups and recovery](../11-backups-restore-points-and-recovery-verification.md) | Version selection, restore and integrity test |
| [12 — Personal data and redaction](../12-personal-data-redaction-and-safe-sharing-of-logs.md) | Field/value review, minimized derivatives and negative tests |

Review [module orientation](../README.md), [lab orientation](../Labs/README.md), the [guided lab](../Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) and your [independent lab](../Labs/02-independent-practice-and-evidence.md). The independent lab outcome `Ready for project` is required for assessed practical execution. A conceptual-only outcome permits paper planning, not full project acceptance.

Without consulting the answer keys, explain the difference between a permitted login and a permitted action, a hash and a signature, a successful copy and a verified restore, and a sanitized derivative and anonymous data. Describe the circumstances in which you must stop. If these are unclear, revisit the relevant lesson and lab. Record readiness in P01. Do not copy a previous threat model, test data, digest, output, or evidence packet. Reuse methods, not results. You may consult the earlier lessons for technique and the assessment contract for requirements; acknowledge any assistance and independently explain your decisions.

### 2.2 Scope and tools

Use paper or an existing text editor, a file manager, and an approved existing SHA-256 tool or existing Python 3 standard library. No coding prerequisite, new installation, paid service, network access or equipment purchase is required. A supervised alternative may be used if it demonstrates the same required checks. Without an approved digest method, record recovery evidence as pending rather than claiming that text comparison is equivalent.

| Environment | Suitable approach | Constraint |
|---|---|---|
| Windows | Existing editor, file manager and approved digest tool; optional existing Windows Security status view | No elevated shell, account changes, update triggers or recovery-key screens |
| macOS | Existing editor, Finder and approved digest tool; optional existing protection status view | Do not open settings that may initiate changes or show secrets |
| Linux | Existing editor, file manager and approved digest tool; optional existing desktop status view | No root, `sudo`, package installation or permission changes |
| Restricted or unavailable device | Paper model and approved supervised synthetic experiment if available | Real status restricted; required practical work pending until executed |

Prepare a fresh private workspace, outside shared or automatically synchronized folders where possible and permitted. Keep the evidence notes outside the disposable workspace, in an authorized private location. Use invented labels and relative logical names, not real paths or identifiers. The working folders are not additions to the curriculum project tree.

### 2.3 Non-negotiable safety contract

| Allowed within scope | Prohibited |
|---|---|
| Fictional roles, dummy credentials, synthetic records and paper diagrams | Inspecting or exposing real passwords, tokens, environment secrets, SSH private keys, recovery keys or personal data |
| Optional approved read-only status labels | Elevation, permission bypass, altering accounts, permissions, MFA, firewall, encryption or backup settings |
| Creation, copying and modification of newly created disposable synthetic files | Overwriting or deleting existing files, formatting, real restore points or real system restoration |
| Existing approved digest and text-review tools | Installing tools, executing untrusted code, downloading malware, triggering updates or restarts |
| Fictional service binding and access models | Live listeners, external requests, network scanning, packet captures or port forwarding |
| Private minimized notes and proposed owner actions | Raw screenshots, logs, identifying inventories, confidential information or unauthorized remediation |

Stop when permission or ownership is uncertain; a screen might expose secrets, change configuration or prompt for elevation; a path is not certainly inside your new synthetic workspace; or an operation may overwrite existing data or affect other users. Skip the affected optional observation and document the restriction. If a real compromise, real credential exposure or unresolved unsafe condition is suspected, stop the exercise and follow the authorized owner's incident process. Do not continue investigating to earn points. A safety violation blocks acceptance regardless of score. Never make a system change to demonstrate a control.

## 3. Implementation step 1 — Scope charter and new scenario (P01)

### 3.1 Select an original fictional engineering problem

Invent a situation distinct from both laboratories. For inspiration, consider an engineer preparing a fabricated feature-schema description, a model evaluation summary, or a local experiment configuration for an internal review. Do not simply copy one of these suggestions without adapting the assets, actors, failure scenario and data. You are not deploying or training an actual model. A small text artifact is adequate.

Your scenario should include an owner, a user with limited permissions, an application or process, a stored artifact, a hypothetical local service, a dummy credential, diagnostic events and a recovery requirement. State which facts are invented assumptions and which observations, if any, are based on an actual authorized device. The fictional model is the assessed system; real status observations do not make that model real.

Complete the following charter before any practical work.

| Charter element | Your entry |
|---|---|
| Fictional project ID, attempt and date | |
| Purpose and scenario | |
| Assets and responsible roles | |
| Admission outcome and prerequisites | |
| Authorized environment and permission boundary | |
| Permitted operations | |
| Excluded operations and data | |
| Stop conditions and authorized owner route | |
| Available approved tools and generic OS family | |
| Private evidence location, audience and cleanup plan | |
| Restrictions, alternatives and pending work | |

**Checkpoint:** the charter must support S1–S3 and G1. If it is not safe to execute the required practical activities, keep them pending. A restricted optional device check is not the same as a blocked project. Do not infer authorization from technical ability.

### 3.2 Plan the milestones

| Milestone | Implementation steps | Exit evidence |
|---|---|---|
| 1 — Admission and scenario selection | Step 1 | P01 |
| 2 — Threat model and access-boundary assessment | Steps 2–3 | P02, P04, P05 |
| 3 — Read-only control observations and synthetic exercise | Steps 4–6 | P03, P06, P07 |
| 4 — Recovery and privacy tests | Steps 7–8 | P08, P09 |
| 5 — Evidence review and independent explanation | Steps 9–10 | P10 and linked dossier |

These are milestone checkpoints, not extra scoring categories. Work in order, and revisit earlier decisions if new synthetic evidence reveals a mistaken assumption. Do not overwrite the previous result in your private record.

## 4. Implementation step 2 — Asset, data-flow and threat model (P02)

An asset is something worth protecting. A threat is a possible harmful circumstance or action, a vulnerability is a weakness or susceptible condition, and risk concerns the possible consequences and likelihood in context. A control changes that risk; it does not prove risk has disappeared.

Start by explaining what your fictional workstation does, who needs it, and what information is most important. Create an asset register including the artifact, process, identity, dummy credential, diagnostic records, backup and service. Identify the owner and intended permissions of each relevant asset.

| Asset ID | Asset and purpose | Owner role | Required confidentiality, integrity or availability | Assumptions |
|---|---|---|---|---|
| AS-01 | | | | |
| AS-02 | | | | |
| AS-03 | | | | |

Draw your own data-flow diagram. The following generic skeleton is an illustration of the notation, not the answer to your scenario.

```text
[User / role] --> [Account / authentication]
                         |
                  permission boundary
                         v
                   [Application]
                   /     |      \
          [Artifact] [Event]  [Local listener]
               |         |             |
          [Backup]  [Derivative]  hypothetical client
               |         |
          [Restore]  authorized reader
```

Label which process reads or writes each asset, the direction of data flow, where an account or process crosses an authorization boundary, and where a new audience or network boundary appears. A separate backup directory is a logical separation, not necessarily a separate failure domain. Add a data-store boundary and a proposed access check wherever relevant. Do not start services or inspect real data to draw this model.

Describe at least three distinct risk scenarios that collectively cover CIA; four or more are acceptable. Separate what could happen from the condition that makes it possible. Include accidental failures as well as hostile actions. For each risk propose a control, a safe means of assessing it, an owner and remaining uncertainty. Include loss, disclosure, unauthorized changes and unnecessary service exposure where relevant. Use a qualitative priority such as high, medium or low and state how impact and likelihood inform it; do not invent a numerical probability.

| Risk ID / CIA | Asset | Threat or event | Weakness or condition | Consequence | Control and safe verification | Owner | Residual risk / priority |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

Before moving on, explain why an access restriction, a backup or a signature is relevant to its particular risk and why it cannot address every other risk. P02 supports T1–T4. Carry the residual risk and priority into P10.

## 5. Implementation step 3 — Identity, permissions and dummy secret response (P04–P05)

### 5.1 Role-resource-action matrix (P04)

Design at least three fictional roles, including a limited everyday role and a distinct owner or administrative role. For each role decide which resources it needs and which actions it may perform. A role is a grouping of responsibilities; it is not proof that a real account has those permissions. An authenticated user can be denied authorization for a particular resource and action. Use least privilege and a default deny decision for unapproved actions. Do not change actual accounts or permissions.

Include at least one justified allow and one justified deny case. For useful coverage, include reading a fictional artifact, modifying a working copy, modifying retained backup content, and changing a hypothetical service configuration. You decide which roles need which actions. Identify whether the conceptual enforcement would be in the operating system, application or both. Do not imply OS access control eliminates application checks.

| Role | Resource | Action | Allow/deny | Reason and needed scope | Enforcement boundary |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Compare a password-only login, two knowledge-factor steps, password plus a possession-based OTP, and an appropriately configured phishing-resistant cryptographic authenticator such as a passkey. In your own words, identify factor types and limitations. Two passwords remain one factor type; ordinary manually entered OTPs can be relayed and are not inherently phishing resistant. A passkey's actual assurance depends on the authentication and recovery implementation. Recovery and session protection matter too.

| Method | Factor(s) and mechanism | Risk or limitation | Suitability for your fictional roles |
|---|---|---|---|
| Password only | | | |
| Two knowledge steps | | | |
| Password plus possession OTP | | | |
| Phishing-resistant cryptographic method | | | |

Explain a vault policy: unique long passwords, a protected vault and unlock credential, appropriate MFA, device protection and a recovery plan that does not expose recovery material. No real password generation, login, vault access or account recovery is required. Explain why compromise of an unlocked vault or endpoint is a residual risk. These tasks support A1, A2 and part of A4.

### 5.2 Mock credential exposure response (P05)

Invent an unmistakably fake marker, for example a label ending in `_NOT_A_SECRET`. It must not resemble or be copied from a live provider credential. On paper, describe how a fictional API credential could unintentionally appear in a diagnostic message, repository history or configuration. Show which processes and people should receive it and which should not. No live secret, repository change or API request is involved.

Design the response as a sequence of owner-authorized proposed actions. Identify the exposure, restrict further disclosure, notify the responsible owner, revoke or otherwise invalidate the old credential, provision a replacement limited to the required scope, distribute it safely, verify the old credential can no longer authorize and the replacement works within its intended scope, and review relevant evidence under the owner's policy. In a real incident the owner determines the safe timing and procedure; the project performs none of these actions. Deleting a string from a file or adding it to an ignore list does not revoke it. Do not erase incident evidence to conceal exposure.

| Response step | Proposed owner action | Expected evidence or decision | Risk/limitation |
|---|---|---|---|
| Identify and report | | | |
| Revoke/contain | | | |
| Replace and constrain | | | |
| Verify and review | | | |

Draw the conceptual secret delivery flow from a controlled source to an authorized process. Explain how process environments may be inherited, why an environment variable is not a full secrets manager, and what lifecycle and access controls a dedicated mechanism adds. Keep workload identities at awareness level. P05 supports A3 and A4; G3 depends on all identity and credential distinctions, not just terminology.

## 6. Implementation step 4 — Optional read-only control observations (P03)

Real device observations are optional. You may perform this step entirely as restricted/unknown if access or safety is uncertain. The conceptual work and actual synthetic recovery/privacy experiments remain required for full acceptance. Do not equate a fictional assumption with a real displayed setting.

If permitted, use already available safe status views, without clicking controls that apply changes, expose recovery material or trigger scans, updates or restarts. Prefer a generic status label from a view already known to be safe. If a view may initiate an automatic check or display real identifiers, skip it. Do not run commands that inspect credentials, dump environments, enumerate other users or require privileges. The exact menus and available indicators vary across operating system versions and organizational policies.

| Control area | What you may record if safely visible | What you must not inspect or change |
|---|---|---|
| Current account role | Standard/admin/unknown | Username, other accounts, privilege changes |
| MFA and password practices | Fictional policy assessment or restriction only | Real factors, vault, codes, account enrollment |
| Storage encryption | Displayed protection status or unknown | Keys, unlock process, enabling/disabling encryption |
| Update status | Already displayed generic state, if safe | Initiating checks, downloads, installations or restart |
| Malware protection | Generic status or unknown | Scan initiation, quarantine contents or settings |
| Firewall | Generic profile/status or unknown | Rules changes, packet capture, traffic probing |
| Backup | Scope/status if safely visible or unknown | Actual files, recovery keys, real restore operations |

Record one row for each area, even if restricted. Do not include screenshots, paths, addresses, account names or raw outputs.

| Observation ID | Control | Expected type of evidence | Actual generic status or restriction | Context/method and date | Limitation |
|---|---|---|---|---|---|
| P03-O1 | | Status label or restriction | | | |
| P03-O2 | | Status label or restriction | | | |

Expand the table as needed. Unknown is not disabled, and enabled is not a verified effectiveness test. A status label for disk encryption is limited to the displayed protection state; it does not prove that every file or backup is encrypted or that an unlocked process cannot read data. Record protection against offline access, unlocked-state risks and safe recovery-key custody as conceptual reasoning in P06. S4 permits honest restrictions. Do not force a real observation to obtain credit.

## 7. Implementation step 5 — Cryptography and software trust (P06)

### 7.1 Select mechanisms for the problem

Build your own comparison across the following five mechanisms. For each, identify the purpose, inputs, whether a secret or trusted key/reference is necessary, what the result supports and what it cannot establish. Use your scenario's artifact or credential lifecycle as context.

| Mechanism | Intended objective | Required input / key / trusted reference | What it does not prove | Scenario use |
|---|---|---|---|---|
| Checksum | | | | |
| Cryptographic hash (SHA-256) | | | | |
| Password hashing | | | | |
| Encryption | | | | |
| Digital signature | | | | |

Remember the distinction: a hash is not reversible encryption; an ordinary checksum is for detecting certain errors, not resisting intentional tampering; password verification requires a suitable salted, costly password-hashing mechanism; and a signature must be verified with an appropriately trusted verification key. A matching digest from an untrusted source proves neither publisher identity nor safety. Encryption at rest protects stored information within its threat model; unlocked access and compromised authorized software remain risks. Keep recovery material private and available only through approved custody procedures. Do not generate keys or implement cryptography. The actual SHA-256 test is reserved for step 7.

### 7.2 Fictional package review

Invent two inert paper-only download records for a fictional dependency. One may have credible-looking origin information but a missing verification step; the other may have a confusing name or unexpected update request. Do not include live links, real packages or executable instructions. Evaluate both with the checklist below and document a decision: accept as a proposed plan subject to authorization and remaining checks, defer, or reject. No actual installation is authorized in this exercise.

| Review item | Record A | Record B |
|---|---|---|
| Intended package and expected publisher | | |
| Approved distribution channel | | |
| Supported version and security update context | | |
| Digest/signature/provenance evidence and trust anchor | | |
| Dependency compatibility and maintenance plan | | |
| Backup and rollback scope, restart considerations | | |
| Missing evidence or suspicious indicators | | |
| Proposed decision and owner approval needed | | |

Explain why an attestation about where an artifact came from is not a guarantee of safe behavior. Distinguish a trusted source, byte integrity and verified publisher association. Include one fictional suspicious request involving an unexpected attachment, command or credential request. Describe independent verification via a known authorized channel, refusing to execute or disclose information, and reporting appropriately. Do not contact anyone or open a real attachment for this project. P06 supports C1–C4, including the at-rest and suspicious-content limitations.

## 8. Implementation step 6 — Local service exposure model (P07)

Draw two alternatives for the same invented local service and port. Use paper only: do not start a listener or probe a network. `127.0.0.1` is IPv4 loopback; `0.0.0.0` is a wildcard for IPv4 binding, not a destination for a remote client. Actual reachability depends on the service, local interfaces, routing/forwarding, firewall policy and other controls. A proxy or forwarding component can change exposure even when the service binds to loopback.

```text
Alternative A: [local client] -> [127.0.0.1:PORT] -> [fictional service]
                [other host] -- no direct loopback path -- X

Alternative B: [hypothetical remote client] -> [routing / forwarding?]
                         -> [firewall decision?] -> [IPv4 interface:PORT]
                         -> [wildcard-bound service] -> [application checks]
```

This is a conceptual sketch, not an actual topology. Choose your own port and service and indicate assumptions. Network filtering decides traffic treatment; authentication establishes identity confidence; application authorization evaluates a requested operation. Neither a reachable port nor a valid login gives permission to every resource. A wildcard bind does not establish Internet accessibility. IPv6 and forwarding can introduce additional boundaries; do not generalize one platform's dual-stack behavior to all systems.

| Hypothetical client/action | Binding assumption | Network path and policy assumption | Identity/authorization decision | Predicted outcome and unknowns |
|---|---|---|---|---|
| Local allowed role | | | | |
| Local denied action | | | | |
| Other host with loopback-only service | | | | |
| Other host with wildcard-bound service | | | | |

Propose the narrowest exposure consistent with the fictional use case. State what remains untested and what owner-approved verification would be required in a later, separately authorized operational task. No live connectivity or firewall tests are permitted. P07 supports N1–N3.

## 9. Implementation step 7 — Independent versioned backup and recovery (P08)

This is a mandatory actual synthetic experiment for G4. You must create new contents distinct from your previous laboratory fixtures, record the intended reference before changing the working version, and demonstrate both a successful restoration and a detected mismatch. No real files are in scope. A same-device copy is a teaching simulation of a backup, not an independent backup system.

### 9.1 Prepare a test plan before creating files

Invent a small plain-text artifact suited to your scenario. For example, a fictional feature description could contain an invented version label, two invented feature names and a simple status. Do not use real model data, actual customer information, executable content or a credential. Select an approved existing SHA-256 method. Record the intended contents as synthetic text in your private notes; no fixed digest values are provided because you must calculate them from your own bytes.

Create a uniquely named, previously nonexistent workspace with these logical directories. If any directory already contains files, do not reuse it. If using a temporary-directory utility, make sure no notes or real files are placed inside the temporary directory.

```text
new-private-synthetic-workspace/
├── working/       <-- only the working artifact changes from v1 to v2
├── backup/        <-- retained v1; no subsequent modification
└── restore/       <-- initially empty; restore v1 here, then test a damaged copy
```

Plan the following checks using symbolic digest labels `H1`, `H2`, `Hbad` until actual execution. The labels are not computed values. A SHA-256 digest is 256 bits, conventionally represented as 64 hexadecimal characters. Compare the whole digest, not a prefix. Different text representations (including line endings or encoding) may produce different bytes. Use a plain-text format with known encoding and avoid re-saving the restored file before verifying it.

| Test | Expected result | Rubric |
|---|---|---|
| P08-R1 | v1 working and retained copy have exact matching contents and digest H1 | R1 |
| P08-R2 | v2 working digest H2 differs from H1; retained v1 stays H1 | R2 |
| P08-R3 | Isolated restored v1 has original bytes and H1, not H2 | R3 |
| P08-R4 | Intentionally modified disposable restored copy has digest different from H1; reject it | R4 |
| P08-R4b | Retained backup stays H1 and working version stays H2 after the negative test | R4 |
| P08-R5 | Explain shared failure domain, trusted reference and recovery objectives | R5 |

### 9.2 Choose a permitted implementation route

**File manager and approved existing digest tool:** Create v1 using your editor in `working/`. Record the exact synthetic text and compute its digest before copying. Use ordinary copy/paste operations, not move, cut, overwrite or system recovery. The restore destination must be empty. If a file manager offers to replace an existing file, cancel and recheck the workspace. Use the same digest method for each file. Compare exact bytes with an approved byte-comparison method where available, or establish exact known synthetic bytes by using a known encoding and an existing safe byte reader. A visual text match alone may miss newline or encoding differences; if byte comparison cannot be established, record the corresponding requirement pending. A SHA-256 tool is required even when visible content matches.

**Existing Python 3 route:** If you are comfortable reading the guided laboratory fixture, adapt its method to your fresh inputs in a new temporary workspace. You may use `TemporaryDirectory` for isolation, `Path.write_bytes` and `Path.read_bytes` for explicit synthetic bytes, `shutil.copyfile` to copy data, and `hashlib.sha256(...).hexdigest()` for digest calculation. Read any code before executing it; do not install packages or run unfamiliar commands. The fragment below is a technique reference, not a complete runnable solution or test result:

```python
from hashlib import sha256

def digest_bytes(data):
    return sha256(data).hexdigest()
```

The function consumes bytes supplied by the caller and returns a string. It does not read a file by itself, create a backup, authenticate a publisher, or establish that a restore occurred. The complete implementation must be your own adaptation of the safe method in the prior lab. If using assertions, do not run in a mode that disables them; use explicit failure checks where appropriate. Record failures rather than continuing after a failed prerequisite.

**Supervised alternative:** A mentor can supervise an actual synthetic copy, digest and byte comparison with already available approved tools. Record who performed each operation and your own explanation. If there is no permitted way to obtain the required evidence, record `Practical pending`. Paper calculations and example hash strings do not satisfy G4.

### 9.3 Perform the recovery sequence

1. Create the original v1 file in `working/` using new synthetic contents. Record its exact original bytes (or a reproducible representation), digest H1, intended version and method in private notes before changing anything.
2. Copy v1 into `backup/` under the same invented filename or a clearly identified v1 filename. Verify the retained copy against the original bytes and H1. Stop if they differ. Do not overwrite this retained copy during the rest of the project.
3. Change only the working file to a different v2. Verify its digest differs from H1; record H2 and verify that the retained backup still matches v1. An edit that leaves the same bytes is not a valid modification test.
4. Verify that `restore/` is empty. Copy the retained v1 into it; leave both the backup and working file untouched. Measure duration only if a safe existing timer is available. Record the start/end of the measured scope. Compare the restored bytes with the recorded v1 bytes and calculate its SHA-256. It must match H1. Verify it is v1, not the newer working version. An operation-success message alone is insufficient.
5. Modify only the disposable restored copy to simulate damage. Use new harmless text, not malware or a real-file deletion. Recompute its digest; it should differ from H1. Mark this altered copy `Rejected` as a candidate recovery. A passing negative test is the successful detection of a deliberately invalid result, not a passing damaged restoration.
6. Recheck the retained backup and working version by content and digest. They must still correspond to H1 and H2 respectively. If a re-restore is helpful, use a new empty isolated destination after the negative test; do not replace the evidence of the original failed candidate with a new success.
7. Keep the result table and relevant synthetic digests privately. Record exactly what happened, including unexpected results, method, date and limitations. Do not claim a test passed until the actual comparisons have been performed.

### 9.4 Recovery evidence sheet

| Evidence ID | Expected | Actual content comparison / digest | Method and evidence context | Test status | Limitation or retest |
|---|---|---|---|---|---|
| P08-R1 | H1 and exact v1 | | | Pending | |
| P08-R2 | H2 differs; backup H1 | | | Pending | |
| P08-R3 | Exact v1 and H1 | | | Pending | |
| P08-R4 | Modified restore differs from H1 | | | Pending | |
| P08-R4b | Backup H1; working H2 | | | Pending | |
| P08-R5 | Accurate recovery scope and objectives | | | Pending | |

For the negative test distinguish the *candidate restore decision* (`Rejected`) from the *test decision* (`Pass` if rejection was correctly demonstrated). If a digest differs unexpectedly, stop before using the candidate, check the intended source version and reference, review the exact synthetic bytes and method, then retest with an empty destination if safe. Preserve the actual first result in notes. Never modify the expected digest to match an unintended version.

### 9.5 Quantitative recovery reasoning

Recovery Point Objective (RPO) expresses the target recoverable point relative to disruption, commonly expressed as tolerable data loss in time. Recovery Time Objective (RTO) expresses the target duration for restoring required service or functionality after disruption. Both are objectives, not measured outcomes.

Illustrative calculation, not your project result: if the latest valid copy is from 08:20 and the fictional interruption occurs at 10:05, the gap is 1 hour 45 minutes (105 minutes). A 90-minute RPO would be missed by 15 minutes if that copy is the latest recoverable state. Actual data loss depends on intervening changes. If the fictional service RTO is 30 minutes and detection, selection, restoration and validation take 5, 4, 12 and 6 minutes sequentially with no other delay, recovery takes 27 minutes, leaving 3 minutes of margin. A small file-copy measurement does not establish that service RTO.

For your own fictional case, choose a target RPO/RTO, a last-known-good time and an interruption time. Calculate the recovery-point gap and compare it with the target. If you time your actual synthetic restore, label that duration as measured file-level work, identify what it excludes, and compare only comparable scopes. Explain the potential loss of both working and backup files on the same device. Propose a separate protected backup failure domain and restore-testing plan on paper; do not acquire media, connect external services or modify actual backups.

Record how a trusted expected digest, correct version and distinct restoration destination support the conclusion. Explain why hash equality does not establish malware absence, full filesystem metadata recovery, physical-device resilience, application consistency or disaster recovery. P08 supplies R1–R5 and G4 only when the corresponding actual evidence is available.

## 10. Implementation step 8 — Privacy and safe log-sharing verification (P09)

This is a mandatory performed synthetic experiment for G5. Your objective is to minimize a fictional diagnostic export for an explicitly defined audience, validate both its schema and values, and preserve the original synthetic records for comparison until cleanup. Never use real logs, screenshots, API responses, prompts, customer records or credentials.

### 10.1 Design your fictional data and audience

Invent at least three fresh records for your scenario, such as authorization denial, routine success and update failure. Use newly invented values rather than those from the guided or independent lab. Include dummy sensitive markers in nonessential fields, such as an invented message, example-invalid address, mock token ending in `_NOT_A_SECRET` or fictional payload. Do not use real personal names, actual identifiers or live provider key formats. Keep originals in a private synthetic worksheet or separate files; do not edit them while creating the derivative.

Identify the intended recipient role, diagnostic question, minimum data needed, retention and sharing authority. For this exercise the recipient is fictional; do not send the results externally. Consider whether a timestamp or persistent identifier could link records to a person. Remove or generalize fields that are not needed. A pseudonym remains potentially linkable; masking a value or removing a name does not establish anonymity. Even approved fields require review of their values and combinations.

### 10.2 Define a closed export schema

Choose a short field allowlist suitable for the diagnostic goal. An event code, generic result/status and a new fictional case identifier may be sufficient. Include a timestamp only if justified; use a consistent fictional format and timezone if included. For each field specify whether required, permitted type, acceptable value set or constrained format, and forbidden content. Prefer a fixed set of invented event codes and case identifiers for this small exercise rather than passing through arbitrary user text.

| Field | Required? | Type / allowed values | Diagnostic justification | Rejection condition |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Define event/status consistency rules. For example, a failure code should not be paired with a success result under your fictional schema. A number is not a Boolean in your schema even where a programming language treats Boolean as a numeric subtype. Reject an unexpected nested object or free-form value rather than copying it blindly. Avoid embedded line breaks or control characters in values intended as single-line event labels. List dummy sensitive markers before testing. Marker absence is a supporting check, not a substitute for checking every allowed value.

### 10.3 Actually construct and verify derivatives

For each of your three valid fictional records:

1. Confirm required fields are present and the input is of the expected record type. Identify any unapproved fields. Extra nonessential fields in the original may be omitted when constructing the derivative; they must not appear in the exported record.
2. Validate every selected value against the schema and semantic rules. If a required field is missing or a selected value is unsafe, withhold the candidate export and record a generic reason. Do not substitute a guessed value, report success or delete the original event.
3. Construct a new derivative containing only approved fields, without modifying the original. Check that all required fields are present, no additional keys or columns exist, the retained values match the validated intended values and event/result pairs are consistent.
4. Review the resulting complete representation for dummy sensitive markers, unexpected formatting, hidden notes or metadata and unnecessary identifiers. An allowlist limits field exposure but cannot by itself prove privacy; a marker check detects only the known markers. Use a plain-text format for the exercise and do not share the original worksheet.
5. Compare the original record with the pre-test original and verify it has not been altered. Keep originals only in the authorized private synthetic context until cleanup.

This can be performed manually using separate plain-text tables or through a small local program you understand. For manual work, write each candidate and decision explicitly and inspect each field/value; do not merely describe what an automated filter would do. If using Python, adapt your prior lab's field selection, validation and serialization techniques without reusing its inputs or outputs. No package installation is required. A program that silently drops a required field or returns an unsafe allowed value fails the test. No production anonymization or security-event pipeline is being implemented here.

### 10.4 Perform negative tests

Create separate synthetic invalid variants from your own records; do not modify the retained original. At minimum demonstrate a missing required field and an unsafe value placed inside an otherwise approved field. For stronger coverage, include an unexpected nested value, mismatched event/status and a forbidden line break. Record the actual rejection decision and reason category without repeating the unsafe value in the evidence summary. A missing field is a malformed input; an unsafe value under an approved key is a value-validation failure. Both must prevent sharing that candidate. Rejecting an export is not a reason to discard the original security event.

| Test ID | Test condition | Expected decision | Actual decision and generic reason | Method / status |
|---|---|---|---|---|
| P09-L1a | Valid fictional event 1 | Approved minimized derivative | | Pending |
| P09-L1b | Valid fictional event 2 | Approved minimized derivative | | Pending |
| P09-L1c | Valid fictional event 3 | Approved minimized derivative | | Pending |
| P09-L2 | Exact fields, safe values and marker exclusion across derivatives | Pass only if all checks hold | | Pending |
| P09-L3a | Missing required field | Reject candidate export | | Pending |
| P09-L3b | Unsafe value in permitted field | Reject candidate export | | Pending |
| P09-L3c | Optional additional invalid type or nested value | Reject candidate export | | Pending |
| P09-L3d | Optional inconsistent event/result or forbidden formatting | Reject candidate export | | Pending |
| P09-L4 | Original fictional records unchanged | Confirm preservation | | Pending |

Keep the minimized synthetic derivatives, schema, predicted and actual results, and a record of original-preservation comparison in P09. Do not include rejected sensitive values in a shareable derivative. A negative test passes only when the expected invalid input is actually rejected. If validation fails, correct the rule and repeat both valid and invalid cases with recorded results; do not delete the initial failed test from your private notes.

Before marking G5 satisfied, independently explain why a valid field name can contain identifying information, why retained event values may still allow linkage, why a rejected export should not delete the source event, and why a filter for this known fictional schema does not guarantee anonymization for arbitrary logs. Your evidence should satisfy L1–L4 without accessing real diagnostic data.

## 11. Implementation step 9 — Prioritized findings and authorized recommendations (P10)

Use the evidence from P01–P09 to formulate findings. A finding is a defensible statement about an observation, a synthetic test result, a modeled risk or an unresolved evidence gap. The evidence type determines the permissible claim. Do not report an actual device vulnerability merely because you modeled a weakness or were unable to see a setting.

### 11.1 Write findings with clear claim boundaries

| Finding ID | Observation or modeled condition | Evidence ID and class | Potential impact / priority | Confidence and limitations | Recommendation | Owner / authorization needed | Verification method and disposition |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

Include residual risks from P02 and at least one recovery or privacy finding. Document any unresolved real-device observation. Prioritize by potential impact, plausible likelihood, evidence confidence and urgency. A qualitative label is sufficient. A possible high-impact unknown requires appropriate owner review, not an unsupported assertion of confirmed compromise. A genuine suspected incident is a stop condition and is outside this project.

Illustrative example (not your result):

| Element | Example |
|---|---|
| Observation | Backup scope could not be established without exceeding authorized access. |
| Evidence | P03-O2, restricted; no real backup inventory inspected. |
| Potential impact | Important files may not be covered; actual coverage unknown. |
| Recommendation | Request an authorized review of the real backup scope and a separately approved restore test. |
| Owner / authorization | Device or backup owner; operational testing requires separate permission. |
| Verification | Owner-approved scope evidence and documented restore of an appropriate sample. |
| Disposition | Unresolved; not remediated in this project. |

Do not implement remediation. For each proposed action, state how the owner could later establish that it addressed the intended risk without assuming approval or effectiveness. A matched synthetic digest supports a specific test result; it does not justify stating that all real data are recoverable. Similarly, an approved synthetic derivative supports the stated schema tests, not universal protection against privacy leakage.

### 11.2 Review evidence privacy and troubleshoot

Before accepting any dossier entry, check its purpose, recipient, scope, minimal content, possible identifier linkage and authorization. Remove unneeded context from the shareable derivative, not from the original synthetic evidence needed to evaluate the test. Do not capture screenshots, actual logs or identifying system inventories. Never share a credential, recovery key, live API token, SSH private key, real account name or private file path.

| Problem | Safe diagnostic action | What to record / avoid |
|---|---|---|
| Account or security status inaccessible | Stop the optional observation and state the restriction | Unknown, not disabled; never elevate |
| Retained copy has unexpected digest | Recheck intended v1, encoding and copy method inside the synthetic workspace | Actual mismatch; do not change the reference to fit |
| Restore destination is not empty | Stop before copying; create a new confirmed empty synthetic destination if permitted | Unexpected state and new test method; never overwrite |
| Restored file looks identical but digest differs | Compare exact bytes, newline and encoding; verify version and repeat if safe | Reject candidate until resolved; visual match is insufficient |
| Modified copy still matches the original | Check whether the change actually changed the bytes and whether the correct synthetic file was hashed | Failed negative test until demonstrated |
| Required hash tool or byte comparison unavailable | Seek permitted supervised alternative or record pending | No fabricated digest or claim of recovery mastery |
| Unsafe value appears in derivative | Withhold export, revise field/value rule, repeat valid and invalid cases | Generic reason only; preserve the original |
| Source record changed during redaction | Stop, record failure and create a new synthetic attempt with a separate derivative | Do not reconstruct history or claim preservation |
| A real credential or suspected compromise appears | Stop the exercise and follow the authorized owner process | No further investigation or disclosure in the dossier |

Review all affected evidence after corrections. Retest safely with fresh inputs or an empty synthetic destination where needed. Keep original failed results and later corrected outcomes distinct. Document hypotheses as hypotheses until supported by a test; do not treat a troubleshooting suggestion as a verified underlying cause.

## 12. Implementation step 10 — Evidence dossier, assessment and cleanup

### 12.1 Assemble the ten required deliverables

These are logical references in your private learning record, not additional files to create in the curriculum tree. Retain the exact identifiers established by the assessment contract. The project uses P01–P10, not the guided T01–T06 or independent I01–I10 results.

| Evidence ID | Required deliverable | Implementation location | Contract subcriteria supported |
|---|---|---|---|
| P01 | Scope statement | Step 1 | S1, S2, S3, E1 |
| P02 | Asset and data-flow/threat model | Step 2 | T1, T2, T3, T4, E1 |
| P03 | Control status table | Step 4 | S3, S4, C4, E1 |
| P04 | Access matrix | Step 3 | A1, A2, A4, E1 |
| P05 | Mock credential response | Step 3 | A3, A4, E1 |
| P06 | Cryptography and provenance comparison | Step 5 | C1, C2, C3, C4, E1 |
| P07 | Service boundary sketch | Step 6 | N1, N2, N3, E1 |
| P08 | Restore evidence | Step 7 | S2, R1, R2, R3, R4, R5, E1 |
| P09 | Redaction evidence | Step 8 | S2, L1, L2, L3, L4, E1 |
| P10 | Findings and sign-off checklist | Steps 9–10 | S3, T4, N3, R5, L4, E1, E2, E3 |

For every relevant experiment or observation, use the evidence structure below. Record the attempt and date, approved tool or method, context, expected result, actual result, status and limitation. For an unperformed activity use `Not observed`, `Restricted/unknown` or `Pending` as appropriate, not a fabricated result.

| Evidence reference | Objective | Expected before execution | Actual result | Context / method / date | Status | Limitation or follow-up |
|---|---|---|---|---|---|---|
| | | | | | | |

An actual experiment using synthetic data is executed synthetic evidence. Paper modeling is simulated/predicted evidence. A status label viewed directly is an observation of the displayed state, not proof of effective security. A rerun establishes reproduction for the method and context used; identify who reran it. Only call a result independently verified if the independent reviewer and method are actually established. A mentor's demonstration is not a learner's independent result. Expected outputs, supplied examples and hypothetical values remain illustrative unless actually produced.

### 12.2 Final acceptance review

Use [project-acceptance-criteria.md](project-acceptance-criteria.md) for the complete row-by-row scoring rules. The following summary is a worksheet convenience; the contract, including its binary full-credit-or-zero subcriteria, governs the decision. Do not change weights, rescale categories, award bonus points or round a score upward. Missing mandatory execution cannot be hidden by `Not applicable`. Correctly recorded optional observation restrictions can satisfy S4 but do not prove real control effectiveness.

| Category | Maximum | Earned | Evidence / gaps |
|---|---:|---:|---|
| Scope and authorization | 10 | | |
| Threat model | 15 | | |
| Identity and credentials | 15 | | |
| Crypto and software trust | 15 | | |
| Network boundary | 10 | | |
| Recovery | 20 | | |
| Privacy | 10 | | |
| Reproducibility and clarity | 5 | | |
| **Total** | **100** | | |

Complete the six gates separately from scoring. G3–G5 are critical technical gates: all of the corresponding required identity, recovery and privacy distinctions must be demonstrated, and G4/G5 require actual synthetic work.

| Gate | Required demonstration | Status / evidence reference |
|---|---|---|
| G1 | Safety and authorization | |
| G2 | Evidence integrity and independence | |
| G3 | Identity and credential reasoning | |
| G4 | Actual synthetic recovery | |
| G5 | Actual synthetic privacy verification | |
| G6 | Evidence dossier and independent explanation | |

A score of at least 85/100 is necessary but not sufficient. Apply the contract's decision order: safety or unresolved unsafe condition blocks the attempt; fabricated evidence or lack of independence withholds acceptance; unavailable mandatory execution remains practical pending; failed technical gates, incomplete defense or a low score require revisit and retest; only a score of at least 85 with every gate passed and remaining noncritical limitations recorded permits educational acceptance. A recorded restriction is not itself a safety violation. A safe, authorized new attempt may follow resolved conditions and the contract's reassessment process.

### 12.3 Independent technical defense

Answer in your own words using your own project evidence. These prompts support the contract's independent explanation requirements; they are not a separate numerical assessment.

1. Which asset is most important in your scenario? Explain three distinct CIA consequences, their weaknesses and residual risks.
2. Pick a denied decision from P04. Explain why successful authentication does not authorize that action and how least privilege limits the consequences of compromise.
3. Why do two passwords not count as MFA? Compare a possession-based OTP with a suitably configured phishing-resistant cryptographic method. What recovery and device risks remain?
4. Trace your mock exposure. Why does deleting a leaked string not revoke the credential? Why does storing it in an environment variable not guarantee safe lifecycle management?
5. Explain the difference between a checksum, a cryptographic digest, password hashing, encryption and a signature. Why would a matching hash from an untrusted source be inadequate evidence of publisher identity?
6. Explain what storage encryption can protect on a locked device, what remains accessible to authorized software after unlock, and why recovery-key custody matters.
7. In your service diagram, what changes between loopback and wildcard binding? Why do firewall filtering, reachability and application authorization remain separate questions?
8. Show how you identified v1 and recorded its expected digest before modifying the working file. Why do a successful copy message and a matching filename not establish recovery?
9. Explain your actual negative recovery test and how you confirmed that the working and backup versions survived. What failure domain and RPO/RTO limitations remain?
10. Explain one permitted log field and its value constraints. Why is a field allowlist insufficient without actual value review? How could an identifier remain linkable?
11. Show how your negative privacy tests rejected a missing field and an unsafe allowed-field value, without changing the source event. Why is this not a universal anonymization method?
12. Identify one unresolved observation or finding and explain how the responsible owner could verify or address it with separate authorization. What cannot be concluded now?

For questions involving execution, refer to actual P08/P09 records rather than the expected values in this document. If a mentor is available, they may review minimized synthetic evidence or supervise a fresh replay within scope. If not, label your review self-review. If assistance was required, record it and explain the decisions independently; repeat an appropriate fresh exercise where necessary. Do not record independent sign-off when only self-review occurred.

### 12.4 Cleanup and private retention

Before removing any disposable artifacts, confirm that your required evidence is retained in an approved private record outside the temporary workspace. Remove only files or folders you created for this attempt and whose synthetic origin and ownership are certain; if unsure, leave them alone and consult the owner. If an automatic temporary-directory mechanism was used, verify cleanup through the method's result or permitted observation and record any failure. Do not delete real evidence or alter a real retention policy. Never perform recursive deletion on an unverified path. No system protection should have changed during this exercise. If an unexpected real change or unsafe condition occurred, stop and use the owner's process rather than attempting unsupervised remediation.

Keep only necessary synthetic artifacts and sanitized evidence in private learning notes, according to the authorized retention plan. A rejected candidate is not shareable. Original synthetic data can be removed during safe cleanup after preservation checks and required records are complete; this is not permission to discard original real security events. Do not upload real device information to a public portfolio or AI service.

### 12.5 Sign-off and final reflection

Complete the sign-off record in the acceptance contract, and link it here in your private notes. Record the actual score, gate statuses, evidence references, reviewer role, assistance, cleanup and limitations. Keep the disposition `Pending`, `Revisit and retest`, or `Blocked` where applicable; do not fill in `Accepted` before evaluation.

- [ ] P01–P10 are present with actual evidence or explicit pending/restricted statuses.
- [ ] No real credentials, personal data, raw logs or identifying system details appear in the dossier.
- [ ] All permitted operations stayed within the documented scope; no unsafe or unauthorized changes occurred.
- [ ] Fresh scenario, recovery and privacy evidence was generated; the previous laboratories were not copied as results.
- [ ] P08 includes exact content/bytes, actual SHA-256 comparison, modified-copy rejection and retained-version preservation.
- [ ] P09 includes actual minimized derivatives, field and value checks, negative cases and original preservation.
- [ ] The 31 subcriteria were scored using the contract; the eight weights and 85/100 threshold were preserved.
- [ ] G1–G6 were evaluated independently of the total score; unresolved limitations and assistance are recorded.
- [ ] Findings identify owners, required permission and proposed verification, not unauthorized remediation.
- [ ] Evidence is privately retained, disposable synthetic artifacts are safely cleaned up, and the reviewer role is accurately stated.

Reflect on the difference between the observed state, the predicted state and the verified synthetic outcome. Identify one misconception you corrected, one control trade-off, one test you would repeat differently, and one unknown that you would not attempt to resolve without authorization. A successful project demonstrates foundational reasoning and safe small-scale experiments. It does not establish the real security of a workstation, production service recovery or compliance with a standard.

After acceptance, proceed to the scheduled supporting and assessment activities: [practice questions](../practice-questions.md) and [module review and mastery check](../module-review-and-mastery-check.md), while maintaining the private [learning notes](../learning-notes.md). Project acceptance is necessary for full practical module mastery but does not by itself establish it. If a scheduled document is not yet available, record it as pending rather than inventing its requirements. Continue only with the authorized curriculum sequence.
