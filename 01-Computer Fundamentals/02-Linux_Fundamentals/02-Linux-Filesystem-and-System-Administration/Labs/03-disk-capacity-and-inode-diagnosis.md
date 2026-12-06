# Lab 03 — Disk capacity and inode diagnosis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Labs/03-disk-capacity-and-inode-diagnosis.md`  
**Scheduled file:** 53/70  
**Type:** R — read-only observation; F — bounded private fixture changes; S — simulated incidents.  
**Suggested effort:** 3–4 hours, including independent practice and evidence review.

## 1. Mission, prerequisites and outcomes

A model-training worker reports that it cannot create its next checkpoint. The storage dashboard appears to show free space, but a directory report does not explain the failure. Your assignment is to determine what each measurement actually represents before requesting more storage or deleting anything. You will inspect the mounted filesystem serving a known path, compare allocated and apparent file sizes, count inode identities, demonstrate a file surviving the removal of its last name while an open descriptor remains, and classify fictional near-full filesystems. The final deliverable is a reproducible capacity report, not a system cleanup or a performance benchmark.

Read [Labs/README.md](README.md) before formal learner execution. If it is absent, admission remains pending; a mentor may separately review these self-contained instructions in an authorized isolated environment. Reuse [Lab 01](01-filesystem-map-and-inode-inspection.md) for the directory/inode model and [Lab 02](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) for access and least-privilege reasoning. Do not assume either is mastered merely because its file exists.

| Associated theoretical lesson | Knowledge applied here |
|---|---|
| [13 — df, du, filesystem capacity and inode usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Bytes, allocated blocks, inode pressure and scope |
| [14 — lsblk, blkid and findmnt](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Device topology versus active mount mapping |
| [15 — mount, umount and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Existing mounts, obscured paths and persistence boundaries |
| [16 — partitions, filesystems, LVM and RAID](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | Layers and capacity accounting |
| [17 — filesystem checks and offline recovery](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | Why diagnosis is not permission to run repair |
| [18 — sync and durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Why observed allocation and readback are not durability proof |

Before starting, recall Stage 0 binary units, storage devices, filesystems and process descriptors, and Module 01 Bash quoting, functions, exit status and simple arithmetic. Explain the difference between a pathname and an inode, between an inode and a physical sector, and between a process's open file and a directory entry. Review the relevant prerequisite if uncertain. No Python, networking, GPU or cloud account is required.

### Learning outcomes

1. Identify the storage layer and mounted filesystem for an application path without guessing from a device name.
2. Collect comparable `df` block and inode reports in explicit units, and compute utilization with the appropriate denominator.
3. Use `du` and `stat` to quantify a bounded tree; distinguish allocated bytes, apparent length and unique file objects.
4. Verify sparse-file behavior and hard-link deduplication without creating significant disk pressure.
5. Independently demonstrate that unlinking the last name does not immediately destroy a file that remains open.
6. Distinguish block pressure, inode pressure, reserved space, quota, hidden data, mount boundaries and allocation-accounting differences.
7. Produce a defensible discrepancy hypothesis with evidence, uncertainty, a safe next observation and a stop condition.
8. Preserve synthetic reference data, safely close your descriptor and remove only lab-created objects.

## 2. Environment admission and resource boundaries

| Item | Required contract |
|---|---|
| Environment | Authorized ordinary-user Linux session, preferably a disposable VM; a local isolated Linux container is acceptable with recorded visibility limits. No production or shared service namespace. |
| Scratch storage | Instructor-approved local `/tmp`, writable, no host shares or nested mounts in the fixture, no automount/network filesystem in the path, no concurrent writers. If `/tmp` is unsuitable, stop and arrange an approved local environment rather than changing the code casually. |
| Identity | Non-root, ordinary unprivileged credentials; no elevated capabilities or sudo. |
| Required software | Bash; GNU coreutils `df`, `du`, `stat`, `truncate`, `mktemp`, `mkdir`, `ln`, `rm`, `rmdir`, `readlink`, `cmp`, `sort`, `cat`, `id`, `uname`; GNU findutils `find`; util-linux `lsblk`, `findmnt`; `awk`. Linux procfs for inspecting one owned descriptor. |
| Budget | At most 1 MiB sparse logical length plus 16 KiB ordinary payload and fewer than 2 KiB other strings; fewer than 16 entries; actual allocation and metadata vary. No loops creating files in bulk. Minimum preflight: 16 MiB reported available blocks and 32 reported available inodes on a filesystem with meaningful inode statistics. |
| Scope | Read-only inventory and fixed named objects in one newly created private directory. Never scan `/`, `/home`, `/var`, `/proc` or mounted shares recursively. |
| Prohibited | No filling a disk, quota changes, inode exhaustion, block-device reads, formatting, resizing, LVM/RAID changes, `fsck`, mounts/unmounts, fstab changes, global sync, cache drops, log deletion or process termination. No packages installed during this lab. |
| Recovery | Close only your own descriptor; keep the evidence and inspect unexpected state. Remove only known synthetic files after identity and inventory validation. Never force a recursive cleanup. |

R means observation that does not intentionally modify system state; F means bounded modification of an approved fixture; V means separately authorized disposable-guest operations; H means high-impact operations excluded here. A root guard is not a capability detector or a complete authorization system. Instructor approval of the environment is mandatory. Even read-only queries may trigger automounts or block on unhealthy remote storage, so the admission requirement comes before querying a path. An optional approved guest inventory can be obtained by repeating only Activity A in that guest; there is no optional destructive storage exercise.

Evidence labels: **D** documented mechanism, **I** illustrative values or output, **S** simulated incident, **E** learner's actually observed result, **P** pending observation. Every expected output below is I or D until you execute it. Never present a predicted value as measured. Redact device identifiers, mount paths revealing sensitive projects, user names, machine names and process information before sharing. Preserve a local evidence sheet outside the disposable workspace in an approved private location, or copy selected observations into your learning notes before cleanup. Do not copy entire logs or host inventories.

Use a fresh, dedicated Bash shell with no unrelated work. Execute the seven Bash blocks in order, in the same shell; do not paste only the later blocks. The initial block enables strict error handling. If a command unexpectedly fails, stop; a noninteractive shell may exit and leave the fixture for inspected recovery. Do not repeat creation against the same path. The commands use fixed simple filenames, a private quiescent fixture and no adversarial races; the guards are not a production-grade security boundary. Save the original scratch path and identity locally as soon as created. Exit the dedicated shell after cleanup. All other command examples are explanatory inline references, not instructions to run outside admission.

## 3. Activity A — map the filesystem and inspect capacity (R)

### 3.1 Predict the layers

```text
Application path /tmp/.../data/sparse.bin
                 |
           VFS pathname lookup
                 |
       Mount containing this path  <--- findmnt --target
                 |
       Filesystem allocator       <--- df, df -i, stat -f
                 |
       File objects and extents   <--- stat, du (bounded traversal)
                 |
       Backing device or layers   <--- lsblk (visible block topology)
```

On an ordinary direct ext4 filesystem, a partition or logical volume may map to the mounted source. In a container the root can instead be an overlay that merges a lower read-only image and a writable upper layer; the visible block devices do not necessarily identify its backing allocator. On tmpfs the backing mechanism is memory/swap rather than a dedicated disk partition. Do not infer physical capacity or quota from the name of a mount. A mount's major/minor identity is not necessarily a direct physical disk identifier. A directory is not automatically a separate filesystem.

**Prediction before execution:** select the scratch path, record whether you expect a direct filesystem, overlay or tmpfs, and state which output will confirm the type. Estimate which values can change between observations. The following preflight restricts accepted local filesystem types deliberately; the whitelist is not a proof that the underlying storage is local or approved. That is an admission decision.

```bash
set -euo pipefail
export LC_ALL=C
umask 077
if (( EUID == 0 )); then
    printf '%s\n' 'STOP: use an authorized ordinary-user shell' >&2
    exit 64
fi
for tool in df du stat truncate mktemp mkdir ln rm rmdir readlink cmp sort cat id uname find lsblk findmnt awk; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 64; }
done
uname -r
printf 'uid=%s\n' "$(id -u)"
# Only explicit metadata columns, no signatures, labels or raw device probing.
lsblk -b -o NAME,TYPE,SIZE,MAJ:MIN
findmnt -n -o TARGET,SOURCE,FSTYPE,MAJ:MIN --target /tmp
fstype=$(findmnt -n -o FSTYPE --target /tmp)
case "$fstype" in
    ext4|xfs|btrfs|overlay|tmpfs) ;;
    *) printf 'STOP: unadmitted filesystem type: %s\n' "$fstype" >&2; exit 64 ;;
esac
df -h -- /tmp
df -i -- /tmp
df -B1 --output=size,used,avail,pcent,target -- /tmp
df --output=itotal,iused,iavail,ipcent,target -- /tmp
stat -f -c 'fundamental=%S total=%b free=%f available=%a inodes=%c free_inodes=%d type=%T' -- /tmp
space=$(df -B1 --output=avail -- /tmp | awk 'NR==2 {print $1}')
inodes=$(df --output=iavail -- /tmp | awk 'NR==2 {print $1}')
if [[ ! $space =~ ^[0-9]{1,18}$ || ! $inodes =~ ^[0-9]{1,18}$ ]]; then
    printf '%s\n' 'STOP: capacity or inode accounting not usable for admission' >&2
    exit 64
fi
if (( 10#$space < 16777216 || 10#$inodes < 32 )); then
    printf '%s\n' 'STOP: insufficient reported headroom' >&2
    exit 64
fi
printf '%s\n' 'Observation complete; headroom screen passed, not an allocation guarantee.'
```

`lsblk -b` reports device sizes in bytes, not mounted free capacity. We deliberately request only topology fields; no direct metadata probe via `blkid` is needed. Empty visible topology does not prove hardware absence; restricted output or a tool failure requires a P record and mentor review. `findmnt --target` finds the containing filesystem; it differs from an exact mountpoint search. `df` with a path avoids querying every mounted filesystem. `df -h` uses powers of 1024 and rounds for display, whereas `-B1` asks for byte-scaled values. `df -i` selects inode accounting. `--output` selects explicit columns; do not combine it with `-i` in the same GNU invocation. `stat -f` reports filesystem rather than file attributes. Record the actual output and the status of the entire block; if a command fails, preserve its diagnostic and identify the failing command, not just the last visible line.

### 3.2 Calculate and compare (I → E)

For a snapshot with fundamental unit `S`, total blocks `b`, free blocks `f`, blocks available to an ordinary user `a`:

- total bytes = b × S; used bytes = (b − f) × S; available bytes = a × S.
- reported unavailable-to-ordinary-users free capacity, where applicable = (f − a) × S. This is an accounting difference, not proof of a particular ext4 reservation setting.
- GNU `df` percentage normally uses used / (used + available), rounded upward to a whole percent when the denominator is positive and values ordinary. Used / total answers a different question. Unsupported, negative or unusual filesystem accounting must be reported rather than forced into this formula.
- inode utilization = used inodes / total inodes for ordinary finite inode accounting; compare `itotal − iavail` with `iused` only when the filesystem reports matching free/available inode counts. Dynamic and unsupported inode reporting are possible.

Illustrative example: total 100 GiB, free 25 GiB, available 20 GiB. Used = 75 GiB, free but not available = 5 GiB. Used/total = 75%; used/(used+available) = 78.947...%, displayed as 79% under the stated model. This is not inconsistent. 900,000 used of 1,000,000 inodes gives 90%. 1 GiB = 1,073,741,824 bytes, 1 GB = 1,000,000,000 bytes. A 20 GB provider allowance is about 18.63 GiB, before filesystem overhead or reserve. Use explicit units and round only at the presentation stage.

On your environment, calculate these values from the `stat -f` row independently of `df`, then compare with the byte report, noting collection times. They may differ because another process allocated or freed data between calls. Do not demand exact equality of changing counters, do not subtract rounded human-readable values, and do not invent a reserve from mismatched timestamps. Record an unexplained stable discrepancy for review rather than escalating privileges. If inode reporting is unavailable or nonnumeric, preserve the observations and pause the fixture portion; choose a mentor-approved local filesystem that supplies the required checks.

## 4. Activity B — create the bounded fixture (F)

Predict the inventory: one data directory, a 16,384-byte regular file, a hard link to that file, a 1,048,576-byte sparse candidate, and one empty file. The hard link is a second name, not a second payload. The chosen lengths are deliberately small even if the filesystem allocates every logical byte. The fixture is private, and all outputs will remain inside it except the selected terminal evidence.

```bash
lab=$(mktemp -d /tmp/linux-cap03.XXXXXXXX)
lab_id=$(stat -c '%d:%i' -- "$lab")
printf 'Record private path=%s identity=%s\n' "$lab" "$lab_id"
mkdir -- "$lab/data"
data_id=$(stat -c '%d:%i' -- "$lab/data")
# Guards restrict this fixed exercise to the recorded directory identities.
guard_lab() {
    local tmp_mount lab_mount data_mount
    [[ ${lab-} =~ ^/tmp/linux-cap03\.[[:alnum:]]{8}$ ]] || return 1
    [[ -d $lab && ! -L $lab && -O $lab ]] || return 1
    [[ $(stat -c '%a' -- "$lab") == 700 && $(stat -c '%d:%i' -- "$lab") == "$lab_id" ]] || return 1
    [[ -d $lab/data && ! -L $lab/data && -O $lab/data ]] || return 1
    [[ $(stat -c '%a' -- "$lab/data") == 700 && $(stat -c '%d:%i' -- "$lab/data") == "$data_id" ]] || return 1
    tmp_mount=$(findmnt -n -o ID --target /tmp) || return 1
    lab_mount=$(findmnt -n -o ID --target "$lab") || return 1
    data_mount=$(findmnt -n -o ID --target "$lab/data") || return 1
    [[ $tmp_mount =~ ^[0-9]+$ && $lab_mount == "$tmp_mount" && $data_mount == "$lab_mount" ]] || return 1
}
guard_lab
# Only fixed new paths. noclobber helps reject accidental existing regular files.
( set -C; printf '%016384d' 0 > "$lab/data/dense.txt"; : > "$lab/data/empty.txt" )
[[ ! -e $lab/data/sparse.bin && ! -L $lab/data/sparse.bin ]]
truncate -s 1048576 -- "$lab/data/sparse.bin"
ln -- "$lab/data/dense.txt" "$lab/data/dense-link.txt"
[[ $(stat -c '%s' -- "$lab/data/dense.txt") == 16384 ]]
[[ $(stat -c '%s' -- "$lab/data/sparse.bin") == 1048576 ]]
[[ $(stat -c '%s' -- "$lab/data/empty.txt") == 0 ]]
[[ $lab/data/dense.txt -ef $lab/data/dense-link.txt ]]
[[ $(stat -c '%h' -- "$lab/data/dense.txt") == 2 ]]
find -P "$lab" -xdev -maxdepth 2 -printf '%P %y\n' | sort
```

The new private directory is created using `mktemp`, not a fixed existing directory. `truncate` extends a new file to a specified length; on a sparse-capable filesystem the extension can be represented by holes instead of allocated data blocks. Never run `truncate` on a real file: shortening destroys bytes. `printf` writes 16,384 ASCII zero digits, not binary zero bytes; it is a known repeatable payload, not evidence of a physical fully allocated extent. Compression or inline storage may alter its allocated size. `ln` creates another directory entry referring to the same object, which you independently verify using the Bash `-ef` test and link count. `find -P` does not follow symlinks, `-xdev` constrains filesystem-device traversal and `-maxdepth 2` constrains depth; neither is a security sandbox. Do not add mounts or unexpected files. Record the six entries including the root and data directory, and verify the four regular names. Expected names and lengths are specified independently above, not generated from the command output.

## 5. Activity C — distinguish allocated and apparent sizes (R)

Predict: the sparse candidate has an apparent length of 1 MiB; the two dense names share a 16 KiB object; the empty object has zero logical bytes. File allocated bytes are the reported count of allocation units times the unit size, not `stat`'s preferred I/O block size. Do not assume every filesystem uses 4096-byte allocation units or that `du` reports unique physical blocks under reflinks. Directory metadata adds overhead.

```bash
guard_lab
for name in dense.txt dense-link.txt sparse.bin empty.txt; do
    p="$lab/data/$name"
    [[ -f $p && ! -L $p && -O $p ]]
    stat -c '%n dev=%d inode=%i links=%h length=%s blocks=%b unit=%B' -- "$p"
    read -r length blocks unit < <(stat -c '%s %b %B' -- "$p")
    printf '%s logical=%s allocated=%s\n' "$name" "$length" "$((blocks * unit))"
    observed=$(du -B1 -- "$p" | awk 'NR==1 {print $1}')
    apparent=$(du --apparent-size -B1 -- "$p" | awk 'NR==1 {print $1}')
    [[ $observed == "$((blocks * unit))" && $apparent == "$length" ]]
done
# One invocation, two hard-linked names: normally count the object once.
du -B1 -- "$lab/data/dense.txt" "$lab/data/dense-link.txt"
du -l -B1 -- "$lab/data/dense.txt" "$lab/data/dense-link.txt"
du -shx -- "$lab/data"
du -shx --apparent-size -- "$lab/data"
du -sx -B1 -- "$lab/data"
du -sx --apparent-size -B1 -- "$lab/data"
# Count names separately from distinct device/inode pairs of regular files.
names=$(find -P "$lab/data" -xdev -maxdepth 1 -type f -printf '1\n' | awk 'END {print NR}')
unique=$(find -P "$lab/data" -xdev -maxdepth 1 -type f -printf '%D:%i\n' | sort -u | awk 'END {print NR}')
printf 'regular_names=%s unique_regular_objects=%s\n' "$names" "$unique"
[[ $names == 4 && $unique == 3 ]]
# Independent content check without reading the large sparse region.
cmp -- "$lab/data/dense.txt" <(printf '%016384d' 0)
```

`du -B1` scales allocated usage to bytes; `--apparent-size -B1` changes the quantity to logical lengths. For each known regular file, we compare the two values to a separate `stat` calculation. Both use related kernel metadata, so this is an independent command/cross-parser check, not a physical-device measurement. On a quiescent ordinary filesystem these comparisons should match; if delayed allocation changes the count between calls, record the discrepancy and repeat once, with mentor review if persistent. `-l` counts hard-linked names again. Compare both command outputs; the default single invocation normally emits only one hard-linked object, while `-l` emits both. Two separate `du` invocations can each count the same object. `du -x` limits traversal by device and `-s` summarizes; it does not include open-but-unlinked files in a directory scan. We never scan the entire filesystem. The directory total includes the directory's own accounting and other objects, so summing regular-file lengths alone is not a prediction of `du -s`.

Expected regular-file arithmetic (I): 4 names, 3 unique objects, 16,384 + 1,048,576 + 0 = 1,064,960 unique apparent bytes (1040 KiB); counting the dense object twice gives 1,081,344 bytes (1056 KiB). Neither quantity is allocated size. Calculate the sparse candidate's ratio allocated/apparent from your observations; 0 allocated is possible, not required. Compare the dense object's link count and identity with its alternate name. A difference between `df` and `du` is not automatically missing data; the former is filesystem-wide, the latter is a selected tree. If compression or filesystem reporting makes the candidate not demonstrably sparse, record actual result and P for that behavior, not a fabricated zero.

## 6. Activity D — compare filesystem and tree snapshots (R)

```bash
guard_lab
findmnt -n -o TARGET,SOURCE,FSTYPE,MAJ:MIN --target "$lab/data"
df -B1 --output=size,used,avail,pcent,target -- "$lab/data"
df --output=itotal,iused,iavail,ipcent,target -- "$lab/data"
stat -f -c 'fundamental=%S total=%b free=%f available=%a inodes=%c free_inodes=%d' -- "$lab/data"
du -sx -B1 -- "$lab/data"
du -sx --apparent-size -B1 -- "$lab/data"
# Known missing path: collect status without creating it.
[[ ! -e $lab/data/not-created && ! -L $lab/data/not-created ]]
if df -h -- "$lab/data/not-created"; then
    printf '%s\n' 'Unexpected success for nonexistent path' >&2; exit 1
else
    status=$?
    printf 'Missing path df exit=%s\n' "$status"
fi
```

Make a table with rows before fixture creation and after creation: mount source/type/target; total, used, available bytes; inode total/used/available; allocated/apparent directory size (not applicable before creation); collection timestamp; status. Record the missing-path diagnostic separately. An error is not a zero-capacity result. Compare `df` and `stat -f` by the formulas in Activity A, and identify whether both path queries still refer to the same mount using the actual `findmnt` ID and source/type. For a simple stable direct filesystem the identity can often be associated with a listed device; for overlay record that the backing filesystem is not established by these commands. A tiny local fixture may be lost in rounding or other users' activity, and delayed allocation/metadata can make deltas differ. Do not require the global `df` used-byte change or inode delta to equal the fixture's size/count. Never calculate a space leak by subtracting the small subtree `du` from the whole `df` used figure. Use a comparison of equivalent scope only, and require evidence for a specific hypothesis.

## 7. Activity E — deleted-but-open file investigation (F/R)

A process may continue writing to a rotated or removed pathname's old inode. Removing its last directory entry stops ordinary pathname traversal from finding it; the inode remains available to an open descriptor until references are released. The following safe experiment uses one read-only descriptor of the lab shell and a 15-byte synthetic payload, not a live service or a log. It requires Linux procfs and permission to inspect the shell's own descriptor. If that interface is unavailable, record P and use the diagram as S; do not inspect other processes or elevate. Do not close a descriptor you did not open. The dedicated shell must not already use descriptor 9; the guard verifies absence first.

```text
Before unlink: name hold.txt ---> inode H <--- open fd 9 (shell)
After unlink:  name absent       inode H <--- open fd 9 (shell)
                                    links = 0
After close:   name absent       no lab reference
                               filesystem can reclaim storage
```

Predict: name exists and link count is 1; after unlink the name is absent, descriptor identity and size persist, link count is 0 and original bytes can still be read; after close the descriptor entry is absent. The filesystem-wide change is not a reliable quantitative test at this scale.

```bash
guard_lab
# Never replace an already open descriptor.
fdpath="/proc/$$/fd/9"
[[ ! -e $fdpath && ! -L $fdpath ]] || { printf '%s\n' 'STOP: descriptor 9 already used' >&2; exit 64; }
[[ -d /proc/$$/fd && -x /proc/$$/fd ]]
( set -C; printf 'held-reference\n' > "$lab/data/hold.txt" )
hold_id=$(stat -c '%d:%i' -- "$lab/data/hold.txt")
[[ $(stat -c '%h:%s' -- "$lab/data/hold.txt") == 1:15 ]]
exec 9< "$lab/data/hold.txt"
[[ $(stat -Lc '%d:%i' -- "$fdpath") == "$hold_id" ]]
stat -Lc 'before unlink inode=%i links=%h size=%s blocks=%b unit=%B' -- "$fdpath"
rm -- "$lab/data/hold.txt"
[[ ! -e $lab/data/hold.txt && ! -L $lab/data/hold.txt ]]
readlink -- "$fdpath"
stat -Lc 'after unlink inode=%i links=%h size=%s blocks=%b unit=%B' -- "$fdpath"
[[ $(stat -Lc '%d:%i' -- "$fdpath") == "$hold_id" ]]
[[ $(stat -Lc '%h:%s' -- "$fdpath") == 0:15 ]]
# Read the exact original bytes through our own descriptor; cmp expects 0.
cmp - <(printf 'held-reference\n') <&9
exec 9<&-
[[ ! -e $fdpath && ! -L $fdpath ]]
printf '%s\n' 'Owned descriptor closed; original pathname remains absent.'
df -B1 --output=used,avail -- "$lab/data"
```

`exec 9<` opens the file in the current Bash shell; `exec 9<&-` closes that descriptor. `$$` refers to the original Bash shell PID, appropriate here because this block runs in the dedicated shell rather than a subshell. `/proc/<pid>/fd/<number>` exposes a reference; `stat -L` follows it to the object. `readlink` commonly displays a deleted suffix, but that string alone is not proof of the inode's state. Compare the same device/inode and `links=0` to independent predicted values. `cmp` reads the original stream through fd 9 and checks against independently specified bytes. The final absent descriptor demonstrates release of the lab's reference; it does not measure precise physical reclamation, which may depend on other references, snapshots, caches or filesystem internals. No background child holding the file is created by this exercise. If a failure happens after opening fd 9, stop, ensure the descriptor is closed by exiting the dedicated shell (or closing only the recorded owned fd), and inspect the remaining known fixture with the mentor. Never kill a process, truncate its open file, restart a service or use `/proc` to examine other users' data. Production deleted-file diagnosis belongs to authorized process-owner investigation and later troubleshooting; `lsof` awareness only, no broad scan.

## 8. Activity F — diagnose modeled incidents and verify calculations (S)

Use the table as fictional filesystem snapshots, not commands to induce those states. Each row represents a different scope and time; totals are in GiB and inode counts are finite illustrative values. Compute byte pressure using used/(used+available), inode pressure using used/total, and state why the resulting percent is not sufficient to authorize a change.

| Case | Total | Used | Available | Inodes used/total | Additional evidence |
|---|---:|---:|---:|---:|---|
| A — checkpoints | 100 | 92 | 3 | 30,000/1,000,000 | Next checkpoint needs 8 GiB |
| B — small objects | 100 | 30 | 65 | 999,500/1,000,000 | Planned batch needs 2,000 new files |
| C — removed logs | 50 | 40 | 8 | 100,000/1,000,000 | Selected service directory shows 2 GiB; one owned service log was removed |
| D — wrong scope | 100 | 80 | 15 | 100,000/1,000,000 | `du` measured a child mount on a different filesystem |

Worked reasoning for A: 92/95 = 96.842...%, displayed as 97%; inode pressure = 3%. The 3 GiB available is less than the next 8 GiB checkpoint even before any additional reserve. The shortfall is at least 5 GiB under this simplified model. Hold the job or request approved storage review, not delete a dataset. B: 30/95 = 31.579...%, displayed as 32%; inode pressure = 99.95%, displayed as 100% for the ordinary rounded model, with 500 remaining. The new-file demand is 1,500 more than remaining even though byte pressure is moderate. In practice directory creation, metadata and inode allocation policy may change the estimate. C: 40/48 = 83.333...%, displayed as 84%. The 2 GiB selected directory does not explain all filesystem usage; an unlinked open log is a hypothesis, not proof. Ask the authorized service owner for targeted descriptor evidence and their normal rotation/reopen procedure. D: 80/95 = 84.211...%, displayed as 85%. The first correction is scope, not deletion: compare mount identity for each measured path and collect equivalent observations. Other hypotheses include hidden files under mountpoints, reserved space, filesystem metadata, inaccessible subtrees, copy-on-write/snapshots, compression, sparse length, hard links, deleted-but-open files, project/user quotas or delayed allocation. Never unmount a live filesystem to inspect obscured data.

Use the following bounded numeric calculation to check the four guided snapshots without creating files. It intentionally models ordinary nonnegative integral counters only. A successful numeric case indicates consistency with this teaching model, not the safety of a real workload.

```bash
capacity_case() {
    (( $# == 5 )) || return 64
    local v total used available itotal iused denom
    for v in "$@"; do
        [[ $v =~ ^(0|[1-9][0-9]{0,8})$ ]] || return 64
    done
    total=$1; used=$2; available=$3; itotal=$4; iused=$5
    (( total > 0 && itotal > 0 && used + available > 0 && used + available <= total && iused <= itotal )) || return 1
    denom=$((used + available))
    printf 'byte_pct=%d inode_pct=%d inode_remaining=%d reserved_gap=%d\n' \
        "$(((100 * used + denom - 1) / denom))" \
        "$(((100 * iused + itotal - 1) / itotal))" \
        "$((itotal - iused))" "$((total - used - available))"
}
[[ $(capacity_case 100 92 3 1000000 30000) == 'byte_pct=97 inode_pct=3 inode_remaining=970000 reserved_gap=5' ]]
[[ $(capacity_case 100 30 65 1000000 999500) == 'byte_pct=32 inode_pct=100 inode_remaining=500 reserved_gap=5' ]]
[[ $(capacity_case 50 40 8 1000000 100000) == 'byte_pct=84 inode_pct=10 inode_remaining=900000 reserved_gap=2' ]]
[[ $(capacity_case 100 80 15 1000000 100000) == 'byte_pct=85 inode_pct=10 inode_remaining=900000 reserved_gap=5' ]]
if capacity_case 10 9 2 100 50; then exit 1; else [[ $? == 1 ]]; fi
if capacity_case 10 5 5 100 101; then exit 1; else [[ $? == 1 ]]; fi
if capacity_case 10 -1 5 100 10; then exit 1; else [[ $? == 64 ]]; fi
printf '%s\n' 'Four model results and three rejection cases matched.'
```

The integer formula `(100 * used + denominator − 1) / denominator` implements ceiling for nonnegative integers. This model restricts inputs to canonical decimal numbers at most nine digits to avoid ambiguous octal arithmetic and oversized operands on typical 64-bit Bash. Do not feed arbitrary command output directly into shell arithmetic. The unit must be consistent throughout the first three inputs; inode counters are separate. An invalid or inconsistent input is not a diagnosis. No universal alert threshold is implied: risk depends on workload growth, reserve, recovery time, quotas and failure impact. A write can fail due to `ENOSPC`, `EDQUOT`, `EROFS`, permissions or a lower layer; the application error, exact operation and target must be correlated. If measured used space is stable but a write fails, check the actual path/mount and inode report first, then seek authorized quota or storage-owner evidence. Do not test by writing until failure.

## 9. Activity G — evidence preservation and cleanup (F/R)

Before deleting anything, copy your selected observations, predictions, calculations and limitations into the approved private evidence sheet. Confirm the lab descriptor is closed, all remaining objects match the expected inventory, and no extra files, symlinks, mountpoints or unexpected link counts have appeared. The fixed cleanup deliberately refuses unexpected entries rather than recursively removing them. Use no external writers or nested mounts. On mismatch, stop and preserve the workspace; identify only the lab-created deviation with the mentor. For an interrupted exercise, use the recorded directory identities, actual inventory and exact known-created names to construct an individually reviewed cleanup, or discard the isolated guest. Do not reconstruct the path by searching `/tmp` globally or use a wildcard deletion. If the recorded path or provenance is lost, escalate. The normal path below is for the completed guided workflow only.

```bash
guard_lab
[[ ! -e /proc/$$/fd/9 && ! -L /proc/$$/fd/9 ]]
actual=$(find -P "$lab" -xdev -maxdepth 2 -printf '%P:%y\n' | sort)
expected=$(printf '%s\n' ':d' 'data:d' 'data/dense.txt:f' 'data/dense-link.txt:f' 'data/empty.txt:f' 'data/sparse.bin:f' | sort)
if [[ $actual != "$expected" ]]; then
    printf '%s\n' 'STOP: unexpected inventory; preserve workspace' >&2
    exit 1
fi
cleanup_mount=$(findmnt -n -o ID --target "$lab")
[[ $cleanup_mount =~ ^[0-9]+$ ]]
for name in dense.txt dense-link.txt sparse.bin empty.txt; do
    p="$lab/data/$name"
    [[ -f $p && ! -L $p && -O $p ]]
    file_mount=$(findmnt -n -o ID --target "$p")
    [[ $file_mount == "$cleanup_mount" ]]
done
[[ $lab/data/dense.txt -ef $lab/data/dense-link.txt ]]
[[ $(stat -c '%h' -- "$lab/data/dense.txt") == 2 ]]
[[ $(stat -c '%h' -- "$lab/data/sparse.bin") == 1 && $(stat -c '%h' -- "$lab/data/empty.txt") == 1 ]]
cmp -- "$lab/data/dense.txt" <(printf '%016384d' 0)
rm -- "$lab/data/dense-link.txt" "$lab/data/dense.txt" "$lab/data/sparse.bin" "$lab/data/empty.txt"
rmdir -- "$lab/data" "$lab"
[[ ! -e $lab && ! -L $lab ]]
printf '%s\n' 'Cleanup verified: only named lab objects removed.'
```

The inventory includes directory entries, type checks, link counts and mount identity. The exact names are specified independently from the observation. `rmdir` refuses a nonempty directory; no `rm -rf` or wildcard is used. `cmp` rechecks the dense reference before its planned removal. This private fixture contains no valuable data, so an external backup is unnecessary for these bounded synthetic changes; production deletion or repair requires separately verified backups and authorization. Record completion status and evidence of path absence. A final `df` difference is not required to prove cleanup, since other activity and filesystem accounting can change it. If you plan to perform an independent variant, create a fresh admitted fixture; do not modify or resurrect a completed one.

## 10. Troubleshooting and engineering judgment

Start with a precise symptom: which application operation failed, on what path, with which identity, at what time, and with which error? Do not start with a cleanup command. Collect the smallest relevant evidence, test a hypothesis, and distinguish a confirmed observation from a possible explanation.

| Symptom | First safe evidence | Interpretation and next decision |
|---|---|---|
| Device appears in `lsblk`, but no corresponding mount source | `findmnt --target` for the approved application path | Device may be unmounted, layered, or unrelated; do not initialize it. |
| `df -h` shows 100% | Explicit byte counters, actual inode counters and workload requirements | Rounded display can hide a small nonzero amount. Hold new workload until adequate headroom is independently established. |
| Bytes available but new files fail | `df -i` for the same path; actual error and quota-owner evidence | Inode pressure is possible, but not the only cause. Do not mass-delete small files. |
| `du` looks small compared with `df` | Exact mount identity, tree scope, traversal status and units | A subset is not a whole-filesystem total; distinguish permission omissions and open-deleted hypotheses. |
| Sparse length exceeds allocated bytes | `stat` length, blocks and unit; both `du` modes | Normal holes or allocation behavior, not a corrupt file by itself. |
| Directory apparent total differs from sum of file lengths | Include directory entries/metadata and hard-link treatment | Account for the measurement contract, not just payload. |
| Same inode number observed for unrelated paths | Compare device and inode pair; inspect mount namespace | Inode numbers are not globally unique; overlay can report changing identities across copy-up. |
| `du` fails or reports access denied | Command status and known authorized path permissions | Partial traversal is not a complete measurement. Do not rerun as root without authorization. |
| Descriptor query fails | Confirm own PID, descriptor number, procfs availability and ownership | Keep result pending; no other-process inspection or escalation. |
| Cleanup refuses extra entry | Inspect only recorded private fixture, preserve provenance | Remove only a positively identified lab-created deviation after mentor review. |

### 10.1 Evidence and escalation decision tree

```text
Failed application file operation
   -> Is the actual path and identity known? -- no --> collect authorized evidence
   -> Same mount and comparable observation scope? -- no --> correct scope
   -> Sufficient available bytes for the task? -- no --> hold; storage-owner review
   -> Sufficient inode capacity (where meaningful)? -- no --> hold; design review
   -> Actual error and relevant constraints (quota, ro, access, backend)?
   -> Targeted evidence supports a cause? -- no --> preserve unknowns, escalate
   -> Review authorized correction; verify functional and negative outcomes
```

A successful command does not prove the application can allocate a file. A capacity observation is also not a durability test: writes can be buffered, and failure can be reported later during writeback or flush. Do not run a global `sync`, crash a guest or perform filesystem checks as a capacity-diagnosis shortcut. The authorized owner may later evaluate a filesystem-specific check in an offline isolated workflow; this lab stops at evidence and escalation. Readback of the synthetic bytes establishes only their current accessibility. If actual data loss is suspected, stop mutations and preserve a verified recovery copy according to the backup lesson before considering an offline repair plan.

### 10.2 Environment-specific differences

On ext4, a finite inode pool and reserved blocks can be important; XFS and other filesystems may allocate inode structures dynamically, so inode counters have different operational implications. Copy-on-write and snapshots can retain extents after removal; reflinks share storage across distinct inode objects. Compression may mean a written file is not as large on disk as its logical length. A sparse file's holes need not occupy blocks but can be materialized by an unaware copying tool. Overlay filesystems expose a merged namespace, so a tree may include lower-layer objects that do not reflect writable-upper-layer consumption. `df` can reflect allocator capacity beyond the current tree or process visibility, while an imposed container volume limit or quota can be smaller. Tmpfs consumes memory-backed resources; apparent file lengths are not a RAM benchmark. Remote mounts may report server-side accounting or hang during outages; excluded here. WSL, BSD/macOS utilities and BusyBox may not support these exact GNU options or have the same procfs view. No substitutions are assumed: select the admitted Linux environment or record the unsupported observation. A discrepancy is a question to investigate with source and version evidence, not permission to disable a security control or install tools on the host.

## 11. Independent practice — do not consult solutions before attempting

Complete these tasks on paper first. For execution tasks, create a new mentor-admitted private workspace using the admission and identity rules in Activity A/B, adapt only the named synthetic fixture and its allowlist, and keep the same resource ceilings. Submit your predicted results and revised cleanup plan before executing. No task authorizes a disk fill, inode stress, production scan or real service change. Complete solutions are intentionally withheld.

| Task | Independent requirement | Required evidence |
|---|---|---|
| I1 — different sparse geometry | Create a fresh 512 KiB sparse candidate and an 8 KiB ordinary file; predict both lengths and compare allocation. | Independent `stat` arithmetic and `du` results; discuss if the file is not sparse. |
| I2 — identity versus count | Create three regular names referring to two unique objects, with one hard-link pair. | Name inventory, device/inode grouping, link counts, default and repeated-count `du` results. |
| I3 — revised utilization | A fictional filesystem has 240 GiB total, 210 GiB used, 18 GiB available; 798,000 inodes used of 800,000. A job needs 16 GiB plus 6 GiB reserve and 3,000 new files. | Both utilization calculations, two headroom comparisons, conclusion and limitations. |
| I4 — scope mismatch | Given a paper tree where `/work/models` is a separate mount beneath `/work`, draw a correct diagnostic scope for a failed model write. | Mount-to-path map, proposed bounded commands, expected observations and why a global subtraction is invalid. |
| I5 — owned open reference | In a fresh bounded fixture use a different known marker of at most 64 bytes and an unused descriptor of your own dedicated Bash shell. Predict what happens before unlink, after unlink and after close. | Actual same-object identity, zero-link observation, byte comparison, descriptor closure and absence of pathname; if procfs unavailable, P and simulated sequence. |
| I6 — failure and recovery | Design one negative test involving a nonexistent fixture path or an extra harmless fixture entry that should stop the cleanup. | Predicted exit status class, actual output, preserved reference, approved recovery and final absence check. |

### 11.1 Reasoning questions

1. Why is `df /tmp` not a count of bytes in the `/tmp` directory?
2. Why might an application's writable storage capacity differ from the disk size in `lsblk`?
3. What is the significance of `stat` fields `%s`, `%b`, `%B`, and why is a preferred I/O block size not used as the multiplier?
4. What changes when a hard link is counted twice by a directory usage tool? What does not change on the filesystem?
5. How can a sparse file occupy less allocated storage than its apparent length, and why should a copy operation take this into account?
6. How can a filesystem display 100% used even with some available space?
7. What is the difference between free blocks and available blocks, and why is the percentage denominator important?
8. How can inode pressure block a file creation when available bytes are substantial? When is inode accounting less useful?
9. Which observations prove that the last name has been removed but the file object is still referenced?
10. Why does the final absence of one owned descriptor not prove a specific number of bytes was physically freed?
11. Why is an apparent `df`/`du` discrepancy not sufficient evidence of a deleted-but-open file in a service?
12. Why do successful `cmp` and `stat` observations not prove persistence through power loss? What authorization and recovery controls would be required before a later durability test?

## 12. Evidence, acceptance and mastery verification

Keep a private evidence sheet with the following sections. Use actual command results, not sample numbers from this document. Report missing prerequisites and unsupported behaviors explicitly; E for observed results, P for unverified work. Record a redacted environment identifier, kernel and utility versions, timestamps with timezone, ordinary-user identity label, environment admission and exact scratch mount type. Record the exact command and its exit status, observed result, independent expectation/measurement, discrepancies and interpretation. If capturing a command with a pipeline, preserve its failure status; do not let a successful parser hide a failed diagnostic command. Record why an observation is sufficient for its claimed scope and which further evidence would change the conclusion.

### 12.1 Deliverable templates (blank, to be filled)

| Observation | Time and scope | Unit | Expected relationship | Actual value/status | Evidence class and limitation |
|---|---|---|---|---|---|
| Device topology | | bytes | | | |
| Containing mount and filesystem | | identity/type | | | |
| Total, used, available | | bytes | | | |
| Inode total, used, available | | count | | | |
| Independent filesystem calculation | | bytes, percent | | | |
| Allocated directory usage | | bytes | | | |
| Apparent directory usage | | bytes | | | |
| Post-cleanup fixture absence | | status | | | |

| Synthetic file | Apparent bytes | Block count | Unit bytes | Calculated allocated bytes | `du` allocated/apparent | Device/inode grouping and link count |
|---|---:|---:|---:|---:|---|---|
| dense.txt | | | | | | |
| dense-link.txt | | | | | | |
| sparse.bin | | | | | | |
| empty.txt | | | | | | |

| Owned descriptor step | Name present? | Descriptor present? | Identity | Links | Bytes verified? | Status/limitation |
|---|---|---|---|---|---|---|
| Before unlink | | | | | | |
| After unlink | | | | | | |
| After close | | | | | | |

Submit a discrepancy report for one actual measured observation: symptom, path and mount, time, independent calculation, plausible hypotheses ranked by supporting evidence, missing evidence, smallest safe next observation, stop condition and escalation owner. Use the fictional cases if no actual discrepancy exists, but label them S. Include the four modeled-case calculations and negative input outcomes; identify which were calculated independently of the Bash function. Add the recovery and cleanup log and your independent task evidence. The report should be sufficient for another learner to reproduce the bounded test in an equivalent environment, without exposing private identifiers or pretending to reproduce dynamic filesystem-wide counts.

### 12.2 Mandatory acceptance gates

| Gate | Required evidence |
|---|---|
| A0 — Safety admission | Authorized normal user, approved local environment, headroom and tool checks, lab README consulted; no prohibited operations. |
| A1 — Inventory and scope | Explicit device columns, path-specific mount identification, environment limits and a correct layer map. |
| A2 — Capacity and inode math | Explicit byte and inode tables, independently calculated utilization and reserve interpretation; unsupported statistics recorded. |
| A3 — Bounded file measurements | Four names, three objects, correct logical lengths, actual stat/du allocation comparison; sparse behavior verified or documented P. |
| A4 — Open-reference lifecycle | Same identity and original bytes after unlink, zero links, own descriptor closed; if not supported, simulation plus P, not live mastery. |
| A5 — Failure diagnosis | Missing-path failure and numeric rejection evidence, plus a defensible bytes-vs-inodes-versus-scope hypothesis. |
| A6 — Recovery and cleanup | Original synthetic content preserved until planned removal; verified path absence, no extra resources removed or system state changed. |
| A7 — Independent mastery | Complete new fixture variant and capacity case without copying results; explain hypotheses, tool choice, limitations and safe escalation without notes. |

All applicable mandatory gates must be supported by learner evidence. A pending live behavior is not an observed pass; mentor may arrange a suitable environment for completion. Use pass, fail, partially satisfied or pending for each gate with a reason. A safety violation blocks acceptance even if the calculations are correct. An author-provided example, a correct exit code alone, or a successful synthetic numeric case does not establish administration competency. If you fail a gate, identify the smallest safe corrective experiment, obtain any necessary approval, repeat it, and re-evaluate the gate. Preserve the failed evidence alongside the corrected result. The mentor should ask you to defend one prediction without notes and explain the distinction between capacity, allocation, visibility and durability before approving progression.

## 13. Engineering transfer and curriculum continuation

For data engineering, predict inode demand from small partition files and temporary task outputs, not just dataset byte size. For ML and AI engineering, budget space for checkpoint generations, tokenizer/model artifacts, dataset caches and temporary staging; if the next checkpoint is larger than usable headroom, hold the run or arrange approved capacity rather than risking a partial publication. For backend services, compare logs and data directories on the correct mount, preserve retention policy, and let the service owner manage reopen/rotation when unlinked descriptors are confirmed. For infrastructure work, distinguish VM disk provisioned capacity, filesystem capacity and workload-enforced quota before estimating an expansion. In each domain, the value of this lab is the evidence-led decision, not a universal threshold or an aggressive cleanup command.

Carry the independent inventory, unit calculations, inode/object reasoning and reference-preservation habit into [Lab 04 — archive, checksum and restore verification](04-archive-checksum-and-restore-verification.md). A backup may have a different apparent size, allocation or hard-link representation after restoration, so verify intended content and metadata separately. Later [backup and restore lab](08-backup-and-restore-drill-in-sandbox.md) and [storage practical basics](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) reuse the safety and capacity reasoning; actual mount or storage changes belong to those separately authorized exercises. Do not proceed merely because this file exists; complete the required evidence and review.
