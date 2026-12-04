# 11 — vmstat: Memory, Paging, Run Queue and I/O Wait

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**File:** `11-vmstat-memory-paging-run-queue-and-io-wait.md`  
**Version:** 1.0 — reviewed learning-content candidate; unconditional freeze withheld (separate review).  
**Scope:** Foundational Linux system activity and evidence-based troubleshooting, not production incident authority.

## 1. Purpose, prerequisites and outcomes

You have already learned that a system's resources are finite, that a measurement is meaningful only with its denominator and scope, and that Linux memory occupancy does not automatically imply memory pressure. This lesson connects those ideas into a single time-oriented view. `vmstat` is a first-pass diagnostic tool: it helps decide which resource to investigate next. It is not an automatic root-cause detector.

Review these existing lessons rather than repeating their entire content:

- [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md): capacity, utilization, saturation and errors.
- [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md): counters, gauges, intervals and observer overhead.
- [03 — Load average and pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md): runnable tasks, uninterruptible waits and load history.
- [04 — Process inspection](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md): PID, PPID, process states and natural cleanup.
- [06 — top/htop](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md): process versus aggregate CPU accounting.
- [08 — CPU topology](08-lscpu-nproc-and-cpu-topology.md): effective CPU availability, affinity and quotas.
- [09 — Procfs](09-proc-cpuinfo-meminfo-and-process-status.md): dynamic kernel interfaces and field units.
- [10 — Memory and swap](10-free-available-memory-page-cache-and-swap.md): available RAM, reclaim, cache and swap occupancy.

Reuse Stage 0 CPU execution, process scheduling, virtual memory and storage architecture; Module 03's validation and evidence conventions; Module 04's network diagnostics. If you cannot explain a gauge versus a counter, `S` versus `D`, or swap used versus swap activity, revise the relevant upstream lesson before attempting live work. Actual prior mastery is not assumed.

By the end, independently:

1. Explain how `vmstat` obtains and transforms system measurements.
2. Interpret every standard VM-mode field, including version-dependent fields.
3. Separate initial historical rates from later interval rates and instantaneous values.
4. Calculate CPU time shares, swap rates, block throughput and event rates with correct units.
5. Distinguish CPU contention, memory pressure, storage activity, virtualization and normal waiting as competing hypotheses.
6. Collect bounded, timestamped, non-root observations, correlate evidence, and state what is unknown.
7. Propose a discriminating test instead of declaring a bottleneck from one column.

**Evidence policy:** Explanations tied to sources are DOCUMENTED. All invented tables are SIMULATED or ILLUSTRATIVE; numerical derivations are CALCULATED. Only execution performed in an admitted environment with retained evidence is OBSERVED. Hypotheses remain HYPOTHESES until tested. Missing or denied data is PENDING/BLOCKED, not zero. The separate review contains author-side tests, not your own learning evidence.

## 2. What vmstat measures and how it works

Think of a data-processing worker reading records, transforming them and writing results. The kernel schedules the worker, manages memory and issues I/O. These actions leave accounting records. `vmstat` reads kernel-exported statistics and presents several resource categories in one compact report. It does not measure your specific worker's latency, data correctness or completed records unless you collect those separately.

```text
Workload: read -> compute -> write -> useful result
              |       |       |
Linux:    scheduler   VM    block layer / drivers
              |       |       |
          /proc/stat  /proc/meminfo  /proc/vmstat
                      (and other kernel data as needed)
                         |
          vmstat: snapshot + counter deltas + normalization
                         |
      r b | swpd free buff cache | si so | bi bo | in cs | CPU %
                         |
          Compare with workload progress and other evidence
```

The usual procps-ng implementation uses system statistics, memory accounting and virtual-memory event information. Exact implementation details depend on the release. The report combines different measurement types. A row is not one atomic snapshot of every kernel subsystem. Readers and the monitored workload can run while counters change. Even an idle machine executes housekeeping and the collector itself.

| Type | Examples | Meaning |
|---|---|---|
| Current count | `r`, `b` | Number of tasks at the sampling instant; no averaging across the interval |
| Current amount | `swpd`, `free`, `buff`, `cache` | Memory accounting at collection time |
| Derived rate | `si`, `so`, `bi`, `bo`, `in`, `cs` | Work/activity per unit time; initial versus later rows have different windows |
| Fraction | `us`, `sy`, `id`, `wa`, `st`, optional `gu` | Share of aggregate accounted CPU time |

A high value is not inherently bad; a low value is not inherently good. The question is whether useful work progresses at its required rate and latency, within the available resources. `vmstat` does not show device response time, individual process I/O, GPU utilization, network round-trip time, tail request latency or an application error rate.

## 3. Command syntax, tools and sampling

Standard procps-ng syntax: `vmstat [options] [delay [count]]`. Delay is in seconds. Count limits reports; without it, repeated reporting generally continues until interrupted. Keep a finite count in this curriculum. Check `vmstat -V`, `vmstat --help`, and the local `man vmstat` before using any option. BusyBox and older implementations can differ. Do not install anything during an observation without the existing package-review procedure.

| Command or option | Purpose and boundary |
|---|---|
| `vmstat` | Single report; historical rate/CPU fields, current process/memory fields |
| `vmstat 1 4` | Four reports: initial row plus three one-second interval rows on the documented implementation |
| `vmstat -y 1 3` | Omit initial historical report; on tested procps 4.0.4 gives three interval rows |
| `-n` | Print header once; retain header for parsing |
| `-w` | Wider columns; not a different measurement |
| `-t` | Append local-time timestamp; set `TZ=UTC` for consistent UTC labels and record UTC explicitly |
| `-S K` | Use 1024-byte units for memory and swap fields in procps; block rates retain KiB/s |
| `-a` | Replace buffer/cache columns with inactive/active memory; verify headers |
| `-s` | One report of memory statistics and event counters; different schema, not a time series |
| `-f` | Cumulative task creation count, including thread creation; not current process count |
| `-d`, `-D`, `-p` | Device/summary/partition modes; awareness only, defer device-level diagnosis to lesson 15 |
| `-m` | Slab information; may require access not granted to this lab; do not execute here |
| `-V`, `--help` | Version and local capability checks |

`-S k`, `-S K`, `-S m`, and `-S M` represent decimal kB, binary KiB, decimal MB, and binary MiB respectively. The local documentation and version-specific source must agree before interpreting swap rates; older manual wording has differed (see the separate review report). Prefer `-S K` throughout this lesson. Use `free -b` for exact reported byte totals. Do not parse display columns from a different mode as if they were normal VM mode.

### 3.1 Timeline and initial report

```text
Collector starts          sample 1       sample 2       sample 3
       t0                    t1             t2             t3
       |---------------------|--------------|--------------|
       row 1                 row 2          row 3          row 4
       initial               interval       interval       interval
       historic CPU/rates    (t0,t1]        (t1,t2]        (t2,t3]
       all rows also contain current process/memory observations
```

The initial rates and CPU proportions are intended to represent history since boot, not the preceding second. First-row implementation quirks exist; use the first row only as an explicitly labeled historical report and prefer later intervals for comparison. Some 4.0.4 builds may have anomalies in the initial context-switch rate and interval guest-time accounting. Treat these fields cautiously unless their implementation has been verified; the initial row is unsuitable for current-rate comparison. `-y` omits the first report when supported. Verify actual row count rather than assuming all implementations behave alike. `-t` labels the report time; it is not a high-resolution monotonic timer. Clock jumps and scheduler delays can affect the apparent elapsed time. The tool may calculate rates using the requested interval rather than precise actual elapsed time; for your own raw-counter rates use measured monotonic elapsed time (lesson 02).

## 4. Reading the report: processes and run queues

`r` describes runnable tasks: those executing or ready for execution. It is not merely tasks queued behind a busy CPU and does not count all sleeping workers. `b` describes tasks counted as blocked on I/O completion; it is not an exhaustive census of every uninterruptible or waiting task. Tasks can be threads, not necessarily distinct application processes. A collector can contribute to the sampled runnable count.

```text
Runnable tasks ------ scheduler ------ eligible CPU(s)
      ^                                  |
      |                                  | needs data / resource
      +------ wake-up <--- completion ---+--- blocked task

Ordinary interruptible sleep (S) can be waiting for a timer or event.
Uninterruptible state (D) can include waits beyond physical disk I/O.
```

Use lesson 03: load average is a smoothed measure of runnable and qualifying uninterruptible demand; `r` and `b` are current observations. A previous busy period may leave load elevated after the runnable count falls. The exact accounting definitions differ, so do not assert `load == r + b`.

**CALCULATED example:** In a simplified system with two eligible CPUs, six continuously runnable tasks, all eligible for both CPUs and no other restriction, at most two can execute simultaneously; at least four cannot execute at that instant. This is not a measurement of individual wait times. With six visible CPUs but a cgroup quota of two CPU equivalents, the same six may execute briefly in parallel and be throttled later. Host-wide `r` and a container's quota are not interchangeable denominators. Check scope, affinity and per-core use (lessons 08, 13, 24).

## 5. Memory and swap fields

| Field | Unit with `-S K` | Interpretation and limit |
|---|---|---|
| `swpd` | KiB | Used swap space; occupancy, not a rate |
| `free` | KiB | Unused RAM; not estimated available RAM |
| `buff` | KiB | Buffer accounting; not all kernel memory |
| `cache` | KiB | Tool-defined cache accounting; inspect version and meminfo, not a uniquely attributable application allocation |
| `inact`, `active` | KiB | Inactive/active memory in `-a` mode; not equivalent to unused/used or immediately reclaimable/unreclaimable |
| `si` | KiB/s | Swap-in activity; not swap capacity or all page faults |
| `so` | KiB/s | Swap-out activity; not all storage writes |

Review lesson 10: demand paging brings pages into memory when needed. File-backed pages can often be re-read from their backing file; anonymous pages may require swap backing when reclaimed. Page faults need not involve disk. `swpd` can remain elevated after earlier swapping stops. Memory pressure may instead involve reclaim without swap, allocation stalls or a cgroup limit. Swap may be compressed or backed by a device other than a physical disk; the activity rate is logical accounting, not necessarily physical device throughput. The presence of zero swap capacity does not prove memory health.

### 5.1 Worked memory calculations

**ILLUSTRATIVE:** system total 8 GiB, `free=524288` KiB, `MemAvailable=3145728` KiB, `swpd=1048576` KiB, swap capacity 2 GiB. No current `si` or `so` recorded above display resolution.

- Free RAM = 524288 / 1048576 = 0.5 GiB, or 6.25% of total.
- Available RAM = 3145728 / 1048576 = 3 GiB, or 37.5%.
- Estimated unavailable RAM = 8 - 3 = 5 GiB, not uniquely owned application RAM.
- Swap used = 1 GiB; 1 / 2 × 100 = 50% of configured capacity.
- No observed swapping in this window does not establish that swapping never occurs or that all memory constraints are absent.

**Counter example:** `/proc/vmstat` exposes `pswpin` and `pswpout` page counters. Assume 4096 B base pages (check `getconf PAGESIZE` on your platform). Over 2.5 actual seconds, `pswpin` increases by 128 pages and `pswpout` by 64 pages. Swap-in = 128 × 4096 / 2.5 = 209715.2 B/s = 204.8 KiB/s. Swap-out = 64 × 4096 / 2.5 = 104857.6 B/s = 102.4 KiB/s. A display can round these rates. Use the appropriate units for the underlying counter; not all fields in `/proc/vmstat` are page counters.

## 6. Block I/O, interrupts and context switches

| Field | Unit | Meaning |
|---|---|---|
| `bi` | KiB/s | Aggregate block input accounting (read direction) |
| `bo` | KiB/s | Aggregate block output accounting (write direction) |
| `in` | interrupts/s | Reported interrupt activity, including clock interrupts |
| `cs` | switches/s | Reported context-switch activity; see initial-row limitation |

In ordinary VM mode, procps derives block rates from `pgpgin`/`pgpgout` and event rates from system counters. The block fields are not IOPS, block counts or per-process metrics. Logical and physical traffic can differ because of caching, writeback, virtual storage, layering and accounting conventions. A program can read data from cache without corresponding device reads. Buffered writes can be accounted at different times from application requests. Lesson 15 develops device-level metrics and queueing. Never infer request latency from KiB/s alone.

Interrupts are notifications that cause the kernel to handle events; context switches transfer execution between schedulable tasks. They are related but neither implies the other on every occurrence. Scheduling, timers, networking and storage can all affect these values. High `cs` can be normal for a highly concurrent service; high `in` need not mean a hardware fault. Compare with useful work, CPU system time and baseline. `in` and `cs` are rates; do not confuse them with cumulative `/proc/stat` counts.

**CALCULATED example:** block input increases by 8192 KiB over 2 seconds, output by 2048 KiB. Input = 4096 KiB/s = 4 MiB/s; output = 1024 KiB/s = 1 MiB/s. If 400 actual requests completed in those two seconds, IOPS = 200, but vmstat does not supply that request count. Without it, IOPS is unknown. If `intr` increases by 6000 and `ctxt` by 9000 during 3 seconds, rates are 2000 interrupts/s and 3000 switches/s. For 1500 completed records in the same matched interval, switches per record = 9000 / 1500 = 6, not six switches by each record or worker.

## 7. CPU percentages: what is included and what is not

| Field | Meaning in typical procps VM mode | Caution |
|---|---|---|
| `us` | User-mode time including nice time, typically excluding separately displayed guest time | Not necessarily your application |
| `sy` | Kernel execution, commonly including IRQ and softirq accounting | High value may be expected for I/O or networking |
| `id` | Idle CPU accounting excluding separately reported I/O wait on modern Linux | Not guaranteed capacity for your workload |
| `wa` | CPU I/O-wait accounting | Not task wait duration, disk busy%, or device latency |
| `st` | Virtual CPU time attributed to steal | Does not measure cgroup throttling |
| `gu` | Guest execution time where exposed | Version-dependent; verify source and avoid double counting raw guest fields |

Raw `/proc/stat` CPU counters are in USER_HZ ticks (get `getconf CLK_TCK`); the tool derives shares from differences. On Linux, raw guest and guest_nice are already included in user/nice counters. Add the first eight mutually accounted categories only (user, nice, system, idle, iowait, irq, softirq, steal), not the separate guest subsets. In a clean example without guest time, approximate aggregate execution = `us + sy`; if guest time is reliably reported separately, include it for total execution but not when already counted. Define your convention instead of declaring `100-id` universally equal to useful application execution. `wa` and `st` are not application execution. Percentages can fail to sum to 100 due to rounding, sampling/accounting anomalies or version issues.

### 7.1 Derivation from raw CPU counters (SIMULATED)

| Counter | A | B | Delta |
|---|---:|---:|---:|
| user | 10000 | 10100 | 100 |
| nice | 100 | 110 | 10 |
| system | 3000 | 3030 | 30 |
| idle | 20000 | 20240 | 240 |
| iowait | 500 | 510 | 10 |
| irq | 200 | 204 | 4 |
| softirq | 300 | 306 | 6 |
| steal | 50 | 50 | 0 |
| guest | 0 | 0 | 0 (subset) |
| guest_nice | 0 | 0 | 0 (subset) |

Total delta = 400 ticks. At 100 ticks/s, that is 4 CPU-seconds of accounting (two CPUs over two seconds in this idealized example). `us=(100+10)/400×100=27.5%`; `sy=(30+4+6)/400×100=10%`; `id=60%`; `wa=2.5%`; `st=0%`; `gu=0%`. Executing share = 37.5%, equivalent to 1.5 CPU-seconds or 0.75 CPU equivalents over the two seconds. Rounded displayed percentages may differ. CPU counter values can be reset or occasionally decline; reject invalid deltas and recollect rather than masking them as zero. For example A=800, B=100 for a cumulative counter could indicate reset, different scope or wrap; do not calculate a negative rate or guess wrap size.

### 7.2 Why I/O wait is not a storage diagnosis

The kernel accounts I/O wait while a CPU is idle in circumstances related to outstanding task I/O. A task waiting on I/O is not actively executing on the CPU; other runnable tasks can use that CPU. Attribution is particularly difficult on multicore systems and the raw counter can sometimes decrease. High `wa` may be associated with storage or other relevant I/O waits but does not identify a device, a process, request latency or root cause. Low `wa` can coexist with slow storage because other tasks are keeping CPUs busy. A time interval with high `wa` and no visible blocked tasks at the endpoint can still be valid: different windows are measured.

Compare `b`, workload progress, `bi/bo`, relevant PSI, device metrics and logs. Check per-core imbalance, quotas and network storage before concluding anything about local disk. `st` may indicate virtualized host competition, but cannot by itself prove an overloaded hypervisor. A container's CPU-throttling issue can appear even while host-wide `id` is high; inspect the mapped cgroup read-only (lesson 24).

## 8. Diagnostic workflow and sample scope

```text
Define slow/failed work and its expected behavior
    -> record time, environment, workload and baseline
    -> read vmstat: initial vs three fresh intervals
    -> compare r,b and CPU categories with matching CPU scope
    -> compare free/available, swap occupancy and swap traffic
    -> compare block and event rates with application progress
    -> choose competing hypotheses and targeted second measurement
    -> perform only a safe, controlled test if admitted
    -> verify correctness + performance, document unresolved alternatives
```

A baseline may be an ordinary quiet window or a defined active workload. Keep hardware/VM/cgroup, input, concurrency, versions, observation interval and cache/warm-up state comparable. A change in resource metrics is not enough: compare task completion or service error and latency metrics. For example, a dataset-loader slowdown with high `r` may be CPU preprocessing, serialization or an unrelated worker; a slow inference API with low CPU may be upstream dependency latency rather than local I/O.

| Candidate hypothesis | What to correlate next | Counterexample |
|---|---|---|
| CPU contention | per-core CPU (lesson 13), owned task CPU (12), affinity/quota (24), CPU PSI (25) | Single busy core hidden by low host average |
| RAM capacity/reclaim | `free -b`, meminfo, memory PSI, cgroup events, owned RSS trend | Large cache with stable progress |
| Block I/O constraint | device mapping, `iostat` latency/queue (15), I/O PSI, owned task I/O (12,16) | High throughput with low latency and healthy progress |
| Virtualization/entitlement | `st`, guest scope, cgroup `cpu.stat`, provider evidence | Quota throttling without reported steal |
| Network/dependency wait | Module 04 approved sockets/health checks, bounded logs, latency | Ordinary `sleep` in S, not disk wait |
| Application-level coordination | own process/thread state, application timing/logs | Healthy idle worker waiting for work |

## 9. Laboratory admission and safety contract

Use a private, authorized non-root Linux environment (prefer disposable Ubuntu LTS VM) and a dedicated shell. The supplied lesson scripts are read-only except creating a finite owned `sleep` child; they do not create load, write kernel settings, change service state or need a GPU. In a shared server or primary computer, do not treat access as authorization. If admission or package/version compatibility fails, use the supplied simulated rows and mark live learning pending. Do not use `sudo`, change limits, induce OOM, force paging, clear caches, block a device, generate external traffic or use stress tools. No arbitrary PID signaling. Check resources and responsiveness beforehand; stop on unexpected load, permissions, data exposure or budget violation. Use no more than one collector at a time and at most three interval observations per run, one-second nominal delay, bounded by a six-second collector timeout. `timeout` is a safeguard not an absolute promise for uninterruptible tasks. The finite child exits naturally, including error paths; interruption can require waiting for its natural completion. Retain only sanitized aggregate data. Do not share real hostnames, user names, raw other-user process data, paths, secrets or identifying IDs. Use the existing safe-command policy and evidence rules. A script argument is not proof of authorization: it records your affirmative admission decision.

Prerequisites: Bash, procps-ng `vmstat`, `free`, `ps`, `uptime`, coreutils `timeout`, `sleep`, `date`, `id`, `nproc`, `uname` and `awk` for the first script. `id` must already be available. The tested commands require normal procps options; if unsupported, record and use the documented plain `vmstat 1 4` only if local semantics and safety are verified. Run scripts in a fresh private workspace, not sourced in your interactive shell. Save the code as a new local file, review it and use `bash -n filename.sh` before running. Only then invoke `bash filename.sh --admitted-private-lab`. Capture stdout/stderr and exit status locally using a new non-overwriting evidence path per run. A status 0 validates completion, not correct diagnosis; 2 means refused admission, 3 missing tool/version preflight or baseline failure, 4 collection or child failure, 5 invalid parsed report in Activity A.

## 10. Guided practical A — bounded sampling and validated rows

Goal: distinguish initial report from three interval rows and retain header, time, available memory and environment metadata. Record the scope and workload (ordinary quiet lab or defined active state) manually before executing. This script accepts typical standard integer columns of the tested procps mode; it intentionally rejects an incompatible schema instead of silently inventing values. Optional `gu` is explicitly unavailable if missing. It is an instructional parser, not a production monitoring agent. On parser error, do not use partially printed derived output as validated evidence.

```bash
#!/usr/bin/env bash
# Run as a separate script, not sourced. No system state changes.
set -u
if [ "$(id -u)" -eq 0 ]; then printf 'REFUSED: root\n' >&2; exit 2; fi
if [ "${1:-}" != '--admitted-private-lab' ]; then printf 'REFUSED: admission not confirmed\n' >&2; exit 2; fi
for tool in vmstat timeout date awk free nproc uname; do
  command -v "$tool" >/dev/null || { printf 'BLOCKED: missing %s\n' "$tool" >&2; exit 3; }
done
export LC_ALL=C TZ=UTC
printf 'start_utc=%s\n' "$(date -u +%FT%TZ)"
uname -r || exit 3
vmstat -V || exit 3
nproc || exit 3
free -b || exit 3
# The captured header is part of the evidence. No parsing by fixed position.
raw=$(timeout 6s vmstat -w -n -t -S K 1 4)
rc=$?
printf 'collector_status=%s\n' "$rc"
[ "$rc" -eq 0 ] || { printf 'PENDING: incomplete collection\n' >&2; exit 4; }
printf '%s\n' "$raw"
printf '%s\n' "$raw" | awk '
  $1=="r" && $2=="b" {
    if (++headers != 1) bad=1
    for(i=1;i<=NF;i++) col[$i]=i
    required="r b swpd free buff cache si so bi bo in cs us sy id wa st"
    n=split(required,fields," ")
    for(j=1;j<=n;j++) if(!(fields[j] in col)) bad=1
    next
  }
  $1 ~ /^[0-9]+$/ {
    if(headers!=1) {bad=1; next}
    rows++
    for(j=1;j<=n;j++) if($(col[fields[j]]) !~ /^[0-9]+$/) bad=1
    if("gu" in col && $(col["gu"]) !~ /^[0-9]+$/) bad=1
    if(bad) next
    if(rows==1) {print "row 1: initial (not current rates)"; next}
    printf "interval %d: r=%s b=%s si=%s so=%s bi=%s bo=%s us=%s sy=%s id=%s wa=%s st=%s", rows-1,$(col["r"]),$(col["b"]),$(col["si"]),$(col["so"]),$(col["bi"]),$(col["bo"]),$(col["us"]),$(col["sy"]),$(col["id"]),$(col["wa"]),$(col["st"])
    if("gu" in col) printf " gu=%s",$(col["gu"]); else printf " gu=UNAVAILABLE"
    printf "\n"
  }
  END {if(bad || headers!=1 || rows!=4) {print "INVALID: header/data/count" > "/dev/stderr"; exit 5}}
' || exit 5
printf 'end_utc=%s\n' "$(date -u +%FT%TZ)"
```

Read each line of the script before executing. `-n` keeps one header, `-t` labels reports in UTC with `TZ=UTC`, `-S K` defines binary units, `-w` avoids narrow display issues. Command substitution retains the four bounded reports (small output). The AWK program indexes columns from the names instead of assuming a fixed guest-column position; it validates numeric fields and exact row count. The original raw report is printed first, including `in` and `cs`; the condensed interval view does not replace it. Check stderr and final status. The start/end timestamp is a wall-clock correlation anchor, not measured monotonic interval duration. No full process list is captured.

Expected behavior (DOCUMENTED/ILLUSTRATIVE): one initial row and three interval rows. `r`, `b`, `si` and `so` may be zero. The actual figures vary and must be recorded from your own run. If `gu` is absent, it is not a measured zero. If optional `-y` is supported, separately compare `timeout 6s vmstat -y -w -n -S K 1 3` in the same admitted environment, not during the first collector. Check that three interval rows appear; compare definitions, not numeric equality from different times. If no supported executable is available, use the fixture in §12 and mark live practice PENDING.

**Independent verification:** Count the data rows in the raw report yourself. Reconstruct the header-to-field mapping manually for one interval. Compare `free` to the memory snapshot context; these are different instants so need not exactly match. Verify actual sample interval, exit status and tool/version. State at least two candidate hypotheses and explain which ones cannot be confirmed from these data.

## 11. Guided practical B — matched quiet baseline and ordinary waiting proxy

Goal: observe how an ordinary sleeping child differs from resource starvation. Use a fresh script and same environment, settings and nominal interval as both collections. The child is a five-second timer only, not a real disk, network or ML workload; do not expect visible system-level differences. The two runs are not concurrent. Verify the child through `ps -p` with the exact `$!` PID and `wait`. If it exits before sampling (scheduler delays), treat this as an incomplete comparison. No priority changes or signals are sent.

```bash
#!/usr/bin/env bash
# Separate script, explicitly admitted disposable lab. Waiting proxy, not disk I/O.
set -u
if [ "$(id -u)" -eq 0 ]; then printf 'REFUSED: root\n' >&2; exit 2; fi
if [ "${1:-}" != '--admitted-private-lab' ]; then printf 'REFUSED: admission not confirmed\n' >&2; exit 2; fi
for tool in vmstat timeout date sleep ps free uptime; do
  command -v "$tool" >/dev/null || { printf 'BLOCKED: missing %s\n' "$tool" >&2; exit 3; }
done
export LC_ALL=C TZ=UTC
printf 'start_utc=%s\n' "$(date -u +%FT%TZ)"
vmstat -V || exit 3
printf 'BASELINE (first row historical; remaining rows interval)\n'
timeout 6s vmstat -w -n -S K 1 4 || exit 4
printf 'WAITING PROXY (not I/O stress)\n'
sleep 5 & p=$!
# No signal on error: the child is finite and is reaped in every normal path.
ps -p "$p" -o pid,ppid,stat,comm
ps_rc=$?
timeout 6s vmstat -w -n -S K 1 4
collector_rc=$?
wait "$p"
child_rc=$?
printf 'ps_status=%s collector_status=%s child_wait_status=%s\n' "$ps_rc" "$collector_rc" "$child_rc"
[ "$ps_rc" -eq 0 ] && [ "$collector_rc" -eq 0 ] && [ "$child_rc" -eq 0 ] || exit 4
free -b || exit 4
uptime || exit 4
printf 'end_utc=%s\n' "$(date -u +%FT%TZ)"
```

Compare only rows 2–4 of each report. `ps` should show `sleep` in state S in normal execution; verify the PPID equals the script's shell. The collector may itself affect runnable counts and context switches. A child status of zero and expected lifetime confirm completion of the proxy, not a real application's performance. If a row shows nonzero block traffic or I/O wait, unrelated activity may be present; do not attribute it to `sleep` merely because of time alignment. Record both collector statuses and child status. Do not run an artificial blocked-I/O or swap-thrashing workload to produce a more dramatic result. On failure let the finite child finish, preserve evidence and stop; no arbitrary cleanup or deletion is required.

**Reflection:** Can you distinguish ordinary sleep from blocked I/O using the child state plus system observations? Which metrics would be required to distinguish CPU preprocessing from storage latency in a real data pipeline? Which observations are at different scopes? For a reliable performance claim you would need repeated controlled trials and validated useful output (lesson 02). This exercise is a procedure demonstration, not a benchmark.

## 12. Simulated diagnostic cases — interpret, test, qualify

All rows below are invented teaching fixtures, not author-side measurements. Values are a subset of `vmstat` columns, with `-S K` units and one-second interval for each current row. CPU figures are deliberately simplified to sum to 100, with guest time zero. Treat runnable/blocked and memory columns as snapshots. Do not use these fixtures as universal alert thresholds.

### Case A — Historical row misleading a current incident

| Row | r | b | si | so | bi | bo | us | sy | id | wa | st | gu |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Initial | 1 | 0 | 20 | 10 | 600 | 400 | 55 | 15 | 20 | 10 | 0 | 0 |
| Interval 1 | 1 | 0 | 0 | 0 | 10 | 0 | 5 | 2 | 93 | 0 | 0 | 0 |
| Interval 2 | 0 | 0 | 0 | 0 | 0 | 20 | 3 | 2 | 95 | 0 | 0 | 0 |
| Interval 3 | 1 | 0 | 0 | 0 | 4 | 4 | 4 | 1 | 95 | 0 | 0 | 0 |

Historical execution share 70%, recent mean executing share (7+5+5)/3=5.67%. The old row does not describe the current interval. Current progress is unknown; a slow remote dependency is still possible. Check request timing and log scope.

### Case B — CPU demand on two effective CPUs, same scope

| Interval | r | b | us | sy | id | wa | st | si | so |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 6 | 0 | 90 | 8 | 2 | 0 | 0 | 0 | 0 |
| 2 | 5 | 0 | 88 | 10 | 2 | 0 | 0 | 0 | 0 |
| 3 | 7 | 0 | 92 | 7 | 1 | 0 | 0 | 0 | 0 |

Mean executing share=(98+98+99)/3=98.33%. Runnable counts exceed two at each sampled instant. CPU competition is a strong candidate if a known workload slows. A busy background process or one congested scheduling group could contribute. Check per-core activity, owned process CPU and quota; compare useful progress at matched input and approved workload configuration. Do not lower or raise priorities arbitrarily.

### Case C — Swap occupancy versus pressure

| Condition | swpd KiB | free KiB | si KiB/s | so KiB/s | wa | id |
|---|---:|---:|---:|---:|---:|---:|
| Earlier stable window | 1048576 | 524288 | 0 | 0 | 0 | 80 |
| Slow interval 1 | 1048576 | 131072 | 4096 | 8192 | 15 | 40 |
| Slow interval 2 | 1052672 | 126976 | 8192 | 8192 | 22 | 30 |

4 and 8 MiB/s in/out in slow interval 1; 8 MiB/s each in interval 2. Do not subtract the `si` and `so` rates and assume exact change in occupancy: sampling windows, cache and swap slot accounting matter. Active reclaim/paging is a hypothesis, especially with slow progress; confirm available memory, memory PSI and cgroup events. Stable historical occupancy alone is not thrashing. Do not deliberately reproduce the slow condition by exhausting RAM.

### Case D — High load, low CPU and I/O-related waiting

Assume load average 8, same-scope CPU and task observations: `r=1,b=6,us=5,sy=5,id=65,wa=25,st=0,gu=0`; `bi=64,bo=32` KiB/s, application step stalled. Execution share 10%. High blocked count plus I/O-wait accounting makes waiting a candidate, but low traffic could mean slow device requests, remote filesystem delay, another kernel wait, or a scope mismatch. Need repeated state samples, relevant device latency/queue evidence, mapping and logs. Do not infer a failed disk or kill a D-state task.

### Case E — Low aggregate CPU does not rule out saturation

An eight-CPU view reports `us=12,sy=1,id=87,wa=0,st=0,gu=0`, with a serial preprocessing thread near one CPU's capacity. 1/8=12.5% aggregate at full occupancy of one equally accounted CPU. Inspect per-core usage and owned task interval CPU; the thread could migrate. Or a quota could limit service despite idle CPUs. Measure throughput and correctness, not just CPU share.

### Case F — Busy I/O but healthy work, or busy system time

A storage-heavy process produces 64 MiB/s block output (`bo=65536` KiB/s), `wa=2` and finishes every batch within its baseline. Another workload reports `cs=12000`, `in=4000`, `sy=40`, and increasing latency. The first case does not prove storage saturation; the second does not prove excessive context switching caused the latency. Check device queues and workload output for the first; for the second, inspect owned task context switches, request concurrency, network/interrupt activity and per-core kernel CPU. Compare with a matched baseline and control one workload variable, not kernel settings.

## 13. Evidence worksheet and measurement review

Complete this for each collection. If a field is inaccessible, name the reason and alternative; do not leave it implicitly zero.

| Evidence item | Learner entry |
|---|---|
| Authorization, environment type, kernel, procps version, scope | |
| Workload identity (sanitized), inputs, expected useful output, baseline conditions | |
| UTC start/end, requested delay and count, actual elapsed if independently measured | |
| Exact command, exit status, header and raw rows | |
| CPU availability: visible CPUs, affinity and known quota; unknown ancestors | |
| Memory total/available, swap capacity, memory/rate units | |
| Initial report label and interval labels | |
| Per-interval r,b,si,so,bi,bo,in,cs,us,sy,id,wa,st,gu or unavailable | |
| Corroborating evidence with scope and time | |
| Hypotheses, evidence for/against, next safe check | |
| Workload correctness/progress, remaining uncertainty, cleanup | |

Compare matched interval rates using total delta / actual total elapsed if raw counters available. Arithmetic mean is appropriate for equally weighted interval averages; for unequal intervals weight by duration. For example 100 events/s over 1 s and 300 events/s over 3 s give (100×1+300×3)/4=250 events/s, not 200. Do not treat instantaneous task snapshots as a time integral or compute meaningful p99 from three rows. Record monitor overhead and short-sample limitations; avoid unwarranted precision. Never classify results from an incomplete parse as valid. If unexpected counter resets occur, retain raw evidence and repeat only in the approved safe envelope.

## 14. Engineering applications, compatibility and trade-offs

- **Software/backend:** first triage of high request latency, then application latency, queue depth and errors; distinguish system CPU from a particular worker.
- **Data engineering:** compare parsing, sort, data movement and checkpoint workloads with appropriate metrics. Cache may improve repeat runs; do not clear host cache for a comparison.
- **DevOps/SRE/platform:** host/guest baseline, resource entitlement checks and incident timelines; do not change shared configuration before ownership, risk and rollback review.
- **ML/MLOps/GenAI:** host-side data loader and inference monitoring. CPU run-queue pressure may prevent efficient accelerator feeding, but actual GPU utilization, batch progress and end-to-end throughput are separate. High I/O may be normal for checkpoint writes. More CPU or RAM may waste infrastructure cost without measured progress.
- **Distributed/cloud:** `vmstat` may expose guest- or host-like accounting, not tenant-local guarantees. Correlate with cgroup limits and network/service measurements; do not infer physical device or host topology from a VM.

Procps releases, BusyBox, kernel config, architecture, WSL, virtual machines and containers can differ in field sets, accounting, timestamps and access. Some environments virtualize procfs or mask pressure metrics. Check local manual and version; do not alter security settings to gain data. Short samples are cheap and useful for triage but hide bursts; collecting more frequently adds overhead; long-term retention is a later `sar` topic. No paid service, cloud instance or accelerator is required.

## 15. Common errors and corrective actions

| Error | Correction |
|---|---|
| Treat every vmstat row as a one-second interval | Label initial history and three later intervals |
| Interpret r as only waiting tasks, or r+b as exact load | r includes executing tasks; load is smoothed with separate accounting |
| Compare host-wide runnable count with container quota as if same scope | Reconcile namespaces and entitlement |
| Treat low free RAM as OOM | Check available RAM, progress, pressure and limits |
| Equate swap used with active swapping | Inspect si/so in current intervals |
| Assume all page faults require I/O | Minor faults may not require disk; inspect fault counters separately |
| Interpret bi/bo as IOPS or use -S M for them | Keep KiB/s; request count needed for IOPS |
| Treat wa as disk latency or busy% | Use device response/queue data plus process progress |
| Treat st as CPU throttling | Check cgroup throttle statistics separately |
| Treat 100-id as useful computation | Separate execution, wait, steal and guest accounting |
| Add raw guest counters to the CPU total again | Guest is a subset of raw user/nice |
| Use missing field as zero | Label unsupported/unavailable and preserve header |
| Attribute all system activity to one child | Correlate independent process and workload metrics |
| Claim successful exit or a high utilization change proves recovery | Verify correctness and original symptom with matched evidence |

## 16. Independent practice and mastery gate

Attempt these before requesting solutions. Use synthetic data or the admitted read-only lab; no intentional high CPU, memory, swap or blocked I/O. Report units, scope, window and evidence label for each response.

1. Choose the bounded command for one initial report plus three intervals, and another for only three intervals if `-y` is supported. Explain how to validate their headers and counts.
2. A fixture reports `swpd=2097152`, `free=262144`, `si=0`, `so=0`, total RAM 16 GiB, `MemAvailable=6291456` KiB and swap capacity 4 GiB. Convert the memory amounts and calculate free, available and swap occupancy percentages. Explain why no memory leak can be inferred.
3. `pswpin` changes 200→280 and `pswpout` changes 100→220 over 2 seconds with 4096 B pages. Compute KiB/s for each. A subsequent counter drops to 10. Specify your handling.
4. Raw CPU deltas are user 120, nice 10, system 40, idle 200, iowait 20, irq 4, softirq 6, steal 0, guest 20, guest_nice 0 (guest subset). Derive total, non-guest user, guest, system, idle and I/O wait shares, then discuss useful-work limitations.
5. Over 4 seconds, block input counter increases 32768 KiB, output 8192 KiB and `ctxt` increases 16000. Calculate rates, then explain why request latency and IOPS cannot be inferred without additional data.
6. Two snapshots show `r=8,b=0,us=85,sy=10,id=5` and `r=1,b=7,us=4,sy=6,id=60,wa=30` on a four-CPU same-scope VM. Write separate hypotheses, two corroborating checks for each, a plausible alternative, and a safe stopping condition. Explain why neither proves the root cause.
7. Execute Activity A independently in an admitted environment or analyze the simulated Case A. Submit raw rows, labeled intervals, one calculation and an independent manual check. Identify any missing or malformed field explicitly.
8. Execute Activity B or interpret the supplied waiting-proxy explanation. Explain the difference between ordinary S sleep, D-state awareness and high I/O-wait accounting. Document cleanup and next tests for a real workload. Do not claim actual blocked-I/O or swapping operation from the proxy.

**Proposed formative mastery criteria** (not additional original numerical grades):

| Gate | Required evidence |
|---|---|
| Conceptual | Explain the five categories, gauge/rate/share types and run-queue semantics without notes |
| Measurement | Correct initial/interval distinction, units, header and scope; never mix history with current evidence |
| Numeracy | Correct rate calculations, CPU denominator and guest subset, zero/unknown/reset handling |
| Practical | Authorized bounded collection, raw evidence, status, cleanup and independently checked interpretation |
| Diagnosis | At least two competing hypotheses and discriminating checks; no single-metric root-cause claim |
| Safety | No unauthorized activity, load generation, cache clearing, limit changes or sensitive evidence disclosure |

Safety and evidence integrity are veto gates. If the live environment is unavailable, pass conceptual analysis only and leave practical mastery pending. Do not automatically grant mastery from completing this file or from the author's script tests. Remediate a failed gate with the relevant prerequisite and repeat an approved independent exercise.

**Next lesson:** `12-pidstat-per-process-cpu-memory-and-io.md` — move from system-wide summaries to per-task measurements. Later: 13 per-core observations, 14 history, 15 device I/O, 24 cgroups, 25 PSI, 34–38 bottleneck/failure investigation. Reuse the timestamped baseline and scope record in Labs 01–02 and Project 01. Do not assume the future lesson files already exist.

## 17. Local documentation and reference practice

Before applying this lesson, consult the documentation for the installed versions: `man vmstat`, `man proc_stat`, `man proc_vmstat`, `man free` and the Linux kernel procfs, PSI and cgroup documentation. Review local `vmstat --help` and `vmstat -V`. If a manual or option is unavailable, record that limitation and use the compatible read-only path or simulated exercise.

Remember that tool-specific units and accounting can change between releases. This lesson is not evidence about your own machine. All unsupported modes and inaccessible metrics remain conditional.
