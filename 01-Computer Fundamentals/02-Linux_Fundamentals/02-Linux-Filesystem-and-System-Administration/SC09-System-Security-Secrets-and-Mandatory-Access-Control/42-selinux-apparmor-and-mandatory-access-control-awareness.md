# 42 — SELinux, AppArmor and Mandatory Access Control Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC09-System-Security-Secrets-and-Mandatory-Access-Control/`  
**File:** `42-selinux-apparmor-and-mandatory-access-control-awareness.md`  
**Scheduled position:** 42/70  
**Suggested active study:** 2–3 hours, plus independent practice (proposed).

> **Safety boundary:** This lesson teaches awareness, not policy administration. Never disable SELinux or AppArmor, change enforcement modes, load or unload profiles, relabel files, modify boot parameters, mount securityfs, grant capabilities or install policy packages simply to complete an exercise. Do not inspect another user's processes, credentials or confidential logs. Live framework inspection is restricted to authorized disposable guests; the portable exercise uses a non-root, private Linux-native workspace and a few synthetic records. No real service, account or policy is changed. If a required interface is unavailable, record the missing evidence and use the simulated cases. Do not elevate privileges to overcome a blocked exercise.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 The problem this lesson solves

Consider a model-serving process running under an ordinary service account. Its job is to read a model, accept requests and write a small result file. The account also has read access to other files because several components share the same identity. An attacker exploiting a defect in that process could attempt to read those unrelated files. Unix ownership and permissions alone may not distinguish the intended service operation from the unwanted operation: both requests come from the same process identity.

Mandatory access control (MAC) can provide an additional kernel-enforced boundary. A security policy can allow the service to read its model but deny reading a different resource, even when the normal filesystem permissions would permit the latter. The intended goal is to reduce the damage caused by a compromised program, an incorrect configuration or an unintended action. It does not guarantee that every exploit will fail, that authorized data cannot be misused, or that the kernel is invulnerable.

SELinux and AppArmor are two Linux security mechanisms that implement this kind of policy. Learn their mental models and how to identify relevant evidence before trying to diagnose a denial. This lesson is deliberately separated from detailed diagnosis and remediation in File 49.

### 1.2 Prerequisites and scope

| Curriculum reference | Knowledge reused here |
|---|---|
| Stage 0 OS, security and virtualization foundations | Kernel versus user space, process identity, trust, threat models, VM isolation |
| Module 01 Linux command line and Bash | Quoting, command status, safe paths, private workspaces, command availability |
| [Virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Kernel-provided interfaces and dynamic observations |
| [User and group identities](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | UID, GID, credentials and account identity |
| [Ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Read/write/search permissions, owner/group/other |
| [Octal modes and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Interpreting mode bits |
| [ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Named access entries and effective rights |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorized administrative operations and privilege boundaries |
| [Services](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) and [custom units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Service identity and runtime context |
| [Journal inspection](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Bounded, authorized log evidence |
| [Cgroups and namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | Isolation and resource control are separate mechanisms |
| [Kernel parameters](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md) | Read-only kernel observations; no arbitrary tuning |
| [Secret hygiene](37-ssh-key-file-permissions-and-local-secrets-hygiene.md) and [encryption](41-filesystem-encryption-and-secret-storage-awareness.md) | Confidentiality, credentials and live versus offline threats |

Before practical work, explain what a service account is, why directory search permission matters, why a root test is a poor substitute for a normal user's access test, and how to distinguish a missing command from a failed command. Retrieve previous admission and mastery evidence. If you cannot explain these points, revise the indicated lessons first. Do not infer completed prerequisite learning from the existence of the files.

### 1.3 Outcomes and study method

By the end, independently explain DAC versus MAC; identify subjects, objects, operations and policy; trace an access request through the kernel; interpret SELinux contexts and modes; interpret AppArmor profiles and modes; distinguish installed tools, enabled mechanisms, loaded policy and effective process confinement; select safe observational commands and record limitations; reason about permitted and forbidden operations; and propose an escalation path without weakening security controls.

Study in this order: mental model → access decisions → SELinux → AppArmor → comparison → read-only evidence → simulation → engineering judgment → assessment. Predict before testing. Use local manuals (`man getenforce`, `man sestatus`, `man aa-status`, `man apparmor.d`, `man ls`) when available, and verify version-specific options. Do not install tools just for this lesson.

Evidence labels: **D** documented behavior, **I** illustrative example/calculation, **S** simulated incident or decision, **E** observed execution in an identified environment, **P** pending verification. All sample outputs and fictional policies below are I/S, not actual machine observations. Your own redacted execution record supplies E evidence.

## 2. Discretionary access control and mandatory access control

### 2.1 Authentication, authorization and enforcement

Authentication establishes an identity. Authorization determines whether that identity or execution context is permitted to perform an operation. Enforcement is the actual mechanism that accepts or rejects a request. For instance, authenticating over SSH does not authorize reading every file. Running a service as a designated account restricts its normal privileges but does not by itself establish a comprehensive application confinement policy.

An access decision involves a **subject** (usually a process acting with credentials), an **object** (file, directory, socket, process, device or other kernel resource), a requested **operation** (read, write, execute, signal, connect, and so on), and a set of applicable rules. One subject may be permitted to read an object but not write it. Access is not one permanent yes/no property of a filename.

### 2.2 Discretionary access control (DAC)

In ordinary Linux file access, credentials, owner/group/other permission bits and applicable POSIX ACLs contribute to DAC. It is discretionary in the sense that an authorized owner can normally change permissions or share access within the operating system's rules. The owner cannot necessarily override MAC policy, mount restrictions, immutable attributes or system-wide constraints. Linux capabilities can permit some operations that ordinary DAC would prohibit; they are not a universal bypass of every security mechanism.

Worked example (I): `0640` on a regular file represents owner read/write (4+2=6), group read (4), and other no permissions (0). Assume no ACL, no overriding capabilities, all directories searchable, and a regular process in the owning group but not the owner. Reading is allowed by DAC; writing is denied. If the same process is the owner, DAC allows both. These conclusions are about DAC only. They say nothing about the process's MAC domain or profile. Owner class selection is not a fallback search through the group and other classes.

With ACLs, a named user entry of `rw-` masked by `r--` yields `r--` effective access for that entry. Intersect bit sets: binary `110 & 100 = 100`. Reuse the earlier ACL lesson rather than using mode bits alone when extended ACLs exist. Directory traversal, real filesystem/mount conditions and actual process credentials still matter.

### 2.3 Mandatory access control (MAC)

A centrally governed policy restricts operations based on security attributes of the subject and object or resource. Ordinary users and programs cannot simply grant themselves an exception by changing ownership or mode bits. Authorized policy administrators control how rules are defined, loaded and changed. The exact policy model is framework-specific; MAC is not synonymous with a particular security classification scheme.

Compare a building key (DAC) with a centrally managed rule restricting a maintenance technician to a particular room during assigned work (MAC). The key may open a door, but the additional rule may still prohibit entry. The analogy is limited: Linux security decisions are performed by kernel enforcement code, not a human guard.

### 2.4 Combining decisions

For a simplified operation with both gates applicable and enforcing, assume all other checks pass. Let D=1 if ordinary DAC allows the operation, M=1 if the MAC gate allows it. The result is D AND M.

| DAC | MAC (enforcing) | Result of these two gates |
|---|---|---|
| Allow | Allow | Pass both gates; other checks may still deny |
| Allow | Deny | Deny |
| Deny | Allow | Deny |
| Deny | Deny | Deny |

With four binary combinations, exactly one passes both gates. This is a count of model states, not a probability of a real-world access request succeeding. Adding an unknown state requires careful reasoning: if either known gate denies, the operation cannot pass both; if neither denies but one is unknown, the result is unknown. If both allow, only the modeled gates pass. A permissive policy's predicted denial is not necessarily an effective denial; convert policy decisions into actual enforced outcomes before using the table.

Example (I): a backup program runs as the model owner and the model file is `0600`. DAC allows a read. If an enforcing policy denies that process access to the model type/path, the read fails. Changing the mode to `0644` would expose the file to additional DAC subjects but would not resolve the MAC prohibition. A policy allow cannot make an otherwise denied DAC request succeed merely by existing.

### 2.5 Internal architecture: Linux Security Modules

The Linux Security Module (LSM) framework exposes security hooks in kernel operations. SELinux and AppArmor implement policy checks using these hooks. They are not ordinary background daemons that can be safely stopped to remove or repair access checks. Kernel build configuration, boot-time selection, policy availability and version-specific stacking support determine which mechanisms operate together. An installed management utility does not imply the kernel mechanism is active.

```text
Application process
   | system call (for example open/read/write)
   v
Kernel operation, path lookup and object selection
   |-- credentials, DAC, ACLs and capability checks
   |-- applicable LSM security hooks / loaded policy
   |-- other applicable checks: mount, filesystem, namespaces, etc.
   v
Operation accepted or rejected; possible audit record
   |
   v
Application receives result or error
```

This diagram is a logical relationship, not a guaranteed call sequence. The kernel may check access at several points, including path traversal, opening and later use; checks and caching differ by operation. A failure can prevent other checks from being reached. An error may be returned as `EACCES` (permission denied) or another error depending on the operation; error text alone does not identify the denying layer. Audit messages may be suppressed, filtered, lost or inaccessible. No log is not proof that no restriction exists.

LSMs are distinct from seccomp (system-call restrictions), cgroups (resource accounting and limits), namespaces (resource views), and encryption (protection of data under a particular key/threat model). They can complement those layers. No one layer is a complete sandbox or security guarantee.

## 3. SELinux: label-based security policy

### 3.1 Purpose and internal mechanism

Security-Enhanced Linux (SELinux) supplies policy-driven security decisions using security contexts. It commonly relies on type enforcement: the subject's domain and object's type, object class and requested permissions participate in an authorization decision. Policy rules describe allowed relationships. Additional role and security-level constraints can restrict decisions. A policy decision can be cached by the kernel in an access vector cache (AVC), with policy changes affecting validity. The administrator uses tools to inspect or manage the loaded policy; the kernel enforces it.

A domain is usually a process security type. A file type is a security attribute of an object, not its filesystem format or file extension. Two files with identical bytes and DAC mode can have different labels and policy permissions. A process with the same UID as another process can execute in a different domain. This is why simply comparing usernames cannot establish equivalent SELinux access.

```text
Process context (domain)             Object context (type)
        |                                    |
        +---------- requested operation -----+
                           |
                     object class (file)
                           |
               SELinux policy / AVC decision
                           |
                     allow or deny
```

SELinux checks may apply to more than files, including processes, IPC, sockets and networking objects. The examples here concern regular file access only. Policy language and module compilation are outside scope.

### 3.2 Context fields

A commonly displayed security context is `user:role:type:level`. The final MLS/MCS field can contain ranges or categories, so splitting on every colon and assuming four simple fields can be wrong. A typical fictional file context is `system_u:object_r:model_data_t:s0`; a fictional service context is `system_u:system_r:model_worker_t:s0`. The names `model_data_t` and `model_worker_t` are invented teaching labels, not types that you should expect on a real installation.

| Field | Meaning |
|---|---|
| SELinux user | Policy identity, distinct from a Linux UID or username mapping |
| Role | Policy role; process roles constrain possible domains; ordinary file objects often show `object_r` |
| Type | Process domain or object type; central to common type-enforcement decisions |
| Level/range | Sensitivity and categories or range when used by the policy; `s0` alone is common in examples |

Example (I): `system_u:system_r:worker_t:s0:c12,c35` uses a category-bearing level. Do not assume that seeing `system_u` grants root privileges or that all files ending in `_t` exist in every policy. Policy type names and contexts are distribution and policy dependent.

### 3.3 Rules and transitions

Use this abstract policy table, not loadable SELinux source:

| Subject domain | Object type | Class | Requested permission | Policy decision |
|---|---|---|---|---|
| model_worker_t | model_data_t | file | read | Allow |
| model_worker_t | model_data_t | file | write | Deny (no applicable allow in this model) |
| model_worker_t | secret_data_t | file | read | Deny |
| model_worker_t | result_data_t | file | write | Allow |

A real file open may require additional permissions (such as `open`, `getattr`, directory `search`); these single-operation rows are not a sufficient policy to run a service. A policy allow remains subject to constraints and other kernel checks. Do not translate this table into actual policy rules.

Process execution may trigger a policy-authorized domain transition. The executable's label, initiating context and policy can influence the resulting domain. Executing a program is therefore not always equivalent to continuing in the parent's domain; do not infer the process context from the executable filename alone. Some domains in a targeted policy are unconfined or comparatively broadly permitted, so global enforcing status does not prove every application is narrowly confined.

### 3.4 Labels and filesystem behavior

SELinux file labels are commonly associated with filesystem extended attributes such as `security.selinux` when supported, and the kernel has other labeling mechanisms for special filesystems and mounts. A file label is not merely a property of the text of its path. A policy's expected default contexts are commonly determined by pathname mappings. Current actual labels, expected defaults and policy permissions are different concepts.

When creating a file, its context depends on the process, directory context, relevant transition rules and filesystem behavior. Moving a file within a filesystem may preserve its inode and context, whereas creating or copying a file can give it a new context depending on the tool, flags, policy and destination. Cross-filesystem operations may have different results. Do not assume a rename, copy or backup preserves or corrects labels. A restored file with correct bytes and modes may have the wrong SELinux context; verify separately where appropriate and authorized.

A temporary label change, a persistent pathname-to-context mapping and an authorized application of the expected label are different administrative mechanisms. Tools exist for these tasks, but their mutation syntax and remediation workflow belong to File 49. Do not change labels or policy mappings here. Treat policy booleans as administrator-controlled options that can change allowed behavior, not generic fixes for errors; do not toggle them for experimentation.

### 3.5 Modes and visibility

| State | Interpretation | Limitation |
|---|---|---|
| Enforcing | Loaded SELinux policy is applied to mediated operations | Some domains may be permissive or unconfined; other gates still apply |
| Permissive | SELinux policy violations are generally recorded rather than blocked by SELinux | DAC and other controls may still deny; audit records may not be exhaustive |
| Disabled | SELinux policy enforcement is not active | Do not assume other LSMs or host controls are disabled |
| Unknown/unobservable | Cannot establish state from available evidence | Not equivalent to disabled |

Permissive mode is not a safe default troubleshooting fix. It reduces enforcement and can mask real policy problems; enabling policy on a previously disabled system may involve relabeling and boot/recovery considerations. A policy administrator owns that lifecycle. This lesson never changes modes.

### 3.6 Safe command reference — admitted SELinux guest only

All commands in this table are observational (R), not instructions to install or change configuration. Use the local version and authorized scope. Do not run an inventory of other users' process contexts.

| Command or syntax | What to interpret | Limits |
|---|---|---|
| `command -v getenforce` | Whether shell resolves utility | Not kernel status |
| `getenforce` | Global mode text | Missing tool/error is unknown; inspect status separately |
| `sestatus` | Kernel status, current/configured mode, policy information where available | Output depends on installation, namespace and access |
| `ls -Zd -- ./sample.txt` | Context and name of known fixture (no directory traversal) | `?` or error means unavailable/unknown, not proof of absence of controls |
| `id -Z` | Current command's SELinux context on supported systems | May fail without SELinux support; does not identify a different service |
| `ps -p "$BASHPID" -o label=` | Current Bash process's context if procps supports label field | Restricted views and implementation differences; not all processes |

Run only commands installed in the appropriate guest, one at a time, capture `rc=$?` immediately after each, and record the output category without publishing actual context details. `ls -Z` and `id -Z` are GNU extensions; check local help. A successful command with an unknown label is not evidence of meaningful confinement.

Illustrative output (I, not a real system): `getenforce` prints `Enforcing`; `sestatus` includes current mode enforcing and a loaded targeted policy; `ls -Zd` prints `system_u:object_r:model_data_t:s0 ./sample.txt`. This supports a claim about reported global mode and the label of a particular file at a particular time, but not that a specific process may read it. For that conclusion one needs the subject, operation, effective policy and actual access test.

## 4. AppArmor: application confinement using profiles

### 4.1 Purpose and mechanism

AppArmor is an LSM providing mandatory application confinement using profiles. For file mediation its familiar model uses pathnames and operation permissions. It also supports other types of mediation, including execution, capabilities, networking and IPC, depending on kernel and policy ABI support. A profile defines what a confined subject can do. The kernel compares a request with the active profile and relevant rules rather than relying only on the process's Unix ownership identity.

Profiles can attach to applications through executable attachment rules and authorized transitions; the profile name need not be the executable's literal path. A process may be unconfined by AppArmor, confined by a named profile or subject to stacked restrictions in supported configurations. Profile namespaces and runtime environment can affect what policy is visible. Inspect the actual subject rather than guessing based on the package name.

### 4.2 Profile concepts and paths

A profile often specifies an executable attachment and rules. On many installations source profiles and supporting abstractions are found under `/etc/apparmor.d/`. This location is conventional, not the only source of policy. A file on disk is not automatically an active profile: user-space tooling parses and loads policy, the kernel holds the active representation, and process attachment and mode determine effective confinement. Policy can also be generated by packaging or container tooling.

Consider this *paper profile*, which is intentionally a decision table, not an installable configuration:

| Profile | Path or resource | Operation | Decision in the paper model |
|---|---|---|---|
| model-worker | `/srv/demo/models/model.bin` | read | Allow |
| model-worker | `/srv/demo/models/model.bin` | write | Deny |
| model-worker | `/srv/demo/results/result.txt` | write | Allow |
| model-worker | `/srv/demo/private/key.txt` | read | Deny |

In actual profiles, file rules can express permissions such as read (`r`), write (`w`), append (`a`), memory mapping with execute (`m`) and various execution transitions, among others. Globs, aliases, includes, variables, path resolution and rule qualifiers make real rules more complex than this table. A bare executable allow is not enough to express every file or capability needed by a real application. Do not create these directories in `/srv`, install a profile or copy a guessed rule into `/etc/apparmor.d/` for this lesson.

A symlink, bind mount, renamed file or different namespace can affect path-based mediation and rule matching. Do not test ways to evade a restriction. The correct conclusion is that pathname identity and runtime context matter and policy authors must consider them. AppArmor is primarily pathname-oriented for file rules, not a simple pathname ACL implementation and not limited to file access.

### 4.3 Enforce, complain and other states

| State | Effect for typical profile rules |
|---|---|
| Enforce | Requests not permitted by the enforcing policy are denied, subject to supported rule semantics |
| Complain | Missing permissions generally produce a diagnostic rather than denial by that profile; explicit deny rules may still be enforced |
| Unconfined | Subject is not confined by the applicable AppArmor profile; other controls remain |
| Framework unavailable/disabled | AppArmor enforcement is not active in the observed scope if verified; other controls may remain |
| Unknown | Available evidence cannot establish framework or subject state |

Complain is not identical to SELinux global permissive: it is generally a profile-level mode and explicit deny rules can still take effect. Explicit deny rules may also suppress logging unless audit qualifiers or other settings request it. Other profile modes and rule qualifiers exist depending on the version; consult the local policy language manual. Never change a profile to complain, unload it or disable AppArmor as a shortcut to make a task work.

### 4.4 Safe status inspection — admitted AppArmor guest only

| Command | Purpose | Interpretation boundary |
|---|---|---|
| `command -v aa-status` | Check command availability | Not an enforcement test |
| `aa-status --enabled` | Ask installed utility whether AppArmor appears enabled | Consult local exit-status definitions; nonzero can mean unavailable, disabled, or insufficient access |
| `aa-status` | Inventory reported policy and profile/process counts | May need approved read privileges; can expose unrelated profile names; only use in dedicated guest, redact counts/details as required |
| `head -c 512 -- "/proc/$BASHPID/attr/current"` | Read current shell security attribute in a bounded manner, when supported | Generic interface can refer to another LSM; do not assume every value is AppArmor |
| `head -c 512 -- "/proc/$BASHPID/attr/apparmor/current"` | Inspect AppArmor-specific current attribute where exported | Missing or restricted path means observation unavailable |

`aa-status` commonly has documented exit statuses 0 (enabled with policy loaded), 1 (not enabled/loaded in the kernel), 2 (enabled but no policy loaded), 3 (control files unavailable), 4 (insufficient privileges), with version-specific details and option semantics. Check the installed manual for the exact meaning, especially for `--enabled` which tests enablement rather than a full profile inventory. Do not treat every nonzero status as “AppArmor disabled”. Do not run `sudo aa-status` merely because the ordinary-user query is blocked. If a separately authorized administrator has provided a redacted status report, treat it as supplied evidence and identify the source, not your own execution.

Example output (I): a full status report might show 12 profiles loaded, 10 in enforce, 2 in complain. These counts describe the illustrated profile inventory, not the number of protected applications or processes. In this example 10/12 = 83.33% of listed profiles are enforcing, but a single unconfined critical service could still be exposed. A process attribute such as `model-worker (enforce)` may support identification of that subject's profile, if read from the correct process and mechanism. A single `unconfined` result does not prove the whole system lacks AppArmor.

## 5. Comparing SELinux, AppArmor and other protections

| Dimension | SELinux (common type enforcement) | AppArmor (common profile model) |
|---|---|---|
| Subject | Security context/domain | Active profile/label |
| File object identification | Security context/type; policy can also use classes and other attributes | Primarily mediated pathname rules, with additional supported qualifiers |
| Policy focus | Domain–type–class–permission relationships and constraints | Per-application profile rules and execution transitions |
| Configuration awareness | `/etc/selinux/config` on many systems, compiled policy and context mapping | `/etc/apparmor.d/` on many systems, included rules, generated profiles and kernel-loaded representation |
| Typical status inspection | `getenforce`, `sestatus`, `ls -Z` | `aa-status`, applicable process security attributes |
| Non-enforcing observation | Permissive state/domain, typically logs would-be denials | Complain profile, explicit deny exception |
| Operational challenge | Label correctness, domain transitions, policy compatibility | Path changes, profile attachment, rule scope, policy compatibility |

Neither framework is universally stronger, easier or more secure. Evaluate the distribution's supported default, policy maturity for the workloads, administrator expertise, actual coverage, testing capability and upgrade practices. Fedora/RHEL-family deployments commonly use SELinux; Ubuntu commonly uses AppArmor; Debian and other distributions depend on release, installation and configuration. An image may differ from its distribution default. The host kernel, boot choices, securityfs and tool permissions determine what is observable. Do not infer one mechanism's absence solely from the other's presence.

### 5.1 Layered security for a service

```text
Authorized client → application authentication/authorization
                    ↓
             dedicated service identity / DAC + ACL
                    ↓
           SELinux or AppArmor confinement (if active)
                    ↓
           namespace and capability restrictions
                    ↓
           resource controls, storage and encryption
```

This is a defense-in-depth map, not syscall order. File modes govern ordinary access; MAC restricts mediated operations; encryption helps against certain offline threats; secret delivery reduces leakage; cgroups limit resource use; namespaces isolate views; seccomp restricts allowed syscalls. A service may have a correct encryption setup and still be authorized to read decrypted data. A cgroup memory limit does not prevent reading an authorized credential. A service manager can impose additional restrictions such as filesystem sandboxing. Diagnose the actual boundary rather than treating one setting as the universal security mechanism.

## 6. Guided practical — bounded read-only observations

### 6.1 Admission and inventory

Class R: read-only, authorized normal user, no broad log or process collection. Class F: new private fixture only. No V/H administrative operations are required. Use an admitted disposable guest for live framework checks. A container or WSL environment may supply only partial evidence; use the portable exercise if not admitted for framework observation. Confirm the lab root is Linux-native and not a host share. No GPU, internet, paid cloud or package installation needed. Keep all fixtures below 16 KiB, with a handful of short commands. Stop on unexpected privilege requests, uncertainty about target or missing prerequisites.

In a dedicated normal-user guest shell, check these commands one at a time. Do not assume they all exist. Do not export actual user IDs or host details in a report.

```bash
id -u
uname -r
command -v getenforce
command -v sestatus
command -v aa-status
```

Record command availability independently; an absent command commonly gives nonzero status. Check a known `/sys/kernel/security/lsm` file if it exists and is readable. This kernel-provided list can report active LSM names when securityfs is accessible. Do not mount it if absent, and do not read arbitrary securityfs nodes.

```bash
if test -r /sys/kernel/security/lsm; then
    head -c 512 -- /sys/kernel/security/lsm
    rc=$?
    printf '\nread status=%s\n' "$rc"
else
    printf 'LSM list unavailable in this environment\n'
fi
```

A list may include mechanisms unrelated to SELinux/AppArmor. Output length is bounded and a truncated list is incomplete. A missing list could reflect a container view, kernel configuration, mount or permission issue. Do not translate that absence into a global disabled state. If either framework is expected and a suitable utility is available, run the single relevant status check in Sections 3.6 or 4.4. Record status separately. Do not combine or infer unrelated host observations. Compare one accessible file or process label with the reported mode, while remembering the labels and mode answer different questions.

### 6.2 Observation record and interpretation

| Question | Evidence to collect | What it cannot prove |
|---|---|---|
| Is the command installed? | `command -v` and status | Kernel enabled state |
| Is the LSM list visible? | Bounded read or explicit unavailable message | Complete host list if namespace restricted |
| Is a mode reported? | Relevant framework status query and status code | Individual subject confinement |
| What is the selected fixture/subject context? | `ls -Z`, `id -Z` or authorized process attribute as appropriate | Authorization for arbitrary operations |
| Does a specific access work? | Functional operation under actual authorized service identity | Correctness of all policy rules |

Use the observation procedure for an authorized dedicated test service only if it already exists from an earlier lab; do not start a real service, alter its policy or create a denial by weakening permissions. If it does not exist, skip service-specific inspection, use the paper exercise below and mark live service confinement P.

## 7. Guided practical — simulated access-decision matrix and normal file modes

### 7.1 Purpose, safety and setup

This exercise is independent of whether SELinux/AppArmor is available. It demonstrates ordinary DAC on a tiny owned fixture, plus an executable **logical model** of two effective gates. It is not an SELinux policy engine, an AppArmor parser, a test of MAC enforcement, or a complete authorization evaluator. Do not infer actual MAC policy from the output.

Open a dedicated non-root Bash shell. Confirm `id -u` is not 0 and the physical home is the approved Linux-native location. Use no real model files or credentials. If any command fails unexpectedly, stop; do not retry with elevated privileges. The setup uses `mktemp` so it will not overwrite an existing lab. Use the same shell for the steps.

```bash
test "$(id -u)" -ne 0 || exit 1
cd -- "$HOME" || exit 1
pwd -P
# Confirm approved Linux-native home; stop if it is a host share.
umask 077
LAB=$(mktemp -d -- "$HOME/mac-awareness.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'synthetic model\n' > sample.txt || exit 1
chmod 600 -- sample.txt || exit 1
stat -c '%a %F' -- sample.txt
```

Expected fixture is an owned regular file of mode 600, 16 bytes including the newline, within an owned private directory. `stat` reports metadata, not complete effective permissions. Check actual read and write as the normal owner. The following step changes only that fixture, temporarily reducing its owner permissions to read-only; it restores mode after the test. Do not run the negative test as root or with DAC override capabilities. If the write succeeds unexpectedly, stop, restore the known fixture mode and record discrepancy rather than attempting MAC changes.

```bash
cat -- sample.txt || exit 1
chmod 400 -- sample.txt || exit 1
if (printf 'unexpected write\n' >> sample.txt); then
    printf 'Unexpected write success; stop and investigate\n' >&2
    chmod 600 -- sample.txt
    exit 1
else
    printf 'Write refused in the read-only fixture test\n'
fi
chmod 600 -- sample.txt || exit 1
printf 'synthetic model\n' | cmp -s - sample.txt || exit 1
stat -c '%a %F' -- sample.txt
```

The intended negative test is an ordinary access failure for an unprivileged owner. The result alone does not prove which gate was responsible; the controlled mode change and same-identity comparison support a DAC explanation, assuming no other changed conditions. Compare the file bytes after restoration, and verify the mode separately. A `cmp` status of zero indicates equal bytes; nonzero requires investigation (GNU cmp distinguishes difference and trouble). No actual MAC restriction was introduced.

### 7.2 Write and inspect the decision model

The script accepts exactly two arguments, each `allow`, `deny` or `unknown`. These arguments are **effective gate outcomes**, not raw policy rule matches. Return status 0 for both gates pass, 1 for known denial, 2 for unresolved outcome, 64 for invalid input or root refusal. These statuses belong to this teaching script only. The script performs no filesystem access on the requested resources, does not invoke a command based on user input, and never changes policy. It uses only a small fixed set of branches. Save the script exactly as shown inside the private lab, after confirming that `decision.sh` does not exist. Invoke Bash explicitly rather than making the file executable.

```bash
cat > decision.sh <<'SCRIPT'
#!/bin/bash
# Teaching model only, not an access-control engine.
if (( EUID == 0 )); then
    printf 'Refuse root execution\n' >&2
    exit 64
fi
if (( $# != 2 )); then
    printf 'Usage: bash decision.sh allow|deny|unknown allow|deny|unknown\n' >&2
    exit 64
fi
for gate in "$@"; do
    case "$gate" in
        allow|deny|unknown) ;;
        *) printf 'Invalid gate value\n' >&2; exit 64 ;;
    esac
done
if [[ $1 == deny || $2 == deny ]]; then
    printf 'DENIED_BY_MODEL\n'
    exit 1
fi
if [[ $1 == allow && $2 == allow ]]; then
    printf 'BOTH_GATES_PASS\n'
    exit 0
fi
printf 'UNRESOLVED\n'
exit 2
SCRIPT
chmod 600 -- decision.sh || exit 1
bash -n decision.sh || exit 1
```

The `case` validates enumerated values without shell evaluation. The `deny` branch executes first because a known denial is decisive even with the other gate unknown. A both-allow result is deliberately called `BOTH_GATES_PASS`, not `ACCESS_GRANTED`: it leaves open all other checks. The unknown branch avoids inventing authorization evidence. The root guard does not make a script a security boundary; it is a teaching safety check. No `set -e` assumption is made: run negative cases with an explicit conditional or capture status immediately, in a shell where expected nonzero statuses do not prematurely end your exercise.

### 7.3 Predict and execute

Before running, fill a prediction table for all nine combinations. The following guided cases demonstrate the central roadmap examples, including missing evidence. Compare each observed message and exit status with the expected table.

```bash
for dac in allow deny unknown; do
    for mac in allow deny unknown; do
        if result=$(bash decision.sh "$dac" "$mac"); then
            rc=0
        else
            rc=$?
        fi
        printf '%s %s -> %s (status=%s)\n' "$dac" "$mac" "$result" "$rc"
    done
done
```

Expected output (I):

| DAC | MAC | Expected message | Status |
|---|---|---|---:|
| allow | allow | BOTH_GATES_PASS | 0 |
| allow | deny | DENIED_BY_MODEL | 1 |
| allow | unknown | UNRESOLVED | 2 |
| deny | allow | DENIED_BY_MODEL | 1 |
| deny | deny | DENIED_BY_MODEL | 1 |
| deny | unknown | DENIED_BY_MODEL | 1 |
| unknown | allow | UNRESOLVED | 2 |
| unknown | deny | DENIED_BY_MODEL | 1 |
| unknown | unknown | UNRESOLVED | 2 |

Five known-denial combinations, one both-allow combination and three unresolved combinations make nine in total. The table is an independent oracle when derived directly from the two-gate rule before running the script. Compare both status and message, not one alone. A logic error may print a plausible message yet return the wrong status. This test is not a benchmark or distribution of actual security events.

```bash
if bash decision.sh allow typo; then rc=0; else rc=$?; fi
printf 'invalid value status=%s (expected 64)\n' "$rc"
if bash decision.sh allow; then rc=0; else rc=$?; fi
printf 'missing value status=%s (expected 64)\n' "$rc"
if bash decision.sh allow allow extra; then rc=0; else rc=$?; fi
printf 'extra value status=%s (expected 64)\n' "$rc"
bash decision.sh allow allow
printf 'retry status=%s (expected 0)\n' "$?"
```

The negative cases verify invalid input is refused rather than treated as permission. Retry demonstrates that failure does not change state. Do not run a root shell to test the root guard; review it statically or use instructor-supplied evidence. Do not use real file paths as arguments. To adapt the model for a permissive example, reason on paper about effective decisions first. Example: a SELinux would-be denial in permissive mode can become a pass at the SELinux gate, but a DAC denial remains a denial. AppArmor complain with explicit deny is different. Never implement a model that automatically treats every logged violation as an enforced denial or every complain decision as an allow.

### 7.4 Cleanup and recovery

Save only redacted prediction, message/status comparisons, fixture verification and environment notes. Inspect the exact lab path, owner and contents; confirm it is the fresh directory and contains only `sample.txt` and `decision.sh`. If unexpected items or links exist, stop and do not delete. The following cleanup removes only the two owned fixture files after manual verification, then attempts an empty-directory removal. If a command fails, stop rather than using recursive deletion.

```bash
test -n "${LAB:-}" || exit 1
test "$(pwd -P)" = "$LAB" || exit 1
ls -la -- .
# Continue only if the two expected owned regular files are present.
test -f sample.txt && test ! -L sample.txt || exit 1
test -f decision.sh && test ! -L decision.sh || exit 1
rm -- sample.txt decision.sh || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
test ! -e "$LAB" || exit 1
printf 'Fixture cleanup verified\n'
```

This is a known fresh workspace, not a hostile directory isolation mechanism. Do not run the exercise concurrently with untrusted processes that can modify the directory. If you interrupted the mode experiment, restore the fixture's `0600` mode only after verifying its identity or discard the disposable guest. No host backup or policy rollback is needed because no policy change occurred. If a real administrative change is later authorized in a separate lesson, prepare an independent backup, policy/configuration baseline, rollback and recovery access before changing anything.

## 8. Troubleshooting principles and safe escalation

### 8.1 Distinguish the symptom from the cause

The message `Permission denied` is a symptom. A service can fail for many reasons, including directory search permissions, ACL masks, an incorrect identity, a read-only mount, a service sandbox, a missing file, an incorrect label or a denied profile operation. Some conditions yield different error codes; applications sometimes translate them into a generic message. A failed application is not proof of a MAC denial. Conversely, a correctly set mode does not exclude MAC.

Use a hypothesis-led sequence, not a series of privilege changes:

1. Establish the legitimate operation and expected service identity; ensure the request is authorized.
2. Record the failure time, operation, resource and narrow error evidence. Do not capture payloads or full logs containing tokens.
3. Check whether the target is actually present in the process's view, and whether mount or service restrictions affect it. Check DAC/ACL evidence for the precise subject and path.
4. Determine which security mechanisms are reported active, if observable. Identify the actual subject context/profile and the specific object's relevant label/path.
5. Correlate any already authorized, scoped audit evidence. SELinux AVC records may identify a subject context, target context, class and permission; AppArmor records may identify a profile, operation, path and requested/denied permissions. Full field interpretation and commands are assigned to File 49.
6. Decide whether the denial is expected protection, a deployment inconsistency or an unknown problem. Preserve the policy and escalate to the owner with a proposed test and impact analysis. Do not assume every denial should be allowed.

A healthy service should both perform permitted operations and reject inappropriate operations. If an administrator later authorizes a fix, verify positive and negative cases under the real intended identity. Do not infer health from `systemctl status` or policy syntax validity alone. Never retry as root to prove application functionality.

### 8.2 Simulated case A — same permissions, different labels

A hypothetical model worker has DAC read access to two files with mode `0640`, same owner/group, no ACL and traversable directories. The first is labeled `model_data_t`; the second, copied from a staging workflow, is labeled `staging_data_t`. A supplied policy summary says the worker domain may read the first type but not the second; other applicable gates are assumed to allow. The first read succeeds and the second fails under the stated enforced policy.

Reasoning: the filename and mode do not explain the difference. The type and applicable subject domain/permission relation account for the modeled difference. Before requesting a corrective action, verify whether the staging artifact should actually be available to the service. The expected data label might be appropriate if the deployment procedure misplaced a trusted artifact, or the restriction might be correct if the staging data is not approved. Record that hypothesis, verify through authorized evidence and hand off to the policy owner. Do not relabel anything in this exercise.

### 8.3 Simulated case B — profile path change

A hypothetical AppArmor-confined worker can read `/srv/demo/models/model.bin`. A deployment places its replacement at `/srv/demo/releases/v2/model.bin`. DAC allows both, but the supplied enforcing profile summary allows only the first path. The second operation is denied in the paper model. A different actual policy may contain glob rules, aliases, mount-related behavior or execution transitions; do not conclude from names alone.

An approved deployment can use an existing supported artifact location or require a reviewed narrow policy change; the appropriate choice depends on the service design and security requirements. Preserve the distinction between an application path error and an incorrectly scoped profile. The test plan should include a read of the approved artifact and rejection of a synthetic prohibited path in an isolated environment, under the real intended identity, without testing bypasses. Never use a universal allow rule, unload a profile or switch to complain to obtain a passing test.

### 8.4 Simulated case C — complain and missing evidence

A support ticket reports “AppArmor is installed, so the process must be protected.” The status utility returns a nonzero code and the control filesystem is unavailable in the container. A supplied profile screenshot is from the image build, not from the running process. No authorized host evidence is available.

The supported conclusion is limited: a utility is installed; runtime state and actual process confinement are not established. Ask the authorized platform owner for a scoped runtime report. Separately, if a verified profile is in complain mode, distinguish missing-rule diagnostics from explicit deny rules. Do not promise the operation is allowed, because DAC, explicit denies, other LSMs or unrelated checks may prohibit it. Treat missing audit records as incomplete evidence rather than successful protection or absence of denial.

### 8.5 Common mistakes and corrective reasoning

| Mistake | Correct reasoning |
|---|---|
| `chmod 777` for a service error | May weaken ordinary access and leave MAC unchanged; verify exact denial and required access instead |
| “Root can access everything” | Capabilities and root affect DAC; MAC and other checks can still restrict privileged subjects |
| “SELinux enforcing means every process is confined” | Check actual domain and policy; targeted policy and domain-level exceptions matter |
| “Complain means every action succeeds” | Explicit deny rules and other gates may still block |
| “The profile file is present, so it is active” | Check enabled mechanism, loaded policy, attachment and mode separately |
| “No audit log means no denial” | Logging can be suppressed or inaccessible; verify operation and evidence scope |
| “Labels are the same thing as file paths” | Actual contexts, default context mappings and pathname matching are distinct |
| “AppArmor and SELinux replace Unix permissions” | Multiple independent restrictions apply; a policy allow is not a DAC bypass |
| “Container root is host root” | Identity and visibility may be namespaced; effective confinement depends on host/runtime policy |
| “Encryption protects all files from a live service” | An unlocked mapping supplies usable bytes to authorized processes; MAC and secret controls address different threats |

## 9. Compatibility, trade-offs and change-control awareness

### 9.1 Environment compatibility

| Environment | What can be learned | Stop condition / limitation |
|---|---|---|
| Authorized Fedora/RHEL-family guest | SELinux modes, selected process/file labels and policy status when present | No policy or label modification; verify exact distribution policy |
| Authorized Ubuntu guest | AppArmor status, profile modes and current process attribute when present | Do not request elevation merely to finish exercise; no profile changes |
| Debian or other guest | Inventory actual kernel mechanisms and installed tools | Do not assume a universal default or path |
| Native Linux primary system | Paper exercise and new private fixture under normal identity | Do not inspect unrelated services, broad audit records or change policy |
| Container | Portable fixture and limited observation only if authorized | Host securityfs, process labels or policy may be hidden or virtualized; no privileged container or host mounts |
| WSL | Portable logic and Linux-home fixture if appropriate | Kernel, distribution and integration support differ; Windows-mounted files have different semantics; not proof of full Linux MAC enforcement |
| No suitable environment | Draw mechanisms and evaluate all nine simulated cases manually | Live inspection and practical fixture evidence remain pending |

A status command may require a separate package even when the kernel supports the mechanism. Package names vary; use approved distribution documentation and package-management policy if later provisioning a guest is necessary. Do not download a profile from a forum or an AI-generated snippet and install it. Check current local manual and policy ABI; not every profile feature is supported by every kernel/parser combination. This awareness lesson does not require installing software.

### 9.2 Engineering trade-offs

**Security and blast radius:** narrowly scoped permissions can reduce the set of resources reachable after a process compromise. They cannot repair vulnerable code, eliminate all side channels, or protect data the process legitimately needs to use. Separate service identities, credentials and purpose-specific data paths complement MAC.

**Reliability and maintainability:** a missing rule or deployment label can prevent legitimate operations after an update. Policy and application release lifecycles should be coordinated, with representative positive and negative tests. Overly broad policy can appear reliable because almost everything works while reducing protection. Overly narrow or stale policy can cause outages. Correctness means meeting the intended contract, not maximizing or minimizing rule count indiscriminately.

**Portability:** an application that runs with SELinux policy on one platform may require a different AppArmor profile on another. Preserve the intent of permitted operations and verify the destination policy. Do not translate label rules into path rules mechanically. Filesystem label support, mount handling, path naming, generated policies and kernel capabilities can affect deployment.

**Performance and resource cost:** security hooks, policy evaluation, caching and audit activity can contribute overhead. The magnitude depends on workload, filesystem, policy, hardware, cache behavior and log configuration. Do not claim one framework is universally faster or prescribe disabling either for speed. Later performance engineering should compare like-for-like workloads and include security and reliability requirements. No benchmarking or load generation is required here.

### 9.3 Administrative configuration and rollback awareness (paper only)

Configuration sources and active runtime state are distinct. On SELinux systems a configured mode in a distribution-specific configuration file may differ from the currently reported mode; policy stores, context mappings and compiled policies have their own lifecycle. On AppArmor systems a profile source file, its includes, parser/compiler result, loaded policy and attached process are different artifacts. The full policy grammar, loading, label changes and remediation are deliberately deferred.

If a later approved change is proposed, write a plan before touching a system: exact workload and owner; affected operations and subjects; current mode, policy revision and observed label/profile; justification and minimal change; matching kernel/policy/tool versions; recoverable copy of configuration and relevant metadata; independent backup and console/recovery access when needed; approved test environment; expected allowed/denied operations; rollback trigger and verified post-rollback state. Do not equate reversing one setting with undoing all operational consequences. If the proposed fix disables enforcement or broadens access without a justified requirement, stop and escalate. The plan is not authorization to execute it.

## 10. Real-world engineering applications

| Discipline | Application of this lesson | Evidence of a good result |
|---|---|---|
| Software and backend engineering | Restrict a worker's file access to approved input/output locations; treat unexpected permission errors as layered failures | Real service identity performs required operations; prohibited operations remain prohibited |
| Data engineering | Protect ingestion and transformation workers from unrelated datasets; account for labels during artifact movement | Approved data access and metadata checks survive deployment and restore |
| DevOps/SRE/platform engineering | Include effective confinement and policy compatibility in release checks | Versioned authorized policy baseline, scope-limited incident evidence, positive/negative tests |
| ML and MLOps | Restrict training/inference service access to model artifacts and necessary scratch data | Serving reads intended model, does not read unrelated credentials, writes only approved output |
| AI infrastructure | Combine workload identity, namespace isolation, resource control and applicable MAC | Each boundary independently verified; no privileged bypass used to make a job run |
| Generative and agentic AI | Restrict tools/processes to necessary local resources, separate model instructions from OS authorization | Untrusted model output cannot itself grant additional kernel permissions; tool sandbox tests cover denied operations |
| Cloud and solution architecture | Define the required confinement contract for the supported OS/runtime and shared-responsibility boundaries | Document owner, policy coverage, environment differences, failure handling and residual risk |

An example for engineering judgment: an inference service needs a read-only model artifact, write access to a bounded scratch directory and a credential delivered by an approved mechanism. A design that grants its account access to the whole host, then relies only on encryption, does not address live process misuse. A better high-level design separates service identities, narrows DAC and MAC, supplies only necessary credentials, constrains resource consumption, and records evidence. Exact cloud, container and policy implementation belongs to later stages; do not build a production sandbox for this introductory lesson.

## 11. Independent exercises — attempt before reviewing with a mentor

The following exercises are intentionally unsolved. Use the earlier guided examples only as learning references, not as evidence of independent completion. For each response include the assumptions, evidence needed and what remains unknown. No live policy changes are permitted.

### Beginner

1. Define subject, object, operation, policy and enforcement using a model-artifact read example.
2. Explain the difference between authentication and authorization in a service account scenario.
3. Decode mode `0750` for a directory and explain what it says about search permission, under ordinary DAC assumptions.
4. Predict whether a group member who is not the owner may write a mode `0640` regular file with no ACL or override capability; explain what information is needed for a MAC decision.
5. Draw a kernel-level diagram separating DAC, LSM policy and the return of an error to user space. Mark the diagram as logical, not exact call order.
6. Explain why the existence of an `aa-status` executable is insufficient to prove confinement.

### Intermediate

7. Decode the fictional SELinux context `system_u:system_r:reader_t:s0:c3,c7` and identify which component normally represents the domain.
8. Compare a file's actual SELinux context with a configured expected context. Explain why copying and moving cannot be assumed to have identical label effects.
9. Interpret a fictional `getenforce` result of `Enforcing` for an unexamined service. List three further pieces of evidence needed before claiming it is confined.
10. Explain how AppArmor complain mode with an explicit deny differs from a missing-rule event in complain mode. Include the effect of DAC.
11. Without the script, construct all nine outcomes of the two-gate model. Compare with an independent execution only after predicting the results. Investigate differences rather than changing the model to match unexplained output.
12. An observed `ls -Z` prints `?` on a synthetic file. State what is known and unknown, and propose the next safe observation without installing a package or changing policy.

### Advanced within awareness scope

13. A hypothetical service reads a model successfully in the previous release but fails after an artifact move. Design a scoped evidence checklist for both SELinux and AppArmor environments. Do not supply policy mutation commands.
14. A service account has a named ACL entry `rw-` and a mask of `r--`; its MAC policy allows writes. Calculate the effective ACL entry and reason about the requested write under the stated assumptions.
15. A policy report lists 18 loaded profiles, 12 enforcing and 6 complain. Calculate the enforcing fraction and explain why it is not a workload security coverage metric.
16. Design a positive and negative access-test plan for an approved inference service and a synthetic credential stand-in. Specify identity, expected result, evidence, environment and stopping rule.
17. Write an escalation note for a container whose AppArmor utility is installed but whose control files cannot be read. Separate host policy uncertainty from observed command status and service failure.
18. Create a paper change-control plan for an authorized policy correction after a dataset relocation. Include backup, rollback, security invariants, post-change functional tests and conditions for no-go. Explain why disabling policy is not an acceptable default solution.

## 12. Practical evidence and mastery verification

### 12.1 Evidence record

Create a private record with the following fields; redact actual identities, labels, paths and service names before sharing. Do not collect a full policy dump, system audit log, environment variables, command-line secrets or unrelated process inventory.

| Evidence item | What to record |
|---|---|
| Environment | Distribution/release, kernel, shell and relevant utility versions, guest/container/native classification; no private host identifiers |
| Admission | Normal user, authorized target, no host share, available tools, safety class |
| Prediction | Expected mode/label/profile interpretation or decision outcome; assumptions |
| Actual observation | Bounded output, immediate status, evidence class and scope |
| Independent verification | Comparison with another authorized interface or independently derived truth table/byte comparison |
| Negative test | Expected refusal, actual status and preserved state |
| Discrepancy | Expected versus actual result; hypotheses, unresolved limitations and escalation |
| Cleanup | Exact fixture removed, restored mode before cleanup, no policy mutation |
| Decision | Demonstrated, incomplete, blocked or pending competency; reviewer if applicable |

### 12.2 Proposed lesson-level acceptance gates

These are instructional design criteria, not original curriculum score thresholds. Demonstrate all relevant gates independently before marking the lesson mastered. Reading the file or copying an answer is not sufficient.

| Gate | Acceptance evidence |
|---|---|
| Conceptual | Explain DAC/MAC, LSM purpose, contexts/profiles and modes without confusing them; identify other gates |
| Reasoning | Correct nine-case decision matrix including unknowns and the complain/explicit deny distinction |
| Observational | Use installed, approved tools to identify reported runtime state and one selected context/profile where available; record why an unavailable interface is not evidence of absence |
| Practical | Execute non-root fixture and model checks; verify intended refusal, preserved bytes, mode restoration, statuses and cleanup |
| Security | No unauthorized access, privilege escalation, disabled control, real credential or persistent policy modification |
| Engineering judgment | Provide a specific hypothesis-led diagnosis/escalation plan with positive and negative tests and no broad bypass |

If an authorized guest cannot provide live SELinux or AppArmor observations, complete the supplied paper cases but mark those observation competencies pending. The simulated model does not satisfy actual MAC enforcement or service-confinement verification. This file does not require changing policy or intentionally inducing a real MAC denial. Revisit the indicated prerequisite when an explanation is weak, repeat an independent variation, then reassess. Record learner evidence separately from authoring tests. Preserve stage-level mastery and freeze requirements.

## 13. Knowledge consolidation and curriculum integration

DAC answers what ordinary credentials and ownership/permission rules allow. MAC adds governed policy restrictions; a subject needs all applicable enforcing gates to permit its operation. SELinux commonly reasons over security contexts, domains, types and object classes. AppArmor primarily reasons over application profiles and mediated paths for file access. Neither mechanism is equivalent to file encryption, UID isolation, cgroups, namespaces or a complete security sandbox. The global mode, loaded policy, actual subject label/profile, requested operation and functional result are distinct evidence layers. Unknown observations must remain unknown. Do not disable security to eliminate an error.

Next, study [SELinux and AppArmor denial diagnosis](49-selinux-and-apparmor-denial-diagnosis.md). It owns detailed audit-field analysis, distinguishing ordinary and MAC denials, narrowly scoped remediation awareness, and verification after an authorized correction. This lesson provides the vocabulary and safety model needed there. The [secure shared data and model workspace](../Projects/01-secure-shared-data-and-model-workspace.md) reuses least-privilege reasoning; the [local service operations project](../Projects/02-local-service-operations-and-log-retention-runbook.md) reuses evidence-based health checks. [Backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) will reinforce data/metadata preservation and recovery. Return to the [module mastery assessment](../mastery-assessment.md) when the remaining lessons and required practical evidence are complete. Do not skip unresolved gates.
