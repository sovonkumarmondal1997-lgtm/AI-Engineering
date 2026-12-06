# 18 — lsof: Open Files, Deleted Files and Descriptors

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC04-Storage-IO-Open-Files-and-File-Descriptors/`  
**Study sequence:** scheduled file 17 of 66 (original filename 18).  
**Level:** Beginner to advanced foundational Linux performance engineering.  
**Status:** Reviewed candidate; see separate review for freeze requirements.

## 1. Purpose, prerequisites and outcomes

An ML worker writes temporary logs. An operator removes a large log pathname, but the filesystem still reports high space usage. The service is alive and writing. Does the deletion fail, or does the process retain a reference? Before restarting anything, determine the identity of the filesystem object, its link count and which authorized process still holds it. `lsof` helps answer this question; it does not authorize remediation or prove a performance incident's root cause.

Reuse [02 — measurement and units](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [04 — process identity](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [05 — controlled termination](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md), [15 — device I/O](15-iostat-device-latency-utilization-and-throughput.md), and [16 — task I/O](16-iotop-and-per-process-disk-io.md). Reuse Module 02 inode, hard-link, permission and filesystem-space concepts. If these are unfamiliar, revisit them before practicing. Lesson 19 owns descriptor limits and exhaustion; this lesson focuses on identifying references and storage retention.

After completing the lesson, you should be able to distinguish a filename, inode, open file description and descriptor; select an exact authorized PID with `lsof`; interpret numeric and nonnumeric FD rows; demonstrate a safe unlink/close lifecycle; explain `df` versus `du`; estimate retained allocation with units and deduplication; and propose an application-approved remediation with verification. No system-wide scan, elevated permission, real service restart or disk-full simulation is required.

## 2. The object model: names are not open handles

An ordinary filesystem directory associates names with filesystem objects. An inode represents file metadata and refers to its data within the filesystem. Its identity needs the containing device/filesystem as well as inode number; inode numbers can be reused. A hard link is another directory entry to the same inode, not a separate copy of the data. A symbolic link is a separate object that contains a path. Removing a symlink is not the same as unlinking the referenced target.

A successful `open()` returns a small nonnegative descriptor number. The number is an index in a process's descriptor table. Its entry refers to an open file description, which stores a current offset and file-status flags. Multiple independent opens of the same inode can have different offsets; duplicated or inherited descriptors can share the open file description. The descriptor's access mode is not the file's permission bits. Descriptors are process-relative and can be reused after close. Threads normally share the process descriptor table. A descriptor may survive `exec` unless close-on-exec applies. An open reference can therefore outlive the code that first created it.

```text
ILLUSTRATIVE — one regular file, two hard links and two handles
 directory A/log ------+
 directory B/alias ----+--> filesystem object (device, inode)
                                 ^
 open file description ---------+  offset, status flags
                  ^       ^
 worker P: FD 9 --+       +-- inherited FD in worker Q
```

The filesystem can remove both names while the workers retain references. The numerical FD is not the inode, path, PID, or disk allocation. The process owning the FD need not own the file's permission metadata. A process may legitimately hold a file opened by another process before a credential change.

### 2.1 Open resources are not all regular files

| Resource | Typical representation | Interpretation |
|---|---|---|
| Regular file | REG, numeric FD | Log, checkpoint, dataset or ordinary data file |
| Directory | DIR, numeric FD or cwd/rtd | Open directory or working/root directory reference |
| Pipe/FIFO | FIFO or PIPE | Communication endpoint, not a retained regular disk file by default |
| TCP/UDP socket | IPv4/IPv6 | Network endpoint; not a normal data-file size |
| UNIX socket | unix | Local IPC endpoint, possibly named |
| Device | CHR/BLK | Character or block special file; never read arbitrary device handles here |
| Mapping/library | mem, txt, DEL and related labels | Mapping or executable reference, not necessarily a numeric FD |
| Anonymous kernel object | a_inode or anon_inode | Event notification or other kernel facility |

These labels vary by OS and implementation. A path-like NAME does not make a socket a regular file. Mapping references can retain an unlinked file after the opening FD has closed. A process's open-file list is broader than a count of numeric descriptors. Use Lesson 19 for precise descriptor inventories.

## 3. How lsof obtains evidence

On Linux the utility collects process and kernel-interface information, including procfs references and filesystem metadata, to associate processes with objects. It formats the results in rows or a field-oriented output. It is a point-in-time investigation, not a syscall trace or an I/O-rate meter. A short-lived FD may vanish between enumeration and metadata collection; process exits, namespace visibility and permissions can make the listing incomplete. A matching row says a reference was observed, not that bytes were read/written in the last second.

```text
PID selection + access boundary
          |
          v
procfs process references / filesystem metadata / socket metadata
          |
          v
lsof selection + formatting --> identity, descriptor, type, name, link count
          |
          v
correlate with workload, filesystem scope, I/O and progress evidence
```

The tool can perform lookups and traversal; it can be expensive or block on unhealthy remote filesystems. Avoid recursive scans and unbounded repeat mode. A bounded timeout reduces ordinary hangs but cannot guarantee instant interruption of an uninterruptible kernel operation. Prefer healthy local disposable lab storage and stop on trouble. Do not interpret inability to finish as proof of a disk failure.

## 4. Command syntax and safe selection

Check `command -v lsof` and local `man lsof` before running the practical. Availability may require a distribution package; do not install it or change system policy in a restricted environment. The fallback is mandatory if unavailable. Use numeric PID already verified through Lesson 04. In a dedicated authorized shell, `$$` refers to that Bash process; in a Bash subshell it may still refer to the original shell, so this lesson uses a standalone script.

| Option | Meaning | Scope consideration |
|---|---|---|
| `-p PID` | Select process ID | PID can be reused; confirm identity and authorization |
| `-a` | Intersect selection criteria | Essential when combining process and file selectors |
| `-d 9` | Select descriptor 9 | Combine with exact PID; FD numbers are not global |
| `+L` | Show link counts where supported | No count for many nonregular objects |
| `+L1` | Select available link counts below 1 | Not a string search for deleted names |
| `-n` | Disable host-name resolution | Avoid extra resolution work |
| `-P` | Disable port-name resolution | Show numeric port rather than service name |
| `-i` | Internet network files | Combine with exact owned PID if authorized; no network exercise needed |
| `-U` | UNIX-domain sockets | Same privacy restrictions |
| `-F` | Field-oriented output | Inspect version's documented fields and delimiters |

Selection requests are normally combined by OR; adding `-a` makes the applicable selections AND. Exclusion and option-specific behavior can differ, so use only the simple positive selectors below. Bare `lsof` and bare `lsof +L1` may enumerate unrelated processes: do not execute them. `+D` traverses a directory tree and is potentially costly; not part of the lab.

The following are command patterns, not a standalone script. Execute only in the admitted lab and substitute a verified owned PID. The guided script later uses its own PID and a known descriptor, with a timeout.

```text
lsof -nP -p "$pid"                 # owned process only, if authorized
lsof -nP -a -p "$pid" -d 9           # exact owned descriptor
lsof -nP -a -p "$pid" +L1            # owned unlinked references
lsof -nP -a -p "$pid" -d 9 +L1       # intersection of all three conditions
lsof -nP -a -p "$pid" -i             # only owned Internet sockets
```

Exit status, stderr, selected rows and visibility must be evaluated together. A nonzero status can indicate no match or an error; an empty or partial listing is not proof of no retained files. Never turn a missing result into zero retained bytes. Do not suppress diagnostic warnings simply to obtain a clean report. Raw rows can reveal credentials in paths, dataset names, customer details and endpoints. Restrict inspection and redact output before sharing. Prefer field-oriented output for automation rather than splitting on arbitrary whitespace in NAME.

## 5. Reading the output

ILLUSTRATIVE formatted excerpt (invented PID, device and inode; not captured from a command):

```text
COMMAND PID  USER FD   TYPE DEVICE SIZE/OFF NLINK NODE NAME
bash    4100 lab  cwd  DIR  8,1    4096       2    500 /lab
bash    4100 lab  9r   REG  8,1       8       0    501 /lab/owned-open.txt (deleted)
```

`COMMAND` is the process name, possibly truncated. `PID` is the process identifier in the visible namespace. `USER` on Linux commonly reflects ownership of the process procfs directory and may not match every process credential; it is not the inode owner. `FD` combines number/name and optional mode/lock indicators. For example `9r` is descriptor 9 open for reading; `4w` is write-only; `5u` means read/write. Additional characters may describe locks; they are not permission bits. `cwd`, `rtd`, `txt`, `mem` and `DEL` are special references rather than usable descriptor numbers. `NOFD` indicates a visibility problem. `TYPE` describes object class. `DEVICE` and `NODE` help identify an object; use device plus inode, not inode alone. `SIZE/OFF` is context-dependent size or offset, not necessarily allocated bytes; sockets and pipes require their own interpretation. `NLINK` appears with relevant link-count options and support. `NAME` describes a path or endpoint as visible to the collector; it may be stale or annotated.

In this example row 2 is a candidate retained object: regular file, link count zero, read handle, visible deletion annotation. The small file size does not tell us exact physical allocation, remaining holder count or the actual effect on `df`. The directory row must not be added as another deleted regular file.

## 6. Unlink, close and storage release

`unlink()` removes a directory entry. A successful unlink of the last hard link brings the link count to zero. If a live reference remains, the object stays usable through that reference. Closing one descriptor removes that reference, not necessarily every other one. Fork inheritance, duplication, mappings and other kernel references can extend object lifetime. When the last link and relevant reference are gone, the ordinary local filesystem can reclaim the object's storage. Journaling, delayed allocation/release, snapshots, shared extents, quotas and other layers can change the externally visible space accounting. No guarantee of an immediate exact free-space increase follows from closing one FD.

```text
State A: pathname exists, nlink=1, FD open
                  | unlink owned fixture
State B: pathname absent, nlink=0, FD still open
                  | read through existing FD (not reopen by name)
State C: same inode, contents still accessible
                  | close FD; ensure no other references
State D: name remains absent; own descriptor gone
         space becomes eligible for reclaim, exact timing unknown
```

If a process keeps writing a deleted log, the nameless object can grow until its references are released. Creating a new file at the old path does not redirect an existing FD: it refers to the old object. Log rotation often requires the writer to reopen its log using an approved application-specific protocol. Rename alone is not reopen. Some network filesystems retain a temporary name (for example NFS silly rename), so the expected local Linux `(deleted)` annotation or zero link count may differ. Don't force the lab on unsupported storage.

## 7. Why df and du may disagree

`df` reports filesystem-level capacity and free/available blocks for a selected filesystem. `du` walks names reachable under selected directories and estimates allocated space for those objects. GNU `du --apparent-size` instead considers logical file size. `du` is not a census of every allocated block on the filesystem. `df` and `du` can disagree because they use different measurement boundaries: unlinked open files, inaccessible directories, excluded mountpoints, reserved blocks, filesystem metadata, snapshots, copy-on-write sharing, concurrent writes, sparse files and differences in units or hard-link handling. Inode exhaustion is a separate issue (`df -i`).

In the private lab only, `df -B1 -- .`, `du -s -x -B1 -- .` and `du -s -x --apparent-size -B1 -- .` report byte-scaled values for their different scopes. `-x` stays on one filesystem during traversal; the selected directory is only part of that filesystem. `df` is not scoped to that directory. Don't subtract a tiny directory's `du` from entire filesystem `df` and call the result a leak. Avoid recursive directory scanning on production without approval.

### 7.1 Worked calculations (ILLUSTRATIVE)

**Example 1 — matched broad scope.** A fully authorized assessment estimates 80 GiB filesystem used and 70 GiB reachable allocation across a comparable filesystem scope. Difference = 80 − 70 = 10 GiB. In bytes that is 10 × 1,073,741,824 = 10,737,418,240 B. This is a discrepancy to explain, not verified deleted-file storage.

**Example 2 — deduplication.** Three rows show the same device/inode with a reported logical size of 2 GiB; they represent three references to one file. The logical size counted once is 2 GiB, not 6 GiB. A second inode has 1 GiB logical size: combined unique logical size is 3 GiB. If the first object's allocation is 1,048,576 blocks of 512 B and the second's is 524,288 blocks, allocated estimate = (1,048,576 + 524,288) × 512 = 805,306,368 B = 768 MiB = 0.75 GiB. This estimate need not equal reclaimable capacity when extents are shared. `stat %b` and `%B` give block count and its unit; `%s` is logical length. Never assume the filesystem I/O block size is the reporting block unit.

**Example 3 — headroom.** A 100 GiB filesystem has 8 GiB available. If confirmed available space increases by 3 GiB after a controlled recovery, it reaches 11 GiB: 3 GiB / 8 GiB × 100 = 37.5% relative increase, or 3 percentage points of the stated capacity. Only the post-change measurement supports that increase. Do not forecast it from SIZE/OFF alone. Reserved space and other changes may affect the available fraction.

## 8. Visibility, identity and safety requirements

Use a fresh ordinary-user Bash in an authorized, private disposable Linux VM with healthy local writable temporary storage. Confirm free space and a few free inodes before admission; do not attempt to reproduce capacity exhaustion. Require `bash`, GNU `stat`, `readlink`, `mktemp`, `rm`, `rmdir` and optionally `timeout` and `lsof`. The script creates a new private temporary directory under `/tmp`, writes eight bytes to one known file, unlinks only that file and closes only FD 9 opened by itself. No real log, dataset, service or device is changed. A fixed timeout is used for the optional collector. No broad process search, `sudo`, capability grants, kernel settings, forced kill, raw device access, cache dropping or permission bypass. If no authorized lab, analyze the examples on paper and mark execution pending.

Procfs symlinks are permission-checked; same user does not guarantee access (dumpability, ptrace access checks, security policy, procfs mount restrictions). PID namespace affects which processes are visible; mount namespace affects which paths and filesystems appear. A container may have a restricted proc view. File identity and namespace must match the incident. Do not mount host procfs or change security settings to overcome blocked inspection. For real incidents coordinate with authorized process/service owners. Identity can change during inspection; verify again before actions, not just before observation.

## 9. Guided practical — verify unlink versus close

Save the following exact code as `owned-open-lab.sh` in your private lab. Run `bash -n owned-open-lab.sh` and then `bash owned-open-lab.sh --authorized-private-lab` only after admission. No sourcing into a working shell. Without the flag or with root it refuses. The script first ensures FD 9 is unused and never inspects another PID. `stat -L` follows the known own proc descriptor link for metadata only. `readlink` observes its target string; `read` consumes the known synthetic contents from the existing descriptor. The descriptor closure check uses `-L` to check the procfs link itself rather than testing the original filesystem pathname. Cleanup never recursively deletes anything. A separate optional `lsof` attempt occurs only while the fixture is open and unlinked, with all selectors intersected. An unavailable/failed collector is not a failure of the independent unlink demonstration, but leaves the live-tool gate pending.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
if [[ $# != 1 || ${1-} != --authorized-private-lab || $EUID == 0 ]]; then
    printf 'REFUSED: private ordinary-user lab authorization required\n' >&2
    exit 2
fi
for cmd in mktemp stat readlink rm rmdir; do
    command -v "$cmd" >/dev/null || { printf 'BLOCKED: %s missing\n' "$cmd" >&2; exit 3; }
done
[[ -d /proc/$$/fd && ! -L /proc/$$/fd/9 ]] || { printf 'BLOCKED: procfs or FD 9\n' >&2; exit 3; }
umask 077
dir=$(mktemp -d /tmp/owned-open.XXXXXXXX) || exit 4
file=$dir/owned-open.txt
opened=0
cleanup() {
    rc=$?
    trap - EXIT
    if (( opened )); then exec 9<&- || rc=5; fi
    rm -f -- "$file" || rc=5
    if rmdir -- "$dir"; then printf 'cleanup=verified\n'; else rc=5; fi
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
printf 'fixture\n' > "$file" || exit 4
before=$(stat -c '%d:%i %h %s %b %B' -- "$file") || exit 4
read -r identity links size blocks unit <<< "$before"
[[ $links == 1 && $size == 8 ]] || exit 4
exec 9<"$file" || exit 4
opened=1
rm -- "$file" || exit 4
[[ ! -e $file && ! -L $file ]] || exit 4
ref=/proc/$$/fd/9
target=$(readlink -- "$ref") || exit 4
[[ $target == "$file (deleted)" ]] || { printf 'BLOCKED: unexpected unlink representation\n' >&2; exit 4; }
after=$(stat -Lc '%d:%i %h %s %b %B' -- "$ref") || exit 4
read -r identity2 links2 size2 blocks2 unit2 <<< "$after"
[[ $identity2 == "$identity" && $links2 == 0 && $size2 == 8 ]] || exit 4
printf 'before: links=%s size_B=%s blocks=%s block_unit_B=%s\n' "$links" "$size" "$blocks" "$unit"
printf 'after: links=%s size_B=%s blocks=%s block_unit_B=%s\n' "$links2" "$size2" "$blocks2" "$unit2"
printf 'identity=match pathname=absent annotation=deleted\n'
if command -v lsof >/dev/null && command -v timeout >/dev/null; then
    timeout 5s lsof -nP -a -p "$$" -d 9 +L1
    printf 'lsof_status=%s (review row and warnings independently)\n' "$?"
else
    printf 'lsof_status=PENDING (lsof or timeout unavailable)\n'
fi
IFS= read -r payload <&9 || exit 4
[[ $payload == fixture ]] || exit 4
printf 'payload=verified\n'
exec 9<&- || exit 4
opened=0
[[ ! -L $ref && ! -e $file && ! -L $file ]] || exit 4
printf 'descriptor=closed pathname=absent\n'
```

### 9.1 Expected interpretation

ILLUSTRATIVE (not observed): before link count 1, size 8; after link count 0, size 8, identical device/inode, path absent, target annotated `(deleted)`, payload verified, descriptor closed, cleanup verified. Allocated-block values depend on filesystem and write timing. A successful optional `lsof` selection should list the own FD 9 as a regular unlinked object (where supported); inspect the row and diagnostic warnings, not just status. If it does not, record PENDING and the actual error. If the procfs checks fail, stop; don't add privileges. An exit of zero verifies the script's procfs checks, not necessarily the optional collector. The collector could briefly inherit the descriptor; it must return before close, and no persistent child is intentionally created. Unexpected surviving references or unsupported filesystem behavior require separate investigation. This exercise does not prove exact space release; measuring a tiny before/after `df` difference cannot isolate file allocation against other activity.

### 9.2 Optional read-only capacity observation

From an admitted empty private directory, run the three `df`/`du` commands in Section 7 once, capture selected sanitized numbers privately, and record that the scope differs. They are not a test of reclaim. If the filesystem is remote or slow, skip. Use `df -i -- .` for inode availability only. Don't scan the filesystem root. Record versions (`bash --version`, `stat --version`, `df --version`, `du --version`, `lsof -v` if available), UTC timestamp, and environment scope. Never publish raw paths or process endpoints.

## 10. Safe incident investigation and remediation

1. Confirm actual symptom (filesystem available bytes or inode availability, application errors, progress, timestamp and mount namespace). Determine whether capacity, I/O latency or descriptor count is the issue.
2. Reconcile units, device/filesystem scope, permissions and comparable observations. Check that `df` and `du` refer to the intended scope; don't force equality. Use authorized storage inventory and service metadata. Distinguish path absence from inode absence.
3. Identify candidate authorized PID using Lesson 04; confirm owner and start/lifetime context. Limit `lsof` to that process and the relevant resource. Inspect link count, type, device/inode and access mode. Check whether mapping references or inherited workers exist using approved inventory. No broad enumeration for this curriculum.
4. Estimate unique retained allocation from verified metadata; don't add duplicate rows or offsets. Mark unknowns. Correlate `iostat` and `pidstat` only over matched windows; retained capacity does not imply current bandwidth or I/O wait.
5. Propose a service-specific recovery under change control: application-supported log reopen/rotation, close stale handles through normal program behavior, drain work and controlled restart if necessary and explicitly authorized. Do not send a generic HUP: its meaning depends on the application. Ensure checkpointing, data retention, audit obligations, dependencies, rollback and availability requirements. Preserve evidence where appropriate. Do not write/truncate via `/proc/PID/fd/N`, delete arbitrary logs, or kill a process because it appears in `lsof`.
6. After authorized recovery, verify the old object is no longer held within the authorized visible scope; ensure new log/checkpoint handles are correct, the service is healthy, data is preserved, and available capacity is remeasured. If the discrepancy remains, investigate snapshots, reserved space, permissions or shared allocations instead of escalating blindly. Report remaining uncertainty.

## 11. Six diagnostic cases (SIMULATED)

| Case | Evidence | Hypothesis and next checks | Unsafe conclusion to avoid |
|---|---|---|---|
| A: retained log | `df` used 80 GiB, comparable `du` 70 GiB; authorized writer holds zero-link regular file | Verify unique allocated blocks, all authorized holders, log rotation state; plan supported reopen | Restart now; guaranteed 10 GiB recovery |
| B: hard link | Name A removed; name B remains; nlink=1 | File remains reachable; compare device/inode and authorized directory evidence | Treat missing name as unlinked last reference |
| C: duplicated holders | Three FD rows for same device/inode, 2 GiB logical size | Deduplicate; identify inherited handle owners; examine allocation separately | Sum 6 GiB or close an unrelated FD |
| D: active dataset mapping | Worker has mem/DEL row after numeric FD closed | Mapping may retain object; coordinate workload lifetime and mapping release | No numeric FD means no reference |
| E: sparse checkpoint | 20 GiB logical length; 1 GiB allocated estimate | Check sparse/shared extent behavior and available blocks; confirm measurement scope | Claim 20 GiB recoverable |
| F: missing visibility | Container `lsof` empty, host dashboard reports capacity incident | Verify namespace and permissions through authorized owner; check archive/metadata/snapshot explanations | Empty output proves no retained files |

In every case retain at least one competing hypothesis and a next measurement. A verified finding should be narrow: e.g., observed nlink zero for selected inode; a root cause requires evidence tying it to the incident. High capacity use can coexist with idle disk, and high bandwidth can coexist with ample capacity.

## 12. Evidence record and engineering trade-offs

Use a private evidence table: UTC time, measurement window/snapshot, host or namespace alias, filesystem/device alias, PID role and identity check, FD/type/mode, device/inode token, link count, logical size B, blocks and reporting unit, calculated unique allocation, collector version/status, access warnings, path-present flag, payload or application progress, cleanup outcome. Record `OBSERVED` only for actual tests; `DOCUMENTED` for tool semantics; `SIMULATED` for cases; `CALCULATED` for derived metrics; `HYPOTHESIS` for suspected causes; `PENDING/BLOCKED` for unperformed checks. Redact actual paths, usernames, endpoint values, and unnecessary identifiers consistently. A filesystem object may have multiple refs; preserve an anonymized correlation token without exposing raw identifiers.

Operationally, `lsof` is useful when a data pipeline's deleted staging files consume capacity, model-serving logs continue writing to a previous inode, a trainer retains a mapped checkpoint, or network connections remain open. It can also help identify candidates before deeper descriptor management in Lesson 19. The cost is scanning and incomplete visibility; it cannot replace matched I/O rates, application logs or storage metrics. Reopening a log can be lower disruption than a restart, but application semantics and data integrity must govern the choice. Do not increase disk size or descriptor limits just to conceal an unexplained retention problem. Linux procfs behavior is not automatically portable to macOS, BSD, WSL or all containers; local tool versions and security policy govern support.

## 13. Common mistakes and corrections

| Mistake | Correct practice |
|---|---|
| Treating FD as globally unique | Combine PID identity, FD and object identity |
| Combining `-p` with `+L1` without `-a` | Explicitly intersect selections |
| Treating every lsof row as an FD | Separate numeric descriptors from mappings and cwd |
| Reading arbitrary descriptor paths | Only read known fixture through own FD; inspect metadata otherwise |
| Using `(deleted)` alone | Corroborate link count, object type and identity |
| Equating logical length with allocated space | Check block accounting, sparse/shared extents and units |
| Summing multiple references | Deduplicate same device/inode in matched scope |
| Interpreting no match as no incident | Record visibility, status and race limitations |
| Restarting immediately | Use authorized application lifecycle and verify postconditions |

## 14. Independent exercises (no solution lookup first)

1. Draw two filenames, one inode and three descriptors across two processes. Show what changes when one hard link, the last hard link, and each descriptor are removed. Include a surviving mapping.
2. Given an owned PID and FD 9, write an intersection filter for an unlinked file. Explain why OR selection would be dangerous and which flags avoid hostname and port-name lookups.
3. Interpret `cwd DIR`, `7w REG`, `8u IPv4`, `mem REG`, `NOFD`. Which are numeric descriptors? Which could describe a retained regular object? What additional evidence is needed?
4. SIMULATED: filesystem used 60 GiB, comparable reachable allocation 52 GiB. Two rows with one inode have 4 GiB apparent size each, another has 2 GiB. Calculate the discrepancy and deduplicated apparent size. If their allocated counts are 2,097,152 and 1,048,576 at 512 B each, calculate allocated MiB. Explain why none is a guaranteed reclaim amount.
5. Run Section 9 only after admission; show before/after link counts, identity continuity, payload and cleanup. If lsof is absent, distinguish successful procfs verification from pending tool-specific evidence.
6. A 50 GiB filesystem has 4 GiB available. After authorized recovery it has 6 GiB available. Calculate absolute improvement, relative increase and percentage-point change; explain why a 10 GiB logical log size does not contradict this change.
7. Explain how container namespace restrictions, process exit and stale PID could invalidate a conclusion. Write an escalation request with minimal evidence and no privilege-bypass instructions.
8. For case A, design a recovery acceptance checklist including expected new log handle, old-reference verification, service health, data preservation and capacity remeasurement. Include a competing hypothesis and stop condition.

### 14.1 Answer and review guide

1. One removed name leaves nlink 1, last name leaves 0. Existing handles remain usable; all relevant references including mappings must release before ordinary reclaim. 2. `lsof -nP -a -p "$pid" -d 9 +L1`; without intersection unrelated matches may appear. 3. 7w and 8u are numeric; mem can retain mapped files, cwd is a directory reference, NOFD is missing visibility. Verify regular type, link count, identity and allocation. 4. 8 GiB discrepancy; 6 GiB deduplicated apparent size; allocated 3,145,728 × 512 = 1,610,612,736 B = 1,536 MiB. Unknown reclaim. 5. Actual evidence required; expected sequence 1→0, same identity, read verified, FD closed, directory removed. 6. +2 GiB, +50% relative, +4 percentage points of 50 GiB. 7. Confirm authorized scope and identity, ask owner for missing observations. 8. Require approved method, health checks, no unwanted data loss, verified old/new objects, actual remeasurement; if evidence fails or owner approval absent stop and escalate.

## 15. Mastery verification and downstream transition

Pass the conceptual gate by correctly explaining all four object-model layers, FD modes, AND selection, unlink versus close and `df`/`du` boundaries. Pass the calculation gate by independently deriving both allocation and headroom exercises with correct units and deduplication. Pass the safety gate by respecting exact owned PID/FD scope, no elevation, no unrelated modifications and no unsupported recovery promises. Pass the procfs practical gate only with actual identity/link/content/close/cleanup evidence. Pass the lsof-specific gate only with an actual selected row or a documented, correctly interpreted limitation followed by a later verified lab; pending is not completion. Correct any failure and repeat only the admitted exercise. Explain the case A competing hypotheses without AI assistance. Do not mark learner mastery based on author tests.

Next scheduled lesson: `19-proc-pid-fd-and-file-descriptor-exhaustion.md` — descriptor inventories, limits, leaks and exhaustion. Filename 17 hardware inventory follows under SC05; the tree order is intentional. Use local `man lsof`, `man 2 open`, `man 2 unlink`, `man 5 proc_pid_fd`, `man stat`, `man df`, `man du` as operational documentation when available.
