# 19 — /proc/PID/fd and File Descriptor Exhaustion

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC04-Storage-IO-Open-Files-and-File-Descriptors/`  
**Study sequence:** 18/66 (original filename 19).  
**Level:** Beginner through advanced foundational Linux performance engineering.  
**Status:** Reviewed candidate; unconditional freeze pending separate review.

## 1. Purpose, prerequisites and outcomes

Imagine an inference API that has plenty of RAM, idle CPU cores and ample disk space, but suddenly stops accepting requests. Its application log reports `Too many open files`. The failing resource may be file descriptors, not disk capacity. A descriptor is a finite kernel-managed handle used for files, sockets, pipes and other resources. A service that forgets to release them can stop functioning even when its conventional performance dashboard looks healthy.

Reuse [04 — process identity](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [05 — graceful termination](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md), [09 — procfs](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [15 — device I/O](15-iostat-device-latency-utilization-and-throughput.md), [16 — task I/O](16-iotop-and-per-process-disk-io.md) and [18 — open files and unlink](18-lsof-open-files-deleted-files-and-descriptors.md). Revisit Module 02 resource limits, permissions and filesystem metadata before attempting the lab. This lesson does not repeat `lsof` syntax in depth or teach systemd configuration, application programming or enterprise telemetry pipelines.

On completion, you should be able to:

- Explain descriptor numbers, open file descriptions and descriptor lifetime.
- Enumerate only an authorized process's numeric descriptors, inspect selected `fdinfo` metadata and read limits.
- Distinguish the soft and hard `RLIMIT_NOFILE` values, kernel-wide file-object accounting and `nr_open`.
- Explain `EMFILE` and `ENFILE`, estimate descriptor headroom with explicit assumptions, and distinguish growth from a confirmed leak.
- Demonstrate bounded open/close cycles under a child-only lower limit, then verify the parent was unaffected.
- Construct a diagnostic hypothesis, propose non-destructive remediation, and verify workload recovery without arbitrarily raising limits.

## 2. Descriptor lifecycle: the operational model

When a program opens a regular file, the kernel returns a nonnegative integer. The integer indexes the calling process's descriptor table. The table entry refers to an open file description (an underlying kernel file object); the latter stores state such as offset and file status flags. The object refers to the relevant filesystem object or another kernel resource. An FD is not the filename, inode number, process ID, TCP port number or memory address.

```text
ILLUSTRATIVE — two descriptor slots referencing one description
 process descriptor table
   FD 0  ---> standard input resource
   FD 1  ---> standard output resource
   FD 2  ---> standard error resource
   FD 5  ---+
            +--> open file description --> filesystem object
   FD 9  ---+    (shared offset, status flags)
   FD 12 ---> socket description --> socket endpoint
```

The first three numbers conventionally serve input, output and error, but these may be closed or redirected; do not assume that they always exist. Ordinary `open()` selects the lowest unused descriptor number. `dup()` creates another reference to an existing description. Two separate opens of one path may create two distinct descriptions. Ordinary threads in one process share the descriptor table, so counting each thread's listing would typically double-count. A child can inherit descriptors during `fork`; `exec` normally preserves those not marked close-on-exec. `FD_CLOEXEC` is a descriptor flag, not a guarantee of ownership or that the file itself is closed everywhere. Creating descriptors with appropriate close-on-exec behavior helps avoid unintended inheritance; detailed API use belongs to later programming study.

When an individual descriptor closes, its number becomes reusable. Other references to its open description may remain. When a process exits, its descriptors are released, but other processes may retain inherited/shared references. As learned in Lesson 18, mappings or other references can also keep an unlinked file alive. Closing does not by itself guarantee persistence of previously written data. Do not confuse descriptor cleanup with `fsync` or application transaction completion. At application level, release resources exactly once according to the API's ownership contract; blindly retrying a failed Linux `close()` risks operating on a reused number.

| Resource | Descriptor use | Example operational consequence if not released |
|---|---|---|
| Regular file | Dataset reader, log or checkpoint | File-handle growth; possibly retained unlinked allocation |
| Directory | Directory traversal or directory-relative operations | Unnecessary handles accumulate |
| Socket | Accepted connection, client connection or listener | New connections may fail even with free ports |
| Pipe | IPC endpoint (ordinary pipe creation requires two FDs) | Workers can stall if inherited write ends prevent EOF |
| Event or notification object | eventfd, epoll, timerfd, inotify | Event-loop resource pressure |
| Device | Character or block-device access | Hardware/runtime reference persists; never probe arbitrary device contents |

A resource can consume more than one FD; a workload's connection count does not equal its FD count. Conversely, multiple descriptors to a single file description do not imply multiple copies of file data. This distinction is important when relating per-process counts to system-wide file-table accounting.

## 3. Inspecting procfs safely

`/proc/PID/fd/` is a kernel-provided directory whose entries are named with descriptor numbers. They are special symbolic links identifying the object referenced by the descriptor at the instant of access. `/proc/PID/fdinfo/N` exposes metadata for descriptor N; it is not a universal format for every resource. `/proc/PID/limits` reports resource-limit metadata. Procfs is dynamic: a descriptor can close or be reused during enumeration, and a process can exit or a PID can be reused. Permission denial is not an empty table. Always preserve identity, observation scope and status.

In a fresh authorized private Bash, the following are read-only inspection examples for your own shell only. The shell expands `$$` before starting the external command. Do not use these inside a subshell if intending to inspect that subshell; Bash retains the original `$$` in a subshell. Use `BASHPID` captured in the intended shell instead. Run the guarded script in Section 8 for repeatable evidence.

```bash
ulimit -Sn
ulimit -Hn
grep '^Max open files' /proc/$$/limits
ls /proc/$$/fd
```

`ls` lists names, not descriptor contents. Avoid `ls -l` on a broad unauthorized PID because it exposes resource targets. A targeted `readlink` on an admitted owned descriptor gives a name or resource identifier, not the data stored in the file or stream. Never `cat /proc/PID/fd/N` for an unknown resource: opening a pipe, socket, device or file is a different action from metadata inspection; it may block, interact with the workload or expose data. A `readlink` failure can mean access denial or disappearance; it is not proof of a leak.

| Example target (ILLUSTRATIVE) | Meaning | Does it establish exhaustion? |
|---|---|---|
| `/lab/fixture.txt` | Regular-file target | No |
| `/lab/fixture.txt (deleted)` | Unlinked target annotation | No; use Lesson 18 for retention |
| `pipe:[12345]` | Pipe identifier | No |
| `socket:[67890]` | Socket identifier | No; does not identify an endpoint's protocol by itself |
| `anon_inode:[eventpoll]` | Anonymous kernel resource representation | No |
| `/dev/null` | Character device target | No |

`/proc/self` resolves to the process accessing procfs. For example, an external `ls /proc/self/fd` inspects `ls`, not its parent Bash; a temporary directory FD can appear in its own enumeration. If the target is a shell, use that shell's explicit PID. Counts measured with different utilities or redirections may differ because the measurement itself opens descriptors. Capture a consistent method and account for observer overhead.

## 4. Reading fdinfo without opening the underlying object

The metadata example below is ILLUSTRATIVE, not a claim about your kernel's output. The guided lab reads only the selected fields of its own descriptor 9.

```text
pos:    0
flags:  0100001
mnt_id: 42
ino:    1234
```

| Field | Interpretation | Caveat |
|---|---|---|
| `pos` | Decimal file offset | A snapshot, not bytes transferred per second; special objects may have no meaningful seek position |
| `flags` | Octal representation of access/status flags, including close-on-exec information on modern Linux | Decode using the architecture's constants; not decimal and not chmod mode |
| `mnt_id` | Mount identifier in the relevant mount namespace | Not a universal disk identifier; may be reused |
| `ino` | Inode identifier when supplied | Needs filesystem context and lifetime; not the FD number |
| Other fields | Resource-specific metadata, e.g. epoll watches or eventfd counters | May reveal sensitive configuration; not collected here |

For Linux access-mode awareness, the low two bits in ordinary open flags select read-only (0), write-only (1) or read/write (2); `O_PATH` and special modes require additional interpretation. In the illustrative octal `0100001`, the low two bits are 1: write-only. Do not infer that writing is permitted by policy, that the descriptor is safe to use, or that data was written. The higher bits describe flags, not file permission bits. Missing fields should be recorded as unsupported/unknown rather than zero. `fdinfo` is metadata and reading it does not equal reading the associated file content.

## 5. Limits: process, inheritance and system-wide scope

A resource limit constrains what a process can acquire. For `RLIMIT_NOFILE`, the soft limit L sets the boundary for newly allocated descriptor numbers: a new normal FD must be in `[0, L-1]` for a finite positive L. The hard limit sets the maximum soft limit an unprivileged process can ordinarily choose. Resource limits are inherited by child processes and survive `exec`. Threads share the process's resource limits. Linux also applies a related limit to unprivileged FD passing in flight over UNIX-domain sockets; detailed IPC is beyond this lesson.

| Interface | What it tells you | Scope |
|---|---|---|
| `ulimit -Sn` | Bash's current soft open-file limit | Current shell and inherited children |
| `ulimit -Hn` | Bash's current hard open-file limit | Current shell and inherited children |
| `Max open files` in `/proc/PID/limits` | Target soft, hard and unit columns | Selected process |
| `/proc/sys/fs/file-nr` | Allocated file handles, allocated unused handles, maximum handles | Visible kernel accounting scope |
| `/proc/sys/fs/file-max` | Kernel file-handle allocation limit | Visible kernel-wide limit, not a per-process FD limit |
| `/proc/sys/fs/nr_open` | Linux ceiling relevant to hard `RLIMIT_NOFILE` settings | Kernel configuration, not the target's current allowance |

On modern Linux, the middle field of `file-nr` is normally zero. It does not mean that no more handles can be created. The first field counts allocated kernel handles, not a sum of process FD slots. The third field is the kernel-wide file-handle maximum; unusually large values can be legitimate configurations. For an older implementation reporting unused allocated objects, used handles are allocated minus unused. Read these three values only if visible and authorized; no `sysctl -w` or `/proc/sys` writes in this lesson. A container's proc view can expose guest/host-wide accounting or omit fields; do not treat it as container-exclusive.

Soft/hard limits are not disk-space reservations and do not guarantee that the next open succeeds. Permission, memory, global file-object limits or application limits can intervene. A current descriptor can remain open at or above a newly lowered soft limit. Lowering a limit does not close existing descriptors. Ordinary limit raising within the existing hard ceiling can be allowed, but raising a hard limit generally needs `CAP_SYS_RESOURCE` in the relevant initial user namespace; kernel `nr_open` can still prevent it. Bash `ulimit` without `-S` or `-H` may change both limits when setting them. Here, use only `ulimit -Sn 32` inside a disposable child whose current soft and hard values are at least 32; never raise either. Exit the child rather than changing a persistent shell or restoring it with elevated privileges.

## 6. Errors and quantitative reasoning

| Error | Typical operation and meaning | First diagnostic step |
|---|---|---|
| `EMFILE` | Normal `open`, `pipe`, `dup` or socket creation cannot allocate the required FD numbers within the process limit | Match exact error, target PID, limits and descriptor counts |
| `ENFILE` | Kernel-wide open-file-object allocation limit reached for `open` and related operations | Check visible `file-nr`/`file-max`, scope and kernel evidence; escalate to owner |
| `ENOSPC` | No space for the requested file operation; may involve blocks or inodes | Reconcile filesystem usage and inode availability, not FD counts alone |
| `EBADF` | Invalid/inappropriate descriptor for the operation | Investigate ownership, double close, reuse or invalid access |
| `EACCES` / `EPERM` | Permission or policy failure | Stop unauthorized inspection, preserve error and scope |

Interpret the actual failing syscall/API; some operations have additional error conditions (for example, pipe resource limits). Do not infer the exact errno from generic text without application/kernel evidence. A high FD count is a candidate observation, not a diagnosis. A low count is not a clean bill of health if the sample was after the failing burst.

### 6.1 Headroom below a finite limit

Let `S` be the set of distinct currently open FD numbers, `L` the soft limit and `n_below` the count of numbers in S that are smaller than L. At a stable instant, theoretical unused eligible numbers = `L - n_below`. This is not a promise that subsequent opens succeed. Count only numeric names, deduplicate, and do not replace inaccessible or transient rows with zero. With infinite/unlimited reported limit, do not compute a finite fraction until a meaningful effective ceiling is established. With L = 0 no newly allocated ordinary descriptor is eligible, and a fraction is undefined.

**Worked example 1 (SIMULATED):** L = 32, open numbers 0 through 27. There are 28 entries below L, so 4 eligible slots remain. Utilization = 28 / 32 × 100 = 87.5%. At the instant measured, ordinary opens could use 28, 29, 30 and 31 if all other requirements permit. A pipe needs two slots; a one-slot remainder would not suffice for ordinary pipe creation. Other applications and threads may change the table immediately.

**Worked example 2 (SIMULATED):** L = 8, S = {0, 1, 2, 4, 7, 12}. Number 12 was already open before the limit was lowered. Six total descriptors exist, but only five lie below 8. The eligible slots are 3, 5, 6: headroom = 8 - 5 = 3, not 8 - 6 = 2. The highest descriptor number (12) alone also does not establish exhaustion. Ordinary next open would select 3 if the snapshot remains unchanged and no other limit prevents allocation. Below-limit occupancy is 62.5%; dividing total count by limit would produce 75%, a different statistic.

### 6.2 Growth, rate and a qualified projection

**Worked example 3 (SIMULATED):** A worker with fixed L = 1024 and all FDs below L has 200 at minute 0, 260 at minute 10, and 320 at minute 20. Net growth = (320 - 200) / 20 = 6 FDs/min. Current headroom = 1024 - 320 = 704 slots. If net growth stays at exactly 6/min, no cleanup occurs, and all other conditions stay fixed, theoretical time to fill = 704 / 6 = 117.33 minutes. This is an estimate, not a failure deadline: traffic, pool limits, concurrency, restarts and multi-FD operations alter the outcome. An alert should use observed error rate, headroom and growth trend rather than a universal percentage threshold.

**Worked example 4 (SIMULATED):** file-nr = `48000 0 60000` gives allocated fraction 48,000 / 60,000 = 80% in its visible accounting scope. The difference is 12,000 handles, not 12,000 guaranteed new FD slots for a particular process. Processes may have shared descriptions and different limits. Do not sum counts from every thread or convert `file-nr` directly to free disk bytes.

## 7. Laboratory admission and evidence rules

Use a disposable, authorized Linux VM or equivalent isolated practice environment as an ordinary user. A shared machine, production service, another user's PID, an inaccessible proc mount or missing authorization blocks the practical. Never create thousands of descriptors, run unbounded loops, induce EMFILE/ENFILE, adjust global sysctls, change real service limits, close another process's descriptors or restart services for this lesson. Do not elevate privileges to bypass a failure. In an environment where Bash or procfs is unavailable, analyze the simulated cases instead and mark practical completion PENDING.

The exercise uses Bash, GNU/Linux `grep`, `ls` (optional inventory example), `readlink`, `sleep`, readable own-process procfs, and `/dev/null`. It creates no regular data files, network connections or background workload; only one extra descriptor at a time is opened in a disposable subshell. Three cycles with 1-second pauses provide bounded snapshots. Keep only counts and selected metadata, not other FDs' targets or application data. Use `LAB_FD_ADMITTED=yes` only after confirming these conditions. The variable is an explicit acknowledgment, not a technical authorization mechanism.

Evidence labels: OBSERVED means actually collected in a specified environment; CALCULATED is derived from recorded inputs; SIMULATED refers to invented instructional data; HYPOTHESIS is a proposed cause; VERIFIED FINDING requires supporting evidence; BLOCKED/PENDING denotes unavailable data or checks. All example numbers in this lesson except a learner's own recorded output are illustrative/simulated. Do not copy expected patterns into the observed column.

## 8. Guided practical — inspect, lower child limit and observe bounded cycles

Save the following as `fd-lab.sh` inside your private lab directory. Read it before executing; run with `LAB_FD_ADMITTED=yes bash --noprofile --norc fd-lab.sh`. Do not source it. First run the Section 3 read-only commands if admitted. The script checks limits and descriptor 9, refuses root and suspicious starting state, lowers only the subshell's soft limit to 32, then verifies the parent limits. A direct glob and link checks count visible numeric entries in the target shell without dereferencing their contents. Races, transient Bash internal handles and enumeration overhead are still possible. The script refuses a mismatch instead of hiding it. A failed check stops; subshell exit releases its descriptors even if an error occurs. No restoration by raising a limit is needed.

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
if [[ ${LAB_FD_ADMITTED:-no} != yes || $EUID == 0 ]]; then
    printf 'BLOCKED: admission or non-root requirement\n' >&2
    exit 2
fi
for cmd in grep readlink sleep; do
    command -v "$cmd" >/dev/null || { printf 'BLOCKED: missing %s\n' "$cmd" >&2; exit 2; }
done
[[ -c /dev/null && -w /dev/null ]] || { printf 'BLOCKED: /dev/null unavailable\n' >&2; exit 2; }
parent_pid=$BASHPID
parent_soft=$(ulimit -Sn)
parent_hard=$(ulimit -Hn)
limit_ok() {
    [[ $1 == unlimited ]] || { [[ $1 =~ ^[0-9]+$ ]] && (( 10#$1 >= 32 )); }
}
if ! limit_ok "$parent_soft" || ! limit_ok "$parent_hard"; then
    printf 'BLOCKED: inherited limit below 32 or unsupported\n' >&2
    exit 2
fi
printf 'Parent before: soft=%s hard=%s\n' "$parent_soft" "$parent_hard"
grep '^Max open files' "/proc/$parent_pid/limits"
(
    p=$BASHPID
    [[ -r /proc/$p/limits && -r /proc/$p/fd && -x /proc/$p/fd ]] || exit 2
    shopt -s nullglob
    count_fd() {
        local path n
        count=0; below=0
        for path in /proc/"$p"/fd/*; do
            n=${path##*/}
            [[ $n =~ ^[0-9]+$ && -L $path ]] || continue
            count=$((count + 1))
            if (( 10#$n < 32 )); then below=$((below + 1)); fi
        done
    }
    count_fd
    if (( count < 1 || count > 8 )) || [[ -L /proc/$p/fd/9 ]]; then
        printf 'BLOCKED: unexpected descriptor inventory or FD 9 occupied\n' >&2
        exit 2
    fi
    ulimit -Sn 32
    [[ $(ulimit -Sn) == 32 && $(ulimit -Hn) == "$parent_hard" ]] || exit 3
    printf 'Child limits: '
    grep '^Max open files' "/proc/$p/limits"
    count_fd; baseline=$count; baseline_below=$below
    (( baseline >= 1 && baseline <= 8 )) || exit 3
    printf 'Baseline total=%s below32=%s\n' "$baseline" "$baseline_below"
    for cycle in 1 2 3; do
        [[ ! -L /proc/$p/fd/9 ]] || exit 3
        exec 9>/dev/null
        [[ -L /proc/$p/fd/9 ]] || exit 3
        [[ $(readlink "/proc/$p/fd/9") == /dev/null ]] || exit 3
        count_fd
        (( count == baseline + 1 && below == baseline_below + 1 )) || exit 3
        printf 'Cycle %s open: total=%s below32=%s eligible_free=%s\n' "$cycle" "$count" "$below" "$((32-below))"
        grep -E '^(pos|flags|mnt_id|ino):' "/proc/$p/fdinfo/9"
        exec 9>&-
        [[ ! -L /proc/$p/fd/9 ]] || exit 3
        count_fd
        (( count == baseline && below == baseline_below )) || exit 3
        printf 'Cycle %s closed: total=%s below32=%s eligible_free=%s\n' "$cycle" "$count" "$below" "$((32-below))"
        sleep 1
    done
)
[[ $(ulimit -Sn) == "$parent_soft" && $(ulimit -Hn) == "$parent_hard" ]] || exit 3
printf 'Parent after: soft=%s hard=%s\n' "$parent_soft" "$parent_hard"
printf 'PASS: child-only limit and three open/close cycles verified\n'
```

**Step-by-step interpretation:** the parent records its soft/hard values. The child checks its own proc path using `BASHPID`; it cannot mistake `$$` for its own PID. The child refuses inherited limits below 32 instead of raising them. It checks the descriptor inventory before making changes, verifies 9 is free, then lowers only its soft limit. `exec 9>/dev/null` changes the shell's own descriptor table; there is no payload write. `readlink` checks the intended target. `grep` extracts metadata, not the device's data. `exec 9>&-` closes precisely the owned descriptor. The checks verify the count returns to baseline each time, and the last check compares the parent limits. The count bound is an admission policy chosen to leave substantial headroom, not a Linux limit or security guarantee. If a script invocation itself uses FD 255 for script input, that FD may remain above 32 and is counted in total but not below-limit occupancy.

**Expected pattern (ILLUSTRATIVE):** with a baseline of 4 total and 3 eligible entries (FD 255 outside the range), opening 9 yields 5 total and 4 eligible entries, leaving 28 eligible numbers; closing returns to 4 total and 3 eligible entries, leaving 29. Your actual counts can differ. Parent soft/hard values must match before and after; child hard value must match inherited hard. The child should show soft 32 and successful closure in all three cycles. Record timestamp, tool version, UID class, exact command, exit status, and the observed totals. On any discrepancy, stop and mark the test BLOCKED or FAIL. Do not modify other FDs to make the counts match.

## 9. Guided analytical exercise — trends, system accounting and evidence

After the script, compare the six snapshots in chronological order. The script pauses one second after each closed sample; it does not collect precise monotonic durations, so do not calculate an exact leak rate from these intervals. A stable return to baseline is negative evidence for persistent leakage in these three cycles only. It does not prove a service never leaks. The same descriptor number may be reused; number reuse alone does not prove object identity.

If allowed to read the visible kernel's file-accounting interface, run the following read-only Bash fragment in your authorized private shell. Otherwise use the table in Section 6. Record separate observation times; the values may change between reads. Do not attempt any global modifications.

```bash
for metric in file-nr file-max nr_open; do
    path=/proc/sys/fs/$metric
    if [[ -r $path ]] && IFS= read -r value < "$path"; then
        printf '%s: %s\n' "$metric" "$value"
    else
        printf '%s: UNAVAILABLE\n' "$metric"
    fi
done
```

Compare `Max open files` to the visible `nr_open` only as a limit relationship. Do not equate file-nr and per-process FD counts. If file-max differs from the third field of file-nr, repeat authorized reads and record changes or scope limitations rather than force equality. If your environment forbids visibility, label unknown. For actual capacity problems, seek the exact error and workload evidence; do not generate a resource exhaustion event to test the theory.

## 10. Six diagnostic case studies (all SIMULATED)

### Case A — API accepts fewer connections

A single worker's soft limit is 1024. Its FD count grows 320 → 500 → 800 → 1024; the last sample includes all numbers below 1024. `accept()` reports EMFILE, request failures increase, and other workers remain healthy. Hypothesis: the failing worker exhausted its available slots. This is stronger evidence than CPU or RAM alone. Ask the application owner for connection-pool occupancy, connection lifetime and request completion. A stable pool at its designed bound is legitimate; persistent growth after equivalent requests complete suggests a leak. Recovery: stop admitting new work through the approved control plane, drain in-flight requests, release resources via the application, verify errors stop and repeat equivalent load. Do not restart solely because a count is high.

### Case B — shared kernel pressure

Many services report ENFILE on open; visible file-nr approaches its reported maximum. A selected worker has 100 descriptors and a soft limit of 4096. Hypothesis: kernel-wide file-object pressure, not necessarily its process limit. Correlate scoped metrics and authorized kernel logs; obtain owner confirmation of which kernel is being observed. Escalate rather than increasing file-max. Low local FD occupancy does not exclude global failure.

### Case C — pool growth then plateau

FD counts at equivalent phases: 30, 90, 160, 160, 158. Request throughput stabilizes and no FD-related errors occur. Hypothesis: lazy initialization of a bounded pool. Negative evidence against continuously increasing leakage: a plateau and normal progress. Verify configured capacity, close behavior after draining, and compare repeated workload cycles. A single plateau does not establish all future workloads safe.

### Case D — inherited pipe handles

A data-processing worker finishes but a reader waits for EOF. The original writer closed its end; an authorized child still holds another inherited write reference. CPU idle is high. Hypothesis: lingering pipe reference, not necessarily FD exhaustion. Reuse Lesson 04 process hierarchy and Lesson 18 open-resource interpretation. Have the owner verify pipe identity and intentional inheritance. Correct child cleanup and close-on-exec policy in application code. Never close arbitrary handles through procfs.

### Case E — deleted log and full filesystem

A service holds one deleted log; df reports high usage and du is smaller. FD count is stable at 45 of 4096; write reports ENOSPC, not EMFILE. Reuse Lesson 18: check link count, device/inode, allocated blocks, mappings and other references. An approved log reopen may release the last relevant reference. Verify capacity and logging afterward. Raising the descriptor limit does not address storage retention.

### Case F — quiet snapshot after a burst

A training job's collector reports 70 of 512 FDs after requests failed earlier with EMFILE. No historical sample covers the failing second. Hypothesis: a transient burst or short-lived children exhausted a limit, or the observed PID differs from the failing worker. Verify exact PID/start time, failing syscall, worker restart history and aligned metrics; collect authorized bounded observations at comparable workload phases. Missing history remains unknown. Do not claim the earlier error was false or that the current count disproves it.

## 11. Investigation workflow and safe recovery

1. **Establish impact and time.** Record request errors, completed work, incident window and exact error/signal if known. Avoid raw user data in a performance report.
2. **Identify the scope.** Match the failing service/worker PID, namespace, owner and start identity (Lesson 04); use an authorized monitoring interface. Do not inspect a replacement PID as though it were the original.
3. **Measure the appropriate limit.** Read soft/hard limits and count numeric entries using a repeatable method. Count eligible numbers for finite soft limits where feasible. Record unknown values.
4. **Compare like with like.** Repeat during comparable load and idle/drained phases, use real timestamps, correlate process and system data. A snapshot count is a gauge, not a monotonic counter. Net growth includes both opens and closes.
5. **Test competing explanations.** Is this an expected pool, new concurrency, inherited handle, forgotten cleanup, another process's limit, global kernel pressure or disk exhaustion? Use actual error semantics and negative evidence.
6. **Propose authorized remediation.** Application-owned close/reuse, bounded pool sizing, backpressure, graceful drain, or an approved lifecycle fix. Use a reviewed capacity estimate before considering a scoped limit adjustment; include memory cost of more open resources, service-manager inheritance, rollback and change authorization. A change to one shell does not change an existing service's limit.
7. **Verify recovery.** Record same-scope before/after limit and headroom, workload success, error rate, FD trend after a comparable sustained workload and after drain, and whether other resources deteriorated. An approved restart might reset a count without fixing the leak. Do not call it root-cause resolution unless recurrence testing supports that conclusion.

### Visibility, security and compatibility

Procfs access is mediated by permissions, ptrace-related checks, mount options such as `hidepid`, namespace placement and security policy. Same UID is not unconditional authorization. A process may legitimately use an inherited descriptor that it cannot reopen via procfs. A numeric PID can refer to different processes in different namespaces; mount IDs and resource identifiers are likewise scoped. In certain multithreaded processes, the fd directory can be unavailable after the main thread exits. Restricted containers, WSL and non-Linux environments can differ in which fields are supplied or which limits are visible. A blocked field is not zero. Do not change namespace, security policy or mount options to obtain access. If even the owned lab is blocked, report that condition and use simulated analysis.

## 12. Evidence worksheet and engineering trade-offs

| Field | Learner's entry |
|---|---|
| UTC start/end, elapsed measurement method | |
| Environment, kernel and Bash versions, namespace scope | |
| Authorization and ordinary-user confirmation | |
| Target identity and observation method | |
| Parent before/after soft/hard limit | |
| Child before/after soft/hard limit | |
| Three open/closed samples (total, below-limit, free eligible numbers) | |
| Selected fdinfo fields and availability | |
| Optional file-nr/file-max/nr_open scope and time | |
| Exact exit status and error, if any | |
| Cleanup confirmation, observer overhead limitations | |
| Hypothesis, alternative explanation, next authorized check | |
| Evidence label, known gaps and conclusion | |

In AI engineering, model-serving workers use sockets to clients, object storage, databases and telemetry. Training/data-loader workers can hold dataset files, IPC pipes, directory handles and worker-control objects. Pooling and caching can reduce open/close overhead but consume resources; a smaller pool bounds descriptors but can increase waiting or reduce throughput. More workers may multiply process-level resource use and system-wide pressure. Track workload progress with descriptor counts and limits; neither FD count nor resource utilization alone establishes service health. Prefer bounded observation frequency, privacy-preserving metrics and workload-appropriate limits rather than constant full-table scans. Detailed incident response, recovery and rollback are covered later in this module.

## 13. Common mistakes and corrections

| Mistake | Correct approach |
|---|---|
| Count lsof rows as exact FDs | Count numeric proc entries; lsof includes mappings/cwd and potentially other rows |
| Treat high descriptor number as a full table | Inspect distinct occupied slots below current limit |
| Assume limit minus total count is always headroom | Use eligible-slot calculation with explicit finite limit and stable snapshot |
| Treat file-nr middle zero as exhaustion | Interpret modern kernel accounting fields correctly |
| Read `/proc/self/fd` from another command as parent shell | Use target PID expanded in the intended shell |
| Parse `flags` as decimal or chmod bits | Interpret octal access/status flags with proper constants |
| Treat missing or denied fd directory as empty | Report BLOCKED/UNKNOWN; never escalate to obtain it |
| Close another process's FD or truncate via procfs | Use application-approved resource lifecycle remediation |
| Raise limits on every EMFILE | Investigate growth, capacity and legitimate concurrency before reviewed changes |
| Declare leak fixed after restart | Compare repeated workload and drain phases and error/progress measurements |

## 14. Independent exercises — attempt before checking

1. Draw an FD table where descriptors 4 and 7 share one open description and descriptor 8 independently opens the same inode. Explain offsets, closure and why there are not three data copies.
2. Interpret `pos: 128`, `flags: 0100002`, `mnt_id: 7`, `ino: 100`. State the flag base, ordinary access mode and two conclusions you cannot infer.
3. L = 16, S = {0,1,2,3,8,15,20}. Calculate eligible occupancy, remaining eligible slots and next ordinary open candidate. Explain FD 20's possible presence.
4. Counts grow from 120 at t=0 to 180 at t=5 minutes with soft 512 and all FDs below the limit. Compute net growth and conditional time to fill from the second sample. Provide two assumptions.
5. `file-nr` shows `9000 0 12000`. Calculate the allocated fraction and explain why the remaining 3000 handles are not guaranteed free descriptors for one process.
6. Classify three reports: (i) open returns EMFILE; (ii) open returns ENFILE in many services; (iii) write returns ENOSPC after log rotation. For each name the first two corroborating observations and an unsafe response to avoid.
7. Run the admitted practical or analyze its illustrative baseline. Produce the six open/closed rows; confirm child hard and parent limits, descriptor closure and three returns to baseline. Describe at least one observation effect. If blocked, state why and label all analytical results SIMULATED.
8. A worker's FD counts are 80, 200, 200, 82 before/during/after equivalent workload phases. Construct a legitimate pool hypothesis, a leak alternative and an evidence-based verification plan that distinguishes them without changing limits.

**Self-check:** 1: two shared refs and one separate description, one underlying inode; closes release references rather than copies. 2: octal, ordinary read/write (low bits 2); no transfer rate or permission grant implied. 3: six below 16, occupancy 37.5%, ten unused eligible slots, next candidate 4; FD 20 could predate limit reduction. 4: 12 FD/min, headroom 332, 27.67 minutes conditional on steady net growth and fixed eligible scope. 5: 75%, global file objects differ from process slots and other processes compete. 6: local limit/count, kernel file accounting/scope, filesystem capacity/link-retention respectively; no indiscriminate limit raise, sysctl tuning or truncation. 7: illustrative total 5/4 and below-limit 4/3 repeated three times, parent unchanged; collector and shell internal FDs may affect count. 8: return near baseline supports bounded pooling but does not establish universal leak absence; repeat equivalent cycles and drain, track errors and exact identity.

## 15. Mastery verification and downstream transition

Before advancing, explain in your own words the difference between FD, open description, inode and PID; interpret soft versus hard limits and both error codes; calculate headroom using occupied eligible numbers; demonstrate controlled opening and closing in the owned child with no parent change; and produce one evidence-backed hypothesis with alternative explanation and remediation/verification plan. The safety gates (no unrelated PID inspection, no exhaustion, no host changes, no elevation) are mandatory. A simulated alternative demonstrates analytical understanding but leaves the practical gate PENDING until an authorized execution is completed. Missing evidence must be recorded, not fabricated. No learner mastery is asserted by the author's technical test.

This closes the designed SC04 sequence. Later Lab 04 integrates safe descriptor and disk-capacity diagnosis; incident triage and remediation lessons reuse the error/scope/verification approach. The next scheduled lesson is SC05's `17-lsblk-lspci-lsusb-and-hardware-inventory.md` (19/66), not numerical filename 20. Use local `help ulimit`, `man 5 proc_pid_fd`, `man 5 proc_pid_fdinfo`, `man 2 getrlimit`, `man 2 open`, and `man 5 proc_pid_limits` when available to check your installed interfaces. Source research and author-side checks are kept in the separate review report.
