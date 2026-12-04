# 18 — sync, buffered writes and data durability

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`  
**Original lesson:** 18 · **Scheduled file:** 18/70  
**Suggested duration:** 3–4 active hours (proposed).  
**Scope:** foundational Linux persistence, scoped synchronization, checkpoint publication and engineering judgment. No power interruption, crash injection, global flushing, device-cache changes, kernel tuning or production shutdown.

## 1. Purpose and learning outcomes

A training program prints “checkpoint saved” and exits. Its file is visible and a checksum matches immediately. After a sudden interruption, however, the latest checkpoint may be absent, incomplete or logically inconsistent. Why? The successful write and the observed bytes answer different questions from whether a complete transaction can survive a specified failure.

This lesson completes SC03 by connecting the storage layers studied in Lessons 13–17 with the lifetime of a write. Learn to specify *what* must persist, *when* success may be acknowledged, and *which* failure domain the storage contract covers. The goal is not to make every file write synchronous; it is to design an explicit, appropriate persistence boundary.

By the end you should be able to:

- Trace ordinary buffered writes through application buffers, the kernel page cache, filesystem allocation, the block layer and storage caches.
- Explain dirty pages, background writeback, throttling and delayed write errors.
- Differentiate successful write, application-buffer flush, file synchronization, atomic name publication and durable transaction acknowledgement.
- Explain GNU `sync`, `sync -d FILE`, `sync FILE`, `sync -f FILE`, `fsync`, `fdatasync` and `syncfs`, including scope and status limitations.
- Describe journaling, recovery, storage cache ordering and the limits of readback and checksums.
- Design and verify a bounded single-file checkpoint publication workflow; recognize when a multi-file or distributed transaction requires more.
- Explain safe application shutdown and unmount prerequisites, and reason about latency, throughput, recovery point and cost trade-offs.
- Produce evidence without claiming hardware persistence or crash survival from an ordinary successful execution.

## 2. Prerequisites, progression and admission

| Prerequisite | Retrieve and apply |
|---|---|
| Stage 0 memory, caching, storage and OS foundations | Volatile RAM versus persistent media, process/kernel boundary, caching and storage controllers |
| [Lesson 03 — inodes and directory entries](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Names and objects differ; open references survive name replacement |
| [Lesson 07 — modes and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Restrictive fixture creation; inherited policy |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Scope, authorization and recovery boundaries |
| [Lesson 13 — capacity](13-df-du-filesystem-capacity-and-inode-usage.md) | Delayed allocation, block/inode headroom, deleted-open objects |
| [Lesson 14 — inventory](14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Identify containing filesystem and uncertainty about device backing |
| [Lesson 15 — mounts](15-mount-umount-fstab-and-safe-read-only-mounts.md) | Mount namespace, read-only limitations, quiescence and unmount |
| [Lesson 16 — storage layers](16-partitions-filesystems-lvm-and-raid-awareness.md) | Multiple cache and failure domains, RAID versus backup |
| [Lesson 17 — checks and recovery](17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | Structural consistency is not application correctness |

Read §§3–8 first. Predict each practical result, consult installed `man sync` and `man 2 fsync` where available, then perform §9. A small supplied Python 3 program illustrates system-call boundaries: you are **not** expected to know Python programming or implement it independently at this stage. Read the explanation before running it. If Python is unavailable, complete the Bash-only checkpoints and mark API experiments pending; do not install packages merely to finish. Later programming and reliability engineering roadmaps own full implementation, concurrency and crash testing.

Safety classes: **R** = scoped read-only inspection; **F** = modification of private synthetic fixtures only; **V** = separately authorized disposable guest operations; **H** = high-impact operations (excluded from learner execution). Evidence labels: **D** documented, **I** illustrative prediction, **S** executed simulation, **E** actual observation, **P** pending/unavailable. Do not relabel a prediction or simulation as a physical durability test.

Admission: ordinary non-root Bash on Linux, zero effective and permitted capabilities, an authorized private home directory, at least 16 MiB free in the containing filesystem (proposed small-lab admission threshold, not an operational capacity standard). No shared or production workload, synchronized cloud folder, sensitive artifact, network filesystem or real model. Use a fresh private directory; no existing files, no arbitrary target selection and no elevated command. The maximum payload per fixture is a few dozen bytes. No stress tests, `drop_caches`, writes to `/proc/sys`, raw-device operations, global `sync`, filesystem-wide `sync -f`, forced reboot or forced unmount. A file-scoped request can still trigger shared filesystem journal I/O; it is not a guarantee of zero unrelated storage traffic. Stop if the environment is not authorized or the filesystem/identity is uncertain. A successful container test says nothing about its physical storage backing.

## 3. From write to persistence: internal architecture

### 3.1 Why buffering exists

Applications may produce many small writes. A language runtime can collect them in a user-space buffer to reduce system-call overhead. When a runtime passes bytes to the kernel, ordinary buffered file I/O usually copies them into cached memory associated with the file. The kernel can merge adjacent writes, schedule I/O efficiently and allow a process to continue while slower storage catches up. RAM is generally volatile. The kernel page cache is a system-managed cache of file contents, not a second independent durable copy.

```text
Application (training process, database, log writer)
     | serialize / write to runtime buffer
     v
User-space buffer (optional; volatile)
     | flush / write system call
     v
Kernel VFS + page cache (dirty file pages or folios)
     | writeback + filesystem allocation / metadata transactions
     v
Filesystem + block layer (requests, ordering, completion)
     | transport / controller / hypervisor / remote service
     v
Device cache (may be volatile or power-loss-protected)
     | device honors persistence/flush contract
     v
Persistent media / defined stable-storage boundary
```

Not every filesystem follows this literal block-device path. tmpfs is memory-backed; network filesystems may send requests to a server; DAX and direct I/O can bypass parts of the ordinary page-cache path; virtualization and distributed storage add further layers. The diagram is a model for ordinary local buffered regular-file I/O. Each layer's acknowledgement has a specific meaning.

### 3.2 A successful write is not a committed transaction

`write(fd, buf, count)` asks the kernel to transfer up to `count` bytes to an open file. Its return value is the number transferred; a short write is possible and must be handled. A negative return in C means failure with an associated `errno`. A runtime can buffer data before calling `write`, so a successful high-level write may establish less than a successful system call. Closing a file can flush a runtime buffer and report errors; ordinary close does not promise persistence. A reader can see recently written bytes through the page cache before those bytes reach stable storage. The file's logical size may also be updated before physical allocation completes. Some errors emerge later during writeback, synchronization or close.

| Event | What it establishes | What it does not establish |
|---|---|---|
| Runtime write accepted | Runtime accepted a payload | Kernel or storage acceptance |
| Runtime `flush()` succeeds | Buffered bytes passed toward the OS | Persistent device storage |
| `write()` returns full byte count | Kernel accepted the bytes for that call | Crash persistence or full logical transaction |
| Readback/hash matches | Observed bytes match expectation now | That those bytes came from persistent media |
| `fsync()` succeeds | File synchronization completed under the implemented storage contract | New name durable, other files committed, hardware fault immunity |
| Same-filesystem rename succeeds | Atomic replacement of the destination name for live lookup | Crash persistence of directory metadata |
| Required directory synchronization succeeds | Directory persistence request completed under its contract | Every higher-level invariant or independent backup exists |
| Application commit acknowledged | Application protocol reached its declared commit boundary | Survival outside the declared failure model |

Example 1 (I): an application accepts a 64 KiB record and a system call reports 48 KiB written. Remaining bytes = 64 − 48 = 16 KiB = 16,384 bytes. The caller must handle the remaining portion or fail the transaction. A second call may also be partial. Never interpret “no exception yet” as complete publication.

### 3.3 Dirty pages, writeback and memory pressure

A dirty cached page contains modified contents requiring writeback under the filesystem's ordinary semantics. A clean cached page has no outstanding modification of that kind and may be reclaimed, subject to other references and kernel policy. Writeback selects dirty data, submits I/O, handles completion and may mark it clean. A page can be dirtied again while writeback is in progress. Memory pressure, dirty thresholds, age and explicit synchronization influence the process. Writers can be throttled when dirty memory grows faster than the storage layer drains it. Delayed allocation can make space or quota failures appear after the original write; don't assume checking `df` guarantees every future write succeeds.

Illustrative accounting: if 8,192 pages are dirty and page size is 4 KiB, their nominal page bytes equal 8,192 × 4,096 = 33,554,432 B = 32 MiB. Page size is architecture-dependent; huge pages/folios, overlap and filesystem metadata complicate real accounting. Dirty memory is not an exact measurement of pending device bytes or a promise of what is lost in a crash.

### 3.4 Read-only observability and configuration awareness

`grep` on `/proc/meminfo` can show `Dirty`, `Writeback` and `Cached` fields. These are scoped to what the running kernel exposes (often system-level rather than a container's private workload); they change concurrently and cannot be attributed to a single fixture without suitable tracing. `/proc/sys/vm/` exposes kernel settings where permitted. Understand, do not change, these settings:

| Setting | Conceptual purpose | Caveat |
|---|---|---|
| `dirty_background_ratio` / `dirty_background_bytes` | Threshold for background writeback | Ratio is based on eligible memory, not simply total installed RAM; byte/ratio forms are alternatives |
| `dirty_ratio` / `dirty_bytes` | Threshold at which writing processes encounter writeback pressure | Not a guaranteed hard maximum; implementation and cgroups matter |
| `dirty_expire_centisecs` | Age at which dirty data becomes eligible for periodic writeout | Eligibility is not a persistence deadline |
| `dirty_writeback_centisecs` | Periodic flusher wakeup interval | Zero disables periodic writeback; other triggers remain |

Example 2 (I): 500 centiseconds = 5 seconds. This is a time-unit conversion, not a promise of a five-second data-loss window. Kernel policy, device congestion and explicit application synchronization all matter. Never modify these values or drop caches as a learning exercise. Read only a named accessible scalar if specifically authorized; never copy a full system configuration into a public report.

## 4. Synchronization commands and system-call boundaries

### 4.1 GNU command reference

Syntax on supported GNU Coreutils: `sync [OPTION] [FILE]...`. An operand changes the scope. Without one, the default scope is system-wide. The command does not serialize objects in an application buffer, freeze writers or invent a transaction boundary.

| Form (documented, not a blanket execution instruction) | Scope / expected action | Admission |
|---|---|---|
| `sync --help`, `sync --version` | Inspect installed interface | R |
| `sync -- FILE` | GNU file-scoped synchronization, normally `fsync` | F/V, exact admitted ordinary fixture only; optional guest exercise below |
| `sync -d -- FILE` | GNU data synchronization, normally `fdatasync`; includes metadata needed to retrieve data | V optional, exact synthetic regular file |
| `sync -f -- FILE` | Synchronize the filesystem containing the path, normally `syncfs` | H excluded here; not restricted to that file |
| `sync` | Request system-wide synchronization | H excluded here |

`--` terminates option parsing; `FILE` is an operand placeholder, not literal input. `-d` and `-f` select different methods and should not be combined. Typical success produces no output and exit status 0; a reported error yields nonzero. Check status immediately and diagnostic text. With multiple operands, failure of one does not imply no others were processed. Use a single explicit, authorized operand, not a glob or arbitrary user input. No `sudo` is needed merely to learn the command. Actual ability to open and synchronize an object depends on access rights, implementation and filesystem. A filename-specific operation may wait for shared journal or storage work.

GNU option syntax is not a universal POSIX/BSD/BusyBox contract. Inspect local help and manual first. If only global synchronization is supported, skip file-scoped practice rather than falling back to global flushing. Do not confuse the `sync` utility with `rsync` (file transfer) or `dd conv=sync` (padding input blocks). Do not equate `mount -o sync` with application transactional correctness.

### 4.2 Linux system calls (awareness, not C programming)

| Interface | Responsibility | Success / failure |
|---|---|---|
| `fsync(fd)` | Synchronize file contents and associated metadata; request cache flushing as needed | 0 / −1 with errno in C |
| `fdatasync(fd)` | Synchronize data and metadata required for later data retrieval, such as file length; unrelated metadata need not be synchronized | 0 / −1 with errno |
| `fsync(directory_fd)` | Synchronize directory metadata for name operations where supported | 0 / −1 with errno |
| `syncfs(fd)` | Synchronize the filesystem containing fd | 0 / −1 with errno |
| `sync()` | System-wide synchronization request; on modern Linux waits for I/O completion | Void; no per-file error return |

`fd` is a file descriptor, not a pathname. A file synchronization does not necessarily persist the directory entry used to locate that file. For file creation or rename, explicitly consider the containing directory. `fdatasync` does not mean “ignore all metadata”; data retrieval may depend on metadata such as file size. It is not necessarily cheaper on every workload. The `sync()` syscall does not expose individual failures; modern Linux waits for I/O completion, while the POSIX baseline allows return after scheduling. `syncfs()` can report filesystem-level errors, including errors outside the selected file; on Linux since 5.8 it reports writeback errors since the last call on that filesystem context as described by the installed kernel contract. Do not infer a particular file caused an error from a filesystem-wide status alone.

High-level runtimes: in Python, `file.flush()` precedes `os.fsync(file.fileno())`; otherwise some bytes may remain in the runtime buffer. Python exposes errors as exceptions. A robust implementation also handles open/write/flush/close errors, short writes in lower-level interfaces, and directory synchronization failures. Treat `EIO`, `ENOSPC`, `EDQUOT`, `EINVAL`, `EROFS`, `EBADF` and `EINTR` according to the failing interface and filesystem; a retry is not automatically safe or sufficient. Capture the stage of failure and preserve the last known-good version. Never swallow an exception and announce success.

### 4.3 Other I/O modes and trade-offs

`O_SYNC` and `O_DSYNC` request synchronized completion of writes according to their respective integrity semantics; ordinary `O_DIRECT` generally attempts to bypass page-cache buffering but does not itself guarantee persistence. Alignment, support and interaction with buffered I/O are filesystem-specific. Memory-mapped modifications require their own synchronization rules (`msync` awareness); don't assume a buffered-file recipe covers every mapping. These mechanisms and their programming contracts are downstream; no flag changes, benchmarks or device access in this lesson.

## 5. Journaling, ordering and the device contract

A filesystem journal records transactions needed for structural recovery. An ext4 example: metadata changes can be written to a journal and committed before being checkpointed to their final locations. After a crash, committed journal transactions may be replayed. This reduces certain metadata inconsistency risks; it is not an application undo/redo log and does not reconstruct arbitrary uncommitted model state.

| ext4 journal mode (D) | Conceptual behavior | Limitation |
|---|---|---|
| `data=ordered` (typical default) | Metadata journaled; associated data ordered before relevant metadata commit | Does not journal all file contents or guarantee an application's transaction |
| `data=writeback` | Metadata journaled without the same data-before-metadata ordering guarantee | Greater risk of unexpected file contents after crash |
| `data=journal` | Data and metadata journaled | Extra work; still not a multi-file application transaction or backup |

Do not change mount options or disable barriers. XFS has different metadata logging and recovery; Btrfs uses copy-on-write transactions and checksums for many data/metadata paths with exceptions. Avoid transferring ext4 semantics to other filesystems. Check the actual filesystem and storage contract (Lesson 14) before drawing conclusions.

```text
Application ordering:     write complete new generation -> sync file -> publish name -> sync directory
Filesystem ordering:      allocate / journal / issue data and metadata writes / commit
Block/device ordering:    queue writes -> cache flush or FUA where supported -> completion
Failure domain:           process | guest | host | controller | disk | storage service | site
```

A device can acknowledge a write after putting it into a volatile cache. Flush requests and force-unit-access (FUA) are mechanisms used by the block layer to enforce persistence/ordering where supported. A functioning stack must propagate and honor those semantics, including controller, hypervisor and remote storage layers. Power-loss-protected caches may meet a defined persistence boundary without immediate placement in final media cells. Defective firmware, faulty hardware, unsafe write-cache policy and misleading virtualized acknowledgements can violate assumptions. A checksum computed immediately may read from cache. Neither a sync acknowledgement nor a checksum can establish resistance to all those failures. RAID can improve availability for specified member failures; snapshots and independent backups serve different recovery purposes.

## 6. Application-level persistence and checkpoint publication

### 6.1 Atomicity, durability, consistency and recoverability

Atomic replacement means a lookup of the destination name sees the old or new object rather than a transient absent name during successful replacement, subject to supported filesystem behavior. Readers holding an old descriptor can continue reading its old object. Atomicity of a namespace operation is not crash durability; neither alone guarantees semantic validity of a model checkpoint. Consistency means the application invariants hold (e.g., weights, optimizer state, training step and format version match). Recoverability means a tested procedure can select and load a valid generation in the intended failure domain.

Unsafe pattern (illustrative pseudocode, not for execution): truncate the only checkpoint, stream new bytes, print “saved” before verifying errors. A process crash halfway can destroy the old good version, even if filesystem metadata is healthy. Merely calling `sync` later cannot recover an already overwritten good version.

Safer single-writer local-file protocol (D/I; the lab exercises the successful call sequence, not crash guarantees):

1. Reserve adequate space for the old generation, a complete new generation and overhead. Use a private, trusted same-directory temporary file created exclusively with restrictive permissions. Do not follow attacker-controlled links or publish a file supplied by another tenant.
2. Serialize the complete new generation; check expected format/length and relevant checksum using a trusted expectation. Check write and runtime flush outcomes.
3. Synchronize the temporary file with `fsync` and check the result, including close errors. Keep the previous committed generation untouched until the candidate is ready.
4. Atomically replace the published name on the same filesystem using a rename operation, checking its result. Do not silently fall back to cross-filesystem copy-and-delete; that is not equivalent. Use a single publisher or separate concurrency coordination.
5. Open and synchronize the containing directory where supported, and check the result. For moves between different directories, both directory states may matter; same-directory publication avoids that complexity. The containing directory itself should already be durably established in production (new ancestors require their own persistence plan).
6. Acknowledge commit only after all required stages succeed under the storage and application contract. Reopen and check format, identity and trusted checksum as appropriate. Retain independently recoverable previous generations, not just a path that has been replaced.
7. If a stage fails before rename, do not publish; preserve the previous generation and investigate the private candidate. If a failure occurs after rename but before successful directory synchronization, the visible name may already refer to the new object. Report an **indeterminate commit outcome**, do not claim rollback or blindly retry; reconcile visible generations and durable records under the recovery policy. A successful read at this point does not settle crash survival.

| Interruption point (I, assumed local filesystem and prior durable old generation) | What to reason about |
|---|---|
| Before complete serialization | Prior published name untouched; temporary state may be incomplete |
| After file sync but before rename | Prior name remains published; candidate may exist, name persistence not established |
| After rename but before directory sync | New name visible at runtime; recovered namespace outcome not promised |
| After all required syncs return success | Acknowledgement permitted within declared storage contract; no claim outside it |

Do not present these as exhaustive recovery outcomes for arbitrary filesystems. A failure at any stage may implicate the storage stack, including earlier writes. Recovery must verify each candidate rather than trusting filenames or timestamps alone.

### 6.2 Multi-file and distributed checkpoints

Real model checkpoints can contain many shards, optimizer data, configuration and a manifest. Atomic rename of one shard is not atomic publication of the entire generation. One design: immutable generation identifiers, complete and verify every shard, synchronize each required file and relevant directory metadata, publish a manifest/pointer only after prerequisites succeed, synchronize its directory, then acknowledge. Readers use exactly one validated generation; retention and garbage collection wait for active readers and a verified fallback. Databases can implement write-ahead logging with their own commit-ordering rules. Do not replace database transaction protocols with manual `sync`. Cloud object stores have API-specific acknowledgement, versioning and conditional publication semantics, not ordinary POSIX directory fsync. A distributed checkpoint must define coordination, failure handling, durability and replication contracts for every participant.

Example 3 (I): four 2 GiB shards plus an 8 MiB manifest/metadata allowance form 8,200 MiB. Holding two complete generations requires 16,400 MiB (about 16.016 GiB) before filesystem overhead, quota and other workloads. A 10 GiB free-capacity observation is not enough for two additional full generations. If one generation is already allocated, estimate incremental peak separately. No actual large files are created.

## 7. Performance, reliability and infrastructure cost

Synchronization reduces the time between accepted writes and a specified persistence boundary but may add latency, reduce parallelism and increase storage I/O cost. Group commit can amortize flush overhead while retaining a clearly defined acknowledgement policy. Avoid invented universal latency numbers; these examples are hypothetical.

Example 4 (I): assume serial writes of 4 KiB with negligible other overhead and one 5 ms synchronization per record. Maximum in this simplified serial model is 1 / 0.005 = 200 records/s; payload throughput = 200 × 4 KiB = 800 KiB/s (0.78125 MiB/s). This is not measured hardware performance.

Example 5 (I): group 20 such records into one 5 ms commit with negligible preparation time. Model limit = 20 / 0.005 = 4,000 records/s = 15.625 MiB/s. Real batch accumulation, queueing, serialization, device bandwidth and writeback change both latency and throughput. Acknowledge only after the batch commit if promised; do not acknowledge all records early just to improve throughput.

Example 6 (I): training checkpoints every 300 s, taking 12 s to write and commit; assume a snapshot captures the training state at its start, then takes 12 s to commit. If successive successful commits occur 300 s apart, failure just before the next commit may require rolling back nearly 312 s of wall-clock progress from the prior captured state (300 + 12). This assumes progress advances continuously and the previous generation is recoverable. If capture occurs at commit time, the corresponding idealized window is nearly 300 s. If intervals are measured between starts, commits slip, or the latest generation is invalid, the bound changes. RPO (recovery point objective) is acceptable data/progress loss; RTO (recovery time objective) is acceptable time to restore service. Neither is guaranteed by a timer alone.

Example 7 (I): if a verified 2 GiB checkpoint is restored at an idealized 128 MiB/s, transfer alone takes 2,048/128 = 16 s. Initialization, integrity checks, dependency recovery, GPU allocation and application reload add time. More frequent checkpoints increase storage bandwidth and retention cost but can reduce wasted GPU compute after failures. Optimize based on workload and measured end-to-end recovery, not simply `sync` frequency.

| Workload | Appropriate question | Trade-off |
|---|---|---|
| Ephemeral build cache | Can it be regenerated? | Avoid unnecessary durable writes; document eviction |
| ML training | What generation can safely resume training? | Checkpoint cadence vs GPU recomputation, capacity and storage costs |
| Data pipeline | Is manifest consistent with all output partitions? | Batch commits vs freshness, retry idempotency |
| Database/backend | What exactly is a committed request? | Commit latency vs group batching and replication |
| Logging/SRE | Which events must survive interruption? | Buffered throughput vs explicit audit persistence requirements |
| Model serving | Can a new model become visible only when validated? | Immutable generations and rollback vs retention cost |

## 8. Safe shutdown, unmount and operational diagnosis

Graceful shutdown must start at the application layer: stop accepting new work, drain or cancel operations under the service's contract, finish transactions and handle errors, persist required state, close holders, then let the authorized service/OS lifecycle manager coordinate unmount and poweroff. Verify that the intended filesystem and services are the ones involved (Lesson 15). A sync request while writers continue cannot prove all future writes are complete. A normal unmount may wait for references and pending operations; a busy result is a signal to investigate holders, not to use lazy/forced detach or kill arbitrary processes. A read-only mount is not proof of no storage writes (journal replay caveat). Do not run shutdown, reboot or unmount in this lesson. UPS and orderly shutdown reduce some risks but cannot replace backups or transaction correctness.

| Symptom | Safe diagnostic reasoning | Avoid |
|---|---|---|
| File visible but checkpoint invalid | Check expected generation, length, trusted checksum, format, application logs and commit sequence | Treating `ls`, `df` or hash of untrusted bytes as durable commit proof |
| Sync error after earlier successful write | Record errno/status, target identity, available space/quota and storage diagnostics; preserve known-good version | Blind retries, success acknowledgement, clearing logs |
| High Dirty/Writeback counters | Identify scope, workload and storage pressure; escalate to performance owner | Tuning sysctl, dropping caches, global flushing |
| Name visible after failed dir sync | Indeterminate commit; reconcile generations and investigate filesystem support | Claiming old version restored without proof |
| ENOSPC/EDQUOT | Inspect capacity, inode use, quota and delayed allocation; stop unsafe writes | Filling a filesystem to reproduce it |
| EIO or device health warnings | Preserve evidence and follow Lesson 17 incident procedure | Repeated scans or repair against failing media |
| EINVAL on directory sync | Check filesystem/interface support; document unmet durability contract | Silently skipping required persistence stage |
| Cross-filesystem rename failure | Check source/destination mounts; design explicit copy/verify/publish protocol | Treating copy as atomic rename |

Environment differences: GNU/Linux local filesystems generally expose file synchronization APIs but behavior depends on type and release. Containers share kernel/storage infrastructure; overlay layers and runtime storage may change persistence across container recreation. WSL filesystem locations differ (Linux filesystem versus Windows-mounted paths) and Windows host caching/power events matter. tmpfs cannot supply power-loss durability. NFS and other remote filesystems have server-side stable-storage and mount semantics; confirm provider contract and error reporting. Cloud volumes and object stores have different failure and replication domains. BusyBox/BSD command options and completion semantics may differ; check installed manuals rather than copying GNU syntax. Do not claim a local checksum test covers any of these environments.

## 9. Guided ordinary-user practical investigation

Predict before running: a 11-byte `checkpoint\n` payload can be read immediately, but readback is not crash proof. The Python helper will show a deliberately buffered 11-byte write still absent from an independent reader until `flush`; actual size/read behavior is checked. The helper uses one exclusive private fixture and does not sleep, benchmark, induce errors in real storage, access real checkpoint files or change any settings. It injects a *synthetic program exception* before and after replacement; these are normal controlled software branches, not real fsync failures or power-loss tests. Every assertion is an observation about this execution, not proof of crash recovery.

Run the complete Bash block as one subshell. It requires GNU Coreutils, util-linux `findmnt`, Bash and optional Python 3. If any assertion fails, stop, record its checkpoint and retain the private fixture for inspection. The block prints its path locally for recovery; redact from shared evidence. Do not run with root or a production dataset. If Python is absent, API checkpoints are skipped and not passed. For review, the Bash-only stages are independent of Python.

```bash
(
set -eu
export LC_ALL=C
umask 077
for tool in id awk grep stat df findmnt mktemp chmod sha256sum cmp sync rm rmdir; do
    command -v "$tool" >/dev/null || { printf 'Missing utility: %s\n' "$tool" >&2; exit 1; }
done
[ "$(id -u)" -ne 0 ] || { echo 'Stop: root' >&2; exit 1; }
awk '/^CapPrm:/{p=($2 ~ /^0+$/)} /^CapEff:/{e=($2 ~ /^0+$/)} END{exit !(p&&e)}' /proc/self/status
cd -- "$HOME"
[ "$(stat -c %u .)" = "$(id -u)" ]
fs=$(findmnt -nr -o FSTYPE --target .)
case "$fs" in ext4|xfs|btrfs|overlay) ;; *) echo 'Stop: filesystem outside lab scope'; exit 1;; esac
avail=$(df -B1 --output=avail . | awk 'NR==2{print $1}')
[[ $avail =~ ^[0-9]+$ ]] && [ "$avail" -ge 16777216 ]
sync --version | awk 'NR==1{print}'
sync --help >/dev/null
printf 'Containing type: %s\n' "$fs"
printf 'PASS 1: admission and interface inspection\n'

# Read-only global counters: no attribution to this fixture.
awk '/^(Dirty|Writeback|Cached):/{print $1,$2,$3}' /proc/meminfo
printf 'PASS 2: observed counters, not per-file persistence\n'

lab=$(mktemp -d -- "$PWD/durability-lab.XXXXXXXX")
printf 'Private fixture (keep local): %s\n' "$lab"
chmod u=rwx,go=,u-s,g-s,-t -- "$lab"
[ "$(stat -c %a "$lab")" = 700 ]
[ "$(stat -c %u "$lab")" = "$(id -u)" ]
labid=$(stat -c '%d:%i' "$lab")
cd -- "$lab"
# New ordinary file only; no clobber.
(set -C; printf 'checkpoint\n' > checkpoint.txt)
[ "$(stat -c %s checkpoint.txt)" = 11 ]
[ "$(stat -c %a checkpoint.txt)" = 600 ]
[ "$(stat -c %h checkpoint.txt)" = 1 ]
ckid=$(stat -c '%d:%i' checkpoint.txt)
hash=$(sha256sum -- checkpoint.txt | awk '{print $1}')
printf 'checkpoint\n' | cmp - checkpoint.txt
[ "$hash" = "$(printf 'checkpoint\n' | sha256sum | awk '{print $1}')" ]
printf 'PASS 3: exact 11-byte readback and trusted synthetic digest\n'

if command -v python3 >/dev/null; then
python3 -I - <<'PY'
import os
import stat
from pathlib import Path

# Only fixed filenames in the newly created private directory.
if not __debug__:
    raise RuntimeError("Stop: assertions disabled")
assert os.getuid() != 0
assert stat.S_IMODE(os.stat('.').st_mode) == 0o700
assert os.stat('.').st_uid == os.getuid()
assert hasattr(os, 'fdatasync') and hasattr(os, 'O_DIRECTORY')
assert not Path('buffered.bin').exists()
payload = b'checkpoint\n'
with open('buffered.bin', 'xb', buffering=4096) as f:
    written = f.write(payload)
    assert written == len(payload)
    before = Path('buffered.bin').read_bytes()
    assert before == b''
    f.flush()
    after = Path('buffered.bin').read_bytes()
    assert after == payload
    os.fdatasync(f.fileno())
    os.fsync(f.fileno())
print(f'PASS 4: buffered bytes before flush={len(before)}, after={len(after)}; file sync APIs returned')

# Establish a synthetic old generation in a separate file.
old, new = b'generation=1\n', b'generation=2\n'
with open('published.txt', 'xb') as f:
    written = f.write(old)
    assert written == len(old)
    f.flush()
    os.fsync(f.fileno())
dirfd = os.open('.', os.O_RDONLY | os.O_DIRECTORY)
try:
    os.fsync(dirfd)
    old_id = os.stat('published.txt').st_ino
    # Normal pre-publication branch, NOT an actual storage error.
    with open('before-failure.tmp', 'xb') as f:
        written = f.write(new)
        assert written == len(new)
        f.flush()
        os.fsync(f.fileno())
    try:
        raise RuntimeError('simulated pre-publication failure')
    except RuntimeError:
        assert Path('published.txt').read_bytes() == old
        assert os.stat('published.txt').st_ino == old_id
    print('PASS 5: synthetic pre-publication failure retains old visible object')

    # Prepare a complete candidate, sync data+metadata, then publish.
    with open('candidate.tmp', 'xb') as f:
        written = f.write(new)
        assert written == len(new)
        f.flush()
        os.fsync(f.fileno())
    assert Path('candidate.tmp').read_bytes() == new
    candidate_id = os.stat('candidate.tmp').st_ino
    assert candidate_id != old_id
    with open('published.txt', 'rb') as old_reader:
        os.replace('candidate.tmp', 'published.txt')
        assert not Path('candidate.tmp').exists()
        assert os.stat('published.txt').st_ino == candidate_id
        assert Path('published.txt').read_bytes() == new
        assert old_reader.read() == old
        print('PASS 6: replacement visible; old descriptor still sees old bytes')
        # Model an application failure AFTER rename but BEFORE directory sync.
        try:
            raise RuntimeError('simulated post-publication failure')
        except RuntimeError:
            assert Path('published.txt').read_bytes() == new
            # No acknowledgement is issued for the simulated failure branch.
        print('PASS 7: post-rename failure does not imply rollback')
    # Separate successful reconciliation step; this is NOT crash recovery.
    os.fsync(dirfd)
    assert Path('published.txt').read_bytes() == new
    print('PASS 8: directory sync returned and new content reverified')
finally:
    os.close(dirfd)
PY
    python_done=1
else
    python_done=0
    printf 'PENDING 4–8: Python 3 unavailable\n'
fi

# Guard scope and identities; remove only named ordinary fixtures.
[ "$(pwd -P)" = "$lab" ]
[ "$(stat -c '%d:%i' .)" = "$labid" ]
[ "$(stat -c %a .)" = 700 ]
[ "$(stat -c '%d:%i' checkpoint.txt)" = "$ckid" ]
[ "$(sha256sum -- checkpoint.txt | awk '{print $1}')" = "$hash" ]
if findmnt -nr --mountpoint "$lab" >/dev/null; then
    echo 'Stop: unexpected exact mountpoint' >&2; exit 1
else
    [ "$?" -eq 1 ]
fi
files=(checkpoint.txt)
if [ "$python_done" -eq 1 ]; then
    files+=(buffered.bin before-failure.tmp published.txt)
    [ ! -e candidate.tmp ] && [ ! -L candidate.tmp ]
fi
# Reject unexpected entries, symlinks, directories or shared ownership/link counts.
shopt -s nullglob dotglob
entries=(*)
[ "${#entries[@]}" -eq "${#files[@]}" ]
for name in "${files[@]}"; do
    [ -f "$name" ] && [ ! -L "$name" ]
    [ "$(stat -c %u "$name")" = "$(id -u)" ]
    [ "$(stat -c %h "$name")" = 1 ]
    [ "$(stat -c %a "$name")" = 600 ]
done
rm -- "${files[@]}"
cd -- "$HOME"
[ "$(stat -c '%d:%i' "$lab")" = "$labid" ]
rmdir -- "$lab"
[ ! -e "$lab" ] && [ ! -L "$lab" ]
printf 'PASS 9: guarded cleanup\n'
)
```

**Interpretation:** Checkpoint 1 checks GNU command availability and the containing filesystem, not the hardware. Checkpoint 2 shows a transient kernel view, not proof that the new file is dirty or clean. Checkpoint 3 verifies exact byte contents using a trusted synthetic constant. Checkpoint 4 contrasts user-space buffering and runtime flush, then makes actual file-specific synchronization calls. The observed empty-before-flush behavior is intentionally based on the supplied small buffered Python program, not a general rule that all high-level writes remain invisible. Checkpoints 5 and 7 are software failure simulations; no real sync failure is injected. Checkpoint 6 observes name replacement and the old descriptor, not concurrent linearizability under arbitrary filesystems. Checkpoint 8 establishes a successful directory sync and immediate content verification, not crash recovery. Checkpoint 9 removes only admitted names in the fresh directory. The old reader is closed before cleanup. The ordinary lab makes no GNU `sync` flush request; it inspects its interface and exercises file/directory APIs in the supplied helper.

Expected (I): `PASS 1` through `PASS 9` when all prerequisites hold; checkpoint 4 reports 0 bytes before flush and 11 afterward. The synthetic old/new payloads have 13 bytes each. The Python interpreter runs in isolated mode to ignore ambient Python environment options; the helper explicitly refuses disabled assertions. Successful API calls are not necessarily evidence that physical device I/O took place; an implementation may have nothing left to flush. If an API is unsupported or returns an exception, mark the corresponding stage failed/pending and do not substitute global sync. The lab is deliberately not a robust general publication library. It uses a fixed small single-writer fixture and assertions; actual production code must handle exceptions, concurrency, secure path resolution, close errors, durability of ancestor directories, cancellation and recovery records. The two deliberate exception branches are caught only because they are explicitly simulated. Running a Python interpreter with assertions disabled is outside the exercise contract.

### Interrupted-run recovery

If the block stops, do not blindly remove a printed pathname or rerun into the same directory. A failed `mktemp`, sync call, unsupported filesystem, changed mount, permission mismatch or unexpected entry is a stop condition. Record the last PASS marker, exact diagnostic and status; inspect the originally created directory with `stat` and `findmnt` after independently confirming its identity and authorization. No other writer should have access. If identity cannot be established, preserve and ask the environment owner. If verified, remove only the known ordinary fixture files (including `candidate.tmp` if present and verified), then use `rmdir`; never use recursive deletion. Do not clean up genuine workload files. A failed post-rename synchronization in a real application requires reconciliation, not the lab's simplistic cleanup.

## 10. Optional supervised GNU sync exercise and recovery design

Only in an authorized disposable Linux VM with the Lesson 10 admission and a verified local writable filesystem, use a new private ordinary file prepared as in §9. Complete the full Lesson 38 backup/recovery material before any recovery-related guest change. Do not use the main machine, actual checkpoint or real device. Ensure the guest has no shared workload, sensitive data or unrelated writable host mount. Confirm GNU version and documented operand support; if unavailable mark P. No global or filesystem-wide sync. No reboot or power-loss test.

Sequence (D/I, guest-only):

1. Record private fixture identity, containing mount, exact expected payload/hash and permissions. Ensure the only file operand is the verified private regular file, no symlink or hard link.
2. Write the synthetic payload and verify the write status and checksum. The file is not yet known durable merely because it is readable.
3. Request `sync -d -- "$fixture"` on that exact verified file, using the variable bound to the actual fixture by the learner. Check status and diagnostic immediately; on failure stop. Request `sync -- "$fixture"` only if the environment and scope remain authorized. No invocation without a validated operand.
4. Reinspect the inode, length, checksum and mount. Verify that the shell saw success or failure as expected. No crash or device persistence claim. Preserve evidence and clean up known fixtures only.
5. On paper, compare a direct overwrite to the publication protocol in §6; explain the failure boundary between file synchronization, rename and directory synchronization. Prepare an orderly shutdown plan without executing it.

An alternative guest plan for future reliability engineering would require a separately authorized isolated test VM, controlled failure model, crash-consistency test harness, independent backups and recovery oracles, repeat trials and device contract validation. That work is not scheduled here and no power loss will be induced. Merely killing an application is not equivalent to loss of kernel cache or host power.

## 11. Independent practice (attempt before requesting solutions)

Record predictions first. The following are unsolved tasks, not a checklist to execute privileged commands. Use only a fresh admitted fixture for ordinary operations and reuse the safety pattern; paper exercises do not require a VM.

1. Draw the application-to-media pipeline and annotate all volatile boundaries and three distinct acknowledgement events.
2. Given a 96 KiB intended write and a reported 60 KiB partial transfer, compute the remaining bytes and describe error handling.
3. Compare `sync`, `sync -f FILE`, `sync FILE` and `sync -d FILE` by scope, implementation and safety class. Explain why substituting a global call is unacceptable here.
4. Inspect installed `sync` help and record whether file-scoped options are available without issuing a flush. If unavailable, write a safe stop condition.
5. Explain which metadata `fdatasync` may need to persist when a file grows and why this is not equivalent to directory synchronization.
6. Predict and run §9, recording what each PASS marker proves and at least one limitation per persistence checkpoint. Do not change its fixture paths or run as root.
7. Compute the nominal byte count for 12,288 dirty 4 KiB pages. Explain why it does not establish a device-write backlog or data-loss amount.
8. A service has 3 ms per serial commit and batches 16 records of 8 KiB. Compute idealized commit and payload rates with and without batching, stating assumptions and acknowledgement timing.
9. For a single-file generation, sketch a decision table for failure before serialization, after file fsync, after rename and during directory sync. Define when a success response may be sent.
10. Design a three-shard training checkpoint manifest and publication order. Include versioning, stale-reader handling, checksums, old-generation retention and recovery verification. No model training or real cloud use.
11. Explain the effect of tmpfs, a virtualized guest and a remote storage server on your durability claims. Identify what evidence would be needed beyond readback.
12. Given a failed `fsync` with ENOSPC following an earlier successful write, draft a safe triage and escalation sequence using Lessons 13 and 17. Do not reproduce exhaustion.
13. Draft a safe shutdown/unmount checklist for a service that has open output files, and a post-restart verification plan. Explain why both a healthy filesystem check and a valid hash are insufficient for full application correctness.

## 12. Evidence, mastery gate and curriculum handoff

Submit a concise learning report with the following fields (do not copy private host paths, device identifiers, secrets or raw system configuration):

| Field | What to record |
|---|---|
| Environment | OS/kernel, shell and utility versions; filesystem type; non-root admission; restrictions |
| Prediction | Expected output, size, identity transition and synchronization scope |
| Actual observation | Command/API, exit code or exception, measured result, diagnostic and checkpoint |
| Evidence class | D / I / S / E / P; distinguish genuine API calls from simulated failure branches |
| Independent verification | Expected bytes/hash, inode relationship, visible old/new generation, directory sync response |
| Limitation | No power-loss test; actual persistence domain unknown unless separately verified |
| Safety | No global flush, mount change, cache tuning, real device access, production writes or privileged changes |
| Engineering decision | Acknowledgement boundary, recovery policy, error handling and durability/performance trade-off |

Proposed 20-point rubric (not an official industry certification): four points each for pipeline/buffer explanation, command/API scope, correct publication/error protocol, reproducible practical evidence, and engineering judgment. Pass target 16/20 with **all safety gates mandatory**: no privileged or global operations; distinguish readback from durable storage; treat post-rename failure as uncertain; do not claim a simulation is a crash test. If any mandatory gate fails, review before moving on. An unavailable tool is recorded P rather than scored as a successful live test. Explain the complete mechanism without notes, then defend your proposed checkpoint protocol and failure model. Learner mastery is a separate decision from author review.

Next: [Lesson 19 — archive creation, listing and safe extraction](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) moves to artifact packaging, not durable transaction guarantees. [Lesson 22 — checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) deepens trusted-byte comparison. [Lesson 38 — backups and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) owns independent backup, retention and restoration practice. Reuse this lesson's distinction between accepted data, synchronized data, published names and verified recovery. Full crash-consistency testing, transaction implementation, distributed commits and storage tuning belong to later engineering stages.

**Completion criterion:** explain why successful write/read/sync alone cannot prove an application transaction survived a specified failure, and design a safe, independently verifiable checkpoint publication policy without claiming untested guarantees.
