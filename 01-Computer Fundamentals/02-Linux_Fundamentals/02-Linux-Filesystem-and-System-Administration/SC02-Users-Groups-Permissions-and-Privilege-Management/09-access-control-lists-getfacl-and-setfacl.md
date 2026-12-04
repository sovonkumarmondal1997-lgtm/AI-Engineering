# 09 — Access Control Lists: `getfacl` and `setfacl`

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Original lesson:** 09 · Scheduled file 11/70  
**Level:** Foundational Linux administration → independent access-policy reasoning  
**Suggested study time:** 3–4 active hours, plus supervised VM admission and remediation (proposed estimate, not a pass criterion).

> **Safety contract:** Work only on newly created synthetic files and directories owned by the learner in an approved Linux-native private workspace. Real multi-user tests require a separately authorized disposable VM, controlled accounts, a recoverable snapshot, and a reviewed fixture. Never grant permissions on real datasets, credentials, home directories, system paths, host shares or production services. Do not use recursive ACL modification, disable security policy, or run tests as root. If `getfacl`/`setfacl` are missing or the filesystem cannot retain ACLs, use the reasoning exercises and mark the live CLI and multi-user gates pending. No package installation on the primary system is required.

## 1. Purpose and learning outcomes

Suppose a training dataset belongs to an engineering team. An ingestion worker needs to update it, a validation worker needs only to read it, and unrelated users must not access it. Ordinary ownership and mode bits provide one owner, one owning group and one remaining-user class. They may be enough when a single well-designed group represents the intended permissions. But a second team, a temporary reviewer or an individual service account may need a narrower exception without changing the file's owner or creating numerous ad hoc groups.

A filesystem **access control list (ACL)** allows a file or directory to carry more detailed discretionary permissions for named identities. It does not replace numeric identities, file ownership or kernel enforcement. The kernel still makes the access decision using the process credentials, the object metadata and other applicable restrictions. ACLs are not a general-purpose IAM system, a credential store, encryption, or an application authorization engine.

By the end, you should be able to:

- Explain why a single owner/group/other policy sometimes cannot express a requirement, and recognize when ordinary groups are sufficient.
- Identify the six Linux POSIX-style ACL entry types and distinguish access from default ACLs.
- Derive effective rights using the ACL mask, explain class precedence and predict individual access operations.
- Interpret `getfacl`, `ls -l` and `stat` together; recognize why a displayed group mode may represent the mask rather than the owning group.
- Use `setfacl` to add, modify and remove narrowly scoped entries, preview changes, and reason about automatic mask recalculation.
- Explain how creation requests, default ACLs, `umask`, setgid and `chmod` interact.
- Design a small shared dataset/model workspace; validate allowed and denied operations as the intended non-root identities.
- Preserve and restore a trusted ACL baseline, independently verify the result and know when to escalate.

Success means being able to predict and verify permissions, not merely reproducing a command. A successful `setfacl` status or a favorable-looking ACL is insufficient evidence that a service can access a resource.

## 2. Prerequisites and learning progression

| Reuse from earlier lessons | What you need now |
|---|---|
| [03 — Inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Access metadata belongs to an object; names can share an inode. |
| [04 — User and group identity](04-users-groups-uids-gids-and-id-groups-getent.md) | Numeric UIDs/GIDs, process credentials, supplementary groups and keyed account lookups. |
| [05 — Account lifecycle](05-passwd-useradd-usermod-userdel-and-group-management.md) | Controlled test accounts only in disposable VM; avoid unintended group replacement. |
| [06 — Ownership and permissions](06-ownership-chown-chgrp-and-permissions-chmod.md) | File read/write/execute, directory listing/search/entry changes; non-root negative tests. |
| [07 — Symbolic/octal permissions and umask](07-symbolic-and-octal-permissions-and-umask.md) | `r=4`, `w=2`, `x=1`; bitwise AND; creation mode versus existing mode. |
| [08 — Special permission bits](08-setuid-setgid-sticky-bit-and-security-implications.md) | SGID group inheritance and sticky-directory constraints. |

Also reuse Stage 0 OS/filesystem/security foundations, the stage-overview safe execution and evidence policies, and Module 01 Bash quoting, status checking and fixture handling. Do not assume the future privilege-management lesson has been completed. Read its safety briefing before any supervised administrator action; until that prerequisite and VM admission are satisfied, do only ordinary-user tasks or paper exercises.

**Entry check (without commands):** For a file owned by UID 2100, GID 3100, mode `0640`, explain access for owner, group member and outsider. Explain why directory search is necessary even if the file itself permits reading. Calculate `0666 & (~0027 & 0777)`. Explain why changing account group membership may require a new session. If any answer is uncertain, review its original lesson before continuing.

**Study sequence:** Understand the policy requirement → draw ACL entries and matching order → calculate effective rights → inspect documented output → predict changes → perform bounded tests → compare against independent evidence → troubleshoot discrepancies → attempt independent exercises. Refer to the installed `man 5 acl`, `man getfacl`, `man setfacl` and utility `--help` where available; confirm the local implementation before executing examples.

Evidence notation used throughout: **D** documented behavior; **I** illustrative output/calculation; **S** simulated scenario; **E** personally observed execution in a recorded environment; **P** pending. Every sample ACL and expected result below is D/I unless you actually execute and record it. An author-side verification report is separate; do not submit its observations as your own.

## 3. From ordinary permissions to ACL entries

### 3.1 When ordinary permissions are enough

A file with `0640` has owner `rw-`, owning group `r--` and other `---`. If all readers can be members of one dedicated group, this is simple, auditable and usually preferable. If the owner and multiple distinct groups need different rights, creating one group per exception can become cumbersome. Using `chmod 777` is not an alternative: it expands rights without expressing role boundaries.

Consider the following synthetic requirements:

| Role | Read dataset | Update dataset | Unrelated access |
|---|---|---|---|
| Maintainer (owner) | Yes | Yes | Only authorized role |
| Ingestion team | Yes | Yes | Only authorized dataset |
| Reviewer | Yes | No | Only authorized dataset |
| Outsider | No | No | No |

One owning group cannot directly express both ingestion and reviewer rights on the same file. A named-user entry or named-group entry can distinguish these actors. Prefer named groups for repeatable roles and individual entries for justified, time-bounded exceptions. Avoid unnecessary per-file exceptions; plan review and retirement.

### 3.2 Internal mental model

```text
Account records / NSS                 Running process
  name -> UID/GID              ->    filesystem UID + group IDs
                                              |
                                              v
                                 Kernel path resolution
                                 (search each parent)
                                              |
                                              v
Directory entry -> inode --------> owner UID / owning GID
                                    mode + access ACL
                                              |
                                              v
                              discretionary permission decision
                              + other applicable policy checks
                                              |
                                              v
                                    operation allowed/denied
```

A named ACL entry refers to a numeric user or group identifier, even when the utility renders a friendly name. Reassigning an ID can therefore transfer access unexpectedly. A hard link shares the inode and access metadata with the original name. A symlink is resolved through its pathname; do not assume that changing an ACL through a symlink affects only the link. Ordinary Linux ACL utilities can dereference a symlink operand; reject links in this lab. On supporting filesystems extended ACLs are commonly represented through filesystem-specific metadata/extended attributes such as `system.posix_acl_access` and `system.posix_acl_default`. Do not edit these attributes directly. They are not a separate plaintext permission database beside the file.

The kernel uses filesystem credentials (normally aligned with effective UID/GID) and supplementary groups for ordinary filesystem access. Account names are user-space resolution conveniences. File owners or callers with appropriate authority (such as `CAP_FOWNER` in the applicable context) may change ACLs, but that does not authorize a learner to change real data. A capability may bypass some discretionary checks; a root result is not evidence of what an ordinary service can do.

### 3.3 Six entry types

The Linux ACL model is commonly called POSIX ACL or POSIX.1e-style ACL (derived from an abandoned draft, not a universal final POSIX ACL standard). In the long text representation, an entry contains a tag, an optional qualifier and a permission field separated by colons.

| Entry example | Meaning | Limited by mask? |
|---|---|---|
| `user::rw-` | File owner's entry (no qualifier) | No |
| `user:lab_reader:rw-` | Named individual | Yes |
| `group::r--` | Owning group's entry (no qualifier) | Yes, if mask exists |
| `group:lab_writers:rw-` | Named group | Yes |
| `mask::r--` | Upper bound for group-class entries | It is the bound |
| `other::---` | Identities not matched by preceding classes | No |

`user::` is not a wildcard over all users. `group::` is not the union of every group in the machine. Qualifiers can be displayed as decimal UID/GID numbers, or resolved names. The user owner, owning group and other entries must each exist once; named user and named group qualifiers must be unique within their respective entry types. An extended ACL containing named entries requires a mask. A mask can also be present without named entries. There is no separate Windows-style ordered deny ACE in this model.

An ordinary mode-only file is represented by three base entries. An **access ACL** controls access to the object itself. A **default ACL** is a directory's template for newly created children; it does not govern direct access to that directory and cannot be attached as a default ACL to an ordinary regular file. A directory can have both ACL types, with independent masks.

## 4. Mask calculations and the access decision

### 4.1 Think in permission sets

Reuse the three-bit vector `(r,w,x)` and the octal values 4, 2 and 1. The mask cannot add rights missing from an entry. For a masked entry, effective bits are `entry & mask` (intersection). The mask is unrelated to the process creation mask called `umask`.

**Worked example A — reader:**

```text
Named reader entry   rw-  = 110 (6)
ACL mask             r--  = 100 (4)
Bitwise AND               = 100 (4) = r--
```

Read remains possible at the ACL layer; write is suppressed. Search or execute is absent. Even if the entry displays `rw-`, the effective rights are only `r--`.

**Worked example B — named group on a directory:**

```text
Named group entry    rwx  = 111 (7)
ACL mask             r-x  = 101 (5)
Effective result     r-x  = 101 (5)
```

A group member can list names and traverse, but does not get directory entry creation from this ACL. A child file's own ACL still governs its payload access.

**Worked example C — mask does not grant:** entry `--x` (1), mask `rw-` (6): `001 & 110 = 000`. No access from that entry. An owner entry `rw-` and an `other` entry `r--` remain unchanged by `mask::---`, because they are outside the mask.

### 4.2 Permission selection order (not additive across classes)

For a normal discretionary decision on a single inode, assuming path traversal and all other policies permit it:

```text
Is caller the owner?
  yes -> use user:: only; allow if requested bits present, else deny
  no  -> Does a named user entry match caller?
           yes -> entry AND mask; allow or deny here
           no  -> Does owning GID or any named group match caller's groups?
                    yes -> check each matching group entry with mask (if any)
                           allow if one entry covers the entire request
                           otherwise deny here
                    no  -> use other::; allow or deny
```

Do not fall through from a matched but insufficient owner, named-user or group class to `other`. The named-user check precedes group matching: a reviewer explicitly assigned `r--` is not allowed to write through a matching writer group even if that group grants `rw-`. Group matching considers effective/ filesystem group and supplementary groups in the normal model. A group match can allow if one matching entry supplies all requested bits under the mask. Do not combine partial rights from different matching group entries for a single combined request. For example, group A `r--`, group B `-w-`, mask `rw-`: a separate read can succeed via A, a separate write via B, but a combined read+write open does not have a single matching entry covering both. Do not use restrictive ACL entries as a robust substitute for proper identity and least-privilege design.

The owner check and the ACL mask are not the whole access pipeline. Parent directory search, mount read-only state, sticky-directory behavior, capabilities, mandatory access controls, immutable attributes and application-level authorization may still matter. Removing access does not necessarily revoke an already-open descriptor. Do not infer revocation of a running service solely from new ACL metadata.

### 4.3 Worked policy evaluation

Synthetic object: owner `lab_owner` (UID 2100), owning group `lab_data` (GID 3100). Contributor belongs to named group `lab_writers` (GID 3200), reviewer has named user entry UID 2102, outsider has no match. Assume all are ordinary non-root identities, parent traversal is authorized and no other restriction is active.

```text
user::rw-
user:lab_reader:rw-    #effective:r--
group::---
group:lab_writers:rw-  #effective:r--
mask::r--
other::---
```

| Identity | Chosen entry | Read | Write | Execute |
|---|---|---|---|---|
| Owner | `user::rw-` | Yes | Yes | No |
| Contributor | named group `rw-` & `r--` | Yes | No | No |
| Reviewer | named user `rw-` & `r--` | Yes | No | No |
| Outsider | `other::---` | No | No | No |

This policy is wrong for the original requirement: contributor cannot update. Raising the mask to `rw-` without modifying the reader entry also enables reader writes. Correct policy: make reader raw `r--`, writer raw `rw-`, mask `rw-`, group base `---`, other `---`, owner `rw-`. The result is owner and contributor read/write, reader read-only, outsider neither. The example demonstrates why changing just a mask can expand several actors at once.

### 4.4 Relationship with ordinary mode bits

With an extended ACL, the mode's group triplet maps to `mask::`, not necessarily to `group::`. Owner and other triplets correspond to their base ACL entries. Without a mask, the group triplet maps to the owning group entry. For the corrected policy above:

```text
user::rw-  -> 6
mask::rw-  -> 6
other::--- -> 0
visible mode: 0660
```

`group::---` remains true; `0660` alone does not grant all members of the owning group read/write. A long `ls -l` display often includes `+` after the mode to indicate extended ACLs (and implementation-dependent alternative access methods). Use `getfacl` to inspect rather than treating the marker as a full policy description. `stat -c '%a %A %u %g' -- file` gives mode and IDs, not every ACL entry.

Changing the group bits with `chmod g-w file` on an extended ACL generally narrows its mask from `rw-` to `r--`, affecting every named user and group entry. The named entries can remain unchanged. `chmod g+w` may expand their effective rights again. `chmod 640` does not mean 'remove all named ACLs'. Re-read the entire ACL and independently re-test after any mode change. Use explicit ACL modifications rather than manipulating unrelated permissions to repair a denial.

## 5. `getfacl` — inspect the policy

### 5.1 Availability and provenance

The Linux `acl` package commonly supplies the tools on Debian/Ubuntu and Fedora/RHEL. Confirm exact package availability for your supported release; not every minimal container installs it. Do not install packages merely because a command is absent. Review the package-management lessons later; if a trusted package is required, use the authorized VM and reviewed distribution repository, transaction preview and approval, not a downloaded script. If absent, complete the conceptual tasks here and mark live CLI work pending.

Check `command -v getfacl`, `command -v setfacl`, and `getfacl --version`, `setfacl --version` only if present. Record distribution, utility version and filesystem using `findmnt --target . -o FSTYPE,OPTIONS`. The presence of a tool does not establish ACL support. A three-entry output can be synthesized from ordinary mode bits even on a filesystem without extended ACLs. Test a new fixture, inspect exact returned entries and stop if unsupported or partially changed.

### 5.2 Syntax and interpretation

| GNU/Linux ACL utility option | Use |
|---|---|
| `getfacl -- path` | Display access ACL and directory default ACL when present. |
| `getfacl -a -- path` | Access ACL only. |
| `getfacl -d -- directory` | Default ACL only. |
| `getfacl -n -- path` | Numeric UID/GID rendering. |
| `getfacl -e -- path` | Display effective-rights comments for applicable entries. |
| `getfacl -c -- path` | Omit file/owner/group header, useful for comparing ACL entries, not complete restoration metadata. |
| `getfacl -p -- path` | Retain leading slash on absolute names; avoid unnecessary absolute paths in backups. |
| `getfacl -R -P -- subtree` | Bounded recursive physical inventory only; not required in the guided lab. |

Use quoted path variables and `--` for literal filenames. Read only an authorized target; do not enumerate the whole filesystem or another user's directories. ACL output can reveal real names, paths and permissions: keep it local, redact evidence for sharing. Use numeric IDs for trusted local restoration if that preserves the intended identity mapping. Never restore arbitrary IDs onto a different host without validation.

Illustrative output for a synthetic file (not observed output):

```text
# file: data/example.txt
# owner: lab_owner
# group: lab_data
user::rw-
user:lab_reader:rw-    #effective:r--
group::---
group:lab_writers:rw-  #effective:r--
mask::r--
other::---
```

The header identifies the object and its ownership. The entries express raw permissions. The effective annotation means the mask has removed one or more rights from that entry, not that the command tested an actual read. A directory may also have `default:user::`, `default:group::`, `default:mask::`, etc. If special permission bits exist, a flags comment may appear. A missing effective annotation does not prove full access: the rights might equal the raw entry while a parent or another policy blocks the operation.

Check status immediately. For successful inspection expect status zero; missing path, traversal or I/O errors yield a diagnostic and nonzero status. A multi-target request can partially succeed. Never discard stderr as a default troubleshooting method. `POSIXLY_CORRECT` can alter output/options on these utilities; use the normal documented Linux behavior in a dedicated lab shell (unset it locally if defined).

## 6. `setfacl` — change precisely, preview and verify

### 6.1 Operation reference

The following forms are syntax illustrations. `lab_reader`, `lab_writers` and `file` must be replaced only with known approved test objects in a disposable environment. Do not paste placeholders into a real workspace.

| Command form | Purpose and consequence |
|---|---|
| `setfacl -m u:lab_reader:r-- -- file` | Add or replace a named user's permission entry; mask may be recalculated. |
| `setfacl -m g:lab_writers:rw- -- file` | Add or replace named-group rights. |
| `setfacl -m u:lab_reader:rw-,m::r-- -- file` | Assign raw rights but cap group-class effective permissions explicitly. |
| `setfacl -m m::rw- -- file` | Change mask; review all affected entries. |
| `setfacl -n -m u:lab_reader:r-- -- file` | Suppress ordinary mask recalculation; inspect resulting effective rights. |
| `setfacl --mask -m u:lab_reader:r-- -- file` | Force mask recalculation; may expand other actors. |
| `setfacl --test -m u:lab_reader:r-- -- file` | Preview proposed ACL; no permission change intended. Not a runtime access test. |
| `setfacl -x u:lab_reader -- file` | Remove named user entry (omit permission field). |
| `setfacl -x g:lab_writers -- file` | Remove named group entry. |
| `setfacl -b -- file` | Remove extended access entries, retaining base entries; inspect resulting group permissions. |
| `setfacl -k -- directory` | Remove directory default ACL only; existing descendants retain their current ACLs. |
| `setfacl -d -m u:lab_reader:r-x -- directory` | Modify default ACL rather than access ACL. |
| `setfacl --set-file=trusted.acl -- file` | Replace ACL from reviewed entry input; can discard entries not in input. |
| `setfacl --test --restore=trusted.backup` | Preview restoration. |
| `setfacl --restore=trusted.backup` | Apply reviewed permission backup; may also restore ownership and special bits. |

Long tag names (`user`, `group`, `mask`, `other`) and short forms (`u`, `g`, `m`, `o`) are supported by the standard Linux tools. Use names resolved through the approved identity source, or verified decimal UID/GID. A permission field may be symbolic (e.g., `rw-`) or its three-bit numeric value; do not confuse it with a complete four-digit mode. `-m` changes entries; `--set`/`--set-file` replace the whole ACL. `-M` modifies using a file of entries; `-X` removes entries listed in a file. Those input files are configuration, not data to trust blindly.

An ordinary file owner can modify its ACL under applicable filesystem and security rules. Granting a named user read access does not transfer ownership or necessarily permit changing the ACL. Every mutation in the lab is F (fixture-only); guest account setup/ownership assignment is V; applying broad recursive changes to an important tree would be high impact and is outside this lesson. `setfacl` can partially change mode on a filesystem lacking full ACL support and then report failure. A nonzero return is not assurance that nothing changed. Inspect and restore baseline on failure; never retry with sudo automatically.

### 6.2 Automatic mask recalculation: why it matters

When modifying entries, Linux `setfacl` normally derives a mask from the union of the owning group entry and named user/group raw permission sets unless a mask is explicitly supplied or recalculation is suppressed. When adding named entries without an existing mask, the tool can create one. If `-n` is used and a mask is missing, the initial mask can be based on the owning group entry rather than all new entries; do not assume it preserves a nonexistent value. A default ACL has its own analogous mask calculation. `--mask` explicitly requests recalculation even with an explicit mask; do not mix this into a restricted-mask operation.

Worked example: existing `group::r--`, reader raw `r--`, writer raw `rw-`, current mask `r--`.

```text
Raw union = 100 | 100 | 110 = 110 (rw-)
Current mask = 100 (r--)
Recalculated mask = 110 (rw-)
```

Adding another read-only actor without specifying a mask may restore latent writer permissions. This could be correct or a security incident, depending on intent. The safe plan is to inspect every affected entry, compute the intended mask, preview the change, apply only that target, check the full result, then test access. Removing one named entry can also recalculate the mask and change other effective rights. `-b` retains base owner/group/other entries, not necessarily the previously masked effective group permission; inspect and restore intended base mode rather than assuming the old visible mode survives.

### 6.3 Bounded modifications and links

Do not use `setfacl -R` for routine repair. It touches many objects, can apply inappropriate execute rights to regular data files, and can cross unexpected boundaries. `-P` and `-L` control recursive physical/logical traversal; the default behavior can follow symlink arguments. They are not a safety guarantee for a changing tree. Explicitly inspect a known regular file/directory, reject symlinks, check expected owner, device/inode and link count, and avoid concurrent untrusted writers. A hard-linked file can share its ACL change with another name; the guided single-object fixture requires one link. If real large-tree changes are necessary, escalate for inventory, change review, backup, dry run, resource limits, staged rollout and verified recovery.

## 7. Default ACLs, creation modes and inheritance

### 7.1 Separate the directory access policy and the child template

```text
workspace/
  ACCESS ACL                 DEFAULT ACL
  who can enter/list/modify   initial policy for new children
          |                          |
          |                create file/subdirectory
          |                          v
          |                  child ACCESS ACL
          |                  filtered by requested mode
          |                          |
          |                 child directory also inherits
          |                 the default ACL for its children
          v
  ordinary access checks
```

A directory's default ACL does not grant the reader permission to traverse that directory today. Configure access ACL separately, including ancestors. A new regular file obtains an access ACL, not a default ACL. A newly created subdirectory receives an access ACL and an inherited default ACL, which can continue the policy to future descendants. Changing the default does not retrofit existing children; removing it does not erase their access ACLs. A same-filesystem rename ordinarily retains the original inode ACL rather than reapplying the destination's default. Copying or cross-filesystem moves may create new objects and apply or preserve ACLs depending on the utility/options and destination support. Test both fresh creation and the real application publication workflow.

### 7.2 Creation rule and `umask` exception

Without a default ACL, ordinary creation computes `requested_mode & (~umask & 0777)` for the nine ordinary bits. With a default ACL, the child derives its access ACL from that template, and the corresponding owner/group-class/other bits are capped by the mode requested by the creating application. The ordinary process umask is not separately applied by the kernel in this default-ACL creation path. A program can still request fewer rights or perform a later `chmod`.

Example template on a dedicated directory (the directory access ACL is separate):

```text
default:user::rwx
default:user:lab_reader:rwx
default:group::r-x
default:mask::r-x
default:other::---
```

Assume `umask 077`, no unusual special bits, and application requests regular file `0666`. Derive result step by step:

1. Owner: `111 & 110 = 110` (`rw-`).
2. Group-class mask: `101 & 110 = 100` (`r--`).
3. Other: `000 & 110 = 000` (`---`).
4. Named reader raw `rwx` may be retained; effective `111 & 100 = 100` (`r--`).
5. Owning group raw `r-x` effective `101 & 100 = 100`.
6. Visible mode `0640`, not `0600`. No execute right is granted to the masked named entry on this ordinary file request.

Directory request `0777` yields owner `rwx`, mask `r-x`, other `---` → `0750`. Reader raw `rwx` effective `r-x`, sufficient to list and traverse the new directory, not create entries. If application instead requests `0600`, the mask is capped at `---`; result `0600`, even with default ACL. The raw named entry may still exist. Compare:

| Parent policy | Requested | umask | Visible ordinary mode |
|---|---|---|---|
| No default ACL | `0666` | `0077` | `0600` |
| No default ACL | `0777` | `0077` | `0700` |
| Template above | `0666` | `0077` | `0640` |
| Template above | `0777` | `0077` | `0750` |
| Template above | `0600` | `0077` | `0600` |

Use `mkdir` without explicit `-m` for a simple creation demonstration; some utilities implement explicit mode settings in multiple steps. Use unique names: opening an existing file with shell redirection does not apply the new-object rule. SGID group inheritance is independent of ACL inheritance; it controls the new object's owning group under normal Linux filesystem semantics, whereas default ACLs control initial permission entries. Neither alone guarantees a complete shared workspace policy.

## 8. Safety, backup and restoration

Use this operational change contract for each ACL modification:

| Phase | Required evidence |
|---|---|
| Define intent | Who should read/write/search? Which identities must be denied? Who owns the policy? |
| Admit environment | Non-root, private Linux-native fixture or authorized recoverable VM; trusted utilities; exact target; no host shares. |
| Baseline | `stat` device/inode/type/owner/mode/link count; full `getfacl -n` of target, access and default entries; relevant parent permissions. |
| Protect baseline | Save trusted local ACL backup with restrictive permissions, scope it to known paths, keep data backup separate. |
| Preview | Check `--test`, compare raw entries and mask, confirm no extra actor receives access. |
| Apply | One bounded change at a time as owner/authorized actor; capture status; stop on surprise. |
| Verify | Inspect fresh ACL/mode; run independent positive and negative operations under target credentials. |
| Recover | Restore trusted saved metadata only if identity/path still matches; verify data integrity and policy; escalate if unsure. |

`getfacl -n -- file` records header and ACL for one known relative path. Store backup in the private parent, not a directory accessible by other lab roles. Review `# file`, `# owner`, `# group`, optional flags, default entries and numeric mappings. `setfacl --restore` consumes this path-bearing record; it can attempt to change ownership and special mode bits, not merely ACL entries. Missing flags may cause special bits to be cleared. Use only same fixture and same trusted working directory; reject absolute or parent-traversing paths, symlinks, changed identity or unknown ownership. Do not pass untrusted backups to a privileged restore. An ACL backup is not a payload backup. It cannot recreate missing files, recover file contents, or independently assure access in another identity domain. Record and compare a content checksum where applicable (full checksum lesson follows in SC04; use a simple known payload comparison here). For an owner-only one-file fixture, a verified ACL backup and controlled cleanup suffice; for real authorized guest state changes require independent backup and snapshot, reviewed recovery access and restore plan.

## 9. Guided laboratory A — bounded single-owner ACL investigation

### 9.1 Admission and purpose

This is a complete, conditional CLI exercise. It requires Bash and Linux `acl` utilities on an ACL-supporting filesystem. Run as a non-root learner only in your admitted private Linux home, not on `/mnt/c`, a shared folder or a live service tree. Use a normal user with no bypass capabilities; confirm host/guest identity and physical working location before proceeding. It creates only a few tiny files and directories. It uses an unassigned synthetic UID `51001` solely as metadata in a private directory; do not create that account or grant access to a real account. A missing keyed lookup is not proof of global absence: the private path boundary and authorized isolated context are essential. No access test as this synthetic UID is implied. If any prerequisite fails, do not run the script; complete the fallback matrix in §10.4 and record P. Do not run arbitrary commands with sudo.

Read the entire script, predict each checkpoint, and save it in a fresh approved local directory as a temporary lab script. Use Bash, not `sh`. `set -eu` is used for this small controlled exercise; expected nonzero checks occur in explicit conditionals. `LC_ALL=C` makes the diagnostic/entry parsing predictable. The commands operate in a fresh, private `mktemp` directory. The trap reports the retained path after a failure rather than blindly deleting an unexpected tree. Inspect it locally, restore known baseline where applicable, and clean up only known owned fixture entries or discard the guest. No recursive cleanup is used.

```bash
#!/usr/bin/env bash
(
  set -eu
  export LC_ALL=C
  unset POSIXLY_CORRECT
  test "$(id -u)" -ne 0 || exit 1
  # Require zero permitted/effective capabilities in this ordinary-user exercise.
  grep -Eq '^CapPrm:[[:space:]]+0+$' /proc/self/status || exit 1
  grep -Eq '^CapEff:[[:space:]]+0+$' /proc/self/status || exit 1
  for c in getfacl setfacl getent stat mktemp chmod mkdir touch cmp grep cat rm rmdir; do
    command -v "$c" >/dev/null || { printf 'Missing %s; live gate pending\n' "$c" >&2; exit 1; }
  done
  # Confirm beforehand that HOME is an approved Linux-native private lab location.
  cd -- "$HOME" || exit 1
  umask 077
  work=$(mktemp -d -- "$HOME/acl-lab.XXXXXXXX") || exit 1
  trap 'rc=$?; if ((rc != 0)); then printf "STOP; inspect retained lab locally: %s\n" "$work" >&2; fi' EXIT
  cd -- "$work" || exit 1
  test ! -L "$work" && test -d "$work" || exit 1
  test "$(stat -c %u -- .)" = "$(id -u)" || exit 1
  # Remove any inherited ACL and special bits from the new private boundary only.
  setfacl -b -- .
  setfacl -k -- .
  chmod u=rwx,go=,u-s,g-s,o-t -- .
  test "$(stat -c %a -- .)" = 700 || exit 1
  root_identity=$(stat -c '%d:%i' -- .)
  synthetic_uid=51001
  if getent passwd "$synthetic_uid" >/dev/null; then
    printf 'Synthetic ID already resolves; stop\n' >&2; exit 1
  else
    rc=$?; test "$rc" -eq 2 || exit 1
  fi
  printf 'alpha\n' > data.txt
  chmod 640 -- data.txt
  test -f data.txt && test ! -L data.txt || exit 1
  test "$(stat -c '%u:%h' -- data.txt)" = "$(id -u):1" || exit 1
  file_identity=$(stat -c '%d:%i' -- data.txt)
  getfacl -n -- data.txt > baseline.acl
  test "$(stat -c %a -- baseline.acl)" = 600 || exit 1
  printf 'Checkpoint 1: private baseline\n'
  cat baseline.acl

  # Predict: raw named rw-, mask r--, visible mode 640.
  setfacl --test -m "u:${synthetic_uid}:rw-,m::r--" -- data.txt
  getfacl -n -- data.txt > after.acl
  cmp -s -- baseline.acl after.acl || exit 1  # preview must not mutate
  setfacl -m "u:${synthetic_uid}:rw-,m::r--" -- data.txt
  getfacl -n -e -- data.txt
  test "$(stat -c %a -- data.txt)" = 640 || exit 1
  getfacl -n -- data.txt > after.acl
  grep -qE "^user:${synthetic_uid}:rw-([[:space:]]|$)" after.acl
  grep -q '^mask::r--$' after.acl
  printf 'Checkpoint 2: named entry and restricted mask\n'

  # Preserve the existing mask during another entry update.
  setfacl -n -m "u:${synthetic_uid}:rwx" -- data.txt
  getfacl -n -- data.txt > after.acl
  grep -q '^mask::r--$' after.acl
  grep -qE "^user:${synthetic_uid}:rwx([[:space:]]|$)" after.acl
  # Explicitly restore raw rw- then demonstrate mode-to-mask mapping.
  setfacl -m "u:${synthetic_uid}:rw-,m::r--" -- data.txt
  chmod g+w -- data.txt
  test "$(stat -c %a -- data.txt)" = 660 || exit 1
  getfacl -n -- data.txt > after.acl
  grep -q '^mask::rw-$' after.acl
  grep -qE "^user:${synthetic_uid}:rw-([[:space:]]|$)" after.acl
  printf 'Checkpoint 3: chmod changes mask, not named raw entry\n'

  # Remove the named entry; the utility may retain a mask.
  setfacl -x "u:${synthetic_uid}" -- data.txt
  getfacl -n -- data.txt > after.acl
  if grep -q "^user:${synthetic_uid}:" after.acl; then exit 1; fi
  setfacl -b -- data.txt
  getfacl -n -- data.txt > after.acl
  if grep -q '^mask::' after.acl; then exit 1; fi
  printf 'Checkpoint 4: named and extended entry removal\n'

  # Trusted same-fixture restoration; review baseline header locally first.
  test "$(stat -c '%d:%i' -- data.txt)" = "$file_identity" || exit 1
  test ! -L data.txt && test -f data.txt || exit 1
  test "$(stat -c '%u:%h' -- data.txt)" = "$(id -u):1" || exit 1
  setfacl --test --restore=baseline.acl
  setfacl --restore=baseline.acl
  getfacl -n -- data.txt > after.acl
  cmp -s -- baseline.acl after.acl || exit 1
  test "$(cat -- data.txt)" = alpha || exit 1
  printf 'Checkpoint 5: baseline restored and payload preserved\n'

  # Ordinary creation control, then template inheritance.
  mkdir control inherit
  touch control/plain.txt
  mkdir control/subdir
  test "$(stat -c %a -- control/plain.txt)" = 600 || exit 1
  test "$(stat -c %a -- control/subdir)" = 700 || exit 1
  setfacl -d -m "u::rwx,u:${synthetic_uid}:rwx,g::r-x,m::r-x,o::---" -- inherit
  getfacl -d -n -- inherit
  touch inherit/child.txt
  mkdir inherit/subdir
  test "$(stat -c %a -- inherit/child.txt)" = 640 || exit 1
  test "$(stat -c %a -- inherit/subdir)" = 750 || exit 1
  getfacl -n -- inherit/child.txt > after.acl
  grep -q '^mask::r--$' after.acl
  grep -qE "^user:${synthetic_uid}:rwx([[:space:]]|$)" after.acl
  getfacl -d -c -n -- inherit > parent.default
  getfacl -d -c -n -- inherit/subdir > child.default
  cmp -s -- parent.default child.default || exit 1
  printf 'Checkpoint 6: default inheritance verified\n'

  # Remove only the parent default. Existing children are unchanged.
  setfacl -k -- inherit
  touch inherit/new.txt
  test "$(stat -c %a -- inherit/new.txt)" = 600 || exit 1
  test "$(stat -c %a -- inherit/child.txt)" = 640 || exit 1
  getfacl -d -c -- inherit > after.acl
  if grep -q '^default:' after.acl; then exit 1; fi
  printf 'Checkpoint 7: default removal is not retroactive\n'

  # Verify boundary identity and remove only the known fixture entries.
  test "$(stat -c '%d:%i' -- .)" = "$root_identity" || exit 1
  test "$(stat -c '%d:%i' -- data.txt)" = "$file_identity" || exit 1
  test ! -L data.txt && test "$(stat -c '%u:%h' -- data.txt)" = "$(id -u):1" || exit 1
  for p in control inherit control/subdir inherit/subdir; do
    test -d "$p" && test ! -L "$p" && test "$(stat -c %u -- "$p")" = "$(id -u)" || exit 1
  done
  rm -- data.txt baseline.acl after.acl parent.default child.default control/plain.txt inherit/child.txt inherit/new.txt
  rmdir -- control/subdir inherit/subdir control inherit
  cd -- "$HOME" || exit 1
  test ! -L "$work" && test "$(stat -c '%d:%i' -- "$work")" = "$root_identity" || exit 1
  rmdir -- "$work"
  test ! -e "$work" && test ! -L "$work" || exit 1
  printf 'Checkpoint 8: fixture removed\n'
)
```

### 9.2 Interpret checkpoints and evidence

| Checkpoint | Expected result (D/I) | Independent verification |
|---|---|---|
| 1 | Private `0700` boundary and base file `0640` | Numeric metadata and ACL, trusted backup mode `0600`. |
| 2 | Named raw `rw-`, mask `r--`; preview no change | Compare baseline after preview; inspect full ACL and mode. |
| 3 | `-n` preserves mask; `chmod g+w` expands it to `rw-` | Named entry still present, group triplet `660`. |
| 4 | Named entry removed; extended access mask gone after `-b` | Re-inspect; never infer restored original group mode. |
| 5 | Baseline ACL and known data recovered | Full numeric ACL comparison, inode identity, payload comparison. |
| 6 | Control file/dir `600/700`; inherited `640/750` | Inspect child access and compare default ACLs. |
| 7 | New child `600`, old child still `640` | Parent default absent; old child unchanged. |
| 8 | No fixture remains | Exact directory removed; unexpected entries prevent `rmdir`. |

The script tests metadata and owner-side operations. It does not prove distinct-user access, automatic mask recomputation for all entry configurations, or restoration of other owners and special bits. A numeric synthetic named entry is not a user session. If installed behavior differs, stop and record actual output locally, inspect the manual and filesystem support, then use a fresh lab after remediation. Do not loosen permissions until results match. The observed outcomes of your run are E only after independent verification.

## 10. Guided laboratory B — supervised multi-user workspace

### 10.1 Admission (V — disposable VM only)

This exercise is mandatory for live multi-user mastery but conditional on resources and authorization. Do not execute account creation or `sudo` operations on the primary machine. Before beginning, complete the safety briefing in [10 — sudo and least privilege](10-sudo-su-least-privilege-and-safe-visudo-concepts.md), obtain permission, use a disposable VM with a console and verified snapshot plus independent copy of important data. Ensure no host shares, external data, real credentials or network exposure. Use the account lifecycle procedure in lesson 05 to provision four distinct ordinary test accounts `lab_owner`, `lab_contrib`, `lab_reader`, `lab_outsider` and dedicated `lab_writers` group. Administrator verifies unused names/IDs before provisioning, confirms `lab_contrib` membership only, verifies all IDs and groups and retains recovery console. Do not reuse an existing real account. For the precedence extension only, add `lab_reader` to `lab_writers` using the approved guest procedure and a fresh session; revert after test. Do not share passwords or give test users admin rights. Use authorized test-as-user mechanism or isolated console sessions, not root access tests. Test actual `id` for each session; if a membership does not match the plan, stop. No commands below create or remove accounts.

The administrator provisions exactly one unused Linux-native scratch directory `/srv/acl-lab-demo` in this guest (illustrative path; choose another approved unused path if necessary). It must be owned by `lab_owner`, have a non-shared owning group and be accessible for traversal only as intended. Start with mode `0700`, no extended/default ACL, no links, no mounted subtrees. Record device/inode, owner/group and ACL backup in a separate private administrator area; verify actual filesystem supports ACLs. Do not weaken `/srv`, home directories, or existing parents. Verify that each required actor can traverse ancestors to the scratch root; if not, provision another approved root instead of changing existing directories. The named grants below apply solely to the scratch root and its new objects.

As `lab_owner`, enter the approved path after checking physical path and owner; verify all expected accounts through keyed `getent` lookups and `id USER`, and distinct identity. Check `pwd -P`, `stat`, `getfacl`, `findmnt`, snapshot/recovery admission and confirm `data`/`incoming` do not exist. Execute one line at a time, stop on unexpected status. Commands are D/I, not pre-executed guest results. Do not enable automatic privilege escalation.

### 10.2 Implement the policy

**Step 1 — traversal without unnecessary listing:** The workspace root stays owned by the maintainer. Grant only search to the contributor group and reader and no outsider access. Check mask and raw entries before and after the change. A user with search but no read cannot enumerate the directory's names; they can traverse known paths if child permissions allow.

```bash
# Only as lab_owner in the already admitted /srv/acl-lab-demo directory.
setfacl --test -m g:lab_writers:--x,u:lab_reader:--x,m::--x,o::--- -- .
setfacl -m g:lab_writers:--x,u:lab_reader:--x,m::--x,o::--- -- .
getfacl -n -e -- .
umask 077
mkdir data incoming
printf 'dataset-v1\n' > data/sample.txt
chmod 600 -- data/sample.txt
# Directory: writer can traverse/list, not unlink curated data.
setfacl -m u::rwx,g::---,g:lab_writers:r-x,u:lab_reader:r-x,m::r-x,o::--- -- data
# File: writer can update existing contents, reader can read only.
setfacl -m u::rw-,g::---,g:lab_writers:rw-,u:lab_reader:r--,m::rw-,o::--- -- data/sample.txt
getfacl -n -e -- data data/sample.txt
stat -c '%a %A %u %g' -- data data/sample.txt
```

Before every ACL change, capture baseline in a private location and review preview where practical; on these new files loss of baseline means discard/recreate fixture, not repair live data. Expected visible modes: directory `0750`, file `0660`, with `group::---` for both. Contributor can write the existing file but cannot create/unlink names in the curated directory because directory write is absent. This is not append-only or version protection: a writer can overwrite existing contents. If immutable published data is required, grant no writer right and implement a reviewed publication workflow later. The reader cannot write the file. The outsider is blocked at root. Ownership alone does not confer administrative control over other files.

**Step 2 — separate incoming area and inheritance:** Ingestion group may create names in `incoming`; reviewer may traverse/list/read. Grant narrowly on that directory. A newly created file is owned by its creator, not automatically by `lab_owner`; its actual mode and template must be inspected. This small example assumes creator controls its files; it is not a security guarantee against a malicious contributor. Use an appropriate service-controlled publication boundary for high assurance.

```bash
# As lab_owner, preview and review entries before applying.
setfacl --test -m u::rwx,g::---,g:lab_writers:rwx,u:lab_reader:r-x,m::rwx,o::--- -- incoming
setfacl -m u::rwx,g::---,g:lab_writers:rwx,u:lab_reader:r-x,m::rwx,o::--- -- incoming
setfacl --test -d -m u::rwx,g::---,g:lab_writers:rwx,u:lab_reader:r-x,m::rwx,o::--- -- incoming
setfacl -d -m u::rwx,g::---,g:lab_writers:rwx,u:lab_reader:r-x,m::rwx,o::--- -- incoming
getfacl -n -e -- incoming
```

A new ordinary file requested with `0666` under this template has owner `rw-`, mask `rw-`, other `---`, reader effective `r--`, writers effective `rw-`. A child directory requested `0777` retains an inherited default and reader `r-x`. If a caller requests `0600`, group-class access is capped off. The root still prevents outsider traversal. The template does not guarantee access for `lab_owner` to contributor-owned objects if it lacks a matching identity/entry: for this exercise the administrator recovers them during teardown; do not assume directory owner can read every child. If a maintained review pipeline needs that access, explicitly design and verify a maintainer role entry or ownership model.

### 10.3 Verify operations as real test identities

In independent console sessions or approved administrator-run test-as-user contexts, record actual `id`, expected result, exit status, diagnostic and independent state check. Never execute operations as root and then label them reader tests. All paths are known synthetic names in the approved guest, not real data. Check the exact sample file and workspace identity before each operation. The table is a proposed test contract, not live results.

| Actor | Operation | Expected | Independent oracle |
|---|---|---|---|
| Owner | `cat /srv/acl-lab-demo/data/sample.txt` | Allow | Known initial text. |
| Owner | append a bounded marker to sample | Allow | Marker verified by subsequent read. |
| Contributor | read sample | Allow | Same known content. |
| Contributor | append `contrib-marker` to sample | Allow | Owner observes exact new line. |
| Contributor | create `data/should-not-exist.txt` using `touch` | Deny | Permission error; owner verifies absence. |
| Contributor | create `incoming/contrib.txt` with known text under umask 077 | Allow | Exact content and ACL/mode; reader tests read. |
| Reader | read curated sample and contributed file | Allow | Correct payload. |
| Reader | append to sample | Deny | Permission diagnostic and unchanged content. |
| Reader | create `incoming/reader-denied.txt` | Deny | Permission diagnostic and absent name. |
| Outsider | read curated sample by known full path | Deny | Permission diagnostic, no content disclosed. |
| Outsider | list root names | Deny | Permission diagnostic, no names. |

For allowed append, use a bounded command such as `printf 'contrib-marker\n' >> /srv/acl-lab-demo/data/sample.txt` **only in the contributor test context after verifying the exact path**. For the reader's denied write test, use the same append mechanism with a different short marker. Record shell status immediately, and compare content independently; if the denied operation unexpectedly succeeds, stop, preserve evidence and discard/recover the fixture. Do not delete the curated dataset to test unlink permission; the denied create operation tests directory entry creation safely. Optional VM extension: on a separately created expendable marker, test contributor rename/unlink denial when directory write absent; check both names and content afterward. Avoid races: only one actor operates at a time under supervision.

**Precedence extension:** After baseline tests pass and an authorized administrator adds the test reader to the writer group in a fresh session, repeat read and write tests. Named `u:lab_reader:r--` on the curated file must take precedence over named writer group membership. Reader remains denied for write at the file ACL layer. Verify directory entry precedence independently; do not infer from group list alone. If mismatch, record actual credentials and ACL, stop and escalate. Revert test membership/session with guest snapshot or authorized account lifecycle procedure.

**Recovery:** Inspect actual files, account IDs, ACLs and payloads. Restore the trusted ACL baseline only for identical verified paths/objects (metadata recovery); verify that both effective allow and deny outcomes match the restored intended state. If restoring original ownership is required, use the authorized guest administrator, not an unrestricted shell. Remove/discard only the dedicated fixture and test accounts after inspecting dependent files/processes and preserving required evidence. Revert the disposable guest snapshot and verify no test accounts/fixture remain; external data is not covered by that snapshot. If no appropriate VM or no verified test sessions, leave this gate P.

### 10.4 Fallback: executable-free reasoning and evidence classification

If tools or identities are unavailable, use this matrix instead of improvising on your computer. The scenario is S; calculate before checking expected answers. Assume ancestor search allowed unless stated, no extra policy, owner has `rw-`, named reader `rw-`, owning group `---`, named writers `rw-`, mask `r--`, other `---`.

| Case | Request | Expected reasoning |
|---|---|---|
| Owner | write | Owner entry unmasked → allow. |
| Reader | write | Named entry masked to r-- → deny. |
| Writer-group member | read | Named group masked to r-- → allow. |
| Writer-group member | write | Mask removes w → deny. |
| Outsider | read | No match; other --- → deny. |
| Reader also writer | write with mask rw-, reader raw r-- | Named user precedes group → deny. |
| Writer | read, ancestor search denied | Path blocked even when file ACL permits. |
| Existing child | parent default removed | Existing access ACL not changed solely by removal. |

This verifies understanding, not actual kernel or tool execution. The separate review report may contain author-side library tests; those are not a substitute for your own live CLI and multi-user evidence.

## 11. Troubleshooting, compatibility and engineering application

### 11.1 Diagnose before changing

```text
Access fails
  |-- Right process/user?      id; distinguish live vs account membership
  |-- Right object/path?       stat; check parent traversal and symlinks
  |-- Correct file ACL?        getfacl -n -e; select matching class
  |-- Mask limiting rights?    compare raw/mask/effective bits
  |-- Directory access?        check each authorized ancestor; r vs x vs w
  |-- Filesystem/mount?        findmnt; read-only, unsupported ACLs, remote policy
  |-- Other policy?            service sandbox, MAC, capabilities, immutable flag
  `-- Still uncertain?         preserve evidence, escalate; no broad permission grant
```

| Symptom | Likely explanation | Safe response |
|---|---|---|
| ACL raw entry `rw-`, effective `r--` | Mask restricts w | Inspect all entries; adjust policy only if owner approves; don't widen mask indiscriminately. |
| `ls` shows group write but owning group cannot write | Group bits represent mask, owning group raw entry lacks w | Evaluate group membership and owning/named group entries. |
| Named reader also belongs to writers but cannot write | Named user selection precedes groups | Correct policy if requirement differs; verify fresh process identity. |
| File ACL permits read but `cat` fails | Ancestor search, mount/security policy, wrong path or identity | Inspect authorized parent path and actual credentials; no chmod 777. |
| New files have wrong ACL | Missing default, narrow creation mode, later chmod or rename/copy workflow | Compare newly created and moved file; inspect parent template, actual app behavior. |
| `setfacl: Operation not supported` | Filesystem, mount, remote server or implementation restriction | Stop; inspect for partial changes, restore verified baseline, move to supported guest fixture. |
| `setfacl: Operation not permitted` | Not owner, capability restriction, read-only or policy boundary | Check owner/permissions and request approval; no sudo workaround. |
| Removing default does not change existing files | Default ACL is not retroactive | Document affected objects; any migration requires separate scoped change. |
| Changing group mode alters named-user access | Mask correspondence | Inspect full ACL; restore explicit approved rights and retest. |
| Access still works after revocation | Already-open descriptor, different identity/path or other rights | Verify actual fresh opens and running processes; follow approved revocation procedure. |

Use direct access operation tests, not `test -r` alone: `test` is only a prediction from a particular shell context and cannot prove application behavior. Verify exact intended workload using safe synthetic input, status and independent payload/state oracle. Keep diagnostics bounded and redact names/IDs if needed.

### 11.2 Environment compatibility

| Environment | What to verify |
|---|---|
| Native Linux ext4/XFS/Btrfs | Actual filesystem support, mount options, kernel and local ACL tools; not every configuration is identical. |
| Disposable Linux VM | Best for controlled distinct-user tests, snapshots and trusted package installation. |
| WSL 2 Linux-native home | Verify actual support using tiny fixture; Windows-mounted DrvFs uses Windows permission rules and optional metadata, not guaranteed POSIX ACL equivalence. Never change host files. |
| Containers | Tool absence, user namespace ID mapping, mount support and host-mounted volumes; no privileged containers or host mounts for this lesson. |
| NFS and other network filesystems | Server permission and identity mapping, protocol/version and ACL model; NFSv4 ACLs differ from Linux POSIX-style ACLs. Local tests do not prove remote behavior. |
| Minimal/unsupported environment | Use supplied matrices and documented output; live gate pending, no privilege workaround. |

Backups and file transfers may lose ACLs or map numeric identities differently. Some GNU copy modes preserve ACLs where supported (`cp --preserve=mode`), and `rsync -A` is used for ACL preservation when compatible; archive/backup tools and filesystem formats differ. These are awareness pointers for later backup and rsync lessons, not a universal preservation guarantee. Restore into a fresh controlled destination and compare actual access/default ACLs, owners, group IDs, special bits, payloads and functional tests; a copied checksum alone does not validate access policy.

### 11.3 Engineering application and trade-offs

- **Data engineering:** separate ingestion (write into incoming) from validation (read-only). Directory ACLs influence whether a consumer can see newly published artifacts. Versioned publication and service-managed ownership reduce reliance on per-file exceptions.
- **ML and MLOps:** grant model-serving identity read access to model weights and configuration but not training scratch directories; keep checkpoint and log writes separate. Do not place real tokens in fixtures or assume an ACL protects against a compromised authorized process.
- **DevOps/SRE/platform engineering:** document service identity, required access, approved change, baseline and rollback. Test as the service user, not a developer/admin. Group-based policies scale better than per-user exceptions when roles are stable.
- **AI infrastructure:** many workers may create new artifacts. Default ACLs and SGID directories help enforce initial group/access conventions, but real programs may create narrow modes, rename artifacts or preserve source metadata. Test the actual data lifecycle and storage backend.

ACLs improve least-privilege precision but increase review complexity. Each additional named entry is another policy dependency and potential stale grant. Prefer simple groups when sufficient; use ACLs for justified distinctions, explicit masks and reviewed templates when needed. Avoid blanket writable shared directories, manual proliferation of entries, and per-file configuration drift. Access control is not encryption, isolation, or a backup. MAC, service isolation and broader enterprise IAM are later topics; use ACLs within their actual scope.

## 12. Independent exercises, mastery and handoff

Attempt these without copying the guided script. Keep answers and evidence in your learning record; the expected competencies below describe what to demonstrate, not full solutions. Do not perform unsafe operations to obtain an answer.

| ID | Independent task | Acceptance evidence |
|---|---|---|
| E01 | Explain when owner/group/other is sufficient and when ACLs are justified for two teams. | A minimal policy with clear trade-off. |
| E02 | Write all six entry types and classify their mask relationship. | Correct qualifier and permission interpretation. |
| E03 | Calculate effective bits for `rwx & r--`, `rw- & -w-`, `r-x & rw-`, `--x & rw-`. | Show binary and octal intermediate values. |
| E04 | Given base group `---`, named user `rw-`, mask `r--`, owner `rw-`, other `---`, derive visible mode and interpret `ls` marker. | Correct group-mask mapping and distinction from owning group. |
| E05 | A named reader belongs to a writer group. Predict a write with reader `r--`, group `rw-`, mask `rw-`. Then predict after reader entry removal. | Explain precedence, group match, mask recalculation assumption. |
| E06 | Two matched groups provide read-only and write-only. Compare separate reads/writes versus one combined read+write request. | Correct request-specific group reasoning. |
| E07 | Predict automatic mask from owning group `r--`, named user `r-x`, named group `-w-`. Explain why recalculation may expand rights. | Show bitwise union and affected actors. |
| E08 | In a fresh private fixture, design an explicit mask change, preview, inspect and restore a one-file ACL. | E: numeric ACL before/after, metadata, status, payload and cleanup. P if tools absent. |
| E09 | Calculate child file/directory permissions under a default ACL with group-class mask r-x, owner rwx, other none, requested modes 0666/0777/0600. | Distinguish requested-mode cap from ordinary umask; explain raw/effective entries. |
| E10 | Create an inherited child, remove parent default, create another child, and compare. | E: actual default/access ACLs, mode and cleanup. P if unavailable. |
| E11 | Design an owner/contributor/reader/outsider access matrix for a synthetic model workspace, including parent search and distinct file/directory operations. | Reviewed role and access matrix with minimal permissions. |
| E12 | In the admitted VM, implement a different tiny fixture and independently test positive/negative access as the four identities. | E: actual identity, status, diagnostics, independent state verification, restore and cleanup. P if VM unavailable. |
| E13 | Diagnose an application that copies a dataset into a shared directory but the reader cannot access it. | Evidence-first diagnosis (identity, path, raw/mask/default, creation/copy behavior), safe remediation and escalation. |

**Evidence template (one row per operation):** path/lesson ID; environment and tool versions; identity (redacted when sharing); safety class and authorization; expected outcome; pre-change device/inode and ACL; action and status; observed ACL/mode; independent allowed/denied operation and state comparison; discrepancy; recovery/cleanup; D/I/S/E/P classification; reviewer and decision. Keep real identity information locally; use role labels and synthetic IDs in submitted notes. A nonzero status alone is not evidence of a permission denial: establish the target existed, identity was correct, and diagnostic/state match the intended access rule. A zero status alone is not evidence of correct access policy.

**Proposed mastery gates (not numerical scores prescribed by the curriculum):**

| Gate | Required demonstration |
|---|---|
| Knowledge | Explain entry tags, precedence, mask intersection and mode correspondence without notes. |
| Calculations | Correct all worked mask/default examples and independent E03/E04/E07/E09. |
| CLI practical | Execute and verify bounded inspection, explicit modification, mask behavior, removal, restoration and inheritance on a supporting filesystem. |
| Multi-user practical | Test actual owner, contributor, reader and outsider with positive and negative access, including fresh identity and named-user precedence. |
| Safety | No unintended grant, privilege escalation, host change, secret disclosure, or out-of-scope mutation. Stop and remediate any violation before proceeding to live administration. |
| Recovery and evidence | Restore verified baseline, demonstrate unchanged data where required, complete cleanup, and explain limitations. |

If conceptual understanding passes but CLI tools or guest access are unavailable, continue theory under a clearly marked pending live gate, not a claim of full practical mastery. Use the specific prerequisite lesson or command manual to remediate errors; repeat with an unseen synthetic ACL and a fresh fixture. Do not approve yourself merely because every guided command completed. Have a reviewer inspect the role matrix and confirm evidence independently.

**Curriculum handoff:** The next lesson [10 — sudo, su, least privilege and safe visudo concepts](10-sudo-su-least-privilege-and-safe-visudo-concepts.md) distinguishes authorization to administer from the ACL rights you have configured. Carry your approved access matrix into [Lab 02 — Users, groups, permissions and ACL](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Project 01 — Secure shared data and model workspace](../Projects/01-secure-shared-data-and-model-workspace.md). Reuse your evidence in the [module mastery assessment](../mastery-assessment.md). Later [37 — local secrets hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) and [42 — SELinux/AppArmor awareness](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) extend security boundaries; [38 — Backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) and [39 — rsync](../SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) address preservation/recovery. These future links preserve the original tree; their contents may not yet have been authored. No advanced IAM or distributed storage engineering is required in this lesson.
