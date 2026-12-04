# 14 — lsblk, blkid, findmnt and storage-device inventory

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`  
**Original lesson:** 14 · **Scheduled file:** 14/70  
**Suggested duration:** 3–4 active hours (proposed; additional time for remediation).  
**Scope:** observation, inventory, metadata interpretation and safe storage-selection judgment. No disk provisioning, mounting, formatting, partition-table modification, repair or raw-device writes.

## 1. Purpose and learning outcomes

A training service saves its checkpoints to `/data/models`. An engineer sees a 500 GB disk in a cloud dashboard, but a command executed inside the service container reports an almost-full root filesystem. Is the intended volume actually attached? Is its filesystem mounted at the correct path? Is the service observing the same mount namespace as the administrator? Is the volume identifiable at all from inside the container? These are distinct questions. Choosing a device or directory without answering them can cause data loss, service interruption or incorrect capacity planning.

Lesson 13 taught you how to measure consumption. This lesson establishes **what storage you are measuring**, how the kernel exposes its devices, how filesystem metadata identifies content, and how to establish which filesystem serves an existing path. It prepares you for mounting, partitioning, filesystem recovery and practical storage labs without prematurely performing those operations.

After completing the lesson and demonstrating the independent mastery gate, you should be able to:

- Draw a correct storage stack from physical or virtual media through partitions and optional logical mappings to a filesystem and one or more mount points.
- Interpret block-device nodes, major/minor numbers, device naming patterns and topology without confusing a name with a persistent identity.
- Distinguish filesystem UUID, partition UUID, filesystem label, partition label, disk identifiers and mount identity.
- Use `lsblk` for visible device topology and known properties, `blkid` for scoped metadata identification, and `findmnt` for mount relationships in the current namespace.
- Reconcile device, filesystem and mount evidence with the capacity observations of Lesson 13; identify missing evidence rather than guessing.
- Explain permission limitations, cache freshness, duplicate identifiers, non-block-backed mounts, multi-device mappings and platform differences.
- Produce a sanitized storage inventory with explicit scope, timestamps, exact commands, statuses, confidence and a justified next action.

## 2. Prerequisites, progression and safe admission

| Retrieve previous learning | Required ability |
|---|---|
| [Lesson 02 — virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Distinguish sysfs, procfs and device nodes; inspect metadata without opening arbitrary devices. |
| [Lesson 03 — inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Recognize block special files, symbolic links and filesystem-specific inode identity. |
| [Lesson 13 — capacity](13-df-du-filesystem-capacity-and-inode-usage.md) | Convert bytes to GiB, inspect mounted capacity with `df`, distinguish object and filesystem scope. |
| [Lesson 06 — ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Explain why access to a device node is separately authorized. |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Do not elevate merely to fill missing inventory fields. |

Retrieve Stage 0 storage devices, persistent data, hardware interfaces and virtual machines. Retrieve Module 01 shell quoting, command options, exit statuses and pipelines. If you cannot explain a block device versus an ordinary file or a mount point versus a directory, revisit Lessons 02 and 13 before the lab. Start with the diagrams and predict each command's scope. Read the local `man lsblk`, `man blkid` and `man findmnt` when installed; validate flags against local `--help`. Then perform §9, record actual results, and attempt §11 without notes.

### 2.1 Operational contract

- **R — observation:** approved metadata inspection, no target writes. `lsblk` may ordinarily attempt property collection from devices depending on version and configuration; the guided lab restricts property collection to udev metadata on versions supporting `--properties-by`. `findmnt` reads namespace mount information. `blkid -p` is explicitly a read/probe operation against a single authorized operand; no broad scan.
- **F — fixture-only change:** create and remove only a small ordinary file and private directory allocated by this lab; no device creation, loop-device attachment, or filesystem formatting.
- **V — authorized disposable guest only:** an instructor may supply a previously provisioned scratch filesystem for the optional identification extension. This lesson does not provision or mount it. Obtain the guest authorization and safety briefing first.
- **H — prohibited in this lesson:** whole-device probes with elevated privileges, writing raw block devices, formatting or partitioning, altering labels/UUIDs, device removal, mounting or unmounting, editing fstab, modifying permissions on `/dev`, changing storage services or forcing udev events. Do not use unknown device paths, host devices passed through from a real machine, production or shared storage, or devices with unverified ownership.

Even a read-only probe can disclose metadata, wake storage, encounter errors or delay on unhealthy/remote storage. Authorization is required for the particular target. Do not assume a device's `RO` column, or a mounted filesystem's `ro` option, supplies authorization. Never read an arbitrary `/dev` node to test that it works. Do not escalate after an access failure; record the missing evidence and request an authorized inventory from the responsible owner.

Evidence labels: **D** documented behavior; **I** illustrative output; **S** synthetic model; **E** actual local observation; **P** pending. A successful command is not proof of a complete inventory. Do not post actual serial numbers, WWNs, UUIDs, hostnames, device paths, cloud resource IDs, mount sources/options, username-bearing paths or confidential labels. Use stable aliases within the report (e.g. DISK-A, FS-A) so relations remain verifiable. Keep raw evidence private only where permitted. No screenshot of an entire production storage map. No paid cloud or GPU is needed.

## 3. Foundations: devices, partitions, filesystems and mounts

### 3.1 What is a block device?

A block device provides addressable storage through the kernel block layer. Examples are SATA/SAS disks, NVMe namespaces, virtual disks presented to guests, partition devices, device-mapper volumes and software RAID devices. The kernel can submit reads and writes to ranges of storage; drivers and lower layers implement those requests. A file under `/dev` that is a block special node is an interface to that device, not a regular file containing a copy of the disk. A character device is a different interface (review Lesson 02). The node's `st_rdev` identifies the device by major and minor number; a regular file's `st_dev` identifies the filesystem device associated with that file. They are different fields. A sysfs entry may exist without a corresponding usable node in the process's `/dev`.

A physical disk is actual hardware; a virtual disk is an abstraction backed by host storage, a hypervisor image or cloud volume. In the guest both can look like disks. An NVMe controller can expose multiple namespaces: a visible namespace device is not necessarily an entire physical SSD. The disk size is a logical capacity, not the amount of data currently written or the physical capacity consumed by its backend. Thin provisioning and shared storage further weaken that inference.

### 3.2 A simple stack (I)

```text
Physical media or cloud/VM backing store
                    |
              block device A
                    |
         partition table (GPT or MBR)
           /                    \
   partition A1             partition A2
   filesystem FS-BOOT       filesystem FS-DATA
           |                    |
   mount /boot             mount /data
                                |
                           datasets/model.bin
```

A partition divides an address range into a separately represented logical device. A partition table is metadata describing ranges and identifiers. A filesystem organizes objects, permissions, directory entries and allocation within storage. A mount associates a filesystem (or part of a filesystem) with a path in a mount namespace. A mount point is a location in the namespace, not a disk identifier. The root `/` is the top of the visible path tree, not necessarily the first partition of a disk. A whole-disk filesystem without a partition table is possible; a partition may have no filesystem at all.

A filesystem may be on a logical device rather than directly on a partition:

```text
partition(s) -> RAID / encrypted mapping / LVM logical volume -> filesystem
                          |                                        |
                     optional layers                          one or many mounts
```

The order of optional layers varies by architecture. A mapping can depend on multiple underlying devices, and one underlying device can serve multiple mappings. A filesystem may itself span devices. A bind mount presents an existing tree at another path rather than requiring a new filesystem. A network filesystem (NFS), tmpfs, procfs or overlay mount may have no directly corresponding local block-device row. Do not force these into a disk–partition–mount hierarchy. Lesson 16 owns implementation details of partitions, LVM and RAID; Lesson 15 owns mounting; Lesson 41 owns encryption.

### 3.3 How the three observations fit together

```text
kernel block objects (/sys) + udev properties
            |                     
          lsblk  --> device topology, size, reported properties
            |
       approved readable operand
            |
          blkid  --> recognized signatures, identifiers

kernel mount table for current namespace (/proc/self/mountinfo)
            |
         findmnt --> mount source, target, type, options, mount ID
            |
        existing path --> df / stat --> capacity and object device identity
```

This is a conceptual data-flow diagram: `blkid` does not require `lsblk` as an input, and `lsblk` can independently use libblkid as a fallback. `findmnt` does not probe superblocks by default. Each observation has a scope and time; none is a proof of hardware ownership, storage health, writability, data durability or backup availability. The kernel may change topology or mount state while commands run. Repeat an authorized observation if evidence conflicts; stop if it remains ambiguous.

## 4. Device names, topology and numerical identity

| Typical Linux name (I; not a command operand) | Meaning | Caution |
|---|---|---|
| `/dev/sda`, `/dev/sda1` | Disk through SCSI disk subsystem (including many SATA/USB devices), first partition | Enumeration order can change; not necessarily SATA hardware. |
| `/dev/vda`, `/dev/vda2` | Virtio block disk and partition | Guest-visible, not host hardware identity. |
| `/dev/nvme0n1`, `/dev/nvme0n1p1` | NVMe namespace and partition | Controller/namespace numbering is not globally stable. |
| `/dev/mmcblk0`, `/dev/mmcblk0p1` | MMC/SD block device and partition | Digit-ending parent names typically use `p` separator. |
| `/dev/dm-0`, `/dev/mapper/example` | Device mapper kernel name and a user-friendly mapping alias | Different paths can resolve to the same device. |
| `/dev/md0` | Linux MD software RAID device | Multiple members; not necessarily a separate disk. |
| `/dev/loop0` | Loop device backed by a file | Not automatically spare capacity or a safe scratch target. |
| `/dev/zram0` | Compressed RAM block device | Volatile; not a persistent disk. |

Device names depend on driver, attach order, discovery and configuration. A name that referred to a lab disk yesterday may refer to a different device after a reboot or attach/detach. `KNAME` is the kernel device name; `NAME` is a display name, possibly with hierarchy formatting; `PATH` is a device path reported by the utility. Neither guarantees the path exists or is accessible in your namespace. `PKNAME` is a parent kernel name where provided; a single parent column cannot fully describe a many-to-many storage graph.

The `MAJ:MIN` pair is a kernel device-number representation. Example `259:1` is major 259, minor 1 (decimal), not a capacity, partition UUID, mount ID, or universal serial number. Device numbers distinguish kernel block objects in the relevant running context but can be reused. `/sys/dev/block/<major>:<minor>` may point to a kernel device entry; inspect only metadata, never write sysfs attributes. A mountinfo device pair describes `st_dev` for files on that filesystem and need not identify a physical block device. An overlay mount's `0:...` is a common example. `stat -c '%Hd:%Ld' PATH` shows the major/minor of the filesystem device associated with a GNU stat path; `stat -c '%Hr:%Lr' NODE` reports the special device number in decimal for a device node. The older `%t:%T` reports special-device numbers in hexadecimal, so do not compare those text strings to decimal `MAJ:MIN` without conversion.

### Worked example 1 — units and non-additive rows (I)

A 64 GiB disk contains two partitions, 4 GiB and 59 GiB. It has `64 × 1,073,741,824 = 68,719,476,736` logical bytes. The partitions account for 63 GiB; the remaining 1 GiB may be unpartitioned space, alignment gaps or partition metadata. The displayed sizes alone do not prove how that difference is distributed. Do not add the 64 GiB parent and 63 GiB child rows to claim 127 GiB of storage. A 500 GB decimal disk has 500,000,000,000 bytes, or approximately 465.66 GiB. Compare byte-valued `lsblk -b` output with the provisioned volume in the same units. A matching size is corroboration, never identification by itself.

## 5. Filesystem signatures, types and identifiers

A filesystem usually stores recognizable structures in metadata (often superblocks or format-specific headers). libblkid knows signatures for filesystems and other formats, including swap, RAID members and encrypted containers. Recognizing metadata is not a filesystem consistency test, a data-integrity guarantee, an unlock operation or proof of a mounted filesystem. Old signatures may remain, a filesystem may be inside an encrypted or logical mapping, and several conflicting signatures can make identification ambiguous. Do not erase them to simplify an inventory.

| Type | Typical role | Inventory interpretation |
|---|---|---|
| ext4 | Linux general-purpose filesystem | A recognized ext4 signature does not prove the journal is clean. |
| XFS | Large general-purpose Linux filesystem | Device size and available space are different. |
| Btrfs | Copy-on-write filesystem, subvolumes and possible multiple devices | One filesystem may have multiple member devices and several mounted subvolumes. |
| vfat / exfat / ntfs | Interoperable media or Windows storage | Linux permission semantics and driver support differ. |
| swap | Paging area | Signature is not evidence of activation; no ordinary directory mount. |
| crypto_LUKS / LVM2_member / linux_raid_member | Container or member metadata | Underlying member is not necessarily a directly mountable filesystem. |
| overlay / tmpfs / proc / nfs | Layered, memory, virtual or network-backed mounts | Inspect namespace with `findmnt`; not necessarily a local filesystem signature on a visible block device. |

### 5.1 Identity contract

| Identifier | Identifies | Stability and limitations |
|---|---|---|
| Device name/path | Current device interface | Changes on enumeration or mapping changes; aliases exist. |
| `UUID` | Filesystem or format-level identifier reported by probe | Usually persists across rename/mount changes; may change on reformat or explicit re-identification; clones can duplicate it. Not all formats use RFC UUID strings. |
| `LABEL` | Human-readable filesystem/format label | Optional, may be changed or duplicated. |
| `PARTUUID` | Partition identity from partition table | GPT partition GUID; MBR typically disk-signature/partition-number-derived identifier. Not the filesystem UUID; cloning or partition recreation can alter/duplicate it. |
| `PARTLABEL` | Partition-table label (e.g. GPT partition name) | Optional and nonunique; distinct from filesystem label. |
| `PTUUID` | Partition-table identifier | Identifies the table/disk signature, not one filesystem or partition. |
| Serial, WWN, `/dev/disk/by-id` | Hardware/transport or provisioned device identity as exposed | May be missing, virtualized, duplicated or altered by the provider. Cross-check with the hypervisor/control plane. |
| Mount target, mount ID | Attachment path and kernel mount instance | Namespace-specific; mount IDs can be reused; not durable device identity. |

`/dev/disk/by-uuid`, `by-label`, `by-partuuid`, `by-partlabel`, `by-id`, `by-path` are commonly udev-managed symlink namespaces, where available. They map names to device paths, not independent storage. They may be absent in containers or minimal systems, or not yet updated after discovery. Never assume UUID uniqueness across attached clones. A label or one resolved symlink can be ambiguous; verify independent identity and ownership. `by-path` describes attachment topology, not necessarily the physical disk after replacement. Identifiers in `blkid` low-level output may use `PART_ENTRY_UUID` rather than `PARTUUID`; compare meaning, not field spelling.

### Worked example 2 — identities under changes (I)

Consider partition PART-A, filesystem FS-A, label `training`, device alias DISK-A1, mounted at `/data`. Moving its mount to `/models` changes the target, not inherently the partition or filesystem ID. Renaming the kernel device after re-enumeration changes its path, not necessarily the stored IDs. Reformatting the same partition typically replaces filesystem metadata including its UUID, but does not necessarily change the partition's PARTUUID. Cloning the entire disk can duplicate both stored IDs. These are consequences to reason about, not operations to perform. If two distinct volumes report FS-A, the correct conclusion is **identity collision/uncertain mapping**, not that both refer to the same volume.

## 6. `lsblk` — visible block-device inventory

The util-linux utility reads information from sysfs and ordinarily udev's database, with possible direct probing fallback for properties. Its scope is the visible kernel/metadata environment, which may not equal your namespace's usable storage. It may omit some devices by default. Newly attached devices may have incomplete properties until discovery finishes; do not trigger system-wide udev processing yourself. Coordinate with the owner and repeat the observation when stable.

Syntax: `lsblk [options] [DEVICE ...]`. With no operand it lists visible devices according to defaults; a named operand restricts the query. For a stable schema explicitly choose columns. These examples are command forms; run only in an approved local/guest context. The executable lab below uses `--properties-by udev,none` when supported to prevent fallback probing. On older utilities without the flag, use only topology columns in the automatic lab; filesystem property commands require separate approval for possible reads. Do not assume `-f` is a no-device-read promise.

| Option / command form | Purpose and interpretation |
|---|---|
| `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS` | Roadmap's topology view; names, kinds, sizes, known type and mountpoints. On older releases use `MOUNTPOINT` if plural unsupported. |
| `lsblk -f` | Filesystem-oriented shorthand; fields differ by version. May expose labels, UUIDs, usage, mountpoints. |
| `lsblk -b -o NAME,TYPE,SIZE,MAJ:MIN` | Exact size bytes, device numbers, topology without filesystem signature columns. |
| `lsblk -p -o NAME,TYPE,SIZE` | Show path-like names. A displayed path need not be an accessible block node. |
| `lsblk -l -o NAME,TYPE,SIZE,MAJ:MIN` | Flat view, useful to avoid double-counting tree repetitions. Loses hierarchical relationships. |
| `lsblk -J -b -l -o NAME,TYPE,SIZE,MAJ:MIN` | Explicit flat machine-readable JSON schema; use a JSON parser, not whitespace splitting. |
| `lsblk --list-columns` | Inspect supported columns in newer util-linux versions; older versions list columns in `--help`. |
| `lsblk -o NAME,RO,RM,TYPE,SIZE` | Device flags (read-only, removable) as reported; not a safety authorization or proof of filesystem mount mode. |
| `lsblk --properties-by udev,none -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS` | Newer versions: restrict property acquisition to udev and stop fallback. Unknown fields are expected when metadata is absent. |

`TYPE` describes the kind of block device (`disk`, `part`, `lvm`, `crypt`, `raid...`, `loop`); `FSTYPE` describes recognized content. `SIZE` describes logical device extent, not `df` free space. `MOUNTPOINT` may show just one attachment while `MOUNTPOINTS` can show multiple lines. A blank cell is unknown or not reported within this observation; it does not prove a blank disk, absence of a filesystem, or absence of mounts in all namespaces. Tree formatting can repeat a dependent device below several parents. JSON `children` are present with tree output (and suitable `NAME` or explicit tree selection); a flat list intentionally lacks edges. Do not use shell `eval` on pair output or treat device labels as code.

Example (I; deliberately synthetic):

```text
NAME     TYPE    SIZE FSTYPE     MOUNTPOINTS
vda      disk     64G
├─vda1   part      4G ext4       /boot
└─vda2   part     59G ext4       /
vdb      disk    200G
└─vdb1   part    199G xfs        /data
vdc      disk    200G
```

You can hypothesize that the dataset path `/data` uses the XFS partition; confirm with `findmnt --target` for the actual workload path. You cannot select `vdc` for destructive provisioning just because its fields are blank. It could be an unmounted backup disk, a member device, a restricted device, an incomplete observation, or a device used outside this namespace.

Status interpretation: common util-linux versions return 0 on success, 1 on failure, 32 when no specified devices are found, 64 when only some specified devices are found; check installed manual for release differences. An empty successful inventory is possible. Record error messages and distinguish failed collection from zero visible rows. Avoid parsing default terminal formatting in scripts or silently ignoring failed commands.

## 7. `blkid` — scoped signature and identity inspection

`blkid [options] DEVICE` uses libblkid to identify content and metadata tags. It is not a general device health monitor. Ordinary unprivileged invocation may use cached, unverified data instead of opening the device. The low-level `-p` mode bypasses cache and needs the ability to read the approved operand. Do not use bare `blkid` here because that may enumerate/probe more than the intended target. Do not use sudo to overcome missing access. An authorized storage administrator can obtain the necessary evidence in a controlled environment.

The following are documented command forms, not instructions to substitute a guessed disk. `APPROVED_OPERAND` means an independently authorized lab device or ordinary image file. There is no universally safe block-device name.

| Form | Meaning |
|---|---|
| `blkid APPROVED_OPERAND` | Report identifiers; ordinary mode may use cached results. |
| `blkid -s UUID -o value APPROVED_OPERAND` | Select UUID tag and print value; missing tag means that identifier is unavailable; `-s` filters output but does not itself determine exit status. |
| `blkid -p -o export APPROVED_OPERAND` | Low-level read-only metadata probe without cache; line-oriented tags, including partition metadata where applicable. |
| `blkid -p -s TYPE -o value APPROVED_OPERAND` | Restrict reported tags to recognized TYPE. |
| `blkid -c /dev/null APPROVED_OPERAND` | Normal mode without persistent cache; does not bypass permissions or guarantee successful identification. `/dev/null` here is a cache setting, not the device being probed. |
| `blkid --list-filesystems` | List signature formats supported by installed utility, not actual filesystems on this computer. |

Illustrative output (I, placeholders are not executable):

```text
/dev/lab-example: LABEL="datasets" UUID="FS-A" TYPE="xfs" PARTUUID="PART-A"
```

This indicates recognized metadata reported by the utility; FS-A and PART-A identify different layers. Some output formats escape special characters. Do not `source` export output or blindly substitute a returned path into an administrative command. A cache hit can be stale. A positive fresh signature still does not establish mount state or physical ownership. A device can be listed by `lsblk` but unreadable by `blkid` due to absent nodes, permissions, cgroup/device access rules or security policy.

| Common blkid status | Interpretation and next step |
|---|---|
| 0 | Device identification succeeded; the requested output tag may still be absent because `-s` does not determine exit status. Inspect fields. |
| 2 | Nothing identified or requested token unavailable, possibly because metadata is absent or inaccessible. Do not infer the device is empty or safe to overwrite. |
| 4 | Usage or other error; inspect diagnostic and manual. |
| 8 | Ambiguous signature detection in low-level probing mode; stop and escalate. |

Status conventions are util-linux-specific. Never resolve ambiguity by writing labels or clearing signatures. For the core experiment we use a newly created 1 MiB sparse ordinary file known to be blank and read it through `blkid -p`; status 2 in that specific controlled case is expected. This is not a physical-device test. No positive signature fixture is fabricated by overwriting real storage.

## 8. `findmnt` — active mount topology and reconciliation

### 8.1 What is observed?

`findmnt` reads mount information (by default kernel mount information, commonly `/proc/self/mountinfo` in util-linux). A mount namespace determines the mount tree visible to a process. The kernel mountinfo format contains mount ID, parent ID, filesystem `major:minor`, root within the filesystem, mount point, per-mount options, optional fields, a separator, filesystem type, mount source and superblock options. Optional fields vary; use a real parser rather than splitting arbitrary output. The mount ID describes one mount instance in context, not a UUID. A mount's `FSROOT` may be a subdirectory or subvolume rather than `/`. Bind mounts and layered storage complicate simple device relationships.

| Command | Meaning |
|---|---|
| `findmnt --target . -o TARGET,SOURCE,FSTYPE,OPTIONS` | Roadmap example: containing filesystem for existing current path. Options may contain sensitive details; inspect locally only. |
| `findmnt -n -T / -o TARGET,SOURCE,FSTYPE,MAJ:MIN` | Root path's containing mount, explicit fields, no header. |
| `findmnt --mountpoint /data -o TARGET,SOURCE,FSTYPE` | Exact mount-point lookup, not a search for its enclosing mount. Only use a known approved path. |
| `findmnt -S APPROVED_SOURCE -o TARGET,SOURCE,FSTYPE` | Find matching mount sources; may return multiple rows or none. |
| `findmnt -o TARGET,SOURCE,FSTYPE` | Current visible mount tree; inspect privately within approved scope. |
| `findmnt -T . -o TARGET,FSTYPE,ID,MAJ:MIN,FSROOT` | Mount-instance and filesystem context; check column support. |
| `findmnt -J -T . -o TARGET,SOURCE,FSTYPE,MAJ:MIN` | Structured output for parsing without relying on terminal spacing. |
| `findmnt -T . -o TARGET,VFS-OPTIONS,FS-OPTIONS` | Distinguish per-mount from filesystem-level flags where supported. |
| `findmnt --fstab -o TARGET,SOURCE,FSTYPE,OPTIONS` | Configuration intention in the readable fstab, not proof of active attachment. Optional authorized observation only; Lesson 15 owns validation and editing. |

Prefer explicit `--target`, `--mountpoint`, and `--source` rather than ambiguous positional arguments. `-T` can resolve an existing file/directory to its containing mount; `-M` selects only the named mountpoint. A directory can exist without being a mountpoint. A symlink may resolve to a different mount; inspect the real workload path in the actual runtime context. `SOURCE` may include an appended filesystem-root component (e.g. a bind or Btrfs subvolume) or an abstract source such as `overlay`. Source does not have to be a device node. The same filesystem can be mounted in multiple places. `OPTIONS` combines reported options; `rw` is not proof your user can write. `ro` does not universally prove underlying media receives no writes (Lesson 15). Avoid the blocking `--poll` mode for a bounded inventory. No alternate process namespace inspection without authorization.

A `findmnt` exit status of 0 means a matching result was reported for ordinary queries; 1 can mean no match or an error. Inspect the actual diagnostic. Do not automatically interpret 1 as a missing mount. Compare known existing paths and exact mountpoint selection. Read-only observation of fstab can reveal configured but unmounted filesystems or stale configuration; do not edit it in this lesson. Configuration fields and recovery are covered next.

### 8.2 Reconciliation workflow

1. Identify the actual approved workload path, time, user and namespace. Run `findmnt --target` first for path-based diagnosis; capture target, type, mount ID and filesystem device pair.
2. Compare the pair to `stat` on that existing path where supported. Use Lesson 13's `df` on the same path to establish available capacity; record units and status. Mount changes between commands require a repeat and explicit uncertainty.
3. Inspect `lsblk` topology with explicit columns and appropriate property policy. Compare a simple block-backed mount's source and `MAJ:MIN` against the relevant block-device row. Do not expect an overlay/network mount to have a matching block-device row. For a complex mapping, follow all authorized parent/holder relationships, not just one parent.
4. If approved and accessible, identify the one candidate's signature with `blkid`; record normal/cache versus direct probe. Cross-check with `lsblk` properties and mount type. If unavailable, write P, not an invented UUID.
5. For any later state-changing operation, require a separate admission: authorized guest/hypervisor or provider identity, attached volume ID, expected size in bytes, serial/WWN or equivalent independent identifier, current use/mount/holders, backup and recovery plan. Check namespace and owner. A matching UUID or device name alone is insufficient. **This lesson never authorizes formatting or mounting.**

### Worked example 3 — interpreting an overlay (I)

A restricted container reports device rows `disk-A 64 GiB`, `disk-B 200 GiB`, neither with filesystem properties. `findmnt -T /work` reports source `overlay`, type `overlay`, pair `0:55`. Neither device has that pair. This is not a contradiction: devices are kernel objects, mounts are namespace attachments. You can report the containing filesystem type and capacity, but cannot map the overlay's backing store to a physical device from this evidence alone. A missing device node prevents scoped probing. Ask the platform owner for the deployment's volume mapping and host-side inventory; do not search the host or attempt to enter another namespace.

## 9. Guided controlled practical investigation

**Goal:** establish live topology, compare mountpoint and containing-path lookup, cross-check filesystem-device numbers, safely test a negative signature probe, and produce an evidence summary. No raw-device probe is part of the executable core. Each fence below is one checkpoint of a single Bash subshell. Save the eight fences in order into a private lab script and syntax-check with `bash -n` before running as an ordinary user; do not run isolated fences outside the subshell. You may also review and enter all blocks in order in a single interactive Bash session (the opening subshell runs only after its closing parenthesis). The commands require GNU coreutils and util-linux; local approved synthetic workspace only. Stop on unexpected diagnostics. Outputs are local evidence, not to be shared unredacted. Expected values marked I are illustrative, not your machine's values.

### Checkpoint 1 — admission (R/F)

Before running, confirm permission to inspect visible device topology and root/home/proc mount metadata in this environment. Choose a local disposable home, with no shared or production content in the lab's private directory. The program refuses root, nonzero effective/permitted capabilities and inadequate available space. The 16 MiB threshold is a proposed lab safety margin, not a production standard. The file has a 1 MiB logical length; actual allocation may differ.

```bash
(
set -euo pipefail
export LC_ALL=C
umask 077
for c in id awk grep lsblk blkid findmnt stat df mktemp chmod truncate sha256sum rm rmdir; do
    command -v "$c" >/dev/null || { printf 'Missing %s; stop\n' "$c" >&2; exit 1; }
done
[[ $(id -u) != 0 && $EUID != 0 ]] || { echo 'Non-root only' >&2; exit 1; }
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status
cd -- "$HOME"
[[ -d . && -O . && -w . && -x . ]]
avail=$(df -B1 --output=avail . | awk 'NR==2 {print $1}')
[[ $avail =~ ^[0-9]+$ && $avail -ge 16777216 ]]
lab=$(mktemp -d -- "$PWD/linux-inventory-lab.XXXXXXXX")
[[ -d $lab && ! -L $lab && -O $lab ]]
chmod 00700 -- "$lab"
[[ $(stat -c '%a' -- "$lab") == 700 ]]
identity=$(stat -c '%d:%i' -- "$lab")
cd -- "$lab"
lsblk --version
blkid --version
findmnt --version
printf 'PASS 1: admission and private fixture\n'
```

`awk` checks that both capability fields exist and are all zero. The fixture path must be newly created; no preexisting path is used for writes. The private mode removes inherited special bits in GNU chmod's explicit five-digit directory syntax. If setup fails after allocation, stop and review the exact newly allocated path with the instructor rather than recursively removing anything. Do not use a global cleanup trap that could operate on an unverified path. Expected: version output and one PASS marker. Exact release may differ.

### Checkpoint 2 — topology without filesystem probing (R)

Predict a list of device types and sizes, possibly empty. Use explicit columns that need no signature fields; on supporting releases explicitly disable filesystem/partition property probing with `--properties-by none`. The Bash array holds zero or two separate arguments; quoted expansion preserves each argument. Record status. `lsblk` may still expose kernel-level metadata even if `/dev` nodes are inaccessible. Never open device nodes from the output.

```bash
property_args=()
if [[ $(lsblk --help) == *--properties-by* ]]; then
    property_args=(--properties-by none)
fi
lsblk "${property_args[@]}" -o NAME,TYPE,SIZE,MAJ:MIN
lsblk "${property_args[@]}" -b -l -o NAME,TYPE,SIZE,MAJ:MIN
lsblk "${property_args[@]}" -J -b -l -o NAME,TYPE,SIZE,MAJ:MIN
printf 'PASS 2: explicit topology and JSON observations\n'
```

Expected: normal table, flat byte table and JSON, all successful; empty inventory is not failure by itself. Compare sizes and avoid summing parent and child. If JSON is unsupported, stop the exact lab, mark that feature P and perform a separately documented manual observation. Do not silently change schema. A JSON parser is optional later, not a prerequisite for this lesson.

### Checkpoint 3 — known filesystem properties without fallback probe (R)

On supporting util-linux versions constrain property acquisition to udev data; the `none` method stops further fallback. Check the help and manual before proceeding. On older versions deliberately skip these property views in the automated core: their defaults may perform device reads. The safe topology from checkpoint 2 remains useful. A skipped checkpoint is not a live property verification pass.

```bash
help=$(lsblk --help)
if [[ $help == *--properties-by* ]]; then
    if lsblk --properties-by udev,none -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS; then
        :
    else
        echo 'Plural mountpoint view failed; inspect local manual before fallback' >&2
        exit 1
    fi
    lsblk --properties-by udev,none -f
    printf 'PASS 3: restricted property views\n'
else
    printf 'PENDING 3: no properties-by flag; no fallback probe\n'
fi
```

Expected: property columns can be empty. If `MOUNTPOINTS` is unsupported but `--properties-by` is available, a separately reviewed manual query with `MOUNTPOINT` may replace the plural view; record the version and changed semantics. Do not retry without the property constraint. Local `lsblk -f` is not a substitute for independent signature probing. Record whether known type or identifier is available, not guessed.

### Checkpoint 4 — root, lab and proc mounts (R)

Predict the containing mount for `/`, the lab directory, and a known procfs file. Print only scoped fields; the full OPTIONS view is for private observation and may include paths or secrets. Do not publish its raw output. If the root or proc observation is not authorized, omit this lab rather than entering a wider namespace.

```bash
findmnt -T / -o TARGET,SOURCE,FSTYPE,MAJ:MIN,ID
findmnt -T . -o TARGET,SOURCE,FSTYPE,MAJ:MIN,ID
findmnt -T . -o TARGET,SOURCE,FSTYPE,OPTIONS
findmnt -T /proc/self/status -o TARGET,SOURCE,FSTYPE,MAJ:MIN
findmnt -J -T . -o TARGET,SOURCE,FSTYPE,MAJ:MIN
printf 'PASS 4: scoped mount lookups\n'
```

Expected: root and lab may be on the same or different filesystems; `/proc/self/status` normally resolves to procfs, but masking/overmounts are possible. Record actual source/type locally, including any discrepancy. Do not assume a separate mount just because a path starts with `/home`. If a remote filesystem is in scope, avoid a lab there without explicit authorization and suitable time bounds.

### Checkpoint 5 — exact mountpoint versus containing path (R)

The newly allocated ordinary directory should not itself be a mount point. Compare an expected no-match result with the successful containing path lookup. Check the reason: `findmnt` uses status 1 for no match as well as errors. A diagnostic on stderr is a stop condition, not a no-match proof.

```bash
[[ -d $lab && ! -L $lab && $(stat -c '%d:%i' -- "$lab") == "$identity" ]]
if exact=$(findmnt -n --mountpoint "$lab" -o TARGET 2>&1); then
    printf 'Unexpected exact mountpoint: stop\n' >&2
    exit 1
else
    rc=$?
    [[ $rc == 1 && -z $exact ]] || { echo 'Unexpected mount lookup diagnostic' >&2; exit 1; }
fi
containing=$(findmnt -n -T "$lab" -o TARGET)
[[ -n $containing ]]
printf 'Exact status=%s; containing mount exists\n' "$rc"
printf 'PASS 5: exact versus containing query\n'
```

Expected: 1 and empty output for exact lookup, successful containing query. This conclusion uses the known freshly created directory and corroborating mount result; a nonzero exit status alone would not suffice. Stop if a mount appeared unexpectedly.

### Checkpoint 6 — bounded signature probe of a known blank file (F/R)

Create only a new regular file inside the admitted fixture, not a device. `truncate` sets logical size; it can destroy content if pointed at an existing file, so we first create exclusively with noclobber and verify the path. This is a small sparse file, not a formatted image. It demonstrates the difference between a successful identification and no recognized signature. Record the expected status before running. No access to protected block devices is needed.

```bash
image="$lab/blank.img"
[[ ! -e $image && ! -L $image ]]
( set -o noclobber; : > "$image" )
[[ -f $image && ! -L $image && -O $image ]]
truncate -s 1048576 -- "$image"
[[ $(stat -c '%s' -- "$image") == 1048576 ]]
image_identity=$(stat -c '%d:%i' -- "$image")
before=$(sha256sum -- "$image")
if probe=$(blkid -p -o export "$image" 2>&1); then
    echo 'Unexpected signature in blank fixture: stop' >&2
    exit 1
else
    probe_rc=$?
    [[ $probe_rc == 2 && -z $probe ]] || { echo 'Unexpected probe error: stop' >&2; exit 1; }
fi
[[ $(sha256sum -- "$image") == "$before" ]]
[[ $(stat -c '%d:%i' -- "$image") == "$image_identity" ]]
printf 'Blank file probe status=%s; content unchanged\n' "$probe_rc"
printf 'PASS 6: negative signature and integrity check\n'
```

Expected: no signature, status 2, SHA-256 and file identity unchanged. This proves only the observed result and content integrity of this known fixture; it does not prove a device with status 2 is blank or safe. It is not a test of cache staleness or of a positive filesystem identifier. Hash comparison measures file content, not all metadata (e.g. atime). No real-device probe or filesystem creation occurred.

### Checkpoint 7 — cross-check mount identity and capacity (R)

GNU stat provides the filesystem device numbers in decimal; compare with a `findmnt` column in raw output (`-r`). `-n` removes headers but does not remove column padding. A mismatch can be caused by a mount change, platform semantics or utility limitations. Do not force equality or infer backing disk. Then inspect capacity for that same path. The lab does not parse arbitrary untrusted labels or mount-option strings.

```bash
pair=$(findmnt -nr -T . -o MAJ:MIN)
stat_pair=$(stat -c '%Hd:%Ld' -- .)
[[ $pair =~ ^[0-9]+:[0-9]+$ && $stat_pair =~ ^[0-9]+:[0-9]+$ ]]
[[ $pair == "$stat_pair" ]] || { echo 'Mount/device observation mismatch: stop' >&2; exit 1; }
findmnt -n -T . -o FSTYPE
printf 'Filesystem major:minor corroborated: %s\n' "$pair"
df -B1 --output=size,used,avail,pcent .
df -i .
printf 'PASS 7: scope and capacity corroboration\n'
```

Expected: equal device pair for the same path in a stable ordinary Linux mountinfo environment; actual capacity and inode counters are variable. The filesystem pair may not be present in `lsblk` at all. Record that fact instead of assuming the corresponding block device is missing. No attempt to derive host physical capacity is made.

### Checkpoint 8 — exact cleanup and verification (F)

After recording privately, remove only the exact known ordinary image, then remove the empty private directory. Verify identities again, not just a path prefix. If the directory contains unexpected entries or becomes a mountpoint, stop. A user with concurrent access could still race checks; the fresh private workspace and absence of competing writers are required. No recursive deletion.

```bash
[[ -d $lab && ! -L $lab && -O $lab && $(stat -c '%d:%i' -- "$lab") == "$identity" ]]
[[ -f $image && ! -L $image && -O $image && $(stat -c '%d:%i' -- "$image") == "$image_identity" ]]
if exact=$(findmnt -n --mountpoint "$lab" -o TARGET 2>&1); then
    echo 'Unexpected mount: stop cleanup' >&2; exit 1
else
    rc=$?; [[ $rc == 1 && -z $exact ]]
fi
rm -- "$image"
[[ ! -e $image && ! -L $image ]]
cd -- "$HOME"
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]]
printf 'PASS 8: known fixture removed and absence verified\n'
)
```

If any checkpoint failed, keep the exact lab path private, verify the directory and known file ownership, identity and mount status, and obtain instructor review before manual cleanup. Do not run the final block blindly from a different shell or after unknown state changes. A successful cleanup removes the synthetic namespace entries; it is not a proof of physical erasure. Nothing in the lab requires rollback of system configuration.

### 9.1 Optional approved VM positive-signature investigation (P until executed)

Use only a pre-provisioned clean scratch filesystem supplied by the instructor in an admitted, disposable VM. Its independent hypervisor identity, expected capacity, label/UUID (if known), owner, device mapping and authorization must be recorded. No mounted production device, no host passthrough, no system disk, no real secret data. No creation, formatting, mounting, unmounting or access-control changes in this lesson. A supplied ordinary filesystem image can instead be used for a direct read-only signature probe, after verifying it is an instructor-approved regular file. The instructor may provide existing probe evidence if access is unavailable; mark as D/I, not E.

Manual sequence (not an executable script; no guessed operands):

| Action | Prediction / evidence |
|---|---|
| Record hypervisor volume identity and expected bytes before looking at Linux names | Independent source of expected device identity. |
| Inspect restricted `lsblk` topology and properties, using known columns | Identify candidate and parent/holder context; compare expected bytes; if absent or ambiguous, stop. |
| Confirm exact approved operand type and readability under authorized ordinary identity | No changing node permissions or invoking sudo. |
| Run `blkid -p -o export` with that one verified operand | Capture status, TYPE, UUID/label and relevant partition tags; sanitize. Compare to expected signature. |
| If the instructor supplied an already-mounted scratch filesystem, use `findmnt -T` on its known path | Reconcile source/type/pair with the identified storage; do not mount it yourself. |
| If not mounted, report that no matching visible mount has been observed | No inference about other namespaces. |
| Record disagreements, duplicated IDs, access errors and owner confirmation | Stop if uncertain. No repair. |

Expected: positive signature only if supplied content is recognized and readable, with status 0; no assumption that all tags exist. Distinguish `PART_ENTRY_UUID` output in low-level mode. If a direct signature conflicts with cached properties, record both and time, obtain owner confirmation, and do not change metadata. Scope is identification only. Full device selection and mounting procedure is owned by Lessons 15 and 44. No system changes to roll back; release instructor-provided scratch access according to its owner, not through ad hoc administrative commands.

## 10. Troubleshooting, compatibility and engineering applications

### 10.1 Diagnostic decisions

| Observation | Plausible explanation | Safe discriminating observation | Stop condition |
|---|---|---|---|
| `lsblk` lists disk, `/dev` node absent | Sysfs visible but node hidden/absent, restricted container | Metadata-only node existence/type check, owner-provided mapping | Do not create a node or request elevated access. |
| Blank FSTYPE or UUID | Missing udev data, unsupported metadata, unmounted or unreadable device | Confirm property policy/version and one approved probe if permitted | Never infer unused disk. |
| `blkid` status 2 | Unknown signature, missing requested tag, unreadable operand | Confirm authorized operand and mode; compare diagnostic | No automatic formatting. |
| `blkid -p` status 8 | Colliding signatures | Preserve evidence and request expert review | No signature erasure. |
| `findmnt --mountpoint` empty | Path not a mountpoint, or error | `findmnt --target` on known existing path, inspect status and diagnostic | No mounting to make output match expectation. |
| `findmnt` source is overlay/tmpfs/network | Layered, non-block or remote mount | Namespace and deployment mapping from owner | Do not invent block-device relationship. |
| Filesystem pair differs between observations | Race, stacked filesystem, namespace/context difference | Repeat same-context path lookup with timestamps | Stop if unexplained. |
| Duplicate filesystem UUID | Clone or multi-device filesystem | Topology, independent physical/provisioned IDs and owner confirmation | No automatic first-match selection. |
| Capacity differs from provisioned disk size | Partition extent, filesystem metadata, reserved space, thin provisioning | Compare byte-sized block extent and `df` for same mount | Do not resize in this lesson. |
| Two rows appear to be same physical disk | Multipath/RAID or repeated topology | Verify stable identifiers and mapping graph with owner | Never sum raw tree rows. |
| `rw` but app cannot write | Permissions, ACL, quota, security or lower-layer issue | Lesson 06/09 and capacity checks for actual identity | No broad chmod/sudo workaround. |

### 10.2 Platform compatibility

| Environment | Expectation and limitations |
|---|---|
| Native Linux | Sysfs and udev generally provide inventory, but node access, tool versions and security policy vary. |
| Full Linux VM | Guest disk identities are virtualized; compare guest metadata with hypervisor or provider attachment record. Guest cannot assume host device names. |
| Container | Mount namespace and device policy may expose different views: host kernel sysfs rows, overlay root and restricted `/dev` can coexist. Container root is not proof of host storage control. |
| WSL 2 | Linux runs with virtualization and virtual disks; Windows-mounted paths may not map to Linux block-device rows. Host physical volumes require separate authorized attachment procedures, outside this lesson. |
| WSL 1 / minimal Linux / BusyBox | Different kernel/interfaces and utility implementations; flags, columns and visibility may be absent. Do not treat commands as universal. |
| Cloud instance | Provider volume ID, hypervisor mapping, region/account and attachment record may be necessary; identical capacity does not distinguish volumes. No cloud resources need to be created. |
| Remote filesystems | Current mount source may be remote; local block inventory cannot establish server-side storage. Metadata or capacity queries can stall; coordinate with owner. |

All live results are environment-specific. Use local manuals and `--help`, document distribution/versions, and separate unsupported options from runtime denial. `lsblk --properties-by` is not universal; fallback to restricted topology and request separate permission for other properties. `findmnt -J` and explicit columns are useful for automation; scripts should validate JSON schema, status, empty arrays, null fields, repeated IDs and changed topology. Do not parse `lsblk` tree glyphs, unquoted whitespace or shell-evaluate metadata. Use noninteractive time bounds at orchestration level for potentially slow authorized inventories. A race-free guarantee requires coordination; these utilities alone do not provide one.

### 10.3 Applications and trade-offs

| Domain | Example engineering judgment |
|---|---|
| Software/backend engineering | Verify that application state is on the intended persistent mount before deployment; directory existence is insufficient. |
| Data engineering | Distinguish staging filesystem from intended dataset volume; correlate path, filesystem type, available capacity and ownership. |
| DevOps/SRE | Detect mount drift or unexpected root-filesystem growth before restarting services. Preserve incident evidence; avoid mounting over live data. |
| Platform/cloud engineering | Join provider attachment identity with guest inventory, maintain redacted inventory and detect ambiguous clone UUIDs. |
| ML/MLOps | Verify checkpoint and feature-store mounts in the actual training process namespace; disk size alone cannot guarantee headroom. |
| GenAI/AI infrastructure | Model cache and vector-index data may grow on root rather than persistent volume; inventory first, then choose storage with capacity and retention requirements. |
| Distributed systems | Remote or replicated storage may not have one local device per logical filesystem; map through platform documentation and owner inventory. |

Trade-offs: topology-only inspection is inexpensive and least privileged but lacks signature evidence. Cached metadata can be fast yet stale. Direct scoped probing can improve confidence but requires authorization/readability and can be expensive on impaired devices. Persistent IDs reduce name drift but are not guaranteed unique. JSON improves machine parsing but schema and columns must be versioned. Exposing too much inventory harms confidentiality. Corroborated identity and explicit uncertainty are more valuable than a long unverified list. Inventory is a snapshot, not ongoing monitoring or a recovery plan.

### Worked example 4 — dataset volume decision (I)

A synthetic provider record describes a 200 GiB volume (214,748,364,800 bytes) approved for training. In the guest two disk rows each report that size. A 199 GiB filesystem mounted at `/data` has 150 GiB available, and the root filesystem has 20 GiB available. A planned dataset is 90 GiB, checkpoints 30 GiB, temporary working space 10 GiB; the estimated total is 130 GiB. If all three allocations occur simultaneously on `/data`, nominal headroom after the job is 20 GiB (`150 - 130`). On root, headroom is insufficient. Before deciding, corroborate the workload's actual path and provider identity, quotas, filesystem allocation behavior and growth allowance. The 20 GiB estimate is not a guarantee; reservations, other workloads and temporary duplication can reduce it. Equal disk sizes alone cannot choose between the two candidates. No administrative operation is authorized by this arithmetic.

## 11. Independent exercises (no solutions supplied)

Attempt without notes first. Use synthetic examples or the admitted read-only environment only. Record predictions, command status and deviations. Explain your reasoning without AI-generated answers; never expand the scope merely to obtain a preferred output.

1. Draw a disk with two partitions and one filesystem per partition, with one filesystem mounted at two paths. Mark which object each identity describes.
2. Draw a logical volume depending on two physical partitions. Explain why a flat inventory is insufficient to establish relationships.
3. Classify `nvme2n1p3`, `vdb1`, `dm-2`, `loop4` and `zram0`. Identify which inference is unsupported by a name alone.
4. Compare a 750 GB decimal volume with a 700 GiB volume in bytes and GiB. Explain why comparing displayed rounded values is unsafe.
5. Given a 128 GiB parent disk and child partitions of 10 and 117 GiB, compute the unaccounted logical extent and explain why the sum of all three rows is not capacity.
6. Predict which identifiers may change after re-enumeration, remount, reformat and cloning. Distinguish filesystem UUID and PARTUUID.
7. In an approved environment, design an explicit-column topology command and a flat JSON query. Describe how empty arrays, duplicate rows and null properties should be handled.
8. Explain how to constrain property gathering or fall back to topology-only collection on an older `lsblk`. Do not execute an unconstrained probe.
9. Given a cached UUID result, a fresh probe status 2 and an accessible mount, propose three hypotheses and the evidence required to resolve them. Do not modify the device.
10. Predict the outcome of containing-path versus exact mountpoint lookup for an ordinary subdirectory. Demonstrate in a fresh private workspace and record diagnostic evidence.
11. Map root and the lab path using `findmnt`, corroborate `MAJ:MIN` with `stat`, and compare with authorized `lsblk` output. If no row matches, explain what remains unknown.
12. Two equal-sized disks have duplicate FS UUIDs, and a training job has 90 GiB of planned writes. Build a stop/go checklist for an authorized future selection, including independent provider identity, current mount/holder state, capacity and recovery. Do not actually select a destructive target.
13. Write a one-page redacted inventory report for a container with visible device rows and an overlay root. Explain why this does not establish host storage identity; state the next safe request to the platform owner.

## 12. Evidence, mastery and downstream handoff

### 12.1 Inventory report template

Fill with actual authorized observations; use `unknown` or `not tested` where appropriate. Do not invent devices, IDs or mount mappings. Keep raw evidence local; the shared report should use consistent aliases rather than real values.

```text
Inventory purpose / authorization:
Environment (native/VM/container/WSL), distro, utility versions:
Observation time, namespace scope (current process), effective user class:
Expected device identity from owner/provider (redacted or unavailable):
Device table: alias | type | size bytes | MAJ:MIN alias | parent/holder context
Properties: alias | FSTYPE | UUID alias | PARTUUID alias | source of metadata
Mount table: approved path alias | containing target | source alias | type | mount ID alias
Capacity: path alias | size/used/available bytes | inode counters/unknown
Command evidence: command with sanitized operands | status | observed summary | D/I/S/E/P
Cross-checks: matching pairs/types, conflicting or missing fields, freshness:
Risk judgment: what is established, what is not, whether to stop:
Next authorized action and responsible owner:
Fixture cleanup / no target modifications:
```

Separate observed raw facts from interpretation. State whether properties were from udev, normal cached `blkid`, direct approved probe or unavailable. A mount/source mismatch must be explained or labeled unresolved. Do not mark an unknown field as zero, a blank filesystem as unformatted, or an overlay mount as a physical disk.

### 12.2 Proposed mastery gate (20 points)

| Assessment | Points | Evidence |
|---|---:|---|
| Storage-stack and identity explanation | 4 | Accurate diagrams; device name vs UUID vs PARTUUID vs mount. |
| `lsblk`, `blkid`, `findmnt` scope and status interpretation | 4 | Commands, input requirements, failure reasoning and safe limits. |
| Live guided core and independent path mapping | 4 | Actual evidence, negative probe, exact/containing comparison, cleanup; clearly mark unavailable tests. |
| Reconciliation, units and dataset decision | 4 | Correct calculation, no double-counting, explicit ambiguity handling. |
| Redacted inventory, compatibility and operational judgment | 4 | Complete report, independent identities, safe next action. |

Proposed threshold: at least 16/20, with no safety-critical error, correct explanation of all four required identifiers, actual root/lab-path mapping where supported, and cleanup evidence. If an environment lacks a required core utility, use a documented alternate approved VM before claiming practical mastery; a simulation can establish conceptual mastery but not live-tool mastery. The optional positive-signature extension remains pending until an admitted operand is available; report that distinction. Score is a learning design choice, not an official certification. No learner has been assessed merely because author-side examples ran successfully.

Mandatory safety gates: no unapproved device probing, no privileged execution, no configuration change or device writes, no fabricated/unsanitized evidence, no unsafe selection by name/size/UUID alone. Any violation requires remediation and re-assessment. Be able to explain the difference between the three tools without notes before advancing.

### 12.3 Handoff and boundaries

Reuse this inventory in [Lesson 15 — mount, umount, fstab and safe read-only mounts](15-mount-umount-fstab-and-safe-read-only-mounts.md), [Lesson 16 — partitions, filesystems, LVM and RAID](16-partitions-filesystems-lvm-and-raid-awareness.md) and [Lesson 17 — filesystem checks](17-filesystem-checks-fsck-and-offline-recovery-awareness.md). Later [Lesson 44 — practical GPT/filesystems/LVM](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) requires an independently admitted disposable storage environment. Review [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) before any future storage mutation. Carry the scoped capacity evidence into [Lab 03 — disk capacity and inode diagnosis](../Labs/03-disk-capacity-and-inode-diagnosis.md) when scheduled. Keep the distinction between inventory, configuration, repair, durability and backup; do not execute downstream operations ahead of their admission gates.

**End-of-lesson checkpoint:** Explain what the kernel device view, signature metadata and mount namespace each establish. Identify a safe next action when the three disagree. Submit actual observations and uncertainties; do not treat successful author testing as learner completion.
