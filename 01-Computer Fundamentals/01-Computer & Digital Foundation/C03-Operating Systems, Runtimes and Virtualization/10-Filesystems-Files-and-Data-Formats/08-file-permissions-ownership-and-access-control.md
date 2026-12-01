# 08 — File Permissions, Ownership and Access Control

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 08 — File Permissions, Ownership and Access Control

## 1. Introduction and purpose

Imagine a team has a dataset, a configuration file and an output directory. The training application needs to read the dataset; a data maintainer needs to update it; an unrelated user should not read or modify it. The application may know the correct pathname and the file may exist, but neither fact establishes authorization. The operating system must decide whether a particular operation is permitted for the identity requesting it.

File permissions are rules describing allowed operations on filesystem objects. Ownership associates an object with an account and, in Unix-like models, a group. Access control is the broader mechanism for evaluating the requesting identity, the operation, the object's security information and applicable policies. Ownership is one input to that evaluation, not a universal permission to do everything.

An analogy is an office archive: an employee may know which room contains a document, have permission to enter the room, and still lack permission to read or change the document. Conversely, permission to read a document does not necessarily grant access to the room containing it. The analogy is limited because actual operating systems also support open references, privileges, inherited policies and different filesystem implementations.

This lesson teaches you how to reason about those rules, not how to administer accounts or modify security settings. You will calculate Unix-like permission modes, solve access decisions on paper, and optionally inspect a known owned synthetic file using a read-only interface. No elevated privileges, permission changes, ownership changes, access probes against restricted data, or security experiments are required.

## 2. Prerequisites, objectives and study method

### 2.1 Recall before starting

| Earlier material | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary digits, base eight, addition and place value. |
| Module 08 — Operating Systems and Process Management | User accounts, processes, user/kernel mode, system calls and controlled access. |
| Lessons 01–03 | Regular files, directories, paths, lookup, hidden names and extensions. |
| Lessons 04–06 | Metadata, scoped file identity, filesystem differences, hard links and symbolic links. |
| Lesson 07 | Opening a resource, access modes, OS-managed references and error handling. |

If needed, revisit [Lesson 02](02-absolute-relative-paths-and-working-directory.md), [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md), [Lesson 06](06-inodes-hard-links-and-symbolic-links-intuition.md) and [Lesson 07](07-file-descriptors-handles-and-open-read-write-close.md).

**Entry diagnostic (closed notes):**

1. Convert binary `110` to decimal.
2. What is the difference between a regular file and a directory?
3. Does hiding a file prevent an authorized process from reading it?
4. What is the difference between a file's metadata and its payload?
5. Can the same filesystem object have two names?
6. Does opening a file in a library's read-only mode independently establish OS authorization?

**Key:** 1. `4 + 2 = 6`. 2. A regular file provides a byte sequence; a directory organizes names and references to objects. 3. No. 4. Metadata describes/manages the object; payload is its content bytes. 5. Yes, under supported hard-link semantics. 6. No; the OS must permit the requested operation and other prerequisites must hold. Correct all six before continuing. This recall exercise supplements, rather than replaces, the module entry diagnostic.

### 2.2 Learning objectives

After studying this lesson, independently:

- Explain permissions, ownership, users, groups and process credentials.
- Draw the access-decision flow from a requesting process through an OS interface to a filesystem object's policy.
- Decode and encode ordinary nine-bit Unix-like permission representations using symbolic, binary and octal notation.
- Convert `0640`, `0750` and `0754` in both directions and solve the original six-case access matrix.
- Distinguish regular-file read/write/execute from directory list/search/name modification; explain why ancestor search and parent-directory rights matter.
- Select the applicable owner, group or other class under the simple model without incorrectly combining classes.
- Explain Windows access tokens, security descriptors, DACLs and ACEs at awareness depth, including inheritance and limitations of incomplete inspection.
- Apply least privilege to a dataset scenario and diagnose a denied operation without weakening security controls.
- Produce a sanitized observation or supplied-case permission worksheet, with assumptions and unavailable information clearly labeled.

### 2.3 Study sequence and depth

Read the access-control model first, then learn the three permission bits, calculate the three-digit modes, and solve access decisions. Redraw the mechanism without notes. Complete the paper exercises before reading their keys; use the optional inspection route only after the safety preflight. Record a teach-back, diagram, calculation, discrepancy and retest in [learning-notes.md](learning-notes.md).

M = independently master; A = explain at awareness level; D = defer implementation. Ordinary permission calculation, file/directory distinctions, simple class selection, least privilege and safe evidence are M. Extended ACL internals, special bits, privilege overrides, remote sharing rules and detailed Windows evaluation are A. Account administration, permission modification, security-policy implementation and systems programming are D.

## 3. Fundamental terminology and mental model

| Term | Meaning in this lesson |
|---|---|
| OS | Operating system: mediates applications' access to resources. |
| User account | A system-recognized identity associated with a person or service. |
| Process | A running program operating with a security context. |
| Group | A named identity grouping used in access policy. A user can belong to multiple groups. |
| UID / GID | User identifier / group identifier in Unix-like environments. IDs have an applicable system or namespace scope. |
| Owner | Account associated with a filesystem object; not necessarily its creator or current reader. |
| Group owner | Group identity associated with the object in the Unix-like model. |
| Permission | A right or policy component relevant to an attempted operation. |
| Authentication | Establishing or verifying an identity. |
| Authorization | Deciding whether an identity may perform a particular operation. |
| DAC | Discretionary access control: access is governed by object-associated policy that authorized parties can manage. |
| ACL | Access control list: entries describing permissions for applicable identities. |
| ACE | Access control entry; in Windows, an entry can describe allowed or denied access, among other kinds of entries. |
| DACL | Discretionary ACL in Windows, used in determining allowed/denied access. |
| SID | Security identifier in Windows. |
| Least privilege | Grant only the access required for an authorized task, within its required scope. |
| Effective access | What a particular process can actually do under applicable policies, context and operation prerequisites. |

A filename is a way to identify a route through a namespace. The object reached by that route has metadata. Lesson 04 introduced metadata and Lesson 06 introduced aliases. Permissions in an inode-oriented model are associated with the object, not independently attached to every hard-link name. However, reaching an object through different paths can involve different directories and thus different traversal checks.

```text
path A: dataset/data/records.csv ─┐
                                ├─> same file object (illustrative ID 42)
path B: alternate/records.csv ───┘       ├─ payload bytes
                                        └─ owner, group, mode, other policy
Each path has its own ancestor-directory lookup checks.
```

This is a supplied conceptual example (S), not a second path in the canonical dataset. Do not create aliases for this activity. The lesson's later inspection is restricted to expected regular files.

## 4. How an operating system makes an access decision

### 4.1 Architecture and request flow (M)

An application typically invokes a library or OS interface to open a file. The kernel evaluates the process's applicable credentials and the requested operation. It locates the object, checks necessary directory access and object-level restrictions, and returns an authorized reference or an error. Subsequent operations are also constrained by the opened access mode and applicable OS rules. A decision at open is not a promise that every later operation will succeed.

```text
Application / process
  |  identity + requested access + pathname
  v
OS file-access interface
  |
  v
Namespace lookup and required directory-search checks
  |  object located, or lookup denied/failed
  v
Object security policy + process credentials + other constraints
  |
  +--> allowed: create appropriate open reference / perform operation
  |
  +--> denied or failed: return error to application
```

This is a simplified logical sequence, not a mandatory kernel call order. Actual checks may be distributed across the path walk, filesystem, security subsystem and subsequent operations. File data may be in the OS page cache rather than read from the device; caching does not eliminate the security policy. Do not infer that a process has direct permission to raw storage simply because it can open a file.

A file-access failure is not necessarily an authorization failure. Missing files, invalid paths, unavailable mounts, incompatible sharing modes, resource limits and I/O failures also matter. The correct response is to identify the actual operation and error, verify the expected context safely and preserve data. Never solve an unknown failure by granting everyone broader access.

### 4.2 Assumptions for all ordinary Unix-like calculations

Unless a question explicitly states otherwise, assume a stable local Unix-like filesystem, an ordinary nonprivileged process, correct path and existing object, searchable required ancestors, no extra ACLs, no privileged override or capabilities, no mandatory security policy, no restrictive mount or immutable flags, and no concurrent changes. An allowed result means allowed by the stated ordinary mode rules, not a guarantee of successful I/O.

For a file with owner U and group G, compare the requesting process's relevant filesystem identity with U and group memberships with G. In the simple model:

```text
Does requesting user identity match owner U?
  yes -> select owner triad only
  no  -> does an applicable group match G?
           yes -> select group triad only
           no  -> select other triad only

Selected triad + requested rights -> ordinary mode decision
```

On Linux the actual filesystem UID/GID and supplementary groups are relevant; ordinary processes commonly have filesystem IDs corresponding to their effective IDs. We do not inspect or change those identities here. The selected class is not a fallback chain. If the owner lacks a required permission, one does not try group or others merely to obtain it. Extended ACLs can alter the evaluation; the diagram intentionally excludes them.

### 4.3 Ownership is not the same as effective access

Consider a supplied regular file `example.txt` with mode `0000` in the simple model. Its owner still has an identity relationship to the object but all three ordinary access triads contain no permissions. A new ordinary read request by that owner is denied by the mode check. The owner may have policy-management rights in some environments, and privileged processes or existing open descriptors may behave differently. None of those possibilities is a reason to alter the exercise or test restrictions.

A user's identity is also not automatically identical to every process they interact with. A service may run under a dedicated service identity. A container may have mapped IDs. A GUI can launch programs under a different context. Therefore, knowing the human user's name or seeing a file's owner is insufficient to establish what the actual workload can do.

## 5. Unix-like permissions: regular files versus directories (M)

The three ordinary permission symbols are `r` (read), `w` (write) and `x` (execute/search). Their meaning depends on object type.

| Symbol | Regular file | Directory |
|---|---|---|
| `r` | Read content bytes, subject to the access operation and other rules. | Read the list of entry names. |
| `w` | Modify content, subject to the opened mode and other rules. | Modify directory entries, such as adding or removing names, ordinarily with search permission and other required conditions. |
| `x` | Permission relevant to execution; executable format, interpreter, mount and security policy may also be required. | Search/traverse the directory; look up a known entry name. |
| `-` | Corresponding ordinary permission is absent. | Corresponding ordinary permission is absent. |

File execute permission does not make arbitrary text into a valid executable. Directory execute permission does not run a directory as a program. A directory's listing and its traversal are separate operations. A directory can be searchable but not listable, or listable without allowing lookup of its entries. A file manager may request several operations to render a complete view, so the displayed result may not match a prediction about just one operation.

### 5.1 Worked example: why a file with read permission can be inaccessible

S: a process is a non-owner group member of both objects below, all other ancestors searchable.

```text
dataset/                 directory mode 0740 (owner rwx, group r--)
└── records.csv          regular file mode 0640 (owner rw-, group r--)
```

1. Select the group class for `dataset/`: `r--`.
2. It may read entry names by the ordinary mode rule but cannot search the directory because `x` is absent.
3. Select the group class of `records.csv` only as a hypothetical object-level check: `r--` permits content read.
4. The pathname-based open still fails the required ancestor search condition. File-level read permission alone is insufficient.

This is a paper example. Do not create a restricted folder to test it.

### 5.2 Worked example: group search without list

S: directory `dataset/` has mode `0710`; the process is a member of its group, not the owner, and its ancestors are searchable. The known regular file inside has group read permission.

- Group mode `1` gives `--x`.
- Looking up the already known filename is permitted by the directory's ordinary mode.
- Listing names is not permitted by that mode, because `r` is absent.
- Creating/removing an entry is not permitted by that mode, because `w` is absent.
- Opening the known file for reading may pass the ordinary mode checks if all required ancestors and the file allow it.

This directly reinforces the `0710` example in the learning-notes register.

### 5.3 Removing a name is different from writing file bytes

Lesson 06 established that name removal and underlying object reclamation are different. Removing or renaming a directory entry generally requires the relevant parent-directory write and search rights in a simple POSIX model. It does not follow that the target file must itself have a write bit set. For a rename across directories, required rights in both source and destination parents matter.

S: `dataset/` mode `0770`, child `records.csv` mode `0440`, same owner/group arrangement, group non-owner requester, no special restrictions. The child cannot be modified by an ordinary new write request using its group bits. The group has `rwx` on the parent, so ordinary mode checks may permit removal of its entry. Conversely a writable file inside a searchable but non-writable parent can be modifiable while name removal is denied. Sticky-directory rules, ACLs, immutable flags, mount restrictions and other constraints can change the real outcome. Existing open references may also have independent lifetime rules.

**Safety:** these scenarios are for reasoning only. Never remove, rename or modify a real file to test access. A read-only file is not automatically protected against deletion by every process. Use appropriately designed directory policy and independent backups in real systems.

## 6. Symbolic, binary and octal permission calculations (M)

### 6.1 Reading the representation

An ordinary mode has nine permission positions: three for owner, three for group and three for others. In a common `ls -l` display, the first character represents the object type, not one of the permission bits.

```text
-rw-r-----
| |  |  |
| rw- r-- ---
|  U   G   O
regular file

drwxr-x---  (directory type marker d; permissions read separately)
```

For clarity, the canonical directory example used below is `drwxr-x---`, which has owner `rwx`, group `r-x`, others `---`. The leading `d` indicates a directory; a leading `-` indicates a regular file in this display. A trailing indicator may signal extended security information (for example an ACL marker on some platforms); it is not an additional ordinary `rwx` bit. Special bits can alter the displayed execute positions; see awareness notes below.

### 6.2 Formula and complete triad table

Let `R`, `W`, and `X` be indicators taking values 0 (absent) or 1 (present). The octal digit for a single class is

```text
p = 4R + 2W + X
```

Here 4, 2 and 1 are the binary place weights `2^2`, `2^1`, and `2^0`. Octal is base eight; one octal digit can represent three binary bits. These weights are numeric encodings, not relative security importance or the number of authorized users.

| Symbolic triad | Binary bits | Calculation | Octal digit |
|---|---|---|---:|
| `---` | `000` | 0+0+0 | 0 |
| `--x` | `001` | 0+0+1 | 1 |
| `-w-` | `010` | 0+2+0 | 2 |
| `-wx` | `011` | 0+2+1 | 3 |
| `r--` | `100` | 4+0+0 | 4 |
| `r-x` | `101` | 4+0+1 | 5 |
| `rw-` | `110` | 4+2+0 | 6 |
| `rwx` | `111` | 4+2+1 | 7 |

For ordinary permission digits `u`, `g`, and `o`, the notation `0ugo` is a conventional way to display the mode in this lesson, with a leading zero indicating the ordinary octal representation. As a number its decimal value is `64u + 8g + o`. For a four-octal-digit full mode, the first digit may represent special mode bits; all examples here set it to zero. The file type is not encoded in these three ordinary permission digits. These examples are mathematical notation, not commands.

### 6.3 Worked examples: symbolic to octal

**Example A — regular file `-rw-r-----` (required).**

1. Separate the type marker `-` from permissions.
2. Split the remaining nine characters: `rw-`, `r--`, `---`.
3. Owner: binary `110` = `4+2+0=6`.
4. Group: binary `100` = `4+0+0=4`.
5. Others: binary `000` = `0`.
6. Combine the digits to get `0640` (octal). Owner can read/write; group can read; others have none, under the assumptions. Numeric decimal value: `6×64+4×8=416`. Do not confuse decimal 416 with a printed permission mode.

**Example B — directory `drwxr-x---` (required).**

- Owner `rwx` = `111` = `7`.
- Group `r-x` = `101` = `5`.
- Others `---` = `000` = `0`.
- Mode `0750`. The owner can list/search and ordinarily modify entries; group can list/search but cannot create names; others lack those directory rights. The type marker is `d`.

**Example C — regular file `-rwxr-xr--` (required).**

- Owner `rwx` = `4+2+1=7`.
- Group `r-x` = `4+0+1=5`.
- Others `r--` = `4+0+0=4`.
- Mode `0754` (octal). Group can read and has the execute bit, not write; others can read. Real execution additionally requires a suitable object and environment.

### 6.4 Worked examples: octal to symbolic

Use the triad table or reconstruct each digit using its binary weights. Do not convert all three digits into a single sum of rights.

| Given mode and supplied type | Owner | Group | Others | Complete display |
|---|---|---|---|---|
| `0640`, regular | `rw-` | `r--` | `---` | `-rw-r-----` |
| `0750`, directory | `rwx` | `r-x` | `---` | `drwxr-x---` |
| `0754`, regular | `rwx` | `r-x` | `r--` | `-rwxr-xr--` |
| `0710`, directory | `rwx` | `--x` | `---` | `drwx--x---` |
| `0000`, regular | `---` | `---` | `---` | `----------` |
| `0600`, regular | `rw-` | `---` | `---` | `-rw-------` |
| `0777`, directory | `rwx` | `rwx` | `rwx` | `drwxrwxrwx` |

The last row illustrates broad ordinary permissions on paper only. It does not mean that every operation will succeed, and is not a recommendation to configure anything that way.

### 6.5 Checking a request that needs multiple rights

For a selected triad, every required ordinary bit must be present. For example group `r-x` has `R=1,W=0,X=1`; a request needing read and search passes those two bit conditions. A request needing write and search does not. One cannot add owner write to group search to make the request pass.

S: a regular file has mode `0040` and its owner is also a member of the owning group. For a new read request, select owner digit `0`, not group digit `4`. The owner's ordinary read request is denied in this model. A distinct non-owner group member passes the file-level read check. This intentionally unusual mode illustrates the selection rule; do not apply it to a file.

## 7. Required original access-control matrix

The following supplied table uses the simple model assumptions in §4.2. It is the original roadmap matrix. Cover the last column and solve each row by identifying the object type, applicable class, required rights and missing bits.

| S — simple model | Class | Attempt | Result under assumptions |
|---|---|---|---|
| regular file `0640`, ancestors searchable | owner | write | allowed by mode |
| same | group member not owner | read | allowed by mode |
| same | group member not owner | write | denied |
| same | others | read | denied |
| directory `0750` | group | list known contents/traverse | allowed by r and x |
| directory `0750` | group | create a name | denied by lack of w |

For the directory rows, interpret group as an applicable group member who is not the owner. The phrase “list known contents/traverse” means the group has both listing and searching bits; it does not guarantee the ability to read every child file's bytes.

**Reasoning:** `0640` decodes to `rw- / r-- / ---`. The owner's `w` passes; the non-owner group member's `r` passes but their `w` is missing; others lack `r`. `0750` decodes to `rwx / r-x / ---`. The group has `r` and `x`, so the ordinary list and search checks pass. It lacks `w`, so creation is denied. Required ancestor conditions are assumed. Nothing in this table is an actual measurement or permission test on the learner's device.

## 8. Additional access controls and Windows awareness (A)

### 8.1 Why ordinary bits do not describe every policy

Some Unix-like systems implement additional ACL entries, including named-user and named-group permissions and masks. In some ACL implementations a mask limits applicable entries. A displayed mode can therefore summarize only part of the decision. The special mode bits include set-user-ID, set-group-ID and sticky behavior. For example, a sticky directory can restrict removal or renaming of names beyond ordinary write/search checks. Exact behavior depends on platform, object type and policy. Do not calculate special bits, change masks, create privileged executables or administer ACLs here.

Other restrictions include read-only mounts, operating system mandatory policies, file attributes, application-level authorization, sharing rules, and privileges. A process with a relevant privilege may bypass certain ordinary checks, but not necessarily every security restriction. An application already authorized to read data may disclose it if compromised. Filesystem permissions do not independently prevent such disclosure, nor do they encrypt the bytes. A hidden name and a filename extension are not security controls.

A permission policy may be evaluated at open time; an existing descriptor may retain access after a mode change under some operating systems. Do not infer revocation of existing references from a later inspection of mode bits. This lesson neither changes permissions nor tests revocation.

### 8.2 Windows security descriptors and ACLs

Windows native file security uses a different model. On filesystems supporting Windows security descriptors, an object can have a security descriptor containing owner information and discretionary access-control information, among other fields. The requesting thread or process has an applicable access token containing security identifiers and privileges. A DACL can contain ordered ACEs for users and groups, with rights that may include reading data, writing data, deleting, traversing directories and reading or modifying security information. Inheritance can supply applicable entries from a parent when creating objects, subject to configuration and inheritance flags.

```text
Windows access request (requested rights)
        |
        v
Applicable access token (user/group SIDs, privileges)
        |                     object security descriptor
        +--------------------> DACL / applicable ACEs
                                    |
                                    v
                            OS access evaluation
                              allow / deny
                       other constraints also apply
```

This conceptual flow omits implementation details and does not imply that Windows repeats a Unix owner/group/other selection. The system considers the requested rights, applicable token identities, ACE types, order and other security rules. An explicit deny is not accurately modeled as a universal rule that ignores ordering and prior decisions. A DACL that is absent and a present but empty DACL are different security states; do not experiment with either. Windows sharing settings for opened handles can independently cause an open to fail. In a network share, additional share-level policy may matter. Directory traversal semantics also have Windows-specific rules and privileges; do not transplant the Unix table to Windows.

**Illustrative Windows scenario (S):** assume a DACL explicitly grants a `training-readers` group data-read rights on a file, with no applicable ACE granting data-write rights to a particular group member. Under this restricted scenario and assuming all other conditions permit, the read can be authorized and the write is not authorized by the DACL. If other relevant entries or privileges are unknown, actual effective access is U, not a guaranteed result. Never use this illustrative scenario as an ACL configuration procedure.

### 8.3 Model comparison

| Dimension | Ordinary Unix-like mode model | Windows ACL awareness |
|---|---|---|
| Identity | Relevant user and group identities | Applicable access token and SIDs |
| Representation | Three ordinary `rwx` triads | Security descriptor with applicable ACEs and rights |
| Evaluation | Select one class in the simplified model | Evaluate requested rights and applicable ACEs in order, subject to OS rules |
| Directory rights | List, name modification, search separated by bits | More granular directory-specific access rights and policy |
| Ownership | One input to ordinary policy; not permission bypass | Owner relationship and security-policy rights; not unlimited content access |
| Extensions | ACLs and special bits may supplement the model | Inheritance, privileges, sharing and other controls may apply |
| Scope | Varies by OS, filesystem, mount and identity context | Varies by filesystem support, environment, token and policy |

Lesson 05 showed why filesystem capability matters. FAT-family removable filesystems may not store the same native owner/ACL information as NTFS or typical Linux filesystems; the OS may present emulated or mount-derived permissions. A copied file can receive different security metadata depending on destination and utility. Do not assume a source ACL survived a transfer. Native Windows ACL inspection does not imply the same security model is available on every volume.

## 9. Least privilege, industry applications and trade-offs

Least privilege means choosing access according to the actual task, not granting maximum access and hoping that programs use it responsibly. A useful design workflow is to identify the asset, the authorized identity, the necessary operation, the minimum scope, the required duration and how failures are reported. Then an authorized administrator implements and verifies the policy under the relevant platform. Implementation is deferred; your task here is to reason about the intended rights.

### 9.1 Supplied AI/data engineering scenario

A training service consumes an approved dataset and produces results. A maintainer publishes updated data. An evaluator reads generated outputs. An unrelated process has no authorized task in the workspace.

| Identity / role (S) | Dataset | Output location | Rationale |
|---|---|---|---|
| Training service | Read approved contents and traverse required directories | Create/write own outputs as required | It must not silently modify source training data. |
| Data maintainer | Authorized publication and update operations | No access unless job requires it | Separate data ownership from model execution. |
| Evaluator | No access unless needed for approved evaluation | Read relevant results | Limit evaluation identity to necessary artifacts. |
| Unrelated process | No authorized access | No authorized access | No business requirement. |

This is an intent matrix, not a concrete mode or ACL specification. Directory traversal, service identities, group membership, application policy, sharing, audit and error recovery require separate design. Avoid using real confidential data for practice. For canonical G/I/P/M work, do not change the existing sandbox permissions.

```text
approved data  --read--> training workload --write--> output artifacts
     ^                                                |
     | authorized publication                         | authorized read
 data maintainer                                   evaluator
```

Arrows represent intended access, not proof of effective access. A dataset may be readable but contain invalid records; file permissions do not establish format validity, content integrity, authenticity or durability.

### 9.2 Downstream engineering transfer

- Software/backend engineering: open files with the needed access only, handle errors, keep application-level authorization separate from OS rights.
- Data engineering: separate source, configuration, work and output directories; prevent accidental writes to raw datasets and avoid inconsistent metadata assumptions after copying.
- ML and deep learning: training workers may need read access to input data and write access to checkpoint locations; restricted identities reduce unintended changes.
- DevOps, SRE and platform engineering: services run under defined identities; investigate a denied operation by checking its intended path and policy, not weakening all permissions.
- MLOps, GenAI and agentic systems: model artifacts, retrieval indexes, agent tool workspaces and evaluation evidence may have different access needs. OS permissions do not replace tool-level authorization or tenant isolation.
- Distributed systems and AI infrastructure: container identity mappings, network storage and host policies can differ; local Unix bits alone are not a complete security architecture.

Trade-offs include configuration complexity, portability, maintenance overhead, additional policy-evaluation and operational troubleshooting effort. More granular rights can reduce the impact of a mistake, but introduce more relationships to understand and test. Overly restrictive access can prevent legitimate workloads; overly broad access can lead to unintended modification, disclosure or deletion. Do not interpret either outcome as a reason to remove safeguards without an authorized review.

## 10. Safe inspection and evidence worksheet

### 10.1 Mandatory preflight and boundaries

Use the safety contract in [README.md](README.md). Select one normal-account route. A private, local, non-synced, learner-owned sandbox is required for optional live inspection; never work in a system folder, curriculum source tree, shared or production folder, network mount, unknown link or reparse-pointed location. Use only a known synthetic regular file and its expected directory. If the case dataset has not been prepared, do the supplied worksheet instead of creating the guided dataset early.

The module ceilings still apply: at least 128 MiB free, at most 32 MiB logical workspace contents and 100 created files; canonical dataset nine regular files, each at most 1 MiB, total at most 4 MiB. This inspection creates no dataset files and performs no archive operations. The archive ceiling for later labs is one self-created ZIP, at most 4 MiB compressed and 4 MiB declared expanded, nine expected regular file entries and at most ten expected directories, subject to the roadmap allowlist. One foreground operation at a time, stop after 30 s if it has not completed. These are procedural limits, not an enforced OS memory or CPU sandbox.

Stop on ambiguity, access denial, unfamiliar security prompt, unexpected process, untrusted object, insufficient free space or boundary violation. Cancel normally. Do not change access, take ownership, elevate privileges, install a tool, mount a volume, repair data or test a restricted access path. Use the paper alternative. Never publish usernames, group names, SIDs, ACL details identifying real accounts, real absolute paths or device identifiers.

### 10.2 GUI route (preferred)

1. Confirm the selected path is in the safe workspace and is a known regular synthetic file. Use case-level aliases in your notes.
2. Windows: File Explorer → Properties → Security, if available. Inspect only; do not open Edit or apply changes. Note whether owner information and access entries are visible, and the meaning of a displayed right. If effective rights cannot be determined from the view, mark U. Close without modifications.
3. macOS: Finder → Get Info → Sharing & Permissions, if present and accessible. Inspect only; do not unlock settings or change sharing entries.
4. Linux: file manager → Properties → Permissions, if available. Inspect ownership and displayed read/write/execute access. Do not toggle options.
5. Record the platform, tool and object type, the observed permission representation in sanitized form and a limitation. Do not test denied operations. Reading metadata may involve OS activity, but these steps do not intentionally modify permissions or contents.

GUI labels and availability vary by OS, filesystem and version. One platform route is sufficient. Do not claim a POSIX octal value from a Windows ACL display unless a separately defined mapping exists (not covered here).

### 10.3 Optional terminal route (no shell prerequisite)

Only if the terminal is familiar and already available. First navigate visually to the verified case sandbox root, confirm the expected objects and that no component is an unknown link, then open an ordinary terminal there. These commands assume the organized canonical case `dataset/data/records.csv` already exists. If not, stop and use paper. Do not paste illustrative absolute paths. No installation or configuration is required.

Linux/macOS, verify the current folder first (inspect privately):

```sh
pwd
```

`pwd` prints the working directory. A mismatch with the confirmed case root means stop; do not guess where to run the next command. Then inspect the directory itself and the selected file:

```sh
ls -ld dataset dataset/data/records.csv
```

`ls` lists filesystem entry information; `-l` requests a long display and `-d` reports the directory entry itself rather than listing its contents. The two literal relative arguments identify expected objects. This is read-only inspection, not a recursive scan or access modification. Output commonly begins with a type/mode field, then link count, ownership, size and timestamp fields, depending on implementation. A displayed extended marker may require additional context; mark ACL status U if uncertain. Do not copy raw output containing identities.

Windows PowerShell (only an ordinary session), verify the case folder:

```powershell
Get-Location
```

If it reports the expected filesystem location, and the file is confirmed as above, inspect:

```powershell
Get-Acl -LiteralPath 'dataset/data/records.csv'
```

`Get-Acl` retrieves the object's security descriptor, if supported and authorized. `-LiteralPath` treats the supplied path as literal rather than interpreting wildcard patterns. The result may show owner and access information; default formatting can truncate entries. Do not request auditing information, edit permissions or elevate to retrieve inaccessible details. The command does not establish effective access by itself. If it fails, use GUI or supplied evidence. Do not record raw SIDs or security descriptors.

All command outputs are platform-dependent. Compare the actual tool and display definitions, not an imagined exact string. No cleanup command is needed; close the viewer or terminal and leave the original sandbox intact. Later lab instructions manage case-specific files.

### 10.4 Supplied worksheet alternative (S/C, not observations)

Assume the same simple model as §4.2. These rows are deliberately synthetic, not canonical fixture metadata.

| Alias path | Type | Owner / group aliases | Supplied mode | Interpretation (C) |
|---|---|---|---|---|
| `dataset/` | Directory | `U1 / G1` | `drwxr-x---` | `0750`; group can list/search, not create. |
| `dataset/data/records.csv` | Regular file | `U1 / G1` | `-rw-r-----` | `0640`; group can read, not write. |
| `dataset/docs/notes.txt` | Regular file | `U1 / G1` | `-rw-------` | `0600`; group has no ordinary content rights. |

The intermediate `dataset/data/` and `dataset/docs/` directory permissions are not supplied. Their required search rights are U. Therefore a non-owner group member's complete pathname-based access to `records.csv` cannot be confirmed from the shown rows alone, even though the object's read bit permits it. For a calculation exercise explicitly assuming those ancestors searchable, ordinary mode permits a read of `records.csv`. This is a demonstration of why a partial inventory is not an effective-access proof.

### 10.5 Learner worksheet (leave unknown fields unfilled or U)

Use S (supplied), C (calculated), D (documented), O (actual observation), I (inference), U (unknown). V identifies author verification if separately supplied, never learner evidence. For each measurement make one evidence entry in `learning-notes.md`.

| Field | Your record |
|---|---|
| Date and platform / filesystem if known | ___ |
| Safe workspace preflight / fallback reason | ___ |
| Tool and version if exposed | ___ |
| Alias path, object type | ___ |
| Evidence label O or S | ___ |
| Mode or sanitized ACL observation | ___ |
| Owner/group aliases, if visible | ___ |
| Extended ACL indicator, visible or U | ___ |
| Calculated triads and octal (C), if applicable | ___ |
| Identity class and assumed operation | ___ |
| Required ancestor / other policy limitations | ___ |
| Mode-based decision or conditional inference (I) | ___ |
| Effective access unknown fields (U) | ___ |
| Teach-back, mistake, correction, retest | ___ |

Do not infer permissions from a file's hidden status, extension, folder name or owner alone. A supplied matrix is sufficient for Lesson 08's inspection competency if the live route is unavailable, but it must remain labeled S/C. It does not replace the later live hash and restore gate. No simulated row may be submitted as O.

## 11. Common misconceptions and diagnostic reasoning

| Incorrect belief | Correct reasoning |
|---|---|
| “The owner can always read its own file.” | Ownership and current effective access differ; ordinary owner bits can deny a new access request. |
| “Add all nine permission bits to get the mode.” | Calculate three separate octal digits in owner/group/other order. |
| “The owner can fall back to group read if owner read is missing.” | In the simple model one applicable class is selected; no such fallback. |
| “Directory execute means run the directory.” | It means search/traverse. |
| “Directory read always lets me open its files.” | Lookup requires search; file rights are separate. |
| “Read-only files cannot be deleted.” | Name removal depends on parent-directory rights and additional policy. |
| “The ACL is just a Windows version of `0640`.” | Windows ACLs can represent different identities, rights, inheritance and evaluation semantics. |
| “Hidden data is secure data.” | Hidden is a display convention/attribute, not authorization or encryption. |
| “Permission denied means the file itself has the wrong bits.” | Ancestors, credentials, ACLs, mount rules, sharing and the requested operation may matter. |
| “Give everybody write access to fix it.” | Broad rights can expose data and permit unintended changes. Diagnose and seek authorized remediation. |
| “A successful open means every future access works.” | The reference has a scope; later operations can fail for other reasons. |
| “The security tab proves the workload's effective rights.” | Without the actual token/context, applicable policies and operation, the conclusion may be U. |

For a real denial during safe work, record the requested operation, expected alias path, tool error and known policy context. Check whether you chose the right workspace and ordinary read-only operation. Stop if the expected activity is not authorized; use supplied evidence. For production systems, an authorized owner or security administrator must investigate according to change-control procedures. No bypass, new permission grant or privileged workaround is part of this lesson.

## 12. Independent exercises (closed notes first)

All access scenarios below are paper-only and use the simple model unless noted. Ancestors are searchable unless a question explicitly changes that condition. Use a calculator only for numeric verification. For each decision identify type, class, required bits and result; distinguish actual authorization from the model's result.

1. Explain authentication, authorization, owner and group in your own words. Why does a known path not establish access?
2. Draw the request flow from process identity and requested operation to directory lookup, object policy and result.
3. Convert the eight binary triads `000` through `111` into octal and symbolic notation without the reference table.
4. Convert `-rw-r-----` to octal, show binary weights and state group rights. Reverse your result.
5. Convert `drwxr-x---` to octal and back. Can a non-owner group member create an entry? List names? Search known names?
6. Convert `-rwxr-xr--` to octal and back. What ordinary rights do others have?
7. Decode directory mode `0710`. Compare listing, searching and creating a name for a non-owner group member.
8. Decode a regular file `0624`. Which rights does each class have? Show how to calculate its decimal numeric value, without confusing it with a mode string.
9. An owner also belongs to the file's group. The file mode is `0040`. Can that owner read by ordinary mode alone? Can another applicable group member?
10. An owner tries a new read of their own file, mode `0000`. What does ordinary mode decide? Why isn't this a complete statement about privileged access or existing descriptors?
11. A group member sees regular file mode `0640` but parent directory mode `0740`; both group identities match. Explain whether a pathname-based read passes.
12. A group member has `rwx` on a parent directory with mode `0770`; the child file mode is `0440`. Compare ordinary byte modification and name removal. Give two additional restrictions that could matter.
13. A directory is `0750`, and a group member knows a filename inside. Its mode is `0600` and owner is someone else. Can the group member list/search the parent? Read child content by ordinary mode?
14. Reproduce the six rows of the original access matrix from memory and explain the fifth row's limitations.
15. A Windows file's DACL has an applicable read allowance for a user; no write allowance is present under the supplied restricted scenario. Explain why the decision cannot be represented by just the Unix group digit. Identify two unknowns affecting actual access.
16. Propose a least-privilege intent matrix for a read-only dataset, writable result folder and evaluation reader. Explain why an application-level authorization check remains necessary.
17. A hidden `.notes` file has a readable permission policy. Does hidden status restrict an otherwise authorized reader? Does a `.csv` extension create a security boundary? Explain.
18. Complete the supplied or optional observation worksheet. Explain any U field; compare source, observation and inference. Include your safety/fallback check and a fresh example after correcting an error.

## 13. Answer key and remediation

1. Authentication identifies a requester; authorization decides whether a requested operation is allowed; owner and group are object-associated identities used in applicable policy. A path locates an object but is not authority.
2. Identity and operation → OS interface → namespace lookup/search and object policy evaluation → allow/deny or other failure. Additional policy may apply; reference acquisition does not guarantee all later operations.
3. `000=0=---`; `001=1=--x`; `010=2=-w-`; `011=3=-wx`; `100=4=r--`; `101=5=r-x`; `110=6=rw-`; `111=7=rwx`.
4. `110 / 100 / 000`, digits 6,4,0 → `0640`. Reverse to `-rw-r-----` for a regular file. Group read, no write/execute.
5. `111 / 101 / 000` → `0750` → `drwxr-x---`. Group list/search yes, create no because write absent.
6. `111 / 101 / 100` → `0754` → `-rwxr-xr--`. Others read only.
7. `drwx--x---`. Group search known names permitted by mode; no listing or creation by mode. File-specific access still matters.
8. `rw- / -w- / r--` → `-rw--w-r--`; owner read/write, group write only, others read only. Decimal value `6×64 + 2×8 + 4 = 404`. The mode representation is octal `0624`.
9. Owner selects owner triad `---`, so no ordinary read. Non-owner applicable group member selects `r--`, so read allowed by file mode. No fallback across classes.
10. Denied by ordinary owner bits. Privileges, policy-management rights and previously opened references are separate considerations. Do not test it.
11. Group parent `r--` lacks search. File group `r--` alone is insufficient. Path-based read denied in model.
12. Child group `r--` cannot write bytes. Parent group `rwx` may allow removing the name. Sticky-directory restrictions, immutable flags, ACLs and read-only mount are examples of extra constraints; name removal is not necessarily reclamation. No actual removal.
13. Parent group `r-x` permits list/search. Child group `---` denies a new content read by ordinary mode.
14. Owner write allowed; group read allowed; group write denied; others read denied; group directory list/search allowed; group creation denied. Listing/search do not grant child-content access.
15. Windows evaluates applicable identities and rights in a DACL using the access token and other rules, not one of three Unix triads. Other ACEs, inheritance, privileges, sharing or actual token are possible unknowns. Under the restricted example read allowed, write not granted by the DACL. Do not infer a general effective-access result.
16. Training identity read approved source and write required result locations; evaluator read only necessary results; unrelated identity no authorized access; authorized maintainer publishes updates. Required directory and operation semantics must be designed too. Application authorization addresses users, business rules, tenant boundaries and other operations beyond filesystem checks.
17. Neither hidden status nor a suffix independently establishes authorization. Hidden status concerns display; extensions indicate naming/format conventions. Use actual access policy and validated format independently.
18. Check that the chosen route is safe, aliases sanitized, unknowns not invented, and assumptions and decisions identified. If using the supplied rows, label S/C and note unsupplied intermediate directory permissions; do not label them O. Retest the concept with a new mode and request.

**Remediation:** If exercises 1–2 or 9–10 fail, redraw the identity and class-selection flows. If 3–8 fail, reconstruct the eight triads from binary weights and solve three new conversions in both directions. If 11–14 fail, separate directory checks from file checks and draw the path on paper. If 15–17 fail, distinguish policy models and least privilege from visual attributes; re-explain without relying on unsupported claims. If 18 fails, correct evidence labeling and preflight before another safe attempt. Never remedy a conceptual mistake by changing an actual permission.

## 14. Mastery and completion criteria

Use the module's `0/1/2` rubric: 0 = incorrect/unable; 1 = partial/assisted; 2 = independent and correct. All core competencies must reach 2 before advancing. This is an instructional mastery gate, not an official certification.

| Required competency | Independent success condition | Score |
|---|---|---|
| Access-control mental model | Explain identity, ownership, authorization and OS mediation; redraw the request flow. | ___ |
| Ordinary triad calculation | Reproduce all eight triads and convert `0640`, `0750`, `0754` both ways with correct weights. | ___ |
| Class selection | Correctly choose owner/group/other and explain owner `0000` and no fallback. | ___ |
| File vs directory semantics | Distinguish read/write/execute and list/search/name modification; solve `0710`, ancestor and parent-delete examples. | ___ |
| Original matrix | All six decisions correct, with stated assumptions. | ___ |
| Windows and ACL awareness | Explain token/DACL/ACE concepts and why effective access cannot be derived from incomplete data. | ___ |
| Least privilege and diagnosis | Explain safe least-privilege intent, limitations and why not to broaden rights to fix unknown failures. | ___ |
| Safe evidence | Submit sanitized observation or supplied matrix with accurate O/S/C/D/I/U labels and limitations. | ___ |

- [ ] Every required competency is scored 2, without unresolved safety or evidence violations.
- [ ] Original matrix and core calculation examples can be reproduced without notes.
- [ ] Independent exercises are checked, mistakes retained, and fresh variants solved independently where needed.
- [ ] Lesson notes include a mental model, diagram, prediction, method, evidence labels, discrepancy, engineering transfer and retest score; revisit after 24 hours and one week.
- [ ] Schedule formative questions 22–24 in [practice-questions.md](practice-questions.md), including the critical ancestor-search/ACL safety question. Full module formative and final assessment thresholds remain in the README and later assessment files.

Do not claim mastery merely because this document is complete. A live inspection may be unavailable and the supplied matrix can satisfy this lesson's bounded reasoning gate. Core live hash and separate-destination restore work later in the module remain mandatory. Do not progress if an essential conceptual, safety or evidence gap remains unresolved.

## 15. Learning summary and next lesson

Permissions govern requested operations, not merely the existence or appearance of a file. In the simple Unix-like model, each class has three bits, `r=4`, `w=2`, `x=1`; compute separate octal digits and select only the applicable class. Directory `x` means search, not program execution; directory policy can prevent lookup or allow name removal independently of a regular file's content permissions. Windows uses a distinct security descriptor and access-token model. Ownership is not universal access, and hidden status is not protection. Use least privilege, inspect only known synthetic objects, preserve the sandbox and clearly distinguish model predictions from observations.

After mastering this lesson, proceed to [09-text-versus-binary-files-and-line-endings.md](09-text-versus-binary-files-and-line-endings.md). Lesson 09 develops byte interpretation, encodings and newline representations, rather than authorization. The remaining practical work is organized in [Labs/README.md](Labs/README.md), [Projects/README.md](Projects/README.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md).
