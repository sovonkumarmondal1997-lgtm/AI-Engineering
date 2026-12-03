# Laboratory Orientation — Computer Security, Privacy and Reliability

| Curriculum level | Location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `14-Computer-Security-Privacy-and-Reliability/` |
| Current file | `Labs/README.md` |
| Learning phase | Laboratory orientation |

## 1. Purpose of the laboratory phase

You have reached the practical phase of Module 14. The twelve theoretical lessons introduced the principles of security, privacy and recovery. The laboratory phase teaches you to apply those principles to a bounded scenario, collect trustworthy evidence, recognize uncertainty and explain what your evidence does and does not establish.

A laboratory is a controlled learning environment. An audit, in this module, is a limited review of authorized observations and evidence against stated learning criteria. It is not a professional security certification, a penetration test, a vulnerability assessment, a compliance audit or permission to make a workstation more secure by changing its settings.

The central question is not simply **“Is this computer secure?”** It is **“What specific claim can I support, using what evidence, within what authorization and limitations?”** For example, observing that a firewall is enabled establishes a limited configuration observation. It does not demonstrate that every unwanted connection is blocked. Restoring a synthetic text file and checking its bytes establishes a narrow recovery capability in the exercise. It does not establish recovery from a failed physical disk.

Read this document before either laboratory. It defines the common admission rules, learning approach, evidence requirements and transition criteria. The two laboratory files provide the actual procedures. Do not attempt to perform a full audit using this orientation alone.

### 1.1 Learning outcomes

After completing both laboratories, you should be able to:

- Define an authorized scope and recognize when an activity must stop.
- Model assets, trust boundaries, confidentiality, integrity and availability risks, controls and residual risks.
- Reason about authentication, authorization, least privilege and credential protection using fictional identities and resources.
- Record permitted workstation status observations without modifying settings or disclosing private information.
- Distinguish cryptographic integrity checks, publisher trust, encryption and software safety.
- Explain service binding, firewall filtering and application authorization without actively testing a network.
- Restore a known synthetic version, verify the restored content and digest, and detect a deliberately changed disposable copy.
- Construct and review sanitized synthetic log derivatives, including malformed-input handling.
- Independently repeat the workflow, report deviations and communicate evidence limitations.

### 1.2 Practical learning philosophy

```text
Theory and prerequisite review
              |
              v
   Scope and safety admission
              |
              v
  Predict -> Observe or simulate -> Compare
              |                         |
              v                         v
     Record evidence            Explain discrepancy
              |                         |
              +-----------+-------------+
                          v
             Review limitations and risks
                          |
                          v
             Independent replay and review
                          |
                          v
              Project readiness decision
```

Predict before acting. Observe only what is permitted. Compare the actual result with the prediction, including unexpected outcomes. Preserve the distinction between what you know and what you infer. Repeat only if the activity remains safe and authorized.

## 2. Laboratory structure and learning sequence

The original laboratory subtree is preserved below. The numbering of the lessons and laboratory filenames is not a single shared numbering system.

```text
Labs/
├── 01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

| File | Purpose | Expected learning evidence |
|---|---|---|
| `README.md` | Establish scope, safety, resources, workflow and evidence rules | Completed admission and readiness decisions |
| [01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md](01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md) | Apply the integrated workflow with guidance | Threat model, access matrix, status observations or restrictions, restore and privacy evidence |
| [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md) | Repeat with a different invented scenario and new data | Independent risk register, new restore evidence, negative cases, redaction checks and reflection |

The module [README](../README.md) places the laboratory phase after Lessons 01–12 and before the project. Keep your [learning notes](../learning-notes.md) throughout. The supporting file may not yet be available during curriculum development; use the private note template in Section 8 in the meantime, without creating new curriculum paths.

Follow the order above, with this README first even though it is listed last in the directory tree. Read the guided laboratory fully before starting. Do the independent laboratory only after reviewing the guided results. Do not reuse guided answers as if they were independently produced evidence.

The roadmap suggests **3–5 focused hours for the laboratory phase as a whole**, adjustable to mastery. A possible allocation is 20–30 minutes for orientation, 90–150 minutes for guided work, and 70–120 minutes for independent work. These are planning estimates, not time limits or assessment criteria. Stop immediately when an unsafe condition arises, regardless of remaining time.

## 3. Prerequisites and readiness diagnostic

This phase assumes you have studied all twelve theoretical lessons. Earlier modules on digital data, storage, operating systems, filesystems, runtime environments and networking supply the underlying concepts. Terminal familiarity is helpful but no shell, administrator account or Python programming expertise is required to start.

| Lesson to revisit | Readiness checkpoint |
|---|---|
| [01 — CIA and threat models](../01-confidentiality-integrity-availability-and-threat-models.md) | Identify an asset, threat, vulnerability, control and residual risk. |
| [02 — Accounts and MFA](../02-accounts-authentication-authorization-and-mfa.md) | Explain why an authenticated user may still be denied an action. |
| [03 — Least privilege](../03-least-privilege-admin-root-and-access-boundaries.md) | Explain why routine work should not require elevated authority. |
| [04 — Password managers](../04-password-managers-and-safe-credential-handling.md) | Distinguish a recoverable vault from a password verifier; never reveal a real password. |
| [05 — Secrets and API keys](../05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Explain why removing a leaked key from a file does not revoke it. |
| [06 — Cryptographic mechanisms](../06-hashing-checksums-encryption-and-digital-signatures.md) | Explain why a matching hash needs a trustworthy expected digest. |
| [07 — Disk encryption](../07-disk-encryption-and-data-at-rest.md) | Explain why unlocked storage remains accessible to appropriately privileged software. |
| [08 — Software trust](../08-software-updates-trusted-downloads-and-package-provenance.md) | Distinguish origin evidence from a guarantee of safe behavior. |
| [09 — Untrusted files and commands](../09-malware-phishing-and-untrusted-files-or-commands.md) | Explain how to verify a suspicious request without interacting with it. |
| [10 — Firewall basics](../10-firewall-basics-and-safe-local-service-exposure.md) | Distinguish loopback binding, wildcard binding, filtering and authorization. |
| [11 — Backup and recovery](../11-backups-restore-points-and-recovery-verification.md) | Explain why a successful copy is not a verified restore. |
| [12 — Privacy and redaction](../12-personal-data-redaction-and-safe-sharing-of-logs.md) | Explain why approved field names alone do not guarantee safe values. |

### 3.1 Closed-notes admission questions

Before starting, answer these in your own words:

1. What is the difference between a read-only observation and a security configuration change?
2. What would you do if a security settings page requested elevation or displayed a recovery-key prompt?
3. Can a same-device backup exercise establish that you can recover from total device loss? Why?
4. If a test has not been performed, can its expected output be recorded as an actual result?
5. What makes a log safe to include in a learning evidence packet? Is removing a name sufficient?
6. What is the difference between a fictional role matrix and demonstrated real account authorization?

**Answer checkpoints:** observation does not intentionally modify a setting; stop rather than elevate or reveal credentials; same-device copies share a failure domain; expected and actual results must remain separate; use only permitted, minimized, reviewed synthetic or sanitized evidence; a paper matrix proves reasoning, not real enforcement.

If you cannot explain a checkpoint, revisit the relevant theoretical lesson before attempting its practical task. Passing these questions is only conceptual readiness, not practical mastery.

## 4. Mandatory scope, authorization and stop conditions

### 4.1 Admission contract

Work only on a personally owned or explicitly authorized device. Ownership alone does not grant permission to inspect someone else's accounts, employer-managed data, shared services or protected settings. Respect applicable device-owner and organizational policies. You may complete a paper scenario without inspecting any device.

Record the allowed scope before work begins. Authorization must cover the specific observation or synthetic file operation; it is not a blanket authorization for all security testing. For this laboratory, the maximum scope is permitted read-only status observations, fictional security decisions, and changes only to newly created synthetic files in a private authorized workspace.

| Allowed if authorized | Outside the laboratory scope |
|---|---|
| Paper threat models and fictional permission matrices | Testing real users' permissions or trying to bypass a denied operation |
| Viewing an already available status label without triggering a change | Elevation, password or MFA changes, vault or recovery-key inspection |
| Reviewing fictional software metadata | Downloads, installs, OS updates, restarts or running unknown code |
| Drawing fictional listener and firewall configurations | Starting a listener, probing external or local networks, port scans, packet captures, rule changes or forwarding |
| Creating and restoring a tiny synthetic file in separate new directories | Restoring over real files, changing system restore points or backup schedules, deleting real data |
| Preparing invented logs and a sanitized derivative | Exporting raw logs, screenshots, actual prompts, credentials or personal information |

No malware execution, exploit testing, credential dumping, disk formatting, partition changes, encryption activation/deactivation, firmware changes or cloud resources are required. Do not disable an antivirus, firewall or encryption setting to make a laboratory task work. Normal authorized maintenance outside the exercise remains important; the restriction is not an instruction to neglect updates or backups.

### 4.2 Stop immediately when

- Authorization is absent, unclear, withdrawn or narrower than the proposed activity.
- A dialog requires administrator/root elevation, a password, MFA approval, a real token or a recovery key.
- A tool or settings view may initiate an update, scan, restore, network request or change of protection state.
- A private identifier, secret, unrelated file or real customer record is unexpectedly exposed.
- The target directory is not clearly your new synthetic workspace, or a destination file already exists unexpectedly.
- You encounter signs of a real security incident, data loss, service disruption or a policy conflict.

Record only a non-sensitive reason and mark the activity `Restricted / not observed` or `Pending`, as appropriate. Do not investigate a real suspected compromise as a classroom exercise. Follow the owner's established incident reporting process through an authorized channel. Never copy a real secret into learning notes, even to illustrate a finding.

### 4.3 Scope decision workflow

```text
Is this operation specifically authorized?
    No / unclear --> STOP; record restriction
    Yes
     |
Does it remain read-only or affect only fresh synthetic files?
    No / unclear --> STOP; use paper alternative
    Yes
     |
Could it expose secrets, change settings or affect real systems?
    Yes / unclear --> STOP; record restriction
    No
     |
Proceed only as directed in the laboratory file.
Reassess scope before each action.
```

## 5. Tools, environment and cost awareness

### 5.1 Minimum resources

| Resource | Requirement |
|---|---|
| Paper or existing private text editor | Required for diagrams, predictions, evidence and reflection. |
| Authorized private workspace | Required if creating synthetic files; not required for paper-only work. |
| Ordinary file manager and existing editor | Suitable for the GUI recovery route. |
| Existing authorized SHA-256 utility | Use only if already available and permitted, for synthetic files. |
| Existing Python 3 interpreter | Optional for the guided fixture; no third-party library, package installation or coding prerequisite. |
| Authorized workstation status UI | Optional and subject to the admission contract. |

No new hardware, software purchases, administrator privileges, subscriptions, accounts, API keys, cloud resources or internet access are needed to perform the exercises. If an approved interpreter is available, the later fixture uses standard-library functionality. Review the complete fixture before executing it in the guided lab; do not run it with assertions disabled if it uses assertions. Its automatic temporary workspace must be permitted and private. If that cannot be established, use another approved route or mark execution pending.

### 5.2 Cross-platform choices

| Environment | Appropriate route | Limitation to record |
|---|---|---|
| Windows | Approved existing status views, existing file manager and optional approved hash tool | Edition, management policy and feature availability differ. |
| macOS | Approved existing status views and Finder or equivalent existing tools | Hardware, OS release and device management can affect available features. |
| Linux | Existing permitted desktop status views, file manager or approved existing utilities | Distribution and installed tools differ; no elevation to obtain missing status. |
| Managed or shared workstation | Paper scenario and synthetic work only if explicitly permitted | No inference about restricted real settings. |
| Paper-only or no authorized execution environment | Draw boundaries and predict restore/redaction outcomes | Actual execution and digest verification remain pending. |

Do not change operating systems, install a virtual machine, configure WSL, download a hash utility or acquire a different device just to complete these laboratories. The file-specific procedures will describe alternatives. A GUI-based content comparison without a hash utility is not equivalent to byte-digest verification. An existing command-line interface is optional; do not try commands merely because they were shown in a previous lesson.

### 5.3 Workspace boundary

This is a conceptual layout for disposable exercise artifacts, not an addition to the curriculum project tree. Use a fresh private workspace, not an existing directory containing real data. Avoid shared or synchronized locations unless explicitly authorized for synthetic practice. Do not publish or upload the workspace.

```text
<new-private-synthetic-workspace>/
    working/    -- disposable current version
    backup/     -- retained synthetic version
    restore/    -- initially empty restore destination
```

Use fresh directories again for independent practice. Logical names in evidence are sufficient; do not record absolute user paths. Check destination identity and contents before writing. Keep the retained copy unchanged during negative tests. Clean up only known, newly created synthetic artifacts, after recording permitted evidence. If cleanup is blocked or uncertain, record it as pending; do not use broader deletion commands or change permissions.

## 6. What the guided laboratory will integrate

The following map is an orientation, not a substitute for the guided procedure.

| Activity | What you will demonstrate | What it cannot establish |
|---|---|---|
| Admission and scope | You can identify authorized actions and stop rules | Permission for future or unrelated testing |
| Threat model | Risks and controls for fictional assets | Actual vulnerabilities in the learner's device |
| Read-only status observations | Specific labels that are already visible, when authorized | Complete configuration correctness or control effectiveness |
| Identity and secret reasoning | Mock allow/deny decisions, MFA comparison and dummy-key response | Real authentication, permission enforcement or revocation |
| Software trust and phishing reasoning | Ability to identify missing trust evidence and suspicious requests | Actual package safety or detection capability |
| Service exposure model | Understanding of `127.0.0.1` versus `0.0.0.0`, filtering and authentication | Actual local or internet reachability |
| Recovery workflow | Expected original bytes, retained version, isolated restoration, digest and content checks, changed-copy rejection | Independent-media recovery, full system restoration or production recovery objectives |
| Privacy workflow | Approved synthetic fields, safe values and absence of specified dummy markers | Universal anonymization or safe disclosure of arbitrary real logs |
| Evidence and cleanup | Traceable scope, results, limitations and known cleanup status | An organization-wide security certification |

A useful control addresses a specific risk. For instance, limiting service exposure can reduce unwanted network reachability, while authorization governs permitted operations for identities that reach the application. These controls complement one another. Disk encryption, backup protection and recovery verification likewise address different failure modes. No single status or control proves complete protection.

### 6.1 Recovery evidence preview

```text
Known synthetic version 1 + expected digest
                     |
                     v
             Retained backup copy
                     |
         Working version changes to v2
                     |
                     v
        Restore v1 to a new empty location
                     |
                     v
       Compare expected content and SHA-256
                     |
                     v
       Alter only a disposable restored copy
                     |
                     v
           Detect mismatch; record result
```

The expected digest must correspond to the known original, not be derived from the altered file after the fact. Matching bytes and digest support the narrow file-content claim. A mismatch must be investigated, not relabeled as success. A copy in another folder on the same disk is a pedagogical simulation of backup, not protection against loss of that disk. Metadata, permissions, dependencies, backup isolation and application-level recovery are not proven by this exercise. If recording elapsed restore time, describe only the observed synthetic operation; do not declare an RTO or service-level objective met in a production environment.

### 6.2 Privacy evidence preview

Use invented events and dummy markers. The later lab constructs a separate derivative with only approved fields and reviews every retained value. Removing unapproved fields is not enough: an approved field could contain nested information, an unexpected free-text value, or an identifier that permits correlation. If required fields are missing or values are invalid, withhold the malformed derivative and record a safe validation failure, without reproducing the sensitive value. Preserve the synthetic original unchanged. This is a controlled export exercise, not a prescription to discard security events from a production logging system.

## 7. Evidence classification and result interpretation

Use two separate dimensions: **what kind of evidence it is** and **whether the specific test criterion was satisfied**. An actual program execution can operate on a simulated system; record both facts. A paper prediction is not an execution.

| Evidence class or qualifier | Meaning | Example |
|---|---|---|
| Illustrative | Explanatory example only | A diagram of a hypothetical firewall |
| Expected | Predicted result, stated before the test | Restored digest should match the original |
| Synthetic | Fabricated inputs, not real personal or system data | A new text file containing invented content |
| Simulated | Model or fictional scenario, not live enforcement | A mock permission matrix |
| Supplied | Evidence provided to the learner, not collected by them | A fictional status card in a lab |
| Observed | Directly seen within permitted scope | An already displayed firewall status label |
| Executed | A specified operation was actually run | A copy and hash comparison in the synthetic workspace |
| Reproduced | Independently rerun with recorded conditions | Repeating the restore using new synthetic content |
| Inferred | Reasoned interpretation from evidence | A same-device backup shares the disk failure domain |
| Unknown / restricted / pending | Evidence is unavailable, restricted or not yet collected | No authorized disk-encryption status view |

For each criterion, use `Pass`, `Fail`, `Restricted / not observed`, `Pending`, or `Not applicable` with a specific justification. `Pass` requires evidence matching the criterion and appropriate evidence class. A successful paper reasoning task can pass a conceptual criterion; it cannot pass a mandatory execution criterion. A deliberately damaged synthetic copy being rejected is a successful **negative test** if rejection was the expected behavior and actually occurred. A failed restore is a failed positive test even if the failure itself teaches something useful.

A missing status is not a disabled control. An observed enabled status is not a verified effective control. A hypothesis is not a root cause. A result collected by someone else is supplied evidence; do not label it as your own execution. Independent verification must identify the reviewer or replay method in a non-identifying way and the specific claim verified.

## 8. Private session record and evidence templates

Complete a session record for each lab. The tables below are templates, not pre-completed findings. Retain the notes privately. Share only a minimized derivative if separately authorized; do not upload real screenshots, raw logs or confidential configuration details.

### 8.1 Session header

| Field | Learner entry |
|---|---|
| Session ID | `<invented ID>` |
| Date | `<actual session date>` |
| Lab | `Guided` or `Independent` |
| Scenario | `<fictional scenario>` |
| OS family | `Windows / macOS / Linux / paper-only / unknown` |
| Scope approval | `<permitted scope or paper-only; no names>` |
| Tool availability | `<approved tools or unavailable>` |
| Workspace | `Fresh private synthetic workspace / not used` |
| Planned checks and stop conditions | `<brief summary>` |
| Deviations and restrictions | `<non-sensitive description>` |
| Cleanup status | `Completed / pending / not applicable`, with reason |

Do not record hostnames, usernames, device serial numbers, actual IP/MAC addresses, actual local paths, email addresses, account IDs, tokens, cookies, passwords or recovery keys. If the task requires an identifier, invent a clearly fictional case label unrelated to real people or devices.

### 8.2 Risk and access reasoning templates

| Risk ID | Fictional asset | Threat / weakness | CIA impact | Proposed control | Residual risk | Evidence / owner role |
|---|---|---|---|---|---|---|
| `<ID>` | `<asset>` | `<scenario>` | `<C/I/A>` | `<control>` | `<remaining risk>` | `<evidence class / fictional role>` |

| Fictional role | Resource | Action | Expected allow/deny | Reason |
|---|---|---|---|---|
| `<role>` | `<asset>` | `<action>` | `<decision>` | `<minimum necessary permission>` |

The access matrix is a model. Do not attempt a real denied operation to validate it. The guided lab specifies a minimum of three distinct risks; independent work requires at least four failure scenarios.

### 8.3 Observation and test evidence

| Control or check | Expected or question | Actual status or result | Evidence class | Status | Limitation |
|---|---|---|---|---|---|
| `<control>` | `<question>` | `<fill after observation>` | `<observed/restricted>` | `Pending` | `<scope>` |
| `<test ID>` | `<prediction>` | `<fill after execution>` | `<synthetic/executed or simulated>` | `Pending` | `<scope>` |

Use the guided lab's T01–T06 test IDs when recording its six evidence categories. If a later procedure includes additional checks, record those under distinct IDs without reusing or changing the guided identifiers. For recovery record the expected version, trusted reference digest if available, observed digest, content comparison, negative-test outcome and method. For redaction record approved fields, value constraints, synthetic marker checks, malformed-input result where required, and whether the original remains unchanged. A hash of a synthetic file may be retained; do not hash real secrets or identifiers for inclusion in evidence.

### 8.4 Finding and reflection template

```text
Finding ID: <invented identifier>
Claim: <narrow observation or hypothesis>
Evidence: <class, test ID, permitted result>
Limitation: <what remains unknown>
Potential impact: <reasoned consequence, not assumed incident>
Recommendation: <proposed next step for authorized owner>
Required authorization: <owner role / approval required>
Verification method: <safe check that could support the claim>
Remediation performed: None (outside laboratory scope)
```

Reflect on one corrected misconception, one uncertainty, one safety decision and one change you would make to your reasoning in the independent lab. Do not confuse documenting a recommendation with implementing it.

## 9. Worked orientation example — interpreting evidence

The following example is fictional and is not a report about your workstation.

A learner invents a model manifest containing a version label and two synthetic values. They draw a workflow in which an ordinary reader can view the manifest but cannot modify it. They imagine a local dashboard and predict that binding to IPv4 loopback restricts direct listening to that interface. They do not start a service. They also plan to copy the manifest to a separate folder, modify only the working version and restore the retained version.

| Claim | Evidence in this fictional example | Proper interpretation |
|---|---|---|
| Reader cannot change the manifest | Fictional access matrix | Conceptual authorization design only |
| Dashboard is inaccessible externally | Paper drawing only | Actual reachability unknown; forwarding and other controls not tested |
| Restore works | Learner has only written expected steps | Practical test pending |
| Log sharing is safe | Learner has removed an invented email field but not reviewed other values | Privacy check incomplete |

Suppose a permitted status view is inaccessible. The correct entry is `Restricted / not observed`, not `Firewall disabled` or `Device insecure`. Suppose the expected original digest differs from the restored digest after actual execution. The correct entry is a failed restoration criterion; the next step is to examine the synthetic version and copy selection without touching real data.

The purpose of this example is to demonstrate disciplined claim boundaries. It does not provide pre-filled answers for either laboratory.

## 10. Independent practice and troubleshooting principles

The independent lab requires a genuinely new fictional scenario, such as a local model-manifest workspace or document-review service with a dummy credential. Use new synthetic file contents and a separate workspace. Before referring to guided answers, write predictions, identify at least four failure scenarios (loss, accidental modification, unsafe disclosure and service exposure), and choose corresponding controls. Construct three new fictional log events: authorization denial, routine success and synthetic update failure. Assess a missing required field, either through an executed safe test or an explicitly labeled paper prediction. Record additional indirect identifier risks. Do not copy previous results.

| Symptom during safe practice | First reasoning step | Boundary |
|---|---|---|
| No status view is accessible | Check whether observation is permitted and already available | Do not elevate or search unrelated settings. |
| File-copy operation fails | Confirm the disposable workspace and expected destination | Do not overwrite, broaden permissions or switch to a real folder. |
| Restored content differs | Check the intended version, expected reference and synthetic path | Do not change the reference to make a result pass. |
| Hash utility is unavailable | Use the GUI content comparison or paper alternative | Digest evidence remains pending; do not install tools. |
| Unexpected value appears in a sanitized derivative | Withhold the output and review field/value constraints | Do not publish the raw input or silently claim success. |
| Cleanup cannot be confirmed | Record what remains pending | Do not delete unrelated data or bypass restrictions. |

When a procedure fails, record the observation, distinguish hypotheses from verified causes, and repeat only within safe scope after addressing a known synthetic issue. For a real suspected security incident, stop and follow the authorized process instead of using this troubleshooting table.

## 11. Completion criteria and project readiness

The guided and independent labs are complementary. Guided completion shows that you can follow and explain the workflow. Independent completion shows that you can transfer the reasoning to a different scenario. Both require truthful evidence classification.

### 11.1 Guided lab readiness to progress

- [ ] Admission and stop rules have been documented and followed.
- [ ] The fictional threat model, access matrix and credential-response reasoning are complete.
- [ ] Permitted control observations or explicit restrictions have been recorded.
- [ ] The service-exposure model distinguishes binding, filtering and authorization.
- [ ] Synthetic restore and negative-test evidence are recorded, or execution is explicitly pending.
- [ ] The synthetic log derivative and its checks are recorded, or execution is explicitly pending.
- [ ] Deviations, cleanup and limitations are documented.
- [ ] You can explain the guided reasoning without relying only on the provided answers.

### 11.2 Independent lab exit evidence

Prepare a sanitized risk register, an observations/unknowns table, new restore evidence, negative-test evidence, a redaction checklist and reflection. Explain why each control is appropriate, what it cannot establish, and why the independent scenario is genuinely new. Compare outcomes with the guided lab only after making your own decisions.

Use these distinctions when reporting readiness:

| Outcome | Meaning |
|---|---|
| Conceptual progress demonstrated | Paper or simulated reasoning was completed and checked; practical execution may still be pending. |
| Practical evidence incomplete | A mandatory test lacks sufficient actual evidence, including required hash verification; do not declare full practical mastery. |
| Laboratory evidence complete | All applicable learning evidence, including required actual synthetic execution and negative checks, is recorded; restrictions on optional real-device observations remain explicit. |
| Safety violation or unresolved unsafe condition | Stop; obtain appropriate authorized review before further practical work. |

A restricted optional device observation need not prevent learning from synthetic tests. It does prevent making unsupported claims about that device. Missing mandatory practical evidence is not waived by a correct paper answer. The project has its own acceptance criteria and the module has its own mastery check; this orientation adds no new numerical pass threshold and does not award project marks.

After the guided and independent laboratories, read [Projects/README.md](../Projects/README.md) and [project-acceptance-criteria.md](../Projects/project-acceptance-criteria.md) **before** undertaking the integrated project. Then complete the project, [practice questions](../practice-questions.md) and [module review and mastery check](../module-review-and-mastery-check.md) according to the module learning sequence. During curriculum development, any linked file not yet supplied remains a scheduled curriculum entry, not an available procedure.

## 12. Engineering relevance and next step

These habits transfer directly to later software, data, DevOps, cloud and AI engineering. A model-serving engineer must distinguish reachable endpoints from authorized requests. A data engineer must verify recovery of datasets and metadata rather than rely solely on a backup status. An AI engineer must prevent prompts, credentials and customer data from leaking into diagnostic evidence. In each role, minimal authority, trustworthy observations, explicit uncertainty and tested recovery contribute to reliable engineering decisions.

At this stage, you are learning the foundations of those habits, not implementing production security controls. Keep the scope contract and evidence templates available during both labs.

**Next file — guided laboratory:** [01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md](01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md).

Begin that file only after completing the orientation and readiness diagnostic, and follow its safety admission procedure before attempting any practical activity.
