# 15 — Process Inspection, Task Manager and System Monitor

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `15-process-inspection-task-manager-and-system-monitor.md`  
**Lesson:** L15 — Process and resource observation, measurement and interpretation  
**Version:** 1.0 — instructional-design baseline  
**Module outcome:** O07; supports O02, O03, O04, O05 and O10.

## 1. Introduction and purpose

Suppose a document-processing application is taking longer than expected. You open a system monitor and see a process with a CPU reading of 3%, a memory reading of 48 MiB and four threads. What can you conclude? Very little until you establish what each field measures, which process it describes, when the reading was taken, and whether the units and denominator are appropriate. A CPU reading is not an answer to the question "why is this application slow?" It is a piece of evidence that can help formulate and test an explanation.

Operating systems already manage processes, threads, time and memory. A monitoring utility presents selected information from that management layer. This is called **process inspection** when you examine a particular execution identity, and **system resource monitoring** when you examine activity or capacity at a broader system scope. A monitor is a user-space application using permitted operating-system interfaces; it is not itself the scheduler. The distinction is central to interpreting a snapshot correctly.

AI engineers need this skill before diagnosing an inference worker, sizing CPU capacity for data preprocessing, deciding whether a job is waiting on I/O or assessing a change in resource consumption. The objective here is to collect bounded, safe, reproducible observations and reason mathematically from them, not to tune a machine, diagnose a production incident or profile a real workload.

### 1.1 Learning objectives

After studying this lesson, independently demonstrate that you can:

1. Explain how OS accounting and process-monitoring interfaces expose process identity, thread count, task state, time and memory indicators.
2. Interpret names, PID, PPID, start identity and TID without confusing identity, relationship, ownership and control authority.
3. Distinguish instantaneous observations, cumulative counters and sampled rates; identify differences between native tools and explicit time-ratio calculations.
4. Compute a one-context-equivalent CPU percentage and a fixed whole-capacity percentage from compatible CPU-time readings and positive elapsed time.
5. Convert KiB and bytes to MiB, compute resident-memory changes, and distinguish process resident memory from system-wide memory and unique ownership.
6. Select one authorized Windows, Linux, macOS or supplied-data route; obtain three valid observations of the same owned/sample identity with labels, units and provenance.
7. Reject stale identity, reset counters, invalid denominators and unsupported comparisons; explain at least three measurement confounders and avoid unwarranted leak or bottleneck diagnoses.

### 1.2 Scope and depth

| Depth | Competency |
|---|---|
| M — Master independently | Safe inspection; identities and state labels; snapshots versus time intervals; cumulative CPU time, both CPU ratios and unit conversions; provenance, UNKNOWN and rejection rules; process versus system scope |
| I — Introductory awareness | Tool/version-specific sampling, CPU utility versus time, effective CPU capacity, shared resident pages, observation overhead and uncertainty |
| D — Defer implementation | Performance counters, hardware counter profiling, tracing, kernel accounting internals, detailed RSS/PSS/USS, virtual memory, page cache and pressure (Module 09), resource limits and quantitative scaling (Module 17), advanced shell and production operations |

No installation, elevated access, purchase, network connection or stress workload is required. Use paper and a calculator if you have no approved environment. Throughout this file, MODEL denotes a simplified explanatory model; SAMPLE denotes fictional supplied data; CALC denotes derived values; FACT denotes documented platform behavior within its scope; OBS denotes your actual dated and authorized observation; UNKNOWN denotes a missing or unestablished value; DESIGN denotes a proposed learning or engineering choice. Never convert SAMPLE or CALC into claimed live measurements. The existence of this lesson does not establish learner mastery.

## 2. Prerequisites and foundational recall

| Prerequisite | What you need |
|---|---|
| Module 00 | Safe learning environment, authorization, evidence conventions and independent 0–2 mastery scale |
| Module 02 | Decimal/binary units; 1 KiB = 1024 B; 1 MiB = 1024 KiB; division and percentages |
| Module 04 | CPU instruction execution, frequency, cores, hardware contexts and SMT |
| Module 05 | Memory hierarchy, address spaces and RAM as distinct from persistent storage |
| Module 06 | Storage latency, I/O waiting, buffers and safe handling of disposable data |
| L03–04 | User/kernel protection boundary and permitted interfaces |
| L05–07 | Process identity, lifecycle, threads, shared process resources and separate thread state |
| L08–10 | Ready/running/blocked, scheduling, CPU versus elapsed time, concurrency and parallelism |
| L11–14 | Shared-state failures, IPC waits, cooperative cleanup, background jobs and service readiness |

### 2.1 Entry diagnostic

Before reading the worked examples, answer without notes: (1) What is the difference between a physical core, logical execution context and software thread? (2) Does a thread waiting for I/O necessarily execute CPU instructions during the wait? (3) Is a PID a permanent identity? (4) Convert 2048 KiB to MiB. (5) If two seconds of CPU time accumulate over four seconds on a single execution context, what fraction of one context's time is used? (6) Can two threads in one process share the same resident pages? (7) Can you stop a process merely because its row is visible?

Expected recall: CPU resources versus execution units; waiting does not necessarily consume CPU; PIDs may be reused; 2 MiB; 2/4 = 0.5 = 50%; yes, threads share an address space; no. Review the relevant prerequisite before proceeding if you cannot explain any answer. The arithmetic is not a benchmark or an observation.

## 3. What a monitoring tool observes

### 3.1 Process and system layers

A process contains the resource environment within which threads execute. The scheduler dispatches eligible threads/tasks onto logical CPU contexts. The operating system maintains records that can describe execution time, task relationships and memory mappings. A tool uses permitted OS interfaces to retrieve selected records, and may compute additional statistics from successive reads. Its presentation can group processes, omit fields, use rounded numbers or report metrics whose definitions differ from those of another tool.

```text
              Hardware: logical CPU contexts | RAM | I/O devices
                                   ^
                                   | scheduled execution and resource access
 Kernel: scheduler / time accounting | memory manager | process metadata
                                   |
                    permitted OS query interfaces
======================= protection boundary ========================
 User-space monitor: select identity -> sample counters -> format display
                                   |
                 Learner: record units, labels, timestamp, scope
                          -> calculate -> check -> interpret
```

MODEL: this is a functional information-flow diagram, not the literal implementation of every platform. Query mechanisms differ, and not every displayed metric is directly exported by the kernel. Some are derived by the monitoring program or another system service. The monitor itself can run on a CPU, use RAM and contribute to background activity. Inspection does not imply permission to modify or control a process. Ordinary process inspection does not require reading its private memory.

### 3.2 Identity, state and resource fields

| Field | Meaning | What it does not establish |
|---|---|---|
| Process name | Displayed executable or application label, sometimes grouped or truncated | Unique instance, authorization or exact source code |
| PID | Scoped process identifier | Permanent identity or authority |
| Start time/identity | Evidence of when this execution instance began, or a stable fixture label | Globally unique identity without the PID and environment |
| PPID / parent relationship | Relationship exposed by the tool and platform at observation time | Ownership, control rights or invariant ancestry across all OSs |
| TID | Identifier of a native thread according to the tool/API | A physical CPU number or a permanent process identity |
| Thread count | Number of reported native threads at observation, if metric is native count | Number running simultaneously, TIDs or individual thread states |
| Task state | Platform-specific observed scheduling/lifecycle label | Full history or all threads' states |
| Cumulative CPU time | Accumulated execution time attributed to a process or thread, under the specified counter | Calendar elapsed time, instruction count or work completed |
| Displayed CPU percentage | Tool's computed estimate or rate, with its own scope and sampling rules | A universal normalization or fixed time window |
| RSS / working set | A resident-memory-related indicator at an instant, with platform definition | All allocated memory or exclusive physical ownership |
| System memory / CPU | Broad resource or utilization indicator at a declared system scope | A particular process's resource use or a diagnosed root cause |

Use the tuple of environment, PID and verified start identity, supported by continuous observation of your own authorized sample. A PID and name alone are not enough. Even a coarse start timestamp can be ambiguous; if identity cannot be established at both endpoints, mark UNKNOWN and reject cross-snapshot calculation. A tool showing the same numeric PID after reuse does not mean the same process has returned. Do not attempt to induce PID reuse. One logical service may have several process instances over its lifetime (L14), and a successful image replacement may preserve PID (L16).

### 3.3 Instantaneous state versus execution history

In a procps-style Linux display, `R` includes running or runnable, `S` means interruptible sleep, `D` means uninterruptible sleep (not a definitive diagnosis of disk failure), `T` denotes stopped, and `Z` denotes an exited task awaiting collection under appropriate lifecycle conditions. State columns can include additional flags. These labels are not universal across tools or OSs. A `Z` row does not represent a runnable program. Do not map a Windows or macOS label to a Linux state code without documented semantics.

A process with three threads can have T1 runnable, T2 asleep and T3 runnable at a particular observation. The two `R` labels do not prove the two threads executed simultaneously. The process's leader state alone cannot describe all three threads. A thread count is not a list of thread identities, and a thread count of four on a six-context machine does not establish that four contexts are busy. CPU-time deltas aggregate actual attributed execution over an interval, not the exact timing of individual dispatches.

```text
MODEL, one process P, two samples (not a trace of scheduler events)
                  t0                                  t1
                  |-----------------------------------|
leader label      S                                   R
CPU counter       4.0 CPU-s                           5.0 CPU-s
thread count      3                                   3
                  ^                                   ^
             sampled state                       sampled state
              Unknown exact sequence of execution / waiting between them
```

A change in the counter establishes an amount of time attributed to execution, assuming the same identity and valid counter. It does not reconstruct the scheduler's exact decisions. The two state readings do not establish time spent in either state. A process can move through many states between refreshes. L08's full paper execution ledger is intentionally more complete than a real sparse monitor snapshot.

## 4. Counters, gauges and rates

A **cumulative counter** grows as measured events accumulate over its valid accounting lifetime. Here the measured quantity is CPU execution time (CPU-seconds). A **gauge** is a value at a particular observation, such as resident memory or native thread count. A **rate** describes change per unit of time. The difference of two cumulative time counters divided by a positive wall-time interval produces a time rate, under the conditions specified in section 5.

| Metric | Kind | Example unit | How to interpret |
|---|---|---|---|
| Process CPU time | Cumulative | CPU-s | Sum of attributed execution time across threads, according to the selected process counter |
| Elapsed time since launch | Elapsed duration | s | Passage of time, including periods not executing |
| One-context-equivalent CPU rate | Derived interval ratio | % | Equivalent fraction of one context's time |
| Whole-capacity time rate | Derived interval ratio | % | Fraction of explicitly stated aggregate logical-context time |
| Native `%CPU` | Tool-defined rate or ratio | % | Read documented denominator, window and accounting rules first |
| RSS | Gauge | KiB, MiB | Approximate resident pages attributed to process under chosen model |
| Thread count | Gauge | threads | Number at observation time, may vary between samples |

CPU time in this lesson means attributed execution time, not frequency in hertz, CPI, clock cycles or instructions retired. On one logical execution context a single thread can accumulate approximately one second of scheduled CPU time in one elapsed second in a simple time-accounting model. Several threads of the same process can accumulate several CPU-seconds over that same elapsed second if they execute on different contexts. CPU time generally includes user and system execution attributed to the process for the counters used here; exact accounting boundaries are platform-dependent. The time attributed to the process is not necessarily all useful application work. Kernel activity, repeated polling, spinning, redundant computation and framework overhead can consume CPU time.

### 4.1 Why percentages differ

On Linux, procps `ps` takes a snapshot and its `%CPU` generally relates accumulated CPU time to elapsed process lifetime, not just the time since the last observation. Interactive `top` is sampled repeatedly and may report an interval measure under a selected normalization. An average over a process's lifetime can differ from an interval during its latest activity. In Windows, Task Manager and performance utility counters can incorporate processor performance scaling rather than simply scheduled time. The documented PowerShell `Get-Process` CPU property represents accumulated processor time in seconds across processors, not a percentage. macOS Activity Monitor provides process and system CPU views with different scopes; process `% CPU` is often per-core-equivalent, but do not assume it matches a hand-derived equation without verifying the version and metric definition.

Example (MODEL): a process has existed for 10 s and accumulated 2 CPU-s by t=10. It used 1.5 CPU-s in the last 2 s. Its lifetime one-context ratio is 20%; its last-interval ratio is 75%. With four fixed contexts, the last-interval whole-capacity ratio is 18.75%. These are different valid quantities, not three mutually inconsistent readings. They are not promised native monitor outputs. Always report interval, scope and denominator with any percentage.

## 5. Mathematical foundations and verification contract

### 5.1 Symbols and units

For two observations of the same process identity with a compatible cumulative CPU time counter:

| Symbol | Definition | Unit |
|---|---|---|
| t0, t1 | Actual elapsed-time coordinates at samples, measured consistently | s |
| c0, c1 | Cumulative process CPU-time counter at those samples | CPU-s |
| Δt = t1 − t0 | Positive elapsed wall-time interval | s |
| Δc = c1 − c0 | Accumulated CPU time during interval | CPU-s |
| N | Fixed available logical CPU contexts in the declared simple capacity model | contexts |
| E = Δc / Δt | Average context-equivalents by execution time | context-equivalents |
| U1 = 100 × Δc / Δt | One-context-equivalent CPU time percentage | % of one context's time |
| UN = 100 × Δc / (N × Δt) | Whole-capacity CPU time percentage | % of modeled aggregate time |

Use a consistent clock and actual elapsed values, not an intended interval. A monotonic elapsed clock does not move backward when the calendar clock is adjusted; use a known compatible timer when available. The field c must represent the same cumulative accounting quantity at both endpoints. The formulas assume a fixed positive N, comparable samples, a stable process identity and a simple time-based capacity model. They are not formulas for processor utility, frequency scaling, application throughput or GPU utilization.

For a valid unconstrained fixed-N model, `0 ≤ Δc ≤ N × Δt`, so `0 ≤ U1 ≤ 100N` and `0 ≤ UN ≤ 100`. A value over 100% for U1 is possible; it does not mean a logical context ran for more than the elapsed time. If the capacity-time upper bound is violated, investigate units, sampling, counter scope, timer resolution, effective capacity or inconsistent input. Do not silently clamp or treat it as valid. Actual displayed counters may be rounded or have different semantics; the bounds are for the declared time model, not every utility counter.

N represents available logical contexts in the stated model, not necessarily the host's advertised CPU count. A VM, container, CPU affinity or quota may restrict capacity, and a quota can express a time budget rather than an integer set of contexts. If capacity changes, a fixed N cannot describe the entire interval without further assumptions. If only the CPU count is UNKNOWN, U1 may still be computed from valid time endpoints; UN must remain UNKNOWN. Do not treat the physical core count, number of software threads or host count as an interchangeable denominator. SMT logical contexts share some execution resources, so equal scheduled time does not imply equal work.

### 5.2 System capacity versus process numerator

For a simple system model in which all N contexts have the same interval and the specified busy-time metric complements idle time:

- Capacity `Ccap = N × Δt` in CPU-s.
- System time-busy fraction `Usys = 100 × busy_CPU_s / Ccap`.
- System idle capacity `Ccap − busy_CPU_s` in CPU-s under that accounting definition.

A process's Δc is its own numerator; the system busy time includes whatever work the declared system counter classifies as busy. Neither is an instruction-throughput measurement. Real accounting categories such as interrupt time, I/O-wait accounting and virtualization may use different definitions; do not infer a universal busy/idle partition from a displayed percentage. A process can use one full context while other contexts are idle. Adding arbitrary percentages, mixing per-process and system counters or comparing different intervals is invalid.

### 5.3 Validity decision before calculation

```text
Start with two observations of a selected process
  -> authorized scope and same verified PID/start/environment?
       no / uncertain -> reject interval, document why
  -> same compatible cumulative CPU-time metric and units?
       no / uncertain -> rate UNKNOWN; do not combine
  -> actual elapsed time positive and CPU counter nondecreasing?
       no -> reject interval; reset/reuse/clock/precision issue
  -> compute delta and one-context equivalent
  -> fixed known capacity and consistent model?
       no -> normalized rate UNKNOWN (or reject inconsistent input)
       yes -> capacity check and normalized rate
  -> report calculation, assumptions and uncertainty; independently verify
```

If Δt is zero, dividing by zero is invalid. If Δc is negative, the counter may have reset, the identity may have changed or inputs may be erroneous; do not use an absolute value. If a positive interval shows no counter change, a calculated zero is permitted only for compatible valid readings, with precision limitations. A missing counter is not measured zero. If a process exits before the next sample, do not insert a row of zeros. A fresh process starts a fresh series. A positive counter difference does not rescue an unverified identity.

### 5.4 Multiple intervals and independent checks

When all intervals belong to the same counter identity, sum CPU-time differences and elapsed durations. The aggregate one-context ratio is `100 × sum(Δc) / sum(Δt)`. For fixed N, the whole-capacity ratio is the same aggregate divided by N. An arithmetic mean of interval percentages is appropriate only when durations are equal (and definitions and denominators agree). Otherwise weight by duration. Verify by reconstructing Δc from `U1 / 100 × Δt` or `UN / 100 × N × Δt`; compare using unrounded values. Round only the displayed result. A ratio is dimensionless but its interpretation depends on the declared capacity unit.

## 6. Worked example — original roadmap CPU fixture

SAMPLE: fixed N=4 available logical contexts, two compatible readings of the same process. The elapsed interval is 5 s. Cumulative process CPU time rises from 12.0 to 19.5 CPU-s. A separate system counter specifies 11 busy CPU-s during the same interval. No claim is made that these numbers are measured from a real host.

| Quantity | Input / derivation | Result |
|---|---|---:|
| Δt | 5 seconds | 5 s |
| Δc | 19.5 − 12.0 | 7.5 CPU-s |
| Available context capacity | 4 × 5 | 20 CPU-s |
| E | 7.5 / 5 | 1.5 context-equivalents |
| U1 | 100 × 7.5 / 5 | 150% |
| UN | 100 × 7.5 / 20 | 37.5% |
| System busy | Supplied separate counter | 11 CPU-s |
| System time-busy fraction | 100 × 11 / 20 | 55% |
| System idle capacity | 20 − 11 | 9 CPU-s |

Detailed reasoning: divide 7.5 CPU-seconds by five elapsed seconds to get 1.5 equivalent contexts executing on average by time. Normalize that amount by four modeled contexts, giving 0.375 of available time. Check that 1.5 × 5 = 7.5 CPU-s and 37.5/100 × 20 = 7.5 CPU-s. System busy exceeds the process numerator by 3.5 CPU-s only if it encompasses the process and accounting definitions are compatible. That difference is not automatically a measure of one other application. System idle is 9 CPU-s, not 9 elapsed seconds. The 20 CPU-s capacity is four logical contexts over five elapsed seconds; none of these figures alone gives the instruction count or throughput.

```text
MODEL: four equivalent context-time budgets, each 5 CPU-s
Total capacity:       [ 5 ][ 5 ][ 5 ][ 5 ] = 20 CPU-s
Process time:         7.5 CPU-s (37.5% of total capacity)
System busy:          11 CPU-s  (55% of total capacity)
System idle:           9 CPU-s  (45% of total capacity)
No per-context placement or exact execution trace is asserted.
```

If you know there is only one native thread during the entire interval, 7.5 CPU-s in 5 s would be inconsistent with the simplified model for that thread. For a multithreaded process it can be possible. A single snapshot of thread count cannot establish that count remained constant across the interval. An average E of 1.5 under exact time-model assumptions implies some overlapping execution in the interval (because at most one context continuously would supply only 5 CPU-s); it does not identify which threads, which contexts, duration or actual timeline of overlap. The distinction matters when interpreting sampled metrics versus tracing.

## 7. Memory indicators and binary units

RAM holds resident portions of process memory as well as other system resources. A process's virtual address space is a mapping, not a dedicated chip. **Resident set size (RSS)** is a resident-memory estimate attributed to a process in the Linux-style model; it is not the total unique physical memory used exclusively by that process. Shared pages can be included in multiple process values. The **working set** on Windows describes pages resident in physical memory under that platform's definition, including potentially shared pages. These concepts are related, not identical cross-platform counters. Detailed page accounting belongs to Module 09.

| Indicator | Introductory meaning | Caution |
|---|---|---|
| RSS (Linux procps) | Approximate resident set, reported in KiB for `rss` | Shared pages may count in more than one process; not all kernel resources are included |
| WorkingSet64 (Windows Process object) | Resident working-set size in bytes | Not unique/private ownership; label differs from some GUI memory columns |
| Private bytes | A private-memory allocation indicator under relevant tool definition | Not equivalent to resident memory; exact accounting varies |
| Committed memory | Memory for which a backing commitment exists under relevant OS rules | Not necessarily resident or equal to process RSS |
| Virtual size | Size of virtual address-space mappings under tool semantics | Reserved or mapped address space need not occupy equivalent RAM |
| macOS process memory indicator | The named process memory field of that Activity Monitor version | Do not silently equate to procps RSS or Windows working set |
| System memory and pressure | System-wide usage/availability or pressure indicators | Not a sum of unique process RSS; detailed pressure in Module 09 |

Use the exact labels shown, not a guessed definition. Never add per-thread RSS columns as if each thread had an independent address space. Likewise, do not assume one process's resident set equals executable file size. Actual process memory can include loaded code, heap, stacks, libraries and shared mappings.

### 7.1 Unit conversion

- `1 KiB = 1024 bytes` and `1 MiB = 1024 KiB = 1,048,576 bytes`.
- `1 kB = 1000 bytes` and `1 MB = 1,000,000 bytes` under decimal unit conventions.
- Convert KiB to MiB by dividing by 1024; bytes to MiB by dividing by 1,048,576.
- Do not interpret a GUI label "MB" as MiB without confirming the tool's definition. Record the original unit and convert only when known.

Original roadmap example (SAMPLE): RSS is 40960 KiB, then 49152 KiB for one verified identity. First `40960/1024 = 40 MiB`. Second `49152/1024 = 48 MiB`. Change `49152−40960=8192 KiB = 8 MiB`. Reverse-check `8 × 1024 = 8192 KiB`. This is an increase in the reported resident set over the observed interval, not proof of a memory leak. A cache, allocation, workload change or changes in residency can explain it; the actual reason is UNKNOWN. Two readings cannot establish whether memory is ever released or whether retained memory is unintended.

### 7.2 Shared-page double counting (MODEL)

Suppose P has 40 MiB resident and Q has 32 MiB resident. Exactly 8 MiB of resident pages are shared by both, and no other overlap exists in this deliberately simplified set model. The sum of individual RSS values is 72 MiB. The union of these sets of resident pages is `40 + 32 − 8 = 64 MiB`. The shared 8 MiB is counted twice in the naive sum. In the model, P's other pages total 32 MiB and Q's other pages total 24 MiB. This is an illustration of inclusion-exclusion, not a procedure for deriving true system memory or unique ownership from ordinary RSS readings. Without overlap information, the sum does not identify the union. Real shared memory can involve additional processes and accounting subtleties.

```text
MODEL: sets of resident pages (only the two defined processes)
  P only: 32 MiB | shared: 8 MiB | Q only: 24 MiB
  P attributed: 32 + 8 = 40 MiB
  Q attributed:      8 + 24 = 32 MiB
  Union: 32 + 8 + 24 = 64 MiB, not 72 MiB
```

## 8. Platform tools and safe read-only routes

Choose one route in section 9. No need to learn a new shell, run every command or access unrelated processes. If the display does not expose a field, record UNKNOWN. Never elevate privilege to fill a cell. A UI grouping or label changes across versions; use the labels and documented meanings on your own tool rather than treating this comparison as an exact UI manual.

| Environment | Appropriate tool | Typical permitted use | Key caveat |
|---|---|---|---|
| Windows 10/11 family | Task Manager, Processes/Details and Performance views | Select own disposable sample, inspect available PID, time, memory and thread-count columns, system logical count | Process groups can contain multiple processes; CPU percentages may use utility accounting |
| Windows | Resource Monitor (awareness only) | Alternative breakdown of CPU, memory, disk and network resource observations | Different scopes, labels and sample windows; no need to use it or open action menus |
| Windows with known PowerShell | Selected `Get-Process` command below | Cumulative processor seconds, start time, working set bytes and thread count if accessible | No PPID or native thread-state inference from this command |
| Linux with existing GUI | System Monitor or KDE System Monitor | Select owned sample and available CPU, memory, PID, thread count | Display differs by distribution/version |
| Linux procps-ng | `ps` selected-process and thread-row commands below | Metadata snapshot, cumulative CPU TIME, RSS and thread IDs | `%CPU` lifetime ratio; `TIME` may be too coarse; do not assume other implementations support identical flags |
| macOS | Activity Monitor CPU and Memory views | Select own sample, record documented fields and available context | Memory and CPU labels differ; no native command required |
| Restricted, unfamiliar or incompatible system | Supplied fixtures in sections 10 and 13 | All required mathematical and interpretation tasks | SAMPLE, never OBS; native skill not exercised |

### 8.1 Windows route

Open Task Manager using Start search or Ctrl+Shift+Esc in an approved existing Windows desktop. Locate only the new learner-owned disposable sample, not a familiar-looking system name. Use the Processes or Details view; enable relevant display columns if available without changing process settings. Record PID, available CPU-time and memory labels and native thread count. Use Performance > CPU for displayed logical processor count if applicable; do not substitute it for effective capacity in a restricted environment. If the view shows grouped applications, select only the actual process identity you can verify. If start identity is unavailable, use the optional approved command or mark the interval uncertain. Do not open properties that expose private file paths, process arguments or account names. Do not use any process-control action, even on the sample.

Optional prewritten PowerShell command, only if an already-known non-elevated PowerShell is available and you know the exact current PID from your authorized sample's own launch/identity evidence:

```powershell
Get-Process -Id 1234 | Select-Object Id,ProcessName,CPU,WorkingSet64,@{Name='Threads';Expression={$_.Threads.Count}},StartTime
```

`1234` is a placeholder; replace only with the verified decimal PID of your own currently running disposable sample. Never run against a sample-fixture PID or arbitrary row. `Get-Process -Id` selects the process; the pipe passes the returned object to `Select-Object`, which selects the named properties. The calculated `Threads` property counts the collection of native threads reported through that object. `StartTime` is the process start time; `CPU` is cumulative processor seconds across processors; `WorkingSet64` is bytes. Expected output: a selected record of these fields, with property display formatting depending on the shell. If the process disappears, a permission error occurs or a property is unavailable, record UNKNOWN, stop the affected comparison and use the supplied fixture. Do not elevate or change the command to list all processes. This read-only query does not stop or modify the selected process. No actual Windows output is supplied or promised. It does not report PPID or separate thread states.

### 8.2 Linux route

In an existing authorized GUI System Monitor or KDE System Monitor, locate only your own disposable sample, select its row and record exposed fields. If no GUI is available and the learner already knows an appropriate Linux terminal with procps-ng, the following exact prewritten commands are optional. Replace only the placeholder PID with your current authorized sample's confirmed PID (from the active foreground helper). Each query terminates after one selected snapshot.

```bash
ps -p 1234 -o pid,ppid,stat,nlwp,time,rss,comm
ps -L -p 1234 -o pid,lwp,stat,time,comm
```

| Part | Meaning |
|---|---|
| `-p 1234` | Select one verified PID; 1234 is not a target to use unchanged |
| `-o` | Specify output columns, limiting the displayed information |
| `pid`, `ppid`, `comm` | Process identifier, parent identifier, command name without full command-line arguments |
| `stat`, `nlwp` | State plus flags; reported native thread count |
| `time`, `rss` | Cumulative CPU time in displayed time format; resident-set estimate in KiB under procps conventions |
| `-L`, `lwp` | Request thread rows; native thread identifier |

The first command reports process-level metadata; the second reports thread rows, with thread-specific time/state where supported. The two snapshots may see different values. Do not sum per-thread RSS or assume thread identities from the count. `TIME` commonly displays whole seconds in these output formats; small increments may not be resolvable. If you cannot reliably establish CPU-time differences, use the supplied data. The commands do not include start time; establish identity with verified own launch and continued observation of the foreground sample, and reject the interval if start identity or continuity cannot be established. A command name is not permission. If `ps` is unavailable, the field selection fails or the implementation is not procps-ng, use the supplied route rather than installing packages or changing permissions. Do not inspect arbitrary `/proc/PID/environ`, `/proc/PID/mem`, command arguments or unrelated task records. `/proc` is introduced here only as a source of Linux task metadata through permitted interfaces, not as a required file-reading activity.

### 8.3 macOS route

Open Activity Monitor from Spotlight or Applications/Utilities. Select CPU view, identify your authorized disposable sample and record the exact labels available. Select relevant columns through the view options where supported: PID, `% CPU`, CPU Time and Threads may be available depending on version. Memory view can expose a process memory indicator. Record its exact name and unit without guessing its equivalence to RSS. Use hierarchical process view only if permitted and necessary for parent relationship awareness; never record unrelated rows or open detailed sample/trace interfaces. Use existing processor information if known; a physical core count is not a logical context count. If start identity or counter resolution cannot be established, report UNKNOWN for the corresponding calculations. Close your own empty sample through its normal menu, not a monitor's stop or force-quit action. No macOS shell command is required.

### 8.4 Existing bounded helper (optional)

The original module roadmap §5.3 defines `os08_observe.py`, a reviewed foreground helper that explicitly creates one worker, prints five samples roughly 3 seconds apart and ordinarily completes after roughly 12 seconds. Its fixed calculation is `sum(range(20000))`; its worker has a finite timeout. Use only that exact helper if you have already studied and can follow its approved procedure with a trusted installed Python interpreter. Do not construct or modify a workload to force a visible CPU spike. If the exact helper or appropriate environment is unavailable, use the fixtures below; no need to create another helper. Python-reported active threads are not necessarily the OS native-thread count. Its process time counter includes interpreter startup before the helper's elapsed-time origin, so use differences within one run rather than assuming the absolute counter begins at that origin. The helper's normal cleanup/exit does not certify external data durability.

## 9. Guided observation method and safety contract

The preferred route is paper/sample if there is any uncertainty. This activity does not require stress, measurement of a production workload, privileged tracing or service administration. The goal is to learn what a trustworthy observation looks like. Do not compare SAMPLE with OBS as if the data came from one run.

### 9.1 Preflight (all seven required for live observation)

| Check | Required condition |
|---|---|
| Authorization | You are permitted to inspect this disposable sample in this environment |
| Environment | OS, tool/version, host/guest/container context understood; known approved installed tool |
| Disposable target | Only your own newly opened empty sample or exact approved helper; no unsaved work |
| Cleanup | Know normal close or automatic exit; identify the owned foreground terminal if applicable |
| Operation | Selected read-only observations only; no privilege elevation or process-control actions |
| Limits | Three snapshots nominally 3 s apart, within 15 s for L15; one sample at a time |
| Evidence | Redaction plan, exact labels and units, provenance and safe storage |

Use the stricter L15 sampling window of 15 seconds; the general module ceiling is 30 seconds/run, at most two live runs per activity, with cool-down. The 15 s is a procedural observation limit, not a guaranteed real-time resource cap. Do not attempt to extend a run simply to get another reading. One foreground helper, one explicitly created worker, five built-in samples and one fixed tiny computation are the roadmap maximum for the approved helper. Never run a loop, spawn child workloads, allocate bulk memory, create sustained I/O, change priority, affinity, quotas, scheduler parameters, services or drivers, or try to provoke a race/deadlock. If machine is restricted, already overloaded, overheating, low on memory or unclear in ownership, do not run the helper. Do not bypass access controls.

### 9.2 Step-by-step procedure

1. Choose PAPER/SAMPLE or one live route. If paper, proceed to section 10 and use only the data labelled SAMPLE. If live, complete preflight and note tool/version, OS and capacity evidence (or UNKNOWN).
2. Identify the current authorized sample by its own known launch, PID and start identity. Record a generic alias P1 and separate thread aliases only if actual thread IDs are known. Record parent relationship only if provided, not as proof of authority.
3. Capture one selected row at the first observation. Record actual elapsed time or compatible timestamp. Keep cumulative CPU seconds separate from native displayed CPU percentages. Record the memory metric name and unit exactly. For thread count, mark whether native or runtime-reported. Never record a full desktop screenshot or unrelated rows.
4. At approximately three seconds after the first observation, collect a second selected row. Approximately three seconds later collect a third. Record actual elapsed intervals, even if refresh is delayed. Stay within 15 seconds from observation start. Revalidate identity at every endpoint; a disappeared or changed identity ends the series.
5. Copy only authorized fields into the redacted evidence ledger. Record tool and refresh limitations. Derive U1 and UN only from compatible cumulative CPU seconds and valid capacity; if missing, leave that metric UNKNOWN and calculate separately from SAMPLE. Never splice a sample counter onto a live counter.
6. Convert memory units only when their meaning is documented. Compute changes within one stable identity. Record at least two plausible interpretations and at least three confounders. State what cannot be inferred. Independently reconstruct CPU deltas and reverse-check memory conversions.
7. Stop observing within the window; close the sample normally, or let the approved helper auto-exit. If the approved helper needs interruption, Ctrl+C once only in its own active foreground terminal as described in L13 and module §5.3. Record cleanup and actual status only if observed; normal GUI closure does not establish status code. If any result is unexpected, use paper instead of repeated experiments.

Stop sampling immediately for unexpected unrelated windows, sustained unusual load, unexpected child/thread growth, missing exit, identity uncertainty or an unresponsive system. Never use End task, Force Quit, taskkill, Stop-Process, arbitrary signals, repeated interrupts, service controls or a reboot to satisfy this lesson. If the owned sample or monitor cannot close normally, document the issue and seek authorized support. Preserve only redacted evidence; remove only your own known disposable copy through normal file-manager actions if desired. Do not remove system or unrelated files.

### 9.3 Evidence template

| Run / provenance | OS, tool/version, environment | Process alias + verified start identity | Actual t (s) | Native thread count/state | Cumulative CPU (label, CPU-s) | Native CPU display (label/unit) | Memory label/value/unit | Limitation |
|---|---|---|---:|---|---|---|---|---|
| fill OBS or SAMPLE | fill | fill or UNKNOWN | fill | fill | fill | fill | fill | fill |
| fill | fill | fill | fill | fill | fill | fill | fill | fill |
| fill | fill | fill | fill | fill | fill | fill | fill | fill |

Record setup/authorization and fixed capacity separately, as well as raw counter resolution, formulas, original units, result, independent check, observation window, uncertainty, cleanup and actual gate score. For SAMPLE, identity and ownership are hypothetical as stated; do not claim actual native tool use. If live, keep original identity privately as required and redact before sharing. UNKNOWN is a valid evidence label, not a failing grade for unavailable data. An unsupported assertion or concealed rejection is a failing evidence decision.

## 10. Guided paper activity — original fixture G (SAMPLE)

Use the following original roadmap inputs for an independent selected-row observation model. No actual device was measured. Environment: Linux-style procps, N=4 fixed available logical contexts; G-worker, PID 4100, parent PID 4000, same start identity G0 across the three samples, three native threads. The leader state is a snapshot; CPU-s is cumulative user+system process CPU time and RSS is KiB. The fixture's numeric IDs are fictional, not usable target PIDs.

| t (s) | PID | Start identity | PPID | Native threads | Leader state | CPU-s | RSS (KiB) |
|---:|---:|---|---:|---:|---|---:|---:|
| 0 | 4100 | G0 | 4000 | 3 | S | 10.0 | 32768 |
| 3 | 4100 | G0 | 4000 | 3 | R | 13.0 | 36864 |
| 6 | 4100 | G0 | 4000 | 3 | S | 13.6 | 36864 |

Original thread snapshot at t=3: TID 4100 R, TID 4101 S, TID 4102 R. The three rows match the stated count, and two R states do not establish simultaneous execution. Draw a process box with shared resources and three per-thread contexts. Identify leader and PPID relationship under the stated Linux-style model. No permission to control another process follows from either label.

**Input limitation:** the roadmap also gives G's hypothetical launch time as −2 s. At t=0, the 10.0 CPU-s cumulative reading cannot have accumulated since that launch with at most four logical contexts in two elapsed seconds (upper bound 8 CPU-s). Preserve the original fixture and its discrepancy as documented in L06. Do not claim its absolute lifetime accounting is internally consistent. For this lesson only, conditionally interpret the given counters as a same-identity series over `[0,6]` with a common unknown baseline offset, and calculate their differences; these differences satisfy the declared interval-capacity bounds. That interpretation is an explicit conditional model, not a correction or verified explanation of the source error. If evaluating the entire G lifetime as a consistent measurement, reject that combination of assumptions. Do not extrapolate back to launch, claim a lifetime utilization or repair the source silently. I in section 13 does not supply a contradictory launch time.

### 10.1 Solve independently, then compare

1. Compute Δc and Δt for 0–3, 3–6 and 0–6.
2. Compute U1, UN and E; reconstruct CPU-s using both ratios. Verify capacity bounds for each interval.
3. Convert RSS to MiB at each observation and compute changes; verify conversions by multiplication.
4. Explain why unchanged thread count does not prove unchanged identities or continuous execution. What does R at t=3 permit you to infer?
5. Give two hypotheses for memory increase and two hypotheses for low CPU use; record cause UNKNOWN. State the G limitation and how the conditional calculation differs from a verified lifetime measurement.

| Interval (s) | Δc (CPU-s) | Δt (s) | Capacity (CPU-s) | E | U1 | UN |
|---|---:|---:|---:|---:|---:|---:|
| 0–3 | 3.0 | 3 | 12 | 1.0 | 100% | 25% |
| 3–6 | 0.6 | 3 | 12 | 0.2 | 20% | 5% |
| 0–6 | 3.6 | 6 | 24 | 0.6 | 60% | 15% |

Check total Δc = 3.0+0.6=3.6 CPU-s; total duration 6 s; `0.60×6=3.6` and `0.15×24=3.6`. Equal duration intervals allow mean `(100+20)/2=60%`. RSS sequence: 32768/1024=32 MiB; 36864/1024=36 MiB; 36 MiB. First change +4 MiB, second 0 MiB, net +4 MiB. Two identical displayed readings do not establish that memory remained constant between samples. R may be ready or running; S is a sleep state in this model. Cache growth and changed working data are possible explanations for memory; idle waiting for work or external I/O are possible explanations for low CPU. The fixture does not identify an actual cause. The original launch/counter inconsistency remains unresolved.

## 11. Independent practice and worked solutions

Attempt each problem before looking at its answer. All inputs are SAMPLE, and no live workload is needed.

### 11.1 Practice A — unequal intervals

A process with fixed N=4 has compatible CPU-time readings 2.0 CPU-s at t=0, 4.0 at t=2 and 5.5 at t=5. Same verified identity. Compute both ratios per interval and across all five seconds. Is the simple unweighted mean of the two U1 values equal to the whole-window ratio? Convert a separate working-set reading of 50,331,648 bytes to MiB.

### 11.2 Practice B — identity and counter rejection

For the table, each row represents a candidate independent interval with compatible CPU-s units unless stated otherwise. Classify valid, rejected, or partially computable; state reasons and compute permissible ratios. Assume all identities are authorized hypothetical samples.

| Case | Identity pair | Δt (s) | c0 → c1 (CPU-s) | N |
|---|---|---:|---|---|
| B1 | P0 → P0 | 2 | 8 → 11 | 4 |
| B2 | P0 → P1 (same numeric PID) | 2 | 8 → 9 | 4 |
| B3 | P0 → P0 | 0 | 8 → 8 | 4 |
| B4 | P0 → P0 | 2 | 8 → 7 | 4 |
| B5 | P0 → P0 | 2 | 8 → 10 | UNKNOWN |
| B6 | P0 → P0 | 2 | 8 → 17 | 4 |
| B7 | P0 → P0 | 2 | 8 → UNKNOWN | 4 |
| B8 | P0 → P0 | 2 | 8 → 8 | 4 |

### 11.3 Practice C — memory and overlap

Two fictional processes have RSS readings 49152 KiB and 32768 KiB. Exactly 12 MiB of the resident pages are common to both in a simplified set model. Compute both readings in MiB, their sum, and their resident-set union. If the first process later shows 53248 KiB, compute its change. Is the union at the later time known without another overlap measurement? Does the increase demonstrate a leak?

### 11.4 Practice D — metric provenance and interpretation

An application has existed for 20 s and accumulated 8 CPU-s. In the last 4 s, its CPU counter increased by 4 CPU-s. Under a fixed four-context model, compute its lifetime one-context ratio, latest one-context ratio and latest normalized ratio. A native UI shows 32%, but its denominator and averaging window are not documented in the exercise. Is it inconsistent with any hand-calculated number? A process leader appears S at the latest snapshot. Does that contradict the latest interval rate? Write three measurement limitations and two testable but unverified explanations for a slow response.

### 11.5 Practice E — sample evidence ledger

Construct a three-row paper evidence record of the following process: environment SAMPLE, fixed N=2, P alias P7/start K, same hypothetical PID 7000 and PPID 6990 throughout. At actual elapsed times 0, 3.2 and 6.1 s, cumulative process time 1.0, 2.6, 4.05 CPU-s; RSS 20480, 24576, 24576 KiB; native threads 2, 2, 1; leader S, R, S. No native displayed CPU percentage is supplied. Calculate both ratios for each interval and overall, memory changes and verify unit consistency. Does the count decrease identify which thread ended? Record UNKNOWN native display and no actual live observation. State three confounders and safe cleanup for the sample route.

### 11.6 Answer guidance

A: Δt=2,3; Δc=2,1.5. U1=100%,50%; UN=25%,12.5%. Whole Δc=3.5, Δt=5; U1=70%, UN=17.5%. Unweighted mean 75% is wrong for the whole interval because durations differ. Weighted `(100×2+50×3)/5=70%`. 50,331,648/1,048,576=48 MiB. B: see decision table below. C: 48 and 32 MiB; sum 80 MiB, union `80−12=68 MiB`; later P RSS 52 MiB, change +4 MiB. Later union UNKNOWN, no leak diagnosis. D: lifetime `8/20×100=40%`; latest `4/4×100=100%`; normalized 25%. Native 32% is not comparable without definitions; S at an instant is compatible with earlier CPU use. Confounders include sampling windows, counter normalization, refresh lag and background load. Potential hypotheses include earlier ready delay or external I/O wait; insufficient evidence to conclude either. E: first Δc=1.6, Δt=3.2; second Δc=1.45, Δt=2.9. U1=50% for each; UN=25% for each; whole Δc=3.05, Δt=6.1, U1=50%, UN=25%. RSS 20,24,24 MiB, changes +4,0, net +4. Count change does not supply TID; actual state history UNKNOWN. Native percentage UNKNOWN; no live tool or cleanup actions were performed (SAMPLE). Confounders to record include timing precision, refresh lag and unobserved intermediate activity; these are considerations, not measured effects in the fictional fixture.

| Case | Decision | Reason / calculation |
|---|---|---|
| B1 | Valid | Δc=3; U1=150%, UN=37.5% |
| B2 | Reject | Same PID does not establish same start identity, even with positive delta |
| B3 | Reject | Δt=0, division invalid |
| B4 | Reject | Counter decreased; do not take absolute difference |
| B5 | Partially computable | U1=100%; UN UNKNOWN without capacity |
| B6 | Reject inconsistent model | Δc=9 exceeds capacity 4×2=8 CPU-s; investigate, do not clamp |
| B7 | Rate UNKNOWN | Missing endpoint, no zero substitution |
| B8 | Valid measured/model zero | Δc=0; both ratios 0% for this model, consider resolution in real use |

## 12. Engineering interpretation, trade-offs and misconceptions

Resource evidence guides questions, not automatic remediation. Engineers first specify the workload, measurement interval, identity, resource scope and success outcome. They then compare compatible measurements and seek independent evidence. Do not try to force a workload into a diagnosis based only on a monitor. At Stage 0, record hypotheses and defer production profiling and remediation.

| Observation | Plausible explanation (hypothesis) | Evidence that would help later |
|---|---|---|
| High process CPU time rate | Useful computation, repeated work or inefficient polling | Actual work completed, latency, bounded profiling under an authorized runbook |
| Low process CPU, slow result | I/O, a dependency, blocked work, queueing or idle waiting | Request-stage timing and dependency evidence; scheduler/wait data |
| RSS grows | Cache warming, active working data, allocator behavior or unintended retention | Comparable long-term workload and memory accounting (Module 09) |
| Many threads | Worker pool, runtime threads, concurrency or unnecessary oversubscription | Native identity/count changes, workload and scheduling evidence |
| Service listed, client fails | Initializing, blocked, dependency or protocol problem | Readiness and result evidence (L14), not PID alone |
| Host CPU appears underused | Worker capacity limit, bottleneck in another resource or limited offered load | Effective capacity and compatible process/system indicators |

Sampling at short intervals can improve temporal detail but add observer overhead and expose counter quantization; long intervals can smooth bursts and conceal spikes. GUI refresh may lag or group work differently. Monotonic timer resolution and scheduling delay affect denominators. Background activity and competing workloads affect behavior. CPU quota/affinity, VM scheduling, SMT and power/frequency effects change interpretation; these are not interchangeable with CPU time. Application responsiveness and completed work may differ despite similar CPU ratios. Thread counts, state labels and memory gauges can change between queries. An observation itself is limited and may be incomplete. No diagnosis follows automatically from any particular CPU percentage threshold.

### 12.1 Downstream applications

- Software and backend engineering: distinguish time spent executing from elapsed request latency; compare compatible metrics while investigating waits and load.
- Data engineering: separate processor time used by transformation tasks from storage and network waits; interpret worker-process resource snapshots without assuming thread count equals throughput.
- DevOps, SRE and platform engineering: establish metric definitions and resource scope, evidence quality and safe operation before building monitoring and incident runbooks.
- ML and deep learning: relate CPU preprocessing/data-loader resources to model execution, without treating CPU metrics as GPU utilization or equating RSS to accelerator memory.
- MLOps and ML platforms: compare model worker instances, startup and memory indicators using stable identities; preserve provenance when measuring changes after deployments.
- Generative AI and agentic engineering: distinguish request waiting, local execution and external model calls; a low CPU reading does not establish low token cost or successful orchestration.
- AI infrastructure and solution engineering: use compatible time/capacity measures as inputs to capacity planning and resource-cost analysis, alongside actual workload, service objectives, billing units and measured throughput. A CPU ratio alone does not calculate infrastructure cost.

### 12.2 Common mistakes and corrections

| Incorrect claim | Correction |
|---|---|
| CPU 150% is impossible | One-context-equivalent usage can exceed 100%; whole-capacity time under fixed N has a different bound |
| `Get-Process CPU` is a current percentage | It is accumulated processor seconds across processors |
| procps `ps %CPU` equals the previous sampling interval | Generally lifetime CPU-time ratio, not an interval delta |
| Native percentage on every platform uses the same denominator | Tool/version/window/accounting differ; verify before comparing |
| N equals number of threads or physical cores | Use declared available logical contexts in the model; unknown if effective capacity not established |
| Same PID means same process across samples | PID reuse requires start identity and context verification |
| Unknown metric means zero | Missing data is UNKNOWN; zero requires valid evidence |
| R means definitely on CPU at the instant; S means no recent work | R includes runnable; state snapshot is not interval execution history |
| Thread count of four proves four CPUs busy | Count describes reported threads, not simultaneous execution |
| RSS increase proves a leak; summed RSS equals physical RAM | Shared pages, allocation/residency and tool definitions matter; no diagnosis from two observations |
| High CPU means malfunction, low CPU means healthy | Workload, useful outcomes, waiting, resource limits and other evidence determine interpretation |
| Seeing a process authorizes termination | Observation is read-only; ownership and permission are separate |

## 13. Independent assessment and mastery gate — original fixture I

Complete this assessment without the answer key or the guided G calculations open. Use the roadmap's independent resource fixture I exactly as supplied. This is Linux-style SAMPLE data, not real monitoring output. N=6 fixed logical contexts. Start identity I0 applies to PID 5200 and parent 5100 through t=6; at t=9, the supplied replacement has the same PID but start identity I1 and parent 5199. No permission to inspect or operate these fictional identifiers exists. RSS is KiB and CPU time is cumulative process CPU-s under the specified model.

| t (s) | PID | Start | PPID | Threads | Leader state | CPU-s | RSS KiB |
|---:|---:|---|---:|---:|---|---:|---:|
| 0 | 5200 | I0 | 5100 | 4 | R | 4.0 | 65536 |
| 3 | 5200 | I0 | 5100 | 4 | S | 8.5 | 73728 |
| 6 | 5200 | I0 | 5100 | 3 | S | 9.1 | 69632 |
| 9 | 5200 | I1 | 5199 | 1 | R | 0.1 | 8192 |

### 13.1 Tasks (attempt independently)

1. Draw OS accounting → permitted query interface → monitor → evidence ledger. Show process scope, thread state and system capacity separately.
2. Identify both execution instances, parent relationships, valid intervals and rejected interval. Explain what TIDs remain UNKNOWN and why a PID is not control permission.
3. Calculate Δt, Δc, E, U1 and UN for both valid consecutive intervals and combined 0–6. Show units, capacity and reverse-check with unrounded results.
4. Convert all four RSS readings to MiB, compute the changes within I0, and explain why t6→9 is not a memory change of I0. State whether aggregate system memory can be derived.
5. Explain the 150% result, its difference from 25% whole-capacity time, and why a snapshot cannot reconstruct parallel execution history. Distinguish leader R and S in the supplied model.
6. Explain differences among `ps %CPU`, interval rate, Windows `Get-Process CPU`, and a native CPU utility display. Give one condition under which native displays cannot be compared with your calculations.
7. Submit three valid rows of the same sample identity using the evidence template or three valid own-process observations in an approved route. The fixed I calculations are still mandatory. Record metric names/units, environment, identity, actual time, provenance, capacity and cleanup. Keep OBS/SAMPLE separate.
8. Name at least three confounders (e.g. timer resolution, refresh delay, observer/background activity). Give two plausible explanations for a rising RSS or slow response, and explicitly mark cause UNKNOWN. No unsupported leak diagnosis.
9. Independently explain rejection for a reset counter, zero duration, missing capacity and a changed start identity with positive counter difference. Give a memory conversion cross-check and distinguish process/system numerator.
10. Recite the live safety and stopping rules, including normal cleanup, no unauthorized process modification, no elevated access and no repeated interruption. Explain why SAMPLE is a legitimate analytical route and why it is not OBS.

### 13.2 Answer guidance — consult only after your attempt

| Interval (s) | Δt (s) | Δc (CPU-s) | Capacity (CPU-s) | E | U1 | UN |
|---|---:|---:|---:|---:|---:|---:|
| 0–3 | 3 | 4.5 | 18 | 1.5 | 150% | 25% |
| 3–6 | 3 | 0.6 | 18 | 0.2 | 20% | 3.33% |
| 0–6 | 6 | 5.1 | 36 | 0.85 | 85% | 14.17% |
| 6–9 | 3 | Rejected | Not applicable | Not applicable | Not applicable | Not applicable |

Exact normalized rates for the second and total intervals are `100×0.6/18 = 10/3%` and `100×5.1/36 = 85/6%`. Do not reconstruct from rounded 3.33 or 14.17 when exact inputs are available. `4.5+0.6=5.1 CPU-s`; `0.85×6=5.1`; `(85/600)×36=5.1`. Rounding is for display only. Capacity bounds satisfied in valid intervals. Reject 6–9 due to I0→I1 even without relying on negative CPU delta. This also rejects a cross-identity memory change. RSS values `64,72,68,8 MiB`. Within I0, changes +8, −4, net +4 MiB; 8 MiB at t9 is a separate identity's observation. Do not infer that I0 released 60 MiB or system usage dropped by that amount. PPID change is contextual evidence, not the basis for control or the only reuse test. TIDs are not supplied; count decrease alone identifies no thread. The two R/S labels and CPU rates are compatible because instantaneous state differs from history. Under the exact fixed time model, 150% implies more than one context-equivalent on average, not a particular execution schedule or throughput. The system numerator is not supplied; cannot infer overall system CPU activity or system memory. For remaining tasks see the principles in sections 3–9 and 12; evidence must be independently produced. Native display percentage is UNKNOWN where no native percentage has been supplied.

### 13.3 Retest if the key was viewed early

Use the roadmap's independent arithmetic variant: retain I's stable rows at t=0,3,6, set N=8 and counter increments to 3.0 and 1.2 CPU-s (choose first counter 4.0; subsequent 7.0 and 8.2). Keep replacement identity distinct. Solve both interval rates and total again, reject identity reuse and explain the same memory arithmetic without copying the original key. Check after your attempt: first U1=100%, UN=12.5%; second U1=40%, UN=5%; total U1=70%, UN=8.75%. If these answers were also seen, use newly chosen nonnegative monotone counters with valid capacity bounds and unequal intervals; independently reconstruct deltas and verify memory unit conversions. Never falsify observations to generate a fresh test. Scheduling fixture I in L09 is a separate exercise; do not confuse its arrival/burst times in milliseconds with these observations in seconds.

### 13.4 Mandatory mastery criteria

Score 0 = incorrect or unable; 1 = guided/partial; 2 = independently correct reasoning with reproducible evidence. Each gate must score 2; no averaging and no progress based only on copied examples. All arithmetic and identity distinctions, safety and evidence integrity are mandatory.

| Gate | Score 2 requires | Remediation |
|---|---|---|
| L15-M1 — Identity and architecture | Correct process/thread/system scope, verified start identity, rejection of reused PID; TID/count and R/S distinctions | Revisit L05–08; construct new same-PID/different-start rows and redraw the layer map |
| L15-M2 — CPU measurement | Correct both ratios for I, aggregate using valid intervals, capacity and unit checks, >100% interpretation, UNKNOWN/reset/zero-time decisions | Repeat section 5 with fresh values; reconstruct CPU deltas independently |
| L15-M3 — Memory | All conversions and changes for I correct, rejected cross-identity delta, shared-memory double-count caveat; no unsupported leak diagnosis | Review Module 02 units and section 7; solve a fresh overlap model |
| L15-M4 — Interpretation | Native metric definitions not falsely compared, process/system scope separate, three confounders and defensible hypotheses with uncertainty | Revisit sections 3–4, 8 and 12; compare new documented metric definitions |
| L15-M5 — Safe evidence | Three valid same-identity own/sample rows with exact labels, units, provenance, timing, limitations and cleanup; no unauthorized modification or fabricated OBS | Switch to SAMPLE if live route unavailable; repeat independent ledger and preflight reasoning |

The live skill is recorded as not exercised when SAMPLE is used. This does not prevent a score of 2 for the analytical mastery criteria. No proof of native tool competence is claimed without actual evidence. If a gate fails, correct the misconception and attempt fresh evidence before advancing. An unsafe or dishonest procedure is a veto, regardless of arithmetic accuracy.

## 14. Learning records and downstream handoff

Record in [learning-notes.md](learning-notes.md): date, L15 filename and prerequisite recall; own architecture diagram; distinction between process and system scope; identity validation; raw observation ledger with provenance; both CPU ratios, unit conversions and independent checks; rejected intervals and reasons; at least three confounders; two hypotheses and uncertainty; source title/section consulted from the module's learning reference register; evidence ID, cleanup, gate score and remediation. Keep the G original input unchanged and its lifetime limitation explicit. Do not represent paper fixtures as observations. Record unresolved metrics as UNKNOWN. Later use this evidence method in the guided lab, independent lab and project, and complete [practice-questions.md](practice-questions.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md) when scheduled. The detailed memory-management module and later performance engineering extend this lesson rather than being prerequisites for it.

Previous lessons for remediation: [05-programs-executables-processes-and-process-identifiers.md](05-programs-executables-processes-and-process-identifiers.md), [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md), [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md), [10-concurrency-versus-parallelism.md](10-concurrency-versus-parallelism.md), and [13-signals-and-graceful-termination.md](13-signals-and-graceful-termination.md). Module navigation: [README.md](README.md).

**Next scheduled lesson:** [16-process-creation-fork-exec-wait-and-spawn.md](16-process-creation-fork-exec-wait-and-spawn.md). It explains platform-specific process creation, image replacement, parent coordination and status collection. Do not advance without independent mastery and explicit instruction.
