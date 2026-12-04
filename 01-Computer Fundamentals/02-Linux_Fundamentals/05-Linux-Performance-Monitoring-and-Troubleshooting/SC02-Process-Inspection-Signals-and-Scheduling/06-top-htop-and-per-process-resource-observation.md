# top, htop, and Per-Process Resource Observation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC02-Process-Inspection-Signals-and-Scheduling/`  
**Lesson:** 06 — Per-process resource observation  
**Level:** Beginner to advanced foundational understanding

## 1. Purpose, prerequisites and outcomes

A training-like job is taking longer than expected. A dashboard says the host is only 25% busy. Is one worker saturated? Is the process waiting for data? Is a large memory value an actual RAM shortage? A single snapshot cannot establish the answer. This lesson teaches you to collect repeated observations with `top`, navigate `htop` safely, reconcile resource metrics and decide what evidence is needed next. It does not teach scheduler tuning, profiling or production remediation.

### Prerequisite checks

| Previous learning | Recall before beginning |
|---|---|
| Stage 0 CPU architecture, OS process and memory management | Distinguish a logical CPU from a process, a thread from a core and a virtual address from a resident page. |
| Stage 1 overview and modules 01–03 | Explain authorization, Bash jobs, `$!`, `wait`, exit status, private output staging and reliable text processing. |
| [Lesson 01](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Distinguish utilization, capacity, saturation and progress. |
| [Lesson 02](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Calculate a counter delta per unit time and explain observer overhead. |
| [Lesson 03](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Explain why load average is not CPU utilization. |
| [Lesson 04](04-ps-process-tree-pstree-and-process-states.md) | Identify exact PID, PPID, effective UID, state, RSS and lifetime CPU usage. |
| [Lesson 05](05-pgrep-pkill-kill-signals-and-graceful-termination.md) | Explain why a process list does not authorize a signal and why natural completion and reaping matter. |

If any check fails, revise the relevant material before live execution. Previous lesson design does not establish learner mastery.

By the end you should be able to:

- Explain how recurring process monitors obtain and transform kernel accounting data.
- Read summary and task rows without mixing their scopes or units.
- Interpret CPU percentages per logical CPU and normalized to total CPU count; distinguish them from lifetime averages.
- Distinguish resident memory, virtual address space, potentially shared pages and proportional memory.
- Select, sort and inspect an exact authorized PID and understand thread mode.
- Collect a finite three-frame batch observation and a before/after `ps` snapshot; identify which frames are comparable.
- Navigate an optional read-only `htop` session without manipulating a workload.
- Report limitations and testable hypotheses rather than guessing bottlenecks from a ranked list.

**Study order:** understand → predict → calculate → inspect → compare → verify → independent practice. All example numbers and tables are ILLUSTRATIVE or SIMULATED unless explicitly collected by you in an admitted environment. A documented command is not evidence of execution.

## 2. How recurring monitors work

### 2.1 From kernel accounting to a screen

Linux keeps scheduling and memory-accounting information. A process monitor periodically retrieves accessible fields, stores a previous sample, calculates changes and formats a display. On Linux, many such fields are exposed through procfs. It does not need to execute instructions inside the monitored program to obtain ordinary CPU or memory metrics.

```text
Running workload
  process A: thread 1, thread 2
       | scheduler accounts execution time
       | memory manager accounts mapped/resident pages
       v
  Linux kernel accounting
       | /proc/stat: system CPU counters
       | /proc/PID/stat: task accounting
       | /proc/PID/status: selected identity and memory fields
       | /proc/meminfo: system memory accounting
       v
  collector: read at t0, read at t1, compare same scope
       | counter deltas -> interval CPU usage
       | current page counts -> memory estimate
       v
  top / htop display -> human interpretation -> next evidence
```

This is a conceptual Linux data flow, not a promise that all tool versions use exactly these files or formulas. Procfs data can change during collection. A display frame is assembled from multiple reads, not an atomic snapshot of the entire kernel. Denied fields, exited processes, thread mode, host/container views and tool configuration change the result. Some detailed memory statistics require more expensive reads.

### 2.2 Three distinct observation methods

| Method | Strength | Limitation |
|---|---|---|
| `ps` | Explicit fields, simple point-in-time identity checks | Its usual `%CPU` is accumulated CPU time divided by lifetime, not a fresh interval. |
| `top` | Repeated summaries and task observations; bounded batch output | Display fields and normalization depend on modes and versions; text output is not a stable structured API. |
| `htop` | Interactive meters, sorting, scrolling and tree navigation | Terminal required; optional utility; settings and available columns vary; not a standard batch collector. |

Choose `ps` when verifying identity, `top` for repeatable short sampling and `htop` for exploration in an isolated terminal. Neither monitor proves the reason for a slowdown. Use workload correctness and completion rate alongside resource measurements.

### 2.3 Sampling window versus display time

```text
 t0                   t1                   t2
 read 0               read 1               read 2
  |------ window A -----|------ window B -----|
  frame 0             frame 1             frame 2
  startup context     delta A             delta B
```

A three-frame run with one-second requested delay yields two subsequent inter-frame intervals, not three full one-second intervals. Startup counters can have different reference periods; use frame 0 for context, then compare later frames. Memory and state are current estimates at collection; CPU usage commonly derives from a preceding interval. Polling more frequently does not make measurements atomic or eliminate rounding. Real scheduling delays and collection time may change actual elapsed time. Record requested cadence and timestamps separately. Do not present rounded screen times as exact monotonic timings. Reuse Lesson 02 to measure elapsed time independently where necessary.

## 3. Reading top's system summary

A typical procps-ng display has a summary followed by task rows. The exact order and formatting are configurable. Here is a constructed example, not a live result:

```text
 top - 10:15:00 up 2:00, 1 user, load average: 2.00, 1.50, 0.80
 Tasks:  80 total, 2 running, 77 sleeping, 0 stopped, 1 zombie
 %Cpu(s): 22.0 us, 3.0 sy, 0.0 ni, 72.0 id, 2.0 wa, 0.0 hi, 1.0 si, 0.0 st
 MiB Mem : 8192 total, 1024 free, 3072 used, 4096 buff/cache
 MiB Swap: 2048 total, 1792 free, 256 used.  4608 avail Mem
```

The memory categories are a schematic example of a display; do not infer a universal identity `total = free + used + buff/cache` across versions. Newer procps builds may define used with reference to available memory; confirm locally.

| Item | Interpretation |
|---|---|
| Time, uptime, users, load averages | System/session context from Lesson 03. The load figures are smoothed task demand, not CPU percentages. |
| Tasks or Threads | Counts in the displayed accounting/selection mode; PID filtering may restrict counts. A task row does not equal a CPU. |
| `us` | User-mode CPU time share, excluding separately displayed nice time. |
| `sy` | Kernel-mode CPU time share under the displayed accounting convention. |
| `ni` | User-mode time attributed to niced tasks. |
| `id` | Idle CPU time share. |
| `wa` | I/O-wait accounting category; not device latency or proof of a disk bottleneck. |
| `hi`, `si` | Hardware and software interrupt accounting. |
| `st` | Time attributed to a hypervisor taking CPU execution time from a guest. |
| `total`, `free`, `used`, `buff/cache`, `avail Mem` | Physical memory inventory and estimates; inspect implementation-specific definitions. |
| Swap total/free/used | Swap capacity and occupied space, not a rate of paging. |

Aggregate CPU percentages approximately sum to 100%, subject to rounding, selected display categories and scope. In this example the explicitly chosen execution categories `us+sy+ni+hi+si` sum to 26%; `id+wa+st` sum to 74%. If you report 100 minus idle = 28%, explain that it includes the displayed 2% iowait. Neither value is a direct measure of useful computations or application throughput. Do not add raw guest CPU fields a second time when independently working with `/proc/stat`.

Low free memory can coexist with useful reclaimable cache. `avail Mem` estimates memory usable for new applications without swapping; it is not guaranteed allocation headroom in a container. Revisit lessons 09–11 and 24 for detailed interpretation. Swap occupancy alone is not evidence of thrashing.

**Checkpoint:** A PID-filtered screen shows one sleeping task and 70% system CPU usage. Can you attribute that usage to the selected task? No; system counters can cover a broader scope than selected rows. Identify the reporting environment and collect process-level intervals.

## 4. Reading the process table

```text
 PID USER     PR NI    VIRT    RES   SHR S  %CPU %MEM     TIME+ COMMAND
 501 learner  20  0  2097152 524288 65536 R  125.0  6.3   0:34.50 worker
 502 learner  20  0   262144  65536 32768 S    0.0  0.8   0:01.00 helper
```

ILLUSTRATIVE rows: memory columns are KiB; total physical memory is 8192 MiB; CPU normalization is per logical CPU; percentages rounded to one decimal. A process at 125% needs more than one execution context for this interval in the ordinary uncollapsed process view. These are invented PIDs and must never be targets for commands.

| Field | What it measures | Important caveat |
|---|---|---|
| PID | Process or task identifier in the selected view | Namespace-specific; may be reused; not authorization. |
| USER | Effective user identity in ordinary top display | Names may be truncated; verify numeric EUID and ownership via `ps`. |
| PR, NI | Scheduling priority display and niceness | Policy-dependent; not fixed CPU allocation. Lesson 07 explains. |
| VIRT | Virtual address-space extent | Reserved/mapped ranges can exceed resident RAM. |
| RES | Resident memory estimate | Includes potentially shared pages; some versions offer a distinct, more precise smaps-based RSS column. |
| SHR | Portion of RES classified as potentially shared | Does not prove actual sharing count or exact unique memory. |
| S | Current task state | One letter at observation time, not a timeline. |
| %CPU | Recent CPU time share under selected mode | Window and denominator must be identified. |
| %MEM | Resident memory relative to tool's total physical memory denominator | Not percentage of a cgroup quota or GPU memory. |
| TIME+ | Accumulated CPU time, with finer display precision | Not wall time; cumulative-child mode can alter scope. |
| COMMAND | Program name or command line depending on mode | May expose arguments; never publish sensitive commands. |

### 4.1 State reasoning (reuse Lesson 04)

- `R`: runnable or executing; does not establish how long execution lasted.
- `S`: interruptible sleep, such as waiting for a timer or input; often normal.
- `D`: uninterruptible wait; investigate persistence and correlated I/O or other kernel waits, not only physical disk.
- `T` or `t`: stopped or tracing stop; distinguish job control from debugger activity.
- `Z`: exited but unreaped child; a zombie does not execute more application work.
- `I`: idle kernel thread where reported; state sets vary by version.

Compare successive samples for the same process and execution scope. A process can be sleeping at the final read yet have consumed substantial CPU earlier in the interval. A top-ranked row may be an innocent worker, not the cause of the incident. Never select a process for termination from a single ranked display.

## 5. CPU accounting and worked calculations

CPU time counts execution duration, not instructions completed. A process with multiple threads can accumulate several CPU-seconds per elapsed second. The CPU percentages in `top` and `htop` are distinct from the aggregate system summary and depend on their mode.

### 5.1 One-logical-CPU normalization

For an ordinary process-level interval with no child aggregation:

```text
CPU equivalents = change in process CPU time (s) / elapsed wall time (s)
%CPU (one-CPU basis) = CPU equivalents × 100
```

If CPU time changes from 10.0 to 12.5 seconds over 2 seconds:

1. Delta = 12.5 - 10.0 = 2.5 CPU-s.
2. CPU equivalents = 2.5 / 2 = 1.25.
3. Usage = 125% on a one-logical-CPU basis.

This is possible if several threads execute during the window; it does not mean a CPU runs at 125% of its own time capacity. It also does not imply 125% of maximum FLOPS or clock frequency. A single schedulable thread ordinarily cannot sustain more than one CPU-second per second. Rounding and sampling artifacts are possible.

### 5.2 Aggregate normalization

For N equally counted logical CPUs, normalize the same interval by N:

```text
%CPU (aggregate basis) = ΔCPU seconds / (elapsed seconds × N) × 100
```

For the previous example and eight available logical CPUs, assuming the monitor also uses eight as denominator:

2.5 / (2 × 8) × 100 = 15.625%, or about 15.6%.

A serial thread using one CPU fully can display 100% in per-CPU mode and 12.5% normalized to eight CPUs. Both are consistent. In procps top the `I` toggle changes the Irix/Solaris normalization (verify current setting; uppercase I). htop may expose separate `CPU%` and `NCPU%` columns. Do not infer normalization from a number alone. A thread-level row, collapsed tree, cumulative-child accounting or a different time window can alter comparisons.

```text
Eight equally counted logical CPUs, one busy (illustrative)
CPU0  [##########] 100%
CPU1  [..........]   0%
CPU2  [..........]   0%
CPU3  [..........]   0%
CPU4  [..........]   0%
CPU5  [..........]   0%
CPU6  [..........]   0%
CPU7  [..........]   0%
Arithmetic mean = 12.5% under equal full availability.
```

SMT siblings and heterogeneous cores are not equivalent independent compute resources. Affinity, cpusets and quotas can restrict a workload's entitlement. If a process uses 0.5 CPU equivalents and has a sustained quota of 0.5 CPU equivalent, that is 100% of its nominal quota but only 6.25% of eight equally counted logical CPUs. A monitor may report another denominator. Short windows and burst allowance complicate quota saturation. Inspect cgroup evidence in Lesson 24; do not change limits.

### 5.3 Lifetime versus recent usage

Suppose a process has been alive for 100 s and used 10 CPU-s. Its lifetime mean is 10%. During its most recent two seconds it used 2 CPU-s (included in the lifetime total), so interval utilization is 100% on a one-CPU basis. `ps` and `top` can both be correct while showing very different values. To compare, hold PID, scope, unit, normalization and window constant. A tiny startup interval or a coarse lifetime denominator can distort a rounded display.

### 5.4 Independent counter arithmetic

ILLUSTRATIVE: user and system CPU counters together increase by 60 accounting ticks in a 1.5 s window; the environment reports 100 ticks/s. CPU time increase = 60 / 100 = 0.60 s; per-CPU use = 0.60 / 1.5 × 100 = 40%. With four equally counted CPUs aggregate usage = 10%. Use actual tick rate (`getconf CLK_TCK` where supported); do not assume 100 on every architecture. Detailed stat parsing belongs to Lesson 09. Do not split a raw `/proc/PID/stat` row naively at spaces: the command field can contain spaces and parentheses. Counter reset, PID reuse or nonpositive elapsed interval invalidates the calculation.

## 6. Memory accounting and worked calculations

### 6.1 Virtual versus resident memory

A process maps address ranges for code, libraries, heap, stack, files and shared memory. Some ranges have physical pages resident; some are not yet touched or were reclaimed; some anonymous pages may be swapped. The virtual address-space extent is not equivalent to allocated physical RAM.

```text
Virtual address space (VIRT)
 +----------------+----------------+----------------+
 | resident code  | resident heap  | reserved range |
 | shared library | private pages  | not resident   |
 +----------------+----------------+----------------+
        \_____________________/             |
              RES / RSS subset         VIRT only
```

The diagram simplifies mappings. Memory counted by resident metrics can be shared with other processes. Neither VIRT nor RSS measures unique memory cost. `VIRT - RES` is not an estimate of swap usage. `RES - SHR` is not a reliable exact unique-set size. GPU VRAM is a separate resource.

### 6.2 Units and percentages

In a KiB task view, 524288 KiB / 1024 = 512 MiB. With 8192 MiB total physical memory visible to the monitor:

```text
%MEM = resident MiB / total MiB × 100
     = 512 / 8192 × 100 = 6.25%
```

A display rounded to one decimal may show 6.2 or 6.3 depending on representation and formatting. Use underlying units and precision rather than demanding identical last digits. If a container has a separate 1024 MiB effective limit, 512 MiB RSS is numerically 50% of that limit, but is NOT proof that cgroup memory usage is 50%. The group also accounts other tasks and charged memory under its own rules. Verify group scope and `memory.current` in Lesson 24.

If VIRT = 2097152 KiB, VIRT = 2048 MiB while RES = 512 MiB. The 1536 MiB difference is not necessarily used swap and does not identify a leak. A high address-space mapping can be legitimate.

### 6.3 Shared and proportional memory

Two processes each have 100 MiB private resident pages and map the same 60 MiB resident shared pages. Each RSS is 160 MiB. Summing RSS gives 320 MiB, while these specified pages occupy only 260 MiB physically (200 private + 60 shared). The simplified PSS (proportional set size) for each is 100 + 60/2 = 130 MiB; sum = 260 MiB. This assumes exactly two mappers of the shared pages and no additional accounting complexity.

PSS divides shared pages across their sharers; USS (unique set size) concerns exclusively resident pages. Detailed smaps-based measurements are more expensive, permission-sensitive and version-dependent. Do not enable costly columns indiscriminately. Threads share an address space: adding resident values from thread rows can multiply-count the same mappings. Prefer one process-level memory row, then inspect thread CPU distribution separately.

### 6.4 Why memory growth is not proof of a leak

RSS samples 120, 180, 180, 180 MiB after successive same-size batches suggest a plateau, but four samples cannot establish long-term stability. Increasing workload size, allocator caching, shared libraries, memory mapping or genuine retained allocations can change RSS. Inspect available memory, paging, workload progress and memory limits; later Lesson 35 addresses memory incidents. Do not clear page cache or change swap settings to make the graph look better.

## 7. Using top safely

### 7.1 Command availability and syntax

In an authorized terminal, check `command -v top`, `top -V`, `top -h` and `man top`. Procps-ng is the baseline implementation. BusyBox and other systems can support different options; never assume equivalent behavior. Do not install packages unless Module 02's package-review and owner-approval requirements are satisfied.

The notation below uses `PID` as a placeholder; substitute only your verified live fixture PID. It is not a literal shell variable unless defined.

| Option | Purpose and constraints |
|---|---|
| `-b` | Noninteractive batch mode; no live key input. Use for finite capture. |
| `-d 1` | Requested update delay of one second, in procps top. |
| `-n 3` | Exit after at most three frames; not three guaranteed full intervals. |
| `-p PID` | Select an exact PID; support for PID lists depends on implementation. Not a privacy or authorization boundary by itself. |
| `-H` | Thread view; can display threads of selected processes. Verify rows and scope. |
| `-o %CPU` | Sort field override where supported. Quote the field in scripts; use exact local column name. |
| `-s` | Secure interactive mode, limiting dangerous operations; may also disallow setting delay. Never bypass administrator restrictions. |
| `-E`, `-e` | Summary and task memory display scaling, separately; confirm supported scale and actual labels. |

Use `top -b -d 1 -n 3 -p "$p"` only after defining and verifying `$p` in the guided script. Successful collector exit means the command completed, not that all required fields were present or that the process was healthy. Inspect the number of frames, target rows, headers, timestamps and errors. Capture status immediately; nonzero or watchdog timeout means incomplete evidence. A secure-mode restriction is a reason to stop or adapt to a documented permitted mode, not to override system policy.

### 7.2 Interactive keys (reference only unless admitted)

| Key | Display operation |
|---|---|
| `h` or `?` | Help; confirm local bindings. |
| `q` | Quit monitor; does not terminate observed child. |
| `P`, `M`, `T`, `N` | Sort by CPU, resident-memory criterion, accumulated time or PID in typical procps builds; check help for current behavior. |
| `1` | Toggle aggregate/per-logical-CPU summary (availability varies). |
| `H` | Toggle thread display; re-check process versus task accounting. |
| `I` | Toggle CPU normalization; record before and after. |
| `f` | Field management in supported versions; avoid exposing command-line or expensive/sensitive fields. |
| `L` | Locate text (search/navigation, not an exact identity filter). |

Use only observation keys in a private single-user disposable VM. Never use `k` to send signals, `r` to renice, or any other mutation command. Avoid `W` (writes configuration). A filter or sort changes presentation, not the underlying workload; do not confuse hidden rows with terminated processes. Sorting in forest mode can behave differently. Never change priority in this lesson. Use batch mode for the mandatory lab; do not combine secure mode with a delay setting unless the installed version explicitly permits it.

## 8. Using htop safely

`htop` is an optional terminal-based interactive process viewer. It presents CPU/memory/swap meters, scrollable process columns, and tree mode. The meters are visual encodings of accounting values, not independent measurements. Color meanings and columns depend on configuration; consult the local legend and help. A graph at 100% may refer to a logical CPU, not the whole system.

### 8.1 Navigation and settings

| Option or key | Typical meaning in htop (confirm installed manual) |
|---|---|
| `htop --version`, `htop --help` | Version and supported options. |
| `-p PID` | Restrict visible rows to specified PID(s). |
| `-d 10` | Delay in tenths of a second: 10 = 1 s; unlike top `-d 1`. |
| `--readonly` | Disable process/system-changing features in builds that support it. Require this option for the optional live path here. |
| `F1` / help | Show bindings. |
| `F3` | Search/navigation. |
| `F4` | Filter display (not a process authorization test). |
| `F5` | Tree mode; may not show parents outside selection. |
| `F6` | Choose sort column; switching from tree mode may change hierarchy presentation. |
| `P`, `M`, `T` | Common shortcuts for sorting by CPU, memory or time. |
| `F10` or `q` | Quit. |

htop can expose PID, USER, PRI, NI, VIRT, RES, SHR, state, CPU%, MEM%, TIME and command columns. Some builds offer NCPU%, PSS, CPU placement and additional metrics; unsupported columns remain unknown. Hiding user or kernel threads can change what rows you see. Tree children are processes, not necessarily threads; inspect IDs before interpreting. Configuration may save on exit: use a fresh private HOME/XDG configuration in the optional exercise. Never use F7/F8, F9 or `k`, affinity controls, tagging-for-action, or other process manipulation. If read-only support is absent, use the supplied fixture instead. Do not use root or force a newer package installation.

### 8.2 Simulated screen for offline study

```text
 CPU0 [|||||||||| 100%]   CPU1 [           0%]
 CPU2 [           0%]   CPU3 [           0%]
 Mem  [|||||  2.0/8.0 GiB]  Swp [ 0/1.0 GiB]
 PID  USER      VIRT   RES  S   CPU% NCPU% MEM%  Command
 A    learner   2GiB 512MiB R  100.0  25.0  6.3  preprocess
 B    learner  64MiB  16MiB S    0.0   0.0  0.2  wait-helper
```

SIMULATED, not a screenshot or measured result. The row labels A/B are pseudonyms. The four CPU meters have an arithmetic mean of 25%. The process column also displays 25% normalized under the assumed four-CPU denominator. The system memory meter describes the system; the process resident-memory percentage describes a task relative to the displayed total. Do not add the two percentages. CPU0 busy and process A active suggest a candidate serial bottleneck; progress and constraints remain unverified.

## 9. Guided practical A — bounded batch monitoring of an owned child

### 9.1 Admission and safety

Use a disposable local Linux VM with a dedicated ordinary user, approved private writable Linux-side directory and recovery console. A restricted container or WSL environment may permit this low-impact fixture with explicit owner admission and scope recorded; if not admitted, use the simulated table. Never run on a shared production server. Check available space/inodes and headroom (`df -Pk .`, `df -Pi .`, `free -h`); apply module limits (more than 64 MiB free, sufficient inodes, <=8 MiB private output), and stop if scope, permission or resources are uncertain. The script only creates small text files, launches one finite waiting child and a short collector; no deliberate load, no GPU, no network, no sudo and no workload signals. The watchdog may signal its own collector if it fails to exit; never signal the workload. If uninterruptible collector I/O occurs, a watchdog is not a guarantee of exit; stop and escalate to the lab owner.

Use `bash`, procps `ps` and `top`, coreutils `sleep`, `date`, `mktemp`, `timeout` and `awk`. Check versions locally (for example `bash --version`, `ps --version`, `top -V`, `timeout --version`). Confirm the sleep command is the trusted executable, not an alias or custom wrapper. No tool installation is required. Avoid process argument dumps and never publish private usernames, PIDs, hostnames, command lines or raw logs.

### 9.2 Predict

Before running: predict the PPID and EUID of the child, its likely S state, low interval CPU and small but nonzero memory. Explain why the child may show a brief startup R state, and why zero displayed CPU may mean rounding rather than exact absence of execution. The sleep fixture represents waiting, not a storage or network bottleneck.

### 9.3 Execute

Save the following as a new file `observe-owned-child.sh` in the approved workspace. Inspect it before execution. Run in a dedicated new Bash process, never source it. Pass `--admitted` only after the checks above. The argument is an explicit learner acknowledgment, not automated proof of safety. Do not rerun indefinitely; at most three short trials if all admission requirements remain satisfied.

```bash
#!/usr/bin/env bash
# Dedicated ordinary-user Bash; never source this script.
if [[ $(id -u) == 0 || ${1:-} != --admitted ]]; then
    printf 'Refused: non-root and explicit lab admission required.\n' >&2
    exit 2
fi
for c in top ps sleep date mktemp timeout awk id mkdir; do
    command -v "$c" >/dev/null || { printf 'Missing: %s\n' "$c" >&2; exit 3; }
done
umask 077
lab=$(mktemp -d "$PWD/linux06.XXXXXXXX") || exit 3
cd -- "$lab" || exit 3
mkdir -- config home || exit 3
export XDG_CONFIG_HOME="$PWD/config" HOME="$PWD/home" LC_ALL=C TZ=UTC
printf 'UTC start: '; date -u +%FT%TZ
sleep 8 &
p=$!
# Verify the exact newly created child, not a name search.
identity=$(ps -p "$p" -o ppid=,euid=,comm=)
read -r parent owner name <<< "$identity"
result=0
if [[ $parent != "$$" || $owner != "$(id -u)" || $name != sleep ]]; then
    printf 'Identity mismatch; skip collection and wait naturally.\n' >&2
    result=4
else
    ps -p "$p" -o pid,ppid,euid,stat,etime,time,pcpu,pmem,rss,vsz,comm > before.txt || result=4
    if (( result == 0 )); then
        timeout 5s top -b -d 1 -n 3 -p "$p" > top.txt
        collector_rc=$?
        printf 'top status: %s\n' "$collector_rc"
        (( collector_rc == 0 )) || result=5
        # Only selected row count; raw evidence remains private.
        awk -v p="$p" '$1==p {n++} END {print "Matching numeric rows:", n+0; if(n!=3) exit 1}' top.txt || result=5
        ps -p "$p" -o pid,ppid,euid,stat,etime,time,pcpu,pmem,rss,vsz,comm > after.txt || result=4
    fi
fi
wait "$p"
child_rc=$?
printf 'Child wait status: %s\n' "$child_rc"
printf 'UTC end: '; date -u +%FT%TZ
(( child_rc == 0 )) || result=6
printf 'Private evidence retained at: %s\n' "$PWD"
exit "$result"
```

Run `bash -n observe-owned-child.sh` to check syntax, then `bash observe-owned-child.sh --admitted` in the admitted directory. Capture the script status immediately. Review private outputs in the newly printed directory, not arbitrary existing files. The script isolates user configuration in a fresh directory; system configuration still applies. It assumes a default-format numeric PID in the first column and explicitly fails if exactly three matching rows are absent. If local layout differs, inspect headers manually and record incompatibility; do not change global settings to force success. PID reuse remains possible between snapshots; the script creates a direct finite child and performs no process-control action on it. A matching row count is not proof of identity or field validity: independently inspect the before/after records, target rows and frame headings.

### 9.4 Interpret results

Expected shape, not measured values:

| Evidence | Expected observation | Verification |
|---|---|---|
| `before.txt` | Exact child, expected PPID and EUID, `sleep` | Check identity and state fields. |
| `top.txt` | Three frames, one intended row per frame | Check headers; retain startup frame as context, compare later two frames. |
| `after.txt` | Same child before natural exit | Verify PID, PPID, EUID and name; if absent, mark that snapshot incomplete. |
| Script status | 0 on successful workflow | Check actual collector status and child wait status separately. |
| Child wait | 0 on natural completion | Parent has collected the child's termination status; no workload signal sent. |

Record frame timestamps and displayed units. Compare `top` RES and VIRT with `ps` RSS and VSZ after unit conversion; allow accounting, scope, timing and rounding differences. `ps` `etime` is elapsed process lifetime; `time` is CPU time. `top` TIME+ is cumulative CPU time, not per-frame elapsed time. Explain why the selected process can have zero displayed CPU while the overall CPU header changes. If all observations are quiet, that is a valid result; never create uncontrolled load for a more interesting graph.

### 9.5 Cleanup and independent verification

Wait status confirms the owned child has been reaped, not that its PID can never be reused. If the script failed, read its status and inspect the exact intended fixture's lifecycle rather than issuing broad kills. The finite child should end naturally; if it does not, seek lab owner help. Retain private evidence until assessment. Review exact created paths and remove only individually verified `before.txt`, `after.txt` and `top.txt` when no longer needed, using the Module 01 safe-file policy. Check the fresh `config` and `home` directories for tool-created files before removing individually; `rmdir` only known empty directories. No recursive deletion, changes to real user configuration, process priority or service state. Do not delete the script unless desired and verified. If a tool unexpectedly displays unauthorized information, stop and do not export it.

## 10. Guided practical B — optional read-only htop

Run only in an admitted private single-user disposable Linux VM, not a shared host. Require a real terminal, approved `htop`, `timeout` and local help confirming `--readonly`, `-p`, `-d`. If any requirement fails, complete the offline screen analysis in Section 8.2 and mark live htop PENDING. Do not install software just to complete the lesson. Use a fresh approved directory, create `home` and `config` under it, and retain settings privately; the following runs in a separate ordinary-user Bash process.

```bash
#!/usr/bin/env bash
# Save as a new script; run only after private VM admission.
[[ $(id -u) != 0 && ${1:-} == --admitted ]] || exit 2
for c in htop timeout ps sleep mktemp grep id mkdir; do
    command -v "$c" >/dev/null || exit 3
done
[[ -t 0 && -t 1 ]] || exit 3
help=$(htop --help 2>&1) || exit 3
grep -q -- '--readonly' <<< "$help" || exit 3
umask 077
lab=$(mktemp -d "$PWD/htop06.XXXXXXXX") || exit 3
cd -- "$lab" || exit 3
mkdir -- home config || exit 3
export HOME="$PWD/home" XDG_CONFIG_HOME="$PWD/config" LC_ALL=C TZ=UTC
sleep 8 & p=$!
identity=$(ps -p "$p" -o ppid=,euid=,comm=)
read -r parent owner name <<< "$identity"
rc=4
if [[ $parent == "$$" && $owner == "$(id -u)" && $name == sleep ]]; then
    # Quit with q; watchdog applies only to the collector.
    timeout 5s htop --readonly -d 10 -p "$p"
    rc=$?
fi
wait "$p"
child_rc=$?
printf 'Collector status=%s; child wait=%s\n' "$rc" "$child_rc"
(( child_rc == 0 )) || exit 6
exit "$rc"
```

In five seconds, identify the selected row and one CPU/memory column, then press `q`. If the terminal uses a function-key mapping, `q` is preferable to guessing. Exit status 124 from timeout generally means its time limit was reached; treat incomplete navigation as pending, not a successful interactive test. Other nonzero status requires investigation. Restore your terminal using standard terminal recovery procedures only if needed; do not alter system settings. Never use a timeout as a guarantee against an uninterruptible hang. The eight-second child should finish naturally and be waited for. Retain only sanitized observations and clean the new directory as in Activity A. The script does not prove installed htop is safe simply by finding its flag; review the package and local docs. No htop execution is claimed by this lesson.

For longer exploration, use the simulated display or separate admitted short repetitions within the same module limits. Do not extend the live monitor indefinitely. If sorting, filtering or thread navigation cannot be completed within the window, demonstrate conceptual interpretation with fixtures and keep the practical item pending. A filter/sort operation is presentation-only; verify identity again if a row changes.

## 11. Diagnostic reasoning: worked scenarios

Each scenario is SIMULATED. The figures are inputs for reasoning, not real incidents or measured host results. Use the sequence: scope → symptom → matched observations → hypothesis → competing explanation → discriminating evidence → safe next step.

### A. Low aggregate CPU, slow preprocessing

Eight equally counted CPUs, system mean 12.5%, worker process 100% one-CPU mode in two later intervals. Workload progress 20 records/s instead of the matched 40 records/s baseline. Hypothesis: one serial computation stage is limiting throughput. Alternatives: CPU entitlement, worker synchronization, workload complexity change. Check per-core activity (Lesson 13), affinity/quota (Lessons 08 and 24) and equal input/workload correctness; do not immediately add workers. A single busy thread can coexist with idle CPUs. If the CPU denominator differs, reconcile before comparing.

### B. Large virtual memory

VIRT 8 GiB, RES 0.5 GiB, total 16 GiB, available 10 GiB. Approximate resident share 0.5/16 × 100 = 3.125%. A large mapping alone does not establish physical memory exhaustion. Check resident trends under fixed workload, relevant memory limits and paging. Do not conclude the remaining 7.5 GiB is swapped or delete files to reduce VIRT.

### C. A sleeping service

An owned worker displays S at the latest snapshot and 30% CPU in its preceding interval. Requests are still completing. The two measurements refer to different times and can agree. If progress stops, check repeated states, upstream inputs, service readiness and logs. Sleeping is not itself an error. Do not send a signal solely because a row is S.

### D. High load, low execution time

Load 8 on four visible CPUs; multiple persistent D-state rows; low CPU execution share; progress paused. Candidate blocked work, but D is not necessarily physical disk wait. Check aligned `vmstat`, `iostat`, PSI and kernel/application logs where authorized. Also compare cgroup and host scopes. Do not induce blocked I/O, attempt forced termination or declare drive failure without evidence.

### E. Thread view and memory double counting

A process has two threads each displaying RES 256 MiB. CPU percentages are 80% and 60% in one-CPU mode for the same interval. Under ordinary non-overlapping thread accounting, total CPU = 140% or 1.4 CPU equivalents; process-level RES is not 512 MiB just because two thread rows show the same mapping. Switch to process view for memory, verify scope and units. Investigate whether useful throughput scales with concurrency rather than maximizing percentages.

### F. Low host CPU, slow inference-like worker

Host has eight CPUs; observed worker uses 0.5 CPU equivalent. A hypothetical cgroup grants 0.5 sustained CPU equivalent. Host utilization alone suggests spare capacity, yet the worker could be quota-limited. Verify throttling counter deltas, actual request latency and the same workload's baseline. A high quota-relative percentage is a lead, not proof that increasing quota is beneficial or authorized. A sleeping worker may also wait on an accelerator or external input; GPU observation belongs in SC08.

## 12. Evidence worksheet and reproducibility

Use one record per observation window. Values in the template are placeholders, not observed results. Avoid disclosing identities outside the private lab.

| Field | Record |
|---|---|
| Evidence class | OBSERVED / DOCUMENTED / ILLUSTRATIVE / SIMULATED / CALCULATED / PENDING / HYPOTHESIS |
| Environment | Distribution/kernel, VM/WSL/container/native, authorized scope, PID namespace context |
| Tool | Version, exact options, display mode, memory units, configuration origin |
| Workload | Owned finite sleep fixture, expected duration and completion, pseudonym |
| Identity | Private PID/PPID/EUID and observed start context, process/thread view |
| Time | UTC start/end, requested delay, observed frame times and window limitations |
| Baseline | Prior observation of comparable scope; if absent explicitly mark unknown |
| Header | CPU categories and denominator, memory totals/available, load, task-count scope |
| Row | State, VIRT, RES, SHR, CPU%, MEM%, TIME+, tool status |
| Verification | Before/after `ps`, identity and units reconciled, child wait, no workload signals |
| Limitations | Missing fields, rounding, startup frame, observer overhead, restricted scope |
| Finding | Direct observation and justified interpretation; competing explanations and next test |
| Cleanup | Private retained artifacts, completed child, cleanup result |

Do not parse arbitrary top screens with a fixed-column production parser. Columns can move, shrink or scale, and locale changes decimal formatting. In the guided exercise the `awk` check is a deliberately narrow default-layout row-count validation, not a universal extractor. Use explicit `ps` fields for snapshots; later `pidstat` and other structured collectors are better for repeatable data analysis. Keep the raw evidence private, redact identifiers and omit arguments before publishing. Missing metrics are not zero. Verify output correctness, not just exit code.

## 13. Compatibility, engineering applications and trade-offs

| Environment | What may differ |
|---|---|
| Native Linux | Kernel accounting version, topology, process visibility and tool settings. Use only the admitted private fixture; do not monitor other users. |
| Disposable VM | vCPU topology, steal time, virtualized memory and restricted host access. |
| WSL | Linux-side process view, virtualized resource totals and differing host visibility. Windows Task Manager is another scope. |
| Container | PID namespace and procfs restrictions; host-looking summary versus container entitlement, missing utilities. |
| Remote/cloud host | Shared tenancy, permission boundaries, billing and authorized endpoint scope. No remote exercise is required. |
| Other Unix or BusyBox | Different flags, columns, CPU/memory conventions and implementations. Use local docs or offline path. |

In software engineering, inspect a slow worker before changing code. In data engineering, compare CPU use with records processed and data-transfer rate. In ML training, host CPU observations help identify data preparation candidates but do not establish GPU starvation. In inference, align host/task resource metrics with request latency, completion and errors. In DevOps/SRE/platform engineering, short observations support triage but do not replace retained metrics, service-level indicators or authorization. For AI infrastructure cost, a worker using little CPU could be idle because of synchronization or resource entitlement; right-sizing requires controlled progress, correctness, latency and cost evidence. A higher CPU percentage is not always worse or better.

Trade-offs: batch output is auditable but version-sensitive; interactive displays support exploratory reasoning but increase risk of accidental manipulation and sensitive-data exposure; shorter intervals can reveal bursts but add overhead; detailed smaps fields improve memory accounting at a cost; long-lived monitoring belongs to later observability modules. Use the smallest sufficient scope and interval. Do not purchase infrastructure or run production workloads for this lesson.

## 14. Common mistakes and corrections

| Mistake | Correction |
|---|---|
| CPU >100% is impossible | Determine per-CPU versus total normalization and thread scope. |
| Host CPU 12.5% means no CPU bottleneck | A serial thread or quota can limit progress; examine effective capacity. |
| `ps` and `top` must report identical CPU | Their ordinary CPU windows differ. Compare matched observations. |
| Initial frame equals subsequent intervals | Treat startup frame separately. |
| `top -d 1` and `htop -d 1` request same delay | Check units: procps top seconds, htop tenths. |
| VIRT equals RAM | Distinguish mapped/reserved addresses and resident pages. |
| Sum thread RSS to find process memory | Shared address space may be counted repeatedly. |
| RES minus SHR is exact unique memory | Potential sharing classifications do not establish actual unique pages. |
| High RSS establishes leak | Inspect trends, fixed workload, reclaim and actual allocation lifetime. |
| S means unhealthy, D means failed disk | State is a snapshot; use corroborating evidence. |
| A PID filter authorizes action | Verify ownership and explicit authority; this lesson is observation only. |
| Top row caused the incident | Ranking indicates measured resource consumption, not causation. |
| Sort/filter removes workload | Changes display, not workload. |
| Exit status 0 proves correct evidence | Inspect expected frames, fields, identity, units and completeness. |

## 15. Independent exercises (attempt before requesting solutions)

1. A four-thread process accumulates 3.6 CPU-s in a 2-second interval on six equally counted available logical CPUs. Calculate one-CPU and aggregate percentages; state assumptions and distinguish from physical throughput.
2. A process has lived for 80 s and accumulated 16 CPU-s. The final 4 s include 3 CPU-s. Calculate lifetime and interval CPU percentage and explain which ordinary `ps` and `top` values approximate each.
3. VIRT 3145728 KiB, RES 393216 KiB, physical total 12 GiB. Convert to MiB and calculate resident percentage. Explain why the VIRT/RES difference is not swap. Two tasks share 80 MiB and each has 40 MiB exclusive pages; calculate sum RSS and idealized total PSS.
4. From a fresh permitted Activity A run (or its supplied fixture if blocked), produce a before/after comparison and distinguish first frame from subsequent intervals. Identify expected status and units, show cleanup evidence, and explain two reasons `ps` and `top` values might differ.
5. Select the appropriate tool and observation-only keys for finding a verified child, sorting by CPU, showing thread distribution and quitting. Explain when PID filtering, name searching and user filtering differ. Explain why `htop --readonly` is required here. Use the offline screen if blocked.
6. SIMULATED: host CPU 20%, one task 180% on a one-CPU basis, eight visible CPUs. Its latency increased and thread RSS rows are identical. Determine which measurements need scope reconciliation, give two competing hypotheses and design a discriminating test without changing system state.
7. SIMULATED: three observations show low CPU, growing RSS and swap occupancy constant. Explain why a leak and swap thrashing remain unverified. Select two follow-up measurements from subsequent lessons and state how unavailable data would be recorded.
8. Explain how you would report an htop-unavailable environment without implying live competency. Design a short sampling plan for an authorized data-preprocessing worker that bounds collector overhead and protects privacy. Do not execute any additional load or production action.

For a blocked mandatory live exercise, submit conceptual work and record the exact blocker; do not claim practical mastery until an admitted execution and verification have occurred. Optional htop live use may remain pending without requiring hardware or software purchase.

## 16. Mastery verification and downstream dependencies

Proposed qualitative gates (not an original numerical passing score):

| Gate | Demonstrate independently |
|---|---|
| Knowledge | Explain sampling pipeline, state semantics, CPU denominators and memory accounting without memorizing screen positions. |
| Calculation | Solve new counter, CPU normalization and memory-sharing examples with units and assumptions. |
| Safety (veto) | Identify exact authorized child, non-root admission, bounded collector, no process mutation, privacy and safe cleanup. |
| Practical evidence (veto) | Successful bounded Activity A with before/after observations, two comparable later windows, statuses and natural completion. If blocked, mark pending. |
| Interpretation | Explain why snapshot, lifetime and interval values differ; defend a hypothesis with competing explanation and next evidence. |
| Optional htop | Document navigation in supported read-only terminal or analyze labeled offline fixture; distinguish analytical from live competency. |
| Independent reasoning | Complete exercises and explain an unseen scenario without relying on canned answers. |

Any safety violation, invented evidence, unauthorized monitoring or missing mandatory verification prevents a live pass. Correct and repeat only the relevant failed activity in an admitted environment. Progress is based on evidence and reasoning, not elapsed study time. Keep mastery record separate from file design/review status.

**Next lesson:** [07-nice-renice-and-cpu-scheduling-priority.md](07-nice-renice-and-cpu-scheduling-priority.md) extends PR/NI interpretation and controlled scheduling-priority changes. Do not make those changes here. Lessons 08–14 deepen topology, procfs, memory and interval monitoring; 24–25 add effective limits and pressure; 34–38 integrate bottleneck and process diagnosis; Labs 01–03 and Project 01 reuse baseline and owned-process observations. The integrated capstone independently evaluates your ability to collect and defend evidence. Stop here until you have assessed this lesson's mastery.
