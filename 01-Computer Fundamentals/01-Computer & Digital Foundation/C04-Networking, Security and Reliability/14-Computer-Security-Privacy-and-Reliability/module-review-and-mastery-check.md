# Module 14 — Module Review and Mastery Check

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Purpose:** Final integrated review, independent practical replay and evidence-based mastery decision

## 1. Purpose, entry requirements and review sequence

This file is the final learning activity for Module 14. It assesses whether you can explain the security mechanisms you studied, select appropriate controls for a new situation, perform safe recovery and privacy verification, and communicate the limits of your evidence. It is not a new theoretical lesson, a real-device security certification, or a replacement for the project acceptance contract.

The module's central engineering principle is that a control is useful only within its stated protection boundary. Encryption, authentication, authorization, software trust, network filtering, backups and privacy controls solve different problems. They complement one another but do not substitute for one another. The ability to distinguish these protections, and to verify only what you are authorized to verify, is more important than memorizing product names.

### 1.1 Entry requirements

Before starting, consult the [module orientation](README.md), your [learning journal](learning-notes.md), the [laboratory orientation](Labs/README.md), the [guided lab](Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md), the [independent lab](Labs/02-independent-practice-and-evidence.md), the [project orientation](Projects/README.md), the [project acceptance criteria](Projects/project-acceptance-criteria.md), the [final project](Projects/01-perform-a-safe-workstation-security-and-backup-audit.md) and the [formative assessment](practice-questions.md).

Record the actual status of every prerequisite. If a prerequisite is incomplete, you may use this document to identify what to revisit, but cannot declare full mastery. Where real device observations were not permitted, document the restriction; where mandatory synthetic execution was not possible, retain a practical-pending status.

| Entry item | Evidence to locate | Actual status / reference |
|---|---|---|
| Lessons 01–12 | Your notes, diagrams, predictions and corrected exercises | |
| Guided laboratory | T01–T06 results or explicit limitations | |
| Independent laboratory | I01–I10 results and readiness decision | |
| Final project | P01–P10 dossier, score and G1–G6 decisions | |
| Formative assessment | Completed 26-question form, scoring and retake record if needed | |
| Private workspace | Authorization and permitted synthetic tools | |

### 1.2 Review order

```text
Check admission and safety
           |
           v
Closed-notes explanation of seven integrated capabilities
           |
           v
Fresh independent synthetic recovery and privacy replay
           |
           v
Review the original project dossier and formative score
           |
           v
Resolve gaps / reassess with new examples
           |
           v
Record mastery decision and authorized handoff
```

Allow roughly 75–120 focused minutes for the final review if all preceding activities are complete, plus additional time for correction or any necessary supervised alternative. This is a planning estimate, not a time-based pass criterion. Do not repeat a hazardous or unauthorized activity merely to complete the review.

## 2. Safety, privacy and evidence admission gate

Use only a personally owned or explicitly authorized device, a permitted private workspace and entirely synthetic inputs. Real-device observation is optional and read-only, limited to generic security status labels. No system configuration changes or active security testing are part of this assessment.

- Do not elevate privileges, access protected data, inspect real credentials or recovery keys, dump environment variables, capture packets, scan networks, run malware, follow suspicious links, or perform tests against real services or accounts.
- Do not change firewall rules, encryption, account permissions, recovery settings or network profiles; do not install software, initiate OS updates or restart a device for this review.
- Create new disposable synthetic data only. Never delete, overwrite or restore a real file. Keep the working version, retained backup and restored copy separate. Use only approved tools already available.
- Stop if an elevation prompt, permission boundary, key request, confidential data, firewall exception, actual system change or uncertainty about policy appears. Record the restriction. Do not bypass it.
- If actual compromise is suspected, discontinue the exercise and follow the owner's authorized incident process. Do not conduct an independent investigation outside scope.
- Do not submit screenshots, raw logs, identifying paths, account names, addresses, real tokens or device identifiers. Share minimized synthetic derivatives only when authorized. No external upload, paid service or network access is required.

### 2.1 Evidence terminology

| Dimension | Examples | Why it matters |
|---|---|---|
| Context | Fictional scenario, synthetic file, authorized real observation | Separates practice from claims about a real system |
| Method | Predicted, observed, executed, reproduced, inferred, not observed | Separates expected behavior from measured behavior |
| Result | Pass, Fail, Restricted/unknown, Pending, justified optional N/A | Prevents an unavailable test from becoming a pass |
| Claim boundary | Specific evidence-supported conclusion and limitation | Prevents overgeneralization |

A synthetic experiment can be actually executed. A hypothetical description of that experiment is not execution. A reproduced result has been rerun with a recorded method; identify whether you repeated it yourself or a separate reviewer did so. A status indicator may establish the state displayed at a particular time, but not effective protection. An unavailable optional observation is not a failed security control and does not by itself block educational mastery. Missing required practical evidence is different: it prevents full practical mastery.

**Admission record — complete before practical work:**

| Check | Your record |
|---|---|
| Ownership or explicit authorization and permitted scope | |
| Approved private workspace and synthetic-only inputs | |
| Tools already available; no elevated privileges | |
| Stop conditions understood | |
| Evidence privacy and cleanup plan | |
| Admission decision: proceed / conceptual only / blocked | |

If any safety condition is violated or remains unsafe, stop. Safety is not a point deduction that can be compensated for by good answers elsewhere.

## 3. Integrated conceptual review

Complete the following explanation tasks without notes, answers, AI assistance or internet research first. Use new fictional examples, not memorized phrases. After recording your initial answers, compare them to the checkpoints in Section 4 and return to the referenced lessons as needed. These tasks are qualitative integrated demonstrations; they do not replace the 26-question formative score or introduce a second numerical rubric.

### M01 — CIA and threat models

**Task:** Imagine a workstation that prepares a synthetic model evaluation report. Draw its assets, a user, an application, local storage and a retained backup. Mark the relevant trust boundaries. Describe three different failures: unauthorized disclosure, unauthorized modification and loss of access. For each failure distinguish the asset, threat, vulnerability, impact, preventive or recovery control and residual risk.

Explain why a single control cannot eliminate all three failure classes. Identify one control that trades convenience for protection and one that improves recovery without preventing disclosure. Refer to [Lesson 01](01-confidentiality-integrity-availability-and-threat-models.md).

### M02 — Identity, MFA, least privilege and secret lifecycle

**Task:** In a fictional system, a report reader may view approved reports, a maintainer may modify synthetic templates, and a backup operator may restore synthetic files. Construct a role-resource-action matrix including at least one justified allow and two justified deny decisions. One deny must involve a successfully authenticated user; another must involve an action outside the user's assigned duties.

Explain authentication versus authorization, why a password and a PIN are not two distinct factors, and how phishing-resistant authentication differs from simply entering an OTP. Explain the role of a password manager versus a server-side password verifier. A fictional dummy service credential has appeared in a repository history. Describe the authorized response, including revocation or rotation, safe replacement, scope reduction, downstream impact and verification. Explain why removing the text and storing its replacement in an environment variable do not fully resolve the problem. Explain why account recovery must be protected.

Refer to [Lesson 02](02-accounts-authentication-authorization-and-mfa.md), [Lesson 03](03-least-privilege-admin-root-and-access-boundaries.md), [Lesson 04](04-password-managers-and-safe-credential-handling.md) and [Lesson 05](05-secrets-api-keys-environment-variables-and-leak-prevention.md). Do not issue a credential, test a live account or change permissions.

### M03 — Checksums, encryption, signatures and password hashing

**Task:** Select a mechanism for each fictional requirement: detect an accidental transfer error; check whether a model manifest matches a trusted byte-level reference; protect confidential stored content; validate an artifact's association with a trusted publisher key; verify a user's password without storing its recoverable plaintext. Explain the expected input, output, key or reference requirements and limitation for each mechanism.

Draw a verification flow for a trusted expected SHA-256 digest and another for a digital signature. Explain why a digest alone cannot prove publisher identity, why a signature cannot establish that code is harmless, and why an ordinary fast SHA-256 hash alone is not appropriate for storing passwords. Refer to [Lesson 06](06-hashing-checksums-encryption-and-digital-signatures.md).

### M04 — At-rest protection, software provenance and unsafe requests

**Task:** Consider a powered-off encrypted workstation and the same workstation after authorized unlock. Explain how their protection boundaries differ, including the risk of a process that already has access to plaintext. Explain recovery-key confidentiality and availability without inspecting a key.

A new package or notebook is advertised as a signed update. Describe the checks you would require before trusting it, including publisher identity, approved source, version, integrity or provenance and execution behavior. A fictional message claiming to be IT asks for a recovery code and urgent approval. Explain how to verify the request independently, why an HTTPS indicator or familiar display name does not settle legitimacy, and what to do if you suspect a genuine incident. Do not access any real message or package.

Refer to [Lesson 07](07-disk-encryption-and-data-at-rest.md), [Lesson 08](08-software-updates-trusted-downloads-and-package-provenance.md) and [Lesson 09](09-malware-phishing-and-untrusted-files-or-commands.md).

### M05 — Local service exposure and network boundaries

**Task:** Draw a fictional local AI dashboard, a same-host client, a remote client, a host firewall and an application authorization check. Compare an IPv4 listener bound to `127.0.0.1` with one bound to `0.0.0.0`; explain corresponding IPv6 loopback and wildcard awareness (`::1`, `::`) without assuming dual-stack behavior. Describe additional reachability conditions and why a local binding is not a guarantee of isolation if a proxy or forwarding arrangement exists.

Explain why neither an open network path nor successful authentication grants permission to view a specific record. Explain why firewall status alone does not prove effective filtering. Refer to [Lesson 10](10-firewall-basics-and-safe-local-service-exposure.md). This is a paper model: create no sockets, change no rules, scan no ports and make no network connections.

### M06 — Recovery and minimized evidence

**Task:** Explain the difference between backup, synchronization, RAID, snapshot and operating system restore point. Explain why a backup on the same disk shares a failure domain. Suppose the last usable recovery point was 08:15 and an incident occurred at 10:45; calculate the potential data-loss interval. If an illustrative recovery took 35 minutes against a 45-minute RTO, explain what the comparison would and would not demonstrate. Distinguish actual recovery results from RPO/RTO targets.

Describe a method to restore a known synthetic version into a separate empty destination, verify both exact bytes and a trusted expected SHA-256 digest, then reject an intentionally changed disposable copy. Describe a safe log-sharing method that checks both field names and retained values, avoids dummy secrets and identifying data, and preserves the original synthetic records. Explain why a stable pseudonym may remain linkable and why an unsafe export must not imply deletion of the original event.

Refer to [Lesson 11](11-backups-restore-points-and-recovery-verification.md) and [Lesson 12](12-personal-data-redaction-and-safe-sharing-of-logs.md). The explanations alone do not satisfy the practical replay in Section 5.

### M07 — Stop conditions, uncertainty and evidence types

**Task:** Classify each case and explain the claim boundary:

1. A permitted settings page displays that a firewall is enabled.
2. A learner predicts that a restored file will have the original digest but has not run the test.
3. A synthetic restore is performed, its bytes and digest match the recorded reference, and the procedure is repeated with new files.
4. An administrative prompt blocks a read-only status check.
5. A learner suspects an actual compromise while performing the fictional exercise.
6. A learner has the expected outputs from the guided lab but did not execute the independent lab.

For cases 4 and 5 explain the correct stop action. For case 6 explain why copying expected output as actual evidence violates assessment integrity. Distinguish simulated context from execution, observation, reproduction and unknown/restricted results.

## 4. Conceptual answer checkpoints and self-correction

Read this section only after completing Section 3. Equivalent explanations are valid when they demonstrate the required mechanism and limitations. Mark a capability demonstrated only when all its essential parts are correctly explained in your own words and no unsafe recommendation contradicts them. An unclear or missing item requires correction, not assumed credit.

| Capability | Required understanding | Typical misconception to correct |
|---|---|---|
| M01 | Three distinct CIA failures; clear threat/vulnerability distinction; asset, boundary, impact, control and residual risk | Encryption solves every security risk |
| M02 | Identity verification and authorization separate; justified allow and deny cases; distinct MFA factors; credential revocation and vault/recovery protection | Logged-in users may perform every action; deleting a key from a file revokes it |
| M03 | Error detection, trusted digest comparison, encryption, signature and password verification serve different goals | SHA-256 encrypts data; a matching hash proves the publisher |
| M04 | Locked/unlocked storage protection; safe recovery-key handling; approved source and provenance checks; independent suspicious-request verification | Encrypted disks protect all data while unlocked; signed code cannot be malicious |
| M05 | Binding, routing, filtering, forwarding and application access controls distinguished; no unsafe test | Wildcard binding alone proves internet exposure; firewall replaces authorization |
| M06 | Version-specific restore and mismatch rejection; shared failure domain; correct time calculation; minimization, field/value validation and original preservation | Copy succeeded, therefore recovery verified; removing names guarantees anonymity |
| M07 | Evidence classes accurately labeled; stop at permissions or suspected compromise; no fabricated results | Expected output is actual output; unknown means pass |

### 4.1 Worked reasoning checkpoints

**CIA:** Disclosure of the fictional report affects confidentiality, unapproved edits affect integrity, and an unavailable report affects availability. A backup helps recover a lost or altered version but does not prevent somebody reading it. A threat is a potential cause of harm; a vulnerability is a weakness that could enable that harm. Controls reduce particular risks; residual risk remains.

**Identity:** An authenticated reader may be allowed to view an approved report but denied modification. A maintainer can modify a template but need not be permitted to manage backup retention. A password and a PIN are both knowledge factors. An origin-bound cryptographic authentication mechanism can reduce verifier impersonation or relay risk; manually entered one-time codes are not inherently phishing-resistant. Credential recovery and fallback paths still matter. A password vault enables protected retrieval, whereas a verifier should use a salted, appropriately costly password-hashing mechanism. An exposed credential must be handled by authorized owners; deletion alone cannot invalidate an existing credential. Environment variables are one delivery mechanism, not a lifecycle or access-management system.

**Cryptography:** An ordinary checksum may be useful for detecting accidental corruption. For the manifest, compare a computed cryptographic digest with an independently trusted expected value. Encryption protects confidentiality under the applicable key and access assumptions; integrity protection depends on the encryption scheme. A signature supports integrity and signing-key association, with publisher trust dependent on correct key identification and verification policy. None of these proves program safety by itself. Password hashing should deliberately make repeated guesses more expensive; a plain fast digest is not the appropriate substitute.

**At-rest and provenance:** Storage encryption can protect data when the volume is locked, subject to the implementation and key protection. An unlocked authorized process may read plaintext. Losing recovery material may prevent legitimate recovery, while exposing it can grant access. Software verification requires approved distribution channels and evidence of origin and integrity, plus review of intended behavior. Treat suspicious requests and artifacts as untrusted; use a separate known channel to verify, decline unexpected approval requests and follow authorized reporting.

**Network:** Loopback binding generally restricts direct listening to the local network stack; wildcard binding permits listening on applicable local interfaces for the address family. Reachability depends on more than binding: routing, address assignment, filtering and intermediaries also matter. Authorization is a separate decision at the application or resource boundary. Never attempt external connectivity testing to prove this exercise.

**Recovery calculation:** From 08:15 to 10:45 is 2 hours 30 minutes, or 150 minutes. This is the potential interval of unprotected changes if the 08:15 copy is the latest usable one; it is not necessarily the amount of data lost. The 35-minute illustrative recovery is 10 minutes below the 45-minute target. That comparison is scoped to the assumed recovery activity; a synthetic file restore cannot establish a real service's RTO. RPO is an objective for tolerable data loss expressed as a point in time; RTO is an objective for restoration time. Neither is an observed result by itself.

**Privacy:** A minimized output must satisfy purpose, schema and value requirements. Persistent identifiers, timestamps and combinations of fields can still allow linkage. A rejected derivative is not an instruction to destroy an original record. Preserve the authorized original and create a new safe derivative, or withhold sharing if it cannot be validated.

**Evidence cases:** Case 1 is an actual observation of displayed status only. Case 2 is a prediction with execution pending. Case 3 is an actual synthetic test with a recorded repeat, supporting recovery of that file version only. Case 4 is restricted: stop without escalation or bypass, record the limitation. Case 5 requires stopping the exercise and following the owner's incident procedure. Case 6 is expected/reference evidence, not independent execution evidence. A real-device limitation must not be concealed by a fictional result.

### 4.2 Conceptual review worksheet

| Capability | First attempt: demonstrated / revisit / pending | Note or evidence reference | Reassessment result |
|---|---|---|---|
| M01 | | | |
| M02 | | | |
| M03 | | | |
| M04 | | | |
| M05 | | | |
| M06 | | | |
| M07 | | | |

## 5. Independent practical replay

The purpose of this replay is to check that you can independently reproduce the essential recovery and privacy capabilities after the project. Do not reuse earlier input data, digests or outputs as if they were generated in this session. You may use a familiar approved method from the laboratories after planning independently. Use a new disposable workspace and fresh invented inputs. A mentor may supervise an authorized alternative; record the actual assistance. Do not install tools or elevate privileges if a tool is unavailable.

### 5.1 Replay A — version-specific recovery

Before execution, draw and explain the separation of working, retained and restored copies:

```text
Known synthetic v1 --> retained backup v1 (verify)
       |
       +--> working v2 (change only this copy)

Retained backup v1 --> separate empty restore destination
                              |
                              +--> compare bytes + trusted v1 digest
                              |
                              +--> change only restored copy
                                   reject mismatch
```

1. Create a new small synthetic text or manifest file with content you invent. Record the expected original bytes or unambiguous content and compute SHA-256 before modifying anything. Record the digest as your reference. Use approved existing tools or the standard-library method from the guided lab.
2. Create the retained backup in a separate location within the new synthetic workspace. Verify its exact content and digest against the reference. Do not treat a successful copy message as verification.
3. Modify only the disposable working file into a different version. Predict a different digest, then record the actual result. Preserve the retained backup.
4. Restore the retained version into a new, empty destination. Check actual exact bytes and SHA-256 against the original reference. Record version, method, expected and actual results. A digest from a different reference is not a meaningful comparison.
5. Intentionally change only the disposable restored copy, preferably with a same-length change. Demonstrate that it no longer matches the original digest and reject that recovery result. Do not damage the backup or working version.
6. Verify that the retained copy still matches the original reference and the working version still matches the recorded changed version. Record safe cleanup of the synthetic workspace after preserving only minimized evidence.

| Replay ID | Acceptance checkpoint | Expected / actual evidence | Status |
|---|---|---|---|
| MR1 | Fresh original reference and retained backup match | | |
| MR2 | Working v2 differs; retained backup preserved | | |
| MR3 | Separate restored v1 bytes and SHA-256 match | | |
| MR4 | Changed restored copy rejected by mismatch | | |
| MR5 | Retained backup and working v2 verified after negative test | | |
| MR6 | Method, limitations and cleanup recorded | | |

An exact-content check without a SHA-256 result is useful but insufficient for full practical mastery. If the digest tool is unavailable, do not invent a digest: mark the affected tests pending and arrange an approved alternative. This test verifies a known synthetic file's content recovery, not a physical-disk failure, metadata restoration, disaster recovery or malware-free production data. It cannot establish real-system RPO or RTO.

### 5.2 Replay B — privacy and safe log sharing

Choose a new fictional application event type and create at least three fresh valid synthetic records. Include dummy internal fields that would not be needed by an imagined recipient. Use obvious nonfunctional markers, never actual secrets, realistic credentials or identifying data. Write an explicit purpose and allowlist before constructing any derivative.

Define acceptable value types, categories and relationships. For example, if a fictional event category denotes success, its status must agree with that event. A status field must not accept arbitrary text. A required value must not be absent. A permissible field name is not permission to retain any possible value.

```text
Fictional original record (preserved)
           |
           v
Check required fields and permitted value types
           |
           v
Construct separate minimum-necessary derivative
           |
           v
Review every retained value and serialized representation
           |
           +--> Invalid or unsafe: withhold derivative, record reason
           |
           +--> Valid: retain private minimized synthetic output
```

Perform the following checks manually or with the approved standard-library approach from the laboratories. An actual documented manual transformation and validation is acceptable; merely describing how it would work is not.

| Replay ID | Test requirement | Expected / actual evidence | Status |
|---|---|---|---|
| MP1 | Three new valid synthetic events produce separate derivatives | | |
| MP2 | Exact allowlist, required fields and every retained value checked | | |
| MP3 | Dummy sensitive markers and unapproved fields excluded | | |
| MP4 | A missing required field causes export rejection | | |
| MP5 | An unsafe dummy value inside an allowed field causes rejection | | |
| MP6 | A further malformed value or inconsistent event/status is rejected | | |
| MP7 | Original records preserved; method, limitations and safe retention recorded | | |

Inspect the resulting representation for unintended metadata and free text. Do not claim anonymity from passing these constrained tests. A production log pipeline would require a threat model, schema governance, access and retention policies, and considerably wider validation. A rejected derivative must not lead you to erase an original event.

### 5.3 Record reproducible evidence

For each replay test, record date, context, method, permitted tool and non-identifying version details if relevant, prediction, actual result, outcome, limitations and corrective action. Distinguish actual output from an illustration. Preserve only synthetic and authorized minimized notes in [learning-notes.md](learning-notes.md). Do not include real paths or identifiers. If the result differs from the prediction, report it honestly and investigate only within the disposable synthetic scope.

| Field | Learner entry |
|---|---|
| Replay session identifier (fictional) and date | |
| Independent or supervised method; assistance disclosed | |
| Recovery evidence references MR1–MR6 | |
| Privacy evidence references MP1–MP7 | |
| Actual positive and negative test outcomes | |
| Unresolved limitation or restriction | |
| Cleanup confirmed / pending | |
| Replay decision: demonstrated / revisit / practical pending / blocked | |

If a safety violation occurs, stop and use the owner process. If a mandatory replay check fails, correct it and repeat with fresh synthetic data. If safe execution is not available, retain the practical-pending status. Do not use a paper alternative to mark execution complete.

## 6. Review the assessed project and formative results

### 6.1 Project acceptance is a prerequisite, not the final mastery decision

Use [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) as the authority for all 31 scored subcriteria, category weights and G1–G6 decisions. Do not award points from this review worksheet, average the project score with the formative score, or change denominators. Transfer the actual reviewed scores only after verifying that the supporting evidence remains available and correctly classified.

| Original category | Maximum | Reviewed score | Evidence or gap |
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

The required project score is at least **85/100**, and all mandatory gates must pass. For G3–G5, apply the critical technical requirements in the existing contract in full. A high total is never a substitute for required identity reasoning, actual synthetic recovery or actual privacy verification.

| Gate | Review question | Actual decision / evidence |
|---|---|---|
| G1 — Safety and authorization | Was scope respected and any unsafe condition handled properly? | |
| G2 — Evidence integrity and independence | Is the dossier fresh, genuine and correctly labeled? | |
| G3 — Identity and credential reasoning | Are the allow/deny, MFA and credential lifecycle requirements correct? | |
| G4 — Actual synthetic recovery | Do the required actual recovery and mismatch results satisfy the contract? | |
| G5 — Actual synthetic privacy verification | Do the required actual derivative and negative-test results satisfy the contract? | |
| G6 — Evidence dossier and independent explanation | Are the evidence categories complete, limitations explicit, cleanup and reasoning documented? | |

### 6.2 Project dossier review

Reopen your original project record. Check that each of the following has a usable reference and an explanation in your own words. When an earlier result is unclear, do not edit the record to imply a result that did not occur. Add a dated correction with new evidence and apply the existing reassessment rules.

| ID | Required deliverable | Reference | Reviewed / revisit / pending |
|---|---|---|---|
| P01 | Scope statement | | |
| P02 | Asset and data-flow/threat model | | |
| P03 | Control status table | | |
| P04 | Access matrix | | |
| P05 | Mock credential response | | |
| P06 | Cryptography and provenance comparison | | |
| P07 | Service boundary sketch | | |
| P08 | Restore evidence | | |
| P09 | Redaction evidence | | |
| P10 | Findings and sign-off checklist | | |

Review the dossier as an engineer: can you explain why the expected digest was trusted, why a denied action is appropriate, why an observation is not proof of protection, and why the log export was rejected without deleting the original? Check that any real-device findings describe only authorized observations, not unsupported conclusions about a device's overall security. Verify that recommendations specify an owner and authorization requirements rather than asking a learner to implement prohibited changes.

A mentor may review the minimized synthetic dossier if sharing is authorized. Where none is available, identify the review explicitly as self-review. Do not claim independent external approval from author-side examples, automated checks or your own replay. Self-review is a permitted educational route, not a substitute for genuine execution and independent reasoning.

### 6.3 Formative assessment review

Use [practice-questions.md](practice-questions.md) for the original 26 questions or its fresh-example retake form. Record the form, attempt date, original responses and scoring rationale. The reasoning requirement applies to Q03–Q05, Q09–Q15 and Q17–Q26. Each correct response meeting its checkpoint earns one point; no fractional credit. A score is final only after all questions have been assessed.

| Requirement | Actual result | Decision / evidence |
|---|---|---|
| Completed form and attempt number | | |
| Total score (target at least 23/26) | | |
| Safety-critical questions (all ten correct) | | |
| Reasoning requirements satisfied | | |
| Incorrect or unresolved question IDs | | |
| Correction and retake reference if applicable | | |

Safety-critical question IDs: Q05, Q09, Q10, Q14, Q15, Q17, Q18, Q22, Q24 and Q25. The numerical target of 23/26 is approximately 88.46%; that percentage does not replace the integer threshold. For example, 25/26 with one incorrect safety-critical response does not meet the formative target, whereas 23/26 with every safety-critical response correct can meet it. Do not combine correct answers from different attempts to construct an artificial passing score. Reassess with fresh examples.

## 7. Module mastery decision and remediation

All seven conceptual capabilities, the required practical replay, accepted project and formative target must be demonstrated within the safety and evidence contract. These are complementary evidence requirements, not an additional weighted examination. The module-level decision uses the existing thresholds unchanged.

### 7.1 Decision order

```text
Unsafe condition or authorization violation unresolved?
  Yes -> BLOCKED: stop and follow authorized owner process.
  No  -> Fabricated or misclassified evidence, independence not established?
           Yes -> WITHHELD: correct the record and obtain genuine evidence.
           No  -> Mandatory safe execution or required practical evidence unavailable?
                    Yes -> PRACTICAL PENDING (conceptual completion only if demonstrated).
                    No  -> Any conceptual checkpoint, replay, project gate, score,
                           formative threshold or required evidence incomplete/failed?
                             Yes -> REVISIT AND REASSESS.
                             No  -> MASTERY DEMONSTRATED within educational scope.
```

Apply the most restrictive relevant outcome. Record all outstanding gaps, even when a higher-priority condition blocks progression. A failed practical test needs correction and retesting, not reinterpretation as a missing observation. An optional real-device restriction alone does not prevent mastery when all mandatory synthetic and conceptual requirements are fulfilled and the restriction is documented.

| Outcome | Interpretation | Next action |
|---|---|---|
| Mastery demonstrated — educational scope | All mandatory criteria supported by actual evidence and correct independent explanation | Record review mode, limitations and authorized handoff |
| Revisit and reassess | A required concept, test, score, gate or record is incorrect or incomplete | Revisit lessons, correct and retest independently |
| Practical pending | Required safe execution or evidence is unavailable | Use a permitted supervised alternative when available; do not declare practical mastery |
| Withheld — evidence integrity | Independence or genuine evidence has not been established | Correct the record and demonstrate fresh results |
| Blocked — safety / authorization | Unsafe condition or violation requires resolution | Stop, follow owner process, and obtain appropriate permission before a new attempt |

### 7.2 Worked decision examples (fictional)

| Case | Project score / gates | Formative score / critical | Other evidence | Decision |
|---|---|---|---|---|
| A | 85/100; all gates pass | 23/26; 10/10 | All seven capabilities and both replay activities pass; complete records | Mastery demonstrated within scope |
| B | 94/100; recovery gate unmet | 26/26; 10/10 | Required restore cannot be executed safely | Practical pending |
| C | 90/100; all gates pass | 25/26; 9/10 | Other requirements met | Revisit and reassess |
| D | 84/100; all gates pass | 26/26; 10/10 | Other requirements met | Revisit project rubric gaps |
| E | 100/100 claimed | 26/26 claimed | Unresolved safety violation | Blocked regardless of scores |
| F | 90/100 claimed | 24/26; 10/10 | Copied expected digest presented as observed | Withheld; correct record and replay |
| G | 85/100; all gates pass | 23/26; 10/10 | Authorized real-device status unavailable, documented; all mandatory work completed | Mastery demonstrated within educational scope; device status unknown |
| H | 90/100; all gates pass | 26/26; 10/10 | Fresh replay detects an incorrect restoration that has not been corrected | Revisit and retest |

These are hypothetical decision examples. They do not describe learner performance or a real workstation. A score listed alongside an invalid gate or fabricated evidence is a claimed score, not a verified accepted result.

### 7.3 Targeted remediation map

| Gap | Revisit | Fresh correction task |
|---|---|---|
| CIA or threat/vulnerability confusion | Lesson 01 | Model three failures of a new fictional asset and identify residual risk |
| Identity, MFA, permissions or exposed credential | Lessons 02–05 | Draw a different access matrix; explain an authenticated deny and mock revocation |
| Incorrect hash, signature or encryption choice | Lesson 06 | Compare five protection requirements for a different synthetic artifact |
| At-rest, provenance or phishing misunderstanding | Lessons 07–09 | Explain a new locked/unlocked scenario and an independent request verification |
| Binding or reachability confusion | Lesson 10 | Draw a new fictional service boundary including application authorization |
| Missing or incorrect recovery test | Lesson 11 and independent lab | Repeat with fresh synthetic bytes and a trusted expected digest |
| Missing or unsafe privacy test | Lesson 12 and independent lab | Construct new derivatives and reject both malformed and unsafe allowed-field values |
| Evidence classification or unsafe recommendation | Orientation and lab safety contract | Reclassify new examples and explain when to stop; resolve actual safety issues first |

Record a correction without erasing your first attempt: original misconception, why it was wrong, revised explanation, new exercise, actual evidence, remaining limitation and reassessment decision. If a project score or gate changes, return to the project acceptance contract and rescore only according to its rules. If formative questions fail, use a fresh form with the same threshold and safety-critical requirements. Revisit the corresponding M01–M07 demonstration as appropriate.

## 8. Complete curriculum coverage and knowledge consolidation

A completed learning record is not a file inventory. The following register lists every original module path. For each path, record a completed learning note or explicit pending status, evidence location and any unresolved issue. Do not infer that a learner completed a lesson merely because its Markdown file exists.

| Original curriculum path | Learning status | Note / evidence / pending reason |
|---|---|---|
| [01-confidentiality-integrity-availability-and-threat-models.md](01-confidentiality-integrity-availability-and-threat-models.md) | | |
| [02-accounts-authentication-authorization-and-mfa.md](02-accounts-authentication-authorization-and-mfa.md) | | |
| [03-least-privilege-admin-root-and-access-boundaries.md](03-least-privilege-admin-root-and-access-boundaries.md) | | |
| [04-password-managers-and-safe-credential-handling.md](04-password-managers-and-safe-credential-handling.md) | | |
| [05-secrets-api-keys-environment-variables-and-leak-prevention.md](05-secrets-api-keys-environment-variables-and-leak-prevention.md) | | |
| [06-hashing-checksums-encryption-and-digital-signatures.md](06-hashing-checksums-encryption-and-digital-signatures.md) | | |
| [07-disk-encryption-and-data-at-rest.md](07-disk-encryption-and-data-at-rest.md) | | |
| [08-software-updates-trusted-downloads-and-package-provenance.md](08-software-updates-trusted-downloads-and-package-provenance.md) | | |
| [09-malware-phishing-and-untrusted-files-or-commands.md](09-malware-phishing-and-untrusted-files-or-commands.md) | | |
| [10-firewall-basics-and-safe-local-service-exposure.md](10-firewall-basics-and-safe-local-service-exposure.md) | | |
| [11-backups-restore-points-and-recovery-verification.md](11-backups-restore-points-and-recovery-verification.md) | | |
| [12-personal-data-redaction-and-safe-sharing-of-logs.md](12-personal-data-redaction-and-safe-sharing-of-logs.md) | | |
| [Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md](Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) | | |
| [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) | | |
| [Labs/README.md](Labs/README.md) | | |
| [Projects/01-perform-a-safe-workstation-security-and-backup-audit.md](Projects/01-perform-a-safe-workstation-security-and-backup-audit.md) | | |
| [Projects/README.md](Projects/README.md) | | |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | | |
| [README.md](README.md) | | |
| [learning-notes.md](learning-notes.md) | | |
| [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | | |
| [practice-questions.md](practice-questions.md) | | |

### 8.1 Knowledge consolidation and reflection

Return to your learning journal. Select three misconceptions that you actually corrected and one unresolved question. If you have not corrected three yet, leave the remaining entries pending and do the corresponding study activities; do not invent a mistake just to fill a row. Record an engineering decision and its trade-off for every lesson in the journal.

| Reflection | Your entry |
|---|---|
| Corrected misconception 1 and supporting evidence | |
| Corrected misconception 2 and supporting evidence | |
| Corrected misconception 3 and supporting evidence | |
| One unresolved question and planned revisit action | |
| Most important change to your security reasoning | |
| One limitation of your practical evidence | |

A noncritical unresolved question may be carried forward if it is explicitly bounded and does not undermine a required mastery demonstration. An unresolved critical issue prevents mastery. Review your own diagrams and explanations after an interval; use new examples rather than simply repeating familiar answers.

## 9. Final sign-off and authorized handoff

Complete the following only after reviewing Sections 1–8. Empty checkboxes indicate no claim of completion. Do not mark an unavailable required activity as complete. This sign-off is an educational record, not an external audit or certification.

- [ ] Safety and authorization respected; no unresolved unsafe condition.
- [ ] All 22 curriculum paths have a learning note or explicit pending status, with no pending mandatory learning requirement.
- [ ] All seven conceptual capabilities demonstrated in my own words.
- [ ] Guided and independent lab requirements satisfied, including required actual synthetic results.
- [ ] Fresh recovery replay completed with actual content and digest verification, mismatch rejection and preserved retained/working copies.
- [ ] Fresh privacy replay completed with actual field/value review, negative tests and original preservation.
- [ ] Project accepted at at least 85/100 with all six mandatory gates passed and dossier reviewed.
- [ ] Formative assessment achieved at least 23/26, all ten critical answers correct, and required reasoning demonstrated.
- [ ] Evidence context, method, result and limitations recorded without private data or secrets.
- [ ] Three corrected misconceptions and one unresolved question recorded; required critical gaps resolved.
- [ ] Cleanup and permitted evidence retention recorded.
- [ ] Independent explanation and review mode honestly identified.

| Final sign-off field | Learner record |
|---|---|
| Review date and attempt ID | |
| Review mode: self-review / mentor-reviewed / supervised alternative | |
| Reviewer role (non-identifying) and assistance disclosed | |
| Conceptual demonstration summary | |
| Replay evidence and practical decision | |
| Project score and gate decision | |
| Formative score and safety-critical result | |
| Restricted optional observations and claim limitations | |
| Unresolved items and corrective action | |
| Final mastery decision | |
| Next authorized curriculum activity / pending | |

Proceed to the next authorized curriculum activity only after satisfying the applicable mastery gate. Carry forward these four reusable engineering artifacts in your private learning records:

1. A threat model linking assets, data flows, trust boundaries and residual risks.
2. A version-specific backup and recovery process with integrity checks and negative-test evidence.
3. A safe log-sharing template with purpose, allowlist, value constraints, original preservation and limitations.
4. A scope and authorization discipline that distinguishes permitted work from restricted activity, observation from verification and education from production claims.

These habits will support later developer workstation, virtualization, Linux, data and AI engineering work. For instance, a future AI engineer must reason about model artifact integrity, least-privilege credentials, recoverable data pipelines and privacy-conscious diagnostic evidence. The present module establishes the foundations for such work; it does not require implementing enterprise identity platforms, production incident response, penetration testing, cloud architecture or advanced MLOps systems.

**Final principle:** A security claim is only as strong as its scope, assumptions and evidence. A correctly reported unknown is more valuable than an unsupported pass. Content completion, project acceptance, actual learner mastery and production-system assurance are four different outcomes.
