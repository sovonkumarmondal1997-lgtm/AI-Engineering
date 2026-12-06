# Lab 04 — Investigate file descriptor and disk capacity issues in a sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Labs/` · **Scheduled file:** 50/66 · **Laboratory:** 04/08

## 1. Engineering objective and learning outcomes

A data pipeline reports “No space left on device.” An inference server reports “Too many open files.” An operator deletes a log, but the filesystem's available capacity does not appear to increase. These are three different investigation paths. All can cause failed writes, incomplete artifacts or unavailable services; none justifies deleting arbitrary files or raising limits without evidence.

In this laboratory you will build a small, reproducible chain of evidence from filesystem, directory, inode and process views. You will actually open and close one owned descriptor and, in a separate bounded experiment, remove the only directory entry of a tiny synthetic file while retaining its open reference. You will diagnose exhausted resources on supplied simulated data, not by making the machine fail. The objective is not to generate a noticeable `df` change; it is to demonstrate file-reference semantics, correctly attribute the scope of each capacity measurement, and prove cleanup of your own fixture.

On completion you should independently be able to:

- Map a workload path to its mount and record byte and inode headroom.
- Explain the difference between filesystem usage (`df`) and reachable file allocation (`du`), apparent size and allocated size, and capacity versus I/O performance.
- Track an owned descriptor through open, unlink, content read and close, matching device and inode rather than trusting a filename.
- Inspect soft and hard descriptor limits and demonstrate a child-only soft limit without exhausting it.
- Distinguish ENOSPC caused by blocks or inodes, EDQUOT, EMFILE and ENFILE; separate hypotheses from verified causes.
- Plan authorized retention, graceful close/reopen, recovery verification and rollback without losing required data.
- Reconcile evidence, reproduce the experiment with a fresh fixture and document unresolved limitations.

**Suggested study time:** 90–150 minutes (ESTIMATED, excluding environment setup and independent review). No GPU, paid cloud, large data or external network traffic is needed. Do not interpret completing the reading as completing the lab.

### 1.1 Prerequisites and dependencies

| Reference | Reuse in this lab |
|---|---|
| Stage 0 filesystem, storage, virtual memory and process foundations | Directory entry, inode, file allocation, process lifetime, caching |
| Linux stage overview and Module 01 command line | Admission, quoting, redirects, Bash subshells, exit statuses and private workspace |
| Module 02 filesystem/system administration | Mounts, file permissions, storage inventory, quotas, soft/hard limits and backups |
| Module 03 text/data processing | Structured reports, strict parsing and checksum validation |
| [Lesson 15](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Capacity does not measure disk latency or IOPS |
| [Lesson 18](../SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md) | Open file references and unlinked files |
| [Lesson 19](../SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) | Descriptor tables, procfs and limits |
| [Lesson 36](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md) | Capacity and retention diagnosis |
| [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md), [Lab 03](03-process-tree-signals-and-graceful-job-cleanup.md) | Baseline evidence, process ownership and cleanup |
| [Lesson 45](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [Lesson 46](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) | Competing hypotheses, safe recovery and rollback |

Entry check (answer before running): What does a directory entry name? Can two descriptors refer to the same open file description? Why is a filesystem mount not necessarily one physical drive? Which process does `$$` denote in a Bash subshell, and which variable identifies the actual Bash process? What is the difference between `ulimit -Sn` and `ulimit -Hn`? What will you do if a file contains required customer data? Revisit the relevant lesson if you cannot explain any answer. Prior practical admission and safety gates remain binding.

## 2. Environment, tools and admission contract

Use a disposable, owner-authorized local Linux VM, ordinary non-root account, dedicated Bash shell and known local Linux filesystem, with console/recovery available. For this lab prefer a simple ext4 or XFS test filesystem with ordinary unlink semantics and supported inode reporting. No production server, shared server, home-directory sweep, network mount, container host mount, removable device or real log file. WSL and containers can be used for offline analysis; even an apparent Linux path may be on a different filesystem or expose limited procfs. Live execution there requires equivalent admission and validated mount/namespace semantics; this lab does not establish that equivalence. Do not use sudo or relax controls to make the demonstration work.

| Tools | Purpose / compatibility |
|---|---|
| Bash, `id`, `pwd`, `date`, `mktemp`, `mkdir` | Exact identity, private workspace, timestamp; Bash-specific `BASHPID`, `[[ ]]`, `ulimit` and `exec` |
| GNU `df`, `du`, `stat`, `ls`, `readlink` | Scoped filesystem and file/FD observations; options and units must be confirmed locally |
| util-linux `findmnt` | Resolve path to mount; no device probing or mount modifications |
| `free`, `awk`, `grep` | Admission headroom, simple structured checks and limit-row selection |
| `cp`, `cmp`, `cat`, `sha256sum`, `rm`, `rmdir`, `find` | Small known synthetic files, integrity and narrow cleanup |
| `/proc/PID/fd`, `/proc/PID/limits` | Own-process interfaces; may be absent or restricted |
| Optional `lsof`, GNU `timeout` | One bounded, owned-PID query; no broad system scan or repeated query |

Before practical work, record tool identities and installed versions (local `man`, `--help`, `--version` or `lsof -v` where supported). For optional tools use a trusted distribution package only following Module 02's approved package procedure, not automatic installation here. If required tools or procfs are missing, use the offline route. A denied query is not permission to bypass a restriction.

### 2.1 Explicit resource and safety limits

The roadmap's Tier A observation and Tier B owned-file mutation policies apply. The optional `lsof` query is treated conservatively as a restricted observation; use only when already authorized. This is not a Tier D benchmark. Proposed stricter local limits for this lab:

| Item | Limit and rationale |
|---|---|
| Active synthetic payload | Two files with 8-byte contents each plus one small original reference; total payload far below 8 MiB |
| Evidence | At most 8 MiB; one short transcript plus small worksheets; no recursive host logging |
| Filesystem headroom | Strictly more than 64 MiB available and at least 32 free inodes; confirm quota and owner budget independently |
| Descriptor activity | One newly opened experiment FD at a time; use FD 9 only if vacant; synchronous commands may use their own transient descriptors |
| Limit mutation | Only a disposable child Bash's soft NOFILE limit; choose 32 only if inherited soft and hard limits permit it; never raise a limit or lower the hard limit |
| Processes | No asynchronous workload; one foreground activity at a time; no process signaling |
| Optional observation | One `lsof` attempt, 5-second timeout request, no KILL escalation |
| Network/accelerators | None |

Check memory/cgroup headroom, VM responsiveness, local filesystem health, permission, data ownership, and enough quota before any file creation. A numeric `df` value is not an authorization check. Do not run if the mount is unhealthy, busy with other people's data, or if quotas or available inodes are unknown. If any gate fails, stop at that point, record PENDING/BLOCKED and complete the simulated route. The resource budgets are instructional caps, not proof that a given VM can safely run the commands. Stop on unexpected latency, pressure, errors, scope changes, permission denials, unexpected files, missing identity checks or evidence over budget. If a tool becomes stuck, do not start duplicate queries, send arbitrary signals or reboot; use owner-approved recovery and mark cleanup pending. A timeout is a request to terminate, not a guarantee against uninterruptible waits.

**Prohibited:** generating many files to run out of inodes; creating a disk-filling file; exhausting descriptors even in a child for this particular lab; touching `/dev` block devices; altering quotas, kernel tunables or host limits; clearing caches; truncating real open logs via procfs; killing services; recursive deletion of arbitrary paths; actual ENOSPC, EMFILE, ENFILE or OOM induction. The controlled failure conditions in this lab are the missing pathname after unlink and simulated capacity failures only.

## 3. Mental model and measurement contract

```text
Application path --> mount namespace --> filesystem
                                      | directory name --> inode --> data extents
                                      |                      ^
                                      |                      |
Process FD table --> open file description (offset, flags, reference)
    FD 9 ----------------------------------------------^

unlink(name): removes the name; an open reference can remain.
close(9): removes that descriptor; reclamation requires no remaining
          relevant references/links and depends on filesystem accounting.
```

An FD is a process-local integer indexing a descriptor table, not a filename or an inode number. The open file description is a kernel object with offset/status flags. Separate opens can create separate descriptions; duplicates and inherited descriptors can refer to a common description. Closing one FD does not close all other references. Inodes identify filesystem objects within a filesystem; use `(device, inode)` together, not inode alone across mounts. Directory link count and FD count are independent. An unlinked file may still have open references or mappings. A tiny example on a normal local filesystem has one link initially, zero after unlink. Some network filesystems handle open unlink differently; this is why the live path is limited to a known local filesystem. A procfs descriptor link is a live kernel view, not a backup file.

| Observation | Definition and units | Scope and limitation |
|---|---|---|
| `df -Pk .` | Filesystem block totals, used, available, reported percentage; 1024-byte display blocks | Filesystem containing current directory, not the size of that directory; reserves/quota may affect usable space |
| `df -Pi .` | Total, used and free inodes, reported percentage | Filesystem inode accounting; some filesystems dynamically allocate or lack meaningful fixed totals |
| `du -sk .` | Estimated allocated space of reachable objects, summarized in KiB | Current private data directory; does not account for all filesystem metadata, inaccessible paths, deleted-open objects or snapshots outside scope |
| `stat -c '%d %i %h %s %b %B'` | Device, inode, hard links, apparent bytes, allocated blocks, bytes per reported block | One file; allocation estimate may differ from unique physical space on CoW/compressed/sparse filesystem |
| `readlink /proc/PID/fd/9` | Link target string for owned descriptor | Live process and permission scope; suffix `(deleted)` is useful but confirm name absence and link count |
| `stat -L` on the owned FD link | Follow exact FD link for target metadata | Target, not procfs symlink metadata; no other PID or FD is dereferenced |
| `ulimit -Sn`, `ulimit -Hn` | Soft and hard open-file descriptor limits | Process; NOFILE is one greater than highest FD number that can be newly opened; limits inherited by child |
| `/proc/PID/limits` | Kernel-exported limit row | Same verified process; not proof of system-wide capacity |
| `ls /proc/PID/fd` | Names of visible descriptors at observation instant | Counts can race; observer/redirection/inherited descriptors can affect observations; not all entries correspond to regular files |
| `lsof -nP -a -p PID +L1` | Select owned PID AND unlinked open file entries; numeric network display | Optional, may scan internally or be restricted; nonnumeric FD fields and other types may appear; do not count every row as FD |

`df` is not a disk I/O benchmark; it cannot reveal IOPS or latency. A busy device is not necessarily full. A full filesystem may have low I/O activity. Use Lesson 15 and Lab 02 for performance questions. For capacity incidents a timestamped before/after snapshot and identity check are more useful than high-frequency sampling. Collect once per phase, same mount, same data directory, record UTC and command status. Retain observer limitations: `du` traverses directories, `lsof` can be relatively expensive, file creation and evidence writes affect the filesystem's own accounting, and unrelated VM activity can change counters. Do not claim an exact allocation delta from these snapshots.

Evidence labels: OBSERVED only for actually executed, scoped commands with status and timestamp; DOCUMENTED for command semantics; ILLUSTRATIVE for explanatory examples; SIMULATED for invented incident data; CALCULATED for arithmetic using explicit inputs; HYPOTHESIS for untested explanations; VERIFIED FINDING for corroborated, scoped findings with discriminating tests; PENDING/BLOCKED for unavailable verification. RECORDED requires actual provenance, not present for the supplied cases. Missing metrics are never zero. All expected outputs here are ILLUSTRATIVE unless you execute and capture them yourself.

## 4. Guided activity A — baseline and admission

Start in a previously authorized, empty writable local lab root, not `/`, a personal-data directory or an existing source repository. Use an ordinary dedicated Bash session. Execute this read-only block first; `exit` inside the subshell returns to the dedicated shell, without affecting the host configuration.

```bash
(
    set +e
    export LC_ALL=C
    [ "$(id -u)" -ne 0 ] || { echo 'Refusing root lab'; exit 1; }
    for t in df du findmnt free date stat ls readlink awk grep mktemp cp cmp cat sha256sum rm rmdir find mkdir; do
        command -v "$t" >/dev/null || { printf 'Missing %s\n' "$t"; exit 1; }
    done
    date -u +%FT%TZ || exit 1
    pwd -P || exit 1
    findmnt -T . -o TARGET,SOURCE,FSTYPE || exit 1
    df -Pk . || exit 1
    df -Pi . || exit 1
    free -h || exit 1
    printf 'Soft NOFILE: '; ulimit -Sn || exit 1
    printf 'Hard NOFILE: '; ulimit -Hn || exit 1
    grep '^Max open files' "/proc/$BASHPID/limits" || exit 1
)
rc=$?
printf 'Preflight status=%s\n' "$rc"
```

Review before proceeding. `df -P` makes the block output easier to compare; `-k` explicitly chooses 1024-byte display blocks, `-i` requests inodes. The data directory will be newly created, so do not use `du` on the entire original lab root. Record the mount source/type privately and redact before sharing. Read the available column (not total or used). A quota, snapshot, overlay or reserved-space effect can reduce practical headroom. Do not infer that the full `df` total is usable by your account. `free` is a coarse host/guest view; consult the verified cgroup/VM entitlement separately. If a nonzero status or unknown value occurs, do not continue to mutation.

Fill in an admission record (private learner artifact): UTC, environment and owner approval, local mount/type, available KiB, free inodes, applicable quota headroom, memory entitlement/headroom, allowed payload/evidence caps, Bash and utility versions, procfs availability, optional lsof authorization, recovery console availability, and decision GO or BLOCKED with reason. No script can replace this decision. Predict the effect of creating, opening, unlinking and closing a file before viewing the next section.

## 5. Guided activity B — deleted-open file lifecycle

### 5.1 Experimental design

Use a new unique directory and separate `data/` and `evidence/` subdirectories. `data/` contains `small-fixture.txt` (the roadmap's original synthetic content), a reference file `expected.txt`, and a temporary `owned-open.txt` copied from the reference. The reference bytes are exactly `fixture` plus newline (8 bytes), following lesson 18's small example. `evidence/` stores the transcript and checksums; this avoids confusing evidence growth with the `du` scope, although both directories still share filesystem counters. The only deleted data file during the experiment is the temporary copy. No hard link is created. No other process is allowed to access the private directory. The experiment uses the current subshell FD, avoiding stale PID selection. An external command may inherit FD 9 temporarily, so wait for synchronous commands to return before closure; no background process is created.

Phases and discriminating tests:

| Phase | Path expected | FD 9 expected | Evidence |
|---|---|---|---|
| Baseline | Temporary copy absent | Vacant | Scoped df/du, FD link check |
| Created | Present, regular file, link count 1 | Vacant | Device/inode/size/links, exact bytes |
| Opened | Present | Refers to same target | `stat -L`, `readlink` |
| Unlinked | Absent | Same target, zero links | Negative path check, metadata equality, retained content |
| Closed | Absent | Vacant | Negative FD-link check, original hashes unchanged |

A visible `df` free-space increase is not a required output. A successful content comparison after unlink distinguishes this experiment from deletion of the only reference; `df` alone could not distinguish them. No data must be restored from a deleted real file.

### 5.2 Execute the bounded experiment

Run the following block only after activity A and manual admission, in the same approved root. Use a dedicated ordinary-user Bash shell, not a shell that controls important jobs. All filenames below are fixed inside the new private directory. Check your terminal's current directory first. The code intentionally stops on a failed required operation, records the command status, leaves the private evidence directory for inspection and closes the tracked FD on exit. The script does not delete evidence automatically. A failed or interrupted run can leave a tiny named file; cleanup is handled explicitly in §10, never by a broad recursive deletion.

```bash
(
    set +e
    export LC_ALL=C
    umask 077
    [ "$(id -u)" -ne 0 ] || exit 1
    # Manual admission is mandatory; reject an unknown/unsupported mount.
    fs_type=$(findmnt -n -T . -o FSTYPE) || exit 1
    case "$fs_type" in ext4|xfs) ;; *) echo 'Unsupported live lab filesystem'; exit 1;; esac
    # GNU df -P layout, exactly one single-token filesystem/target row.
    blocks=$(df -Pk .) || exit 1
    inodes=$(df -Pi .) || exit 1
    printf '%s\n' "$blocks" | awk 'NR==2 && NF==6 && $4~/^[0-9]+$/ && $4>65536 {ok=1} END{exit !(NR==2&&ok)}' || exit 1
    printf '%s\n' "$inodes" | awk 'NR==2 && NF==6 && $4~/^[0-9]+$/ && $4>=32 {ok=1} END{exit !(NR==2&&ok)}' || exit 1
    lab=$(mktemp -d "$PWD/linux05-lab04.XXXXXXXX") || exit 1
    printf 'Private lab path (retain privately): %s\n' "$lab"
    mkdir -- "$lab/data" "$lab/evidence" || exit 1
    exec > "$lab/evidence/lifecycle.txt" 2>&1 || exit 1
    cd -- "$lab/data" || exit 1
    owner=$BASHPID
    fdpath="/proc/$owner/fd/9"
    opened=0
    finish() {
        rc=$?
        trap - EXIT INT TERM
        if (( opened )); then
            exec 9<&- || rc=1
        fi
        printf 'lifecycle_exit=%s\n' "$rc"
        exit "$rc"
    }
    trap finish EXIT
    trap 'exit 130' INT
    trap 'exit 143' TERM
    run() {
        date -u +%FT%TZ || return 1
        printf 'cmd='; printf '%q ' "$@"; printf '\n'
        "$@"
        local status=$?
        printf 'status=%s\n' "$status"
        return "$status"
    }
    snapshot() {
        printf '\nphase=%s\n' "$1"
        run df -Pk . && run df -Pi . && run du -sk .
    }
    [[ -d "/proc/$owner/fd" && -r "/proc/$owner/fd" && -r "/proc/$owner/limits" && -x "/proc/$owner/fd" ]] || exit 1
    [[ ! -L "$fdpath" && ! -e "$fdpath" ]] || { echo 'FD 9 occupied'; exit 1; }
    run findmnt -T . -o TARGET,SOURCE,FSTYPE || exit 1
    snapshot empty || exit 1
    # Fresh directory, noclobber to guard named creation.
    (set -C; printf 'synthetic performance fixture\n' > small-fixture.txt && printf 'fixture\n' > expected.txt) || exit 1
    sha256sum small-fixture.txt expected.txt > "$lab/evidence/inputs.sha256" || exit 1
    [[ ! -e owned-open.txt && ! -L owned-open.txt ]] || exit 1
    run cp -- expected.txt owned-open.txt || exit 1
    [[ -f owned-open.txt && ! -L owned-open.txt ]] || exit 1
    identity=$(stat -c '%d:%i' -- owned-open.txt) || exit 1
    links=$(stat -c '%h' -- owned-open.txt) || exit 1
    [[ "$links" == 1 ]] || exit 1
    run stat -c 'device=%d inode=%i links=%h bytes=%s blocks=%b block_unit=%B' -- owned-open.txt || exit 1
    run cmp -s -- expected.txt owned-open.txt || exit 1
    snapshot created || exit 1
    # FD 9 refers to this Bash process, not an unrelated PID.
    [[ ! -L "$fdpath" && ! -e "$fdpath" ]] || exit 1
    exec 9<owned-open.txt || exit 1
    opened=1
    opened_id=$(stat -Lc '%d:%i' -- "$fdpath") || exit 1
    [[ "$opened_id" == "$identity" ]] || exit 1
    run readlink -- "$fdpath" || exit 1
    snapshot opened || exit 1
    # Unlink the exact synthetic copy only; the reference remains named.
    [[ -f owned-open.txt && ! -L owned-open.txt ]] || exit 1
    [[ "$(stat -c '%d:%i' -- owned-open.txt)" == "$identity" ]] || exit 1
    run rm -- owned-open.txt || exit 1
    [[ ! -e owned-open.txt && ! -L owned-open.txt ]] || exit 1
    printf 'name_absent=yes\n'
    run readlink -- "$fdpath" || exit 1
    run stat -Lc 'device=%d inode=%i links=%h bytes=%s blocks=%b block_unit=%B' -- "$fdpath" || exit 1
    [[ "$(stat -Lc '%d:%i' -- "$fdpath")" == "$identity" ]] || exit 1
    [[ "$(stat -Lc '%h' -- "$fdpath")" == 0 ]] || exit 1
    # Optional query: only if owner explicitly approved it beforehand.
    # Set LAB04_LSOF_APPROVED=yes in this dedicated shell only after approval.
    if [[ ${LAB04_LSOF_APPROVED:-no} == yes ]]; then
        if command -v lsof >/dev/null && command -v timeout >/dev/null; then
            run timeout 5s lsof -nP -a -p "$owner" +L1
            status=$?
            printf 'optional_lsof_status=%s\n' "$status"
            if (( status != 0 )); then echo 'Optional lsof incomplete; inspect, do not retry'; exit 1; fi
            # A zero status is not proof of the intended row; review later.
        else
            echo 'lsof/timeout unavailable: optional live competency PENDING'
        fi
    else
        echo 'lsof not admitted: optional live competency PENDING'
    fi
    # Read exact bytes from the open descriptor through stdin, not the path.
    run cmp -s -- expected.txt - <&9 || exit 1
    printf 'retained_content_matches=yes\n'
    snapshot unlinked_open || exit 1
    exec 9<&- || exit 1
    opened=0
    [[ ! -L "$fdpath" && ! -e "$fdpath" ]] || exit 1
    [[ ! -e owned-open.txt && ! -L owned-open.txt ]] || exit 1
    printf 'fd_closed=yes name_absent=yes\n'
    snapshot closed || exit 1
    run sha256sum --strict -c "$lab/evidence/inputs.sha256" || exit 1
    printf 'Lifecycle checks complete; inspect evidence before acceptance\n'
)
rc=$?
printf 'Lifecycle status=%s\n' "$rc"
```

Read the code before running it. `run` prints a command and its exit status; critical commands either succeed or stop the experiment. Some Bash assertions and assignments are checked directly rather than logged through `run`; a failed assertion means nonzero lifecycle status, not a specific Linux errno. `timeout` normally sends TERM at the specified duration; status 124 indicates a reported timeout, 125 a timeout utility failure. No `--kill-after` is used. The `cmp` call uses stdin redirected from the open FD and compares bytes, including the newline; a successful comparison is stronger than printing visually similar text. Bash's subshell has its own `BASHPID`; using `$$` here could select the outer shell. The trap closes the tracked FD on ordinary exit and attempts to preserve the status. A crash or abrupt VM shutdown can prevent trap execution; retain the recovery plan. FD closure is explicitly checked before normal exit; on error the result is not a verified finding.

The `df` guard is deliberately narrow: one common GNU layout with a single-token source and target. If it rejects a different output format, stop; do not bypass it. This guard does not prove quotas or actual filesystem health. The small number of expected command outputs is far below the evidence budget in an admitted VM; monitor the transcript size and stop if unexpected output or delay occurs. Optional `lsof` is a scoped selection, not a guarantee that implementation internals never inspect wider kernel data. Its output may contain sensitive paths or names, so never publish the raw output. `-nP` avoids network name/service lookup, `-a` combines filters, `-p` limits reported PID, `+L1` selects link count below one where available. Review the target FD (e.g. `9r`), device/inode, link count and name; do not confuse `cwd`, `txt`, `mem` entries with numeric descriptors. A zero status alone does not establish an exact match. If no matching row, timeout, permission error or unsupported output, mark the optional objective pending and inspect the transcript. Do not repeat it to force success.

### 5.3 Read and verify the results

Use the private printed directory path from activity B, verified against your actual workspace. In the same dedicated shell, navigate to that exact directory manually using a safely quoted path; never substitute an untrusted path. Check `pwd -P`, `ls -ld -- data evidence`, and `ls -l -- data` before reading. Do not use a wildcard or a stale path from a previous run. Read the short private transcript and its final `lifecycle_exit` value. Record UTC, process identity (sanitize for sharing), device/inode and selected command statuses. Compare the initial metadata with both `stat -L` observations.

**Illustrative output (not observed):**

```text
phase=created
 device=2049 inode=87012 links=1 bytes=8 blocks=8 block_unit=512
phase=unlinked_open
 name_absent=yes
 /private/example/data/owned-open.txt (deleted)
 device=2049 inode=87012 links=0 bytes=8 blocks=8 block_unit=512
 retained_content_matches=yes
phase=closed
 fd_closed=yes name_absent=yes
 small-fixture.txt: OK
 expected.txt: OK
 lifecycle_exit=0
```

The values 2049, 87012 and 8 allocated blocks are illustrative only. On an ordinary local filesystem, the required invariant is equality of device/inode across the two views, zero links after unlink, byte comparison success, absence of the exact name, closure of the exact FD and unchanged original input hashes. Allocation can be zero or another value due to inline data, filesystem allocation, delayed writeback or compression; never require 4096 allocated bytes. A different suffix on `readlink` is not by itself a failure if the actual target semantics and metadata are verified. A missing descriptor after the process exits is not enough to prove it closed at the expected point, so retain the in-process closure evidence. No claim of physically reclaimed bytes follows from these tests.

## 6. Guided activity C — child-only descriptor limit and open/close

This separate experiment uses the already-created private data directory from a successful activity B. Before running, manually verify that `pwd -P` identifies the correct `data/` directory, that `small-fixture.txt` and `expected.txt` are the expected regular files (not links), and that the hashes in `../evidence/inputs.sha256` match. Recheck admission. The outer Bash's current soft/hard limits must not change. Only a child Bash sets a soft limit of 32; if the inherited soft or hard is below 32, or unknown, skip the child-limit change and mark it pending. If it is already 32, record that the limit was retained rather than reduced. Do not open extra descriptors to approach the cap. Use one FD and close it. If inherited descriptor occupancy is unexpected, stop. A per-process limit is not a guarantee of how many subsequent operations can succeed: descriptors may already be allocated, descriptor numbers can have gaps and other operations may require more than one.

```bash
# Run only in the confirmed private data directory in ordinary-user Bash.
(
    set +e
    export LC_ALL=C
    [ "$(id -u)" -ne 0 ] || exit 1
    [[ -f small-fixture.txt && ! -L small-fixture.txt && -f ../evidence/inputs.sha256 ]] || exit 1
    sha256sum --strict -c ../evidence/inputs.sha256 || exit 1
    before_soft=$(ulimit -Sn) || exit 1
    before_hard=$(ulimit -Hn) || exit 1
    printf 'Outer control soft=%s hard=%s\n' "$before_soft" "$before_hard"
    (
        set +e
        date -u +%FT%TZ || exit 1
        s=$(ulimit -Sn) || exit 1
        h=$(ulimit -Hn) || exit 1
        permits32() { [[ "$1" == unlimited ]] || [[ "$1" =~ ^[0-9]+$ && "$1" -ge 32 ]]; }
        permits32 "$s" && permits32 "$h" || { echo 'Limit gate blocked'; exit 1; }
        pid=$BASHPID
        fdpath="/proc/$pid/fd/9"
        [[ -r "/proc/$pid/limits" && -r "/proc/$pid/fd" && -x "/proc/$pid/fd" ]] || exit 1
        [[ ! -L "$fdpath" && ! -e "$fdpath" ]] || exit 1
        # Snapshot numbers only, not other descriptor targets.
        ls -1 -- "/proc/$pid/fd" || exit 1
        # Stop if a high inherited number or crowded table is visible.
        for f in /proc/"$pid"/fd/*; do
            n=${f##*/}
            [[ "$n" =~ ^[0-9]+$ && "$n" -lt 16 ]] || exit 1
        done
        printf 'Child before: '; grep '^Max open files' "/proc/$pid/limits" || exit 1
        ulimit -Sn 32 || exit 1
        [[ "$(ulimit -Sn)" == 32 && "$(ulimit -Hn)" == "$h" ]] || exit 1
        printf 'Child after: '; grep '^Max open files' "/proc/$pid/limits" || exit 1
        exec 9<small-fixture.txt || exit 1
        [[ -L "$fdpath" ]] || exit 1
        readlink -- "$fdpath" || exit 1
        cmp -s -- small-fixture.txt - <&9 || exit 1
        printf 'Open descriptor content verified\n'
        exec 9<&- || exit 1
        [[ ! -L "$fdpath" && ! -e "$fdpath" ]] || exit 1
        printf 'Child FD 9 closed\n'
        ls -1 -- "/proc/$pid/fd" || exit 1
    )
    child_rc=$?
    printf 'Child status=%s\n' "$child_rc"
    after_soft=$(ulimit -Sn) || exit 1
    after_hard=$(ulimit -Hn) || exit 1
    printf 'Outer control after soft=%s hard=%s\n' "$after_soft" "$after_hard"
    [[ "$before_soft" == "$after_soft" && "$before_hard" == "$after_hard" ]] || exit 1
    sha256sum --strict -c ../evidence/inputs.sha256 || exit 1
    (( child_rc == 0 )) || exit 1
    echo 'Child-only limit and descriptor closure checks complete'
)
rc=$?
printf 'Limit experiment status=%s\n' "$rc"
```

Capture the short terminal transcript manually to your private evidence record (or rerun only during the independent fresh replay, not to manufacture a success). The outer control is itself a subshell of your dedicated interactive shell; the inner child alone changes its soft limit. Record the interactive shell's `ulimit -Sn` and `ulimit -Hn` before and after the block as an additional independent check. The child inherits limits, and exits before the outer control continues; no limit restoration on the parent is necessary. An early error closes child descriptors through process exit, but the explicit closure competency is not verified unless the positive in-process check ran. `ls` is not a transactional count; the targeted link check is the stronger observation. If the inherited limits are unsuitable, do not raise them to run this exercise. No EMFILE error is expected or required.

Illustrative outcome: parent soft=1024 hard=4096; child before 1024/4096, after 32/4096, FD 9 visible then absent, parent after 1024/4096. These are example values only; installed defaults vary. Do not claim the parent had a particular limit from the example.

## 7. Guided activity D — simulated resource failures and calculations

These small datasets are invented for analytical practice. The roadmap requires separate byte-full, inode-full and EMFILE branches, including snapshot, quota and reserve alternatives. No live incident is induced.

### 7.1 Case A: filesystem byte exhaustion

SIMULATED: application checkpoint write returns ENOSPC; verified target mount has total 1,000,000 KiB, used 1,000,000 KiB, available 0 KiB, 5,000 free inodes. In a simplified no-reserve accounting model, used fraction = 1,000,000 / 1,000,000 × 100 = 100%. A required 64 MiB checkpoint needs 64 × 1024 = 65,536 KiB of payload alone, plus temporary/metadata overhead. Under these inputs it cannot be admitted. Existing valid checkpoints may still be readable; a failed write could leave a partial file. Check the write error and exact target mount, quota, staging directory and retention policy; verify an independent successful integrity check after an approved correction. Alternative: underlying storage errors or another full mount also prevent writes; these numbers alone do not establish the cause of every failure. Do not delete the last known-good model artifact.

### 7.2 Case B: inode exhaustion

SIMULATED: many tiny data-preprocessing outputs; target filesystem reports 100,000 total inodes, 100,000 used, 0 free, with 8,192,000 KiB available. Inode usage = 100,000/100,000 × 100 = 100%. Free bytes = 8,192,000/1024 = 8,000 MiB. On this hypothetical fixed-inode filesystem a new regular file may fail with ENOSPC despite plenty of bytes; existing file writes have different allocation requirements. Distinguish from a per-user file-count quota. Check same mount `df -Pi` and known private file inventory, plus authorized quota policy. Do not create more files to confirm. Propose packaging small files into a different validated format only in a future data-engineering task; here discuss retention and owner-approved movement/cleanup.

### 7.3 Case C: process descriptor exhaustion

SIMULATED: inference worker logs EMFILE at `open` while both byte and inode headroom are healthy. Its soft limit is 64 and descriptor snapshot shows 60 numeric entries. Simple count ratio = 60/64 × 100 = 93.75%; count difference = 4, not a guarantee of four more successful opens. The sample is after the failure and may have missed transient descriptors. Confirm PID/namespace, errno, soft limit, time-correlated descriptor trend and workload demand. If 48, 54, 60 descriptors are sampled at 0, 30 and 60 seconds of the same workload, net growth = (60 − 48)/60 = 0.2 descriptors/s. This is not a verified leak or an accurate time-to-failure forecast: legitimate connection pools, caching, concurrent requests and observation races may explain growth. The appropriate fix might be proper closure/reuse, bounded concurrency or verified limit planning, not an arbitrary larger limit. ENFILE instead indicates a system-wide open-file-table limit and requires authorized operator escalation; a per-process increase will not solve it. Do not inspect other users' descriptors.

### 7.4 Case D: deleted-open log and divergent accounting

SIMULATED: `df` reports 18 GiB used on a 20 GiB filesystem; a complete authorized same-filesystem directory inventory reports 11 GiB allocated. Difference = 7 GiB, not proof that 7 GiB is a deleted log. An owned `lsof` observation identifies one zero-link regular file with apparent size 6 GiB; its `stat` reports 8,388,608 allocated blocks of 512 bytes = 4,294,967,296 B = 4 GiB of reported allocation. The remaining discrepancy is not resolved by subtracting apparent size. Check inode/device, links, process ownership, and possible duplicated references, snapshot/shared extents, filesystem metadata, inaccessible directories, reserved capacity, mount boundaries and accounting timing. If the log is no longer needed after retention validation, an owner-approved supported log reopen or orderly close may release references. A restart is not always necessary and must not be performed here. Verify new log writes, data retention, relevant descriptor closure, and actual filesystem availability after the operation; never truncate an arbitrary `/proc/PID/fd/N` target.

### 7.5 Case E: quota, reserve or wrong mount

SIMULATED: filesystem available = 12 GiB, user quota allowance remaining = 100 MiB, next artifact needs 200 MiB. Quota shortfall = 100 MiB before overhead. EDQUOT is consistent with the quota restriction. ENOSPC alone may also occur under filesystem/metadata restrictions depending on the operation. Inspect the exact path of the failed temporary and final writes, owner-approved quota evidence and filesystem policy. A root user's free-block view is not a guarantee of ordinary-user allocation. A different mount could have zero headroom even though the initial `df` was healthy. Snapshot retention or CoW allocation may mean deleting a current name does not release physical blocks. Do not change quota or reserved-block settings. Escalate to the storage owner with the verified mount, errno, size and authorization details.

### 7.6 Additional worked arithmetic and trade-offs

In the illustrative lifecycle record, allocated bytes = 8 × 512 = 4096 B = 4 KiB, while apparent size is 8 B. Ratio 4096/8 = 512× is an allocation example for one tiny object, not actual filesystem overhead for every file. If two names reference one inode, counting each name as a separate allocated file can double-count; if two processes hold the same file, adding apparent sizes of all lsof rows can also double-count. `du` default handling of hard links and filesystem-specific shared storage must be considered.

A hypothetical log grows from 500 MiB to 620 MiB across 10 minutes. Growth = 120 MiB/10 = 12 MiB/min. If a verified 600 MiB usable headroom remained and the rate stayed constant with no cleanup/other writes, estimated time to exhaustion = 600/12 = 50 minutes. This is an ESTIMATE, not a safe operating deadline. Reserve and incident response need margin; rate and headroom may change. If illustrative storage pricing were ₹3 per GiB-month, retaining an unnecessary 20 GiB for a month would cost ₹60 before any request or backup charges. These are assumed values, not market pricing. Reducing retained bytes may lower cost but only if retention and recoverability requirements still hold; changing file layout or increasing capacity can also shift CPU, memory or I/O demand. No purchases required.

## 8. Evidence worksheet, offline route and diagnostic procedure

### 8.1 Guided evidence matrix

Fill one row per phase/diagnostic check. Mark the actual evidence type and outcome, not a predicted value. Use UTC, tool versions, mount alias, scope, units, sample counts and statuses. The following is a blank learner worksheet (not an execution record).

| Phase | UTC | Label | Mount alias / process alias | df available KiB | free inodes | du KiB | device/inode alias | link count | FD present? | command status / source | Interpretation / uncertainty |
|---|---|---|---|---|---|---|---|---|---|---|---|
| empty | | | | | | | | | | | |
| created | | | | | | | | | | | |
| opened | | | | | | | | | | | |
| unlinked_open | | | | | | | | | | | |
| closed | | | | | | | | | | | |

Record `N/A` for genuinely inapplicable metrics (e.g. inode identity before creation), and PENDING/BLOCKED with a reason if expected measurement is missing. Do not fill unavailable values with zero. Record optional `lsof` separately; if unavailable, compare procfs observations and mark live lsof competency pending. For the limit exercise record outer soft/hard before/after, child before/after, exact FD link presence/absence and child status. If you only did offline analysis, use SIMULATED labels and leave live evidence pending. A correct worksheet cannot promote synthetic examples into observed data.

### 8.2 Offline lifecycle fixture (SIMULATED)

Use this if execution is denied or tools are unavailable, or to check interpretation independently. The following TSV uses four phases, with a fixed synthetic inode identity and separate file-name and FD visibility. `-` represents not applicable, not zero. The rows do not claim any filesystem-capacity delta.

```text
phase	name	fd	identity	links	content_match
created	present	absent	2049:87012	1	yes
opened	present	present	2049:87012	1	yes
unlinked_open	absent	present	2049:87012	0	yes
closed	absent	absent	-	-	-
```

The displayed `\t` separators mean actual tab characters if you transcribe to a TSV. Explain how the unlinked-open row supports retained reference, and why the closed row does not prove physical capacity release. Explain which live evidence is absent. Use simulated cases A–E to populate a diagnostic matrix with columns `symptom`, `scope`, `evidence`, `hypothesis`, `alternative`, `discriminating test`, `authorization`, `recovery verification`, `remaining uncertainty`.

### 8.3 Optional offline worksheet validator

This small AWK predicate checks the structural invariants of the simulated four-phase TSV, not actual machine state. For a real report, keep a separate raw evidence chain. Save only the following program in a fresh private file `validate-lifecycle.awk` after admission; if offline without a Linux lab, read the logic or use a text-only worksheet. Run `awk -f validate-lifecycle.awk lifecycle.tsv` on the manually transcribed tiny fixture (maximum 1 KiB). Nonzero means invalid schema/invariant, not a system incident. Use exactly six tab-separated fields, not spaces. No parsing of arbitrary procfs or real log output is performed.

```awk
BEGIN { FS="\t"; valid=1 }
NR==1 {
    if ($0!="phase\tname\tfd\tidentity\tlinks\tcontent_match") valid=0
    next
}
{
    if (NF!=6) { valid=0; next }
    if (NR==2) {
        id=$4
        if ($1!="created" || $2!="present" || $3!="absent" ||
            id!~/^[0-9]+:[0-9]+$/ || $5!="1" || $6!="yes") valid=0
    } else if (NR==3) {
        if ($1!="opened" || $2!="present" || $3!="present" ||
            $4!=id || $5!="1" || $6!="yes") valid=0
    } else if (NR==4) {
        if ($1!="unlinked_open" || $2!="absent" || $3!="present" ||
            $4!=id || $5!="0" || $6!="yes") valid=0
    } else if (NR==5) {
        if ($1!="closed" || $2!="absent" || $3!="absent" ||
            $4!="-" || $5!="-" || $6!="-") valid=0
    } else valid=0
}
END {
    if (NR!=5 || !valid) { print "INVALID" > "/dev/stderr"; exit 1 }
    print "VALID: lifecycle worksheet shape and invariants"
}
```

Test one valid file and one deliberately modified copy (wrong identity or missing row). The validator requires the modeled lifecycle; it rejects incomplete data, which should be retained as evidence and marked pending rather than edited into a passing row. It does not validate timestamps, authorization, actual filesystem behavior, evidence provenance or a real system's recovery. The actual lab acceptance requires raw evidence and independent review, not this output alone. If no AWK tool, manually check row count, column count, exact phase ordering, consistent identity, and closure state. Do not claim actual observation from validator output.

### 8.4 Diagnostic decision tree

```text
Failure while creating/opening/writing a file
  |-- Identify exact errno + workload path + process + timestamp
  |-- ENOSPC? --> correct mount df blocks and inodes
  |                |-- bytes low --> retention/size/metadata hypothesis
  |                |-- inodes low --> small-file/metadata hypothesis
  |                '-- both healthy --> quota, different mount, storage layer,
  |                                     snapshots/reserve or other explanation
  |-- EDQUOT? --> authorized quota/owner context
  |-- EMFILE? --> process NOFILE + scoped FD trend + workload
  |-- ENFILE? --> authorized system resource owner; no local limit workaround
  '-- Other error --> permissions, I/O failure or application path; investigate

Name deleted but capacity not recovered?
  --> confirm same filesystem and comparable accounting
  --> inspect only verified owned FD(s), link count and identity
  --> consider other references, snapshots, reservations and timing
  --> propose authorized retention/close; verify functional result and capacity
```

Separate symptoms (failed open/write, low headroom) from triggers (log growth or deployment), contributing factors (retention settings, limited quota) and causes (validated resource restriction in the correct scope). A high count or matching errno alone is not a complete root-cause analysis. Build a short event timeline from snapshots and statuses; if a timestamp is missing, do not invent it.

## 9. Independent activities — attempt before requesting solutions

Do not repeat the guided answers verbatim. Submit your reasoning and evidence; the following exercises intentionally have no solutions in this file.

1. Fresh live replay, after admission: change only the synthetic payload to another short fixed string, update reference and hash manifest, use a fresh directory, preserve the original `small-fixture.txt`. Predict name/link/FD behavior before running. Independently compare exact bytes and identity, and show closure. If blocked, construct a fresh labeled simulated trace, but live mastery remains pending.
2. Simulated target filesystem: 2,097,152 KiB total, 1,966,080 KiB used, 65,536 KiB available, 40,000 inodes with 39,900 used. Workload plans 90 MiB and 120 new files. Compute byte/inode headroom, describe why available may not equal total minus used, and propose an admission decision without creating anything.
3. Simulated descriptor limits: soft 128, hard 1024; samples 52, 76, 104 at t=0, 40, 80 seconds. A request needs two descriptors simultaneously. Calculate average net growth, explain what cannot be concluded, propose a test of leak vs legitimate pool growth and state what would trigger escalation.
4. Simulated filesystem: `df` used 30 GiB, authorized `du` 22 GiB, an owned zero-link file has 9 GiB apparent size and 3 GiB reported allocation. Develop at least three explanations for discrepancy, identify evidence and explain why summing all lsof rows is invalid.
5. A simulated pipeline fails in `/scratch/staging` with ENOSPC while `/data` has 90 GiB free. Outline the smallest scoped observations to establish the relevant mount, inode and quota context. Do not prescribe cleanup before identification.
6. Independent validator: construct one valid TSV using a new synthetic device/inode pair; then create two invalid copies with mismatched links or duplicate phase. Capture statuses and explain why even a valid report does not establish live execution. Work only with tiny new files.
7. Simulated model log retention incident: apparent capacity recovers after a supported reopen but new writes fail with permission errors. Design a recovery and rollback verification matrix covering functional correctness, log retention, permissions and capacity. Identify when a rollback would reintroduce an incident and should instead be escalated.
8. Independent explanation without notes: diagram the name/inode/open-description/FD relationship, explain EMFILE vs ENFILE vs ENOSPC vs EDQUOT, explain how you would preserve a checkpoint and how to prove the original descriptor is closed without relying only on process exit.

## 10. Recovery planning, cleanup, rollback and verification

### 10.1 Safe recovery plan for real incidents (design only)

| Proposed action | Conditions before approval | Verification and fallback |
|---|---|---|
| Stop or reduce own synthetic output | Known owner, correct workload, no loss of required data | Confirm progress/exit state and no unexpected workers; escalate if stuck |
| Retention cleanup or relocation | Inventory exact owned files; verify retention, backup and destination capacity; restore test where appropriate | Confirm correct artifact checksum and application read/write; do not delete sole valid copy |
| Supported log reopen or graceful close | Service owner approves, known semantics, backup/retention and rollback or forward recovery documented | Confirm old reference closed, new log writable, functional health and scoped capacity; if failure escalate |
| Change process limit/capacity | Validated bottleneck and authorized change plan, compatible resource budget | Compare same workload correctness and errors, check regressions; rollback if safe; not a lab action |
| Escalate storage/system-table incident | Mount/errno/scope known, unsafe or unresolved action | Preserve evidence, communicate unknowns, avoid ad-hoc repair |

Unlink is not generally reversible; there is no universal undo. The lab keeps an identical reference file and its SHA-256 manifest before unlink, so recreation of the synthetic bytes is possible if needed. A recreated name may denote a different inode, which is not restoration of the original object's identity or metadata. Closing a descriptor cannot restore its old offset/open description. A real rollback may require verified backup, ownership, permissions, state consistency and service-specific recovery. Never access deleted real content via procfs to improvise recovery without authorization. A successful change is not recovery until the original functional requirement and integrity checks pass. Do not run actual service remediation in this lab.

### 10.2 Check remaining state and preserve evidence

If activity B succeeded, no background process was launched; the foreground subshell returned and in-process closure check was recorded. If activity C succeeded, its child returned and the control shell's limits remained unchanged. These are separate from filesystem capacity recovery. On interrupted or failed execution do not assume cleanup: inspect the exact private directory and known transcript, confirm the subshell has returned; if a command is still blocked, stop and escalate under the VM recovery plan. Do not guess a PID or use broad kills. If optional lsof failed, live competency stays pending. Do not rerun destructive operations to obtain a passing transcript.

From the exact private `data/` directory, verify the input manifest before any cleanup, review `ls -la` and `du -sk .`, and verify `owned-open.txt` is absent. If an earlier aborted experiment left a named `owned-open.txt`, check that it is your regular synthetic file, not a link, and compare to `expected.txt` before deleting just that file; if uncertainty remains, leave it and escalate. No recursive deletion. Preserve the raw private transcript and sanitized report in `evidence/` (or move a verified copy to a previously approved private location after checking capacity and hash). Record optional tools and blockers. Do not publish raw device IDs, hostnames, PIDs, usernames, mount paths or unrelated descriptor targets; use consistent aliases. A checksum confirms bytes, not truth or provenance.

After evidence retention and review, the following **successful-path cleanup** is optional. Run it only inside the exact `data/` directory from your successful activity B, after verifying the scope and that only the two known named inputs remain. The parent directory `evidence/` is retained. Never run in an unverified directory. On any unexpected file, link, changed hash or missing state, stop; do not use this as a failure-path cleanup script.

```bash
(
    set +e
    [ "$(id -u)" -ne 0 ] || exit 1
    pwd -P || exit 1
    [[ ${PWD##*/} == data && ${PWD%/data} == */linux05-lab04.* ]] || exit 1
    [[ -d ../evidence && ! -L ../evidence && -f ../evidence/inputs.sha256 && ! -L ../evidence/inputs.sha256 ]] || exit 1
    [[ -f small-fixture.txt && ! -L small-fixture.txt && -f expected.txt && ! -L expected.txt ]] || exit 1
    [[ ! -e owned-open.txt && ! -L owned-open.txt ]] || exit 1
    # Refuse additional names (including hidden entries); no recursive walk.
    shopt -s nullglob dotglob
    files=(*)
    (( ${#files[@]} == 2 )) || exit 1
    sha256sum --strict -c ../evidence/inputs.sha256 || exit 1
    rm -- small-fixture.txt expected.txt || exit 1
    [[ ! -e small-fixture.txt && ! -e expected.txt ]] || exit 1
    cd .. || exit 1
    rmdir -- data || exit 1
    [[ ! -e data && ! -L data ]] || exit 1
    printf 'Data directory removed; evidence retained\n'
)
rc=$?
printf 'Cleanup status=%s\n' "$rc"
```

The path pattern is an additional guard, not proof of ownership. The operator must independently confirm the exact printed directory from the experiment. An interrupted cleanup may remove one file but not the other; do not automatically repeat it. Record partial state and inspect. Keep the evidence directory private; if eventual retention policy permits deletion, inspect and remove individually named evidence files and use `rmdir` only for empty known directories. The enclosing interactive shell may still have the removed data directory as its cwd; manually return to the verified lab root before further work. Do not interpret the successful deletion of a directory as a measured increase of available blocks.

## 11. Troubleshooting and common mistakes

| Symptom | Likely interpretation / next safe step |
|---|---|
| `df` and `du` differ | Scope/accounting differences; confirm mount, reachable paths, allocation and possible snapshots or open references |
| `df -Pi` reports `-` or unknown | Filesystem does not provide the expected fixed inode data or tool differs; do not convert to zero, block live gate |
| `stat` metadata differs | Wrong object, link dereference or race; stop, preserve evidence, do not unlink |
| `readlink` denied or fd path absent before closure | Procfs restriction/namespace/identity mismatch or descriptor not open; stop; no permission bypass |
| `lsof` not installed, no matching row or timed out | Optional verification pending; inspect existing transcript and use procfs/fixture; no retries or privileges |
| `cmp` returns 1 or 2 | Content difference or comparison error, respectively; treat as failed validation, not success |
| `sha256sum -c` fails | Changed or absent input or read problem; retain evidence, do not delete uncertain data |
| Soft limit 32 rejected | Inherited limit or policy incompatible; use offline case, do not increase limits |
| Path gone but descriptor still readable | Expected in the controlled unlink phase, not evidence that all disk space is freed |
| FD count changes between snapshots | Normal transient/inherited descriptors or observer effects possible; verify the exact FD and workload trend |
| Low capacity with high I/O latency | Related symptoms possible but capacity != performance; correlate time, scope and actual progress using Lab 02 methodology |
| Cleanup command exits zero | Verify exact absence, preserved input evidence and no pending workload; exit status is only one piece of evidence |

## 12. Submission, reproducibility and acceptance

Prepare these learner-generated artifacts in your private workspace, not as new files in the curriculum tree: admission and context record; capacity snapshots (raw transcript); descriptor lifecycle trace with identity/links/content and FD status; child-limit transcript; optional lsof result or reason unavailable; three mandatory diagnostic branches (byte, inode, EMFILE) plus alternatives; calculations and hypothesis matrix; safe retention/close/escalation plan; independent replay record; cleanup and unresolved-gate record; sanitized final summary. Include exact commands, versions, UTC, scopes, units, raw-to-summary mappings, statuses, file hashes and evidence labels. Hash the retained evidence files after writing is complete, with a manually reviewed list of exact relative filenames; do not hash a manifest into itself. Verify the manifest before sharing or archiving. Raw evidence can contain private paths and identifiers; share only redacted derived records. Keep an independent copy of the original input hash if deleting original synthetic inputs. A fresh replay must use a new directory and current process identity; never reuse a prior PID/FD path.

### 12.1 Measurable acceptance gates

The following are proposed lesson-specific acceptance gates implementing the roadmap; they do not replace the stage's mandatory gates or constitute a completed assessment.

| Gate | Required evidence | Decision |
|---|---|---|
| G1 scope/safety (veto) | Non-root authorized environment, exact local mount, resource/retention plan, no prohibited action | Fail/block if absent or violated |
| G2 capacity | `df -Pk`, `df -Pi`, `du -sk` snapshots, units and distinction of scope | Pass only with accurate explanation; no exact reclaim claim |
| G3 lifecycle | Same device/inode, one then zero links, absent name, matching retained bytes, in-process FD closure, input hashes | All required invariants or live pending |
| G4 limits | Soft/hard before and after, child-only change to permitted 32, one FD open/close, parent unchanged | All required checks or live pending; no exhaustion |
| G5 diagnosis | Three distinct branches with errno, scope, at least one alternative and discriminating test each; quota/snapshot/reserve reasoning | Pass if supported, no conflation |
| G6 recovery | Authorized minimum action, retention/backup and rollback, independent functional and capacity verification | Pass if safe and specific |
| G7 independent replay | New small input, new directory/current identity, checks and reasoning without copying worked answers | Separate live/analytical outcomes |
| G8 evidence/cleanup (veto) | Provenance, statuses, hashes, no unrelated changes, closed/reaped experiment, exact cleanup/retention record | Block if missing or uncertain |

Optional lsof competency is assessed only where supported and authorized; procfs fallback is valid for conceptual analysis but cannot prove lsof operation. If a mandatory live requirement is blocked, record **analytical competency demonstrated** only if the independent cases pass, and **live practical competency pending**. Never mark overall mastery or stage readiness solely because the offline validator passes. If a safety veto is triggered, stop and obtain owner review before any further execution. No numeric pass score is imposed beyond these gates; a mentor reviews the learner's independent reasoning and evidence.

### 12.2 Mastery and downstream handoff

Explain without AI assistance why unlink and close are distinct, why `df` and `du` can differ, and why NOFILE is process-scoped rather than a filesystem limit. Independently verify the exact descriptor closure and input integrity in the admitted environment or explain precisely what remains untested. Compare your predictions with actual observations and report discrepancies, not just successes.

Reuse the capacity and descriptor worksheet in [Project 01](../Projects/01-linux-system-health-and-resource-monitoring-toolkit.md) and the failure branches and recovery record in [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md). These projects are scheduled later; the links reference the original tree, not proof of existing content. [Lab 05](05-trace-owned-process-and-correlate-log-events.md) will extend the error-path reasoning with authorized syscall tracing and correlated logs. Do not execute that next lab until its prerequisites and your current learning gates are reviewed.
