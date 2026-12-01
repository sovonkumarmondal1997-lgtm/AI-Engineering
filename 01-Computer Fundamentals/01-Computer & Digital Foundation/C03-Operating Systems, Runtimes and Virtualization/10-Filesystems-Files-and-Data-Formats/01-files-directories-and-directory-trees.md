# 01 — Files, Directories and Directory Trees

| Curriculum level | Original directory or filename |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| Lesson | `01-files-directories-and-directory-trees.md` |

**Depth:** M — independently master the core concepts; A — explain special objects and implementation variation at awareness level; D — defer implementation.  
**Study sequence:** prerequisite recall → filesystem model → directory tree → calculations → paper practice → independent verification → learning notes.  
**Before starting:** read the module [README.md](README.md), pass its entry diagnostic, and prepare the Lesson 01 entry in [learning-notes.md](learning-notes.md). No programming, administrator access or terminal commands are required.

## 1. Introduction: why files and directories exist

Imagine an SSD containing millions of bytes belonging to documents, images, applications and datasets. A storage device can retrieve information from storage locations, but an application needs a meaningful way to ask for the particular bytes it wants. You should not need to know the physical position of every byte of an image before opening it.

A **filesystem** supplies an organized way to name, locate and manage objects and their contents. A **regular file** represents an ordered sequence of bytes; a **directory** provides a namespace for names referring to filesystem objects. A directory is often called a folder in graphical interfaces. Here, the word *folder* refers to an ordinary filesystem directory, not a virtual search result or other interface-only collection.

For example, a data engineer may keep data records in one directory, configuration settings in another and validation reports in a third. An application can then use a known location to find input data without accidentally reading a validation report as an input record. This is the beginning of reproducible engineering: a later run should be able to identify the same intended set of input files.

The filesystem provides the organization and byte-access mechanisms. A CSV parser, image decoder or other application component interprets the meaning of those bytes. Filesystem organization alone cannot prove that a dataset is valid, secure, durable or recoverable.

## 2. Prerequisite recall and learning objectives

Recall the following from the preceding modules. Answer before viewing the brief key.

| Earlier module | Recall question |
|---|---|
| `02-Number-Systems-and-Digital-Data-Representation/` | How many bits are in one byte? How many bytes are in 4 KiB? |
| `06-Storage-Devices-and-Data-Persistence/` | What is a logical storage block? How does a partition or volume differ from a folder? |
| `08-Operating-Systems-and-Process-Management/` | Why does an ordinary application request file access through an operating system interface? |
| `09-Operating-System-Memory-Management/` | Why can a read be satisfied from RAM rather than persistent media? |

**Recall key:** One byte is eight bits; 4 KiB is 4 × 1024 = 4096 bytes. A logical block is an addressable unit of block storage; a volume is a logical storage resource and a partition is a defined region of a device, whereas a folder is a named directory object within a namespace. Applications normally use controlled OS interfaces to access resources. A cached copy of file data can satisfy a read without accessing the device again.

If any prerequisite cannot be explained independently, revisit the earlier topic before continuing. These questions supplement rather than replace the module entry diagnostic.

### 2.1 What you will be able to do (M)

- Distinguish a filesystem, storage device, partition, volume, directory entry, regular file and directory.
- Draw a nested directory tree and identify root, parent, child, sibling and nested directories.
- Explain a simple name-to-object-to-data mapping, including why a directory does not contain duplicate payloads of its child files.
- Explain how an ordinary file can span multiple storage blocks without the application knowing their physical positions.
- Count regular files and directories independently, declare an inventory boundary, and calculate logical payload sizes in bytes.
- Explain why logical lengths do not establish physical allocation, integrity or the existence of a usable backup.
- Reconstruct the module's nine-file canonical dataset tree on paper, with four immediate child directories.

At A depth, recognize links, mounts and special filesystem objects; explain that filesystem implementations differ. At D depth, leave allocation algorithms, device node operations, filesystem drivers, VFS implementation, detailed linking and path-resolution APIs to their designated lessons or downstream modules.

## 3. From bytes to a regular file

### 3.1 The content abstraction

A byte (B) consists of eight bits (b). A regular file presents bytes in a logical order. In a simple example, a four-byte file may contain the following hexadecimal values. Hexadecimal is base 16 notation; each pair below denotes one byte.

```text
Logical offset:       0    1    2    3
                     +----+----+----+----+
Byte value (hex):    | 41 | 42 | 43 | 44 |
                     +----+----+----+----+
Logical length: 4 B
```

An offset identifies a position measured from the beginning of the file. The example uses zero-based offsets. Interpreted as ASCII or UTF-8 text, these bytes represent `ABCD`. Another file might contain machine instructions, compressed pixels or numerical records. The byte sequence is the content; the application must know how to interpret it. Detailed encoding and format interpretation belong to Lessons 09–11.

A regular file may be empty (logical length 0 B). It still has an identity and may have metadata and a name. An empty file is not the same as a missing file.

### 3.2 Name, contents and metadata

A name such as `records.csv` is a way to refer to an object through a directory. The file contents are the actual bytes. Metadata is information maintained about the object, such as size, timestamps, ownership, permissions and identity where supported.

| Aspect | Example (S: supplied model) | What it tells you |
|---|---|---|
| Name | `records.csv` | A label used for lookup in its parent directory |
| Logical length | 46 B | Number of bytes in the regular file's logical byte sequence |
| Contents | A small table encoded as bytes | What an appropriate application can interpret |
| Metadata | A modification time or access policy | Selected object properties, not proof of content correctness |
| Filesystem object identity | Illustrative object number 17 | An implementation-specific reference, not a globally unique ID |

These are related but distinct. Two files can have identical content while being different objects. Two directory entries can refer to one underlying file through hard links. A name may change without changing its underlying contents. Detailed metadata and links are covered in Lessons 04 and 06.

### 3.3 Regular files and other objects

| Object | Foundational meaning | Practical treatment here |
|---|---|---|
| Regular file | Ordinary byte-addressable content | Count as a regular file |
| Directory | A namespace of entries referring to objects | Count separately as a directory |
| Symbolic link | Special object that refers to a target path | Recognize only; do not follow or create in this lesson |
| Device special file (Unix-like systems) | Interface to a device or driver | Awareness only; never access for this lesson |
| Named pipe (FIFO: first in, first out) | Named communication channel | Awareness only; not an ordinary stored dataset |
| Filesystem-named socket | Communication endpoint exposed through a filesystem name | Awareness only; never connect for this lesson |

The exact object types, representation and available operations vary by operating system and filesystem. A graphical icon or filename suffix is not a reliable object-type test. Special objects may not behave like a finite byte sequence on persistent storage; do not count them as regular dataset files. Do not open unfamiliar objects to discover what they do.

## 4. What a filesystem does

### 4.1 Responsibilities

| Responsibility | Why it matters |
|---|---|
| Namespace and lookup | Lets applications find objects by names and directory relationships |
| Data organization | Associates logical file content with storage or another backing resource |
| Allocation and free-space management | Tracks which storage resources can be used for data and metadata |
| Metadata management | Maintains object properties according to filesystem capabilities |
| Access mediation | Cooperates with OS security mechanisms to enforce applicable access policies |
| Consistency | Maintains filesystem structures using implementation-specific mechanisms |

Not every filesystem implements every capability in the same way. For example, a memory-backed filesystem can expose regular files without persistent storage, and a network filesystem may access data on a remote server. A regular file interface does not by itself guarantee persistence, and consistency mechanisms do not by themselves guarantee recovery of all application data. Lessons 13–15 address durability and recovery in more detail.

### 4.2 Device, partition, volume and filesystem

The following is a simplified example of a local block-backed filesystem, not a requirement for every storage architecture.

```text
SSD or HDD (storage device)
    |
    +-- logical block address space
          |
          +-- partition / volume (logical storage resource in this example)
                |
                +-- filesystem (organization and mapping)
                      |
                      +-- root directory
                            +-- named subdirectories and regular files
```

SSD means solid-state drive; HDD means hard disk drive. The device exposes addressable storage units. A partition describes a region of storage, and a volume supplies a logical storage resource that can be built from different underlying arrangements. A filesystem can be created on a suitable volume or other backing resource. When made available to an OS namespace, it presents named objects, not physical block addresses.

The indentation in the diagram represents conceptual dependencies, not file nesting at every level. A partition is not a directory; a directory is not a reserved physical disk region. A single volume can have many directories, and a visible directory tree may incorporate more than one filesystem. Lesson 05 develops that distinction further.

### 4.3 One file can occupy many blocks

Imagine a simple uncompressed regular file of 10 bytes on a hypothetical filesystem using 4-byte data blocks. Real allocation units are commonly much larger; these tiny blocks are chosen only to make the mapping visible. Assume no sparse regions, sharing, inline data or compression, and a separate full block for the final partial portion.

```text
File's logical sequence (10 B): A B C D E F G H I J

Logical file portions       Example backing block numbers
Offsets 0–3: A B C D   --->  block 12: [A B C D]
Offsets 4–7: E F G H   --->  block 27: [E F G H]
Offsets 8–9: I J       --->  block 31: [I J _ _]
```

Arrows mean mapping, not copying. Block numbers are illustrative logical backing addresses, not physical SSD cell addresses. Underscores represent unused capacity in the last allocated data block, not additional logical file bytes. The application sees the sequence from A to J. It need not know that the backing blocks are nonconsecutive.

Let `L` be logical length in bytes, and `B_block` be the hypothetical data-block size in bytes. Under the simplified assumptions above:

```text
Number of data blocks = ceil(L / B_block)
Allocated data-block capacity = number of data blocks × B_block
Unused capacity in final data block(s) = allocated capacity − L
```

`ceil` means round up to the next integer if the quotient is not already an integer.

For the example:

1. Divide: 10 B / (4 B per block) = 2.5 blocks.
2. Round up: 3 blocks.
3. Calculate data-block capacity: 3 × 4 B = 12 B.
4. Calculate unused capacity: 12 B − 10 B = 2 B.

**Result (C: calculated):** 10 B logical length, 12 B allocated data-block capacity in this model, with 2 B unused in its final block. This is not the full device-space usage because metadata and allocation structures are excluded. Do not apply this model unconditionally to real files.

A sparse file may have logical regions that read as zeros without backing allocation for those regions. Compression can reduce the physical representation; shared extents may let different file objects share stored ranges. Filesystems may also store small content within metadata structures. Consequently, logical length alone cannot reveal how much additional device capacity a file consumes.

## 5. Directory entries and lookup

### 5.1 A directory is a namespace, not a box of duplicated bytes

A directory contains or manages associations between names and object references. A simple inode-based filesystem model can illustrate this. An inode is a filesystem object record describing metadata and information needed to locate content; an inode number identifies that record within its applicable filesystem context.

```text
Directory object: dataset/
    name             object reference
    records.csv  --> inode 17 --------> file data locations
    media        --> inode 21 --------> directory entries for media/

Directory object: media/
    tile.png     --> inode 32 --------> file data locations
```

The inode numbers are S (supplied synthetic values), not actual observations. The references are simplified; an implementation may use additional metadata and extent structures. A directory entry associates a name with an object rather than copying the regular file's payload into the parent directory. The directory itself may occupy storage for its own entries and metadata, even if it contains no user-visible entries. An empty directory is therefore still a directory object.

A namespace is the organized set of names and relationships through which objects can be located. In this model `records.csv` and `media` are names in the `dataset` namespace. Different directories can contain the same filename, but within a particular directory two ordinary entries cannot occupy the same effective lookup name under that filesystem's naming rules. Case behavior is studied in Lesson 03.

### 5.2 How an application finds a file (Linux conceptual model)

Suppose an application requests `/lesson/dataset/records.csv`. For the example, assume the path exists, the process has sufficient access, and all intermediate entries are ordinary directories in a stable namespace.

```text
Application requests /lesson/dataset/records.csv
                       |
                       v
Linux VFS: lookup from process root
                       |
                       v
/ -> lesson -> dataset -> records.csv
                       |
                       v
Directory entry identifies file object
                       |
                       v
Filesystem-specific operations access content
```

The Virtual File System (VFS) is a Linux kernel abstraction that provides common filesystem interfaces while permitting different filesystem implementations. The VFS can use cached directory-entry information in RAM; when necessary it consults filesystem-specific lookup operations and object records. On a successful open, the kernel establishes open-file state, through which later operations can access the object. We will not implement the VFS, open-file state or path traversal here.

This mechanism is not a universal Windows or macOS implementation diagram. Other platforms expose filesystem interfaces and have their own internal object models and naming rules. The important transferable distinction is **name lookup → object identification → operation on the object**.

### 5.3 Where the bytes come from

The following original module architecture diagram is a conceptual local buffered-file path, not a strict sequence for every I/O mode.

```text
Application (data model, parser, encoder, buffer)
        | open / read / write / close via library and OS interface
Kernel filesystem abstraction (namespace, permissions, open objects)
        | filesystem implementation (metadata, logical file offsets)
OS page cache / filesystem I/O / block layer
        | controller and device cache
Persistent media (or remote storage backend)
```

Read this from top to bottom as the request moving toward the backing resource; file data or an error may return upward. I/O means input/output. OS means operating system. RAM means random-access memory. A read may be served from the OS page cache, so the device need not be accessed. Writes can remain buffered at multiple layers. This diagram does not guarantee that all writes are persistent after an application receives success; detailed buffering and synchronization are reserved for Lesson 13.

## 6. Understanding directory trees

A directory tree is a hierarchical drawing of names. It lets you see the relationships between a starting directory, its children and further descendants.

- **Root:** the starting node of the tree being considered. `/` is the root of a Unix-like process's filesystem namespace; an inventory can also choose a smaller subtree root such as `dataset/`.
- **Parent:** the immediate directory containing a named entry in the ordinary tree model.
- **Child:** an entry directly inside its parent directory.
- **Sibling:** entries sharing an immediate parent.
- **Nested directory:** a directory below another directory.
- **Leaf:** a node with no displayed children in the drawing; it may be a regular file, a special object or an empty directory.
- **Path:** an ordered name sequence used to locate an object in a namespace. Absolute and relative paths are the subject of Lesson 02.

Tree notation: `├──` introduces a child followed by additional siblings, `└──` introduces the last child, and `│` carries the branch down to subsequent siblings. A trailing `/` labels an ordinary directory in our diagrams; it is not part of its stored name. File and directory types in examples are explicitly supplied; do not infer a real object's type solely from punctuation.

### 6.1 Original worked tree

```text
/ (conceptual root of process namespace)
└── lesson/ (directory)
    ├── dataset/ (directory)
    │   ├── records.csv (regular file, bytes)
    │   └── media/ (directory)
    │       └── tile.png (regular file, bytes)
    └── evidence/ (directory)
        └── inventory.txt (regular file, bytes)
```

Identify each relationship:

| Entry | Type | Immediate parent in this tree |
|---|---|---|
| `/` | Root directory | Not applicable in this drawing |
| `lesson/` | Directory | `/` |
| `dataset/` | Directory | `lesson/` |
| `records.csv` | Regular file | `dataset/` |
| `media/` | Directory | `dataset/` |
| `tile.png` | Regular file | `media/` |
| `evidence/` | Directory | `lesson/` |
| `inventory.txt` | Regular file | `evidence/` |

`dataset/` and `evidence/` are siblings. `records.csv` and `media/` are also siblings, although they are different object types. `tile.png` is a descendant, but not an immediate child, of `dataset/`.

### 6.2 Count objects using an explicit boundary

**Question:** Count directories and regular files strictly below `lesson/`, excluding `/` and `lesson/` itself. Do not count hidden or unshown objects; the supplied tree is the complete teaching model.

Method 1 — enumerate each type:

- Directories: `dataset/`, `media/`, `evidence/` → 3.
- Regular files: `records.csv`, `tile.png`, `inventory.txt` → 3.

Method 2 — group by immediate parent:

| Parent | Immediate directories | Immediate regular files |
|---|---:|---:|
| `lesson/` | 2 | 0 |
| `dataset/` | 1 | 1 |
| `media/` | 0 | 1 |
| `evidence/` | 0 | 1 |
| Total | 3 | 3 |

The two methods agree. If counting the selected root `lesson/` as well, the directory count would be 4, not 3. If including `/` too, it would be 5. Always declare the root and inclusion rule before comparing counts.

### 6.3 Calculate total logical payload

Assume the following supplied logical sizes, in bytes. `inventory.txt` has an illustrative size unrelated to the later canonical dataset.

| Regular file | Logical bytes (S) |
|---|---:|
| `records.csv` | 46 |
| `tile.png` | 79 |
| `inventory.txt` | 120 |

Let `N` be the number of regular-file entries in the chosen scope, and `s_i` the logical byte length of the i-th regular file. In a tree with one name per regular file and no hidden or special objects in scope:

```text
Total logical payload = s_1 + s_2 + ... + s_N
```

1. Add the first two lengths: 46 B + 79 B = 125 B.
2. Add the third: 125 B + 120 B = 245 B.
3. Cross-check by group: `dataset/` contributes 125 B; `evidence/` contributes 120 B. Sum = 245 B.

**Answer (C):** 245 B logical payload and three regular files. The result excludes directory metadata, block slack and allocation overhead. It is not a measurement of volume usage. With hard links, a sum over filenames may count the same underlying object more than once; define the counting rule first.

### 6.4 Choose an inventory root

An inventory is a list of the objects included in a defined scope. If the inventory root is `dataset/`, only the following two regular-file paths are in scope:

```text
records.csv
media/tile.png
```

The inventory's relative names are written from `dataset/`. `inventory.txt` is outside the dataset boundary, and is not an input. Dataset logical payload is 125 B in this example. Do not include the root's own directory metadata or an evidence file in that sum. Lesson 02 will teach exact path-resolution rules.

### 6.5 A tree of names is not necessarily a tree of objects (A)

A name listing can look like a simple tree while two names point to one object, or a link points elsewhere. A mount can incorporate another filesystem into the displayed namespace. The simplified illustration below shows why a name count need not equal an object count.

```text
Directory entry a.txt ----+
                          +--> same file object --> one content sequence
Directory entry b.txt ----+
```

This is a hard-link preview, not an instruction to create links. A symbolic link is different: its target is named by a path. The name tree and object-reference graph are different views. Do not follow unknown links or assume a visually nested path remains in the same storage resource. Detailed link behavior and mounts are deferred to Lessons 05–06.

## 7. Guided paper practice: reconstruct Case G

This exercise uses the module's canonical synthetic case G. It is a paper organization task; **do not create the actual `dataset/` tree until the guided lab**. The names and sizes below are supplied inputs (S), not learner observations (O).

### 7.1 Input list

The inventory root is `dataset/`. Each slash below separates components of a relative path; the final component is a regular file. All four parent directories are ordinary directories. There are no extra entries, hidden files or links inside the dataset model.

| Relative path | Logical size (B) |
|---|---:|
| `config/config.yaml` | 59 |
| `data/records.csv` | 46 |
| `data/signature.bin` | 5 |
| `data/summary.json` | 32 |
| `docs/notes.txt` | 9 |
| `docs/repeat.txt` | 512 |
| `media/clip.mp4` | 1591 |
| `media/tile.png` | 79 |
| `media/tone.wav` | 1644 |

Before reading the answer, draw the tree, group the paths by their first component, count the immediate child directories, count the regular files, and compute the sum of logical sizes. Identify the scope root without including it in the descendant directory count.

### 7.2 Worked answer

```text
dataset/
├── config/
│   └── config.yaml
├── data/
│   ├── records.csv
│   ├── signature.bin
│   └── summary.json
├── docs/
│   ├── notes.txt
│   └── repeat.txt
└── media/
    ├── clip.mp4
    ├── tile.png
    └── tone.wav
```

| Parent directory | Regular-file count | Logical byte subtotal |
|---|---:|---:|
| `config/` | 1 | 59 |
| `data/` | 3 | 46 + 5 + 32 = 83 |
| `docs/` | 2 | 9 + 512 = 521 |
| `media/` | 3 | 1591 + 79 + 1644 = 3314 |
| Total | 9 | 3977 |

Cross-check: 1 + 3 + 2 + 3 = 9 regular files. There are exactly four immediate child directories (`config`, `data`, `docs`, `media`), and no deeper directory descendants in the model. Including `dataset/` itself would give five directories. The sum 59 + 83 + 521 + 3314 = 3977 B is the canonical G logical payload, not an observed measurement or physical allocation.

### 7.3 The surrounding case workspace

The roadmap's workspace diagram shows the intended logical organization of the case:

```text
fs10-<unique>/                     fresh directory
├── inbox/                         initial nine fixtures
├── dataset/                       copy or move only the listed files here
│   ├── config/config.yaml
│   ├── data/records.csv
│   ├── data/signature.bin
│   ├── data/summary.json
│   ├── docs/notes.txt
│   ├── docs/repeat.txt
│   ├── media/clip.mp4
│   ├── media/tile.png
│   └── media/tone.wav
├── evidence/                      inventory, manifest, calculations, notes
├── mutation/                      separate disposable copy of notes.txt
├── backup/                        separate verified dataset copy or ZIP
└── restored/                      initially absent; new destination for recovery
```

The slash-containing leaves abbreviate a directory and a file; §7.2 expands them. `<unique>` is a placeholder for a unique case suffix, not a literal directory name. The tree depicts planned case roles, not a claim that every path exists simultaneously. The restored destination must initially be absent and be created only at the designated recovery step. `inbox/`, `evidence/`, `mutation/`, `backup/` and `restored/` are outside the `dataset/` inventory. They are runtime lab workspace roles, not new curriculum files.

Explain why this separation matters: a duplicate or mutated note in the mutation directory must not be mistaken for an original dataset file. A backup or restore tree must not be counted as additional input. A copy in the same sandbox is only a learning copy, not production-independent disaster protection.

## 8. Safety and practical boundaries

For Lesson 01, use the supplied paper trees and a notebook. You do not need to open a real filesystem or run a command. Retain one independent tree and one checked calculation in your learning notes. If you cannot safely inspect a file manager, that does not prevent completion of this paper lesson.

The actual creation and organization of the dataset is reserved for [the guided lab](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md). Its future preflight requires a normal account, a new private local non-synced workspace, known regular files, a stable filesystem, at least 128 MiB free and no existing destination conflict. Canonical cases contain nine regular files, each no more than 1 MiB, total no more than 4 MiB, and the workspace ceiling is 32 MiB and 100 created files. Use a single small foreground operation at a time, stop if an operation exceeds 30 seconds, and follow all safety requirements in the module README and roadmap. These are procedural limits, not hard OS-enforced resource isolation. Do not install tools just for this lesson.

Never operate on the original curriculum tree, system directories, unknown links, personal datasets or production storage. No administrator/root operations, permission changes, mounts, device access, recursive deletion, crash experiments or untrusted archive handling are authorized. An unexpected prompt, unknown object type, ambiguous path, lack of permission or insufficient space is a stop condition for future live work; use a paper fallback and report the limitation. Do not fabricate any observation. No cleanup or filesystem modification is needed for this lesson.

## 9. Real-world engineering applications and trade-offs

A directory hierarchy is an engineering decision because it influences where programs look for inputs, how operators investigate results, and how artifacts can be kept separate. A predictable namespace reduces ambiguity, while actual integrity, access and recovery controls must be implemented separately.

| Discipline | Application of today's concepts |
|---|---|
| Software engineering | Separate source, configuration, tests and generated artifacts so that tools operate on the intended scope. |
| Data engineering | Separate input records from validation evidence to avoid unintended ingestion; record the exact input inventory. |
| Backend and distributed systems | Distinguish application-visible paths from storage resources; local and remote service instances need not see the same namespace. |
| DevOps, SRE and platform engineering | Keep deployment configuration and operational logs identifiable; avoid assuming the host and container expose identical trees. |
| ML and deep learning | Keep training inputs separate from generated checkpoints and evaluation outputs; layout alone does not prevent data leakage. |
| MLOps and ML platforms | Define versioned artifact inventories and expected paths; later integrity checks establish byte-level evidence. |
| Generative AI and agentic AI | Separate source documents, derived indexes, generated outputs and review evidence; folder names alone cannot enforce agent authorization. |
| AI infrastructure and full-stack AI | Understand logical input size versus actual storage usage and the need to measure storage for deployment capacity planning. |
| Solution engineering | Explain a proposed data layout and its boundaries to customers without claiming that the layout alone proves security or recovery. |

### 9.1 Flat versus nested organization

| Design | Benefits | Trade-offs |
|---|---|---|
| Flat directory | Easy to see a small collection at once; short paths | Name collisions, clutter, unclear roles as collection grows |
| Nested directories | Clearer grouping, ownership and tool scope; supports reuse of names in different folders | Longer paths, more navigation, overly deep structures can obscure relationships |

For the canonical nine-file dataset, grouping by config, data, docs and media makes purpose visible without unnecessary depth. For a different problem, choose a hierarchy based on access patterns, application expectations and maintainability rather than copying a pattern blindly. A shallow hierarchy does not guarantee faster execution; real lookup performance depends on the filesystem, caching, workload and implementation. Access control, schema validation and backup policy require more than folders.

## 10. Common mistakes and how to reason about them

| Misconception | Correction |
|---|---|
| A folder physically contains every byte of all child files. | It organizes names and references; actual data mapping belongs to the filesystem. |
| A partition is just a large folder. | A partition is a storage region; a folder is a filesystem namespace object. |
| A file occupies a single block. | Logical content may map to many nonconsecutive backing blocks. |
| A 245 B payload uses exactly 245 B of disk space. | Logical bytes and allocated storage differ; metadata, allocation units, compression and sharing matter. |
| Every leaf in a tree is a regular file. | An empty directory or a special object can be a leaf too. |
| Two equal filenames identify the same object. | Names depend on their parent namespace and lookup rules. |
| Two names necessarily identify two different objects. | Hard links can reference the same object. |
| Every nested directory is on the same volume. | Mount boundaries and links can change the backing resource. |
| A folder named `backup` proves recovery is possible. | A separate copy must be verified and restored; a label proves neither. |
| A `.csv` extension proves valid tabular data. | Format and semantic validation are separate from namespace organization. |

When diagnosing an unexpected count, first check the inventory root and inclusion rule. Next compare expected regular-file paths with the listed paths, separately identify directories and any unknown object types, and only then compare sizes. Do not jump from a discrepancy to an unsupported conclusion such as corruption or disk failure.

## 11. Independent practice — close the worked examples first

These are supplied paper scenarios (S). Do not run them as commands or create these files. Write down assumptions, calculations, and explanations before checking the answer key. Retain the original attempt and correct mistakes instead of erasing them.

### Exercise A — reconstruct the original tree

Given the complete list of regular-file paths `/lesson/dataset/records.csv`, `/lesson/dataset/media/tile.png`, `/lesson/evidence/inventory.txt`, reconstruct the directory hierarchy from `/`. Assume all intermediate objects are ordinary directories. Label all entries and identify parents, siblings and descendants. Count files and directories below `lesson/`, excluding it and `/`. Calculate payload using 46 B, 79 B and 120 B. Explain why allocation is unknown. Change the inventory root to `dataset/` and list the in-scope paths.

### Exercise B — canonical dataset

Without viewing the worked answer, reconstruct the Case G tree from the nine-path input list in §7.1. Count its regular files and immediate directories. Verify by summing counts per parent; compute the logical byte total. Explain why `evidence/` is not part of `dataset/`.

### Exercise C — fresh tree and an empty directory

```text
study/
├── input/
│   ├── a.txt (5 B)
│   └── b.txt (7 B)
├── reports/
│   └── summary.txt (20 B)
└── empty/
```

1. Count regular files and all directory descendants, excluding `study/`.
2. Count immediate child directories under `study/` and regular files inside `input/` only.
3. Sum logical payload below `study/`, then below `input/`.
4. Explain whether `empty/` contributes a regular file or whether it may consume metadata space.
5. Explain why file and directory counts must be separate.

### Exercise D — storage mapping

Use the simplified full-block model in §4.3 with a block size of 8 B and a file of length 19 B. Find the number of data blocks, allocated data-block capacity, and unused capacity. Explain why this cannot predict real allocation for a sparse file. Sketch an example of nonconsecutive backing blocks. Use the model only; do not measure or modify storage.

### Exercise E — teach-back and diagnostic reasoning

1. Explain in your own words the distinction between a storage device, a filesystem, a directory entry, a file object and a file's contents.
2. Draw the conceptual application-to-storage path, label the Linux VFS's lookup role, and explain why a read may not reach the device.
3. If a name listing includes `a.txt` and `b.txt`, can you conclude there are two distinct underlying objects? Explain at A depth.
4. A colleague claims a folder structure proves the dataset's correctness and durability. Explain what is missing.
5. If a future lab displays an unknown linked object, what is the safe response?

## 12. Independent practice answer key

**A:** The reconstructed tree should match §6.1. Three directories below `lesson/` (`dataset`, `media`, `evidence`); three regular files; 46 + 79 + 120 = 245 B. The file names in scope under `dataset/` are `records.csv` and `media/tile.png`; their sum is 125 B. Physical allocation is not established by logical lengths. Check each parent against §6.1, not only the final count.

**B:** Four immediate child directories and nine regular files; the group counts are 1, 3, 2 and 3. The subtotals are 59, 83, 521 and 3314 B; total 3977 B. `evidence/` is a sibling of `dataset/` at the case level and not included. Compare every relative path with §7.1.

**C:** 3 regular files and 3 directory descendants; 3 immediate child directories; 2 regular files inside `input/`. Total 5 + 7 + 20 = 32 B; input only 12 B. `empty/` is still a directory and may require metadata space even though it adds zero regular-file payload. Combining counts would obscure object type and inventory scope.

**D:** 19 / 8 = 2.375, rounded up to 3 blocks. 3 × 8 = 24 B data-block capacity; 24 − 19 = 5 B unused in the last block. This model assumes every portion has its own allocated block; a sparse representation can omit backing for zero regions. Any three distinct illustrative nonconsecutive block addresses (e.g. 10, 15, 22) are acceptable for the assumed model.

**E:** A storage device supplies backing storage; a filesystem organizes and maps objects; a directory entry associates a lookup name with an object; an object has identity, metadata and content as applicable. A regular file supplies bytes to the application. Linux VFS provides common lookup and operation dispatch; a cached read can be fulfilled in RAM. Two names may be hard links to one object, so two names are insufficient evidence of two objects. A directory layout does not validate data semantics, byte integrity, persistence or recoverability. Stop before following the unknown link; record the uncertainty and use the supplied paper model or an authorized safe route later.

## 13. Mastery and completion gate

The four mandatory checks below preserve the lesson's roadmap requirements. Attempt them without notes or the answer key. A valid answer includes both the correct result and the reasoning; copying the key does not demonstrate mastery.

| Mandatory check | Required evidence | Score (0/1/2) |
|---|---|---|
| 1. Draw and label original tree | Exercise A tree reconstructed from paths; identify every directory and regular file and their parent relationships | — |
| 2. Independently count entries | Exercise A enumeration and independent grouped count: 3 directories and 3 regular files below `lesson/` | — |
| 3. Calculate and qualify payload | Exercise A stepwise 245 B calculation; explain why physical allocation is unknown and identify the `dataset/` inventory boundary | — |
| 4. Draw canonical Case G tree | Exercise B tree with exactly nine regular files and four child directories; cross-check counts and logical payload | — |

Use the module's scoring convention: 0 = not demonstrated or incorrect; 1 = partial or assistance needed; 2 = correct and independently demonstrated. Pass all four checks at score 2 (8/8) before Lesson 02. Also demonstrate the core name-to-object-to-storage mechanism in Exercise E and explain special objects at awareness depth. The score is a lesson readiness gate, not a substitute for later formative assessment, lab, project or module mastery. Do not mark the practical hash/restore gate complete after this paper lesson.

### 13.1 Learning-notes handoff

Use [learning-notes.md](learning-notes.md) to record the study date, prerequisites, a one-sentence mental model, your own labeled diagram, assumptions, prediction and calculation, and evidence pointer. Label supplied inputs S; calculated expectations C; documented facts D; actual personal observations O; inferences I; unknowns U. V identifies author verification in the roadmap, not learner observations. In this lesson paper results should be recorded as supplied/calculated reasoning, not as real filesystem observations. Never disclose home paths, usernames, credentials, device identifiers or real dataset contents.

If a check fails, revisit its explanation, redraw from a fresh path list and calculate again without assistance. Keep the incorrect attempt, explain the correction, and record the fresh retest. Recall the key distinctions after 24 hours and again after one week. Use [practice-questions.md](practice-questions.md) for the corresponding formative questions when available.

## 14. Summary and next lesson

A filesystem provides an organized namespace and manages objects, metadata and data mapping. A regular file presents a sequence of bytes; a directory supplies name-to-object associations rather than duplicate payloads. A tree illustrates the hierarchy of names, which can differ from the underlying object graph. A file may span many blocks. Correct inventory counts and logical sizes require an explicit root and counting convention, and they cannot establish physical allocation, data validity or recovery guarantees.

Return to the original worked tree and explain it aloud without notes. Preserve the four passing checks in your notebook. Actual Case G organization will occur only in the guided lab.

**Next lesson after mastery:** [02-absolute-relative-paths-and-working-directory.md](02-absolute-relative-paths-and-working-directory.md). It develops how a named object is located from an absolute or contextual starting point and why verifying the intended path is essential before file operations.
