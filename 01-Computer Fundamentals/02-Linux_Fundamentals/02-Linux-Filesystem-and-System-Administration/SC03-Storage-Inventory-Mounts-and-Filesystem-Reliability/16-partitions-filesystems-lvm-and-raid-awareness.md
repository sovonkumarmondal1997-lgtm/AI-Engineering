# 16 — Partitions, filesystems, LVM and RAID awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`  
**Original lesson:** 16 · **Scheduled file:** 16/70  
**Suggested duration:** 3–4 active hours (proposed).  
**Scope:** foundational storage architecture, read-only inventory and capacity/failure simulations. No partition creation, formatting, resizing, RAID assembly, LVM activation or modification, or actual failure injection in this lesson.

## 1. Purpose and learning outcomes

Imagine a training service whose 100 GiB dataset volume is nearly full. Its engineer requests another virtual disk. The new disk appears in a device inventory, but the application's available space has not increased. The reason is architectural: adding capacity at one layer does not necessarily extend the layers above it. The device may need to become part of a storage pool, the logical volume may need additional extents, and the filesystem may need to recognize a larger address range. The actual process depends on the design. A second disk also does not automatically protect against the loss of the first.

After studying this file, you should be able to:

- Distinguish physical/virtual media, block devices, logical sectors, partition tables, partitions, filesystems and mounts.
- Explain MBR and GPT, calculate sector-range sizes, and identify alignment and compatibility considerations.
- Draw a direct partition-to-filesystem stack and an LVM-based stack, optionally backed by RAID.
- Explain ext4, XFS and Btrfs organization and select a filesystem based on supported features, resizing, recovery tools and workload requirements.
- Explain LVM PVs, VGs, LVs and extent mapping, and differentiate thick and thin provisioning.
- Calculate approximate RAID0/1/5/6/10 capacity and reason about failure tolerance without confusing redundancy with backup.
- Interpret read-only inventory evidence, including missing or restricted observations, and communicate uncertainty.
- Propose a safe dataset/model-storage architecture with growth, monitoring and recovery requirements.

The target is awareness and architectural reasoning, not independent permission to administer production storage. Actual partitioning and LVM configuration belong to Lesson 44.

## 2. Prerequisites, progression and safety contract

| Prerequisite | Required knowledge to retrieve |
|---|---|
| Stage 0 storage, number representation and operating system foundations | Device, block, bytes, powers of two, caching, persistence and virtualization |
| [Lesson 03 — inodes and directory entries](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Distinguish names, data and metadata |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization, scope and safe administration |
| [Lesson 13 — filesystem capacity](13-df-du-filesystem-capacity-and-inode-usage.md) | `df`, `du`, bytes, GiB and allocation |
| [Lesson 14 — storage inventory](14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Device identity, UUID, PARTUUID, mount namespace and uncertain visibility |
| [Lesson 15 — mounting](15-mount-umount-fstab-and-safe-read-only-mounts.md) | Mount relationship and read-only limitations |

Read §§3–8, predict the examples, perform §9 in an admitted environment, then solve §§10–12 independently. Refer to the installed manuals and the support documentation for the distribution and exact tools selected; do not assume a feature is supported merely because Linux supports it somewhere.

### 2.1 Operational admission

- **R — observation:** restricted `lsblk` metadata, current mount/capacity queries for an authorized path, installed command availability and version inspection. Even observation can reveal storage identities or block on unavailable storage.
- **F — fixture-only:** this lesson uses Bash arithmetic and in-memory synthetic records only. It requires no disk image, allocation experiment, real device operand or persistent file.
- **V — authorized disposable guest only:** optional reporting of pre-existing scratch LVM/RAID layouts; mentor verifies guest provenance, device allowlist, console and recovery plan first. No configuration changes even in this optional extension.
- **H — excluded:** interactive partition editors, writing a partition table, creating a filesystem, creating or changing PV/VG/LV, resizing, activating/assembling arrays, changing member state, pulling disks, rebuilding RAID, repairing a filesystem, touching physical/host-backed devices, mounting/unmounting, modifying fstab, changing device read-only flags, benchmarking or deliberately exhausting storage. Tool names discussed conceptually are not instructions to execute them.

No privileged container, elevated shell, package installation, GPU, cloud account or paid service is required. Do not run commands against production or personal data. If an inventory tool is unavailable or denied, record P/unknown rather than escalating. Read-only reporting is not a guarantee that there are no ancillary reads, runtime bookkeeping, or network-storage timeouts. Scope observations to approved environments. Stop if device identity or authorization is uncertain.

Evidence classes: **D** documented behavior; **I** illustrative example/calculation; **S** synthetic simulation; **E** actual execution in a named environment; **P** pending. A correct simulation is not proof of a live storage array. Record utility versions, environment, time, sanitized inputs, status, prediction, actual result, discrepancy and resolution. Replace real device names, serials, UUIDs, paths and host identifiers with consistent aliases in shared evidence. Never include real dataset contents or secrets.

## 3. The storage stack: from hardware to pathname

### 3.1 Physical and virtual devices

An HDD stores data magnetically; an SSD uses flash with a controller translating logical addresses to physical flash locations. SATA, SAS, NVMe and virtual transports describe how commands reach devices; they are not filesystem types. A guest disk may be a host file, logical volume, network-backed virtual disk or cloud block volume. Linux exposes suitable storage through block interfaces. A guest-visible capacity is a logical promise, not proof of dedicated physical media, independent failure domains or reserved host capacity.

A logical sector is an addressing unit reported by the device; a physical sector reflects its reported physical alignment geometry. A filesystem block, RAID chunk, LVM extent and device sector have different purposes and may have different sizes. A 512-byte logical / 4096-byte physical sector device (512e) may incur extra work for poorly aligned updates. Do not infer flash erase-block geometry from `PHY-SEC` alone.

### 3.2 Layers and responsibilities (I)

```text
Direct layout                         LVM layout
============                          ==========
Virtual or physical disk              Disk A              Disk B
        |                               |                   |
Partition table (GPT/MBR)              GPT partition A     GPT partition B
        |                               |                   |
Partition (block address range)       PV A                PV B
        |                                \                 /
Filesystem (ext4, for example)           Volume group (VG)
        |                                 |             |
Mount (/data)                        Logical volume  Logical volume
        |                               datasets       checkpoints
/data/train.bin                          |              |
                                      Filesystem      Filesystem
                                         |              |
                                      /datasets       /models
```

A partition is a logical slice of a device, not a directory. A filesystem can also use a suitable whole device or LV directly. The partition table is a record of ranges; it is not the filesystem that organizes names. A mount attaches a filesystem or subtree to the pathname hierarchy; it is not a separate copy of its contents. A directory existing at the expected mount point does not prove a data volume is mounted there.

```text
Alternative redundant stack (I)
Disk A + Disk B (separate failure domains where possible)
          | member partitions or whole devices
          v
       RAID1 block mapping
          |
          +--> filesystem --> mount
          |
          +--> alternatively: PV --> VG --> LV --> filesystem --> mount
```

This is one possible arrangement, not a universal order. LVM can implement RAID at the LV layer; a hardware controller can present one virtual disk; Btrfs can manage multiple devices internally. Avoid adding two layers of redundancy without understanding effective capacity, rebuild dependencies and tooling. A network filesystem or tmpfs may not have a corresponding local disk partition at all.

### 3.3 Where operations belong

| Operation | Layer affected | Does not by itself establish |
|---|---|---|
| Add device | Hardware/provider/block interface | New filesystem free space |
| Partition | Device address-range metadata | Filesystem contents or redundancy |
| Initialize filesystem (format) | On-disk filesystem structures | Mount attachment, backup or redundant copy |
| LVM allocation | Physical extent mapping / logical block address space | Filesystem resizing or redundancy |
| RAID | Member layout / redundant block placement | Independent recovery versions |
| Mount | Namespace attachment and applicable mount options | Device formatting or capacity growth |
| Backup | Independent recoverable copy/version | Live workload continuity during device failure |

Keep an inventory linking these layers. Never use the same capacity counted at multiple layers as if it were additional storage (e.g., a 10 GiB disk, its 9 GiB partition, its 9 GiB LV and its filesystem are not four independent resources).

## 4. Partition tables, MBR and GPT

### 4.1 What a partition table records

Logical block addressing (LBA) numbers device sectors. A partition record describes a bounded sector range and a type/identity appropriate to its table scheme. The OS can expose that range as its own block device. Unallocated space between ranges is not the same as free blocks within a filesystem. A partition type suggests intended use; it does not prove an ext4, XFS, encrypted or LVM signature exists. Formatting writes new filesystem metadata and can destroy existing recoverability; simply editing a partition boundary can expose, truncate or overlap existing data.

**MBR (Master Boot Record):** legacy partition scheme, conventional four primary slots; an extended partition can occupy one slot and describe logical partitions through chained records. Classic entries use 32-bit start and length fields expressed in logical sectors. At 512 bytes/sector the familiar addressability boundary is about 2 TiB. Larger logical sectors change this arithmetic, and firmware/tool compatibility imposes additional limitations. Do not infer an exact usable volume size from the theoretical address range.

**GPT (GUID Partition Table):** modern scheme using larger LBA fields, partition type GUIDs and individual partition GUIDs. It normally has a protective MBR, primary GPT header and entry array near the start, and backup array/header near the end. CRCs help detect metadata corruption; the backup table does not duplicate the actual contents of partitions. The number of entries is configurable; 128 entries is a common convention rather than a universal limit.

```text
Typical GPT arrangement (not to scale, I)
LBA 0     primary      entry array      partitions       backup entries   backup header
[PMBR]    [header]     [metadata]       [P1] [P2] [...]  [metadata]       [header]
  |________________________ logical address range of disk _________________________|
```

GPT is common on modern UEFI systems. UEFI boot commonly uses a FAT-formatted EFI System Partition; BIOS-compatible boot on GPT may require a BIOS boot partition depending on bootloader. GPT is not synonymous with UEFI; MBR does not automatically imply BIOS boot. Inspect the firmware, OS, bootloader, provider and recovery support before choosing. Boot design itself belongs to the system boot lessons.

### 4.2 Worked example 1 — sector range and alignment (I)

Given a synthetic partition beginning at LBA 2048 and ending at LBA 2,099,199, inclusive, with 512-byte logical sectors:

```text
sector count = last - first + 1
             = 2,099,199 - 2,048 + 1
             = 2,097,152 sectors
start byte   = 2,048 × 512 = 1,048,576 B = 1 MiB
length       = 2,097,152 × 512 = 1,073,741,824 B = 1 GiB
```

The plus one matters because both endpoints are included. If the physical alignment is 4096 B, the start offset divides evenly by 4096. A 1 MiB start is a common alignment choice, not a mandate for every device geometry. With 4096-byte logical sectors the same LBA values describe eight times as many bytes. Check topology instead of copying sector numbers from another machine.

### 4.3 Worked example 2 — MBR addressing model (I)

A 32-bit unsigned LBA can represent 2^32 distinct addresses (0 through 2^32−1). In the simplified address-space model:

- 2^32 × 512 B = 2,199,023,255,552 B = 2 TiB.
- 2^32 × 4096 B = 17,592,186,044,416 B = 16 TiB.

Actual partitions consume metadata, must fit the table fields and must satisfy tool/boot compatibility; these are theoretical address-space illustrations, not recommendations to deploy very large MBR disks. GPT generally avoids the classic 32-bit LBA constraint.

### 4.4 Partition identity and safe inspection

Recall Lesson 14: disk path, major/minor, PARTUUID, filesystem UUID, label and transport identity are distinct. Cloned media may duplicate identifiers. Partition number suffixes differ for devices such as NVMe and SATA. A path that was correct yesterday may refer to something different after hardware changes. Reconcile the approved device inventory and mount relationship, not a remembered `/dev` name.

`fdisk` and `sfdisk` are partition-management tools; their documented listing modes can report tables. This lesson does not open them on devices or use their editors. The appropriate tooling and verification of unused scratch devices are scheduled in [Lesson 44 — GPT, filesystems and LVM practical basics](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md).

## 5. Filesystems: organization and selection

A filesystem defines the persistent representation of file metadata, directory relationships, free-space tracking and file contents. At a high level the driver maps a pathname through directory metadata to an inode-like object, then resolves the file offsets through data mappings. Superblock-like metadata identifies format/features and tracks global state. Allocation structures track space; recovery mechanisms constrain how inconsistent metadata is handled after failures. The exact layout is format-dependent. In ext4, block groups, allocation bitmaps, inode tables and extents are representative structures; XFS organizes work across allocation groups and uses B-trees; Btrfs organizes metadata and data references in copy-on-write trees. These are not interchangeable binary formats.

Metadata journaling helps ext4 and XFS recover metadata transactions; it is not an independent copy of all application data. Btrfs copy-on-write (CoW) generally writes replacement extents/metadata rather than overwriting previously referenced extents in place. Feature options (including NOCOW) can alter data handling. Checksums can detect certain corruption; reconstruction needs a valid redundant copy or other recovery source. Durability of application writes is a separate issue, covered in Lesson 18.

### 5.1 Representative filesystem comparison (D, verify exact release)

| Dimension | ext4 | XFS | Btrfs |
|---|---|---|---|
| Organization | Extent-based, block groups, inode tables | Allocation groups, extents, B-tree metadata | CoW trees, extents, subvolumes |
| Consistency mechanism | Journal (mode/configuration dependent) | Metadata log | CoW transactions; checksums for metadata and ordinarily data |
| Typical fit | General Linux servers, workstations, predictable standard workflows | Large files, parallel workloads and growth-oriented Linux servers | Snapshot/subvolume workflows, integrity checks and supported multi-device profiles |
| Expansion | Supported online growth subject to tool/kernel/device conditions | Supported mounted growth subject to limits | Supported growth; may be per device |
| Reduction | Offline shrink supported under applicable ext4 tooling/conditions | RHEL 9 documents no supported shrink utility; do not plan in-place shrink | Supported resize including shrink with data relocation and sufficient free space |
| Recovery family (names only) | `e2fsck`, `resize2fs` for resize | `xfs_repair`, `xfs_growfs` for grow | `btrfs check`, `btrfs filesystem resize` |
| Important constraint | Inode geometry and feature/support limits | No assumed shrink; metadata/recovery tooling differs | CoW space accounting, shared extents, feature/profile support and recovery complexity |

The growth/shrink comparison is deliberately scoped to documented Linux tooling, including the RHEL 9 ext4/XFS support matrix and Btrfs project documentation. It is not a prediction about all future versions or a claim of measured performance. Do not execute resize or repair tools in this lesson. Btrfs RAID5/6 status and recommended practices must be checked separately; generic block RAID formulas do not establish Btrfs profile support or operational safety. Distribution support policies differ (for example, RHEL 9 primarily documents XFS/ext4 for local general-purpose filesystems; do not assume Btrfs is a supported alternative there).

FAT/exFAT may be useful for interchange, with different ownership/permission semantics; NTFS access is driver-dependent. NFS/SMB are network-filesystem protocols, tmpfs is memory-backed with possible swap, and OverlayFS presents a layered view. These are awareness examples, not detailed courses in each driver. A filesystem appearing in `/proc/filesystems` indicates current registration, not the full installation/support matrix; a module may be available but unloaded. A tool installed on a machine does not prove that a filesystem is supported or that the operator may use it.

### 5.2 Workload and selection procedure

1. State file sizes/count, random versus sequential access, concurrency, update patterns, expected growth and retention.
2. Define failure domains and the required recovery point objective (RPO: tolerable loss window), recovery time objective (RTO: restoration time) and workload availability target.
3. Check kernel, on-disk feature flags, recovery utilities, distribution support, encryption needs and host/guest constraints. A feature written by newer tools can be unusable by an older recovery image.
4. Choose filesystem and storage layout using requirements, not popularity. Confirm growth/shrink limits before allocating all space to one volume.
5. Reserve capacity for metadata, snapshots, checkpoints and temporary outputs. Validate independently in a future authorized lab; benchmark representative I/O only there.
6. Document backup and restore, monitoring counters, versioned dependencies and change approvals.

Example: an append-heavy dataset repository with large files, concurrent readers, predictable growth, RHEL 9 support and no shrink requirement can reasonably start with XFS. An environment needing offline shrink as a planned, supported operation may prefer ext4. A supported Btrfs deployment may be suitable when subvolume snapshots are a key requirement. These are candidates to validate, not universal performance rankings.

## 6. Logical Volume Manager (LVM)

### 6.1 PV, VG, LV and extents

LVM introduces logical block-device mapping between physical storage and a consumer. A **physical volume (PV)** is an admitted device prepared with LVM metadata (it may be a partition, entire block device or RAID-backed device). A **volume group (VG)** pools PV allocation space. A **logical volume (LV)** exposes a logical block address range that can contain a filesystem, swap area or another supported consumer. LVM divides ordinary PV allocation space into physical extents (PEs) and maps logical extents (LEs) according to the LV layout. Linux device-mapper realizes the mappings in the kernel. An extent is an LVM allocation unit, not a filesystem extent or RAID chunk. Extent size is VG-specific.

A linear LV may map consecutive logical extents onto different PVs, without copying them. A striped LV distributes I/O; an LVM RAID LV adds the configured protection. Do not infer RAID from the presence of LVM. Losing a PV may make part of a linear LV unavailable; if the filesystem spans that LV, the application can lose access to the whole filesystem. Merely placing two PVs in a VG does not mirror their data.

```text
Synthetic extent map (I), PE size 4 MiB
PV A: [PE0][PE1][PE2][PE3][PE4][PE5]
PV B: [PE0][PE1][PE2][PE3][PE4][PE5]
VG:   12 available extents initially
LV model (linear): LE0 -> A:PE0, LE1 -> A:PE1,
                   LE2 -> A:PE2, LE3 -> B:PE0
LV logs  (linear): LE0 -> B:PE1, LE1 -> B:PE2
Unassigned: A:PE3..5, B:PE3..5 (6 extents)
```

Each logical extent has one backing location in this linear model. RAID, thin and snapshot layouts have additional metadata and mappings. This model is deliberately small and not an executable LVM configuration.

### 6.2 Worked example 3 — thick volume capacity (I)

Assume PVs offer **allocatable** 10 GiB and 6 GiB after their metadata/alignment reservations; PE size 4 MiB. Treat all requested sizes as binary units and use ordinary linear thick LVs.

```text
PV A extents = 10 × 1024 / 4 = 2560
PV B extents =  6 × 1024 / 4 = 1536
VG extents = 4096; allocatable capacity = 16 GiB
Dataset LV (9 GiB)     = 2304 extents
Checkpoint LV (3 GiB)  =  768 extents
VG unassigned         = 1024 extents = 4 GiB
```

A request for another 5 MiB thick linear LV rounds up to two 4 MiB extents (8 MiB); remaining capacity is 4088 MiB. Actual allocation depends on available extent layout and policy. A free VG extent is not a free block within a filesystem. `df` of the dataset mount cannot report all unallocated VG space. Conversely a large filesystem free-space value cannot prove an underlying thin pool has enough capacity.

### 6.3 Thick versus thin and snapshots

A thick linear LV reserves its allocated extents even when its filesystem is empty. Thin provisioning can expose more virtual address space than the data pool currently provides; mappings allocate pool blocks as required. Metadata capacity is separate from data capacity. Both need alerts and a plan before exhaustion. Reclaiming physical capacity may depend on discard support through every layer, snapshots and sharing. Do not test exhaustion. The sum of virtual LV sizes is not physical capacity.

Worked example 4 (I): a 20 GiB thin data pool supports two virtual 15 GiB LVs. The virtual-size sum is 30 GiB; the ratio is 1.5. If measured pool data use is 16 GiB, then data utilization is 80% and 4 GiB remain in the simplified pool model. A projected additional 5 GiB of unique data exceeds that remaining space, irrespective of the apparent free space of the virtual filesystems. Check metadata utilization as well; this simple estimate ignores sharing, discard and allocation granularity.

Traditional thick LVM snapshots retain old chunks as an origin is modified. Their reserved change area can fill and invalidate the snapshot. Thin snapshots share blocks initially and rely on thin pool capacity/metadata. Btrfs snapshots operate at filesystem extent/subvolume level rather than on an LVM block range. All may depend on the same backing media. A point-in-time block image may be crash-consistent rather than application-consistent unless the workload is coordinated; a database checkpoint requires its own consistency protocol. None of these snapshots is automatically an independent backup.

### 6.4 Growth and reduction are different operations

For planning only: obtain verified provider capacity, identify the correct storage layer, decide whether the partition/PV needs growth, check VG capacity, allocate more LV capacity, extend the supported filesystem, and independently confirm both block and filesystem capacity and application function. Some combinations require downtime or extra steps; the precise sequence depends on layout. Shrinking is not growth in reverse without constraints. If a filesystem supports reduction, it must be reduced safely before truncating the supporting LV/device, with alignment and size bounds independently checked. An unsupported shrink request requires a migration/restore plan, not forced LV reduction. No executable mutation procedure is provided here.

## 7. RAID: layout, redundancy and failure tolerance

### 7.1 Concepts and scope

RAID combines member devices under a mapping policy. Striping distributes data chunks, mirroring stores duplicate copies, and parity stores recovery information derived from data. Chunk/stripe size and write patterns affect I/O. Hardware RAID performs mapping in a controller; Linux MD software RAID implements arrays in the kernel; LVM RAID uses device-mapper/RAID integration; provider-managed volumes may hide redundancy. Filesystem-native multi-device profiles are yet another design. Independent disks may still share a controller, power supply, host or availability zone. A redundant configuration should be evaluated across actual failure domains.

The table below uses **N equal-sized participating devices**, each of allocatable member capacity C; no hot spares, metadata or alignment overhead included. It models conventional block RAID and common paired-mirror RAID10, not every implementation. Minimum practical counts, exact layouts and feature support are implementation-specific (some Linux layouts permit unusual counts). Unequal-size handling differs; for conventional parity and mirror designs capacity is often constrained by the smallest eligible member. Check actual reported array size rather than assuming the formula always applies.

| Level | Conventional layout | Common minimum for this model | Approx. data capacity | Device-loss tolerance in a healthy synchronized array |
|---|---|---:|---:|---|
| RAID0 | Stripe, no redundancy | 2 | N × C | 0; any required member lost breaks array |
| RAID1 | Full mirror across members | 2 | C | N−1 if at least one complete healthy copy remains |
| RAID5 | Distributed single parity | 3 | (N−1) × C | Any one member |
| RAID6 | Distributed dual independent parity | 4 | (N−2) × C | Any two members, subject to recoverability |
| RAID10 | Stripes across two-way mirror pairs | 4, even N in this model | (N/2) × C | One guaranteed; multiple only if each required pair retains a healthy copy |

Some LVM RAID6 layouts have different documented minimum counts, and Linux MD RAID10 supports layouts other than simple pairs. The table is a conventional model; never use it as a device-creation contract. RAID5/6 failure tolerance assumes valid parity, sufficient readable surviving data and no other damage. A dirty degraded parity array can be unsafe to start; do not force it. A hot spare is standby capacity, not additional live data capacity or a guarantee against failure during rebuild.

### 7.2 Striping, mirroring and parity diagrams (I)

```text
RAID0, 2 members             RAID1, 2 members
Disk A      Disk B           Disk A      Disk B
 A0          A1               A0          A0
 A2          A3               A1          A1
 A4          A5               A2          A2
Stripe -> distinct data      Mirror -> same logical data

RAID5, 3 members: rotating single parity (simplified)
Disk A      Disk B      Disk C
 D0          D1          P0
 D2          P1          D3
 P2          D4          D5

RAID6, 4 members: two independent parity values (simplified)
Disk A      Disk B      Disk C      Disk D
 D0          D1          P0          Q0
 D2          P1          Q1          D3
 P2          Q2          D4          D5

Conventional RAID10, 4 members
     Mirror pair 1       Mirror pair 2
       A     B             C     D
       D0    D0            D1    D1
       D2    D2            D3    D3
       \______ stripe across mirror pairs ______/
```

RAID5 parity concept: with data bytes `0xAC` and `0x5A`, bitwise XOR gives `0xF6`. If the first byte is missing, `0xF6 XOR 0x5A = 0xAC` reconstructs it. Missing parity can be recomputed if both data bytes remain. With two missing bytes this single equation is insufficient. RAID6 uses a second independent coding relationship (not simply an extra copy of XOR parity). Actual RAID operates on chunks/stripes and metadata, not isolated bytes. This model demonstrates one missing operand, not actual recovery of corrupted disks.

### 7.3 Worked examples 5–7 — capacities and failure patterns (I)

Two 10 GiB devices:

- RAID0: 2 × 10 = 20 GiB pre-overhead capacity; no member failure tolerated.
- RAID1: 10 GiB pre-overhead capacity; two copies, one member failure tolerated.

Four 10 GiB devices (40 GiB raw):

| Layout | Approx. data GiB | Efficiency | Guaranteed member failures tolerated under model assumptions |
|---|---:|---:|---:|
| RAID0 | 40 | 100% | 0 |
| RAID1 (four-way) | 10 | 25% | 3 |
| RAID5 | 30 | 75% | 1 |
| RAID6 | 20 | 50% | 2 |
| RAID10 (two pairs) | 20 | 50% | 1 |

Efficiency = data capacity / total participating raw capacity. RAID10 pair A/B and C/D: failures A+C leave B+D, so both pairs survive; failures A+B eliminate the first pair, so the array cannot reconstruct that pair's data. With four members there are six distinct two-failure combinations; four leave one member per pair, two destroy a pair. These counts are combinatorial, not a real-world probability or reliability estimate. Failures can be correlated.

### 7.4 Performance and operational trade-offs

Striping can improve throughput under parallel workloads but adds dependence on all required members. Mirroring can permit read balancing, but writes must maintain multiple copies; observed latency depends on policy/device timing. Partial-stripe parity updates may require old data/parity reads and additional writes (classic read-modify-write); full-stripe writes and caches can change the cost. RAID6 computes and stores additional parity. RAID10 may suit write-intensive workloads requiring redundancy but uses more raw capacity than single parity. These are mechanisms, not benchmark results. Device queueing, controller, chunk size, sync behavior, cache, alignment, workload and degraded state all matter.

A rebuild consumes I/O and may expose latent faults or overload workloads; an array running degraded has reduced protection. Monitor member health, synchronization state and rebuild progress using supported tooling. Do not simulate failure by detaching real disks or marking members failed. If degradation is observed, preserve evidence, verify independent backups and escalate to the storage owner. Do not restart/assemble/repair a dirty degraded array as an experiment.

## 8. Redundancy, backup and resilience design

RAID can improve availability for specified member failures; it does not preserve earlier versions after accidental deletion, ransomware, application corruption or destructive administrative operations. Mirroring replicates the bad write just as it replicates the good write. Snapshots can speed local rollback but may share the same storage, credentials and administrative failure domain. Synchronization can propagate deletions. Independently recoverable backup versions with verified content and restoration procedures are required. Use retention and access controls aligned with threat and compliance requirements; separate failure domains and preferably protect at least one recovery copy against modification. The full procedure belongs to [Lesson 38 — backup, rotation, restore and verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md).

Consider a training system with immutable dataset versions and mutable model checkpoints. Re-downloadable cache can use cheaper/rebuildable storage when the time and egress cost are acceptable. The authoritative data and checkpoints have separate RPO/RTO requirements. Choose the appropriate redundancy layout and filesystem, limit write access, alert on filesystem bytes and inodes, VG/pool capacity and array health, verify mount readiness before jobs, and keep independent versioned copies. Use checksums/manifests and application-level load tests after restoration. A filesystem repair cannot reconstruct a deleted model version without a valid recovery source.

## 9. Guided practical investigation — observation and simulation only

**Admission:** GNU/Linux with Bash, util-linux `lsblk` supporting `--properties-by`, `findmnt`, GNU `df` and `id`. Use an authorized ordinary-user local shell with an accessible, owned home directory; no privileged container or production host. The exercise writes no files and uses no device operands. If a required tool/option is missing, stop the observation part and complete the paper model. No installation or elevation. In the following seven checkpoints, execute each complete Bash block independently, in order. Checkpoint 1 must pass in the same authorized session before running checkpoints 2–3. If the admission gate fails, skip those observations and use only the synthetic exercises. `set -e`/`pipefail` are scoped to subshells; assertions that fail terminate that block. Status 0 and PASS mean only the local checks passed. Record output after sanitization. Do not share unredacted real identifiers.

### Checkpoint 1 — establish ordinary identity and tools (R)

Predict tool availability. The gate checks effective UID and permitted/effective capabilities of the actual Bash process. It does not by itself certify environment authorization; obtain that first.

```bash
(
set -euo pipefail
export LC_ALL=C
[[ $(id -u) != 0 ]]
for tool in lsblk findmnt df id; do command -v "$tool" >/dev/null; done
while read -r key value rest; do
  case "$key" in
    CapPrm:) [[ $value =~ ^0+$ ]]; prm=ok ;;
    CapEff:) [[ $value =~ ^0+$ ]]; eff=ok ;;
  esac
done < "/proc/$BASHPID/status"
[[ ${prm:-} == ok && ${eff:-} == ok ]]
lsblk --version
findmnt --version
for tool in pvs vgs lvs mdadm fdisk sfdisk; do
  if command -v "$tool" >/dev/null; then
    printf '%s: available (not executed)\n' "$tool"
  else
    printf '%s: unavailable; live observation P\n' "$tool"
  fi
done
printf 'PASS 1: identity and availability\n'
)
```

Expected D/I: non-root, zero capability sets, version output, availability rows. A missing optional tool is not a claim of absent LVM/RAID. A failed gate means no live observation; do not try to bypass it.

### Checkpoint 2 — observe device geometry without signature probing (R)

Use only approved inventory scope. `--properties-by none` disables property gathering methods such as blkid probing in supporting util-linux releases; the command still reads kernel/device inventory information. Explicit list columns avoid dependency on version-varying default presentation. No named devices, UUIDs or paths are requested. A repeated row is not proof of a second independent physical device.

```bash
(
set -euo pipefail
export LC_ALL=C
[[ $(id -u) != 0 ]]
lsblk --properties-by none -b -n -l -o TYPE,SIZE,LOG-SEC,PHY-SEC
printf 'PASS 2: visible topology fields retrieved (may be empty)\n'
)
```

`-b` displays bytes, `-n` suppresses headings, `-l` uses list format (do not combine with `-r` on versions treating them as mutually exclusive), `-o` selects columns. `LOG-SEC` and `PHY-SEC` are reported sector sizes. No row, missing value or denied command is unknown/limited visibility, not proof no physical disks exist. Do not add `-f` or direct device probing to fill gaps. For a conceptual tree, use the following approved scoped example only after reviewing potential identifier disclosure: `lsblk --properties-by none -o NAME,TYPE,SIZE` (D; not required here). Explain the TYPE values (`disk`, `part`, `lvm`, `raid1`, etc.) if present; absence is inconclusive. Do not publish actual NAME output.

### Checkpoint 3 — correlate filesystem scope, not underlying disks (R)

The authorized home directory is merely the observation path. No paths are printed by these selected columns. Use the preceding lessons' distinction between containing mount and exact mount point.

```bash
(
set -euo pipefail
export LC_ALL=C
[[ $(id -u) != 0 && -d $HOME && -O $HOME ]]
cd -- "$HOME"
kind=$(findmnt -nr -o FSTYPE --target .)
[[ -n $kind ]]
printf 'Containing filesystem type: %s\n' "$kind"
df -B1 --output=size,used,avail,pcent .
if [[ -r /proc/mdstat ]]; then
  printf 'mdstat readable; contents not collected in this exercise\n'
else
  printf 'mdstat unavailable/inaccessible; array state unknown\n'
fi
printf 'PASS 3: containing filesystem observed\n'
)
```

Expected D/I: filesystem type and capacity in byte-sized display units; values vary. The mount may be overlay, network, ext4, XFS or another filesystem. These figures cannot be added to device sizes. Do not infer which listed device backs overlay, or infer array health from the absence of `/proc/mdstat`. For an authorized real array, use an appropriate reporting workflow in §10.

### Checkpoint 4 — partition arithmetic (S)

No image or partition is created. Bash arithmetic on a typical 64-bit GNU/Linux shell uses fixed-width signed integers; limit these examples to the small fixed inputs. Verify expected values before running.

```bash
(
set -euo pipefail
first=2048 last=2099199 logical=512 physical=4096
sectors=$((last-first+1))
start=$((first*logical))
length=$((sectors*logical))
[[ $sectors == 2097152 && $start == 1048576 && $length == 1073741824 ]]
[[ $((start % physical)) == 0 ]]
[[ $(((1<<32)*512)) == 2199023255552 ]]
[[ $(((1<<32)*4096)) == 17592186044416 ]]
printf 'S: sectors=%s start_bytes=%s length_bytes=%s aligned=yes\n' "$sectors" "$start" "$length"
printf 'PASS 4: partition arithmetic\n'
)
```

### Checkpoint 5 — allocate synthetic extents and test headroom (S)

Predict both available VG extents and actual rounding of the small request. Reject requests larger than remaining capacity in the model; never map them to live commands.

```bash
(
set -euo pipefail
pe=4 # MiB per extent
pv_a=$((10*1024/pe)); pv_b=$((6*1024/pe))
vg=$((pv_a+pv_b)); dataset=$((9*1024/pe)); checkpoints=$((3*1024/pe))
free=$((vg-dataset-checkpoints))
[[ $vg == 4096 && $free == 1024 ]]
request=5
rounded=$(((request+pe-1)/pe))
[[ $rounded == 2 && $rounded -le $free ]]
remaining=$(((free-rounded)*pe))
[[ $remaining == 4088 ]]
[[ $((5*1024/pe)) -gt $free ]]
# Simplified thin-pool projection: GiB of unique data, no real allocation.
pool=20; used=16; new=5
[[ $((100*used/pool)) == 80 && $new -gt $((pool-used)) ]]
printf 'S: VG=%s extents free=%s rounded_request=%s extents remaining=%s MiB\n' "$vg" "$free" "$rounded" "$remaining"
printf 'S: thin pool projected request exceeds remaining capacity\n'
printf 'PASS 5: extent and thin-pool reasoning\n'
)
```

### Checkpoint 6 — compare conventional RAID capacities (S)

Use equal-size member units in GiB and no metadata overhead. These arithmetic results are not live array statistics. Keep spares out of the participating count.

```bash
(
set -euo pipefail
c=10 n=2
[[ $((n*c)) == 20 && $c == 10 ]]
printf 'S: two members RAID0=%s RAID1=%s GiB\n' "$((n*c))" "$c"
n=4
r0=$((n*c)); r1=$c; r5=$(((n-1)*c)); r6=$(((n-2)*c)); r10=$((n*c/2))
[[ $r0 == 40 && $r1 == 10 && $r5 == 30 && $r6 == 20 && $r10 == 20 ]]
printf 'S: four members RAID0=%s RAID1=%s RAID5=%s RAID6=%s RAID10=%s GiB\n' "$r0" "$r1" "$r5" "$r6" "$r10"
printf 'PASS 6: conventional RAID capacity\n'
)
```

### Checkpoint 7 — parity and paired-mirror failure enumeration (S)

Predict XOR recovery and whether each two-failure combination destroys a pair. Members 0/1 are pair A, 2/3 pair B. The program only manipulates numbers; it does not fail any real disk.

```bash
(
set -euo pipefail
a=$((0xAC)); b=$((0x5A)); parity=$((a^b))
[[ $parity == $((0xF6)) && $((parity^b)) == "$a" && $((parity^a)) == "$b" ]]
printf 'S: parity=0x%02X recovered=0x%02X\n' "$parity" "$((parity^b))"
survive=0; fail=0
for ((i=0;i<4;i++)); do
  for ((j=i+1;j<4;j++)); do
    if ((i/2 == j/2)); then
      fail=$((fail+1)); outcome='pair lost'
    else
      survive=$((survive+1)); outcome='both pairs retain member'
    fi
    printf 'S: member %s and %s -> %s\n' "$i" "$j" "$outcome"
  done
done
[[ $survive == 4 && $fail == 2 ]]
printf 'PASS 7: XOR recovery; two-failure combinations survive=%s fail=%s\n' "$survive" "$fail"
)
```

**Cleanup and recovery:** the seven blocks use subshell-local variables, read-only observations and stdout. No laboratory file, device image, mount or storage state is created. Do not run any cleanup/delete command on the filesystem. If a block fails, record status and diagnostic; do not assume later checkpoints have passed. The simulation exercises can be completed on paper if observation is blocked. If you redirected output by choice, keep it private and retain/delete only your own explicitly identified report according to policy.

## 10. Optional supervised pre-existing storage inventory (R within V admission)

This extension is for a disposable guest whose instructor has already provisioned approved scratch storage. It is not a prerequisite for running the arithmetic exercises. Do not create an array or volume to satisfy it. A full VM with independently identified guest disks, no host shares/passthrough, verified recovery and explicit read authorization is required. Use the installed manuals, compare tool support, and have the instructor restrict reporting to the approved devices/volume groups. If absent, mark P. Do not broaden scope or escalate after failure. Do not change LVM discovery filters, activate LVs, assemble arrays, trigger rescan or change runtime policy.

| Tool/form (D; only after admission) | What it reports | Important limits |
|---|---|---|
| `pvs --readonly` | Physical volumes and VG membership | Metadata visibility and permissions; scope device discovery with approved options/operands |
| `vgs --readonly` | VG size, free capacity and associated counts | Free VG space is not filesystem free space |
| `lvs --readonly` | LV metadata, size and layout-related attributes | Read-only metadata mode does not communicate with kernel device-mapper and cannot establish active use |
| `lsblk --properties-by none -o NAME,TYPE,SIZE,MAJ:MIN` | Visible block mapping | Redact identifiers; verify namespace and tool compatibility |
| `cat /proc/mdstat` | MD array summary if exposed | Does not describe all hardware/provider RAID; absent/empty is not universal absence |
| `mdadm --detail ARRAY` | Details of one identified active MD array | ARRAY is a placeholder, not literal; instructor supplies exact approved existing device; no create/assemble/manage actions |

`--readonly` for LVM reporting is a special metadata-inspection mode that avoids ordinary locking/device-mapper interaction; it is not an underlying write blocker or a guarantee of a consistent concurrent snapshot. Instructor should choose an appropriate admitted inactive/stable scratch context, verify local reporting options and scope before running; if reporting would inspect unapproved devices, skip. Use `pvs`, `vgs`, `lvs` only where installed and authorized; no package changes. For optional columns consult local help (`-o help` on the appropriate reporting utility) under the same scope gate. For live utilization (e.g., active thin-pool `Data%`/`Meta%`), use the storage owner's authorized monitoring evidence; do not treat read-only metadata mode as confirmation of current kernel state.

Optional evidence checklist (P until executed): (1) exact authorized device identities and guest admission; (2) PV capacity and membership; (3) VG size/free vs allocated; (4) LV size and layout including thick/thin; (5) mapping and mount reconciliation; (6) existing array level/member count/health where present; (7) documented unknowns and no intentional state change. Record nonzero status and unavailable/denied fields without inventing rows. No recovery action is performed; an incident is escalated instead. No fixtures need cleaning up because nothing is provisioned by this exercise. Live configuration remains in Lesson 44.

## 11. Troubleshooting, engineering scenarios and compatibility

| Symptom | Hypotheses and safe next evidence | Incorrect shortcut |
|---|---|---|
| Device grows but `df` does not | Verify path mount, device and partition size, VG/PV/LV allocation and filesystem support in order | Assume expansion propagated automatically |
| VG free space but dataset filesystem nearly full | Confirm correct LV and filesystem, supported growth path and approved change | Format/recreate the device |
| Filesystem free space but writes fail | Inspect pool data/metadata, quota/inodes, mount options, permissions, application error and provider limit | Force more allocation, bypass policy |
| Expected partition not visible | Check inventory permissions, guest visibility, supported reporting, recorded topology | Guess device names or rescan/partition immediately |
| XFS volume needs to be smaller | Verify documented version support; plan migration and tested restore | Shrink underlying LV first |
| LVM reporting empty | Utility absence, restricted discovery, denied or inactive metadata, missing device | Conclude LVM cannot exist |
| RAID degraded | Preserve health/monitoring evidence, check backup recovery, coordinate with owner | Force assembly, fail another member or start arbitrary repair |
| Snapshot nearing full | Confirm snapshot type, data/metadata accounting and recovery policy | Assume it is an unlimited backup |
| Unexpected `df`/`du` mismatch | Reuse Lesson 13, consider sparse/shared extents, inaccessible entries, snapshots, open-unlinked files | Delete unknown files to free space |

**Compatibility:** native Linux and a full VM with separate scratch devices can offer real block topology when authorized. WSL may expose virtual disks and Windows-mounted filesystems with different semantics; do not attach or edit a Windows disk in this lesson. Containers typically share the host kernel and can show restricted/mismatched device and mount views; do not grant additional capabilities or mount host devices. Cloud volumes may expose provider-defined size, latency, redundancy and expansion policies; verify service documentation and cost before changing them. Remote filesystems expose server-side semantics and may not correspond to local devices. Tools and features depend on distribution packages, kernel configuration, driver and filesystem feature compatibility. The fact that a filesystem is technically supported by a driver does not mean a vendor supports it for a particular workload.

### 11.1 Engineering design case (worked example 8, I)

A model repository requires 12 GiB currently and projects 4 GiB of new checkpoints before retention. An additional 2 GiB is needed for temporary output; total planned payload is 18 GiB. A two-member RAID1 of 10 GiB drives is inadequate even before metadata. Four equal 10 GiB drives in conventional RAID10 or RAID6 offer about 20 GiB before overhead, leaving only 2 GiB nominal headroom; this is not automatically adequate after filesystem overhead, growth uncertainty and reserve. Four-member RAID5 offers about 30 GiB but guarantees only one member failure tolerance in the model and introduces parity/rebuild trade-offs. For a workload requiring any two member failures tolerated, conventional RAID6 is the applicable candidate among those examples, but the capacity plan should be increased and validated rather than operating with a tiny margin. Independent backups must still meet RPO/RTO.

If a 20% free-space target is adopted as a proposed planning constraint, a simple lower bound on usable filesystem capacity is 18 / 0.8 = 22.5 GiB, before other uncertainty. This is a planning target, not a universal safe threshold. Check the actual formatted usable capacity, thin provisioning behavior, recovery overhead and application retention. Estimate cost as provisioned media/pool capacity, replication overhead, backup retention, performance tier and restore/egress cost. Do not compare architectures only by nominal disk price.

**Role application:** software/backend engineers need reliable persistence and migrations; data engineers need throughput, dataset versioning and recoverability; SREs/platform engineers monitor capacity and degraded arrays and plan changes; MLOps and AI infrastructure engineers must distinguish re-downloadable caches from authoritative model artifacts, prevent jobs falling back to the root filesystem and verify checkpoint durability. The detailed implementation belongs to later labs and discipline modules.

## 12. Independent practice, evidence and mastery

Attempt these tasks without copying the worked solutions. Use paper first, then the safe observation patterns from §9. Do not perform actual storage modification. For each task, explain the mechanism and identify assumptions.

1. Draw direct partition, linear LVM and RAID-backed LVM stacks. Label where UUID, PARTUUID, VG free space and mount point belong.
2. Compare MBR and GPT in your own words, including primary slots, protective MBR and why GPT backup metadata is not a data backup.
3. A synthetic partition starts at LBA 4096 and ends at 1,052,671 with 512-byte sectors. Calculate inclusive sector count, length in MiB and whether the start aligns to 4 KiB. Repeat length for 4096-byte logical sectors.
4. Explain why a 64 GiB virtual disk may not represent 64 GiB of dedicated physical storage or an independent failure domain.
5. Choose ext4, XFS or Btrfs for two contrasting workloads: one needing a supported offline shrink; one emphasizing supported subvolume snapshots. State distribution and recovery constraints. Do not claim universal performance superiority.
6. A VG has 24 GiB of allocatable space and 8 MiB extents. Two thick linear LVs use 7 GiB and 9 GiB. Calculate free extents and the allocated size of a 17 MiB request.
7. Explain why a linear LV spanning two PVs is not a mirror; draw a possible mapping and identify the consequence of losing one PV.
8. A 32 GiB thin data pool reports 75% data use. Virtual LV sizes sum to 60 GiB. Estimate remaining data capacity and explain why metadata and snapshots must be considered before accepting a further write projection.
9. Compare RAID0/1/5/6/10 for six equal 8 GiB members (RAID10 as three two-way pairs). Calculate efficiency and model failure tolerance; explain how spares or unequal sizes would change assumptions.
10. For RAID10 pairs A/B, C/D, E/F, classify failures A+C+E versus A+B. Explain why a count of failed disks alone is inadequate.
11. Demonstrate a different one-byte XOR parity example on paper. Explain why one parity value cannot in general reconstruct two unknown bytes and why dual parity is not two copies of the same XOR.
12. Produce a sanitized inventory report using §9. If optional tools or device nodes are absent, mark unknown and explain why no conclusion about physical backing or RAID health follows. Compare your own observations against the model.
13. Propose a storage layout for a 30 GiB dataset plus 12 GiB checkpoint budget, 6 GiB temporary workspace and 25% free-space target. Specify growth path, filesystem selection, redundancy/failure domain, capacity calculations, monitoring and independent recovery. Include a stop/escalation rule and explain what evidence is needed before a future change.

### 12.1 Evidence submission template

```text
Environment and date:
Authorization and scope:
Tool/version and capability admission:
Evidence class (D/I/S/E/P):
Layer diagram with sanitized identities:
Prediction and calculation (units and assumptions):
Exact read-only command or model:
Exit status / actual result (redacted):
Comparison, uncertainty, corrective action:
Device capacity / partition ranges / FS capacity:
PV/VG/LV and RAID observations (or explicit P/unknown):
Filesystem support decision and source release:
Failure tolerance and independent recovery plan:
No modification confirmation / cleanup status:
```

### 12.2 Mastery gate (proposed, 20 points)

| Criterion | Points | Evidence |
|---|---:|---|
| Layer separation, architecture and identifier reasoning | 4 | Independent diagram and oral explanation |
| Partition math, MBR/GPT and alignment | 3 | Correct units, inclusive boundaries and compatibility |
| Filesystem selection and growth/recovery constraints | 3 | Documented release-aware comparison |
| LVM extent and provisioning reasoning | 3 | Correct accounting and missing-layer diagnosis |
| RAID capacity and failure reasoning | 4 | Calculations and pattern-based tolerance |
| Safe inventory, uncertainty, backup and recovery | 3 | Actual admitted evidence or mentor-approved alternative, independent recovery plan |

Suggested pass: at least 16/20 plus all safety-critical requirements: distinguish RAID from backup; no prohibited mutation; identify authorization/identity uncertainty; understand XFS shrink limitation within the selected support matrix; distinguish simulated from live evidence. A missing live tool does not imply a failed concept, but does leave the corresponding live evidence P. Mentor must approve an equivalent safe assessment or defer the live gate; never mark it executed. Explain the whole stack without notes and defend the architecture against a changed workload. This is foundational readiness, not production storage certification.

### 12.3 Curriculum handoff

Next: [Lesson 17 — filesystem checks and offline recovery awareness](17-filesystem-checks-fsck-and-offline-recovery-awareness.md). Then [Lesson 18 — sync, buffered writes and data durability](18-sync-buffered-writes-and-data-durability.md). Carry forward your layer diagram, failure reasoning, sanitized capacity/inventory report and recovery requirements. For implementation use [Lesson 44](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) only after the later prerequisites and lab admission are satisfied. Reuse the recovery procedure from Lesson 38 and [Lab 03 — capacity and inode diagnosis](../Labs/03-disk-capacity-and-inode-diagnosis.md) when those artifacts are available. Do not execute the next scheduled lesson until directed.
