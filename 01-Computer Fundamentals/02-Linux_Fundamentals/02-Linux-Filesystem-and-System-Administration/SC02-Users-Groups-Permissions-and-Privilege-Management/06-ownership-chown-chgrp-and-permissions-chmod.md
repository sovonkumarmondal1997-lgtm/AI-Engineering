# 06 — Linux File Ownership and Permissions: chown, chgrp and chmod

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Original lesson:** 06 · Scheduled file 08/70  
**Level:** Foundational Linux administration → controlled access-management practice  
**Suggested study time:** 3–4 active hours, plus remediation and optional VM admission (planning estimate).

> **Safety contract:** Inspect before modifying. All live examples that do not require privilege operate on newly created synthetic objects owned by the learner in a private, authorized Linux-native lab. Changing a file to another user is a separate, supervised disposable-VM exercise. Never change your primary account, system directories, existing shared data, real model artifacts, service secrets or host-mounted files for practice. Do not run the non-root exercise as root. Never use broad recursive ownership or permission changes as a troubleshooting shortcut.

## 1. Purpose and learning outcomes

A Linux engineer needs to control not just *where* an artifact is stored, but who can discover, read, alter, execute or remove it. A training dataset may be readable by a training worker but writable only by its publisher. A model server may read configuration without being permitted to replace it. An experiment directory may need to be writable by a contributor while remaining inaccessible to unrelated users.

Linux records ownership and mode metadata for filesystem objects. The kernel evaluates those attributes against the credentials of the process requesting an operation. This lesson connects the identity concepts learned in Lessons 04–05 to the inode and directory-entry model learned in SC01. It introduces safe changes and teaches why mode bits alone do not establish complete effective access.

After this lesson, you should independently be able to:

- Explain numeric owner and group identity, mode bits and their relationship to inodes.
- Decode a permission string and select the applicable permission class for a process.
- Distinguish reading, writing and executing regular files from listing, searching and modifying directories.
- Inspect a file, a directory, each ancestor and a symbolic link using `ls`, `stat`, `id`, `getent` and optional `namei`.
- Make bounded, authorized ownership, group and permission changes using `chown`, `chgrp` and `chmod`.
- Explain privilege requirements, symbolic-link target selection, hard-link effects and recursive-operation risks.
- Diagnose permission-related failures without weakening unrelated protections.
- Design a minimal shared engineering workspace; specify positive and negative access tests, rollback and evidence.

This is foundational discretionary access control (DAC), not enterprise IAM, advanced ACL administration, a production access-control certification or a guarantee of security.

## 2. Prerequisites, progression and laboratory admission

| Prior knowledge | What to retrieve |
|---|---|
| Stage 0 — filesystems, process management, security and virtualization | Inode metadata, process identity, isolation, backup and authorization |
| Stage 1 overview | Safe-command policy, lab admission, command register and evidence requirements |
| Module 01 | Quoting, relative and absolute paths, shell redirection, exit status, `ls`, `stat`, links, small Bash scripts |
| [SC01 Lesson 03](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Names, inodes, hard links, symbolic links and unlinking |
| [SC01 Lesson 11](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded searches by owner, mode and file type |
| [Lesson 04](04-users-groups-uids-gids-and-id-groups-getent.md) | UID/GID, effective and filesystem identities, NSS and supplementary groups |
| [Lesson 05](05-passwd-useradd-usermod-userdel-and-group-management.md) | Controlled test identities and group membership; safe retirement |
| [Lesson 10](10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Required privilege safety briefing before any elevated exercise; if not available, defer privileged work |

Before proceeding, explain why a username is not the same thing as its UID, why two hard-linked names identify one object, and why a changed account membership may not reach an existing process. If any answer is uncertain, revisit the prerequisite rather than memorizing new commands.

Study order: mental model → permission prediction → installed manual → guided experiment → independent variation → explanation and evidence. Reserve detailed octal and creation-mask calculations for Lesson 07; special bits for Lesson 08; extended ACLs for Lesson 09; policy-controlled elevation for Lesson 10; MAC diagnosis for SC09. Relative links to later lessons are planned curriculum paths and may not yet exist.

### 2.1 Evidence and authorization

Evidence classes: **D** documented behavior; **I** illustrative example, output or calculation; **S** simulated scenario; **E** actual observed execution in an identified environment; **P** pending live verification. Expected results below are I/D, not claims about your computer. A paper access matrix is S for real multi-user behavior.

| Class | Examples | Boundary |
|---|---|---|
| R — observation | `id`, `ls -ld`, `stat`, keyed `getent`, `namei -l` | Non-root, authorized paths; redact identifying metadata |
| F — fixture modification | `chmod` on your own new file; `chgrp` to an eligible current group; creating and unlinking synthetic names | Private newly created workspace, no host share, no real data, no privilege, bounded targets |
| V — guest administrative change | Transfer one synthetic file to a different test account, change its assigned group, test as other accounts | Explicitly authorized disposable VM, independent administrator console, snapshot and independent backup; instructor-reviewed commands |
| H — high impact, plan only | Recursive changes to a shared tree, ownership migration, production permission repair | Separate reviewed change and recovery plan; not a learner exercise |

Use Bash and GNU coreutils on a supported Linux distribution. `findmnt` and `namei` are commonly provided by util-linux, but availability varies. Verify with `command -v` and the installed manual/help before use. No package installation is needed for the main demonstration. If your environment cannot enforce ordinary Linux file permissions, use the conceptual tasks and mark practical mastery pending. A private directory is not a sandbox against malicious code or a privileged process.

## 3. Ownership, mode and the kernel access decision

### 3.1 Who owns a file?

A filesystem object has a numeric owning user (UID) and numeric owning group (GID), plus mode metadata. Names displayed by tools are resolved labels. If the account database no longer resolves an ID, a number may be shown. Renaming an account normally does not rewrite every inode; reusing an ID can accidentally give an unrelated identity access to existing files.

On an ordinary Linux filesystem, a newly created object's owner is normally the creating process's filesystem UID. Group selection depends on the process's filesystem GID, parent-directory group inheritance and filesystem/mount rules. Do not assume that an object's group is always its creator's primary group. Creation modes and umask are studied in Lesson 07.

```text
NSS account records             Running process credentials
name -> UID/GID                 filesystem UID, GID, supplementary groups
        |                                   |
        | label resolution                  | requested operation
        v                                   v
ls/stat display names         kernel pathname resolution and access checks
                                            |
                           +----------------+-----------------+
                           |                                  |
                   directory ancestors                target inode metadata
                   search permissions                 UID, GID, mode, ACL
                           |                                  |
                           +----------------+-----------------+
                                            |
                               additional policy and mount checks
                                            |
                                   allow or deny operation
```

This diagram is a conceptual dependency map, not an exact universal order of kernel hooks. Mount options, security modules, filesystem implementation, remote-server policy and capabilities can affect the result. Linux normally uses filesystem IDs, which ordinarily equal effective IDs, for access checks. Do not manually manipulate filesystem IDs in this lesson.

### 3.2 Three ordinary permission classes

For a traditional mode-only check with no overriding capabilities or extended ACL entries, Linux selects one class:

1. If the process filesystem UID equals the inode owner UID, use owner bits (`u`).
2. Otherwise, if the inode GID matches the process filesystem GID or a supplementary group, use group bits (`g`).
3. Otherwise, use other bits (`o`).

If the selected class lacks a needed permission, the check fails. There is no fallback to a more permissive class. Group membership does not combine all nine bits into a single entitlement. Extended ACLs modify this simplified selection model; Lesson 09 covers them.

Worked example (synthetic): inode UID 2101, GID 3200, mode `0640`. Process A UID 2101 selects `rw-`. Process B UID 2102, supplementary GID 3200 selects `r--`. Process C UID 2103 with no matching group selects `---`. Assuming ancestors permit search and no other restrictions, A may read/write, B may read, C may do neither. A cannot directly execute this file using the ordinary execute bits.

Counterexample: mode `0040` gives the owner no ordinary read bit, but the matching group read permission. The owner cannot use the group class to obtain read access simply by joining the group. An owner may be allowed to change mode separately; this does not mean the original read request succeeded.

### 3.3 Reading the display

```text
-rw-r-----  2  lab_owner  lab_data  128  <timestamp>  data.csv
|\__/\__/\__/  |     |         |       |
|  u   g   o   |     |         |       +-- apparent size (bytes here)
|              |     |         +---------- group label
|              |     +-------------------- owner label
|              +-------------------------- hard-link count
+----------------------------------------- file type (- means regular file)
```

`d` indicates a directory, `l` a symbolic link. The nine ordinary bits are three triplets. `s/S` and `t/T` represent special-bit combinations (Lesson 08); a trailing `+` on GNU `ls` can indicate alternate access mechanisms such as extended ACLs, while other markers may indicate security contexts. Do not treat the entire display as a literal nine-bit string without parsing it. The owner/group names are not proof that the account is currently active.

| Symbol | Meaning in a triplet | Numeric contribution |
|---|---|---:|
| `r` | Read/list | 4 |
| `w` | Write/modify entries | 2 |
| `x` | Execute/search | 1 |
| `-` | Bit not set | 0 |

A focused preview of Lesson 07: `rw-` = 4+2+0 = 6; `r--` = 4+0+0 = 4; `---` = 0, so `rw-r-----` is `640` (octal notation). Directory `rwxr-x---` = 7, 5, 0 → `750`. Numeric notation is a representation of bit groups, not a decimal access score. An optional leading zero is conventional; the special-mode digit and umask require separate reasoning.

## 4. File permissions versus directory permissions

| Bit | Regular file | Directory |
|---|---|---|
| r | Read bytes | Enumerate entry names |
| w | Modify/truncate bytes (subject to open mode and policy) | Modify directory entries; ordinarily also needs x to create/remove/rename |
| x | Request direct execution, subject to format/interpreter/mount/policy | Search/traverse; resolve known child names |

Directories are containers of name-to-object associations. A process needs search permission on the relevant ancestor directories along the resolved pathname, even when the target file is readable. Directory read and search are different capabilities. For example, if an owner has only `r` on a directory, a simple listing of names may succeed but looking up metadata of a child fails. If the owner has only `x`, the owner can resolve a known child but cannot enumerate the directory. Search alone is not a confidentiality guarantee if filenames are guessable.

### 4.1 Worked path-resolution example

```text
/workspace             0750   publisher:team
  datasets/            0750   publisher:team
    training.csv       0640   publisher:team
```

Assume the caller is a member of `team`, not the owner, and all earlier ancestors allow search. It has `r-x` on the two directories, so it can list them and resolve the known file. It has `r--` on the file and can read it but not rewrite bytes. Removing the filename is denied because the containing directory lacks group write permission. If `datasets/` becomes `0770`, the member may be able to remove or replace the entry even though the file remains `0640`. To protect published artifacts, control parent-directory write permission as well as file mode.

### 4.2 Opening, deleting and renaming are different operations

- Opening a regular file for reading requires applicable read access and pathname traversal.
- Opening an existing file for writing requires applicable write access and traversal. Directory write is not normally needed just to modify existing bytes.
- Creating a new name requires write and search on its parent. Renaming requires suitable access to both source and destination parent directories, plus other restrictions.
- Ordinary unlinking is an operation on the containing directory. A file with mode `0400` can still be unlinked by a process with suitable directory permissions. The sticky bit, immutable/append-only attributes, MAC, read-only mounts and filesystem/server policy may prohibit it.
- Already open file descriptors can retain access after mode or ownership changes on ordinary local filesystems. Changing metadata is not a universal immediate revocation mechanism; NFS and other remote filesystems may behave differently.

The execute bit does not make arbitrary bytes a valid program. A direct executable may need a usable format/interpreter, libraries and a compatible mount. A readable shell script may still be interpreted explicitly by a shell even if its own execute bit is unset. Do not use script execute bits as a substitute for confidentiality or sandboxing.

## 5. Safe ownership and permission inspection

The following are command patterns, not a script to paste against arbitrary system paths. `FILE`, `DIR`, `USER` and `GROUP` are explanatory placeholders. Substitute only an authorized fixture target. Use `--` where supported to prevent a filename beginning with `-` from being interpreted as an option. Quote paths, especially those containing spaces.

| Command | What to inspect | Important caveat |
|---|---|---|
| `id` / `id -G` | Current process identity and groups | Account lookup is not the same as current process credentials |
| `ls -ld -- DIR` | The directory entry itself | Without `-d`, the tool may list contents rather than directory metadata |
| `ls -ln -- FILE` | Numeric IDs and mode | Avoids relying on name resolution |
| `stat -c '%F %a %A %u %g %d %i %h' -- FILE` | Type, octal/symbolic mode, IDs, filesystem device, inode, links | GNU format; ordinary `stat` reports the link itself by default |
| `stat -L -c '%a %u %g' -- LINK` | Referent metadata | Follows symlink; only use for a known authorized link |
| `getent passwd USER` / `getent group GROUP` | Keyed name-service records | Inspect only approved records locally; do not disclose account information |
| `namei -l -- FILE` | Each resolved path component and metadata | Optional util-linux tool; a permission diagnosis aid, not a complete policy evaluator |
| `findmnt --target FILE` | Filesystem/mount containing path | Does not prove permission or ownership semantics |

GNU `stat -c '%U %G'` prints resolved names; `%u %g` prints numeric IDs. Use both when debugging. Compare `(device, inode)` for hard-linked objects, not inode number alone. A symlink target and the symlink itself have different identities. `ls`, `stat` and `namei` may expose confidential path metadata; retain only redacted evidence. `test -r`, `-w`, `-x` is a useful hint in the current process context, but not proof that a future open or an operation by another process will succeed. Perform the actual authorized operation on a disposable copy.

## 6. chown — changing ownership

### 6.1 Syntax and meaning (GNU)

| Form (illustrative) | Intended effect |
|---|---|
| `chown OWNER -- FILE` | Change owner; retain group |
| `chown OWNER:GROUP -- FILE` | Set both IDs |
| `chown :GROUP -- FILE` | Change group only |
| `chown OWNER: -- FILE` | Set owner and the named owner's login group; not merely the owner |
| `chown --reference=REF -- FILE` | Copy ownership metadata from an approved reference; does not copy mode or contents |
| `chown --from=OLD:OLDGROUP NEW:NEWGROUP -- FILE` | Restrict change to a matching prior owner/group; skipped targets still require verification |
| `chown -h OWNER:GROUP -- LINK` | Request change to link metadata instead of referent on supported systems |

Names or numeric IDs may be accepted; GNU permits `+NUMBER` to force numeric interpretation. Prefer explicit verified names or numeric identities with an unambiguous syntax supported locally. Do not use a trailing colon by accident. A successful exit status means the command completed according to its rules, not that all intended objects necessarily changed (`--from` may skip a nonmatching object). Check each selected object afterward. With multiple operands, earlier changes can succeed before a later error; there is no automatic transaction rollback.

### 6.2 Privilege and side effects

Transferring ownership to a different UID normally requires appropriate privilege such as `CAP_CHOWN` in the relevant context. An ordinary owner may request a change of group to an eligible current group (subject to filesystem and policy). Ownership is metadata; it is not moving a file, copying it, authenticating a user or granting a login. Ownership changes may clear special execution bits and file capabilities, so record and verify relevant security metadata. Do not assume changing ownership back recreates that metadata.

This lesson does not teach granting capabilities, editing sudoers, changing system-owned files or adding new administrator roles. Real cross-user transfers require the separate VM procedure in Section 10. Do not run `sudo chown` merely because an ordinary command failed; diagnose the boundary and obtain authority first.

## 7. chgrp — changing group ownership

`chgrp GROUP -- FILE` requests a group ownership change, leaving the owning UID alone. `chgrp --reference=REF -- FILE` copies the reference group's ID. `-h` selects link metadata on supporting systems; without it, a nonrecursive operation on a symlink normally acts on its referent. `-v` reports processed targets, `-c` reports changes. Avoid quiet flags while learning because errors are evidence.

An unprivileged owner may ordinarily select a group in the current process's eligible group set. Use `id -G` before choosing a group. A new group membership recorded in NSS may not be in your current credentials. Do not change accounts just to make this lab work. If there is only one eligible group, verifying a no-op assignment is legitimate but does not demonstrate a group transition. The guided experiment records which case occurred.

Example: `dataset.csv` initially has UID 2101, GID 3100, mode 0640. Assigning GID 3200 changes which non-owner processes match the group class; the mode itself is still 0640 for an ordinary file without additional side effects. A member of 3100 may lose read access and a member of 3200 may gain it. Check both cases after an authorized change. Do not assume a group assignment propagates to children or future files; inheritance is covered later.

## 8. chmod — changing mode safely

### 8.1 Symbolic and numeric commands

| Example (single approved regular file) | Intent |
|---|---|
| `chmod u=rw,g=r,o= -- FILE` | Set owner read/write, group read, others none |
| `chmod g+w -- FILE` | Add group write without replacing other ordinary bits |
| `chmod o-rwx -- FILE` | Remove all ordinary other bits |
| `chmod u+x -- FILE` | Add owner execute after checking the file's purpose |
| `chmod 640 -- FILE` | Set ordinary permission triplets to `rw-r-----` |
| `chmod 750 -- DIR` | Set ordinary triplets to `rwxr-x---`; inspect special bits separately |
| `chmod --reference=REF -- FILE` | Request reference mode; review object type and policy first |

Symbolic clauses use classes `u,g,o,a`, operators `+,-,=` and permission letters. Multiple clauses use commas, not separate whitespace-delimited operands. Uppercase `X` adds search/execute on directories or files that already have an execute bit for some class; it is not a way to decide whether a file is a legitimate executable. When no class is specified, umask can affect the symbolic operation; always specify the class in beginner commands. Lesson 07 teaches full mode calculations. GNU may preserve directory setuid/setgid bits under ordinary numeric assignments; do not assume `750` necessarily yields exactly `0750`. Explicitly inspect special bits. In the new private fixture below we intentionally use `00700` and `00750` to clear inherited special bits; this is not a general recipe for existing shared directories.

Changing mode generally requires ownership or authorized privilege such as `CAP_FOWNER`. A process that merely has write access to a file is not thereby entitled to change its mode. With extended ACLs, chmod may affect ACL entries/mask; changing mode back need not restore the exact prior ACL. Do not use a mode-only backup for a real ACL-bearing tree. Modes do not grant capabilities or override mandatory policy or a read-only mount.

### 8.2 Why broad or recursive changes are dangerous

`-R` requests changes throughout a hierarchy. It can modify far more objects than intended, including configuration, writable executables, secrets and other people's files. A single mode cannot represent both directories that need traversal and data files that do not need execution. An interrupted traversal can leave partially modified state. Recursive operations can cross mount boundaries and affect other names of hard-linked objects. A recursive flag is not an atomic migration or backup.

GNU traversal options `-P`, `-H` and `-L` (when supported) respectively avoid traversing symlinks, traverse a command-line symlink to a directory, or traverse encountered directory symlinks. Traversal and dereferencing an individual symlink are separate questions; options and defaults are version-sensitive. `chown`/`chgrp` provide `-h` to change the link object; for ordinary GNU `chmod`, a command-line symlink normally selects its referent, and ordinary Linux symlink mode is not an access-control knob. Default recursive GNU chmod normally skips encountered symlinks; do not depend on this to make arbitrary bulk changes safe. `--preserve-root` is only a limited guard, not a safe scope boundary. Inspect installed documentation; do not combine elevated mutation and an untrusted writable tree, where path substitution or link races may occur.

A professional change plan first inventories a bounded, authorized tree (use the read-only `find` techniques in SC01), identifies object types, links, mount boundaries and intended owners; then obtains a backup of content **and** relevant metadata, approves the precise change list, executes a bounded change, and verifies access and rollback. This lesson intentionally provides no executable recursive mutation command. A blanket `chmod 777` grants ordinary read/write/execute to all classes; it is usually excessive and may allow modification/deletion of shared names. It may not solve ACL/MAC/mount or process-identity failures. Never use it as a diagnostic shortcut.

## 9. Guided non-root practical investigation

### 9.1 Admission and method

Use a new Bash script in an admitted lab. Confirm your physical `$HOME` is Linux-native, writable by you, not a host share, and under your control. Do not run this on a shared/untrusted workspace. Review `findmnt --target "$HOME"` if available, `id` and utility help before starting. Use only a normal user without DAC-bypass capabilities; if this is not established, do not use the results as denial evidence. No accounts, packages, host permissions or system configuration will be modified. The fixture is tiny (one initially six-byte data file, a short temporary removal-test file and a few names). A failed assertion stops the exercise; the script reports the private location and attempts to restore traversal to its own test directory so you can inspect it. Do not escalate or delete an unknown path. If the host uses default ACLs, inherited policy or non-POSIX semantics that invalidate predictions, stop and record the difference rather than weakening the environment.

Save the following as a new script `permission-lab.sh` in your own private workspace; run with `bash permission-lab.sh` only after reading it. `set -euo pipefail` catches many unexpected failures; expected failures are placed in explicit conditional branches, and independent assertions check outcomes. The functions report named pass groups, not learner mastery. The script intentionally performs no different-UID ownership change.

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
pass() { printf 'PASS: %s\n' "$1"; }
expect_denied() {
    local label=$1 output rc; shift
    if output=$("$@" 2>&1); then
        fail "$label unexpectedly succeeded"
    else
        rc=$?
        [[ $output == *'Permission denied'* ]] || fail "$label failed for another reason: $output"
        printf 'Verified permission denial: %s (status %s)\n' "$label" "$rc"
    fi
}
for cmd in id stat chmod chgrp chown mktemp mkdir ls cat ln readlink unlink rmdir pwd; do
    command -v "$cmd" >/dev/null || fail "missing $cmd"
done
uid=$(id -u); gid=$(id -g)
[[ $uid != 0 && $(id -ur) == "$uid" ]] || fail 'ordinary non-root identity required'
cd -- "$HOME" || fail 'home inaccessible'
home=$(pwd -P)
[[ $home != / && -O . ]] || fail 'unapproved home'
umask 077
lab=$(mktemp -d -- "$home/linux-mode-lab.XXXXXXXX") || fail 'fixture creation'
[[ -d $lab && ! -L $lab && -O $lab ]] || fail 'fixture identity'
chmod 00700 -- "$lab"
[[ $(stat -c %a -- "$lab") == 700 ]] || fail 'private mode mismatch'
cd -- "$lab"
[[ $(pwd -P) == "$lab" ]] || fail 'unexpected physical path'
labkey=$(stat -c '%d:%i' -- .)
mkdir -- data
chmod 00700 -- data
[[ -d data && ! -L data && -O data ]] || fail 'data identity'
datakey=$(stat -c '%d:%i' -- data)
# Only recover traversal of the exact original directory on an unexpected exit.
trap 'rc=$?; if ((rc != 0)); then
  if [[ $(pwd -P) == "$lab" && $(stat -c "%d:%i" -- .) == "$labkey" && -d data && ! -L data && -O data && $(stat -c "%d:%i" -- data) == "$datakey" ]]; then
    chmod 00700 -- data || true
  fi
  printf "Lab stopped; inspect retained fixture locally: %s\n" "$lab" >&2
fi' EXIT
printf 'alpha\n' > data/a.txt
[[ -f data/a.txt && ! -L data/a.txt && -O data/a.txt ]] || fail 'file identity'
[[ $(stat -c %h -- data/a.txt) == 1 ]] || fail 'unexpected links'
filekey=$(stat -c '%d:%i' -- data/a.txt)
base=$(stat -c '%a:%u:%g' -- data/a.txt)
[[ $(stat -c %s -- data/a.txt) == 6 ]] || fail 'payload size'
pass '1. admitted fixture and baseline'

# Group 2: mode assignment and group-only modification.
chmod u=rw,g=r,o= -- data/a.txt
[[ $(stat -c %a -- data/a.txt) == 640 ]] || fail 'expected 640'
chmod g+w -- data/a.txt
[[ $(stat -c %a -- data/a.txt) == 660 ]] || fail 'expected 660'
chmod g-w -- data/a.txt
[[ $(stat -c %a -- data/a.txt) == 640 ]] || fail 'expected 640 again'
chmod 00750 -- data
[[ $(stat -c %a -- data) == 750 ]] || fail 'expected directory 750'
ls -ld -- data
stat -c '%F %a %A %u %g' -- data/a.txt
pass '2. symbolic and directory mode verification'

# Group 3: eligible group change; true change if possible.
oldgid=$(stat -c %g -- data/a.txt)
oldowner=$(stat -c %u -- data/a.txt)
chosen=$gid
for candidate in $(id -G); do
    if [[ $candidate != "$oldgid" ]]; then chosen=$candidate; break; fi
done
chgrp -- "+$chosen" data/a.txt
[[ $(stat -c '%u:%g' -- data/a.txt) == "$oldowner:$chosen" ]] || fail 'group result'
[[ $(stat -c %a -- data/a.txt) == 640 ]] || fail 'mode unexpectedly changed'
if [[ $chosen == "$oldgid" ]]; then
    printf 'No distinct eligible group; assignment only, not a transition.\n'
else
    printf 'Distinct eligible group transition verified.\n'
fi
# GNU chown group-only form; no transfer to another UID.
chown -- ":+$gid" data/a.txt
[[ $(stat -c '%u:%g' -- data/a.txt) == "$oldowner:$gid" ]] || fail 'group-only chown'
pass '3. group-only ownership changes'

# Group 4: regular-file read, write and execute-bit metadata.
chmod 0400 -- data/a.txt
[[ $(cat -- data/a.txt) == alpha ]] || fail 'read-only payload'
expect_denied 'append to read-only file' bash -c 'printf "extra\n" >> "$1"' bash data/a.txt
[[ $(stat -c %s -- data/a.txt) == 6 ]] || fail 'unexpected append'
chmod 0600 -- data/a.txt
printf 'beta\n' >> data/a.txt
[[ $(stat -c %s -- data/a.txt) == 11 ]] || fail 'write did not occur'
chmod u+x -- data/a.txt
[[ $(stat -c %a -- data/a.txt) == 700 ]] || fail 'execute-bit metadata'
chmod u-x -- data/a.txt
[[ $(stat -c %a -- data/a.txt) == 600 ]] || fail 'execute-bit removal'
# Never execute this data file.
pass '4. actual read and write, execute-bit inspection'

# Group 5: directory listing versus search (owner tests).
chmod 00400 -- data
[[ $(ls -1 --color=never --indicator-style=none -- data) == a.txt ]] || fail 'name listing'
expect_denied 'known child metadata without directory search' stat -- data/a.txt
expect_denied 'known child read without directory search' cat -- data/a.txt
chmod 00100 -- data
[[ $(cat -- data/a.txt) == $'alpha\nbeta' ]] || fail 'known name read with search'
expect_denied 'directory enumeration without read' ls -1 --color=never --indicator-style=none -- data
chmod 00700 -- data
pass '5. directory read versus search'

# Group 6: write plus search required for entry changes.
chmod 00200 -- data
expect_denied 'creation without directory search' bash -c 'printf x > "$1"' bash data/new.txt
chmod 00500 -- data
expect_denied 'creation without directory write' bash -c 'printf x > "$1"' bash data/new.txt
chmod 00300 -- data
printf 'synthetic\n' > data/remove-me.txt
chmod 0400 -- data/remove-me.txt
[[ $(stat -c %a -- data/remove-me.txt) == 400 ]] || fail 'unlink fixture mode'
unlink -- data/remove-me.txt
[[ ! -e data/remove-me.txt && ! -L data/remove-me.txt ]] || fail 'unlink not verified'
chmod 00700 -- data
[[ ! -e data/new.txt && ! -L data/new.txt ]] || fail 'unexpected file creation'
pass '6. parent-directory entry changes and read-only file unlink'

# Group 7: hard-link and symlink semantics, wholly inside this fixture.
ln -- data/a.txt data/hard.txt
ln -s -- a.txt data/sym.txt
[[ $(stat -c '%d:%i' -- data/a.txt) == $(stat -c '%d:%i' -- data/hard.txt) ]] || fail 'hard identity'
[[ -L data/sym.txt && $(readlink -- data/sym.txt) == a.txt ]] || fail 'symlink target'
linkkey=$(stat -c '%d:%i' -- data/sym.txt)
chmod 0640 -- data/hard.txt
[[ $(stat -c %a -- data/a.txt) == 640 ]] || fail 'hard-linked metadata'
# Intentionally demonstrate a command-line symlink dereference on a known fixture.
chmod 0600 -- data/sym.txt
[[ $(stat -L -c %a -- data/sym.txt) == 600 && $(stat -c %a -- data/a.txt) == 600 ]] || fail 'referent mode'
refgid=$(stat -c %g -- data/a.txt)
linkgid=$(stat -c %g -- data/sym.txt)
chgrp -h -- "+$chosen" data/sym.txt
if [[ $linkgid == "$chosen" ]]; then
    printf 'Link group assignment was a no-op.\n'
else
    printf 'Distinct link group transition verified.\n'
fi
[[ $(stat -c %g -- data/sym.txt) == "$chosen" && $(stat -c %g -- data/a.txt) == "$refgid" ]] || fail 'link-only group change'
pass '7. hard-link metadata and explicit symlink handling'

# Group 8: restore initial file metadata, verify bounded cleanup.
[[ $(pwd -P) == "$lab" && $(stat -c '%d:%i' -- .) == "$labkey" && -O . ]] || fail 'cleanup root'
[[ -d data && ! -L data && -O data && $(stat -c '%d:%i' -- data) == "$datakey" ]] || fail 'cleanup data'
[[ -L data/sym.txt && $(readlink -- data/sym.txt) == a.txt && $(stat -c %u -- data/sym.txt) == "$uid" && $(stat -c '%d:%i' -- data/sym.txt) == "$linkkey" ]] || fail 'cleanup link'
[[ -f data/hard.txt && ! -L data/hard.txt && -O data/hard.txt && -f data/a.txt && ! -L data/a.txt && -O data/a.txt ]] || fail 'cleanup files'
[[ $(stat -c '%d:%i' -- data/hard.txt) == $(stat -c '%d:%i' -- data/a.txt) && $(stat -c '%d:%i' -- data/a.txt) == "$filekey" && $(stat -c %h -- data/a.txt) == 2 ]] || fail 'cleanup link count'
IFS=: read -r original_mode original_uid original_gid <<< "$base"
chgrp -- "+$original_gid" data/a.txt
chmod -- "$original_mode" data/a.txt
[[ $(stat -c '%a:%u:%g' -- data/a.txt) == "$base" ]] || fail 'baseline metadata not restored'
unlink -- data/sym.txt
unlink -- data/hard.txt
unlink -- data/a.txt
rmdir -- data
cd -- "$home"
[[ -d $lab && ! -L $lab && -O $lab && $(stat -c '%d:%i' -- "$lab") == "$labkey" ]] || fail 'final cleanup identity'
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'fixture still exists'
trap - EXIT
pass '8. restoration of initial metadata and fixture cleanup'
```

### 9.2 Interpret the expected output and independent checks

| Group | Prediction (I/D) | Independent oracle |
|---|---|---|
| 1 | New private directory `700`, six bytes | Numeric mode, device/inode, size, owner and one link |
| 2 | File 640 → 660 → 640; directory 750 | `stat` reads actual metadata |
| 3 | Group changes or verified no-op; UID unchanged | Compare before/after `%u:%g`, mode, eligible group set |
| 4 | Read succeeds at 400, append denied; restored write adds five bytes; execute bit toggles | Payload, sizes and numeric mode |
| 5 | r-only lists known name but child lookup fails; x-only allows known child read but not enumeration | Actual operations as non-root, not merely mode string |
| 6 | w-only and r+x deny create; w+x allows create and unlink of read-only synthetic file | Name existence and absence; parent mode |
| 7 | Hard links share metadata; `chmod` on known symlink affects target; `chgrp -h` targets link | Device/inode, symlink target and separate GIDs |
| 8 | Initial file ownership/mode restored before deleting synthetic names | Compare original metadata; verify fixture absence |

The expected failure helper captures command output and status, and checks for the English diagnostic `Permission denied` under `LC_ALL=C`. A different diagnostic stops the experiment. This is a bounded CLI diagnostic check, not a general-purpose errno parser. In real troubleshooting retain the diagnostic and distinguish permission denial from missing paths, read-only mount and other failures. The script's assertions demonstrate fixture behavior, not full cross-user access, actual executable execution, physical erasure, ACL preservation or universal filesystem compatibility. If the chosen group already matches the symlink group, the `chgrp -h` test is a no-op even if the earlier regular-file group transition succeeded; record this limitation. The cleanup restores initial *ordinary metadata* for the simple fixture, not original contents or arbitrary extended ACLs. It deletes only owned, explicitly named synthetic files and uses `rmdir` (fails on unexpected entries); no recursive deletion.

For a failed test, inspect the retained fixture with `ls -ld` and `stat`, verify its exact identity, and stop if unexpected objects appear. Use only the explicit named cleanup after verifying the original fixture; otherwise ask the lab reviewer to discard the isolated environment. Never apply `chmod -R` or escalate to repair the fixture. The script is not designed to recover from concurrent malicious mutation, an abrupt process kill or a changed parent path.

## 10. Shared engineering workspace and supervised ownership transfer

### 10.1 Translate access requirements into roles

Consider a synthetic model-artifact workspace with a publisher, readers and a separate worker. The publisher owns datasets; the worker may write its outputs but not modify approved inputs. A possible baseline design (I/S):

```text
approved-lab-root/          publisher:lab_readers   0750
  datasets/                 publisher:lab_readers   0750
    input.csv               publisher:lab_readers   0640
  models/                   publisher:lab_readers   0750
    baseline.bin           publisher:lab_readers   0640
  outputs/                  worker:lab_readers      0750
    metrics.txt             worker:lab_readers      0640
```

Assume every relevant external ancestor is searchable by authorized test users, publisher, worker and other authorized reader are members of `lab_readers`, outsider is not, no extended ACL, no special bits, and all test processes are unprivileged. Only use synthetic data. Group members can traverse the root and read published inputs, but lack directory write permission to replace them. The worker owns its output directory and may create or remove output names. The publisher, unless otherwise authorized, has group read/search but not write inside worker outputs. An outsider cannot traverse the lab root. If several contributors must write a shared area, a separately scoped directory and group policy is necessary; broad group write permits entry replacement and needs an explicit threat model. Default ACLs and setgid inheritance may be appropriate in subsequent lessons. The publisher owns the workspace root and can rename or remove entries there, so this is not protection against a malicious publisher. A model-serving binary, config and writable state should not all be placed in a universally writable directory. Secrets belong in a separately restricted store, not this shared reader group.

| Role | Read input | Modify input | Remove input name | Create output | Read output |
|---|---|---|---|---|---|
| Publisher | Yes | Yes | Yes | No | Yes |
| Worker (group member) | Yes | No | No | Yes | Yes |
| Other authorized reader | Yes | No | No | No | Yes |
| Outsider | No | No | No | No | No |

The matrix assumes no additional privileges and the specified ancestor policy. It evaluates ordinary operations, not actions available through owner-admin control or an already open descriptor. Validate both allow and deny cases with fresh authorized sessions; never use root as the test identity. The expected matrix alone is a simulation.

### 10.2 Optional guest-only ownership transfer (V)

**Do not execute without admission.** Reuse the dedicated local test accounts and groups from Lesson 05 in a disposable VM only. Obtain the Lesson 10 safety briefing, explicit administrative authorization, an independent recovery console, verified snapshot and independent backup of the synthetic data and metadata. Do not use a host share or an existing production group. If the prerequisite accounts were removed, reprovision them using the approved Lesson 05 lab; do not improvise account changes in this lesson.

1. Instructor and learner select a new dedicated guest directory with authorized traversal for the test identities, not the learner's private home. The parent must not be writable by an untrusted process during the transfer. Create one regular file with synthetic contents; record absolute physical path, device/inode, link count of one, owner/group, mode, data checksum and any ACL/capability metadata. If there is unexpected extended metadata or a symlink, stop.
2. Resolve the planned recipient and group with keyed `getent` and `id`; confirm unique intended local IDs, exact group and existing membership. Record the original UID/GID and mode, and review the intended new state. Ensure the initial owner can be restored by the independent administrator. No wildcard, recursive change or setuid binary.
3. The following is **syntax and review material**, not a runnable script. Replace `OWNER`, `GROUP`, `FILE` only after reviewer approval. The instructor uses the approved command-specific elevation mechanism from Lesson 10 where needed; do not open a root shell. Apply one reviewed `chown OWNER:GROUP -- FILE`, then inspect `stat -c '%u %g %a %d %i %h' -- FILE`. Confirm the inode and contents are unchanged and numeric ownership matches. Check other security metadata separately. If any outcome differs, stop and preserve evidence.
4. As the new owner in a fresh authorized test session, set the single regular file to `640` using `chmod` after reviewing its baseline. As the approved reader and outsider, test actual read and attempted append on a separately disposable synthetic copy or designated fixture, compare expected status and contents, and confirm the outsider is denied for the intended reason. For directory semantics, use the non-root experiment and the role matrix; do not loosen the VM's real home directories.
5. Recover: instructor restores the recorded owner/group first (ownership changes may clear special bits), then original mode and any approved metadata from backup, and verifies payload checksum, numeric IDs and effective access. Revert the admitted guest snapshot or remove only the known synthetic artifacts after preserving redacted evidence; verify cleanup. A snapshot is not necessarily an independent backup, especially for attached volumes. If recovery is uncertain, stop and escalate rather than retrying with wider privilege.

A full multi-user workspace and ACL configuration is reserved for Lab 02 and Project 01. This is a small transfer and verification exercise. Missing admitted VM or identities → complete the paper matrix, mark actual ownership transfer and multi-user checks P. Do not substitute a root-run test as proof of access.

## 11. Troubleshooting, portability and engineering judgment

### 11.1 Diagnose before changing

```text
What operation failed (read, write, execute, create, unlink, chmod/chown)?
   |
   +-- Is target and authorization known? no -> stop
   |
   +-- Check process credentials (not only account membership)
   +-- Check every ancestor's search permission and symlink resolution
   +-- Inspect object type, numeric owner/group, mode, link count
   +-- Determine selected class and operation-specific permission
   +-- Consider extended ACL, special bits, mount flags, MAC, remote policy
   +-- Propose smallest authorized change; verify actual positive + negative tests
   +-- Record result and rollback; escalate unresolved policy/ownership
```

| Symptom | Possible cause | Safe investigation |
|---|---|---|
| Readable file but `Permission denied` | Missing search on ancestor, ACL/MAC, wrong process identity | `id`, `namei -l`, `stat`, relevant approved policy evidence |
| `ls` lists names but `ls -l` fails | Directory read but no search | Compare simple listing to known child metadata inspection |
| File read-only yet removed | Writable/searchable parent | Inspect containing directory and sticky/immutable restrictions |
| `Operation not permitted` from `chown` | Insufficient privilege, unsupported ownership mapping, protected object | Check numeric IDs, current groups, mount, installed documentation and authorization; no blind sudo |
| `Read-only file system` | Mount or filesystem policy | `findmnt --target` and approved maintenance escalation; do not remount |
| `No such file or directory` | Missing name, dangling symlink, wrong path or mount namespace | Verify authorized path and target; inspect link separately |
| `chmod` succeeds but service still cannot read | Stale process groups, different path context, ACL/MAC/service policy | Fresh authorized context and actual service identity; defer service-specific diagnosis |
| Mode appears unchanged or differs from prediction | Inherited special bits, ACL mask, filesystem emulation, ownership-change side effects | `stat`, local manual, later ACL inspection; stop if unclear |
| Permission changed on another filename unexpectedly | Shared inode or symlink referent | Compare device/inode, link count and canonical authorized target before further changes |

### 11.2 Environment and tool compatibility

- Native Linux/Ubuntu/Debian/Fedora: ordinary mode model commonly applies to Linux-native local filesystems, but ACLs, LSM policy, mount options and exact GNU utility versions differ. Review local manuals and use actual operation results.
- WSL 2: Linux-native filesystem behavior is closer to normal Linux. Windows-mounted DrvFS may derive or emulate Linux permissions using Windows access rules and optional metadata. Do not alter Windows files or WSL mount options to complete this lesson.
- Container: UID/GID may be mapped through user namespaces; root inside a container does not necessarily possess host privilege. A bind mount can reference host data; never modify it for practice. Restricted capabilities can change observed access.
- NFS and other remote filesystems: server-side policy, ID mapping, caching and root-squashing may alter authorization and observation. Do not apply local ownership assumptions to remote shared data. NFS is covered in SC12.
- Non-GNU or BusyBox: command options, `stat` formats and recursive/symlink flags may differ. This lesson's executable block is Bash/GNU-specific. Do not guess replacement flags. Use a compatible environment or mark execution pending.

### 11.3 Industry applications and trade-offs

| Discipline | Application | Trade-off and verification |
|---|---|---|
| Software engineering | Source checkout, executable scripts and generated artifacts | Collaboration versus accidental modification; distinguish executable code from data |
| Data engineering | Read-only published datasets and writable staging directories | Pipeline access versus integrity; verify producer/consumer identities |
| DevOps/SRE | Service config ownership, runtime paths and log access | Operability versus excessive privileges; test as service identity |
| ML/MLOps | Separate model/checkpoint publisher from inference reader | Integrity versus update flexibility; verify published parent directories too |
| AI infrastructure | Mapped container UID and shared dataset volume | Portability versus identity consistency; document host/guest boundaries |
| Backend and cloud | Config and persistent volume access | Local permission bits versus external IAM and storage policy; verify each layer |

Avoid solving access with duplicate copies of sensitive datasets simply to bypass permissions. Copying may increase storage and create uncontrolled versions. A carefully scoped shared group can reduce unnecessary copying, but the access boundary and data owner must approve it. In a high-value system, use appropriate higher-level access controls, auditing and change management; mode bits are one layer only.

## 12. Independent practice, evidence and mastery

Attempt these without copying the guided script or reading a complete solution. Use synthetic names and a newly created private fixture only. For live changes to another user, use the admitted VM path or write a plan and mark pending. Expected competencies are given instead of answers.

| Task | Independent challenge | Evidence/acceptance check |
|---|---|---|
| 1 | Decode `-rwxr-----` and `dr-x------`; identify type, each triplet and numeric mode | Correct interpretation, explain r versus x |
| 2 | Synthetic owner UID 2101, GID 3200, mode 0040; compare owner and a matching non-owner group member | Select one class per identity, justify no fallback |
| 3 | Predict a two-directory path with one missing ancestor search bit | Explain whether file mode alone permits access |
| 4 | Create your own small fixture, set file 640 and directory 750 using explicit symbolic and numeric forms | `stat`, actual authorized read, baseline/cleanup; account for inherited special bits |
| 5 | Demonstrate group write addition/removal without changing owner or other bits | Before/after numeric metadata and operation prediction |
| 6 | Choose a current eligible group; compare `chgrp` and group-only `chown` | Numeric owner unchanged, group observed; record if no transition possible |
| 7 | Create a different filename pair; compare r-only and x-only directory behavior | List/known-name lookup positive and negative tests, restore directory access |
| 8 | Show why a read-only synthetic file may be unlinked from a writable/searchable parent | Predict, execute bounded removal, verify exact absence |
| 9 | Explain why changing one of two hard links alters shared mode; demonstrate using two owned names | Same device/inode, changed mode through both names, safe cleanup |
| 10 | Design a symlink-safe single-file change plan; distinguish link metadata from referent | Record intended identity, explain dereference options and race limits |
| 11 | Design publisher/worker/reader/outsider access for a new dataset and output workspace | Role matrix, parent-directory policy, least privilege, negative tests; actual multi-user evidence only in admitted VM |
| 12 | Investigate a synthetic service failure: correct file mode but service cannot read, and account group was changed recently | Hypotheses, order of inspection, smallest proposed authorized remediation and verification/rollback |
| 13 | Review a proposed bulk permission repair with mixed executable/data files and symlinks | Identify risks, bounded read-only inventory, metadata backup, approval and rollback plan; do not execute recursive mutation |

### 12.1 Evidence template

For each exercise record: exercise ID; environment and utility versions; scope and authorization; safety class; expected owner/group/mode and operation result; actual redacted observation and exit status; independent oracle; discrepancy and diagnosis; cleanup/rollback; D/I/S/E/P classification; reviewer and outcome. Keep outputs local if they contain personal usernames, IDs, actual paths or confidential metadata. A status of zero is not enough: verify final state and actual access as the intended identity. Negative tests must fail for the intended reason; record relevant stderr. Do not count an unavailable tool or environment as a successful live exercise.

### 12.2 Mastery gate and progression

Before marking this lesson complete, independently explain the inode and process-credential relationship; decode ordinary mode bits; distinguish all file/directory operations; reproduce 640/750 in a controlled fixture; verify a group assignment and actual read/write/list/search results; explain unlinking and link safety; identify why elevated cross-user change needs approval; and submit a coherent shared-workspace access matrix. Any unexplained permission result, unsafe command, missing cleanup or incorrect class-selection reasoning requires remediation and retest. A distinct eligible-group transition, actual different-UID transfer and multi-user access verification remain pending until a suitable environment and authorized evidence exist. Do not mark them demonstrated on simulation alone. Proposed check: all applicable safety and required practical gates must pass; this is not an invented numerical curriculum score.

Next study [Lesson 07 — symbolic and octal permissions and umask](07-symbolic-and-octal-permissions-and-umask.md), then [Lesson 08 — special bits](08-setuid-setgid-sticky-bit-and-security-implications.md), [Lesson 09 — ACLs](09-access-control-lists-getfacl-and-setfacl.md) and [Lesson 10 — least privilege](10-sudo-su-least-privilege-and-safe-visudo-concepts.md). Reuse this evidence in [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Project 01](../Projects/01-secure-shared-data-and-model-workspace.md). The next file deepens calculations and creation defaults rather than repeating the ownership architecture. Stop here and close identified gaps before advancing your learning.
