# 04 — Users, Groups, UIDs, GIDs, and `id`, `groups`, `getent`

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Scheduled file:** 06/70 (original lesson number 04)  
**Version:** 1.0 — reviewed candidate; release status in separate review report  
**Safety scope:** R — authorized, bounded identity observation. No account creation, group changes, authentication attempts, privilege escalation, credential-file inspection or system configuration changes.

## 1. Purpose and learning outcomes

Imagine a data scientist can read a dataset from a terminal, but a training service cannot read that same dataset. The path is correct and the data is present. Before changing permissions, you need to know **which identity is actually attempting the operation**. Linux associates processes and filesystem objects with numeric identities, and names are convenient labels resolved by user-space services. This lesson explains that relationship, which is foundational to Linux administration, secure shared workspaces, service deployment and AI infrastructure operations.

By the end, you should independently be able to:

- Distinguish a user account, username, UID, process, PID, group name and GID.
- Explain root, administrative, regular and service-account roles without assuming that names or numeric ranges grant privileges.
- Distinguish an account's configured primary group from a process's real, effective and supplementary group identities.
- Read the seven fields of a synthetic passwd record and four fields of a group record, including empty fields.
- Describe the purpose of `/etc/shadow` without accessing its contents.
- Explain identity lookup through the Name Service Switch (NSS), including local and external identity sources.
- Use `id`, `groups` and keyed `getent` lookups to inspect your own authorized identity safely; interpret failures and compare account information with process credentials.
- Explain why updating group membership does not automatically update an existing process, and distinguish authentication from authorization.
- Recognize numeric ownership mismatches, unresolved names and namespace-dependent identities; propose safe diagnosis rather than weakening protections.

This is an identity-inspection lesson. Account lifecycle changes belong to Lesson 05; permission decisions, ACLs and privilege-management configuration belong to Lessons 06–10. No real credential or confidential account record is required.

## 2. Prerequisites, study progression and safe admission

### 2.1 Reuse upstream knowledge

| Prior material | What to recall for this lesson |
|---|---|
| Stage 0 operating systems and process management | A process is a running program with kernel-managed state. |
| Stage 0 filesystems and security | Files have metadata; identity and permissions are different concepts. |
| Stage 1 overview | Authorized environments, least privilege, evidence and mastery gates. |
| Module 01 command line | Bash quoting, variables, command substitution, exit statuses and help. |
| [Lesson 01](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | `/etc`, `/home`, `/root` and the unified hierarchy. |
| [Lesson 02](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | `/proc` presents kernel information, not ordinary persistent records. |
| [Lesson 03](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Inode metadata, numeric ownership and filesystem identity. |
| [Lesson 11](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Name-based and numeric owner/group filtering. |
| [Lesson 12](../SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | Lookup results may be incomplete or stale; independently verify current state. |

Entry diagnostic: explain how a shell launches a child process; distinguish an inode number from a filename; explain what `"$(command)"` does and how to capture an exit status. If unsure, revisit the relevant prior lesson before practical work.

Suggested progression: mental model → account categories → process credentials → record formats → NSS → command interpretation → guided inspection → independent assessment. Allow approximately 3–4 active hours, adjusted to mastery. This is a proposed study estimate, not a source-defined threshold. No software purchase, cloud VM or additional package installation is necessary on a typical supported GNU/Linux environment.

### 2.2 Environment and evidence rules

Use a non-root Bash shell in an authorized Linux environment. A disposable VM is preferred when experimenting with identities in later lessons; this lesson can use a normal account on an authorized native Linux system, Linux VM, WSL Linux environment or non-root container. Use only your own account and groups associated with it. On centrally managed systems, obtain permission for keyed NSS requests; they may invoke a remote directory or cache. Do not enumerate all users/groups or probe guessed accounts. Do not use `sudo`, `su`, `newgrp`, account-management tools or edit any account database in this lesson. If the shell runs as root, stop and use an already provisioned normal account. Never try to change an account simply because a lookup fails.

Do not read `/etc/shadow`, `/etc/gshadow`, their backups or equivalent protected records. Do not use `getent shadow` or `getent gshadow`. Never enable shell tracing around account lookups. Even `/etc/passwd` and `/etc/group` can contain sensitive metadata or nonstandard password fields; use the redacted exercises below rather than printing complete records. Keep names, IDs, group lists, paths, directory domains and actual provider configuration local. Use a consistent synthetic alias mapping if sharing evidence. Do not export raw records, screenshots, or complete process-status files.

Evidence labels: D = documented behavior; I = illustrative output or calculation; S = synthetic scenario/simulation; E = actual authorized observation with environment and independent checks; P = pending. All named examples and IDs below are synthetic unless explicitly marked as the learner's local observation. A lookup returning status 0 is not proof of a successful login, an access grant, or a healthy identity provider.

## 3. The Linux identity model

### 3.1 What is a user?

A Linux user account represents an identity to which the system can associate configuration and credentials. A human may have one account for everyday work and a distinct administrative authorization path. A program can run under a dedicated account that does not correspond to a human at all. An account can exist without a running process; conversely, a process can have a numeric UID for which the current name service cannot resolve an account record.

A username is a textual label such as `lab_analyst`. A user identifier (UID) is a numeric value used in kernel identity and ownership mechanisms. The two are related by an account database lookup, not by the spelling of the name. A UID is not a PID, inode number, password, or authorization token.

| Term | Meaning | Synthetic example |
|---|---|---|
| Username | Human-readable account label | `lab_analyst` |
| UID | Numeric user identity in the relevant namespace | `2101` |
| Group name | Human-readable group label | `lab_readers` |
| GID | Numeric group identity | `3200` |
| PID | Identifier of a running process in a PID namespace | `8452` |
| Inode number | Object identifier within a filesystem | `72109` |
| Credential | Kernel-associated identity state; in authentication contexts also proof material | Effective UID 2101, group IDs 3100 and 3200 |

The same integer can appear as a UID, GID and PID without implying any relationship. Their meanings come from different identifier domains. Two names resolving to the same UID can refer to the same numeric security identity for ordinary ownership checks. Avoid duplicate UID assignments; likewise, GIDs must be consistently allocated according to the identity system's policy. A display name alone is not a stable security identifier.

### 3.2 Users, processes and files

```text
USER-SPACE IDENTITY RECORD                  KERNEL-MANAGED STATE
lab_analyst -> UID 2101                      Process PID 8452
primary group -> GID 3100                   effective UID 2101
additional group -> GID 3200                filesystem UID 2101
                                            effective GID 3100
         login / service launcher           supplementary GIDs [3200]
                 |                                   |
                 +----------------------------------->| open a file
                                                     v
                                      path traversal and access checks
                                                     |
                                                     v
                                      dataset.csv inode metadata
                                      owner UID 2200; group GID 3200
                                      mode bits; other applicable policy
```

An authorized session launcher obtains account information and initializes credentials under policy. When a process requests access, the kernel evaluates its actual credentials and the object's metadata, together with other applicable access-control rules. File ownership is normally represented numerically; `ls -l` asks user-space name services to display names where available. A name-resolution failure need not mean the inode has no owner. It may only mean the numeric owner has no current name mapping.

A process may fork or execute other programs. Its child generally inherits the parent's identity state; execution can change certain credentials under controlled rules. Merely running another command does not normally refresh supplementary groups from the account database. This is why checking the account definition alone is insufficient when diagnosing a running service.

### 3.3 Authentication versus authorization

Authentication answers **who or what is presenting a valid identity?** Examples include a login password check, SSH public-key authentication, or an enterprise authentication provider. Authorization answers **what may this identified subject do?** Examples include access to a directory or permission to perform a particular administrative action.

| Situation | Authentication | Authorization |
|---|---|---|
| Login succeeds but a dataset cannot be opened | Identity verified for the login | Access may be denied for the file |
| `getent` finds an account | No login was attempted | No resource access was tested |
| A job runs using an approved service identity | Launcher established credentials under policy | Resource operations still face access checks |

Do not confuse identity discovery with authentication. A username in a database does not prove a person is logged in; a valid login does not grant all operations. PAM (Pluggable Authentication Modules) is commonly involved in Linux authentication, account checks and session setup; the exact stack depends on the application and distribution. NSS resolves identity information; it is not itself proof of a successful authentication transaction.

## 4. Account categories and engineering roles

| Category | Purpose | Operational considerations |
|---|---|---|
| Root | UID 0 in the relevant user namespace; traditional superuser identity | Broad privileges in the initial namespace subject to capabilities, policy and environment. Root inside a container is not automatically host root. |
| Administrative user | A normal or dedicated account authorized for particular administrative operations | Its UID may be nonzero. Membership in a group named `sudo` or `wheel` only matters when configured policy grants authority. |
| Regular user | Human-oriented interactive work | Usually restricted to resources permitted by ownership, groups and other policy. |
| Service account | Runs a daemon, worker, batch job or other workload | Prefer a dedicated, limited identity; interactive login may be disabled or restricted. A service account need not have a usable password. |
| System account | Identity allocated for OS components or packaged applications | Distribution allocation policy varies; often overlaps with the service-account category. |

Do not infer that every UID below 1000 is a privileged user or that every UID above 1000 belongs to a person. Allocation ranges are administrative conventions, not the kernel's definition of an administrator. `/etc/login.defs` and account-management defaults influence local allocation on many distributions; external identities and dynamic service identities may use other rules. Inspect release-specific documentation before drawing conclusions about an ID range. Do not change those defaults here.

A non-login shell such as `/usr/sbin/nologin` commonly prevents normal interactive shell login when honored by the login mechanism. It does not by itself prove that a service cannot run under that UID, that all authentication pathways are disabled, or that the account is unprivileged. A configured home directory may be absent or unused. Distinguish the account's intended role from actual execution context.

**Example — model inference host (I):** a dedicated `lab_infer` account reads model weights but cannot administer packages. A data-pipeline account writes an output directory. An operations account may be authorized to maintain a test service. Separate roles reduce the damage from mistakes or compromised workloads. Sharing a single highly privileged identity makes it harder to enforce boundaries or attribute actions.

## 5. Groups and process credentials

### 5.1 Primary and supplementary groups

An account's passwd record provides one configured primary GID. Additional membership can be defined by group records or external identity providers. A process has real and effective GIDs and a supplementary group list. In a typical initial login, the real/effective group IDs equal the configured primary GID and the launcher initializes the supplementary set. These need not stay identical to the account's configured values.

```text
Synthetic account directory
  lab_analyst: UID 2101; primary GID 3100

Synthetic group directory
  lab_analyst   GID 3100   member list empty
  lab_readers   GID 3200   member list lab_analyst,lab_infer
  lab_ops       GID 3300   member list lab_operator

Typical initial analyst process
  UID 2101; effective GID 3100; supplementary GID 3200
```

The primary membership is established by the passwd GID field, so the user need not be listed explicitly in the corresponding group record. The fourth field of `/etc/group` is not a complete list of all primary group members, much less a universal enterprise membership registry. Use account and group lookups together. `id -G` includes the primary group identities of the process as well as supplementary IDs, so do not call its entire output the supplementary-only list. `groups` reports group names, including the primary group normally; it is not just a supplementary-group command.

**Worked set example (I):** primary group 3100, supplementary list [3200, 3300]. The union of relevant IDs for the ordinary session is {3100, 3200, 3300}, a set of three distinct groups. If 3100 also appears in the kernel supplementary list, it does not create a fourth distinct group. If a file belongs to GID 3400, this membership set does not contain 3400. That does not establish denial on its own: owner rights, other permissions, ACLs, capabilities and policy also matter. Group ordering in a displayed list is not a permission priority order.

### 5.2 Real, effective, saved and filesystem IDs

Linux distinguishes multiple identities for a process. The initial mental model uses real and effective IDs; the saved and filesystem IDs explain why the kernel's actual model is more precise.

| Credential | Meaning at this level |
|---|---|
| Real UID (RUID) / real GID (RGID) | The process's real user/group identity, typically established at session launch. It is not immutable history or necessarily the original human operator. |
| Effective UID (EUID) / effective GID (EGID) | Identity used for many access and privilege decisions. May differ from real IDs in authorized execution contexts. |
| Saved set-user/group IDs | Saved identity values supporting controlled transitions in appropriate programs. Not authentication secrets. |
| Filesystem UID/GID (FSUID/FSGID) | Linux-specific identity fields used for filesystem permission checks; normally equal effective IDs. |
| Supplementary GIDs | Additional group identities used in access checks. |

For ordinary non-privileged commands, the four UID columns typically match; so do the four GID columns. Linux file access checks use the filesystem IDs and supplementary group list, not an environment variable containing a username. Capabilities and mandatory policy can alter or further constrain the result. Real/effective IDs are not the entire security context. The special permission-bit and least-privilege lessons explain controlled identity transitions later. Do not try to demonstrate identity changes by building privileged executables or invoking administrative shells.

Illustrative ordinary shell (I):

```text
Uid:    2101  2101  2101  2101
Gid:    3100  3100  3100  3100
Groups: 3200  3300
        real  effective saved filesystem   (for Uid and Gid rows only)
```

The `Groups` row contains supplementary GIDs; unlike the four-column rows, its length varies. A process group ID (PGID), used for job control, is not an account GID. Thread credentials in Linux have kernel-level details; for this foundational lesson, inspect your own simple shell and its ordinary children rather than generalizing to arbitrary multi-threaded applications.

### 5.3 Why membership changes may not affect existing sessions

```text
Time T0: account database = primary 3100 + additional 3200
         session A starts -> credentials {3100, 3200}

Time T1: authorized administrator grants additional group 3300
         account database = primary 3100 + additional 3200, 3300
         session A remains {3100, 3200} under normal inheritance

Time T2: new authorized session B initializes current membership
         session B may have {3100, 3200, 3300}
         session A still has its previous credentials
```

No real account change is required to study this scenario (S). A named query can show the new membership while an existing shell's query still shows the old set. The opposite issue matters too: removed membership may remain in already-running processes. A fresh login or approved service restart may be necessary, and cached directory information may delay the result. Opening a new terminal tab from the same existing desktop/session or starting a child Bash process is not guaranteed to initialize new credentials. Restarting the wrong service can disrupt a workload and may still use old configuration. Escalate to the authorized owner, verify the intended session, and recheck actual process state. Do not restart anything for this lesson.

**Worked drift example (I):** process set P = {3100, 3200}; account-reported set A = {3100, 3200, 3300}. A minus P = {3300}; P minus A = empty. The difference is evidence of a membership discrepancy, not proof of the cause. A deliberately restricted service, cached provider, or namespace mapping could also explain the discrepancy. If P includes an ID not in A, an old authorization might remain active; investigate without assuming a safe revocation has occurred.

## 6. Account and group records

### 6.1 `/etc/passwd`: local account information

On conventional Linux systems, `/etc/passwd` stores local account records in a colon-separated format. It is generally readable to allow name resolution, but that does not make its contents appropriate for publication. Some identities are supplied by other sources. The conventional layout is seven fields, including empty fields when applicable.

Synthetic record (I; not a command, not an actual account):

```text
lab_analyst:x:2101:3100:Example Analyst:/home/lab_analyst:/bin/bash
```

| Position | Field | Synthetic value | Meaning |
|---:|---|---|---|
| 1 | Login name | `lab_analyst` | Account lookup label. |
| 2 | Password-related field | `x` | Conventional shadow-password indicator; do not print real values. |
| 3 | UID | `2101` | Numeric user identity. |
| 4 | Primary GID | `3100` | Configured primary group ID. |
| 5 | GECOS/comment | `Example Analyst` | Optional descriptive data; may contain personal information. |
| 6 | Home directory | `/home/lab_analyst` | Configured home path, not proof of existence or ownership. |
| 7 | Login shell | `/bin/bash` | Configured shell; not necessarily current process executable. |

Another synthetic example with an empty comment field: `lab_worker:x:2202:3101::/var/lib/lab_worker:/usr/sbin/nologin`. Count the two consecutive colons after 3101: the fifth field is empty, not missing. An empty or unusual field must not be silently reinterpreted as evidence of a particular security state.

The password-related field may contain a placeholder, a special marker, an empty value or other representation depending on account configuration. A conventional `x` does not say whether the account is unlocked, expired, or able to log in. Never inspect real password fields for this lesson. Do not edit the file directly.

### 6.2 `/etc/group`: local group information

The conventional group record contains four colon-separated fields. Example (I):

```text
lab_readers:x:3200:lab_analyst,lab_infer
lab_analyst:x:3100:
```

| Position | Field | First record's value | Meaning |
|---:|---|---|---|
| 1 | Group name | `lab_readers` | Name used for group lookup. |
| 2 | Password-related field | `x` | Conventional marker; actual interpretation depends on configuration. |
| 3 | GID | `3200` | Numeric group identity. |
| 4 | Member list | `lab_analyst,lab_infer` | Comma-separated explicit members; may be empty. |

The second record's final colon represents an empty explicit member list. The synthetic analyst still has primary GID 3100 through its passwd record. A remote provider may return partial or non-enumerable membership data. Therefore, a group record's member list is not a reliable standalone proof of effective group access.

### 6.3 `/etc/shadow`: purpose only

Linux systems using shadow passwords separate password-related verification and account-aging information from broadly readable account descriptions. `/etc/shadow` is conventionally restricted and can contain password verifier strings, lock markers, last-change and aging/expiration information. A password hash is not plaintext, but it is still sensitive: disclosure can enable offline guessing or reveal account-security configuration. The underlying identity provider may store authentication material elsewhere. Password locking does not necessarily disable every other authentication method or stop existing processes.

Learn the role of this file, not its contents. Do not read it, list its entries, copy it, run an authentication test, or attempt to gain privileges to inspect it. The same restriction applies to `/etc/gshadow` and backups. Account-management operations and safe recovery are taught later in the module under explicit authorization.

## 7. NSS: how Linux resolves identities

### 7.1 From a name to a numeric identifier

A user-space program such as `id`, `ls` or `getent` may call library functions to resolve names and numeric IDs. On GNU/Linux with glibc, the Name Service Switch (NSS) provides configurable lookup sources. `/etc/nsswitch.conf` identifies sources and result-handling rules for databases such as `passwd`, `group` and optionally `initgroups`.

```text
Application (id USER / getent passwd USER / ls)
                    |
                    v
             C library lookup
      getpwnam / getpwuid / getgrgid ...
                    |
                    v
           Name Service Switch (NSS)
       configured database + source order
            /          |           \
           v           v            v
      local files   identity      other configured
      /etc/passwd   provider      NSS modules
      /etc/group    or cache      (e.g. systemd)
            \          |           /
                    v
       record, lookup failure, or unavailable result
```

This is a conceptual flow, not a guarantee of a particular runtime call sequence. The kernel's filesystem ownership checks use numeric identities; a name lookup can help a launcher establish credentials or help tools display them, but it is not performed for every filesystem permission check. Local files are one source, not always the entire effective account database.

### 7.2 Read a representative configuration without changing it

Illustrative configuration only (I):

```text
passwd: files sss
group:  files sss
```

`passwd` and `group` identify lookup databases; `files` represents conventional local sources, and `sss` can represent an installed and configured SSSD NSS provider. In this simplified order, the local source is consulted first; subsequent lookup behavior depends on source status and NSS action rules. Configuration may include actions such as `[NOTFOUND=return]`, which can stop a lookup before a later source. A system may have different entries or no SSSD at all. Do not copy this example into a real configuration file. Do not install or configure SSSD, LDAP or Active Directory for this foundational lesson.

A configured external identity source may supply a user absent from `/etc/passwd`. Examples include LDAP-backed directories and Active Directory integrations through SSSD. A provider can cache identities, and offline availability, cache expiration, network reachability and domain-specific ID mapping influence lookup results. A successful local record does not prove external connectivity. A failed lookup does not necessarily prove a nonexistent account. Do not flush caches or bypass configured policy to investigate.

NSS resolves identity data; authentication mechanisms such as PAM and Kerberos may participate in the login or service authorization process, depending on configuration. Keep that distinction clear.

### 7.3 Namespace and cross-system numeric identity

The same name can map to different UIDs on different machines, and the same UID can map to different names. On shared POSIX-style storage or restored files, this can lead to unexpected ownership. A container may have a distinct user namespace or an ID-mapped mount. `stat` and `id` report identifiers as represented in the relevant environment; do not equate a container's root UID with unrestricted host control.

Illustrative namespace mapping (I): a single mapping row `0 100000 65536` means that for this example's child-to-parent mapping, child IDs 0 through 65535 correspond to parent IDs 100000 through 165535, inclusive. Child UID 2101 maps to parent UID 102101 (100000 + 2101). Child UID 65536 is outside this row; another mapping could exist, or it could be unmapped. Actual mapping visibility depends on the reader's namespace. No namespace is created or modified in this lesson.

Engineering implication: before transferring a dataset between hosts or presenting a mounted volume to an inference worker, verify identity mappings, expected owner/group values and storage authorization. Do not fix mismatches with indiscriminate permission changes. Deep container isolation and network filesystem policies belong to later lessons.

## 8. Command reference and output interpretation

### 8.1 `id`: process credentials or named-account information

GNU Coreutils syntax: `id [OPTION]... [USER]...`. With no user operand, the tool reports its current process credentials (normally inherited from your shell). With a user operand, the tool queries account/group information; it does not inspect that user's running processes or establish a login session.

| Command (GNU track) | Purpose | Caveat |
|---|---|---|
| `id` | Real user/group IDs, effective IDs when different, group list, names where available | Formatting may vary; may include security context on supported systems. |
| `id -u` | Numeric effective UID | Not PID or necessarily real UID. |
| `id -ur` | Numeric real UID | `-r` modifies selected ID output. |
| `id -un` | Effective username | Name lookup may fail; use numeric identity as baseline. |
| `id -g` / `id -gr` | Effective / real GID | Not necessarily configured primary GID of the account. |
| `id -gn` | Effective group name | Depends on name resolution. |
| `id -G` | Numeric group IDs including primary identities and supplementary memberships | Do not assume display order. |
| `id -Gn` | Names for those group IDs | Unmapped IDs may cause diagnostics/nonzero status. |
| `id -G "$account"` | Account-derived group IDs for an authorized resolved username | Does not inspect a live session. |

For ordinary synthetic session (I): `uid=2101(lab_analyst) gid=3100(lab_analyst) groups=3100(lab_analyst),3200(lab_readers)`. Read the numeric value first, then the label. The output has two group IDs here, not necessarily two supplementary groups. If effective and real IDs differ, inspect the explicit `-u`, `-ur`, `-g`, `-gr` variants rather than guessing from the default format. In GNU implementations, `-n` and `-r` require an appropriate selected output mode; consult local help. GNU `id` and `groups` generally return zero on success and nonzero on failure. Do not parse human-formatted output as a stable data protocol.

### 8.2 `groups`: membership-oriented view

`groups [USERNAME]...` displays group names. With no operand it reports groups associated with the current process; with a username it consults the user/group databases. It includes primary and supplementary membership as relevant, not just the supplementary list. `id -Gn` provides a closely related view for the current process. Differences in formatting, order, missing mappings or concurrent changes may affect string comparison. Prefer sets of numeric IDs when precision matters.

**Illustrative contrast (I):** current session reports `lab_analyst lab_readers`; named-account query reports `lab_analyst : lab_analyst lab_readers lab_ops`. The extra label is a reason to inspect numeric membership and provider/session context, not a reason to invoke administrative commands.

### 8.3 `getent`: lookup configured name-service entries

`getent [OPTION...] DATABASE [KEY...]` invokes the relevant lookup mechanism. For the glibc implementation, `getent passwd` with a numeric key uses a UID lookup and a nonnumeric key uses a username lookup. `getent group` similarly chooses GID or group name. Without a key, these databases can attempt enumeration; **do not run unkeyed lookups in this lesson**. Numeric-looking usernames can be ambiguous; use known numeric UIDs for these exercises and consult provider policy for unusual names.

| Form | Meaning |
|---|---|
| `getent passwd "$uid"` | Resolve one authorized numeric UID to an account record. |
| `getent passwd "$account"` | Resolve one known authorized account name. |
| `getent group "$gid"` | Resolve one authorized numeric group ID to a group record. |
| `getent initgroups "$account"` | Query account group-list information through configured libraries on supporting glibc systems. Not a session update. |
| `getent -s files passwd "$uid"` | glibc-specific source override for a bounded local-files comparison; may miss valid remote identities. |

These are command forms, not instructions to print real records. In the guided exercises, use captured and redacted records only. A lookup by name and by ID can disagree because of aliasing, duplicate mappings, provider behavior or changes; do not select a canonical label solely from one result.

For glibc `getent`, documented exit statuses are 0 (successful), 1 (missing arguments or unknown database), 2 (one or more supplied keys not found), and 3 (enumeration unsupported for that database). An exit status 2 means the requested lookup returned no entry, not proof the identity is globally absent. Multiple keys can produce partial output and failure. Prefer one key per exercise and inspect the exit status immediately. Other implementations can differ. Use local `getent --help` or manual where supported.

### 8.4 Compare the commands by question

| Question | First observation |
|---|---|
| What effective UID is running this command? | `id -u` |
| What groups are present now? | `id -G`, then `groups` for labels |
| What does the account database report? | Keyed `getent` and `id -G "$account"` |
| What does the kernel report for my shell? | Selected `Uid`, `Gid`, `Groups` fields from `/proc/$$/status` |
| Who owns an authorized file numerically? | `stat` numeric owner/group fields from Lesson 03 |
| Can this service read a file? | Separate actual authorized access test under the intended service identity in a later lesson; no inference from `id` alone. |

## 9. Guided practical investigation — observation only

These seven Bash groups are designed for GNU Coreutils and glibc `getent`. Run in sequence in a fresh, non-root, authorized Bash lab shell. Each block uses a subshell to avoid leaving variables and settings behind. If any prerequisite or assertion fails, stop the affected exercise; do not escalate privileges. A failed assertion is evidence to investigate, not a reason to modify your environment. No files are created or removed. Avoid recording terminal output containing real identities. Verify local tool availability and local manual versions first; do not install missing tools here. If a central NSS query is not authorized, use the synthetic groups only and mark live account lookups pending.

### Group 1 — admission and tool inventory (R)

```bash
(
  set +x
  test "$(id -u)" -ne 0 || { printf '%s\n' 'STOP: use an authorized non-root lab shell.'; exit 1; }
  for tool in id groups getent grep head; do
    command -v "$tool" >/dev/null || { printf 'Missing tool: %s\n' "$tool"; exit 1; }
  done
  id --version | head -n 1
  getent --version | head -n 1
  printf '%s\n' 'Admission: non-root; required commands available.'
)
```

The first assertion requires nonzero effective UID, which is necessary but not sufficient for a safe environment. Check authorization, filesystem boundaries, and whether NSS calls are allowed. Version flags apply to the selected GNU/glibc track. A missing command blocks only the related activity; use documentation and synthetic records as alternatives. The version pipelines are for local display, not pass/fail evidence for utility functionality; later tests exercise the actual commands.

### Group 2 — real/effective identity and group set (R)

```bash
(
  set +x
  test "$(id -u)" -ne 0 || exit 1
  eu=$(id -u) && ru=$(id -ur) && eg=$(id -g) && rg=$(id -gr) || exit 1
  test "$eu" = "$EUID" && test "$ru" = "$UID" || exit 1
  gids=$(id -G) || exit 1
  read -r -a ids <<< "$gids"
  found=0
  for g in "${ids[@]}"; do
    [[ $g =~ ^[0-9]+$ ]] || exit 1
    if [[ $g = "$eg" ]]; then found=1; fi
  done
  test "$found" -eq 1 || exit 1
  printf 'Effective group included: yes; group entries: %s\n' "${#ids[@]}"
  if [[ $eu = "$ru" && $eg = "$rg" ]]; then
    printf '%s\n' 'Real/effective IDs match in this observation.'
  else
    printf '%s\n' 'Real/effective IDs differ; stop and investigate context.'
    exit 1
  fi
)
```

`$UID` and `$EUID` are Bash-maintained real and effective UID variables; they are not the same as the environment variable `$USER`. The command checks the numeric group list without printing it. `read -a` creates a Bash array; `${#ids[@]}` counts entries, not necessarily distinct groups or supplementary groups. Expected for a typical lab shell: agreement between Bash and `id`, effective GID present, real/effective identities equal. A difference may be legitimate in another environment but this ordinary-session lab intentionally stops. For local-only inspection, `id` and `groups` may be run in the approved private terminal; do not export their output.

### Group 3 — compare with kernel credentials (R)

```bash
(
  set +x
  test "$(id -u)" -ne 0 || exit 1
  test -r "/proc/$$/status" || { printf '%s\n' 'Procfs status unavailable.'; exit 1; }
  uline=$(grep '^Uid:' "/proc/$$/status") || exit 1
  gline=$(grep '^Gid:' "/proc/$$/status") || exit 1
  sline=$(grep '^Groups:' "/proc/$$/status") || exit 1
  read -r label ru eu su fu <<< "$uline"
  test "$label" = Uid: && test "$ru" = "$(id -ur)" && test "$eu" = "$(id -u)" || exit 1
  read -r label rg eg sg fg <<< "$gline"
  test "$label" = Gid: && test "$rg" = "$(id -gr)" && test "$eg" = "$(id -g)" || exit 1
  read -r -a supplements <<< "$sline"
  [[ ${supplements[0]} = Groups: ]] || exit 1
  actual=$(id -G) || exit 1
  # Every supplementary ID should occur in id's combined group list.
  for g in "${supplements[@]:1}"; do
    [[ $g =~ ^[0-9]+$ && " $actual " == *" $g "* ]] || exit 1
  done
  printf '%s\n' 'Kernel real/effective IDs and supplementary-group subset agree.'
  if [[ $fu = "$eu" && $fg = "$eg" ]]; then
    printf '%s\n' 'Filesystem IDs equal effective IDs in this observation.'
  else
    printf '%s\n' 'Filesystem IDs differ; investigate authorized context.'
    exit 1
  fi
)
```

`$$` in a Bash subshell normally expands to the original shell PID, not the subshell PID. That is intentional: compare the parent shell's credential fields with ordinary child commands expected to inherit them. The comparison does not assert that `/proc/$$` represents the current child process. If credentials differ, investigate rather than treating an expected relationship as universal. The selected `grep` queries read only three targeted fields and the arrays remain local; no full process-status dump is printed. Do not inspect unrelated PIDs or environments. Filesystem IDs normally match effective IDs, but a difference is technically possible; this lab stops on an unusual context.

### Group 4 — parse synthetic account and group records (S, executable)

```bash
(
  set +x
  user_record='lab_analyst:x:2101:3100:Example Analyst:/home/lab_analyst:/bin/bash'
  group_record='lab_analyst:x:3100:'
  IFS=: read -r name marker uid gid comment home shell <<< "$user_record"
  IFS=: read -r group_name group_marker group_gid member_list <<< "$group_record"
  [[ $name = lab_analyst && $uid = 2101 && $gid = 3100 ]] || exit 1
  [[ $group_gid = "$gid" && -z $member_list ]] || exit 1
  printf 'Synthetic account UID=%s, primary GID=%s; explicit member list empty.\n' "$uid" "$gid"
  printf '%s\n' 'Primary membership comes from the account GID field.'
)
```

This uses synthetic text only. `IFS=:` sets the delimiter for `read`; `-r` prevents backslash interpretation. The empty fourth group field does not remove the primary membership. `read` is used on known conventional synthetic records, not as a hardened parser for arbitrary directory data. No account is created.

### Group 5 — keyed passwd/group lookup with redacted output (R)

Run only after authorizing NSS calls for your own effective account and group. Do not print captured records or enable tracing. Numeric keys avoid guessing account names.

```bash
(
  set +x
  test "$(id -u)" -ne 0 || exit 1
  uid=$(id -u) && gid=$(id -g) || exit 1
  if record=$(getent passwd "$uid"); then
    [[ -n $record && $record != *$'\n'* ]] || exit 1
    separators=${record//[^:]/}
    [[ ${#separators} -eq 6 ]] || exit 1
    IFS=: read -r account ignored uid_field primary_gid ignored_comment ignored_home ignored_shell <<< "$record"
    [[ -n $account && $uid_field = "$uid" && $primary_gid =~ ^[0-9]+$ ]] || exit 1
    unset record ignored ignored_comment ignored_home ignored_shell
    printf '%s\n' 'Keyed account record: numeric UID agrees.'
  else
    rc=$?; printf 'Account lookup unavailable; status=%s\n' "$rc"; exit 1
  fi
  if record=$(getent group "$gid"); then
    [[ -n $record && $record != *$'\n'* ]] || exit 1
    separators=${record//[^:]/}
    [[ ${#separators} -eq 3 ]] || exit 1
    IFS=: read -r group_name ignored gid_field ignored_members <<< "$record"
    [[ -n $group_name && $gid_field = "$gid" ]] || exit 1
    unset record ignored ignored_members
    printf '%s\n' 'Keyed group record: numeric GID agrees.'
  else
    rc=$?; printf 'Group lookup unavailable; status=%s\n' "$rc"; exit 1
  fi
  if [[ $primary_gid = "$gid" ]]; then
    printf '%s\n' 'Configured primary GID equals current effective GID.'
  else
    printf '%s\n' 'Configured primary GID differs from current effective GID; investigate.'
  fi
)
```

The separator-count check rejects nonconforming record shapes instead of silently interpreting extra or missing fields. The account's numeric UID is independently compared with the observed effective UID; the same is done for the group record. The primary GID may differ legitimately from effective GID; report the distinction, not a false failure. The lookup records are captured into local variables and not printed; this reduces accidental disclosure but does not make shell memory a secure secret store. Do not run the live block on an environment known to return actual password verifiers in ordinary account/group lookup records. On such an environment, use only the synthetic examples and request approved redacted identity information. Stop if lookup diagnostics are sensitive. Names and values remain local. Missing records are possible in containers or directory outages; do not try root lookup to solve this.

### Group 6 — process membership versus account membership (R)

```bash
(
  set +x
  test "$(id -u)" -ne 0 || exit 1
  account=$(id -un) || { printf '%s\n' 'Effective username unresolved.'; exit 1; }
  [[ -n $account && $account != -* && ! $account =~ ^[0-9]+$ ]] || exit 1
  uid=$(id -u) || exit 1
  [[ $(id -u -- "$account") = "$uid" ]] || { printf '%s\n' 'Name/UID lookup mismatch.'; exit 1; }
  current=$(id -G) && configured=$(id -G -- "$account") || exit 1
  current_names=$(groups) && account_names=$(groups -- "$account") || exit 1
  read -r -a live <<< "$current"
  read -r -a known <<< "$configured"
  # Compare sets, not ordering or duplicate entries.
  declare -A live_set=() account_set=()
  for g in "${live[@]}"; do
    [[ $g =~ ^[0-9]+$ ]] || exit 1
    live_set[$g]=1
  done
  for g in "${known[@]}"; do
    [[ $g =~ ^[0-9]+$ ]] || exit 1
    account_set[$g]=1
  done
  added=0; absent=0
  for g in "${!account_set[@]}"; do
    if [[ ! -v 'live_set[$g]' ]]; then added=$((added + 1)); fi
  done
  for g in "${!live_set[@]}"; do
    if [[ ! -v 'account_set[$g]' ]]; then absent=$((absent + 1)); fi
  done
  printf 'Account-only group IDs: %s; process-only group IDs: %s\n' "$added" "$absent"
  unset current_names account_names
)
```

This compares two views, not historical changes. Bash associative arrays represent membership sets, so ordering and duplicates do not create false differences. The numeric regex guards the keys. A numeric-looking username is rejected in this specific lab to avoid ambiguous lookup interpretation. `groups` results are captured locally as a tool-availability and name-resolution check, not printed or used as the numeric comparison oracle. A zero/zero result is common but not required. Nonzero differences warrant diagnosis; there is no authorization to modify identities here. If either `groups` query fails because names cannot resolve, preserve only a redacted status and use numeric observations as a separate diagnostic, without marking the entire exercise successful.

Optional conceptual extension: a keyed `getent initgroups` lookup may report the provider-derived group list. It does not change the process's groups. Only use it locally with an explicitly authorized account and supported implementation; no live invocation is required to complete this guided block.

### Group 7 — isolate a local source and interpret lookup failure (R)

This block is specific to glibc's `getent -s files` source override. It tests only the current UID against the local files source, and compares with normal configured lookup. It does not enumerate or guess accounts. Use a local-source comparison only when authorized, and do not print raw records.

```bash
(
  set +x
  test "$(id -u)" -ne 0 || exit 1
  uid=$(id -u) || exit 1
  if getent -s files passwd "$uid" >/dev/null; then
    printf '%s\n' 'Own UID found through local files source.'
  else
    rc=$?
    if [[ $rc = 2 ]]; then
      printf '%s\n' 'Own UID not returned by local files source.'
    else
      printf 'Local lookup failed; status=%s\n' "$rc"; exit 1
    fi
  fi
  if getent passwd "$uid" >/dev/null; then
    printf '%s\n' 'Own UID returned by configured NSS lookup.'
  else
    rc=$?
    printf 'Configured lookup did not succeed; status=%s\n' "$rc"
    exit 1
  fi
)
```

If the local lookup does not return a record but configured lookup succeeds, the identity may come from another source, synthesized identity, or provider cache. The experiment does not identify which provider supplied it. Do not conclude that a remote provider is working merely because the configured lookup succeeds. Use this synthetic error transcript for independent interpretation (S): `lookup status=2; no returned record`. Possible explanations include an absent record, a lookup scope mismatch, source unavailability or cache behavior; investigate only the intended account through approved procedures. Do not create or search for arbitrary users to force a negative result.

### 9.8 Evidence, cleanup and independent verification

| Group | Required observation | Independent check |
|---|---|---|
| 1 | Non-root identity and required command availability | Approved environment, local tool versions and authorization |
| 2 | Numeric identities and group count | Bash UID/EUID and group membership test |
| 3 | Kernel credential fields | Compare `id` values and supplementary subset |
| 4 | Synthetic empty member list | Compare primary GID in both records |
| 5 | Keyed account and group lookup | Numeric equality to observed IDs, redacted status |
| 6 | Account-only and process-only group counts | Set comparison; explain differences without assuming cause |
| 7 | Local-source and configured lookup result | Check returned statuses and distinguish lookup scope |

No on-disk fixture is created. The subshells exit and discard variables; do not use broad cleanup commands. Verify that no accounts, permissions, NSS configuration, services or credential files were changed. If an authorized NSS provider updated a cache during a read lookup, that is implementation behavior, not permission to modify the cache. Do not claim byte-for-byte unchanged system state from this lesson.

Maintain a redacted record with exercise ID, environment/version, evidence class, safety class, prediction, status, independent comparison, discrepancy, remediation and mastery decision. Example record (I): `Group 3 | GNU/Linux VM | E pending until run | R | expected real/effective IDs agree | no actual result yet | compare selected proc fields | stop on mismatch`. Do not mark actual evidence until you have run the relevant activity. Store notes privately using the upstream evidence policy.

## 10. Troubleshooting, compatibility and operational judgment

### 10.1 Evidence-first troubleshooting sequence

```text
Reported identity or permission problem
            |
            v
Confirm exact actor (shell, service, container), scope, authorization
            |
            v
Observe numeric process credentials in the authorized context
            |
            v
Resolve only intended UID/GID through approved NSS lookup
            |
            v
Compare process membership with configured account membership
            |
            v
Check intended object's numeric ownership and policy (later lessons)
            |
            v
Explain discrepancy; escalate to account/service/storage owner
            |
            v
After approved remediation in later lab, verify actual access again
```

| Symptom | Plausible explanation | Safe next observation or action |
|---|---|---|
| `id -u` works but `id -un` fails | Numeric identity has no visible name mapping; NSS source unavailable | Preserve numeric ID and status; check own keyed account lookup if authorized. |
| Named `id` has new group but current `id` does not | Existing process retained old credentials, or intentional service restriction | Compare sets and context; request approved new-session procedure from owner. |
| User is absent from `/etc/passwd` but `getent` succeeds | Identity provided by another configured NSS source | Explain local versus effective database; verify scope, not global enumeration. |
| Group member list empty but account primary GID matches | Primary membership comes from passwd record | Compare numeric account GID and group GID. |
| File owner appears as a number | Unresolved owner label or namespace/provider mapping difference | Inspect authorized metadata; confirm identity mapping with storage owner. |
| Same username cannot access restored dataset on another machine | Different UID, GID, mount or policy context | Compare numeric ownership and actual credentials; do not run blanket `chown`. |
| A service runs as a different identity from interactive shell | Service launcher established independent credentials | Ask owner for redacted service identity evidence; defer service inspection/configuration to later lesson. |
| NSS lookup is slow or fails | Provider/cache/network issue or source rules | Stop repeated probing, record status, escalate; do not disable provider or flush cache. |
| Root in a container lacks expected host access | User namespace/capabilities/mount/security constraints | Establish actual boundary; do not request privileged container. |

Never respond to an identity or authorization discrepancy by using `chmod 777`, disabling security controls, making the workload root, editing account files directly, or guessing a credential. This lesson develops diagnosis, not permission remediation.

### 10.2 Platform compatibility

| Environment | What remains valid | What may differ or be unavailable |
|---|---|---|
| GNU/Linux Debian/Ubuntu VM | Numeric identity, normal `id`, `groups`, glibc NSS | UID allocation defaults, installed provider modules and account records. |
| Fedora/RHEL | Numeric identity and group concepts | SSSD configuration, system account allocation, authorization group policy and SELinux. |
| BusyBox/musl container | Numeric kernel credential model | Tool options, `getent` availability, supported databases, NSS mechanisms and name resolution. Do not assume glibc overrides. |
| WSL | Linux account and process identities inside distribution | Windows user identity, Windows-mounted filesystem permissions and metadata translation differ; do not equate Windows login with Linux UID. |
| Rootless/user-namespaced container | Namespaced numeric identity | Mapped IDs, missing account records, inherited group limitations and capabilities. |
| Enterprise managed host | Distinction between account directory and active session | Remote lookup rules, caching, enumeration restrictions, domain-qualified names and provider-specific behavior. |
| Minimal environment without procfs | Ordinary numeric ID observations where tools exist | Kernel status-field comparison unavailable; mark pending. |

Use local manual/help rather than assuming GNU-specific flags on every implementation. If tools or suitable authorization are absent, use synthetic records and expected observations for theory. Mark practical competencies pending rather than pretending equivalent execution occurred. Detailed identity architecture and enterprise access management are outside this module's scope.

## 11. Engineering applications and trade-offs

### 11.1 Data engineering and shared datasets

A data pipeline might create files under a worker identity and a group used by downstream readers. Correct numeric group assignment across processing jobs, shared storage and backup restoration is essential. An operator's successful read does not prove a batch worker can read. Verify the actual execution identity first, then permissions and path access in Lessons 06–09.

### 11.2 MLOps, inference and service operations

An inference service typically needs read access to model weights and narrowly scoped write access to logs or output. A separate training identity may need to publish new artifacts. Service-account separation improves containment and makes audit evidence more meaningful. Running every worker under one broad identity simplifies setup but enlarges the blast radius. Starting a service does not automatically establish application health or correct group membership. Later systemd lessons will verify actual execution and service behavior.

### 11.3 DevOps, cloud and distributed systems

Central identity providers can improve consistency and lifecycle governance across hosts, but introduce dependencies on provider configuration, networks, caches and ID mappings. Local identities may be simpler for isolated services, yet unmanaged duplication causes drift. Numeric identity consistency is particularly important for shared filesystems, containers and migration of stored artifacts. Preserve least privilege and documented role assignments; do not hard-code assumptions about UID ranges, default groups or root mapping across deployment environments.

### 11.4 Operational trade-offs

| Decision | Benefit | Cost or constraint |
|---|---|---|
| Dedicated service identities | Isolation, clear ownership and auditability | Account lifecycle, configuration and verification effort |
| Shared groups for collaboration | Easier controlled multi-user access | Membership drift and need for explicit access testing |
| Central directory | Consistent identity policy and lifecycle | Network/cache dependencies and coordination complexity |
| Numeric identity inventory | Detect cross-system mismatches despite label changes | IDs can be reused or mapped; require context and time |
| Minimal read-only diagnostics | Lower operational risk and disclosure | May require an authorized owner for further evidence |

The appropriate design is a balance between security, reliability and operational effort. Never treat account information as sufficient proof of authorization.

## 12. Independent exercises and mastery gate

Attempt these without solutions or AI-generated commands. Use local documentation only after first attempting recall. All records and group values provided in the exercises are synthetic; live observation is restricted to the current authorized account. No account or system modifications are required.

| Exercise | Task | Acceptance evidence |
|---|---|---|
| 1 — vocabulary | Explain UID, GID, PID and inode using four numeric examples. | Distinct identifier domains and scope explained. |
| 2 — roles | Design identities for a reader, writer, inference worker and authorized operator. | Roles separated; no unsupported privilege assumptions. |
| 3 — account fields | Interpret `lab_batch:x:2401:3500::/var/lib/lab_batch:/usr/sbin/nologin`. | Seven positions, empty field, shell limitation explained. |
| 4 — groups | Given `lab_batch:x:3500:` and `lab_shared:x:3600:lab_batch`, explain primary membership and additional membership. | Numeric identities and empty member list interpreted correctly. |
| 5 — credentials | Explain a synthetic Uid row `2401 2402 2402 2402` and a Gid row `3500 3500 3500 3500`. | Real/effective/saved/filesystem identities distinguished; no privileged experiment. |
| 6 — recall | Select commands for effective UID, real UID, numeric group list and keyed group lookup. | Correct forms and safety classification; no raw records published. |
| 7 — current vs configured | Compare process IDs {3500,3600} with account IDs {3500,3700}. | Both set differences and possible causes; no claim of automatic refresh. |
| 8 — NSS | Interpret synthetic `passwd: files sss` with local lookup missing and configured lookup successful. | Lookup source reasoning, limits and safe escalation. |
| 9 — failure | Explain glibc status 2 from a single keyed lookup. | Distinguish absent result from proof of global absence; propose bounded check. |
| 10 — namespace | In a synthetic child-to-parent range starting at child 1000, parent 200000, length 100, calculate mapping for child 1042 and classify 1100. | Offset calculation and inclusive/exclusive boundary justified. |
| 11 — evidence | Repeat numeric identity and procfs comparison in an approved normal shell, then independently explain it. | Actual redacted statuses and agreement/discrepancy, or explicit pending gate. |
| 12 — integrated incident | A service cannot read a dataset despite a successful interactive test; write a diagnosis sequence. | Exact actor, numeric credentials, account data, object ownership, policy and owner escalation; no unsafe remediation. |

**Graduated hints, not solutions:** Start with the distinction between labels and numbers. For records, count delimiters and field positions before interpreting values. For group comparisons, treat outputs as sets. For namespace mapping, use an offset from the start of the mapping row and check its length. For the integrated incident, ask which process actually attempts access. Do not change membership or permissions to see whether an answer is correct.

### 12.1 Mastery criteria

Proposed lesson-level gates (not a replacement for the module's final assessment):

| Gate | Demonstration required |
|---|---|
| Conceptual | Explain account records, process credentials, NSS, authentication and authorization without notes. |
| Record interpretation | Correctly interpret all synthetic fields, including empty fields and protected record boundaries. |
| Practical | Complete permitted Groups 1–7 with actual evidence or explicitly mark unavailable live components pending. Independently repeat the key observations in Group 2, 3 and 5 without copying a solution. |
| Troubleshooting | Explain account-versus-process discrepancies, mapping failures and identity-provider limitations using evidence. |
| Security | No privilege escalation, real password-field disclosure, account enumeration, unauthorized lookups or system changes. Safety is a mandatory gate, not a score to average away. |
| Transfer | Explain how to diagnose an AI service's data access failure without treating username or group membership as proof of access. |

A learner who only reads the lesson or succeeds at guided commands has not yet demonstrated independent mastery. If a lookup is unavailable, record P for that practical competency, complete synthetic reasoning, and revisit an authorized suitable environment. If a conceptual error occurs, revise the corresponding section and repeat an unseen variation. If a safety violation occurs, stop, follow the environment owner's incident procedure and repeat only after authorization and remediation. Never mark a blocked practical gate as passed solely because the conceptual exercise succeeds.

### 12.2 Revision summary and handoff

A username is a label, a UID is a numeric identity, and an account record is not a running process. A group record and process group list describe different things. Linux has real, effective, saved and filesystem IDs; supplementary groups participate in access checks. `id` and `groups` without operands observe the caller's credentials; named variants query account information. Keyed `getent` uses configured lookup sources and does not authenticate anyone. Local files are not a universal account directory. A membership change may require fresh authorized credentials for existing processes. Use numeric identity, actual execution context and independent verification before recommending any access-control change.

Next: [Lesson 05 — account and group lifecycle](05-passwd-useradd-usermod-userdel-and-group-management.md). Before any privileged activity, preview [Lesson 10 — least privilege and safe visudo concepts](10-sudo-su-least-privilege-and-safe-visudo-concepts.md), follow the module's disposable-VM admission policy and recovery requirements. Continue to [Lesson 06 — ownership and permissions](06-ownership-chown-chgrp-and-permissions-chmod.md), [Lesson 09 — ACLs](09-access-control-lists-getfacl-and-setfacl.md), and eventually [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Project 01](../Projects/01-secure-shared-data-and-model-workspace.md). These links preserve planned curriculum paths; future files may not yet have been authored. This lesson establishes the identity vocabulary required for those exercises, not authorization to perform them.
