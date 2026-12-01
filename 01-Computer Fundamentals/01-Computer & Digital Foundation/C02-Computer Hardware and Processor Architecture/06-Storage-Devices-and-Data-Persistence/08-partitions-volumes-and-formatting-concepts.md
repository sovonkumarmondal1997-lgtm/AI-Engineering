# 08 — Partitions, Volumes and Formatting Concepts

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core — distinguish the five organization layers, calculate capacity and partition boundaries, interpret existing storage safely. Awareness — GPT/MBR, metadata, logical volume management, shared pools. Detailed implementation is deferred.  
**Previous:** [07 — IOPS, throughput, latency and queue depth](07-iops-throughput-latency-and-queue-depth.md)  
**Next:** [09 — Storage caches, write buffers and durability](09-storage-caches-write-buffers-and-durability.md)

## 1. Introduction and learning objectives

Imagine a computer with one storage device advertised as 500 GB. Its operating system may display several volumes, perhaps a system volume, a recovery area and a data volume. The sum of the space available to ordinary files may be considerably smaller than 500 GB. That does not necessarily mean the drive is defective. Each number may describe a different layer, a different unit convention or a different set of permissions.

In Topic 04 you learned that a block device exposes an address space. An LBA identifies a logical block, not a file name. In Topic 07 you learned to specify where an I/O metric is observed. This lesson combines those habits: before calculating capacity or diagnosing a storage problem, identify the object whose capacity is being reported. A filesystem is not a disk, and a path is not a physical storage device. Logical separation may help organize workloads but does not automatically isolate physical failures.

A partition describes an allocated region of a block device. A volume is a logical unit of storage presented by a storage stack. A filesystem organizes named files and directories on a suitable storage abstraction. Mounting exposes a filesystem through a path or, on some systems, a drive letter. These layers can have simple one-to-one mappings or more complicated relationships. Formatting is the creation or reinitialization of filesystem structures; it is not a harmless inspection operation. You will not format anything in this module.

After studying the lesson, independently:

- Label a disk or block device, partition, volume, filesystem and mount/access path, and explain the responsibilities of all five.
- Describe partition-table purpose, distinguish GPT and MBR at awareness depth, and explain why table metadata occupies space.
- Compute allocation, unallocated capacity, filesystem used/available capacity and zero-based partition LBA boundaries under stated assumptions.
- Distinguish partition-relative byte offsets, device LBAs and file-relative offsets; identify invalid or overlapping partition ranges.
- Explain formatting, mounting and file deletion without performing any of them as experiments.
- Recognize why quotas, reserved space, metadata, snapshots, pools and thin provisioning can complicate arithmetic.
- Interpret an existing read-only inventory or a supplied synthetic inventory without exposing private identifiers.
- Explain why separate partitions are not independent backups and why filesystem choices depend on compatibility and workload.
- Complete the roadmap's three mastery requirements independently at score 2: label five levels, solve a fresh partition boundary problem, and explain the formatting prohibition.

## 2. Prerequisites, notation and safety

Recall earlier Module 01 for hardware and OS concepts; Module 02 for integer and storage-unit arithmetic; Module 05 for cache and memory versus persistent storage; Topic 03 for interface versus device; Topic 04 for logical sector size and LBA; Topic 07 for observation boundaries. No shell, programming or storage-administration expertise is assumed.

### 2.1 Closed-notes prerequisite check

1. Convert 1 MiB into bytes. Is 1 MB the same amount?
2. A block device exposes 100 logical blocks of 512 B. What are its exposed byte capacity and last LBA?
3. Does the file offset 4096 necessarily identify device LBA 8 on a 512 B device?
4. If one SSD reports 480 GB advertised capacity, must a filesystem on it report 480 GB available?
5. If a device reports a health warning, should you run extra I/O to investigate it in this module?

**Check after attempting:** 1 MiB = 1,048,576 B; 1 MB = 1,000,000 B. The block capacity is 51,200 B, last LBA 99. No to question 3 because file allocation determines the mapping. No to question 4 because allocation, usage, metadata, reservations and units may differ. No to question 5: stop and choose paper-only work; seek authorized assistance. Record any correction in [learning-notes.md](learning-notes.md).

### 2.2 Notation and units

| Symbol | Meaning | Units or domain |
|---|---|---|
| `N` | Count of logical blocks in exposed address space | positive integer |
| `S` | Logical block size | B/block |
| `C` | Exposed disk capacity | B, GB or GiB as stated |
| `k` | Partition starting LBA | nonnegative integer |
| `m` | Partition length | positive integer blocks |
| `p_i` | Capacity of nonoverlapping partition i | same units as C |
| `M` | Capacity reserved outside modeled partitions | same units as C |
| `A` | Sum of modeled partition allocations | same units as C |
| `U` | Unallocated space outside partitions and M | same units as C |
| `F` | Filesystem total at specified accounting boundary | B or GB |
| `D` | Filesystem used capacity under stated convention | B or GB |
| `R` | Additional reserved capacity included in free but unavailable to learner | B or GB |
| `V` | Available capacity at stated user boundary | B or GB |
| `x` | Byte offset relative to a specified object | nonnegative integer B |

Use decimal prefixes: GB = 10^9 B, TB = 10^12 B. Binary prefixes: KiB = 2^10 B, MiB = 2^20 B, GiB = 2^30 B, TiB = 2^40 B. Do not subtract quantities expressed in different units until converted. A capacity calculation at the logical device boundary says nothing by itself about physical NAND bytes or disk manufacturing reserve. In all worked models, numbers are synthetic inputs (S) and derived results (D) unless explicitly labeled otherwise. The symbol D in formulas means used capacity; evidence label D means derived result. U in formulas denotes unallocated capacity; label U denotes unavailable/unverified evidence.

### 2.3 Mandatory safety and evidence rules

Read [module orientation](README.md) and [laboratory safety contract](Labs/README.md). Paper-only Track P is fully sufficient. No script, new test file or performance experiment is required for this lesson. You may optionally inspect already-existing information with authorized, nonprivileged, read-only tools. No raw devices, no drive opening or cable removal, no initialization, formatting, resizing, partition creation/deletion, filesystem repair, mount changes, volume deletion, secure erase, manual TRIM, cache changes, elevated privileges or RAID changes. Do not touch system or recovery partitions. Refuse or cancel every prompt to initialize, format, repair, erase or resize. If the device appears unhealthy, target identity is uncertain, permission is denied, or a tool is unavailable, stop and use the paper model.

Keep serial numbers, device identifiers, actual private paths and confidential content out of submitted notes. Use aliases such as Disk-A and Volume-B. Evidence labels: M = manufacturer-reported; S = synthetic input; D = derived expected result; O = actual permitted observation; U = unavailable/unverified. Missing values are not zero. An illustrative diagram is not a screenshot of your computer. Do not present this worksheet as a benchmark, a successful repair, a backup test or a verified real-system topology.

## 3. The five layers of storage organization

### 3.1 Device: the addressable resource

A physical HDD or SSD contains storage media and a controller. A block device is an abstraction that supplies addressable blocks; it might correspond to a physical drive, an NVMe namespace, a virtual disk, or an assembled logical device. A single physical device may expose more than one address space, and multiple physical drives may underlie one logical device. Therefore the statement “there are two disks in my OS” does not prove two independently failing physical drives exist.

The exposed logical capacity is `N × S`. This is the amount of addressable payload represented by the block address space, not the amount available to any particular filesystem. Hardware/controller reserve is outside this accounting if it is not exposed as host-addressable blocks. In an SSD, the controller can map the same host LBA to different physical NAND pages over time without changing the host partition table.

### 3.2 Partition: an allocated address range

In a simple partitioned disk, the partition table describes regions of the disk. Each ordinary partition has a start and an end or length. The operating system can treat the region as a separate bounded block device. A partition may contain a filesystem, boot-related structures, swap space, a volume-management container or data understood only by another software layer. Not every partition is a filesystem, and not every partition is visible as a normal user drive.

Think of a paper ruler with 100 tick marks. A partition is a designated range of marks. Naming the range does not populate it with files. Two ordinary independent data partitions must not overlap within this simple model. Special legacy container partitions, such as an MBR extended partition, can intentionally describe an enclosing region; its logical children must not be counted twice when computing physical allocation. This lesson uses disjoint top-level regions only unless specifically stated.

A partition table is metadata. Metadata is data describing other data or structures. It records location and type information, not the allocation of each file inside a filesystem. Changing a table can make an existing region inaccessible even if some bytes remain. A table is not a backup of the contents. It is not the SSD's FTL, and GPT addresses are not NAND page addresses.

### 3.3 Volume: logical storage supplied to the OS

A volume is a storage abstraction used by the system to manage or expose a logical storage unit. In a simple case, it corresponds to one partition; in other cases it can be assembled from extents, pooled storage or virtual resources. The exact term varies across operating systems and tools. Some documentation uses volume specifically for an already formatted unit; here the teaching diagram separates logical allocation from the filesystem that organizes it, without asserting every platform exposes these as separate objects.

A logical extent is a contiguous range of addresses within some underlying storage. A volume can map one or more extents to a new logical address space. That space might not be contiguous in any one device, might be backed by more than one physical disk, or might share capacity with other volumes. A logical volume can be useful for separating datasets from system files. Its name, size or drive letter does not prove it has dedicated media, protection against failures, or guaranteed throughput.

### 3.4 Filesystem: organization of named data

A filesystem defines how file names, directory relationships, content locations, allocation status and other metadata are represented and interpreted. It translates a file-relative request through its allocation structures into storage requests, subject to caching and implementation. Metadata may include ownership, timestamps, allocation maps and structures for locating directories or data. Different filesystems implement these functions differently; their on-disk formats and algorithms are deferred to Module 10.

For example, a program asks to read byte offset 4096 of a file. The filesystem may locate the relevant allocation unit using the file's metadata. Data may already be present in the OS cache. If storage is required, the filesystem and any intermediate mapping layers generate requests to the device. File offsets are local to the file. Two files may each have offset 4096 but refer to entirely different disk regions. A sparse file may even have logical offsets that do not currently have dedicated backing storage. The file's logical length is therefore not always its actual physical consumption.

### 3.5 Mount/access path: how a user reaches files

Mounting associates a filesystem with a location in an operating-system namespace so applications can access its contents. On Windows, a volume may have a drive letter or another mount path; on Linux/macOS, a filesystem may appear at a directory. There can be multiple access paths to one filesystem. A drive letter may also refer to a mapped network resource, not a local physical disk. A filesystem may be present but not mounted. A path is a name for access; it does not determine the medium, interface, capacity or durability by itself.

No mounting or unmounting operation is necessary for this lesson. Inspect existing mappings only if safe and authorized. Mounting can have implementation-specific side effects and must not be assumed to be a harmless repair method. A format prompt does not prove a disk is empty.

### 3.6 Conceptual request path

```text
Application: filename + file-relative offset
                |
                v
Access path / OS namespace
                |
                v
Filesystem: allocation and metadata (cache may satisfy request)
                |
                v
Volume: logical storage address space
                |
                v
Partition or other allocation mapping (if present)
                |
                v
Block device: device-relative LBA + count
                |
                v
Controller/interface -> media (HDD or NAND)
```

This diagram is deliberately a simple path. A network filesystem, a virtual disk, a pooled filesystem or a cache hit may bypass or introduce layers. It describes roles, not a mandatory call sequence. The access path is used to identify a file; a storage request may be mapped through several abstractions before media access, and responses return in the opposite direction. Details of device discovery and boot are deferred to Module 07, OS management to Modules 08–09, filesystem implementation to Module 10 and virtualization to Module 15.

| Object | Main question | What it does not prove |
|---|---|---|
| Device | What logical blocks are exposed? | Available space in a mounted filesystem |
| Partition | Which range is allocated? | Which individual files occupy that range |
| Volume | Which logical unit is presented? | Number of independent physical drives |
| Filesystem | How are named data organized? | All bytes are already durable |
| Mount/access path | How can applications reach it? | Physical medium or failure isolation |

## 4. Partition tables: GPT and MBR (awareness)

A partition style defines how information about regions is represented on the device. The disk's media type and its partition style are separate concepts. An HDD or an SSD may use GPT or MBR if the rest of the system supports the choice. A SATA or NVMe interface does not select a partition style. Nor does a particular filesystem name alone determine the style of the containing disk.

### 4.1 Master Boot Record

MBR (Master Boot Record) is an older layout whose initial record contains boot-related information and four partition entries. In the classic scheme, one primary entry may describe an extended partition containing logical partitions. The extended structure is an enclosing container and must not be added to its logical children as though they occupied separate bytes. MBR's 32-bit starting-LBA and sector-count fields restrict representable ranges. A useful introductory scale for a 512 B logical-sector device is `2^32 × 512 = 2^41 B = 2 TiB`, about 2.199 TB decimal. This is a field-width scale, not a universal usable-volume limit or permission to use arbitrary endpoints; reserved regions, implementation limits and support also matter. Do not claim that the same 2 TiB number applies independently of logical-sector size.

### 4.2 GUID Partition Table

GPT (GUID Partition Table) is a newer scheme using globally unique identifiers and wider logical address fields. Its primary and backup headers and partition-entry arrays provide structural redundancy for partition metadata; checksums help detect certain metadata corruption. The protective MBR is a compatibility structure, not an additional user data partition. The table specifies a usable range between reserved structures. Backup GPT metadata is not an independent recoverable copy of files and resides within the same device failure domain.

```text
Conceptual GPT address layout, not to scale
LBA 0                                                  last LBA
  |                                                        |
[protective MBR][primary header + entries][usable regions][backup entries + header]
                                        [P1][gap][P2]...
```

The primary header is at LBA 1 and the backup header at the last LBA in the standard GPT layout. Their entry arrays and other reserved space restrict the first and last usable LBAs. Actual array size and alignment depend on configuration. Do not assume every disk starts a partition at LBA 2048 or that every disk has the same usable range. A theoretical count of representable addresses is not a device's measured capacity.

| Property | Legacy MBR | GPT |
|---|---|---|
| Addressing | Traditional 32-bit start/count fields | Wider 64-bit LBA fields |
| Partition records | Four primary entries; extended structures possible | Entry array; count depends on configuration and OS |
| Metadata protection | Classic layout has no GPT-style duplicate table and CRC scheme | Primary/backup headers and entries; integrity checks |
| Typical use | Legacy compatibility | Modern systems, larger address spaces |
| What to verify | Device sector size, OS and boot support | Device sector size, OS and firmware support |

GPT is not a filesystem or a RAID configuration. UEFI firmware and GPT are related in common boot designs, but this module does not determine boot compatibility from the partition style alone. Do not convert a partition scheme to see what happens. Firmware boot modes, EFI System Partitions and boot loaders are later-module subjects.

## 5. Capacity accounting and partition mathematics

### 5.1 Disk allocation versus filesystem availability

For a paper disk with nonoverlapping allocated partitions, let C denote exposed capacity, A the sum of their sizes, M any separately accounted reserved region, and U unallocated capacity. Then:

`A = p_1 + p_2 + ... + p_n`

`C = A + M + U`

`U = C - A - M`

All terms must be nonnegative and in the same unit. If A + M exceeds C, the proposed allocation is impossible under the assumptions. In the original simplified examples M = 0; that is an educational simplification, not a claim that a real partition table occupies no space. For a real disk, unused gaps may be reserved, alignment padding or unallocated regions; classify them using actual metadata, not just a subtraction. Do not sum nested or duplicate allocations.

Within a simple filesystem with total F, used D and no extra reservations, `V = F - D`. If a defined accounting convention includes R bytes in the free count but reserves them from the current user, `free = F - D` and `V = free - R`, provided `0 ≤ R ≤ free`. This is a deliberately consistent paper accounting convention, not a universal translation of every OS's usage fields. Real providers may define totals and used differently. Do not subtract metadata twice when it is already included in a used value or excluded from total.

A quota is a limit on a user's or application's consumption, not another physical disk. In a simple model with quota limit L and usage H, no special reservations, a user's potential additional allocation is at most `min(F-D, L-H)` when both quantities are nonnegative. Actual writes may require metadata and other resources. A quota is not equivalent to capacity, and an available-space report is not an unconditional promise that a particular write will succeed.

### 5.2 Original roadmap storage diagram and worked example

```text
Synthetic disk, 100 GB of logical capacity
+-- partition P1: 1 GB (system use) ------------------+
+-- partition P2: 79 GB -> volume -> filesystem -----+ -> path/drive letter
+-- unallocated: 20 GB ------------------------------+
Within P2 filesystem: 79 GB simplified total = 55 GB used + 24 GB available
```

All values in this figure are S. The roadmap explicitly ignores additional metadata and reserved capacity for this paper example. Calculate each boundary separately:

1. Disk total C = 100 GB.
2. Partition allocation A = 1 GB + 79 GB = 80 GB.
3. Unallocated U = 100 - 80 - 0 = 20 GB.
4. P2 filesystem total F = 79 GB and D = 55 GB used.
5. Available V = 79 - 55 = 24 GB.
6. Verify the disk identity: 1 + 79 + 20 = 100 GB. Verify the filesystem identity: 55 + 24 = 79 GB.

| Quantity | Derived result | Boundary |
|---|---:|---|
| Partition allocation | 80 GB | Whole disk |
| Unallocated | 20 GB | Whole disk |
| P2 filesystem used | 55 GB | P2 filesystem |
| P2 available | 24 GB | P2 filesystem |

The unallocated 20 GB is not immediately available to a file in P2. A 30 GB file would not fit within the simplified current 24 GB available. Adding the two figures to claim 44 GB available to P2 is a layer error. Expanding a real volume would require a separately authorized design/operation, supported topology, backups and verification; none is permitted here. Do not resize anything.

### 5.3 Partition LBA calculations

Recall Topic 04. A nonempty region of m logical blocks starts at k within an N-block device. The valid device range is 0 through N−1. Without reserved exclusions, valid partition boundaries satisfy `k ≥ 0`, `m ≥ 1`, and `k + m ≤ N`. If usable LBAs are restricted to inclusive interval `[lo, hi]`, additionally require `k ≥ lo` and `k + m - 1 ≤ hi`. In both cases the actual values must be integers. This check does not establish permission to allocate, modify or access the region.

| Quantity | Formula |
|---|---|
| Starting LBA | k |
| Last LBA (inclusive) | k + m - 1 |
| End LBA (exclusive) | k + m |
| Starting byte offset | k × S |
| Length | m × S |
| Inclusive last byte | (k + m) × S - 1 |
| Exclusive end byte | (k + m) × S |
| Partition-relative block j to device LBA | k + j, for 0 ≤ j < m |

A half-open interval includes its beginning and excludes its end: `[k, k+m)`. Two ordinary regions `[a,b)` and `[c,d)` overlap if `max(a,c) < min(b,d)`. Adjacent regions meeting at b = c do not overlap. This model excludes enclosing container relationships, and it never authorizes partition creation. When a range is invalid, reject it rather than clipping or silently correcting the inputs.

### 5.4 Original roadmap partition-boundary example

A partition begins at LBA 2048 on a disk with S = 512 B and contains 4096 blocks. Assume the underlying device and its usable interval contain this entire partition; the example gives no actual disk table.

- Start = 2048 × 512 = 1,048,576 B = 1 MiB (hexadecimal `0x100000`).
- Length = 4096 × 512 = 2,097,152 B = 2 MiB (`0x200000`).
- Last LBA = 2048 + 4096 - 1 = 6143 (`0x17FF`).
- Exclusive end LBA = 6144 (`0x1800`).
- Exclusive end byte = 6144 × 512 = 3,145,728 B = 3 MiB (`0x300000`).
- Last byte = 3,145,727 B (`0x2FFFFF`).

```text
Device LBA:          2048   2049   ...   6142   6143 | 6144
Partition-relative:    0      1   ...   4094   4095 | outside
                     [------- 4096 blocks ----------)
Byte range:          [1048576, 3145728)
```

Verify length independently by subtracting start from exclusive end: 3,145,728 - 1,048,576 = 2,097,152 B. Inclusive last LBA minus first plus one: 6143 - 2048 + 1 = 4096. A request for two blocks at partition-relative LBA 4094 is valid; at 4095 it exceeds the partition, even if the disk has space after LBA 6143. Relative offset 600 B maps to partition block floor(600/512)=1, within-block offset 88 B and device LBA 2049. This translation works for the simplified directly mapped region only; a file-relative offset cannot use it without knowing filesystem allocation. The partition begins on a 1 MiB boundary, which is also a 4096 B boundary in the assumed aligned-origin model; this does not prove that all actual filesystem requests are aligned.

### 5.5 Fresh allocation and boundary model

Synthetic device N=16,384 logical blocks of 512 B, capacity 8 MiB. Suppose usable range is LBA 32 through 16,351 inclusive. These reserved bounds are invented for arithmetic, not GPT normative minimums. Regions P1=[2048,4096), P2=[4096,8192), and a proposed P3=[8191,9216). P1 and P2 are adjacent; P3 overlaps P2 by exactly one logical block. Reject P3. P1 length 2048 blocks =1 MiB; P2 length 4096 blocks =2 MiB. Outside usable range there are 32+32=64 reserved blocks =32 KiB. Unallocated inside usable range =16,384−64−2048−4096=10,176 blocks=5,210,112 B. Check all categories sum to 16,384 blocks. Proposed range [16350,16353) is within the whole device but outside the usable interval. Do not confuse whole-device validity with partition-allocation validity.

## 6. Filesystem metadata, formatting and mounting

Formatting at the filesystem layer creates structures that enable a filesystem implementation to interpret the storage region. It can set up allocation information, directory structures and format-specific metadata. It may make prior files inaccessible, overwrite structures, or trigger other implementation-dependent changes. Quick and full formatting have platform-specific meanings and can differ in work performed. A quick format is not simply renaming a volume, and a full format is not by itself a verified security sanitization procedure. Do not perform either.

Partitioning defines regions, while filesystem formatting defines organization within a suitable region. A previously partitioned disk can contain a region without a recognized filesystem; conversely a filesystem may be placed on a whole exposed block device without a separate partition table. A filesystem recognized by one OS may not be supported by another. An unrecognized or unreadable filesystem is not necessarily empty. Do not accept an OS prompt that offers to format such a device.

Mounting associates a recognized filesystem with an access location. It is not the same operation as formatting. A read-only inspection of existing mounted volumes is enough to learn the distinction. Unmounting removes an access association, not necessarily file data, but even that operation is not required or permitted as an experiment. For file deletion, a filesystem changes namespace/allocation metadata and may later release blocks; it does not ordinarily remove the entire partition table. Snapshots, open references, recycle-bin behavior and other implementation details may delay visible reclamation. Deleting a volume can make the whole filesystem inaccessible, and deleting a file is not assured secure erasure.

```text
Disk layout metadata             Filesystem metadata
+------------------------+       +-----------------------------+
| region P1: start/end   |       | directory name -> file ID   |
| region P2: start/end   |------>| file ID -> allocated data   |
+------------------------+       | free/used allocation records|
                                 +-----------------------------+
```

The arrow means that a partition may contain the filesystem; it does not imply that the partition table stores filenames. Neither table is a replacement for a backup. Detailed algorithms (journaling, copy-on-write, crash recovery and allocation trees) belong to Module 10. Topic 09 will explain why creation or modification acknowledgement does not necessarily mean durable storage of content and required metadata.

| Concept | Changes the storage layout? | Purpose / limitation |
|---|---|---|
| Inspect existing metadata | No intended layout change | Learn existing reported state; access may be restricted |
| Partitioning | Yes | Describes or changes allocated regions |
| Formatting | Yes, filesystem structures | Establishes file organization; may destroy access |
| Mounting | Changes namespace association; may have other effects | Exposes filesystem at an access location |
| File deletion | Changes file/metadata state | Removes a name or allocation reference; not a volume deletion |
| Backup | Creates a separate recoverable copy by design | Requires independent protection and recovery validation |
| Sanitization | Deliberately makes target data recovery infeasible to required level | Separate controlled process, not a formatting assumption |

Only the first row is potentially appropriate here. Do not execute the others for learning purposes. No destructive command syntax is provided.

## 7. Why real storage accounting can look different

### 7.1 Metadata and reserved blocks

Real filesystems need metadata and may reserve space for internal maintenance or privileged usage. A storage tool's total, free and available may not follow the same definition as another tool. For a synthetic filesystem with 200 GB total, 140 GB used including metadata, 60 GB free and 10 GB of that free space unavailable to the current user, V=50 GB. Do not subtract the 10 GB twice. If the same tool already reports 50 GB available, that is the relevant number for an admission decision under that reporting convention. Do not infer which category accounts for a real discrepancy without documentation.

### 7.2 Shared containers and logical pools

A storage pool is a collection of underlying capacity from which logical allocations can be made. In a simple shared model, a 300 GB pool contains volumes with 80 GB and 120 GB used, and no other charges. Remaining shared capacity is 100 GB. Each volume might report access to that same remaining pool under its own policy, so adding two 100 GB figures double-counts the capacity. If volume A consumes 60 GB more, the remaining shared capacity becomes 40 GB, not 100 GB still available to volume B. APFS supports volumes sharing capacity within a container; actual reserves, quotas, metadata and snapshots complicate the simplified calculation. This is not a claim that every APFS tool reports precisely these numbers.

```text
Synthetic shared pool: 300 GB
+----------------------------------------------------+
| Volume A used 80 | Volume B used 120 | Shared 100   |
+----------------------------------------------------+
                 one common remaining resource
```

### 7.3 Thin provisioning, snapshots and sparse files (awareness)

Thin provisioning exposes logical capacity with backing resources allocated on demand. A pool might expose two volumes of 200 GB each while only 300 GB physical backing is available. If 160 GB total backing is allocated, the simplified remaining pool is 140 GB, not 240 GB merely because the provisioned capacities sum to 400. If both volumes try to consume their full logical allocation, backing may run out. The storage provider, reservations, actual allocation and monitoring determine what happens. Do not assume thin-provisioned capacity is real physical space or that an OS-level free-space check alone is sufficient for admission to Track O. If backing is uncertain, use P.

A snapshot may preserve earlier versions by retaining storage references. Removing a file from the current namespace may not release every underlying allocation if other references still need the data. A sparse file may have a large logical length without an equal amount of allocated backing; compression and other mechanisms can also change physical use. These are awareness-level examples, not instructions to create snapshots or manipulate sparse files. Capacity planning must account for retention and temporary peaks rather than treating a single free-space reading as permanent.

### 7.4 Decimal and binary reporting

A 500 GB marketed quantity is 500,000,000,000 B. Divide by 1,073,741,824 B/GiB to obtain approximately 465.661 GiB. This numerical change does not indicate data loss. A filesystem may then report a smaller total and less available space. For instance a separate synthetic volume of 450 GiB with 300 GiB used and no reservation has 150 GiB available. Do not subtract 300 GiB directly from 500 GB. Also distinguish rounded display values from exact counters: rounded partitions may not sum exactly to a rounded device total. Record the original unit, use bytes when available and mark unresolved discrepancies U.

## 8. Guided paper-based investigation

The following exercise is safe without any hardware or software changes. Use pencil and paper, a calculator or a spreadsheet for arithmetic. The learning outcome is evidence quality, not performance. Do not use a real device as the sample model.

### 8.1 Step-by-step original independent variant

Before reading the checks, sketch the roadmap's second paper layout: disk 500 GB, P1=2 GB, P2=398 GB, unallocated=100 GB, simplified P2 filesystem total 398 GB, used 300 GB. No additional metadata or reservations. Label P1 system use only as an illustrative role, not a claim about any machine.

1. Compute sum of allocated partitions and unallocated capacity.
2. Compute P2 available space and check used + available = P2 total.
3. Decide if a proposed 110 GB file fits P2 under the simplified assumptions.
4. Explain why deleting an ordinary file inside P2 is distinct from deleting P2 or its volume.
5. Explain why a backup in P1 is not independent of a physical failure of this disk.

**Derived checks:** A=2+398=400 GB, U=500−400=100 GB, V=398−300=98 GB; 110 GB exceeds 98 by 12 GB. The 100 GB unallocated region cannot be added as already available. File deletion operates within the filesystem's namespace/allocation; deletion of the volume affects the entire logical unit. A disk failure may affect both partitions. Preserve your first attempt even if incorrect.

### 8.2 Learning-journal variant

Use the independent S inputs already defined in [learning-notes.md](learning-notes.md): 240 GB disk, P1=2 GB, P2=198 GB, P2 used=123 GB, no extra reservation. Draw the five levels, compute U and V, and check both conservation equations. Do this before opening the check. Expected D: A=200 GB; U=40 GB; V=75 GB. 115 GB is not the amount available to P2. If you already saw the answer, choose a fresh variant (e.g., 260 GB disk, P1=3 GB, P2=207 GB, used=139 GB, no reservations) and derive the answer independently rather than copying.

### 8.3 Project compatibility checkpoint (awareness)

The project will use a separate synthetic topology: disk 1000 GB, partitions 2 and 798 GB, 200 GB unallocated; P2 simple filesystem 798 GB total, 640 GB used. Do not solve the project now. Record which two conservation equations would be required. The topology is separate from the Case J capacity-planning volume of 1000 GB; they are not the same filesystem. Combining their totals would be a scope error. Study the [project acceptance criteria](Projects/project-acceptance-criteria.md), particularly AC05 and AC09, for how this reasoning will be assessed.

### 8.4 Optional read-only observation of an existing system

Track P is always valid. If you choose inspection, first confirm an authorized environment, existing permitted target and no health/permission concern. No extra I/O workload or configuration change is needed. If in doubt, choose P. Keep any real output private until redacted. Never enter unfamiliar commands or request administrator access. Choose at most an appropriate supported route; the commands below only repeat approved module inventory examples, not a requirement to execute them.

| Environment | Existing inspection route | What you can conclude / cannot conclude |
|---|---|---|
| Windows | Settings → System → Storage; optionally approved Get-Volume metadata | Reported filesystem and volume capacity; not physical independence |
| Linux | Approved lsblk inventory and df for the authorized local folder | Block-device metadata versus filesystem space; may show virtual/pooled objects |
| macOS | Disk Utility, View → Show All Devices; inspect only | Existing device/container/volume hierarchy; not a request to run First Aid |
| Restricted or unknown | Original paper diagram or supplied synthetic cases | S/D evidence only, no personal hardware claim |

Windows optional ordinary PowerShell, no elevation:

```powershell
Get-Volume | Select-Object DriveLetter,FileSystem,Size,SizeRemaining,HealthStatus
```

Linux optional ordinary shell, only in the approved existing local learning folder:

```text
lsblk -b -o NAME,TYPE,SIZE,ROTA,TRAN,LOG-SEC,PHY-SEC
df -B1 .
```

The first reports block inventory, the second reports space for the filesystem containing the current directory. They are different objects. The Linux output may show devices multiple times due to relationships; do not total every row. Some fields or utilities may be absent. The Windows command may return multiple volume objects, including unlettered or nonlocal abstractions, and availability varies by provider. If permission is denied, stop. On macOS, inspect existing information only, never click Erase, Partition, Restore or First Aid. Do not mount an unknown volume. Cancel all modification prompts.

Record units and scope. Compare capacity only when you can establish the relationship from metadata; otherwise mark it unknown. Do not guess that a drive letter corresponds to a particular physical disk. If the storage system has shared capacity, thin provisioning or unclear quotas, do not infer a safe capacity-admission decision from these fields. Do not run the optional observation script from this lesson.

| Evidence item | Learner entry |
|---|---|
| Date, OS/version or P | |
| Target alias and authorization or not applicable | |
| Evidence type M/S/D/O/U | |
| Device alias, exposed logical capacity and units (if known) | |
| Partition or container alias and reported allocation (if known) | |
| Volume alias and filesystem type (if exposed) | |
| Available space, units and accounting boundary | |
| Existing access-path alias (not private path) | |
| Unknowns and possible shared-pool constraints | |
| Safety decision and reason for fallback if applicable | |
| Independent calculation and correction | |

For Track P, enter the paper values and label S/D, actual observation U/not attempted. For Track O, enter only actual obtained metadata, not illustrative numbers; no speed or physical-media claims. This worksheet remains blank until you do the activity. If a warning appears, stop inspection and contact an authorized support person as appropriate; do not troubleshoot the disk by modifying it.

## 9. Engineering applications and trade-offs

### 9.1 Storage organization for AI workloads

An engineering team may maintain an OS/software environment, a working dataset area, model artifacts, logs and checkpoint files. Logical separation can simplify ownership, accounting, permissions and capacity monitoring. However, partitioning one drive into several logical regions does not create additional physical capacity, parallel controllers or independent recovery domains. If one underlying device fails, all volumes on it may become unavailable. A separate archive or backup strategy must be evaluated against the relevant failure assumptions, including accidental deletion, corruption and site failure; Topic 10 addresses this.

Example: a data engineer sees 60 GB available in the dataset filesystem and 200 GB unallocated on the underlying disk. A job requires 80 GB staging space plus 20 GB temporary work. Under the simplified current available-space model, 100 GB exceeds 60 GB by 40 GB. Do not begin the job or count unallocated capacity as already available. Document the required peak, identify an authorized alternative destination or seek an approved storage design review. Detailed capacity reserve and growth analysis is assigned to Topic 12. No physical operations are needed to make this decision.

### 9.2 Filesystem compatibility and abstraction

Different filesystems may offer different interoperability, permissions, allocation policies, metadata features and recovery behavior. Examples of filesystem names include NTFS, exFAT, ext4 and APFS; the names alone are not recommendations. A storage engineer checks OS support, required features, workload, backup policy and operational constraints before choosing a format. A disk being fast or large does not guarantee the software can interpret its filesystem. In a production environment, format or migration decisions require explicit authorization, a recovery plan, backup validation and controlled change management. Those procedures are beyond this introductory module.

A virtual machine may see a virtual disk rather than the host's physical layout. A container may see a mounted directory backed by a host filesystem, a logical volume or remote storage. The exposed space may be quota-limited. You cannot establish physical capacity or isolation from a pathname alone. These distinctions help later when evaluating cloud block storage, model cache locations and shared training storage.

### 9.3 Diagnose the layer before suggesting action

| Situation | First engineering question | Safe conclusion at this stage |
|---|---|---|
| A volume is full but disk has unallocated space | Which layer is full? | Identify the mismatch; do not resize |
| A path is missing | Is the filesystem accessible and permission appropriate? | Do not format or mount unknown storage |
| Two volumes show similar free capacity | Do they share a pool? | Do not add free-space values blindly |
| A disk is much smaller in GiB than its GB label | Which unit is displayed? | Convert units before diagnosing missing capacity |
| A volume reports healthy | What does the status describe? | Not a future reliability guarantee |
| A checkpoint write succeeded | Which acknowledgement boundary? | Not proof of end-to-end durability |

This workflow is fundamental to Software Engineering, Data Engineering, Backend Engineering, DevOps, MLOps and AI Infrastructure Engineering: reason at the correct abstraction boundary, preserve uncertainty and avoid risky operations merely to obtain better metrics.

## 10. Independent practice (attempt before solutions)

All questions below are S. Assume decimal GB wherever GB is used, nonoverlapping ordinary partitions, no additional metadata or reserve unless stated. Give units, boundaries and reasoning. Work without looking at the answers; if you already saw a solution, use different inputs for a fresh attempt. Do not perform any device operation.

1. Draw and label device → partition → volume → filesystem → access path. Explain what each layer supplies and one reason mappings need not be one-to-one.
2. A 750 GB device has partitions of 2 GB, 348 GB and 300 GB, no separately reserved space. Calculate allocated and unallocated capacity. The 348 GB filesystem has 240 GB used; compute available capacity and decide if 120 GB can fit there now.
3. A disk has 20,000 logical blocks of 512 B. A partition starts at LBA 1024 and contains 3000 blocks. Find device capacity, partition start byte, length, last LBA and last byte.
4. For the partition in question 3, map partition-relative block 2999 to its device LBA. Is a two-block request beginning there valid? Explain even if the disk itself has space after the partition.
5. Usable device range is LBA 40–199 inclusive. Candidate ordinary partitions are [40,80), [80,130) and [129,150). Which pair is adjacent, which pair overlaps, and by how many blocks? Is [198,201) usable?
6. Explain what information GPT headers and entry arrays describe, why a backup table is not a file backup and why MBR is not a filesystem. Compute the address-field scale for 32-bit addresses and 512 B logical blocks in TiB.
7. A 160 GB filesystem reports used 110 GB including metadata. Under a stipulated accounting convention 8 GB of its remaining free space is reserved from the current user. Compute total free and user-available space. Is a 45 GB request admitted under that simplified capacity check?
8. A shared pool has 400 GB total, with 150 GB and 90 GB used by volumes A and B. No other charges. Compute the shared free capacity before and after A uses 70 GB more. Explain why adding two equal free-space reports can overstate backing.
9. A filesystem has 120 GB available to all users before considering quota. A learner's quota limit is 80 GB with 55 GB already consumed. Compute their simplified maximum additional allocation. Why is this still not a guaranteed successful write?
10. Convert 1 TB decimal to GiB. Explain why it differs from 1 TiB and why neither equals available space. A separate synthetic 900 GiB filesystem has 520 GiB used; find its available space without reservation.
11. Explain the differences among formatting, mounting, file deletion and partition deletion. An OS asks to initialize an unknown device. What is your action and what evidence can you submit instead?
12. An ML training job requires 42 GB of artifacts, 30 GB temporary space and 8 GB logs at peak. Its intended filesystem has 65 GB available and the disk reports 50 GB unallocated. Decide whether the job fits the current filesystem; describe the next safe engineering step and whether a second partition on the same disk protects against disk failure.

### 10.1 Worked answer key (open after attempt)

1. A device exposes blocks; a partition describes a bounded allocated region; a volume supplies a logical unit; a filesystem organizes named data; an access path exposes that organization to programs. A pool can back multiple volumes, a volume can span extents, a filesystem can appear through several paths, or an unpartitioned device can hold a filesystem. Do not claim a mandatory universal topology.
2. A=2+348+300=650 GB. U=750−650=100 GB. V=348−240=108 GB. A 120 GB request exceeds 108 by 12 GB; unallocated space is not available within that filesystem. Check 650+100=750 and 240+108=348.
3. C=20,000×512=10,240,000 B. Start=1024×512=524,288 B (512 KiB). Length=3000×512=1,536,000 B. Last LBA=1024+3000−1=4023. Last byte=4024×512−1=2,060,287 B. Cross-check 2,060,287−524,288+1=1,536,000 B.
4. Device LBA=1024+2999=4023. Relative range [2999,3001) exceeds the allowed [0,3000). Reject. The boundary is the partition, not the entire disk.
5. [40,80) and [80,130) are adjacent. [80,130) and [129,150) overlap at LBA 129 (one block). [198,201) includes LBA 200, beyond last usable LBA 199; reject. Actual allocation additionally requires authorization, not supplied here.
6. GPT records logical partition ranges, identifiers and associated metadata; redundant tables and checksums support table integrity, not restoration of file contents. MBR is a partition scheme, not file organization. `2^32 ×512 =2^41 B =2 TiB` is the address-field scale, not a guarantee of fully usable disk capacity.
7. Free=160−110=50 GB, V=50−8=42 GB. 45 GB exceeds the user-available amount by 3 GB. Metadata already counted in used must not be deducted again.
8. Shared capacity=400−150−90=160 GB. After A increases usage to 220 GB, shared remaining=400−220−90=90 GB. If both volumes report access to the same capacity, summing the reports double-counts shared backing. Real quotas and metadata may change the numbers.
9. Remaining quota=80−55=25 GB. Simplified additional allocation bound=min(120,25)=25 GB. Metadata, concurrent usage, reservations, filesystem restrictions and backing-pool capacity may make an actual write fail even under this bound.
10. 10^12/2^30≈931.323 GiB. 1 TiB=1024 GiB=2^40 B. Those conversions describe quantity, not allocated or available space. 900−520=380 GiB available in the separate paper model.
11. Formatting creates/reinitializes filesystem structures, mounting exposes a filesystem at a path, file deletion changes file namespace/allocation metadata, partition deletion changes the region description and can make an entire filesystem inaccessible. Cancel the prompt; do not initialize or repair. Use the synthetic layout with S/D evidence, and report unavailable observation as U.
12. Peak demand=42+30+8=80 GB. Deficit=80−65=15 GB. Do not start on the stated filesystem or add the unallocated 50 GB to available space. Document the peak and request an authorized capacity review or approved alternative; no storage reconfiguration here. Two partitions on one device share its physical failure domain.

## 11. Common errors, diagnosis and remediation

| Misconception | Correction | Independent verification |
|---|---|---|
| Partition equals filesystem | Region and organization are distinct | Draw both metadata structures |
| Volume equals physical drive | Volume is a logical unit | Sketch one shared pool and two volumes |
| Drive letter proves physical identity | Access name can map through other abstractions | Identify alias and boundary or mark U |
| Unallocated space is already free in P2 | The counters refer to different layers | Check both conservation equations |
| Last LBA = start + count | Inclusive last = start + count − 1 | Subtract endpoints and add one |
| Two touching half-open ranges overlap | End-exclusive boundaries can be adjacent | List common addresses explicitly |
| GB equals GiB | Decimal and binary scales differ | Convert both to bytes |
| All apparent capacity is backed | Pools may be shared or thin-provisioned | Use separate logical/backing accounts |
| Formatting is a backup | Formatting may destroy access | Explain independent recoverable copies |
| Formatting guarantees secure erase | Sanitization is a separately validated process | State required security objective, no execution |
| Backup GPT protects data files | It duplicates table structures, not files | Explain same-device failure domain |
| An unreadable disk must be empty | Unsupported/unknown format is possible | Cancel prompts, record U |

Correction procedure: keep the first result; identify unit, layer, boundary, assumption or safety error; explain why it occurred; recalculate on paper; verify with an alternate formula or explicit interval count; then use fresh inputs. No repeat hardware observation is needed to fix a calculation. A safety or evidence-integrity violation invalidates practical mastery until corrected with honest evidence and paper-only remediation. Do not silently erase a wrong answer from the journal.

## 12. Independent mastery assessment

Complete this section closed notes first. The following are fresh S inputs, not observations. After checking the answer, record evidence and competency score. Do not assign score 2 just for reading or reproducing the answer from memory. The roadmap requires all three core criteria at 2; the supplementary capacity and pool question reinforces the project requirements without changing the original gate.

| ID | Independent task |
|---|---|
| M01 | Draw the five-level model and label the role of each layer. Give one example of non-one-to-one mapping and explain why a path cannot prove physical independence. |
| M02 | On a 32768-block, 4096 B logical device, a partition starts at LBA 256 and has 1024 blocks. Compute capacity, start, length, last LBA, inclusive last byte, and whether a 2-block request at relative LBA 1023 fits. |
| M03 | Explain why formatting is forbidden; distinguish it from mounting and file deletion. State what to do when an unexpected initialization/repair prompt appears. |
| R01 (supplementary) | A 900 GB paper device has 5 GB and 695 GB partitions and no extra reserved disk space. The 695 GB filesystem has 530 GB used; 20 GB of free space is reserved from the current user. Compute U and V; decide if 160 GB fits. Explain a shared-pool counterexample. |

### 12.1 Reference checks after attempting

M01: All five roles distinct; example pool or unpartitioned device; explain access path vs physical failure domain. M02: C=32768×4096=134,217,728 B=128 MiB; start=256×4096=1,048,576 B=1 MiB; length=1024×4096=4,194,304 B=4 MiB; last LBA=256+1024−1=1279; inclusive last byte=1280×4096−1=5,242,879 B. Relative request [1023,1025) exceeds [0,1024), so reject. Check last byte minus start plus one gives length. M03: formatting modifies/reinitializes file structures and may destroy access; it is not mounting or file deletion, backup or guaranteed sanitization. Cancel the prompt, stop if uncertain, use paper route; never elevate or modify. R01: A=700 GB; U=200 GB; free=165 GB; V=145 GB; 160 GB exceeds available by 15 GB. Shared capacity could be reported through multiple volumes; do not count it twice.

| Core gate | Score 0–2 (blank) | Evidence alias / correction |
|---|---|---|
| M01 — five levels and roles | | |
| M02 — partition boundary and rejection | | |
| M03 — formatting prohibition and safe response | | |
| Safety veto (clear/pending/failed) | | |
| Evidence veto (clear/pending/failed) | | |

Scoring: 0 not demonstrated or incorrect; 1 partially correct or guided; 2 independently correct with explanation and evidence. Pending is unassessed, not a fabricated result. If any core item is below 2, correct it and attempt a new variant. Change device size/start/count for M02 and include an invalid case; independently reconstruct the answer with two methods. Both vetoes must be clear. P is sufficient, and no actual formatting, mounting or destructive experiment can be demanded as proof of mastery. A learner's project and final module assessment remain separate.

## 13. Summary and downstream handoff

A device exposes blocks; a partition describes an address region; a volume provides logical storage; a filesystem organizes named data; a mount/access path provides access. The simple five-level diagram is a useful baseline, not a universal storage topology. GPT and MBR describe partition layouts, not filesystems. Formatting changes storage structures and is prohibited in this learning module. Unallocated disk capacity is not immediately available to files. Compute boundary ranges with inclusive/exclusive endpoint discipline, state units and distinguish raw/exposed capacity from allocated, used and available capacity. Shared pools, metadata and reservations require separate accounting; a physical failure can affect multiple logical volumes. No real storage modification is required to understand any of this.

Record your own explanation, labeled diagram, original calculation, correction, evidence type, source ID where applicable, revisit trigger and self-score in [learning-notes.md](learning-notes.md). Roadmap source identifiers for this topic are R01, R14 and R15. Revisit this lesson when Module 10 discusses filesystem structures, when Module 15 introduces virtual storage and when Topic 12 requires reserve and capacity planning. For now, proceed to [09 — Storage caches, write buffers and durability](09-storage-caches-write-buffers-and-durability.md) only after the three core mastery gates and both vetoes are satisfied. In that lesson, you will connect file and metadata writes to acknowledgement, volatile buffers and persistence without performing crash experiments.
