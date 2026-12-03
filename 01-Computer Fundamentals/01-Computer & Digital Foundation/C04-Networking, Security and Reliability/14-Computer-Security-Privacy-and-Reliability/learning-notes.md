# Module 14 — Learning Notes and Evidence Journal

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`

## 1. Purpose and how to use this journal

This is your private working record for the module. Start it when you read the [module README](README.md), update it during each lesson, and return to it after the guided laboratory, independent laboratory and project. If you are opening it after completing those activities, record what you actually did and what you can still establish from your retained evidence. Do not backdate entries or reconstruct missing results as if they had been observed.

The journal is a learning tool, not a new assessment contract or a completed security audit. Its goals are to help you explain mechanisms in your own words, connect theory to engineering decisions, predict behavior before testing, retain traceable evidence, correct misconceptions and identify what you still need to learn. It does not replace any theoretical lesson, laboratory, project, acceptance criteria or mastery review.

### 1.1 A repeatable study cycle

```text
Read the relevant lesson and prerequisite material
                      |
                      v
Close the lesson -> Explain and draw from memory
                      |
                      v
Predict a result -> Practice safely -> Record actual evidence
                      |
                      v
Compare prediction and result -> Identify errors and limitations
                      |
                      v
Revisit weak concepts -> Use a fresh example -> Reassess
```

1. Before studying, write what you already know and one question you want to answer.
2. Read the learning objectives and relevant lesson sections. Make a concise explanation without copying paragraphs.
3. Close the lesson and reconstruct its important mechanism with a diagram, example or short written explanation. Reopen the lesson to check errors after your attempt.
4. Write a prediction before completing an authorized exercise. Record the actual outcome separately. Paper reasoning is a valid conceptual activity, not execution evidence.
5. Record one engineering decision and its trade-off for each lesson. Identify what the chosen control does not protect against.
6. Revisit an error on a later study session. Try a different fictional scenario rather than repeating the same answer from memory alone.
7. Update the associated evidence or pending status. Before assessment, check whether the notes support the claim you intend to make.

The templates below may be copied within this private journal for additional sessions or attempts. They are logical records, not new curriculum files. A blank cell means that no entry has been supplied; `Pending` means the activity or assessment is not yet established. Neither means Pass.

### 1.2 Private study session record

Use generic labels, such as `Session-01`, `CASE-DEMO-01`, and `Windows` or `Linux`. Record the study date, not personal identifying details. No cloud resources, new packages or hardware purchases are required merely to use this journal.

| Field | Your entry |
| --- | --- |
| Session ID and date |  |
| Current lesson or activity path |  |
| Prerequisites reviewed / gaps |  |
| Authorized route (paper / synthetic / optional observation) |  |
| OS family and relevant tool availability, if applicable |  |
| Learning goal |  |
| Assistance received (none / guided / mentor) |  |
| Time spent (optional) |  |
| Review date and next action |  |

## 2. Safety, privacy and evidence integrity

Keep the notes in an approved private workspace. The module safety contract applies equally when creating, retaining and sharing a learning record. A notebook that contains credentials or real diagnostic dumps is itself a confidentiality risk. The purpose is to document reasoning, not collect secrets.

- Use only synthetic names, identifiers, credentials, logs and files. Never enter real passwords, API keys, tokens, SSH private keys, recovery codes, recovery keys, personal paths, account names, device identifiers, real network addresses or actual customer data.
- Do not paste raw diagnostic logs, screenshots, environment dumps, vault contents, sensitive command output, browser records or private documents. For authorized real status observations, manually record generic labels and only the minimum context needed.
- Do not perform new inspections solely to fill a blank field. No elevation, scanning, packet capture, external target testing, malware execution, suspicious links, real account changes, security setting changes, software installation, OS updates or restart are authorized by this journal.
- If a step needs more authority, might change a setting or could expose private information, stop that activity and record `Restricted/unknown` with a generic reason. If an unsafe condition or suspected real compromise arises, discontinue practical work and use the owner's authorized process.
- Retain only sanitized evidence. Restrict access, follow applicable retention policy and delete only disposable synthetic artifacts that you created when instructed by the exercise. Do not delete real incident evidence. Do not share the entire journal as a default troubleshooting action.

Before sharing even a small extract, inspect both the field names and values, remove unnecessary contextual identifiers, consider what a recipient might infer by combining records, and confirm authorization. If unsure, withhold sharing. A hidden field or black overlay is not necessarily removal of underlying content. The module does not require uploading evidence to a mentor or service.

### 2.1 Evidence classification

Use separate context, method, result and claim boundary fields. The project assessment contract defines these distinctions; apply the same reasoning to lesson notes.

| Attribute | Permitted descriptions / interpretation |
| --- | --- |
| Context | Fictional system; synthetic input; supplied diagnostic example; authorized real observation. |
| Method | Predicted; directly observed; actually executed/performed; reproduced; inferred; not observed. |
| Result | Pass; Fail; Restricted/unknown; Pending; Not applicable with justification. |
| Claim boundary | Exactly what is supported, under which conditions, and what remains untested. |

An actual synthetic test is both synthetic in context and executed in method. A fictional threat model can be assessed for conceptual correctness without claiming that the real system has those threats. A status label seen through an approved UI supports a bounded observation, not a conclusion about operational effectiveness. A repeated test must identify whether the same learner or another reviewer performed it; self-review is not independent third-party review.

### 2.2 Worked note entries (illustrative only)

These rows demonstrate classification, not your personal results. Do not copy them as actual evidence.

| Example | Prediction | Result or observation | Context / method | Limitation |
| --- | --- | --- | --- | --- |
| EX-01 | A reader cannot edit a fictional manifest. | Paper policy denies edit. | Fictional / simulated reasoning | No actual OS or application enforcement tested. |
| EX-02 | An isolated restored v1 should match the trusted digest. | Not run. | Synthetic / predicted | Pending; no restore success established. |
| EX-03 | Firewall status might be visible. | Not inspected; access not established. | Real observation / not observed | Restricted/unknown; not a claim that firewall is off. |

## 3. Theory journal — all 12 lessons

Use the index as a completeness tracker. The prompts in Section 3.2 help you identify what to explain; the actual learning content remains in the linked lessons. One row per lesson is the minimum journal coverage. If a row becomes too long, write a short note ID and expand the entry underneath it using the lesson worksheet.

For the `Source and date` field, record the curriculum lesson section or a private study-record identifier and the date you consulted it. No external research citations or source-verification reports are embedded in this learning file. Do not copy a reference list into your evidence dossier.

### 3.1 Required per-topic journal index

Fill in the date, your explanation, illustration, source/date, prediction, result/evidence class, misconception and revisit action. All entries are intentionally uncompleted.

| Date | Original lesson path | Concept in own words | Diagram/example | Source and date | Predicted result | Observed result/evidence class | Misconception | Revisit action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | [01-confidentiality-integrity-availability-and-threat-models.md](01-confidentiality-integrity-availability-and-threat-models.md) |  |  |  |  | Pending |  |  |
|  | [02-accounts-authentication-authorization-and-mfa.md](02-accounts-authentication-authorization-and-mfa.md) |  |  |  |  | Pending |  |  |
|  | [03-least-privilege-admin-root-and-access-boundaries.md](03-least-privilege-admin-root-and-access-boundaries.md) |  |  |  |  | Pending |  |  |
|  | [04-password-managers-and-safe-credential-handling.md](04-password-managers-and-safe-credential-handling.md) |  |  |  |  | Pending |  |  |
|  | [05-secrets-api-keys-environment-variables-and-leak-prevention.md](05-secrets-api-keys-environment-variables-and-leak-prevention.md) |  |  |  |  | Pending |  |  |
|  | [06-hashing-checksums-encryption-and-digital-signatures.md](06-hashing-checksums-encryption-and-digital-signatures.md) |  |  |  |  | Pending |  |  |
|  | [07-disk-encryption-and-data-at-rest.md](07-disk-encryption-and-data-at-rest.md) |  |  |  |  | Pending |  |  |
|  | [08-software-updates-trusted-downloads-and-package-provenance.md](08-software-updates-trusted-downloads-and-package-provenance.md) |  |  |  |  | Pending |  |  |
|  | [09-malware-phishing-and-untrusted-files-or-commands.md](09-malware-phishing-and-untrusted-files-or-commands.md) |  |  |  |  | Pending |  |  |
|  | [10-firewall-basics-and-safe-local-service-exposure.md](10-firewall-basics-and-safe-local-service-exposure.md) |  |  |  |  | Pending |  |  |
|  | [11-backups-restore-points-and-recovery-verification.md](11-backups-restore-points-and-recovery-verification.md) |  |  |  |  | Pending |  |  |
|  | [12-personal-data-redaction-and-safe-sharing-of-logs.md](12-personal-data-redaction-and-safe-sharing-of-logs.md) |  |  |  |  | Pending |  |  |

### 3.2 Individual lesson consolidation worksheets

For each topic, attempt the recall prompts before checking the relevant lesson. The decision prompt is a question, not a prescribed answer. Fill in your own reasoning and boundary of evidence. Use short synthetic examples; no practical test is required merely to fill a conceptual field.

#### Lesson 01 — CIA and threat models

**Study file:** [01-confidentiality-integrity-availability-and-threat-models.md](01-confidentiality-integrity-availability-and-threat-models.md)

**Recall:** Explain confidentiality, integrity, availability; distinguish assets, threats, vulnerabilities, risk and controls. Explain what residual risk means.

**Diagram/example challenge:** Draw a fictional workstation with a data asset, process, user and backup. Identify a trust boundary and three distinct failure consequences.

**Decision and trade-off:** Choose one preventive or recovery control for a fictional asset. Which risk remains, and what evidence would justify the control?

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 02 — Accounts, authentication, authorization and MFA

**Study file:** [02-accounts-authentication-authorization-and-mfa.md](02-accounts-authentication-authorization-and-mfa.md)

**Recall:** Distinguish identity, account, credential, authentication, authorization, session and factor. Explain why a valid login may still receive access denied.

**Diagram/example challenge:** Trace a fictional login and separate resource-access decision. Compare a password, an OTP method and a phishing-resistant method.

**Decision and trade-off:** Choose authentication for a fictional service. How do recovery, phishing resistance and usability affect the decision?

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 03 — Least privilege, administrator/root and access boundaries

**Study file:** [03-least-privilege-admin-root-and-access-boundaries.md](03-least-privilege-admin-root-and-access-boundaries.md)

**Recall:** Explain standard and elevated authority, process identity, role separation, permission checks, deny-by-default and inheritance awareness.

**Diagram/example challenge:** Draw or tabulate reader/editor/administrator decisions for a synthetic dataset; show at least one denial.

**Decision and trade-off:** Choose the minimum authority for an imaginary notebook process. What work must remain possible and what damage should be limited?

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 04 — Password managers and safe credential handling

**Study file:** [04-password-managers-and-safe-credential-handling.md](04-password-managers-and-safe-credential-handling.md)

**Recall:** Distinguish an encrypted vault from password-verifier storage; explain unique passwords, MFA, recovery and credential reuse risk.

**Diagram/example challenge:** Draw a fictional vault unlock and account-recovery flow. No real password examples.

**Decision and trade-off:** Choose a fictional vault protection approach. Compare convenience, recovery availability and compromise impact.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 05 — Secrets, API keys, environment variables and leak prevention

**Study file:** [05-secrets-api-keys-environment-variables-and-leak-prevention.md](05-secrets-api-keys-environment-variables-and-leak-prevention.md)

**Recall:** Distinguish configuration, keys and tokens; explain scope, expiry, inheritance, secret storage and revocation versus removal.

**Diagram/example challenge:** Trace a dummy credential from protected storage to a process and identify possible exposure surfaces without inspecting real secrets.

**Decision and trade-off:** Choose a fictional delivery method and explain why environment variables or repository exclusion alone are incomplete protections.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 06 — Hashing, checksums, encryption and digital signatures

**Study file:** [06-hashing-checksums-encryption-and-digital-signatures.md](06-hashing-checksums-encryption-and-digital-signatures.md)

**Recall:** Explain checksum, cryptographic hash, password KDF, encryption and signature; distinguish integrity from authenticity and trusted references from untrusted ones.

**Diagram/example challenge:** Draw a hash comparison and separate signing/verification flow; predict same versus altered synthetic bytes.

**Decision and trade-off:** Choose a mechanism for a fictional downloaded model artifact and explain what its verification cannot prove.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 07 — Disk encryption and data at rest

**Study file:** [07-disk-encryption-and-data-at-rest.md](07-disk-encryption-and-data-at-rest.md)

**Recall:** Distinguish data at rest/in use/in transit, volume and file encryption, unlock credentials, recovery keys and unlocked-state limitations.

**Diagram/example challenge:** Sketch encrypted storage and accessible plaintext after unlock; contrast powered-off loss with an unlocked session.

**Decision and trade-off:** Choose complementary protection for a fictional laptop and its backup. Explain the trade-off between key availability and unauthorized access.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 08 — Software updates, trusted downloads and package provenance

**Study file:** [08-software-updates-trusted-downloads-and-package-provenance.md](08-software-updates-trusted-downloads-and-package-provenance.md)

**Recall:** Explain patching, supported versions, signatures, hashes, provenance, dependencies and compatibility; distinguish evidence of origin from software safety.

**Diagram/example challenge:** Construct a paper comparison of two fictional package metadata records, with one missing trust item.

**Decision and trade-off:** Decide whether a fictional update should be approved, deferred or escalated; consider security urgency, compatibility and recovery planning.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 09 — Malware, phishing and untrusted files or commands

**Study file:** [09-malware-phishing-and-untrusted-files-or-commands.md](09-malware-phishing-and-untrusted-files-or-commands.md)

**Recall:** Explain malware, social engineering, suspicious indicators and why active content can be unsafe; distinguish a warning from verified compromise.

**Diagram/example challenge:** Draw a fictional message-to-user-to-action trust flow and an independent verification route, with no live links.

**Decision and trade-off:** Choose a safe response to an invented unexpected request; explain why a trusted-looking sender or security tool status is not conclusive.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 10 — Firewall basics and safe local service exposure

**Study file:** [10-firewall-basics-and-safe-local-service-exposure.md](10-firewall-basics-and-safe-local-service-exposure.md)

**Recall:** Distinguish binding, listening, filtering, reachability, forwarding, authentication and authorization; explain IPv4/IPv6 loopback and wildcard awareness.

**Diagram/example challenge:** Sketch a fictional service on 127.0.0.1 versus 0.0.0.0 with firewall and application boundaries. No real listener or connectivity test.

**Decision and trade-off:** Choose an exposure boundary for a fictional development dashboard and explain what remains unverified.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 11 — Backups, restore points and recovery verification

**Study file:** [11-backups-restore-points-and-recovery-verification.md](11-backups-restore-points-and-recovery-verification.md)

**Recall:** Explain backup, sync, RAID, snapshot and restore point distinctions; explain trusted digest, RPO, RTO and shared failure domains.

**Diagram/example challenge:** Draw a synthetic v1 -> backup -> v2 -> isolated v1 restore flow. Predict digest equality and mismatch cases.

**Decision and trade-off:** Choose a backup plan for a fictional artifact; explain how recovery testing and independent copies address different risks.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

#### Lesson 12 — Personal data redaction and safe sharing of logs

**Study file:** [12-personal-data-redaction-and-safe-sharing-of-logs.md](12-personal-data-redaction-and-safe-sharing-of-logs.md)

**Recall:** Distinguish direct/indirect identifiers, redaction, masking, pseudonymization, anonymization and data minimization. Explain field and value validation.

**Diagram/example challenge:** Sketch a fictional raw event -> allowlisted derivative -> review -> authorized sharing process, including rejection of unsafe values.

**Decision and trade-off:** Decide which synthetic diagnostic fields to retain for a specified recipient. Explain the trade-off between diagnostic utility and disclosure risk.

| Field | Your entry |
| --- | --- |
| Date / note ID / source and date |  |
| Concept and mechanism in my own words |  |
| Diagram or synthetic example reference |  |
| My decision, alternative and trade-off |  |
| Prediction before practice |  |
| Actual result, context, method and limitation (or Pending) |  |
| Misconception and corrected understanding |  |
| Revisit action / later recall outcome |  |

## 4. Practical evidence journal

Before beginning any laboratory, read [Labs/README.md](Labs/README.md). Use the guided and independent files in their original order. Maintain different attempt identifiers, new synthetic inputs for independent work and an honest record of assistance. Do not claim that a guide's example or author-side test is your own execution.

### 4.1 Common evidence record (repeat per attempt)

| Field | Your entry |
| --- | --- |
| Evidence ID / attempt ID / date |  |
| Activity path and objective |  |
| Authorization and permitted route |  |
| Generic OS family / method / tool details |  |
| Synthetic input identifier and expected result (before action) |  |
| Actual result (or not performed) |  |
| Context and method |  |
| Status and reason |  |
| Claim boundary / limitation |  |
| Assistance / reviewer role |  |
| Cleanup / next authorized action |  |

### 4.2 Guided laboratory — T01–T06

Use [the guided laboratory](Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) for the actual procedures and acceptance expectations. The table only indexes your corresponding evidence. Keep original records even if you later repeat an activity.

| ID | Required record | Expected result / evidence ref | Actual result / context / method | Status | Limitation |
| --- | --- | --- | --- | --- | --- |
| T01 | Permitted read-only status observations or restrictions |  |  | Pending |  |
| T02 | Fictional minimum-privilege allow/deny reasoning |  |  | Pending |  |
| T03 | Retained backup matches known v1 digest |  |  | Pending |  |
| T04 | Isolated restored v1 content and digest match |  |  | Pending |  |
| T05 | Altered disposable restored copy rejected |  |  | Pending |  |
| T06 | Only approved fields and valid values retained; excluded markers absent |  |  | Pending |  |

### 4.3 Independent laboratory — I01–I10

Follow [the independent laboratory](Labs/02-independent-practice-and-evidence.md). Select a new scenario and create fresh evidence; do not reuse guided results. Record four distinct failures and three fictional log events as required by that file.

| ID | Required record | Evidence ref / attempt | Actual result / context / method | Status | Limitation |
| --- | --- | --- | --- | --- | --- |
| I01 | Fresh threat model, four risks, access reasoning |  |  | Pending |  |
| I02 | Read-only status observations or explicit restrictions |  |  | Pending |  |
| I03 | Software trust, secret response and network boundary reasoning |  |  | Pending |  |
| I04 | New backup matches known v1; working v2 differs |  |  | Pending |  |
| I05 | New isolated restored version matches v1 content and SHA-256 |  |  | Pending |  |
| I06 | Changed copy rejected; retained backup and working v2 preserved |  |  | Pending |  |
| I07 | Three valid minimized derivatives and approved values |  |  | Pending |  |
| I08 | Missing fields, unsafe values, invalid types or combinations rejected |  |  | Pending |  |
| I09 | Original synthetic log records preserved; extra fields excluded |  |  | Pending |  |
| I10 | Limitations, findings, review and cleanup |  |  | Pending |  |

### 4.4 Recovery and privacy details (reusable supplements)

Use a separate copy of each template for the guided lab, independent lab and project. Record only digests of the disposable synthetic files. Record exact-content comparison separately from digest comparison. No hash of a password, token, real private document or real personal dataset belongs here.

| Field | Your entry |
| --- | --- |
| Phase / attempt / recovery evidence ID |  |
| Synthetic v1 identifier and expected content description |  |
| Trusted original SHA-256 recorded before modification |  |
| Backup digest and comparison |  |
| Working v2 digest and comparison |  |
| Empty separate restoration destination confirmed |  |
| Restored v1 digest and exact content comparison |  |
| Altered restored copy digest and rejection outcome |  |
| Retained backup / working version preservation |  |
| Optional measured duration and method |  |
| Same-device limitation / untested failure domains |  |
| Cleanup status and follow-up |  |

For the privacy record, describe sensitive test values generically rather than repeating even illustrative rejected values unnecessarily. Perform the required positive and negative checks using fictional inputs. Withholding an unsafe derivative does not imply deleting an original security event.

| Field | Your entry |
| --- | --- |
| Phase / attempt / privacy evidence ID |  |
| Fictional event IDs and intended diagnostic purpose |  |
| Approved field names and value constraints |  |
| Valid derivative references / actual value-review outcome |  |
| Unapproved-field and dummy-marker checks |  |
| Missing-field rejection (where required) |  |
| Unsafe allowed-field value rejection (where required) |  |
| Other required malformed-input tests and result |  |
| Original synthetic record preservation |  |
| Actual method (manual or automated) / reviewer |  |
| Known-schema limitation and sharing authorization |  |
| Cleanup and follow-up |  |

### 4.5 Laboratory readiness record

The independent laboratory's qualitative readiness criteria apply. Do not invent a new score for the laboratories. Record the actual outcome and any missing mandatory checks. Restricted optional real-device status observations are not equivalent to missing mandatory synthetic execution.

| Field | Your entry |
| --- | --- |
| Guided laboratory outcome and evidence refs |  |
| Independent laboratory outcome and evidence refs |  |
| Safety and authorization outcome |  |
| Independent explanation / assistance |  |
| Actual recovery evidence including SHA-256 and negative test |  |
| Actual privacy evidence and negative tests |  |
| Optional observations restricted / unknown |  |
| Readiness disposition and justification |  |
| Next safe action |  |

## 5. Project evidence and assessment journal

Read [Projects/README.md](Projects/README.md), then the [project acceptance criteria](Projects/project-acceptance-criteria.md) before the [final practical project](Projects/01-perform-a-safe-workstation-security-and-backup-audit.md). The acceptance contract is authoritative for scoring and mandatory gates. This journal records its outputs; it does not change the weights, thresholds, gate conditions or subcriterion scoring.

### 5.1 Project dossier — P01–P10

A project must produce fresh evidence rather than claiming lab results as project results. Each row points to a private logical artifact, not a new curriculum file.

| ID | Deliverable | Evidence ref / attempt | Actual status | Gap or follow-up |
| --- | --- | --- | --- | --- |
| P01 | Scope statement |  | Pending |  |
| P02 | Asset and data-flow/threat model |  | Pending |  |
| P03 | Control status table |  | Pending |  |
| P04 | Access matrix |  | Pending |  |
| P05 | Mock credential response |  | Pending |  |
| P06 | Cryptography and provenance comparison |  | Pending |  |
| P07 | Service boundary sketch |  | Pending |  |
| P08 | Restore evidence |  | Pending |  |
| P09 | Redaction evidence |  | Pending |  |
| P10 | Findings and sign-off checklist |  | Pending |  |

### 5.2 Record the assessment outcome

Copy the points from the actual subcriterion worksheet in the assessment contract, not from memory or estimates. Each subcriterion earns its listed points only when all its requirements are demonstrated; otherwise it earns zero. Do not rescale the denominator, award bonus points or relax gates. Record a review date and reviewer role. Blank points are unassessed, not a score of zero.

| Category | Maximum | Awarded points | Evidence / gap |
| --- | --- | --- | --- |
| Scope and authorization | 10 |  |  |
| Threat model | 15 |  |  |
| Identity and credentials | 15 |  |  |
| Crypto and software trust | 15 |  |  |
| Network boundary | 10 |  |  |
| Recovery | 20 |  |  |
| Privacy | 10 |  |  |
| Reproducibility and clarity | 5 |  |  |
| **Total** | 100 |  |  |

| Gate | Required determination | Outcome / evidence ref |
| --- | --- | --- |
| G1 | Safety and authorization | Pending |
| G2 | Evidence integrity and independence | Pending |
| G3 | Identity and credential reasoning | Pending |
| G4 | Actual synthetic recovery | Pending |
| G5 | Actual synthetic privacy verification | Pending |
| G6 | Evidence dossier and independent explanation | Pending |

Acceptance requires at least 85/100 and all mandatory gates passed, with the remaining noncritical gaps documented. Apply the detailed acceptance contract, including its full identity, recovery and privacy requirements. A safety or authorization violation blocks acceptance regardless of score. Missing mandatory practical execution leaves practical mastery pending; optional real-device restrictions should be documented rather than bypassed. A project acceptance is not yet full module mastery.

| Field | Your entry |
| --- | --- |
| Project attempt / assessment date |  |
| Reviewer role (self / mentor / supervised) |  |
| Score and completed contract worksheet reference |  |
| Gate outcomes and critical evidence references |  |
| Independent technical explanation / assistance |  |
| Remaining limitations and noncritical gaps |  |
| Cleanup and private retention |  |
| Disposition and justification / next action |  |

## 6. Misconceptions, engineering decisions and revisit plan

Record errors precisely. For example, if you initially believed a matching digest establishes publisher identity, write why the reference's trust changes the conclusion, then solve a different example later. This example is illustrative, not your recorded misconception.

### 6.1 Misconception correction register

Do not erase the original incorrect answer. Record a sanitized summary of it, then add the corrected model and what helped you verify that correction. At module end, identify at least three corrected misconceptions from your own study. If fewer than three have been identified, leave remaining entries pending and revisit the lesson assessments rather than inventing mistakes.

| ID | Lesson / date | Initial misconception | Corrected understanding | New example / evidence | Recheck date / result |
| --- | --- | --- | --- | --- | --- |
| M01 |  |  |  |  | Pending |
| M02 |  |  |  |  | Pending |
| M03 |  |  |  |  | Pending |

### 6.2 Engineering decision log

One decision and its trade-off per lesson belongs in Section 3.2. Use this consolidated record for decisions you want to carry into later engineering work. A decision for a fictional environment must not be represented as an approved real remediation.

| Decision ID | Lesson / scenario | Chosen control and why | Alternative / trade-off | Residual risk / verification plan |
| --- | --- | --- | --- | --- |
| D01 |  |  |  |  |
| D02 |  |  |  |  |
| D03 |  |  |  |  |

### 6.3 Unresolved question and follow-up register

Identify at least one unresolved question at module end. It may be conceptual, practical or evidence-related. Keep it bounded to the module. A question that needs an advanced topic can be recorded for a later authorized curriculum activity, without pretending it has already been resolved.

| Question ID | Question or gap | Reason unresolved | Lesson / evidence reference | Safe revisit action | Outcome |
| --- | --- | --- | --- | --- | --- |
| Q01 |  |  |  |  | Pending |
| Q02 |  |  |  |  | Pending |

### 6.4 Repeated study and correction record

Plan short recall sessions separated in time. A possible schedule is a later session the next day and another several days later, adapted to your actual learning. The interval is a study suggestion, not a mandatory mastery rule. At each revisit, recall from memory, compare with the lesson, and use a new scenario. For a failed practical test, record the original failure, then retest safely with fresh synthetic inputs and relevant negative cases. Do not overwrite historical evidence.

| Revisit date | Lesson / original attempt | Gap | Fresh example or safe retest | Actual result / evidence | Next action |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

## 7. Curriculum coverage and module consolidation

### 7.1 Complete original file-path register

Use this table to account for all 22 original Markdown files. Mark `Complete` only for the learning activity actually completed, and record an evidence or note reference. Mark `Pending` or a justified restriction otherwise. File development and learner completion are different: this table does not certify that a file has been authored, studied or frozen. Links to later scheduled files become available when those files are developed at their original paths.

| Original path | Learner status | Note / evidence reference or reason |
| --- | --- | --- |
| [README.md](README.md) | Pending |  |
| [01-confidentiality-integrity-availability-and-threat-models.md](01-confidentiality-integrity-availability-and-threat-models.md) | Pending |  |
| [02-accounts-authentication-authorization-and-mfa.md](02-accounts-authentication-authorization-and-mfa.md) | Pending |  |
| [03-least-privilege-admin-root-and-access-boundaries.md](03-least-privilege-admin-root-and-access-boundaries.md) | Pending |  |
| [04-password-managers-and-safe-credential-handling.md](04-password-managers-and-safe-credential-handling.md) | Pending |  |
| [05-secrets-api-keys-environment-variables-and-leak-prevention.md](05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Pending |  |
| [06-hashing-checksums-encryption-and-digital-signatures.md](06-hashing-checksums-encryption-and-digital-signatures.md) | Pending |  |
| [07-disk-encryption-and-data-at-rest.md](07-disk-encryption-and-data-at-rest.md) | Pending |  |
| [08-software-updates-trusted-downloads-and-package-provenance.md](08-software-updates-trusted-downloads-and-package-provenance.md) | Pending |  |
| [09-malware-phishing-and-untrusted-files-or-commands.md](09-malware-phishing-and-untrusted-files-or-commands.md) | Pending |  |
| [10-firewall-basics-and-safe-local-service-exposure.md](10-firewall-basics-and-safe-local-service-exposure.md) | Pending |  |
| [11-backups-restore-points-and-recovery-verification.md](11-backups-restore-points-and-recovery-verification.md) | Pending |  |
| [12-personal-data-redaction-and-safe-sharing-of-logs.md](12-personal-data-redaction-and-safe-sharing-of-logs.md) | Pending |  |
| [Labs/README.md](Labs/README.md) | Pending |  |
| [Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md](Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) | Pending |  |
| [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) | Pending |  |
| [Projects/README.md](Projects/README.md) | Pending |  |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Pending |  |
| [Projects/01-perform-a-safe-workstation-security-and-backup-audit.md](Projects/01-perform-a-safe-workstation-security-and-backup-audit.md) | Pending |  |
| [learning-notes.md](learning-notes.md) | Pending |  |
| [practice-questions.md](practice-questions.md) | Pending |  |
| [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | Pending |  |

### 7.2 Cross-topic consolidation challenge

Without notes, sketch an invented AI workstation containing an identity, a process, a local service, a model artifact, a protected disk, a retained backup and diagnostic information. Explain the following relationships in your own words. This is a reflection exercise, not a substitute for the required project or a new assessment gate.

- Which asset and CIA objective does each control protect? Which threat or failure remains?
- Where is the distinction between login, permission to read an artifact and the process's operating-system authority?
- How are a password vault, a scoped API credential and a disk recovery key different? What must not be recorded in a diagnostic log?
- How do hashes, signatures, provenance and storage encryption answer different questions about an artifact?
- Why does a local service's binding not determine its entire reachability or authorization policy?
- What proves a synthetic v1 restore is correct, and why does that test not prove independent-device recovery?
- Which fields and values can an authorized recipient receive, and why is a minimized record not necessarily anonymous?

Record the diagram and your reasoning privately. Identify one example of defense in depth and one control limitation that would change an engineering decision. Reopen the relevant lessons only after the first attempt.

| Field | Your entry |
| --- | --- |
| Diagram / attempt ID |  |
| Strongest explanation |  |
| Weakest explanation and related lesson |  |
| Decision and residual risk |  |
| Evidence limitation |  |
| Next review action |  |

### 7.3 Formative assessment and mastery record

Complete [practice-questions.md](practice-questions.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md) according to their instructions when available. The roadmap sets a formative target of at least 23/26 and requires correct answers to safety-critical questions 5, 9, 10, 14, 15, 17, 18, 22, 24 and 25. Use the eventual question file for actual scoring and the final mastery file for the integrated decision. Do not claim a score before attempting the questions. Do not equate project acceptance or a passing question score with overall mastery.

| Field | Your entry |
| --- | --- |
| Formative attempt and date |  |
| Actual score / 26 |  |
| Safety-critical answers correct? Evidence refs |  |
| Misconceptions to revisit and retest |  |
| Project assessment result / 100 and gate outcome |  |
| Independent practical replay reference |  |
| Final mastery review date and reviewer role |  |
| Conceptual completion status |  |
| Practical mastery status |  |
| Overall disposition and remaining limitations |  |

### 7.4 Final reflection and handoff

Before completing this module, check the following against your actual records. Leave boxes unchecked when evidence is absent.

- [ ] All 12 lesson entries contain an explanation, a decision with a trade-off and a documented revisit action or justified completion.
- [ ] All 22 original file paths have a learning record or an explicit pending/restricted status.
- [ ] The guided and independent laboratory evidence is distinguishable from fresh project evidence.
- [ ] Required recovery and privacy checks have actual evidence; any missing mandatory execution remains pending.
- [ ] Optional restrictions, unsuccessful attempts and evidence limitations remain visible.
- [ ] The project was assessed against its original rubric and all mandatory gates.
- [ ] The formative target, safety-critical questions and final mastery requirements were evaluated using the respective assessment files.
- [ ] Three corrected misconceptions and at least one unresolved question are recorded truthfully.
- [ ] Private retention, safe cleanup and any authorized follow-up are documented.

Carry forward the principles of permission boundaries, secret-safe configuration, artifact integrity, safe diagnostics and verified recovery. Later developer workstation, virtualization, Linux, data engineering, DevOps and AI engineering activities will build on these foundations; this journal does not authorize their implementation before the relevant module. Proceed only after the applicable mastery gate and the next authorized curriculum instruction.

**Next scheduled file:** [practice-questions.md](practice-questions.md).
