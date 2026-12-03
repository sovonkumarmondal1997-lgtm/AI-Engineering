# Independent Laboratory — Workstation Security, Privacy and Recovery Evidence

| Curriculum level | Location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `14-Computer-Security-Privacy-and-Reliability/` |
| Current file | `Labs/02-independent-practice-and-evidence.md` |
| Learning phase | Independent laboratory |

## 1. Purpose, prerequisites and independence

In the guided laboratory, you followed a prescribed investigation of a fictional workstation and examined a controlled recovery and privacy exercise. In this laboratory, you must design your own bounded investigation, make predictions before acting, collect fresh evidence and defend the conclusions without relying on the guided answers.

The aim is not to demonstrate that your actual workstation is secure. It is to demonstrate that you can reason about security and reliability, choose an authorized method, test a small claim, recognize missing evidence and explain the limits of your conclusion. A well-documented failed test is useful learning evidence, but it does not satisfy the criterion that failed.

### 1.1 Learning outcomes

By the end of this laboratory, you should be able to:

- Construct an original threat model with at least four distinct failure scenarios, including loss, accidental modification, unsafe disclosure and service exposure.
- Design a least-privilege access matrix and explain credential recovery and revocation without handling actual credentials.
- Separate status observations from configuration correctness and control effectiveness.
- Assess hypothetical software integrity, authenticity, provenance and suspicious requests.
- Reason about service reachability and authorization without starting a service or testing a network.
- Create, retain and restore a new synthetic file version, verify its digest and contents, and detect a changed disposable restoration.
- Construct three independent fictional log events, minimize their fields, validate their values and reject malformed derivatives without disclosing sensitive inputs.
- Produce an evidence packet with predictions, actual results, limitations, findings and an independent reflection.

### 1.2 Entry requirements

Read [laboratory orientation](README.md) and review your own evidence from the [guided laboratory](01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md). All twelve theoretical lessons are prerequisites. Use the following map to identify a gap, rather than rereading everything automatically.

| Lesson | Independent capability |
|---|---|
| [01 — CIA and threat models](../01-confidentiality-integrity-availability-and-threat-models.md) | Identify assets, failure events, weaknesses, impacts and residual risks. |
| [02 — Accounts and MFA](../02-accounts-authentication-authorization-and-mfa.md) | Distinguish login, authorization and recovery. |
| [03 — Least privilege](../03-least-privilege-admin-root-and-access-boundaries.md) | Define minimum permissions and explicit deny cases. |
| [04 — Password managers](../04-password-managers-and-safe-credential-handling.md) | Explain vault protection, unique passwords and recovery limitations. |
| [05 — Secrets and API keys](../05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Design a mock secret lifecycle and exposure response. |
| [06 — Hashes and cryptography](../06-hashing-checksums-encryption-and-digital-signatures.md) | Select appropriate mechanisms and verify a synthetic digest. |
| [07 — Disk encryption](../07-disk-encryption-and-data-at-rest.md) | Identify at-rest protection and residual unlocked-device risks. |
| [08 — Software provenance](../08-software-updates-trusted-downloads-and-package-provenance.md) | Recognize missing trust evidence and defer unsafe installation. |
| [09 — Malware and phishing](../09-malware-phishing-and-untrusted-files-or-commands.md) | Explain safe verification and reporting of a suspicious request. |
| [10 — Firewall basics](../10-firewall-basics-and-safe-local-service-exposure.md) | Distinguish binding, filtering, routing and authorization. |
| [11 — Backup and recovery](../11-backups-restore-points-and-recovery-verification.md) | Verify a specific restored version and explain shared failure domains. |
| [12 — Privacy and redaction](../12-personal-data-redaction-and-safe-sharing-of-logs.md) | Validate an approved export schema and retained values. |

Do not start practical execution if an unresolved unsafe condition from the guided lab remains. If guided practical evidence is pending because an authorized tool is unavailable, you may do the independent conceptual tasks, but both laboratories' missing execution evidence remains pending until an approved method is available.

### 1.3 Working independently

For the first attempt, close the guided answers. You may use this task specification, your own blank notes and previously learned concepts. Produce your own scenario, risk decisions, version contents, log records, predictions and evidence. After documenting your first attempt, consult a relevant lesson or the guided fixture if needed. Record which help you used and why. Using an established hash tool or standard-library function is appropriate engineering reuse; copying an earlier scenario and claiming it as a fresh test is not.

Suggested duration: 70–120 focused minutes, adjusted to mastery. The estimate is not a deadline or a pass threshold.

```text
Review readiness and authorize scope
                 |
                 v
Design a new scenario and predict results
                 |
                 v
Collect permitted observations / model decisions
                 |
                 v
Run new synthetic recovery and privacy checks
                 |
                 v
Compare predictions with actual results
                 |
                 v
Record limitations and resolve safe discrepancies
                 |
                 v
Explain independently -> review -> readiness decision
```

## 2. Admission, resources and safety contract

### 2.1 Choose a permitted route

| Route | Resources | What it can establish |
|---|---|---|
| Paper only | Paper or approved private editor | Conceptual reasoning and expected results, not executed recovery |
| GUI plus existing hash utility | Existing file manager, text editor and approved local SHA-256 utility | Actual synthetic copy, restoration, content and digest results |
| GUI without hash utility | Existing file manager and text editor | Actual synthetic copy and visible content comparison; digest evidence pending |
| Existing Python 3 interpreter | Reviewed standard-library operations; fresh permitted temporary workspace | Actual synthetic byte comparison, hash calculation and automated checks if implemented |

No installation, new account, API subscription, cloud resources, extra hardware or elevated privileges are required. Do not change OS, download a utility or use an online hashing or log-redaction service to satisfy the laboratory. Use only an existing approved tool. An authorized mentor may assist with tool operation, but record that assistance and identify the remaining independent reasoning or execution requirement.

Windows, macOS and Linux have different status views and command environments. Use only the previously reviewed, permitted route from the guided laboratory. If a status screen might cause a check, scan, update or other side effect, skip it. Do not guess command syntax or run a copied command to see what happens. If an existing shell is not familiar, use the GUI route or paper alternative.

### 2.2 Non-negotiable boundaries

The scope permits paper-based reasoning, already authorized read-only status labels and changes to fresh synthetic files that you create. It does not grant permission to remediate a workstation.

- Work only with personally owned or explicitly authorized resources, within owner and organizational policy. Do not inspect other users, corporate systems or unrelated files.
- Do not elevate, change permissions, enable or disable encryption or firewalls, change passwords, retrieve recovery keys, register authenticators, install updates or restart a device for the exercise.
- Do not inspect real environment variables for secrets, open vault contents, collect actual tokens, test actual account permissions or request real MFA approvals.
- Do not run untrusted software, start listeners, connect to external targets, scan ports, capture packets or configure forwarding.
- Never modify, delete, corrupt or restore existing personal or organizational files. Use only your newly created disposable synthetic workspace. No destructive test on the retained backup.
- Do not collect real logs, screenshots, private identifiers or actual network addresses. Never send raw inputs to a cloud service or an AI chat.
- Stop if authorization is uncertain, an elevation or secret prompt appears, a destination is unexpected, a real incident is suspected, or an operation might change system state outside the synthetic scope. Record a generic reason; follow the owner's established process outside the lab if necessary.

A successful practical result cannot excuse a safety violation. Report a violation honestly and do not continue practical work until the condition has been appropriately reviewed. Do not attempt unauthorized corrective actions.

### 2.3 Complete the admission record

Fill this before execution; update restrictions, deviations and cleanup afterward. Use only invented identifiers and non-sensitive descriptions.

| Field | Your entry |
|---|---|
| Session ID | `<new fictional ID>` |
| Actual date | `<date>` |
| Scenario | `<A or B, with your own title>` |
| OS family | `<Windows / Linux / macOS / paper-only / unknown>` |
| Authorized scope | `<permitted activities, no actual owner name>` |
| Tools and route | `<existing approved tools / unavailable>` |
| Guided evidence review | `<completed / gaps remaining>` |
| Fresh synthetic workspace | `<confirmed / not used>` |
| Stop conditions understood | `<yes / no>` |
| Assistance used | `<none or generic description>` |
| Restrictions and deviations | `<fill as applicable>` |
| Cleanup | `<pending until reviewed>` |

Do not include personal file paths, hostnames, actual device identifiers, usernames, organization names or credentials. If no permitted execution route exists, mark the session paper-only and continue with conceptual work.

## 3. Independent challenge — choose and design a new scenario

Choose one of the following starting points. Do not reproduce the worked workstation example from the guided laboratory.

| Scenario | Fictional system | Core constraint |
|---|---|---|
| A — Model manifest workstation | An engineer maintains a tiny text manifest describing a fictitious model version and evaluation label. A reviewer needs to read it but must not modify it. | Protect version integrity and recover the last known good manifest. |
| B — Document review workstation | A fictional local document-review application uses a dummy API credential and records review events. A reviewer needs status information but not document contents or credentials. | Minimize information disclosure and preserve recoverability. |

Both scenarios are paper models. Do not train a model, run an inference service, use actual documents or make an API call. Invent the model or service name, three or more assets, roles, data flows, new synthetic file contents and a log schema. Select one fictional ordinary user, one reviewer and one owner or maintenance role. Include a process identity if your scenario needs one; define the authority it actually requires.

### 3.1 Design brief

Write a short description answering:

1. What legitimate operation is the system supposed to perform?
2. Which data must remain confidential, accurate and available?
3. Who is permitted to read, modify, export or recover the synthetic artifact?
4. Where are data stored and how do they move between identities, processes and storage?
5. What assumptions are you making about the OS, firewall, package source and backup protection? Which are unverified?
6. What is outside your authorization and what would cause you to stop?

### 3.2 Draw your own data-flow and trust-boundary diagram

Include an ordinary identity, application or process, working artifact, retained backup and restore destination, a conceptual log-export recipient and a possible network entry point. Draw arrows for authorized data movement. Mark places where authority changes, data crosses a boundary or a different trust decision is required. Indicate whether each component is a paper assumption or a synthetic local artifact.

Use this blank planning frame, not a ready-made solution:

```text
[Your fictional actor / identity]
             | <operation + boundary>
             v
[Your fictional process] ---- <flow> ---- [Your fictional resource]
             |
             +---- <other flow(s) you define>

Add backup, restore, log export and conceptual network boundaries.
Label who is allowed to act and what remains unverified.
```

### 3.3 Construct a risk register

Create at least four distinct entries. The required failure categories are **loss**, **accidental modification**, **unsafe disclosure** and **service exposure**. You may include additional risks such as an untrusted dependency, credential reuse or lost recovery access. Explain how the failure arises in your specific scenario rather than repeating the category name.

| Risk ID | Asset and failure event | Weakness / precondition | CIA impact and consequence | Likelihood / impact reasoning | Proposed control | Residual risk | Evidence class / responsible role |
|---|---|---|---|---|---|---|---|
| R01 | `<loss>` | | | | | | |
| R02 | `<accidental modification>` | | | | | | |
| R03 | `<unsafe disclosure>` | | | | | | |
| R04 | `<service exposure>` | | | | | | |

Use qualitative labels such as low, medium or high with reasons. Do not invent measured incident probabilities. If several risks share one cause, explain the relationship rather than counting repeated descriptions as independent threats. For each proposed control, specify how an authorized owner might later verify it; do not perform real effectiveness testing here.

Select your highest-priority risk and explain why it ranks above one other risk. Identify one control that improves confidentiality but does not guarantee availability, and one recovery control that cannot undo a disclosure.

## 4. Identity, software trust and exposure investigations

These are independent paper decisions. Do not perform a live test of access denial or launch a service.

### 4.1 Access matrix and credential reasoning

Define the legitimate responsibilities of each fictional role. Evaluate at least six role-resource-action combinations, including both permitted and denied actions. Consider reading the artifact, modifying its version, reading a sanitized derivative, reading a raw input, restoring a retained version and changing a system setting. Decide which actions are required and which must be denied by default. For system settings, the lab itself grants no change authority, regardless of a fictional role.

| Case | Identity / role | Resource | Requested operation | Expected decision | Reason and enforcement layer |
|---|---|---|---|---|---|
| A01 | | | | | |
| A02 | | | | | |
| A03 | | | | | |
| A04 | | | | | |
| A05 | | | | | |
| A06 | | | | | |

Explain the difference between an authenticated identity and an authorized action. Compare two fictional login arrangements (for example, password plus OTP versus suitably configured phishing-resistant authentication). Identify the factors, the remaining risks and why recovery procedures matter. Explain why a password manager vault and a password verifier have different purposes.

Design a secret-response plan for a fabricated credential called `DEMO_NOT_A_SECRET`. Assume it has been accidentally included in a fictional repository history. Identify the authority that would revoke or rotate it, the order in which access is contained and replacement is authorized, and the follow-up verification required. Do not create, revoke or rotate a real key. Explain why deleting the text from the current file would not be enough and why environment variables alone do not guarantee secrecy.

### 4.2 Software integrity and suspicious request

Invent a package name and two mock source descriptions. In one, the expected digest is independently trusted; in the other, the artifact and its digest originate from the same untrusted description. On paper, compare what a match can establish in each case. Add a fictional signature or provenance claim with insufficient signer or build identity evidence. Decide whether installation should be deferred and identify the missing evidence. Do not download anything.

Write a short maintenance plan that accounts for patch urgency, supported versions, compatibility, authorized scheduling and recovery if an update fails. Treat this as a planning artifact only.

Imagine that an unexpected message asks a reviewer to approve an MFA notification or run an unreviewed command to obtain the artifact. Describe a safe verification channel and a refusal/reporting decision. Do not draft a realistic phishing lure, contact anyone, open links or execute commands. Explain why a valid TLS connection or a malware-protection status label alone would not prove that an untrusted request is safe.

### 4.3 Network boundary model

Using the service in your diagram, compare the following two hypothetical configurations. Port 8000 is an illustrative port; do not start a listener or inspect real traffic.

| Configuration | Direct listener scope | Other conditions required for reachability | Application authorization requirement | What is untested? |
|---|---|---|---|---|
| IPv4 `127.0.0.1:8000` | `<your prediction>` | | | |
| IPv4 `0.0.0.0:8000` | `<your prediction>` | | | |

Draw a conceptual request path with client, network path, firewall, listener and application permission decision. Explain why a wildcard IPv4 bind alone does not prove internet accessibility. Discuss forwarding or a proxy as a separate hypothetical condition and mention that IPv6 listeners may require separate analysis. Explain why an authorized local user could still be denied an application action. Do not assume the filtering order in your diagram represents every OS implementation; the drawing is a conceptual set of checks, not a packet-processing trace.

## 5. Optional observations — real status and unknowns

This task is optional for real-device observation, but recording the evidence boundary is required. Use the guided lab's approved status-only routes if already permitted. Recheck authorization independently; earlier permission does not automatically extend to a new session. If paper-only, mark every real status row restricted or not observed with a reason; use fictional policies for conceptual reasoning, not invented real results.

| Control | Actual permitted label or `Not observed / restricted` | Evidence class | Narrow supported claim | What remains unknown? |
|---|---|---|---|---|
| Own account boundary | | | | |
| MFA / credential handling (paper policy only or safe approved label) | | | | |
| Disk protection | | | | |
| Update status | | | | |
| Malware protection | | | | |
| Firewall status | | | | |
| Backup status / scope | | | | |

Manually transcribe generic labels only. Do not capture screenshots or collect raw outputs. Never reveal recovery codes, keys, actual account identifiers or actual device details. Distinguish `off` (only if actually and safely observed) from `unknown`. An encryption status, for example, does not establish that all data copies are protected, or that an unlocked process cannot read plaintext. A reported backup status does not establish what versions are recoverable. These are observations, not compliance judgments.

If a real concerning condition is noticed, stop the affected activity, record only a generic restriction or finding, and use the owner's authorized procedure outside the laboratory. Do not diagnose a real incident as part of this assignment.

## 6. Independent recovery experiment — create fresh evidence

### 6.1 Challenge specification

Create a new, small synthetic text artifact for your chosen scenario. It must have different contents from the guided exercise. A model manifest might contain a made-up version, a fictional label and a small invented count; a document-review scenario might contain a fictional configuration version and a made-up review setting. Do not copy an existing file or use actual model weights, documents or customer information.

Choose a fresh, private, permitted workspace. Use separate working, backup and restoration locations; the following is an illustrative logical layout, not a change to the curriculum project tree.

```text
<fresh-independent-workspace>/
├── working/       # your current version
├── backup/        # retained original version
├── restore/       # initially empty
└── recheck/       # optional second empty restore location
```

Your task is to demonstrate that version 1 remains recoverable after the working artifact changes to version 2. You must also demonstrate that your verification method can detect a deliberately changed disposable restored copy. The retained backup must never be modified during the negative test. All operations are on artifacts that you created for this laboratory.

### 6.2 Predict before acting

Record the intended version-1 text privately. Decide how you will create the exact version-1 bytes, including line endings and encoding if relevant. A digest depends on bytes, not merely visible text. Do not guess the hexadecimal SHA-256 value. Predict the equality or inequality relationships, then obtain the reference from the known original before making any changes.

Fill the table before execution. The comparison target for each digest is the trusted version-1 reference, which you must preserve separately from the mutable working and restored artifacts.

| Stage | Your predicted relationship (equal / unequal) | Actual digest comparison | Actual content comparison | Result |
|---|---|---|---|---|
| Retained backup vs original v1 | | | | Pending |
| Modified working v2 vs original v1 | | | | Pending |
| Restored v1 vs original v1 | | | | Pending |
| Deliberately changed restored copy vs original v1 | | | | Pending |
| Retained backup after negative test vs original v1 | | | | Pending |
| Working v2 after restoration vs recorded v2 | | | | Pending |

Explain why the expected digest must not be recomputed from an incorrect restored file and substituted for the original reference. The aim is to detect a mismatch, not to make every comparison pass.

### 6.3 Select and perform a safe method

Use a method learned in Lesson 11 and the guided laboratory. This independent challenge specifies the required outcomes rather than supplying a complete executable solution. Your own method must satisfy the following sequence and safety boundaries.

1. Establish the fresh workspace and verify it contains no unrelated files. Record the intended v1 content, create it in the working location, and obtain its SHA-256 digest using an existing permitted tool. Store the reference in private notes or protected memory for this exercise.
2. Copy v1 to the new backup location. Check its digest and contents against the original. If either comparison fails, stop this test and investigate within scope before proceeding.
3. Change only your own working artifact to a different invented v2. Record its content and digest where available. Check that its digest differs from v1. A same-length change is a useful optional example: file size alone is not a sufficient integrity check.
4. Restore the retained v1 into an empty destination, not over the working version. Check its content and SHA-256 digest against the known v1 reference. Record the actual comparisons.
5. Alter only the disposable restored copy, using new fictional text. Verify that the content/digest comparison rejects the altered version. Do not change the retained backup or original expected reference.
6. Verify that the retained backup remains identical to v1 and the working artifact remains v2. If you choose to restore again, use a fresh empty destination and verify against the original reference.
7. Record results, limitations and cleanup status. Do not report a pass for any operation that did not run or any missing comparison.

**GUI route:** Use the existing editor and file manager to create and copy your own synthetic artifact. Open only the new synthetic copies to compare contents. Use an existing authorized local hash utility if available. Do not upload files for hashing. If no approved digest tool exists, record actual visible-content results and mark SHA-256 evidence pending. Visible text equality is not proof of exact byte equality.

**Optional Python route:** If an existing interpreter is permitted and you understand the operations, adapt the reviewed guided fixture to your own version strings and case. The standard-library functions below are a tool reference, not a script or completed solution. You may ask a mentor to explain an unfamiliar operation, but must document the assistance. Do not run an unreviewed generated program.

| API from prior lessons | Intended use in your solution | Boundary |
|---|---|---|
| `tempfile.TemporaryDirectory` | Create a fresh disposable directory and clean up on normal context exit | Use only if the temporary location is approved and private; do not add external links or unrelated files. |
| `pathlib.Path.write_bytes` | Create or modify known synthetic bytes | Confirm the target is the intended fresh synthetic file; never target an existing real file. |
| `pathlib.Path.read_bytes` | Compare actual file contents | Read only the newly created exercise artifacts. |
| `hashlib.sha256(data).hexdigest()` | Calculate the digest of known bytes | No real secret, personal data or external input. |
| `shutil.copyfile` | Copy contents from the retained version to a new destination | It can overwrite a destination; check that the destination is absent. Content copying does not establish metadata preservation. |
| `time.perf_counter` | Optional elapsed time measurement | Report only the measured operation, not an end-to-end production RTO. |

If reusing assertions, run with assertions enabled; do not use an optimized interpreter mode that disables them. Prefer explicit checks that report a generic failure rather than silently continuing. Verify your script contains no network calls, real paths, environment-variable inspection or administrative operations before running it. Use the guided fixture as a reviewed reference only after your own plan is recorded.

**Paper route:** Draw the version and copy relationships, fill predicted outcomes and explain why the comparisons are necessary. Record the execution columns as `Not executed / pending`. Paper reasoning cannot establish the actual digest, byte equality or rejection behavior.

### 6.4 Recovery evidence sheet

| Evidence item | Your result |
|---|---|
| Logical artifact name and intended version | |
| Method / tool and evidence class | |
| Reference SHA-256 for known v1 (if computed) | |
| Actual retained backup SHA-256 | |
| Actual v2 SHA-256 | |
| Actual restored v1 SHA-256 | |
| Actual changed restored copy SHA-256 | |
| Backup and working-version preservation checks | |
| Content comparison method and outcome | |
| Optional elapsed restore time and measured boundary | |
| Limitations, deviations and any pending checks | |

Record the full digest when you actually compute it; never invent or copy the guided example's digest. If you retain a synthetic reference file, keep it in the authorized workspace until verification is complete. A matching digest supports content integrity relative to the trusted reference, not publisher authenticity, malware absence or complete system recovery. A changed-copy rejection demonstrates the expected negative case only.

### 6.5 Recovery objective reasoning (paper exercise)

Invent a backup schedule, an incident time and recovery completion time for your fictional service. Use a single time zone and make the incident and backup order explicit. Choose a target RPO (maximum tolerable data-loss interval expressed in time) and target RTO (desired maximum recovery duration) before calculating results.

For your scenario, calculate:

- Potential data-loss interval = incident time minus the last valid recoverable point.
- Observed or fictional end-to-end recovery duration = recovery completion time minus the defined start of recovery/disruption measurement. Define that starting boundary explicitly.
- Whether each interval satisfies its corresponding target, with reasons.

Do not equate a potential time window with the number of bytes or transactions lost. A last scheduled backup is not necessarily the last valid backup. If validity is unknown, the recovery point is unknown. The following is an arithmetic calibration example, separate from your own scenario: a valid recoverable point at 08:15 and an incident at 09:00 produce a 45-minute potential loss window. An RPO of 30 minutes would not be met under these assumptions. A recovery from 09:00 to 09:20 takes 20 minutes, which is within a 25-minute target if those times cover the defined end-to-end recovery boundary.

Explain what would need to change to protect against physical disk loss: separate failure domains, appropriate backup access controls and key custody, and a permitted recovery test against the intended failure. Do not purchase or connect storage, change backup settings or simulate real device failure. The same-device exercise is intentionally not a production backup solution.

## 7. Independent privacy experiment — minimize and validate three events

### 7.1 Invent a schema and input records

Create three fictional log records for your scenario. Each must represent a different event:

- An authorization denial.
- A routine successful operation.
- A synthetic update failure.

These are invented records; do not obtain them from your device, application or actual security log. Use invented case IDs that cannot identify real people or devices. Include fabricated sensitive fields in the private mock inputs, such as a dummy token (`DEMO_NOT_A_SECRET`), an invented address at `example.invalid`, or a plainly fictional confidential text marker. Never use even a partially redacted real secret.

Choose an approved derivative schema before processing the inputs. The roadmap allows event code, status, synthetic case ID and time when needed. Decide whether time is necessary for the recipient's purpose. If you include it, constrain it to a small invented set or a validated synthetic format and explain why correlation matters. Do not add unrestricted message or metadata fields.

| Field | Required / optional / excluded | Allowed value domain or format | Reason for retention or exclusion |
|---|---|---|---|
| Event code | | | |
| Status | | | |
| Synthetic case ID | | | |
| Time (if justified) | | | |
| Private mock sensitive fields | Excluded | None in output | |

Specify the event/status combinations before testing. If you use numeric status values, require the intended integer type, not a string or Boolean that happens to compare equal to a number in a programming language. If your service does not use HTTP, use an invented event status vocabulary and label it as such rather than calling it an HTTP status code. Use a small, explicit set of allowed synthetic IDs or a constrained format with a separate review of actual values. A format match alone does not establish that an ID cannot identify someone.

### 7.2 Construct a separate derivative

Do not edit the original synthetic records in place. Produce a new minimized representation for each valid record. Apply the following independent requirements, using a manual method or an optional implementation adapted from Lesson 12 after your first plan is complete:

```text
Invented private input
         |
         v
Check required fields and approved value rules
         |
         +-- invalid --> Withhold derivative; record safe test outcome
         |
         v
Select only approved fields into a new record
         |
         v
Check exact output schema, values and synthetic markers
         |
         v
Review purpose, recipient and disclosure risk
         |
         v
Retain private synthetic derivative as lab evidence
```

The diagram is for this export exercise; it is not a production log collection architecture. Withholding a malformed shareable derivative does not mean destroying or ignoring the underlying event. In production, a separate protected record or bounded validation-failure event may be necessary to preserve security evidence under applicable authorization and retention policy. Do not discard actual events or change logging configurations.

For each of the three valid fictional inputs, verify that every required field is present, every output field is allowed and every retained value is consistent with your stated schema. Check the derivative for every dummy marker that you deliberately included. Inspect the final serialized or written representation as well as individual fields. Confirm that the private synthetic originals remain unchanged. Even a correct field list can contain unsafe values; do not retain unexpected free text or nested values in a field intended to be a simple code.

If you use Python, `json.dumps` can produce a JSON representation of your new record. JSON encoding is not itself redaction. Review all output values and test the written representation. No third-party package is required. A manual approach can construct a fresh table or text record instead; label the result as a manually verified synthetic derivative, not an automated validator.

### 7.3 Negative cases and acceptance tests

Make disposable variations of your synthetic inputs. Do not modify the retained originals. Before each test, predict which criterion should reject the proposed output and what generic failure message or record you will retain. A negative test is successful only when the specified rejection actually occurs; do not count a paper prediction as automated rejection.

| Test ID | Variation | Required behavior | Your prediction / actual outcome |
|---|---|---|---|
| P01 | Valid authorization denial | Emit the approved derivative only | |
| P02 | Valid routine success | Emit the approved derivative only | |
| P03 | Valid update failure | Emit the approved derivative only | |
| P04 | Missing required field | Withhold the malformed derivative; record a generic validation failure | |
| P05 | Dummy sensitive text in an otherwise approved field | Reject the unsafe value; withhold derivative | |
| P06 | Unexpected nested object or list in a simple field | Reject the invalid type | |
| P07 | Invalid event/status combination | Reject the inconsistent record | |
| P08 | Extra non-approved field in otherwise valid input | Exclude the field; verify no dummy marker reaches the derivative | |
| P09 | Original preservation | Verify the original synthetic records remain unchanged after tests | |

For additional practice, test an unexpected newline in an event code or a Boolean in a numeric status field if applicable. Record these as separate checks. A manual test can satisfy the corresponding manual criterion if you actually perform it and document the outcome. If you only predict how software would respond, record it as conceptual reasoning and do not claim that a validator was executed. If manual work cannot be performed safely, mark practical evidence pending.

### 7.4 Privacy evidence sheet

Retain the approved synthetic derivatives and the following evidence, not the raw inputs. Do not paste the invalid field value into a failure note; use a generic label such as `Invalid event value` or `Required field missing`.

| Record or test | Approved fields and value rules satisfied? | Marker check | Actual action (emit / withhold / not executed) | Evidence class and status |
|---|---|---|---|---|
| P01 | | | | |
| P02 | | | | |
| P03 | | | | |
| P04 | | | | |
| P05 | | | | |
| P06 | | | | |
| P07 | | | | |
| P08 | | | | |
| P09 | | | | |

Explain which field was excluded because it was unnecessary, which remaining field could create linkage if used with real data, and why your output is not proof of general-purpose anonymization. Consider metadata, hidden free text, retention and the intended authorized audience. The fact that no known dummy marker remains is evidence for this particular test, not a guarantee against arbitrary sensitive data.

## 8. Consolidate evidence and troubleshoot

### 8.1 Independent evidence register

The guided laboratory uses T01–T06. Keep its records unchanged. Use the independent IDs below to prevent confusing a guided result with a new execution. You may add additional independent IDs; do not overwrite an earlier result when repeating a test. Link P-series evidence to I07–I09 and recovery rows to I04–I06.

| ID | Claim / task | Required evidence class | Prediction | Actual result | Status / limitation |
|---|---|---|---|---|---|
| I01 | Fresh threat model, four risks, access reasoning | Simulated / conceptual | | | Pending |
| I02 | Read-only status observations or explicit restrictions | Observed or restricted | | | Pending |
| I03 | Software trust, secret response and network boundary reasoning | Simulated / conceptual | | | Pending |
| I04 | New backup matches known v1; working v2 differs | Synthetic / executed | | | Pending |
| I05 | New isolated restored version matches v1 content and SHA-256 | Synthetic / executed | | | Pending |
| I06 | Changed copy rejected; retained backup and working v2 preserved | Synthetic / executed | | | Pending |
| I07 | Three valid minimized derivatives and approved values | Synthetic / performed (manual or automated) | | | Pending |
| I08 | Missing fields, unsafe values, invalid types or combinations rejected | Synthetic / performed (manual or automated) | | | Pending |
| I09 | Original synthetic log records preserved; extra fields excluded | Synthetic / performed | | | Pending |
| I10 | Limitations, findings, review and cleanup | Recorded / observed as applicable | | | Pending |

Use `Pass`, `Fail`, `Restricted / not observed`, `Pending` or `Not applicable` with justification. Mark the underlying evidence type separately: illustrative, expected, supplied, synthetic, simulated, observed, executed, reproduced or inferred. Multiple descriptors can apply (for example, synthetic and executed). An independently rerun test should include a method and conditions. Do not claim that someone else reviewed it if there was no independent reviewer.

A successful synthetic execution establishes only the tested synthetic capability. A conceptual exercise may pass a conceptual requirement without establishing live enforcement. A restricted optional observation is not a failed control. A pending mandatory digest test remains pending even if the visible file content appears correct.

### 8.2 Troubleshooting without expanding scope

| Situation | Appropriate next decision | Evidence handling |
|---|---|---|
| Wrong directory or unexpected destination | Stop; verify the fresh permitted workspace; choose a new empty location only if safe | Record the deviation; do not overwrite or delete unknown files |
| File copy failed | Check whether the intended synthetic source and destination were available within scope | Record failure; do not elevate or change permissions |
| Restored digest differs from v1 | Review reference version, encoding, line endings and copy operation using only synthetic files | Preserve the original reference; repeat in a fresh location if appropriate |
| Changed copy was accepted | Review whether the intended bytes changed and the check actually compared the expected digest | Mark the negative test failed until a new successful execution |
| Digest tool unavailable | Perform a permitted visible-content comparison if possible | Mark digest verification pending |
| Invalid log output emitted | Withhold it; review schema and retained values; repeat with new synthetic copies | Record generic failure and corrected test ID, not sensitive values |
| Original record changed | Review whether a new derivative was constructed or original data was edited | Mark preservation check failed; create fresh synthetic input for retest |
| Authorization withdrawn or real incident suspected | Stop practical activity; follow authorized owner process | Record only a non-sensitive reason and remaining pending work |

The safe reasoning loop is: describe the discrepancy, propose a plausible cause, choose a bounded check, compare results, and revise the conclusion. Do not label a plausible cause as proven before testing it. A repeated failed test is still a failure. Keep previous attempts and explicitly identify which retest supersedes a particular conclusion.

### 8.3 Findings and proposed next actions

Produce at least three bounded findings drawn from different parts of your evidence packet. Include one residual risk, one restricted or untested capability (if all optional observations were available, choose a genuine untested effectiveness question) and one supported result. State whether the finding concerns a fictional system, a synthetic test or an authorized observation. Use this template:

```text
Finding ID: <invented ID>
Claim: <specific claim>
Scope: <fictional / synthetic / authorized observed>
Evidence: <test ID, class, actual result>
Potential impact: <conditional consequence>
Limitations: <unknown or untested scope>
Recommendation: <proposed action only>
Responsible role: <fictional owner or authorized role>
Required approval: <authorization needed>
Verification method: <appropriate future check>
Remediation performed: None (outside laboratory scope)
```

Prioritize the findings by justified impact and urgency rather than assuming every unknown is an incident. A recommendation to review backup scope is not evidence that backups are absent. A recommendation to limit service exposure is not evidence that the service is currently reachable from outside the machine. Do not remediate actual systems in this exercise.

### 8.4 Cleanup and retention

After recording evidence, retain only permitted minimized notes and synthetic derivatives in your private learning workspace. Remove only the disposable synthetic files or temporary script you created, using the approved normal method. Do not delete actual logs, backups or files; do not use broad deletion commands or elevate. Temporary directory cleanup may not complete after interruption; check only the known workspace if authorized and record pending cleanup when uncertain. Preserve the evidence needed for your learning review according to the owner policy. Do not publish the packet or upload raw inputs.

Confirm the activity did not intentionally modify any real security setting. If an unexpected effect occurred, document it generically, stop and seek appropriate owner guidance. Do not assert that no side effect occurred if you lack evidence.

## 9. Independent deliverables and assessment

### 9.1 Required private evidence packet

Use your existing private notes or [learning-notes.md](../learning-notes.md) when available. The following are logical artifacts, not additions to the curriculum tree. If a linked supporting document is still scheduled for development, retain the corresponding notes privately until it is available.

| Deliverable | Minimum acceptable evidence |
|---|---|
| Scope and readiness record | Authorization, route, stop rules, tool availability, assistance and deviations |
| Scenario and system diagram | New invented system, assets, flows and trust boundaries |
| Risk register | Four distinct required failures, CIA impact, controls, owners and residual risk |
| Access and credential reasoning | Six role/action cases with allow and deny, MFA/recovery distinctions and dummy-key response |
| Software and network reasoning | Missing trust evidence, maintenance/suspicious-request decision and binding/filtering/authorization comparison |
| Status observations / unknowns | Safe generic labels or explicit restrictions, no invented device state |
| Recovery evidence | Fresh v1/v2, positive restore, digest and content checks, negative case and original/working preservation, or explicit pending status |
| Privacy evidence | Three valid synthetic events, approved derivatives, value/marker checks, negative cases and unchanged originals, or explicit pending status |
| Consolidated register and findings | I01–I10 results, linked test IDs, deviations, limitations and bounded recommendations |
| Independent reflection and cleanup | Explanation in own words, assistance disclosed, cleanup outcome and readiness decision |

### 9.2 Closed-notes defense

Answer these questions without reading the guided answers or the checkpoints below. Use your own scenario to support each response.

1. Which asset mattered most and how did the four required failure scenarios differ?
2. What is one trust boundary in your diagram, and why does authority change there?
3. Why did one authenticated role receive a denial in your matrix?
4. Why does removing a dummy leaked key from a repository not demonstrate revocation?
5. What can a matching digest prove if its reference is supplied by an untrusted party?
6. How would unlocked storage change the risk even if disk encryption were enabled?
7. Why does a wildcard bind not establish internet reachability, and why is filtering not authorization?
8. What evidence identified the correct original version before the working file changed?
9. What did the negative recovery test prove, and what would it mean if it accepted the damaged copy?
10. Why does the same-device restore fail to establish recovery from physical device loss?
11. Why are both approved field names and approved values necessary for a shareable log?
12. What would you do with a malformed derivative while preserving authorized security evidence?
13. Which of your conclusions is inferred or restricted rather than directly demonstrated?
14. Which actual operation, if any, remains pending, and what authorized method could complete it?

After the first attempt, compare your responses with these checkpoints. The checkpoints describe the reasoning expected, not a completed scenario solution.

| Question | Answer checkpoint |
|---|---|
| 1–2 | Identifies concrete assets and distinct loss, modification, disclosure and reachability risks; locates a boundary between identities, components or access domains. |
| 3–4 | Separates identity assurance from action permission and distinguishes file removal from authorized credential invalidation. |
| 5–6 | Limits digest evidence to the reference's trust; explains accessible plaintext through an unlocked system under relevant permissions. |
| 7 | Separates listener scope, path/filtering/forwarding and application permission; no reachability claim without evidence. |
| 8–10 | Uses the known original reference, records a meaningful rejection test, and recognizes shared failure domains and untested recovery scope. |
| 11–12 | Validates both schema and values; withholds unsafe export without assuming the underlying security event should be destroyed. |
| 13–14 | Reports evidence class accurately, acknowledges gaps and proposes only authorized follow-up. |

If you used the guided answers during the first attempt, record the activity as assisted practice and perform a fresh closed-notes explanation using another invented example before claiming independence. Do not repeat exactly the same memorized answer as proof of understanding. If no mentor is available, label review as self-review.

### 9.3 Mastery and progression criteria

Use these as a qualitative readiness gate, not an additional numerical project rubric. The module's project acceptance file and final mastery review define their respective assessment requirements. Safety is mandatory; no score or successful synthetic test overrides a violation.

- [ ] Admission and authorization respected; any unsafe condition resolved through the appropriate process before practical progression.
- [ ] Fresh scenario and four distinct risk entries, with justified controls and residual risks.
- [ ] Independent role matrix, credential response, software-trust reasoning and service boundary explanation completed.
- [ ] Real observations are either permitted and narrowly supported or explicitly restricted; none are invented.
- [ ] Fresh v1/v2 restore actually performed, restored contents and SHA-256 verified, changed-copy mismatch detected and retained versions preserved.
- [ ] Three fresh synthetic log derivatives actually constructed and reviewed, required negative cases rejected, and originals preserved; manual or automated method accurately identified.
- [ ] Predictions, actual outcomes, evidence categories, failure results and limitations correctly separated.
- [ ] Bounded findings, independent explanation, assistance and cleanup recorded honestly.

For conceptual-only work, mark the recovery and privacy execution items pending where not performed. A restricted optional workstation observation does not block otherwise complete synthetic practical work. A visible-content-only restore does not fulfill the required SHA-256 check. Practical mastery remains pending when mandatory execution or negative-case evidence is missing. If a safe alternative is later available, use new synthetic inputs and document the replay.

| Readiness outcome | Meaning |
|---|---|
| Ready for project | All applicable safety, conceptual and mandatory practical evidence requirements are satisfied, including guided laboratory requirements; optional observation restrictions are explicitly documented. |
| Conceptual complete / practical pending | Reasoning is satisfactory but mandatory execution or digest/negative-test evidence is missing. Review the project scope on paper if useful; do not claim practical project readiness or module mastery. |
| Revisit and retest | One or more required checks or explanations failed; review the relevant lesson and retry safely with a new example. |
| Blocked — safety / authorization | An unsafe condition or authorization problem remains; no further practical work until appropriately resolved. |

## 10. Reflection and transition to the project phase

Write a short independent reflection addressing the following questions: Which decision differed from your guided approach? Which risk did you initially overlook? Which prediction was incorrect, or what new limitation did you discover if every prediction matched? What did the changed-copy test and malformed-log test teach you about verification? Which recommendation requires a different owner's approval? How would you explain the limits of your results to a future engineering colleague?

Compare your independent evidence with the guided results only after completing your first attempt. Similar expected outcomes are normal when the mechanism is the same; what matters is new inputs, a fresh workspace, your own reasoning and new actual evidence. Do not claim you independently validated real-world controls just because the synthetic tasks passed.

For later AI engineering, these habits transfer to verifying model artifacts and dataset versions, limiting workload permissions, protecting API credentials and preventing sensitive prompts or completions from being shared in diagnostic records. The laboratory establishes foundations; production recovery, enterprise logging, model platform security and operational response are separate future implementation topics.

**Next scheduled file — project orientation:** [Projects/README.md](../Projects/README.md).

Read the project orientation and its [acceptance criteria](../Projects/project-acceptance-criteria.md) before beginning the integrated project. Use the laboratory readiness decision as your handoff. Do not proceed with project execution while mandatory practical evidence or safety issues remain unresolved. No new curriculum files are required by this laboratory.
