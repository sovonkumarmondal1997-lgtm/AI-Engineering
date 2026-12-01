# 05 — Mount Points, Drive Letters and Filesystem Types

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 05 | **Depth:** M (namespace mapping, capacity arithmetic, inspection); A (filesystem family features); D (administration and implementation)  
**Version:** 1.0 — reviewed instructional lesson; conditional freeze.

## 1. Introduction: where does a file actually live?

Suppose a laptop shows two drives, `C:` and `D:`. Does that prove that the laptop has two SSDs? No. A single physical drive can supply two separately accessible storage areas. Conversely, a storage area can be constructed from several devices. A letter, a folder name and a disk are different things.

On Linux, a file under `/data` may reside on storage that is entirely separate from the storage holding `/home`. The familiar directory hierarchy does not necessarily describe the underlying hardware layout. A directory path tells you **how to reach information through a namespace**, not necessarily **where the physical bytes reside**.

This lesson connects the physical storage concepts learned in Module 06 with the directory, path and identity concepts learned in Lessons 01–04. It explains how a filesystem becomes accessible, why several filesystem implementations exist, and why a file that works on one computer may not transfer successfully to another. The objective is reasoning and safe inspection, not changing a computer's storage configuration.

A practical AI example: an engineer has a model checkpoint of exactly 4 GiB and a USB drive with 30 GiB available. The copy may fail if the target uses FAT32 because the filesystem limits the length of an individual file. Free capacity alone does not establish compatibility. Solving such failures requires knowledge of the filesystem and its access path, not merely knowledge of the SSD capacity.

## 2. Prerequisites, outcomes and study sequence

Before studying, recall the following:

| Earlier topic | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bytes, powers of two, decimal and binary size units. |
| Module 06 — Storage Devices and Data Persistence | Logical blocks, partitions, volumes, logical capacity and physical storage. |
| Module 08 — Operating Systems and Process Management | The OS mediates access to resources; applications request operations. |
| [Lesson 01](01-files-directories-and-directory-trees.md) | Filesystem, directory, directory entry, root, regular file. |
| [Lesson 02](02-absolute-relative-paths-and-working-directory.md) | Absolute and relative paths, working directory and actual lookup. |
| [Lesson 03](03-file-names-extensions-hidden-files-and-case-sensitivity.md) | Case behavior and portability. |
| [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md) | File identity scope, metadata, logical length versus allocation. |

### 2.1 Entry diagnostic

Answer without notes, then compare with the key. If any foundational answer is wrong, revisit the corresponding earlier topic.

1. How many bytes are in 1 GiB?
2. Is a partition a folder?
3. What does a directory entry associate with a name?
4. Does an absolute path reveal a physical disk address?
5. Does logical file length necessarily equal physically allocated storage?
6. Can two filesystems implement different naming rules?

**Key:** (1) 1,073,741,824 B. (2) No; a partition describes a storage region, not a directory. (3) A reference to a filesystem object. (4) No. (5) No. (6) Yes, including differences that depend on configuration.

### 2.2 Learning objectives

After this lesson, independently:

- Draw and explain the relationship between device, partition, volume, filesystem and namespace attachment.
- Explain what mounting means, how a lookup crosses a mount point, and why a mount can obscure pre-existing names.
- Distinguish drive letters, mounted folders, volume labels and physical devices in Windows; describe the Unix-like and macOS namespace models.
- Compare FAT32, exFAT, NTFS, ext4, XFS, Btrfs and APFS at foundational awareness depth, with explicit feature and platform caveats.
- Compute the FAT32 conventional individual-file size boundary exactly and convert decimal capacities to binary capacities.
- Inspect the filesystem containing a permitted learning workspace without modifying it, or interpret a supplied sample if actual inspection is unavailable.
- Explain why compatibility, metadata support, capacity, durability and backup requirements must be assessed separately.

### 2.3 Learning method and notation

Read the mechanism, redraw the diagrams, solve the worked calculations independently, then use the safe inspection worksheet and exercises. Record your own mental model and errors in [learning-notes.md](learning-notes.md). Study the relevant reference sections R01, R04, R05–R09 from the module roadmap as directed; the lesson stays at conceptual depth. No programming or advanced terminal skills are required.

M = independently master; A = explain accurately at awareness level; D = defer detailed implementation. Evidence labels: S = supplied synthetic information; C = calculated expectation; D = documented fact (in evidence records, not depth notation); O = actual learner observation; I = inference; U = unknown or unavailable; V = separately identified author verification, never a substitute for learner observations. Context distinguishes the two meanings of D. All diagrams and numerical cases below are educational unless expressly marked otherwise.

## 3. The layers of storage organization (M)

### 3.1 Device, partition, volume, filesystem and path

A **storage device** is a physical or virtual resource that exposes storage to a computer. Examples of physical storage include SSDs (solid-state drives) and HDDs (hard disk drives). A virtual disk may be backed by a file, several devices or a remote system. An OS typically sees a block device through an interface that permits addressed block operations; that interface is not itself a directory tree.

A **partition** describes a region of a disk's logical address space. Partition tables describe regions and their boundaries. A partition is not a collection of files and does not by itself supply directory entries. Some storage configurations do not need a partition table for each filesystem.

A **volume** is a logical storage unit exposed to the operating system or storage software. In a simple example, a partition corresponds to one volume. In more advanced configurations a volume may be composed from multiple partitions or devices, and some systems provide several logical volumes sharing one pool. Terminology is platform-dependent: do not assume that every product uses “volume” at precisely the same abstraction layer.

A **filesystem** is the system of structures and rules that organizes named objects, data, metadata, free space, access and consistency. A filesystem can be backed by a partition, a logical volume, a network service or another abstraction. Many typical local filesystems store information in blocks or allocation units. A filesystem implementation interprets those structures to make operations such as lookup and reading possible. A disk interface such as SATA or NVMe does not determine which filesystem is present.

A **namespace** is the organized collection of names that a process can use to locate objects. A **mount point** is a location through which a mounted filesystem becomes accessible in that namespace. Windows drive letters and mounted folders are examples of volume access paths. A **path** is a name or sequence of names used during lookup; it is not a disk block address.

| Layer | Example (S) | Question it answers |
|---|---|---|
| Device | Disk A, an SSD | What storage resource supplies capacity? |
| Partition | A1, a region of Disk A | Which logical region is designated for a purpose? |
| Volume | A1, exposed as a storage unit in this simple model | Which logical storage unit is presented? |
| Filesystem | NTFS | How are named files and metadata organized? |
| Namespace access | `C:\` | Where can applications enter this filesystem? |
| Directory/file path | `C:\lab\dataset\data\records.csv` | Which object is requested within the accessible names? |

Do not add the numbers of disks, partitions, volumes and mount points as though they represent identical objects.

### 3.2 From storage to an application

```text
Conceptual local-storage model (not mandatory for all systems)

Physical or virtual storage resource
              |
              v
Partition or logical storage arrangement (where used)
              |
              v
Logical volume / filesystem backing storage
              |
              v
Filesystem structures: names, metadata, data, allocation
              |
              v
OS namespace: root, mounted directories or volume access paths
              |
              v
Application path lookup and permitted file operations
```

Arrows show successive abstractions, not a compulsory sequence of reads. A cached operation may not access physical storage at all. The application normally requests a file by name; the OS resolves it and dispatches the operation to the appropriate filesystem implementation. The filesystem interprets offsets and metadata; lower layers address storage. Remote and virtual filesystems may have different backing arrangements.

The following diagram is the original roadmap example. Preserve the labels and interpret the Windows and Linux cases separately.

```text
Disk A -> partition/volume A1 -> NTFS -> C:\ (Windows example)
       -> partition/volume A2 -> NTFS -> D:\ (same physical disk possible)
Disk B -> volume B1 -> ext4 -> /data (separate Linux illustrative example)
Linux root filesystem -> / -> /data [mount point of B1]
```

Disk A illustrates one possible Windows machine with two logical areas. A1 and A2 each contain NTFS; the OS makes them accessible through `C:\` and `D:\`. Two letters therefore do not imply two disks. The separate Linux example attaches B1, which contains ext4, at `/data` under the root filesystem. The root filesystem's backing storage is not specified. Do not count Disk B and the root as necessarily distinct physical devices without additional evidence.

### 3.3 Why counts and capacities do not always correspond

- A single disk can have multiple partitions; each may have a different filesystem, or no ordinary filesystem at all.
- A volume may span storage resources or be virtualized. One volume is not a guarantee of one disk.
- A filesystem can have more than one accessible path; paths need not represent independent data or capacity.
- Multiple APFS volumes can share one container's free capacity. Their displayed available capacities cannot automatically be added together.
- A network share may have a drive letter or mount path without a local disk backing it directly.
- A container may present a filesystem that combines layers and hides physical storage details from its processes.

For a simplified device with two nonoverlapping fixed partitions, capacities can be added within the stated model. Do not extend that arithmetic to pooled, shared, layered or thin-provisioned storage without learning its allocation rules. Thin provisioning is the awareness-level concept that a logical advertised capacity may exceed currently allocated physical capacity.

## 4. Mount points and namespace traversal (M)

### 4.1 Why mounting exists

Recognizing a filesystem's on-storage structures is not the same as making its contents reachable through a pathname. The OS must associate the filesystem with an access location, often by mounting it. This association lets an application use ordinary file operations on that filesystem without knowing the details of its backing device. The operating system controls whether the mount is present and accessible; merely naming a directory does not attach new storage.

In a typical Unix-like namespace, `/` is the root visible to the process. An additional filesystem can be attached at a directory within that tree. A mount is not the same as copying every file from one directory into another.

### 4.2 Before and after an attachment (paper model)

```text
Before mounting B1 (S)                  After mounting B1 (S)
/ [root filesystem]                    / [root filesystem]
├── home/                              ├── home/
└── data/                              └── data/ [B1 filesystem root]
    └── local-note.txt                     ├── records.csv
                                          └── media/
                                              └── tile.png

B1 separately contains records.csv     Lookup enters B1 at /data.
and media/tile.png.                    Underlying local-note.txt is obscured
                                       at that path while B1 is mounted.
```

The examples are hypothetical. In this common local Linux model, the original `local-note.txt` is not erased by attachment; it is simply hidden at that lookup location by the mounted filesystem. If the original mount arrangement is later restored by an authorized administrator, it may again become visible, assuming no other changes. Do not attempt to demonstrate this by modifying mounts. A mount can fail, disappear or expose a different view in a different namespace; always verify actual conditions rather than assuming a path proves an attachment exists.

### 4.3 A lookup step by step

Assume ordinary directories, a known accessible mount at `/data`, no symbolic links, and the required permissions. An application asks to read `/data/media/tile.png`.

```text
Start at the process's root /
       |
       v
Find directory entry data
       |
       v
Cross namespace attachment into filesystem B1
       |
       v
Find media directory inside B1
       |
       v
Find tile.png inside media
       |
       v
Perform the requested operation if authorized and available
```

Linux's VFS (Virtual Filesystem layer) provides common abstractions for file operations and directs requests to filesystem-specific implementations. The mount information affects which filesystem object a path reaches. Caching can accelerate lookup. The exact kernel data structures and namespace traversal rules are deferred. See Lesson 02 for why lexical simplification of a path is not equivalent to real lookup. Access rights, mount availability and symbolic links still matter. A read-only mount prevents ordinary writes through that mount even when a file appears writable by its mode bits; further policies may also apply.

A path is scoped to the view of a process. In particular, a container and its host may show different contents for the same string `/data`. A program cannot infer the host's device topology merely from its own namespace.

### 4.4 Windows drive letters and mounted folders

A drive letter is an access designation, commonly a letter followed by a colon. `C:\` denotes the root of the C drive access path, whereas `C:report.txt` is drive-relative, as explained in Lesson 02. A volume can have a letter, a user-friendly label, both or neither. A label is not necessarily unique, and letters may change. Some volumes are accessible by mounted folders or other volume paths. Windows volume GUID (globally unique identifier) paths are an awareness topic only; do not collect real identifiers.

```text
Illustrative Windows namespace (S)

Volume V1 [NTFS] -> C:\
                    └── datasets\ [mounted folder referring to V2]
Volume V2 [NTFS] -> D:\
                  -> C:\datasets\ [additional access path]
```

In the stated example, `D:\records.csv` and `C:\datasets\records.csv` can refer to the same object because the two paths access V2. There are two volumes, not necessarily two physical disks. There are three access paths in this example, not three volumes. A mapped network drive is another possibility: its letter does not prove local persistent storage. A letter may be absent from some volumes, including system-managed volumes; do not inspect those for this exercise.

### 4.5 macOS and shared APFS capacity

macOS presents a Unix-like hierarchy. Additional accessible volumes may appear under mount directories such as `/Volumes`, but system-managed arrangements and actual paths vary. APFS (Apple File System) can use containers that share storage among several volumes. A simplified example:

```text
Physical device
   └── APFS container (shared capacity)
       ├── Volume V1 -> namespace location A
       └── Volume V2 -> namespace location B
```

Assume a fictional container has 100 GiB usable capacity before the example's volume consumption, V1 uses 30 GiB and V2 uses 20 GiB, with no additional overhead, reservation or quota in this model. The shared remaining pool is 100 − 30 − 20 = 50 GiB. If both volume views report this pool, adding them to get 100 GiB available double-counts the same space. In real systems reservations, quotas, snapshots, metadata and reporting conventions matter. Do not attempt to create or resize volumes to reproduce the example.

## 5. Why filesystem types differ (A)

A filesystem must represent names, data, permissions, timestamps and allocation information. Its design decisions determine which features are available, how efficiently it works for different workloads, and how it responds to failures. A portable removable drive, a desktop system volume and a server storing large files may have different needs. No one filesystem is universally optimal.

Important evaluation dimensions:

| Dimension | Meaning | Engineering consequence |
|---|---|---|
| Compatibility | Availability of suitable readers/writers on intended platforms | A dataset may be readable but not safely writable on a target system. |
| Maximum file length | Largest supported individual logical file | A single model artifact can fail despite ample free capacity. |
| Volume capacity and allocation | Storage addressability and space management | Capacity limits depend on configuration, allocation units and implementation. |
| Metadata and permissions | Supported timestamps, ownership, access rights, links and attributes | A copy between families may lose information or alter behavior. |
| Consistency mechanisms | Journaling, logging or copy-on-write where applicable | Recovery behavior is different from a guarantee of application-level durability. |
| Checksums and redundancy | Some implementations detect corruption or use redundant data | Detection is not necessarily repair; neither replaces backups. |
| Workload and resources | Access pattern, metadata volume, latency, CPU and I/O overhead | Evaluate under representative conditions later, not with unsafe benchmarks now. |

An ACL (Access Control List) describes access rights associated with identities or groups, under the platform's security model. Filesystems that do not store the same native permission metadata may still be accessed through OS-imposed or mount-imposed restrictions. Do not assume absent native ACLs imply unrestricted access. The detailed permission models belong to Lesson 08.

### 5.1 Required filesystem family comparison

The following is the original roadmap comparison; it is a foundational summary, not an exhaustive matrix or an unconditional guarantee of support.

| Filesystem family | Foundational comparison (not an exhaustive feature matrix) |
|---|---|
| FAT32 | Broad legacy compatibility, conventional max file length 2^32−1 B (4 GiB−1 B); does not supply Unix-style native owner/mode or NTFS-style ACLs; OS may emulate access controls. No native journal. |
| exFAT | Portable removable storage with large-file support, no traditional metadata journal in standard exFAT; do not expect NTFS-style access-control semantics. |
| NTFS | Common Windows local filesystem with security descriptors/ACLs, metadata journaling and large-file support; non-Windows write support depends on OS/driver/version. |
| ext4 | Common Linux filesystem with inode-oriented metadata and journaling; journal mode matters. |
| XFS | Linux filesystem with metadata logging/transactions, often used for large-scale storage; feature configuration matters. |
| Btrfs | Linux copy-on-write filesystem with checksums and snapshot facilities; feature flags and exceptions apply. |
| APFS | Apple filesystem with APFS volumes, case-sensitive variants, encryption options and snapshot/COW features; support depends on OS and tools. |

### 5.2 Understanding the seven families

**FAT32 — File Allocation Table, 32-bit variant.** A longstanding filesystem family commonly encountered on removable media and older equipment. Its name does not mean every internal field uses all 32 bits in the same way. The conventional maximum individual regular-file length is governed by its unsigned 32-bit length field. FAT32 is useful when a legacy device supports it but not newer formats. Its limitations include the individual-file boundary and a comparatively simple metadata model. File allocation and directory structures are handled differently from Unix inode-oriented filesystems. Legacy compatibility is common, not guaranteed for every device or volume configuration.

**exFAT — Extensible File Allocation Table.** Designed for larger files and storage resources while retaining a comparatively simple FAT-family structure. A wider file length representation permits sizes well beyond FAT32's conventional file limit. This does not mean every exFAT implementation accepts every theoretically representable length; capacity, device, driver and application restrictions remain. exFAT is commonly supported for exchange between modern Windows and macOS environments and on suitably supported Linux systems. Standard exFAT does not supply traditional metadata journaling or NTFS-style native ACLs. Do not conflate standard exFAT with separately specified extensions or vendor variants.

**NTFS — New Technology File System.** A common choice for Windows local system and data volumes. Its structures support richer object metadata, security descriptors, ACLs and metadata recovery logging. The Master File Table (MFT) is an awareness-level example of how an implementation maintains file records. It is not appropriate to call every NTFS record a Unix inode or infer all POSIX behaviors from it. NTFS supports large files, but actual limits depend on the implementation and storage setup. Read and write support outside Windows differs by driver, OS and configuration. A transfer into or out of NTFS may not preserve all of its security or other metadata.

**ext4 — Fourth extended filesystem.** A common Linux local filesystem. Inodes, directory entries and extent-based mappings are part of its architecture; an extent describes a range of blocks rather than enumerating every block individually. Its journal provides mechanisms for recovering filesystem consistency. The amount of data included in journaling and the ordering of writes depend on configuration. The commonly used ordered mode logs metadata, not every application data write. A successful ordinary write is not thereby guaranteed crash-durable. Practical durability is covered in Lessons 13–14.

**XFS.** A Linux filesystem used for a range of workloads including large data volumes. Its metadata transaction and logging mechanisms help maintain structural consistency. It supports large-file workloads, but naming it does not prove that any particular configuration, hardware or access pattern will be faster than ext4. Allocation, quotas and supported feature versions matter. Avoid blanket performance rankings without controlled measurements.

**Btrfs.** A Linux copy-on-write filesystem with facilities including checksums, snapshots and subvolumes. A subvolume has its own filesystem-tree root within the broader filesystem arrangement. Copy-on-write can retain unchanged shared extents instead of copying an entire dataset immediately. Modifying a shared extent can require additional storage. Checksums can detect some corruption; repair requires appropriate recovery information or good redundant copies. Data checksum behavior may differ for configurations or files where data checksumming is disabled. Snapshots sharing underlying storage are not independent disaster-recovery backups.

**APFS.** Apple's filesystem family supports volumes that can share container capacity, case-sensitive variants, encryption options, snapshots and copy-on-write metadata. Its features and supported access modes vary with system and tool compatibility. Do not assume ordinary files are encrypted simply because the family offers encryption; verify the actual configuration through approved inspection if relevant. Do not generalize APFS metadata checksums into a claim that all ordinary file data is protected by an end-to-end content hash.

### 5.3 Feature awareness: journaling, copy-on-write and snapshots

A journal or metadata log records information needed to make selected updates recoverable under the filesystem's documented consistency model. It is not a universal log of every application-level event. A simplified sequence is:

```text
Prepare filesystem metadata update
           |
           v
Record relevant transaction information in journal/log
           |
           v
Commit under the filesystem's documented ordering rules
           |
           v
Apply or recover updates according to the implementation
```

This conceptual diagram does not specify how ext4, XFS or NTFS implement every operation. Even a consistent filesystem after a crash can contain application files missing recent writes. Do not test a crash. Lesson 14 develops recovery intuition in paper scenarios.

Copy-on-write (COW) means selected updated blocks or structures are written to new locations rather than modifying the same old locations in place. References are updated under the implementation's rules. Example at awareness depth:

```text
Before: active tree ---> block A (old data)
                       ^
          snapshot ----|

After a supported COW update:
         active tree ---> block B (new data)
         snapshot    ---> block A (old data)
```

This assumes a snapshot was created and the relevant data uses COW. It is not a guarantee for every filesystem or every file. Keeping old extents can consume capacity over time. The snapshot can still depend on the same physical storage and therefore fail with that storage. Metadata journaling, COW, redundancy and backups are separate concepts; none alone establishes application correctness, data authenticity or successful restore.

## 6. Mathematical foundations: size limits and capacity (M)

### 6.1 Units and symbols

B = byte (8 bits); b = bit. kB, MB and GB denote powers of 1000. KiB, MiB and GiB denote powers of 1024. The exponent notation `2^32` means 2 multiplied by itself 32 times; `×` denotes multiplication, `÷` denotes division, `≈` means approximately equal. An unsigned n-bit integer has 2^n possible values, including zero, so its maximum is 2^n − 1. Here n is the number of bits, not the number of bytes.

| Unit | Exact byte count |
|---|---:|
| 1 GB | 1,000,000,000 B |
| 1 GiB | 1,073,741,824 B |
| 1 MiB | 1,048,576 B |
| 1 KiB | 1,024 B |

Do not infer the unit of a graphical display merely from the abbreviation. Some tools use decimal labels for values based on binary multiples. When possible record exact bytes and the tool's documented unit convention. Otherwise retain the display label and mark the exact quantity U.

### 6.2 Worked example A: FAT32 boundary (required)

The conventional FAT32 individual-file length field is 32 bits wide and unsigned. Its largest representable length is:

```text
L_max = 2^32 − 1
      = 4,294,967,296 − 1
      = 4,294,967,295 B
      = 4 GiB − 1 B
```

`L_max` denotes the conventional maximum logical length of an individual FAT32 file, not volume capacity, available free space or a promise a copy succeeds.

A proposed file is exactly 4 GiB:

```text
L_file = 4 × 1024^3 B
       = 4 × 1,073,741,824 B
       = 4,294,967,296 B
Difference = L_file − L_max = 1 B
```

The file exceeds the conventional limit by one byte. Even 30 GiB of free space does not remove this representational boundary. The file of length 4,294,967,295 B passes this particular length check, but the copy still requires adequate allocation, access rights, supported names and other relevant conditions. These are paper calculations: never create a multi-gigabyte fixture for this lesson.

| Candidate length (S) | Exact bytes (C) | FAT32 length check only |
|---|---:|---|
| 4 GB | 4,000,000,000 | Within limit |
| 4 GiB − 1 B | 4,294,967,295 | At limit |
| 4 GiB | 4,294,967,296 | Exceeds by 1 B |
| 5 GiB | 5,368,709,120 | Exceeds by 1,073,741,825 B |

4 GB and 4 GiB differ by 294,967,296 B. Do not write “FAT32 accepts any 4 GB file” as a general promise; the numerical comparison is only one necessary condition.

### 6.3 Worked example B: decimal device capacity (required)

A vendor label says 500 GB. If this means exactly 500 decimal gigabytes, then:

```text
Capacity_B = 500 × 1,000,000,000 B
           = 500,000,000,000 B
Capacity_GiB = Capacity_B ÷ 1,073,741,824 B/GiB
             ≈ 465.66 GiB
```

`Capacity_B` is the assumed byte capacity; `Capacity_GiB` is the same quantity expressed in GiB. The conversion changes units, not physical storage. A lower numerical value in GiB is not evidence of defective or missing capacity. Partition boundaries, reserved regions, filesystem metadata, snapshots, system usage and other allocations may further reduce what the learner can use. A device label does not determine actual usable or currently available capacity.

For another synthetic example, 1 TB (1,000,000,000,000 B) is approximately 931.32 GiB. A nominal 128 GB is approximately 119.21 GiB. These values are conversions before any other deductions.

### 6.4 Worked example C: separate constraints

A fictional target has 6 GiB available, a 4 GiB individual file and FAT32. There is no need to reason about actual cluster allocation to reject the length: 4 GiB is already too large. If instead the target is a supported exFAT implementation, that specific FAT32 restriction is removed, but success is still not established. Check the actual permitted filename, file length supported by target, required metadata, available space including overhead, and permissions. Never change the actual filesystem to resolve this paper scenario.

A second fictional target has 3 GiB available and a dense 4 GB file. Even though 4 GB is below FAT32's length boundary, 3 GiB = 3,221,225,472 B, less than 4,000,000,000 B. Under ordinary dense copying without compression, the capacity check fails by at least 778,774,528 B before extra overhead. This illustrates why passing one constraint does not establish the other.

## 7. Safe local inspection and evidence (M)

The goal is to identify the filesystem that holds a permitted sandbox, not to enumerate the computer or alter storage. If a sandbox or `dataset` folder has not yet been safely prepared, use the existing approved learning folder for read-only GUI inspection or complete the supplied paper route. Actual dataset creation belongs to the guided lab. Do not create extra curriculum files or directories for this lesson.

### 7.1 Mandatory preflight and stop conditions

Use an ordinary account and a private, locally writable, non-synced workspace. Confirm the actual folder visually, avoid system directories, shared/network locations, real project roots and links/reparse-pointed destinations. Back up important work separately. Use only existing trusted tools. Leave at least 128 MiB free. No administrator/root access, installation, partitioning, formatting, mount/unmount, resizing, checking/repairing filesystems, raw devices, ownership or permission changes, crash simulation, cache clearing or benchmarks. Do not interact with other volumes or click management controls. Stop on ambiguity, access errors, elevated prompts, insufficient space or an operation running longer than 30 seconds; cancel normally and use the supplied route. No recursive deletion.

Module ceilings remain in force: nine canonical regular files, each at most 1 MiB, total at most 4 MiB; total workspace contents at most 32 MiB, at most 100 created files; one small foreground operation at a time. Archive-specific limits remain applicable later, but no archive is created here. This exercise needs no large allocation and no writes to storage configuration. Ordinary inspection may have incidental OS effects; it is not a forensic no-write guarantee.

### 7.2 Select one platform route (GUI first)

**Windows:** Open File Explorer, confirm the private learning folder and its access location. For a confirmed ordinary local drive, use its Properties view to inspect filesystem type and free space. Do not assume the drive root's type if the folder is within a mounted volume or otherwise ambiguous. A mounted folder can lead to another volume. If unsure, record U instead of guessing. Record only alias `V1`, filesystem type and the available space displayed. Do not record labels, serial numbers, GUIDs or full user paths. Close the Properties window without changes.

**Linux:** Use the file manager's Properties or an available trusted storage-information view to identify the filesystem associated with the selected folder. The UI may not expose type; use the optional read-only command below or S data instead. If the view reports a virtual or layered filesystem, document it without attempting to inspect the host or physical devices.

**macOS:** Use Finder Get Info for the confirmed local volume or folder; use Disk Utility solely to view relevant volume information if the mapping is clear. Do not click First Aid, Mount, Unmount, Erase, Partition, Restore or volume management buttons. A folder may not expose the filesystem format directly. Record shared-container scope if documented; do not add capacities for multiple volumes. If unavailable, use S data.

### 7.3 Optional read-only terminal route

Only use an ordinary terminal already available and understood. Begin in the confirmed case sandbox root; `dataset` must already exist as an ordinary directory, not a link, on the intended local workspace. Verify location using `pwd` (Linux/macOS) or `Get-Location` (PowerShell). Never type a literal example path from a paper scenario into a command. No command is mandatory. These commands query existing state; none mounts, formats or changes permissions.

| Platform | Command | Purpose and interpretation |
|---|---|---|
| Linux with util-linux | `findmnt -T dataset -o FSTYPE,TARGET` | `-T` selects the filesystem containing the supplied path; `-o` explicitly selects type and attachment path. Record the type and sanitized mount alias only. It does not establish physical device count. |
| macOS | `df -P dataset` | `-P` requests a portable-style report of the containing filesystem's space and mount information. It does not necessarily report the filesystem type; use the trusted GUI view for type or mark U. Do not expose source identifiers. |
| Windows PowerShell with Storage module | `Get-Volume` | Queries volumes visible through the cmdlet; inspect only the one already confirmed to correspond to the sandbox. It may list additional volumes; do not record them. Cancel on access failure; do not elevate. |

The Linux and macOS commands assume an existing `dataset` directory from the approved workspace. Windows volume inspection does not depend on current directory but still requires a confirmed association to the selected folder; listing alone cannot resolve an ambiguous folder mapping. For an ordinary drive-letter root, the documented `Get-Volume -DriveLetter C` pattern selects C only if C was already established as the intended volume; never assume C is the target. No remote sessions or background jobs. If the command or option is unavailable, stop and use the GUI or sample. Output formats and units vary. `findmnt` identifies a namespace attachment and type; available space should come from the selected GUI volume view or a properly understood read-only space report. A `df -P` report normally describes 1024-byte units under POSIX conventions, but verify the local implementation and displayed headers before converting. If exact units are unclear, record U.

### 7.4 Supplied interpretation cases (S, not real observations)

| Sample | Platform | Access mapping | Filesystem | Available capacity (supplied) | Limit of conclusion |
|---|---|---|---|---:|---|
| S1 | Windows | A1 → `C:\`; A2 → `D:\` on Disk A | NTFS for both | A1: 40 GiB; A2: 30 GiB | Disk count is one only because the example explicitly says so. |
| S2 | Linux | B1 → `/data` | ext4 | 12 GiB | Root filesystem backing and other devices unknown. |
| S3 | macOS | Two APFS volumes within shared container | APFS | 50 GiB shared | Do not count twice. |
| S4 | Container on Linux | Workspace → mount alias M1 | overlay | U | Physical backing and available capacity cannot be inferred from type. |

An overlay filesystem combines views of lower and upper layers in common container arrangements. It need not expose the underlying disk or filesystem type directly. This is awareness only; no container creation or inspection beyond the learner's ordinary safe view is required.

Suppose S2 was reported by a hypothetical tool. You may write “S: type ext4, attachment `/data`, available 12 GiB; I: lookup under `/data` enters the indicated mounted filesystem in this model; U: underlying physical disk count unless supplied separately.” You may not relabel these values O. S1 and S2 are separate teaching systems, not one combined machine.

### 7.5 Learner worksheet

Complete one actual safe mapping or a supplied case. Record all unavailable fields explicitly. Do not include screenshots with personal identifiers or copy full command output into notes.

| Field | Your entry |
|---|---|
| Date, OS and tool or supplied case ID | — |
| Private workspace verified? (yes/no or paper route) | — |
| Alias of workspace / volume / mount | — |
| Filesystem type and evidence label | — |
| Namespace access path (sanitized alias) | — |
| Available capacity, units and source | — |
| Exact bytes if actually established | — |
| Shared-pool, overlay or virtual scope, if established | — |
| Physical-device count and evidence (U if unknown) | — |
| One conclusion supported by the source | — |
| One conclusion that cannot be drawn | — |
| Safety preflight result / stop reason | — |

Repeat your interpretation independently: draw the mapping and explain each arrow. If two available-space reports disagree, compare volume scope, units, observation times and definitions before deciding that one is wrong. Do not change storage to reconcile reports. Record the discrepancy and evidence labels in [learning-notes.md](learning-notes.md). Paper fallback is acceptable for the Lesson 05 mount-mapping gate, but does not satisfy the later live core hash and restore requirements.

## 8. Engineering applications, trade-offs and boundaries

### 8.1 Transferring model artifacts and datasets

A data engineer may need to deliver a 6 GiB model checkpoint, a collection of small configuration files, and media fixtures to a different operating system. A target must support the largest individual file, total storage demand, naming rules and any required metadata. For a supported cross-platform removable-media workflow, exFAT can be a candidate for large files; however, if the artifacts need NTFS-style ACL preservation, exFAT is not equivalent. For exchange, evaluate the receiving environment and documented requirements rather than declaring one universal winner. For real delivery, include integrity and restore verification (Lesson 15) and verify format semantics (Lessons 09–12).

### 8.2 Containers, services and AI infrastructure

A training service might expose its dataset at `/data` and checkpoint destination at `/models`. The backing resources may be distinct or shared. A namespace path by itself does not prove that data will survive container replacement or that two workloads have isolated capacity. Confirm the documented mount, backing persistence, permissions, capacity boundaries and lifecycle before making production claims. Container layers, orchestrator storage and cloud volumes are studied later; no implementation is required now.

A developer may save a configuration file using a path that looks correct but actually resolves to a different volume when an expected mount is absent. A production system can use deployment-time admission checks that verify expected storage mapping and required data before starting a writer. This is a design principle, not a procedure to modify mounts here.

### 8.3 Reliability, security and performance decisions

Journaling can improve structural recovery; COW can enable efficient snapshots and sharing; richer metadata can support access controls and more useful inventory. These features have trade-offs in space consumption, write patterns, complexity and compatibility. They are not interchangeable. Some metadata may be lost when a file moves to a different filesystem type. Encryption protects confidentiality under the applicable configuration and key management; it does not guarantee available backups. Checksums can detect specified forms of corruption; they do not establish authenticity by themselves. A snapshot or second volume on the same SSD does not necessarily survive loss of that SSD.

| Discipline | How this lesson transfers |
|---|---|
| Software and backend engineering | Distinguish namespace paths from backing storage; check data and configuration locations. |
| Data engineering | Select compatible dataset destinations and validate file length, space, names and metadata. |
| DevOps, SRE and platform engineering | Reason about mount expectations, capacity scope, persistence and failure domains. |
| ML, deep learning and MLOps | Anticipate checkpoint size limits and artifact storage compatibility. |
| Generative AI, agentic AI and AI infrastructure | Keep model files and evidence on authorized, appropriately durable storage; avoid unsupported assumptions about container paths. |
| Distributed systems and solution architecture | Separate logical storage abstractions from physical topology, reliability and operational contracts. |

Detailed filesystem creation, allocation algorithms, kernel mount implementation, inode/link mechanisms (next lesson), volume management, RAID implementation, filesystem repair, cloud storage engineering and actual benchmarking are outside Lesson 05. The course will not require changing the filesystem to demonstrate a concept.

## 9. Common mistakes and diagnostic reasoning

| Misconception | Correction / diagnostic question |
|---|---|
| `C:` and `D:` prove there are two disks. | What source establishes the physical backing? They may be volumes on one disk. |
| A folder named `/data` proves a new disk is mounted. | What does the actual namespace mapping say? A plain directory can have the same name. |
| Mounting copies or deletes underlying files. | In the ordinary attachment model it changes the visible lookup view; underlying names may be obscured. |
| NTFS and ext4 guarantee identical permissions. | Compare the actual metadata and security models; not every feature is portable. |
| FAT32 has 30 GiB free so a 4 GiB file fits. | The conventional file-length boundary is 4 GiB − 1 B. |
| A file smaller than FAT32's limit must copy. | Check total available allocation, authorization, names, tools and other restrictions. |
| A 500 GB device reported near 465.66 GiB is defective. | First compare decimal and binary units; actual usable capacity also depends on other allocations. |
| Journaling makes every saved file durable. | Recovery scope and write ordering vary; application durability is a separate question. |
| COW snapshots are full independent backups. | They can share storage and failure domains. |
| A read-only command revealing overlay identifies the host disk. | The process sees a layered namespace; backing details can remain unknown. |
| Both APFS volumes display 50 GiB free, so total free is 100 GiB. | Check whether both refer to the same shared pool. |
| An inaccessible field can be guessed from a common OS default. | Label it U and use the supplied model when necessary. |

## 10. Independent exercises

Work closed notes with a calculator if needed. All scenarios are synthetic, and none calls for changes to actual disks. Draw diagrams where indicated. Check the answer key only after attempting every item.

1. Distinguish device, partition, volume, filesystem, mount point and file path in one sentence each; draw their relationship for a simple local device.
2. Redraw the original roadmap diagram for Disk A, A1/A2 and Disk B/B1. Explain why the Windows and Linux portions are separate examples.
3. In the supplied mount model, what happens to `/data/local-note.txt` when B1 is attached over `/data`? Does its absence prove deletion?
4. Draw lookup arrows for `/data/media/tile.png`, identify where the filesystem changes and list two possible causes of lookup failure.
5. A volume is exposed through both `D:\` and `C:\datasets\`. Count access paths and volumes represented by those two paths. Can you establish physical disk count?
6. Compute 2^32 − 1 B. Compare files of exactly 4 GiB, exactly 4 GB and 4 GiB − 1 B with that boundary. State why free space does not remove the limit.
7. Convert 500 GB to GiB (two decimal places). Explain why this is not a measurement of free space.
8. Convert 256 GB to GiB (two decimal places) and 2 GiB to bytes. Clearly label the units.
9. A FAT32 destination has 3 GiB free. A dense file is 4 GB. Does it pass the conventional individual length check? Does it pass the simplified capacity check? Calculate the minimum payload shortfall.
10. Compare FAT32, exFAT, NTFS and ext4 in terms of compatibility, individual length considerations, metadata/security and consistency features. Qualify actual support.
11. Compare XFS, Btrfs and APFS at awareness depth. Explain metadata logging, COW and snapshot limitations without asserting all three use identical mechanisms.
12. A hypothetical APFS container has 200 GiB usable capacity under a simplified no-overhead model; volumes A and B use 70 and 55 GiB respectively. Each volume view reports the shared free pool. Calculate it and explain why adding the reports is wrong.
13. A container's workspace reports type `overlay`. What is observed if this is your actual reading? What cannot be inferred about the physical device?
14. A customer needs a 5 GiB artifact on a removable device accessed by supported Windows and macOS machines. Explain why FAT32 is unsuitable, why exFAT might be considered, and what additional conditions must be checked.
15. Someone proposes changing permissions or remounting storage to find the filesystem type after an access-denied error. Explain the safe response and fallback.
16. Complete the worksheet in Section 7.5 using one safe actual inspection or supplied case. Give a source label, capacity scope, and one U field. Explain why this does not certify storage durability or physical topology.

## 11. Answer key and remediation

1. Device supplies storage; partition defines a logical region; volume presents a logical storage unit; filesystem manages named objects and metadata; mount point connects a filesystem to a namespace; path locates an object through names. Model: device → partition/volume → filesystem → namespace attachment → path. More complex arrangements need not be one-to-one.
2. Disk A supplies A1 and A2, both NTFS, accessed by `C:\` and `D:\`; one physical disk is possible. Separate Linux example B1 contains ext4 mounted at `/data` under root. The root filesystem's physical backing is unspecified. The diagram does not describe a single multi-OS setup.
3. The existing name may be obscured in the mounted view; mounting does not itself delete or copy the underlying file. Do not reproduce by mounting/unmounting anything.
4. Root → `data` entry → B1's root → `media` → `tile.png` → authorized read. Possible failures include a missing component, denied traversal, unavailable backing or changed mount state. A path string alone does not establish success.
5. Two access paths to one stated volume V2. Physical device count is U unless additional evidence identifies it.
6. 2^32 − 1 = 4,294,967,295 B. 4 GiB = 4,294,967,296 B (fails by 1 B); 4 GB = 4,000,000,000 B (within boundary); 4 GiB − 1 B equals boundary. Free space cannot enlarge the length field. Length check alone does not prove copy success.
7. 500,000,000,000 ÷ 1,073,741,824 ≈ 465.66 GiB. Conversion is not a filesystem free-space report. Metadata, partitions and use affect available capacity.
8. 256,000,000,000 ÷ 1,073,741,824 ≈ 238.42 GiB; 2 × 1,073,741,824 = 2,147,483,648 B.
9. 4,000,000,000 B is within the FAT32 conventional file limit. 3 GiB = 3,221,225,472 B; shortfall = 778,774,528 B before overhead. Ordinary dense copying without compression fails the capacity check.
10. FAT32: broad legacy interoperability, strict conventional per-file length limit, simpler metadata, no native journal. exFAT: large-file exchange, supported modern environments, no equivalent NTFS ACLs or standard traditional journal. NTFS: Windows native rich metadata/ACLs, metadata journaling and large-file support, other platforms depend on implementation. ext4: Linux inode-oriented metadata and journaling with configuration-dependent behavior. All require actual driver, platform and workload verification; no exact modern maximum beyond the FAT32 boundary is claimed here.
11. XFS uses metadata transaction logging; Btrfs supports COW, checksums and snapshots with exceptions; APFS supports shared container space, snapshots, encryption and COW metadata. Snapshots may share a failure domain; checksums do not always repair; consistency does not automatically guarantee application data durability.
12. Shared remaining = 200 − 70 − 55 = 75 GiB. Summing two 75 GiB views double-counts the same pool. Real overhead, reservations and quotas may change reports.
13. O, if personally inspected, is the reported type `overlay` in that process's namespace at that time. It does not establish physical disk type/count, exact backing filesystem, independence or actual free space. If using S4, use S not O.
14. 5 GiB = 5,368,709,120 B, which exceeds 4,294,967,295 B. exFAT may be suitable if both supported systems read/write it as needed. Verify space, names, metadata requirements, permissions, actual implementation, integrity and backup arrangements. Do not format an existing device.
15. Stop, do not elevate or modify storage/access controls. Use an approved read-only GUI if safe, or document U and interpret a supplied case. Preserve private evidence and do not force the tool.
16. Example for S2: S: Linux, B1 mounted at `/data`, ext4, 12 GiB supplied available capacity. U: physical backing and root's storage arrangement. I: lookup under `/data` uses B1 within this model. Source is the supplied example; not O. For an actual worksheet, compare the learner's evidence to the exact supported scope and require a stop if ambiguous.

If an answer was wrong, record the incorrect reasoning, identify whether the error was arithmetic, namespace mapping, compatibility or evidence interpretation, and solve a fresh variation. For a calculation error, start from bytes and label each unit; for a mapping error, separate the device, volume and namespace layers. For a safety error, revisit the module README before any practical activity. Never invent observations to complete the worksheet.

## 12. Mastery and completion criteria

Use the module's 0–2 rubric: 0 = cannot perform or explain; 1 = partial or assisted; 2 = correct independent demonstration at the required depth. A completed reading is not proof of mastery. Record evidence references privately in [learning-notes.md](learning-notes.md). All required checks must reach 2 before progressing. The teaching threshold is a course design choice, not an external professional certification.

| Required check | Independent success criterion | Score |
|---|---|---|
| Namespace mapping | Redraw the original diagram and distinguish volumes, filesystems and paths from disks. Explain mounted-folder and Linux attachment examples. | — |
| FAT32 boundary | Calculate 4,294,967,295 B exactly, show the one-byte failure at 4 GiB, distinguish 4 GB and 4 GiB. | — |
| Capacity conversion | Convert 500 GB to about 465.66 GiB with stated assumptions; distinguish available capacity and shared-pool scope. | — |
| Filesystem family awareness | Compare at least four families correctly; recognize the other three and qualify feature/driver/configuration assumptions. | — |
| Mount evidence | Complete one observed or supplied mapping with source, type, platform, volume scope, available space or U, tool and limitations. | — |
| Safety and evidence integrity | No unsafe action or unsupported observation; explain why mounting, formatting and privilege escalation are not part of this lesson. | — |

Complete the required formative questions Q13–Q15 when working through [practice-questions.md](practice-questions.md). Their answers must not replace the independent worksheet and required checks. Revisit this lesson after approximately one day and one week. If unable to explain the difference between storage and namespace, return to Lessons 01–02 and Module 06. The later full module gate still requires live integrity and restore evidence as described in [module-review-and-mastery-check.md](module-review-and-mastery-check.md).

## 13. Summary and next lesson

A filesystem organizes data, metadata and names. A volume represents logical storage, while a mount or drive access path makes a filesystem accessible in a namespace. Neither a letter nor a directory path is a reliable count of physical devices. Filesystem choice changes compatibility, individual-file limits, metadata behavior and recovery mechanisms; these capabilities depend on implementation and configuration. FAT32's conventional individual-file length limit is 4 GiB − 1 B. The same 500 GB quantity expressed in binary units is approximately 465.66 GiB before filesystem overhead. Capacity, security, durability and verified recoverability are different requirements.

The next lesson, [06-inodes-hard-links-and-symbolic-links-intuition.md](06-inodes-hard-links-and-symbolic-links-intuition.md), develops the distinction between a name and an underlying object, link counts, symbolic target paths and file lifetime. Do not begin it until you can independently pass the required checks above. See [README.md](README.md) for the full study sequence and safety contract.
