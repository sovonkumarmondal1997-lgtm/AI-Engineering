# 49 — SELinux and AppArmor Denial Diagnosis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC09-System-Security-Secrets-and-Mandatory-Access-Control/`  
**Scheduled position:** 43/70 (filename numbering intentionally preserved)  
**Level:** Beginner to advanced within foundational Linux administration  
**Suggested active study:** 2–3 hours plus independent practice (estimate; progress by evidence, not time).

## 1. Purpose, prerequisites and learning outcomes

### 1.1 The problem

Imagine a small model-serving application that read a synthetic model yesterday but fails today with `Permission denied`. The file is readable by the service's Unix group. A teammate suggests making the whole directory writable by everyone. Another suggests disabling SELinux. Neither proposal establishes the cause. Worse, either could expose the model or unrelated credentials while leaving the failure unresolved.

A competent Linux administrator first determines **what access was requested, by which running subject, against which object, under which policy, and whether that access was authorized**. A security denial can indicate a broken deployment, or a correctly functioning protection. Restoring availability without preserving confidentiality and integrity is not a successful fix.

This lesson develops the ability to distinguish DAC failures, mount restrictions, service sandbox restrictions and MAC failures; read the relevant evidence; decide whether to correct configuration or preserve a denial; and verify a narrow authorized change. It builds on File 42 rather than teaching the entire SELinux or AppArmor architecture again. It does not qualify you to write enterprise security policy or authorize security exceptions independently.

### 1.2 Prerequisites and curriculum connections

| Prior lesson | Reuse here |
|---|---|
| [04 — identities](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Actual subject UID/GID, supplementary groups |
| [06 — ownership and mode](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | File read/write versus directory search |
| [07 — octal and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Interpret modes; avoid broad grants |
| [09 — ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Effective rights and masks |
| [10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization and escalation boundaries |
| [15 — mounts](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Mount options and mount namespace caveats |
| [27 — services](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | Service identity and functional health |
| [29 — journal](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Bounded temporal and unit filters |
| [47 — custom service units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Execution context, service restrictions |
| [33 — time](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | Clock and timestamp correlation |
| [36 — namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | Process-specific view, container boundaries |
| [37 — credential protection](37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | Redaction and sensitive paths |
| [42 — MAC awareness](42-selinux-apparmor-and-mandatory-access-control-awareness.md) | Context, domain, profile, enforcement and unknown evidence |

Reuse the stage-overview safety contract and Module 01 Bash/status/quoting skills. Before starting, explain why directory `x` is required to resolve a filename, why a process's credentials may differ from your shell, and why a loaded policy is not necessarily attached to the failing process. If any answer is uncertain, revise the prerequisite and repeat its practical diagnostic. Backup/rollback concepts are previewed here; File 38 owns detailed restore engineering.

By the end you should independently be able to:

- Reconstruct a denial timeline with the precise operation, principal, object, expected behavior and observed error.
- Read SELinux AVC and AppArmor records, identify policy scope and event correlation, and distinguish logged denials from effective enforcement.
- Investigate ordinary permissions, ACLs, mounts and service execution restrictions without weakening controls.
- Compare actual labels with expected path mappings and actual process profiles with intended profile rules.
- Propose a narrowly justified corrective action or retain a legitimate denial, define rollback and escalate when evidence is incomplete.
- Demonstrate positive and negative acceptance tests, documenting the distinction between simulated and actual evidence.

**Study progression:** mental model → worked evidence interpretation → guided synthetic incident triage → independent incident report → oral defense. Keep a private evidence notebook. All outputs described as synthetic or illustrative below are examples, not observations from your machine.

## 2. Build a diagnostic mental model

### 2.1 A failure is not a diagnosis

A process requests a resource through a system call, for example an open of a regular file. Linux resolves the path in the process's view; evaluates relevant ordinary permissions and security hooks; and either returns a usable handle or an error. Multiple checks can be involved, and the order depends on the operation. This conceptual diagram is not a literal sequence of kernel functions.

```text
Authorized business requirement
             |
Application + actual process credentials/context/profile
             |
             v
Resource resolution in its mount namespace
             |
    +--------+----------+----------+------------+
    | DAC / ACL         | MAC      | Mount /    |
    | owner/group/mode  | policy   | sandbox    |
    +--------+----------+----------+------------+
             |
      operation succeeds OR error returned
             |
Application logs + scoped audit / journal evidence
             |
Correlate -> form hypothesis -> verify -> decide -> retest
```

Authentication (proving an identity) is not authorization (permitting an operation). A service can authenticate correctly and still lack permission to open its data. Similarly, an approved role need not authorize the particular object or write operation. The intended access contract is a business/security requirement, not simply what the current policy happens to allow.

### 2.2 Candidate causes and distinguishing evidence

| Layer | Example symptom | Evidence to obtain | Do not assume |
|---|---|---|---|
| Path resolution | Missing file or inaccessible parent directory | Exact resolved target in service view; directory mode and search rights | Your shell sees what the service sees |
| DAC | Wrong owner/group or missing read/write bit | Actual process filesystem credentials, mode and ownership of object and ancestors | A username in the unit file proves the running identity |
| ACL | Named reader cannot write | Access ACL and effective mask; relevant directory ACLs | Group mode alone tells the whole story |
| Mount | Write operation fails on read-only filesystem | Mount source and options in relevant namespace | chmod changes a read-only mount |
| Service isolation | Service alone cannot see or write path | Unit settings, runtime view, effective identity | Host shell success proves service access |
| MAC | Label/profile policy rejects operation | Actual context/profile, matching denial record and enforcement status | A policy file on disk is necessarily loaded |
| Other | Full disk, missing dependency, application error | Original errno, capacity, version and application checks | Every failure is a permission failure |

Typical errors: `EACCES` (permission denied) can arise from multiple layers, `EPERM` (operation not permitted) may indicate a privilege or policy problem, `EROFS` (read-only filesystem) points toward a filesystem/mount restriction, `ENOENT` (no such file or directory) may be a wrong path, missing component or namespace view. Applications may wrap or translate errors; the original system-call error is useful when available. Neither these names nor their numeric representations uniquely identify the security layer. Do not induce errors on a production application to prove a hypothesis.

### 2.3 Worked DAC and ACL reasoning

Suppose an approved read-only worker has the relevant supplementary group, is not the owner, has no overriding ACL entry, and traverses a directory with mode `0750`. The data file is `0640` and both objects have the worker's group. For the group class, directory digit 5 = read (4) + search (1); file digit 4 = read only. The ordinary permission gate permits traversing and reading the file, not writing it. Other controls must still permit the operation. To create or remove entries generally requires directory write and search, subject to additional restrictions such as sticky bit; file write and entry deletion are different.

Now consider a named ACL user with `rw-` (6 = binary 110) and mask `r--` (4 = binary 100). Effective permissions: `110 AND 100 = 100` = read only. Named user and group-class entries are constrained by the mask; owner and other entries are not. A write failure here is explainable without a MAC change. Do not add all-users write access. If the worker should only read, the refusal is correct.

A parent directory with no search permission for the subject prevents resolution even when the final file is `0644`. Root and DAC-related capabilities can affect DAC decisions but do not universally override MAC. An administrator's successful shell command is therefore not proof of service authorization.

### 2.4 Evidence categories and confidence

Use the following vocabulary in your incident record:

- **Documented:** the mechanism or command behavior is documented; not yet an observation.
- **Observed:** captured from an authorized environment at a recorded time, including status and scope.
- **Illustrative/synthetic:** constructed records and assumed facts for practice; cannot prove real enforcement.
- **Hypothesis:** explanation that fits evidence but awaits a discriminating check.
- **Unresolved:** missing permission, tool, policy, context, timing or other necessary evidence.

A correlation is stronger when time, boot/host scope, process, object, operation and policy state agree. Similar strings or matching PID alone are not sufficient: PIDs can be reused, services restart and names can repeat. No audit record does not prove that MAC allowed the operation. Some denials are suppressed, messages may be dropped, logging can be disabled, inaccessible or retained only briefly, and an earlier restriction can prevent a request reaching the relevant MAC check.

## 3. Evidence-led workflow and command reference

### 3.1 Admission and safety

Use a disposable supported Linux VM with a normal-user test identity and synthetic files for any live diagnostic involving a service. Obtain explicit authorization for any privileged observation or guest changes; keep a recovery console, approved time window and verified backup/snapshot where appropriate. The snapshot is not a substitute for independent recoverability. Only an instructor/authorized administrator may supply a pre-existing benign test denial, approved policy extracts and scoped audit access. Do not install packages, create accounts, alter security policies, restart existing services, disable enforcement or write kernel interfaces as part of this lesson.

On native Linux, WSL or a restricted container, use only own-fixture observations and the synthetic exercise. No host shares, privileged containers, host mounts or socket access. Do not use a real model, key, dataset or production log. Never read unrelated `/proc` entries or process environments; do not publish usernames, real paths, audit IDs, tokens or policy details beyond authorized scope.

Classes reused from roadmap: R = observation, F = owned fixture modification, V = authorized guest service/account change, H = high-impact configuration/security change. The runnable lesson uses only R/F. V/H remediation is a reviewed plan, not a copy-paste procedure. Stop if target identity, purpose, allowed data, policy owner, execution environment or recovery path is uncertain. If a read requires unapproved privileges, record blocked and request scoped evidence; do not elevate. For the exercise allow one small private workspace, less than 64 KiB of synthetic artifacts, no network, no background processes, no hardware or paid cloud.

### 3.2 Record the access contract and timeline

Before opening any logs, write a short problem statement: which application version, which approved guest, service and boot, what identity it should use, which operation it should perform (read, write, create, execute, connect), what object it should access, what changed and what must remain forbidden. Record UTC time and error status, note clock synchronization uncertainty from File 33, and distinguish observation time from event time. Preserve original evidence securely; use a redacted copy for the report. Never copy secrets or real user data into the learning notebook. A single authorization request may produce multiple audit records.

Example (synthetic): at 10:04:20 UTC the model worker version B attempted to open `/srv/lab/models/model.bin` for reading; release A read an older approved file successfully. The new artifact's bytes match the approved synthetic manifest. Write to the model store is not authorized. A successful read of the new file and refusal of a write are distinct acceptance criteria.

### 3.3 Read-only commands and interpretation

The following table is a command reference, **not a script**. Uppercase `PID`, `PATHNAME`, `UNIT`, `EVENT` are placeholders; do not paste them. Select only the exact authorized lab target, verify installed manual and package versions, then substitute quoted values. Never scan the entire system. Use non-root observation where possible and approved administrator-supplied results for restricted logs. A command's output or exit status is not a complete health assessment.

| Command pattern | Question answered | Important limitation |
|---|---|---|
| `id` | Who is my current shell? | Not the service's actual identity |
| `id labuser` | What identity/groups are in account database for that synthetic account? | Running process may retain older groups |
| `ps -p PID -o pid=,user=,group=,comm=` | Does this known process exist, with which displayed identity/name? | Snapshot, PID reuse, not all filesystem credentials |
| `cat /proc/PID/status` (only approved PID; restrict shared output to Uid/Gid/Groups) | Actual UID/GID fields and supplementary group IDs | Four UID/GID values include real, effective, saved and filesystem identity; visibility varies |
| `namei -l -- PATHNAME` | Which components are traversed and what are modes/owners? | Your view; links and ACLs require further checking; not a permission oracle |
| `stat -c '%F %a %u %g' -- PATHNAME` | Type, mode, numeric ownership | Default GNU stat does not dereference final symlink; inspect intended target separately |
| `getfacl -- PATHNAME` | Access ACL, mask and effective flags | Tool/filesystem support; parent directories also matter |
| `findmnt --target PATHNAME -o TARGET,FSTYPE,OPTIONS` | Mount containing existing path in current namespace | Not proof of another process's view; redacted options only |
| `systemctl show UNIT -p User -p Group -p MainPID -p ProtectSystem -p ReadWritePaths -p ReadOnlyPaths -p InaccessiblePaths` | Selected configured service identity and isolation settings | MainPID may be 0 or not the worker; properties/version and runtime view matter |
| `systemctl status UNIT --no-pager -n 10` | State and recent service evidence | Active is not functional health; logs may contain secrets |
| `journalctl -u UNIT -b --since '10 min ago' -n 30 --no-pager` | Recent current-boot service log excerpt | Not every kernel/audit event belongs to that unit selector |
| `journalctl -k --since '10 min ago' -n 50 --no-pager` | Recent kernel messages in current boot | Restricted visibility, last 50 matches may omit relevant event |

Use `command -v` to check utilities before use. `namei` and `findmnt` commonly come from util-linux; `stat` and `id` from coreutils; ACL tools commonly from acl; `ps` commonly from procps; `systemctl` and `journalctl` from systemd. Package names and availability vary. For read-only commands nonzero generally means error or a special state; consult each local manual. `systemctl status` may return nonzero for inactive units, not just tool failure. An empty successful journal query is not proof of no denial. Capture status immediately, for example `rc=$?` before another command. Do not use a pipeline status to infer success of its earlier commands; check separately or use Bash's pipefail deliberately.

A service may use `ProtectSystem=strict`, which makes much of its filesystem hierarchy read-only in its service view; `ReadWritePaths=` may provide scoped exceptions but cannot make an underlying read-only filesystem writable. `InaccessiblePaths=` can hide resources. `PrivateTmp=` can change the view of temporary directories. A service's `User=` configuration, actual credentials, mount options and runtime state must be evaluated together. These are design awareness topics, not instructions to remove hardening. File 47 owns unit changes.

### 3.4 Diagnostic decision tree

```text
Is operation legitimate and narrowly authorized?
  NO -> retain restriction; escalate suspicious request
  UNKNOWN -> stop; request access contract from owner
  YES -> confirm actual process + path + operation + time
          |
          v
  Does evidence show a path/DAC/ACL/mount/sandbox failure?
     YES -> correct only authorized cause; retain MAC controls
     UNKNOWN -> collect scoped evidence; do not guess
     NO known obstacle -> inspect actual MAC state and relevant event
          |
          v
  Matching effective denial with clear subject/object/permission?
     NO / missing -> unresolved; investigate collection and other gates
     YES -> compare actual vs intended labels/profile and access contract
             -> incorrect deployment? restore approved convention
             -> intended restriction? keep it
             -> authorized new need? policy-owner review
          |
          v
  Verify approved positive operation AND preserved negative restriction
  Record before/after, policy state, rollback, residual uncertainty
```

Multiple causes can coexist. Do not assume a correlated MAC record proves every other gate passes. If a single corrected misconfiguration exposes a second independent restriction, reassess rather than accumulating permissions.

## 4. SELinux denial diagnosis

### 4.1 What an AVC tells you

SELinux applies policy to subject and object contexts, object class and requested permissions. The Access Vector Cache (AVC) caches decisions; a logged AVC denial describes a relevant access decision, not an instruction to authorize it. Context commonly has `user:role:type:level` fields. Type enforcement often determines allowed subject-domain/object-type/class/permission combinations. The `level` portion can contain sensitivity and categories; do not drop these from the diagnostic merely because a type matches.

Consider the following **fabricated training records**. The names, epoch, event number, PID, contexts and policy summary are invented. They are not a genuine audit record export and are not intended for ingestion by audit tools.

```text
type=AVC msg=audit(1796465060.120:401): avc: denied { read } for pid=2104 comm="lab-worker" name="model.bin" dev="vda1" ino=4201 scontext=system_u:system_r:lab_worker_t:s0 tcontext=system_u:object_r:lab_staging_t:s0 tclass=file permissive=0
type=SYSCALL msg=audit(1796465060.120:401): success=no exit=-13 pid=2104 comm="lab-worker" exe="/usr/local/bin/lab-worker"
type=PATH msg=audit(1796465060.120:401): item=0 name="/srv/lab/models/model.bin" inode=4201
```

| Field | Meaning in this example |
|---|---|
| `audit(1796465060.120:401)` | Event timestamp (epoch seconds plus fraction) and serial; correlate records within same host/boot/log source |
| `avc: denied { read }` | Requested read permission denied by the policy decision |
| `pid`, `comm`, `exe` | Process ID, task name and executable evidence; comm alone is not verified identity |
| `name`, `dev`, `ino` | Object clues; basename alone is not full path; use related path evidence |
| `scontext` | Subject context, type/domain `lab_worker_t` |
| `tcontext` | Target context, type `lab_staging_t` |
| `tclass=file` | Object class (different permissions can apply to `dir`, sockets and other classes) |
| `permissive=0` | The example records an enforcing decision rather than permissive-only report |
| `success=no exit=-13` | Associated syscall failed with Linux negative EACCES in this simplified example |
| `PATH` | Additional path/inode evidence; related records may not always be available |

The record supports a policy denial of read access by that subject to that object. It does not establish that `lab_staging_t` is wrong, whether the data is authorized, or that all other dependencies are healthy. The real record can have extra fields and multiple PATH entries; audit records may encode paths, and raw output differs from interpreted output. A `USER_AVC` record can originate from a userspace security decision; do not mechanically equate it to a particular kernel syscall. A record with `permissive=1` is a policy would-deny event; actual success/failure must be checked separately. A globally enforcing report does not exclude a permissive domain.

### 4.2 Query and correlate the audit evidence safely

In the authorized SELinux VM, check `getenforce` and `sestatus` for mode and status (if available). Use only the lab's existing, benign failure, with time and approved identity recorded. Ask the administrator for a narrow export if logs are restricted. The following are reference commands for that approved guest, not commands to run on an arbitrary machine:

| Query | Interpretation and safety |
|---|---|
| `ausearch -m AVC,USER_AVC -ts recent` | Select recent events containing specified record types; local recent typically means last ten minutes; query may return related records. On a busy machine this can expose unrelated records; use only a dedicated guest or an admin-scoped export. |
| `ausearch -a EVENT -ts recent` | Find audit event serial in the intended time window; verify host and boot scope, not just serial. |
| `ausearch -m AVC,USER_AVC -ts recent -i` | Human-readable interpretation; name lookups can reflect the interpreting machine or current identity database; preserve raw evidence separately. |
| `ls -Zd -- PATHNAME` | Actual context of a specified directory or file without listing directory contents; context support may be absent. |
| `ps -p PID -o label=,pid=,comm=` | Subject label for authorized live process, where ps supports it; inspect actual worker rather than assume a unit's main process. |
| `matchpathcon PATHNAME` | Expected context from active file-context mappings; not actual context or proof of permission. |
| `matchpathcon -V PATHNAME` | Compare existing object's context with expected context; consult local semantics and status for mismatch versus errors. |
| `restorecon -n -v PATHNAME` | Preview expected relabel action without setting context; use one exact authorized path, no recursive/force options; do not apply here. |
| `semanage fcontext -l -C` | Inspect local file-context customizations where available; potentially broad policy information, so ask policy owner for relevant scoped result. |
| `getsebool BOOLEAN` | Read a specific reviewed policy Boolean; not a recommendation to toggle it. |

`ausearch` commonly comes from audit tools, `getenforce`/`sestatus` from distribution-specific SELinux utilities, `restorecon` from policycoreutils and `semanage` from policy-management packages; check release package metadata, not generic installation commands. `ausearch` nonzero may mean no matching events or an error depending on circumstances; inspect stderr, permissions and local manual. Auditd may route events to `/var/log/audit/audit.log`; the journal or kernel logging route may also contain relevant data. These locations and retention differ. Use authorized time and identity scoping and preserve related records. Never recursively read audit files or clear logs. Logs are not guaranteed to contain all accesses.

For the synthetic records, all three share the same timestamp/serial; the original application event also must agree on time, path and operation. If event 402 reports a write refusal to an unrelated file, do not mix the two. If the process exited, current `ps` cannot establish its historical label; rely on historical scoped records. A later label observation describes a later state, not necessarily the exact object at failure (inode, mount and deployment may have changed).

### 4.3 Distinguish actual label from intended mapping

Assume the synthetic service's approved artifact location has expected type `lab_model_t`; a policy-owner extract says `lab_worker_t` may read `lab_model_t:file`, not `lab_staging_t:file`. The actual context in event 401 is `lab_staging_t`. Current approved path inspection (synthetic) confirms the mismatch and a reviewed manifest confirms this is the approved artifact. DAC, mount and service sandbox checks show no known obstacle to the read.

The likely cause is a deployment labeling inconsistency, not necessarily a missing policy allow. Ask how the artifact was created, moved, copied or restored: some operations preserve extended attributes or inode labels; behavior depends on tools, filesystem and options. A file moved within the same filesystem may retain its inode label; a newly created copy may inherit context according to policy or preservation options. Do not assume every copy or move changes labels. Path mappings determine expected contexts, while labels attached to objects are actual state. A correct label still does not prove the requested policy permission exists.

For a known approved standard path, a policy owner may authorize restoring the existing expected label using the distribution's supported relabel procedure after preview. For a genuinely new authorized path, an appropriate persistent file-context mapping may be needed, then a controlled relabel. `semanage fcontext` manages mapping rules; adding a rule does not itself relabel existing files. Local mapping precedence and pattern scope matter; broad regular expressions can unintentionally relabel many paths. `chcon` directly changes an object's context and may be undone by later relabeling; it is not the usual persistent mapping mechanism. Do not use it as an expedient fix. A policy Boolean may permit a supported application feature but can affect more than a single request; only review an applicable documented Boolean and its blast radius. Do not enable it because the name sounds related.

### 4.4 Why automatic allow generation is unsafe

`audit2allow` can assist a qualified policy engineer in understanding denied permissions and generating candidate allow rules. It cannot determine whether a request was authorized, whether an artifact is mislabeled, whether the application is compromised, or whether a different configuration already satisfies the requirement. A deny log is not a permission specification. Never automatically generate/install a module from observed denials in this lesson. Likewise, no `setenforce 0`, domain permissive switch, broad relabel, disabling audit suppression, or editing SELinux configuration to remove enforcement. Such changes alter security behavior beyond the scope of diagnosis. If required for deeper diagnostics, the policy owner designs a separate approved isolated experiment; this course does not require it.

## 5. AppArmor denial diagnosis

### 5.1 Profile attachment and operation-specific rules

AppArmor confines applications under loaded profiles using path-oriented filesystem rules and additional kinds of controls. A profile name need not equal an executable path; attachments, transitions, child profiles, includes, variables, aliases, glob semantics and namespace views can affect the effective rule. A file under `/etc/apparmor.d/` is a policy source, not proof of a loaded enforcing profile. `aa-status` describes accessible runtime state; profile attachment must be checked for the actual process.

The following is a **fabricated training record**, not real evidence:

```text
audit: type=1400 audit(1796465120.250:502): apparmor="DENIED" operation="open" class="file" profile="lab-worker" name="/srv/lab/releases/v2/model.bin" pid=2201 comm="lab-worker" requested_mask="r" denied_mask="r" fsuid=1500 ouid=1501
```

| Field | Meaning |
|---|---|
| `apparmor="DENIED"` | Recorded denial; correlate actual mode and outcome |
| `operation="open"` and `class="file"` | Operation and resource class (formats differ by release) |
| `profile="lab-worker"` | Actual profile reported for this event, not assumed from executable basename |
| `name=...` | Resource name observed by policy mediation; not necessarily host pathname |
| `pid`, `comm` | Correlation clues, not sufficient identity alone |
| `requested_mask="r"` | Requested file read permission |
| `denied_mask="r"` | Read permission denied in this record; may be subset of requested mask |
| `fsuid`, `ouid` | Filesystem UID of requesting process and owner UID of object in reported context |

Some records concern execution, networking, signals, capabilities or other operations, with different field schemas. Do not interpret every mask as a Unix octal mode. Example `requested_mask="rw" denied_mask="w"` identifies an attempted write permission that was denied; it does not prove the combined open succeeded, nor imply a grant of Unix permissions. A learning/complain-mode `ALLOWED` record may indicate a would-deny missing rule rather than an intended allow. Explicit deny rules can remain enforced in complain mode; explicit denials can suppress logging unless configured to audit. Do not turn on complain mode for the exercise.

### 5.2 Safe inspection reference

| Query or source | Diagnostic purpose and limitation |
|---|---|
| `aa-status` | Inspect loaded profiles and reported confinement where authorized; missing security filesystem or insufficient privileges makes evidence incomplete. |
| `aa-status --enabled` | Check utility's enabled test where supported; read local exit code meanings, not proof of confinement of specific process. |
| `cat /proc/PID/attr/current` | Read security attributes of exact authorized PID; interface and output depend on active LSMs, stacking and kernel. |
| `cat /proc/PID/attr/apparmor/current` | AppArmor-specific process attribute where exposed; absent path or denial is not proof of no profile. |
| `journalctl -k --since '10 min ago' -n 50 --no-pager` | Bounded current-boot kernel records in dedicated guest; compare time/profile/PID/name/operation. |
| Approved audit extract | Relevant event records from auditd or configured logging pipeline; audit routing varies. |
| Approved profile source and included-rule summary | Compare actual loaded profile against expected policy revision; do not dump full profiles or unrelated paths. |

`aa-status` may be packaged with AppArmor or its utilities; inspect release documentation and local help. A restricted container can report that module or utility exists while preventing status visibility. A failed read is an observation of the access boundary. Use no `sudo` merely to overcome it; ask the owner for approved evidence. Kernel logs can include unrelated sensitive metadata. Do not search all hosts, read real secret files, or collect a whole journal. A logged policy load/replace message is not a denied operation.

`aa-logprof` is an interactive profile-assistance tool that can suggest rules based on logged events and can modify profiles. This is **not read-only by default as an overall workflow** and is not part of the lab. Like automatic SELinux rule generation, its suggestions require authorization, understanding of actual operation and policy-owner review. No broad wildcard permissions, disabling profiles, complain-mode switching or profile reloads in this exercise.

### 5.3 Diagnose a legitimate path drift versus inappropriate access

Assume a supplied enforcing-profile summary authorizes reads of `/srv/lab/models/model.bin` only, and explicitly keeps other dataset areas and writes outside the approved contract. A release unexpectedly looks for `/srv/lab/releases/v2/model.bin`. The actual profile is `lab-worker`, and the record 502 matches the application request. The worker's DAC and service view allow reading the target. Two different legitimate designs could explain the failure:

1. Deployment intended to publish the approved artifact to the existing supported location but the application points elsewhere. Correct the deployment path after verifying artifact identity and authorization. There may be no policy change required.
2. New location is genuinely an approved requirement and the deployment cannot use the old convention. Ask the policy owner to review a narrowly scoped read permission for the exact necessary resource, including includes, glob expansion, transitions and impact on other confined processes. Preserve all write restrictions and unrelated paths. Review candidate source, syntax, runtime loading and rollback through the authorized procedure in a disposable VM; do not execute those changes here.

A third possibility is that the new path contains unapproved data or an unexpected symbolic link. Retain the denial and investigate. A path match alone does not establish data authorization; the actual resolved object, approved artifact manifest, filesystem view and policy behavior matter. Do not create symlink or path tricks to work around policy. If a real deployment requires a profile revision, the security owner must define both the positive access case and the protected negative cases.

## 6. Guided practical — bounded observations and synthetic denial triage

### 6.1 Read-only tool admission

Run only on an authorized normal-user Linux environment. This inventory checks tools, not active policy. It does not install anything or read logs. If root, stop and use the approved normal user. The block prints no real identifiers other than tool basenames.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Stop: use the approved normal-user lab.' >&2
else
    for tool in namei stat getfacl findmnt journalctl ausearch getenforce sestatus matchpathcon restorecon aa-status; do
        if command -v "$tool" >/dev/null 2>&1; then
            printf '%s: present\n' "$tool"
        else
            printf '%s: unavailable\n' "$tool"
        fi
    done
fi
```

For approved guest-only live observations, use the exact reference commands in Sections 3–5, after verifying the local manual, authorized identity and target. If a guest does not have SELinux or AppArmor, mark the affected live competency pending and use the supplied cases below. Do not enable a framework or change kernel state to satisfy the course. A successful inventory does not imply any policy is active. The remainder is executable in an ordinary Bash environment without either framework.

### 6.2 Prepare synthetic evidence (F class)

Use a dedicated Bash session in approved Linux-native HOME, no mounted host shares, no existing `macdiag-lab.*` workspace reuse. No actual logs or policy files are needed. Keep the same session for all fixture blocks. If a command fails unexpectedly, stop, preserve the small fixture, inspect and clean only known entries. This example creates a private directory, one tiny evidence note and a known synthetic data file; `umask 077` affects this lab shell only. Confirm the physical home path before creating the workspace. The code does not touch any file outside the fresh workspace except reading standard system utilities.

```bash
[ "$(id -u)" -ne 0 ] || exit 64
cd -- "$HOME" || exit 1
pwd -P
# Confirm this is the approved Linux-native home before continuing.
umask 077
LAB=$(mktemp -d -- "$HOME/macdiag-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf '%s\n' 'synthetic model' > model.txt || exit 1
printf '%s\n' 'SYNTHETIC ONLY: event 401 and 502; see lesson.' > case-note.txt || exit 1
chmod 600 -- model.txt case-note.txt || exit 1
stat -c '%a %s %n' -- model.txt case-note.txt || exit 1
```

Expected model file: 16 bytes including newline, mode 600; note is private as well. Verify actual results independently. The two synthetic records from Sections 4 and 5 are the incident dataset, not collected from your machine. This note merely identifies those case IDs. No actual profile loaded or label changed.

### 6.3 A small bounded triage model

In a real investigation, an operator must interpret audit events with contextual evidence. Here, practice the *decision contract* with four manually assessed inputs. The script is deliberately not an audit parser, not a policy checker, and cannot grant access or diagnose an actual system automatically. It never reads real audit logs or modifies anything. Inputs are restricted to enumerated strings, with no executable content. Arguments describe evidence, not user-controlled requests for privileges.

| Argument | Allowed values | Meaning |
|---|---|---|
| Authorization | `approved`, `prohibited`, `unknown` | Access contract as established by owner |
| Other gate evidence | `blocked`, `clear`, `unknown` | Known ordinary/path/mount/sandbox restriction, no known obstacle after scoped checks, or incomplete |
| MAC event | `matched`, `absent`, `unknown` | Matching effective denial confirmed, no matching denial found in bounded evidence, or insufficient evidence |
| Deployment mapping | `drift`, `correct`, `unknown` | Verified mismatch with approved label/profile/path convention, correct convention, or uncertain |

Decision precedence: prohibited overrides all and preserves restriction; unknown authorization requires owner clarification; another known obstacle requires ordinary diagnostic action before more policy work; a missing effective denial leaves the MAC hypothesis unresolved; confirmed effective denial plus drift prompts deployment correction review; confirmed effective denial with correct mapping requires policy-owner review, not an automatic grant; unknown mapping requires more evidence. If other gates are unknown, do not declare the issue isolated. Exit code 0 means an applicable recommendation was produced, **not that access is allowed or fixed**. Code 1 = retain restriction; 2 = unresolved; 64 = invalid input or forbidden execution identity. This convention is local to this script, not Linux standard error codes.

Save the following in the newly created fixture exactly as shown. The script executes only Bash built-ins plus `id`, no external data reads or shell evaluation of inputs. Read it before running. `bash -n` checks syntax but not logic or safety; use independent expected outputs next.

```bash
cat > triage.sh <<'SCRIPT'
#!/bin/bash
# Synthetic educational decision model; not an audit parser or policy tool.
if [ "$(id -u)" -eq 0 ] || [ "$#" -ne 4 ]; then
    printf '%s\n' 'INVALID_INPUT_OR_IDENTITY'
    exit 64
fi
case "$1" in approved|prohibited|unknown) ;; *) printf '%s\n' INVALID_INPUT; exit 64;; esac
case "$2" in blocked|clear|unknown) ;; *) printf '%s\n' INVALID_INPUT; exit 64;; esac
case "$3" in matched|absent|unknown) ;; *) printf '%s\n' INVALID_INPUT; exit 64;; esac
case "$4" in drift|correct|unknown) ;; *) printf '%s\n' INVALID_INPUT; exit 64;; esac
if [ "$1" = prohibited ]; then
    printf '%s\n' RETAIN_RESTRICTION
    exit 1
elif [ "$1" = unknown ]; then
    printf '%s\n' REQUEST_AUTHORIZATION_EVIDENCE
    exit 2
elif [ "$2" = blocked ]; then
    printf '%s\n' REVIEW_OTHER_GATE
    exit 0
elif [ "$2" = unknown ]; then
    printf '%s\n' REQUEST_OTHER_GATE_EVIDENCE
    exit 2
elif [ "$3" != matched ]; then
    printf '%s\n' REQUEST_CORRELATED_MAC_EVIDENCE
    exit 2
elif [ "$4" = drift ]; then
    printf '%s\n' REVIEW_DEPLOYMENT_CORRECTION
    exit 0
elif [ "$4" = correct ]; then
    printf '%s\n' REQUEST_POLICY_OWNER_REVIEW
    exit 0
else
    printf '%s\n' REQUEST_MAPPING_EVIDENCE
    exit 2
fi
SCRIPT
chmod 600 -- triage.sh || exit 1
bash -n triage.sh || exit 1
```

The root refusal protects the intended learning boundary; it is not a security sandbox. Use only trusted code in the private workspace. No real decisions are made solely from this output. Calling via `bash` requires read access, not an executable bit.

### 6.4 Guided cases: predict, run, compare

Use the following table as an independent expected-result oracle. Read all arguments and predict the branch before executing; ask which new evidence would change a decision. Cases C–H are additional fictional summaries, not real audit captures.

| Case | Inputs in order | Expected text | Status |
|---|---|---|---:|
| A — SELinux label drift, event 401 | approved clear matched drift | REVIEW_DEPLOYMENT_CORRECTION | 0 |
| B — AppArmor authorized new requirement, event 502; approved convention now includes new location but effective policy lacks necessary read | approved clear matched correct | REQUEST_POLICY_OWNER_REVIEW | 0 |
| C — unapproved write to immutable model | prohibited clear matched drift | RETAIN_RESTRICTION | 1 |
| D — unclear data owner approval | unknown clear matched correct | REQUEST_AUTHORIZATION_EVIDENCE | 2 |
| E — ACL mask blocks write | approved blocked absent correct | REVIEW_OTHER_GATE | 0 |
| F — worker credentials unavailable | approved unknown matched drift | REQUEST_OTHER_GATE_EVIDENCE | 2 |
| G — no correlated record | approved clear absent drift | REQUEST_CORRELATED_MAC_EVIDENCE | 2 |
| H — matched denial, unknown mapping | approved clear matched unknown | REQUEST_MAPPING_EVIDENCE | 2 |

Run the following in the same lab shell (do not enable `set -e` for expected nonzero statuses). Capture return codes immediately. The function prints expected and observed results for each case, compares both, and returns 1 for mismatch. Any mismatch stops this block. The expected text is specified outside the triage implementation, rather than derived from it.

```bash
check_case() {
    local expected=$1 expected_rc=$2 actual rc
    shift 2
    actual=$(bash ./triage.sh "$@")
    rc=$?
    printf 'expected=%s/%s actual=%s/%s\n' "$expected" "$expected_rc" "$actual" "$rc"
    [ "$actual" = "$expected" ] && [ "$rc" -eq "$expected_rc" ]
}
check_case REVIEW_DEPLOYMENT_CORRECTION 0 approved clear matched drift || exit 1
check_case REQUEST_POLICY_OWNER_REVIEW 0 approved clear matched correct || exit 1
check_case RETAIN_RESTRICTION 1 prohibited clear matched drift || exit 1
check_case REQUEST_AUTHORIZATION_EVIDENCE 2 unknown clear matched correct || exit 1
check_case REVIEW_OTHER_GATE 0 approved blocked absent correct || exit 1
check_case REQUEST_OTHER_GATE_EVIDENCE 2 approved unknown matched drift || exit 1
check_case REQUEST_CORRELATED_MAC_EVIDENCE 2 approved clear absent drift || exit 1
check_case REQUEST_MAPPING_EVIDENCE 2 approved clear matched unknown || exit 1
```

These eight checks exercise all distinct recommendation branches. The output records a synthetic reasoning category; it cannot establish real policy state. Notice that a confirmed effective denial and a known ordinary permission issue can coexist in evidence from different stages or operations. Correlate the actual failure before claiming either is the sole cause.

### 6.5 Failure guards and recovery

Test unknown evidence separately from malformed input. In the following, `unknown` is a valid explicit evidence value; `maybe` is invalid. Missing or extra arguments return 64. An invalid argument is not interpreted as a permission. Test prohibited with unknown evidence to confirm that the protection remains in place; retry an approved case and ensure the model still produces the expected result. No actual restriction is changed.

```bash
check_case INVALID_INPUT 64 approved clear maybe drift || exit 1
check_case INVALID_INPUT 64 maybe clear matched drift || exit 1
check_case INVALID_INPUT 64 approved maybe matched drift || exit 1
check_case INVALID_INPUT 64 approved clear matched maybe || exit 1
check_case INVALID_INPUT_OR_IDENTITY 64 approved clear matched || exit 1
check_case INVALID_INPUT_OR_IDENTITY 64 approved clear matched drift extra || exit 1
check_case RETAIN_RESTRICTION 1 prohibited unknown unknown unknown || exit 1
check_case REQUEST_CORRELATED_MAC_EVIDENCE 2 approved clear unknown correct || exit 1
check_case REVIEW_DEPLOYMENT_CORRECTION 0 approved clear matched drift || exit 1
```

Do not test the root guard by escalating privileges. Review its logic on paper. Record actual results, including expected nonzero values. The model has 3⁴ = 81 valid input combinations. Eight branch representatives and two additional unknown/prohibited checks exercise important conditions; they are not an exhaustive proof unless the remaining combinations are independently checked. If you add a case later, test both expected message and status, not just one.

### 6.6 Ordinary permission experiment and independent content preservation

This demonstration connects File 42's ordinary permission model to incident diagnosis. Only the owned synthetic `model.txt` changes mode. Under the intended normal user with no DAC override capability, writing to mode 0400 should fail. If the append unexpectedly succeeds, stop, preserve evidence and inspect identity/capabilities/environment; do not change other permissions. A failure can have multiple causes, so compare mode before/after and check that the original content survives. Do not label this a live MAC denial. The reference copy is created from a separately specified constant, not copied after failure.

```bash
printf '%s\n' 'synthetic model' > expected.txt || exit 1
chmod 400 -- model.txt || exit 1
stat -c '%a %s' -- model.txt || exit 1
if (printf '%s\n' 'unauthorized write' >> model.txt) 2> write-error.txt; then
    printf '%s\n' 'Unexpected write success; stop and investigate.' >&2
    exit 1
else
    printf '%s\n' 'Write refused; inspect fixture error locally.'
fi
cmp -- expected.txt model.txt || exit 1
chmod 600 -- model.txt || exit 1
[ "$(stat -c '%a' -- model.txt)" = 600 ] || exit 1
cmp -- expected.txt model.txt || exit 1
printf '%s\n' 'Mode restored and original bytes preserved.'
```

The test proves a refused append and preserved bytes in this fixture, not full policy enforcement. Read `write-error.txt` locally only; its content is synthetic fixture evidence. The restored mode 600 is checked, but a real service positive test would require the intended subject and an actual approved read. A negative test would require a separate harmless prohibited object/operation under the same identity in the authorized guest, never a real confidential path. Do not try to bypass a refusal. In a live incident, preserve originals and do not overwrite evidence to produce a clean result.

### 6.7 Cleanup and verification

Preserve only your sanitized notebook (no raw host data). Before cleanup, verify `$LAB` is the exact fresh directory under the approved HOME, that the five known files are owned regular files and not symlinks, and no additional contents need preservation. If any path or ownership differs, stop and inspect; do not use recursive removal. This step removes only explicitly named fixture files, no user or host configuration. The code checks the directory identity and expected entries; a changed directory is not automatically safe to delete. After removal, verify directory absence.

```bash
case "$LAB" in "$HOME"/macdiag-lab.????????) ;; *) exit 1;; esac
[ -d "$LAB" ] && [ ! -L "$LAB" ] && [ -O "$LAB" ] || exit 1
cd -- "$LAB" || exit 1
# Count all immediate entries, including hidden entries, in this tiny private fixture.
entries=$(find . -mindepth 1 -maxdepth 1 -printf x) || exit 1
[ "${#entries}" -eq 5 ] || exit 1
for f in model.txt case-note.txt triage.sh expected.txt write-error.txt; do
    [ -f "$f" ] && [ ! -L "$f" ] && [ -O "$f" ] || exit 1
done
rm -- model.txt case-note.txt triage.sh expected.txt write-error.txt || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
[ ! -e "$LAB" ] && [ ! -L "$LAB" ] || exit 1
printf '%s\n' 'Fixture removed.'
```

If the workflow stopped before creating all files, inspect the actual known fixture entries and remove only those explicitly identified; the normal cleanup guard intentionally refuses missing/unexpected conditions. Leave a nonempty directory intact rather than broadening deletion. Restore ordinary modes only on known owned files if necessary, or discard the disposable guest after preserving sanitized evidence. No scheduler, daemon, security mode, label, profile, boot or mount state was changed by these steps. Exit the dedicated shell to discard its umask and variables.

## 7. Guided incident walk-throughs

### 7.1 Incident A — approved model, wrong SELinux type

**Synthetic evidence packet:** service owner approves read of the new model only. Actual running worker is `lab_worker_t`; object context has type `lab_staging_t`; expected context mapping for the existing approved model path has type `lab_model_t`. Policy-owner summary permits read of the latter. DAC and namespace checks show the worker's group can read; the relevant directory is traversable; the approved artifact manifest matches. Event 401 is correlated to the failing read; enforcing status is confirmed for this example. A separate unrelated event records a refused write to a different file.

**Reasoning:** The actual type differs from the approved mapping; the denial matches the operation and object. We have no reason to widen the existing allow rule to the entire staging type. That type might protect unfinished artifacts or a different tenant's data. The expected corrective path is to repair the deployment's labeling process, after the owner verifies the target and expected policy. A `restorecon -n -v` preview may support the proposed correction, but is not itself a correction. A label correction can change permissions for multiple subjects, so review all consumers of the object. If the expected mapping is wrong, do not restore it until policy ownership resolves the conflict.

**Verification plan (paper):** capture actual and expected labels, manifest and mode before change; obtain approval; administrator uses supported narrow correction in disposable guest; verify actual context after correction, no wider mapping changed, intended worker reads the approved artifact, denied write remains denied, unrelated staging file remains inaccessible, and enforcing state unchanged. Record both results with the actual process context and time. A new read success alone does not prove all security requirements survived.

### 7.2 Incident B — AppArmor profile and deployment revision

**Synthetic evidence packet:** event 502 matches worker read of new path. The running profile still permits the previous path. The release contract was updated to include the new approved artifact path but effective policy revision was not. The exact requested operation is read; not directory creation, write, execute or access to neighboring releases. DAC and sandbox evidence for this example is clear. The change owner can either restore the previous deployment convention or propose a narrow approved update to policy.

**Reasoning:** A file at the new path and a record containing `DENIED` does not authorize a global new rule. Review the actual loaded profile and included policy; verify that the change is authorized, whether using the existing supported location satisfies the requirement, and whether the rule affects other processes. In the exercise assume the new convention is required; the decision model requests policy-owner review. That is an escalation category, not permission to edit profile files.

**Verification plan (paper):** record old and candidate policy revisions and approved read path, confirm exact profile attachment, review syntax using the release-specific policy tooling in the isolated guest (by policy owner), approve scoped application, verify running profile is the intended revision and enforcing. Run approved read and separate harmless prohibited write and sibling-path tests. If any negative case unexpectedly succeeds, stop the affected test workflow, preserve evidence and use the approved rollback. Do not accept a broader grant to make a test green. Confirm old profile reloaded and attached if rollback occurs; a saved source file alone does not restore kernel policy.

### 7.3 Incident C — ordinary permission mask, no MAC evidence

**Synthetic evidence packet:** a service user has an ACL entry `user:lab_worker:rw-`, but effective mask `r--`; parent search is allowed, object path is valid and mounted read/write. The request was a legitimate write to an approved scratch output file. No matching effective MAC denial is available. The ordinary permission failure is a concrete obstacle. It does not rule out a later MAC denial.

**Reasoning:** The ACL mask yields effective read only. If a write is required and approved, review the ACL narrowly with workspace owner. Changing the mask can expand effective permissions of several named users or groups, so compute the impact on every affected entry; use a dedicated output workspace rather than expanding access to model inputs. The owner should verify intended writer access and another reader's write denial. If the corrected ACL exposes a new effective MAC denial, gather correlated evidence and diagnose that separately. If the write requirement was not approved, no change is needed.

### 7.4 Incident D — read-only service filesystem view

**Synthetic evidence packet:** application attempts to create a report under a mounted path it can read. Host mode is 0770 and the worker belongs to the group. The service unit config includes `ProtectSystem=strict`; supplied runtime mount evidence shows that the target is read-only inside the worker's mount namespace. Application reports an original `EROFS` error. No correlated MAC record is available.

**Reasoning:** The runtime read-only view explains the write failure under the stated evidence. The correct design may be a dedicated authorized output directory supported by existing configuration. If a unit exception is needed, review its exact writable scope with the owner; do not remove the entire protection. File 47 owns unit lifecycle and validation. A host-shell `touch` would not prove service functionality and must not be tried on real data. No command in this exercise changes a unit or mount.

### 7.5 Incident E — incomplete evidence and expected denial

**Synthetic evidence packet:** application log says `Permission denied`, but the process ended before its attributes were captured. The audit query was unauthorized; the only visible message is a profile load from another boot. There is no approved contract for reading a different tenant's data.

**Reasoning:** Unknown authorization means stop, even if a technical workaround seems possible. Request a scoped record and requirement from the policy owner. If the operation is prohibited, keep the denial and escalate any suspicious attempt through the incident process. If the request is approved later, gather matching evidence before proposing any fix. A missing or inaccessible log must never be converted into a permission grant. Incident closure may properly state unresolved rather than invent a cause.

## 8. Remediation governance, rollback and acceptance testing

### 8.1 Choose the smallest authorized correction

| Verified situation | Preferred direction | Required review |
|---|---|---|
| Wrong application path | Correct application/deployment configuration | Owner verifies intended path and artifact identity |
| Wrong DAC owner/group/mode or ACL | Restore approved minimum rights on relevant object | Workspace owner reviews effective rights and other users |
| Incorrect SELinux actual context at existing approved mapping | Review narrow restoration of expected label | Policy owner confirms mapping and impact |
| New SELinux path needs approved persistent mapping | Review exact supported context rule and relabel scope | Security owner verifies pattern, precedence and recovery |
| AppArmor profile mismatch with authorized required path | Review supported application location first; otherwise narrow policy revision | Profile owner reviews loaded policy, includes and actual attachment |
| Existing policy intentionally refuses action | Preserve restriction | Document requirement, escalate anomalous access if appropriate |
| Evidence incomplete or policy unknown | No change; request scoped evidence | Authorized administrator or security engineer |

Do not weaken multiple gates simultaneously. If a deploy change can meet the requirement without a policy change, it is often easier to maintain and reason about, but review data flow and path identity first. A temporary change is not inherently safer if it weakens protection for a live system. No global mode changes, broad permission grants, profile unloading, unsupervised module generation, or arbitrary relabeling. Label and profile updates are high-impact security configuration actions even when scoped. A read-only preview has less risk, but can still expose sensitive paths and policy metadata.

### 8.2 Change request and recovery checklist (paper exercise, not executable instructions)

Before an authorized administrator applies any policy or labeling correction in a disposable VM, require the following fields:

1. Incident identifier, scope, release and policy version, approved requirement, subject, object and minimal operation.
2. Known target identity, filesystem view, ownership, current/expected label or profile and correlated event evidence. Verify the target has not changed since diagnosis.
3. Impact assessment: related users, domains/profiles, directories, tenants, writable permissions, service restart or policy reload effects, expected availability and confidentiality impact.
4. Proposed correction, why alternatives are insufficient, independent review by service owner and policy owner, authorized execution identity, guest isolation, time window and explicit stop conditions.
5. Baseline backup of relevant configuration and policy source, current active policy revision and required metadata/labels; protect all backup evidence. Confirm restore access, snapshot coverage, and independent recovery where relevant. A source backup without the ability to restore loaded policy and labels is insufficient.
6. Version-specific procedure, syntax and scope validation, expected before/after state, approved application and security tests, monitoring and owner for rollback. Do not assume a particular reload changes the running subject's attachment in every configuration.
7. Rollback decision: unexpected permission grant, failure of a required read, broader label change, policy load error, unrelated service outage or inconsistent evidence. Restore reviewed original configuration, mapping and relevant metadata via the owner-approved mechanism, reload/revalidate where required, and re-test. A VM snapshot may discard newer writes or omit external volumes; coordinate recovery and do not blindly revert a production service.
8. Closure: preserve before/after evidence, record actual operation results, confirm enforcement remains appropriate, confirm rollback or final state, residual uncertainties and follow-up ownership. Do not claim that the correction removed all risk.

No real change is authorized by this learning file. All procedures above are planning and review requirements, not a recipe to modify a production policy. If you cannot confidently identify the policy owner, scope, actual resource and expected security behavior, stop. In the next stage of your career, policy engineering and incident response require additional training, controlled approvals and organization-specific standards.

### 8.3 Acceptance matrix: verify access and security together

For an authorized guest with an instructor-provisioned existing benign test denial, propose a matrix like this. Do not create a denial by changing actual policy for this lesson. Use separate synthetic test objects and an approved minimal application operation, not an attempt to bypass protection. If no guest is available, complete this on paper and mark live competencies pending.

| Case | Actual subject and resource | Expected | Evidence |
|---|---|---|---|
| P1 | Intended model worker reads approved synthetic artifact | Success | Actual worker identity/context/profile, expected bytes or digest, command/app status |
| N1 | Same worker attempts unauthorized write to separate synthetic protected test file | Refused | Observed error, relevant policy evidence if available, bytes unchanged |
| N2 | Same worker requests synthetic unrelated dataset outside allowed scope | Refused | Operation outcome, exact target scope, no exposure |
| P2 | Authorized output worker writes its approved scratch report | Success | Result content, ownership, mode, expected policy scope |
| C1 | Security state after correction | Same intended enforcement, narrow approved changes only | Policy owner's before/after comparison, actual attachment and label checks |
| R1 | Recovery path (if rollback required) | Baseline restored, intended old behavior | Prior revision and context, functional positive and negative checks |

Test under intended identity and environment. An admin shell may have different privileges, domain, profile or mount namespace. A successful syntax check or service status is not evidence of correct access behavior. A negative result must be meaningful: a missing file or unrelated failure is not proof of policy enforcement. Use a known harmless fixture that exists and that ordinary permissions permit if the objective is to isolate a MAC gate; if another gate blocks first, evidence is inconclusive for MAC. Do not infer confinement from a failing operation with no matching mechanism evidence.

**Worked acceptance arithmetic (illustrative):** a team plans 2 positive tests, 2 negative tests and 1 policy-state comparison. Four match expectations and the negative write test unexpectedly succeeds. Pass count = 4/5 = 80%. Despite the numerical score, the change must not be accepted because the security-critical negative test failed. Similarly, 5/5 synthetic predictions do not replace missing live evidence. Any wrong negative outcome or unresolved mandatory security gate blocks release. Proposed threshold for this lesson: all critical tests and documented boundaries must pass; no average can compensate for a security regression.

### 8.4 Evidence quality and incident closure

Separate observed facts from interpretation. A good incident report names the failing operation, time, environment, mechanism and evidence, including missing or inaccessible sources. It states why the chosen correction is authorized and smaller than alternatives; proves the desired outcome and preserved denials; and records what remains unknown. A poor report says “SELinux was causing trouble, fixed by disabling.” A good report might instead say (synthetic) “Event 401 matched the read failure; actual object type differed from the approved mapping; policy owner reviewed a narrow deployment correction; actual enforcement checks are pending.” This is accurate even before live retest. Do not close a security issue solely because application error logs stopped.

## 9. Troubleshooting, compatibility and engineering trade-offs

### 9.1 Troubleshooting checklist

| Observation | Next question or corrective direction |
|---|---|
| `ausearch: command not found` | Is audit tooling available for this release? Use authorized supplied records; no installation on host. |
| Audit query no match or nonzero | Is query scope, time, boot, permission, routing and retention correct? Distinguish no match from tool failure. |
| `getenforce` reports enforcing | Is the actual subject domain enforcing? Is the event associated with the failing operation? |
| `ls -Z` shows unknown context | Does filesystem/tool support context, and is SELinux enabled/visible? Do not assume a label value. |
| `matchpathcon` and actual context differ | Is expected mapping authoritative, resource approved and object unchanged? Ask policy owner. |
| `aa-status` cannot access security filesystem | Visibility blocked; do not infer unconfined or inactive host. |
| AppArmor explicit deny, no matching log | Rule quieting and collection gaps are possible; owner verifies effective policy, no logging changes here. |
| Application works in terminal but fails in service | Compare actual credentials, profile/domain, mount view, working directory and unit restrictions. |
| MAC event exists but application now succeeds | Check permissive/complain state, different operation, earlier boot, changed artifact or deployment; do not equate a historical event with current denial. |
| A policy change unexpectedly allows an unrelated operation | Stop, isolate affected test workflow, report and apply approved rollback; do not accept. |
| Root can access file | Not a valid service authorization test. Verify intended process instead. |

### 9.2 Platform compatibility

| Environment | Suitable approach | Limits |
|---|---|---|
| Supported RHEL/Fedora-family disposable VM | SELinux observation with approved audit access | Policy types, tools and defaults vary by release and local policy; avoid assuming a named type exists |
| Supported Ubuntu/Debian-family disposable VM | AppArmor observation with approved profile evidence | Profiles, installed packages, default attachment and log routing differ; AppArmor may be absent or disabled |
| Native Linux primary machine | Own private fixture, normal-user read-only tool availability | Do not modify labels/profiles, access system audit logs without authorization or use production services |
| WSL | Synthetic Bash exercise in Linux-native HOME | Host/guest security and kernel/init/log support may differ; no Windows path changes |
| Restricted container | Synthetic model and own-file permissions; limited authorized process metadata | Host policy may enforce constraints with no accessible policy filesystem; namespace view not full host evidence |
| No live Linux environment | Paper field decoding, decision tree, acceptance matrix | Actual command execution and live MAC diagnosis remain pending |

The distribution name does not prove which security mechanism runs. Kernel build, boot configuration, LSM stacking support, loaded policy, process attachment and runtime enforcement all matter. Package presence is only inventory. Use version-appropriate local documentation. If the environment differs, record the limitation rather than attempting to emulate host controls by installing a privileged container or disabling policy.

### 9.3 Trade-offs and security engineering judgment

Fine-grained policy reduces unnecessary access and can contain the impact of an application defect, but increases deployment coordination and maintenance burden. Broad rules reduce immediate operational friction at the cost of a larger trust boundary. Standard artifact locations and reviewed deployment procedures can reduce policy churn. Audit retention consumes storage and may expose sensitive metadata; collect only necessary evidence, protect it and follow retention requirements (File 30). More logging can assist troubleshooting but is not a reason to change live audit policy in this course. Avoid unbounded log collection or repeated failure reproduction. A short controlled test with well-correlated data is usually more informative than thousands of noisy denials.

Time-to-recovery and security assurance are separate objectives. A quick change that removes confinement may improve apparent availability but create an unacceptable confidentiality risk. A rollback may restore a previous working revision while the underlying new requirement awaits policy review. Choose remediation based on approved risk, blast radius, evidence quality and reversibility, not on speed alone.

## 10. Engineering applications

| Discipline | Application of this lesson |
|---|---|
| Software/backend engineering | Diagnose service startup/read/write failures while keeping access to unrelated config prohibited. |
| Data engineering | Ensure pipeline reads approved input and writes only to governed output; avoid granting access to raw sensitive zones to solve a single error. |
| DevOps/SRE/platform | Correlate deployment revisions, worker identity, unit restrictions and audit evidence; design a security-aware rollback. |
| ML/MLOps | Distinguish model-read authorization from checkpoint-write authorization; verify promoted model path and label before correcting policy. |
| Generative AI/LLM engineering | Keep retrieval data, provider credentials and generated output within their separately approved access scopes. |
| Agentic AI | Treat denied tool/file access as a policy decision to investigate, not as a reason for an agent to self-escalate or generate broad permission rules. |
| AI infrastructure/cloud | Coordinate guest/container controls with the authorized platform owner; don't assume container-root access or host policy visibility. |
| Solution engineering | Explain to stakeholders why the service must pass both functional and security tests before acceptance. |

No advanced Python, GPU, actual model weights, cloud accounts or enterprise policy-writing knowledge is needed. The transferable capability is incident reasoning: establish requirement, identify actual execution, gather scoped evidence, select the narrow authorized correction, test positive and negative outcomes, and document unresolved evidence. Future operational training will deepen policy management, fleet automation and distributed logging.

## 11. Independent exercises — do not read solutions before attempting

Use only synthetic information or the admitted own-fixture environment. The exercises below intentionally have no complete solutions. Record your prediction, reasoning, selected commands or evidence needed, limitations, and verification criteria. Ask a mentor for review after attempting them.

### Beginner

1. Define DAC, MAC, AVC, subject, object and profile in your own words. Explain why a file owner cannot necessarily authorize an operation prohibited by a MAC policy.
2. Given mode 0750 on the parent and 0640 on a file, determine the group class's ability to traverse, read and write under stated ordinary permissions; identify what additional facts are needed for actual access.
3. A named ACL user has `rw-`, mask `r--`. Calculate effective permission using binary AND. Explain why a final file with read permission can still be inaccessible through a parent directory.
4. Distinguish `EACCES`, `EPERM`, `ENOENT` and `EROFS`. Give one hypothesis for each and identify why the error alone is insufficient to prove MAC.
5. Decode event 401: identify subject type, target type, class, operation and event serial. Which information distinguishes the actual context from the approved mapping?
6. Decode event 502: identify profile, requested/denied mask, resource and process. Explain why the PID alone is insufficient to correlate the event.

### Intermediate

7. Construct an event timeline from a fabricated application error and two audit records sharing an event serial, plus a third record from another boot. Identify which evidence belongs together and what cannot be inferred.
8. A service user is listed in a group database, but its process supplementary groups do not contain that group. Design a read-only check sequence; explain why modifying MAC policy is premature.
9. Design a bounded journal and audit query for a dedicated guest, including time, boot, authorization and redaction. Explain why unit-filtered logs may omit kernel records.
10. An approved artifact moved to a new path has the expected Unix mode but unexpected SELinux type. Distinguish checking actual context, expected mapping, previewing relabel and actually applying a label change. Identify all approval requirements without executing changes.
11. An AppArmor profile allows a read from an existing deployment path, but the release uses a new path. Compare correcting application configuration with changing policy. Identify how includes, glob rules and runtime attachment affect the decision.
12. Extend the synthetic triage exercise with three independently selected valid combinations not in the guided table. Predict outputs/statuses before execution. Provide evidence of results and explain how unknown differs from absent. Do not change the reference implementation before testing.

### Advanced within lesson scope

13. A globally enforcing SELinux system logs a `permissive=1` AVC. The service still reports failure. Develop hypotheses that explain both facts and list the evidence needed to distinguish them.
14. A profile in complain mode still refuses a file write. Explain possible explicit-deny and ordinary permission causes; design an evidence request that does not change mode or logging.
15. A service sees a read-only filesystem even though the host sees it read/write. Construct a diagnostic tree for namespace, mount, unit restrictions and MAC. Specify what would distinguish the primary cause from a secondary gate.
16. Draft a change request for a narrow correction to a synthetic policy/path mismatch. Include minimal scope, review ownership, baseline and recovery, two positive tests, two negative tests and explicit abort conditions. No policy code or live mutation required.
17. An approved new policy passes four of five checks, but the unauthorized read succeeds. Calculate observed pass percentage; make a go/no-go decision and define rollback verification. Explain why the numerical score is insufficient.
18. Produce a complete independent incident report for a new fictional service error: invent a benign synthetic case, provide a consistent event packet, distinguish evidence and hypotheses, decide whether to preserve the denial or recommend an authorized correction, and design tests. Include at least one unknown field and identify when to escalate rather than guess. Defend the report orally without referring to the guided cases.

## 12. Practical evidence, acceptance and mastery

### 12.1 Evidence record template

Use one entry per observation, test or decision. Do not publish raw identifiers or sensitive diagnostic content. Record actual execution results separately from illustrative predictions.

| Field | Your entry |
|---|---|
| Lesson/path and incident ID | |
| Environment, distro/kernel/tool versions, scope and policy state | |
| Authorization and data owner | |
| Expected subject/object/operation and forbidden cases | |
| Evidence class (documented, observed, synthetic, unresolved) | |
| Timestamp, boot/source scope and event correlation | |
| Actual observation, status and redacted evidence | |
| DAC/ACL/path, mount, sandbox and MAC hypotheses | |
| Actual versus expected labels/profile, where relevant | |
| Independent oracle or verification method | |
| Discrepancies and missing information | |
| Proposed correction, reviewer, rollback and stop conditions | |
| Positive and negative results, cleanup evidence | |
| Mastery decision and next remediation task | |

### 12.2 Proposed lesson-level acceptance gates

These gates are instructional criteria, not externally mandated certification thresholds. Module-level `mastery-assessment.md` owns final progression assessment. Reading the lesson is not practical mastery.

| Gate | Acceptance evidence |
|---|---|
| Conceptual understanding | Explain each gate and interpret both synthetic denial formats without conflating them |
| Ordinary permissions | Correctly calculate mode/ACL rights and show independent file-mode/content checks in a normal-user fixture |
| Synthetic diagnosis | All eight guided branch checks, six malformed-input checks, two additional valid edge cases and retry match expected text/status; independent exercise cases tested |
| Reasoning | Distinguish expected protection, deployment mismatch, ordinary failure and unresolved evidence; defend why no automatic allow is safe |
| Practical safety | No actual policy, account, service, mount or kernel mutation; no real secrets or unauthorized logs; fixture cleanup verified |
| Live evidence (where admitted) | Scoped pre-existing benign denial, actual process context/profile, relevant path/label and enforcement state, correlated record and independent operation result; mark pending if environment cannot support it |
| Remediation awareness | Reviewed paper change/rollback plan and meaningful positive and negative tests; actual implementation not required by this lesson |
| Independent performance | Complete an unseen synthetic incident report and defend evidence, security boundaries and residual uncertainty without copying the guided answer |

If a gate fails, identify the specific knowledge gap, revisit the corresponding section and prior lesson, repeat a fresh controlled exercise and compare evidence. Missing live environment means affected live competence remains undemonstrated, even after all synthetic exercises pass. Do not weaken a system simply to acquire evidence. A later authorized lab may supply the remaining live verification. Actual learner progress is recorded only after you perform the work.

## 13. Knowledge consolidation and curriculum integration

The central idea is that a denial can be correct protection. Diagnose from the actual operation, actual subject and object, time and policy state; verify ordinary controls and the process's namespace before claiming MAC is the cause. An AVC identifies a policy decision with contexts, class and permission. AppArmor reports a profile, operation and relevant resource/permission fields. Both may have logging gaps. A matching event is strong evidence only in its correct scope; a missing record is not permission evidence. Correct deployment drift or approved narrow access requirements rather than granting broad permissions. Preserve the intended enforcement state, independently verify positive and negative behavior, and document uncertainties and recovery.

Key recall: actual SELinux context ≠ expected path mapping ≠ allowed permission; profile file ≠ loaded profile ≠ actual process attachment; service configured identity ≠ running credentials; successful command ≠ correct authorization; successful simulation ≠ live MAC enforcement. Use `restorecon -n -v` only as a scoped preview where supported, not a repair. Treat automated rule suggestions as candidates for qualified review, never as authorization.

This closes SC09's theoretical file sequence. Next study [38 — backup, rotation, restore and verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) for independent recoverability and then local rsync workflows. Reuse the service and journal evidence in [Lab 06](../Labs/06-systemd-service-status-and-journal-investigation.md), the [secure workspace project](../Projects/01-secure-shared-data-and-model-workspace.md), and the [service operations project](../Projects/02-local-service-operations-and-log-retention-runbook.md). Review [mastery assessment](../mastery-assessment.md) when available. These are declared curriculum paths and learning handoffs, not claims that the linked files have already been generated or that mastery has been achieved.
