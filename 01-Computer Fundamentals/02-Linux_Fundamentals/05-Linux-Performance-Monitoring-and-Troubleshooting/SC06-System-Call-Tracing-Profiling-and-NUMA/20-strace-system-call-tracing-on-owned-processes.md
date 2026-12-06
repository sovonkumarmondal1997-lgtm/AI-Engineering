# 20 — strace: System Call Tracing on Owned Processes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC06-System-Call-Tracing-Profiling-and-NUMA/`  
**Study sequence:** 23/66; original filename 20.  
**Level:** Beginner to advanced foundational Linux engineering.

## 1. Purpose, prerequisites and outcomes

A data preprocessing worker exits immediately. CPU usage is low and memory is available. The application says it cannot initialize its dataset. Which operating-system operation failed? Did it try to open a missing configuration, encounter an access restriction, fail to establish a connection, or wait for another process? System-call tracing supplies evidence at a different boundary from resource monitoring. It is useful for explaining what an application actually requested from the kernel, not for directly measuring its uninstrumented performance or reading its internal business logic.

Reuse [02 — measurement](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [04 — process identity](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [09 — procfs](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [18 — open files](../SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md), [19 — descriptor limits](../SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) and [26 — kernel logs](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md). Reuse Stage 0 operating-system, user/kernel mode and program-runtime fundamentals; Module 01 quoting, redirection and exit status; Module 02 path resolution and permissions; Module 04 connection and socket basics. These topics are prerequisites, not new comprehensive courses.

Entry check: explain the difference between a PID and FD, an absolute and relative path, user and kernel mode, a command exit status and an error message. Explain why a process with low CPU utilization might be waiting. If you cannot answer, revisit the relevant prerequisite first.

By the end, identify syscall names, arguments, return values, errno symbols and signals; explain how a tracer observes a controlled child; select a narrow trace; interpret file, process, network and waiting operations; distinguish launch and attachment authorization; interpret timings and summaries; correlate a failure with application symptoms; sanitize evidence; perform positive and negative controls; and state what remains unverified. This is not an application penetration test, production profiling guide or permission-bypass tutorial.

## 2. System calls: the application–kernel boundary

An application runs most of its instructions in user mode. To request protected OS services it can cross the system-call interface, using an architecture-specific ABI. The kernel validates arguments, checks applicable permissions and resources, performs or schedules work, and returns a result. A syscall is not the same as a shell command, a language function or a CPU instruction. The C library usually translates kernel error conventions to a caller-visible return value and `errno`. Python exceptions may wrap these errors. A single library call can issue multiple system calls, and a buffered library operation can sometimes issue none. A library `open()` wrapper on modern Linux may invoke `openat()`; a clock function may use the vDSO rather than trap into the kernel. A trace therefore cannot be treated as a complete list of application functions.

```text
ILLUSTRATIVE — application request path
 Python data reader / C application / shell command
             | library or runtime wrapper
             v
      system-call ABI (number, arguments)
 ------------ user / kernel boundary ------------
      kernel validation and dispatch
             | VFS / scheduler / network stack / memory
             v
      return value or error -> wrapper -> application
```

For an ordinary open operation, a nonnegative result identifies the opened FD, including FD 0 if available. For `read`, a positive result counts bytes actually read; zero for a nonzero request on an ordinary file indicates EOF; a short successful read is not automatically an error. `close` releases a descriptor reference, not necessarily the file itself. Different syscalls have different result contracts. Never generalize that every positive value is an error or every zero means bytes transferred. `errno` is meaningful when the applicable interface reports failure; stale errno after success is not proof of failure.

## 3. What strace does internally

`strace` is a Linux diagnostic program that decodes system calls and signal events for traced tasks. In the conventional ptrace mechanism the tracer coordinates with the kernel to observe tracee stops at syscall entry and exit, obtains argument and result information, and resumes execution. The tracer may inspect registers and relevant tracee memory to render strings or structures. Linux tracing is per thread; an application can have several threads and children. Implementation optimizations and architecture-specific decoding vary. A tracer can alter scheduling and timing even when the user asks for observation only. This is active instrumentation, not passive counter polling.

```text
ILLUSTRATIVE — simplified launch and observation
 shell -> strace -> new controlled tracee
                   tracee requests openat
                   kernel stops/notifies tracer
             tracer decodes selected entry
                   kernel executes request
                   kernel reports completion/stop
             tracer decodes result and resumes tracee
                   tracee handles result and exits
             tracer records outcome and returns
```

The actual stop sequence includes exec events, signals, thread events and platform details not represented here. A trace can show missing file paths, failed permission checks, connection errors and calls that spend a long time waiting. It does not directly report Python function execution, GPU kernels, device IOPS, CPU cache misses or application-level correctness. Use resource measurements and application logs as independent evidence. Unlike `lsof`, which inventories currently visible references, strace can show attempts that failed before any descriptor existed and short-lived opens that inventory sampling missed. Unlike `iostat`, syscall duration does not isolate physical disk latency.

## 4. Reading a trace record

The following is the original roadmap's **SIMULATED** fallback, not a real trace:

```text
openat(AT_FDCWD, "./absent-fixture.txt", O_RDONLY) = -1 ENOENT
```

| Component | Meaning |
|---|---|
| `openat` | System-call name |
| `AT_FDCWD` | Resolve a relative pathname using the tracee's current working directory |
| `"./absent-fixture.txt"` | Target pathname as decoded by the tracer |
| `O_RDONLY` | Request read-only access |
| `-1` | Displayed failure result |
| `ENOENT` | A required pathname component was absent or resolution encountered a dangling link, among applicable conditions |

A real version may append an explanatory error string and show different spacing or flags. This line supports a missing-path hypothesis only for the indicated operation and process context. It does not prove the file never existed, identify why it is missing, or establish that it is the reason the whole service stopped. `AT_FDCWD` does not mean the investigator's working directory when attaching to another task. An absolute path ignores the directory-FD argument for ordinary `openat` path resolution. Relative paths can also be resolved against an explicit open directory FD.

Additional **ILLUSTRATIVE**, deliberately simplified records (not a single trace):

```text
openat(AT_FDCWD, "./optional.conf", O_RDONLY) = -1 ENOENT (No such file or directory)
openat(AT_FDCWD, "./default.conf", O_RDONLY) = 3
read(3, "abc\n", 4096) = 4
read(3, "", 4096) = 0
close(3) = 0
openat(AT_FDCWD, "./restricted.txt", O_RDONLY) = -1 EACCES (Permission denied)
```

The first failure may be an expected fallback. The successful default open, read and close support that interpretation; application output must still confirm intended behavior. The second failure suggests a permissions or search-access investigation. Do not make permission changes based solely on one error. In a multi-thread trace, identify task IDs and chronological context before linking an FD number to a later call: the same number may be reused or may refer to different resources in different processes. Calls can appear as `<unfinished ...>` and later `<... name resumed>` when interleaved. An unfinished entry is not by itself an indefinitely blocked operation. Signals are separate records, and interrupted/restarted syscalls can produce internal restart markers. Exit markers and wrapper status are distinct from individual syscall return values.

## 5. System-call families for practical diagnosis

| Family | Examples | What an observation may establish | Important limitation |
|---|---|---|---|
| File lookup | `openat`, `openat2`, `newfstatat`, `statx`, `access` | path requested, metadata probe, access error | probing optional paths is normal; `access` and later `open` need not agree |
| File/descriptor I/O | `read`, `write`, `close`, `lseek`, `fsync`, `pread64` | byte counts, descriptor use, sync request | buffered I/O and cache effects; elapsed time is not physical media service time |
| Process lifecycle | `clone`, `clone3`, `fork`, `vfork`, `execve`, `wait4`, `exit_group` | creation, program replacement, child wait or exit | actual names vary by ABI and libc; exec does not itself create a new PID |
| Memory | `mmap`, `munmap`, `brk`, `mprotect` | mapping, allocation or protection requests | mapping length is not RSS; user-space allocation can reuse existing memory |
| Networking | `socket`, `connect`, `bind`, `listen`, `accept4`, `sendto`, `recvfrom` | socket setup, connection attempts, errors or returned bytes | no application health guarantee; address and payload privacy |
| Waiting | `poll`, `ppoll`, `epoll_wait`, `futex`, `clock_nanosleep` | waiting for events, lock-related activity or sleep | long waits may be intended; cannot establish deadlock or I/O bottleneck alone |

A successful `execve` replaces the program image rather than returning to the original program. A successful `connect` on a stream socket is not proof of an HTTP or model inference response. A nonblocking connection may initially report `EINPROGRESS`; subsequent readiness and socket error state determine the final result. `EAGAIN` may be a normal retry condition. A `futex` wait can reflect synchronization, not necessarily a defect. The next step is to compare observed behavior with the program's expected contract.

| errno | Typical investigative direction (not a complete definition) |
|---|---|
| `ENOENT` | Path resolution, missing interpreter, missing dependency, wrong working directory |
| `EACCES` | File mode, ancestor search permissions, ACLs, security policy |
| `EPERM` | Operation not permitted by applicable policy or capability checks |
| `EMFILE` / `ENFILE` | Process descriptor limit / system-wide open-file accounting; reuse lesson 19 |
| `ECONNREFUSED` | Listener or endpoint rejection; confirm correct namespace, address and port |
| `ETIMEDOUT` | Timeout along the attempted operation; compare client and network evidence |
| `EADDRINUSE` | Address already in use during a bind; investigate authorized listener ownership |
| `EINTR` | Signal interruption; determine whether retry is appropriate |
| `ENOSYS` | Unsupported syscall or emulation/policy behavior; look for intended fallback |

Read `man 2 open`, `man 2 read`, `man 2 connect` and `man 2 execve` locally for exact interface-specific contracts. Do not infer error numbers from textual translations; use symbolic names and architecture-aware documentation.

## 6. Command selection and interpretation

The basic launch form is `strace [options] -- command [arguments]`. For this lesson, use only a new synthetic command with a fixed scope. `--` separates tracer options from the target command. The ordinary trace stream is stderr unless redirected with `-o`; application stdout and stderr are separate streams. The output file is not the command's stdout. Do not use broad attachment or shell expansion over process IDs.

| Option | Purpose | Scope / limitation |
|---|---|---|
| `-V`, `-h` | Version and help | Check the installed version and supported options before admission |
| `-o trace.txt` | Trace destination | Private, newly created directory; avoid overwriting previous evidence |
| `-e trace=openat,close` | Select two named call types | Other calls may still happen and signals/exit events may still appear |
| `-e trace=%file` | File-related syscall class | Wider visibility; conceptual only here |
| `-e trace=%process` / `%network` | Lifecycle or networking class | Version-dependent selection; potential sensitive data |
| `-f` | Follow descendants created by traced tasks; attachment has thread implications | Broader scope; not used in the guided exercise |
| `-ff` with `-o` | Separate trace files by task | More files and privacy/retention burden |
| `-p PID` | Attach to a currently running task | Syntax awareness only; not executable in this lesson |
| `-tt`, `-ttt`, `-r`, `-T` | Absolute, epoch, relative-entry or per-call duration timing | See Section 7 |
| `-c`, `-C`, `-w` | Summary, combined output, wall-time summary | Different time basis; see Section 7 |
| `-s N` | Limit decoded string display | Not a privacy guarantee; pathnames are not subject to the ordinary string limit |

Use the exact roadmap filter `-e trace=openat,close`; do not add `read`, `write`, environment expansion, verbose structures or full descriptor decoding in the guided run. A filter reduces logged content; it does not guarantee that omitted calls have no tracing cost. Modern implementations may optimize some filtering but do not assume such optimizations or enable them for this exercise. A syscall absent from the log might be excluded, occur in another task, use a different ABI name, or happen outside the trace window. If the supplied filter doesn't show the expected call, record the gap; use the offline example rather than silently widening scope. Read `man strace` for local details. The option table is reference knowledge, not permission to run every variant.

### 6.1 Launch versus attachment

Launching a new owned command establishes an explicit process relationship and a known start, input and end. Attachment to an already-running service is a different operation: it can pause threads, perturb time-sensitive execution, disclose sensitive memory-backed arguments, change behavior and be denied even for the same UID. Conceptually the syntax is `strace -p PID`; `PID` is a placeholder, not an instruction to select a live target. Before any separately authorized professional attachment, obtain the service owner's approval, specify process identity (PID, start time, UID, namespace, expected executable), define a narrow filter and collection duration, assess service impact and detach/verify health under the approved change procedure. Recheck identity before action to reduce PID-reuse errors; it is not an atomic guarantee. Attachment is explicitly excluded from this lab. Do not use sudo, modify ptrace scope, grant capabilities, disable seccomp or manipulate tracee execution to obtain access. Do not use fault injection or signal manipulation.

Kernel credential checks, dumpability, capabilities in relevant user namespaces, security modules such as Yama, ptrace restrictions, seccomp and container policy can all affect tracing. Parent/child tracing is often more permissible than attaching, but it is not guaranteed. A denial is a valid observation and not an invitation to bypass policy. If you cannot establish a disposable private environment, use the offline exercise. Ownership alone is insufficient if the process contains customer data or credentials.

## 7. Time, counts and overhead

A trace timestamp describes an observation under instrumentation. `-tt` adds wall-clock time with subsecond precision; `-ttt` uses epoch seconds; `-r` gives differences between successive call entries using a monotonic time basis in documented versions; `-T` displays the duration between entry and exit of each call. These are not interchangeable. Wall clocks can move. Record UTC or an explicit zone, host/boot scope and clock basis. An entry-to-entry difference includes work between calls and previous-call time. An entry-to-exit duration may include waiting, scheduling, kernel work and observer effects. Precision printed is not measurement accuracy.

**ILLUSTRATIVE**: `openat` enters at 10:00:00.100000 and completes 0.002000 s later; the next `close` enters at 10:00:00.105000. The open duration is 2 ms, while entry-to-entry interval is 5 ms. The remaining 3 ms is time between those observed boundaries, not necessarily application CPU execution. A traced `poll` duration of 0.200 s is 200 ms, not proof of 200 ms of disk activity. A user-space loop can be CPU-bound with almost no syscalls.

The `-c` summary normally reports estimated cumulative system (kernel CPU) time by selected syscall, not elapsed application time. `-w` with summary mode changes to elapsed syscall duration. `-C` also produces ordinary records. Call counts and errors are associated with the selected trace scope, not all application requests. When descendants are followed, totals can aggregate concurrent work; sum of durations can exceed elapsed wall time. The estimator and trace overhead vary. Averages do not establish tail latency.

**SIMULATED summary** — deliberately chosen values in a single time basis (system CPU time):

| Syscall | Total time (s) | Calls | Errors | Mean time (µs/call) | Share of selected time |
|---|---:|---:|---:|---:|---:|
| openat | 0.0012 | 6 | 2 | 200 | 60% |
| close | 0.0008 | 4 | 0 | 200 | 40% |
| Total | 0.0020 | 10 | 2 | 200 | 100% |

Compute `0.0012 × 1,000,000 / 6 = 200 µs/call`. Total error fraction = `2/10 × 100 = 20%`; open-only error fraction = `2/6 × 100 ≈ 33.33%`. This is not the application failure rate. The six opens and four closes can have a valid lifecycle; successful descriptors may be closed by other calls or process exit, and the summary alone does not prove a leak.

For a hypothetical identical task, the median untraced elapsed time is 0.040 s and the median traced elapsed time is 0.060 s. Difference = 20 ms; relative increase = `(0.060 − 0.040)/0.040 × 100 = 50%`; ratio = 1.5×. These are **SIMULATED** teaching measurements, not a benchmark. Compare three or more equivalent bounded runs with the same input, output verification, environment, timing scope and warm-up plan; record median, range and noise. Never attribute all difference to tracer CPU time. If baseline is zero or missing, relative increase is undefined. Lesson 21 owns repeatable timing; do not expand this exercise into stress benchmarking.

## 8. Laboratory admission and evidence policy

Use a disposable Linux VM or explicitly admitted isolated Linux lab with an ordinary non-root account. Confirm trusted local tool binaries, sufficient private scratch space, Bash and GNU coreutils, no sensitive environment or workload, no production processes, and authorization for tracing your own new child. The `--admitted` flag acknowledges these conditions; it does not verify isolation or confer permission. Do not install tools, change security settings, scan processes, attach to other tasks, trace real data, initiate network calls or use elevated privileges. If the tool is absent, use the control and offline fallback. Stop if permission denied, unexpected output or children, timeout, trace growth, wrong fixture identity or privacy concern. Use a new private directory and restrictive umask. The guided test is small: one eight-byte file, two untraced controls, at most two trace launches of fixed `cat`, five seconds per launch with a one-second termination grace; a per-file size limit guards regular output. These bounds are not a guarantee against a stalled kernel or all resource use. No `-f`, no attach, no real service or destructive operation. If interruption leaves a lab child or private files, follow the approved VM cleanup procedure; do not target unrelated PIDs. A shell trap cannot handle all termination conditions.

Evidence vocabulary: OBSERVED means actual command plus scope, time, status and output; SIMULATED or ILLUSTRATIVE is authored teaching input; CALCULATED is derived from explicitly identified inputs; HYPOTHESIS is a testable explanation; VERIFIED FINDING is supported within a defined evidence boundary; BLOCKED/UNKNOWN means unmeasured or unavailable. Record tool version, UTC start/end, namespace scope, exact command, exit status and sanitized selected records. Missing records are not zero failures. Never paste raw traces, credentials, usernames, private filesystem locations, IPs or environment variables into a shared report. Narrow filters and short strings are not redaction. Keep only an allowlisted synthetic line and permitted aggregate status; remove private outputs after review.

## 9. Guided practical — missing file and positive control

Save the following as `owned-trace-lab.sh` in your private workspace. Run `bash -n owned-trace-lab.sh`, then `bash owned-trace-lab.sh --admitted` only after admission. The script uses an isolated directory, a missing target and a known existing file. It first checks the actual untraced behavior, then runs the exact roadmap trace form with additional file-size and timeout guards. It does not require root. The helper's trace status is the timeout/tracer wrapper status, not independently captured child exit status. Check both expected selected line and normal exit marker before crediting the live gate. An unknown output format safely remains incomplete. The generated trace never needs to be shared in full.

```bash
#!/usr/bin/env bash
set -u
umask 077
export LC_ALL=C TZ=UTC
if (( EUID == 0 )) || [[ $# != 1 || ${1-} != --admitted ]]; then
    printf '%s\n' 'REFUSED: ordinary user and explicit lab admission required' >&2
    exit 2
fi
for cmd in mktemp rm rmdir cat timeout grep cmp date; do
    command -v "$cmd" >/dev/null 2>&1 || { printf 'BLOCKED: %s missing\n' "$cmd"; exit 3; }
done
work=$(mktemp -d) || exit 3
cleanup() {
    local rc=$?
    trap - EXIT
    cd / || exit 4
    if ! rm -f -- "$work"/{present-fixture.txt,negative.out,negative.err,positive.out,positive.err,trace.txt,trace-present.txt,traced-negative.out,traced-negative.err,traced-positive.out,traced-positive.err} || ! rmdir -- "$work"; then
        printf '%s\n' 'INCOMPLETE: private lab cleanup failed' >&2
        exit 4
    fi
    printf 'end_utc=%s\n' "$(date -u +%FT%TZ)"
    printf '%s\n' 'cleanup=verified'
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
cd "$work" || exit 3
printf 'start_utc=%s\n' "$(date -u +%FT%TZ)"
[[ ! -e ./absent-fixture.txt && ! -L ./absent-fixture.txt ]] || exit 4
printf 'fixture\n' > present-fixture.txt || exit 4
# Explicit status capture: an expected nonzero result must not abort the lab.
timeout -k 1s 5s cat ./absent-fixture.txt >negative.out 2>negative.err
neg=$?
timeout -k 1s 5s cat ./present-fixture.txt >positive.out 2>positive.err
pos=$?
printf 'untraced_missing=%d untraced_present=%d\n' "$neg" "$pos"
if [[ $neg != 1 || $pos != 0 || -s negative.out || -s positive.err ]] ||
   ! grep -Fq 'No such file or directory' negative.err ||
   ! cmp -s present-fixture.txt positive.out; then
    printf '%s\n' 'INCOMPLETE: baseline control failed'; exit 4
fi
printf '%s\n' 'baseline_controls=verified'
if ! command -v strace >/dev/null 2>&1; then
    printf '%s\n' 'BLOCKED: strace unavailable; use simulated fallback'
    exit 3
fi
version=$(timeout -k 1s 5s strace -V) || { printf '%s\n' 'INCOMPLETE: version probe failed'; exit 4; }
printf '%s\n' "${version%%$'\n'*}"
# Restrict regular-file output size in disposable subshells only.
( ulimit -f 128 || exit 4
  timeout -k 1s 5s strace -o trace.txt -e trace=openat,close -- cat ./absent-fixture.txt
) >traced-negative.out 2>traced-negative.err
trneg=$?
printf 'traced_missing_wrapper=%d\n' "$trneg"
# Publish only a fixed allowlisted finding, not full trace contents.
if [[ $trneg != 1 || -s traced-negative.out || ! -f trace.txt ]] ||
   ! grep -Eq '^openat\(AT_FDCWD, "\./absent-fixture\.txt", O_RDONLY(\|[A-Z0-9_]+)*\)[[:space:]]*=[[:space:]]*-1 ENOENT([[:space:]]|$)' trace.txt ||
   ! grep -Fxq '+++ exited with 1 +++' trace.txt ||
   ! grep -Fq 'No such file or directory' traced-negative.err; then
    printf '%s\n' 'INCOMPLETE: negative trace not verified'; exit 4
fi
printf '%s\n' 'selected_missing_open=ENOENT (matched synthetic target)'
( ulimit -f 128 || exit 4
  timeout -k 1s 5s strace -o trace-present.txt -e trace=openat,close -- cat ./present-fixture.txt
) >traced-positive.out 2>traced-positive.err
trpos=$?
printf 'traced_present_wrapper=%d\n' "$trpos"
if [[ $trpos != 0 || ! -f trace-present.txt || -s traced-positive.err ]] ||
   ! cmp -s present-fixture.txt traced-positive.out ||
   ! grep -Eq '^openat\(AT_FDCWD, "\./present-fixture\.txt", O_RDONLY(\|[A-Z0-9_]+)*\)[[:space:]]*=[[:space:]]*[0-9]+([[:space:]]|$)' trace-present.txt ||
   ! grep -Fxq '+++ exited with 0 +++' trace-present.txt; then
    printf '%s\n' 'INCOMPLETE: positive trace not verified'; exit 4
fi
printf '%s\n' 'selected_present_open=success (matched synthetic target)'
printf '%s\n' 'live_controls=verified'
```

GNU Bash `ulimit -f 128` uses the shell's applicable file-size units (normally 1024-byte units for this shell outside POSIX mode); it is a per-file limit, not a total disk quota. `timeout` can return 124 when the deadline is reached, 125 for its own failure, 126/127 for command invocation problems, or signal-derived statuses such as 137; status alone can be ambiguous if a command returns the same number. `strace` ordinarily propagates the launched command's exit status when tracing succeeds. A tracer failure may also be nonzero; distinguish it with positive/negative evidence and output. This controlled script treats any deviation as incomplete, stops after a failed negative trace and deletes only its known private files. Exit 0 means both trace controls passed, 2 means refusal, 3 unavailable, 4 incomplete or cleanup failed. The normal untraced failure is expected, not a script failure. `bash -n` only validates syntax, not behavior. Capture the script status immediately with `rc=$?` in an interactive shell without errexit; print it with `printf '%s\n' "$rc"`. The exact observed results depend on version, locale and platform. If a live trace cannot be confirmed, record the missing condition and continue only with the offline gate. A verified baseline does not prove a syscall observation.

The live success branch requires both target path evidence and the corresponding application behavior. This intentionally does not try to pair all descriptor operations or infer close status from an unrelated line. To manually analyze, use only the synthetic selected path in the private directory before cleanup in an independently approved lab; the automated script intentionally retains no raw trace. Record the fixed sanitized finding and exit markers. Do not alter the script to attach or reveal unrelated paths. A future approved timed trial uses new private files, same known input and output comparison; defer measurement to lesson 21.

## 10. Offline practical — analyze the roadmap fallback

If tracing is unavailable, retain the original example in Section 4 as SIMULATED. It has no recorded PID, timestamp, call duration or exit marker; do not assign observed values. Combine it conceptually with the original Fixture C from the roadmap, reproduced unchanged below. These are supplied invented service records, not output from the preceding script or a correlated live trace.

```text
2026-01-01T10:00:00Z lab-perf baseline: health=ok, configured port P, response contract satisfied
2026-01-01T10:00:05Z lab-perf change: synthetic config points to an absent fixture path
2026-01-01T10:00:06Z lab-perf result=exit-code, exit=1, message="missing fixture"
2026-01-01T10:00:07Z client: connection refused on expected private loopback port
2026-01-01T10:00:10Z inventory: no listener on port P, own path check fails
2026-01-01T10:00:15Z remediation: restore known-good synthetic path
2026-01-01T10:00:16Z lab-perf result=success, listener returns expected JSON
2026-01-01T10:00:20Z independent client: 5/5 health checks pass, no new lab errors
```

`P` is symbolic. The change precedes the reported service failure by 1 s, and connection refusal by 2 s. From refusal to reported success = 9 s; from restore to reported success = 1 s; from success to independent check = 4 s. Actual outage start and end are not known from these sampled events. The trace example is consistent with the missing-file branch, but its missing timestamp and identity prevent a verified temporal join. The reported path check and absence of a listener support the service startup hypothesis; a competing hypothesis is an already-bound address in a different case. The recovery evidence in this fixture is simulated; there is no actual service action in this lesson.

### 10.1 Calculate a summary without pretending to parse arbitrary strace output

The following self-contained Python 3 exercise (standard library only) uses the simulated summary from Section 7. Save as `trace-summary-fixture.py`. Run `python3 trace-summary-fixture.py` in the admitted private environment. The schema is intentionally structured and does not accept a real trace file. It rejects malformed or inconsistent rows instead of silently reporting a rate. It uses integer microseconds to avoid float rounding during input validation. Python is a convenient analytical implementation, not a prerequisite for the shell lab; you can reproduce the same arithmetic by hand if Python is unavailable. It does not access /proc, devices, networks, processes or real traces.

```python
from fractions import Fraction


def analyze(rows):
    if not isinstance(rows, (list, tuple)) or len(rows) != 2:
        raise ValueError("expected exactly two summary rows")
    result = {}
    for row in rows:
        if not isinstance(row, (list, tuple)) or len(row) != 4:
            raise ValueError("expected (name, microseconds, calls, errors)")
        name, micros, calls, errors = row
        if not isinstance(name, str) or name not in {"openat", "close"} or name in result:
            raise ValueError("unexpected or duplicate name")
        if any(type(x) is not int or not 0 <= x <= 10**12
               for x in (micros, calls, errors)):
            raise ValueError("invalid integer input")
        if errors > calls or (calls == 0 and micros != 0):
            raise ValueError("inconsistent counts or time")
        result[name] = (micros, calls, errors)
    total_us = sum(r[0] for r in result.values())
    total_calls = sum(r[1] for r in result.values())
    total_errors = sum(r[2] for r in result.values())
    return {
        "total_us": total_us, "total_calls": total_calls,
        "total_errors": total_errors,
        "error_pct": Fraction(100 * total_errors, total_calls) if total_calls else None,
        "rows": {name: {
            "mean_us": Fraction(micros, calls) if calls else None,
            "time_pct": Fraction(100 * micros, total_us) if total_us else None,
        } for name, (micros, calls, errors) in result.items()},
    }


def display(value):
    return "NA" if value is None else f"{float(value):.2f}"


if __name__ == "__main__":
    data = [("openat", 1200, 6, 2), ("close", 800, 4, 0)]
    summary = analyze(data)
    print("SIMULATED INPUT; CALCULATED OUTPUT; not a live trace")
    print(f"total_us={summary['total_us']} calls={summary['total_calls']} "
          f"errors={summary['total_errors']} error_pct={display(summary['error_pct'])}")
    for name, row in summary["rows"].items():
        print(f"{name}: mean_us={display(row['mean_us'])} "
              f"time_pct={display(row['time_pct'])}")
```

Expected CALCULATED output: total 2000 µs, 10 calls, 2 errors, error fraction 20.00%; both call means 200.00 µs; shares 60.00% and 40.00%. A row with zero calls and zero time may appear in the teaching schema; mean is NA, not 0. If all selected time is zero, time shares are NA. This schema cannot infer success of a program, handle actual trace formatting, or recover missing timestamps. Real summary formats differ by version; preserve original provenance and units. Never feed an unreviewed production trace to this exercise. Record actual Python execution separately from synthetic input; if you only calculate manually, label that as CALCULATED and do not claim execution.

## 11. Six diagnostic case studies — simulated, not live workload evidence

### Case 1 — Missing dataset path

A worker fails with a missing-dataset message. Its authorized synthetic trace contains the original ENOENT open record. First check the configured target, current working directory, path components and expected fixture. A competing hypothesis is an optional library probe followed by another fatal operation. Compare the exact path with the application's error, then run a known-existing positive control. Restore the correct known-good fixture under approved procedure, validate the expected records and recheck output. Do not create an empty dataset merely to silence ENOENT. A successful open can still read invalid data.

### Case 2 — Permission error despite file existence

**SIMULATED:** `openat(AT_FDCWD, "./restricted.txt", O_RDONLY) = -1 EACCES`. The file exists in the assumed scope. Check process credentials, directory traversal, file access modes, ACLs, mount and security context using authorized metadata. The file's owner is not necessarily the executing identity. Do not run as root or recursively make permissions world-writable. If the cause is a known deployment access mismatch, an approved minimal permission correction with original settings retained and a functional test is preferable to broad changes. No actual permission denial is generated here.

### Case 3 — Failed local service connection

**SIMULATED:** an owned client's connect to its private loopback endpoint returns `ECONNREFUSED`. Check the service's startup result and expected listening endpoint in the same network namespace. Fixture C supports the missing-config branch, not a universal explanation of refused connections. A bind returning EADDRINUSE supports investigating an address conflict in a different scenario. Do not contact a real external endpoint or terminate an existing listener. Restore approved config, then verify the expected response body, not just successful connect. If connect first reports EINPROGRESS, wait for the application to report the eventual result; initial progress does not prove failure.

### Case 4 — Long wait during preprocessing

**SIMULATED:** one `poll` call returns zero after 0.200 s under trace, and progress is temporarily flat. A zero poll result indicates timeout with no selected readiness, not necessarily a broken system. A long futex wait may be normal worker coordination. Compare untraced progress, process state and resource pressure. Storage latency, network wait, timer sleep, lock contention and backpressure are competing hypotheses. Check the expected timeout contract. Do not infer CPU or disk saturation from one elapsed syscall duration. Avoid attaching to the real worker to reproduce it; use approved telemetry and a synthetic reproduction.

### Case 5 — Many errors but successful startup

**SIMULATED:** a loader probes several optional paths with ENOENT, finds a default, and the workload produces its expected result with status 0. The summary shows 2 failures among 10 selected calls (20%). Failures may be part of discovery. Inspect only the relevant synthetic path and verify the final functional result. Changing configuration to suppress expected optional probes may not improve performance. If investigating overhead, measure the identical untraced task repeatedly first. An error count is not a count of failed user requests.

### Case 6 — Descriptor leak hypothesis versus normal close

**SIMULATED:** repeated opens succeed, and a narrowly selected trace lacks a matching close for one descriptor. The process exits afterward. An omitted call, FD reuse, child/other-thread operations or implicit closure on exit could explain the gap. Use lesson 19's bounded descriptor-count trends and compare resource-limit errors within the same process identity. The trace alone cannot prove a leak. If an owned test reproduces increasing descriptor occupancy across comparable tasks, identify the resource lifecycle and fix it in the application; confirm counts stabilize and functional output remains correct. Do not raise host limits merely because an EMFILE record appears.

## 12. Engineering workflow, trade-offs and recovery

1. **Define symptom and expected contract.** Example: one known file should be read and the expected eight bytes returned. Preserve the observed error, scope, time and expected behavior before intervention.
2. **Establish identity and authorization.** Use prior process inspection knowledge only within the admitted scope. Prefer new finite synthetic launches. Record UID, process relationship, executable, namespace and input; do not expose private details in shared output.
3. **Select minimal observation.** Pick the syscall family tied to the symptom. First collect untraced control output. A missing path does not require capturing full buffers or environment. Set stop bounds and protect private evidence.
4. **Collect and distinguish evidence.** Validate exit status, target identity and matching trace record. If unavailable, report BLOCKED; an offline example is not a replacement for a real syscall. Record start/end and version, distinguish application exit and wrapper failure.
5. **Test at least one alternative.** Optional lookup versus mandatory file; incorrect cwd versus missing file; permission error versus security policy; listener failure versus wrong namespace; intended wait versus bottleneck.
6. **Choose authorized recovery.** Propose a specific reversible correction, owner, baseline, backup or config snapshot, rollback condition and functional check. This lesson performs no service recovery beyond the private positive fixture; for real services require approval. Do not modify tracing policy as a diagnostic fix.
7. **Verify independently and clean up.** Compare equivalent untraced outputs, errors, workload progress and resource measures. Record negative evidence and residual uncertainty. Ensure the synthetic task exits and scratch files are removed; check that no unauthorized side effects occurred.

| Tool or technique | Best use | Trade-off |
|---|---|---|
| Application logging | semantic context, expected output | may omit failed low-level operation or include sensitive data |
| `strace` | specific user/kernel interactions | overhead, finite selected visibility, policy and disclosure risk |
| `lsof` or procfs FD metadata | current resource references | transient events can be missed |
| `pidstat` / `iostat` | task and device activity | cannot by themselves identify a specific syscall or missing filename |
| Untraced `time` | end-to-end task duration | does not isolate causal mechanism |
| Kernel log inspection | subsystem events | missing log not proof no event occurred |

AI applications: an ingestion worker may fail before any GPU work because a dataset index is missing; an inference worker may wait for a local socket; preprocessing may open and close excessive tiny files. Select an isolated reproduction using synthetic data. Do not trace proprietary model weights, customer records, API credentials, secrets or network payloads. Tracing cost grows with call frequency and output scope; logs cost storage, review time and retention risk. Narrowing capture improves evidence efficiency but does not guarantee lower overhead. For repeatable optimization measure untraced baseline and follow-up under equivalent conditions. Lesson 21 covers timing and Lesson 22 hardware counters; distributed tracing and GPU profiling belong to later scopes.

### Evidence record template

| Field | Learner entry |
|---|---|
| Admission and scope | private lab, own new child, no attach, ordinary UID |
| Version / platform | kernel, architecture, shell, tool version or unavailable |
| Time and identity | UTC start/end, synthetic fixture, process relationship, namespace scope |
| Exact command and filter | include timeout and output destination |
| Untraced negative / positive | exit statuses, path verification, expected byte/content check |
| Traced negative / positive | wrapper statuses, matched target and exit evidence, or BLOCKED |
| Evidence classification | OBSERVED vs SIMULATED vs CALCULATED, with provenance |
| Hypothesis / alternative | why the selected call relates to the symptom and a competing explanation |
| Proposed recovery / rollback | approved minimal change, verification and owner |
| Limitations and cleanup | unknown fields, timing distortion, privacy review, cleanup status |

Example conclusion format: "The simulated ENOENT record identifies a missing-path operation. It is consistent with Fixture C but cannot be joined to the fixture's times or PID. The live gate is pending. In my observed untraced positive control the expected bytes were verified; this does not prove the specific syscall used." Substitute only observations you actually obtained.

## 13. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| A failed syscall always means the application failed | Check the application exit and contract; optional probes may be expected |
| Every library function appears as a syscall | Runtime buffering, vDSO and user-space computation may not cross the kernel boundary |
| An open return of 0 means failure | FD 0 can be valid; use the interface-specific return contract |
| Long syscall = disk latency | It may include scheduling, network, synchronization or intentional waiting |
| `-c` percent is percent of end-to-end execution time | Default is selected estimated system CPU time share; `-w` changes basis |
| `-T` and `-r` are identical | Duration and entry-to-entry gap are different |
| Count of error records equals failed user requests | The scopes and denominators differ |
| Filter means omitted calls never occurred | The filter selects displayed records; absence is not nonoccurrence |
| Same UID means attach permission | Policy, dumpability and isolation can deny it; no attach here |
| A short string limit guarantees redaction | Paths and other fields can still contain sensitive identifiers |
| Increase privileges if tracing fails | Stop, record BLOCKED, use authorized offline material |
| A trace exit status of 1 proves ENOENT | Wrapper failures can also be nonzero; require matching record and control |
| Sum of per-thread durations equals elapsed | Concurrent activity can overlap |
| Traced and untraced durations are directly interchangeable | Instrumentation changes behavior; benchmark separately |

## 14. Independent practice and answer guide

Complete the tasks without copying the answers. No external service or real process attachment is necessary. All supplied records are illustrative or simulated unless you produce your own admitted observations.

1. Annotate the original `openat` line with syscall, cwd interpretation, access mode, result and errno. State two explanations for the missing path.
2. An open returns 0, a read requests 4096 bytes and returns 128, then a nonzero request returns 0. Interpret each result and total bytes returned. Explain why the last return is not itself a failure.
3. Choose a narrow command to diagnose the missing fixture in a new private lab. Explain `--`, `-o`, `-e` and timeout; distinguish target status from wrapper error. State what to do if denied.
4. **SIMULATED** `openat` begins at 10:00:01.010 and lasts 0.004 s; `close` begins at 10:00:01.020. Calculate duration, entry gap and residual interval. Explain why residual isn't exact user CPU time.
5. A summary reports 2500 µs over 10 opens, 500 µs over 5 closes and 3 open errors. Compute both mean durations, total calls, time shares and error fraction. State the time-basis assumption. If all time values are zero, what happens to shares?
6. Three **SIMULATED** untraced durations are 39, 40, 41 ms and traced durations 58, 60, 63 ms with verified equal outputs. Calculate medians, ranges, absolute median difference, relative increase and ratio. Do not claim this is actual overhead.
7. Explain how to investigate the permission and refused-connection cases with two independent observations each. Propose a safe alternative hypothesis, reversible remediation and recovery check. No real network connection or permission change is needed.
8. Run the guided private exercise if admitted; otherwise execute or manually calculate the offline summary and analyze Fixture C. Record availability, positive/negative evidence, cleanup and limits. Identify why an untimestamped example cannot establish exact service-outage duration. Defend your findings without an AI assistant.

**Answer guide:**

1. Relative to tracee cwd, read-only open failed with ENOENT; wrong cwd or absent component/dangling link are plausible. A matching application failure strengthens the hypothesis.
2. Valid FD 0, successful short read 128 bytes, EOF on the nonzero ordinary-file request, total 128 bytes. No read error shown.
3. Use Section 9's exact controlled launch with timeout and new private output. `--` separates options, `-o` selects trace output, `-e` selects call families/names. Capture wrapper status, matched path and exit marker. On denial stop and record BLOCKED.
4. 4 ms duration; 10 ms entry gap; 6 ms residual (includes possible scheduling, tracer effects or other work).
5. 250 µs/open; 100 µs/close; 15 calls; 83.33% open and 16.67% close share of 3000 µs selected time; total error fraction 20%, open-only 30%. Assume one common system-CPU or wall basis, explicitly label it. Zero denominator means unknown/not applicable shares.
6. Medians 40 ms and 60 ms; ranges 39–41 and 58–63 ms (spans 2 and 5 ms); difference 20 ms; 50% increase; ratio 1.5×. Not an actual benchmark.
7. Compare expected credentials and authorized path metadata for EACCES; compare service startup status and same-namespace listener evidence for refused connection. Alternatives include ACL/policy, wrong namespace or port. Only approved minimal reversible correction, then validate actual expected content/response and regression. Do not bypass policy.
8. In the offline branch 2000 µs, 10 calls, 2 errors, 20% error fraction; timing values are simulated. Fixture C refusal-to-success is 9 s between observations, not exact outage. Live syscall verification remains pending if absent; untraced control does not change that status.

## 15. Mastery verification and downstream dependencies

| Gate | Required evidence |
|---|---|
| Knowledge | Explain application/kernel ABI, tracing mechanism, launch versus attach, return values and error contracts |
| Analytical | Independently compute Exercise 5 and 6 with units and correct denominators; distinguish error fraction, time share and elapsed time |
| Safety | Explicit admission, ordinary UID, narrow launch-only scope, no policy change, no payload capture, bounded duration and clean exit |
| Practical | Observe and validate both synthetic control outcomes; when strace is available verify selected negative and positive trace evidence with normal exit markers |
| Offline alternative | Analyze exact original fallback and Fixture C with no invented PID/time; compute summary and mark live gate pending |
| Diagnostic | Distinguish expected probes from fatal calls; test a competing hypothesis and defend recovery verification |
| Communication | Submit sanitized evidence record, limitations, cleanup, and explain why a trace is not a benchmark |

Repeat failed checks after revisiting the corresponding concept. Do not mark practical mastery based only on reading or running a parser. When live tracing is blocked, foundational analysis can pass independently while the live gate remains pending until an admitted Linux VM supports the actual command. No deliberate exhaustion, stress, permission bypass, service restart, fault injection or real network test is required. Reuse this lesson in the later tracing/timing lab, controlled incident diagnosis and capstone evidence. Next scheduled file: `21-time-real-user-system-and-repeatable-measurements.md`; it develops repeatable untraced timing rather than widening trace access. Later `22-perf-stat-and-hardware-counter-awareness.md` and `23-numactl-lstopo-and-numa-locality-awareness.md` extend performance measurement at different boundaries.
