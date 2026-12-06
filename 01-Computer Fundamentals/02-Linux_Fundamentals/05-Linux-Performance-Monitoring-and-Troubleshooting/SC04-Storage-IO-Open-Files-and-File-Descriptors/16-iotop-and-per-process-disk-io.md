# 16 — iotop and per-process disk I/O

**Discipline:** 01-Computer Fundamentals  
**Stage:** 02-Linux_Fundamentals  
**Module:** 05-Linux-Performance-Monitoring-and-Troubleshooting  
**Subcategory:** SC04-Storage-IO-Open-Files-and-File-Descriptors  
**Design status:** Reviewed candidate; consult the separate review for pending verification.  
**Safety class:** read-only observations of authorized tasks; one finite owned child or a small private regular-file fixture.

## 1. Purpose, prerequisites and learning outcomes

A model-training job is waiting for data, an API becomes slow while a batch job runs, or a checkpoint takes unexpectedly long. Lesson 15 can tell you whether a *visible block device* is experiencing activity or delayed requests. It cannot tell you by itself which application generated the demand. This lesson adds the task-accounting view: which process or thread is associated with I/O, how much it is doing during a defined interval, and whether that activity plausibly relates to the application symptom.

Reuse [process identity](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [sampling and units](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [memory and cache](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md), [pidstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) and [iostat](15-iostat-device-latency-utilization-and-throughput.md). Do not repeat upstream filesystem or virtual-memory internals. Read-only task discovery and PID ownership verification are prerequisites.

By the end you should be able to select a verified owned task; distinguish bandwidth, accumulated bytes, delay and device activity; calculate two counter rates with matching units; interpret missing delay metrics; explain why buffered I/O changes accounting time and attribution; correlate a task observation with device and progress evidence; and safely complete or explicitly defer the live practical. No GPU, additional purchase, elevated access or production system is needed.

## 2. Resource model: task I/O versus storage I/O

Think of a file read as an application requesting bytes, rather than an instruction to physically read a disk. The filesystem may already hold those bytes in RAM. A file write may merely dirty memory; the kernel can later issue the actual write. The resource consumed by an application therefore depends on where and when you measure it.

```text
ILLUSTRATIVE — a buffered local filesystem

Application / task (PID or TID)
      | read/write calls or mapped access
      v
VFS + filesystem ---- task syscall-byte and storage-byte accounting
      |
      v
Page cache -------> cached read returns to task
      |
      | cache miss / readahead / dirty-page writeback
      v
Block requests ---- request completion, queue and latency counters
      |
      v
Virtual or physical device ---- possible additional backing layers

Observation points: /proc/PID/io, iotop, pidstat, iostat,
                    workload progress, filesystem/provider evidence.
```

Direct I/O may bypass the normal page-cache data path, but its restrictions and filesystem behavior vary. Memory-mapped accesses need not appear as ordinary read/write syscall bytes; page faults and readahead can fetch data. Metadata, journals, swap, delayed allocation, compression, network storage and virtual block devices add further accounting boundaries. This is not a one-to-one pipeline in which every byte is counted exactly once at every layer.

| Question | Appropriate evidence | What it does not establish |
|---|---|---|
| How many bytes did read-like calls return? | `rchar` | Physical disk traffic |
| What storage-layer demand was attributed to a task? | `read_bytes`, `write_bytes`, or supported task reports | Exact device, completion latency or durability |
| Was a task delayed by synchronous block I/O? | Supported task delay accounting | All application waiting time |
| How many requests did a device complete? | `iostat` or diskstats | Identity of each initiating task |
| Is the application slower? | Work completed per second, latency, correctness | Root cause without corroboration |

A candidate I/O-intensive worker is not necessarily a faulty worker. A healthy backup, cache-fill operation or dataset loader may legitimately have high bandwidth. A low-bandwidth worker may still be suffering long waits for small requests. Diagnose the symptom and its time window first.

## 3. How iotop works

`iotop` is a recurring monitor of per-task or process I/O activity. It can display bandwidth, accumulated quantities, scheduling-related I/O delay and swap-in delay where the implementation and kernel provide those measurements. It is separate from sysstat: installing sysstat does not automatically provide `iotop`.

```text
Kernel I/O and delay accounting
          |
          | procfs and/or taskstats via generic netlink
          v
Collector samples selected tasks and records identities
          |
          | differences, time normalization, display policy
          v
Task/process table + summary headers
          |
          v
Human interprets scope, units and missing data
```

Taskstats exports statistics for individual Linux tasks and thread groups. The kernel may expose I/O accounting and delay accounting through different interfaces. Tools differ in which interface they read for byte counts and delay data. A query may be allowed for one interface but denied for another. The table is a derived observation, not a live tracing record of every read or write. Short-lived tasks can begin and exit between polls. A newly seen task may lack a previous sample. The first report or accumulated view may use a different baseline from subsequent interval reports.

### 3.1 Implementation and package awareness

The traditional Python implementation and the newer C implementation (`iotop-c`) share many common switches but are not interchangeable in all details. Distribution packaging may expose `iotop`, `iotop-c` or `iotop-py` as the command name. Package versions, local configuration and kernel support matter more than the executable's name alone.

| Topic | Traditional Python implementation | C implementation examples |
|---|---|---|
| Common options | Batch, iterations, delay, PID filter, process-only and accumulated modes | Similar common options; additional switches may exist |
| Accumulated mode | Typically accumulates activity since observation began | Some versions include task lifetime data by default, with a switch to exclude it |
| Additional view | Depends on release | Some versions offer average bandwidth since observation/lifetime (`--accum-bw`) |
| Summary headings | May say Total and Current | May say Total and Actual |
| Interactive behavior | Version-specific keys | Additional configuration/graphs may be present |

Do not blindly reuse a command from a different implementation. Identify the installed package using your distribution's read-only package inventory skills, inspect `iotop --help` (or the installed binary's help) and the matching local manual. Check existing preferences for hidden columns, accumulated mode and full-command-line display before running; if safe scope cannot be ensured without configuration changes, use the fallback. Record its version using the documented option. For an absent utility, record `PENDING/BLOCKED`; do not install it automatically or assume root access. Do not infer the kernel supports a field merely because the command help lists it.

## 4. Reading the display and selecting tasks

The following is an intentionally simplified **SIMULATED** report, not an exact terminal screenshot. Assume a two-second window, a supported delay interface and ordinary interval mode. Units are stated explicitly rather than relying on a human-readable suffix.

```text
TID    PRIO   READ (KiB/s)  WRITE (KiB/s)  SWAPIN (%)  IO (%)  COMMAND
4101   be/4         1024             0         0         30    loader
4102   be/4            0           512         0          5    writer
4103   be/4            0             0         0         80    waiter
```

| Display concept | Interpretation | Caveat |
|---|---|---|
| PID / TID | Process or task identifier, depending on view | PID namespaces and reuse matter; verify scope |
| USER | Owner label | May reveal private identity; do not publish it |
| PRIO | I/O scheduling priority class/level | Not the CPU nice value; effects depend on I/O scheduler |
| DISK READ / DISK WRITE | Task-attributed byte quantity per time or accumulated bytes | Verify units and mode; not direct device measurement |
| SWAPIN | Fraction of elapsed time attributed to swap-in delay, where provided | Not swap space occupancy or swap byte rate |
| IO / IO> | Supported block-I/O delay fraction | Not disk utilization, and not all waiting |
| COMMAND | Name or command description | Full arguments can contain secrets; do not request them |
| Total / Current / Actual | Different aggregate boundaries, per implementation | Do not assume both cover only the selected PID |

In the example the loader is a high-byte-rate candidate; the waiter has high measured delay despite displaying no transfer rate. Rounded zero rates, no completion in the window, previously initiated requests and timing boundaries are all possible explanations. Investigate, do not call it a failed disk.

A Linux process is a thread group; each schedulable task has a TID. `-P` usually requests process-only rows. The process leader can have the same numeric identifier as the group, and thread rows may be aggregated in a process row. Summing a process total and its component threads double-counts activity. The inspected older C manual describes a main process row containing thread activity even when thread rows are visible; a newer C manual describes a main-thread-only row in thread view, with aggregation in process-only view. Do not guess which behavior is installed. Some releases also attribute data for exited threads differently. Do not confuse a worker's subprocess with another thread in the same process. Use the identity model from Lesson 04. For this lesson live targets are only one finite owned child, and no all-PID sweep is required.

### 4.1 Common command options

The examples below are syntax templates, not permission to run a system-wide scan. The bounded script in Section 10 supplies the verified PID.

| Option | Purpose | Safety or interpretation boundary |
|---|---|---|
| `-b` | Noninteractive batch | More reproducible than interactive selection; output may still expose metadata |
| `-n 3` | Three iterations | Count display frames, not necessarily three full intervals |
| `-d 1` | Request one-second refresh delay | Measure actual elapsed time if deriving rates |
| `-p "$p"` | Select target PID/TID | Verify local syntax and identity; filter may not limit underlying data access |
| `-P` | Process-only display where supported | Avoid adding process and thread totals |
| `-a` | Accumulated-byte mode | Confirm baseline; bytes are not bytes/s |
| `-o` | Show active rows only | Missing row is not proof of zero; avoid in this lesson |
| `-k` | Fixed kilobyte-style units where supported | Confirm scale and heading before converting |
| `-t` | Timestamp display where supported | Confirm timezone and clock convention |

A safe syntax pattern is `iotop -b -n 3 -d 1 -p "$p"` after admission, version/help inspection and validation of `$p`. The optional process-only switch may be used only if the local manual and authorized scope support it. No unbounded run, broad filter, full command line or `-o` is needed. Interactive menus may change I/O priority or delay accounting; do not press priority-changing or configuration-changing keys. If permitted to view a preconfigured interactive display, restrict the PID before starting, use only documented navigation and quit promptly; no interactive exercise is required here.

## 5. Kernel accounting, permissions and privacy

Kernel builds may require task I/O accounting, taskstats, delay accounting and VM-event counters for particular reports. Some versions of `iotop` require root or an already configured capability such as `CAP_NET_ADMIN` for taskstats queries. Other versions may still report bandwidth from accessible interfaces when delay data is unavailable. Kernel versions, namespace restrictions, security modules, procfs visibility and package patches affect behavior.

Delay accounting tracks waits for selected resources, including synchronous block I/O and swap-in. A task can also wait for locks, network messages or an application queue, which is not equivalent to block-I/O delay. In kernels with runtime delay-accounting control, including modern releases, it may be disabled; enabling it affects newly started tasks, not necessarily existing ones. Read-only inspection of `/proc/sys/kernel/task_delayacct` is optional where accessible, but the setting alone does not prove that a particular task has valid delay data. Do not toggle it, add a capability, elevate privileges, reconfigure a service or modify kernel settings for this lesson. If `iotop` reports permission or accounting errors, stop and record the limitation. Do not infer that delay is zero because the column says zero, blank, or unavailable under unsupported accounting.

`/proc/PID/io` has its own access checks (ptrace read filesystem-credentials check and applicable restrictions). Owning a task does not guarantee access. `/proc/self/io` refers to the process opening it. Therefore `cat /proc/self/io` would measure the `cat` process, not the parent shell; to observe the shell explicitly use `/proc/$$/io` in a dedicated shell. Our small Python fallback opens `/proc/self/io` inside the process that performs the fixture operations, making the identity unambiguous. No other users' data is necessary. Do not inspect command lines, environments or raw sensitive file contents. Some iotop versions can enumerate tasks despite row filters; even the aggregate headers may expose other activity. Only use a private authorized lab whose entire monitoring scope has been admitted. Keep sanitized output locally. The Total summary generally describes task-side traffic; Current/Actual summarizes activity at the block-device boundary visible to the utility, not necessarily physical host hardware. In newer implementations a batch PID filter can narrow the Total summary while the Current summary remains broader. Some implementations additionally offer VFS read/write columns; use their documented accounting definitions instead of identifying them with device throughput.

## 6. Understanding /proc/PID/io counters

The kernel exposes cumulative accounting, not a stream of bandwidth readings. A process record can include waited-for child accounting. Thread-level records and process-level records are not identical populations. Sample the same identity across two snapshots, and do not add overlapping aggregates.

| Counter | Meaning | Unit |
|---|---|---|
| `rchar` | Bytes returned by successful read-family calls | B |
| `wchar` | Bytes returned by successful write-family calls | B |
| `syscr` | Count of covered read-family calls | calls |
| `syscw` | Count of covered write-family calls | calls |
| `read_bytes` | Bytes attributed to fetching data from the storage layer; best established for block-backed filesystems | B |
| `write_bytes` | Bytes charged to storage write accounting, which can occur before writeback | B |
| `cancelled_write_bytes` | Accounted writes avoided by operations such as truncation | B |

Read and write syscall counters may include pipes, terminal I/O or other non-disk operations; they are not strictly regular-file calls. Syscall counts can include operations that transfer nothing. The byte counters are not IOPS: the kernel may merge, split or defer requests, and a syscall can hit cache or trigger multiple requests. Counter fields may be unavailable or unreliable on certain kernels/filesystems; non-atomic reads can produce inconsistencies. A decrease, missing field or identity change invalidates a simple rate calculation. Do not automatically treat a reset as a wraparound or clamp negative differences to zero.

### 6.1 Buffered reads, dirty writes and cancellation

An application reads a cached 2 MiB file: its successful read-family byte count can grow by 2 MiB while its attributed storage fetch count stays unchanged. This is consistent with cache use but not proof of the exact cache hit fraction, because other calls, readahead, mmap, other tasks and filesystem accounting may affect the counters. A writer can receive success from a buffered write while dirty pages remain in memory. Later a kernel worker submits writeback. A second process may truncate the file before that occurs; the cancellation may be accounted to a different task than the original writer. Subtracting cancelled bytes from charged bytes may even be negative for a given task. It does not produce a universal physical or durable write rate. Durability is an application/filesystem contract, not inferred from `write_bytes`, a `close` or an iotop row.

### 6.2 Worked calculations

**A. Two snapshots.** A counter grows from 1,048,576 B to 3,145,728 B over 2 s. Difference = 2,097,152 B = 2 MiB. Rate = 1,048,576 B/s = 1 MiB/s. A `read_bytes` rate describes attributed storage reads only; a `rchar` rate describes read-like byte accounting.

**B. Mixed accounting.** In a separate two-second example `rchar` increases 8,388,608 B and `read_bytes` increases 2,097,152 B. Rates are 4 MiB/s and 1 MiB/s. Their ratio is 25%; the remaining 75% must not be asserted to be page-cache hits without more evidence. The counters do not partition all application I/O into hits and misses.

**C. Writes.** Over 2 s, `wchar` grows by 4 MiB, `write_bytes` by 3 MiB and cancellation by 1 MiB. The three rates are 2, 1.5 and 0.5 MiB/s. Charged minus cancelled = 2 MiB in this interval (1 MiB/s), an accounting difference, not guaranteed media throughput.

**D. Delay.** One thread accumulates 600 ms of supported synchronous block-I/O wait during a measured 2 s interval: 600 / 2000 × 100 = 30% of the thread's elapsed observation window. Do not divide by CPU count. Multiple threads can wait concurrently; sums across threads need not fit within one wall-clock interval. A tool may normalize its process row differently; verify its implementation. A missing delay metric cannot be replaced by a calculated zero.

**E. Request counts.** In an illustrative 2 s window 128 read calls return 512 KiB. Mean returned bytes per counted call = 4 KiB/call; rate = 64 calls/s and 256 KiB/s. These are not disk IOPS or block request size. A separately mapped device reports 200 completed reads over the same 2 s = 100 read IOPS. No direct equality is expected.

**F. Sample duration.** A 131,072 B increase over 1.25 s = 104,857.6 B/s = 102.4 KiB/s. Do not divide by a nominal 1 s if elapsed time is known to differ. `1 KiB=1024 B`, `1 MiB=1024 KiB`; confirm decimal or binary suffixes in tools. Use `NA` for invalid denominators.

## 7. Correlating iotop, pidstat and iostat

Reuse the source boundaries of Lessons 12 and 15. `pidstat -d -p "$p" 1 3` (when installed and admitted) supplies per-task I/O rates such as `kB_rd/s`, `kB_wr/s`, `kB_ccwr/s` and possibly `iodelay`. The byte rates are conventionally KiB/s for these columns; the latter's documented clock-tick unit includes synchronous block-I/O and swap-in delays and is not the same as the percent shown by iotop. `iostat` gives device-level completed request counts, byte rates, latency and average outstanding requests. Neither task-rate tool directly identifies which block device carries the bytes. Compare `findmnt -T .` and an authorized block inventory before claiming a device mapping, and keep unknown overlay or remote layers unknown. A `vmstat` `wa` value is a CPU accounting percentage, not task I/O delay. Pressure metrics describe stalls for an appropriate system/cgroup scope, not a specific disk.

| Observation combination | Hypothesis | Next check |
|---|---|---|
| High task read rate, device queue and latency rise, progress falls | Storage-related waiting may be limiting progress | Validate mapping and comparable windows, compare CPU/memory pressure |
| High task write rate, later device write spike | Buffered writeback or additional workload | Compare dirty/writeback state and workload timing |
| High task delay with low byte rate | Small/slow requests or earlier outstanding I/O | Supported delay data, device request latency, application timing |
| Low task rates, high device rates | Other tasks or kernel workers; missed short-lived tasks | Authorized scope, child lifetime and mapping |
| Low system CPU but busy task and low storage waits | Serial computation or CPU restrictions | Reuse Lesson 13 and effective entitlement |

A defensible sequence: identify symptom and correct progress metric; establish workload and identity; select task metrics and a device observation at an aligned time window; verify scope/units; formulate at least two explanations; check an independent measurement; record hypothesis or verified finding at the correct confidence. Sequential collectors can provide a baseline and a later test, but do not claim exact same-window reconciliation unless measured. Do not add process-level rates and device rates as if they were disjoint. Do not run many collectors on a constrained workload; account for observer overhead.

## 8. Scope, portability and safety admission

Use only an authorized private disposable Linux VM or isolated ordinary-user lab. Follow Stage 00 safe-command policy. Do not run the live tool on a multi-tenant host simply because you can restrict output. Ensure a dedicated shell with no unrelated jobs, supported command options, valid authorization for the full monitor scope, sufficient CPU/memory headroom and enough free bytes/inodes for a small private regular file. Use a private workspace you own, not a shared path, protected filesystem or raw device. Confirm that 8-second sleep and short collectors are acceptable. The fallback creates two 64 KiB regular files in a new private temporary directory and reads one eight times (512 KiB logical payload). No cache dropping, stress test, large allocation, filesystem change, synchronization forcing, benchmarking or device access is required. Do not adjust I/O priority or change kernel settings. Stop on unexpected behavior, missing tools, failed identity check, permission denial, inaccessible fields, low headroom or a timeout. If a process becomes stuck, do not escalate to forced killing for this lesson; stop and seek authorized support. The `--admitted` flags are manual confirmation, not a security sandbox or substitute for prior authorization.

## 9. Practical plan and evidence labels

| Route | What it verifies | What it cannot verify |
|---|---|---|
| A: live iotop on owned waiting child | Supported command and scoped frames, normal completion | Real contention or broad I/O attribution |
| B: own-process procfs fixture | Counter semantics, time differences, small regular-file I/O and cleanup | iotop report format, delay accounting or physical storage |
| C: simulated cases | Analytical interpretation when live access is blocked | Real system behavior |

Both live routes are optional only when admitted; if missing, complete C and mark the affected live gate pending. Record UTC start/end, kernel and tool version, PID/namespace scope, interval, mode, units, status, exact sanitized selected fields, cleanup and unsupported fields. `OBSERVED` means measured by you; `CALCULATED` means derived with explicit inputs; `SIMULATED` means a teaching fixture; `DOCUMENTED` means tool semantics; `HYPOTHESIS` means a candidate explanation; `VERIFIED FINDING` requires supporting evidence; `PENDING/BLOCKED` means missing or inadmissible. Never label simulated input as actual task activity.

## 10. Guided practical A — bounded live iotop

First inspect the installed binary's help and manual within the admitted VM. This example deliberately uses the command name `iotop`; if your distribution uses another name, verify the equivalent option semantics and record that change before adapting it. Do not bypass a capability or missing-tool check. Save the following as `iotop-owned.sh` in your private workspace; run using Bash only after confirming admission. The child merely sleeps, so zero task rates are possible and no I/O load is generated. The script prints the collector output locally; keep only sanitized selected-task metrics in your evidence record.

```bash
#!/usr/bin/env bash
set -u
if [[ ${1-} != --admitted || $EUID -eq 0 ]]; then
    printf 'Refusing: ordinary user and manual admission required.\n' >&2
    exit 2
fi
for cmd in iotop ps sleep timeout date; do
    command -v "$cmd" >/dev/null || { printf 'BLOCKED: missing %s\n' "$cmd" >&2; exit 3; }
done
export LC_ALL=C TZ=UTC
# Local help/options must already have been reviewed.
sleep 8 & p=$!
identity() {
    local raw rest pid parent uid name
    local -a fields
    IFS= read -r raw < "/proc/$p/stat" || return 1
    rest=${raw##*) }
    read -ra fields <<< "$rest"
    [[ ${#fields[@]} -ge 20 && ${fields[19]} =~ ^[0-9]+$ ]] || return 1
    read -r pid parent uid name < <(ps -p "$p" -o pid=,ppid=,euid=,comm=)
    [[ $pid == "$p" && $parent == "$$" && $uid == "$EUID" && $name == sleep ]] || return 1
    printf '%s:%s\n' "$p" "${fields[19]}"
}
if ! before=$(identity); then
    wait "$p"; printf 'BLOCKED: identity not verified\n' >&2; exit 4
fi
printf 'start_utc=%s\n' "$(date -u +%FT%TZ)"
timeout 5s iotop -b -n 3 -d 1 -p "$p"
collector_rc=$?
printf 'end_utc=%s collector_rc=%s\n' "$(date -u +%FT%TZ)" "$collector_rc"
continuity=0
if after=$(identity) && [[ $before == "$after" ]]; then continuity=1; fi
wait "$p"; child_rc=$?
printf 'identity_continuity=%s child_wait_status=%s\n' "$continuity" "$child_rc"
if (( collector_rc != 0 || continuity != 1 || child_rc != 0 )); then
    printf 'PENDING/BLOCKED: collector or verification incomplete\n' >&2; exit 5
fi
printf 'Command completed; manually validate scoped frames and accounting support.\n'
```

Invoke `bash iotop-owned.sh --admitted` after admission. The shell captures its own child's PID with `$!`; the helper confirms the parent PID, effective UID, command and procfs start time (stat field 22). Bash does not use errexit here so the collector status and `wait` are retained. `timeout` bounds the collector under normal operation, not the device or the whole system; it is not a guarantee for uninterruptible tasks. The owned finite child exits naturally and is reaped. It is never signaled by the script. No retry against a different PID is allowed. The pre-check can fail if the child has not yet exec'd `sleep`; record that as blocked rather than widening selection.

Inspect frames for supported units, the selected PID/TID, accounting warnings, and whether a startup row lacks a usable baseline. Check that there are three requested iterations or document fewer, and report which are usable current interval rows. An empty row, blank delay value, permission warning, stale task or unexpected command is not a verified measurement, even if exit status is 0. If the monitor shows unrelated task metadata, stop, do not retain it and record a privacy/scope blocker. Expected result for a sleeping child is normally very low or zero rates; it does not test an I/O-intensive worker. Keep headings and selected sanitized fields, not private command arguments. For unavailable sysstat or iotop, proceed to the fallback; live competence remains pending.

## 11. Guided practical B — small own-process procfs fixture

This alternate route is allowed by the roadmap. It reads `/proc/self/io` inside a single Python process and performs a small regular-file fixture. Python here is a supplied observation helper, not a new programming prerequisite; read the logic, run it only after admission and interpret the output. No external libraries or child processes are required. It creates two files of 65,536 B each, reads the first eight times, checks exact content, and removes its own private directory automatically. No `fsync` or cache eviction is requested. Writes might nevertheless reach backing storage. Record a private current workspace's free capacity and ownership before running. Do not run if the environment is not authorized for this small write.

```python
import os
import sys
import tempfile
import time
from pathlib import Path

KEYS = ("rchar", "wchar", "syscr", "syscw", "read_bytes",
        "write_bytes", "cancelled_write_bytes")
SIZE = 65536
READS = 8


def parse_io(text):
    result = {}
    for line in text.splitlines():
        key, sep, value = line.partition(":")
        if key not in KEYS:
            continue
        v = value.strip()
        if not sep or key in result or not v.isascii() or not v.isdecimal():
            raise ValueError("malformed or duplicate field: " + key)
        result[key] = int(v)
    if set(result) != set(KEYS):
        raise ValueError("missing required I/O field")
    return result


def snapshot():
    start = time.monotonic_ns()
    data = parse_io(Path("/proc/self/io").read_text(encoding="ascii"))
    end = time.monotonic_ns()
    return data, (start + end) // 2, end - start


def differences(a, b, elapsed_ns):
    if elapsed_ns <= 0:
        raise ValueError("nonpositive interval")
    d = {k: b[k] - a[k] for k in KEYS}
    if any(v < 0 for v in d.values()):
        raise ValueError("counter decrease; cannot derive rate")
    return d, {k: v * 1_000_000_000 / elapsed_ns for k, v in d.items()}


def main():
    if sys.argv[1:] != ["--admitted"] or os.geteuid() == 0:
        print("Refusing: ordinary user and manual admission required.", file=sys.stderr)
        return 2
    payload = b"A" * SIZE
    try:
        with tempfile.TemporaryDirectory(prefix="io-lesson16-", dir=".") as folder:
            first = Path(folder) / "input.bin"
            second = Path(folder) / "output.bin"
            with first.open("xb") as f:
                if f.write(payload) != SIZE:
                    raise ValueError("short fixture write")
            a, ta, da = snapshot()
            for _ in range(READS):
                with first.open("rb") as f:
                    if f.read(SIZE + 1) != payload:
                        raise ValueError("fixture content mismatch")
            with second.open("xb") as f:
                if f.write(payload) != SIZE:
                    raise ValueError("short fixture write")
            time.sleep(1)
            b, tb, db = snapshot()
            delta, rate = differences(a, b, tb - ta)
            if delta["rchar"] < SIZE * READS or delta["wchar"] < SIZE:
                raise ValueError("logical payload not reconciled; accounting uncertain")
            result = [(k, a[k], b[k], delta[k], rate[k]) for k in KEYS]
        # The directory context has exited; cleanup happened before success output.
        print("elapsed_ns=" + str(tb - ta))
        print(f"snapshot_read_ns={da},{db}")
        print(f"verified_payload_read_B={SIZE * READS} payload_write_B={SIZE}")
        print("field,A,B,delta,rate_per_s")
        for k, x, y, d, r in result:
            print(f"{k},{x},{y},{d},{r:.3f}")
        print("content_verified=1 cleanup_completed=1")
        return 0
    except (OSError, UnicodeError, ValueError) as exc:
        # Avoid printing private file paths or arbitrary procfs content.
        print("PENDING/BLOCKED: " + type(exc).__name__, file=sys.stderr)
        return 3


if __name__ == "__main__":
    raise SystemExit(main())
```

Save as `proc-io-fixture.py` in the private workspace and run `python3 proc-io-fixture.py --admitted`. Record UTC immediately before and after, exit status, interpreter/kernel version and whether the directory has been removed. The script is finite by operation count, not a hard wall-time guarantee; stop if the filesystem becomes unresponsive. The interval estimate uses midpoints of two timed procfs reads on the same monotonic clock; snapshot-read durations are separately printed. The read itself contributes measurement overhead, so `rchar` can increase by more than the 524,288 B of verified payload. `wchar` may include other writes; the input file's initial creation is before the first snapshot. The second write is 65,536 B. Cleanup occurs *after* the second snapshot and is not included in the counter differences. Unexpected counter behavior causes a conservative failure rather than inventing a rate. No rate is reported for missing fields, duplicate/malformed values, decreased counters or invalid durations. If a kernel lacks a required field, mark the route blocked or analyze the fixture instead; a missing value is not zero.

Expected qualitative outcome: the two logical payload checks succeed, while `read_bytes`, `write_bytes` and cancellation may vary with filesystem and timing. The initial write may make repeated reads cache-resident; a zero attributed read delta is plausible but not mandatory. Do not infer physical-device throughput from this test, even if `write_bytes` equals the payload. The experiment is neither a benchmark nor a direct measurement of cache hit rate. `syscr`/`syscw` rates are calls/s; other rows are B/s. To convert a byte rate to KiB/s divide by 1024. If Python is unavailable, use an authorized own-shell `/proc/$$/io` pair with a small existing fixture and the same time/identity checks, or complete Route C. Never read a raw device to make the counters nonzero.

## 12. Six diagnostic cases — analytical route C

All numbers below are **SIMULATED**, separate scenarios, not observations from the author environment. Units and windows are specified. Do not invent task rows for the roadmap's device fixture.

**Case 1 — cached dataset.** A loader's `rchar` increases 16 MiB in 4 s and `read_bytes` increases 0 B; 200 records/s are processed. Calculate 4 MiB/s logical read accounting and 0 B/s attributed reads. Cache use is plausible; the amount is not a validated cache hit fraction. Check data-loader progress, CPU demand, memory/cache scope and filesystem mapping. A zero device rate may be consistent with cached reads.

**Case 2 — delayed checkpoint.** During a two-second interval a writer's `wchar` and `write_bytes` each grow 8 MiB. The mapped device's completed write rate is 1 MiB/s in this window, 5 MiB/s in a later window. The process rates are 4 MiB/s, and the delayed activity is consistent with writeback or other work. Do not combine the two device rates without their durations and attribution. Check dirty/writeback indicators, workload checkpoint completion and filesystem persistence policy. No induced writeback experiment.

**Case 3 — blocked task and low throughput.** A thread has supported synchronous block-I/O delay of 1.6 s during a 2 s interval and only 64 KiB of read_bytes change. It has 80% accounted delay and 32 KiB/s attributed reads. This is compatible with small slow I/O or a backlog. Check `iostat` request latency and mapping, task state, dependency latency and progress. It is not proof of disk failure.

**Case 4 — cancelled writes.** A process has write_bytes delta 256 KiB and cancelled_write_bytes delta 512 KiB over 2 s. Rates are 128 and 256 KiB/s; the arithmetic difference is -128 KiB/s. This can be consistent with cancellation of previously charged writes by this or another task; it is not negative physical traffic. Do not delete files to manufacture this case.

**Case 5 — missing accounting.** `iotop` reports a blank I/O delay column, while task read rate is 2 MiB/s and workload latency doubles. Delay-accounting support is unknown. State the observed byte rate and missing delay metric separately; do not report zero waiting or enable accounting. Use admitted `pidstat`, own procfs data, device evidence and progress to narrow hypotheses.

**Case 6 — roadmap Fixture A.** Reuse the original device and workload values from Lesson 15:

| Scenario | IOPS | await (ms) | aqu-sz | records/s |
|---|---:|---:|---:|---:|
| A-baseline | 100 | 2 | 0.2 | 100 |
| A-serial | 100 | 2 | 0.2 | 45 |
| A-io | 200 | 25 | 5.0 | 30 |
| A-memory | 400 | 8 | 3.2 | 20 |

No task-level I/O records are supplied in this fixture. A-io's 12.5× baseline await and 70% lower progress justify investigating waiting, but do not identify which task caused it. A-memory also has swap activity and low available memory in the source fixture; reclaim or swapping is a competing lead. A-serial has unchanged I/O values and a fully busy individual CPU; reuse Lesson 13. Propose a task sample for an authorized loader, a compatible device sample and a correct progress counter. Do not synthesize historical task measurements as though they belonged to Fixture A.

## 13. Engineering workflow, evidence and limitations

For an ETL pipeline, data loader, vector-index build, model checkpoint or API worker, define the symptom (records/s, samples/s, checkpoint completion or request latency). Identify the selected worker and data path. Check CPU/memory baseline and effective scope. Collect only authorized task I/O counters and, if mapped and admitted, device observations for comparable windows. Align wall-clock timestamps and note collector delay/overhead. Investigate whether high bytes are useful application work or extraneous traffic; also consider CPU serialization, memory pressure, network dependencies, batching and cache state. Optimize only after corroboration and with the appropriate later change-control workflow. Changing a process's I/O priority is not taught or authorized here; priority effects depend on device, scheduler and resource controls. More bandwidth does not guarantee faster or more reliable completion.

Use this record structure (one row per metric/window):

| Field | Record |
|---|---|
| Evidence status | OBSERVED / SIMULATED / CALCULATED / PENDING |
| Time and interval | UTC bounds, monotonic duration if known, requested delay |
| Environment | Kernel, distribution, namespace, tool implementation/version |
| Scope | Sanitized task identity, thread/process mode, known device mapping |
| Measurement | Source field, unit, A/B values, delta, denominator, result |
| Validity | Permissions, supported accounting, missing rows, counter continuity |
| Progress and competing explanation | Relevant application metric and at least two hypotheses |
| Safety and cleanup | Admission, exit status, child reaped or private fixture removed |

Example: `SIMULATED, Case 3, 2 s, selected thread, read_bytes delta 65536 B, CALCULATED 32768 B/s; HYPOTHESIS slow small requests, check mapped device latency; live delay verification PENDING`. Preserve scope and status when sharing evidence. Native Linux, WSL2, virtual machines and containers may expose different taskstats or device views; network/overlay filesystems can leave underlying storage unidentified. A metric may be absent despite a recent kernel. Avoid adding privileged monitors to shared systems, broad scans or collecting private command strings. A valid collector exit status proves only the command completed, not that all expected metrics were supported or that the incident is explained.

## 14. Common mistakes and corrections

| Mistake | Correction |
|---|---|
| Treat `rchar` or `wchar` as disk traffic | These count syscall-family returned bytes, including non-storage I/O |
| Treat task-attributed writes as durable bytes | Writeback and cancellation can occur later |
| Subtract counters to obtain a cache hit rate | Different boundaries and additional work invalidate that inference |
| Sum process totals and their threads | Select a nonoverlapping population |
| Assume a missing row is zero | Check filters, lifecycle, support and permissions |
| Compare accumulated bytes with interval B/s | Convert using a verified elapsed window and baseline |
| Treat I/O delay as `%util` or CPU `wa` | Different task, device and CPU denominators |
| Diagnose slow storage from high byte rate alone | Compare queue/latency, scope and useful progress |
| Run `iotop` with elevated access after refusal | Stop and use an admitted fallback |
| Compare different windows as simultaneous | Record each interval; align before claiming correspondence |
| Use the observed waiting child as a benchmark | Its purpose is safe command validation only |

## 15. Independent exercises

Complete without copying the worked results, then check the verification hints.

1. A read_bytes counter increases from 1 MiB to 7 MiB over 3 s. Compute B/s, KiB/s and MiB/s. Identify the accounting boundary.
2. `rchar` grows 12 MiB while read_bytes grows 3 MiB over 3 s. Compute both rates and explain why the difference is not a proven cache hit rate.
3. `wchar` grows 6 MiB, write_bytes grows 4 MiB and cancellation grows 5 MiB over 2 s. Calculate all three rates and the charged-minus-cancelled accounting rate. Explain the negative result.
4. A thread records 250 ms of valid block-I/O delay in a 1.25 s window. Calculate the percent and distinguish it from device busy time. What if delay accounting is unavailable?
5. A process row reports 3 MiB/s and two included thread rows report 1 and 2 MiB/s. What is the nonoverlapping process total? Why not sum all three?
6. An accumulated counter grows by 512 KiB over 2.5 s, not the nominal 2 s. Compute the rate and explain why a single accumulated display cannot establish an interval rate without a baseline.
7. Read Fixture A. Choose A-io and A-serial. Compare await and progress to baseline; propose two distinct hypotheses and the next scoped task/device evidence. Do not invent task values.
8. In an admitted lab perform Route A or B and complete the evidence record. Then independently explain which measurements remain unavailable. If neither route is admitted, analyze Cases 1 and 5 instead and mark both live checks pending. Never substitute simulation for a required live gate.

**Verification hints (after attempting):** 1: 2 MiB/s = 2048 KiB/s = 2,097,152 B/s. 2: 4 and 1 MiB/s; 3 MiB/s difference not a hit measurement. 3: 3, 2 and 2.5 MiB/s, difference -0.5 MiB/s. 4: 20%; unavailable means NA. 5: 3 MiB/s, not 6. 6: 204.8 KiB/s. 7: A-io await 12.5×, progress 30%; A-serial await unchanged, progress 45%; consider storage wait versus serial CPU. 8: retain actual or blocked status and cleanup evidence.

## 16. Mastery verification and subsequent dependencies

Pass the conceptual gate only if you can explain each counter, mode, process/thread distinction and task/device boundary unaided. Pass the calculation gate only if both units and denominators are correct, including cancellation and missing data. Pass the safety gate only if identity and authorization precede collection, no elevated access or changes are attempted, evidence stays scoped, and cleanup is verified. Pass the diagnostic gate only if you correlate progress and independent metrics and label hypotheses instead of declaring a root cause from the highest I/O row. The live iotop gate specifically requires a valid scoped run with supported columns, verified task continuity and cleanup; a procfs fallback demonstrates alternative accounting competence but leaves that gate pending. No learner mastery is asserted by the author's tests.

For local syntax use `man iotop`, the installed implementation's help, `man 5 proc_pid_io`, `man pidstat` and `man iostat` when present. Do not assume every manual is installed. Next scheduled lesson (17/66) is `18-lsof-open-files-deleted-files-and-descriptors.md`, which shifts from task I/O quantities to open-file references; later Lesson 19 covers procfs file-descriptor inspection. Device mapping, system I/O pressure and comprehensive incident investigations continue in their respective scheduled lessons. No downstream lesson is executed here.
