# 12 — pidstat: per-process CPU, memory and I/O

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**Learning level:** beginner to advanced within Linux fundamentals  
**Study sequence:** lesson 12 of 46 theoretical lessons; scheduled file 12 of 66.

## 1. Purpose, prerequisites and learning outcomes

A system-wide report can reveal that the machine is busy, but it cannot by itself explain which workload is consuming CPU time, faulting pages or issuing storage I/O. `pidstat` helps narrow the investigation to selected tasks across time. The goal is not to memorize every option: it is to connect measured task activity to useful work and test a plausible explanation for a slowdown.

Before proceeding, revisit these existing lessons as needed:

- [02 — baselines, units and sampling](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md): rates, counters, timing and controlled comparisons.
- [04 — process trees and states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md): PID, TID, ownership and reaping.
- [06 — top and htop](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md): recurring CPU observations, RSS and VSZ.
- [08 — CPU topology](08-lscpu-nproc-and-cpu-topology.md): logical CPUs, affinity and quota awareness.
- [09 — procfs information](09-proc-cpuinfo-meminfo-and-process-status.md): dynamic process status and units.
- [10 — free, page cache and swap](10-free-available-memory-page-cache-and-swap.md): resident pages, reclaim and available memory.
- [11 — vmstat](11-vmstat-memory-paging-run-queue-and-io-wait.md): aggregate CPU, memory and I/O samples.

Reuse Stage 0 CPU, OS process management, virtual memory and storage concepts and Module 01's shell/job-control conventions. If you cannot explain `wait`, the difference between a PID and a thread, or the difference between bytes and KiB, revise the corresponding lesson before the practical. Do not assume that completing a reading demonstrates mastery.

By the end, independently select a known owned task, explain the measurement window and denominator, interpret CPU and fault rates, distinguish memory snapshots from event rates, distinguish syscall bytes from attributed storage bytes, identify limitations in task-delay accounting, and correlate task activity with system measurements and workload progress. Demonstrate safe collection and cleanup or record a blocked live activity and complete the alternative analysis. Full cgroup mapping, storage-device latency, detailed scheduler internals, NUMA tuning, tracing and advanced profiling belong to later lessons.

## 2. From aggregate metrics to task attribution

Imagine an eight-logical-CPU host running a dataset parser, a service, a file writer and a waiting worker. Aggregate CPU is 25%; which tasks generated that usage? Is the writer actually holding up the parser? Is the service waiting on a remote server rather than competing for CPU? You need task-level evidence, and application progress, not merely a ranking.

```text
Application workload (records/s, request latency, step time, errors)
       |
       +--> process A / threads --> CPU accounting
       |                            |--> faults, memory mappings
       +--> process B / threads --> I/O attribution, switching
       |                            |--> scheduling delay (if supported)
       v                            v
  shared kernel resources     procfs task interfaces
       |                            |
       v                            v
  vmstat / later device tools      pidstat samples and rates
       \___________________________/
                    |
          compare timestamps, scope and progress
                    |
           hypothesis --> controlled verification
```

Linux maintains execution and event counters as tasks run, block, fault and issue I/O. It exposes many values through `/proc/PID/stat`, `/proc/PID/status`, `/proc/PID/io` and thread-specific paths. `pidstat` is a sysstat user-space collector: it reads available accounting, calculates interval statistics and prints selected reports. It does not instrument every application operation, inspect every device request, or continuously record every transition. The sampling itself consumes resources. Exact accounting paths vary with sysstat version and kernel configuration.

Think of a **counter** as an odometer, a **rate** as distance per unit time and a **gauge** as a fuel-level reading. CPU times, faults, bytes and context-switch counts are accumulated; rate calculations compare two readings. RSS and virtual size are sampled levels. The collector may also report averages over its observation period; an average is not a current instantaneous reading. A missing task row is not a zero-valued task.

| Tool | Primary question | Important boundary |
|---|---|---|
| `ps -p PID` | What is this task's identity/state now? | `%CPU` commonly reflects lifetime CPU usage, not a short interval. |
| `top -p PID` | What changes across refreshes? | Interactive settings, CPU normalization and refresh windows affect interpretation. |
| `pidstat -p PID` | What resource activity belongs to a selected task over sampled intervals? | Only exposed metrics and tasks still observable at samples. |
| `vmstat` | What aggregate activity is visible in this system scope? | No direct attribution to an individual process. |
| `free` | How much system memory is reported free/available? | Not the memory allocation of one task or its cgroup. |
| `iostat` (later) | Which block device has throughput, queue or latency changes? | Does not directly identify the responsible task. |

## 3. Installation awareness and command usage

`pidstat` is normally provided by the `sysstat` package. Check existing tools first: `command -v pidstat`, `pidstat -V`, `pidstat --help`, and `man pidstat`. `command -v` returns nonzero if it cannot find the command; an unavailable tool is a blocked live exercise, not an instruction to install arbitrary binaries. On Debian/Ubuntu distributions the package is usually named `sysstat`; on other distributions consult their signed package repository and existing module 02 package-review policy. The live collector does not require enabling historical `sar` collection. Do not install packages or start services on a shared machine for this lesson. With permission, use a preconfigured disposable VM, or use the fallback below.

General syntax: `pidstat [report-options] -p PID [interval [count]]`. Here PID, interval and count are placeholders, not literal words to type. The primary example later uses the numeric ID captured in `p` by the same shell that launched the child. A supplied interval is in seconds; count bounds the number of periodic reports. Without a positive interval the documented mode uses time since boot for applicable activity statistics; task lifetimes and implementation-specific denominators complicate interpretation. Do not equate it with the last second. A positive interval without count can run indefinitely; avoid it here.

| Option | Intended report or behavior | Safe use in this lesson |
|---|---|---|
| `-p PID` | Select explicit process ID (some versions accept comma-separated IDs). | Use the one verified owned child only. |
| `-u` | CPU activity | Primary report. |
| `-r` | Memory levels and fault activity | Primary report. |
| `-d` | Task I/O accounting | Primary report; missing permission is a limitation. |
| `-w` | Context-switch activity | Read documentation; separate bounded sample on a fresh child if approved. |
| `-t` | Additional thread rows | Awareness; process-level and thread-level rows overlap. |
| `-I` | Divide task CPU usage by system processor count according to tool rules | Compare normalization on a fresh equivalent sample, not across unrelated loads. |
| `-T TASK` | Individual task statistics (default) | Prefer for explicit process attribution. |
| `-T CHILD`, `-T ALL` | Child-aggregate statistics where supported | Conceptual only; child accounting can arrive when children terminate. |
| `-H` | Epoch timestamp where supported | Useful for aligned reporting, not elapsed monotonic time. |
| `-h` | Horizontal report without final average where supported | Useful for parsing; check installed header. |
| `-o JSON` | Structured output on supporting versions | Optional awareness; validate keys rather than order. |
| `-C`, `-G` | Name/regex-based matching | Conceptual only; not reliable identity verification. |
| `-l`, `-p ALL`, unscoped reports | Arguments or broad task visibility | Avoid here; privacy and scope risk. |

A command such as `pidstat -u -r -d -p "$p" 1 3` requests three one-second reports for the verified target, usually with separate category headings and an average section. Column presence, decimal precision, timestamps, command labels and missing-data markers depend on version and environment. Do not parse a report using a fixed number of columns from a different release. `LC_ALL=C`, `TZ=UTC` and `S_COLORS=never` applied to the collector command (not global configuration) help make evidence consistent. `timeout 6s` can bound the normal collector lifetime; it is not a guarantee against uninterruptible waits. Record the collector status and the child wait status separately. Success does not prove that all requested metrics were available or that three valid task samples exist.

### 3.1 Selection, identity and thread boundaries

A Linux process can contain several threads (schedulable tasks). The thread group leader's identifier is usually the process ID presented in a process report. Thread-level reporting may show TGID and TID separately. Do not sum the process row with every thread row; they can represent the same CPU activity. Threads can share an address space, so summing thread RSS is especially misleading. Child processes have different IDs; a parent report need not include all currently running children's activity. Certain accumulated child counters include waited-for children, sometimes arriving in the interval when the parent reaps them rather than the interval when work happened.

Verify the expected PID, parent PID, UID, command and process start identity in the same namespace before and after collection. PID reuse, task exit, changing privileges and namespace visibility can invalidate comparison; do not substitute a new task just because the numeric ID matches. Process names can be truncated, reused or changed. For an owned finite child use `$!` immediately and `wait` on that child. Never inspect another user's process arguments, environment or descriptors. A PID-specific collector still needs authorization.

## 4. CPU accounting and normalization

The `-u` report answers how much CPU time a task received, not how much useful computation it completed. CPU time is cumulative execution time consumed across the applicable threads. For an interval of actual elapsed time `dt` and a counter change in CPU seconds `dCPU`:

```text
CPU equivalents received = dCPU / dt
one-logical-CPU-normalized usage (%) = 100 * dCPU / dt
aggregate percentage (assuming N equivalent available CPUs) = 100 * dCPU / (dt * N)
```

| Field | Meaning and scope | Interpretation boundary |
|---|---|---|
| `%usr` | Task execution in user space, excluding separately reported guest execution. | Application code activity is not proof of useful output. |
| `%system` | Task execution charged to kernel mode. | Could reflect syscalls, memory or networking work; not automatically inefficiency. |
| `%guest` | CPU time charged to virtual processor execution, where reported. | Do not add guest time twice to raw user ticks. |
| `%wait` | Runnable scheduling delay expressed as a percentage of the observation interval, where supported. | Not wall time spent sleeping or disk request latency; may depend on scheduler statistics. |
| `%CPU` | Total task CPU consumption under the tool's selected normalization. | May exceed 100% with multiple threads unless normalized by processor count. |
| `CPU` | Processor identifier associated with the task's sampled scheduling information. | Not a full affinity mask or proof of exclusive/pinned execution. |

`%wait` and `%CPU` are not complements. A process may spend time asleep, waiting for a lock, waiting for I/O, or experiencing scheduling delays; aggregation over threads further complicates totals. A high `%wait` needs corroboration from runnable demand, affinity, CPU quota, per-core activity and workload progress. A reported zero may be rounded or accounting may be unsupported. Do not change scheduler or delay-accounting settings to obtain data.

### 4.1 Worked CPU examples — CALCULATED from illustrative inputs

**A. One task consumes 0.7 CPU-s over 1 s.** One-CPU-normalized utilization is `0.7 / 1 × 100 = 70%`. If four equally eligible CPUs are fully available, the comparable aggregate share is `70 / 4 = 17.5%`. If `pidstat -I` divides by the machine's visible processor count instead of the task's four eligible CPUs, the displayed normalization can differ. Record the actual count used by the installed tool; it is not necessarily `nproc` or a cgroup quota.

**B. Parallel worker.** Four threads together accumulate 3 CPU-s in 2 elapsed seconds. `3 / 2 = 1.5` CPU equivalents, or 150% on the one-CPU scale. With eight eligible CPUs and no tighter limit, 18.75% of the aggregate time budget. That does not mean 18.75% of possible FLOPS or throughput. SMT threads share hardware and workload behavior varies.

**C. Raw ticks.** `/proc/PID/stat` exposes user and system times in clock ticks; `getconf CLK_TCK` supplies the conversion factor for the local interface. Suppose the tick count moves from `utime=100, stime=40` to `utime=155, stime=55` over 1 s, with 100 ticks/s. User delta 55, system delta 15, total 70 ticks = 0.70 CPU-s = 70%. If raw `utime` includes guest ticks, subtract guest only to calculate non-guest user time, not from total and then again. Do not assume 100 ticks/s on every environment or confuse these ticks with CPU clock cycles.

**D. Effective entitlement.** A process receives 0.8 CPU-s during 1 s; eight online CPUs exist but a shared cgroup has a one-CPU-equivalent quota. The one-CPU-scale value is 80%, the eight-CPU aggregate share is 10%, and 0.8 CPU-s consumes 80% of the cgroup's nominal one-second CPU-time budget if no other group task consumed time and the sample matches the relevant scope. The group's total usage may be larger; a short window need not align to the quota period. Neither count proves throttling. Later read cgroup counters and check the hierarchy.

**E. Lifetime versus interval.** A task has existed 100 s and received 10 CPU-s in total, giving 10% lifetime use on the one-CPU scale. If it received 0.9 CPU-s in the last second, that interval is 90%. Both can be consistent; do not compare `ps` and `pidstat` as identical observations.

## 5. Memory and page faults

The `-r` report combines memory levels and fault activity. A virtual address range need not correspond to resident physical pages. RSS includes resident shared mappings; summing RSS across processes can double-count pages. Proportional set size (PSS) divides shared pages among mappings and may be available through more expensive or permission-restricted interfaces; it is an awareness concept, not a mandatory measurement in this lesson.

| Field | Unit / type | Interpretation |
|---|---|---|
| `VSZ` | KiB, sampled level | Total virtual address-space size, including reserved and file-mapped ranges. |
| `RSS` | KiB, sampled level | Resident memory estimate, including shared pages. Not uniquely attributable RAM. |
| `%MEM` | percent, sampled level | RSS relative to a system physical-memory denominator in common sysstat implementations; verify version, not a fraction of `MemAvailable` or automatically of the cgroup limit. |
| `minflt/s` | faults/s, interval rate | Faults resolved without the corresponding storage-page retrieval; e.g., first touch of an anonymous page or a mapping already resident. |
| `majflt/s` | faults/s, interval rate | Faults requiring I/O to resolve under kernel accounting. Not a direct number of disk requests or proof of swap thrashing. |

A page fault is an event handled by the OS when virtual-memory access requires page-table or backing-page work. Many faults are normal. They are not segmentation faults by definition. A minor fault can result from demand allocation, copy-on-write or mapping an already cached page. Major faults can occur when reading file-backed pages, not just swapped anonymous memory. A fault rate is a count per time, not a byte throughput. Huge pages, readahead, shared mappings and actual I/O sizes break a simple fault-count × page-size inference.

```text
Virtual address referenced
  |-- mapping already usable --> continue execution
  |-- fault handled by kernel --> resolve mapping / permissions
                                |-- resident backing or allocation --> often minor
                                |-- required I/O --> often major
                                |-- invalid access --> error/signal path
```

Do not confuse these common paths with exhaustive kernel internals. Actual fault classification is kernel-accounted. A rising RSS curve may represent a cache warming, growing input, allocator retention, fragmentation or a leak. To diagnose a leak, compare stable repeated work, completed operations, memory lifetime and reclaim behavior; RSS alone cannot establish unreleased objects. A major-fault spike and memory pressure can justify further investigation, not a leak declaration.

### 5.1 Worked memory examples — CALCULATED

- `VSZ = 1,048,576 KiB = 1 GiB`, `RSS = 131,072 KiB = 128 MiB`. If reported system total is 4 GiB (4,194,304 KiB), the RSS fraction is `131072 / 4194304 × 100 = 3.125%`. It is not 12.5% simply because RSS is one eighth of VSZ. `VSZ - RSS` is not proven swapped memory or leaked memory.
- Two samples of fault counters: minor 1000 → 1240, major 20 → 26, elapsed 2 s. Rates: `(1240-1000)/2 = 120 minor faults/s`, `(26-20)/2 = 3 major faults/s`. Multiplying three by 4 KiB gives 12 KiB/s arithmetically, but does **not** establish actual storage transfer; a fault is not necessarily one physical block read.
- RSS increases from 256 to 384 MiB while samples processed increase from 1000 to 2000: change = 128 MiB (50% relative increase). Without an equivalent workload and memory-lifetime evidence this does not distinguish legitimate retained cache from a leak.
- RSS of two processes is 200 MiB each, with exactly the same 100 MiB shared region and 100 MiB private each in a simplified example. Combined RSS = 400 MiB; union of the resident mappings = 300 MiB, excluding other kernel/accounting costs. This demonstrates double-counting, not a reliable formula for real process trees.

## 6. Process I/O accounting

The `-d` report attributes bytes and some delay measurements to tasks; it is not a per-device benchmark. Cached reads can satisfy many read system calls without corresponding new block-layer traffic. Buffered writes can dirty pages first and be written back later. Multiple tasks can contribute to one device, a kernel writeback worker may do physical transfer, and stacked or remote filesystems complicate attribution. Durability is distinct from a successful write syscall. Do not infer `fsync` completion or media persistence from `kB_wr/s`.

| Field | Unit | Interpretation and caveat |
|---|---|---|
| `kB_rd/s` | KiB/s (binary, despite label) | Storage-layer read bytes attributed to task; not all bytes returned by read calls. |
| `kB_wr/s` | KiB/s | Charged storage writes, including future writeback; not necessarily bytes physically completed in this window. |
| `kB_ccwr/s` | KiB/s | Cancelled previously charged writeback; e.g. dirty pages discarded by truncation. May relate to another task's charged writes. |
| `iodelay` | accounting ticks | Task delay attributed to synchronous block I/O and swap-in where available. Do not label it disk `await`, milliseconds per I/O or a rate without checking implementation. |

`/proc/PID/io` provides a useful fallback and cross-check. The following names are cumulative counts, not interval rates:

| Field | Unit | Meaning |
|---|---|---|
| `rchar`, `wchar` | B | Bytes returned by relevant read/write-family operations; may involve cached or non-storage I/O. |
| `syscr`, `syscw` | calls | Relevant read/write-family call counts; not physical IOPS. |
| `read_bytes` | B | Storage-layer reads attributed to task; block-backed filesystem semantics are most straightforward. |
| `write_bytes` | B | Charged storage-layer writes; can precede writeback. |
| `cancelled_write_bytes` | B | Writes avoided after having been charged; do not universally subtract this from another field as completed device traffic. |

The procfs I/O file can account for waited-for children. Its access is permission checked; accounting depends on kernel features and file system behavior, and some counters can be subject to non-atomic reads on certain architectures. Treat a disappearing process, inaccessible file or unexpected counter decrease as invalid/missing evidence until explained. Never change ptrace settings, elevate privileges or use another user's I/O file to bypass a restriction.

```text
read syscall --> page cache hit --> application bytes increase
                   |
                cache miss --> block or remote storage path
                               --> task-attributed storage bytes may increase
write syscall --> dirty page --> later writeback --> device request completion
                       |
                    truncation --> possible cancelled write accounting
```

### 6.1 Worked I/O examples — CALCULATED

Suppose `rchar` increases by 8,388,608 B over 2 s and `read_bytes` increases by 2,097,152 B over the same interval. Application-facing read accounting rate is `8,388,608 / 2 / 1,048,576 = 4 MiB/s`. Attributed storage read rate is `2,097,152 / 2 / 1024 = 1024 KiB/s = 1 MiB/s`. This difference is consistent with caching or other accounting boundaries; it does not prove a 75% cache-hit ratio (byte accounting populations may differ).

`write_bytes` increases by 524,288 B and `cancelled_write_bytes` by 131,072 B over 2 s. Rates are 256 KiB/s and 64 KiB/s respectively. A simple subtraction is 192 KiB/s but is not measured durable throughput. Check writeback scope, device throughput and application completion separately.

If `syscr` increases by 40 in 2 s, that is 20 read-family calls/s, not 20 device IOPS. A separate device might complete 100 requests in 2 s, yielding 50 IOPS; different request merging, caching, readahead and other tasks can explain the distinction.

If a supported raw cumulative block-delay field increases by 15 clock ticks over 2 s and its documented clock tick is 0.01 s, the accounted delay delta is 0.15 s. This calculation is for that raw counter and documented unit, not a universal reinterpretation of the printed `iodelay` column. Delay accounting may be absent or disabled, in which case a zero/blank is not proof of no delay. Compare task state, timing and later device `await` instead of deriving request latency from this number.

## 7. Context switches and scheduling awareness

The `-w` report adds `cswch/s` (voluntary switches per second) and `nvcswch/s` (involuntary switches per second). A voluntary switch may occur when a thread gives up execution to wait for a resource; an involuntary switch occurs when the scheduler preempts it. Both are normal. Context-switch rate is not the duration of a context switch, nor the time spent waiting. The system-wide `vmstat cs` covers a different population than a selected task. Thread-level scope matters: `/proc/PID/status` counters describe the selected task, which may be the thread group leader rather than every thread's cumulative switches.

Worked example: an owned task's voluntary count changes 100 → 160 and involuntary 8 → 14 over 3 s. Rates are `60/3 = 20/s` and `6/3 = 2/s`. If CPU usage is low and voluntary switches high while useful throughput remains healthy, this may be normal event-driven waiting. If involuntary switches rise alongside runnable demand and step latency, investigate competition and affinity. Neither rate independently proves excess switching overhead or a lock problem.

Kernel scheduling delay, synchronous block I/O delay and resource-pressure information have different denominators and accounting sources. Inspect the local manual and permitted read-only interfaces; do not enable kernel instrumentation merely to reproduce a teaching example. Real-time priority and scheduler-policy reporting (`-R` where available) are inspection awareness only; never change the scheduling policy here.

## 8. Correlating task and system measurements

A defensible investigation uses the same workload definition, comparable time window and resource scope. Use task reports to identify **candidates**, then test hypotheses using independent evidence. For example, 90% on one logical CPU is approximately 11.25% of eight equal CPUs' aggregate capacity. A `vmstat` user+system average of 12% could be consistent with one busy worker. It is not exact equality: accounting categories, background tasks, timestamp alignment and CPU entitlement differ. Do not divide a task percentage twice, compare an interval task sample with vmstat's first since-boot report, or sum a thread total with its leader.

| Symptom | Initial task signal | Corroboration | Competing explanation |
|---|---|---|---|
| Slow data processing | high `%CPU`, rising `%wait` | `vmstat r`, per-core activity later, progress/s | serial compute phase or quota rather than host saturation |
| Slow model input | high `kB_rd/s`, major faults | block throughput and later device latency, dataset step timing | normal prefetching or cold cache |
| Service RSS rises | RSS across repeated identical requests | `free` available, cgroup limit later, workload and lifetime | cache warming rather than leak |
| Job appears stuck | low CPU, `iodelay` or switches | process state, logs, progress, pressure where available | expected sleep, remote dependency, lock or missing accounting |
| Many workers | per-thread CPU or switch imbalance | affinity, cgroup scope, work completed | unequal work distribution or I/O waits |

Practical sequence: define symptom and expected output; check ownership and scope; collect a baseline; choose a few relevant task metrics; align with aggregate metrics and application progress as closely as possible; propose competing hypotheses; change one workload variable only under authorization; compare repeated equivalent tests and output correctness. Sequential collectors may not see the exact same interval, so label their windows separately. A later identical workload can support comparison, not retroactive precise alignment. Do not launch several monitors concurrently just to get more data in a constrained lab.

## 9. Lab admission and bounded execution

Use a previously authorized disposable private Linux VM or an approved isolated non-root lab with a private shell, enough headroom and no important workloads. Native Linux/WSL/container may be appropriate for read-only own-process observations if authorized, but physical host and cgroup scopes can differ. No purchase or GPU required. Apply the Stage 00 safe-command policy and Module 05 roadmap §4. Use a dedicated ordinary-user Bash session with no unrelated children. Do not use root, sudo, broad process selection, attach/tracing, stressors, deliberate swapping, raw devices or configuration changes. Only start a finite `sleep` proxy, not a CPU or storage stress workload. Before admission check workspace and resources using prior lessons, and confirm 8-second child lifetime and one collector at a time are within owner-approved limits. Stop on ownership uncertainty, missing required command, permission error, identity change, lost responsiveness or unexpected collector output. Do not signal unrelated tasks. If collector times out, wait for the finite child normally; if uninterruptible or identity is uncertain, stop experimentation and escalate.

The following scripts use a literal `--admitted` argument as a second confirmation after the manual checks. It is not proof of authorization. Create each script as a new file in the admitted private directory using your editor, inspect it, run `bash -n filename.sh`, then run it as ordinary user. No evidence file is created by the scripts; if retaining output, redirect only to a new private path, inspect and sanitize before sharing. Commands print limited fields but may still expose numeric identities or system inventory. `timeout` is a bounded wrapper for ordinary execution, not a guarantee against all kernel stalls. Do not repeat failed commands with elevated privileges. The scripts intentionally capture nonzero status instead of relying on `set -e`.

## 10. Guided practical A — live pidstat on an owned child

**DOCUMENTED / proposed learner execution.** Prerequisite: installed sysstat, supported options and permitted access. If unavailable, skip the child creation and use §11 and §12. Expected result: three periodic reports for the finite owned child, followed by an average section where supported, with low displayed CPU/fault/I/O activity; exact values vary. No signals are sent by the script to the workload. `sleep` is an ordinary waiting proxy, not a storage-bound simulation of device I/O.

Save as `pidstat-owned.sh`:

```bash
#!/usr/bin/env bash
set -u
set +e
if (( EUID == 0 )) || [[ ${1:-} != --admitted ]]; then
    printf 'Refusing: ordinary user and manual admission required.\n' >&2
    exit 2
fi
for cmd in pidstat ps sleep timeout date; do
    command -v "$cmd" >/dev/null || {
        printf 'BLOCKED: %s unavailable\n' "$cmd" >&2; exit 3;
    }
done
pidstat -V || exit 3
# Capture the controlled child's identity: PID, parent, effective UID,
# command and kernel start time. Read only the known child.
identity() {
    local row raw tail ipid ippid iuid icomm
    local -a fields
    row=$(LC_ALL=C ps -p "$1" -o pid=,ppid=,euid=,comm=) || return 1
    read -r ipid ippid iuid icomm <<< "$row"
    [[ $ipid == "$1" && $ippid == "$$" && $iuid == "$EUID" && $icomm == sleep ]] || return 1
    IFS= read -r raw < "/proc/$1/stat" || return 1
    tail=${raw##*) }
    read -r -a fields <<< "$tail"
    [[ ${fields[19]:-} =~ ^[0-9]+$ ]] || return 1
    printf '%s %s %s %s %s\n' "$ipid" "$ippid" "$iuid" "$icomm" "${fields[19]}"
}
sleep 8 & p=$!
before=$(identity "$p")
if [[ -z $before ]]; then
    printf 'BLOCKED: child identity not verified\n' >&2
    wait "$p"; exit 4
fi
printf 'Start UTC: '; date -u +%FT%TZ
printf 'Owned child identity: %s\n' "$before"
LC_ALL=C TZ=UTC S_COLORS=never timeout 6s pidstat -u -r -d -p "$p" 1 3
collector_rc=$?
printf 'End UTC: '; date -u +%FT%TZ
after=$(identity "$p")
wait "$p"; child_rc=$?
printf 'collector_status=%s child_wait_status=%s\n' "$collector_rc" "$child_rc"
if [[ -z $after || $before != "$after" ]]; then
    printf 'PENDING: identity continuity not established\n' >&2; exit 4
fi
if (( collector_rc != 0 || child_rc != 0 )); then
    printf 'PENDING: collector or child failed\n' >&2; exit 4
fi
printf 'Collection completed; inspect report rows and units before acceptance.\n'
```

If `vmstat` is available, first record UTC and run `LC_ALL=C TZ=UTC timeout 6s vmstat 1 4` in the admitted private shell; record the status and keep only the three current interval rows for baseline comparison. This is a separate pre-workload window, not concurrent task activity. Then invoke `bash pidstat-owned.sh --admitted` after admission. `identity` handles spaces in the stat command field by removing the prefix through the last `) ` delimiter before accessing field 22 (start time). The array starts at stat field 3; its index 19 is field 22. This is scoped to the known `sleep` fixture. The `ps` row also checks parent and effective UID. The child may exit before a post-check on a heavily delayed host; that makes continuity pending, not permission to select another task. `wait` returns the child status and reaps it. `timeout` manages only the collector command; the child is a separate, finite job.

Manual verification is essential: identify exactly three time-stamped interval rows in each selected category for the target (or equivalent combined format); exclude headings and average rows; verify selected PID and missing columns; ensure wait status 0; report start/end, interval, tool version and scope. A zero collector exit does not satisfy these checks automatically. If the target disappeared, if unsupported columns were shown, or if a row was missing, report the affected metric as PENDING/BLOCKED and do not substitute zeros. Optional `-w` or `-t` can be studied using a new finite child with the same safety procedure, only if local manual confirms support; no live multithreaded benchmark is required.

## 11. Guided practical B — read-only procfs fallback and independent comparison

This fallback is not an implementation of `pidstat`. It teaches how to inspect owned-process counters and selected system observations using existing tools. It targets its own Bash script process, rather than a different PID. The helper programs and waited children can contribute to some counters; observer overhead is part of what you are measuring. The process's numeric identity and start time are checked, and timestamps are collected, but no precision timing guarantee is made. The two snapshots include a single `sleep 1`; elapsed sampling time also includes collection overhead. No storage writes or stress are intentionally generated.

Save as `pidstat-proc-fallback.sh`:

```bash
#!/usr/bin/env bash
set -u
set +e
if (( EUID == 0 )) || [[ ${1:-} != --admitted ]]; then
    printf 'Refusing: ordinary user and manual admission required.\n' >&2; exit 2
fi
for cmd in awk ps sleep vmstat date getconf timeout; do
    command -v "$cmd" >/dev/null || {
        printf 'BLOCKED: %s unavailable\n' "$cmd" >&2; exit 3;
    }
done
p=$$
LC_ALL=C ps -p "$p" -o pid,ppid,euid,stat,rss,vsz,comm || exit 4
printf 'CLK_TCK='; getconf CLK_TCK || exit 4
start_identity=''
# A missing field is printed as MISSING, not 0; repeated keys are invalid.
snapshot() {
    local tag=$1 raw rest up ignored index
    local -a fields
    printf '\nSNAPSHOT %s UTC: ' "$tag"; date -u +%FT%TZ || return 1
    read -r up ignored </proc/uptime || return 1
    printf 'uptime_seconds=%s\n' "$up"
    IFS= read -r raw < "/proc/$p/stat" || return 1
    rest=${raw##*) }
    read -r -a fields <<< "$rest"
    for index in 7 9 11 12 19; do
        [[ ${fields[index]:-} =~ ^[0-9]+$ ]] || return 1
    done
    if [[ -z $start_identity ]]; then start_identity=${fields[19]}; fi
    [[ ${fields[19]} == "$start_identity" ]] || return 1
    printf 'minflt=%s majflt=%s utime_ticks=%s stime_ticks=%s start_ticks=%s\n' \
        "${fields[7]}" "${fields[9]}" "${fields[11]}" "${fields[12]}" "${fields[19]}"
    LC_ALL=C awk '
        BEGIN { n=split("State Pid PPid VmSize VmRSS Threads voluntary_ctxt_switches nonvoluntary_ctxt_switches", keys, " "); for(i=1;i<=n;i++) want[keys[i]]=1 }
        { k=$1; sub(/:$/, "", k); if(k in want){ seen[k]++; row[k]=$0 } }
        END { for(i=1;i<=n;i++){ k=keys[i]; if(seen[k]==1) print row[k]; else print k ": " (seen[k]>1 ? "INVALID_DUPLICATE" : "MISSING") } }
    ' "/proc/$p/status" || return 1
    if [[ -r /proc/$p/io ]]; then
        LC_ALL=C awk '
            BEGIN { n=split("rchar wchar syscr syscw read_bytes write_bytes cancelled_write_bytes", keys, " "); for(i=1;i<=n;i++) want[keys[i]]=1 }
            { k=$1; sub(/:$/, "", k); if(k in want){ seen[k]++; val[k]=$2; nf[k]=NF } }
            END { for(i=1;i<=n;i++){ k=keys[i]; if(seen[k]==1 && nf[k]==2 && val[k] ~ /^[0-9]+$/) print k ": " val[k]; else print k ": " (seen[k]==0 ? "MISSING" : "INVALID") } }
        ' "/proc/$p/io" || printf 'BLOCKED: I/O read failed\n' >&2
    else
        printf 'BLOCKED: own process I/O accounting unreadable\n'
    fi
}
snapshot A || exit 4
sleep 1 || exit 4
snapshot B || exit 4
printf '\nSEPARATE SYSTEM WINDOW UTC: '; date -u +%FT%TZ
LC_ALL=C TZ=UTC timeout 6s vmstat 1 4
rc=$?
printf 'System window end UTC: '; date -u +%FT%TZ
printf 'vmstat_status=%s\n' "$rc"
(( rc == 0 )) || exit 4
printf 'Fallback completed; pidstat live verification remains separate.\n'
```

Invoke `bash pidstat-proc-fallback.sh --admitted` after admission. The script selects raw stat fields 10, 12, 14, 15 and 22; excludes child CPU and fault fields; reports status and I/O fields by name. `utime` may contain guest time; do not double-count it. `/proc/uptime` is used as an approximate elapsed reference in the same boot; precision is limited and it includes suspend time. Do not calculate rates if uptime resets, suspend occurs, elapsed is nonpositive or identity changes. Individual procfs reads are not simultaneous; use the nominal measurement window as an approximation, not an exact hardware measurement. `awk` status output preserves text fields; check numeric units and values manually before calculations. If an I/O read fails, the fallback is only partially complete even if script exit is zero. Task and system windows are explicitly separate; do not claim exact reconciliation. `vmstat` first row is since boot for applicable rate/CPU fields, then three interval rows (see lesson 11).

**Learning tasks:** Record A/B values and calculate valid deltas for fault, CPU, context-switch and I/O counters. Keep RSS and VSZ as levels; compare rather than divide by time unless describing a trend with explicit units. Report missing fields separately. Compare quiet-system interval rows with the task observations, and explain why they need not match. The script completes naturally; the one foreground sleep is waited for by Bash. Do not infer storage activity from a positive `rchar` delta. Retain sanitized evidence privately and clean up only the new files you created, after inspection. No system configuration rollback is required.

## 12. Diagnostic reasoning — six simulated cases

All following numbers are **SIMULATED**, not measured hardware or application results. Each window is 1 s unless otherwise stated. A task's `%CPU` uses one-CPU normalization; `vmstat` CPU categories are system-scope proportions. Assume comparable workload windows only where explicitly stated. These fixtures provide analytical practice when sysstat is unavailable; they do not establish live pidstat proficiency.

### Case A — high CPU with one busy worker

Eight fully available logical CPUs. Task A `%usr=85`, `%system=5`, `%CPU=90`, `%wait=0`; `vmstat us=11, sy=2, id=87, r=1`. The job's records/s fell. The task used about 0.9 CPU-s/s, or 11.25% of aggregate CPU-time capacity. The system report is compatible with a mostly serial worker, not proof of whole-host CPU saturation. Check per-core utilization, other workers and equivalent input/output processing time. A competing explanation is more computationally expensive records; compare fixed input and correct output, not merely CPU percentage.

### Case B — CPU delay under limited entitlement

Two CPU equivalents of entitlement in a cgroup, four runnable workers; one worker `%CPU=48`, `%wait=40`, aggregate host idle 70%. High runnable delay suggests CPU scheduling competition despite host idle time. Verify the worker's actual cgroup, quota/throttle counter changes and affinity; check per-thread activity and progress. It could be a restrictive affinity set rather than quota. Do not change limits or niceness on a shared host.

### Case C — page faults and growing RSS

Initial RSS 256 MiB, later 384 MiB, `minflt/s=1200`, `majflt/s=12`; input batch size doubled. `MemAvailable` declined and task progress slowed. First touch and caching may explain faults, larger work may explain memory growth. Compare equal workload size, available memory, active swap and later PSI; look for repeated growth after work completion. A leak is unverified. Do not induce OOM or drop caches.

### Case D — cached input versus device bottleneck

Task `rchar` delta 8 MiB, `read_bytes` delta 0 over 2 s, `kB_rd/s=0`; aggregate block input 0 KiB/s in comparable windows, dataset records/s healthy. Read bytes returned to the application can originate from cache or another non-block source. No storage saturation is shown. Verify the actual data source and device mapping; zero attributed storage bytes alone does not prove all reads came from page cache. If throughput is slow, check CPU parsing and remote dependencies.

### Case E — writer and slow service

Worker A reports `kB_wr/s=8192`; service B's request latency doubles. Device metrics are not yet collected. The writer may be legitimate checkpoint work, writing to another filesystem, or its writes may be deferred. Correlate actual target device, later `iostat` queue/latency, service logs and before/after progress. A common triggering deployment could cause both. Do not kill worker A because it has the largest rate; no verified cause or approved remediation exists.

### Case F — context switches and absent accounting

Service C `%CPU=3`, `cswch/s=200`, `nvcswch/s=1`, `iodelay=0` and the delay-accounting interface is known disabled; p95 latency increased on a stable, sufficiently sampled workload. Voluntary switching may reflect normal network/event waits, a lock or blocking I/O. `iodelay=0` is not reliable evidence of no I/O delay here. Check task state, API readiness, network timings, logs and workload progress; if available, collect supported scoped delay data without changing permissions. Escalate unknown causes. Do not identify a deadlock or disk failure from these values.

## 13. Evidence worksheet and verification contract

Use the existing Stage 1 evidence register conventions. Record `OBSERVED`, `DOCUMENTED`, `CALCULATED`, `SIMULATED`, `HYPOTHESIS`, `VERIFIED FINDING`, `PENDING/BLOCKED` accurately. A successful command is not a verified root cause. A simulation is never a live test. Include UTC bounds, boot continuity, environment class, tool/kernel versions, effective CPU scope, workload definition and output correctness, selected task identity (sanitized), interval/count, normalization, report category, metric unit, source field, error/exit status, identity continuity, observer overhead and cleanup result.

| Sample | Scope / identity | Window and unit | Field A | Field B | Delta / level | Status / limitations |
|---|---|---|---|---|---|---|
| A → B | owned task token | actual approximate elapsed s | raw counter | raw counter | rate if valid | OBSERVED/CALCULATED |
| A | selected process | UTC snapshot | RSS KiB | — | level | OBSERVED or MISSING |
| 1–3 | visible system | 1 s nominal each | r, b, us, sy | si/so, bi/bo | interval report | OBSERVED, separate window |
| Case | simulated workload | stated assumptions | fixture value | fixture value | calculation | SIMULATED |

Before accepting a calculation: ensure identical task identity, same counter meaning, compatible unit and scope, positive elapsed time, no reset, no malformed value, and reasonable precision. Distinguish measured zeros from missing/unsupported data and rounded values. Avoid collecting private arguments, paths, environment values and unrelated process information. Keep original sanitized evidence, include exact commands and status, and record which observations remain absent. A change in the application's useful output or correctness is central to performance verification.

## 14. Engineering applications, compatibility and trade-offs

Data engineering: separate CPU parsing from I/O fetch or worker imbalance; adjust only a controlled task's input or concurrency after verification. Backend/SRE: correlate per-worker execution and faults with response latency and errors; high consumption may indicate a worker doing useful work rather than the culprit. MLOps/AI infrastructure: connect CPU preprocessing, host memory, I/O and training-step progress before assuming GPU starvation. Inference: per-process execution and context-switch patterns can suggest queueing or waiting; application latency and completed requests are needed. Do not require actual ML libraries, GPU access, cloud instances or paid APIs here.

| Environment | What can differ | Correct response |
|---|---|---|
| Native Linux | Kernel options, sysstat release, CPU count and ownership policy | Consult installed manuals and record version. |
| Virtual machine | Virtual CPUs, guest-visible counters and host contention | Do not infer physical host capacity or device saturation. |
| WSL | Kernel features, procfs visibility and package availability | Use allowed fallback; unsupported features stay pending. |
| Container | PID namespace, procfs mounts, cgroup quota, memory scope | Map actual entitlement later; no host-wide claims. |
| Shared server | Restricted process accounting, security and other workloads | No unapproved scans, no policy bypass; use private lab or fixtures. |

Frequent sampling may expose bursts but increase CPU and I/O overhead; long intervals can hide short-lived jobs. Process-level metrics cost less than exhaustive tracing but lose application context. Finer thread detail can expose imbalance but multiplies rows and may double-count memory. More workers may improve throughput until resource contention, queueing, memory demand or quotas dominate. Resource-efficient engineering reduces infrastructure cost only when matched workload correctness and measured useful throughput/latency support the change. Use the smallest set of scoped measurements that distinguishes hypotheses. Defer device benchmarks, profiling, cgroup changes and accelerator optimization to their respective lessons.

## 15. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Use unscoped `pidstat` on a shared host | Select one verified owned PID only. |
| Treat no interval as the latest second | Use explicit interval and count; document window. |
| Add all process and thread rows | Choose one aggregation level; avoid duplicate accounting. |
| Treat 150% CPU as impossible | Identify the one-CPU normalization and concurrency. |
| Assume `-I` uses effective cgroup capacity | Verify tool processor denominator and actual entitlement separately. |
| Interpret `%wait` as disk wait | It describes runnable scheduling delay where supported. |
| Interpret every fault as a disk read or crash | Separate minor/major faults, error conditions and device activity. |
| Equate RSS to unique RAM or rising RSS to a leak | Compare mappings, workload, scope and lifetime. |
| Treat `kB_wr/s` as durable writes | Distinguish attribution, buffering and writeback. |
| Treat read-call count as IOPS | Compare device completions in the relevant layer later. |
| Treat `iodelay=0` or an inaccessible field as no waiting | Record unsupported, unknown or rounded data. |
| Compare pidstat task rates with vmstat's first report | Use comparable current interval rows. |
| Kill the highest-consuming task | Establish impact, hypothesis, authorization and recovery plan first. |
| Ignore collector errors or PID reuse | Validate rows, identity and status; stop if uncertain. |

## 16. Independent practice (attempt before requesting solutions)

1. A task's user and system tick deltas are 96 and 24, elapsed 2 s, `CLK_TCK=100`. Compute CPU-s, one-CPU utilization and eight-CPU aggregate share. Explain which denominator would change in a cgroup with 0.5 CPU equivalent quota.
2. Compare a lifetime CPU observation of 8% with an interval observation of 120%. Construct a plausible numerical task history and explain the role of multiple threads. Do not assume both use the same normalization.
3. A process shows VSZ 2 GiB, RSS 512 MiB and system total 8 GiB. Compute RSS fraction and explain why the virtual-minus-resident value cannot be declared swapped memory. Provide two hypotheses for growing RSS at fixed input size.
4. Given minor faults 900 → 1050 and major faults 5 → 9 over 2.5 s, derive rates; explain why page-size multiplication cannot identify storage bytes. What extra measurements distinguish paging pressure and a cold file-backed cache?
5. Given `rchar` delta 12 MiB, `read_bytes` delta 3 MiB and `syscr` delta 120 over 3 s, calculate each appropriate rate. Explain why `syscr/s` and IOPS are not equivalent. Identify a second evidence source for device behavior.
6. A task's voluntary switches rise from 400 to 460 and nonvoluntary from 40 to 70 in 2 s, with CPU at 35%. Compute switching rates and propose two competing explanations for a slowdown. Choose corroborating observations and do not propose a configuration change.
7. In an admitted environment run the guided PID-specific practical (or fallback). Submit three valid interval rows per available category or two verified raw snapshots, and three system interval rows with separate window labels. Explain missing fields, verify natural process completion, and independently calculate at least one rate from raw counters. If sysstat unavailable, explicitly mark the live task as pending.
8. Review cases B and E. For each, write a symptom, two hypotheses, discriminating test, scope/authorization requirements, output-correctness check and a criterion that would falsify the favored hypothesis. Explain why the largest resource consumer is not automatically the incident cause.

## 17. Mastery verification and downstream dependencies

Before advancing, explain in your own words why per-process monitoring is valuable, demonstrate PID and thread scope, interpret every core CPU/memory/I/O column and context-switch units, compute valid rates and normalize CPU explicitly, distinguish minor faults from major faults and I/O bytes from device traffic, distinguish RSS/VSZ and memory entitlement, and present a scoped diagnosis with competing hypotheses. Verify the independent exercises without copying solutions. Provide a sanitized evidence record and confirm natural child completion; no unauthorized changes are acceptable. A fixture-only path can satisfy analytical understanding but does not prove live `pidstat` execution; record that practical gate as PENDING/BLOCKED until an authorized supported environment is available. A live command success does not establish interpretation mastery.

Next, `13-mpstat-per-core-utilization-and-cpu-imbalance.md` examines aggregate versus individual logical CPU observations. Reuse this lesson in `14-sar-system-activity-and-historical-metrics.md`, later `15-iostat-device-latency-utilization-and-throughput.md`, `16-iotop-and-per-process-disk-io.md`, `24-cgroup-resource-limits-cpu-memory-and-oom-events.md`, `34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md` and the ML training/inference diagnostic lessons. The integrated labs and projects require a verified combination of system and task observations, not a collection of isolated screenshots.

For local documentation practice, inspect the installed `man pidstat`, `man proc_pid_stat`, `man proc_pid_io`, `man proc_pid_status`, `man ps` and `man vmstat` where installed. Match field descriptions to the actual installed release and record unavailable features; do not assume a different distribution's output is identical.
