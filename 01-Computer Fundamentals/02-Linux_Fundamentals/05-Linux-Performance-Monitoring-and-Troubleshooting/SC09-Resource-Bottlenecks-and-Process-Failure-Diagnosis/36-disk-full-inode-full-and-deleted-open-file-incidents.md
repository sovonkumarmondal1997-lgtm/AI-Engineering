# 36 — Disk-Full, Inode-Full and Deleted-Open-File Incidents

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`  
**Scheduled file:** 36/66  
**Learning progression:** Theory → worked examples → evidence correlation → bounded practical demonstration → independent investigation → mastery verification.

## 1. Purpose and learning outcomes

Imagine a data pipeline that stops writing results, an ML training job that cannot save its checkpoint, or an API that fails to create a temporary file. The error says “No space left on device.” You look at the computer's storage inventory and see unused capacity. What has actually run out? Is it the filesystem's allocatable data blocks, its metadata capacity, the user's quota, or a different mounted filesystem? Why might deleting a log file fail to release the space you expected?

This lesson teaches the diagnostic method, not indiscriminate cleanup. You will locate the allocation boundary, distinguish several failure modes, reconcile different measurements, and decide what evidence is needed before remediation. A filesystem can be nearly full while performing fast I/O; it can also have ample capacity but slow I/O. Capacity and performance are related but not equivalent.

After completing this lesson, you should be able to:

- Explain the relationships among storage devices, filesystems, allocation blocks, directory entries, inodes, hard links and open file descriptions.
- Identify the actual filesystem used by a failing operation and distinguish byte capacity, inode availability, quotas and descriptor limits.
- Interpret `df`, `du`, `findmnt`, `stat`, `find`, `lsof` and selected procfs entries, including their scopes, units, permissions and failure modes.
- Explain why deleting a name does not necessarily release storage; distinguish deleted-open allocations from sparse files, hard links, snapshots, accounting overhead and incomplete scans.
- Diagnose log, cache, temporary-file and artifact growth without accessing unrelated data or inducing exhaustion.
- Form competing hypotheses, calculate headroom and growth rates, select a safe discriminating test, and verify both recovered capacity and application correctness.

### 1.1 Prerequisites and entry check

| Previous learning | Reuse in this file | Entry question |
|---|---|---|
| Stage 0 `06-Storage-Devices-and-Data-Persistence/` and `10-Filesystems-Files-and-Data-Formats/` | Persistent storage, blocks, files, directories, metadata | Can a 1-byte file consume more than one byte of allocated capacity? |
| Stage 0 `08-Operating-Systems-and-Process-Management/`, `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Process lifetime, isolation, namespaces | Why might two processes see different mounts? |
| Linux module 01 | Quoting, exit status, safe shell and file operations | Can you explain what `rm -- ./fixture.txt` does? |
| Linux module 02 | Filesystems, mounts, permissions, quotas/limits, backup and recovery | Can you identify the mount containing a given path? |
| Linux modules 03–04 | Safe filename handling, provenance, timestamps, authorized remote scope | Can you distinguish missing evidence from zero? |
| Module 05 lessons 02, 15, 17–19, 26 | Measurement, I/O, device mapping, open files, FDs, logs | What is the difference between an open descriptor and a directory entry? |
| [Lesson 34](34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) and [lesson 35](35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) | Constraint classification, competing hypotheses, memory exhaustion | Why does low free RAM not establish disk exhaustion? |

Revise any missing prerequisite before performing live work. Use the module's existing G3 safety and G4 laboratory admission gates. Prior file generation is not evidence of your mastery. The practical exercise is intentionally tiny and requires no paid service, GPU, raw block device, root access or software installation. Advanced filesystem repair, storage provisioning, enterprise retention policy architecture and production service recovery are outside this lesson's execution scope.

## 2. Mental model: where storage capacity is consumed

Think of a library with shelves for books and a catalogue for recording them. A shelf may still have room, but the catalogue can run out of entries. A book can also remain in a reader's hands after its catalogue reference disappears. The analogy is limited: Linux permits several names for the same inode, and actual filesystem allocation policies are much more complex.

```text
Application: create, write, rename, flush or close
                      |
                      v
          Virtual filesystem / path resolution
                      |
        mount namespace + directory traversal
                      |
                      v
               Mounted filesystem
      +----------------------------------------+
      | Directory entry: name -> inode         |
      | Inode: metadata, links, data mapping    |
      | Data and metadata block allocation    |
      | Quota / reservation / allocation rules |
      +----------------------------------------+
                      |
        block layer / virtual or remote storage
                      |
          underlying storage or service
```

The diagram is conceptual, not a universal sequence of kernel calls. Linux resolves a path through a mount namespace. A filesystem supplies file objects and capacity accounting. It may be backed by one partition, multiple devices, a logical volume, a network server, an overlay layer or RAM. Disk size from a device inventory is not necessarily the capacity exposed to the application. A device with unused partition space does not automatically enlarge a mounted filesystem.

### 2.1 Blocks, inodes and names

A data block is a filesystem allocation unit (actual sizes and allocation strategies vary). A file's logical length is not necessarily its allocated size. A small file may occupy a whole allocation unit; a sparse file can contain logical holes without allocating storage for every byte; compression, shared extents and snapshots can alter physical accounting.

An inode is a filesystem object containing metadata such as ownership, permissions, type, timestamps, hard-link count and references to file data. A directory entry associates a name with an inode. A regular file generally needs an inode when created; directories also need metadata objects. Additional hard links to an existing file add names, not new regular-file inodes. A symbolic link is its own object. A filesystem with a finite inode supply can exhaust it while many data blocks are still available. Some filesystems allocate inode structures dynamically, so a fixed inode table is not universal; metadata or other allocation constraints can still prevent new objects.

A file descriptor (FD) is a process-local integer referencing an open file description. It is not an inode, a file name, or a disk block. Multiple FDs/processes can reference the same file. Duplicated descriptors can share an open file description, including its offset. Inode numbers are meaningful within a filesystem and may be reused; a device/filesystem identity plus inode and observation time is stronger evidence than a name alone. Overlay filesystems can complicate even that identity.

### 2.2 Four distinct capacity boundaries

| Boundary | What is constrained | Typical observation | What the observation does not prove |
|---|---|---|---|
| Filesystem data/metadata allocation | Allocatable blocks or space needed for metadata | `df` available space very low, failed write/create | Which file caused the failure or whether hardware failed |
| Inode/object allocation | New filesystem objects or metadata budget | `df -i` free inodes very low where meaningful, failed create | Exhaustion of bytes or a fixed inode supply on every filesystem |
| Quota | User, group, project or storage-service allowance for space/objects | Quota usage/limit and allocation error despite filesystem headroom | Whole filesystem is full |
| File descriptors | Process FD number limit or system-wide open-file table | `EMFILE` or `ENFILE`, lesson 19 evidence | Disk space or inode exhaustion |

Other boundaries include a thin-provisioned pool, remote storage limits, per-file size limits and read-only mounts. If the filesystem is memory-backed, its capacity and memory pressure can interact. Investigate the actual failing operation instead of treating all errors as equivalent.

## 3. How storage-related failures surface

A program that creates an output file may require directory metadata and a new inode before any user data is written. Later writes need allocatable storage, and filesystem metadata may need space even for operations that appear small. A write may fail partway through a buffer. With buffered I/O and delayed allocation, an operation can appear successful before later writeback or a flush reports a problem.

| Error / symptom | Meaning at the relevant operation | Diagnostic direction |
|---|---|---|
| `ENOSPC` (No space left on device) | Required allocation cannot be satisfied; can be data or metadata/object capacity | Inspect target mount, byte and inode headroom, storage layers |
| `EDQUOT` (Disk quota exceeded) | An applicable quota prevents allocation | Ask owner to confirm exact account/project, block and object limits |
| `EFBIG` / possible `SIGXFSZ` | File-size or process file-size limit, depending on operation | Check application and applicable file-size limit; not necessarily disk full |
| `EMFILE` | Per-process open-file limit reached | Reuse lesson 19; inspect owned process limits and FD growth |
| `ENFILE` | System-wide open-file table limit reached | Escalate; do not attempt global exhaustion or limit changes |
| `EROFS` | Operation requires write access but filesystem is read-only | Verify mount and reason; do not remount on suspicion |
| `EACCES` / `EPERM` | Access or operation not permitted | Lesson 39 and upstream permissions; do not bypass security |
| `EIO` | I/O error reported | Preserve data, correlate authorized logs and storage path; escalate |

Error strings, errno propagation and application exit status depend on the program. An error can be wrapped by a framework or returned by a server. A nonzero shell status is not a numeric errno by default. Preserve the exact operation (create, append, rename, flush), path, timestamp, status and relevant sanitized application error. A message mentioning “space” may also be application-specific; check the actual layer.

### 3.1 Why correctness is at risk

Suppose a program must write 100 MiB. If it writes 80 MiB and the next write fails, the resulting file is incomplete. A checksum, record count or format validation must detect that failure. Successful `write()` calls do not by themselves guarantee durable storage. An application may need to check write counts, flush/sync errors and close errors as applicable; durable publication often requires an appropriate file and directory synchronization protocol. Atomic rename on the same filesystem can prevent readers seeing a partially published file but does not alone guarantee crash durability. Cross-filesystem moves may involve copy/delete and extra capacity.

Examples: a partially written model checkpoint, an incomplete Parquet export, a truncated database backup, or an application that cannot write its incident log. Do not overwrite the last known-good checkpoint with a failed replacement; do not trust a missing log as evidence that no error occurred. If a storage system reports corruption or I/O errors, prioritize preservation and escalation over experimentation.

## 4. Measure the correct filesystem, not the whole machine

Begin with the failing path as it exists in the application context. Relative paths are resolved from the application's working directory; a service may use a different user, mount namespace, volume or temporary directory than your terminal. If a target file does not yet exist, identify the intended existing parent directory. Do not substitute `.` unless you have established that it is the same filesystem and relevant scope.

### 4.1 Command selection and interpretation

All examples in this section are documented/proposed observations; execute only on a small admitted private local directory, not an arbitrary production mount. Reuse the shell safety and preflight in section 8. Use local `man`, `--help` and utility version information to confirm available options. GNU examples are not assumed portable to every Unix implementation.

| Command on the approved path `.` | Purpose and units | Scope / limitation |
|---|---|---|
| `findmnt -T . -o TARGET,SOURCE,FSTYPE` | Resolve the mount containing the existing path; show target, source and filesystem type | Current mount namespace; device source may be virtual/remote; identifiers private |
| `df -Pk .` | POSIX-format filesystem totals in 1024-byte units | Filesystem accounting, not only current directory; available space is not guaranteed for a specific quota |
| `df -Pi .` | GNU inode counts, used/free and percentage | Inode accounting where supported; `-` or unsupported values are not zero |
| `df -h .` | Human-readable binary-scaled capacity | Rounded display; use explicit units for arithmetic |
| `du -sk .` | Estimated allocated usage of visible subtree in KiB | Recursive scan; can miss inaccessible names, deleted-open files and other paths |
| `du -x -k --max-depth=1 .` | Same-filesystem directory usage, limited displayed depth | GNU flags; traverses deeper to calculate totals; `-x` is not a complete isolation barrier for bind mounts |
| `du -s -B1 --apparent-size .` | Sum of apparent sizes in byte units | Not physical usage; shared names, sparse files and metadata complicate comparison |
| `stat -c 'inode=%i links=%h bytes=%s blocks=%b block_unit=%B' ./fixture.txt` | File inode, hard links, logical bytes and allocated block accounting | GNU format; `blocks × block_unit` estimates allocation, not exclusive physical cost |
| `find . -xdev -maxdepth 2 -type f -size +1M -print0` | Select regular files larger than 1 MiB by apparent size (GNU size rounding rules) | NUL-separated names; for authorized bounded analysis, not a delete list |
| `lsof -a -p "$pid" +L1` | Open objects with link count below 1, selected by verified owned PID | Requires correct PID and permissions; visibility incomplete; no match may be nonzero |
| `readlink "/proc/$pid/fd/9"` | Read the link target of FD 9, if present and authorized | Race with descriptor close/reuse; never write through descriptor paths |

The variable `pid` above is a placeholder for an established, currently owned process identity, not a guessed process ID. Do not run these last two commands with an undefined or unverified variable. The demonstration uses its own Bash process, no unrelated targets.

`df`, `du` and `stat` are normally provided by GNU coreutils; `findmnt` by util-linux, `find` by findutils, and `lsof` by its distribution package. Ordinary users can inspect permitted paths and their own process metadata, subject to access controls. Use only trusted, approved packages; missing utilities mean `PENDING / BLOCKED`, not permission to install or escalate. `df` and `du` return zero for normal success and nonzero on failures; partial `du` results can underestimate usage. `findmnt` uses 0 for success and 1 for failure/no match. `find`, `stat` and `readlink` use nonzero for errors (check local manual); a successful find with no matches is possible. `lsof` can return nonzero for unsuccessful selections/errors; retain stderr and distinguish unsupported, inaccessible and no match. Record the status immediately after each command, rather than after another command overwrites `$?`.

### 4.2 Worked byte-capacity example (ILLUSTRATIVE)

The following simplified values are expressed in 1-KiB units. Assume the displayed total, used and available reconcile with no unavailable reserved amount.

```text
Filesystem   1024-blocks  Used  Available  Capacity  Mounted on
labfs               1000   900        100       90%  /lab
```

1. Total = 1000 × 1024 = 1,024,000 bytes.
2. Used = 900 × 1024 = 921,600 bytes.
3. Available = 100 × 1024 = 102,400 bytes.
4. In this simplified case, used share = 900 ÷ 1000 × 100 = 90%.
5. A new 120-KiB allocation is larger than 100 KiB of displayed headroom. The arithmetic shortfall is 20 KiB, before metadata, quota and reservation constraints. Do not attempt the allocation to prove this.

A real filesystem can distinguish free blocks from blocks available to an ordinary user. GNU `df` usage percent is generally based on used/(used + available), rounded upward for normal nonnegative values, rather than always used/total. For example, total 1000, used 850, available 100, and 50 not available to ordinary users: 850/(850+100) × 100 ≈ 89.47%, displayed as 90% in the usual GNU calculation. The 85% used/total ratio answers a different question. Do not call every discrepancy reserved blocks without filesystem-specific evidence. Exact reporting and rounding vary; record the implementation and labels. `df` is a snapshot and concurrent work can change it before the next allocation.

### 4.3 Worked inode-capacity example (ILLUSTRATIVE)

```text
Filesystem  Inodes  IUsed  IFree  IUse%  Mounted on
labfs         1000    990     10    99%  /lab
```

Used inode share = 990/1000 × 100 = 99%. Only 10 free inodes are reported. If a job needs 20 new regular files and each requires a new inode, the simplified demand exceeds headroom by 10, even if the byte view shows substantial available space. Metadata, concurrent file creation and directory allocation may alter the actual result. Existing files may sometimes still be written if no new inode is needed and other resources permit; this is not guaranteed. Do not test by creating many files. Compare the allocation pattern (many small objects vs few large objects) with the failure operation.

### 4.4 Observational scope and cost

`df` typically queries filesystem statistics without traversing its entire directory tree, while `du` and `find` visit directory entries and read metadata. A large scan may create significant I/O, CPU and cache pressure. Even read-only commands may block on unhealthy remote storage; a timeout is not a guarantee against uninterruptible I/O. Never recursively scan `/`, `/proc`, entire home directories, network shares or production volumes in this lesson. In a real incident request an approved narrow inventory or existing telemetry from the owner. Stop on unexpected mounts, inaccessible files, long stalls or sensitive information. Do not suppress diagnostic errors merely to get a cleaner total. Neither `df` nor `du` is a direct storage-latency measurement; refer to lesson 15 if I/O performance is a competing hypothesis.

## 5. Deleted-but-open files: the name is not the object

When an application opens a file, the kernel maintains references that are independent of directory entries. Removing its last name does not revoke an already open descriptor. As long as relevant references remain, the file can remain accessible through them. After the final reference is released and there are no remaining hard links, its live allocation becomes eligible for reclamation. Snapshots, filesystem transaction timing, shared extents and other references can delay or change physical capacity recovery.

```text
BEFORE unlink                     AFTER unlink of last name
name: worker.log                  name: absent
        |                                X
        v
inode #42, link count 1           inode #42, link count 0
        ^                                ^
        |                                |
worker FD 7 -> open description   worker FD 7 -> open description
        |                                |
        v                                v
allocated data                    allocated data may remain

AFTER final reference is released (and no other links)
      live file becomes eligible for reclamation
```

A process can continue writing to a deleted file if it holds a writable descriptor. This is a common log-rotation failure pattern. Recreating the pathname makes a new file object; it does not automatically redirect the old FD. Correct rotation may need an application's documented log-reopen or managed rotation mechanism. Never send a signal merely because another application's rotation procedure uses it. A graceful restart is an operational change that requires authorization, preserved state, a recovery plan and verification. Some filesystems (notably certain network-file behaviors) may represent removed-open files differently. A deleted filename suffix is a lead, not a universal test.

### 5.1 Interpreting a scoped lsof observation

**SIMULATED** — simplified selected columns, not output from your computer:

```text
COMMAND PID FD TYPE DEVICE SIZE/OFF NLINK NODE NAME
worker  410 7w REG  8,1   6291456     0  42   /lab/worker.log (deleted)
```

The illustrative FD 7 is open for writing (`w`); `REG` identifies a regular file; link count 0 suggests no directory hard links remain. `SIZE/OFF` may show size or offset depending on the object and options. The 6,291,456 byte size shown, if a size, equals 6 MiB apparent length, not necessarily 6 MiB of uniquely reclaimable physical blocks. Match the file's device/filesystem to the failing mount and verify the process identity, ownership, relevant time and references. Another FD or process can refer to the same inode: do not sum duplicate rows as separate storage allocations. The absence of matching rows can reflect permission, namespace, race or implementation limitations rather than absence of retained objects.

`lsof -p` selects process IDs; `+L1` requests files with link count below one; `-a` combines selection criteria using AND. Without the intended AND semantics you may obtain a much broader listing. Even a scoped lsof invocation can incur metadata work or visibility limits. In a private shell use only the exact owned fixture; on a real host request authorized evidence. `readlink` of a particular `/proc/PID/fd/N` is a second observation; it can fail if the descriptor closes, the process exits or permissions deny access. Do not read the contents of another process's FD, write to it, truncate it, or treat a pathname suffix as proof that its bytes are safe to discard.

### 5.2 Why df and du differ

`df` accounts for capacity at the mounted filesystem; `du` estimates allocation reachable through directory traversal. Even when you scan the correct mount root, the scopes and semantics do not become identical.

| Candidate explanation | What to check | Important caution |
|---|---|---|
| Deleted-open regular files | Owned/authorized link-zero evidence; relevant filesystem and active references | Size/offset is not exact reclaimable allocation |
| Different scope or mount | `findmnt -T` of source and destination; process namespace; same interval | `du .` is a subtree, not necessarily a filesystem root |
| Permissions or failed scan | Exit status and stderr, expected inventory | Incomplete usage is unknown, not zero |
| Other hard links | Inode identity and link count | GNU du normally counts a hard-linked file once per invocation; separate invocations can double count |
| Sparse files or allocation granularity | Logical vs allocated size (`stat`, `du --apparent-size`) | Apparent size can exceed or be less than allocated size |
| Filesystem metadata / reserves | Filesystem type and allocation/accounting semantics | Do not infer exact reserve from one display |
| Snapshots, compression, shared extents | Owner's filesystem/pool evidence | Removing a name may not release underlying shared blocks |
| Concurrent changes, mounts hiding old paths | Timestamped comparisons and mount history | Do not unmount or access hidden data merely to investigate |
| Container overlays / thin provisioned volumes | Writable layer, volume or backing pool evidence | Logical filesystem capacity and pool headroom are different |

**SIMULATED reconciliation:** an approved filesystem-level report shows 96 GiB used, and an authorized same-filesystem scan of the visible names reports 70 GiB. The raw difference is 26 GiB. An owned writer has a link-zero file with 20 GiB apparent length. It is tempting to claim that precisely 20 GiB will be recovered and 6 GiB is metadata. That conclusion is not established: the file might be sparse/shared, the scan incomplete, and other processes active. Record 26 GiB as an accounting difference and the writer as a candidate, not an exact reconciliation. A documented and authorized release followed by matched measurements is the discriminating test.

## 6. Identify the cause without damaging the system

### 6.1 Triage sequence

```text
Write/create/flush error or missing workload progress
  -> preserve exact error + UTC time + affected path + work impact
  -> identify existing parent and actual mount in workload scope
  -> collect byte availability and inode availability
      -> low blocks? investigate allocation / growth / backing pool
      -> low inodes? investigate object counts / metadata / small files
      -> both have headroom? check quotas, namespace, read-only/errors,
          file-size/FD limits, filesystem-specific allocation constraints
  -> if accounting differs: compare scopes, links, references, snapshots
  -> choose an authorized discriminating test, or escalate
  -> validate capacity AND application function AND data integrity
```

Use the methodology from lesson 34: observed symptom, candidate hypothesis, competing explanation, evidence needed, controlled test, result and remaining uncertainty. Capture timestamps and workload progress rather than declaring a cause from a single percentage. On an already failing host, avoid writes for diagnostic output on the constrained filesystem. Preserve incident evidence only to a separately approved destination with sufficient capacity; if unavailable, record the limitation and escalate.

### 6.2 Log growth, cache growth and temporary data

| Workload | Growth pattern | Diagnostic evidence | Safe response planning |
|---|---|---|---|
| Application or service logs | Repeated messages, debug logging, failed rotation, deleted-open writer | UTC growth trend, approved log configuration, owned references, application health | Owner-approved rotation/reopen or retention; preserve needed audit evidence |
| ETL staging and shuffle files | Many partitions, retries, failed jobs leaving staging | Manifest, input/output counts, job status, allocated bytes and object counts | Clean only verified obsolete owned artifacts after retention and recovery review |
| Dataset/model caches | Downloads, duplicates, multiple model versions, concurrent workers | Artifact identity, referenced versions, cache inventory, reproducibility | Use supported cache management with ownership/retention; expect refetch cost |
| Checkpoints/backups | Periodic large files and retained versions | Verified latest good artifact, checkpoint policy, growth rate | Preserve rollback point; stage and verify replacement before pruning |
| Temporary files | Many small objects or growing intermediate data | Private directory inode/byte trend, producer and lifetime | Identify abandoned vs active data; approved lifecycle cleanup |

Disk-based caches are not the same as RAM page cache. Do not clear Linux page cache to free filesystem capacity. Do not delete a cache merely because it is named “cache”; it may contain expensive or required offline artifacts. A log can be the only evidence of an incident; retention and compliance may constrain cleanup. A file's age alone is not authorization to delete it.

### 6.3 Safe inventory and growth-rate reasoning

Use the private exercise's bounded `du`/`find` examples only. In actual operations inventory size, ownership, last modification, active references, expected producer, retention status, mount and data criticality. Preview candidates without mutating them; do not connect `find` output to `rm`, use `find -delete`, truncate arbitrary logs, or remove unknown directories. NUL-delimited output is suitable for machine processing; raw filenames may contain newlines, whitespace and terminal control characters. Use the safe filename-handling methods from module 03 and keep outputs private. Do not treat top-level `du` totals as disjoint if hard links, shared data or nested mounts complicate them.

**CALCULATED from SIMULATED inputs:** available space on the same mount declines from 12 GiB to 9 GiB over 30 minutes under comparable workload. Net consumption = 3 GiB/0.5 h = 6 GiB/h. At a constant net rate and ignoring new reserves, quotas and changes, 9 GiB / 6 GiB/h = 1.5 h to zero displayed headroom. If the owner requires 3 GiB operational headroom, time to that boundary = (9−3)/6 = 1 h. This is a conditional estimate, not a deadline or a promise. Bursts, retention, delayed allocation and concurrent work can make failure earlier or later. If growth is zero/negative or evidence inconsistent, do not compute a positive countdown; investigate scope and variability.

**CALCULATED from SIMULATED inputs:** 120,000 free inodes at 08:00, 90,000 at 08:10. Net inode consumption = 30,000/10 = 3,000/min. If constant, 90,000/3,000 = 30 minutes to zero reported headroom. A byte-only alert could miss this entirely. Record rate scope and actual elapsed time, include both inode and byte demand, and label missing inode measurements explicitly.

## 7. Guided diagnostic cases

All case measurements below are invented for learning, not recorded production events. For each case distinguish `SIMULATED` evidence, `CALCULATED` results and `HYPOTHESIS` conclusions. A `VERIFIED FINDING` requires independent, scoped evidence and a discriminating test; a simulated case may support a logical conclusion within its stated assumptions, not a real-world diagnosis.

### Case A — bytes exhausted by checkpoint retention

A checkpoint operation returns `ENOSPC`. The existing destination directory maps to the same filesystem in each report. Data: total 100 GiB, used 99 GiB, available 1 GiB under a simplified no-reserve model; 70,000 free inodes. A private artifact inventory shows previous checkpoint versions account for 60 GiB; the intended new checkpoint needs about 4 GiB plus metadata.

- Calculated used ratio = 99%; estimated shortage before overhead = 4−1 = 3 GiB.
- Strong hypothesis: block allocation headroom is insufficient for the new checkpoint. Competing explanation: a quota may impose a lower limit; the artifact inventory alone does not prove the retained versions caused the entire shortage.
- Discriminating evidence: verify exact destination and applicable quota/pool, workload checkpoint size, and retained artifact references. Owner decides whether to provision headroom or prune verified obsolete versions under the retention policy.
- Verify: last good checkpoint remains readable; available space is sufficient for a complete staged write; output validates and is published through the application contract. Do not delete a checkpoint currently used for rollback.

### Case B — inode pressure from small-file data processing

Data: 40 GiB available; 100,000 inodes total, 99,998 used, 2 free. A job expects to create 50 distinct regular output files; its create operation reports `ENOSPC`.

- Simplified inode use = 99.998%; reporting may round to 100%. Predicted inode deficit = 48, before other allocations.
- Strong hypothesis: object/inode allocation constraint. Competing explanation: metadata/quotas or a different filesystem in the job's namespace.
- Test: confirm filesystem type, object accounting and destination context; compare manifest counts with expected file creation. A simulated compaction design that writes fewer objects may help but needs sufficient temporary space and output equivalence.
- Verify: approved obsolete objects are no longer referenced, inode headroom increases, an authorized normal operation completes with the expected file count and data integrity. No real inode filling is required to learn this.

### Case C — deleted-open log

Data: filesystem used 40 GiB; visible full-scope inventory 28 GiB, status 0 in the simulated case. Writer holds a deleted regular file, apparent size 10 GiB, link count 0. The incident owner performs a documented log reopen in a hypothetical controlled environment; the old references are verified gone. A matched subsequent snapshot reports 31 GiB used, with other allocation changes assumed negligible in this simplified case.

- Before difference = 12 GiB. Observed-within-simulation used reduction = 9 GiB. It is incorrect to insist the reclaimed amount must equal 10 GiB apparent size.
- Strong hypothesis supported within the scenario: the retained writer reference contributed to capacity usage. Exact allocation semantics and other references still matter.
- Verify the new log receives an expected test event, the service handles requests, the old file is no longer held, and capacity remains stable under normal growth. Reopen success alone is not functional verification.

### Case D — quota or alternate mount despite apparent headroom

Data: a user-level `df` on an existing directory reports 80 GiB available and substantial inode headroom. Application create reports `EDQUOT`. The application owner's authorized quota report indicates 9.9 GiB used of a 10 GiB hard space allowance. New work needs 0.5 GiB.

- Arithmetic quota headroom = 0.1 GiB; estimated shortfall 0.4 GiB, subject to quota units and charged metadata.
- Verify that quota applies to the actual workload user/group/project and mount, and whether a soft limit/grace period matters. If `df` was for a different namespace, re-establish scope before interpreting either report.
- Owner-approved lifecycle cleanup or capacity planning is preferable to arbitrary quota increases. If quota controls are invisible, request authoritative evidence instead of bypassing them.

### Case E — capacity versus descriptor versus device failure

A service fails to open a new file; disk and inode headroom appear healthy. Error is `EMFILE`. Its own limit and selected FD evidence show unusually high descriptor use. Another service, on a different mount, reports `EIO` during writeback.

- These are distinct symptoms. `EMFILE` directs investigation to the process FD limit and potential leak (lesson 19), not deleting files. `EIO` calls for preserving data and escalation with relevant storage/log evidence (lessons 26 and 28); spare bytes do not prove hardware or filesystem health.
- Do not increase FD limits blindly or run repair commands on mounted storage. Test supported application behavior and obtain the owner's storage diagnosis. Verify outcomes separately for each service.

## 8. Guided practical demonstration — tiny owned file, no exhaustion

### 8.1 Admission and safety contract

This is a Tier A observation plus Tier B owned-file mutation under the roadmap. Use an explicitly admitted disposable Linux VM with a non-root user, known local filesystem and console recovery. Prefer a private writable Linux-side lab root. WSL/containers can support conceptual analysis; do not assume their mount/FD visibility or run mutation without equivalent admission. A shared server or production host is not an approved laboratory. Check the owner-approved CPU/memory headroom, filesystem type and capacity, available inodes, access permissions, and that no important data is present. Use a dedicated ordinary-user Bash session, no sudo. Review all commands before execution. If free capacity, quota, inode availability or hardware safety is unknown, do not create anything; use section 7 instead.

Limits (conservative lesson-specific subset of roadmap §4): one tiny regular file (less than 1 KiB payload), one FD, one private fresh directory; optional observations only, no background workload, no network requests, no GPU, no stress. Allow more than 64 MiB free capacity and at least 16 free inodes in the local lab filesystem plus confirmed quota/owner headroom. Keep total active data far below 8 MiB and logs below 8 MiB. Commands are synchronous; stop on unexpected slow response, abnormal I/O, permission failure, identity mismatch, low headroom, unknown mount or unexpected resource usage. Use bounded commands where appropriate; a timeout is not a guarantee against kernel blocking. Do not proceed on an unhealthy or remote filesystem. No raw-device access, filesystem repair, quota changes, cache drops, service signals, deliberate exhaustion or broad deletion. A VM snapshot or equivalent owner recovery plan is required if admission policy requires it; no existing data is modified.

### 8.2 Inspect and predict

Start in the **already admitted** local lab root, not your home or `/`. Before running the example, manually confirm it is a dedicated writable location. The following observation block checks identity, tools and scope. If an optional tool is missing, use the alternative path described below; missing required tools stop this live exercise.

```bash
# Read-only observations in the admitted lab root, ordinary-user Bash.
uid=$(id -u) || exit 1
if [ "$uid" -eq 0 ]; then
    printf 'Refusing root laboratory\n' >&2; exit 1
fi
for tool in df du findmnt free date; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 1; }
done
pwd -P || exit 1
date -u +%FT%TZ || exit 1
findmnt -T . -o TARGET,SOURCE,FSTYPE || exit 1
df -Pk . || exit 1
df -Pi . || exit 1
free -h || exit 1
```

`exit 1` ends the dedicated lab shell on failure; never paste into an important interactive session. Record scope and status. Read the output manually: bytes/blocks and inodes must meet admission, filesystem local and authorized, memory and quotas adequate. Record tool versions with supported `--version` before proceeding. The code does not automatically establish authorization, filesystem identity or safe resource budgets. These are manual gates, not replaceable by checking UID alone.

Predict the result: after deleting the only name, the current shell should still be able to read the content through its own FD. The name should be absent. After closing the descriptor, the selected FD entry should no longer exist. A visible increase in `df` free blocks is not required because the file is so small and filesystem accounting has other costs.

### 8.3 Run the experiment

Run the complete block in a dedicated Bash shell in the **same re-confirmed admitted root** after section 8.2. This example creates a unique directory and deletes only one exact file it created. It does not install packages, affect real logs, or signal processes. The subshell closes any inherited experiment FD on exit; the cleanup trap removes only the known regular fixture in the new private directory and attempts to remove the empty directory. On unexpected extra files it leaves the directory for manual inspection. The experiment must not run concurrently with other work in its private directory.

```bash
(
    uid=$(id -u) || exit 1
    [ "$uid" -ne 0 ] || { printf 'Refusing root lab\n' >&2; exit 1; }
    for tool in mktemp df du findmnt stat readlink cat rm rmdir date timeout find; do
        command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 1; }
    done
    set +e
    export LC_ALL=C
    umask 077
    # Manual admission is required; confirm the same local mount again.
    findmnt -T . -o TARGET,SOURCE,FSTYPE || exit 1
    df -Pk . || exit 1
    df -Pi . || exit 1
    # Refuse insufficient or unparseable headroom. GNU df -P output is
    # assumed for this simple private mount; no filenames with whitespace
    # in its source or target. The admission check is still mandatory.
    blocks=$(df -Pk .) || exit 1
    inodes=$(df -Pi .) || exit 1
    # Read the available field on the single data row using Bash read.
    { IFS= read -r header; read -r fs total used avail pct mount extra; } <<< "$blocks"
    [[ "$avail" =~ ^[0-9]+$ && -z "$extra" ]] || exit 1
    (( 10#$avail > 65536 )) || exit 1
    { IFS= read -r header; read -r fs total used ifree pct mount extra; } <<< "$inodes"
    [[ "$ifree" =~ ^[0-9]+$ && -z "$extra" ]] || exit 1
    (( 10#$ifree >= 16 )) || exit 1
    lab=$(mktemp -d "$PWD/linux05-file36.XXXXXXXX") || exit 1
    # The absolute path comes only from mktemp in this shell.
    fixture="$lab/owned-open.txt"
    created=0
    opened=0
    cleanup() {
        if (( opened )); then exec 9<&-; fi
        if (( created )) && [[ -f "$fixture" && ! -L "$fixture" ]]; then
            rm -- "$fixture" || printf 'Fixture cleanup pending\n' >&2
        fi
        rmdir -- "$lab" || printf 'Inspect private directory; cleanup pending\n' >&2
    }
    trap cleanup EXIT
    trap 'exit 130' INT
    trap 'exit 143' TERM
    cd -- "$lab" || exit 1
    printf 'Private path: %s\n' "$lab"
    date -u +%FT%TZ || exit 1
    # Record baseline before creating the one regular file.
    df -Pk . || exit 1
    df -Pi . || exit 1
    du -sk . || exit 1
    # noclobber protects the fresh named fixture. Set cleanup flag first
    # so an interrupted/partial creation in this private directory is tracked.
    created=1
    (set -C; printf 'synthetic capacity fixture\n' > "$fixture") || exit 1
    stat -c 'inode=%i links=%h bytes=%s blocks=%b block_unit=%B' "$fixture" || exit 1
    du -sk . || exit 1
    # Preview large-file selection (zero matches expected for this tiny fixture).
    find . -xdev -maxdepth 2 -type f -size +1M -print0 || exit 1
    # FD 9 belongs to the current Bash subshell; do not use an external PID.
    # Refuse to replace an already-open descriptor or work without procfs.
    [[ -d "/proc/$BASHPID/fd" && ! -L "/proc/$BASHPID/fd/9" ]] || exit 1
    exec 9<"$fixture" || exit 1
    opened=1
    owner_pid=$BASHPID
    # Remove only the exact fixture that was created; no broad patterns.
    rm -- "$fixture" || exit 1
    [[ ! -e "$fixture" && ! -L "$fixture" ]] || exit 1
    created=0
    printf 'Name absent; descriptor target: '
    readlink "/proc/$owner_pid/fd/9" || exit 1
    stat -Lc 'inode=%i links=%h bytes=%s blocks=%b block_unit=%B' "/proc/$owner_pid/fd/9" || exit 1
    if command -v lsof >/dev/null; then
        timeout 5s lsof -a -p "$owner_pid" +L1
        rc=$?
        printf 'lsof status=%s\n' "$rc"
        if [ "$rc" -ne 0 ]; then
            printf 'Optional lsof observation incomplete; stop and inspect\n' >&2; exit 1
        fi
    else
        printf 'lsof unavailable: live lsof evidence PENDING\n'
    fi
    content=$(cat <&9) || exit 1
    [[ "$content" == 'synthetic capacity fixture' ]] || exit 1
    printf 'Read through owned descriptor: %s\n' "$content"
    du -sk . || exit 1
    df -Pk . || exit 1
    # Close the descriptor. Test only the known FD in this still-live shell.
    exec 9<&- || exit 1
    opened=0
    [[ ! -L "/proc/$owner_pid/fd/9" && ! -e "/proc/$owner_pid/fd/9" ]] || exit 1
    printf 'Descriptor closed; fixture name remains absent\n'
    df -Pk . || exit 1
    df -Pi . || exit 1
    date -u +%FT%TZ || exit 1
    cd -- "$lab/.." || exit 1
    # Successful path verifies removal of the empty private directory.
    rmdir -- "$lab" || exit 1
    [[ ! -e "$lab" && ! -L "$lab" ]] || exit 1
    trap - EXIT INT TERM
    printf 'Private fixture cleanup verified\n'
)
rc=$?
printf 'Experiment status=%s\n' "$rc"
```

The Bash subshell uses the C locale and disables inherited errexit so optional command status can be captured explicitly; all critical operations have explicit checks. The guard parses the common GNU `df` layout only for a simple local mount with single-token source and target. If it cannot parse or the implementation differs, stop and use the simulated alternative; do not weaken the guard. `BASHPID` is used rather than `$$` inside a Bash subshell, because `$$` can continue to identify the original shell. `stat -L` follows the exact owned procfs descriptor link for metadata only; no content of unrelated processes is inspected. `timeout 5s` bounds the optional lsof attempt under normal interruptible execution; code 124 commonly means timeout reached. Do not repeat a stalled query indefinitely. On a failure the trap closes FD 9 if tracked and attempts only the exact fixture cleanup. A sudden termination or kernel stall can prevent traps; inspect the printed private path using the owner recovery plan, never perform broad recursive deletion. A cleanup warning means cleanup remains pending even if the script exits.

### 8.4 Expected results (ILLUSTRATIVE; not observations)

| Phase | Expected name/link/FD state | Capacity interpretation |
|---|---|---|
| Baseline | Fresh private directory; no fixture | Filesystem counters include other activity |
| File created | Name present; link count 1, logical payload 27 bytes | Allocated bytes may exceed logical size; some filesystems inline/compress data |
| Unlinked with FD open | Name absent; descriptor link visible; target often shows `(deleted)`; link count 0 on ordinary local Unix filesystem | `du` no longer sees the named file; retained allocation may exist |
| Content check | Read returns exact synthetic text (command substitution strips trailing newline) | Proves the old object is readable, not a capacity measurement |
| Descriptor closed | Known FD link gone; no other experiment references expected | Eligible for reclaim; no exact `df` delta asserted |
| Cleanup | Private directory absent, status captured | No persistent experiment workload or fixture remains |

If procfs is not visible or lsof unavailable, record that limitation and analyze the case evidence instead. If procfs identity/stat results contradict the predictions, do not declare success; preserve the scoped output and stop. This exercise proves file-reference semantics only if you actually execute and verify it. It cannot establish the reclaim behavior of a production filesystem, quota system or real incident. No actual OOM, inode-full, disk-full or FD exhaustion scenario is induced.

### 8.5 Evidence and independent verification

Capture UTC start/end, environment type, kernel and utility versions, mount alias (redact actual identifiers), baseline and final counters, command statuses, logical size, link count, FD state and content equality. Use three comparable short observations at most if permitted by the roadmap; do not loop the mutation experiment or increase file size to make capacity change visible. Compare before/after path and scope; record observer overhead and concurrent changes. Re-run read-only checks only when safe. If you could not run the practical, write `PENDING / BLOCKED` and explain why; section 7 provides analytical practice, not live mastery.

## 9. Recovery planning, safe cleanup and rollback

Do not prescribe a command that deletes data merely because it is large. Define the failing operation and the desired outcome (for example: checkpoint of expected size can be published without invalidating the previous artifact). Establish owner approval, criticality, retention policy, active references, backup/restore capability, capacity needed for recovery, and scope before mutation. In this lesson the only actual deletion permitted is the synthetic fixture above; all real recovery actions are conceptual proposals for the responsible operator.

| Candidate intervention | Appropriate when | Risks / preconditions | Verification and rollback |
|---|---|---|---|
| Stop/pause new work via supported application control | Continued allocation threatens integrity and owner approves | Checkpoint, queue state, recovery, dependencies; no arbitrary signals | Confirm controlled pause and resumable state; restore workload only after capacity recovery |
| Retention-aware cleanup of obsolete artifacts | Proven unused, policy allows removal | Review exact identities, backups, active references; deletion may be irreversible | Verify recoverable copy if required; compare byte/inode headroom; validate outputs |
| Documented log reopen/rotation | Confirmed deleted-open log or growth issue | Preserve required logs, exact service identity, owner-approved procedure | Verify old references gone, new log receives events, service works; revert config via approved plan |
| Change workload output strategy | Many small objects or excessive temporary data | Additional staging headroom, format/consumer compatibility, correctness | Compare equivalent data and manifest, retain previous configuration for rollback |
| Approved capacity/quota expansion | Verified allocation boundary and sustainable demand | Cost, provisioning layer, filesystem-specific procedure, owner change control | Confirm effective allocation boundary, quota and mount; tested restore/change plan |
| Storage incident escalation | I/O errors, read-only remount, inaccessible pool, suspected corruption | Stop risky writes, preserve evidence, recovery specialist | Validate health and data integrity under owner's recovery procedure |

A restart can release descriptors but also interrupt work, lose buffered data, obscure evidence or fail to come back if storage is still full. Never restart a real service here. Never truncate a deleted file through `/proc/PID/fd/N`, delete unfamiliar files, run recursive forced deletion, change filesystem reserves, quotas, mount flags, or perform repair on the basis of one metric. A move to the same filesystem may merely rename a file rather than free capacity; a move across filesystems may need space at both ends and risk partial copy. Preserve and verify necessary data before any approved deletion. If the owner cannot establish a recovery path, escalate rather than proceed.

### 9.1 Verify recovery against the original objective

1. Repeat `findmnt`, `df` byte and inode checks in the same workload scope and comparable time window. Verify effective quota and backing pool where relevant.
2. Confirm the original hypothesis's expected evidence: deleted references gone, inode headroom restored, or specific allocation limit resolved. Keep alternative hypotheses if untested.
3. Under owner approval, perform the normal bounded application operation (not an artificial exhaustion test). Confirm status, expected file/record count, format/schema, checksum or application-specific validation and durable publication as required.
4. Ensure prior known-good data, security permissions, service dependencies and recovery path remain intact. Check new errors, logging continuity and relevant workload progress.
5. Observe a representative subsequent normal workload window using already approved telemetry; document recurrence risk, action owner and next check. Do not infer lasting resolution from an instantaneous recovery.

**SIMULATED before/after:** available space 1→9 GiB (gain 8 GiB), free inodes 10,000→12,000 (gain 2,000), checkpoint success count 0/3→3/3 for matched authorized normal attempts. The arithmetic indicates recovered reported headroom and successful attempts within the simulation, not proof of long-term health. At estimated cost ₹20/GiB-month for hypothetical incremental provisioned capacity, 8 GiB would cost ₹160/month if charged linearly on provisioned size. Reclaiming 8 GiB does not automatically reduce a fixed-volume bill; price model, IOPS/throughput charges, backups and retention obligations matter. No actual price quote or measured saving is claimed.

## 10. Prevent recurrence and connect to engineering practice

Monitor capacity and object availability for each important mount/volume and quota boundary. Define workload-specific warning thresholds using expected peak allocations, staging space, retained versions, growth variability and owner recovery lead time. Percentages alone are inadequate: 5% of a very large volume and 5% of a tiny one represent different operational headroom. Forecast both byte and inode consumption with reset-aware, comparable samples, but treat linear extrapolation as a planning approximation. Record mount aliases, UTC time, application errors, successful work and relevant changes. Alert on missing measurements as missing, not as healthy values. Capacity alerts should inform an owner runbook; do not automate deletion based solely on threshold crossings.

| Discipline | Example use | Trade-off |
|---|---|---|
| Software/backend engineering | Temporary uploads, logs, atomic artifact publication, partial-write handling | Durability and validation add work; uncontrolled cleanup risks user data |
| Data engineering | Staging partitions, small-file proliferation, retry artifacts, manifests | Compaction reduces object counts but needs CPU, temporary space and compatible consumers |
| DevOps/SRE/platform/cloud | Persistent volume capacity, quotas, rotation, health checks, runbooks | Larger allocation can buy time but mask growth; telemetry has overhead |
| ML/MLOps/AI infrastructure | Dataset caches, training checkpoints, evaluation output, model artifact retention | Retain rollback/reproducibility; avoid unnecessary copies and costly refetching |
| Generative AI/agent/backend systems | Local vector-index files, inference logs, tool output and trace artifacts | Retention must balance evidence, privacy, cost and functional requirements |

Storage saturation (latency/queue constraints) may coexist with capacity pressure; reuse `iostat` and scoped I/O evidence rather than assume freeing space accelerates the workload. A storage capacity issue can stop checkpointing even when GPU utilization appears excellent; conversely GPU idle time does not identify the storage boundary. Training and inference-specific performance analysis belongs to lessons 42–43. Distributed filesystem internals, database recovery, Kubernetes volume provisioning and production-scale cleanup automation are downstream engineering topics, not required here.

## 11. Common misconceptions and environment limitations

| Misconception | Correct reasoning |
|---|---|
| Disk has free space, so any new file can be created | Actual mount, inode/metadata supply, quota and access constraints matter |
| 100% inode use equals 100% byte use | Separate accounting; filesystem-specific object constraints |
| File size equals allocated disk space | Sparse files, metadata, fragmentation, compression and sharing change allocation |
| `df` minus `du` exactly equals deleted files | Different scopes and accounting; test multiple explanations |
| `rm` always releases capacity immediately | Names, hard links, open references and snapshots can retain data |
| A link-zero file is safe to remove or truncate | Active references may be essential; never mutate arbitrary FD paths |
| `lsof` output proves exact reclaimable bytes | Size/offset, duplicates, sharing, permissions and races limit inference |
| A successful command means recovery is complete | Original functional, integrity and stability tests still required |
| A full disk should be fixed by clearing RAM page cache | RAM cache is distinct from persistent disk allocation |
| A single universal alert percentage is sufficient | Workload size, growth and recovery requirements determine headroom |

On ext4, inode table planning differs from filesystems that allocate metadata dynamically. On copy-on-write filesystems, snapshot and shared extent accounting requires filesystem-specific evidence. Overlay filesystems may expose backing-layer accounting and different object identities; container-visible `df` is not necessarily a container quota report. A WSL Linux filesystem inside a virtual disk and the Windows host backing volume have different capacity scopes; do not assume free space in one proves free space in the other. Network filesystem errors can be server-side and commands can stall; use owner-provided evidence rather than live network scans. A tmpfs limit can cause storage-like allocation failures while interacting with RAM/swap. GNU option availability varies across distributions and BusyBox; unsupported fields must be documented. Do not attempt to bypass a restricted procfs or mount namespace. No actual device-specific tuning or hardware access is needed.

## 12. Independent practice — attempt without solutions

Use the evidence labels established in the module. Do not create actual full filesystems, many files, quotas, blocked I/O or process failures. Work on paper if admission is not met.

1. An application reports `ENOSPC` on create. `df -Pk` for the application's verified mount shows 400,000 KiB available. `df -Pi` shows 12 free inodes out of 100,000. The next batch expects 60 files. Calculate the simplified inode usage and deficit, propose two alternative hypotheses, and explain which evidence would distinguish them.
2. In a simulated comparison, filesystem total=200 GiB, used=170 GiB, available=20 GiB. Compute both used/total and used/(used+available), explain the different denominators and why you cannot attribute the missing 10 GiB to a particular cause without evidence.
3. Three `lsof` rows have the same device and inode, link count zero and 4 GiB apparent size. Explain why summing 12 GiB is unjustified. Describe safe evidence to confirm retained allocation and a possible approved recovery approach.
4. A job writes 50 MiB but returns a nonzero exit status; its expected result is 64 MiB and a manifest of 8,000 records. Explain how you would preserve the old artifact and verify a later retry. Include both file completeness and durability caveats.
5. A mount has 15 GiB available at 10:00 and 11 GiB at 10:20. The owner's minimum operational headroom is 5 GiB. Estimate the constant-rate time to that boundary and give three reasons it is not a guaranteed forecast.
6. An application has `EDQUOT` but your terminal's `df` looks healthy; design a diagnostic path that accounts for identity, quota scope, mount namespace and error propagation. Do not recommend changing quotas until authorized evidence supports it.
7. Compare a log rotation incident and a cache growth incident. For each state the data-retention concern, a competing hypothesis, one discriminating test, and a functional post-remediation check.
8. In an admitted environment, repeat only the read-only baseline observations on your private directory. Explain every field you use, and distinguish `OBSERVED` evidence from the simulated cases. If no admitted environment is available, analyze case B and label live verification pending. Do not attempt an independent deletion or exhaustion experiment.

## 13. Evidence worksheet and mastery gate

Use this template as a private record; sanitize identifiers, paths, usernames, customer data and logs before sharing. Store raw evidence only in an approved location with sufficient capacity. Retain timestamps, status and provenance; avoid fabricated zeros or synthetic output presented as observed.

| Field | Your record |
|---|---|
| Incident / exercise ID, UTC interval | |
| Evidence classification and provenance | |
| Authorized owner and environment / namespace | |
| Affected operation, existing parent, mount alias/type | |
| Workload input, expected output, progress and errors | |
| `df` used, available, total, units, status | |
| Inode counts / unavailable reason, quota/pool evidence | |
| `du` scan scope, completeness and status | |
| Relevant owned FD/link/inode evidence and time | |
| Candidate explanation and at least one competing hypothesis | |
| Discriminating test, predicted result, actual result or pending | |
| Proposed/approved action, risk, backup and rollback | |
| Post-action capacity, functional validation, integrity, recurrence checks | |
| Cleanup evidence and unresolved limitations | |

Suggested lesson-level mastery check (not a replacement for the stage or module assessment): independently explain blocks vs inodes vs descriptors vs quotas; solve the arithmetic in section 12 with units and denominators; select scoped commands and explain why `df` and `du` may disagree; reason through the open-file lifetime without claiming a precise capacity delta; demonstrate the admitted tiny fixture or explicitly identify pending live competency; defend a safe recovery plan including data preservation and independent functional verification. Safety, evidence integrity and authorization are veto gates: do not pass live mastery if any are violated. A simulated-only pass may demonstrate analytical competency, not completion of the live gate. Revisit failed prerequisite checks and repeat a matched exercise only within the roadmap limits.

## 14. Handoff to subsequent learning

Use lesson 18 and lesson 19 for detailed descriptor and open-file mechanics; reuse lesson 15 for I/O performance and lesson 26 for log correlation. This lesson feeds [Lab 04](../Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md), the system health toolkit and incident-response project, where capacity reporting and verified recovery will be integrated. The next scheduled lesson is [37-high-load-low-cpu-and-blocked-io-diagnosis.md](37-high-load-low-cpu-and-blocked-io-diagnosis.md). It explains how blocked tasks and load averages relate to I/O stalls; capacity exhaustion is only one possible contributor and is not synonymous with blocked I/O. Do not advance automatically without the learner's instruction and mastery review.
