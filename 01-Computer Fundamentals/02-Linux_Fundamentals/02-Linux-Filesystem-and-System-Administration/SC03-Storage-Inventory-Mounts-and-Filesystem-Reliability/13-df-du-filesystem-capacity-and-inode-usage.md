# 13 — df, du, filesystem capacity and inode usage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`  
**Original lesson:** 13 · **Scheduled file:** 13/70  
**Suggested study duration:** 3–4 active hours (proposed; excludes remediation).  
**Scope:** mounted filesystem capacity, file allocation, inode usage and read-only capacity diagnosis; not device modification, storage provisioning, repair or retention-policy implementation.

## 1. Purpose and learning outcomes

A model-training job may fail to save a checkpoint even though the directory containing its input dataset looks small. An application may fail to create a log file while a dashboard reports free gigabytes. A service may delete its old logs but the volume may remain nearly full. These failures are different manifestations of storage accounting, not necessarily faulty hardware. Before changing anything, an engineer must establish which filesystem, which resource and which measurement is involved.

This lesson starts SC03 by connecting the filesystem objects and permissions you already know to storage consumption. It establishes a reliable diagnostic foundation for subsequent device inventory, mounting, filesystem design, recovery and durability lessons.

After studying and independently practicing, you should be able to:

- Explain the distinction between a disk, a mounted filesystem, a directory tree, a file's logical length and its allocated storage.
- Interpret total, used, available and reserved space without treating every number as a physical disk measurement.
- Use `df` to inspect the filesystem containing an authorized path and `du` to estimate usage in a bounded tree.
- Select and document decimal or binary units; calculate percentages from unrounded values.
- Compare apparent bytes with allocated bytes using `stat`; explain sparse files, small-file overhead, hard links and shared extents.
- Measure inode use where the filesystem reports meaningful counters; distinguish block exhaustion from inode exhaustion.
- Explain differences caused by inaccessible directories, mount boundaries, deleted-but-open objects, metadata and filesystem-specific accounting.
- Produce a reproducible capacity report, with evidence, scope, errors, hypotheses, confidence and a safe next action.

## 2. Prerequisites, progression and admission

| Retrieve from earlier learning | Required competence |
|---|---|
| [Lesson 01 — filesystem hierarchy](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | Absolute paths, hierarchy, mount-point awareness. |
| [Lesson 02 — virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Distinguish kernel interfaces from ordinary persistent files. |
| [Lesson 03 — inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Device/inode identity, link count and open references. |
| [Lesson 11 — find](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded traversal, `-xdev`, quoting and size predicates. |
| [Lesson 06 — permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Directory listing versus traversal; permission-denied diagnostics. |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Stop and escalate appropriately instead of broad privileged scans. |

Stage 0: retrieve storage units, storage devices, persistence and process/file-descriptor concepts. Stage 1 overview: retrieve safe execution and laboratory admission policies. Module 01: retrieve shell quoting, subshells, arithmetic, exit status, pipes and file operations. The original tree establishes these dependencies; if the standalone learning files are unavailable, content-level consistency is pending. Do not assume their exact contents.

Entry diagnostic: explain why two hard-linked names need not represent two allocated copies; calculate 2 MiB in bytes; explain how a pathname can disappear while a process reads its file; distinguish a permission error from a full disk. Revisit the relevant prerequisite if any answer is unclear. Study in order: model → predictions → worked arithmetic → local manuals → guided experiment → independent report → review.

### 2.1 Safety contract

| Class | Examples | Boundary |
|---|---|---|
| R — observation | `df` on a known local path; `stat`; bounded `du` | Ordinary user; approved scope; no unbounded scans. Observation can still cause I/O and access-time changes. |
| F — private fixture | Create 1 MiB logical sparse file, tiny text files, links and directories; remove exact synthetic names | Fresh private directory; local disposable Linux workspace; ordinary user; no real data. |
| V — guest administration | Later device, mount or quota experiments | Not required here. Only an authorized disposable VM under the later lesson's admission rules. |
| H — high impact | Fill disks, exhaust inodes, alter reserved blocks, resize filesystems, repair, delete production data | Prohibited as a learner exercise here. Escalate real incidents. |

Use a trusted local Linux-native home directory on a disposable development environment (not a shared production mount, NFS home, Windows-mounted path, or synchronized folder). Do not run as root or add sudo. Require at least 64 MiB available and, when meaningful, at least 100 free inodes before creating the fixture. This executable lab stops if inode counters are unknown; use the paper alternative in that case. These are conservative proposed laboratory admission thresholds, not general production policy or a reservation of capacity. The experiment creates fewer than 20 entries and roughly 1 MiB of logical payload plus small diagnostic outputs; metadata allocation and actual footprint vary. Never deliberately fill a filesystem, create millions of files, mount devices, run repair tools, modify quotas/reserves, or stop a real service. Do not run `du /`, `du -L` over an unknown tree or an unrestricted search of `/proc`. Network filesystems can hang; a command timeout is not a guarantee of termination for uninterruptible kernel I/O.

Evidence labels: **D** documented behavior; **I** illustrative calculation/output; **S** synthetic scenario; **E** actual observed result with environment and status; **P** pending. All example numbers below are I/S unless identified otherwise. Do not treat successful author-side tests as learner mastery. Keep raw host identifiers and filenames private; redact evidence shared outside the lab.

## 3. Storage accounting: the mental model

### 3.1 Layers and scope

A storage device is an addressable storage resource. A filesystem organizes objects, names and allocation within storage (or implements an abstract filesystem without a traditional disk). A mount makes a filesystem accessible at a path in a mount namespace. A directory under that path is not necessarily a separate filesystem. A second filesystem can be mounted below it, hiding the previous directory entries at that location.

```text
Device / volume / virtual backing store
                 |
          filesystem allocator ---- aggregate counters ---- df PATH
                 |
         mounted namespace
                 |
          directory entries -------- bounded traversal ----- du TREE
                 |
               inodes -------------- individual metadata --- stat FILE
                 |
       data extents / holes / shared blocks
```

`df` requests aggregate filesystem usage statistics for the filesystem containing the supplied path. On Linux, interfaces such as statfs/statvfs expose block and inode counters. It does not traverse all file names or sum individual lengths. `du` walks accessible names, obtains per-object accounting, combines directory totals and normally avoids counting the same hard-linked inode multiple times in one invocation. `stat` exposes individual object metadata, or filesystem metadata with `-f`. Different scopes are deliberate, not competing estimates of a single quantity.

Example: a dataset directory occupies an estimated 30 GiB, while its filesystem has 120 GiB used. Other directories, metadata, inaccessible or unnamed objects and filesystem allocation mechanisms can contribute to the latter. Neither number says whether the dataset is safe to delete. A cloud volume can also be larger than the mounted filesystem, and thin-provisioned physical backing capacity can differ from the guest's report. Do not infer physical storage health from `df`.

### 3.2 Total, used, free, available and reserved

Use the normal nonnegative counter model for an ordinary mounted filesystem with known values:

- T = filesystem-reported total allocation units × reporting unit size.
- F = all free allocation units × unit size.
- U = T − F = allocated/used accounting at this interface.
- A = units available to ordinary users × unit size.
- R = F − A = free space not included in ordinary-user availability.

R is an accounting difference, not automatically a configured reserve of exactly that size. ext-family filesystems can reserve blocks to preserve operating headroom for eligible processes; filesystem metadata, quotas, other allocation policies and filesystem-specific reporting complicate interpretation. `df` does not establish the exact reserve configuration or the caller's usable quota. Some filesystems report unknown, dynamic, or unusual counters, including negative availability in exceptional cases. Do not force them into this simple model; consult the filesystem documentation and operator.

```text
Illustrative ordinary filesystem: T = 100 GiB
|----------- used 80 GiB -----------|-- available 15 --|- 5 -|
                                      free total = 20 GiB
                                      5 = free but excluded from A
```

Do not assume the filesystem's T equals the nominal disk size. Formatting metadata, allocator design, partition boundaries, multiple layers and shared storage can alter reported totals. The meaning of free space is constrained by the filesystem's allocation rules, not merely how much zero-filled media exists.

### 3.3 Utilization and rounding

For the usual GNU `df` nonnegative block counters and a positive denominator, the conventional displayed usage percentage is the ceiling of `100 × U / (U + A)`. This compares used space against used plus ordinary-user available space. It need not equal `100 × U / T`. Calculate from raw counters rather than rounded `-h` strings. If the denominator is zero, unknown or unusual, report the value as not interpretable by this simple formula and retain the actual tool output. Do not divide by zero.

**Worked example A:** U=80 GiB, A=20 GiB. `80/(80+20) × 100 = 80%`. If T=100 GiB and F=20 GiB, there is no gap between F and A in this model.

**Worked example B:** T=100 GiB, U=80 GiB, F=20 GiB, A=15 GiB. R=5 GiB. Ordinary-user usage = `80/95 × 100 = 84.2105...%`; integer upward rounding gives 85%. U/T=80%. Both are valid with their denominators explicitly stated. Adding U and A gives 95, not 100. Never “fix” the reserve as a first response.

**Worked example C:** a tiny positive usage fraction of 0.02% may appear as 1% in the rounded column. Conversely, the display can reach 100% when a small amount of availability remains. An integer percentage alone is not an exact space measurement.

## 4. Units and storage calculations

A byte is eight bits. Decimal prefixes grow by powers of 1000; binary prefixes grow by powers of 1024. Distinguish a filesystem allocation unit, the unit in a `stat` allocation count, and the display unit selected by `df` or `du`.

| Quantity | Bytes | Quantity | Bytes |
|---|---:|---|---:|
| 1 kB | 1,000 | 1 KiB | 1,024 |
| 1 MB | 1,000,000 | 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 | 1 GiB | 1,073,741,824 |
| 1 TB | 1,000,000,000,000 | 1 TiB | 1,099,511,627,776 |

**Worked example D:** a 500 GB decimal device has `500,000,000,000 / 1,073,741,824 ≈ 465.661 GiB` of nominal bytes before filesystem/partition overhead. The conversion alone is not evidence of missing storage.

**Worked example E:** `stat -c '%s %b %B'` returns illustrative `1000 8 512`. Apparent length=1000 bytes. Allocated estimate=`8 × 512=4096 bytes = 4 KiB`. Allocation exceeds length by 3096 bytes, but this does not measure every metadata byte attributable to this object. If `stat` gives `1048576 0 512`, the logical length is 1 MiB and reported allocation is zero. Do not multiply `%b` by the filesystem I/O block size `%o` or `stat -f %s`. `%B` is the unit of `%b`.

GNU `-h` scales by 1024 (often prints K/M/G without the iB suffix); `df -H` and `du --si` scale by 1000. GNU `-B1` selects byte-sized display units; it does not change on-disk block size. Default display units can depend on environment variables, including `DF_BLOCK_SIZE`, `DU_BLOCK_SIZE`, `BLOCK_SIZE`, `BLOCKSIZE`, `POSIXLY_CORRECT`. Use explicit flags and `LC_ALL=C` for reproducible fixture observations. Numbers in human-readable output are rounded and should not be added as exact measurements.

## 5. df — inspect filesystem capacity

### 5.1 Syntax and output

`df [OPTION]... [FILE]...` — a known existing path selects the containing filesystem. No argument lists mounted filesystems subject to GNU filtering and duplicate suppression; an absolute mounted device node is a special case (not used here). `df` does not measure unmounted filesystems. Prefer path arguments over a broad listing or a raw device path. A missing path is an error, not a zero-sized filesystem; permission issues or remote I/O can also fail.

| Option / form (GNU) | Meaning | Judgment |
|---|---|---|
| `df -h .` | Human-readable capacity for current path | Quick triage, not exact calculation. |
| `df -H .` | Decimal-scaled capacity | Match decimal reports. |
| `df -B1 .` | Explicit byte units | Reconcile arithmetic. |
| `df -T .` | Show filesystem type | Context for interpretation. |
| `df -i .` | Inode counters instead of block counts | Separate resource dimension. |
| `df -P .` | Portable output format | GNU default format may vary; still beware arbitrary paths. |
| `df --output=size,used,avail,pcent .` | Select columns | GNU extension; add `-B1` for explicit units. |
| `df --output=itotal,iused,iavail,ipcent .` | Selected inode columns | Do not combine `--output` with `-i`, `-T` or `-P`. |
| `df -l` | Limit to filesystems treated as local | Still broader than required; not a universal remote-I/O guarantee. |

Common columns: Filesystem is a source label (not always a device), Size is reported total, Used is allocator usage, Avail is ordinary-user availability, Use% is rounded utilization, Mounted on is the visible mount location. Different path arguments may produce the same filesystem counters. Do not add duplicated mount results or assume identical source labels prove identical underlying storage. Check exit status immediately: zero means successful reporting, nonzero indicates a failure; a zero status does not mean ample capacity.

### 5.2 Independent filesystem counters

GNU `stat -f -c '%S %b %f %a %c %d' PATH` returns fundamental block size, total blocks, free blocks, available blocks for non-superuser, total file nodes and free file nodes. These fields are in filesystem units, not the per-file `%b/%B` pair. Multiply the first four relevant block counts by `%S` as appropriate. Counters can change between calls. Even a single report is not an atomic application-level storage guarantee. `stat -f -c '%T' PATH` identifies filesystem type; `df -T` naming can differ. Filesystem statistics may be approximated or unsupported, particularly on pseudo/remote filesystems.

## 6. du — estimate reachable file and directory usage

### 6.1 Traversal and options

`du [OPTION]... [FILE]...` recursively examines a supplied tree. With no path, it uses the current directory. It normally reports allocated usage, which includes directory objects' own accounted space, not just the sum of regular-file lengths. It can be I/O intensive because it examines many entries. Use a known small tree, a suitable low-load time, and no elevation. `--max-depth=1` limits output depth, not traversal effort. A summary still scans descendants to compute totals.

| Option / form (GNU) | Purpose | Important caveat |
|---|---|---|
| `du -sh -- data` | Human-readable tree total | Rounded estimate, not filesystem capacity. |
| `du -sh --apparent-size -- data` | Logical/apparent total | May include directory and link object sizes; not just regular payload. |
| `du -s -B1 -- data` | Allocated estimate in bytes | Allocation may be shared. |
| `du -s -B1 --apparent-size -- data` | Apparent estimate in bytes | `du -sb` equivalent on GNU. |
| `du -a -B1 -- data` | Per-file and directory reports | Summing all lines double-counts nested totals. |
| `du -x -d 1 -B1 -- data` | Same-filesystem, first-level display | Depth does not bound scan; same-device bind mounts may not be excluded. |
| `du --inodes -x -d 1 -- data` | Estimate inode usage in tree | Not the total filesystem inode capacity; may be unsupported on other implementations. |
| `du -l -s -B1 -- data` | Count hard-linked names repeatedly | Not unique allocated bytes. |
| `du -P ...` | Do not follow symlinks (default) | Use known paths and avoid external targets. |
| `du -L ...` | Follow symlinks | Awareness only: can leave intended tree; do not use on unknown data. |
| `du -0 ...` | NUL-terminated output | Prefer robust parsing when filenames may include newlines. |

A `du` result is conditional on permissions, encountered names, selected boundary and concurrent changes. It may emit partial totals and a nonzero exit status. Preserve stderr and status; do not silently discard errors with `2>/dev/null` or report an incomplete result as complete. With pipelines, enable Bash `pipefail` or capture the producer's status; the final consumer's success cannot validate upstream enumeration. A failed traversal is not grounds for elevating to root. Never run a recursive scan on a path just because its name resembles a harmless folder.

### 6.2 Apparent size versus allocation

A regular file has a logical byte range from offset zero to its end (exclusive). The filesystem may allocate storage in blocks/extents larger than the payload; a small text file can consume one allocation unit. In a sparse file, some logical ranges have no data blocks. Reading an unwritten hole yields zeros. Creating a hole does not create equivalent physical zero-filled storage on filesystems that support sparse files. Writing into a hole can allocate storage later. `truncate -s 1M` means 1,048,576 bytes in GNU tools; it can discard data on an existing file, so use it only on a new disposable name. Actual allocation depends on filesystem and write timing. Copying or transferring sparse files can expand holes if the tools/target do not preserve them. Compression, deduplication and copy-on-write can also change the relationship between apparent bytes and physical allocation.

```text
Logical offsets: 0          4 KiB                       1 MiB
                 | data | ............. hole .............. |
Allocated view:  [block]        (no corresponding data extent)
```

Example F (I): a 1 MiB file with 4096 bytes reported allocated has a reported allocation ratio `4096/1048576 × 100 = 0.390625%`. This is not a compression ratio or exact physical-space savings without additional evidence. A sparse file can later require almost all its logical size. Never treat spare-looking holes as a guarantee of future write success.

### 6.3 Hard links and shared extents

Two hard links in the same filesystem normally refer to the same inode. `du` normally counts that inode once within an invocation; `--count-links` deliberately counts each occurrence. Separate invocations can each count the same object; adding the results can overestimate. Which pathname appears in a multi-argument report may depend on traversal/argument order. Check `(device,inode)` rather than only the inode number. Symbolic links are distinct objects; default `du` does not follow their targets. CoW reflinks, deduplication and snapshots may share data blocks between distinct inodes; ordinary `du` cannot derive unique exclusive physical consumption from inode accounting alone. Filesystem-specific tooling is a later topic; do not assume every byte reported by `du` can be reclaimed by removal.

## 7. Inode capacity and exhaustion

Recall Lesson 03: an inode identifies a filesystem object and contains metadata/references to data. New regular files, directories and symbolic links typically consume an inode; hard links add names but share the original inode. Directory entries and metadata still require allocation. Some filesystems allocate inodes from a fixed or bounded population; others allocate dynamically or report synthetic/unknown counters. `df -i` reports the filesystem's available accounting where meaningful, not a universal fixed physical table. Inode capacity is not byte capacity.

**Worked example G:** total=1000, used=900, free=100. Inode utilization=`900/1000 × 100=90%`. With 20 GiB available but no free inodes, creating a new file may still fail (existing files may still be extendable, subject to other constraints). Conversely, 1 million free inodes do not let an application allocate more bytes than permitted. `ENOSPC` may mean block or inode shortage or another filesystem allocation constraint; `EDQUOT` indicates quota limits where implemented. A read-only filesystem may produce `EROFS`; a permission denial is not a storage-exhaustion diagnosis.

**Worked example H:** a synthetic pipeline plans 30,000 shards, each a distinct 1 KiB file. Logical payload ≈29.30 MiB; if each uses 4096 allocated bytes, payload allocation alone ≈117.19 MiB. It needs roughly 30,000 file inodes plus directory/other objects. If only 10,000 inodes remain, this design cannot finish under the simple fixed-inode assumption even if gigabytes are free. Use workload-appropriate batching and retention planning; do not try the large fixture to prove the point.

## 8. Diagnosing df/du discrepancies safely

| Possible mechanism | Typical observation | Read-only next evidence / boundary |
|---|---|---|
| Scope mismatch | Whole filesystem `df` exceeds a single project's `du` | Identify intended path, filesystem and authorized subtrees; do not scan everything. |
| Nested mounts | `du` includes another filesystem while `df` describes only the starting filesystem | Use `du -x` on a bounded known tree, inspect mount topology in Lesson 14; same-device aliases remain possible. |
| Hidden underlying names | A mount obscures existing entries from the current view | Compare authorized mount inventory; never unmount to investigate on a live system. |
| Permissions | `du` returns partial totals with errors | Keep stderr/status; request scoped operator evidence rather than bypassing controls. |
| Deleted-but-open | Name absent but process holds file reference | Review service owner evidence, relevant descriptor lifecycle; detailed lsof deferred to performance/troubleshooting. |
| Metadata/reserve | Allocator consumption exceeds reachable data, or T ≠ U+A | Inspect raw counters, distinguish free-but-unavailable space; no reserve modification. |
| Sparse/compression/shared extents | Logical and allocated estimates differ; `du` over/underestimates unique physical footprint | Compare per-file stat and filesystem semantics; no forced copies. |
| Quotas, thin provisioning or remote policies | Writes fail despite aggregate free space | Ask storage owner for quota/backing pool/accounting data; no evasion. |
| Concurrent workload | Totals shift during measurement | Record time, collect repeat scoped observations; do not promise an atomic snapshot. |

### 8.1 Deleted-but-open mechanism

Reuse the link-count demonstration from Lesson 03; the new emphasis is why accounting diverges. A normal directory traversal visits names, not every held reference. When the last hard link is removed but a process still holds an open reference, the object remains alive. Its data may continue to consume allocated space. When the final relevant reference is released, the filesystem can reclaim storage subject to snapshots/shared extents and its own accounting/delayed reclamation. File-backed mappings and other references can extend lifetime. A deleted path is not evidence of immediate reclamation, nor is closing a descriptor evidence of physical erasure.

```text
Before unlink:   name --> inode --> data
                          ^
                          | open descriptor
After unlink:    no name  inode --> data (may remain allocated)
                          ^
                          | open descriptor
After final reference:    reclaimable under filesystem policy
```

Do not kill, restart, truncate through `/proc`, or close another process's file descriptors to force recovery. For real incidents, the service owner must evaluate safe log rotation/reopen, planned restart, workload impact, data retention and recovery. Do not blindly delete logs or checkpoints. Detailed lsof and service lifecycle commands belong downstream.

### 8.2 Diagnostic workflow

1. Record the failed operation, timestamp, exact diagnostic and affected authorized path. Stop repeated writes if the workload is failing.
2. Confirm the path and filesystem type; use `df -h` for quick context, `df -B1` for arithmetic, `df -i` for inode counters. Confirm both resource dimensions, not only the percentage.
3. Establish scope and identity. Check the mount namespace (Lesson 14), permissions (Lesson 06/09), quotas and other applicable policy through authorized owners. Do not confuse a container's visible mount view with the host's capacity.
4. Use a bounded `du -x -d 1 -B1` scan only of the relevant approved small tree; record status and errors. Use `stat` on representative files; compare logical and allocated lengths. Avoid unbounded traversal of production data.
5. Explain likely discrepancies in terms of mechanisms. Distinguish observed fact from hypothesis. Repeat scoped observations where safe if the workload is changing.
6. Report current usage, absolute headroom, trend, affected workload, confidence and safest authorized next action. Do not perform cleanup, resize, quota changes or mount modifications as part of this lesson.

## 9. Guided controlled investigation

**R/F only.** All eight code blocks form a single Bash exercise, run in order in the same fresh ordinary-user Bash session; the first starts a subshell via parentheses and the final closes it. For practical usability, copy the complete eight blocks consecutively into one local script *without* Markdown fences or explanatory prose; review it, syntax-check with `bash -n SCRIPT`, then execute `bash SCRIPT` from the admitted workspace. Do not execute isolated fragments or run from a privileged shell. The script uses `set -eu` and `pipefail` inside the subshell; failure stops the sequence. Expected negative operations are handled explicitly. `set -e` is not a substitute for explicit verification. All numeric parsing below is limited to this synthetic fixture or the explicitly selected raw numeric counters. Do not generalize the simple text parsing to arbitrary hostile paths.

Before running, read local `man df`, `man du`, `man stat`, `man truncate` or their `--help` pages. Check the GNU versions and supported flags. If the environment is not suitable, use the supplied illustrative calculations and mark execution P. No installations required. Predict each checkpoint before executing. The fixture uses a newly generated private directory, absolute paths and no recursive deletion. If interrupted, preserve the path locally, close the lab session (which closes its descriptors), inspect the exact directory and restore its synthetic restricted directory mode if necessary, and remove only the known synthetic entries after rechecking ownership/identity. Unknown entries or identity changes require stopping, not a forced cleanup. Nothing outside the fixture is intentionally modified.

### Checkpoint 1 — Admission and filesystem baseline (R/F)

```bash
(
set -eu
set -o pipefail
export LC_ALL=C
umask 077
[ "$(id -u)" -ne 0 ] || { echo 'STOP: root identity'; exit 1; }
for tool in id df du stat truncate mktemp mkdir chmod ln rm rmdir cat grep awk; do
    command -v "$tool" >/dev/null || { echo "Missing: $tool"; exit 1; }
done
# Require no effective or permitted capabilities for permission-denial testing.
awk '/^Cap(Prm|Eff):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status || { echo 'STOP: capability admission failed'; exit 1; }
cd -- "$HOME"
[ -O . ] && [ -w . ] || { echo 'STOP: unowned/unwritable home'; exit 1; }
read -r unit total free avail itotal ifree < <(stat -f -c '%S %b %f %a %c %d' -- .)
[[ $unit =~ ^[0-9]+$ && $avail =~ ^[0-9]+$ && $itotal =~ ^[0-9]+$ && $ifree =~ ^[0-9]+$ ]] || exit 1
(( unit > 0 && avail >= (67108864 + unit - 1) / unit )) || { echo 'STOP: insufficient/unknown capacity'; exit 1; }
if (( itotal > 0 )); then
    (( ifree >= 100 )) || { echo 'STOP: insufficient inodes'; exit 1; }
else
    echo 'STOP: inode capacity unknown; use paper alternative'; exit 1
fi
lab=$(mktemp -d -- "$PWD/capacity-lab.XXXXXXXX")
chmod 0700 -- "$lab"
chmod g-s,u-s,o-t -- "$lab"
[ -d "$lab" ] && [ ! -L "$lab" ] && [ -O "$lab" ] || exit 1
[ "$(stat -c '%a' -- "$lab")" = 700 ] || exit 1
lab_identity=$(stat -c '%d:%i' -- "$lab")
printf 'Private fixture created; type: '
stat -f -c '%T' -- "$lab"
df -h -- "$lab"
df -i -- "$lab"
df -B1 --output=size,used,avail,pcent -- "$lab"
printf 'Raw fs counters (unit,total,free,avail,inodes,ifree): '
stat -f -c '%S %b %f %a %c %d' -- "$lab"
echo 'CHECKPOINT 1 PASS'
```

Expected: private mode 700, available positive capacity, actual filesystem and inode counters. Values vary. The check does not reserve space or establish production readiness. If the tool fails, stop; do not loosen the admission threshold to force execution. Record counters privately before proceeding. A shared/global workload may change them.

### Checkpoint 2 — Small file and exact units (F)

```bash
mkdir -- "$lab/data"
printf 'hello\n' > "$lab/data/a.txt"
read -r length blocks blockunit < <(stat -c '%s %b %B' -- "$lab/data/a.txt")
[ "$length" -eq 6 ] || exit 1
allocated=$((blocks * blockunit))
printf 'a.txt apparent=%s allocated=%s (unit=%s)\n' "$length" "$allocated" "$blockunit"
read -r du_alloc _ < <(du -B1 -- "$lab/data/a.txt")
read -r du_length _ < <(du -b -- "$lab/data/a.txt")
[ "$du_alloc" -eq "$allocated" ] && [ "$du_length" -eq 6 ] || exit 1
du -sh -- "$lab/data"
du -sh --apparent-size -- "$lab/data"
echo 'CHECKPOINT 2 PASS'
```

Predict length 6 (five letters and newline). The allocated count is filesystem-dependent. The assertions compare raw allocation estimates and logical lengths on a stable small regular file. `du` tree output may include directory allocation; do not require the total to equal the file's allocation.

### Checkpoint 3 — Sparse file (F)

```bash
[ ! -e "$lab/data/sparse" ] && [ ! -L "$lab/data/sparse" ] || exit 1
truncate -s 1M -- "$lab/data/sparse"
read -r sparse_len sparse_blocks sparse_unit < <(stat -c '%s %b %B' -- "$lab/data/sparse")
[ "$sparse_len" -eq 1048576 ] || exit 1
sparse_alloc=$((sparse_blocks * sparse_unit))
read -r sparse_du _ < <(du -B1 -- "$lab/data/sparse")
read -r sparse_apparent _ < <(du -b -- "$lab/data/sparse")
[ "$sparse_du" -eq "$sparse_alloc" ] && [ "$sparse_apparent" -eq 1048576 ] || exit 1
printf 'Sparse candidate: apparent=%s allocated=%s\n' "$sparse_len" "$sparse_alloc"
if (( sparse_alloc < sparse_len )); then
    echo 'Sparse allocation observed'
else
    echo 'Sparse allocation saving not observed on this filesystem'
fi
echo 'CHECKPOINT 3 PASS (sparse saving is conditional)'
```

Predict logical length 1 MiB, and expect less allocation on a sparse-capable filesystem. A lack of savings is not an assertion failure or reason to allocate more. Record the actual observed outcome, not just the filename. No block device or existing file is written.

### Checkpoint 4 — Hard links and unique accounting (F)

```bash
mkdir -- "$lab/links"
printf 'link-data\n' > "$lab/links/original"
ln -- "$lab/links/original" "$lab/links/alias"
[ "$(stat -c '%d:%i' -- "$lab/links/original")" = "$(stat -c '%d:%i' -- "$lab/links/alias")" ] || exit 1
[ "$(stat -c '%h' -- "$lab/links/original")" -eq 2 ] || exit 1
read -r once _ < <(du -b -s -- "$lab/links")
read -r repeated _ < <(du -b -s -l -- "$lab/links")
[ "$((repeated - once))" -eq 10 ] || exit 1
printf 'Hard-link apparent total: once=%s repeated=%s delta=%s\n' "$once" "$repeated" "$((repeated-once))"
read -r inode_once _ < <(du --inodes -s -- "$lab/links")
read -r inode_repeat _ < <(du --inodes -s -l -- "$lab/links")
[ "$inode_once" -eq 2 ] && [ "$inode_repeat" -eq 3 ] || exit 1
printf 'Tree inode estimate once=%s count-links=%s\n' "$inode_once" "$inode_repeat"
echo 'CHECKPOINT 4 PASS'
```

The payload is ten bytes. The total includes the directory's own apparent length, which is variable; comparing the difference removes that term. Expect two unique objects (directory plus file) and three counted objects with repeated links. This is a small-tree estimate, not a measurement of `df -i` delta across the entire shared filesystem.

### Checkpoint 5 — Scope, permissions and partial results (F/R)

```bash
mkdir -- "$lab/restricted"
printf 'private\n' > "$lab/restricted/hidden.txt"
du -x -d 1 -B1 -- "$lab"
chmod 000 -- "$lab/restricted"
if du -s -B1 -- "$lab/restricted" > "$lab/partial.out" 2> "$lab/partial.err"; then
    chmod 0700 -- "$lab/restricted"
    echo 'STOP: expected denied directory read did not fail'; exit 1
else
    scan_status=$?
fi
chmod 0700 -- "$lab/restricted"
[ "$scan_status" -ne 0 ] && grep -q 'Permission denied' "$lab/partial.err" || exit 1
printf 'Restricted traversal status=%s; permission denial verified\n' "$scan_status"
du -s -B1 -- "$lab/restricted"
echo 'CHECKPOINT 5 PASS'
```

The restriction applies to a directory owned by the current ordinary user. This experiment tests an actual traversal denial and then recovers the fixture. If a capability or filesystem behavior bypasses the restriction, the test stops and restores mode. Do not treat partial stdout as authoritative. The `-x` call exercises syntax and a single-filesystem scan; it does not prove exclusion of a different mounted device. Cross-device verification is deferred.

### Checkpoint 6 — Open-but-unlinked file (F)

```bash
printf 'retained\n' > "$lab/data/held.txt"
exec 3< "$lab/data/held.txt"
held_identity=$(stat -c '%d:%i' -- "$lab/data/held.txt")
held_alloc=$(stat -c '%b %B' -- "$lab/data/held.txt")
rm -- "$lab/data/held.txt"
[ ! -e "$lab/data/held.txt" ] && [ ! -L "$lab/data/held.txt" ] || exit 1
[ "$(stat -L -c '%d:%i' -- /proc/self/fd/3)" = "$held_identity" ] || exit 1
[ "$(stat -L -c '%h' -- /proc/self/fd/3)" -eq 0 ] || exit 1
[ "$(stat -L -c '%b %B' -- /proc/self/fd/3)" = "$held_alloc" ] || exit 1
[ "$(cat <&3)" = retained ] || exit 1
printf 'Unlinked object: zero names, data readable, allocation fields=%s\n' "$held_alloc"
exec 3<&-
# BASHPID identifies this Bash subshell; the builtin test opens no external process.
[ ! -e "/proc/$BASHPID/fd/3" ] && [ ! -L "/proc/$BASHPID/fd/3" ] || exit 1
echo 'CHECKPOINT 6 PASS'
```

This is a read-only descriptor of a tiny file you created. The external `stat` process inherits descriptor 3 and observes its own `/proc/self/fd/3`; `-L` follows that link to the object. `$$` in a Bash subshell can refer to the outer shell, so use `BASHPID` to inspect this subshell only. The `exec 3<&-` operation closes the lab's descriptor, and the builtin path tests verify its absence; the subshell ends at checkpoint 8. Do not inspect arbitrary process descriptors. Expect zero links and identical per-object allocation fields until closure. A tiny object cannot establish an observable `df` delta on a shared filesystem; do not enlarge it. The experiment does not measure actual physical reclamation.

### Checkpoint 7 — Capacity report and arithmetic (R)

```bash
read -r fs_size fs_used fs_avail fs_percent < <(df -B1 --output=size,used,avail,pcent -- "$lab" | awk 'NR==2 {print $1,$2,$3,$4}')
[[ $fs_size =~ ^[0-9]+$ && $fs_used =~ ^[0-9]+$ && $fs_avail =~ ^[0-9]+$ && $fs_percent =~ ^[0-9]+%$ ]] || exit 1
# awk avoids shell integer multiplication overflow on large capacity counters.
awk -v t="$fs_size" -v u="$fs_used" -v a="$fs_avail" -v shown="$fs_percent" 'BEGIN {
    if (u+a <= 0) exit 1;
    p=100*(u/(u+a)); c=int(p); if (p>c) c++;
    printf "bytes total=%s used=%s available=%s gap=%.0f\n",t,u,a,t-u-a;
    printf "ordinary utilization=%.6f%% ceiling=%d%% df=%s\n",p,c,shown;
    # Floating-point near-integer rounding can differ at a boundary; report rather than conceal.
    if (c+0 != shown+0) print "Investigate rounding/counter semantics";
}'
df --output=itotal,iused,iavail,ipcent -- "$lab"
du -x -s -B1 -- "$lab/data"
du -x -s -B1 --apparent-size -- "$lab/data"
du --inodes -x -s -- "$lab/data"
echo 'CHECKPOINT 7 PASS'
```

Record time and filesystem type in your report. The raw `df` columns come from one invocation to reduce timing mismatch. `awk` floating-point arithmetic is an approximation for very large integer counters; use exact integer arithmetic in an appropriate analysis tool if precision is consequential. The output mismatch warning is deliberate: do not certify unknown filesystem counters by forcing a formula. The difference `T-U-A` is an accounting gap, not a confirmed reserve configuration. No summing rounded human-readable values.

### Checkpoint 8 — Exact cleanup and absence verification (F)

```bash
[ -d "$lab" ] && [ ! -L "$lab" ] && [ -O "$lab" ] || exit 1
[ "$(stat -c '%d:%i' -- "$lab")" = "$lab_identity" ] || exit 1
for p in "$lab/data" "$lab/links" "$lab/restricted"; do
    [ -d "$p" ] && [ ! -L "$p" ] && [ -O "$p" ] || exit 1
done
rm -- "$lab/data/a.txt" "$lab/data/sparse" "$lab/links/original" "$lab/links/alias" \
      "$lab/restricted/hidden.txt" "$lab/partial.out" "$lab/partial.err"
rmdir -- "$lab/data" "$lab/links" "$lab/restricted"
rmdir -- "$lab"
[ ! -e "$lab" ] && [ ! -L "$lab" ] || exit 1
echo 'CHECKPOINT 8 PASS — fixture absent'
)
```

Only known fixture names are removed, and `rmdir` refuses nonempty directories. Private workspace isolation reduces race risk but does not establish safety against a malicious same-UID process; do not run in an adversarial environment. If a check fails, stop and inspect locally rather than applying recursive removal. Verify the original working directory and shell mask were not changed by the subshell. No backup of synthetic data is needed; no real data is touched. In production, any state-changing cleanup needs its own reviewed retention, backup, authorization and recovery plan.

## 10. Engineering application, compatibility and troubleshooting

### 10.1 Practical decision cases (I/S)

| Context | Example observation | Engineering response |
|---|---|---|
| ML training | Checkpoint volume 18 GiB available; next checkpoint estimated 12 GiB; concurrent writer and temporary file required | Measure peak simultaneous storage, keep headroom, pause launch if insufficient; do not delete the last recoverable checkpoint. |
| Data engineering | 70% byte headroom but 98% inode usage | Estimate required object count, examine shard design, request approved retention or provision changes; no mass-file creation test. |
| DevOps/SRE | `df` high, approved log tree `du` low | Verify mount scope, traversal errors and open-file hypotheses with service owner; no blind restart or truncation. |
| Backend systems | Upload writes fail with quota diagnostic despite free space | Escalate per-user/project quota and workload policy; do not attempt to evade quotas. |
| AI infrastructure | Container `df` shows overlay backing usage not expected host disk inventory | Inspect mount namespace and platform storage configuration through approved interfaces. |
| Software engineering | Build cache reports large apparent bytes but lower allocated estimate | Identify sparse/shared files, scope and retention before any cleanup; test reproducible cache regeneration separately. |

Capacity planning example I: baseline availability 50 GiB, measured net growth 4 GiB/day over representative observations, planned operating floor 10 GiB. `(50−10)/4=10 days` until floor under a constant-rate model. This is a forecast, not a promise: bursty checkpoints, retention, concurrent writes and allocator effects may dominate. If growth is zero or negative, the simple positive-rate ETA does not apply. Establish separate inode thresholds and workload-specific headroom. Example operational policy (proposed, not universal): warn based on either a meaningful projected floor breach or sustained high usage; reserve enough space for largest expected temporary + final artifacts plus concurrent growth and recovery margin. A single 80% threshold is not appropriate for all volumes.

### 10.2 Compatibility boundaries

| Environment | What transfers | What must be verified |
|---|---|---|
| Debian/Ubuntu GNU Linux | `df`, `du`, `stat` syntax used here | Version, local FS type, quota and inode semantics. |
| Fedora/RHEL GNU Linux | Core concepts and many GNU options | Installed version, SELinux restrictions, XFS/dynamic inode behavior. |
| Full disposable Linux VM | Safe isolated fixture and observations | Guest mount/device mapping; hypervisor thin backing not measured by guest. |
| WSL Linux-native filesystem | Often GNU utilities and Linux-like semantics | WSL version and filesystem type; Windows-mounted drives have different storage/metadata semantics. |
| Container/overlay | Visible mount accounting and private fixture | Overlay lower/upper sharing, writable layer, host quota, namespace; not a full host inventory. |
| NFS/remote filesystem | General distinction between capacity and traversal | Server counters, quotas, caching, remote latency, possible errors; no live remote lab. |
| BusyBox/BSD | General `df` and `du` concepts | GNU flags (`--output`, `--inodes`, `%B`, `-B1`) may differ or be unavailable. Use local manual and mark P rather than copying blindly. |
| CoW filesystems | Apparent versus reported allocation | Shared extent/snapshot accounting and exclusive versus referenced space need filesystem-specific tools. |

Use `man` or `--help` and `--version` before adopting a command on a different platform. A tool version check is not a compatibility test. When a required utility is absent, use a prepared local Linux VM or illustrative evidence; do not install software or change the primary host for this lesson.

### 10.3 Common mistakes and recovery

| Symptom or mistake | Likely issue | Safe response |
|---|---|---|
| `df: ... No such file or directory` | Nonexistent path or broken reference | Verify exact path and approved parent; no fabricated zero. |
| `du: ... Permission denied` | Access/traversal restriction | Keep status, mark partial; request scoped evidence. |
| `du -h` totals do not sum | Rounding and nested directory totals | Use raw bytes; do not sum overlapping summaries. |
| `df` used + available differs from total | Free-but-unavailable gap or other accounting | Compare `stat -f` and raw `df`; no reserve change. |
| `du -b` exceeds `du -B1` | Sparse/shared/compressed representation or reporting differences | Inspect `%s %b %B` and filesystem-specific semantics. |
| Two aliases seem to consume twice the bytes | Separate invocations or `-l` | Check device/inode and compare within a single bounded invocation. |
| `df -i` prints unknown or unhelpful values | Unsupported/dynamic reporting | Mark unknown; consult platform operator. |
| Output says full but path is on another mount | Wrong scope | Recheck actual target and namespace. |
| `ENOSPC` with apparently free bytes | Inodes, metadata, quota/backing constraints or stale accounting | Collect both counters and exact errors; escalate with evidence. |
| Long traversal | Large or remote scope, busy I/O | Stop the approved scan safely, narrow scope; never escalate privilege or broaden scan. |
| Cleanup fails | Permissions, unexpected objects, or changed path identity | Stop, inspect fixture, restore only known restricted mode; no forced cleanup. |

## 11. Independent exercises (no solutions supplied)

Complete without copying the guided outputs or consulting an AI-generated solution. Predict results, consult installed documentation, then demonstrate reasoning. All real operations must satisfy the same R/F safety contract and stay inside a fresh private fixture; use paper simulations for resource exhaustion. A failed attempt is useful evidence if diagnosed and corrected safely.

1. Convert 750 decimal GB to GiB; convert 2.5 GiB to bytes; identify which conversions are exact.
2. Given T=200 GiB, U=150 GiB, A=40 GiB, compute F, R, U/T and GNU-style ordinary utilization with upward rounding. Explain why the two percentages differ.
3. Interpret a `stat` triple `8193 24 512`; calculate allocation and difference; explain which metadata is not established.
4. Design a new bounded sparse-file example (at most 256 KiB logical length), predict length and allocation on the admitted filesystem, measure with two independent tools, and explain any discrepancy.
5. Create a tiny file with two hard links in your private fixture. Predict ordinary versus repeated `du` apparent and inode totals; verify identity and clean up exact names.
6. Explain why adding `du -a` lines is unsafe; demonstrate a small directory tree with non-overlapping reports and document scope.
7. Compare `df -h`, `df -H`, `df -B1` and `df -i` for the same authorized path. Record version, units and status. Calculate usage independently from raw columns.
8. Interpret a simulated filesystem with 5 TiB byte capacity, 2 TiB available, 99,999 of 100,000 inodes used. A job will create 100 new files. Diagnose the limiting resource and propose a safe plan without executing it.
9. Design a read-only diagnostic report for a service with high `df` usage and a small `du` total. Rank at least four hypotheses and name evidence that would distinguish them.
10. Predict what happens to a tiny synthetic file's `stat` link count and allocation fields after unlink while open. Reproduce safely or explain the documented mechanism if `/proc` is unavailable; do not measure physical reclamation by filling space.
11. A simulated scan returns a subtotal and nonzero status with permission errors. Explain what can and cannot be concluded, and prepare an authorized evidence request.
12. Plan headroom for a synthetic model-training workload with a 9 GiB final checkpoint, 9 GiB temporary file, 3 GiB concurrently retained previous checkpoint not yet included in the budget, and 4 GiB expected concurrent growth. Include a justified safety margin; distinguish present used space from incremental requirements to avoid double-counting.
13. Give a no-notes five-minute explanation of `df` versus `du`, sparse allocation, reserved-space accounting, inode exhaustion and mount-boundary caveats. Defend why no system modification is required to diagnose them.

## 12. Evidence, mastery and curriculum handoff

### 12.1 Capacity report template

Use this as a learner-created artifact in your learning notes, not as an additional scheduled curriculum file. Include real evidence only after executing independently.

| Field | Record |
|---|---|
| Date/time and environment | Linux distribution, kernel, tool versions, filesystem type, namespace context; redact identifying paths. |
| Authorization/scope | Approved path, read-only observations, private fixture, exclusions and safety limits. |
| Block counters | Raw total, used, available, display unit, rounded usage and independently computed percentage. |
| Inode counters | Total, used, available/free as reported; meaningful/unknown qualification. |
| Per-object allocation | Logical length, block count, block unit, calculated allocation, observed `du`. |
| Tree estimates | Exact scan scope and flags, logical/allocated estimates, inode estimate, elapsed observation context. |
| Errors/status | Original diagnostics, exit status, partial or unknown coverage. |
| Discrepancies | Evidence-supported mechanisms; separate hypotheses and unresolved questions. |
| Operational decision | Bytes vs inodes vs another constraint; proposed action and who must authorize it. |
| Cleanup | Exact verification of synthetic fixture absence. |

### 12.2 Mastery gate (proposed lesson-level rubric)

The following is a proposed assessment design; module-level mastery standards remain authoritative. Score out of 20: mechanism and scope 4; unit/percentage/allocation calculations 4; independent command selection and evidence 4; discrepancy analysis and troubleshooting 4; safety and engineering judgment 4. Suggested minimum 16/20 plus all mandatory safety gates. Require accurate calculations, meaningful treatment of unknown values and a clear no-notes explanation. Safety gates: no privilege escalation or broad unapproved scan; no disk/inode exhaustion; no real file changes; all fixture operations confined and cleanup verified; no fabricated evidence. If the environment cannot support a practical objective, mark P and complete it later in a suitable approved lab; theory alone is not live competency. If you fail a gate, revisit prerequisite sections and rerun only the safe bounded exercise. Do not mark mastery on the basis of reading or author-side tests.

### 12.3 Handoff

- Next: [Lesson 14 — storage-device inventory](14-lsblk-blkid-findmnt-and-storage-device-inventory.md): map filesystem statistics to device topology and mount namespace.
- Later: [Lesson 15 — mounting](15-mount-umount-fstab-and-safe-read-only-mounts.md), [Lesson 16 — partitions and filesystem architecture](16-partitions-filesystems-lvm-and-raid-awareness.md), [Lesson 17 — checks and recovery](17-filesystem-checks-fsck-and-offline-recovery-awareness.md), [Lesson 18 — durability](18-sync-buffered-writes-and-data-durability.md). Do not execute these administrative tasks in advance.
- Reuse the capacity report in later module laboratories, storage projects and troubleshooting/capstone tasks. Those files own extended device operations, recovery and end-to-end acceptance criteria.

**Exit judgment:** before changing a storage system, identify the affected path, filesystem, resource, evidence quality and authorized owner. Capacity inspection is a diagnostic capability, not permission to reclaim storage.
