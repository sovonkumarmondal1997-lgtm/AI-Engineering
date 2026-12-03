# Guided Laboratory — Perform a Safe Workstation Security and Backup Audit

| Curriculum level | Location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `14-Computer-Security-Privacy-and-Reliability/` |
| Current file | `Labs/01-perform-a-safe-workstation-security-and-backup-audit-guided-lab.md` |
| Learning phase | Guided laboratory |

## 1. Laboratory objectives and prerequisites

In this laboratory, you will integrate all twelve theoretical lessons into a single bounded workstation security and recovery review. You will learn to reason from assets and trust boundaries to risks and controls, obtain only permitted observations, restore a small synthetic artifact and prepare a safe derivative of an invented diagnostic record.

The word **audit** here means a limited educational review against explicit criteria. It does not mean a professional security assessment, vulnerability scan, penetration test, compliance attestation or authorization to remediate your device. You are not trying to prove that your workstation is secure. You are trying to establish what each piece of evidence supports and what remains unknown.

### 1.1 Outcomes

After the guided work, you should be able to:

- Define an authorized scope, recognize stop conditions and explain why least privilege matters during a security review.
- Draw a threat model, classify confidentiality, integrity and availability (CIA) impacts, propose controls and identify residual risks.
- Distinguish authentication, authorization, MFA, credential revocation, file integrity, publisher trust and storage encryption.
- Compare existing security status labels with fictional expected states without changing any protection.
- Explain loopback binding, wildcard binding, firewall filtering and application authorization as different boundaries.
- Retain an original synthetic file version, recover it into a new location, verify its bytes and SHA-256 digest and detect a changed restored copy.
- Produce a minimized synthetic log derivative, check its permitted fields and values, and reject malformed input.
- Record predictions, actual results, limitations, deviations and cleanup status; explain the procedure independently before advancing.

### 1.2 Prerequisite map

Read [the module overview](../README.md) and [laboratory orientation](README.md) first. Complete the orientation readiness diagnostic. The following lessons provide the concepts you will apply rather than relearn here.

| Lesson | Application in this laboratory |
|---|---|
| [01 — CIA and threat models](../01-confidentiality-integrity-availability-and-threat-models.md) | Asset inventory, risk register and trust boundaries |
| [02 — Accounts, authentication, authorization and MFA](../02-accounts-authentication-authorization-and-mfa.md) | Mock access decisions and MFA comparison |
| [03 — Least privilege](../03-least-privilege-admin-root-and-access-boundaries.md) | Scope restrictions and minimal role permissions |
| [04 — Password managers](../04-password-managers-and-safe-credential-handling.md) | Fictional vault and recovery reasoning |
| [05 — Secrets and API keys](../05-secrets-api-keys-environment-variables-and-leak-prevention.md) | Mock revocation and replacement plan |
| [06 — Hashing and cryptography](../06-hashing-checksums-encryption-and-digital-signatures.md) | Known digest, mismatch detection and signature reasoning |
| [07 — Disk encryption](../07-disk-encryption-and-data-at-rest.md) | Limited storage-protection observation and residual risk |
| [08 — Updates and provenance](../08-software-updates-trusted-downloads-and-package-provenance.md) | Fictional package trust and maintenance decision |
| [09 — Malware and phishing](../09-malware-phishing-and-untrusted-files-or-commands.md) | Offline recognition and safe reporting |
| [10 — Firewall basics](../10-firewall-basics-and-safe-local-service-exposure.md) | Binding and reachability diagram |
| [11 — Backups and recovery](../11-backups-restore-points-and-recovery-verification.md) | Version selection and positive/negative recovery tests |
| [12 — Personal data and logs](../12-personal-data-redaction-and-safe-sharing-of-logs.md) | Field and value validation, safe evidence sharing |

Earlier modules on bytes, filesystems, storage, operating systems, processes, runtimes and networking provide the underlying mental model. No programming expertise is required; the Python fixture is optional and is explained line by line at the operation level.

Allow approximately 90–150 focused minutes, with breaks and additional time for understanding. This estimate is a planning aid, not a completion gate. Read the whole procedure before attempting any activity.

## 2. Step 1 — Admission, resources and safety contract

### 2.1 Choose an authorized route

Use a personally owned or explicitly authorized device and a private workspace only if the specific activity is permitted. On managed or shared devices, the applicable owner policy controls what may be observed or created. Do not assume that an available button or command implies permission.

| Route | Required resources | What you can demonstrate |
|---|---|---|
| A — Paper | Paper or existing authorized text editor | Conceptual decisions and predictions only |
| B — GUI | Existing file manager and plain-text editor, private workspace, optional already-approved SHA-256 tool | Actual synthetic copy and content comparison; digest evidence only if performed |
| C — Python fixture | Existing approved Python 3 interpreter and permitted private temporary storage | Actual synthetic bytes/digest tests and constrained log-validation tests |
| Optional status observation | Already available authorized status views | Narrow real-device status observations, not control effectiveness |

No additional software, account, subscription, external device, internet access, cloud resource or administrator privilege is required. You may combine a paper threat model with either practical route. If a practical route is unavailable, mark its evidence pending rather than substituting invented results. If temporary storage is not clearly authorized and private, do not run the fixture. Do not use a public online hashing site or external code runner for this activity.

### 2.2 Complete the session admission record

Fill this privately before proceeding. Do not record device names, usernames, actual paths, account IDs or other identifiers.

| Field | Learner entry |
|---|---|
| Invented session ID and actual date | Pending |
| OS family, or paper-only | Pending |
| Authorized operations and restrictions | Pending |
| Selected route and already available tools | Pending |
| Private synthetic workspace available? | Pending |
| Optional real status observations permitted? | Pending |
| Stop conditions reviewed? | Pending |
| Cleanup plan | Pending |

If authorization is absent or unclear, stop the affected action and use the paper alternative. The paper route can still establish conceptual progress but cannot fulfill missing mandatory practical evidence.

### 2.3 Non-negotiable safety boundaries

- Use only invented identities, credentials, files and log entries. Do not inspect a password vault, dump environment variables, retrieve a real token, photograph a recovery key or export a real account list.
- Never elevate to administrator/root or change permissions to make a test work. Do not reset passwords, enroll MFA, activate/deactivate encryption, edit firewall rules, disable protection, alter recovery settings, run scans, install packages, trigger updates or restart the device for this lab.
- Do not execute malware, open suspicious attachments or links, start a listener, probe any network, capture traffic or test another system. All network examples are drawings.
- Write only to fresh disposable synthetic files. Never restore over, corrupt or delete a real file. Keep backup and restore destinations logically separate and verify that the restore destination is empty before use.
- Do not save screenshots, raw logs or identifiers as evidence. Use minimal manually transcribed labels; never include actual prompts, personal data, passwords or keys. Keep private notes private; a shareable derivative requires separate authorization.
- Stop when scope is unclear, an elevation/credential/recovery prompt appears, a view may initiate an update or other action, real sensitive data becomes visible, a target path is uncertain or a real incident is suspected. Record a non-sensitive reason. Follow the authorized owner incident process for actual suspected compromise; do not investigate it as a laboratory task.

Normal authorized maintenance outside the exercise remains important. These restrictions apply to this educational session and do not instruct you to defer legitimate security work indefinitely.

### 2.4 Evidence discipline

Record both **evidence class** and **test status**. An executed synthetic test is real execution on fabricated inputs, not live security enforcement. A paper scenario can pass a conceptual criterion but not an execution criterion. Use `Pass`, `Fail`, `Restricted / not observed`, `Pending` or justified `Not applicable`. A missing observation is not a disabled control. An enabled indicator is not demonstrated effectiveness.

```text
Authorized scope?
  |-- no / uncertain --> stop; record restriction or use paper route
  `-- yes --> permitted observation or fresh synthetic operation?
                 |-- no / uncertain --> stop
                 `-- yes --> predict, perform safely, compare, record limitations
```

## 3. Step 2 — Build the fictional workstation threat model

### 3.1 Scenario and asset boundaries

Imagine an AI engineer uses a laptop to read a small model manifest, generate evaluation notes and view a local development dashboard. A retained copy of the manifest supports recovery. All assets and identities are fictional; no actual model, credentials or application is required.

```text
 [Fictional user]
        | authentication
        v
 [Account / role] --- authorization ---> [Application or process]
                                               |             ^
                                    file access|             | optional network
                                               v             | boundary
                                      [Filesystem]    [Local listener]
                                               |
                                               v
                                         [Storage]
                                               |
                                       controlled copy
                                               v
                                    [Retained backup version]
```

The arrows represent data or control flow, not actual connections. Account and application permission boundaries, the network boundary and storage access are distinct. In a real design a backup should be protected against relevant shared failures; in this exercise the backup is only a separate logical folder.

Draw your own version of the diagram. Label the fictional asset owner, reader, editor, process, file, storage and optional listener. Identify which actor may read or modify each resource. Mark the boundary crossed when a process requests access to a file or a client reaches a service.

### 3.2 Construct a risk register

A threat is a potential harmful event or circumstance; a vulnerability is a weakness that may contribute to harm. Risk concerns the potential consequences and likelihood under the stated assumptions. A control reduces a particular risk; residual risk remains after the proposed control. Do not assume a fictional weakness actually exists on your device.

First write three risks yourself, including accidental and adversarial events. Then compare them with the following worked example. The example is supplied, not your own observed evidence.

| ID | Asset / threat / weakness | CIA impact | Proposed control | Evidence to seek / owner | Residual risk |
|---|---|---|---|---|---|
| R01 | Manifest disclosed through unnecessarily shared logs | C | Minimize diagnostic fields and restrict sharing | Synthetic export check / application owner | Identifying values in permitted fields |
| R02 | Manifest modified by a role that only needs read access | I | Least privilege and authorization | Fictional access matrix / resource owner | Compromised editor or incorrect enforcement |
| R03 | Disk failure prevents use of manifest | A | Protected retained version in an independent failure domain; test restoration | Synthetic restore evidence / backup owner | Same-device exercise cannot establish disk-loss recovery |
| R04 (extension) | Dashboard unintentionally reachable from another network | C, I, A depending on actions | Narrow binding, filtering and application authorization | Paper boundary diagram / service owner | Forwarding, misconfiguration or compromised local client |

For each risk, explain what evidence would be needed to support the control's effectiveness. Mark conceptual risk reasoning as `Simulated`, not `Observed`. If you use qualitative priorities, state the assumptions and explain them; do not invent probabilities or treat a subjective score as a measured risk.

### 3.3 Checkpoint

Explain why a backup can restore availability and integrity without undoing unauthorized disclosure. Explain why ownership of the device does not automatically authorize access to every account or protected resource. If either explanation is unclear, revisit Lessons 01–03.

## 4. Step 3 — Optional read-only workstation status observations

This step is **optional for real-device observation**, but the evidence table is required even if all rows are restricted. Do not access a settings view that could trigger a scan, update, login, recovery process or configuration change. Prefer status already visible in an authorized interface. Menu labels below are orientation hints, not guaranteed paths or instructions to enable anything. Different OS versions, editions, distributions and organizational policies expose different status information. Do not search for alternative elevated tools when a view is absent.

| Control | Windows awareness | macOS awareness | Linux awareness | Minimum evidence if already visible |
|---|---|---|---|---|
| Own account boundary | Accounts settings, own role only | Users & Groups, own role only | Existing desktop account status | Standard/admin/unknown, no username |
| MFA and credential protection | Paper comparison; no account or vault inspection | Same | Same | Simulated policy decision only |
| Storage encryption | Existing Device Encryption or BitLocker status | Existing FileVault status, avoid key details | Existing approved disk-encryption status UI | Protection status as displayed, not keys |
| Update status | Existing Windows Update status or history label | Existing Software Update label only if safe to view | Existing approved update status | Status and date if already displayed |
| Malware protection | Windows Security overview label | Existing permitted protection information, if available | Existing permitted protection status, if available | Narrow label or unknown |
| Firewall | Windows Security firewall overview | Existing firewall status in Network settings, if available | Existing approved firewall UI, if available | Status/profile only, no addresses or rule export |
| Backup | Existing File History or approved backup status | Existing Time Machine status indicator | Existing backup utility status | Scope known/unknown, no backup activation |

Do not click check for updates, install, scan, restore, verify disk, turn on/off, suspend, unlock, change or similar action controls. Opening some views may initiate automatic activity; if uncertain, skip them. If a status can only be determined by privilege elevation, mark it restricted. On some Apple hardware, FileVault status and underlying hardware encryption are different facts; do not infer complete disk protection from a label. On Windows, encryption and protection state may differ; transcribe only what is displayed. On Linux, absence of a particular firewall or security UI does not imply absence of filtering or protection.

### 4.1 Observation procedure

1. Reconfirm authorization for the specific control and whether a safe status view is already available.
2. If the observation is permitted, transcribe the smallest useful non-sensitive status label. Do not open account details, key information or unrelated files.
3. Record the actual label (or `Restricted / not observed`) with the method and date in private notes. For dates retain only the necessary level of detail.
4. Explain the narrow claim supported and the important unknown. Repeat only for the remaining permitted rows.
5. If an actual problem is suspected, stop; document only a non-sensitive issue label and follow the authorized reporting process. Do not change a setting.

| Control | Question | Actual label / restriction | Class | Status | Limitation |
|---|---|---|---|---|---|
| Account | Is own role label safely available? | Fill | Observed/restricted | Pending | No permission test |
| MFA / credentials | Can I explain factors and recovery safely? | Fill | Simulated | Pending | No real enrollment |
| Encryption | Is a storage protection label visible? | Fill | Observed/restricted | Pending | No offline-access test |
| Updates | Is an existing update status visible? | Fill | Observed/restricted | Pending | No patch inventory |
| Malware protection | Is an existing status available? | Fill | Observed/restricted | Pending | No detection test |
| Firewall | Is a status/profile label visible? | Fill | Observed/restricted | Pending | No reachability test |
| Backup | Is a status or scope label visible? | Fill | Observed/restricted | Pending | No real restore |

Example interpretation (fictional supplied evidence): `Firewall status: on` establishes only an enabled label in that scenario. `Backup last run: completed` establishes a reported job outcome, not successful recovery. `Encryption: restricted` establishes only that you did not observe the relevant status; it is not a finding that encryption is off.

## 5. Step 4 — Identity, credentials, cryptography and software trust

All tasks in this section are paper-based. Do not authenticate to a real account, perform a denied operation or request a real key.

### 5.1 Access matrix and least privilege

For the fictional manifest application, use these roles: reader, editor, and designated maintainer. The maintainer manages application roles but does not automatically receive unrelated data permissions. Assume that each action is separately authorized and unlisted grants are denied. Fill your own matrix first; compare it with the sample below.

| Fictional role | Resource | Action | Expected decision | Rationale |
|---|---|---|---|---|
| Reader | Manifest | Read | Allow | Required for assigned task |
| Reader | Manifest | Modify | Deny | Not required |
| Editor | Manifest | Read | Allow | Required for review |
| Editor | Manifest | Modify | Allow | Explicitly assigned write authority |
| Editor | Role configuration | Grant administrator role | Deny | Role management is separate |
| Maintainer | Role configuration | Assign approved reader role | Allow | Explicitly assigned duty |
| Maintainer | Private evaluation notes | Read | Deny | Not granted by role-management authority |

The table is a fictional policy, not an OS permission scheme. Predict the decisions for all seven rows. Explain why successful login by the reader does not change the `Deny` result. If a real application behaved differently, the cause would require authorized investigation; the matrix does not diagnose it.

### 5.2 MFA and password recovery reasoning

Compare password-only authentication, a password with an authenticator-generated one-time code and a suitably configured origin-bound passkey. Password plus a separate possession factor can be MFA. Two passwords are still one factor type. Ordinary OTP entry can be phished; origin-bound cryptographic authentication can mitigate that specific threat, but device security, session protection and recovery remain important.

Write a three-sentence mock credential policy covering long unique passwords, protected password-manager use and recovery access. Distinguish a vault designed to retrieve stored credentials from a server-side verifier designed to validate a password without normally storing a recoverable plaintext password. Do not generate or record actual credentials.

### 5.3 Dummy secret exposure response

Imagine a fictional token marked `DEMO_NOT_A_SECRET` was accidentally committed to an invented repository. No repository is needed. Draw the following response and explain each stage:

```text
Suspected exposure --> authorized reporting / containment
                  --> revoke or rotate via authorized issuer
                  --> replace with minimum required scope
                  --> verify authorized service recovery
                  --> address retained history / logs through owner process
                  --> review cause and prevention
```

Actual response order depends on urgency, service dependencies and owner policy; revocation should not be delayed merely to clean repository history. In this lab everything is simulated. Deleting the file or adding it to `.gitignore` does not invalidate an issued credential. Environment variables can separate code from configuration but may leak through process inheritance or diagnostics. A dedicated secrets-management mechanism addresses additional access and lifecycle concerns. Describe one preventive control and one residual risk.

### 5.4 Cryptography and software provenance checklist

Suppose a fictional package is required for a model-manifest tool. It has an advertised hash from an unverified source, a claimed signature with no trusted verification key, and no established provenance. Do not download any software.

| Question | What evidence is needed? | What it cannot establish alone |
|---|---|---|
| Is the file unchanged? | Compare its bytes/digest against a trusted expected value | Publisher identity or safe behavior |
| Is it associated with an expected signer? | Valid signature and trusted key/identity under an appropriate policy | Absence of malicious behavior |
| Where did it come from? | Verified origin/build provenance matching the expected artifact and policy | Complete software correctness |
| Can stored data be read offline by an unauthorized party? | Appropriate encryption, protected keys and relevant threat model | Safety of an unlocked session |
| Is installation appropriate? | Trusted source, support status, compatibility, owner authorization and maintenance plan | A guarantee of no future vulnerability |

Write a decision: defer the hypothetical installation until trust and authorization conditions are met. Explain why an unsigned hash from the same unknown source is insufficient. Write one reason to apply supported security updates under a controlled maintenance process and one reason not to trigger updates in this lab.

### 5.5 Fictional suspicious request

A supplied fictional message claims to be from IT and demands that the learner provide a recovery code immediately to prevent account closure. It contains no link or attachment. Mark the urgency and request for a sensitive credential as warning indicators, not proof of the sender's identity. Choose the safe response: do not provide a code, do not follow the request, and independently verify through a known authorized channel if such a real message occurs. Do not contact anyone as part of this simulation.

Deliver the matrix, short MFA/credential explanation, dummy-secret response diagram, provenance checklist and suspicious-request reasoning. Label all as simulated.

## 6. Step 5 — Model safe local service exposure

No service will be started. Consider two alternative fictional IPv4 listener configurations for the dashboard. Both use the illustrative port 8000.

```text
A: local-only bind                 B: wildcard bind

 [Local client]                     [Local client]   [Other client]
       |                                  |                |
       v                                  v                v
 127.0.0.1:8000                     Host interfaces / firewall
       |                                        |
   [Dashboard]                              0.0.0.0:8000
                                                 |
                                             [Dashboard]
```

`127.0.0.1` is IPv4 loopback; the listener directly bound to that address is normally accessible only from the same network namespace/host context unless another component forwards traffic. `0.0.0.0` is the IPv4 wildcard bind, not an address for a remote client to connect to. It may broaden listening to available local IPv4 addresses. Reachability still depends on routing, filtering, forwarding, namespaces and other conditions. IPv6 is a separate consideration: `::1` is loopback and `::` is the unspecified address used for wildcard binding; whether a socket also accepts IPv4 varies with its configuration and platform. No IPv6 behavior is tested here.

| Scenario (fictional) | Expected reasoning | Actual reachability |
|---|---|---|
| A, no forwarding | Direct external access to the loopback-only listener is not expected | Unknown; not tested |
| B, relevant inbound traffic denied | Broader binding does not override the modeled firewall decision | Unknown; not tested |
| B, relevant route and filtering permit traffic | Network connection may be possible | Unknown; not tested |
| B, reachable, reader tries restricted write | Application authorization should deny the write under the mock policy | Unknown; not tested |
| A, another component forwards requests | Loopback binding alone no longer establishes overall external inaccessibility | Unknown; not tested |

Draw the separate decisions: listener binding, network path, firewall policy, authentication, application authorization. A firewall may permit traffic to an application without permitting a particular user action. If troubleshooting a real service, do not disable a firewall to test it; seek authorized review. Record your drawing and reasoning as `Simulated`. Do not run network commands, use a browser to test a local endpoint or probe a port.

## 7. Step 6 — Verify a synthetic backup and restoration

### 7.1 What the test demonstrates

You will retain a known file version, modify a disposable working copy, restore the retained version into a new empty destination and compare both exact content and SHA-256. Then intentionally change only the disposable restored copy to check whether verification detects a mismatch.

```text
 Known v1 + expected SHA-256
       | copy
       +-----------------> backup/sample.txt (keep unchanged)
       |
 working/sample.txt -> v2             |
                                      | copy retained v1
                                      v
                               restore/sample.txt
                                      |
                      compare exact bytes and digest
                                      |
                      change disposable restored copy
                                      |
                          verify mismatch is detected
```

This is a small same-device content-level experiment. It does not demonstrate independent media recovery, disk-failure resilience, backup scheduling, metadata preservation, encryption, full application recovery or a production recovery time objective (RTO). A matching hash supports integrity relative to a trusted reference; it does not establish source authenticity. The trusted reference here is your known synthetic original and its digest established before any changes.

### 7.2 Predictions before execution

| Check | Predicted outcome | Actual result (fill after work) |
|---|---|---|
| T03 — Retained v1 | Same digest as known v1 | Pending |
| Additional check — Working v2 | Different content and digest | Pending |
| T04 — Isolated restored v1 | Exact v1 bytes and same digest | Pending |
| T05 — Changed restored copy | Different digest; verification rejects it | Pending |
| Additional check — Retained copy | Original digest still matches after negative test | Pending |

The roadmap uses six main evidence categories across the whole lab, T01–T06. Additional checks in the fixture supplement these categories; they do not replace the original IDs.

### 7.3 Option A — GUI route

Use an existing approved plain-text editor and file manager, in a fresh private synthetic workspace. Do not use an existing folder containing real material. Avoid shared/synced storage unless explicitly approved. If any destination already exists unexpectedly, stop. Use new subdirectories called `working`, `backup` and `restore`. These are disposable exercise artifacts, not additions to the curriculum tree.

1. Create `working/sample.txt` containing the single line `synthetic dataset v1`. Save as plain text. Record the exact content including the editor's newline behavior if known. If an approved existing SHA-256 tool is available, compute and privately record the digest **before** changes. Use it only on this file; never upload it to a hashing service.
2. Copy (do not move) the new file into the empty `backup` directory. Reopen the retained copy and, if available, compare its digest to the recorded expected digest. Keep this backup unchanged for the remainder of the exercise.
3. Edit only `working/sample.txt` to `synthetic dataset v2`. Save. Predict and check that the content differs; if possible, check that its digest differs. If the digest or comparison unexpectedly disagrees, record the failure and stop rather than modify the expected reference.
4. Confirm `restore` is empty. Copy the retained `backup/sample.txt` into `restore`. Open the restored file. Compare the exact visible text to the expected version and compare its digest to the original recorded value if available. A text editor may not expose all byte differences; do not label a visual comparison as exact byte verification.
5. Only after recording the positive restore result, change the **restored** disposable file to `synthetic damaged copy`. Reopen it and confirm that the expected content check rejects the changed copy; if using the approved hash tool, confirm digest mismatch. This is a controlled negative test, not an attempt to damage a real disk.
6. Check that the retained backup still contains v1 and, if possible, its digest still matches. Confirm the working copy remains v2. Record the exact method and results. Optional timing of the copy/verification applies only to this small local test, not production recovery performance.
7. Keep permitted evidence in your private notes. Clean up only the three files and directories you created when finished. If the identity of a file or directory is uncertain, stop and mark cleanup pending. Do not use a broad delete command.

If no approved digest tool is available, the GUI route can demonstrate a synthetic visual content comparison but T03's digest criterion, T04's byte/digest criterion and T05's digest criterion remain pending. Use the optional Python route if already available and authorized; otherwise do not install anything or claim full practical mastery.

### 7.4 Option B — Optional standard-library Python fixture

The combined recovery and privacy fixture in Section 8.4 executes both workflows in a single disposable temporary directory. You do not need to write code yet. Read the entire fixture and the explanatory table before deciding to run it. It creates only synthetic files and makes no network request. Do not substitute your own paths, real data or credentials. Run only using an already approved Python 3 interpreter in an authorized private temporary-storage environment. If the default temporary location is shared or policy is uncertain, do not run it; use another approved route or record pending.

### 7.5 Paper alternative

Draw the file version flow, fill the prediction column and explain why a mismatch should be rejected. You may reason about which file would be restored without touching a filesystem. Label all results `Expected / simulated`, not `Executed`. Practical digest and restoration evidence remain pending.

## 8. Step 7 — Prepare and verify sanitized synthetic logs

### 8.1 Design the permitted derivative

An invented application event contains an event code, status, case ID, email-like placeholder, dummy token and free-text marker. The raw event is synthetic; do not substitute real data. The task is to construct a separate derivative for a narrow educational purpose, not to delete real audit evidence.

| Field | Fictional input | Decision |
|---|---|---|
| `event` | `AUTH_DENIED` | Retain if approved event code |
| `status` | `403` (integer) | Retain if valid for this event |
| `case_id` | `CASE-DEMO-001` | Retain only the invented approved case label |
| `email` | `person@example.invalid` | Exclude |
| `token` | `DEMO_NOT_A_SECRET` | Exclude |
| `message` | `synthetic confidential marker` | Exclude |

The expected derivative is the following illustrative JSON. JSON is a textual structured data format; the quotes, commas and braces represent fields and values.

```json
{"case_id": "CASE-DEMO-001", "event": "AUTH_DENIED", "status": 403}
```

Use exact allowlisted field names **and** check the retained values. For this deliberately narrow fixture the only accepted event/status pair is `AUTH_DENIED` with integer `403`, and the only accepted case ID is `CASE-DEMO-001`. These are teaching constraints, not general logging or HTTP rules. In particular an HTTP 403 alone does not prove the identity of a requester or the cause of a denial.

### 8.2 Manual procedure

1. In private notes, construct the invented input table and predict the retained fields. Never paste actual logs into this exercise.
2. Create a new separate derivative containing only the approved fields. Preserve the invented input unchanged.
3. Inspect every retained value. Ensure the status is the approved integer, event matches the approved event code and case ID is the intended invented value. An approved field name can still carry an unsafe value.
4. Check the serialized or written derivative for the exact three excluded field names and synthetic markers. Check for unexpected lines, nested objects or unapproved identifiers. A marker search is a supplementary check, not sufficient by itself.
5. Negative case: imagine the `case_id` contains `DEMO_NOT_A_SECRET` rather than the approved fictional label. Reject the derivative and record only a generic validation failure. Also consider a missing required `status` field; do not silently accept it. If checked only on paper, label these as simulated decisions.
6. Check the original invented record has not changed. Do not share real raw logs, screenshots or any real identifiers. Even a synthetic exercise should model an authorized audience and narrow purpose.

A three-field output does not establish anonymity. Persistent identifiers and timing can enable linkage; real privacy review requires context, policy, data classification and appropriate access. This is not a generic sanitizer or a production logging design.

### 8.3 Predictions and evidence

| Check | Expected outcome | Actual / class / status |
|---|---|---|
| T06 — Field and marker checks | Exactly three permitted fields, valid values and no excluded markers | Fill after work |
| Additional — Invalid permitted-field value | Reject without revealing unsafe value | Fill after work |
| Additional — Missing required field | Reject | Fill after work |
| Additional — Input preservation | Original synthetic record unchanged | Fill after work |

### 8.4 Combined executable fixture (optional)

Use only an existing approved Python 3 interpreter. If you are not comfortable running a script, trace the operations with a mentor or use the GUI/paper routes. The fixture uses Python's standard library, no third-party packages. Its temporary directory is automatically cleaned up on normal exit. Save the code as a new disposable script in your authorized workspace (not a curriculum file). Run normally, not with `-O`; the guard also stops execution if assertions are disabled. Use the already familiar approved interpreter invocation (`python`, `python3`, or `py -3` on appropriate platforms) with the new script file. Do not install an interpreter or request elevation. If unsure of the command or workspace, do not execute.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from hashlib import sha256
from shutil import copyfile
import json

if not __debug__:
    raise RuntimeError("Run normally with assertions enabled")


def digest(path):
    return sha256(path.read_bytes()).hexdigest()


def sanitize(record):
    # Narrow teaching schema; not a general-purpose log sanitizer.
    allowed = ("event", "status", "case_id")
    if type(record) is not dict or any(k not in record for k in allowed):
        raise ValueError("Invalid synthetic record")
    if type(record["event"]) is not str or record["event"] != "AUTH_DENIED":
        raise ValueError("Invalid synthetic record")
    if type(record["status"]) is not int or record["status"] != 403:
        raise ValueError("Invalid synthetic record")
    if type(record["case_id"]) is not str or record["case_id"] != "CASE-DEMO-001":
        raise ValueError("Invalid synthetic record")
    return {k: record[k] for k in allowed}


with TemporaryDirectory(prefix="module14-synthetic-") as tmp:
    root = Path(tmp)
    for name in ("working", "backup", "restore"):
        (root / name).mkdir()
    working = root / "working" / "sample.txt"
    backup = root / "backup" / "sample.txt"
    restored = root / "restore" / "sample.txt"

    # Recovery: define the reference before changing the working version.
    v1 = b"synthetic dataset v1\n"
    v2 = b"synthetic dataset v2\n"
    working.write_bytes(v1)
    expected = digest(working)
    copyfile(working, backup)
    assert backup.read_bytes() == v1
    assert digest(backup) == expected, "backup bytes mismatch"
    working.write_bytes(v2)
    assert digest(working) != expected, "change not detected"
    assert not restored.exists(), "restore destination already exists"
    copyfile(backup, restored)
    assert digest(restored) == expected, "restore bytes mismatch"
    assert restored.read_bytes() == v1
    restored_digest = digest(restored)
    print("PASS: backup, change detection, restore digest and contents")

    # Negative test: modify only the disposable restored file.
    restored.write_bytes(b"synthetic damaged copy\n")
    assert digest(restored) != expected, "damage not detected"
    damaged_digest = digest(restored)
    print("PASS: damaged restore rejected")
    assert backup.read_bytes() == v1 and digest(backup) == expected
    assert working.read_bytes() == v2

    # Privacy: all input values are fabricated.
    raw = {"event": "AUTH_DENIED", "status": 403,
           "case_id": "CASE-DEMO-001",
           "email": "person@example.invalid",
           "token": "DEMO_NOT_A_SECRET",
           "message": "synthetic confidential marker"}
    original = raw.copy()  # sufficient for this flat synthetic record
    sanitized = sanitize(raw)
    serialized = json.dumps(sanitized, sort_keys=True)
    assert set(sanitized) == {"event", "status", "case_id"}
    assert all(x not in serialized for x in
               ("example.invalid", "DEMO_NOT_A_SECRET", "confidential marker"))
    assert json.loads(serialized) == sanitized
    assert sanitized == {"event": "AUTH_DENIED", "status": 403,
                         "case_id": "CASE-DEMO-001"}

    # Additional negative cases: reject values, not just field names.
    missing = {k: v for k, v in raw.items() if k != "status"}
    for invalid in (dict(raw, case_id="DEMO_NOT_A_SECRET"),
                    missing, dict(raw, status=True),
                    dict(raw, event={"hidden": "synthetic confidential marker"})):
        try:
            sanitize(invalid)
        except ValueError:
            pass
        else:
            raise AssertionError("Invalid synthetic record accepted")
    assert raw == original
    print("PASS: synthetic allowlist and marker checks")
    print(serialized)
    print("Expected v1 SHA-256:", expected)
    print("Restored v1 SHA-256:", restored_digest)
    print("Damaged copy SHA-256:", damaged_digest)
# Normal exit removes the automatically created temporary directory.
```

### 8.5 Expected output and how to interpret it

This is **expected output**, not a pre-filled execution record. Only record it as actual if your run produces it and the process finishes successfully.

```text
PASS: backup, change detection, restore digest and contents
PASS: damaged restore rejected
PASS: synthetic allowlist and marker checks
{"case_id": "CASE-DEMO-001", "event": "AUTH_DENIED", "status": 403}
Expected v1 SHA-256: 8601408dca42a6d783fc374d4d0b74c3ec6ee4e5d56cbf56e579a7cee287ac65
Restored v1 SHA-256: 8601408dca42a6d783fc374d4d0b74c3ec6ee4e5d56cbf56e579a7cee287ac65
Damaged copy SHA-256: fa3a83862bf994bdfbe339051fbad0d0fa1ea89d3ce3af9b8745154826b40db2
```

| Code operation | What happens | Evidence and limitation |
|---|---|---|
| `TemporaryDirectory` and `mkdir` | Create a fresh workspace with three logical folders | Isolates exercise files; not independent media |
| `write_bytes(v1)` | Write known bytes including one newline | Deterministic reference content |
| `sha256(...).hexdigest()` | Compute a 64-character hexadecimal digest | Integrity comparison against the known original |
| `copyfile` | Copy file content to a separate path | Does not establish all metadata or durability properties |
| `assert` | Stop on a false check when assertions are enabled | A check failure is not a pass; no claim about real security |
| Restore and compare | Recover v1 without overwriting working v2 | Exact bytes and digest verified in the fixture |
| Negative restore test | Change only restored synthetic content | Expected mismatch should be detected |
| `sanitize` | Require a dictionary with required fields and exact approved scalar values | Constrained schema only; not universal privacy protection |
| `json.dumps` and `json.loads` | Encode and decode structured data | Check the serialized derivative preserves intended fields |
| Negative schema cases | Reject missing field, forbidden case ID, Boolean status and nested event | Limited regression checks, no guarantee for arbitrary records |
| Context manager exit | Attempt cleanup of the created temporary directory | Record cleanup separately; interruption or errors may leave artifacts |

The fixture deliberately does not test malware detection, actual account authorization, encryption, real backup infrastructure, network reachability or real credential revocation. The digest is computed from the known original before alteration; there is no trusted publisher signature involved. Do not modify the fixture to include real inputs.

If output differs, record the first failing criterion and stop. Do not paste raw tracebacks or absolute paths into shared evidence. If Python is unavailable, record the practical tests as pending or use the approved GUI procedure. Do not claim that the expected output was observed merely because it is printed in this document.

## 9. Step 8 — Consolidate evidence, troubleshoot and clean up

### 9.1 Required evidence categories (T01–T06)

Use the same test IDs as the module roadmap. Do not fill the Actual column with examples unless labeled supplied/illustrative. Optional device observations may be restricted without invalidating conceptual or synthetic work; a mandatory practical criterion still requires actual evidence.

| Test ID | Expected criterion | Actual result | Evidence class | Status | Limitation |
|---|---|---|---|---|---|
| T01 | Read-only status available where permitted | Fill | Observed/restricted | Pending | UI labels only; not control effectiveness |
| T02 | Minimum role cannot edit mock resource | Fill | Simulated | Pending | Paper policy, not real enforcement |
| T03 | Retained backup digest matches expected | Fill | Synthetic/executed or expected | Pending | Same device |
| T04 | Restored v1 content and digest match known v1 | Fill | Synthetic/executed or expected | Pending | File content only |
| T05 | Changed disposable restored copy rejected | Fill | Synthetic/executed or expected | Pending | No real corruption or device failure |
| T06 | Only approved fields and values retained; dummy markers absent | Fill | Synthetic/executed or simulated | Pending | Known schema only |

Additional checks may use distinct IDs such as R-EX01 (working v2 differs), R-EX02 (retained v1 preserved), P-EX01 (invalid value rejected), P-EX02 (missing required field rejected) and P-EX03 (original record unchanged). Note if each check was manual, executed or predicted. A negative test passes when rejection actually occurs as predicted; a positive test fails if an intended restore does not match.

For recovery record logical file names, known version, expected digest if available, observed digest if computed, byte or visible content comparison method, negative-test outcome and limitations. For privacy retain only the reviewed synthetic derivative, approved field/value rules and generic negative-test outcomes. Preserve the original synthetic data during the activity. Keep actual credentials, personal paths, device identifiers and raw logs out of all evidence.

### 9.2 Troubleshooting method

Do not bypass a boundary to resolve a failed test. Follow this sequence: stop the affected operation, describe the discrepancy without sensitive data, identify plausible causes, verify only within authorized scope, then repeat using a fresh synthetic workspace if appropriate. Record deviations. Do not change the expected reference to match an incorrect restoration.

| Symptom | Safe interpretation / action | Do not do |
|---|---|---|
| Status UI unavailable or prompts for elevation | Mark restricted and use the paper scenario | Elevate or search protected settings |
| Unexpected file exists | Stop and confirm workspace identity; use a fresh approved workspace | Overwrite or delete unknown files |
| Copy fails | Record generic failure and verify permitted synthetic source/destination | Broaden permissions or choose a real file |
| Digest mismatch | Check version selection and whether known bytes were used | Replace the expected digest with the unexpected one |
| Hash utility unavailable | Use safe content-only route and mark digest evidence pending | Install tools or upload data |
| Synthetic record fails validation | Withhold derivative, review approved schema and record generic failure | Publish rejected input or remove the check |
| Real sensitive data or compromise suspected | Stop and follow owner's established process | Investigate or remediate during class |

### 9.3 Findings and limitations

Write at least three bounded findings, using the following template. A finding can be a gap in evidence or a conceptual residual risk; it need not imply an actual vulnerability.

```text
Finding ID: <invented ID>
Claim: <narrow evidence-supported claim>
Evidence: <test ID, class, permitted result>
Potential impact: <conditional consequence>
Limitation: <unknowns and untested scope>
Recommendation: <proposed action for authorized owner>
Required authorization: <owner role / approval>
Verification method: <appropriate safe evidence>
Remediation performed: None (outside lab scope)
```

Worked fictional example: `Backup scope unknown; observation restricted; recovery coverage may be incomplete; request authorized review of backup scope and a suitable restore test; no remediation performed.` This is not a conclusion that the actual workstation is vulnerable.

### 9.4 Cleanup

After evidence is safely recorded, remove only your own fresh synthetic artifacts and disposable script using the approved normal method. The Python fixture normally removes its own temporary directory on context exit; do not assume cleanup if execution was interrupted. If cleanup cannot be confirmed, document pending status and seek approved assistance. Do not search unrelated directories, elevate, use broad deletion commands or remove any real evidence. No security settings should have been deliberately changed. Record cleanup status and deviations in the session header.

## 10. Expected deliverables and mastery verification

### 10.1 Private evidence packet

Use your existing private notes or [learning-notes.md](../learning-notes.md) when available. During curriculum development that supporting file may be scheduled rather than present. These are logical deliverables, not new curriculum paths.

- Completed session scope, tool/route record, stop decisions and cleanup status.
- Fictional threat model and risk register with at least three distinct risks, CIA effects, controls, owners and residual risks.
- Access matrix, MFA comparison, mock credential response, cryptography/provenance checklist and suspicious-message reasoning.
- Optional status observations or explicit restrictions and their narrow interpretations.
- Local service exposure drawing distinguishing binding, filtering, authentication and authorization.
- T01–T06 evidence table with actual results or explicit pending/restricted status; positive and negative recovery results and trusted reference method where executed.
- Sanitized synthetic log derivative, field/value checks and original-preservation evidence; negative cases with the correct evidence class.
- Bounded findings, deviations and a reflection on one corrected misconception and one unresolved uncertainty.

### 10.2 Closed-notes knowledge check

Answer before reading the checkpoints.

| Question | Answer checkpoint |
|---|---|
| Why can an authenticated reader be denied a write? | Authentication establishes identity confidence; authorization decides the specific action. |
| Why not elevate to inspect a restricted setting? | The action is outside scope; least privilege and authorization take priority. |
| Does removing a token from a file revoke it? | No; the issuer's authorized revocation/rotation procedure is needed. |
| Does a matching unsigned digest prove a package's publisher? | No; the expected digest or signature trust must be independently established. |
| Does enabled disk encryption stop every process from reading a file? | No; unlocked plaintext may be accessible to software with sufficient permissions. |
| Does a wildcard bind establish internet reachability? | No; network path, filtering and forwarding also matter. |
| Why calculate the expected digest before editing v1? | To preserve a trustworthy reference to the intended version. |
| Why does the damaged-copy test matter? | It tests that the verification detects a known mismatch rather than always accepting. |
| Why is same-device recovery a limited result? | Both copies share failure domains; metadata and full system recovery are not tested. |
| Why check retained log values as well as names? | A permitted field can still contain sensitive or malformed content. |
| Can a restricted observation count as proof of protection? | No; it is unknown, not enabled or disabled evidence. |
| What is the correct response to real suspected compromise during the lab? | Stop the lab and use the authorized owner incident process. |

### 10.3 Completion and progression checklist

- [ ] Admission and safety boundaries were followed; no actual unauthorized action occurred.
- [ ] I can explain the risk register, role matrix, secret lifecycle and service boundaries in my own words.
- [ ] Every optional status row is recorded as observed or explicitly restricted, with a narrow interpretation.
- [ ] I recorded predictions before the synthetic tests and actual results only afterward.
- [ ] The positive restore and deliberately changed-copy negative test have matching evidence, or I explicitly recorded the missing practical evidence as pending.
- [ ] I validated the minimized derivative and its values and recorded the original-preservation and negative-case checks honestly.
- [ ] I documented deviations, findings, limitations and cleanup without exposing private information.
- [ ] I can explain why the exercise cannot prove complete workstation security or independent backup resilience.

Conceptual progress can be recognized when paper reasoning is satisfactory. Full guided practical evidence requires actual synthetic restore, digest verification, negative-test evidence and the privacy workflow with sufficient evidence. If an execution requirement is missing, mark it pending and use only an authorized alternative when available. A restricted optional real status observation does not establish a failed control and does not by itself prevent completion of the synthetic work. A safety violation or unresolved unsafe condition blocks further practical progression until appropriately reviewed. No numerical pass score is introduced by this guided lab; project acceptance and final module mastery use their own files.

## 11. Reflection and next scheduled file

The same reasoning applies to later engineering work: a model endpoint can be reachable but not authorized, a deployed artifact can match a hash without a trusted origin, and a backup can exist without a successful recovery. Protecting API credentials and diagnostic data requires limits on both collection and sharing. Good engineering claims are bounded by the evidence actually obtained.

Write a short reflection: Which observation was most limited? Which control addressed which risk? What did the negative recovery test prove? What would have to change to recover from physical disk loss? What information was deliberately excluded from the shareable derivative? Which practical evidence remains pending?

**Next file — independent laboratory:** [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md).

Begin the independent laboratory only after reviewing the guided evidence and resolving any unsafe conditions. Use a genuinely new fictional scenario, new synthetic contents and a separate workspace. Do not copy the guided answers or treat a supplied result as your own independent execution.
