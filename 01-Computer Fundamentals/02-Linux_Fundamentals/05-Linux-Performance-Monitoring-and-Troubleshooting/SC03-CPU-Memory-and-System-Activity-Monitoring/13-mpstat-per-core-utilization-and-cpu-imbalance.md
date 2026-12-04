# 13 — mpstat: Per-Core Utilization and CPU Imbalance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**Study sequence:** Lesson 13 of 46; scheduled file 13 of 66.  
**Level:** Beginner to advanced within foundational Linux performance engineering.

## 1. Purpose, prerequisites and learning outcomes

A system may report only 25% CPU execution while one logical CPU is continuously occupied. A serial preprocessing stage could be limiting a training job even though the remaining CPUs appear idle. Conversely, an uneven CPU distribution may be completely appropriate for the workload. This lesson teaches how to distinguish these situations and select evidence that can validate a bottleneck hypothesis.

Revisit [02 — baselines and sampling](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [04 — process states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [06 — top and htop](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md), [07 — niceness](../SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md), [08 — CPU topology](08-lscpu-nproc-and-cpu-topology.md), [09 — procfs](09-proc-cpuinfo-meminfo-and-process-status.md), [11 — vmstat](11-vmstat-memory-paging-run-queue-and-io-wait.md) and [12 — pidstat](12-pidstat-per-process-cpu-memory-and-io.md). Reuse Stage 0 CPU and scheduling concepts, and Module 01's command and shell safety practices. Do not assume mastery simply because those files exist.

By the end you should independently:

- Explain aggregate versus per-logical-CPU utilization and the scheduler's relationship to topology.
- Interpret each usual `mpstat` CPU-time category, report unit, scope and observation window.
- Select a bounded command, distinguish a since-boot report from interval reports, and identify an uneven distribution.
- Reconstruct interval percentages from two `/proc/stat` snapshots without counting guest time twice.
- Explain how affinity, CPU quotas, migration, SMT, interrupts and hypervisor scheduling complicate interpretation.
- Correlate task activity and workload progress with CPU-level evidence and propose a discriminating test rather than declaring a cause from one percentage.
- Safely collect evidence or document an unavailable tool and analyze the fallback. Live execution and analytical mastery are different gates.

Scope: foundational monitoring and diagnosis. Detailed scheduler implementation, IRQ routing changes, CPU isolation, NUMA tuning, profiling and cgroup administration are deferred. No stress test, affinity change, privileged access or paid infrastructure is needed.

## 2. From CPU topology to workload distribution

A logical CPU is an execution target recognized by Linux, not necessarily an independent physical core. In a processor with simultaneous multithreading (SMT), two logical CPUs may share execution resources of one core. A VM presents virtual CPUs (vCPUs); their physical placement may be invisible or change. A container may observe the host or a guest's CPU counters while having a smaller scheduling entitlement.

```text
ILLUSTRATIVE: one socket, two physical cores, two SMT threads/core

Socket 0
  |-- Core 0 (shared execution/cache resources)
  |     |-- CPU 0: logical execution target
  |     `-- CPU 1: logical execution target
  `-- Core 1
        |-- CPU 2: logical execution target
        `-- CPU 3: logical execution target

Application -> runnable threads -> scheduler -> eligible logical CPUs
                   ^                     |
                   |                     v
        affinity / cgroup / policy     CPU time counters
                                           |
                               /proc/stat -> mpstat
```

The numeric CPU-to-core mapping above is invented; real IDs need not be adjacent. Use `lscpu -e=CPU,CORE,SOCKET,ONLINE` from lesson 08 to inspect the presented mapping. Pair socket and core IDs; core IDs can repeat across sockets. Consult `lscpu --help` for supported columns. CPU IDs may have gaps and online membership can change.

A single runnable software thread can execute on at most one logical CPU at any moment. It may migrate among eligible CPUs over a sample window. A program can contain other threads, and other processes may do work on its behalf. Therefore a serial phase can use one CPU equivalent without one fixed CPU staying at 100% for the entire interval. Multiple threads can execute concurrently if resources permit; a blocked thread does not execute while waiting.

CPU time measures scheduled execution and other accounted CPU states, not instructions retired, clock frequency, operations per second or useful work. SMT contention, frequency scaling, memory latency and different core architectures can deliver different throughput for the same percentage of CPU time. Two occupied SMT siblings do not guarantee twice one sibling's performance.

### Utilization, saturation and imbalance

- Utilization: a fraction of a defined resource's accounted time. This lesson uses *execution share* to mean user, nice, system, IRQ, softirq and guest execution, excluding idle, I/O wait and steal.
- Saturation: unmet demand or contention; runnable tasks may wait for scheduling. An occupied CPU with no additional demand is not proof of a queue. Application latency and CPU pressure help assess the effect.
- Imbalance: a nonuniform distribution of activity across logical CPUs in a defined interval. It is an observation, not a fault by itself. A serial task, affinity restriction, interrupt placement or asymmetric capacity may explain it.
- Bottleneck: the limiting stage for the stated workload and objective. Verify by linking evidence to progress and testing an alternative explanation.

A 100% execution share is not the same as 100% of theoretical instructions per second. A 100% non-idle share may also include I/O wait and steal if defined as `100 - %idle`. Always declare the definition you are using.

## 3. What mpstat does and where its data comes from

`mpstat` is part of sysstat. It samples Linux processor accounting and presents percentages per reporting interval. It can also report per-CPU interrupt event rates where supported. It does not require a running historical sysstat collector for live reports. Unlike `pidstat`, it attributes observations to CPU IDs rather than tasks; unlike `vmstat`, it can expose variation among CPUs rather than just aggregate CPU categories.

```text
Kernel accounts cumulative CPU time (per cpuN and aggregate cpu)
            | snapshot A                       | snapshot B
            +------------ sampling window -----+
                              |
                    delta category counters
                              |
                 divide by total accounted delta
                              |
               interval percentages -> per-CPU report
```

Counters in `/proc/stat` use USER_HZ units, usually 100 ticks per second; use `getconf CLK_TCK` for the reported clock-tick conversion. Do not equate USER_HZ with the hardware clock or the kernel's internal scheduling tick frequency. The CPU fields are generated by the kernel and can be read without writing configuration. Counter collection is not a perfectly atomic transaction across CPUs; a sample can straddle changes. `mpstat` has implementation-specific logic for counter anomalies, offline CPUs and hotplug. Our later teaching calculator deliberately rejects questionable samples instead of attempting to duplicate all of sysstat's behavior.

## 4. Command syntax and safe collection

Check package availability with `command -v mpstat`. If present, inspect `mpstat -V`, local `man mpstat` and `mpstat --help` if supported. Package name is generally `sysstat`; follow the earlier trusted-package review process if installation is authorized by the lab owner. No package installation or privilege escalation is required by this lesson. Distribution releases and vendor backports differ.

| Command (DOCUMENTED) | Purpose and scope |
|---|---|
| `mpstat -P ALL 1 3` | Aggregate and available per-CPU usage, three one-second interval reports; offline CPUs are normally omitted. |
| `mpstat -P 0 1 3` | CPU ID 0 only, if present and online. Replace with an actually observed ID. |
| `mpstat -u 1 3` | Aggregate CPU utilization; `-u` explicitly selects usage. |
| `mpstat -P ALL 0` | Since-boot accounting, not the current interval. |
| `mpstat -P ALL -I SUM 1 3` | Total interrupt rate by CPU where supported. |
| `mpstat -P ALL -I CPU 1 3` | Per hardware interrupt source; optional, only on authorized private VM with bounded output. |
| `mpstat -P ALL -I SCPU 1 3` | Software interrupt rates by category, if supported. |
| `mpstat -P ALL -T 1 3` | Optional topology columns, if installed version supports them. |
| `mpstat -P ALL -o JSON 1 3` | Optional structured output; schema/order and option support vary. Validate keys and versions. |

Do not paste the commands that enumerate interrupts on a shared system; they may expose unrelated device names. Prefer `-I SUM` and a private approved environment. Do not run `-A` for routine collection: multiple detailed reports increase overhead and disclosure. No need for `sudo`. `-I` here selects interrupts; it does **not** mean CPU normalization as in `pidstat -I`.

### Interval semantics

`interval` is in seconds, `count` is the number of interval reports. Omitting count with a nonzero interval produces recurring output until stopped. This lesson always includes a count. `mpstat -P ALL 1 3` generally yields three current interval groups plus a summary labelled Average; a group may contain one row for `all` and one per online CPU. The header is not a sample and the Average row is not another independent interval. Unlike the normal first report of `vmstat`, the first report of `mpstat` with nonzero interval is already an interval measurement. A since-boot command is a separate invocation. Use actual timestamp and local version semantics, not assumptions about row numbers. Time formatting, decimal separators and AM/PM display can vary; `LC_ALL=C` and `S_COLORS=never` scope formatting to the command.

Sampling at one second can miss a 30 ms burst or migration between CPUs; a shorter interval where supported increases collector overhead and rounding sensitivity. A larger window averages away short periods of contention. Compare first and last interval groups, then repeat on matched workloads. Record tool versions and actual window boundaries; wall-clock timestamps aid correlation but can jump. Do not claim an exact elapsed duration without suitable elapsed-time evidence.

Exit status 0 ordinarily indicates command completion, not complete metric coverage or health. A missing CPU row or unsupported metric is unknown, not zero. Record nonzero status and relevant sanitized error, stop and do not weaken permissions. `timeout` can bound a command but cannot guarantee immediate recovery of a task blocked in uninterruptible kernel wait.

## 5. Reading every standard CPU category

All percentages in the table describe a share of **accounted CPU time for the selected CPU(s) and interval**. Confirm fields using the installed manual and output header. The aggregate `all` is a system-wide summary, not another physical CPU.

| Field | Interpretation | Diagnostic use and limitation |
|---|---|---|
| CPU | Logical CPU ID or `all` | Match to topology and online list; not physical socket count. |
| `%usr` | User-mode execution excluding separately reported guest time and niced user time | Application compute, including work that may be unproductive. |
| `%nice` | User-mode execution accounted at nice priority, excluding separately reported niced guest time | Often background work; not the numeric NI value or all lower-priority behavior. |
| `%sys` | Kernel execution excluding separately reported IRQ/softirq time | System calls, kernel work; not itself an error. |
| `%iowait` | Idle-accounting category associated with outstanding I/O | Waiting clue, not a CPU executing disk transfers, disk latency or a device identifier; per-CPU attribution is imperfect. |
| `%irq` | Hardware interrupt handling time | A possible source of execution on selected CPUs; time share, not interrupt count. |
| `%soft` | Software interrupt processing time | Can reflect network or other deferred work; not a per-process attribution. |
| `%steal` | vCPU time involuntarily unavailable because of hypervisor scheduling as accounted by the guest | Virtualization capacity clue; not guest application execution and not proof of a specific neighbor or provider fault. |
| `%guest` | Execution time running virtual processors under this Linux kernel | Relevant when Linux itself hosts guests; different from steal time. |
| `%gnice` | Guest execution accounted with nice priority | Separate guest category; do not add twice. |
| `%idle` | Idle time outside the separately accounted I/O-wait category | Not necessarily spare capacity available to your particular workload. |

Percentages normally sum to approximately 100 for a valid interval, allowing display rounding. Tool builds can handle anomalous counters differently. Neither `100 - %idle` nor `%usr + %sys` alone is the definition of execution share used here: the former includes non-execution categories, the latter omits nice, IRQ, softirq and guest time. If a dashboard uses another definition, compare only after reconciling categories and denominators.

### Worked example A — separate execution from non-execution

SIMULATED interval: `%usr=40`, `%nice=5`, `%sys=10`, `%irq=2`, `%soft=3`, `%guest=4`, `%gnice=1`, `%iowait=10`, `%steal=5`, `%idle=20`.

1. Actual accounted execution share = 40 + 5 + 10 + 2 + 3 + 4 + 1 = **65%**.
2. Non-idle by complement = 100 - 20 = **80%**.
3. Difference = 15 percentage points = 10 I/O wait + 5 steal.
4. Check conservation: 65 + 10 + 5 + 20 = 100%.

The 80% number is not a statement that applications executed for 80% of the interval. The 65% number also includes kernel and guest execution, not necessarily the application of interest.

## 6. Derive per-CPU percentages from cumulative kernel counters

The modern `/proc/stat` CPU line has this usual order:

```text
cpuN user nice system idle iowait irq softirq steal guest guest_nice
```

Raw `user` already includes guest execution; raw `nice` includes niced guest execution. For a valid interval, subtract counters at A from those at B. Let `d_user` mean `user_B - user_A`, and so forth.

```text
T = d_user + d_nice + d_system + d_idle + d_iowait
    + d_irq + d_softirq + d_steal
%usr   = 100 * (d_user - d_guest) / T
%nice  = 100 * (d_nice - d_guest_nice) / T
%guest = 100 * d_guest / T
%gnice = 100 * d_guest_nice / T
%sys, %idle, %iowait, %irq, %soft, %steal = 100 * matching_delta / T
execution = 100 * (d_user + d_nice + d_system + d_irq + d_softirq) / T
```

Do not add guest counters into T: already included. No conversion to seconds is needed to compute a dimensionless ratio; when converting ticks to CPU-seconds, divide by CLK_TCK. If T is zero, no valid percentage exists. Reject changed CPU membership, malformed lines, a changed boot/namespace, decreases in counters, guest delta larger than inclusive parent, or unrecognized layout. I/O wait may legitimately decrease on Linux; a negative delta is an invalid input for this conservative teaching formula, not negative activity. Real tools use version-specific handling. Record missing fields rather than assuming zero, even if older kernels did not export all categories. Very large integers can exceed an AWK implementation's exact numerical precision; the teaching script refuses raw values beyond a conservative digit limit.

### Worked example B — guest accounting

ILLUSTRATIVE two snapshots for CPU 2, all values ticks:

| Field | A | B | Delta |
|---|---:|---:|---:|
| user | 1000 | 1040 | 40 |
| nice | 100 | 110 | 10 |
| system | 200 | 215 | 15 |
| idle | 5000 | 5020 | 20 |
| iowait | 20 | 25 | 5 |
| irq | 5 | 7 | 2 |
| softirq | 10 | 13 | 3 |
| steal | 8 | 13 | 5 |
| guest | 50 | 58 | 8 |
| guest_nice | 10 | 12 | 2 |

T = 40 + 10 + 15 + 20 + 5 + 2 + 3 + 5 = 100 ticks. At CLK_TCK=100 this is 1 CPU-second of accounted time. `%usr=32`, `%nice=8`, `%sys=15`, `%idle=20`, `%iowait=5`, `%irq=2`, `%soft=3`, `%steal=5`, `%guest=8`, `%gnice=2`. These sum to 100%. Execution share = 70%; 100 - idle = 80%. Wrong denominator including guest deltas gives 110 ticks, understating valid shares. One CPU-second of accounting does not assert that every tick was useful computation.

## 7. CPU imbalance, aggregate utilization and single-thread limitations

### Worked example C — same aggregate, different distributions

SIMULATED four equally accounted logical CPUs, no wait or steal:

| CPU | Case A execution | Case B execution |
|---|---:|---:|
| 0 | 100% | 25% |
| 1 | 0% | 25% |
| 2 | 0% | 25% |
| 3 | 0% | 25% |
| Arithmetic mean | 25% | 25% |

```text
Case A                  Case B
CPU0 [##########] 100%  CPU0 [##........] 25%
CPU1 [..........]   0%  CPU1 [##........] 25%
CPU2 [..........]   0%  CPU2 [##........] 25%
CPU3 [..........]   0%  CPU3 [##........] 25%
```

One core's execution target is occupied in A; case B distributes the same aggregate execution time more evenly. At a one-second interval both account for roughly one CPU-second execution. In A, a serial task could limit latency, or background work could occupy CPU0 with no effect on the workload. In B, a single task could migrate among CPUs. Neither pattern alone tells you which task ran, whether there is a run queue or whether throughput improved.

The arithmetic mean is appropriate only when denominators are equal. For unequal denominators compute a time-weighted ratio. Example D (ILLUSTRATIVE): CPU0 executes 80 of 100 ticks, CPU1 executes 30 of 50 ticks. Individual shares 80% and 60%; unweighted mean 70%; weighted share = 110/150 × 100 = **73.33%**. A differing interval denominator can also signal changed online status or sampling inconsistency: investigate before interpreting. The kernel aggregate line is a separately read accounting summary; do not demand exact equality with summed per-CPU rows at every instant. A tool's Average row may likewise use aggregate counters over the collection period rather than average rounded percentages.

### Reason about a serial stage before optimizing

ILLUSTRATIVE ETL pipeline: serial parser 80 ms per record, parallel downstream work 20 ms per record (assuming sequential stages and no overlap for this simplified model). Total 100 ms. Even eliminating downstream time entirely leaves 80 ms, so the idealized speedup ceiling is 100/80 = **1.25×**. Adding workers downstream may not affect the serial stage and can increase switching, cache misses and memory contention. This is a conceptual example, not an observed pipeline.

Investigate task `pidstat -u -t -p PID 1 3` (PID must be an owned, verified process; type the actual number, not literal PID), thread distribution, `Cpus_allowed_list`, effective quota, per-stage progress and possible lock contention. A single thread can be CPU-bound even if it migrates, making every CPU appear only partly occupied. Do not diagnose serial code merely from one busy logical CPU: other tasks, affinity and interrupts can produce a similar pattern.

## 8. Affinity, cgroups, interrupts and virtualization

Affinity is a per-thread set of eligible logical CPUs. An allowed list `0-3` describes four possible destinations, not four reserved CPUs or proof the thread executes on all four. Inspect your own shell using `grep '^Cpus_allowed_list:' /proc/$$/status`. An application's threads can have different masks. `ps -p "$$" -o pid,psr,stat,comm` gives a sampled processor indication, not the complete execution history. Compare task PID/TID, CPU mapping and interval observations with the same namespace. Never set affinity or CPU hotplug state in this lesson.

A cgroup quota of 150000 µs per 100000 µs period implies 1.5 CPU equivalents of sustained fair-class CPU time at that level. With four eligible CPUs, it represents at most 37.5% of the four-CPU time capacity on average (assuming no tighter ancestors). It does not require that exactly one and a half CPUs be visible or dedicated; parallel tasks may run briefly on several CPUs before throttling. Record effective scope and inspect only a mapped, authorized cgroup as taught in lesson 24. Compare `cpu.stat` throttling counter differences, not raw historical totals. CPU pressure (lesson 25) measures stalls rather than usage. High aggregate idle can coexist with a constrained workload.

### Interrupt time versus count

Hardware interrupts notify the kernel of events; deferred software interrupts process classes of work. Network traffic and device completion can create CPU activity not attributable to the foreground application. For example, a counter increases from 12000 to 12500 during a 2-second interval: rate = 500/2 = **250 interrupts/s**. This rate does not tell us execution time per interrupt. `%irq=2` and `%soft=13` in that interval imply 15% accounted interrupt-related execution on that CPU; no conversion from event count alone establishes that percentage. Inspect authorized aggregate `mpstat -I SUM` and workload progress; advanced per-device interrupt routing and RSS queue steering are outside scope. Do not alter `/proc/irq` or interrupt affinities.

### Virtual CPU steal time

In a VM, `%steal=20` may reflect hypervisor-accounted time during which the guest vCPU was not available. With `%idle=10`, execution can be at most 70% if no I/O wait and all other categories are execution. This is not proof that a host is oversold: scheduling and accounting behavior depend on the platform. Compare sustained measurements, guest resource entitlement, workload progress and authorized infrastructure/provider telemetry. Zero steal does not guarantee dedicated compute or absence of contention. Host-like metrics in containers may not report container-specific throttling at all. Treat unknown layers as unknown.

## 9. Practical admission and safety contract

Use a disposable, private, authorized Linux VM with an ordinary account. A primary workstation or shared host is not automatically admitted. Read-only means no intended changes to scheduling configuration, not zero side effects: collectors themselves consume CPU and can reveal aggregate workload information. Before proceeding confirm the stage overview's G3/G4 gates, approved scope, adequate host responsiveness, local trusted tools and owner authorization. If prerequisites are absent, use the simulated fixtures. Stop for permission failure, resource pressure, lost responsiveness, abnormal output or unexpected workload activity. Never change cgroup settings, affinity, IRQ routing, CPU frequency, scheduler policies or kernel parameters. No stress, deliberate saturation or process termination is needed.

Use a dedicated ordinary-user Bash shell. For the short scripts below, set `LAB_ADMITTED=yes` only after actually verifying the conditions; the variable is an explicit reminder, not automatic authorization. The examples perform bounded observation only: up to three one-second reports, or two procfs snapshots one second apart. Do not run multiple collectors simultaneously just to compare outputs. On machines with many CPU rows, choose a smaller authorized sampling environment; the fallback caps per-CPU rows at 128. Avoid printing identifiers from other processes; redact host names, machine IDs and raw topology before public sharing. Retain raw output privately. Commands in code blocks are DOCUMENTED unless the separate review marks them OBSERVED. Examples and diagnostic tables are SIMULATED or ILLUSTRATIVE, never measured on your machine.

## 10. Guided practical A — live mpstat in a sysstat-equipped VM

Goal: read three interval groups and compare their per-CPU distributions, without creating load. Make a prediction: a quiet machine may have mostly idle CPUs, but the collector and background kernel activity mean not all fields must be zero. The following script is an entire block; run in a dedicated Bash process after admission, not by pasting isolated lines into an administrative shell.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )) || [[ ${LAB_ADMITTED:-no} != yes ]]; then
  printf 'BLOCKED: ordinary authorized lab required\n' >&2; exit 2
fi
export LC_ALL=C S_COLORS=never
for cmd in mpstat date timeout lscpu nproc grep awk; do
  command -v "$cmd" >/dev/null || { printf 'BLOCKED: missing %s\n' "$cmd" >&2; exit 3; }
done
# Check scope and cap report size before collecting all CPUs.
count=$(awk '/^cpu[0-9]+[[:space:]]/ {n++} END {print n+0}' /proc/stat) || exit 4
(( count >= 1 && count <= 128 )) || { printf 'BLOCKED: CPU report size\n' >&2; exit 4; }
mpstat -V || exit 4
lscpu -e=CPU,CORE,SOCKET,ONLINE || exit 4
nproc || exit 4
grep '^Cpus_allowed_list:' /proc/$$/status || exit 4
printf 'start_utc='; date -u +%FT%TZ || exit 4
timeout 6s mpstat -P ALL 1 3
rc=$?
printf 'end_utc='; date -u +%FT%TZ || exit 4
printf 'collector_status=%s\n' "$rc"
exit "$rc"
```

Read and record `mpstat -V`, CPU IDs, topology, affinity and collector status. Use the actual CPU category header to reconstruct execution share per row, excluding wait and steal. Verify three interval groups rather than counting the `Average` rows. Choose the highest and lowest execution share in each group, calculate spread in percentage points, and note whether the busy CPU changes. If the collector exits with status 124 (usual GNU timeout limit), mark incomplete. Do not treat output with missing columns or CPU changes as a complete comparable result. If `mpstat` is absent, record BLOCKED and continue with practical B. Do not install an unreviewed package or fabricate a report.

Optional correlation after the first collector exits: in an admitted private shell, launch a finite owned waiting child using the ownership and `wait` conventions from files 04–05. With `pidstat` available, use the owned PID to collect `pidstat -u -p "$p" 1 3`; observe only that process. Otherwise inspect `ps -p "$p" -o pid,ppid,stat,psr,comm` and reap it naturally. No `kill` or affinity changes. A waiting task is not a CPU load generator. Record separately timed windows; sequential collection cannot prove precise simultaneous correspondence. For any real investigation with aligned intervals, use an approved acquisition plan and measure collector overhead.

## 11. Guided practical B — two-snapshot procfs fallback

This intentionally conservative educational method reads exactly ten CPU counters per line. It accepts only modern layouts with stable CPU IDs and nondecreasing counters. It does not claim to reproduce all sysstat logic. It prints aggregate and per-CPU accounting percentages, using the first eight counters for denominator and subtracting guest from inclusive user/nice. No files are created and no state is changed beyond ordinary shell/collector execution. Boot identity is compared privately and never printed. The check cannot detect all changes within an interval, including offline/online cycles that leave the same membership. Record that limitation.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )) || [[ ${LAB_ADMITTED:-no} != yes ]]; then
  printf 'BLOCKED: ordinary authorized lab required\n' >&2; exit 2
fi
export LC_ALL=C
for cmd in awk date sleep getconf; do
  command -v "$cmd" >/dev/null || { printf 'BLOCKED: missing %s\n' "$cmd" >&2; exit 3; }
done
[[ -r /proc/stat && -r /proc/sys/kernel/random/boot_id ]] || exit 3
boot_a=$(< /proc/sys/kernel/random/boot_id) || exit 4
[[ -n $boot_a ]] || exit 4
snapshot() {
  awk '/^cpu([0-9]+)?[[:space:]]/ {if (++n>129) exit 5; print}
       END {if (n<2) exit 5}' /proc/stat
}
printf 'CLK_TCK='; getconf CLK_TCK || exit 4
printf 'start_utc='; date -u +%FT%TZ || exit 4
a=$(snapshot) || { printf 'BLOCKED: snapshot A\n' >&2; exit 4; }
sleep 1 || exit 4
b=$(snapshot) || { printf 'BLOCKED: snapshot B\n' >&2; exit 4; }
boot_b=$(< /proc/sys/kernel/random/boot_id) || exit 4
[[ $boot_a == "$boot_b" ]] || { printf 'INVALID: boot changed\n' >&2; exit 4; }
printf 'end_utc='; date -u +%FT%TZ || exit 4
printf '%s\n---\n%s\n' "$a" "$b" | awk '
function bad(msg) { print "INVALID: " msg > "/dev/stderr"; failed=1; exit 5 }
BEGIN { phase=1 }
$0=="---" { if(phase!=1) bad("duplicate separator"); phase=2; next }
{
  if ($1 !~ /^cpu([0-9]+)?$/ || NF!=11) bad("unsupported CPU layout")
  id=$1
  if (++seen[phase,id]!=1) bad("duplicate CPU ID")
  if (phase==1) order[++n]=id
  else if (!seen[1,id]) bad("CPU membership changed")
  for(i=1;i<=10;i++) {
    v=$(i+1)
    if (v !~ /^[0-9]+$/ || length(v)>15) bad("noninteger or large counter")
    x[phase,id,i]=v+0
  }
}
END {
  if(failed) exit 5
  if(phase!=2 || !seen[1,"cpu"] || n<2) bad("incomplete snapshots")
  for(j=1;j<=n;j++) {
    id=order[j]; if(!seen[2,id]) bad("CPU membership changed")
    total=0
    for(i=1;i<=10;i++) {
      d[i]=x[2,id,i]-x[1,id,i]
      if(d[i]<0) bad("counter decreased")
      if(i<=8) total+=d[i]
    }
    if(total<=0 || d[9]>d[1] || d[10]>d[2]) bad("invalid interval")
    usr=100*(d[1]-d[9])/total; nice=100*(d[2]-d[10])/total
    sys=100*d[3]/total; idle=100*d[4]/total; wa=100*d[5]/total
    irq=100*d[6]/total; soft=100*d[7]/total; st=100*d[8]/total
    guest=100*d[9]/total; gnice=100*d[10]/total
    execp=100*(d[1]+d[2]+d[3]+d[6]+d[7])/total
    row[j]=sprintf("%-7s %8.0f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f",id,total,usr,nice,sys,wa,irq,soft,st,guest,gnice,idle,execp)
  }
  print "CPU        Ticks    usr   nice    sys iowait    irq   soft  steal  guest  gnice   idle   exec"
  for(j=1;j<=n;j++) print row[j]
}'
rc=$?
printf 'calculation_status=%s\n' "$rc"
exit "$rc"
```

The `snapshot` function selects only CPU lines; `awk` validates layout, phase, membership and each counter. The 15-digit conservative bound also keeps sums of eight counters below the common binary64 exact integer limit. The calculation uses a ratio of tick deltas, not the requested sleep duration. `CLK_TCK` supports conversion to CPU-seconds, but the start and end UTC timestamps are only correlation labels. The script has no precise monotonic window measurement; do not use it to report exact rates per wall-clock second. Compare the `cpu` aggregate row to the per-CPU rows; small discrepancies may arise from collection/accounting differences. All displayed category percentages (excluding `exec`, a derived subtotal) should sum to about 100%. Allow rounding, not unexplained large discrepancies. Exit status 5 means reject the entire computed report. A changed CPU ID set is not zero activity. The script does not measure interrupts per second or per-task CPU time and cannot substitute for those reports.

Expected (ILLUSTRATIVE, not observed): a quiet VM might show `cpu0` execution 1%, `cpu1` 2%, `cpu2` 0% and `cpu3` 0%; low aggregate execution is plausible. If your report has no substantial imbalance, analyze the six fixtures below. Do not induce high load to make the numbers look like the example.

## 12. Six simulated diagnostic cases

All numbers in this section are SIMULATED. For each case name the symptom, scope, leading hypothesis, competing explanation, discriminating evidence and a stopping/escalation condition. A verified finding requires matched workload progress and an independent test; the examples provide hypotheses only.

| Case | Evidence supplied | Interpretation and next check |
|---|---|---|
| A — serial preprocessing | Four equal CPU denominators, execution [100,0,0,0]%; slow parser stage | 25% aggregate; possible single-thread limit. Check task thread CPU time, affinity and per-stage progress. Other busy processes or interrupts could explain CPU0. |
| B — migration | Four CPUs [25,25,25,25]%; one owned task gains 1 CPU-s in 1 s | Could be a migrating single thread. Check per-thread intervals and CPU IDs; not evidence of four concurrent workers. |
| C — quota | Eight guest CPUs, low aggregate CPU execution, 1 CPU-equivalent visible limit, rising throttled periods during slowdown | Possible CPU entitlement constraint; compare mapped cgroup, ancestor limits, CPU pressure, workload progress. Do not change quota. |
| D — interrupt imbalance | CPU3 `%irq=2`, `%soft=38`, `%usr=10`, `%idle=50`; other CPUs quiet | CPU3 execution share 50%; 40 points interrupt related. Investigate scoped interrupt rates and network/device counters; avoid attributing all interrupts to one task. |
| E — VM constraint | `%usr=35`, `%sys=10`, `%steal=30`, `%idle=25` | 45% execution, 75% non-idle. Check repeated steal, guest entitlement and authorized provider metrics. Do not conclude a particular host fault. |
| F — waiting workload | Four CPUs mostly idle, task progress poor, rising blocked tasks and I/O pressure, per-device latency unavailable | Possible I/O or another blocked dependency. Correlate pidstat and logs, seek device-level evidence in lesson 15; no proof of disk failure. |

Case A follow-up reasoning: if independent per-thread observations show one thread using close to one CPU equivalent, all eligible CPUs are available, no throttling is detected in the verified scope, and progress tracks the parser stage, the serial hypothesis strengthens. Still test correctness-preserving workload variations in an admitted later lab before claiming a speedup. If interrupts dominate the same CPU or the task is restricted, revise the hypothesis. A safer first intervention is often inspecting the workload stage rather than changing scheduler settings.

## 13. Evidence worksheet and diagnostic procedure

1. Define the useful output (records/s, step time, request latency and errors) and expected behavior. Capture a quiet baseline and a comparable active observation only if already authorized; no induced stress here.
2. Identify environment, CPU topology, CPU online IDs, effective affinity, cgroup constraints if mapped, and VM visibility. Record unknown limits and scope.
3. Collect three current interval groups using mpstat, or a single two-snapshot fallback. Record UTC boundaries, requested cadence, versions, command, exit status, field definitions and rounding. If boot or topology changes, reject comparisons.
4. Compute execution, wait, steal, max/min and spread separately; use weighted ratios if denominators differ. Preserve the original numbers privately. Distinguish missing from zero and rounded zero from absolute inactivity.
5. Compare per-thread and system evidence using overlapping, compatible windows when available. Mark separate windows explicitly. A sampled PSR is not a migration trace. Compare application progress, not just a prettier utilization chart.
6. Develop at least two hypotheses and a discriminating check. Consider serial work, scheduling restrictions, shared resources, interrupt distribution, virtualization and blocked dependencies. Record contrary evidence and unknowns.
7. Only propose controlled changes with approval, a rollback plan and correctness/regression checks. This lesson does not perform changes. Escalate if the machine is unresponsive, ownership is uncertain or device/host symptoms require administrative access.

| Evidence field | Your entry |
|---|---|
| Environment, authorization, kernel and tool versions | |
| Workload identity, configuration, output count/hash or progress | |
| CPU IDs/topology, affinity, quota and unknown restrictions | |
| UTC start/end, requested interval, report type, collector status | |
| Raw CPU category values and declared execution formula | |
| Per-CPU max/min/spread, aggregate, rounding and scope | |
| Task identity, thread count, matched or separate windows | |
| Leading/competing hypotheses, distinguishing test and uncertainty | |
| Observer overhead, privacy redaction, cleanup and escalation | |
| Evidence label: OBSERVED / DOCUMENTED / SIMULATED / CALCULATED / BLOCKED | |

## 14. Engineering applications, compatibility and trade-offs

| Context | Why per-CPU observations matter | Engineering trade-off |
|---|---|---|
| Software and backend engineering | Serial request handling or lock-related stages may limit latency | More threads can add contention and overhead; compare throughput and errors. |
| Data engineering | Parsing, decompression, serialization or partition skew can limit pipeline progress | Improve work distribution only if correctness and resource limits remain satisfied. |
| DevOps/SRE/platform | Distinguish host utilization, VM steal, and per-workload quotas | Higher allocation can cost more without improving a serial workload. |
| ML training/MLOps | CPU preprocessing can starve accelerators | Low GPU activity alone does not prove CPU limitation; correlate step time and data-loading evidence. |
| Generative AI/agentic AI | Request orchestration, tokenization or retrieval may occupy CPU while model runs elsewhere | Profile boundaries and latency; avoid attributing remote API waiting to local CPU. |
| Cloud/AI infrastructure | Uneven CPU activity or VM constraints may waste purchased capacity | Verify entitlement and cost per successful task; do not infer performance from vCPU count. |

Native Linux may expose real topology; VMs show presented topology; WSL and containers may mask accounting, interrupt files, pressure or physical placement. Sysstat release versions, flags and field names vary. A missing `mpstat` is an availability problem, not zero utilization. The fallback requires modern ten-counter CPU rows and readable boot ID; it is not universal. Read local documentation before using optional flags. Counter accounting is time-based, not frequency- or throughput-normalized; compare heterogeneous CPU types with actual workload progress. If reporting peak utilization, state it is a sampled peak and may miss bursts. Repeated collection has overhead, especially on many CPUs or with interrupt-source reports. Use narrow, bounded acquisition and compare a matched baseline with and without collection when a later experiment is authorized.

## 15. Common mistakes and corrective approaches

| Mistake | Corrective approach |
|---|---|
| Equating CPU ID with physical core | Reconcile topology; SMT siblings share resources. |
| Assuming low aggregate means no CPU limit | Check per-CPU, per-thread, quota and progress. |
| Treating a busy CPU as proof of saturation | Look for queued demand and workload effect. |
| Counting guest fields twice | Exclude guest from total denominator; split inclusive user/nice categories. |
| Calling `100 - idle` useful work | State definition; exclude wait/steal for execution share. |
| Treating I/O wait as device latency | Correlate process state, PSI and device-level observations. |
| Treating steal as application CPU execution | Report as separate virtual service accounting. |
| Averaging unequal denominators | Weight by accounted ticks and validate scope. |
| Interpreting interrupt rate as interrupt CPU time | Count events separately from time shares. |
| Treating since-boot and Average reports as current samples | Identify interval groups and their actual windows. |
| Replacing missing CPU rows with zeros | Mark unsupported/offline or reject changed membership. |
| Increasing workers, affinity or priority immediately | Gather evidence and authorization; test correctness and rollback later. |

## 16. Independent exercises — attempt before requesting solutions

1. Draw a guest with two sockets, three cores per socket, two threads per core. Calculate logical CPU count and explain why that is not a guaranteed capacity or physical host inventory.
2. For six equal-denominator CPUs with execution shares [90,80,10,0,10,20]%, compute aggregate, max, min and spread; propose two alternative explanations and an evidence plan.
3. Given raw interval counters `user=45 nice=10 system=15 idle=15 iowait=5 irq=2 softirq=3 steal=5 guest=9 guest_nice=2`, derive T, each displayed category, execution share and non-idle complement. Explain why guest is excluded from T.
4. CPU A has 180 accounted ticks and 90 execution ticks; CPU B has 60 accounted ticks and 48 execution ticks. Compare unweighted and weighted mean; identify why you should investigate the unequal denominators.
5. A VM has six eligible vCPUs and a visible quota of 120000/100000 µs. Explain the average time budget and why five idle guest CPUs do not imply sufficient quota for your workload. Identify two required cgroup checks.
6. A network-facing service slows down while one CPU shows high `%soft`, but `pidstat` reports little user CPU. Write a diagnosis with one competing hypothesis, two independent observations and an escalation boundary. Distinguish event rate from execution time.
7. Run practical A only if admitted and available; otherwise practical B. Collect evidence in the worksheet, independently calculate one row and interpret any imbalance or lack thereof. Mark the live mpstat gate pending if unavailable. Do not create contention. Compare a compatible repeated sample and describe collector overhead uncertainty.
8. Review a hypothetical training slowdown: 8 CPUs average 12.5% execution, GPU activity low, task CPU near one equivalent. Propose three possible causes, checks to distinguish them and a correctness-preserving comparison for a later authorized lab. Explain why higher GPU or CPU utilization alone would not prove improvement.

## 17. Mastery verification and downstream dependencies

Before proceeding, explain without notes the distinction between physical core and logical CPU, execution versus non-idle, CPU time versus throughput, interval versus boot history, and imbalance versus saturation. Independently reconstruct a guest-inclusive raw sample, report both weighted and equal-denominator calculations correctly, and reject an invalid counter/reset example. Demonstrate bounded collection in an admitted environment, record exact scope, and interpret one scenario with a leading and a competing hypothesis. Show independent corroboration or explicitly mark evidence missing. Do not claim a verified root cause without discriminating evidence. No unauthorized changes, sensitive disclosures, fabricated outputs or unbounded collectors are acceptable. These qualitative mastery criteria implement the roadmap; they are not a claimed learner score. If the live mpstat path is blocked, analytical competence can be demonstrated with fallback and fixtures, while live utility proficiency remains pending.

Next: `14-sar-system-activity-and-historical-metrics.md` extends these interval observations into historical reports. Later revisit device latency (15), topology/locality (23), cgroup limits (24), PSI (25), bottleneck classification (34), high load/low CPU (37), ML training (42), inference (43) and incident verification (45–46). Reuse the evidence worksheet in Lab 01 and subsequent monitoring projects. Do not proceed automatically; complete the applicable mastery checks and follow the scheduled curriculum.

Local technical references for practice: `man mpstat`, `man proc_stat`, `man lscpu`, `man pidstat` and the corresponding installed help/version commands. If a manual is absent, use the approved version-specific documentation register. Research provenance and author-side test evidence are recorded separately in the individual review report.
