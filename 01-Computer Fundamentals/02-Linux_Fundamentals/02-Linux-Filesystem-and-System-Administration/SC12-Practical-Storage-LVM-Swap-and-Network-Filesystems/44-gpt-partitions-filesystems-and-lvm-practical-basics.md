# 44 — GPT Partitions, Filesystems and LVM: Practical Basics

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/`  
**Scheduled lesson:** 48/70; original file number: 44  
**Level:** Beginner to practical intermediate, with advanced operational awareness  
**Suggested effort:** 5–7 hours of study and independent practice, plus a separately supervised guest session.

> **Non-negotiable safety boundary:** Read-only observation and regular-file simulations are the only exercises to execute on an ordinary workstation. All partition creation, filesystem formatting, LVM metadata changes, mounting of newly created lab storage, and resizing require an explicitly authorized disposable virtual machine with a separately attached disposable virtual disk, no physical-disk passthrough, no host shares, a verified recovery path and instructor/second-person approval. Do not perform these operations on the primary computer, WSL, a container, a cloud production instance or a disk containing valuable data. A device name, empty mountpoint column, root privilege or successful command is never authorization. This lesson deliberately does not provide a copy-paste destructive command sequence with generic device paths.

## 1. Purpose, prerequisites and learning objectives

A Linux application stores files through a filesystem, but the filesystem requires a backing storage mechanism. In many servers that backing storage is a logical volume rather than a partition directly. An engineer who cannot distinguish these layers can accidentally erase a system disk, create the wrong filesystem, or incorrectly conclude that expanding a disk has expanded the space available to applications. This lesson moves from awareness to a controlled implementation plan and measured verification.

### 1.1 Reuse earlier material

| Prerequisite | Knowledge you should be able to explain before continuing |
|---|---|
| [14 — Storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Device topology, filesystem signatures, mounted sources, disk versus partition |
| [15 — Mounting and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Mountpoint, temporary mount versus persistent configuration |
| [16 — Storage architecture awareness](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | Partition, filesystem, RAID and logical volume distinctions |
| [17 — Filesystem recovery](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | Why a filesystem check is not an arbitrary repair operation |
| [38 — Backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Independent verified recovery, retention and restore evidence |
| [10 — Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Explicit authorization and privileged execution |

Also recall Stage 0 storage-device, byte-unit, operating-system and persistence concepts. If you cannot distinguish an inode from a disk sector, or explain why a mount changes the visible directory tree, revise the prerequisites. Do not proceed to an administrative operation merely because you can recognize the command names.

### 1.2 Learning outcomes

By the end, independently draw a GPT disk layout; identify a storage target using more than its transient name; explain partition alignment, filesystem metadata and identifier namespaces; model PV, VG, LV and extent allocation; calculate headroom; distinguish a larger device from a larger filesystem; develop a supervised creation, mount, marker-verification and cleanup plan; and defend stop conditions for uncertain targets or incomplete evidence. The live practical outcome requires actual supervised isolated-device evidence. A passed simulation is useful preparation, not a substitute.

### 1.3 Learning and evidence conventions

Predict → observe → compare → investigate → document → clean up. In this file, **D** denotes documented behavior, **I** illustrative numbers or outputs, **S** simulation, **E** actual observed execution, and **P** pending verification. All sample layouts, serials, UUIDs and capacities below are fictional unless the learner explicitly records observations. Do not paste a fictional identifier into a privileged command. Shell blocks marked executable are observation-only or operate on private regular text files. Administrative tool names in tables are study references, not executable commands. R = read-only observation; F = private fixture change; H = high-impact administrative operation, prohibited on ordinary systems; V = this lesson’s explicitly approved disposable-guest subset of H. Unapproved H operations and high-impact procedures outside the guest runbook remain prohibited.

## 2. From storage device to an application file

### 2.1 The layers

A block device exposes addressable logical blocks to the operating system. The disk might be a physical drive, a virtual disk supplied by a hypervisor, or a network-backed volume exposed as a device. A partition describes an interval of blocks on that device. A filesystem defines how bytes in a region become named files and directories. LVM adds a mapping layer so logical volumes can be allocated from a pool rather than each filesystem needing a dedicated physical partition.

```text
Application: reads /mnt/lesson44/marker.txt
                       |
VFS and mounted ext4 filesystem (files, inodes, blocks)
                       |
Logical volume: lesson44-data (virtual block device)
                       |
Device mapper: logical extent -> physical extent
                       |
Volume group: lesson44-vg (pool of extents)
                       |
Physical volume: initialized scratch partition
                       |
GPT partition: selected region of virtual disk
                       |
Dedicated disposable virtual disk -> hypervisor backing storage
```

The VG is a management abstraction, not a filesystem or a separate filesystem mount. The kernel device-mapper target provides the block mapping; LVM user-space tools manage the metadata and activate the device mappings. A VG groups PVs. A linear LV maps regions of its logical address space to allocated extents on the PVs; the extents need not all be adjacent or reside on one PV. An LV can hold a filesystem, swap or application-managed raw data. Here it holds exactly one new filesystem. The partition containing the PV is not formatted as ext4. Doing so would overwrite part of the LVM structures. The whole disk is not the LV either. One must know which layer a tool addresses.

Without LVM, a simpler arrangement is disk → GPT partition → filesystem → mount. A whole-disk filesystem is also technically possible for some uses, but not the selected design here. The difference is an architectural decision; more layers are not inherently safer or faster. LVM improves allocation flexibility at the cost of additional mapping, metadata, recovery and operational dependencies. It does not automatically mirror data, create backups, encrypt contents or make a service highly available. RAID, encryption and snapshot mechanisms have distinct responsibilities; see the prerequisite storage architecture and [41 — Encryption awareness](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md).

### 2.2 Device names and identities

Linux commonly represents SATA/SCSI devices with names like sda, virtio disks with names like vda, and NVMe devices with namespace names like nvme0n1. A partition may append a number or use a `p` separator. These are naming examples, not target choices. Discovery order, controller changes, reattachment or a reboot can change names. A `/dev/dm-N` number can also vary when mappings are activated. Prefer confirmed relationships and stable identity evidence, including `/dev/disk/by-id` where present, and LVM reports. A stable link is still not proof of permission to modify. Virtual disk serials may be missing or duplicated; compare the hypervisor's recorded attachment and guest topology, and stop on ambiguity.

| Identity | Layer | Purpose and limitation |
|---|---|---|
| Device serial / WWN | Device | Match attachment; may be absent, virtualized or duplicated |
| Major:minor | Kernel device | Current kernel identity; not persistent across all boots |
| GPT disk GUID / PTUUID | Partition table | Identifies table/disk, may be copied by cloning |
| GPT partition type GUID | Partition entry | Describes intended content type, not a filesystem or proof of actual contents |
| GPT unique partition GUID / PARTUUID | Partition entry | Identifies one partition; cloning may duplicate it |
| PARTLABEL | GPT partition | Human-readable partition name; not unique |
| PV UUID | LVM PV | LVM metadata identity; not filesystem UUID |
| VG / LV UUID and name | LVM | Pool and logical device identity; names may collide across VGs or clones |
| Filesystem UUID | Filesystem superblock/metadata | Identifies filesystem; duplicated by block-level cloning |
| Filesystem LABEL | Filesystem | Friendly name with filesystem-specific restrictions; can collide |
| Mountpoint | VFS namespace | Location where filesystem is attached; not a device identity |

Changing a partition name is not changing a filesystem label. A GPT Linux LVM type entry is descriptive; LVM initialization is a separate operation. `blkid` can report partition-table identifiers and signatures, including filesystem or LVM member types; not every device has every identifier. Do not equate a missing value with absence of valuable data. A cloned disk may contain several duplicate identifiers simultaneously. Persistent UUID mounts and clone collision handling are developed in [45 — Swap and persistent UUID mounts](45-swap-configuration-and-persistent-uuid-based-mounts.md); do not edit fstab in this lesson.

### 2.3 I/O and capacity are different questions

An application write is normally buffered by the filesystem and kernel before eventually reaching device-mapper and the underlying block device. Filesystem metadata, data layout, cache, journal, queueing and storage latency all influence observed performance. The nominal capacity of a block device does not tell you its throughput, durability or free space. Sparse virtual disks can advertise 2 GiB of virtual capacity while the backing file consumes less, yet later writes may allocate more host storage. A guest with free blocks can still fail if the hypervisor's backing datastore fills. Budget for both layers; do not test by filling a disk.

## 3. GPT partition-table fundamentals

### 3.1 What GPT stores

GUID Partition Table (GPT) is a standardized layout for describing partitions. Its entries carry starting and ending logical block addresses, a type GUID, a unique partition GUID, attributes and a partition name. The table is not a filesystem and does not create file directories or file permissions. The protective MBR discourages legacy MBR-only software from treating a GPT disk as unallocated. GPT includes a primary header and entry array near the beginning of the disk and backup structures near the end. Header and partition-entry-array CRCs provide error detection, not cryptographic authentication or data redundancy for the partition contents.

```text
LBA 0          protective MBR
LBA 1          primary GPT header
LBA 2 ...      primary partition-entry array (size from header)
first usable   |
               | alignment gap, partition intervals, free intervals
last usable    |
...            backup partition-entry array
last LBA       backup GPT header
```

The exact boundaries follow the header and disk logical sector size. The common example below uses 128 entries of 128 bytes, which occupies 16 KiB, or 32 sectors of 512 bytes. Other layouts are possible. Never use the illustrative numbers to override what a verified tool reports. GPT uses 64-bit LBA fields, avoiding the familiar approximate 2 TiB addressing boundary of conventional MBR with 512-byte logical sectors. MBR has four primary entry slots with extended-partition arrangements possible; GPT does not rely on that convention. GPT is not synonymous with UEFI booting: it can be used on data disks regardless of how the operating system boots. An EFI System Partition is for firmware/boot use, not required for this dedicated data-disk exercise.

### 3.2 Sector geometry and alignment

A logical sector is the addressable unit reported by the block device. A physical sector describes underlying storage geometry exposed by the device. They need not match. A 512e device presents 512-byte logical sectors while having larger physical sectors; a 4Kn device presents 4096-byte logical sectors. Modern tools typically align partitions to an appropriate boundary based on topology, often 1 MiB. Misalignment can cause extra physical I/O, especially on some devices, but 1 MiB alignment alone does not guarantee optimal performance for every RAID stripe, storage array or virtual disk. Check topology instead of applying a universal magic number.

For a partition with inclusive start `a` and end `b`, sector count = `b - a + 1`. Multiply by logical-sector bytes to get byte length. The end-exclusive boundary is `b + 1`. When discussing 1 MiB alignment, it is the byte offset of the start and, for the teaching model, the end-exclusive boundary that should be divisible by 1,048,576. If a tool displays sizes rounded to GiB, do not infer exact sector counts from that display.

### 3.3 Worked GPT layout (I)

Suppose a 2 GiB disk, with 512-byte logical sectors and the conventional entry-array geometry above. Use exact binary units: 1 MiB = 1,048,576 B; 1 GiB = 1,073,741,824 B.

| Quantity | Calculation | Value |
|---|---|---:|
| Disk size | 2 × 1,073,741,824 | 2,147,483,648 B |
| Sector count | 2,147,483,648 / 512 | 4,194,304 |
| Last disk LBA | sector count − 1 | 4,194,303 |
| Entry-array sectors | 128 × 128 / 512 | 32 |
| First usable LBA in model | 2 + 32 | 34 |
| Last usable LBA in model | last disk LBA − 33 | 4,194,270 |
| Aligned start | 1 MiB / 512 | 2,048 |
| Aligned end-exclusive | chosen boundary | 4,192,256 |
| Inclusive end | boundary − 1 | 4,192,255 |
| Partition length | 4,192,255 − 2,048 + 1 | 4,190,208 sectors |
| Partition bytes | 4,190,208 × 512 | 2,145,386,496 B = 2,046 MiB |

The deliberately unused 1 MiB at each outer edge includes GPT structures and alignment slack. It is not a claim that GPT itself always consumes 2 MiB. In an actual tool, the displayed first and last usable LBA, logical-sector bytes and partition start/end are the independent evidence. If the disk is expanded, its backup GPT structures may no longer be at the current final LBA; resolve such warnings in a separately authorized plan, not by blindly accepting a repair prompt. If GPT primary data is damaged, its backup can help reconstruct metadata, but it cannot recover overwritten filesystem bytes.

### 3.4 Partition creation versus filesystem creation

Creating a partition edits the disk's partition metadata. It may make old data inaccessible or allow future operations to overwrite it. Formatting initializes filesystem structures on the selected backing device; this is not merely assigning a name. `mkfs` dispatches to filesystem-specific creation tools; the selected type determines the layout. Neither operation should be treated as reversible merely because some recovery tools exist. A new filesystem may leave old data remnants in uninitialized regions, so formatting is not secure erasure. Conversely, even a quick format can irreversibly destroy critical metadata. Do not use a format operation as a diagnosis for a filesystem that failed to mount.

## 4. Device inventory, identity and change authorization

### 4.1 Observation commands (R)

| Tool and read-only form | Question answered | Caveat |
|---|---|---|
| `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS` | What topology and mountpoints are visible? | An empty FSTYPE or MOUNTPOINTS is not a blank/unused proof |
| `lsblk -b -o NAME,TYPE,SIZE,PKNAME,LOG-SEC,PHY-SEC` | Exact byte size, parent and geometry | Multiple device-mapper dependencies may need graph interpretation |
| `lsblk -o NAME,TYPE,MODEL,SERIAL,WWN,MAJ:MIN` | Attachment identity evidence | Missing serial or duplicate identity requires escalation |
| `lsblk -f` | Filesystem and LVM-member information | Data may depend on udev availability or privileges |
| `findmnt --target /` | Filesystem containing root path | Container/overlay view may conceal physical host layout |
| `findmnt --mountpoint` with instructor-confirmed exact mountpoint | Is that exact path a mountpoint? | Unlike `--target`, does not simply locate the containing filesystem |
| `blkid` on an explicitly confirmed scratch object | What on-device signature/identifier is recognized? | Non-root results can be cached or incomplete; ambiguous signatures require investigation |
| `pvs`, `vgs`, `lvs` (reporting only) | PV membership, VG allocation, LV mappings | LVM tools/package, device visibility and authorization matter |
| `swapon --show` | Active swap objects | Does not reveal inactive configurations; covered next lesson |
| `df -hT`, `df -i` on mounted lab path | Filesystem-level capacity and inode state | Not raw disk size or VG free extent count |

Check installed manuals for output columns and syntax. `lsblk` reads kernel and udev information; after approved storage changes, udev and kernel topology may take time to settle. Do not proceed if state has not converged. `blkid` low-level probing can detect conflicting signatures; a normal no-output result does not certify emptiness. Read-only inspection can expose hostnames, serials, WWNs, UUIDs and mount paths. Keep raw records local; share pseudonyms and exact capacity arithmetic only where authorized. Do not request expanded privilege just to make a demonstration work in a restricted environment.

### 4.2 Two-person target confirmation

The mentor creates a clean disposable guest and attaches a new empty virtual disk of modest size (for example, 2 GiB) under a unique lab attachment name and serial, with no host-device passthrough, no host filesystem share and no shared production storage. Confirm sufficient host datastore headroom. A snapshot must cover the guest configuration and relevant virtual-disk state; some hypervisors exclude independent or externally attached disks. Record which objects the snapshot actually includes. The disposable disk must contain no real data even if it is not included in the snapshot. Keep a recovery console independent of the guest's network. Establish the exact authorized guest, operation, storage asset, time window and approver before using privileged tools.

Capture a before-attachment topology and after-attachment topology. Identify all backing devices of root, boot, active swap, existing RAID, LVM, encryption mappings and any other protected volumes. Compare size, serial, attachment information and current major/minor. Check device parents, children, holders, mounts, swap and existing signatures. A partition can be unmounted but used as an active PV, RAID member or encrypted mapping. A disk can have no visible filesystems in a container yet hold the host's data. Missing details are unknown, not false. If a target has a signature, unexpectedly has children, matches an existing protected asset, has active holders or cannot be independently identified, stop and obtain a fresh verified scratch disk. Never clear signatures to force a target to look empty.

Have the second person independently trace the candidate from the hypervisor to guest, not merely agree with the operator's device-name guess. The approved target record must identify the whole disk for GPT creation, its newly created partition for PV initialization, and its dedicated LV for filesystem creation. Recheck identity immediately before every state change; after each operation update the evidence. If device attachment or topology changes, previous approval does not automatically apply to the new mapping.

### 4.3 Target-selection decision examples (S)

| Observation | Decision | Reason |
|---|---|---|
| New 2 GiB disk, confirmed serial and independent approval, no holders or recognized signatures, recovery available | Candidate for instructor review | Evidence supports the scope but does not automatically grant authority |
| 2 GiB disk with same name as expected but serial differs | Stop | Device name or capacity alone is insufficient |
| Root lies on an LV on a partition of the candidate disk | Stop | Parent disk is part of protected root storage |
| Mountpoint column empty but `LVM2_member` detected | Stop | Existing PV metadata may be in use or recoverable |
| Read-only inventory inside container shows disks | Observation only | Namespace visibility is not ownership |
| Hypervisor snapshot excludes the new attached disk | Verify isolation and recovery plan before proceeding | Snapshot may not restore that disk; detach/recreate only disposable asset |
| New disk serial missing and two same-sized disks visible | Stop | Identity unresolved |

Selecting the wrong target can destroy partition metadata, overwrite a filesystem, damage an LVM or RAID member and prevent boot. Damage may extend to multiple logical volumes because several depend on the same PV. In a cloud setting the mistake may affect a volume containing customer data or state. The correct response to an unexpected result is to stop writes, preserve evidence and escalate. Repartitioning again or repeatedly formatting may reduce recovery chances.

## 5. Filesystem creation, identifiers and mounting

### 5.1 Internal filesystem structures

A filesystem translates pathname operations into metadata lookups and block allocation. Ext4, for example, uses superblock information, block groups, inode tables, allocation bitmaps and optionally a journal as part of its on-disk structures. XFS organizes metadata differently, with allocation groups and dynamic inode allocation. Creation options determine features, allocation geometry and labels. Default formatting choices depend on the tool version and distribution configuration. Creation initializes metadata and normally chooses a filesystem UUID, but particular options or imported images can preserve or explicitly set identifiers. Do not manually choose a reused UUID to make mounting convenient. Filesystem label lengths and supported characters differ. Use a simple short lab label, such as `LAB44DATA`, within the installed filesystem's documented limits.

| Feature | ext4 | XFS |
|---|---|---|
| Common use | General Linux filesystems and many workloads | Large files and parallel storage workloads; default on several enterprise Linux installations |
| Growth | Supported online in appropriate configurations; offline growth also possible | Supported online with appropriate tools |
| Shrink | Supported offline subject to feature/tool constraints and adequate space | Not a supported ordinary operation in the mainstream enterprise workflow covered here |
| Creation tool | `mkfs.ext4` (e2fsprogs) | `mkfs.xfs` (xfsprogs) |
| Filesystem health tools | ext-family checks using appropriate offline conditions | XFS-specific inspection/repair tools with their own constraints |

This is a design comparison, not a universal benchmark or a promise that the latest experimental features are available. Choose ext4 for the supervised small-disk lesson if the mentor's guest supports it. The practical runbook does not require changing filesystem features or tuning defaults. An LV size of 1 GiB does not imply 1 GiB of application-writable data: metadata, journal, allocation overhead, reservations, quotas and existing files affect usable space. Reserved blocks on an ext filesystem may be unavailable to ordinary users, even though they are represented in filesystem accounting. `df` and `du` answer different questions; revisit [13 — Capacity and inode usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md).

### 5.2 Mounting the newly created filesystem

A mount links the filesystem's root to an existing directory in the current mount namespace. The underlying directory remains on its original filesystem, but its contents can be hidden by the mounted filesystem until unmounted. Use a newly created, empty, mentor-confirmed guest-only mountpoint. Avoid placing lab mounts over home directories, service paths or application data. Verify the exact mountpoint with `findmnt --mountpoint`, not just `findmnt --target`: the latter can report the containing root filesystem even when the intended mount never happened. Compare the mounted source's major/minor and filesystem type with the approved LV and its probed filesystem UUID. If the mount fails, do not write a marker: it could land on the root filesystem instead. A successful write to a pathname is not evidence that it landed on the new disk.

Mounting normally needs appropriate administrative authorization. After confirming the mount, the mentor can arrange a minimal dedicated directory inside the new filesystem writable by the normal lab user. Do not recursively change permissions of the mountpoint or use world-writable settings to bypass access failures. The marker should be synthetic, contain no secrets, be a few bytes, and be compared against a reference kept outside the scratch mount. Record SHA-256, byte count, expected content and mount identity. Ensure the marker persists through a controlled unmount/remount of that exact guest lab filesystem if the instructor approves. A temporary mount is enough for this lesson; the next file owns persistent mounts. Unmount only after writers close files, application activity is stopped and the current working directory is outside the mount. Never use lazy or forced unmount as an ordinary cleanup shortcut. If unmount fails because the filesystem is busy, diagnose the specific lab process rather than indiscriminately killing processes.

## 6. LVM mechanics and quantitative planning

### 6.1 PV, VG and LV lifecycle

A **physical volume (PV)** is a block device prepared for LVM. It has LVM identification and metadata; usable space is divided into physical extents once used within a VG. It can be a partition or whole device; this lesson selects a dedicated GPT partition. A **volume group (VG)** combines PV capacity and manages extent allocation. The **logical volume (LV)** is a logical block device carved from the VG. A conventional linear thick LV reserves extents at allocation; an empty filesystem on that LV does not make those extents free in the VG. Device mapper exposes the resulting device; the filesystem sees a block address range regardless of which PV provides each extent.

```text
VG: 510 physical extents, 4 MiB each (illustrative)
+-----------------------+----------------+----------------+
| data LV: 256 PE       | aux LV: 128 PE | free: 126 PE   |
| 1024 MiB              | 512 MiB        | 504 MiB        |
+-----------------------+----------------+----------------+
```

The diagram is capacity accounting, not a physical allocation map. A linear LV's logical extents correspond to allocated physical extents; other LV layouts can require extra extents or different mapping relationships (mirroring, RAID, thin pools, snapshots). LVM metadata can describe these mappings and activation; it is not a substitute for a file backup. A VG extending across two disks does not imply redundancy. If either disk fails, LVs that depend on it may be incomplete. A VG metadata backup is useful for metadata recovery, but cannot reconstruct lost data blocks. Keep recovery of complex LVM metadata outside this beginner practical.

### 6.2 LVM command roles (V for changes, R for reports)

The following table gives command names and intent, not a recipe. The instructor consults the installed manuals and constructs each exact command only after binding it to the approved guest object. No generic `/dev/...` operand is supplied for modification.

| Tool | Class | Role / required evidence before moving on |
|---|---|---|
| `fdisk`, `parted`, `sfdisk` | R for listing; V for write actions | Select GPT and create aligned partition; confirm table, size, type and parent after committing |
| `pvcreate` | V | Initialize only the confirmed new partition; verify PV UUID and membership |
| `vgcreate` | V | Create a unique dedicated lab VG using only the confirmed PV; verify member and extent size |
| `lvcreate` | V | Allocate approved linear LV from the dedicated VG; confirm size and mapping |
| `pvs` / `pvdisplay` | R | PV identity, VG, usable capacity and free extents where available |
| `vgs` / `vgdisplay` | R | VG capacity, extent size/count, allocation and free space |
| `lvs` / `lvdisplay` | R | LV type, size, attributes, device mapping and pool status |
| `mkfs.ext4` | V | Initialize filesystem only on approved empty LV; confirm type, label and UUID |
| `mount`, `umount` | V for state changes | Attach/detach only verified lab filesystem and mountpoint |
| `lvextend`, `resize2fs`, `xfs_growfs` | V | Different layers of approved growth; verify before and after; not executed here |
| `lvreduce` | H in this lesson | Truncation can destroy a filesystem; awareness only |
| `lvremove`, `vgremove`, `pvremove` | H in this lesson | Destructive metadata/data operations; avoid in favor of verified disposable-disk disposal |

Report examples for the authorized guest: `pvs -o pv_name,pv_uuid,vg_name,pv_size,pv_free`; `vgs -o vg_name,vg_uuid,vg_size,vg_free,vg_extent_size,vg_extent_count,vg_free_count`; `lvs -o vg_name,lv_name,lv_uuid,lv_size,lv_attr,devices`. These are observation forms; installed LVM versions may expose differing fields, so check help/report field lists. LVM size displays can round; exact extent counts and unit settings help reconcile capacity. Do not modify configuration or disable device filters to force a tool to recognize a disk. Device filtering, autoactivation, duplicate PV handling and system IDs are advanced management topics.

### 6.3 Worked thick allocation budget (I)

Use the 2,046 MiB illustrative partition from section 3. Suppose actual LVM reporting, in our fictional example, shows 510 usable extents of 4 MiB each. This is an input to the plan, not a formula that predicts real metadata placement. The resulting usable VG is 2,040 MiB. Six MiB of partition capacity is outside the usable extent allocation in this example, including any metadata/alignment/rounding effects; it is not a universal LVM overhead. A requested size of 1,025 MiB would require ceiling(1025/4) = 257 extents, or 1,028 MiB under the simplified whole-extent model. Confirm how the actual tool rounds instead of relying on display strings.

| Allocation | Extents | MiB |
|---|---:|---:|
| VG usable | 510 | 2040 |
| data LV | 256 | 1024 |
| optional auxiliary allocation (paper only) | 128 | 512 |
| Allocated | 384 | 1536 |
| Free | 126 | 504 |
| Proposed data growth | 64 | 256 |
| Free after growth | 62 | 248 |

Initial allocation fraction = 384 / 510 ≈ 75.29%. After growth = 448 / 510 ≈ 87.84%. If the policy reserve is 64 extents (256 MiB), the proposed growth fits the available capacity but violates the reserve by two extents (8 MiB). The largest permitted growth while preserving that reserve is 126 − 64 = 62 extents (248 MiB). The plan should be revised, not blindly extended. If the mentor selects only the 1 GiB data LV for the live practical, do not create the paper auxiliary volume: actual free extents will differ. Compute from actual outputs rather than copying the illustrative numbers.

### 6.4 Thin provisioning awareness

A thin LV presents a virtual capacity but allocates physical pool blocks as data is written. Two thin LVs may advertise 2 GiB each while sharing a 2 GiB data pool. Their combined virtual capacity is 4 GiB (2× overcommit) but physical backing has not doubled. The thin pool also needs metadata capacity. Monitor both data and metadata utilization (`data_percent` and `metadata_percent` in appropriate LVM reports), and backing datastore capacity. When either pool component approaches exhaustion, writes can queue or fail according to configuration; filesystems or applications may suffer errors. Do not test by exhausting the pool. Autoextension depends on policy, monitoring and genuinely available extents; it cannot create physical space from nothing. Thin snapshots share allocation and have their own lifecycle; they are not independent backups. This lesson uses a conventional thick linear LV, with thin provisioning only as an awareness topic.

### 6.5 Resizing is a multi-layer change

Growth normally proceeds from lower layers toward upper layers: enlarge backing disk if needed → safely enlarge partition if needed → update PV usable space through an approved `pvresize` operation if needed → expand VG capacity as appropriate → grow LV → grow filesystem → verify mount and application capacity. Not every step is necessary when there are already free VG extents. Adding an LV's extents does not automatically grow its filesystem unless a supported integrated resize workflow succeeds. Some versions of LVM support a filesystem-resize option in their extension workflow; check filesystem/tool support, prerequisites, error handling, and independently verify both layers. If extension succeeds but the filesystem step fails, the LV may be larger while the filesystem remains unchanged. Do not assume the operation is atomic. Record the intermediate state and resolve the filesystem step through a reviewed plan.

Shrink is more hazardous. A filesystem must fit within the smaller backing range before reducing that range; reducing an LV first may cut off allocated data or metadata. Ext4 shrink is an offline operation with checks and compatibility limitations; the ordinary XFS workflow does not support shrinking. A migration to a newly created smaller filesystem with verified backup/restore is often the safer design. Reducing PVs or partitions involves extent placement, boundaries and additional validation. No shrink, resize, disk expansion or force operation is executed in this lesson. The learner explains the order on paper. A successful `df` measurement after growth is meaningful only when it refers to the correct mount and there is independent evidence of data preservation.

## 7. Guided practical: safe observation, planning and supervised guest workflow

### 7.1 Setup and resource limits

For R/F work use Bash, GNU coreutils and available util-linux tools under a normal user. No installation, sudo, loop-device attachment, disk image creation, mount, raw-device read or device mutation is required. Use a private workspace below `/tmp`, under a 16 KiB synthetic payload budget. Stop if the workspace cannot be created or local tools fail. The VM exercise requires a mentor-approved guest with a fresh 2 GiB (or approved comparable size) disk and sufficient backing datastore headroom. No internet service, paid storage, GPU or cloud account is necessary. If the guest, tools or second-person authorization are unavailable, record P and do not substitute the host. Read the prediction before executing the command, write down actual status and compare with a separate oracle. All command blocks below are Bash and intentionally separate from the V runbook.

### 7.2 Read-only inspection (R)

The following is safe in a restricted environment, but output is a local view. It avoids printing device names and unique IDs in the shareable summary. If a command is missing, record it as unavailable. No attempt is made to select a device to modify.

```bash
(
  if (( EUID == 0 )); then
    printf '%s\n' 'Use a normal user for this observation.' >&2
    exit 64
  fi
  export LC_ALL=C
  for tool in lsblk findmnt blkid fdisk sfdisk parted mkfs.ext4 mkfs.xfs pvs vgs lvs; do
    if command -v "$tool" >/dev/null 2>&1; then
      printf '%s available\n' "$tool"
    else
      printf '%s unavailable\n' "$tool"
    fi
  done
  if command -v lsblk >/dev/null 2>&1; then
    lsblk -b -o TYPE,SIZE
    printf 'lsblk status=%s\n' "$?"
  fi
  if command -v findmnt >/dev/null 2>&1; then
    findmnt -n -o FSTYPE --target /
    printf 'findmnt status=%s\n' "$?"
  fi
)
```

**Prediction (I):** Available tools will be listed and, where permitted, the visible device types and byte sizes plus root filesystem type will be printed. There is no assumed device count or root type. The enclosing block may finish with a successful print even when an individual probe failed; retain each printed probe status separately. For an independent comparison, the mentor may compare the guest inventory to the hypervisor's attachment table. In a container, that independent attachment table is not available: mark target identity unresolved. In the supervised guest only, run the full inventory forms from section 4 locally and keep private identity records. Consult `lsblk --help`, `findmnt --help` or the installed manual to resolve missing columns. Avoid displaying raw serials in shared output.

### 7.3 Build a bounded planning fixture (F)

Run the next block in a fresh normal-user Bash session. The script checks a deliberately narrow teaching geometry: a 2 GiB disk, 512-byte sectors, 128 GPT entries of 128 bytes, 1 MiB-aligned boundaries and 4 MiB extents. It accepts only seven small integer parameters; it never receives a device path, calls a storage administration tool or authorizes an operation. This is a mathematical simulator, not a general GPT validator. Preserve the same session for the following three blocks because the workspace variable is local to that shell.

```bash
if (( EUID == 0 )); then
  printf '%s\n' 'Start a normal-user Bash session.' >&2
else
  umask 077
  export LC_ALL=C
  lab44=$(mktemp -d /tmp/lesson44.XXXXXXXX) || unset lab44
  if [[ -n ${lab44:-} && -d $lab44 ]]; then
    cat > "$lab44/planner.sh" <<'PLANNER'
#!/usr/bin/env bash
# Synthetic capacity model: no device access, no writes, no authorization.
if (( EUID == 0 || $# != 7 )); then
  printf '%s\n' 'INPUT_REJECTED' >&2
  exit 64
fi
for arg in "$@"; do
  if [[ ! $arg =~ ^(0|[1-9][0-9]{0,6})$ ]]; then
    printf '%s\n' 'INPUT_REJECTED' >&2
    exit 64
  fi
  if (( arg > 4194304 )); then
    printf '%s\n' 'INPUT_REJECTED' >&2
    exit 64
  fi
done
start=$1 end=$2 pvpe=$3 data=$4 aux=$5 growth=$6 reserve=$7
# Fixed fictional disk and geometry; end is inclusive.
if (( start < 34 || end > 4194270 || end < start ||
      start % 2048 != 0 || (end + 1) % 2048 != 0 )); then
  printf '%s\n' 'GEOMETRY_REJECTED'
  exit 1
fi
sectors=$((end - start + 1))
# 8192 sectors per 4 MiB extent. Floor is an upper bound, not PV prediction.
if (( pvpe == 0 || pvpe > sectors / 8192 || data == 0 ||
      data + aux > pvpe || reserve > pvpe )); then
  printf '%s\n' 'ALLOCATION_REJECTED'
  exit 1
fi
free=$((pvpe - data - aux))
printf 'partition_sectors=%d partition_bytes=%d\n' "$sectors" "$((sectors * 512))"
printf 'vg_mib=%d allocated_mib=%d free_mib=%d\n' "$((pvpe*4))" "$(((data+aux)*4))" "$((free*4))"
if (( growth > free )); then
  printf '%s\n' 'CAPACITY_HOLD'
  exit 1
fi
remaining=$((free-growth))
printf 'remaining_extents=%d remaining_mib=%d\n' "$remaining" "$((remaining*4))"
if (( remaining < reserve )); then
  printf '%s\n' 'RESERVE_HOLD'
  exit 1
fi
printf '%s\n' 'MODEL_ACCEPTS_REVIEW_ONLY'
PLANNER
    chmod 600 "$lab44/planner.sh"
    printf 'Workspace created; mode=%s\n' "$(stat -c %a "$lab44")"
  fi
fi
```

The input values are the inclusive start/end LBA, reported usable PV extents, proposed data and auxiliary extents, growth extents and policy reserve. Input validation rejects leading zeros and shell expressions before arithmetic, constrains magnitudes and avoids unbounded integer arithmetic on the intended 64-bit Bash environment. The tool intentionally does not infer true LVM metadata overhead or read device geometry. Its upper bound rejects an extent count larger than the raw partition can physically fit, but accepting a count below the bound does not establish that a real PV can supply that count. A zero growth request is permitted to model the current budget. The result `MODEL_ACCEPTS_REVIEW_ONLY` is not an authorization token. If creation fails, do not continue with a stale workspace variable or create the script elsewhere.

### 7.4 Predict and compare (F)

Compute each row by hand first. Use a 510-extent input (fictional report) and the same GPT geometry as the worked example. Expected exit 0 means only the synthetic checks passed; exit 1 means a valid input violates a geometry, allocation or capacity rule; exit 64 means invalid input or prohibited root execution. Run the block in the same session after a successful fixture setup. The checks compare final status and final label; inspect all printed capacity values too. If any case fails, preserve the output and investigate rather than editing the script to force a pass.

```bash
(
  if (( EUID == 0 )) || [[ ! ${lab44:-} =~ ^/tmp/lesson44\.[[:alnum:]]{8}$ ]] ||
     [[ ! -d $lab44 || -L $lab44 || ! -O $lab44 || ! -f $lab44/planner.sh || -L $lab44/planner.sh || ! -O $lab44/planner.sh ]]; then
    printf '%s\n' 'Workspace unavailable or untrusted.' >&2
    exit 64
  fi
  check_case() {
    local expected_status=$1 expected_label=$2 output status
    shift 2
    output=$(bash "$lab44/planner.sh" "$@" 2>&1)
    status=$?
    printf '%s\nstatus=%d\n' "$output" "$status"
    [[ $status == "$expected_status" && ${output##*$'\n'} == "$expected_label" ]]
  }
  check_case 0 MODEL_ACCEPTS_REVIEW_ONLY 2048 4192255 510 256 128 64 60 || exit 1
  check_case 1 RESERVE_HOLD 2048 4192255 510 256 128 64 64 || exit 1
  check_case 0 MODEL_ACCEPTS_REVIEW_ONLY 2048 4192255 510 256 128 62 64 || exit 1
  check_case 1 CAPACITY_HOLD 2048 4192255 510 256 128 127 0 || exit 1
  check_case 1 GEOMETRY_REJECTED 1 4192255 510 256 128 0 0 || exit 1
  check_case 1 ALLOCATION_REJECTED 2048 4192255 512 256 128 0 0 || exit 1
  check_case 64 INPUT_REJECTED 02048 4192255 510 256 128 0 0 || exit 1
  printf '%s\n' 'Seven guided cases matched.'
)
```

Expected output for the first case (I): `partition_sectors=4190208 partition_bytes=2145386496`, `vg_mib=2040 allocated_mib=1536 free_mib=504`, `remaining_extents=62 remaining_mib=248`, followed by the review-only label and status 0. The second case should print the same capacity figures but end in `RESERVE_HOLD` with status 1. Case three retains exactly 64 extents (256 MiB). Case four exceeds available space by one extent. Case five starts outside the permitted range and is not aligned. Case six claims 512 extents even though the raw partition has room for at most floor(2046/4) = 511. Case seven is deliberately rejected as noncanonical integer notation. A comparison against manually computed values is independent of the script's arithmetic. For deeper evidence, implement a separate calculator in a language you already know; do not use the tested script itself to generate its own expected answer.

### 7.5 Cleanup (F)

This only removes the exact regular script file in the private fixture, then removes the now-empty directory. If unexpected entries or links exist, stop and preserve the workspace for investigation; do not broaden the deletion. The cleanup does not remove any device, disk image or mount. Use the same session.

```bash
if (( EUID != 0 )) && [[ ${lab44:-} =~ ^/tmp/lesson44\.[[:alnum:]]{8}$ ]] &&
   [[ -d $lab44 && ! -L $lab44 && -O $lab44 && -f $lab44/planner.sh && ! -L $lab44/planner.sh && -O $lab44/planner.sh ]]; then
  if [[ $(find "$lab44" -mindepth 1 -maxdepth 1 -printf x | wc -c) == 1 && $(stat -c %h "$lab44/planner.sh") == 1 ]]; then
    if rm -- "$lab44/planner.sh" && rmdir -- "$lab44"; then
      printf '%s\n' 'Fixture cleanup complete.'
      unset lab44
    else
      printf '%s\n' 'Cleanup incomplete; investigate exact fixture.' >&2
    fi
  else
    printf '%s\n' 'Unexpected entries or link count; preserve workspace.' >&2
  fi
else
  printf '%s\n' 'Cleanup refused: workspace guard failed.' >&2
fi
```

Expected (I): the known private file and directory are removed and `lab44` is unset. The block prints a refusal if guards fail; a print's exit status is not proof of cleanup. Independently check that the exact recorded workspace path no longer exists. The guards are for a trusted private fixture, not a race-proof sandbox against a hostile concurrent process. Do not reuse this code for arbitrary directory cleanup.

### 7.6 Instructor-supervised disposable guest runbook (V — not a shell script)

This is the core live practical. It is intentionally procedural rather than a ready-to-run destructive command sequence. Every mutation requires the instructor to bind the exact installed command syntax to a freshly confirmed guest object. Never type a guessed device name. If the instructor or suitable VM is unavailable, complete the paper plan and record the practical as pending. Do not use the normal-user fixture as a replacement for live storage evidence.

**Phase A — prepare the recovery boundary.** Create a disposable Linux guest using your existing approved virtualization platform. Confirm the guest's boot disk is distinct from the new scratch disk. No host shares or physical-device passthrough are permitted. Install required tooling only through the guest's trusted package workflow before the maintenance exercise, with the instructor's authorization. Confirm tools for partition creation, LVM2, ext4, mounting and inspection. Review the installed manual for the selected partition editor and every state-changing command in the plan. Record versions, available options, required privilege, whether the operation commits immediately or on a separate write confirmation, expected status, expected changed objects, abort conditions and recovery method. Do not use a forced option. Capture baseline topology, protected dependencies and the hypervisor's inventory; verify a recovery console and a snapshot that covers the necessary guest state. Confirm which attached disks are covered, and verify that the scratch disk contains no external data even if omitted by the snapshot.

**Phase B — attach and identify.** Attach the separately created scratch disk using the hypervisor console. Capture the new topology. Complete the two-person confirmation from section 4. Match the disk attachment, serial if available, exact capacity and parent topology; confirm no protected dependencies, signatures, mounted children, swap or holders. Read-only probes may require mentor access. If a probe is ambiguous or cannot establish the target, stop. Record the exact current identity privately. The mentor approves the whole disk, not the partition or future LV at this stage. Determine logical-sector size and calculate an aligned interval within the actual tool-reported usable region. Do not use the fixed model's numbers unless they independently match the new disk geometry and the selected tool's supported units.

**Phase C — create GPT and partition.** The instructor selects the approved disk in the chosen partition editor, selects GPT, and plans one aligned data partition with the Linux LVM type. Review the editor's pending partition table before committing when the editor offers a separate commit step. Some tools apply changes immediately; their use requires review before invoking the changing action. Check that the partition is within usable boundaries and does not overlap another entry. Commit only the approved scratch table. Wait for kernel and device-discovery state to converge. Inspect the table with the installed read-only listing facility and independently inspect the new partition via `lsblk` and signature/identifier observation. Record its parent disk, partition unique GUID, start/end, byte size and type. If there is a mismatch or reread failure, stop. Do not force a reread or format a device whose topology is stale. The partition type does not establish LVM membership.

**Phase D — initialize PV.** Reconfirm that the newly created partition is a child of the exact scratch disk, has the planned size and no unexpected signatures or holders. Use the installed `pvcreate` workflow under mentor control on that partition alone. Avoid force flags and never accept a prompt to overwrite an unexpected signature. Observe `pvs` and a separate device-signature/identity report. Record the PV UUID, member path, reported capacity and VG membership (normally not yet assigned if the operation succeeded as planned). A recognized `LVM2_member` signature is supporting evidence, not proof of VG allocation. If membership is already different from the plan, stop.

**Phase E — create dedicated VG.** Select a unique lab VG name, e.g. `lesson44-vg`, after checking for collisions. Use only the verified new PV; do not extend an existing VG. The mentor constructs the `vgcreate` invocation from the installed manual. Record actual extent size, total extent count, free count, membership and VG UUID. Reconcile PV and VG capacities and account for rounding and metadata. Do not insist that the real tool report exactly the fictional 510 extents. The real reported total is the basis for all subsequent allocations. Ensure the proposed LV fits while keeping the agreed reserve. If the extent budget fails, revise the plan rather than reducing another LV or attaching an unapproved disk.

**Phase F — create one linear thick LV.** Select an approved LV name, e.g. `lesson44-data`, and target approximately 1 GiB only if supported by the actual capacity and reserve. Consult `lvcreate` for explicit linear allocation and size options in that version. Do not use thin provisioning, snapshots, striping or a request that consumes all remaining VG space. Confirm the exact VG UUID and its sole scratch PV before allocation. Observe `lvs` and `vgs`; verify that the LV belongs to the dedicated VG, has the planned size/type, is active if required, and maps only to the approved scratch PV. Reconcile the before/after VG free extent count. Identify the new block device through its mapping and current major/minor rather than trusting a previously noted device name. If the mapping is ambiguous or not active as expected, stop rather than manipulating unrelated LVs.

**Phase G — create ext4 only on the new LV.** Recheck the LV mapping against the signed record, confirm no existing filesystem or holder and confirm that the mentor intends to overwrite only this empty LV. Review the filesystem-specific creation manual; choose the lab label within its restrictions and let the tool select a fresh UUID. The mentor executes the confirmed creation operation. Inspect the resulting filesystem type, label and UUID using the approved read-only signature inspection and `lsblk` view. The partition should still be recognized as an LVM member; the filesystem signature belongs to the LV, not the PV. Check actual expected capacity and note that the new filesystem's usable size will be smaller than its backing LV. Never repeat formatting simply because another inspection has not yet refreshed.

**Phase H — mount and functional verification.** Create a new empty lab mountpoint in the guest and verify its original state. The mentor mounts only the confirmed new filesystem at that point using the installed `mount` syntax, without editing persistent config. Verify exact mountpoint, source major/minor, type and UUID; record `df` byte-level space and inode information against that path. Only after a mount identity match, arrange a narrowly scoped normal-user writable directory inside the filesystem. Write a short marker such as `lesson44 synthetic marker` with a newline, and independently compare its bytes and SHA-256 to a reference prepared outside the scratch filesystem. Record read and write results as the normal user. For a persistence check, close files, change working directory away from the mount, unmount only the lab filesystem, verify that the exact mountpoint is no longer mounted, then remount the same identified LV and verify the marker and identity again. This proves selected filesystem data survived a normal unmount/remount, not crash durability or independent disaster recovery. If a mismatch occurs, preserve evidence and stop. Do not create the marker on a mount that has not been confirmed.

**Phase I — controlled cleanup.** Close lab readers/writers and ensure no shell is inside the filesystem. Independently match the mountpoint and device again. Use an ordinary unmount under mentor control, confirm its absence, confirm the device identities, and remove only the empty lab mountpoint if approved. Do not use force or lazy unmount, recursive deletion, removal of a VG based only on name, or a wipe command. The mentor can shut down the disposable guest using the approved maintenance process from [43 — Safe maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) and detach/dispose of the isolated scratch virtual disk at the hypervisor level, or revert the confirmed snapshot covering all relevant state. Do not hot-detach an active LV or assume a guest snapshot reverted an excluded disk. Retain only synthetic evidence outside the discarded objects. Verify the guest boot disk and configuration remain intact and that the lab disk attachment is removed or restored as planned. If rollback does not restore the expected state, preserve the disposable guest for investigation and obtain a fresh one; do not repair or remove unknown devices.

### 7.7 Live evidence gates

| Gate | Expected evidence | Independent check / stop condition |
|---|---|---|
| Authorization | Approved guest and isolated attachment, recovery console, second-person signoff | Hypervisor evidence and protected-device map; stop if uncertain |
| GPT | Single intended partition with expected type and bounds | Partition editor listing and kernel device tree agree |
| PV | New PV UUID on the correct partition | LVM report and parent/size/signature evidence agree |
| VG | Dedicated group containing only approved PV | Compare UUID, total/free extents and membership |
| LV | New linear LV and intended capacity | Mapping report and independent block-device size; compare extent consumption |
| Filesystem | Correct ext4 type, label and new UUID on LV | Signature observation and LV identity match |
| Mount | Exact expected mountpoint and source | `findmnt --mountpoint`, major/minor, UUID and `df` match |
| Functional | Marker written and read as normal user | Compare to separately retained content and digest |
| Recovery | Marker intact after approved unmount/remount | Recheck mount identity before comparison |
| Cleanup | Lab mount absent, scratch attachment disposed/reverted, guest protected storage intact | Hypervisor and guest observations; no unexplained discrepancy |

Record each command as actually run in the approved guest, its exit status, redacted output, independent expected result and reviewer signoff. The command's successful exit cannot replace a failed evidence gate. Stop if the wrong disk is suspected; do not execute further writes or improvise recovery. Keep a clear difference between the approved intended state and the actual observed state. A missing live record remains P, regardless of how well the simulation passed.

## 8. Troubleshooting: five worked engineering incidents

### 8.1 Same capacity, wrong disk (S)

**Symptom:** The mentor's approved scratch disk is 2 GiB, and the operator sees two disks with that size. One has no mountpoint. The serial is not readable under the current identity. **Hypotheses:** another scratch disk was attached, a system disk is presented under a different name, or the device inventory is incomplete. **Evidence:** compare hypervisor attachment and before/after topology, protected dependency graph, serial/WWN if available, active holders and signature data using authorized observation. An empty mountpoint alone cannot distinguish unused storage from a PV or offline filesystem. **Decision:** no mutation while identity is unresolved. Ask the mentor to identify or supply a newly isolated disk. **Acceptance:** second-person identity record completed, all protections intact. This is a successful safety stop, not a failed lab.

### 8.2 GPT creation reported success but no child appears (S)

**Symptom:** the editor returned success, but the expected partition is absent from the kernel device tree. **Hypotheses:** device-discovery delay, kernel reread issue, stale device view, wrong target, or partition creation failed despite some earlier command succeeding. **Evidence:** read-only table listing for the independently confirmed disk, kernel topology, tool messages and current attachment. Distinguish on-disk table from the kernel's recognized block-device children. **Decision:** no PV initialization until both views agree. Do not guess the new partition name or force a reread on a device of uncertain use. **Acceptance:** expected partition appears with correct bounds, parent, type and identifier; discrepancy is explained. If the disposable guest cannot be made consistent under the authorized plan, discard and recreate it safely.

### 8.3 VG free space exists, but application filesystem is full (S)

**Symptom:** 504 MiB of unallocated space is reported in the VG, yet the application's filesystem has only 5 MiB available. **Hypotheses:** filesystem data consumption, metadata/inode exhaustion, quota, incorrect mount or filesystem not grown to match an already expanded LV. **Evidence:** compare exact mounted source, `df` bytes/inodes, data usage, LV size, VG free count and application errors. **Decision:** do not format or shrink other volumes. If the application truly requires capacity and the reserve policy permits growth, submit a separately reviewed multi-layer growth plan. If inode or quota constraints are the cause, merely extending LV size may not address the problem. **Acceptance:** correct source, adequate usable bytes/inodes, marker preserved, approved headroom remains. A bigger VG or LV alone is insufficient.

### 8.4 Marker found on root filesystem instead of data LV (S)

**Symptom:** after the supposed mount, a marker write succeeds, but the exact mountpoint query returns no match; `findmnt --target` shows the root filesystem. **Hypothesis:** the mount failed or the marker path was wrong. **Evidence:** exact mountpoint query, source identity, mount action status, directory path and application output. **Decision:** stop writes; do not count the marker as successful storage validation. Preserve the discrepancy and review the correct mount before any new write. The instructor handles the unintended synthetic file only after verifying it is the specific lab-created regular file on root. **Acceptance:** exact intended mount and LV identity independently confirmed, marker verified on that filesystem, root data unaffected apart from the explicitly accounted synthetic fixture.

### 8.5 LV grew but filesystem size did not (S)

**Symptom:** LV report increases from 1,024 to 1,280 MiB while filesystem capacity remains near its earlier value. **Hypotheses:** only the LV was extended, integrated filesystem resize failed, wrong mount was inspected, or filesystem growth is unsupported for that state. **Evidence:** compare LV block size, filesystem type and exact mount, tool status, filesystem-specific capacity and previous data digest. **Decision:** do not reduce the LV to its old size as a reflex. Maintain the current state, verify backup and recovery, determine supported filesystem growth procedure, and get approval before any additional mutation. **Acceptance:** correct filesystem reports the intended new capacity under its actual allocation overhead, data and service checks pass, and updated VG reserve remains within policy.

## 9. Platform compatibility, failure boundaries and trade-offs

A native Linux workstation may provide all tools but is still excluded from destructive practice. A container often exposes block information through sysfs without providing a safe, separate block-device or mount namespace suitable for administration. Privileged containers can affect the host; never add privileges to make this lesson work. WSL storage is managed with additional host/guest boundaries and is not this lesson's authorized virtual disk environment. Use a dedicated disposable guest instead. A cloud volume may be convenient, but attachment, encryption, snapshot and billing constraints are provider-specific; cloud production or personal data volumes are excluded. A local VM is sufficient and typically avoids recurring infrastructure cost. An immutable or restricted teaching image might omit required tools; missing capability means P until an approved guest is available.

Tool availability differs by distribution. util-linux commonly supplies `lsblk`, `blkid`, `findmnt`, partition editors and mount utilities, although packaging may split components. e2fsprogs provides ext-family creation and resizing; xfsprogs supplies XFS tooling; LVM2 supplies LVM reports and management. Confirm installed manual versions and feature support. Do not install from untrusted repositories or disable package verification. Reuse [26 — Repository trust](../SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md). Device names, output formatting, signatures, mount namespace and access permissions can vary. Output with empty fields or a nonzero status must be recorded, not silently normalized to a healthy state.

| Design option | Advantage | Cost / failure mode | Appropriate decision |
|---|---|---|---|
| Partition plus filesystem | Simple topology and recovery | Less flexible allocation across devices | Single-purpose small storage with stable size |
| GPT + thick LVM + filesystem | Independent LV allocation and flexible growth | Additional metadata, dependency and recovery complexity | Multiple independently managed workloads needing growth |
| Thin provisioning | Efficient physical use under sparse allocation | Overcommit and pool-exhaustion risk | Only with monitoring, reserve and recovery discipline |
| Independent volume per workload | Clear isolation and failure boundaries | More attachments and operational overhead | Workloads with distinct performance/security/retention requirements |
| Shared VG across disks | Flexible common pool | Failure blast radius without redundancy | Carefully designed and monitored storage, not a backup replacement |

A planned storage change must be auditable. Preserve the before/after device map, approved extent budget, exact change scope, recovery method, functional checks and cleanup records. If something fails, record the observed state and smallest safe next investigation rather than trying unrelated destructive commands. Do not use `fsck` on a mounted filesystem as a generic repair; use the prerequisites on filesystem-specific offline recovery. Do not bypass mandatory access controls to make an application write succeed; a permission failure may be independent of the storage layout. Reuse [49 — Denial diagnosis](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md). For service boot dependencies and recovery, reuse [50 — systemd target recovery](../SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md).

## 10. Industry engineering applications

**Software engineering:** A build worker with a dedicated workspace LV may need predictable free space for temporary artifacts. Measure bytes and inode usage, budget for concurrent builds, and keep the operating-system volume separate. An LV extension can help a genuine capacity constraint, but runaway cache retention needs a lifecycle policy rather than perpetual expansion.

**Data engineering:** A batch worker may maintain input data, shuffle spill and output in separate volumes. Estimate peak spill and simultaneous output rather than the final dataset size alone. For an illustrative workload with 40 GiB input retained, 60 GiB temporary shuffle and 20 GiB output plus 15 GiB reserved headroom, the total usable capacity requirement is at least 135 GiB before filesystem-specific overhead. Do not claim that a 135 GiB LV guarantees that much writable space. Check peak concurrency, cleanup schedule and restore plan. Distinguish data redundancy from recovery.

**ML engineering / MLOps:** Checkpoints often coexist with previous generations and intermediate states. If a synthetic planning example expects three retained checkpoints of 8 GiB each and a new in-progress 8 GiB checkpoint, budget 32 GiB before metadata and headroom. Dataset caches, log retention and model artifacts have separate lifecycle requirements. Keep capacity monitoring at filesystem, VG and backing datastore levels. LVM does not replace experiment provenance or model artifact integrity verification.

**DevOps / SRE:** An operational runbook should report not only filesystem saturation but also inode usage, thin pool data and metadata percentages where applicable, and VG reserves. A disk expansion ticket should explicitly state whether partition, PV, LV and filesystem layers must change. A functional service test follows the storage operation, as do negative checks that protected volumes were not touched. No automatic repair or expansion is appropriate merely because a metric threshold was crossed without verifying ownership and capacity.

**AI infrastructure:** Storage capacity affects model weight caches, inference logs, training scratch and checkpoint throughput. Accelerators can idle when storage bandwidth cannot supply data fast enough. Storage capacity planning is not throughput tuning; measure latency and throughput separately in an authorized benchmark environment. Avoid extrapolating from a tiny fixture. Budget for host backing storage, snapshot growth and retention; reduce cost by lifecycle management and right-sizing, not by deleting evidence or eliminating all free extents.

## 11. Independent exercises — no supplied complete solutions

Use only paper calculations or private regular-file models unless an exercise explicitly requires a supervised guest. Do not substitute real disk operations for a simulated exercise. Record your prediction, calculation, explanation and independent evidence. Recheck the conceptual section only after attempting the task unaided.

| ID | Level | Task | Acceptance requirement |
|---|---|---|---|
| 01 | Beginner | Draw disk → partition → PV → VG → LV → filesystem → mount and annotate which tools inspect each layer. | No layer conflated; explain what the application sees. |
| 02 | Beginner | Classify disk GUID, PARTUUID, PV UUID, LV UUID, filesystem UUID and label. | Correct identity namespace and clone limitation for each. |
| 03 | Beginner | Explain why GPT is neither ext4 nor UEFI booting. | Separate table, filesystem and firmware roles. |
| 04 | Beginner | Explain why a missing mountpoint cannot prove a disk is unused. | Identify at least three other uses or visibility limitations. |
| 05 | Beginner | Calculate number of logical sectors on a 4 GiB disk with 4096-byte logical sectors. | Exact units, arithmetic and inclusive final LBA. |
| 06 | Intermediate | Construct an aligned illustrative GPT partition using 512-byte sectors on a different 1 GiB disk; assume standard entry geometry. | Derive first/last usable, inclusive end and byte size; no live operations. |
| 07 | Intermediate | A fictional PV has 250 extents of 4 MiB. Allocate 500 MiB and 200 MiB LVs and preserve 100 MiB reserve. | Reconcile extent rounding and maximum growth. |
| 08 | Intermediate | Compare an LV extension with a filesystem extension. | Correct order and independent measurements. |
| 09 | Intermediate | Develop two-person target verification form for two identical-size disks. | Identity, protected dependencies, authorization and stop gates. |
| 10 | Intermediate | Extend the synthetic planner test suite with a boundary start, boundary end and invalid extent request. | Predictions and independently derived expected statuses, no device access. |
| 11 | Intermediate | Calculate usable capacity required for two concurrent jobs, each with 12 GiB input, 18 GiB scratch and 9 GiB output, with shared 8 GiB reserve. | Explain assumptions, exact peak arithmetic, metadata uncertainty. |
| 12 | Intermediate | Diagnose a marker accidentally written below an unmounted intended mountpoint. | Explain exact mountpoint vs containing filesystem and evidence preservation. |
| 13 | Advanced | Design a recovery plan after a successful LV extension and failed filesystem resize. | Record intermediate state, avoid destructive rollback, define independent acceptance. |
| 14 | Advanced | A thin pool has 20 GiB data capacity and 90% data utilization, while its metadata is nearing full. Explain why adding virtual size does not solve the problem. | Distinguish pool data, metadata, VG capacity and backing storage. |
| 15 | Advanced | Compare separate thick LVs with one combined filesystem for a checkpoint-heavy service. | Justify allocation, monitoring, failure isolation and backup strategy. |
| 16 | Advanced | Produce the exact guest plan with installed manual references and target identity, then have mentor review it without executing. | Every mutation scoped to the approved scratch object; no unresolved authorization. |
| 17 | Live supervised | Execute the authorized guest runbook and verify all storage-layer and functional gates. | Actual E evidence and second-person signoff; if unavailable, P. |
| 18 | Advanced | Defend the storage design and explain a safe cleanup and recovery path without notes or AI assistance. | Explain boundaries, failure modes, reserve and actual-versus-simulated evidence. |

## 12. Evidence, acceptance and mastery verification

### 12.1 Evidence record template

Copy this template into your own notes, not the curriculum file. Use separate entries for each operation or observation. A blank entry is unknown, not a pass.

| Field | Learner record |
|---|---|
| Exercise ID, date, environment, tools and versions | |
| Evidence class (D/I/S/E/P) and operation class (R/F/V/H) | |
| Guest identity, scope, approver and recovery coverage (V only) | |
| Redacted device identity and parent/child dependencies (V only) | |
| Prediction, expected change and expected unchanged objects | |
| Exact executed command or simulation inputs, exit status | |
| Observed result (with units) and independent oracle | |
| Discrepancies and explanation | |
| Functional and negative tests | |
| Cleanup / recovery status and independent check | |
| Reviewer's signoff or reason pending | |

For live storage records retain actual identifiers locally if needed for operational validation; export only redacted or pseudonymized data. A digest is not a way to safely publish a password or sensitive secret. Do not record credentials or copy real configuration files into shared evidence. Compare actual byte sizes and extent counts rather than only rounded display values. The evidence should allow a reviewer to trace the marker from the mounted filesystem through LV, VG, PV, partition and approved disk attachment.

### 12.2 Lesson acceptance gates

| Capability | Required demonstration |
|---|---|
| Conceptual understanding | Unaided explanation of each storage layer, GPT redundancy limits and the difference between filesystem/partition/LVM identifiers |
| Quantitative reasoning | Independently solve the sector and extent arithmetic, including rounding, headroom and a rejected allocation |
| Safe inspection | Correct interpretation of local topology and mount information; no claim that empty fields certify a safe target |
| Simulated workflow | All seven guided cases matched with numerical oracle, at least two additional independent cases, cleanup verified |
| Privileged practical | Actual isolated-device GPT/PV/VG/LV/filesystem/mount/marker/cleanup evidence with instructor signoff; no substitute by paper simulation |
| Recovery judgment | Correct hold decision for unknown target, missing kernel partition, mismatch and failed growth |
| Professional documentation | Reproducible evidence record with environment, actual status, independent checks, discrepancies and recovery coverage |

Do not mark this lesson's live practical complete when only R/F tasks succeeded. The learner may advance through theoretical preparation with the mentor's agreement while clearly tracking the outstanding V gate. Neither reading the lesson nor the author testing a script demonstrates the learner's mastery. The later module mastery assessment must retain these distinctions.

### 12.3 Personal safety check before any supervised mutation

Be able to answer: Which guest? Which attachment? Which storage layer? Which protected objects must remain untouched? How do I know the target is the new scratch object? Is it unused and authorized? What exact installed tool and syntax is planned? What changes on success? What could fail? Where is the independent recovery console? Does the snapshot include this disk? Who independently checked it? How do I verify and clean up? If any answer is unknown, the next action is to investigate or stop, not to execute a command.

## 13. Consolidation and curriculum integration

The most important mental model is that a storage administration operation changes a specific layer, and every dependent layer has separate verification. GPT describes ranges. A PV supplies capacity to a VG. The VG allocates extents to an LV. The LV exposes blocks for a filesystem. The filesystem exposes files via a mount. A disk identity, a filesystem UUID and a mountpoint are not interchangeable. Thick LV allocation consumes VG capacity regardless of filesystem fullness; thin provisioned capacity is conditional on real pool resources. Growth and shrink need different ordering and filesystem-specific support. A validated backup and recovery boundary is required before modifying storage, not after an error.

Keep these recall anchors: `lsblk` = topology; `blkid` = recognized signatures/identifiers; `findmnt` = mounted relationships; `pvs` / `vgs` / `lvs` = allocation and mapping; `df` = filesystem capacity; marker plus independently known content = selected functional data evidence. No command alone authorizes an operation or proves overall recoverability.

Next, [45 — Swap configuration and persistent UUID-based mounts](45-swap-configuration-and-persistent-uuid-based-mounts.md) applies these device and filesystem identity foundations to swap and durable mounting. [46 — NFS and automount awareness](46-nfs-network-filesystems-and-automount-awareness.md) extends the local storage model to remote filesystem dependencies. Return to [Lab 03 — Capacity and inode diagnosis](../Labs/03-disk-capacity-and-inode-diagnosis.md) for filesystem-capacity reasoning, [Lab 08 — Backup and restore drill](../Labs/08-backup-and-restore-drill-in-sandbox.md) for safe recovery evidence, and [Project 03 — Verified dataset backup and disaster recovery](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) for integrated recovery design. Use the [module mastery assessment](../mastery-assessment.md) to track the distinction between theoretical competence, simulation and supervised guest completion. These scheduled supporting files may not yet exist; their declared roles do not imply completion.

**End of lesson 44.**
