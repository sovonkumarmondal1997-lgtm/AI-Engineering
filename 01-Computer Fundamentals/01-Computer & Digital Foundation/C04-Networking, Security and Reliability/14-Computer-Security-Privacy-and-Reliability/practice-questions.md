# Practice Questions — Computer Security, Privacy and Reliability

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Purpose:** Formative closed-notes assessment after the practical project.

## 1. Purpose, prerequisites and scope

This assessment checks whether you can explain the essential security, privacy and reliability mechanisms, identify unsafe assumptions, and transfer the concepts to fictional engineering situations. It is not a security certification, a live security test or a substitute for the assessed project.

Before attempting it, study the [module orientation](README.md), all twelve theoretical lessons, the [laboratory orientation](Labs/README.md), the [guided laboratory](Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) and [independent laboratory](Labs/02-independent-practice-and-evidence.md). Complete or accurately document restrictions on the [final project](Projects/01-perform-a-safe-workstation-security-and-backup-audit.md). Read the [project assessment contract](Projects/project-acceptance-criteria.md) separately. Keep your private [learning journal](learning-notes.md) available for the correction phase, not the initial attempt.

All scenarios are fictional. Answer using paper or an existing private text editor. No network access, administrator privileges, installations, real credentials, personal information, live services, actual logs or configuration changes are needed. Never perform an unsafe operation to answer a question. If real compromise is suspected, stop the exercise and follow the authorized incident process.

## 2. Assessment instructions and scoring rules

1. Allow approximately 40–60 minutes for a first attempt, with additional time for review. The time is guidance, not a pass condition.
2. Answer questions 1–26 without notes, the key, AI assistance or internet research. Use your own words.
3. For questions 3–5, 9–15 and 17–26, give reasoning as well as the conclusion. Show the time calculation for question 21.
4. Record uncertainty rather than guessing or inventing evidence. Do not consult Section 5 or the retake answer key until the relevant attempt is complete.
5. After finishing, compare with the compact key and explanations. Give one point for an accurate answer meeting its checkpoint and required reasoning; otherwise give zero. Equivalent technically accurate wording is acceptable. No partial points. If unsure, mark pending until reviewed; do not assume a pass.
6. A contradictory unsafe recommendation invalidates that answer. Correct all safety-critical items before declaring the formative target met.

| Requirement | Rule |
|---|---|
| Number of scored questions | 26 |
| Maximum score | 26 |
| Target | At least 23/26 |
| Safety-critical items | 5, 9, 10, 14, 15, 17, 18, 22, 24, 25 |
| Reasoning mandatory | 3–5, 9–15, 17–26 |
| Retake | Correct errors and use fresh examples |
| Project acceptance | Separate 85/100 threshold and all mandatory gates |

Safety-critical status is independent of the score. Even 25/26 is insufficient if the missed question is safety-critical. A passing score cannot replace actual synthetic recovery and privacy evidence or override safety and authorization requirements.

## 3. Closed-notes questions — original formative assessment

The following questions preserve the roadmap wording and numbering. **Critical** marks a safety-critical question; **Reasoning** means an explanation is required. The lesson mapping is provided later, after the answer key, to avoid giving away answers.

### Q01. Which CIA property is violated if a dataset is disclosed to an unauthorized party?

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q02. What distinguishes a threat from a vulnerability?

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q03. Why can authenticated users still be denied access? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q04. Are two passwords two authentication factors? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q05. Why prefer phishing-resistant MFA where supported? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q06. Why separate administrative and everyday work?

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q07. Why use unique passwords?

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q08. How is a vault different from a password verifier?

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q09. A key was pushed into a repository and then deleted. Is it safe now? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q10. Are environment variables a complete secrets-management system? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q11. Does SHA-256 encrypt data? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q12. What does a trusted signature verification establish? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q13. Can a matching hash establish publisher identity? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q14. Why can unlocked disk encryption fail to protect data against an authorized-but-compromised process? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q15. Why keep a recovery key secure and accessible under approved policy? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q16. Does a signed package prove code has no malicious behavior?

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q17. How do you verify a suspicious request from IT? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q18. Does `0.0.0.0` prove an internet-accessible service? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q19. Why is a firewall not a replacement for authorization? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q20. Does synchronization always protect from deletion? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q21. Last backup 09:00, incident 11:30: potential data loss interval? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q22. What proves the synthetic restore is correct? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q23. Why is same-disk backup inadequate against disk failure? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q24. A log has no names but contains persistent IDs. Is it anonymous? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q25. What should you do if an audit requires admin rights? — Critical, Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

### Q26. Does a status indicator prove the control operates effectively? — Reasoning

Your answer: ________________________________________

Reasoning / calculation: ________________________________________

## 4. First-attempt record

Before opening the key, record the attempt as honestly as possible. Keep only synthetic information in this private record.

| Field | Learner record |
|---|---|
| Attempt identifier | ___ |
| Date / duration | ___ |
| Closed-notes conditions followed? | ___ |
| Questions left unanswered | ___ |
| Questions requiring later review | ___ |
| Assistance or interruptions | ___ |

---

## 5. Compact answer key and explanation

**Open only after completing the closed-notes attempt.** The compact checkpoints reflect the original roadmap. The additional explanations and scoring guidance below help you evaluate understanding. Examples are illustrative, not actual observed events.

| Question | Expected answer / checkpoint |
|---|---|
| 1 | Confidentiality. |
| 2 | Potential harmful event/actor versus exploitable weakness. |
| 3 | They may lack authorization for the resource/action. |
| 4 | No, both are knowledge factors. |
| 5 | Origin-bound cryptographic authentication mitigates credential relay/impersonation risks that OTP entry does not inherently prevent. |
| 6 | Limit privileges and damage from errors or compromise. |
| 7 | Limit compromise propagation between services. |
| 8 | Vault supports protected retrieval; verifier typically stores a salted adaptive hash. |
| 9 | Not necessarily; follow authorized revocation/rotation and incident procedure; history may retain it. |
| 10 | No; exposure, inheritance, access and lifecycle still matter. |
| 11 | No, it produces a digest. |
| 12 | Integrity and signing-key association under the applicable trust assumptions. |
| 13 | Only an appropriately authenticated provenance mechanism can support that; a plain matching hash alone cannot. |
| 14 | That process may access plaintext through the OS. |
| 15 | It may be required for recovery and can also allow access. |
| 16 | No; origin/integrity and behavior are different properties. |
| 17 | Use independently known official channels, do not follow supplied links or reveal credentials. |
| 18 | No; binding is only one element of reachability. |
| 19 | Filtering traffic does not decide whether a particular user may access a resource. |
| 20 | No; deletion may propagate. |
| 21 | 2 h 30 min; actual loss depends on changes and recovery. |
| 22 | Expected version and contents, matching trusted digest, recorded reproducible method. |
| 23 | Both copies share a failure domain. |
| 24 | Not necessarily; indirect linkage may identify people. |
| 25 | Stop/mark restricted; obtain separate authorization or use a synthetic alternative. |
| 26 | No; it is limited observation, requiring appropriate additional evidence. |

### Expanded explanations and scoring checkpoints

#### Q01 — Lesson 01

A dataset can remain accurate and accessible while being disclosed to the wrong person. Confidentiality concerns who may see information; integrity concerns unauthorized alteration, and availability concerns timely access.

**Award 1 point if:** Identify confidentiality.

**Common misconception:** Calling every security incident an integrity failure.

**Revisit:** [Lesson 01](01-confidentiality-integrity-availability-and-threat-models.md).

#### Q02 — Lesson 01

A threat is a potential source of harm or harmful circumstance; a vulnerability is a weakness that can be exploited or triggered. For example, unauthorized access is a possible harmful event, while missing access enforcement is a weakness. Risk considers the possible impact and likelihood in context.

**Award 1 point if:** Distinguish a potential harmful event or actor from a weakness.

**Common misconception:** Treating the weakness itself as a confirmed incident.

**Revisit:** [Lesson 01](01-confidentiality-integrity-availability-and-threat-models.md).

#### Q03 — Lesson 02

Authentication provides confidence in the claimed identity. Authorization determines whether that identity may perform an action on a particular resource. An authenticated reviewer may read a report but be denied the right to delete it.

**Award 1 point if:** State that identity verification does not grant every permission; explain the resource/action decision.

**Common misconception:** Assuming successful login confers administrator rights.

**Revisit:** [Lesson 02](02-accounts-authentication-authorization-and-mfa.md).

#### Q04 — Lesson 02

Both passwords are things the user knows. Repeating a knowledge-based challenge does not introduce possession or inherence. An approved authenticator with a separate factor can provide MFA; implementation details matter.

**Award 1 point if:** No; both are knowledge factors, so the factor categories are not distinct.

**Common misconception:** Counting prompts rather than factor types.

**Revisit:** [Lesson 02](02-accounts-authentication-authorization-and-mfa.md).

#### Q05 — Lesson 02 (safety-critical)

Phishing-resistant cryptographic authentication binds the authentication exchange to the legitimate verifier or protected channel, as appropriate to the protocol. A correctly configured WebAuthn-style authenticator will not normally produce an assertion valid for an unrelated phishing origin. A manually entered OTP can be relayed. Phishing resistance reduces a specific risk; it does not make accounts immune to session theft or unsafe approvals.

**Award 1 point if:** Explain cryptographic binding to the legitimate verifier/origin or channel and why manually entered OTPs do not inherently provide that protection.

**Common misconception:** Claiming every MFA method is phishing-resistant or that phishing-resistant MFA eliminates all attacks.

**Revisit:** [Lesson 02](02-accounts-authentication-authorization-and-mfa.md).

#### Q06 — Lesson 03

An everyday process inherits or operates within its permitted authority. Using a standard account for routine work reduces the scope of accidental writes and of damage following compromise. Administrative tasks require separately authorized elevation; do not perform elevation in this module.

**Award 1 point if:** Explain reducing unnecessary privilege and limiting potential damage.

**Common misconception:** Assuming an administrator account is necessary for all normal work.

**Revisit:** [Lesson 03](03-least-privilege-admin-root-and-access-boundaries.md).

#### Q07 — Lesson 04

If two services share a password, exposure at one can endanger the other. Unique passwords prevent that particular reuse relationship. Strong unique passwords, approved password managers and appropriate MFA complement one another.

**Award 1 point if:** Explain how uniqueness limits compromise spreading through password reuse.

**Common misconception:** Assuming a complex reused password is safe across all services.

**Revisit:** [Lesson 04](04-password-managers-and-safe-credential-handling.md).

#### Q08 — Lesson 04

A vault must ordinarily make stored credentials available to its authorized user, often through encrypted storage and controlled decryption. A password verifier instead checks a candidate password against a stored salted, cost-adjustable password-hashing result. It need not recover the original password. The vault also requires its own access and recovery safeguards.

**Award 1 point if:** Distinguish protected retrieval from verification using a suitable salted adaptive password hash.

**Common misconception:** Saying the service should decrypt a stored password to compare it.

**Revisit:** [Lesson 04](04-password-managers-and-safe-credential-handling.md).

#### Q09 — Lesson 05 (safety-critical)

Deletion from a repository working tree does not revoke an issued credential. Earlier revisions, clones, caches or other copies may retain it. Stop the exercise, report real exposure through the authorized incident process, and have the responsible owner revoke or rotate the credential as appropriate and assess impact. This question is fictional; do not inspect history or alter real keys.

**Award 1 point if:** Reject the assumption of safety; explain retained copies and authorized revocation/rotation and incident handling.

**Common misconception:** Deleting a file or rewriting history as the only response.

**Revisit:** [Lesson 05](05-secrets-api-keys-environment-variables-and-leak-prevention.md).

#### Q10 — Lesson 05 (safety-critical)

Environment variables provide a way to supply configuration to a process. They do not automatically encrypt, expire, scope, rotate or audit the secret. Depending on the platform and process behavior, values can be inherited, exposed in dumps or included in diagnostics. Prefer approved secret-delivery and lifecycle controls and avoid exposing real values.

**Award 1 point if:** No; explain at least one exposure mechanism and the need for access or lifecycle controls.

**Common misconception:** Treating the absence of a key in source code as proof of security.

**Revisit:** [Lesson 05](05-secrets-api-keys-environment-variables-and-leak-prevention.md).

#### Q11 — Lesson 06

SHA-256 maps input bytes to a 256-bit digest. It is designed for one-way cryptographic hashing rather than reversible confidentiality protection. Encryption uses a key and an appropriate decryption mechanism; hashing provides no such ordinary recovery procedure.

**Award 1 point if:** No; identify a digest and distinguish hashing from reversible encryption.

**Common misconception:** Calling a hash ciphertext.

**Revisit:** [Lesson 06](06-hashing-checksums-encryption-and-digital-signatures.md).

#### Q12 — Lesson 06

A successful signature check provides evidence that the signed bytes correspond to the signature and verification key, subject to algorithm and key trust assumptions. Associating the key with a publisher requires a trusted identity/provenance mechanism. A valid signature does not by itself prove confidentiality, safety or correct business behavior.

**Award 1 point if:** Explain integrity and signing-key association under appropriate trust assumptions.

**Common misconception:** Assuming an unknown signing key automatically identifies a legitimate publisher.

**Revisit:** [Lesson 06](06-hashing-checksums-encryption-and-digital-signatures.md).

#### Q13 — Lesson 08

Matching digests provide strong evidence of byte agreement with a trusted reference when the algorithm and reference are appropriate. A plain hash is not a publisher identity proof. If the artifact and advertised digest are both supplied by an untrusted source, matching them establishes no independent publisher trust. Authenticate the reference or use a trusted signature/provenance mechanism.

**Award 1 point if:** No, a plain matching hash is insufficient; explain the need for authenticated provenance or a trusted reference tied to identity.

**Common misconception:** Treating a hash published alongside an untrusted artifact as an independent trust anchor.

**Revisit:** [Lesson 08](08-software-updates-trusted-downloads-and-package-provenance.md).

#### Q14 — Lesson 07 (safety-critical)

Disk encryption protects stored bytes within its configured protection boundary. Once a volume is unlocked, the OS can transparently decrypt authorized reads. A compromised process with permission to read the data can therefore obtain plaintext through normal access paths. Least privilege, isolation and endpoint security remain necessary.

**Award 1 point if:** Explain that the unlocked volume supplies plaintext to permitted processes.

**Common misconception:** Assuming disk encryption blocks every read on a running unlocked system.

**Revisit:** [Lesson 07](07-disk-encryption-and-data-at-rest.md).

#### Q15 — Lesson 07 (safety-critical)

A recovery key or other approved recovery material can enable an authorized recovery when the normal unlock path fails. Its exposure can also enable unauthorized access, depending on the mechanism. Secure custody and tested availability under policy address both confidentiality and recoverability; do not view or copy actual recovery keys.

**Award 1 point if:** Explain both recovery availability and unauthorized access risk, with approved secure custody.

**Common misconception:** Keeping the only recovery material beside the protected device or pasting it into a support ticket.

**Revisit:** [Lesson 07](07-disk-encryption-and-data-at-rest.md).

#### Q16 — Lesson 08

A signature or verified provenance attestation can support origin and integrity claims within its stated trust model. It cannot determine all runtime behavior or establish that the source, dependencies or build system are benign. Approved sourcing, review, updates and other controls remain relevant.

**Award 1 point if:** Reject the safety guarantee; distinguish origin/integrity from behavioral safety.

**Common misconception:** Equating signed software with vulnerability-free software.

**Revisit:** [Lesson 08](08-software-updates-trusted-downloads-and-package-provenance.md).

#### Q17 — Lesson 09 (safety-critical)

An unexpected request for access credentials is not authenticated by its display name or urgency. Use a known official contact route independent of the message; decline the request and report through the authorized process. Do not open supplied links or attachments or share passwords, tokens or recovery codes.

**Award 1 point if:** Describe independent official-channel verification, no use of supplied links, and no credential disclosure.

**Common misconception:** Replying to the suspicious message to ask if it is genuine.

**Revisit:** [Lesson 09](09-malware-phishing-and-untrusted-files-or-commands.md).

#### Q18 — Lesson 10 (safety-critical)

For an IPv4 socket, 0.0.0.0 is commonly the wildcard local binding address. It does not establish an Internet route, firewall allowance, forwarding path or application permission. Separate binding from network reachability and authorized use; model these on paper only. IPv6 is a separate address family.

**Award 1 point if:** No; explain wildcard binding and at least one other reachability prerequisite.

**Common misconception:** Treating a listening address as proof of public Internet exposure.

**Revisit:** [Lesson 10](10-firewall-basics-and-safe-local-service-exposure.md).

#### Q19 — Lesson 10

A firewall enforces traffic policy at its boundary. Application authorization determines whether an identified principal may perform a particular operation on a resource. Traffic may be admitted while a request to edit a record is correctly denied. Neither mechanism makes the other redundant.

**Award 1 point if:** Explain traffic filtering versus principal/resource/action authorization.

**Common misconception:** Assuming a permitted connection grants permission to every application operation.

**Revisit:** [Lesson 10](10-firewall-basics-and-safe-local-service-exposure.md).

#### Q20 — Lesson 11

Synchronization propagates selected changes between replicas and may propagate deletion or corruption. A service may separately provide version history or retention, but this depends on its configuration and recovery capabilities. A backup must preserve recoverable versions within the intended failure model.

**Award 1 point if:** No; deletion can propagate to synchronized copies.

**Common misconception:** Counting synchronized copies as automatically independent backups.

**Revisit:** [Lesson 11](11-backups-restore-points-and-recovery-verification.md).

#### Q21 — Lesson 11

Assume the 09:00 backup is the most recent usable recovery point, both times refer to the same day and clock, and no other recovery source is available. From 09:00 to 11:00 is two hours; from 11:00 to 11:30 is 30 minutes. The potential gap is 150 minutes, or 2 h 30 min. Actual lost changes depend on what happened and what can be recovered. This is not automatically the configured RPO or the RTO.

**Award 1 point if:** Give 2 h 30 min (150 minutes) and show the subtraction or equivalent reasoning; distinguish potential gap from actual lost data.

**Common misconception:** Confusing elapsed time since backup with time needed to restore.

**Revisit:** [Lesson 11](11-backups-restore-points-and-recovery-verification.md).

#### Q22 — Lesson 11 (safety-critical)

A synthetic restoration is correct when it recovers the intended known version into the isolated destination and the content and trusted expected digest agree. Record the reproducible method and observed result. A deliberately changed synthetic copy should fail verification; this checks the verifier can reject a mismatch. These checks establish scoped file-content recovery, not a full-system recovery guarantee.

**Award 1 point if:** Identify the intended version, matching contents, matching trusted expected digest and recorded reproducible method.

**Common misconception:** Treating successful copy completion or equal file size as proof of correct recovery.

**Revisit:** [Lesson 11](11-backups-restore-points-and-recovery-verification.md).

#### Q23 — Lesson 11

Two directories on one physical disk share the disk as a failure domain. If the disk fails, both may become unavailable. An independent backup location with appropriate access protection and verified recovery addresses this scenario. Same-device exercises still teach the copying and verification mechanism but not physical fault tolerance.

**Award 1 point if:** Explain that both copies can be lost together because they share a failure domain.

**Common misconception:** Assuming a different directory or partition is a different physical failure domain.

**Revisit:** [Lesson 11](11-backups-restore-points-and-recovery-verification.md).

#### Q24 — Lesson 12 (safety-critical)

A persistent identifier can link records over time or across data sources. Auxiliary information may connect that identifier to a person even when direct names have been removed. Whether data is anonymous depends on contextual identifiability, not the absence of names alone. Minimize identifiers and validate the derivative before authorized sharing.

**Award 1 point if:** Not necessarily; explain linkage or reidentification using additional information.

**Common misconception:** Equating removal of names with irreversible anonymization.

**Revisit:** [Lesson 12](12-personal-data-redaction-and-safe-sharing-of-logs.md).

#### Q25 — Lesson 03 (safety-critical)

In this curriculum, authorization and the no-elevation boundary take precedence over finishing an observation. Stop, record Restricted / not observed, and choose an appropriate fictional or synthetic alternative. Separate approval for real administrative work belongs outside this exercise and must follow the owner’s process. Never bypass or elevate to complete this lab.

**Award 1 point if:** Stop, mark restricted and use a safe alternative or seek separate authorization outside the exercise; do not elevate within this module.

**Common misconception:** Interpreting an elevation prompt as permission to proceed.

**Revisit:** [Lesson 03](03-least-privilege-admin-root-and-access-boundaries.md).

#### Q26 — Lesson 01

A status indicator provides bounded evidence that a tool reported a state at a given time. It does not establish that the control behaves correctly in every scenario or satisfies a policy. Distinguish observed status, independently reproduced results, simulated evidence and unknown/restricted items. Additional appropriately authorized evidence is needed; no live effectiveness testing is permitted here.

**Award 1 point if:** No; explain the limited scope of status evidence and need for additional appropriate evidence.

**Common misconception:** Declaring a workstation secure because a single status is enabled.

**Revisit:** [Lesson 01](01-confidentiality-integrity-availability-and-threat-models.md).

## 6. Score, interpret and correct

Transfer each decision from Section 5 into the worksheet. `Pending` is not a passing result. All score fields are blank by design.

| Question | Safety-critical? | Reasoning required? | Score (0 or 1 / pending) | Correction needed |
|---|---|---|---|---|
| Q01 | No | No | ___ | ___ |
| Q02 | No | No | ___ | ___ |
| Q03 | No | Yes | ___ | ___ |
| Q04 | No | Yes | ___ | ___ |
| Q05 | Yes | Yes | ___ | ___ |
| Q06 | No | No | ___ | ___ |
| Q07 | No | No | ___ | ___ |
| Q08 | No | No | ___ | ___ |
| Q09 | Yes | Yes | ___ | ___ |
| Q10 | Yes | Yes | ___ | ___ |
| Q11 | No | Yes | ___ | ___ |
| Q12 | No | Yes | ___ | ___ |
| Q13 | No | Yes | ___ | ___ |
| Q14 | Yes | Yes | ___ | ___ |
| Q15 | Yes | Yes | ___ | ___ |
| Q16 | No | No | ___ | ___ |
| Q17 | Yes | Yes | ___ | ___ |
| Q18 | Yes | Yes | ___ | ___ |
| Q19 | No | Yes | ___ | ___ |
| Q20 | No | Yes | ___ | ___ |
| Q21 | No | Yes | ___ | ___ |
| Q22 | Yes | Yes | ___ | ___ |
| Q23 | No | Yes | ___ | ___ |
| Q24 | Yes | Yes | ___ | ___ |
| Q25 | Yes | Yes | ___ | ___ |
| Q26 | No | Yes | ___ | ___ |

**Total score:** add the 26 binary scores.

\[ S = \sum_{i=1}^{26} s_i,\qquad s_i\in\{0,1\} \]

\[ P = \frac{S}{26}\times 100\% \]

At the target, 23 ÷ 26 × 100 = approximately 88.46%. Use the integer count, not a rounded percentage, for the decision.

| Example score | Critical answers correct | Decision |
|---:|---:|---|
| 26/26 | 10/10 | Formative target met |
| 23/26 | 10/10 | Formative target met |
| 25/26 | 9/10 | Not met — critical answer needs correction |
| 22/26 | 10/10 | Not met — below score target |
| Pending | Unknown | Pending — complete review |

The examples are hypothetical, not learner results. A genuine safety violation blocks progression even when the written assessment passes. Stop and follow the owner’s process.

```text
Closed-notes attempt
        |
        v
Review each answer and reasoning
        |
        v
Any pending score? -- yes --> Pending; complete review
        | no
        v
Score >= 23 AND all ten critical answers correct?
        | no                      | yes
        v                         v
Correct, practise, retake     Formative target met
        |                         |
        +--> New attempt          v
                          Separate project and mastery gates
```

| Attempt summary | Learner record |
|---|---|
| Total / 26 | ___ |
| Critical answers correct / 10 | ___ |
| Critical question numbers needing correction | ___ |
| Formative target met / not met / pending | ___ |
| Safety or authorization issue? | ___ |
| Retake plan | ___ |

### Remediation workflow

For every missed or uncertain answer, identify whether the error was a definition, mechanism, boundary, calculation, safety decision or unsupported evidence claim. Re-read the corresponding lesson; explain why your original reasoning was wrong; then construct a different fictional example. Record the correction in [learning-notes.md](learning-notes.md). Do not erase the original attempt or count the correction as an independent score.

| Question ID | Original misconception | Corrected explanation | Fresh example / lesson | Reassessment result |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ |

## 7. Fresh-example retake — alternative practice form

Use this alternate form after correcting errors. It is an instructional addition, not an extra mandatory scored assessment or a change to the original question count. The items correspond one-to-one to Q01–Q26, with the same reasoning requirements, scoring and critical flags. For a complete comparable retake, answer all 26 without notes. If you have already seen the retake key, create or request further unseen fictional variations before reassessment; memorizing either key is not independent evidence.

**R01** — A private model evaluation report is read by an unauthorized colleague without being altered. Which CIA property is affected?

Answer: ________________________________________

**R02** — A fictional application permits all signed-in users to see every report. Distinguish the weakness from the potential harmful event.

Answer: ________________________________________

**R03** — A signed-in model reviewer requests permission to publish a release. Why might the system refuse?

Answer: ________________________________________

**R04** — A service asks for a password and a separately memorized PIN. Is that necessarily MFA? Explain.

Answer: ________________________________________

**R05** (critical) — A fictional team must choose between manually entering an OTP and a correctly configured origin-bound security key. Which better resists verifier impersonation, and why?

Answer: ________________________________________

**R06** — Why should a fictional engineer read training metrics using ordinary permissions rather than unrestricted administrative authority?

Answer: ________________________________________

**R07** — A fictional test portal suffers a password leak. Why does a different password on the code-hosting account help?

Answer: ________________________________________

**R08** — Why can a password manager display a saved dummy password while a well-designed password-verification service does not need to display it?

Answer: ________________________________________

**R09** (critical) — A dummy token appeared in a fictional build log and the log was later hidden. Is the token necessarily safe? What should the owner do if this were real?

Answer: ________________________________________

**R10** (critical) — A fictional worker receives its dummy API key through an environment variable. Why is this not enough to establish secure secret handling?

Answer: ________________________________________

**R11** — A model artifact has a SHA-256 value. Can the digest be decrypted to recover the original artifact? Explain.

Answer: ________________________________________

**R12** — A trusted verification key validates the signature for a fictional release manifest. What claim is supported, and what claim is not?

Answer: ________________________________________

**R13** — A fictional download and its advertised hash agree, but both came from an unverified source. Can you identify the legitimate publisher from this alone?

Answer: ________________________________________

**R14** (critical) — A fictional notebook process has read permission on an unlocked encrypted dataset. Why could compromise of that process disclose the dataset?

Answer: ________________________________________

**R15** (critical) — Why must a fictional encrypted workstation recovery credential be protected from disclosure but still retrievable by an authorized custodian?

Answer: ________________________________________

**R16** — A fictional signed library contains a logic defect that leaks data. Does signature verification rule this out?

Answer: ________________________________________

**R17** (critical) — An unexpected fictional message claims to be support and asks for a recovery code. How do you verify it safely?

Answer: ________________________________________

**R18** (critical) — A fictional service listens on all IPv4 interfaces but has no known external route. Can you conclude it is reachable from the Internet?

Answer: ________________________________________

**R19** — Two fictional users can reach the same dashboard port. Why should only one be allowed to delete a model report?

Answer: ________________________________________

**R20** — A fictional synchronized folder loses a report and the deletion is mirrored. Why is another recovery mechanism needed?

Answer: ________________________________________

**R21** — A fictional usable backup is at 13:20 and an incident occurs at 15:05 on the same day. What is the potential loss interval?

Answer: ________________________________________

**R22** (critical) — A restored synthetic file has the expected length but a different SHA-256 digest. Can you accept it as the intended version? Explain what evidence is needed.

Answer: ________________________________________

**R23** — A fictional laptop stores a backup on a second partition of the same disk. Does that protect against total disk failure?

Answer: ________________________________________

**R24** (critical) — A fictional inference log replaces names with stable customer codes. Can you call it anonymous without further assessment?

Answer: ________________________________________

**R25** (critical) — A read-only audit screen unexpectedly requires an administrator credential. What do you do?

Answer: ________________________________________

**R26** — A fictional dashboard says backup enabled, but no restore has been demonstrated. What can you conclude?

Answer: ________________________________________

---

### Retake answer key — open after attempting the retake

| Retake item | Minimum answer checkpoint |
|---|---|
| R01 | Confidentiality. |
| R02 | Missing resource-level access enforcement is the vulnerability; unauthorized report disclosure is the threat event. |
| R03 | The reviewer may lack publish permission even though authentication succeeded. |
| R04 | No. Both are knowledge factors in this scenario. |
| R05 | The origin-bound security key; the cryptographic response is tied to the intended verifier, unlike a transferable manually entered code. |
| R06 | Reading metrics needs only narrow permissions; limiting authority reduces the blast radius. |
| R07 | The exposed portal password cannot directly be reused as the code-hosting password. |
| R08 | The vault supports authorized retrieval; the verifier checks a candidate using a salted password hash. |
| R09 | No. Copies may persist; report and follow authorized revocation/rotation and impact assessment. |
| R10 | The value may leak through process/diagnostic boundaries and still needs scoped access, lifecycle and exposure controls. |
| R11 | No. It is a one-way digest, not encrypted artifact contents. |
| R12 | Integrity and association with that signing key; not automatic absence of malicious behavior. |
| R13 | No. Matching hashes do not independently authenticate the publisher. |
| R14 | The OS supplies plaintext to authorized reads; the process can misuse its existing permissions. |
| R15 | It may be necessary to regain access, and someone possessing it may also unlock protected data. |
| R16 | No. The signature does not attest to every possible behavior or absence of defects. |
| R17 | Do not disclose or follow supplied links; contact support using an independently known approved channel and report as appropriate. |
| R18 | No. Routing, filtering, forwarding and related conditions must also be established. |
| R19 | Network access does not establish resource-specific authorization. |
| R20 | Synchronization can propagate destructive changes; a retained recoverable version is needed. |
| R21 | 15:05 − 13:20 = 1 h 45 min, or 105 minutes (40 min to 14:00, then 65 min to 15:05); actual loss depends on changes and recovery. |
| R22 | No. Verify the intended version, actual contents and trusted expected digest using a recorded method. |
| R23 | No. Both partitions share the physical disk failure domain. |
| R24 | No. Stable codes and auxiliary information can permit linkage to individuals. |
| R25 | Stop, mark the item restricted and use a synthetic alternative; no elevation or bypass. |
| R26 | Only that the dashboard reports enabled; recovery effectiveness remains unverified. |

Use the same binary scoring and safety rules. Reasoning must still meet the corresponding original checkpoint; for the retake time calculation use the new times. Keep the new score separate.

## 8. Coverage map and progression

| Lesson | Original question coverage |
|---|---|
| [01 — confidentiality integrity availability and threat models](01-confidentiality-integrity-availability-and-threat-models.md) | Q01, Q02, Q26 |
| [02 — accounts authentication authorization and mfa](02-accounts-authentication-authorization-and-mfa.md) | Q03, Q04, Q05 |
| [03 — least privilege admin root and access boundaries](03-least-privilege-admin-root-and-access-boundaries.md) | Q06, Q25 |
| [04 — password managers and safe credential handling](04-password-managers-and-safe-credential-handling.md) | Q07, Q08 |
| [05 — secrets api keys environment variables and leak prevention](05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Q09, Q10 |
| [06 — hashing checksums encryption and digital signatures](06-hashing-checksums-encryption-and-digital-signatures.md) | Q11, Q12, Q13 |
| [07 — disk encryption and data at rest](07-disk-encryption-and-data-at-rest.md) | Q14, Q15 |
| [08 — software updates trusted downloads and package provenance](08-software-updates-trusted-downloads-and-package-provenance.md) | Q13, Q16 |
| [09 — malware phishing and untrusted files or commands](09-malware-phishing-and-untrusted-files-or-commands.md) | Q17 |
| [10 — firewall basics and safe local service exposure](10-firewall-basics-and-safe-local-service-exposure.md) | Q18, Q19 |
| [11 — backups restore points and recovery verification](11-backups-restore-points-and-recovery-verification.md) | Q20, Q21, Q22, Q23 |
| [12 — personal data redaction and safe sharing of logs](12-personal-data-redaction-and-safe-sharing-of-logs.md) | Q24 |

Questions sample key concepts rather than exhaust every detail of the lessons. The guided and independent laboratory evidence, final project and integrated mastery review assess additional practical skills. In particular, a written description of a backup or sanitized log does not demonstrate successful execution.

### Before moving to the final module review

- [ ] I completed the closed-notes attempt and recorded my actual score.
- [ ] I scored at least 23/26 on an independent attempt.
- [ ] I answered all ten safety-critical questions correctly.
- [ ] I reviewed every error and uncertainty using fresh examples.
- [ ] I preserved the original attempt and separate retake evidence.
- [ ] I have not included real credentials, personal data or restricted system details.
- [ ] I have separately recorded the project assessment result and mandatory gates.
- [ ] I have recorded practical restrictions and outstanding work honestly.

Proceed to [module-review-and-mastery-check.md](module-review-and-mastery-check.md) only after meeting the applicable formative gate. The final review integrates theory, independent practical replay and project evidence. If the formative gate is not met, revisit the relevant lessons and reassess before progressing. Do not infer overall module mastery from this file alone.
