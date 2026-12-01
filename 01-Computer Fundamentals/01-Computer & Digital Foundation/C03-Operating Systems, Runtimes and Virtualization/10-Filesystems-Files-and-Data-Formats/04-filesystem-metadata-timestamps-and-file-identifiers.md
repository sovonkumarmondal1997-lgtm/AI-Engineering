# 04 — Filesystem Metadata, Timestamps and File Identifiers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**File:** `04-filesystem-metadata-timestamps-and-file-identifiers.md`  
**Depth:** M = independently master; A = awareness; D = deferred implementation.  
**Previous:** [03 — File names, extensions, hidden files and case sensitivity](03-file-names-extensions-hidden-files-and-case-sensitivity.md)  
**Next:** [05 — Mount points, drive letters and filesystem types](05-mount-points-drive-letters-and-filesystem-types.md)

## 1. Introduction: information about information

Imagine two documents with the same name, size and modification time, stored in different directories. Are they the same file? Do they contain the same bytes? Can you determine when their information was first created? None of these conclusions follows automatically from their names, sizes or timestamps.

A **regular file's payload** is its logical sequence of bytes. **Filesystem metadata** is information that the filesystem maintains about its objects and namespace, enabling it to locate, identify, protect and manage them. Examples are logical length, object type, ownership, access rules, timestamps, identifiers and allocation information. A file's name is associated with an object by a directory entry; it need not be stored as a single intrinsic name in that object. Metadata can exist in several filesystem structures, not necessarily in one record.

Metadata is essential even for an empty regular file: the operating system (OS) must know that the file exists, what it is, and what access may be granted. Its zero-length payload does not mean that it consumes no filesystem resources.

The previous three lessons established files, directories, paths and names. Here we examine the information returned when the operating system resolves a path and reports properties of its object. You will learn to distinguish what a metadata observation proves from what it merely suggests. This distinction is foundational for dataset inventory, incremental ingestion, cache invalidation, data lineage, backup verification and reliable AI training artifacts.

## 2. Prerequisites and learning objectives

| Recall | What you need | Check yourself |
|---|---|---|
| Module 02 | Bytes, binary units and basic arithmetic | How many bytes are in 4 KiB? |
| Module 06 | Logical blocks, storage capacity and allocation intuition | Is a folder a physical disk partition? |
| Module 08 | Controlled OS resource access | Why does a program request file properties through an OS interface? |
| Lessons 01–03 | Directory entries, paths, working directory, names, case and links at preview level | Can two names refer to one object? |

Answers: 4096 B; no; the OS provides controlled access to filesystem information; yes, where supported, hard-link names can refer to one object. Revisit the prerequisite if you cannot explain the answer. No programming or advanced administration is required.

By the end, independently:

- Distinguish file content, namespace entries, object metadata and physical allocation.
- Read a file properties panel and interpret logical size in exact bytes, object type, ownership, permissions and available timestamps.
- Explain modification, access, status-change and creation/birth times, with platform caveats.
- Explain why a file identifier is scoped to a filesystem/volume and relevant lifetime; distinguish a hard-link alias, an independent copy and a reused identifier.
- Calculate logical payload totals by names and distinct objects, and theoretical whole-allocation-unit storage use.
- Explain why copying, renaming, moving, extraction and modification can change metadata differently.
- Complete a sanitized worksheet for a trusted sample and a separate copy without making unsupported byte-integrity claims.

**Scope boundary:** master metadata interpretation, not metadata editing. Detailed hard links and inodes are in Lesson 06; open-file state in Lesson 07; permission calculations in Lesson 08; cryptographic integrity and restore verification in Lesson 15. Defer programming with `stat` structures, filesystem forensics, timestamp manipulation, filesystem implementation and advanced storage accounting.

## 3. The four layers of a file observation

Consider the supplied conceptual name `dataset/data/records.csv`.

```text
Namespace                   directory entries and path lookup
  dataset/ -> data/ -> records.csv
                          |
                          v
Filesystem object          type, logical length, identity, times, access rules
                          |
                          v
Logical payload            byte 0, byte 1, ... byte L-1 (if L > 0)
                          |
                          v
Storage representation     filesystem mappings, extents, allocated units
```

The arrows describe conceptual relationships, not a mandatory sequence of physical reads. `L` is the logical length of a regular file in bytes. A cache can satisfy an information request without accessing persistent media. A sparse file may have logical byte ranges with no corresponding allocated data blocks. Compression and shared storage can also change physical allocation. Metadata storage and data placement depend on the filesystem implementation.

| Concept | Meaning | Example | What it does not establish |
|---|---|---|---|
| Path | Name sequence resolved in a namespace | `data/records.csv` | Globally permanent object identity |
| Directory entry | Name-to-object association in a directory | `records.csv` refers to an object | A duplicate of the payload |
| Object metadata | Information about an object | length 46 B | Exact content of the 46 bytes |
| Payload | Logical bytes | a CSV record | Who is authorized to read it |
| Allocation | Storage assigned or reported for the object | hypothetical 4096 B | Total volume consumption or unique physical bytes |

### 3.1 Why metadata exists

The filesystem uses metadata and related structures to answer questions that payload alone cannot answer: is this a directory or regular file? How long is the file? Which object does a name refer to? Which accounts are allowed to use it? Where can its logical data be found? When was an operation last recorded? Such information supports efficient lookup and access checks. It also allows applications to examine properties without interpreting file contents.

A file format may contain its own **embedded metadata**, such as image dimensions or a document author field. That is part of the file's payload from the filesystem's perspective. A JPEG creation-date field is not the same thing as a filesystem creation timestamp. Similarly, an application database may record an ingestion time that is independent of the filesystem's last-write time.

## 4. Typical metadata fields and interpretation

| Field | Plain-language meaning | Important limitation |
|---|---|---|
| Object type | Regular file, directory, symlink or another kind of object | Not necessarily the application format; a regular file named `.png` need not be PNG |
| Logical size | Length of the regular file's byte sequence | Directory size has different semantics; not the sum of descendants |
| Allocation information | Filesystem-reported space associated with the object | May omit shared-space accounting and filesystem overhead |
| Mode (Unix-like) | Object type and permission-related bits | Effective access also depends on other policy and context |
| UID / GID | Numeric user / group identifiers in a Unix-like model | Not universal account identifiers; sanitize them |
| Owner and access rules | Security information, including possible ACLs (access control lists) | Owner is not necessarily author or sole authorized user |
| Attributes | Flags such as hidden or read-only where supported | Flags do not alone define effective access |
| Timestamps | Recorded times associated with creation, access or changes | Meaning, precision, availability and update policy differ |
| Object identifier | Filesystem-provided identity value | Scope and lifetime are limited |
| Link count | Number of hard-link names for a regular file in the applicable model | Not a count of copies, open handles or symbolic links |

Do not assume all filesystems support all fields. Metadata queries may fail for missing paths, insufficient access, unavailable storage or unsupported properties. A tool may display derived fields, a rounded number, or a platform-specific attribute rather than raw filesystem data. Use `U` (unknown/unavailable) instead of inventing a value.

### 4.1 Linux inode-oriented conceptual model (M)

An **inode** represents a filesystem object in the Unix-like model used here. The inode number identifies that object within its filesystem, subject to lifetime and implementation constraints. On Linux, the Virtual File System (VFS) provides a common interface to multiple filesystem implementations. An application requesting properties through a `stat`-family interface supplies a path or, for certain interfaces, an open-object reference. The VFS resolves the object and obtains attributes through the relevant implementation. A directory-entry cache (dentry cache) and in-memory inode objects can avoid repeated disk lookup. On-disk directory records and cached dentries are related but not identical structures.

```text
Application requests properties of a known path
                |
                v
OS filesystem interface / Linux VFS
                |
                v
Path lookup: parent directories -> final entry
                |       (may use cached dentries)
                v
Relevant filesystem object (inode in this model)
       | type | mode | UID/GID | length | times | ID | link count |
                |
                v
Selected attributes returned to application
```

This is a simplified Linux model. A symlink may be followed or inspected itself depending on the interface/options; do not inspect unknown links in practical work. Other systems can have different internal records, APIs and naming conventions. Windows file information may expose an end-of-file length, allocation size, attributes and file ID through supported interfaces; these are not a requirement that Windows implement Unix inodes.

## 5. Logical size, allocated size and storage calculations

### 5.1 Units and assumptions

`B` means byte (8 bits); `b` means bit. `KiB = 1024 B`, `MiB = 1024² B`; `kB = 1000 B`, `MB = 1000² B`. Use exact bytes for comparisons. A logical file of 5000 B has 5000 byte positions, whether its contents are zeros, text or encoded media.

A **filesystem allocation unit** is a unit of storage allocation in a specified teaching model (sometimes called a block or cluster, depending on implementation). Do not equate it automatically to a device's logical sector, memory page or CPU cache line. In a simple model with a dense file, fixed-size whole allocation units and no inline storage, compression, holes or sharing:

- `L` = logical file length (B).
- `A` = allocation-unit size (B), positive.
- `N = ceil(L / A)` = number of whole data allocation units.
- `Q = N × A` = modeled allocated data bytes.
- `W = Q − L` = unused payload capacity within those units.

`ceil` means round upward to the smallest integer greater than or equal to the input. The division is dimensionless; multiplication by bytes per unit gives bytes. The formula excludes directory metadata, inode storage, allocation maps, journal and other overhead. For `L = 0`, it predicts zero data units only, not zero overall disk use.

### 5.2 Required worked example: 5000 B

Given `L = 5000 B` and `A = 4096 B`, one unit is too small.

1. `5000 / 4096 = 1.220703125` units.
2. `N = ceil(1.220703125) = 2` units.
3. `Q = 2 × 4096 = 8192 B = 8 KiB`.
4. `W = 8192 − 5000 = 3192 B` unused payload capacity.

```text
Allocation unit 1: 4096 B payload
Allocation unit 2:  904 B payload + 3192 B unused capacity
                   --------------------------------------
Logical length:    5000 B
Modeled allocation:8192 B (two complete units)
```

Check: 4096 + 904 = 5000; 904 + 3192 = 4096. This is a calculated result (C), not a measurement of your disk.

| L (B) | A (B) | N | Q (B) | W (B) |
|---:|---:|---:|---:|---:|
| 0 | 4096 | 0 | 0 | 0 |
| 1 | 4096 | 1 | 4096 | 4095 |
| 4096 | 4096 | 1 | 4096 | 0 |
| 4097 | 4096 | 2 | 8192 | 4095 |
| 5000 | 4096 | 2 | 8192 | 3192 |
| 12288 | 4096 | 3 | 12288 | 0 |

A sparse file can report a large logical length with few allocated data blocks. A compressed file can occupy less allocated space than its uncompressed logical bytes. Shared extents can mean two distinct objects refer to some of the same stored data. Filesystems may store small data inline or reserve extra blocks. Consequently, the formula is not a general physical disk-usage calculator. Do not create large sparse files or measure actual allocation behavior in this lesson.

## 6. Timestamps: four different questions

A timestamp is a recorded time value associated with an event or property. It is not a complete event history. A field may be updated repeatedly, may have been preserved by a copy utility, or may be unset/unsupported.

| Field in Unix-like model | Question it approximately answers | Caveat |
|---|---|---|
| `mtime` (modification time) | When was file content last modified according to the recorded field? | Can be preserved or explicitly set; directory mtime concerns directory entries rather than all descendant payloads |
| `atime` (access time) | When was access last recorded? | Updates may be delayed or suppressed by filesystem/mount policy; reading can change it |
| `ctime` (status-change time) | When did file status last change? | Includes relevant metadata changes and generally data changes; **not creation time** |
| Birth/creation time | When was the filesystem object recorded as created? | May be unavailable; not the date its information was first authored |

On Windows, common displayed fields include `CreationTime`, `LastWriteTime` and `LastAccessTime`. They concern creation, writing and access, respectively; their actual semantics depend on filesystem, tool and OS. A Windows change-time field may be available in lower-level interfaces, but a typical Properties panel is not required to expose it. Do not map Windows CreationTime to Unix ctime. Some tools use names differently; inspect the field definition rather than relying on spelling.

### 6.1 Timezone, resolution and update policy

- **Timezone:** UTC (Coordinated Universal Time) is a common comparison convention. A GUI may show local time while the filesystem stores another representation. Record the displayed timezone or `U` if unknown; never assume two local-time strings are comparable.
- **Resolution:** the smallest recorded increment differs among filesystems and fields. A display that shows seconds can hide finer resolution, while a high-resolution numeric representation does not guarantee that events were actually measured at that precision.
- **Update policy:** deferred or suppressed access-time updates can mean a recently read file still shows an earlier atime. Metadata inspection and content reads are distinct; an operation that leaves payload bytes unchanged can still affect metadata.
- **Clock quality:** a misconfigured clock, time adjustment, timestamp preservation, or application behavior can produce surprising orderings. A timestamp by itself is not a trusted audit log.

Worked example (S): two files both display `10:00:00 UTC` in a tool that truncates to seconds. Their underlying event times might be `10:00:00.100` and `10:00:00.800`; a 0.7 s difference is invisible in the display. If one field records only a coarser time, do not infer sub-second order from it.

### 6.2 Paper timeline: one possible Linux-like scenario

```text
09:00  create regular file       -> birth recorded if supported
09:05  write changed bytes       -> mtime and ctime generally updated
09:10  read file                 -> atime may update; not guaranteed
09:15  authorized mode change    -> ctime generally changes
                                     (payload need not change)
```

The timeline illustrates meanings only; do not run a permission-changing command. Assume ordinary successful operations on a filesystem supporting these fields, no deliberate timestamp editing, and no clock anomalies. At 09:15 you cannot infer that content was changed merely because ctime changed. You also cannot assert atime is exactly 09:10 without knowing the policy. Birth time may be `U` even with other timestamps present.

## 7. File identifiers, names and object lifetime

An identifier helps refer to a filesystem object without relying exclusively on a pathname. In the ordinary Linux inode model, the pair `(device/filesystem identity, inode number)` is useful for distinguishing live objects within the relevant system view. An inode number alone is not a global ID. The same number may appear on different filesystems; after deletion the allocator may reuse an identifier. Remote mounts, virtual filesystems, namespaces and special implementations can expose different identity properties. Windows IDs are also volume/filesystem scoped and may be reused or have limitations depending on implementation. Obtaining them via native APIs is awareness only here.

```text
Same filesystem D1, same observation interval

data/a.txt       ----\
                      > object 42 ---- logical bytes (9 B)
docs/a-alias.txt ----/       hard-link count = 2

data/a-copy.txt  ------> object 77 ---- logical bytes (9 B)
                             hard-link count = 1
```

Both names pointing to 42 are aliases of one object under the model. This is not a backup copy. The separate object 77 may have equal bytes or different bytes of the same length. Link mechanisms are expanded in Lesson 06; the diagram is supplied reasoning, not a practical command sequence.

### 7.1 Required original roadmap example

| S — illustrative metadata (same local filesystem D1) | Object ID | Logical size | Link count | mtime UTC | ctime UTC |
|---|---:|---:|---:|---|---|
| `data/a.txt` | 42 | 9 B | 2 | 10:00 | 10:05 |
| `docs/a-alias.txt` | 42 | 9 B | 2 | 10:00 | 10:05 |
| `data/a-copy.txt` | 77 | 9 B | 1 | 10:00 | 10:10 |

Assume ordinary regular files, one local inode-oriented filesystem, a stable observation and no ID reuse during that observation. The table is S (supplied), not output from your machine.

1. Count names: 3.
2. Count distinct scoped identities: `(D1,42)` and `(D1,77)` → 2 objects.
3. Logical length summed by names: `9 + 9 + 9 = 27 B`.
4. Logical length summed once per distinct object: `9 + 9 = 18 B`.
5. Physical allocation is unknown. Sharing, holes, compression and overhead invalidate a direct inference from either sum.
6. All mtimes match, but that does not prove equality of contents between objects 42 and 77. Creation time is unknown; 10:05 and 10:10 are ctime fields, not birth times.
7. The correct next investigation for byte equality is an exact byte comparison or a cryptographic hash comparison against a trusted reference (Lesson 15). A matching hash is strong evidence under its assumptions, not authenticity or mathematical proof of equality.

### 7.2 Identity and content are separate dimensions

| Case | Object identity | Content equality |
|---|---|---|
| Rename within same filesystem, ordinary rename, no replacement of source object | Normally same | Rename alone does not change payload |
| Two hard-link names in the stated model | Same | Refer to the same logical file at a given instant |
| Ordinary copy to a new file | Separate | Expected equal on successful exact copy; verify |
| Same filename after deleting/recreating a file | Possibly different, ID may be reused | Unknown |
| Two equal-sized files on different volumes | Cannot infer from numeric ID | Unknown |
| Same object after editing bytes | Can remain same | May differ from earlier version |

A stable identifier does not identify a particular *version* of content. Nor does equal content require equal identifiers. If a program changes a file during a scan, metadata and later content may describe different moments. This lesson uses stable private synthetic data, not concurrent modification tests.

## 8. What common file operations can change

The following table gives typical behavior, not universal guarantees. All actions except the bounded copy in Section 9 are paper scenarios; do not test deletion, overwrite, attribute edits or movement outside the sandbox.

| Operation | Payload | Namespace / identity | Metadata implications |
|---|---|---|---|
| Inspect properties | Not intentionally changed | Normally same object | Display may be incomplete; not proof of no system effects |
| Read known regular file | No intended byte change | Same object | atime may update |
| Rename ordinary file in same filesystem | Normally unchanged | Name changes; original object retained | Directory metadata and some object timestamps may change |
| Copy to fresh destination | Expected copied bytes | New object in ordinary copy model | Times, owner, ACLs and attributes may differ or be preserved selectively |
| Move across filesystem boundary | Intended contents transferred | May be copy then removal; new identity | Destination metadata depends on tools and support |
| Edit content | May change even if length stays equal | May retain object or editor may replace it | mtime/ctime commonly change; replacement can change identity |
| Extract trusted archive | Expected decoded archived bytes | Typically newly created objects | Archive and extractor determine supported metadata preservation |
| Change access rule (paper only) | Need not change | Normally unchanged | Status-change time or security metadata may change |

A copy utility's name or promise to preserve timestamps does not establish full metadata preservation. The target filesystem might not represent the original ownership, permissions, extended attributes or timestamp precision. Never treat matching modified times as a guarantee of a successful copy. For an actual backup, the required metadata and content must be explicitly defined and checked.

## 9. Safe practical activity: inspect one file and a separate copy

### 9.1 Admission, safety and stopping conditions (M)

Use one already available platform route and the [module entry guide](README.md). No advanced terminal, installation, administrator/root access, ACL changes, timestamp changes, filesystem repair, archive extraction, link creation or deletion. Use only known tiny synthetic regular files, not a user's personal data or the original curriculum directory. If the canonical dataset has not yet been organized, do not construct it early; perform the small independent inspection in a new private disposable scratch sandbox using a known synthetic sample, or use the paper alternative. Full dataset organization is reserved for the guided lab.

Choose a private, local, non-synced, writable learning parent via GUI; verify no unknown links/reparse points, at least 128 MiB free, no low-disk warning. In a fresh unique sandbox, use one known regular sample (at most 1 MiB) and a new copy destination. Keep total case workspace ≤32 MiB, at most 100 created files, one foreground operation at a time; retain at least 128 MiB free. Stop on ambiguous paths, unexpected object types, existing destination, access prompt, resource-limit breach or an operation running beyond 30 seconds. Cancel normally; do not force repairs. Use supplied observations if the environment is unsuitable. Do not upload screenshots of personal system information.

### 9.2 Sample choice and expected bytes

Use a trusted module fixture already supplied by your mentor, such as case G `notes.txt`, or create a small standalone plain-text sample using the trusted editor in the isolated scratch folder (no overwrite). Canonical G note is `G: café` followed by LF, UTF-8 without BOM. Expected bytes in hex: `47 3A 20 63 61 66 C3 A9 0A` = 9 B. This reference is C; if your editor chooses CRLF or BOM, the actual sample is noncanonical. Do not change its bytes merely to force a match, or report 9 B as an observation without measuring. Record the actual byte length and assumption. For this lesson you need not calculate a hash; byte-encoding details are expanded in Lesson 09.

### 9.3 GUI-first procedure

1. Confirm the sandbox and known regular source; use aliases `source` and `copy` in notes.
2. Inspect Properties (Windows or Linux file manager) or Get Info (macOS). Record exact logical bytes if visible; if only a rounded figure is shown, record its displayed unit and mark exact bytes U pending another method. Record type, available times and their precise labels, timezone, ownership/permission summary if accessible, and identifier/link count only if exposed. Do not reveal real paths, usernames or device identifiers.
3. In the same sandbox, create a new empty `copy-inspection/` folder using GUI, confirming the destination does not exist first. Copy the source via the file manager into that folder; do not move it, overwrite it or create an alias. Confirm the original is still present. This changes only disposable workspace state.
4. Inspect the destination properties in the same way. Compare field definitions, logical lengths and recorded times. Do not assume which times are preserved. If an ID is available, compare only within its documented scope, substituting aliases for real identifiers.
5. Cross-check exact length using a second suitable display or one read-only utility below, if available. If only one method is supported, record that limitation rather than inventing a second reading.
6. Explain the evidence and the remaining unknowns. A successful copy operation plus equal length is not a verified byte match. Preserve originals and notes; no cleanup commands are required.

### 9.4 Optional read-only commands (one platform only)

Only use these commands if already comfortable with the terminal and the tools are installed. First navigate visually to the **actual** private sandbox and confirm working directory using `pwd` (Linux/macOS) or `Get-Location` (PowerShell). The roadmap commands below assume a case sandbox containing the known regular fixture `dataset/data/records.csv`. If that fixture does not exist yet, do not create it for this lesson; use GUI for the chosen sample, or substitute only its confirmed safe literal relative name. Never use a path from a paper example on the actual system. Inspect one path at a time; no recursion or wildcards.

| Platform | Example command | Meaning and expected information |
|---|---|---|
| Linux with GNU `stat` | `stat dataset/data/records.csv` | Query file status; typically size, blocks, device/inode, link count, mode and timestamps; birth may be absent |
| macOS with BSD `stat` | `stat -x dataset/data/records.csv` | Extended human-readable status; fields depend on OS/filesystem |
| Windows PowerShell filesystem provider | `Get-Item -LiteralPath 'dataset/data/records.csv'` | Retrieve one item; default display may omit needed properties |
| Windows PowerShell, optional explicit display | `Get-Item -LiteralPath 'dataset/data/records.csv' \| Select-Object Length,CreationTimeUtc,LastWriteTimeUtc,LastAccessTimeUtc,Attributes` | Request specific displayed properties; the pipe sends the returned object to a display-selection command |

In the last table row the Markdown-escaped pipe represents the ordinary PowerShell pipe character `|`; it is not a backslash to type. The complete command is:

```powershell
Get-Item -LiteralPath 'dataset/data/records.csv' | Select-Object Length,CreationTimeUtc,LastWriteTimeUtc,LastAccessTimeUtc,Attributes
```

`-LiteralPath` requests literal interpretation, not wildcard expansion; `-x` in the stated BSD tool requests a human-readable extended display. The examples are read-only with respect to intended file payload and do not change permissions; access-related metadata may still vary. Default GNU `stat` output can expose personal IDs and filesystem identifiers, and its block count units must not be assumed equal to the reported I/O block size. Record exact logical Size, not Blocks × I/O Block. If allocation units are not known, mark allocation U. Native Windows/macOS output is not supplied as measured output. No native file-ID API programming is required; if not exposed, U is acceptable with the paper identity exercise.

### 9.5 Evidence worksheet (fill with your own observations)

Evidence classification: S = supplied synthetic information; C = calculated expectation; D = documented behavior; O = actual learner observation; I = inference; U = unknown. V is author verification, never a learner observation. Keep one evidence row per practical measurement in [learning-notes.md](learning-notes.md).

| Field | Source observation | Copy observation | Evidence label / method / limitation |
|---|---|---|---|
| Sanitized relative alias | ___ | ___ | ___ |
| OS / filesystem if known | ___ | ___ | ___ |
| Type/attributes | ___ | ___ | ___ |
| Exact logical bytes | ___ | ___ | ___ |
| Allocated bytes if meaning established | ___ | ___ | ___ |
| Modification/last write label and time | ___ | ___ | ___ |
| Access label and time | ___ | ___ | ___ |
| Status-change label and time | ___ | ___ | ___ |
| Birth/creation label and time | ___ | ___ | ___ |
| Timezone / displayed resolution | ___ | ___ | ___ |
| Sanitized filesystem and object ID aliases | ___ | ___ | ___ |
| Hard-link count if available | ___ | ___ | ___ |
| Access/owner summary if exposed | ___ | ___ | ___ |
| Second exact-size check and method | ___ | ___ | ___ |

For each unavailable field enter U and reason. Record date, tool/version if accessible, source and destination aliases, observed equality/difference, possible explanation and uncertainty. Do not paste private absolute paths, real user or group IDs, serials, volume IDs or full ACLs.

Paper fallback (S): a source has length 9 B, mtime 10:00 UTC, ID 42 on D1; a copy has length 9 B, mtime 10:00 UTC, ID 77 on D1. Both creation fields are U. Under the stable model these are distinct objects, but the copied bytes have not been verified; the timestamps may have been preserved. The fallback does not establish that you inspected a real system. Mark live worksheet pending if no safe route exists; never substitute fabricated O values.

## 10. Engineering applications and trade-offs

| Discipline | Why metadata matters | Engineering caution |
|---|---|---|
| Software engineering / backend | Scan configuration files and caches; detect missing or unexpected types | Path and modification time alone are weak cache-version keys |
| Data engineering | Inventory inputs by path, length, timestamps and ingestion identity | Late-arriving or copied files may preserve older times; validate bytes/schema and track versions |
| Distributed systems | Coordinate objects across machines and storage services | Local inode IDs are not globally meaningful distributed identifiers |
| DevOps / SRE / platform | Diagnose deployment artifacts, space and access issues | Report logical vs allocated size separately; avoid unsafe permission changes |
| ML / deep learning | Index datasets and checkpoints | Same-size checkpoints can have different weights; record trusted digests and dataset versions |
| MLOps / AI infrastructure | Track immutable releases and restore artifacts | Keep integrity and metadata requirements explicit; do not confuse ID with content version |
| Generative and agentic AI | Audit knowledge-base ingestion and files produced by tools | File properties are evidence, not authorization to read/modify sensitive data |

Metadata enables faster incremental scans: a changed length or mtime can flag a candidate for reprocessing without reading every byte. But an unchanged length/mtime can miss changes, and a new timestamp can trigger unnecessary reprocessing even when payload is identical. A content hash comparison costs reading bytes and computation, yet supplies stronger content evidence when correctly scoped. Rich metadata improves management but increases storage, update and interoperability complexity. In production, choose the identity and change-detection scheme according to correctness requirements, expected failures, cost and source trust; implementation is deferred.

## 11. Common misconceptions and diagnostic reasoning

| Mistake | Correction |
|---|---|
| “The filename is the file ID.” | Names resolve to objects in a namespace; IDs have their own scope. |
| “ctime means created.” | Unix-like ctime records status change. Birth time is separate when available. |
| “Last access must show my last read.” | Updates may be delayed or disabled. |
| “Same size and mtime means identical.” | Many distinct byte sequences share length and timestamp. |
| “The same inode number always means same file.” | Compare filesystem identity and lifetime under supported semantics. |
| “Two hard links are two backup copies.” | They refer to one object. |
| “Allocated bytes = file length rounded up in every filesystem.” | This is only a specified model; actual accounting varies. |
| “A copy always preserves permissions and timestamps.” | Tool, filesystem and options determine what survives. |
| “Metadata proves the file is safe or authentic.” | Neither metadata nor an untrusted hash establishes authorization/authenticity. |

Diagnostic sequence: verify you are inspecting the intended safe path; identify object type; read the field definition and unit; establish platform, timezone and observation scope; distinguish name versus object versus payload; compare only comparable fields; write competing explanations; identify what further evidence would distinguish them; do not change the baseline to make results agree.

## 12. Independent exercises (closed notes first)

Use paper unless explicitly instructed in Section 9. The following supplemental exercises are designed to reinforce the roadmap mastery tasks; they do not replace the module assessment.

1. Draw the four layers connecting `data/a.txt` to its payload and storage. Identify the role of a directory entry.
2. An empty file is 0 B logical. Can you conclude it occupies no metadata space? Explain.
3. Give a simple example of embedded application metadata versus filesystem metadata.
4. In the required table in Section 7.1, independently calculate the name count, distinct object count, two logical sums and explain why allocation is unknown.
5. A different stable local filesystem D2 reports object ID 42. Does it identify the same object as D1/42? What about D1/42 after deletion and recreation?
6. Explain `mtime`, `atime`, `ctime` and birth time. Why is ctime not creation time, and why can atime be stale?
7. A file has mtime 12:00, ctime 12:10, no birth field. Was the content first written at 12:10? Give one alternative explanation.
8. Two files have 9 B length, same mtime and separate IDs. Is byte equality established? What next evidence is needed?
9. In the whole-unit model, compute the number of units, modeled allocation and unused capacity for 5000 B with 4096 B units.
10. Repeat for 8200 B with 4096 B units, then for 8192 B. Explain the difference.
11. A tool shows 100 MB for two files; can their exact byte lengths be assumed equal? Why?
12. On a paper scenario, rename a regular file within its filesystem, then copy it into a new destination. Explain possible identity, payload and metadata outcomes of each action.
13. A file ID stays constant while its contents are edited in place without changing length. Can you use that ID alone as a version key?
14. Explain why a copied training dataset may have identical timestamps but contain invalid data. Distinguish format validity and byte equality.
15. A learner reports birth time equal to Unix ctime because the birth field was unavailable. Correct their evidence classification.
16. Complete the Section 9 worksheet. Explain one observed difference or equality and at least one remaining limitation. If the live route is unavailable, complete the supplied reasoning, label it S/I, and mark live practice pending.

## 13. Answer key and remediation

1. Path components → directory entry → filesystem object/attributes → logical bytes → storage mappings. Directory entries bind names; they are not independent payload copies.
2. No. The object and its name require filesystem structures even with zero logical data bytes.
3. Image dimensions encoded within a PNG are application-format metadata in its payload; filesystem length and modification time are filesystem properties.
4. Three names; two scoped objects; `3 × 9 = 27 B`, `2 × 9 = 18 B`. Neither gives physical consumption due to the allocation model and overhead.
5. No, the numeric inode value is scoped; after deletion/recreation it may be reused. More evidence of scope and lifetime is required.
6. Modification of contents; recorded access; status change including relevant metadata; recorded creation/birth when supported. ctime is not birth. Access updates can be delayed/suppressed.
7. Unknown. An access-rule change or another status change may account for 12:10 without modifying content. Birth is U.
8. No. A byte comparison or correctly performed trusted-reference cryptographic digest comparison is needed. This does not itself establish authenticity.
9. `ceil(5000/4096)=2`; `2×4096=8192 B`; `8192−5000=3192 B`.
10. `ceil(8200/4096)=3`; 12288 B; 4088 B unused. For 8192 B, 2 units, 8192 B allocated, 0 B unused. Eight extra bytes in this teaching model require another allocation unit. Actual allocation may differ.
11. No. The display may round, and MB versus MiB conventions may differ; obtain exact logical byte counts.
12. Same-filesystem ordinary rename generally preserves the object and content while changing namespace entries and possibly metadata. Ordinary copy creates a new object, intended bytes match but require verification, and metadata preservation varies.
13. No. The file ID identifies the object under stated conditions, not a content revision.
14. Timestamps may be preserved or data may be semantically wrong despite valid formatting. Equal bytes could still encode invalid data for the task; distinguish syntax/semantics from integrity.
15. Birth is U. A recorded ctime can be O if actually observed; a creation-time assertion based solely on ctime is unsupported. Do not promote an inference to observation.
16. No universal output. Check the record against actual observations, distinguish unknown fields and do not infer content equality from size/time. A paper alternative is not a live test.

Remediation: if you missed identity questions, redraw the two names pointing to object 42, then use a new example with three aliases of a 12 B file and one separate 12 B object (48 B name sum, 24 B unique logical sum). If allocation was unclear, calculate for 6000 B and 2048 B units (3 units, 6144 B, 144 B unused). If times were confused, draw an independent write/read/metadata-change sequence with an unknown birth time. Retest without consulting the earlier answer. Record the mistake and the corrected explanation in your learning notes.

## 14. Mastery and completion gate

Use the established 0/1/2 scoring: 0 = not demonstrated, 1 = partial/assisted, 2 = independently correct. Do not mark completion merely because you have read the file. All required core competencies must be demonstrated at score 2, with no unresolved safety or evidence violation.

| Required competency | Acceptance evidence | Score |
|---|---|---|
| Explain metadata versus contents and filesystem namespace | Labeled conceptual diagram and accurate explanation | ___ |
| Interpret four timestamp classes with platform caveats | Independent explanation including ctime ≠ birth and atime policy | ___ |
| Interpret scoped IDs and aliases | Correct identity reasoning and 27 B vs 18 B example | ___ |
| Calculate modeled allocation | 2 units, 8192 B, 3192 B unused for 5000 B; explain assumptions | ___ |
| Distinguish metadata from content equality | State why trusted byte/hash comparison is required; avoid authenticity claim | ___ |
| Record metadata and compare copied sample | Sanitized worksheet with source, field definitions, O/C/S/I/U labels and unavailable fields | ___ |
| Safety and evidence integrity | No destructive actions, no exposure of private fields, no invented observations | ___ |

Optional field-specific access may be unavailable; use U with equivalent supplied reasoning for those fields. If a safe live worksheet cannot be performed, retain the paper result and mark the practical requirement pending, rather than claiming independent live competence. No metadata editing is a mastery requirement. A failed task requires targeted remediation and an independent fresh attempt. Revisit after 24 hours and one week. Complete the Lesson 04 entry in [learning-notes.md](learning-notes.md); the [practice questions](practice-questions.md) include the relevant formative items 10–12. The later [module review and mastery check](module-review-and-mastery-check.md) governs final module promotion; this lesson does not replace its live integrity and restore gates.

## 15. Summary and transition

A filesystem distinguishes names, objects, metadata and logical payload. Timestamps represent different recorded properties and can be imprecise, delayed or unavailable. File identifiers are scoped and may be reused. Count names and unique objects separately; logical length is not physical allocation. A copy can preserve some metadata while changing object identity. Matching size and times are insufficient to establish content equality. Inspect safely, record exact units and field definitions, and separate observations from inferences.

In the next lesson, you will connect filesystem objects and paths to volumes, mount points, drive letters and filesystem types. Proceed to [05 — Mount points, drive letters and filesystem types](05-mount-points-drive-letters-and-filesystem-types.md) only after satisfying this lesson's mastery requirements.
