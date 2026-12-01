# 06 — Inodes, Hard Links and Symbolic Links Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 06 — Inodes, Hard Links and Symbolic Links Intuition

## 1. Introduction: a name is not the file itself

Imagine a small document named `a`. You want to access the same document through another name, `b`, without creating another independent document. Alternatively, you want a reference named `s` that directs you to the path `a`. Or perhaps you need a separate document named `c` whose contents initially match `a` but whose future changes do not affect `a`.

These are three different relationships: a hard link, a symbolic link, and an independent copy. They can appear similar in a file manager, yet behave differently when files are edited, renamed, removed, moved, or backed up. The purpose of this lesson is to reason about these relationships before doing any filesystem programming or administration.

**Mental model:** a name is a means of locating an object; an object holds or represents information; an open reference can keep an object available independently of its original name.

This distinction matters in engineering. A backup that is merely another name for the original does not protect against accidental modification of the original contents. A deployment reference can stop working when its target path disappears. A dataset that looks as though it has ten files may include multiple names for one object. A program may continue accessing an already-open file after its name has disappeared in a Unix-like system.

All examples below are teaching models or explicitly supplied observations. Do not reproduce rename, deletion, or link creation scenarios on your real filesystem.

## 2. Prerequisites, learning objectives and depth

Review [Lesson 01](01-files-directories-and-directory-trees.md) for directory entries and regular files, [Lesson 02](02-absolute-relative-paths-and-working-directory.md) for pathname resolution, [Lesson 03](03-file-names-extensions-hidden-files-and-case-sensitivity.md) for naming rules, [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md) for object identity and logical size, and [Lesson 05](05-mount-points-drive-letters-and-filesystem-types.md) for filesystems and mount boundaries. Recall the operating system's role in controlled resource access from Module 08. The open-reference model below is a preview of Lesson 07; no programming is required.

By the end, independently:

- Explain the purpose of an inode and distinguish a directory entry, inode number, metadata, and data.
- Draw two hard-link names and one symbolic link, including the link object's own identity.
- Interpret link counts for regular files and predict the result of a successful rename or removal of a name.
- Resolve a relative symbolic target from the link's containing directory and explain dangling links.
- Explain why a hard link normally cannot cross a filesystem boundary and why ordinary directory hard-link creation is restricted.
- Distinguish a hard link, symbolic link, independent copy, and GUI shortcut.
- Explain why an open reference can keep a Unix-like file alive after its last hard name disappears.
- Complete the five-state roadmap exercise and distinguish name-based logical byte counts from unique-object counts.
- Record evidence honestly; never follow unverified links or treat an alias as an independent backup.

Depth: **M** = independently master the conceptual models, predictions, and safety decisions; **A** = explain platform differences, VFS and special cases at awareness depth; **D** = defer on-disk allocation algorithms, kernel implementation, link-creation APIs, advanced namespace security and systems programming.

Study in order: recall prerequisites → draw objects → trace names → count links → resolve paths → reason about lifetime → solve exercises without the key → record evidence and retest. Use [learning-notes.md](learning-notes.md) for the study record.

### 2.1 Entry diagnostic

Answer before reading further.

1. Can two directory entries have the same filename within one case-sensitive directory?
2. Does a pathname itself identify an object forever?
3. What does a directory entry associate?
4. What is the difference between logical length and allocated storage?
5. Can two partitions on one disk contain separate filesystems?
6. In a simple Unix-like namespace, what does `..` represent during traversal?

**Check:** (1) Not as two simultaneously distinct entries with exactly the same name. (2) No; names and objects can change. (3) A name with a reference to a filesystem object. (4) Logical length is the byte sequence length; allocated storage depends on implementation and representation. (5) Yes. (6) A parent in the actual namespace traversal, subject to its rules. If uncertain, revisit the corresponding lesson before proceeding.

## 3. Terminology and assumptions

| Term | Meaning in this lesson |
|---|---|
| Filesystem | Structures and rules for managing file objects, names, data and metadata. |
| Directory entry | Association of a name within a directory with a filesystem object. |
| Inode | Metadata-bearing object in the Unix-like model; internal layout varies. |
| Inode number | Identifier scoped to a filesystem in the model, not a global identifier. |
| Metadata | Information such as type, owner, mode, size, timestamps and link count. |
| Hard link | Directory entry naming an existing object; multiple entries may name the same regular file. |
| Symbolic link (symlink) | Distinct filesystem object representing a target pathname. |
| Target | Path or object reached through a reference; distinguish target string from resolved target object. |
| Dangling link | Symlink whose target path does not resolve to an existing object. |
| `nlink` | Count of hard-link names for the regular file in the teaching model. |
| FD | File descriptor, a process-scoped reference used in Unix-like systems; preview only. |
| Open reference | An OS-managed reference retaining access to an opened object, subject to its rights. |
| VFS | Virtual File System, Linux's abstraction for multiple filesystem implementations. |
| ACL | Access control list; detailed treatment is reserved for Lesson 08. |
| CWD | Current working directory of a process. |
| B | Byte (8 bits); sizes in this lesson are logical bytes unless stated otherwise. |

Unless otherwise stated, assume one stable local Linux/Unix-like filesystem, ordinary regular files, no concurrent modification, authorized successful operations, no destination name collision, and no unexpected mounts. Example names and IDs are fictional. A different filesystem, OS, policy, or failure can change the result. Windows examples are specifically marked; do not assume Unix deletion semantics apply there.

Evidence labels: **S** = supplied synthetic example; **C** = calculated expectation; **D** = documented fact; **O** = your own observation; **I** = inference; **U** = unknown/unavailable. **V** denotes author-side verification, never your own observation. The state tables are S/C, not live measurements.

## 4. Inodes and the internal object model

### 4.1 Why a separate object record is useful

A directory must make it possible to find a file by name. The filesystem must also remember properties of the file even when its name changes. Separating the name association from object metadata makes it possible for the filesystem to refer to the same object through several directory entries and for the OS to manage opened objects.

A conceptual inode-based representation is:

```text
Directory: data/                    Filesystem object table (simplified)
  name       object reference        inode 42
  a.txt  ──────────────────────────> type: regular file
                                     logical size: 9 B
                                     owner/mode/timestamps/link count
                                     data mapping ──> content bytes
```

The arrow represents a reference, not duplication of data. The number 42 is a supplied illustrative identifier, not a storage address, byte offset, file descriptor, or actual measurement. Depending on the implementation, metadata or small contents may be stored differently; the diagram is not a literal disk layout.

In a typical inode-oriented filesystem, directory entries provide names, and the inode represents file metadata and the means to locate the file's data. A regular file's contents may span many storage blocks. Directories and symbolic links have their own filesystem object representations. Do not confuse an inode with a directory entry, a filename extension, a disk partition, or a CPU memory address.

### 4.2 Identity has a scope

The tuple `(filesystem/device identity, inode number)` is useful for identifying an existing object in a relevant Unix-like observation context. The inode number alone is insufficient across filesystems. Identifiers may be reused after an object has been removed and reclaimed. Remote and virtual filesystems can have different identity behavior; even within a system, do not treat this tuple as a permanent business key.

| Filesystem alias | Inode number | Logical size | Interpretation (S) |
|---|---:|---:|---|
| D1 | 42 | 9 B | Object X |
| D1 | 42 | 9 B | Same object X, under stable snapshot assumptions |
| D1 | 77 | 9 B | Distinct object Y |
| D2 | 42 | 9 B | Distinct object Z, despite equal number |

The object identity is different from content equality. Two separate objects can contain identical bytes. Two observations of a single object at different times can have different bytes. Matching lengths or modification timestamps do not establish content integrity.

### 4.3 Where the OS participates

Linux VFS provides the interface used by programs and dispatches operations to the relevant filesystem. In a simplified successful lookup, it finds directory-entry information (possibly cached in RAM), obtains the associated inode object, and performs the requested operation through the relevant filesystem. The VFS dentry cache is an in-memory lookup aid, not a second independent copy of file data on disk.

```text
Application requests access by path
              |
              v
Linux VFS: resolve components, check relevant access rules
              |
              v
Directory-entry association (possibly cached)
              |
              v
Inode/object reference -> filesystem data mapping -> data
              |
              +--> if opened: OS-managed open reference
```

The order is conceptual, not a full implementation sequence. Lookups may involve multiple directories, mounts, cache hits, failures, and links. Not all filesystems use identical inode structures or terminology. Windows NTFS has file identity and metadata mechanisms, but the Linux inode diagram should not be interpreted as an NTFS disk-layout diagram.

## 5. Hard links

### 5.1 Definition and equal-status names

A regular file may be reachable through more than one directory entry. Each entry naming that same object is a hard link. There is no intrinsic distinction between an original name and a secondary name at this layer. A hard link does not store a pathname to the other hard-link name.

For example, if `a` and `b` name the same inode, both provide access to the same content when lookup and permissions allow it. Changing the bytes of that object through either name affects the object accessed through the other. But replacing one name with a new object is different from modifying the existing object; the other name need not be redirected.

### 5.2 Link count

For a regular file in this model, the hard-link count is the number of directory entries naming it. It is not the number of symbolic links pointing toward a path, open descriptors, readers, or copies. Directory link-count rules and implementation-specific exceptions are outside today's scope.

Use `N` for the set of hard names of the same object. The notation `|N|` means the number of elements in that set.

`nlink = |N|`

If `N = {a, b}`, then `nlink = 2`. After successful removal of `b`, `N = {a}`, so `nlink = 1`. A successful rename of `a` to an unused name `d` in the same filesystem changes the set to `{d}`, leaving `nlink = 1`. A symbolic link storing the string `a` does not increment the target's `nlink`.

This counting rule describes name associations in a stable model, not a command to perform. Access and deletion rules are OS-mediated; do not attempt to change names to test it.

### 5.3 Why boundaries matter

Hard links normally require the same filesystem. For example, if `/data` and `/archive` are different filesystems, their inode numbers belong to different identity spaces. A hard link across them is not generally possible, even if both filesystems are on the same physical SSD. Conversely, different directories may be within one filesystem. Some mount and policy arrangements impose further restrictions; sharing a device is not sufficient proof that linking will succeed.

Ordinary user-created hard links to directories are restricted because arbitrary directory aliases can introduce cycles and complicate traversal and hierarchy invariants. Do not infer regular-file link-count rules for directories. Permissions, filesystem support, link-count limits, protected-link policies, read-only mounts and destination existence can prevent linking. No privilege escalation is appropriate here.

## 6. Symbolic links

### 6.1 A reference to a path, not a fixed target ID

In the ordinary Unix-like model, a symbolic link is a distinct filesystem object that carries a pathname. Resolving that pathname may find a file, a directory, another link, or nothing. A symlink has its own identity and can have metadata distinct from the target. If its target path changes meaning, a later traversal may find a different object.

The following original roadmap diagram combines the three relationships. It is a simplified local Unix-like model; all values are S.

```text
name a ─┐
        ├─> inode 42 (link count 2) -> byte data
name b ─┘
name s -> symlink inode 99 -> path "a" -> lookup a -> inode 42
name c -> inode 77 -> independent byte copy (same initial contents possible)
```

Interpretation: `a` and `b` are both hard names of object 42. `s` names object 99, whose target string is `a`; resolving it leads to object 42 in the initial state. `c` names an independent object 77. The target's link count is two, not three or four. The copy may contain the same initial bytes; a write to one object is not inherently a write to the other. Physical blocks may nevertheless be shared by implementation-specific optimizations such as copy-on-write.

### 6.2 Relative targets use the link's directory

This is a key distinction from the relative input pathname in Lesson 02. The caller's working directory can determine where lookup of the input name starts. Once an ordinary relative symbolic link is encountered, its stored target is resolved relative to the link's containing directory.

Assume this supplied tree, with no other links or mounts:

```text
/lab/
├── data/
│   └── records.csv
├── refs/
│   └── current -> ../data/records.csv
└── work/               (caller's current working directory)
```

A process in `/lab/work` requests `../refs/current`.

1. Begin input lookup at `/lab/work`.
2. `..` leads to `/lab`; `refs` leads to `/lab/refs`.
3. The entry `current` is a symlink storing `../data/records.csv`.
4. Start its relative target at `/lab/refs`, not `/lab/work`.
5. Resolve `..` to `/lab`, then `data`, then `records.csv`.
6. Result: `/lab/data/records.csv`, assuming the object exists and access succeeds.

An absolute target `/lab/data/records.csv` instead begins at the applicable process root. Relative links can be convenient if related directories move together and preserve their relationship; absolute links can be clearer for a fixed deployment namespace but may break after relocation or in another environment. Neither is inherently safe. All these paths are paper examples; do not use them on your own machine.

### 6.3 Dangling, retargeted and cyclic references

If `s` stores `a` and `a` is renamed to `d` without creating a replacement at `a`, `s` is now dangling. The object may still exist through `b` or `d`. If a new regular file is later placed at `a`, a subsequent traversal of `s` may resolve to that new file; the symlink does not remember inode 42 as a permanent destination.

A symlink may also point to a directory or another filesystem where the OS supports that traversal. A chain of links can fail because of missing paths, denied access, a non-directory intermediate component, a cycle, or too many link resolutions. A failure to follow a link does not necessarily prove the target is absent: permission and other errors must be distinguished from a genuinely missing path. Do not deliberately create loops or follow an unknown chain.

```text
s (target string: a)
  |
  +-- a exists and lookup succeeds --> current object named a
  +-- a absent ---------------------> dangling link
  +-- lookup denied/other error -----> resolution failure; cause must be checked
```

### 6.4 Inspecting the link versus following it

An inspection may report the metadata of the link object or the target, depending on the operation and options. Unix-like APIs offer ways to inspect the link itself and retrieve its stored target string without resolving the final target. This does not certify the path as safe: intermediate directories must also be trusted, and a namespace can change between checks and use. Do not write code for these APIs in this lesson. The optional observation in Section 11 uses only a mentor-confirmed disposable sample.

## 7. Object lifetime, rename and removal

### 7.1 Separate name lifetime from open-reference lifetime

When an application opens a regular file in the Unix-like model, the OS retains a reference to the object. It need not look up the same name again for every read through that open reference. Lesson 07 develops file descriptors and offsets; for now, imagine one authorized reader holding an open reference.

The following supplied timeline is a conceptual prediction. All steps assume success and one local Unix-like filesystem; there are no open handles unless stated. In the final row, the zero count is the conceptual terminal state, not a claim that an already-reclaimed inode can still be queried.

| Step (S, one local Unix-like fs, no open handles unless stated) | Hard names for 42 | nlink | s resolves? | Explanation |
|---|---|---:|---|---|
| Initial a, b, s | a,b | 2 | Yes | symlink adds no hard-link count to target |
| Rename a to d | d,b | 2 | No | path a no longer exists |
| Remove b | d | 1 | No | object still accessible via d |
| Open d, remove d | none | 0 | No | open descriptor may retain object |
| Close final open ref | none | 0 | No | object eligible for reclamation |

Read it step by step:

- Initially there are two names of object 42. The symlink is a separate object.
- Renaming `a` to unused `d` in the same filesystem changes the namespace, not the number of names for object 42. Because `s` still stores `a`, its old target cannot be found.
- Removing `b` leaves `d` as the sole hard name. The contents are still reachable by `d` under the assumed rights.
- A reader opens `d`, then its final name is removed. The name no longer provides access to the old object, but the existing open reference may still access it under its rights.
- After the final relevant open reference disappears, the unnamed object becomes eligible for reclamation. Actual space accounting or physical reuse can depend on snapshots, sharing, filesystem implementation and other retention mechanisms. This is not secure erasure.

```text
                   nlink > 0
           +-------------------------+
           | object has hard names   |
           +-------------------------+
                         | last name removed successfully
                         v
           +-------------------------+
           | nlink = 0               |
           +-------------------------+
                |                 |
     relevant open ref exists     no retaining reference
                v                 |
           unnamed but live       |
                | final relevant  |
                | ref released    |
                v                 v
              eligible for reclamation
```

This lifecycle diagram models a local Unix-like regular file, not all possible filesystem retention policies. Link count and open-reference count are independent. For example, `nlink = 2` can occur with no active readers or many readers; `nlink = 0` can occur with an already-open file still accessible. Do not interpret a deleted filename as proof of physical disappearance.

### 7.2 What changes and what stays the same?

| Operation (conceptual) | Hard-link names | Symlink target string | Object identity / bytes |
|---|---|---|---|
| Modify bytes in place via `b` | Same names | Unchanged | Same target object, updated bytes |
| Rename `a` to unused `d` on same filesystem | `a` becomes `d` | Still `a` | Same inode in this model |
| Remove one of two hard names | One fewer name | Unchanged | Other name retains access to object |
| Remove symlink `s` itself | Target names unchanged | Link object removed | Target not removed merely by unlinking `s` |
| Copy `a` to a fresh ordinary file `c` | Target names unchanged | Unchanged | Separate logical object; initially equal bytes possible |
| Replace `a` with another object | Old object loses that name | Still `a` | Other old hard names still refer to old object; `s` can find new object |
| Move across filesystems by copy and removal | Source name may disappear | Stored string not automatically rewritten | New object normally created at destination; exact tool behavior varies |

The distinction between editing and replacing is important. An editor may write a new temporary file and replace the original name instead of modifying the original inode in place. Do not assume every graphical Save operation propagates to other hard names. Likewise, atomic replacement and durability are separate topics reserved for Lessons 13–14.

### 7.3 Platform qualifications (awareness)

Windows NTFS supports hard-linked regular files within a volume, symbolic links and junctions. Junctions are a distinct Windows directory-reference mechanism, not ordinary directory hard links. Link creation and access depend on filesystem, API, permissions and configuration. Windows deletion can be denied because an open handle does not permit the required sharing, or a file can be marked for deletion pending handle closure. Supported POSIX-style deletion behaviors exist in certain Windows APIs/configurations, but the Unix timeline is not a universal Windows guarantee. macOS is Unix-like but actual filesystem and API behavior still need platform-specific confirmation. No elevated permissions, link creation, Developer Mode changes, junction traversal or live deletion are required.

## 8. Hard link, symbolic link, copy and shortcut compared

| Property | Hard link | Ordinary Unix symlink | Independent regular-file copy | GUI shortcut |
|---|---|---|---|---|
| Relationship | Another name of same object | Separate path-bearing object | Separate logical file object | Reference interpreted by platform/application |
| Target hard-link count | Adds one when new hard name is successfully created | No increase | No increase | Normally no increase |
| In-place target byte change | Seen via other hard names | Seen if target resolves to that object | Does not inherently change copy | Depends on shortcut resolution |
| Rename one target name | Other hard names remain | May become dangling if stored path disappears | Copy remains independent | Platform/app dependent |
| Cross filesystem | Normally not supported | May resolve across filesystems | Can be copied if allowed/supported | Platform/app dependent |
| Ordinary directory target | User-created hard link restricted | Supported where applicable | Directory copying is a different operation | Often possible |
| Independent backup by itself | No | No | Only an independent logical copy; not necessarily independent failure-domain backup | No |

A Windows `.lnk` shortcut, for example, is commonly interpreted by shell/application mechanisms. Do not infer that a graphical shortcut icon proves the object is a filesystem symlink. A copy is independent in logical identity, but it may share physical extents, be in the same failure domain, or be incomplete. Lesson 15 defines the actual backup and restore verification requirements.

## 9. Worked quantitative and reasoning examples

### 9.1 Counting names versus distinct objects

Recall the Lesson 04 illustrative same-filesystem data: `data/a.txt` and `docs/a-alias.txt` both have ID 42 and length 9 B; `data/a-copy.txt` has ID 77 and length 9 B. Assume one consistent observation, no concurrent changes.

Name-based payload sum = `9 + 9 + 9 = 27 B`.

Unique-object logical payload sum = `9 + 9 = 18 B`.

The difference, `27 − 18 = 9 B`, is the double-counting of one object's logical length in the name-based sum. It is not a measured 9 B physical saving. Filesystem allocation, metadata, compression, sparse ranges, and shared storage can all change physical consumption.

General paper method: group ordinary file names by the verified object identity in the relevant scope, then sum one logical length per group. Do not group by equal size, filename, modification time, or hash alone if the objective is object identity. Do not follow unknown links to discover groups.

### 9.2 Link-count calculation

An object has hard names `train`, `train-alias`, `snapshot-name` (a misleading label for a hard link), and a symbolic link `latest` storing `train`.

- Initial count: three hard names; `nlink = 3`.
- Rename `train` to unused `train-v2`: the count remains 3; `latest` becomes dangling if nothing replaces `train`.
- Remove `train-alias`: count becomes 2.
- Add a separately copied file named `backup-copy` in the paper model: count remains 2, because the copy is a new object.

The original hard name `snapshot-name` is not an independent snapshot just because of its spelling. Names communicate conventions, not verified mechanisms.

### 9.3 Same numbers across filesystems

Suppose the root filesystem F1 has inode 42, and a filesystem mounted at `/data` (F2) also has inode 42. Each represents a different 12 B regular file. The distinct-object logical sum is `12 + 12 = 24 B`, not 12 B. Do not form a hard link between these two filesystems based on numeric equality. A symlink might resolve across the mount, subject to access and support.

### 9.4 Replacement and an already-open reference

Object X has names `a`, `b`, length 5 B, contents `ABCDE`. `s` stores `a`. A process opens `b` for reading. In a hypothetical successful same-filesystem replacement, name `a` is made to refer to new object Y containing `XYZ`.

Expected state (S/C): `b` still names X with 5 B; `a` now names Y with 3 B; future successful traversal of `s` reaches Y. The already-open reference to X is not redirected just because name `a` changed. X has one remaining hard name (`b`); Y has one (`a`), assuming no other links. Existing open references to X may still read its contents subject to access and concurrent modifications. This is not a demonstration of crash durability.

## 10. Engineering relevance and trade-offs

### 10.1 Why the distinctions matter downstream

| Discipline | Example application and engineering lesson |
|---|---|
| Software Engineering | Build trees and dependency caches can contain aliases; test whether a tool edits in place or replaces a file. |
| Data Engineering | Dataset discovery should define whether it counts names or unique objects; prevent accidental ingestion through links. |
| Backend and Distributed Systems | A stable object reference and a pathname are different; distributed storage may expose different identity/lifetime contracts. |
| DevOps, SRE and Platform Engineering | Versioned release pointers may use symbolic links on supported platforms. Plan rollback, permissions and recovery separately. |
| ML and Deep Learning | A training dataset hard-linked to a working dataset can be unintentionally altered by in-place writes. |
| MLOps and ML Platform Engineering | Content-addressed artifacts and caches require explicit immutability and validated artifact identity; names alone are insufficient. |
| Generative AI and AI Infrastructure | Large model artifacts can be referenced by several names, but storage savings and integrity depend on the actual mechanism. |
| Agentic AI and Solution Architecture | File-processing tools must operate inside explicit authorization and data boundaries; a safe-looking filename is not proof of containment. |

These are design considerations, not instructions to build release systems, production storage or autonomous file tools in Stage 0.

### 10.2 Engineering decision example

A developer needs a second name for an immutable artifact on the same filesystem. A hard link might avoid creating a second logical file, but any unauthorized in-place modification through either name changes the same underlying object. A symlink can make the version path explicit but becomes unreliable if the target disappears. A separate regular copy avoids the shared-object mutation relationship, but may require additional logical and physical capacity and does not alone provide disaster recovery. Selection requires the actual platform contract, mutation policy, portability needs and failure-domain requirements.

Other trade-offs: symlink resolution can add lookup work and allow stale paths; hard aliases complicate inventory; deeper link chains increase diagnostic complexity; separate copies increase synchronization and verification obligations. Do not quantify performance gains without measurement. An immutable artifact policy is not enforced merely by naming a file `immutable`.

## 11. Safe study and optional inspection

### 11.1 Mandatory safety boundary

The required activity is paper-based. Do not create, rename, delete, retarget, or follow links for this lesson. Do not execute link-making or deletion commands, change permissions/ownership, use administrator privileges, alter mounts, access raw devices, or test unknown files. No experiment on a real project, synced folder, shared location, system path, network mount, or personal data. Never place links inside the canonical dataset, archive, backup, or restored tree. The roadmap's full sandbox policy is summarized in [README.md](README.md).

If an approved local workspace is available, use only a normal account in a private, non-synced, locally writable learning location; it must not itself be linked/reparse-pointed or ambiguous. Keep at least 128 MiB free. Per-case workspace limit 32 MiB logical contents and 100 created files; canonical dataset nine regular files, each at most 1 MiB, aggregate at most 4 MiB. Those limits apply to the module's practical work, not a request to create a dataset now. One small foreground action at a time; stop if an operation runs beyond 30 seconds, prompts for privilege, accesses an unexpected destination, or exceeds limits. No installation required. Do not disclose absolute personal paths, real IDs, usernames or credentials.

### 11.2 Required paper laboratory

1. On paper, reproduce the original diagram in Section 6.1 without looking.
2. Label each of the four names, object IDs, target string, and byte-data relationship.
3. Cover the state table in Section 7.1. Write the five expected states independently, including the open-reference condition.
4. Work the relative-target example in Section 6.2, then change the caller CWD to `/lab` and input path to `refs/current`. Determine whether the stored target resolution changes.
5. Use Section 9.1 to calculate name-based and distinct-object logical sums independently.
6. Explain why a hard link is not an independent backup and why a broken symlink does not establish loss of the underlying object.
7. Record the assumptions and results as S/C in your learning notes; state whether you used the paper or optional inspection route.

Expected answer to step 4: both input paths reach `/lab/refs/current`; the same relative target is resolved from `/lab/refs`, so the successful final result remains `/lab/data/records.csv` under the stated conditions.

### 11.3 Optional read-only mentor-provided sample

Only if a mentor has already prepared and verified a disposable `link-demo` directory, with known ordinary local ancestors and targets inside that folder, may you inspect the supplied sample facts. You must be able to establish the expected object types and scope before inspection. Use file manager details without opening any shortcut or link target. If details cannot safely expose the link object's type, count, or stored target, record U and use the paper case. There is no requirement to build the sample yourself.

For a trusted GNU/Linux environment, an ordinary terminal is optional. Navigate visually to the verified `link-demo` directory, check its displayed location privately, and only if the mentor's sample names are exactly `a`, `b`, `s`, `c`, the following non-recursive inspection can be used:

```sh
ls -ldi -- a b s c
```

Purpose: list metadata of these four names, with inode number and long-format attributes, not read their file contents. Options: `-l` long format (including link count and type), `-d` list the named entries themselves rather than directory contents, `-i` show inode number, `--` terminate options. In the stated GNU/Linux command form, an ordinary symlink named as an operand is listed as a link rather than dereferenced (no `-L`, no trailing slash); the displayed arrow can show the target string. Do not use this command on unknown paths or on another platform without checking its tool semantics. The command does not intentionally modify file contents; inspection can have incidental filesystem effects depending on system policy. No actual inode number is predicted for your machine.

Expected qualitative output for the mentor-confirmed original model: the two ordinary names `a` and `b` show the same inode and count 2; `s` has its own inode/type and a target string `a`; `c` has a different identity. Real output, counts, aliases, timestamps and format may differ. Compare only within the verified filesystem context; do not copy absolute paths or raw IDs into shared evidence. If any unexpected target, type or count appears, stop rather than traversing it. Do not repair or remove the sample; leave it intact and close the inspection window. No cleanup commands are required.

Windows/macOS route: use only the already available file-manager inspection of a mentor-approved sample without following references. Do not treat a GUI shortcut icon as evidence of a symlink or a missing field as zero. If the required metadata is not safely exposed, the paper route is sufficient. Native cross-platform command usage is deferred. No live observation is required to pass the conceptual lesson; the later core hash/restore lab remains mandatory.

### 11.4 Evidence worksheet

Fill this without disclosing actual absolute paths, user names or raw device identifiers. Assign private object aliases X/Y/Z consistently when recording observations. The supplied row is not your measurement.

| Case/label | Name alias | Object/type | Identity scope | Hard count | Stored target string | Resolution result (paper only unless independently supplied) | Method / limitation |
|---|---|---|---|---|---|---|---|
| S | a | X, regular | D1 | 2 | not applicable | X | original teaching model |
| S | b | X, regular | D1 | 2 | not applicable | X | original teaching model |
| S | s | Z, symlink | D1 | not needed | a | X initially | supplied path model |
| S | c | Y, regular copy | D1 | not supplied | not applicable | Y | independent logical object |
| Learner | | | | | | | |

Record date, OS/tool version if applicable, scope confirmation, the assumptions for each inference, and any U fields. Never fill an observation field with a supplied number. If the sample is not available, record `U — no authorized sample` for live inspection and retain the completed paper worksheet.

## 12. Common misconceptions and diagnostic reasoning

| Incorrect claim | Correct reasoning |
|---|---|
| A hard link is a shortcut pointing to the original filename. | Both hard names directly refer to one object. |
| Every additional name means another full physical copy. | A name association may alias one object; physical storage requires its own accounting. |
| A symlink increases the target's hard-link count. | It is a separate path-bearing object. |
| A symlink always points to the same inode. | Future lookup of its stored path may find a different object. |
| Relative symlink targets start from the caller's CWD. | In the ordinary Unix model they start from the link's containing directory. |
| A broken link proves the original bytes are gone. | The old object may remain under another name or open reference. |
| A file with zero links cannot be read. | An already-open authorized reference may retain access in the Unix model. |
| Zero links means the data is securely erased. | Reclamation and secure erasure are different. |
| Two equal inode numbers always identify the same file. | Scope and observation time matter. |
| Any Save through a hard link changes every alias. | An in-place modification changes the shared object; replacement can change a single name association. |
| Files on the same physical disk can always be hard-linked. | Filesystem/volume boundaries and policy matter. |
| A link inside the sandbox must point inside it. | The target may leave the sandbox; do not follow it on appearance alone. |
| An independent file copy is automatically a disaster-proof backup. | Verify content, restoration and failure-domain independence. |
| Unix unlink rules are identical on Windows. | Handle sharing and deletion semantics can differ. |

Diagnostic approach: first state whether the problem concerns a name, object, target string, open reference, permission, or physical storage. Identify the actual platform and evidence. Draw arrows before predicting changes. Do not try privileged operations to resolve ambiguity.

## 13. Independent exercises (closed notes first)

All exercises are paper-based. Assume the local Unix-like model of Section 3 unless another platform is specified. No actual filesystem changes.

1. Draw a directory entry `a` referring to inode 42. Label name, metadata and data mapping. Explain which component can change on a rename.
2. Explain why inode number 42 observed on two different filesystems does not prove equal identity. What other evidence would help?
3. Given names `a`, `b` for inode 42, symlink `s` storing `a`, and independent copy `c` at ID 77, draw all relationships and calculate target `nlink`.
4. Reproduce all five rows of Section 7.1 from memory, including the effect of closing the last reference.
5. In the initial state, suppose `b` is used for a successful in-place edit. Predict the results of subsequent authorized reads through `a`, `b`, `s` and `c`.
6. Instead of editing in place, replace `a` with a new object. What do `b`, `s` and an already-open reference to 42 access?
7. A symlink at `/lab/refs/s` stores `../data/a.txt`. Caller CWD is `/lab/work`. Input is `../refs/s`. Resolve the path in steps.
8. Now the stored target is `/lab/data/a.txt`. Explain what is different about resolution.
9. After a target path is removed, the symlink remains. What does dangling mean? If a fresh file appears at the old path, what might happen?
10. Distinguish a permission-denied lookup from a missing target. Why should the learner not follow an unknown link to check?
11. A regular file has four hard names and two symlinks pointing to one of its paths. Compute `nlink` after one hard name is removed and one symlink is removed, assuming successful operations.
12. Names `p`, `q`, `r` refer to object X (length 16 B); name `z` refers to separate object Y (length 16 B). Calculate name-based and unique-object logical totals and explain why allocated bytes are unknown.
13. Two directories are on distinct volumes of the same disk. Is an ordinary hard link across them generally supported? Is a symlink necessarily prohibited? Explain.
14. Distinguish a hard link, symbolic link, independent file copy, and GUI shortcut in one sentence each. Which can be treated as an independent disaster recovery backup solely on the basis of its type?
15. A Unix-like process has a file open, with no hard names remaining. Another process tries to open the removed path. Explain the different outcomes under the model. What changes if an unrelated new object has acquired that path?
16. A colleague suggests testing the Windows deletion case by changing sharing and permission settings on an important file. Explain the platform caveat and choose a safe alternative.
17. A folder appears under a safe dataset name but is an unverified symbolic link. What should happen to the proposed ingestion step? Explain how this relates to lexical path normalization from Lesson 02.
18. Without looking at the diagram, describe a simplified Linux VFS lookup and explain why an in-memory dentry cache is not an independent backup.

## 14. Answer key and remediation

1. Directory name `a` → object 42 (metadata) → mapping to byte contents. A successful same-filesystem rename to an unused name changes the directory association; not necessarily content or object identity.
2. Inode numbers have filesystem scope and may be reused over time. Use the filesystem/device identity and stable observation context, not only the number. To compare contents use appropriate byte or trusted hash verification later.
3. `a` and `b` both point to 42; `s` is a distinct object carrying target `a`, which initially resolves to 42; `c` is object 77. `nlink = 2`.
4. Initial `a,b`, 2, resolves; rename to `d,b`, 2, dangling; remove b, `d`, 1, dangling; open d and remove d, none, 0, dangling, open reference retains object; final close, none, conceptual count 0, dangling, object eligible for reclamation. Do not treat the final count as a queryable observation.
5. `a`, `b`, and successfully resolved `s` access the modified object 42; independent `c` is not inherently modified. Assume no concurrent writes or library-level stale buffers affecting observations.
6. `b` remains on 42; `s` follows the name `a` to the replacement; already-open reference retains 42 under the Unix model. Open access does not automatically redirect.
7. Input starts at `/lab/work`, `..` → `/lab`, `refs/s` → link; stored `../data/a.txt` begins at `/lab/refs`, giving `/lab/data/a.txt` if lookup succeeds.
8. Absolute target lookup begins at the applicable root; it does not depend on the link's containing directory in the same way.
9. The stored path has no existing target. A later lookup may reach the new object created at that path; the symbolic link is not an object-ID pin.
10. Denied lookup may hide an existing target; absence is a different failure. Unknown links may lead outside the authorized workspace. Stop and use the supplied model, not trial traversal.
11. `4 − 1 = 3` hard names. Removing a symlink does not change the target hard count.
12. `16 × 4 = 64 B` name-based; `16 × 2 = 32 B` distinct logical bytes. Allocation depends on data mapping, sparse/compressed/shared storage, metadata and other implementation details.
13. Ordinary hard links generally cannot cross filesystems/volumes. An ordinary Unix symlink may refer across that boundary subject to lookup/access. The same physical disk does not remove a logical boundary.
14. Hard link: another name of same object. Symlink: distinct path reference. Copy: separate logical file. Shortcut: platform/application-level reference. None proves independent disaster recovery merely by its type.
15. Existing authorized open reference can continue accessing the object under stated assumptions. The removed path is not available for a new open of that object; if replaced by another object, the path may open the new object instead. Actual errors and behavior depend on access and namespace state.
16. Windows handle sharing and deletion rules are not universally the Unix model. Reject changes to important files and permissions. Use documented conceptual behavior and the supplied paper timeline.
17. Reject the proposed step or leave it pending; apparent lexical containment does not prove resolved containment or authorization. Do not follow the link. Revisit Lesson 02 and use only the allowlisted regular-file dataset.
18. Path resolution finds directory entries (possibly cached), obtains object references and dispatches filesystem operations. The cache is an in-memory aid, not an independent durable copy of contents.

If an answer is wrong, identify the mistaken relationship, redraw the graph, and repeat with renamed fictional objects. For a link-count error, list only the regular object's hard names before computing. For path errors, write two separate starting directories (input path and stored link target). For lifetime errors, draw the name set and open-reference state as separate columns. For an integrity error, separate identity, content equality and recoverability. Retest on a fresh variation rather than copying this key.

## 15. Mastery and completion gate

Use the module's 0/1/2 mastery scale: 0 = incorrect or unable; 1 = partially correct or prompted; 2 = correct independently with assumptions and safety explanation. The exercise set supports practice, not a replacement for the module's final assessment. Every core lesson competency must achieve 2 before advancement.

| Required competency | Evidence to retain | Score 0/1/2 |
|---|---|---|
| Inode/directory-entry/object distinction | Independently drawn object diagram | |
| Original roadmap link diagram | Reconstructed four-name graph | |
| Five-state lifetime table | All five rows correct, including separate open-reference condition | |
| Relative target resolution | Correct trace with different CWD and link directory | |
| Dangling links and replacement | Correct prediction, missing versus inaccessible distinction | |
| Boundary and platform limitations | Correct filesystem/volume and Windows caveats | |
| Link/copy/shortcut comparison | Correct four-way explanation and backup limitation | |
| Name/unique-object logical sums | Correct calculations with unknown physical allocation | |
| Evidence and safety | Paper worksheet S/C; O only if authorized; no unsafe traversal or modifications | |

Mandatory mastery: reproduce the five roadmap rows, explain relative target resolution, dangling behavior, filesystem boundary and open-reference lifetime; distinguish hard link, symlink, copy and shortcut. These are all required, not compensable by other answers. The paper route is sufficient for this lesson. If any critical safety conclusion is wrong, do not progress until remediated. A missing optional platform observation is not fabricated or silently treated as observed. Complete your notes and a fresh teach-back, and revisit after 24 hours and one week.

## 16. Summary and transition

An inode-based filesystem separates name associations from objects. Several hard-link names can identify one regular file. A symbolic link is a separate object representing a path; a relative target is interpreted from the link's directory in the Unix model. A rename can preserve an object's identity while breaking a symlink to its old name. Removing the last hard name does not necessarily end access by already-open references. Copies, shortcuts and links have different semantics, and none alone establishes independent recovery. Platform-specific constraints and the scope of evidence always matter.

Record your independent answers in [learning-notes.md](learning-notes.md), and revisit [practice-questions.md](practice-questions.md) during formative assessment. Complete the module's later guided and independent labs using ordinary allowlisted files only. The assessment framework is in [module-review-and-mastery-check.md](module-review-and-mastery-check.md).

**Next lesson:** [07-file-descriptors-handles-and-open-read-write-close.md](07-file-descriptors-handles-and-open-read-write-close.md). Proceed only after the current lesson's mastery gate is met and the next lesson is available.
