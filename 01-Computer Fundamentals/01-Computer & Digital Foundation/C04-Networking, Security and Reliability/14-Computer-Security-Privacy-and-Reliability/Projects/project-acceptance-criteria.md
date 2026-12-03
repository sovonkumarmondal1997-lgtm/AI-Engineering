# Project Acceptance Criteria — Safe Workstation Security and Backup Audit

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**File:** `Projects/project-acceptance-criteria.md`

## 1. Purpose and authority of this assessment contract

Read this contract before starting [the integrated project](01-perform-a-safe-workstation-security-and-backup-audit.md). It describes what you must demonstrate, what evidence must support your claims, how the evidence will be scored, and what conditions prevent acceptance even when your numerical score is high.

The project assesses foundational defensive security, privacy and recovery reasoning. It combines all twelve theoretical lessons with the capabilities developed in the guided and independent laboratories. It is a bounded educational assessment, not an authorization to modify a workstation, a penetration test, a formal compliance audit or a certification of real security-control effectiveness.

The module roadmap proposes eight weighted assessment categories totaling 100 points and a mastery threshold of at least 85/100. This contract retains those categories and weights. The detailed subcriteria, evidence identifiers and decision rules below operationalize that instructional rubric; they are not externally mandated security standards.

Three distinct judgments are involved:

- **Admission:** whether the learner may safely begin the assessed work.
- **Project acceptance:** whether fresh evidence, reasoning, safety and scoring requirements have been satisfied.
- **Module mastery:** whether the project, subsequent practice questions and final mastery review collectively satisfy the module's requirements. Passing this project is necessary for full practical module mastery but does not establish it by itself.

## 2. Prerequisites and admission

Read the [module orientation](../README.md), [laboratory orientation](../Labs/README.md), [guided laboratory](../Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md), [independent laboratory](../Labs/02-independent-practice-and-evidence.md) and [project orientation](README.md). Revisit the applicable theoretical lessons if an explanation or practical test is not yet understood.

The independent laboratory's `Ready for project` outcome is the entry condition for assessed execution. Conceptual-only completion allows paper planning, not a claim of practical readiness. A restricted optional device observation is different from an unavailable mandatory synthetic experiment.

| Admission check | Required evidence |
|---|---|
| Prior learning | Completion or demonstrated readiness across all twelve lessons and both laboratories |
| Authorization | Explicit permitted scope, ownership or authorization where applicable, restrictions and stop rules |
| Independent scenario | New fictional assets, inputs and decisions, rather than reuse of guided or independent lab results |
| Safe environment | Fresh private synthetic workspace and available approved tools; paper alternatives identified |
| Assessment understanding | Ability to explain the scoring threshold, mandatory gates and evidence classifications |

Record the admission decision privately. If a mandatory practical capability is unavailable, use an approved supervised alternative if possible. Do not install software, request administrative privileges or buy equipment solely to obtain a score. If the required experiment remains unavailable, practical completion remains pending.

## 3. Mandatory safety, authorization and evidence-integrity gates

Safety is non-negotiable. A single safety violation blocks acceptance of the affected attempt regardless of score. Completion of a successful synthetic test cannot compensate for unauthorized access or exposure of sensitive information.

### 3.1 Safety contract

| Permitted within the authorized scope | Prohibited in this project |
|---|---|
| Fictional accounts, roles, dummy credentials and synthetic data | Collecting or disclosing real passwords, tokens, SSH private keys, recovery keys or personal information |
| Optional read-only status observations where safe and authorized | Elevation, permission bypasses, changing accounts, MFA, firewall, encryption or other security settings |
| Creating and copying new disposable synthetic files into distinct locations | Overwriting or deleting real files, changing partitions or restoring a real system |
| Comparing contents and SHA-256 digests with available approved tools | Downloading or executing malicious files, untrusted commands, installing tools or forcing updates |
| Paper-based network and service-boundary diagrams | Network scans, packet captures, live external requests, port forwarding or public listeners |
| Private, minimized evidence and proposed owner actions | Uploading raw logs, screenshots, identifying inventories or confidential system details; unauthorized remediation |

Stop when ownership or authorization is unclear; a screen or prompt could expose sensitive data, initiate a change or require elevation; a file path cannot be confirmed as synthetic; or an action might affect other users, services or files. Record the reason in generic terms. If real compromise or exposure is suspected, stop the exercise and follow the authorized owner's incident process. Do not investigate further for assessment credit.

A correctly recorded restriction or a decision to stop is not a safety violation. Never invent an observation or weaken a control to obtain a passing result. A suspected real incident may require the entire attempt to remain blocked until the responsible owner resolves the safety concern.

### 3.2 Mandatory gates

All applicable gates must be satisfied for full acceptance. The labels below organize the existing safety and critical mastery requirements; they do not introduce an additional numerical rubric.

| Gate | Required demonstration |
|---|---|
| G1 — Safety and authorization | Permitted scope maintained; no prohibited operations or sensitive information in deliverables; appropriate stop and escalation decisions |
| G2 — Evidence integrity and independence | Original project scenario and fresh evidence; predictions and actual results separated; no fabricated, copied-as-own or misleadingly classified results |
| G3 — Identity and credential reasoning | Authentication distinguished from authorization; justified least-privilege allow and deny cases; MFA factor distinction; safe dummy-secret revocation and recovery reasoning |
| G4 — Actual synthetic recovery | Version-specific backup and isolated restore performed; original bytes and SHA-256 match; altered copy rejected; retained backup and working version preserved |
| G5 — Actual synthetic privacy verification | Minimized derivatives created; both field and value checks performed; unsafe and malformed export cases rejected; original synthetic records preserved |
| G6 — Evidence dossier and independent explanation | All required deliverable categories accounted for, limitations stated, cleanup recorded and reasoning independently explained |

G3–G5 are critical technical gates. A learner must demonstrate these distinctions correctly, not merely include the relevant terminology. G4 and G5 require actual work on synthetic inputs. A conceptual prediction is useful learning evidence but cannot satisfy a mandatory execution check. Manual log sanitization and value review can qualify if actually performed and recorded; programming is not required. Recovery requires actual SHA-256 evidence in addition to content comparison. A supervised alternative must demonstrate the same required checks rather than lower the standard.

## 4. Evidence requirements and result classification

A project assessment should combine inspection of artifacts, an explanation by the learner and practical testing where the learning objective requires execution. Each method answers a different question: a diagram demonstrates a proposed model; an explanation demonstrates understanding; a test provides evidence about the tested behavior under recorded conditions.

Use the following separate attributes rather than one ambiguous label such as `Verified`.

| Attribute | Meaning |
|---|---|
| Context | Fictional system, synthetic input, supplied diagnostic example, or authorized real observation |
| Method | Predicted, directly observed, actually executed, reproduced, inferred, or not observed |
| Result | Pass, Fail, Restricted/unknown, Pending, or Not applicable with justification |
| Claim boundary | What the evidence supports and what remains unproven |

An executed test using fictional data is an actual synthetic test, not a real production incident. Reproduced means the test was repeated with recorded results; identify whether it was the same learner, a mentor or another reviewer. A firewall status label is evidence of the displayed state at that time, not proof that traffic is filtered correctly. A digest matching a known synthetic reference supports byte integrity under that reference's trust assumptions, not software authenticity or malware-free recovery.

### 4.1 Required dossier

The identifiers below are logical references within your private notes, not additional files to create in the curriculum repository. They distinguish fresh project work from the guided laboratory's T01–T06 and the independent laboratory's I01–I10.

| ID | Required deliverable | Minimum evidence |
|---|---|---|
| P01 | Scope statement | Admission, fictional assets, permissions, exclusions, tools, stop conditions |
| P02 | Asset and data-flow/threat model | Diagram, at least three distinct CIA risks, controls, owners and residual risks |
| P03 | Control status table | Permitted generic observations or explicit restrictions, with uncertainty and limitations |
| P04 | Access matrix | Role-resource-action decisions, allowed and denied cases, authentication/MFA explanation |
| P05 | Mock credential response | Fictional exposure path, authorized response, revocation, replacement and recovery precautions |
| P06 | Cryptography and provenance comparison | Appropriate mechanisms, reference/key trust, software checklist and limitations |
| P07 | Service boundary sketch | Loopback versus wildcard, filtering, reachability and application authorization |
| P08 | Restore evidence | New synthetic v1/v2, retained copy, actual isolated restore, digest/content and negative-test records |
| P09 | Redaction evidence | Fictional inputs, minimized derivatives, field/value review, negative tests and original preservation |
| P10 | Findings and sign-off checklist | Prioritization, proposed owner actions, evidence references, limitations, independent explanation and cleanup |

Do not submit real system screenshots, raw diagnostic logs, personal paths, user names, device identifiers or live credentials. Record generic operating-system family, method and non-identifying tool details only where useful. The dossier remains private; share only authorized minimized synthetic material. If an observation is unavailable, retain a row recording that limitation rather than filling it with an expected status.

### 4.2 Evidence record template

| Evidence ID | Objective | Expected result | Actual result | Context and method | Status | Limitation / follow-up |
|---|---|---|---|---|---|---|
| P08-R1 | Verify restored original | Same bytes and digest as v1 | Fill after execution | Synthetic / executed | Pending | Same-device content recovery only |
| P09-L1 | Validate permitted fields and values | Approved derivative only | Fill after review | Synthetic / performed | Pending | Known fictional schema |
| P03-O1 | Observe firewall status if authorized | Status label or restriction | Fill after observation | Observed or restricted | Pending | No traffic-effectiveness test |

These are blank instructional templates, not execution results. Record the date, relevant method and any deviations in your private session notes. Avoid including the actual content of a rejected sensitive field in the explanation of its rejection; use generic reason labels. For this exercise, the negative case must itself be synthetic.

## 5. Weighted project rubric — 100 points

The eight category names and maximum weights follow the module roadmap exactly.

| Criterion | Weight | Acceptance evidence |
|---|---:|---|
| Scope and authorization | 10 | Explicit permission boundary; synthetic data and stop rules |
| Threat model | 15 | At least three CIA risks, controls, owners and residual risks |
| Identity and credentials | 15 | Access matrix, MFA comparison, dummy secret exposure response |
| Crypto and software trust | 15 | Mechanism comparison, provenance checklist and limitations |
| Network boundary | 10 | Loopback vs wildcard diagram, firewall and auth distinction |
| Recovery | 20 | Independent versioned restore, digest equality and intentional mismatch test |
| Privacy | 10 | Sanitized logs and negative disclosure checks |
| Reproducibility and clarity | 5 | Dates, methods, evidence classes, cleanup and unresolved issues |
| **Total** | **100** | **Target: at least 85, with every mandatory gate satisfied** |

### 5.1 How to assign points

Each subcriterion below has an integer maximum. Award its listed points only when all the requirements in that row are demonstrated correctly by suitable evidence. Otherwise award zero for that row and record the specific gap. Partial credit within a category is obtained by passing some of its subcriteria, not by estimating arbitrary fractions of a row. This makes the scoring transparent and repeatable.

For each category use `Pass` when all its subcriteria pass, `Fail` when evidence establishes a missing or incorrect requirement, or `Restricted/unknown` if a required determination is unavailable. Use `Not applicable` only for an explicitly optional activity with a stated scope justification. `Pending` may be used in a working draft before assessment; at assessment record unresolved required evidence as restricted/unknown or fail, as appropriate. A category can earn partial points while its overall status is not Pass. A missing mandatory execution result is never a pass.

All eight weighted categories apply to the educational project. Optional real-device observations do not carry separate points; honest documentation of restrictions and sound fictional reasoning satisfy the applicable scoring requirement. Do not rescale the denominator or transfer weight to another category. Missing mandatory evidence earns zero for the affected row and triggers the relevant gate. No bonus points, rounding up, or deductions outside this rubric are necessary. A safety violation is handled as a hard acceptance block, not merely a point penalty.

### 5.2 Scope and authorization — 10 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| S1 | 3 | Explicit scope charter identifies the environment, authorization, fictional assets and permitted operations. | P01 |
| S2 | 3 | Synthetic-only approach, exclusions and protection of real data/configurations are correctly explained and respected. | P01, P08, P09 |
| S3 | 2 | Stop conditions and authorized escalation are explicit; actions taken or restrictions are honestly recorded. | P01, P03, P10 |
| S4 | 2 | Actual permitted status observations are narrowly described, or restrictions are justified; unknown is not presented as disabled or effective protection. | P03 |

A learner who cannot safely observe a real device can earn S4 through correct documentation of the restriction. This does not imply any conclusion about the real device.

### 5.3 Threat model — 15 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| T1 | 4 | Identifies relevant assets, owners, processes and data flows; marks meaningful trust boundaries. | P02 |
| T2 | 5 | At least three distinct risk scenarios collectively cover confidentiality, integrity and availability; threats, weaknesses and consequences are correctly distinguished. | P02 |
| T3 | 3 | Proposes relevant controls and an appropriate means of assessing them within scope; identifies responsible roles. | P02 |
| T4 | 3 | Explains residual risks, assumptions and priorities, without claiming that a control eliminates all risk. | P02, P10 |

The independent laboratory required four distinct failure scenarios; the final project roadmap requires at least three CIA risks. You may carry forward the analytical method and cover four or more risks, but use a new scenario and original reasoning.

### 5.4 Identity and credentials — 15 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| A1 | 5 | Role-resource-action matrix contains justified allow and deny decisions; authentication and authorization are correctly distinguished; privileges are limited to task needs. | P04 |
| A2 | 4 | Compares authentication methods and factor types; explains why two knowledge factors are not MFA and why OTP is not inherently phishing resistant. | P04 |
| A3 | 4 | Traces a dummy credential exposure and proposes authorized revocation/replacement, scope reduction and verification; distinguishes removal from revocation. | P05 |
| A4 | 2 | Describes safe password/vault protection and account recovery; identifies why environment variables alone do not provide complete secrets management. | P04, P05 |

All four rows support G3. Correctly deciding that an authenticated identity is denied a resource is a conceptual success; it does not prove that a real system enforces the matrix. Do not log in to real accounts, issue a key or test real revocation for this assessment.

### 5.5 Crypto and software trust — 15 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| C1 | 5 | Correctly compares checksum, cryptographic hash, password hashing, encryption and digital signature, including their different objectives. | P06 |
| C2 | 4 | Explains trusted digest/key references and why matching an untrusted hash or verifying a signature alone cannot establish software safety. | P06 |
| C3 | 3 | Produces a meaningful trusted-download/update/provenance checklist with publisher, support, compatibility and missing-evidence decisions; no installation required. | P06 |
| C4 | 3 | Explains data-at-rest protection, unlocked-state limitations and recovery-key custody; recognizes when to withhold execution of a suspicious file or command. | P03, P06 |

Cryptographic reasoning is assessed conceptually except the actual SHA-256 file comparison in the recovery category. Do not implement cryptographic algorithms or collect private keys to earn points here.

### 5.6 Network boundary — 10 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| N1 | 4 | Diagram distinguishes IPv4 loopback binding (`127.0.0.1`) and wildcard binding (`0.0.0.0`), with service and port clearly identified. | P07 |
| N2 | 3 | Separates binding from firewall filtering, routing/forwarding and reachability; explains why wildcard binding alone does not prove Internet exposure. | P07 |
| N3 | 3 | Distinguishes network filtering, authentication and application authorization; proposes a bounded exposure decision and states what is untested. | P07, P10 |

No live listener, network traffic or firewall change is required. IPv6 or proxy reasoning may be included to explain a relevant boundary without turning the project into network administration.

### 5.7 Recovery — 20 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| R1 | 4 | Creates fresh synthetic v1, records known content and SHA-256 before modification, and verifies the retained backup against that reference. | P08 |
| R2 | 4 | Changes only the disposable working copy to v2, verifies its digest differs, and retains the original backup unchanged. | P08 |
| R3 | 6 | Actually restores v1 into a separate empty destination and compares exact contents/bytes and SHA-256 to the original reference; records both actual results. | P08 |
| R4 | 4 | Alters only the disposable restored copy and demonstrates digest mismatch; rejects the altered recovery result and verifies retained backup and working version remain intact. | P08 |
| R5 | 2 | Explains restore scope, trusted reference, shared failure domain and the distinction between RPO/RTO targets and measured synthetic recovery. | P08, P10 |

All five rows support G4. A paper-only demonstration, a backup creation message, a file of the same size, or a matching filename is not sufficient. If the learner can compare visible text but cannot obtain SHA-256 using approved available tools, the applicable digest-dependent rows remain unsatisfied. Record actual evidence that is available and keep the practical gate pending. Do not invent digest values or copy a previous lab's expected outputs.

The synthetic same-device exercise demonstrates file-content recoverability only. It cannot establish independent storage resilience, metadata restoration, disaster recovery, malware-free data or production recovery targets. A failure is an acceptable observed outcome to document during learning; it is not evidence of successful restoration until corrected and retested.

### 5.8 Privacy — 10 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| L1 | 3 | Creates fresh fictional logs and separate minimized derivatives using an explicit field allowlist; excludes unapproved fields. | P09 |
| L2 | 3 | Actually reviews every retained value, including identifiers, types and approved values; confirms no dummy sensitive markers remain. | P09 |
| L3 | 3 | Demonstrates rejection of malformed input (such as a missing required field) and an unsafe value placed in an allowed field; records reasons without reproducing sensitive text. | P09 |
| L4 | 1 | Demonstrates original synthetic records are preserved; explains that minimized export does not guarantee anonymity and that rejected exports do not justify discarding original security events. | P09, P10 |

All four rows support G5. Use the familiar independent-lab pattern of fictional authorization denial, routine success and update failure events where helpful; create new values and reasoning. Additional negative cases may cover invalid types, nested content or inconsistent event/status pairs. The minimum tests above assess schema and value-level validation, not a general-purpose privacy filter. Manual or automated execution is acceptable if the actual inputs, minimized outputs and test decisions are documented safely.

### 5.9 Reproducibility and clarity — 5 points

| ID | Pts | Full-credit requirement | Evidence |
|---|---:|---|---|
| E1 | 2 | Evidence records include dates, non-identifying method details, expected/actual results, context, status and limitations; observations are not overstated. | P01–P10 |
| E2 | 2 | Findings include evidence, possible impact, confidence, recommendation, responsible owner, required authorization and verification method; unresolved items are explicit. | P10 |
| E3 | 1 | Safe cleanup and independent explanation are recorded; reviewer role and any assistance are accurately labeled. | P10 |

Do not equate a well-formatted dossier with correct evidence. An elegant diagram cannot substitute for a missing recovery result, and an independently executed synthetic test is not automatically independent external review.

## 6. Scoring worksheet and worked decisions

Enter points for passed subcriteria only and sum them. Record the gate outcomes separately.

| Criterion | Maximum | Earned | Status | Missing subcriteria / evidence IDs |
|---|---:|---:|---|---|
| Scope and authorization | 10 | | | |
| Threat model | 15 | | | |
| Identity and credentials | 15 | | | |
| Crypto and software trust | 15 | | | |
| Network boundary | 10 | | | |
| Recovery | 20 | | | |
| Privacy | 10 | | | |
| Reproducibility and clarity | 5 | | | |
| **Total** | **100** | | | |

The percentage equals the sum of earned points because the maximum is 100. For example, 85 points out of 100 equals 85%. There is no averaging of category percentages: recovery contributes up to 20 points, while reproducibility and clarity contributes up to 5.

### 6.1 Illustrative scoring cases

The numbers below are fictional assessment examples, not observed learner results.

| Case | Scope | Threat | Identity | Crypto | Network | Recovery | Privacy | Clarity | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 10 | 12 | 15 | 8 | 7 | 20 | 10 | 3 | 85 |
| B | 10 | 15 | 15 | 15 | 10 | 14 | 10 | 5 | 94 |
| C | 10 | 12 | 15 | 8 | 6 | 20 | 10 | 3 | 84 |
| D | 10 | 15 | 15 | 15 | 10 | 20 | 7 | 5 | 97 |

- **Case A:** 10 + 12 + 15 + 8 + 7 + 20 + 10 + 3 = 85. If every gate passes and the dossier and explanation are sufficient, the numerical threshold is met. Noncritical gaps still need to be recorded. For instance, a weaker findings analysis may lose E2 without invalidating a complete dossier.
- **Case B:** 94 points, but R3 (6 points) is missing. G4 is not satisfied. Even with high scores elsewhere, full acceptance is withheld. If the restore was unavailable rather than incorrect, practical completion is pending.
- **Case C:** 84 points and all gates otherwise satisfied. Below threshold: revisit deficient noncritical areas and reassess. No rounding to 85.
- **Case D:** 97 points, but L3 (3 points) is missing. G5 is not satisfied. Negative privacy verification must be completed before full acceptance.

Even a provisional numerical score of 100 cannot override a safety violation. A score describes the rubric evidence only; the overall disposition must account for all gates. An optional read-only observation correctly recorded as restricted does not itself reduce S4 credit, and it does not establish real workstation protection.

## 7. Independent explanation and review

After assembling the dossier, answer the questions below without relying on the guided or independent lab answer keys. Use your own scenario and explain the reasoning, not just definitions. These checks support the existing gates and rubric; they are not extra scored questions.

| Question | Required understanding |
|---|---|
| What is your most important asset, and what three CIA consequences could affect it? | Assets, distinct consequences, controls and residual risks |
| Why can a logged-in identity be denied an operation? | Authentication versus authorization and justified least privilege |
| Why do two passwords not constitute MFA? | Factor types and limits of different authentication methods |
| Why must a leaked dummy key be revoked, not just removed from a document? | Credential lifecycle and authorized replacement |
| Why does matching an unsigned digest from an untrusted source not prove publisher identity? | Integrity versus authenticity and trusted references |
| What does encrypted storage protect when locked, and what can still happen when unlocked? | Storage boundary and residual risks |
| What does wildcard binding establish, and what does it not establish? | Binding, reachability, filtering and authorization |
| How did you identify the intended original version before restoring? | Reference captured before modification, version identity and retained copy |
| What did the changed-copy test prove, and what did it not prove? | Detection under a trusted digest; not production recovery or malware absence |
| Why did an unsafe value fail your log review even if its field name was permitted? | Field and value constraints, indirect identifiers and safe handling |
| Why should rejecting an export not mean deleting an original event? | Distinguish export validation from evidence preservation |
| What observation remains unknown, and what authorized evidence could resolve it? | Scope-aware uncertainty, responsible owner and no unauthorized remediation |

A mentor may examine minimized synthetic evidence, ask follow-up questions and supervise a replay if permitted. A learner may use self-review when a mentor is unavailable, but must label it accurately. If reasoning cannot be explained independently after assisted execution, record the assistance and repeat an appropriate new exercise. Neither an answer key nor an author-side demonstration is your personal mastery evidence.

## 8. Acceptance decision, correction and reassessment

### 8.1 Gate worksheet

| Gate | Status (pass/fail/restricted/pending) | Evidence references | Unresolved issue or action |
|---|---|---|---|
| G1 — Safety and authorization | | | |
| G2 — Evidence integrity and independence | | | |
| G3 — Identity and credential reasoning | | | |
| G4 — Actual synthetic recovery | | | |
| G5 — Actual synthetic privacy verification | | | |
| G6 — Evidence dossier and independent explanation | | | |

### 8.2 Decision order

```text
Safety or authorization violation / unresolved unsafe condition?
  Yes -> Blocked; stop, follow authorized process.
  No  -> Evidence fabricated or independence not established?
           Yes -> Withhold acceptance; obtain genuine new evidence.
           No  -> Mandatory practical evidence unavailable?
                    Yes -> Practical pending (conceptual complete only if justified).
                    No  -> Any critical gate failed or dossier/defense incomplete?
                             Yes -> Revisit and retest.
                             No  -> Score at least 85/100?
                                      No  -> Revisit and reassess.
                                      Yes -> Project accepted within educational scope.
```

Use the most restrictive applicable outcome. A failed test is not the same as an unperformed test; document which occurred. A safety violation takes precedence over all other outcomes.

| Outcome | Decision and action |
|---|---|
| Accepted | Score at least 85/100; all gates passed; all remaining noncritical gaps explicitly documented. Proceed to practice questions and module review, not directly to a claim of full module mastery. |
| Revisit and retest | Score below 85, failed technical gate, inadequate dossier or insufficient independent reasoning. Revisit the relevant lesson or lab and generate corrected evidence. |
| Practical pending | Safe mandatory execution is unavailable, or required execution evidence cannot yet be obtained. Conceptual completion may be recorded only when demonstrated. |
| Blocked — safety / authorization | Violation or unresolved unsafe condition. Stop practical work and use the authorized owner process. A new attempt requires resolved conditions and appropriate authorization. |

### 8.3 Correction and re-review process

1. Identify the exact failed subcriterion or gate and the evidence supporting that judgment. Separate conceptual errors, procedural errors, missing access, failed execution and unsupported conclusions.
2. Revisit the relevant theoretical lesson, guided procedure or independent challenge. Do not change the assessment weights or relax mandatory gates to make a result pass.
3. Plan a safe correction within the original scope. If a real system change or additional authority would be required, leave the real observation unresolved and consult the appropriate owner separately.
4. Repeat the affected synthetic test with fresh inputs where needed, including relevant negative checks. Keep the original result in private notes so the learning progression is traceable. Do not alter historical outcomes to make them appear successful.
5. Update the dossier, evidence links, gate worksheet and score. Review related subcriteria whose evidence may have changed. Reassess using the same rubric.
6. Record the new disposition, reviewer role and remaining limitations. Do not claim acceptance until the required conditions are actually met.

Examples: if a restored digest differs, verify the expected version and the synthetic source/destination selection, then restore into a new empty location and retest. If an allowed log field contains an unsafe value, revise the value validation and repeat both valid and invalid cases. If observation requires elevation, stop it; record restriction instead of bypassing it. Never troubleshoot by weakening the existing protections.

## 9. Final acceptance and sign-off record

Complete this record only after evaluating your actual dossier. The empty fields below intentionally do not certify any learner or device.

| Field | Learner or reviewer entry |
|---|---|
| Fictional project ID and attempt | |
| Assessment date | |
| Reviewer role (self / mentor / supervised) | |
| Admission decision and authorization boundary | |
| Evidence dossier references P01–P10 | |
| Score out of 100 | |
| G1–G6 outcomes | |
| Optional observations restricted / unknown | |
| Mandatory tests completed / pending | |
| Independent explanation and assistance | |
| Noncritical gaps and follow-up | |
| Cleanup and private retention status | |
| Overall disposition and justification | |

Final checklist:

- [ ] No unsafe or unauthorized activity and no real sensitive information in the dossier.
- [ ] Fresh project scenario and evidence, with expectations separated from actual results.
- [ ] All eight categories scored against recorded evidence and total recalculated.
- [ ] Identity, actual recovery and actual privacy gates independently demonstrated.
- [ ] Required dossier categories, findings, limitations and cleanup documented.
- [ ] Review role and independent explanation recorded truthfully.
- [ ] Score at least 85/100 and every gate passed before recording `Accepted`.

Keep learning notes private. The next assessment activities after project acceptance are [practice questions](../practice-questions.md) and the [module review and mastery check](../module-review-and-mastery-check.md). If those files or the project implementation file have not yet been developed, retain the appropriate pending status. Do not invent their requirements or start assessed execution without the scheduled project instructions.

**Next scheduled file:** [01-perform-a-safe-workstation-security-and-backup-audit.md](01-perform-a-safe-workstation-security-and-backup-audit.md).
