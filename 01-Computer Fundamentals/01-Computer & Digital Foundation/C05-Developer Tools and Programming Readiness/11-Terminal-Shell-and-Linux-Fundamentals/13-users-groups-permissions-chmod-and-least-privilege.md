# 13 — Users, Groups, Permissions, chmod and Least Privilege

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](12-environment-variables-path-and-command-resolution.md) · [Next lesson](14-ps-top-free-df-du-and-resource-inspection.md)

> **Mandatory safety boundary:** The only live permission changes in this lesson affect the newly created, learner-owned, empty regular file `scratch/mode.txt` inside the approved Case G workspace. Its expected mode is 600 before and after the activity; it temporarily becomes 400. No original sample, application, directory, link, shared object or system file is modified. No elevated privileges, account creation, ownership changes, recursive chmod, ACL editing, administrative policy changes or executable permission experiments are permitted. A restricted environment uses the labeled paper trace instead. Do not attempt to manufacture a permission error by modifying access to real data.

## 1. Introduction, prerequisites and learning outcomes

### 1.1 Why this matters

Imagine a data-processing application has to read a dataset and create a report. Reading the dataset does not require the ability to replace it. Writing the report does not require permission to modify the operating system. Running an application does not require permission to read every other application's configuration. A dependable system separates these responsibilities rather than granting one identity unrestricted access.

Permissions express which operations an identity is allowed to request on a resource, under the operating system's applicable access-control rules. The permission bits attached to a Unix-like file are one part of this mechanism. They provide a practical way to reason about who can read, modify or execute a file, or list and traverse a directory. The kernel, filesystem and additional policies enforce the applicable access checks; the shell is not itself the security boundary.

For an engineer, the important question is not simply “How do I make a command succeed?” It is “What operation is required, which identity is performing it, which resource is involved, and what is the narrowest authorized access needed?” A command that succeeds under an unnecessarily privileged account may hide a defect in the intended deployment configuration.

### 1.2 Prerequisite recall

Review Modules 00 (safe learning), 02 (binary and place value), 08 (process identities and process isolation), 10 (file metadata, directory entries, links and access control), and Module 11 Lessons 03–05 (workspace and exact operands), 09 (exit status), 11 (quoting), and 12 (command identity). You do not need to know shell scripting, account administration or enterprise identity systems.

Before proceeding, answer without notes:

1. What is a directory entry, and why does a filename not represent every property of its file object?
2. What does a symbolic link refer to? Why must it not be followed in this workspace?
3. What is the difference between binary `100` and decimal `4` as representations of the same value?
4. What does `pwd -P` establish, and why is knowing your working directory not sufficient by itself to authorize a mutation?
5. What does a nonzero exit status establish? Can the cause be inferred from the number alone?
6. Why do `command -v` and `type` matter before executing a filesystem-changing command?

Expected reasoning: a directory associates names with objects; metadata belongs to the object/filesystem; a symbolic link stores a path that may lead elsewhere; 100 in base two equals four; physical cwd identifies the base but exact target, ownership and authorization still matter; status is command-specific, and stderr/context help identify cause; command resolution can select an unexpected implementation. Revisit any weak answer before live work.

### 1.3 Outcomes and depth

| Depth | Learning outcome |
|---|---|
| M | Explain users, groups, ownership, process credentials and access categories. |
| M | Distinguish regular-file read/write/execute from directory read/write/search. |
| M | Interpret the first ten characters in a normal long listing and convert nine permission bits to octal and back. |
| M | Calculate 640, 750, 400 and 600 independently using binary place values. |
| M | Explain numeric and symbolic chmod, predict and verify 600 → 400 → 600 on the one sample file. |
| M | Verify owner, physical location, file type, expected mode and unchanged input bytes without exposing private identifiers. |
| M | Apply least privilege and refuse blanket permission changes or elevated troubleshooting. |
| A | Explain why ACLs, capabilities, additional policies, mount behavior and executable format can affect access. |
| A | Compare Windows security descriptors, WSL-mounted filesystems and macOS utility conventions. |
| D | Defer user/group administration, ACL modification, special mode bits, service identity provisioning, sudo policy and enterprise authorization design. |

M = independent mastery; A = awareness and explanation; D = implementation deferred. Practice target: approximately 2–3 focused hours, including review; adjust within the module's total learning plan. Safety requirements take precedence over completion time.

## 2. Identities, ownership and access decisions

### 2.1 Users, groups and processes

A user account provides an identity to which the system can associate resources and rights. A Unix-like system identifies users using numeric user IDs (UIDs), and groups using numeric group IDs (GIDs). Human-readable names are convenient labels resolved by the system; the underlying numeric identity is meaningful within its configured identity domain, not a universal global identity.

A group lets a policy describe access for multiple identities without separately describing every account in the simple permission-bit model. A process has credentials including user and group identities. On Linux, relevant credentials include effective identities and supplementary group membership; filesystem UID/GID are normally aligned with effective ones but can differ. Real IDs can differ from effective IDs. At this stage, assume the ordinary learner process has its normal identity, no unusual credentials and no special privilege. Do not infer privileges from a username, shell prompt, current directory or the value of `$USER`.

| Term | Meaning | Do not confuse with |
|---|---|---|
| User account | A configured identity | A running program |
| UID | Numeric user identifier | PID (process identifier) |
| Group/GID | Collection of identities / its numeric identifier | A filesystem directory |
| Effective UID/GID | Credentials normally used for authorization decisions (Linux filesystem IDs may differ) | A shell environment string |
| Supplementary groups | Additional group memberships represented in process credentials | All groups configured on the computer |
| File owner | User identity associated with an object | The current person viewing the name |
| File group | Group identity associated with an object | All users who can read it |
| Privilege | Authority to perform operations beyond ordinary restrictions, under applicable policy | Merely owning a file |

Example (paper-only synthetic identities): Mira owns `report.txt`, its group is `analysis`, and Dev belongs to `analysis`. Their process IDs are irrelevant to deciding which ordinary permission category applies. Mira's process normally uses owner permissions; Dev's process normally uses group permissions if its credentials include the file's group; another identity not matching the owner or group normally uses other permissions. Do not create or impersonate these users.

### 2.2 Ownership and permission categories

A typical Unix-like filesystem records an owner, group and mode with each file object. The basic model divides the nine permission bits into three triplets:

```text
File object metadata
  owner identity:       OWNER
  owning group:        GROUP
  mode:                rw- r-- ---
                        |   |   |
                        |   |   +-- other identities
                        |   +------ matching group category
                        +---------- matching owner category
```

`u` in a symbolic mode means the object's owner category, not necessarily the user who invoked the command. `g` means the object's owning-group category (the interpretation can interact with an ACL mask on Linux); `o` means other; `a` means all three categories. `other` does not mean the internet, a remote login or an anonymous web user. Whether an identity can reach a resource at all is a separate question.

Under the simplified ordinary mode-bit model, without ACLs or special privileges, the kernel selects one category, rather than giving everyone the union of all three triplets.

```text
Requesting process + requested operation + exact target
                      |
                      v
        Can the path components be traversed?
            no --> deny / report error
                      |
                     yes
                      v
        Is the process the object's owner?
           yes --> owner triplet
           no
            |
        Does a relevant process group match the object's group?
           yes --> group triplet
           no  --> other triplet
                      |
                      v
        Does selected category permit requested operation?
                      |
        Other applicable checks (ACLs, policy, mount, etc.)
                      |
                 permit or deny
```

This is a teaching model, not a complete Linux authorization algorithm. Extended ACLs can change the category-selection logic; capabilities can override particular discretionary checks; path lookup itself has permission requirements; a read-only mount or another security policy can deny a request even when bits permit it. The decision is made for a specific operation by a specific process in a particular context. A permission listing is not an access guarantee.

**Worked thought experiment:** suppose a regular file has owner `r--`, group `rw-`, other `---`, and the owner also belongs to the owning group. Under the simple model, the owner is not automatically allowed to write through the group category. The owner category matches first; its write bit is absent. This distinguishes category selection from “add all permissions together.” It does not prevent an authorized owner from changing the file's mode; that is a separate operation.

### 2.3 Ownership, effective access and authorization

Ownership is metadata, effective access is what a particular process can actually do, and authorization is the permission to perform an action under the relevant organizational or system policy. These are related but not identical. A person who can technically access a file might not be authorized to do so. A user owning a file need not have its read bit set; ownership can generally allow changing its mode on a normal Unix filesystem even if data-write access is disabled. Conversely, a non-owner with file-write permission normally cannot change its mode simply because they can modify its contents.

A chmod operation alters mode metadata. It does not transfer ownership, encrypt content, change the executing process's identity or automatically close file descriptors already opened by another process. Existing open handles may retain access established earlier; changing bits is not a universal revocation mechanism. No experiments involving other processes or users are required.

## 3. Regular-file and directory permissions

### 3.1 Meaning of r, w and x

| Bit | Regular file | Directory |
|---|---|---|
| `r` | Read file bytes, subject to path and other checks | Read directory entries / list names, subject to other checks |
| `w` | Modify file content (e.g., write or truncate through permitted operations) | Modify directory entries; creation, deletion and renaming normally also need search permission and other checks |
| `x` | Request execution as a program, subject to valid format, interpreter, mount and security policy | Search/traverse the directory, resolving names beneath it |
| `-` | Corresponding basic permission bit is clear | Corresponding basic permission bit is clear |

A directory's execute bit is more accurately called **search permission**. A directory is not a program that you execute. To access a known pathname, search permission is needed on its parent path components. Reading the list of names and using those names to reach objects are distinct operations.

Consider this synthetic tree (paper only):

```text
project/                directory
└── data/               directory
    └── labels.txt      regular file
```

Assume ordinary credentials, no special bits/ACLs and all path components above project searchable. If the selected category on `data/` has `r--`, a process can generally obtain entry names but cannot normally traverse to `labels.txt` or inspect its metadata through that path. If `data/` instead has `--x`, a process may traverse to a known name if the child and all relevant checks allow the desired action, but cannot enumerate the directory names through ordinary read access. If `data/` has `-wx`, the process may create or remove known entries where allowed even though it cannot list all names. Do not reproduce these scenarios on disk; the roadmap forbids changing directory permissions for this lesson.

### 3.2 Why deleting a name differs from writing a file

Recall Module 10 and Lesson 05. A directory stores the name-to-object association. Removing a directory entry changes the parent directory, not necessarily the contents of the file object. Thus a file mode of `400` does not by itself prevent an authorized process from removing the name from a writable, searchable parent directory. Sticky-bit policy, ACLs, immutable attributes, read-only mounts and other restrictions can affect the operation. Conversely, a file may be writable while its parent is not writable; the process can modify the bytes under appropriate access checks but cannot necessarily rename or remove the name.

```text
Write file contents              Remove name from directory
-------------------              --------------------------
parent path searchable           parent path searchable
file data writable               parent entries writable + searchable
other checks satisfied           other checks satisfied
     |                                  |
     v                                  v
change bytes of object           change name-to-object association
```

Removing a name is not proof that the object has been securely erased; remaining links or open references may persist. Do not test deletion as a way to demonstrate access control. This lesson leaves the disposable file at its restored mode and defers final workspace disposal to the approved GUI cleanup route.

### 3.3 Execute permission and scripts

Execute permission is permission to request execution; it does not certify content or supply an interpreter. A native executable needs a supported format and system context. Direct execution of a shell script generally also needs an appropriate interpreter, valid interpreter selection and applicable access, mount and policy conditions. Calling a trusted interpreter with a script pathname instead ordinarily requires that interpreter to run and to read the script; the script's own execute bit is not generally required for that form. Sourcing runs text in the current shell, with different consequences. These are conceptual distinctions only; do not execute, source or modify `scripts/report.sh` here. Lesson 17 covers its reviewed execution procedure.

A file can be executable and malicious, executable and broken, or readable and unsafe to interpret. Permissions do not check the correctness of script content. Review command identity, authorization, exact content, interpreter and side effects before running any program. Do not add execute bits simply to overcome a failure.

## 4. Reading symbolic representations

### 4.1 The long listing

The GNU `ls -l` listing begins with a file-type character and a representation of the basic mode (possibly additional indicators). Use this synthetic example; values, owner/group labels, timestamp and spacing are invented for learning, not observed system data.

```text
-rw-r----- 1 OWNER GROUP 21 Nov 28 10:00 labels.txt
^^^^^^^^^^
||||||||||
|+--+--+--   nine permission characters grouped by category
+----------   file type

- | rw- | r-- | ---
    owner group other
```

The leading `-` is the type character, meaning a regular file, not an absent permission in the owner triplet. `d` means directory; `l` means symbolic link in the normal long listing. Other type characters exist for special objects; if any unexpected type appears in the private fixture, stop. After the first ten characters, GNU ls may display indicators for access-control methods, such as `+` for an alternate access method or `.` for a security context without another alternate method; interpretation depends on implementation. Special mode bits may alter positions otherwise occupied by execute characters (`s`, `S`, `t`, `T`). Recognize that such a representation needs additional analysis, rather than reading it as an ordinary nine-bit pattern. Do not change special bits or ACLs.

| Listing field | Interpretation | What is not guaranteed |
|---|---|---|
| First character | File object type | Safe to read/execute |
| Next nine characters | Basic mode representation; may reflect ACL mask or special bits | Effective access for every identity |
| Additional indicator | Platform-dependent access-control/context hint | Complete policy description or proof of absence of extra policy |
| Link count | Number of hard links as represented by filesystem | Number of processes that have file open |
| Owner/group | Names or numeric identities displayed by the utility | Authorization of current process |
| Size | For a regular file, logical size in bytes under default long-listing format | Physical disk allocation |
| Timestamp | Chosen timestamp representation, normally modification time | Creation time or mode-change history |
| Name | Displayed directory entry/path | Absolute object identity under arbitrary links or concurrent changes |

In the restricted exercise, only ordinary type `-` and basic owner-only modes are acceptable. If the mode string has unexpected access-control markers, special bits, link count other than one, a mismatching owner, or an uncertain filesystem, stop and use the paper alternative. Do not attempt to remove an ACL or change the security context to make the exercise match.

### 4.2 Symbolic interpretation example

```text
-rwxr-x---
-      regular file
rwx    owner: read, write, execute
r-x    group: read and execute; no write
---    other: no ordinary permission bits
```

Ask two different questions: what mode is represented, and would a specified process be allowed to perform a specified operation? The second requires more information than the first. Even the first depends on whether you are reading a basic mode representation or a mode with special bits/ACL-related interpretation.

## 5. Binary-to-octal calculations

### 5.1 Derivation of 4, 2 and 1

Each permission triplet has three independent binary bits. A bit is one if the basic permission is set, zero if clear. Within each triplet, read has place value 2² = 4, write has 2¹ = 2, execute/search has 2⁰ = 1.

```text
permission          r        w        x
binary weight       100      010      001
numeric weight      4        2        1
example enabled     1        1        0
weighted sum        4 +      2 +      0 = 6
```

The maximum value of a triplet is 4 + 2 + 1 = 7. There are eight combinations (0 through 7). One octal digit represents exactly three binary bits; hence each triplet becomes one octal digit. Do not convert the entire nine-character representation by adding all enabled weights without respecting categories. A three-digit mode is a base-eight representation of the lower nine bits, not a decimal amount of permission.

| Digit | Binary triplet | Symbolic triplet | Basic operations |
|---:|---|---|---|
| 0 | 000 | `---` | none |
| 1 | 001 | `--x` | execute/search |
| 2 | 010 | `-w-` | write |
| 3 | 011 | `-wx` | write and execute/search |
| 4 | 100 | `r--` | read |
| 5 | 101 | `r-x` | read and execute/search |
| 6 | 110 | `rw-` | read and write |
| 7 | 111 | `rwx` | all three |

### 5.2 Worked computation A — `rw-r-----` to 640

1. Separate owner `rw-`, group `r--`, other `---`.
2. Owner: binary 110, 4 + 2 + 0 = 6.
3. Group: binary 100, 4 + 0 + 0 = 4.
4. Other: binary 000, 0 + 0 + 0 = 0.
5. Concatenate the digits in owner/group/other order: `640` (octal). Full basic bit pattern: `110 100 000`.
6. For a regular file in the simple model, owner has read/write, matching group has read, other has none. For a directory, the same pattern does not grant search to anyone in the three basic categories; do not assume a mode that works for files suits directories.

### 5.3 Worked computation B — `rwxr-x---` to 750

Owner `rwx` is 111 (4 + 2 + 1 = 7); group `r-x` is 101 (4 + 0 + 1 = 5); other `---` is 000 (0). Result: `750` (octal), bit pattern `111 101 000`. This is a paper conversion, not a mode recommendation for the learner workspace or a permission change to a script.

### 5.4 Worked computation C — 400 and 600

| Mode | Owner calculation | Group calculation | Other calculation | Nine-character result |
|---|---|---|---|---|
| 400 | 4+0+0 = 4 | 0+0+0 = 0 | 0+0+0 = 0 | `r--------` |
| 600 | 4+2+0 = 6 | 0+0+0 = 0 | 0+0+0 = 0 | `rw-------` |

Removing owner write from 600 clears only the middle bit in the owner triplet, changing `110` to `100`. The mode becomes 400. Restoring that one bit returns `110` and mode 600. The other two triplets stay `000` throughout.

```text
600: 110 000 000     owner read/write
       |
       +-- clear owner w (value 2)
400: 100 000 000     owner read only
       |
       +-- set owner w (value 2)
600: 110 000 000     restored owner read/write
```

In decimal, the integer represented by octal 600 is 6 × 8² = 384; octal 400 is 4 × 8² = 256. These integer calculations reinforce place value only. Enter the documented mode digits `600` or `400` to GNU chmod, not 384 or 256. `chmod` interprets a numeric mode as octal, regardless of whether the digits have a leading zero. A leading special-mode digit can represent additional bits; detailed handling is deferred.

### 5.5 Reverse conversion and common mistakes

Example (paper only): convert octal 754. Owner 7 = 111 = `rwx`; group 5 = 101 = `r-x`; other 4 = 100 = `r--`; result `rwxr-xr--`. Verify by re-encoding each group independently. If a type character is requested for an assumed regular file, prepend `-` to get `-rwxr-xr--`. A mode digit is not a file-type character.

Do not treat the mode as a scalar measure of security. Mode 700 is not universally safer than 640; the intended resource type and necessary operations matter. The former adds owner execute but removes group read; permissions need to fit legitimate access. Mode 777 sets all nine bits; that does not establish that a resource is accessible to all users under every other policy, nor does it justify granting those bits. It is not a permitted solution in this lesson.

## 6. chmod, creation masks and privilege boundaries

### 6.1 What chmod changes

`chmod` changes a filesystem object's mode bits. GNU chmod accepts numeric modes and symbolic expressions. The normal user can typically change mode on their own file, subject to filesystem and other policies; a process with suitable privileges can have additional authority. It does not require data-write permission on the file itself. This is why the owner can restore the write bit on the owned sample even when the file has mode 400. Path traversal, ownership and other security checks are still required.

The live scope uses normal regular-file bits only. GNU chmod on a symbolic link given as a command-line operand can modify the pointed-to file; never pass links. Hard-linked names can refer to the same file object, so mode changes affect that object through other names. This is why the exercise requires a new file with one hard link, no link components and no concurrent actors. These checks reduce risk in a trusted private workspace but do not constitute a robust security sandbox or guarantee against malicious concurrent replacement.

### 6.2 Symbolic notation

For the basic forms, think **who → operation → permission**.

| Part | Symbol | Meaning |
|---|---|---|
| Who | `u` | Owner category |
| Who | `g` | Owning-group category |
| Who | `o` | Other category |
| Who | `a` | All categories |
| Operation | `+` | Add selected bits, leave other basic bits unchanged |
| Operation | `-` | Remove selected bits, leave other basic bits unchanged |
| Operation | `=` | Assign selected category's basic permission bits |
| Permission | `r`, `w`, `x` | Read, write, execute/search |

`u-w` means remove owner write, not delete a file or remove an owner. `u+w` means add owner write, not transfer ownership. `u=rw` sets owner's basic read and write bits and clears owner execute; it does not clear unrelated category bits. `a` can affect access far more widely than intended. Always use an explicit category for this module. Omitting the category can interact with umask, and special cases or special-mode bits require implementation-specific study. Do not run extra symbolic combinations beyond the two approved live changes.

| Initial ordinary mode | Paper symbolic operation | New basic mode | Reason |
|---|---|---|---|
| 600 | `u-w` | 400 | Remove owner write only |
| 400 | `u+w` | 600 | Restore owner write only |
| 640 | `g-r` | 600 | Clear group read only |
| 750 | `g=x` | 710 | Assign group execute/search only |
| 640 | `u=rw` | 640 | Owner already read/write |
| 600 | `o+r` | 604 | Would grant other read; prohibited live |

These are calculations, not recommendations or a list of commands to try. Numeric modes express a target basic-bit pattern; symbolic operations express relative changes or assignments within categories. The advantage of a narrowly selected relative change is that it communicates intention; the disadvantage is that the result depends on the prior mode. An absolute numeric mode can make a desired ordinary state explicit, but can clear bits that a different policy expected to preserve. Special bits and extended ACLs can be affected; numeric and symbolic operations should not be used as broad normalization across unknown files.

### 6.3 umask and new objects

The shell's `umask` is a process creation mask, inherited by children; it affects requested permission bits for newly created objects under ordinary no-default-ACL conditions. It is not a mode and does not retroactively change existing files. Many regular-file creators request 0666 (rw-rw-rw-), while directory creators commonly request 0777. In the approved teaching shell Lesson 03 set the mask to 077 (octal). Under normal conditions, the permitted requested bits after applying the mask are:

```text
regular file requested  666 = 110 110 110
mask                    077 = 000 111 111
clear masked bits       -->  110 000 000 = 600

directory requested     777 = 111 111 111
mask                    077 = 000 111 111
clear masked bits       -->  111 000 000 = 700
```

This is a bitwise clearing operation, not arbitrary octal subtraction. A program may request different initial permissions, and inherited default ACLs or filesystem behavior can change results. `touch` on an absent file normally creates a new empty regular file with its applicable creation mode; if a file already exists, `touch` updates timestamps instead of creating a clean object. Hence the absence check is mandatory and the observed mode must be checked. Do not modify umask for this lesson; if it is not the approved mask, return to Lesson 03 or use the paper activity. A mode observed as 600 does not in itself prove that there is no additional ACL.

### 6.4 Least privilege and administrator awareness

The least-privilege principle means granting an identity only the rights it needs for its authorized function, scoped to the resource and duration required. Root on conventional Unix/Linux is UID 0 and is historically highly privileged; Linux capabilities, namespaces and other policies can constrain or distribute that authority. Windows administrator identities and elevated tokens have different semantics. Being in an administrator group does not mean every process is elevated. Root is not a synonym for the filesystem root `/`, or the root of this learning workspace.

`sudo` is a policy-controlled way for a permitted user to invoke a command as another identity (often root). It is not a remedy to be added to any failed command. A permission denial may be an intended protection, a wrong path, a misidentified program or a mismatch between the intended identity and the resource's policy. Elevating masks the original issue, can create files with ownership the normal process cannot manage, increases impact of accidental targets and can violate organizational authorization. There is no sudo command to execute in this lesson.

```text
Need to read the known sample file?
  -> ordinary authorized user + correct path + read permission
Need to generate a report?
  -> source read + allowed new output directory entry and write
Need to change sample metadata?
  -> verified owner + exactly the allowed mode change
Access denied?
  -> STOP -> check identity, scope, paths, file type, policy
           -> use approved alternative or seek authorized support
           -> do NOT widen access or elevate automatically
```

Do not run broad permission grants (such as 777), recursive chmod, ownership-changing commands (`chown`, `chgrp`), ACL modification, privileged shell launch or modifications to system directories. These names identify excluded operations only. This rule applies even inside the private root: the one permitted target is `scratch/mode.txt`. No service, device, production dataset or original script requires permission change here.

## 7. Execution environment and preflight

### 7.1 Supported route and common command card

All Bash examples marked live below inherit the following contract. Execute one reviewed line at a time; do not paste a whole lesson into the shell. Examples marked paper-only are not executable activities.

| Attribute | Contract |
|---|---|
| Primary route | Existing supported GNU/Linux environment, interactive GNU Bash 5.x; Debian GNU/Linux 13 reference profile |
| Utility assumptions | GNU Coreutils 9.7 for `id`, `ls`, `touch`, `chmod`, `stat`, `wc`, `sha256sum`, `df`; Bash built-ins `pwd`, `type`, `command`, `umask`, `printf`, `[[ ... ]]` |
| Privilege | Ordinary authorized account only; effective UID must not be 0; no special credentials or elevated session |
| Shell context | Fresh trusted learning session from Lesson 03; `LC_ALL=C`, umask 077, noclobber on; no untrusted aliases/functions or startup settings |
| Workspace | Physical `ROOT` recorded by Lesson 03 in an approved privately owned Linux local filesystem; Case G fixture only; no other users, concurrent actors, links, shared/synced/host-mounted/network folders |
| Working directory | Physical root of that exact Case G workspace for every command below |
| Inputs | Known Case G files, five directories and optional verified earlier lesson outputs only; no personal files |
| Permitted writes | Create the single fresh `scratch/mode.txt` empty file; change only its mode in the prescribed sequence; no other writes or privilege changes |
| Bounds | ≤64 files, ≤16 KiB per file, ≤2 MiB logical workspace data, ≤3 search levels, ≤20 lines per preview, ≥100 MiB available before creating a file; single finite operation at a time; no artificial load or background jobs |
| Stop time | Normally seconds; interrupt only an owned foreground command if it exceeds 10 seconds; no pager needed here |
| Effects | R = read-only inspection (access times, caches or system accounting may change); S = session-local state; W = approved named workspace mutation; P = owned bounded process action. No P operation in this lesson. |
| Status | Success normally 0; nonzero is command-specific failure or, for an intentional test, false. Inspect immediately. A status 0 does not prove authorization, correct target, complete result or durability. |
| Verification | Compare intended and actual path role, owner, type, link count, mode, size and status; record sanitized differences; verify original fixture bytes unchanged |
| Cleanup | Restore sample mode 600 as instructed, retain it for review, then dispose of the entire authorized workspace at module end via the approved GUI trash procedure; no removal command here |

If you are on Windows without an existing approved Linux environment, or on a restricted filesystem (including Windows-mounted WSL paths), use Section 10's read-only/documented alternative and Section 11's synthetic trace. Do not install anything or change mount options to make a test pass. The module's reference profile is a known target, not a requirement to upgrade. A compatible existing Linux distribution with matching utility semantics is acceptable. Verify locally. Bash-only tests must be performed in Bash, not PowerShell or an unknown shell.

### 7.2 Verify your account, tools and physical workspace

**Card A — identity and command resolution (R).** The task is to confirm an ordinary account and known command implementations before accessing a sample. Required: common contract above, approved terminal, reviewed existing `ROOT`. The outputs of identity and path inspections are private. Never copy account names, actual UIDs/GIDs, absolute paths or complete environment dumps into shared evidence.

```bash
id -u
```

`id` reports process/user identity; `-u` selects the user ID (effective by default). Expect a nonzero *printed UID*, not a nonzero exit status: these are different quantities. Exit status 0 means the inspection succeeded. If the printed UID is 0, stop immediately. Do not switch identity yourself for the exercise. Nonzero UID alone does not establish absence of special privileges; the approved ordinary session remains a prerequisite. Optional private group inspection:

```bash
id
```

With no operands, GNU id prints the current identity information and group memberships (and effective IDs where appropriate). No need to inspect another user. Exit status 0 normally. Record only “ordinary identity confirmed”; numeric identifiers and group names are not necessary evidence. If the identities or context are unfamiliar, stop. Group membership displayed here is not a complete access decision for a specific file.

Check exact implementations using the already established resolution mechanism from Lesson 12:

```bash
type -a chmod stat touch id ls wc sha256sum df
```

`type` is a Bash built-in; `-a` lists all applicable candidates it can resolve for each name. Each operand is a trusted utility name, not a file. Expect the selected external GNU implementations; aliases/functions or an unexpected implementation require review before continuing. The number of candidates and paths vary. Status 0 if all names are found, nonzero otherwise. Use the following version/help inspections only for known external implementations, and only as separate bounded commands:

```bash
chmod --version
stat --version
```

`--version` is the GNU utility option showing implementation version. Expect GNU Coreutils, with installed versions recorded (reference 9.7). If the command does not support the option or is missing, use local documentation or the paper alternative rather than guessing. `man chmod` and `man stat` are optional local documentation if present; follow Lesson 03 pager rules, quit with `q` within 30 seconds, no installs. This lesson's examples use GNU stat `-c`; BSD/macOS stat is not interchangeable. Do not share actual resolution paths. These inspections need no cleanup.

**Card B — verify physical root and workspace settings (R).** `pwd -P` prints the physical current directory. Compare privately against the actual recorded ROOT from Lesson 03; it must match exactly. `ROOT` is a recorded shell variable, not the literal word ROOT or the system root `/`.

```bash
pwd -P
umask
```

`umask` without a mode displays the current mask; typical Bash output is `0077` under the teaching contract. Leading zero does not change its octal value. Both commands should return 0; if cwd mismatches or mask differs, stop and return to approved Lesson 03 setup rather than changing a persistent configuration. You may use the approved `cd -- "$ROOT"` recovery only when the recorded root is known, verified and authorized; after changing directory, rerun `pwd -P`. `cd` changes session-local working directory; quotes preserve spaces and `--` ends options for Bash cd. No unverified variable may be used as a path. Do not navigate outside the approved root to experiment.

Inspect workspace and sample parents (private output):

```bash
ls -ld -- . scratch data logs scripts out
```

`-l` gives detailed metadata, `-d` lists named directories themselves instead of their contents, and `--` ends options. `.` is the current physical workspace root; the other operands are its known children. Expect directories of the intended identity and owner-only permissions as set up in Lesson 03 (normally 700), no symbolic links, unexpected access-control markers or unusual security/mount conditions. Verify approved physical ancestors and environment separately; this listing is not a proof of mount isolation or absence of every policy. Stop on any unexpected directory or link. Directory link counts vary, unlike the newly created regular file's expected single link. Avoid listing unrelated directories.

```bash
df -Pk .
```

GNU df `-P` requests POSIX-style output, `-k` uses 1024-byte blocks, `.` scopes the report to the filesystem containing the workspace. Status 0 normally. Require available blocks ≥102400 KiB (=100 MiB) and the workspace budgets above before any new file creation. Capacity display is a measurement, not a guarantee of write success; quotas or other restrictions may apply. Record only pass/fail, not mount/device names or actual private paths. No cleanup required.

### 7.3 Input fixture identity and integrity

Use exactly Case G from Lesson 03. Do not reinitialize it over existing data. The original seven files are immutable for this lesson in the sense that their contents, owners and mode bits must not be changed by our activity; read access can affect access timestamps. If original fixture preparation was incomplete, return to Lesson 03 and create a fresh approved root. The learning journal remains separate from the sample workspace.

```text
ROOT/
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── logs/events.log
├── out/           (may contain verified earlier lesson outputs)
├── scratch/       (may contain verified earlier lesson artifacts)
└── scripts/report.sh
```

**Card C — baseline input verification (R).** Before and after the experiment inspect the following named original files. Confirm each is a known, owned regular file, not a symlink, and its parent is the expected private directory. Check content size against the table and preserve the initial metadata record privately; if any original input differs, stop. This is not an authorization to correct its permissions or recreate it in place.

```bash
ls -l -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

`-l` detailed listing; `--` prevents options from operands; single quotes protect the filename with spaces. Seven explicit operands; no glob or recursion. Expect seven regular-file entries, no links or unexpected permission/owner change. Under the basic Lesson 03 creation assumptions each original is normally 600. Compare actual mode rather than silently normalizing it. If a known earlier exercise changed only an approved output, that does not authorize changing these seven. Status 0 normally.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

GNU sha256sum computes SHA-256 of each named input; `--` ends options; the quoted operand is one path. Expected seven hash/name lines, status 0. Compare each relative path and hash with the supplied reference ledger below. A matching hash is strong content-integrity evidence, not an ownership, permission or provenance guarantee. Hash output depends only on supplied bytes; actual metadata must be checked separately. If utility unavailable, use documented/manual fixture verification and mark hash evidence U; do not fabricate a match.

| Original Case G path | Bytes | Supplied SHA-256 (ASCII/LF, trailing LF) |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Total original logical content: 662 bytes. There are seven original files and the experiment adds one empty file (zero logical content bytes, but metadata and allocation may consume space). Earlier approved outputs count against the same limits. Do not regenerate or execute `scripts/report.sh`. If no Case G workspace is available, perform the calculation and synthetic trace only. Do not claim live observation.

## 8. Guided practical: one owned file, three verified modes

### 8.1 Goal, prediction and exact target

Your goal is to prove that a numeric mode assignment, a symbolic removal and a symbolic restoration produce the expected basic mode changes on one known object, without modifying any original source content or granting access to another category.

```text
Before:                          After:
ROOT/scratch/                    ROOT/scratch/
  earlier verified items          earlier verified items
  mode.txt absent                  mode.txt (regular file, 0 bytes, 600)

New file 600 -> chmod 600 -> 600 -> chmod u-w -> 400 -> chmod u+w -> 600
```

All commands below are in the common Bash environment of Section 7. No wildcards, output redirection, executable-bit grants or privilege escalation. Write each predicted value in the journal before executing. The procedure is performed once per fresh appropriate G root; if the exact target already exists (including a dangling link), stop. Do not use an existing file just because its name looks right. Do not delete it to force a repeat; use a fresh approved root if a fresh run is required.

### 8.2 Check the destination before creation

**Card D — absence guard (R).** In verified physical ROOT, check that `scratch` is the known owned ordinary directory with appropriate permissions (Section 7.2). The following Bash conditional command is a read-only test of exactly the prospective path, not a creation command:

```bash
[[ ! -L scratch && -d scratch && -O scratch && ! -L scratch/mode.txt && ! -e scratch/mode.txt ]]
printf 'preflight rc=%s\n' "$?"
```

`[[ ... ]]` is Bash conditional syntax; `-d` tests directory, `-L` tests symbolic link, `-O` tests ownership by effective UID, `-e` tests existence, `!` negates the following test, `&&` requires both conditions (short-circuiting where applicable). Testing both absence (`! -e`) and absence of link (`! -L`) prevents accepting a dangling link merely because its target does not exist. `printf` uses a literal format with `%s` replaced by the immediately preceding status and `\n` newline; `"$?"` preserves its value as one argument. Expect `preflight rc=0`. If 1, the test is false and no mutation is permitted. Other failure or unexpected result also stops work. The diagnostic print itself returns a new status. This guard supplements manual approval of all components, no concurrency, physical CWD, capacity, ownership and policy; it is not race-proof and cannot by itself establish safe filesystem identity. The check is not a reason to explore an unexpected link.

### 8.3 Create only the fresh empty sample

**Card E — create (W).** Purpose: prepare the disposable object for permission inspection. Requires Card D just passed, exact parent, no unexpected ACL/mount behavior, ordinary user, sufficient capacity and verified utility. Run once:

```bash
touch -- scratch/mode.txt
printf 'create rc=%s\n' "$?"
```

GNU `touch` on an absent path normally creates a zero-byte regular file. `--` terminates options; the only operand is the exact known new name. `printf` captures the touch status before any other command. Expect `create rc=0`, no ordinary output from touch. On error, stop; do not repeat if the file may have been created. A file already present would be a different touch operation (timestamp change). Do not touch original data. Noclobber protects certain shell redirections, not arbitrary touch operations.

**Card F — verify created object (R).** Before the first change and before every subsequent chmod, perform the following checks individually. They apply to exactly this sample; compare local results privately and record only role, permission digits, relation and status.

```bash
pwd -P
ls -ld -- scratch scratch/mode.txt
```

Expect exact physical root, normal private `scratch` directory and regular file `scratch/mode.txt`, no links or special/alternate-access indicators, expected owner, size zero, link count one. The first command is a Bash built-in; `-P` physical path. The second uses long format and `-d` to inspect the objects themselves. Status 0 for each. Stop before any further action if type, owner, link count, expected mode, path or size is wrong. Do not follow a symlink to verify it.

```bash
[[ ! -L scratch && -d scratch && -O scratch && ! -L scratch/mode.txt && -f scratch/mode.txt && -O scratch/mode.txt ]]
printf 'owned regular sample rc=%s\n' "$?"
```

In addition to Card D's operators, `-f` tests regular-file type. A symlink to a regular file could pass `-f`, which is why the explicit link rejection is present and manual parent checks must precede it. Expect `owned regular sample rc=0`. Nonzero stops all mutations. This condition does not test ACLs or hard-link count. Check those separately; only proceed in the approved non-concurrent trusted tree.

```bash
id -u
stat -c '%u' -- scratch/mode.txt
```

Compare the printed effective UID with the file owner's numeric UID. GNU stat `-c` selects a format, `%u` displays numeric owner, single quotes protect the format string and `--` ends options. Both commands should return 0; printed IDs must match and be nonzero under the approved ordinary-user session. Do not record or transmit the values. Record `owner_matches=yes` if actually observed. Ownership alone does not prove ability or authorization to change mode.

```bash
stat -c '%a %h %s' -- scratch/mode.txt
```

GNU stat `%a` prints octal access-mode digits, `%h` hard-link count, `%s` total logical size in bytes. Format fields are space-separated, literal and quoted. Status 0 normally; before the first change expect `600 1 0`. Before the second change expect `600 1 0`; before the third expect `400 1 0`. If unexpected mode/size/link count, stop rather than modifying it to match. Mode may include special bits if present; they are outside scope. The printed values and file-type inspection are complementary, not complete evidence of effective access under all policies. Normal creation from 077 was predicted, not assumed. On WSL/ACL/policy mismatch use Section 11's paper trace.

Record the sample identity by relative path and, if you want to verify the same object before and after, use the optional read-only exact-file inspection:

```bash
stat -c '%d %i' -- scratch/mode.txt
```

`%d` is device number in decimal and `%i` inode number. Compare values privately across this experiment; do not share them. Expected same pair if the object has not been replaced in this normal filesystem model; not an absolute cross-platform guarantee of identity. Exit status 0. Stop on mismatch. No other users or processes should be modifying the sample. These observations need no cleanup.

### 8.4 Numeric assignment to 600

**Card G — absolute basic mode (W).** Purpose: demonstrate explicit owner-only read/write mode on the new normal file, not broaden permissions. Immediately before the command repeat Card F (including the physical cwd and parent/target checks) and confirm 600, one link, zero bytes, owner and ordinary identity. Then:

```bash
chmod 600 -- scratch/mode.txt
printf 'numeric chmod rc=%s\n' "$?"
```

`chmod` is GNU Coreutils mode-changing utility; `600` is the octal mode operand (owner 6, group 0, other 0), `--` ends options, and `scratch/mode.txt` is the single file operand. Expect no normal chmod output and `numeric chmod rc=0`. If status nonzero or unexpected diagnostic, stop; do not elevate, change the parent or retry on another file. `chmod` can succeed even if the mode was already the requested value; this is a deliberate idempotent basic-mode demonstration under the normal-file assumptions, not proof that metadata timestamps never change.

```bash
stat -c '%a' -- scratch/mode.txt
```

Expect `600` and status 0. `%a` requests octal mode digits. Recheck link count and size via Card F; record actual result. If stat fails or result differs, stop. Do not proceed based on chmod status alone.

### 8.5 Symbolic removal of owner write

**Card H — relative restriction (W).** Purpose: remove only owner write from the same sample. Prediction: 600 (`110 000 000`) → 400 (`100 000 000`). Repeat Card F immediately before changing mode; require actual 600, unchanged object and all scope checks. Then:

```bash
chmod u-w -- scratch/mode.txt
printf 'remove owner write rc=%s\n' "$?"
```

`u` selects owner; `-` removes; `w` selects write. `u-w` is a symbolic mode, not a shell option. `--` ends option parsing before path; no other operand. Expect no ordinary output and `remove owner write rc=0`. This is a restriction, not a file deletion. No other permission is introduced. On unexpected output or failure, stop and record a sanitized diagnostic.

```bash
stat -c '%a' -- scratch/mode.txt
```

Expect `400` and status 0. In the simple model an ordinary owner can still read file bytes, but a new ordinary request to open for writing is not permitted based on its owner write bit. The file is empty. Do not try to write, redirect, delete, manufacture a failure, or run an access probe as another user; such tests are outside the required exercise. This mode change does not prove that all open descriptors have lost write access or that every other security rule is satisfied.

### 8.6 Restore owner write

**Card I — restore original allowed mode (W).** Purpose: restore the single sample to the approved 600 state. Repeat Card F, now expecting 400, one link and zero bytes; ensure actual identity, ownership and scope are still correct. Removing a data-write bit does not ordinarily remove an owner's right to change mode. Under normal conditions:

```bash
chmod u+w -- scratch/mode.txt
printf 'restore owner write rc=%s\n' "$?"
```

`u` selects owner, `+` adds, `w` is write; only the original owner write bit returns. Group and other remain zero. Expect `restore owner write rc=0`, no ordinary output from chmod. If restoration fails, stop, preserve the actual mode and seek authorized support; leave the sample as-is rather than granting broad permissions or changing ownership. The private sample can remain restrictive if restoration is not authorized or safe. Report the result honestly.

```bash
stat -c '%a' -- scratch/mode.txt
ls -l -- scratch/mode.txt
```

Expect first output `600`; second contains a normal regular-file type/mode `-rw-------`, one hard link, verified owner, zero bytes, known name. Actual owner/group names, timestamp and padding vary; do not reproduce them in public notes. Each command normally succeeds with 0; compare actual fields, not screen formatting. Repeat the full Card F check; `%a %h %s` must report `600 1 0` under the stated profile. No executable or extra category bits should appear.

### 8.7 Check content, input preservation and final inventory

**Card J — final independent verification (R).** Purpose: compare mode metadata with logical data size, then check the original fixture. First confirm the sample is still the correct owned regular file with the approved parent (Card F). Use a bounded count of the empty file:

```bash
wc -c < scratch/mode.txt
```

GNU wc `-c` counts bytes; Bash `<` connects the verified file to stdin (descriptor 0) without writing to it. Expected numeric output 0, status 0. This proves no logical content bytes were read from this empty regular file at the time, not that no allocation or metadata change occurred. If input cannot be opened, the shell reports a redirection error, not a reliable byte count. Stop on unexpected result. A byte-count result of zero does not mean the file is missing.

Use Card C again to compare seven original mode/owner observations and SHA-256 values. Do not alter original modes in order to repair a discrepancy. Inspect the named parent to document final state:

```bash
ls -la -- scratch
```

`-l` detailed mode; `-a` includes dot names; `--` ends options. Expect `mode.txt` plus only earlier known scratch items and directory entries `.` and `..`; do not assume scratch was empty because Lesson 10 may have created known outputs elsewhere. The controlled directory is small enough for the 20-line preview budget (check known inventory before running; if not, use the exact-file listing instead). Status 0 normally. No recursive listing. Do not delete anything here. Leave `mode.txt` at verified 600 for the learning record; final workspace cleanup follows Lesson 03/05. If an original differs, mark the task incomplete, preserve evidence and ask authorized support to determine the cause.

### 8.8 Guided evidence table (expected, not observed)

| Stage | Predicted mode | Predicted type/mode | Link count | Logical bytes | Expected change-command status |
|---|---:|---|---:|---:|---:|
| New file (normal umask 077) | 600 | `-rw-------` | 1 | 0 | 0 |
| Numeric chmod 600 | 600 | `-rw-------` | 1 | 0 | 0 |
| Symbolic u-w | 400 | `-r--------` | 1 | 0 | 0 |
| Symbolic u+w | 600 | `-rw-------` | 1 | 0 | 0 |

These are supplied expected results [S/C], not learner observations. Write your actual results beside them in the journal. Each row requires independently checked status, expected metadata and unchanged content. Verify all seven input hashes and compare original basic mode/ownership before/after separately. The exercise proves only scoped mode behavior for the chosen normal file and implementation, not universal authorization across platforms.

## 9. Troubleshooting and security reasoning

### 9.1 Diagnose without escalating

| Observation | Possible cause (hypothesis, not diagnosis) | Safe next action |
|---|---|---|
| `Permission denied` from path inspection | Parent search bit, ACL, access policy, wrong identity or wrong target | Stop; confirm ROOT and exact intended sample, review authorized environment or ask support. |
| `Operation not permitted` from chmod | Not owner, unsupported operation, policy or filesystem restriction | Stop; check actual owner/type and documented platform behavior. Do not elevate. |
| No such file or directory | Wrong CWD, typo, missing sample, invalid ancestor | Check physical cwd and exact parent using approved inspection. Do not create a replacement blindly. |
| Unexpected initial mode | Wrong mask, default ACL, nonstandard filesystem, existing file | Stop; do not normalize the unexpected target. Use fresh approved root or paper trace. |
| Mode appears to change but writes are still denied | ACL/mount/policy, path search rights or credential differences | Do not test writing here; explain that displayed bits are not complete effective access. |
| Mode unchanged after command success | It was already correct, implementation/filesystem semantics differ, or wrong target | Independently inspect exact sample and mode. Stop if mismatch. |
| `ls` shows `l` or link count above one | Unexpected symlink or hard-linked object | Stop without following or changing it. |
| Numeric owner doesn't match effective UID | Wrong object or identity | Stop; do not take ownership. |
| Unexpected extended marker or special mode | ACL, security context or special bits may affect interpretation | Stop live mutation; use documented sample. No ACL or context changes. |
| `stat -c` is unsupported | BSD/macOS stat or wrong resolved command | Check implementation/help; do not use GNU flags on a different utility. |
| Read-only filesystem error | Mount/policy prevents writes | Use paper route or approved existing Linux local filesystem. No remount. |
| Unexpected output, path, prompts, timeout | Unknown command behavior or environment mismatch | Stop; interrupt only own foreground task within bound; preserve sanitized result. |

Error text is implementation-dependent and can reveal personal paths, usernames or other details. Record a short sanitized error category and command/status, not a full terminal screenshot. Do not invent the cause from a message alone. Reconfirm path, identity, command version, metadata and intended operation; isolate read-only observations; use an approved fallback if uncertain. A permission restriction can be the system doing exactly what it was designed to do.

### 9.2 Why blanket permission changes are bad engineering

Consider a hypothetical application that cannot read a data file. A blanket broad grant may make one error disappear, but it can expose private data, allow unauthorized modification or let another process change an executable or configuration. The new policy has much larger scope than the original need. The correct engineering analysis determines the intended application identity, exact file and parent access, required operation, deployment policy and whether an authorized narrow change is appropriate. In this module the learner does not administer application access; document the reasoning and seek the proper authority.

A mode such as 777 permits the basic read/write/execute bits for all three categories. For a regular file it can unnecessarily add execution and write access; for directories the consequences include potential traversal and modification of directory entries (subject to other checks). Neither broad grants nor elevated commands guarantee task correctness. They can conceal a bad path or wrong identity rather than fix it. Permissions are neither encryption nor protection from all privileged identities. A least-privilege policy reduces unnecessary attack surface and accident impact, but does not replace isolation, auditing, validation or data protection.

## 10. Alternative platforms and access-control awareness

### 10.1 ACLs and security context

An access control list (ACL) can represent access rules for specific users or groups beyond the three basic categories. Linux POSIX-style access ACLs may include named user/group entries and a mask that limits certain entries' effective rights. If an extended ACL is present, the displayed group mode bits can correspond to an ACL mask rather than simply the owning-group entry. Changes to mode bits can interact with ACL entries. Do not try to infer an entire ACL from `ls -l`, or to reset an ACL using chmod. Some security controls are separate from discretionary mode bits: mandatory access-control policy, capabilities, mount restrictions, attributes and namespace boundaries can affect a request. A reported mode is useful evidence but not the complete policy.

### 10.2 Windows PowerShell (read-only alternative)

Windows security descriptors use different access-control mechanisms. NTFS commonly represents authorization with access control entries (ACEs) associated with security identifiers (SIDs); allow/deny rights, inheritance and access tokens can contribute to effective access. A three-digit Unix mode is not a complete equivalent. Administrator group membership and process elevation are distinct. Do not translate chmod into broad Windows grants.

**Card K — optional documented Windows inspection (R).** Requires an approved ordinary Windows PowerShell 5.1 or PowerShell 7.x on Windows, FileSystem provider, existing owned sample `data/labels.txt` in the approved native Windows learning folder, no symlink/junction/shared path and verified physical target by the approved method of Lesson 02. This is not the Linux sample `mode.txt` mutation. If no exact native sample exists, use the paper alternative; do not prepare a new copy simply to test permissions. The commands are not expected to work identically on every operating system running PowerShell.

```powershell
Get-Command Get-Acl
Get-Acl -LiteralPath 'data/labels.txt'
```

`Get-Command` inspects the command identity. `Get-Acl` retrieves a security descriptor, `-LiteralPath` prevents interpretation of wildcard characters by that parameter, and the single-quoted pathname is a literal string. On supported Windows versions expect an object whose default formatting may include path, owner and access entries; no deterministic numeric mode. Verify success and errors using PowerShell-specific conventions from Lesson 09 (`$?` is Boolean, `$LASTEXITCODE` is not the cmdlet status). Nonterminating errors and formatted output require context; stop if unexpected or unavailable. Do not share identity or access-rule details. No `Set-Acl`, `icacls` grants, administrator launch or Windows account changes. Limit to one small known descriptor; if output is unexpectedly large, stop and use the paper trace. Cleanup none.

### 10.3 WSL and Linux virtual machines

WSL 2 is a Linux environment in a managed VM integrated with the Windows host. On an approved Linux filesystem inside the distribution, the basic mode model normally applies, subject to the actual filesystem and policy. Windows-mounted filesystems (for example under `/mnt/c`) have behavior influenced by Windows access control, WSL metadata configuration and mount settings. Displayed Linux mode and actual effective host access can differ. A chmod command cannot grant more Windows access than the underlying authorized identity possesses. WSL is not automatically a security sandbox. Do not change metadata settings or test permissions on host-mounted paths. A conventional Linux VM also requires approved local storage, no shared host resources and ordinary user identity. If restrictions or ACL differences arise, choose paper practice rather than altering host policy.

### 10.4 macOS and other Unix-like systems

The permission-bit concepts are broadly useful across Unix-like systems, but utilities, ACL details, output and flags vary. On a permitted native macOS workspace, the locally documented `ls -l` normally shows mode information; BSD-derived stat commonly uses `-f '%Lp'` to report octal permissions. Do not assume GNU stat `-c` works. The following is a documentation-supported optional read-only illustration, not an execution requirement or instruction to make a new file.

```text
macOS illustration (paper-only): stat -f '%Lp' data/labels.txt
```

In a compatible implementation, `-f` selects output format and `%Lp` requests the permission bits in octal. Check local manual and version, because modifiers and output can vary. File ownership/ACL evidence differs. If only macOS is available, use the controlled synthetic trace, not an unverified mutation translation. Arrange an authorized Linux route for required live Bash competencies later. No package installation here.

## 11. Independent practice and paper fallback

Complete the prediction tasks without copying the guided answers. For a restricted filesystem the whole of this section can be completed on paper, with [S] supplied observations, [C] your calculations and [D] documented semantics. Do not label any synthetic observation [O]. The only permitted mutation remains the guided file in Section 8; the independent tasks do not create another file or make additional permission changes.

### 11.1 Challenge A — reconstruct the nine bits

For each mode, write the three octal digits, the corresponding binary triplets and the nine symbolic permission characters. For each synthetic regular-file pattern, reconstruct the mode from the triplets and independently convert the result back. State whether the owner could request data read, write and execute under the simple model. Do not run chmod on any of these examples.

| Task | Given |
|---|---|
| A1 | `rw-r-----` |
| A2 | `rwxr-x---` |
| A3 | 400 |
| A4 | 600 |
| A5 | 540 |
| A6 | `r--r-x---` |
| A7 | 701 |
| A8 | `---------` |

### 11.2 Challenge B — predict categories and directory operations

Use fictional identities A, B and C and no actual accounts. Assume ordinary credentials, no ACLs, no special bits, no extra policies and a reachable filesystem. A owns a regular file and belongs to its owning group. B is not owner but belongs to that group. C is neither owner nor a member of that group. Answer before looking at the key.

1. The regular file mode is 460. Which category matches each identity? Can A write because A also belongs to the group? Can B write? Can C read?
2. An accessible parent directory has selected bits `--x` and the child file has selected `r--`. Can a known child name be traversed and its bytes read? Can directory names be enumerated by ordinary directory-read operations?
3. The directory selected bits are `r--`. Can its entries be listed? Can a known child path normally be traversed?
4. A file has mode 400 for its owner, but that owner has write and search permission on its parent. Does the file's missing write bit by itself forbid unlinking its name? Identify at least two additional restrictions that might matter.
5. A file is writable, but the parent is not writable. Can modifying the file's bytes and renaming its name have different results? Explain.
6. A script has its execute bit set. What additional properties are required before it is safe and possible to execute? Why can an explicit interpreter invocation behave differently?
7. The owner removes their own data-write bit. Why can an authorized owner usually restore it without elevated privilege? What would make you stop?

### 11.3 Challenge C — reason about symbolic changes on paper

| Task | Initial mode | Requested symbolic change |
|---|---:|---|
| C1 | 600 | `u-w` |
| C2 | 400 | `u+w` |
| C3 | 640 | `g-r` |
| C4 | 750 | `u-x` |
| C5 | 640 | `g=rw` |
| C6 | 400 | `o+r` |

Calculate each resulting mode and identify which category changes. State whether it is a permitted live action on the specific lesson file at the relevant step of Section 8. If not, explain why it remains paper-only. A technically valid symbolic expression is not an authorization.

### 11.4 Challenge D — reconstruct the evidence and choose a safe action

The following is a supplied synthetic trace, not a record of your machine. Physical ROOT is the authorized path; identity is ordinary; owner relation is verified; local filesystem is compatible and not shared; all original hashes match. The first four rows describe a successful normal run. Rows E1–E5 are separate counterfactual cases, not subsequent operations.

| Trace | Precondition or action | Reported status | Reported observation |
|---|---|---:|---|
| D1 | Fresh file creation | 0 | `600 1 0` |
| D2 | Numeric mode assignment | 0 | `600 1 0` |
| D3 | Remove owner write | 0 | `400 1 0` |
| D4 | Restore owner write | 0 | `600 1 0` |
| E1 | Absence test | 1 | Prospective path already exists, type uncertain |
| E2 | Created-file inspection | 0 | `640 1 0` instead of 600 |
| E3 | Ownership inspection | 0 | Owner does not match effective UID |
| E4 | Restore command | nonzero | Permission-related diagnostic, actual mode still 400 |
| E5 | Final hash comparison | inspection succeeded | One original hash differs |

For D1–D4, reconstruct the exact role, operation, pre-mode/post-mode, what status establishes and what the three fields mean. Confirm that neither group nor other received new bits. For E1–E5, give the next permitted action, not a command to force success. Explain why status 0 in E2, E3 and E5 is not sufficient for verified task completion. Identify why the evidence in D1–D4 does not establish universal effective access or certify future changes to unrelated files.

### 11.5 Independent read-only check (if live activity succeeded)

In your approved Case G root, independently reproduce the interpretation of the final sample using only Card F, Card J and Card C, without repeating the mutation sequence. Before inspection write your predicted type, mode, UID relation, link count, logical size and original hash comparison. Verify the exact target, then record actual observations and status. Demonstrate that the file is an empty normal regular file with 600 and its owner matches, and that the original seven inputs are unchanged. Review the difference between observed mode and effective access. If the activity was skipped, substitute D1–D4 as supplied [S] evidence and label live inspection [U]. Do not create an unapproved file for this task.

### 11.6 Worked answer cards

**A:**

| Task | Mode | Bits (owner / group / other) | Symbolic | Owner ordinary file bits |
|---|---:|---|---|---|
| A1 | 640 | 110 100 000 | `rw-r-----` | read, write |
| A2 | 750 | 111 101 000 | `rwxr-x---` | read, write, execute |
| A3 | 400 | 100 000 000 | `r--------` | read |
| A4 | 600 | 110 000 000 | `rw-------` | read, write |
| A5 | 540 | 101 100 000 | `r-xr-----` | read, execute |
| A6 | 450 | 100 101 000 | `r--r-x---` | read |
| A7 | 701 | 111 000 001 | `rwx-----x` | read, write, execute |
| A8 | 000 | 000 000 000 | `---------` | none |

**B:** (1) A selects owner (4: read only), B group (6: read/write), C other (0: none). A cannot obtain write from the group bits in the simple model. (2) Known path traversal/read can be allowed, enumeration cannot normally be performed. (3) Names can generally be read, but traversal/stat through that path requires search; a tool trying to list full metadata may report errors. (4) No. Parent write/search is central; sticky-bit restrictions, immutable attributes, ACLs, read-only mounts and policy can still deny. (5) Yes; data modification and name changes affect different objects. (6) Format/interpreter, applicable read/execute permissions, mount and policy, trusted provenance/content and authorized behavior; an interpreter can read a non-executable script without directly executing its pathname. (7) Mode-change authority normally depends on ownership or applicable privilege, not file data-write permission; stop for any identity, path, type, policy or mode mismatch.

**C:** C1 400, owner write cleared; C2 600, owner write restored; only these two changes are approved in the exact guided sequence. C3 600, group read cleared; C4 650, owner execute cleared; C5 660, group read/write assigned; C6 404, other read added. All four latter examples are paper-only, even if a particular resulting mode is numerically familiar or looks restrictive. The only approved numeric command is the explicitly scoped 600 assignment in the guided sequence.

**D:** D1 creates a new ordinary empty file; D2 assigns 600; D3 clears the owner write bit, D4 restores it. The three fields are mode, hard-link count and byte size; all statuses report successful operations but require independent result inspection. E1 stop before creation; E2 stop on unexpected mode and investigate read-only or choose paper fallback; E3 stop on owner mismatch without taking ownership; E4 stop, leave private restricted file in actual mode, record sanitized result, seek authorized support; E5 preserve evidence and mark task incomplete. None warrants escalation, broad grants or overwriting an input. D1–D4 show only basic mode behavior for one owned object and assumed environment.

## 12. Engineering applications, trade-offs and learning evidence

### 12.1 Where this foundation is used

| Engineering situation | Relevant reasoning | Deferred implementation |
|---|---|---|
| ML training reads a dataset and writes artifacts | Separate dataset read access from output writes; protect original input | Service identities, storage IAM, artifact registry policy |
| Model inference loads configuration | Application identity needs specific config access, not global access | Secure configuration delivery and secret management |
| CI build produces executable artifacts | Trusted build context and executable format matter as much as mode | CI runner isolation, artifact signing, supply-chain controls |
| Batch data processing creates reports | Scoped parent access and write authorization; verify outputs | Transactional publication and distributed storage policies |
| Production debugging reports access denial | Determine identity, intended resource, operation and policy; do not indiscriminately elevate | Authorized incident response and access provisioning |
| Shared development repository | Collaboration rights are deliberate and scoped, not universal 777 | Group administration, ACL and repository controls |

These examples illustrate engineering needs, not production recipes or recommendations to apply particular octal modes. Linux mode bits are not the same thing as cloud IAM permissions, API scopes, database roles or container security policies, but least privilege and explicit identity/resource/operation reasoning transfer across those systems.

Least privilege can require more design effort than unrestricted access. Separate service identities, narrow roles and intentional ownership can make collaboration and deployments more complex. They reduce unintended data exposure and the impact of errors. The appropriate trade-off is an authorized, reviewable access model, not simply choosing the lowest number or enabling every bit. Permission changes should be reasoned about as state transitions with explicit verification; production change-control and automation are later topics.

### 12.2 Evidence discipline

Use the existing `learning-notes.md`, Section 7.13. Keep dated notes outside the sample data tree. Labels retain their module meanings: **O** actual learner observation; **D** documentation-supported; **C** calculated/manual expected; **S** supplied synthetic trace/input; **V** tested reference implementation (author, not learner); **I** hypothesis/inference; **U** unavailable. Do not replace an O with a copied S or V. An expectation is not an observed result. A screenshot with personal path/owner details is unnecessary.

| Evidence field | Your entry (blank until performed) |
|---|---|
| Case and relative time | |
| Platform, shell and installed utility version | |
| Root identity verified (yes/no, no private path) | |
| Ordinary authorized account confirmed (yes/no, no UID) | |
| Fixture and parent type/ownership/mode checks | |
| Predicted mode and binary calculation | |
| Exact reviewed command and effect class | |
| Actual stdout or sanitized diagnostic and immediate status | |
| Actual mode, link count, logical bytes | |
| Owner matches effective identity (yes/no/unknown) | |
| Independent verification method and result | |
| Original input hashes/mode/owner comparison | |
| Deviations, hypothesis and safe resolution | |
| Final sample state, cleanup disposition, remaining gap | |
| Evidence label and mastery score | |

Do not record actual UIDs, GIDs, names, inode/device numbers, hostnames, absolute paths, private ACL identities or real credentials. Relative sample paths and an owner-match relation are sufficient. Record `U` if a result cannot be obtained; do not mark “passed” merely because the expected table exists. Explain what a permission status, a mode field and a verified task each establish separately.

## 13. Knowledge assessment and mastery gate

### 13.1 Closed-notes questions

Questions 1–3 correspond to the module's required lesson reasoning. The remainder is supplementary formative practice.

1. Decode `640` and calculate the octal mode for `rwxr-x---` using the 4/2/1 weights.
2. Why does directory `x` differ from regular-file `x`? Why can parent directory permissions affect removal more directly than file data-write permission?
3. Why are `sudo` and indiscriminate 777 grants not appropriate universal fixes for access errors?
4. Distinguish UID, GID, PID, file ownership and effective process credentials.
5. In the simple model, do owner and group bits combine if the owner is also in the owning group? Explain.
6. Decode the first ten characters of `-rw-------`. What do the following listing fields usually indicate?
7. Derive 400 and 600 in binary and explain the exact changed bit.
8. Compare absolute numeric mode assignment, `u-w`, `u+w` and `u=rw` at the basic-bit level.
9. Predict new-file mode under 0666 requested and mask 077. Why must the actual mode be checked?
10. Which exact file is permitted to be created and changed here, and why must an existing or dangling-link path cause a stop?
11. Why check link count, physical parent, owner UID relation, mode and file size before each change?
12. Does a successful chmod status prove the intended access policy? How do you verify the actual change?
13. Why is chmod restoration possible for an ordinary owner when file data-write permission is absent?
14. Why is execute permission alone insufficient for safe script execution?
15. How can ACLs, security policy or open file descriptors complicate basic mode reasoning?
16. Compare PowerShell Get-Acl, GNU stat and WSL-mounted Windows filesystem behavior. Why is no permission-changing translation provided?
17. State the entire safe guided mode trace and expected final file size and group/other bits.
18. Name at least three stop conditions and the correct action for each. Explain why no important file may be changed to fix a lesson discrepancy.

### 13.2 Answer key

1. 640 = owner 6 (`rw-`), group 4 (`r--`), other 0 (`---`); 750 = 7 (`rwx`), 5 (`r-x`), 0 (`---`).
2. File x allows an execution request; directory x is search/traversal. Unlink changes a parent directory entry, so parent write/search and other restrictions matter.
3. They broaden authority or access beyond the intended need, can expose data, hide wrong identity/path and violate policy. Stop and diagnose narrowly instead.
4. UID/GID are identities, PID identifies a process; owner/group are object metadata; effective credentials (normally aligned with Linux filesystem IDs) help determine current process access.
5. No. In the simple model the owner category matches first; group bits are not automatically unioned with owner bits.
6. `-` normal regular file, `rw-` owner, `---` group, `---` other. Remaining fields normally include link count, owner, group, size, selected timestamp and name; additional markers vary.
7. 400 = `100 000 000`; 600 = `110 000 000`. Only owner write (weight 2) changes.
8. Numeric specifies target ordinary bits, symbolic subtracts/adds/assigns selected category bits; existing mode matters for relative changes, additional mode bits/ACLs can complicate.
9. Clear masked bits: `110 110 110` AND inverse mask `111 000 000` = `110 000 000` = 600. Programs may request other modes and inherited ACLs/mounts can affect results.
10. Only newly absent `scratch/mode.txt` in exact approved ROOT; existing objects may contain data or alias other targets. A dangling link may be missed by an existence-only test.
11. Prevent wrong target, other identity, link alias, unexpected object and stale assumptions; checks are scoped to trusted non-concurrent tree, not a complete security mechanism.
12. No; status is command completion information. Inspect with GNU stat `%a`, compare ls type/mode and owner, size and link count, verify original content and metadata. Additional policy determines effective access.
13. Ordinary owner generally has mode-change authority independently of file data-write bit, subject to policy and filesystem.
14. Required format/interpreter, path and access, security/mount restrictions and trusted content/authorization matter; execution is not a safety test.
15. ACL mask may affect displayed group bits, additional controls may restrict or bypass discretionary checks, existing open handles may retain prior access. A basic listing is not complete access evaluation.
16. Get-Acl reports Windows security descriptor; GNU stat reports Unix metadata; WSL Windows mounts may translate or store modes subject to Windows rights. No universal translation; no host policy change.
17. Create expected 600, numeric 600, remove owner write 400, restore 600; final zero bytes, group/other zero, one link, original seven inputs preserved.
18. Examples: elevated session, wrong physical root, existing destination, symlink, owner mismatch, unexpected ACL marker/mode/size, command error, timeout, input hash mismatch. Stop new operations, preserve sanitized evidence, diagnose approved read-only scope or seek support; no escalation, grants or modifications to original data.

### 13.3 Mastery requirements

Score supplementary closed-notes questions one point each; target at least 15/18, with correct answers to 1–3, 5, 7–13 and 17–18. This is formative, not a change to the authoritative module completion requirements. Score core tasks on the module scale: 0 = cannot perform/explain, 1 = needs guidance, 2 = independent explanation, correct prediction, verified observation (or explicitly authorized fallback) and safe reasoning. All safety gates are mandatory regardless of score.

To mark the lesson mastered, independently derive 640, 750, 400 and 600 using the bit weights; distinguish regular-file and directory permissions including name removal; explain ownership, effective access and least privilege; correctly verify the sample-only mode change or the labeled paper alternative on a restricted filesystem; reject unrestricted permission changes and escalation; complete the evidence record; and check original input preservation if live practice was performed. Independently solve the eight conversions and all guided predictions without consulting the key, then remediate any mistake. If live permission mutation is unsupported, note [U] for live execution and retain [D/S/C] for conceptual mastery. Do not use the fallback as proof of independently demonstrated live Bash competency for the module's separate live readiness gate. Record the specific gap and revisit date. No unsafe operation is a required demonstration.

## 14. Summary and downstream handoff

A Unix-like object's basic mode encodes three categories of three permission bits; each maps to one octal digit using read 4, write 2 and execute/search 1. The operating system interprets the bits according to the resource type and relevant process identity, with additional access-control and security checks. Directory traversal and changing names differ from reading or writing file data. `chmod` changes mode metadata, not ownership or content, and must be applied only to authorized exact targets. The guided 600 → 400 → 600 transition is a minimal safe state-change exercise for one empty owned sample. Least privilege requires explaining the needed operation instead of automatically broadening rights. Always independently verify the outcome and preserve the original data.

Lesson 14 applies the established ordinary-user, command-resolution and safe-observation practices to process and resource inspection with `ps`, `top`, `free`, `df` and `du`. Advanced user/group administration, ACL management, special mode bits, privilege configuration, shell-script execution (Lesson 17), and enterprise identity/security design remain in their designated downstream scope. Do not advance before explicit instruction.

[Previous lesson](12-environment-variables-path-and-command-resolution.md) · [Next lesson](14-ps-top-free-df-du-and-resource-inspection.md)
