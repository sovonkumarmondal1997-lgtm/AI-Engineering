# 05 — Linux User and Group Lifecycle Management: passwd, useradd, usermod, userdel

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Original lesson:** 05 · Scheduled file 07/70  
**Level:** Foundational administration → controlled operational practice  
**Suggested study time:** 3–4 active hours, plus VM admission and remediation as necessary (planning estimate, not a compulsory time limit).

> **Safety contract:** This lesson teaches local Linux account administration, not authorization to change a real system. Non-root observation and synthetic reasoning may be performed in an approved lab. All real account, password, group and home-directory changes in this lesson require an explicitly authorized disposable Linux VM, a tested independent administrator console, a recoverable baseline and synthetic-only data. Never apply the mutation examples to your primary computer, WSL installation, an ordinary container, a shared server, a customer system or an externally managed identity. Read each command, predict its effects and execute only one approved change at a time. Do not copy the whole lesson into a shell. If the required environment is missing, complete the non-mutating exercises and mark the real administrative competency pending.

## 1. Purpose and learning outcomes

Creating a username is only one part of administering access to a system. An engineer must decide who or what should run a workload, which data that identity may access, how the identity is authenticated, how it is changed, and how it is safely retired. This is the account lifecycle. A stale identity can retain access long after a project ends; removing it carelessly can break running jobs, leave files without a resolvable owner or destroy information that the business must keep.

After studying this lesson, you should be able to:

- Distinguish account creation, provisioning, activation, modification, suspension and retirement.
- Explain how local account tools update persistent identity records and how those records relate to process credentials.
- Create a synthetic account and dedicated groups with explicitly chosen primary group, home and shell in an admitted VM.
- Inspect account defaults and explain why distributions differ.
- Interpret password status and aging; distinguish password locking from account expiration and full credential revocation.
- Append, replace or remove supplementary group memberships deliberately, and verify a fresh process context.
- Explain service-account design, group renames, numeric ID migrations and their effects on files and services.
- Retire a test identity while preserving data; identify unresolved ownership and dependencies before deleting groups.
- Apply least privilege, stop on unexpected outcomes, independently verify the result and restore a known-good baseline.

These competencies support the subsequent ownership, mode-bit and ACL lessons; they are not a certification in enterprise identity governance.

## 2. Prerequisites, study method and boundaries

### 2.1 Knowledge to retrieve

| Previous material | Knowledge to reuse |
|---|---|
| Stage 0: OS processes, filesystems, security, virtualization and persistence | Process identity, persistent metadata, permission decisions, VM boundaries and backups |
| Stage 1 overview | Lab admission, safe command policy, source register and mastery gates |
| Module 01 command-line lessons | Quoting, arguments, exit status, Bash variables, bounded file operations and command help |
| [Lesson 04](04-users-groups-uids-gids-and-id-groups-getent.md) | UID/GID, primary/supplementary groups, NSS and process-versus-account identity |
| [Inodes and directory entries](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Numeric ownership stored with filesystem objects |
| [Live file search](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded searches by numeric owner, search errors and traversal scope |
| [Lesson 10](10-sudo-su-least-privilege-and-safe-visudo-concepts.md) (safety preview before live administration) | Authorized command-specific elevation and recovery; if unavailable, obtain instructor briefing before proceeding |

The later permission lesson owns detailed `chmod`, `chown` and `chgrp`; this lesson uses numeric metadata inspection and simple test-as-user operations, not a full permission-design lab. Detailed SSH, PAM stack configuration, LDAP/Active Directory provisioning, enterprise IAM, systemd service units and orchestration are deferred. Later links are planned curriculum paths and may not yet exist.

### 2.2 Progression

First reason about records and identity; inspect read-only help/defaults; calculate membership changes with synthetic IDs; then plan and (only if admitted) perform the guest lifecycle. Before each change, state intended target, expected result, independent observation and recovery condition. After each action, record status immediately. If a mismatch occurs, stop instead of repeating a command with greater privilege.

Evidence labels used in this lesson: **D** documented behavior; **I** illustrative output/calculation; **S** simulation; **E** actual execution in an identified environment; **P** pending verification. Example outputs are I unless explicitly labeled as learner-observed E. A simulation executed successfully is still S for real administrative behavior.

### 2.3 Authorization and change classes

| Class | Examples | Boundary |
|---|---|---|
| R — observation | `id`, keyed `getent`, `useradd -D` without setters, help | Approved local context; redact real names, IDs and account metadata |
| F — fixture-only | Synthetic set calculations and paper account records | No real account changes |
| V — guest change | `useradd`, `groupadd`, `usermod`, `passwd`, `gpasswd`, `groupmod`, `userdel`, `groupdel`, `chage` | Explicit permission, dedicated disposable VM, instructor/reviewer, snapshot and independent backup, fixed test identities |
| H — higher impact (plan only here) | UID/GID migration, moving existing homes, production identity retirement, recovery of corrupt account databases | Separately reviewed recovery plan; do not perform as a beginner exercise |

`passwd -S` for another account and `chage -l` are observations but may need authorized privilege; use them only for the designated guest test account. A command that prints no output may still alter state. Never use a root shell as a shortcut, change sudoers, edit protected account files, run wildcard account operations or force deletion. Never record passwords, hashes, key contents, full account enumerations or confidential configuration.

## 3. The account lifecycle and internal mechanism

### 3.1 What an account actually represents

A local account record maps a login name to a UID, primary GID, descriptive field, home directory and login shell. The authentication subsystem separately evaluates whether a supplied credential and applicable account policies permit a session. A session or service launcher initializes process credentials; the kernel uses those numeric credentials, file ownership and other applicable policies in access decisions. A home directory is a filesystem object, not the account itself. A group name is likewise a label for a GID, not a permission grant on its own.

```
Administrative intent             Persistent identity data
---------------------             ------------------------
Create / modify / retire  ----->  account + group records
                                            |
                                  NSS name/ID resolution
                                            |
                          authentication + account policy
                                            |
                                 authorized launcher
                                            |
                      UID / GID / supplementary groups
                                            |
                        kernel access check on a resource
```

This is a conceptual diagram, not a claim that every service authenticates interactively. A service manager can create a process under a dedicated UID without a password login. The exact sequence depends on PAM, the launcher and configured identity sources. A name lookup is not authentication; an account change is not a retroactive change to all process credentials.

### 3.2 Lifecycle stages

| Stage | Key decision | Independent evidence |
|---|---|---|
| Request | Purpose, responsible owner, duration, required access | Approved identity and access plan |
| Provision | Local or centrally managed, unique UID/GID, home, shell, minimal groups | Keyed name/ID lookup and filesystem metadata |
| Activate | Intended authentication method and account policy | Authorized session or service test, not just a password status |
| Operate | Least privilege, auditability, rotation, data ownership | Current-process context and access tests |
| Modify | Review exact old and new group sets, shell, expiry and dependencies | Before/after comparison and fresh credentials |
| Suspend | Block applicable new access, revoke tokens/keys, handle active jobs | Policy and session verification |
| Retire | Transfer/preserve data, remove dependencies, remove identity and eventually groups | Absence of record, retained data verified, residual owners accounted for |

Do not assume all stages require a password. A batch worker with no interactive login may have an account for ownership and runtime isolation alone. A shared human account harms accountability; each human should normally use an individually authorized identity.

### 3.3 What the tools change

The shadow-utils family maintains local account databases, typically using locking and controlled update mechanisms to avoid concurrent modifications. Depending on tool, configuration and distribution, changes may involve `/etc/passwd`, `/etc/group`, `/etc/shadow`, `/etc/gshadow`, subordinate ID allocation files, home directories, mail spools, hooks and accounting records. The operation may have multiple side effects; it is not a transaction that necessarily rolls back every filesystem effect on failure. Do not hand-edit the files or assume backing up only `/etc/passwd` is sufficient.

| File or component | Role in this lesson |
|---|---|
| `/etc/passwd` | Local account metadata; no credential disclosure needed |
| `/etc/group` | Local group metadata and explicit member names; primary group membership need not be listed here |
| `/etc/shadow` | Restricted password-related information and aging; never read or display in this lesson |
| `/etc/gshadow` | Restricted group information; no direct reads or edits |
| `/etc/nsswitch.conf` | Configured name resolution sources; may include nonlocal providers |
| PAM configuration | Authentication and account/session policy for participating applications; do not edit |
| `/etc/subuid`, `/etc/subgid` | Subordinate ID ranges for supported user-namespace workflows; awareness only |

Local `useradd` is not a replacement for an identity-provider administrator. A lookup miss from an unavailable provider is not proof a name is free. If an account or group belongs to a managed external directory, use the identity owner's approved provisioning workflow rather than creating a conflicting local record.

## 4. User creation: useradd and distribution defaults

### 4.1 Design before creating

Example requirements for a future shared-data project: a temporary synthetic reader named `lab_reader`, a dedicated primary group `lab_primary`, a supplementary data group `lab_data`, an ordinary home `/home/lab_reader`, and `/bin/bash` for a controlled teaching context. No administrator groups, SSH keys, real credentials, or network-facing service. A second group `lab_aux` will exist only to demonstrate membership changes. These names are proposed lab conventions; never reuse them if already present. IDs will be allocated by the guest's policy; record them, do not assume they equal the illustrative numbers below.

| Example design | Reason |
|---|---|
| Auto-allocate UID/GID | Avoid arbitrary collisions; use the actual assigned IDs for verification |
| Explicit primary group (`-g`) | Ensure predictable ownership defaults; avoids relying on implicit private group creation |
| Explicit supplemental group (`-G`) | Declare intended data-access membership, not actual file access |
| Explicit home (`-d`, `-m`) | Separate recorded path from directory creation |
| Explicit shell (`-s`) | Avoid guessing distribution defaults |
| No initial password argument | A new shadow-utils account normally has no usable password until deliberately provisioned |

### 4.2 Command syntax and options

Syntax notation is not a runnable command: `useradd [OPTIONS] LOGIN`. Bracketed options are optional; uppercase placeholders must be replaced only in a reviewed plan.

| Option | Meaning | Safety / verification |
|---|---|---|
| `-m` | Create home if needed; copy skeleton as configured | Check path, absence, ownership and approved skeleton contents |
| `-M` | Suppress home creation | Useful for some service accounts; does not delete an existing home |
| `-d HOME` | Set account's home path | Does not alone guarantee directory creation or migration |
| `-s SHELL` | Set login shell | Confirm executable path; shell selection alone is not complete access denial |
| `-g GROUP` | Existing primary group | Check group ID and intended membership |
| `-G G1,G2` | Supplementary group list at creation | Comma-separated, no spaces; confirm each group exists |
| `-N` / `-U` | Do not create / create same-name user group, respectively | Choose intentionally; do not combine conflicting options |
| `-c COMMENT` | Set descriptive/GECOS field | Avoid private information |
| `-r` | System-account allocation policy | Usually no home unless requested; not a security boundary |
| `-u UID` | Explicit UID | Migration/planned infrastructure only; verify uniqueness and retained-file ownership |
| `-e DATE` / `-f DAYS` | Account expiration / password inactivity after expiration | Distinct concepts; check local manual and policies |
| `-D` alone | Display current `useradd` defaults | R only without setters; adding options can change defaults |
| `-k DIR` with `-m` | Alternative skeleton directory | Only approved content; do not copy unknown files |

Do not use options that permit duplicate IDs, force success on collisions, or take password hashes as arguments. In the VM practical we omit `-p` entirely. A hash is sensitive even though it is not plaintext. Avoid passing secrets through history, environment variables, process arguments, shell tracing, command logging or unattended scripts.

### 4.3 Defaults and configuration

| Location / key | What to understand |
|---|---|
| `/etc/default/useradd` | Base home path, default shell/group, skeleton settings and other defaults; check `useradd -D` without setters |
| `/etc/login.defs` | UID/GID allocation ranges, system ranges, home creation and mode defaults, user-private-group policy, password-age defaults for new accounts; effective behavior depends on tool |
| `/etc/skel` | Template contents for newly created homes; files such as shell startup templates; not synchronized automatically to existing homes |
| `CREATE_HOME`, `HOME_MODE`, `UMASK` | Relevant creation defaults; home mode and ACL/filesystem inheritance must be inspected rather than assumed |
| `USERGROUPS_ENAB` | Private group-related default behavior; verify actual tool/version |
| PAM | Password quality/authentication/account handling may be controlled here instead of shadow-utils defaults |
| `/etc/shells` | Recognized login shell list used by some programs; not a universal authentication policy |

A common distribution chooses IDs beginning around 1000 for regular users and a lower range for system accounts. Those values are policy, not a kernel classification. UID 0 is privileged in its relevant namespace; never allocate UID 0 to another account. System IDs are not inherently harmless: they may own valuable data or run privileged service components.

Debian/Ubuntu often recommend the higher-level `adduser` and `deluser` utilities for routine local administration; their defaults, interactive prompts and option syntax differ from `useradd`/`userdel`. RPM-based distributions commonly document shadow-utils commands. Alpine/BusyBox or other Unix-like environments may expose different implementations. Do not substitute options mechanically. Use the installed release's manual (`man useradd`, `man adduser`, `man deluser`) and authorized package catalog. No package installation is necessary if the tools already exist.

### 4.4 Worked reasoning: allocation versus authorization (I)

Suppose policy allocates UID 2101, primary GID 3100, and data GID 3200. The account record references 2101 and 3100. A newly initialized session may have primary GID 3100 and supplemental GID 3200. A file owned by UID 2400 and GID 3200 may be accessible by group permission, but the kernel must also consider traversal, permission bits, ACLs, mandatory policy and mount restrictions. Creating the account has not copied or reassigned the dataset and has not guaranteed access. If an old file elsewhere already belongs to UID 2101, reusing that ID may unexpectedly grant ownership; validate allocation against retained data and identity policy in real environments.

## 5. Password management: passwd, account state and aging

### 5.1 Password handling and status

`passwd` invokes the installed password-management/authentication mechanism. A regular user generally changes their own password subject to policy and existing authentication; an authorized administrator may set a designated local account's password through a trusted interactive terminal. The password is not a command operand. Password quality rules, authentication modules and expiry behavior can differ. Do not automate the typing of passwords in this lesson.

The learner may keep the test account locked throughout the required VM exercise. Optional instructor-approved password initialization uses a unique disposable guest-only password entered interactively, followed by immediate locking; do not reuse a personal password, store it in learning notes, or enable remote login for the exercise. If this optional step is skipped, password-setting execution remains pending, not demonstrated by status inspection.

| Operation (syntax only unless admitted) | Effect |
|---|---|
| `passwd` | Interactive own-password change; not a required host exercise |
| `passwd LOGIN` | Authorized administrator changes target's password interactively |
| `passwd -S LOGIN` | Report status and aging summary for a permitted target |
| `passwd -l LOGIN` | Lock password authentication by altering stored password representation |
| `passwd -u LOGIN` | Attempt to restore the pre-lock password state; may refuse if no usable password would remain |
| `passwd -e LOGIN` | Expire password immediately; a permitted password-authentication flow may require replacement |
| `passwd -n DAYS`, `-x DAYS`, `-w DAYS`, `-i DAYS` with LOGIN | Configure minimum age, maximum age, warning and post-expiration inactivity respectively; review local behavior, plan only |
| `usermod -L LOGIN` / `-U LOGIN` | Alternative password lock/unlock operations, not universal account revocation |
| `chage -l LOGIN` | Display local password-aging/account-expiry summary |
| `chage -E DATE LOGIN` or `usermod -e DATE LOGIN` | Set account expiration; account checks must actually be enforced by the relevant authentication path |

For the Debian shadow-utils `passwd -S` format, the first field is the name, second indicates password status (`L` locked, `NP` no password, `P` usable password), followed by last change date, minimum age, maximum age, warning and inactivity. Other implementations may differ. `P` does not mean the account can necessarily log in; `L` does not mean all access has ceased. `NP` is not permission to enable empty-password authentication. Never use password deletion (`passwd -d`) as a teaching shortcut. Do not inspect hashes to infer these states.

Illustrative record, not live output:

```text
lab_reader L 2026-12-01 0 90 7 14
```

Interpretation: locked password; last change on the displayed date; minimum age 0 days, maximum 90 days, warning 7 days and inactivity period 14 days. Date display depends on version/locale. The local account may have a separate expiration date; inspect it with `chage -l` rather than guessing from this record.

### 5.2 Password lock, expiration and full revocation

| Mechanism | What changes | What is not established by this action alone |
|---|---|---|
| Password lock | Password-based authentication is disabled for the stored credential | Existing processes, SSH keys, external identities, API tokens or alternate authentication may still be usable |
| Password expiration | Password requires replacement under the relevant authentication policy | Not equivalent to expiry of the account |
| Account expiration | Local account policy becomes expired at the configured date | Other identity systems, existing sessions and launchers not applying that policy are not universally terminated |
| Non-login shell | Some login/session programs reject or exit interactive shell requests | Dedicated service execution and other permitted mechanisms can remain possible |
| Full access revocation | Owner-approved procedure across all relevant credentials, services, sessions, roles and providers | Requires evidence for each access path; no single local command guarantees completeness |

```
Password locked? ---- yes ---> password login disabled
                                   |
                    Check separate access paths:
             existing process | SSH key | API token | central ID
                                   |
                  suspend/revoke/drain under owner policy
                                   |
                    verify each path and preserve data
```

Locking or expiring an account does not kill its running processes. A session launcher that does not use the same account policy may still run a process under its UID. Do not test revocation by attempting to access a real system with another person's credentials. If a service account is compromised, follow incident response: preserve evidence, contain the relevant credentials and workload, rotate/revoke under the owner, verify allowed and denied operations, and document the outcome.

### 5.3 Worked aging calculation (I)

Use elapsed whole days to reason about policy. Suppose last change is day 1000 (synthetic day count), maximum age 90, warning 7, post-expiration inactivity 14. Nominal age-limit day = 1000 + 90 = 1090. Nominal warning threshold = 1090 − 7 = 1083. Nominal inactivity threshold = 1090 + 14 = 1104. An account expiration on day 1080 is a separate earlier restriction. These are threshold calculations, not exact login outcomes at boundary times; check version, dates and PAM handling. Setting an account expiry does not imply changing password age. Never set system time to test this.

## 6. User modification: usermod and process-context consequences

`usermod [OPTIONS] LOGIN` changes local account attributes. Start with an exact lookup and a before-state record. Define which attributes are expected to remain unchanged, not only which attribute you intend to alter.

| Option | Intended change | Important consequence |
|---|---|---|
| `-aG G1,G2` | Append supplementary groups | Existing memberships normally retained; verify exact resulting set and fresh process |
| `-G G1,G2` | Replace supplementary group list | Unlisted memberships removed; primary group is separate; never experiment on administrator |
| `-g GROUP` | New existing primary group | Can update some home-file group ownership; external files and running processes need review |
| `-c COMMENT` | Descriptive metadata | No numerical identity change expected |
| `-s SHELL` | New login shell | Affects applicable future sessions; does not change all current processes |
| `-d HOME` | Change recorded home path | Does not move content by itself |
| `-d HOME -m` | Change home path and attempt to move content | Storage, ownership, ACLs and application dependencies; plan only |
| `-l NEW_LOGIN` | Rename login | UID normally unchanged; path references, spool names and service configuration may require migration |
| `-u UID` | Change numeric UID | May update some home/mail ownership, not all filesystem objects; plan only |
| `-L`, `-U`, `-e DATE`, `-f DAYS` | Credential/aging-related changes | See Section 5; separate from complete revocation |

Some recent shadow-utils versions support removing specific groups with `usermod -r -G ...`; older versions may not. Here use the dedicated `gpasswd -d LOGIN GROUP` method for removal if installed and documented. Avoid wholesale membership replacement unless all old and new memberships have been audited. No primary-group membership removal via `gpasswd -d`: change the primary group explicitly only in an approved migration.

### 6.1 Worked set calculation (I)

Let P = 3100 (primary), S = {3200, 3300} (supplementary), requested group = 3400.

| Operation | New supplementary set | Primary |
|---|---|---|
| Append 3400 | {3200, 3300, 3400} | 3100 |
| Replace with 3400 only | {3400} | 3100 |
| Remove 3200 from the appended set | {3300, 3400} | 3100 |

The original process may still have `{3200,3300}` until its credentials are refreshed by an authorized session launcher. `id lab_reader` may show newly configured groups while `id` inside an older process does not. Compare sets rather than relying on display order; primary IDs commonly appear in `id -G` too. Never assume the same GID list order across environments.

### 6.2 Numeric ownership and migrations

Suppose a file stores UID 2101 and GID 3200. Renaming a login with unchanged UID does not rewrite the file's numeric owner. Renaming a group without changing its GID similarly changes a displayed label, not the number stored in the inode. Changing a UID from 2101 to 2102 or a GID from 3200 to 3400 is different: existing filesystem objects may still store the old number. Some tools adjust selected home files or primary-group references, but files outside that scope, ACL entries, backups, container mappings and external filesystems need explicit review. Do not run global recursive ownership changes or duplicate IDs. Before any migration, drain jobs, preserve numeric ownership inventory, plan mapping, verify data and process behavior and secure the old ID against unsafe reuse. Detailed ownership modification belongs to Lesson 06.

## 7. Group administration: groupadd, groupmod, groupdel and gpasswd

Groups bundle an identity membership relationship. They do not by themselves implement role policy. A reader group can be associated with a dataset's GID and read permissions; a writer group may instead allow contribution via ACLs in Lesson 09. Administrative groups, device access groups and runtime socket groups can confer substantial authority, sometimes effectively host-level privilege. Never add a lab account to such groups.

| Tool and syntax (notation) | Use | Independent check |
|---|---|---|
| `groupadd GROUP` | Create local group with allocated GID | `getent group GROUP`, keyed ID lookup |
| `groupadd -g GID GROUP` | Request explicit unique GID | ID collision and ownership review; planning only here |
| `groupadd -r GROUP` | System-group allocation range | Version policy and least-privilege plan |
| `groupmod -n NEW OLD` | Rename group, retain numeric GID | Old name absent, new name resolves same GID; check name-based consumers |
| `groupmod -g GID GROUP` | Change group number | Review affected primary GIDs, numeric file and ACL ownership; plan only |
| `gpasswd -a LOGIN GROUP` | Add named supplementary membership | Verify account groups and fresh context |
| `gpasswd -d LOGIN GROUP` | Remove named supplementary membership | Verify removal, remaining groups unchanged |
| `groupdel GROUP` | Remove group record when no primary users depend on it | Verify no dependent users/processes/files, then absence and retained-data plan |

The `gpasswd` command can administer group passwords and group administrators; those functions are unnecessary here. Use only the named membership operations. `groupdel` normally rejects deletion of a group used as a user's primary group. Do not force it or remove an in-use group simply because a group record's member list looks empty. The primary GID in a user's account record may be the dependency. Existing process group credentials and filesystem GIDs can outlive deletion of the group record. Group rename can affect config files referencing the old name even when the numeric GID is stable.

## 8. Safe account removal and recoverability

### 8.1 Retire, do not simply delete

`userdel LOGIN` removes the local identity record and related entries according to the installed implementation and policy. Without `-r`, the normal home-removal option is not requested; configured hooks or cleanup services may still have side effects. `userdel -r LOGIN` also requests removal of home and mail spool and can cause irreversible loss; it is not a lab command here. `-f` can bypass important protections and is forbidden. Files outside the normal home/spool, data in databases, remote volumes and backup stores do not automatically disappear. Some distributions remove same-name private groups conditionally. That is why the lab uses a separate explicit primary group and still requires inspection after deletion.

A safe retirement plan has these gates:

1. Confirm local ownership of the identity, its numeric UID/GID, authorization, retention rules and exact requested outcome. Check name/ID consistency through NSS and local records; confirm it is the synthetic lab account, not the administrator.
2. Capture before-state account/group metadata (no hashes) and protected backup through authorized procedures. Preserve data, metadata, ACLs and relevant dependent configuration in independently recoverable storage, verify restore into a separate location. Avoid exporting secrets into an ordinary archive. A VM snapshot is useful but may omit external storage and cannot by itself prove recovery.
3. Disable relevant access under policy and drain or migrate workloads. Check service owners, process credentials, scheduled tasks, sessions, authorized keys, tokens, mount/network resources and file ownership. Do not terminate unrelated processes. A single process listing cannot prove complete absence of activity.
4. Preserve or transfer files with an approved ownership plan. For the synthetic lesson retain the test home in the VM until disposal; do not deliberately delete contents. Capture numeric UID before deleting the name, because future name lookup may fail. Use bounded file searches, not a whole-host scan.
5. Remove the designated account only once each precondition is met. Verify record absence through local and configured lookups and verify numeric owner and marker data still exist. Retire supplementary groups only after checking users, jobs, numeric ownership and dependencies. Keep the primary group while retained files still use it, or dispose of the entire isolated guest after backup verification.
6. Record residual risks and rollback. Do not reuse the old UID/GID until retained files, ACLs, external ownership and backup restores are addressed. Restore snapshot from console if a guest state change is wrong; restore independent data if needed. Do not create a replacement account with a guessed UID and call recovery complete.

### 8.2 Worked orphan-ownership example (I)

A file `/approved-lab/dataset.csv` stores `(UID=2101, GID=3200)`. After removing the local account, numeric UID 2101 remains on the file. A name lookup may return no record, and `ls` may display the number rather than a name. If another account is later assigned 2101, it may be treated as owner by DAC (subject to other policies). The same issue can occur for GID reuse. Account removal does not securely erase data, revoke every credential, or automatically transfer ownership.

### 8.3 Exit status and failure boundaries

Selected examples for the documented Debian shadow-utils family (verify the local manual; not a universal API): `useradd` can return 9 for an existing name, `userdel` 8 for a logged-in/in-use user, `groupdel` 8 for a primary-group dependency, and `groupmod` 4 for a conflicting GID. `getent` on glibc reports 2 when requested key(s) are not found; other errors require investigation. A lookup failure can also be influenced by provider health. A `sudo` failure may occur before the underlying tool runs. Always distinguish wrapper failure from application failure and inspect the state before retrying.

For an approved observational command, capture `$?` immediately or use `if COMMAND; then ...; else rc=$?; ...; fi`. Never chain multiple privileged commands separated by semicolons and assume the final status validates all operations. Exit 0 means the tool reported success, not necessarily correct policy, usable access, complete revocation, or recoverability.

## 9. Guided learning: non-mutating and synthetic exercises

### 9.1 Requirements and admission

Use Bash with ordinary user privileges on approved Linux; the observation blocks are independent and may run in a restricted environment with the listed tools. The `shadow-utils` programs may be installed in `/usr/sbin` not in your PATH; if missing, record the missing utility and consult local documentation without installing anything on the host. Never add a path containing untrusted executables to PATH. Where a command is not available, stop that block and do the conceptual exercise. No reading protected files. Do not share real account metadata. Each block runs in its own subshell so exiting the block does not terminate your interactive shell.

**Group A — availability and read-only defaults (R):** run in a non-root approved shell. Read `useradd -D` only as displayed; no extra setters. The output may contain configured paths, so inspect locally and redact evidence.

```bash
(
  [ "$(id -u)" -ne 0 ] || exit 1
  for tool in useradd usermod userdel groupadd groupmod groupdel passwd chage gpasswd getent; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool"; exit 1; }
  done
  defaults=$(useradd -D) || exit 1
  [ -n "$defaults" ] || exit 1
  printf 'Tools found; read-only defaults retrieved.\n'
  # Print only the default field names; not their actual values.
  while IFS='=' read -r key value; do
    printf '%s\n' "$key"
  done <<< "$defaults"
)
```

Expected I: required utilities resolve and default keys such as `HOME`, `SHELL`, `GROUP` may appear; exact set is version-dependent. Use `man useradd` and `man login.defs` locally to interpret defaults. This does not validate any user's current configuration.

**Group B — interpret own numeric account metadata (R):** retrieve only the current effective account through a keyed lookup, not a database dump. Require consistency of UID before continuing; if the primary GID is different from the current effective GID, investigate rather than making a change.

```bash
(
  [ "$(id -u)" -ne 0 ] || exit 1
  my_uid=$(id -u) || exit 1
  my_gid=$(id -g) || exit 1
  rec=$(getent passwd "$my_uid") || exit 1
  separators=${rec//[^:]/}
  [ "${#separators}" -eq 6 ] && [[ "$rec" != *$'\n'* ]] || exit 1
  IFS=: read -r name unused record_uid record_gid gecos home shell <<< "$rec"
  [ "$record_uid" = "$my_uid" ] || exit 1
  [ -n "$name" ] && [[ "$record_gid" =~ ^[0-9]+$ ]] || exit 1
  group_rec=$(getent group "$record_gid") || exit 1
  group_separators=${group_rec//[^:]/}
  [ "${#group_separators}" -eq 3 ] && [[ "$group_rec" != *$'\n'* ]] || exit 1
  IFS=: read -r group_name unused group_gid members <<< "$group_rec"
  [ "$group_gid" = "$record_gid" ] || exit 1
  if [ "$record_gid" = "$my_gid" ]; then
    printf 'Account primary GID agrees with effective GID.\n'
  else
    printf 'Different primary/effective GID: investigate context.\n'
  fi
  printf 'Keyed UID and primary-group lookup verified; values withheld.\n'
)
```

This confirms a name/ID lookup, not authentication or access. It does not read `/etc/shadow`. An identity-provider or mapping issue may block the exercise; do not create a local fallback account.

**Group C — simulate append versus replace (S):** no real IDs or accounts are modified. Arrays model supplementary memberships; the program checks the exact expected array contents in this deterministic synthetic order; live group comparisons must instead be order-independent. Here the three model input IDs are unique; the append loop checks whether the requested ID is already present.

```bash
(
  primary=3100
  old=(3200 3300)
  requested=3400
  append=("${old[@]}")
  seen=0
  for g in "${append[@]}"; do
    if [ "$g" = "$requested" ]; then seen=1; fi
  done
  if [ "$seen" -eq 0 ]; then append+=("$requested"); fi
  replace=("$requested")
  remaining=()
  for g in "${append[@]}"; do
    if [ "$g" != 3200 ]; then remaining+=("$g"); fi
  done
  printf 'append: %s\nreplace: %s\nremove: %s\n' "${append[*]}" "${replace[*]}" "${remaining[*]}"
  [ "${append[*]}" = '3200 3300 3400' ] || exit 1
  [ "${replace[*]}" = '3400' ] || exit 1
  [ "${remaining[*]}" = '3300 3400' ] || exit 1
  [ "$primary" -eq 3100 ] || exit 1
)
```

Predict the results before running. Then on paper repeat with requested ID already in the old list, and with a different removal target. The arrays are not a real NSS database or permission engine.

**Group D — simulate password aging and retained ownership (S):** use arithmetic and a synthetic map rather than modifying account policy or time.

```bash
(
  last=1000; max=90; warning=7; inactive=14
  age_limit=$((last + max))
  warning_day=$((age_limit - warning))
  inactive_day=$((age_limit + inactive))
  [ "$age_limit:$warning_day:$inactive_day" = '1090:1083:1104' ] || exit 1
  printf 'Nominal thresholds: %s %s %s\n' "$age_limit" "$warning_day" "$inactive_day"
  declare -A account_names=([2101]=lab_reader)
  file_owner=2101
  [ "${account_names[$file_owner]}" = lab_reader ] || exit 1
  unset 'account_names[2101]'
  [ -z "${account_names[$file_owner]+present}" ] || exit 1
  [ "$file_owner" -eq 2101 ] || exit 1
  printf 'Synthetic record absent; numeric file owner still %s\n' "$file_owner"
)
```

The displayed thresholds are model calculations; there is no live aging, account deletion or kernel authorization in this block. Independently explain why a new name for UID 2101 would be a risk. Do not use these synthetic numbers for actual account creation.

## 10. Guided disposable-VM account lifecycle

**V — instructor-controlled exercise. Every mutation below is prohibited outside the admitted guest.** These are documented procedures and expected outcomes, not observed live execution. If you do not have a suitable VM, do not run any of these commands, including account-password inspection for other users. Review this sequence on paper and mark P. Use a supported Ubuntu/Debian guest with shadow-utils, glibc `getent`, Bash, procps `pgrep`, GNU coreutils/findutils and an already authorized administrator. A minimal local VM with one test account and three tiny groups is enough; no GPU, paid cloud or purchases. Size resources based on existing host capacity; no resource-stress tests.

### 10.1 Admission and baseline (required before every mutation)

- Complete Lesson 10 safety preview or instructor-led equivalent. Boot a disposable guest via its hypervisor console; verify VM identity independently of shell output. Keep a separate tested administrator console and avoid changing the administrator, login or sudo configuration.
- Confirm no production data, domain join, external identity provider, host shares, device passthrough, public network access or other users/jobs. Verify account/home/group creation policy, skeleton, UID/GID allocation and any configured account hooks; owner approval must include those effects. Read only approved metadata, not protected credential records. If unavailable or uncertain, stop.
- Record the supported release, tool manuals, identity, baseline snapshot ID and an independently recoverable backup. Validate restore procedure. Verify both administrator and reviewer approvals, exact targets, and recovery access. Work one command at a time; never use a generic root shell or an automated cleanup loop.
- Confirm local-only identity sources/health for this lab; a lookup miss is not enough on an enterprise network. Inspect defaults, ensure proposed home path is absent including a dangling symlink, and confirm all proposed names unused in both relevant databases. No existing account with these names may be modified. Check guest-local `/home` is the expected directory, not a host share or unexpected mounted resource; inspect `findmnt --target /home` and path components as in SC01.

Read-only preflight after manual admission. If any unexpected status occurs, stop. This block is not a VM detector or a grant of permission:

```bash
(
  [ "$(id -u)" -ne 0 ] || exit 1
  for key in lab_reader lab_primary lab_data lab_aux lab_aux2; do
    for db in passwd group; do
      if getent "$db" "$key" >/dev/null; then
        printf 'Name collision: %s in %s\n' "$key" "$db"; exit 1
      else
        rc=$?; [ "$rc" -eq 2 ] || exit 1
      fi
      if getent -s files "$db" "$key" >/dev/null; then
        printf 'Local name collision: %s in %s\n' "$key" "$db"; exit 1
      else
        rc=$?; [ "$rc" -eq 2 ] || exit 1
      fi
    done
  done
  [ ! -e /home/lab_reader ] && [ ! -L /home/lab_reader ] || exit 1
  [ -x /bin/bash ] || exit 1
  [ -d /home ] && [ ! -L /home ] || exit 1
  printf 'Keyed checks passed; manual VM admission is still required.\n'
)
```

Recheck immediately before each create; another actor could change state between lookup and modification. The lab excludes concurrent administration. `getent` status 2 is useful only given confirmed healthy local sources. On any failure, do not pick a different arbitrary name, use force flags, or continue with partial creation. Recover the baseline first.

### 10.2 Create groups and verify allocated IDs

Approved commands below are individual V operations. After each `sudo groupadd`, require exit 0, inspect exactly that group with `getent group NAME`, record numeric GID and confirm local record matches. Review no unexpected members. Do not execute a subsequent line until the previous gate passes.

```bash
sudo groupadd lab_primary
```

```bash
sudo groupadd lab_data
```

```bash
sudo groupadd lab_aux
```

Read back `getent group lab_primary`, `getent group lab_data`, `getent group lab_aux` individually. Expect distinct IDs selected by guest policy; compare each to its keyed lookup by number. If command fails after any partial change, inspect and recover; do not assume `groupadd -f` would prove identity. Rollback: revert the admitted baseline from the separate console (no external data affected in this design).

### 10.3 Create the account and verify home, identity and password state

Confirm groups are the just-created groups (recorded GIDs), `lab_reader` still absent, home absent and all admission checks still valid. Explicit `-N` prevents relying on same-name group creation; `-g` sets the primary group. `-m` requests home creation, `-d` declares its location, `-s` chooses Bash and `-G` establishes the data group.

```bash
sudo useradd -m -d /home/lab_reader -s /bin/bash -g lab_primary -G lab_data -N lab_reader
```

Expected D/I: account record resolves; home created with policy-dependent mode; primary and supplementary groups match design (no extras); password normally locked for newly created shadow-utils account without password option. If guest defaults add unexpected groups, stop. Compare local record (`getent -s files passwd lab_reader`) with configured lookup (`getent passwd lab_reader`); do not export account fields. Inspect:

```bash
id lab_reader
id -u lab_reader
id -g lab_reader
id -G lab_reader
stat -c '%F %u %g %a' -- /home/lab_reader
sudo passwd -S lab_reader
```

Record actual UID and primary/data/auxiliary GIDs from lookup in the private VM notes. Check home is a directory, not a symlink, path is precisely the expected home, owner UID is the new user, and group is the expected primary group or a documented reviewed creation rule; investigate discrepancies. Do not weaken mode to make another account inspect it. The password status must meet the locked-account plan; `P` or `NP` is a stop condition unless an explicit optional password provision plan applies. Confirm the local record and data group, not only `id` exit status.

### 10.4 Modify membership and test fresh process context

Before every change, re-confirm UID, target GID, previous memberships and no unrelated changes. The following run-as operation is not a password login and is allowed only by the designated instructor's existing sudo policy. If denied, stop and record pending; never grant permission, change sudoers or use root shell to bypass it.

```bash
sudo -u lab_reader -- id
```

Compare actual effective UID, primary GID and group set with recorded IDs. Some execution policies preserve groups or deny execution for a locked account; treat discrepancy as a diagnostic, not proof that `usermod` failed or permission should be relaxed. The command exits promptly. This is a process-credential check, not a comprehensive access test.

Append the new group (V):

```bash
sudo usermod -aG lab_aux lab_reader
```

Read `id -G lab_reader`, compare against pre-change set plus `lab_aux` GID. Run the authorized fresh `sudo -u lab_reader -- id` separately. Ensure primary and data GIDs were retained. If not, stop and restore. Do not run the destructive replacement example `usermod -G lab_aux lab_reader`; reason about it in Group C.

Rename the newly created supplemental group only after verifying `lab_aux2` absent in both databases and confirming no name-based consumers or running processes. Record old GID. V:

```bash
sudo groupmod -n lab_aux2 lab_aux
```

Check `getent group lab_aux2` resolves old GID, `getent group lab_aux` returns not-found (2 in this glibc environment), and `id -G lab_reader` still contains the recorded GID. A fresh authorized process should have the same numeric set; compare rather than relying on group labels. If a name-based dependency exists, do not rename.

Remove only the renamed supplementary group (V):

```bash
sudo gpasswd -d lab_reader lab_aux2
```

Confirm the auxiliary GID absent from account-derived list and from a fresh authorized context; primary/data remain. Group creation, rename and membership modification are three separate operations. If testing the alternative append using `gpasswd -a`, plan it as a separate reviewed variation with the same independent checks, not as an additional default change. Full file access positive/negative tests are the responsibility of Lesson 06, Lesson 09 and Lab 02.

### 10.5 Create one bounded synthetic marker; inspect aging and suspension

Only if the new account's exact UID, home, group and authorized execution context were verified: check the marker name is unused (including symlink) from the guest administrator in the approved home. Do not use `touch` on a pre-existing or unverified path. No other test sessions or workloads may run. Verify `/bin/bash`, `stat` and `sha256sum` availability in the guest. V: create one small synthetic text file under the new account, not under root, then verify owner, size and content digest. The command uses a non-root Bash process with noclobber enabled; the admission checks and no-concurrency requirement still apply.

```bash
sudo -u lab_reader -- /bin/bash -c 'umask 077; set -C; printf "%s\n" "synthetic-account-fixture" > "$1"' _ /home/lab_reader/lab05-marker
```

Check file type, UID and size using `sudo -u lab_reader -- stat -c '%F %u %g %s' -- /home/lab_reader/lab05-marker`. An expected result is a regular 26-byte file owned by the recorded UID. Verify `sudo -u lab_reader -- sha256sum -- /home/lab_reader/lab05-marker` against the digest of the known literal `printf '%s\n' synthetic-account-fixture | sha256sum`; compare digest fields, not the displayed path. Store the verified digest privately as the recovery oracle. If denied, stop; do not change permissions. This marker supports data-preservation reasoning; it does not constitute a backup test. Preserve it with the synthetic home through authorized backup/restore verification (including metadata) before retirement.

Inspect aging only in guest:

```bash
sudo passwd -S lab_reader
sudo chage -l lab_reader
```

Optional separate V activity, only with explicit instructor permission and a local interactive terminal that is not recording secrets: set a unique throwaway password for `lab_reader` using `sudo passwd lab_reader`; never enter a real credential. Verify status locally, then immediately perform the following password-lock operation. If optional provisioning is skipped, the password should already be locked; do not try unlocking an account that has no valid password. Do not treat a repeated lock as proof of the transition from usable to locked. No remote login test is required.

```bash
sudo passwd -l lab_reader
```

Check `sudo passwd -S lab_reader` and require the documented locked status for this guest. To demonstrate a distinct local account expiration setting without changing clocks, after all test-as-user activities have ended, use the past date 1970-01-02 in the reviewed guest only. V:

```bash
sudo usermod -e 1970-01-02 lab_reader
```

Check `sudo chage -l lab_reader` reports the intended expiration date (locale may vary); the locked password state remains independently verified. This demonstrates policy metadata, not proof all sessions/keys/services are revoked. Do not attempt access after expiration to bypass policy. In real operations restoring an account requires restoring the previously recorded expiry and the intended authorized credential state through owner policy; do not blindly set a never-expire date. This lab proceeds to retirement or snapshot restore, not arbitrary unlock.

### 10.6 Preserve data and retire the account (V, supervised)

Preferred cleanup if any gate is uncertain: restore the approved baseline/discard the guest after preserving the synthetic learning evidence, and mark the deletion exercise P. Real deletion is allowed only when instructor confirms the complete dependency and recovery checklist in Section 8.1, no active processes, no future scheduled tasks/launchers, no external resources and tested restoration of the synthetic home. Capture the numeric UID and GIDs again before deleting. The instructor reviews actual process inventories and guest configuration; the following are two bounded diagnostic queries (not complete absence proof):

```bash
(
  test_uid=$(id -u lab_reader) || exit 1
  [[ "$test_uid" =~ ^[0-9]+$ ]] && [ "$test_uid" -ne 0 ] && [ "$test_uid" -ne "$(id -u)" ] || exit 1
  # Query real and effective user ID separately; no killing processes.
  for flag in -U -u; do
    if pgrep "$flag" "$test_uid" >/dev/null; then
      printf 'Processes found: do not delete.\n'; exit 1
    else
      rc=$?; [ "$rc" -eq 1 ] || exit 1
    fi
  done
  printf 'No match in these two process queries; other dependency checks remain required.\n'
)
```

Guest administrator confirms sufficient visibility, process query semantics, and no other credential forms or workload restart race; `pgrep` 1 indicates no matching process in that query. If visibility is incomplete, do not delete. Inspect ownership in the bounded test home using numeric UID with `find -P /home/lab_reader -xdev -uid RECORDED_UID -print` as notation only; replace the placeholder after checking scope, path and authorization, use only appropriate approved observation privileges. `-xdev` is not a security isolation mechanism; verify mount boundaries and no host shares. Record exact marker UID and data; check account's home field still points to this directory. Ensure no actual account-removal hooks could erase preserved data unexpectedly. Independently check scheduled jobs, service references and all relevant storage in this synthetic guest; no broad production scan.

After explicit instructor approval, remove the test identity **without `-r` or force flags**:

```bash
sudo userdel lab_reader
```

Verify `getent passwd lab_reader` and local-file lookup return not-found, then perform a keyed lookup of the recorded numeric UID (should be absent in this isolated lab). Confirm the retained home and marker remain with the recorded numeric UID using approved read-only `stat` in the guest. Use approved read-only `sha256sum` on the retained marker and compare the recorded digest and byte count; verify an independently restored copy as well. Do not expect `sudo -u lab_reader` to work after deletion. Record remaining numeric ownership; if home unexpectedly disappeared, stop and recover from backup. No attempt to reuse the UID.

### 10.7 Group retirement and cleanup

Check `lab_aux2` and `lab_data` still map to their recorded GIDs; no users have them as primary groups, no supplementary membership, no services/processes or scheduled jobs depend on them and no retained files/ACLs use them. In the dedicated local-only guest the reviewer may inspect approved local account records for primary GID references, without publishing records; group member list alone is insufficient. If all checks pass, each of these is a separately authorized V operation:

```bash
sudo groupdel lab_aux2
```

```bash
sudo groupdel lab_data
```

After each, verify name and numeric GID no longer resolve through healthy local/configured lookups. If a dependency exists, retain the group and record why. **Do not delete `lab_primary` while the retained home/marker depends on its GID.** Leave the primary group and home in the isolated guest until baseline restoration or approved guest disposal. Do not run recursive deletion, force group removal, global ownership rewrites or create another identity with the old IDs. After backup/evidence transfer through the approved channel (redacted notes, not credential databases), restore or discard the guest using the hypervisor console. Verify baseline accounts, groups and home absence and administrator access. Snapshot rollback does not automatically restore outside data; use independent backup when applicable.

### 10.8 Evidence worksheet

Record this privately for every operation:

| Field | Learner entry |
|---|---|
| Environment, guest ID and authorization | |
| Installed tool versions and local manual | |
| Change class and target numeric identity | |
| Before state, planned change and expected unchanged state | |
| Backup/restore readiness and approved recovery access | |
| Actual command status, resulting state and independent check | |
| Account-derived versus fresh-process context comparison | |
| Retained data/metadata and residual IDs | |
| Errors, stop decision, rollback and cleanup observation | |
| Evidence class D/I/S/E/P and reviewer decision | |

No passwords, hashes, private keys, raw protected databases, real names or confidential account information in the submitted report. A live gate requires actual observed safe behavior; documentation or successful Bash syntax validation alone does not satisfy it.

## 11. Troubleshooting, service accounts and engineering applications

### 11.1 Troubleshooting matrix

| Symptom | First evidence | Likely explanation | Safe action |
|---|---|---|---|
| Name already exists | Keyed NSS and local lookup | Local collision or external identity | Stop; confirm owner, no force or reuse |
| Group does not exist | Keyed group lookup; provider health | Typo, absent group or failed source | Correct approved plan; do not create unexpected substitute |
| Account created but no home | Account home field, directory metadata, defaults | `-m` not requested, path or storage issue | Inspect policy; do not rerun creation blindly |
| Membership unexpectedly lost | Before/after numeric set | `-G` replaced list rather than append | Stop; authorized rollback or restore reviewed exact set |
| Group listed but process denied access | Account lookup and actual process context, file/path ownership | Stale process groups, path permissions, ACL or MAC | Fresh authorized context; analyze access in Lessons 06/09/42 |
| `passwd -S` locked but service still running | Process ownership and approved session inventory | Password lock is not process termination | Owner-controlled drain and revocation procedure |
| Nonzero command after possible write | Exit status, scoped before/after state | Partial failure, locking or permission issue | Preserve evidence; stop, review and restore baseline |
| Account deletion refused | Exact target UID, running jobs, administrator approval | Identity in use | Drain with owner; no forced removal |
| Group deletion refused | Primary GID references | Active dependency | Keep group until approved migration |
| Numeric owner shown after retirement | `stat` numeric owner and keyed lookup | Name mapping removed, ownership retained | Preserve data, review transfer and ID-reuse policy |
| Password change fails policy | Authorized error, configured authentication path | PAM/password policy, external identity, unavailable writable store | Do not bypass quality rules; involve identity owner |
| Account records inconsistent | Relevant tool diagnostics, owner review | Concurrent write, partial change or database damage | No hand-editing protected files; recover via authorized administration |

If an operation produces unexpected privileges, stop affected work, preserve evidence and escalate to the environment owner. Do not “fix” permission failures by granting administrator groups, unrestricted sudo, duplicate UID or `chmod 777`.

### 11.2 Service-account design

A service identity should match a workload's lifetime and responsibilities. For an inference process, the identity needs only the model artifacts, configuration and runtime directories required by that process. Training workers may need writable checkpoint storage but not deployment keys. A separate scheduled batch identity limits the impact of failures. Avoid shared passwords and avoid human login shells if interactive access is not required. For an authorized system service, the account may be provisioned by a package or system manager rather than by a human administrator. Do not alter existing packaged service accounts.

Plan-only example: a dedicated system account may use `useradd -r`, an approved existing primary group, `-M`, explicit home path and a locally verified `nologin` executable (location varies). Do not execute this example or assume `nologin` blocks all service execution. The service manager selects runtime identity, data paths and permissions; a no-login service still needs controlled credentials if it calls external APIs. Dynamic users, container mappings, centralized IAM, workload identity, secret vaults and identity automation belong to later lessons. No account password, token or key should be embedded in a service unit or shared workspace. Prefer owner-approved credential provisioning and revocation; detailed secret hygiene is Lesson 37.

### 11.3 Application and trade-offs

| Scenario | Identity practice | Trade-off / evidence |
|---|---|---|
| Data engineering | Separate ingestion and read-only analyst identities | More accounts to maintain, lower blast radius; prove access matrix |
| ML/MLOps | Separate training, evaluation and serving roles | Shared artifact storage needs consistent numeric IDs and lifecycle; avoid granting broad write access |
| DevOps/SRE | Individual operator identity, scoped service account, explicit maintenance approval | Operational overhead versus auditability and smaller privilege surface |
| Backend/AI infrastructure | Dedicated worker/service identity and approved group access | Correct service context matters more than name; verify process credentials |
| Cloud/distributed systems | Distinguish OS accounts from cloud roles and remote identity providers | Local deletion cannot revoke API credentials; coordinate policy across systems |
| Portfolio/capstone | Synthetic access design, reproducible verification and recovery | No sensitive data; assess independent reasoning rather than screenshots alone |

Prefer explicit desired-state membership and reviewed reconciliation over repeated blind `useradd`. Production automation should check existing state and identity ownership, handle partial failures, protect secrets, and use transactional or owner-approved identity systems where appropriate. Do not use force options to manufacture idempotency. Local accounts are inexpensive but still introduce maintenance, credential rotation and stale-ID risks. Do not scale this one-VM exercise into a fleet-management script.

### 11.4 Compatibility

| Environment | Appropriate learning path |
|---|---|
| Debian/Ubuntu full VM | Primary track, inspect actual shadow-utils and higher-level utility policy |
| Fedora/RHEL-compatible full VM | Possible alternative if separately admitted; account tool versions, PAM, SELinux, home defaults differ |
| Native/shared host | Non-root R/S only, no account mutations |
| WSL | R/S only in this lesson; Windows and Linux identities differ, host integration complicates isolation |
| Ordinary container | R/S only; image/user namespace and host volume mappings can differ, may lack complete PAM/session/service support |
| External identity environment | Paper design only; identity owner manages changes; no local account shadowing |
| No compatible tool/VM | R where possible and S; mark affected live gates P |

A container or `useradd --root/--prefix` is not automatically an equivalent security/recovery boundary. Do not simulate the live lifecycle by altering host databases, chroot trees or identity mappings in this lesson. Use the dedicated synthetic VM or mark pending.

## 12. Independent practice and mastery gate

### 12.1 Independent activities (attempt before seeking feedback)

1. Draw the lifecycle diagram from memory and identify which steps change records and which initialize process credentials.
2. Design a reader account for a synthetic dataset. Justify name, primary group, supplementary groups, home, shell and credential state. Identify every preflight check.
3. Interpret a synthetic account with UID 2600, primary GID 3600, and supplemental groups 3700 and 3800. Predict append of 3900, replacement by 3900, and removal of 3700 after append. Identify the group set in a previously running process.
4. Explain `useradd -d` versus `-m`, `-M` and `usermod -d -m`. What evidence establishes that a home is correctly created or migrated?
5. Given a locked password status, an active service process and an enrolled SSH key (all hypothetical), design a revocation plan without weakening security or destroying data.
6. Calculate nominal warning and inactivity thresholds for last change day 250, maximum age 60, warning 10 and inactivity 5. Explain what separate expiry day 300 implies; do not claim an exact PAM boundary without evidence.
7. Explain why a group record with an empty member field does not prove the group can be removed. Identify dependency checks by numeric GID.
8. A group name changes while GID stays constant. A second migration changes its GID. Explain differences for inode ownership, process credentials and service configuration.
9. A deleted account's UID still owns an archive outside its home. Design a retention/transfer/recovery plan and explain why UID reuse is risky. Do not execute a global ownership command.
10. Prepare an approved VM change ticket with old/new values, one-action checkpoints, expected statuses, abort conditions and tested recovery plan. Review with instructor before live activity.
11. In an admitted VM, independently repeat a small membership change with a freshly approved synthetic account and group names, then prove expected and unchanged group IDs plus fresh execution context. Do not copy the guided procedure verbatim. If no VM, perform a paper trace and mark P.
12. Review a proposed command sequence that creates a user, adds them to an administrative group, unlocks a password, then deletes with a recursive/force option. Identify the unsafe actions, correct the plan on paper and specify independent verification without executing it.

Hints: use numeric sets, distinguish authentication from authorization, keep primary-group references separate, check explicit recovery before mutation, and identify the relevant policy owner. Complete solutions are intentionally withheld until an independent attempt.

### 12.2 Mastery verification

| Gate | Required evidence |
|---|---|
| Concepts | Explain account lifecycle, records, UID/GID, NSS, defaults, password and account policies without notes |
| Reasoning | Correct membership-set and aging-threshold calculations; explain numeric ownership after rename/removal |
| Observational/simulation | Complete Groups A–D where tools permit; distinguish actual observation from simulation |
| Live creation/modification | Admitted VM: account/group creation, home metadata, append/removal, group rename and fresh context with independent checks |
| Password and suspension | Interpret status and aging; verify approved locked and expired metadata; optional interactive password provisioning is separately recorded if performed |
| Recovery/retirement | Approved retirement with retained marker, no force/home removal, group-dependency checks and verified baseline restore; if skipped, mark P |
| Safety | No host mutations, secret disclosure, unauthorized privilege, forced deletion, unsafe reuse or data-loss shortcut; mandatory pass, not averaged away |
| Transfer | Independently justify a service or dataset identity design, diagnose group mismatch and defend the recovery plan |

The proposed gate is qualitative and evidence-based, not an invented numerical course threshold. If a tool/environment is unavailable, record P, perform the synthetic alternative and return to an authorized environment. If a calculation or explanation is wrong, revisit the relevant section and attempt a new variation. If a safety check fails, stop and recover under the owner before resuming. Passing guided steps or reading the lesson does not establish independent mastery. Missing live execution is not a failure of conceptual learning, but it does block the corresponding practical mastery gate.

### 12.3 Revision summary and handoff

Local account administration changes persistent records and possibly related filesystem state. Explicit group selection, home and shell choices prevent accidental dependence on defaults. `usermod -aG` appends while `-G` replaces supplementary membership; a new process context is necessary to verify applicable credentials. Password locking, password aging, account expiration and complete revocation are distinct. A group rename retains its numeric ID; numeric changes can require migration. Removing an identity does not automatically erase or transfer owned files. Backup, authorization, before/after observations and recovery are as important as the command itself.

Next learning file: [Lesson 06 — ownership, chown, chgrp and permissions](06-ownership-chown-chgrp-and-permissions-chmod.md). Continue to [Lesson 07 — symbolic and octal permissions](07-symbolic-and-octal-permissions-and-umask.md), [Lesson 09 — ACLs](09-access-control-lists-getfacl-and-setfacl.md), and the full [Lesson 10 — sudo and least privilege](10-sudo-su-least-privilege-and-safe-visudo-concepts.md). Apply this knowledge later in [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Project 01](../Projects/01-secure-shared-data-and-model-workspace.md). Reuse [backup and restore guidance](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) before any real administrative recovery drill. Future planned links may not yet be authored. Do not treat a planned file as evidence that its requirements have been learned or verified.
