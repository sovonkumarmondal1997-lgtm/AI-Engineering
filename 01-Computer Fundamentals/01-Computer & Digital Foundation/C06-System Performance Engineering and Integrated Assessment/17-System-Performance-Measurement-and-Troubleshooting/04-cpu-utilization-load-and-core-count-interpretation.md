# 04 — CPU Utilization, Load and Core Count Interpretation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `04-cpu-utilization-load-and-core-count-interpretation.md`

## 1. Learning objectives and prerequisite readiness

Imagine a four-logical-CPU computer. Its CPU dashboard reports 25% utilization, but a document-processing application takes much longer than expected. Should you conclude that the CPU is not the bottleneck because 75% of its displayed capacity is unused?

No. The application might contain one execution thread that cannot divide its work among the other logical CPUs. Alternatively, it might be waiting for a storage device, be restricted by a virtual-machine or container CPU allocation, or be affected by another process. The dashboard gives an observation, not a diagnosis.

Lesson 01 established utilization, capacity, latency, throughput and saturation. Lesson 02 introduced CPU time, elapsed time and clock frequency. Lesson 03 showed how a workload can be limited by different resources. This lesson builds the ability to interpret CPU observations correctly, determine the denominator behind each metric, and form evidence-based explanations for slow workloads.

By the end, you should be able to:

- Distinguish processor packages, physical cores, logical CPUs, software threads and virtual CPUs.
- Explain how scheduling, runnable work and blocked work influence CPU utilization and waiting time.
- Interpret user, kernel, idle, I/O-wait and steal accounting categories where supported.
- Calculate per-logical-CPU utilization, aggregate utilization, process CPU-equivalents and normalized process utilization.
- Interpret Linux load averages over 1, 5 and 15 minutes without mistaking them for utilization percentages.
- Recognize serial execution limits, runnable contention, blocking and CPU allocation constraints.
- Explain why CPU time budgets, logical CPU counts and actual computation capacity are different quantities.
- Distinguish Linux, Windows and macOS metric definitions and identify safe, read-only observation methods.
- Form diagnostic hypotheses, identify contradictory or missing evidence, and communicate appropriate next checks.

### 1.1 Prerequisites

| Earlier topic | Knowledge needed for this lesson |
|---|---|
| Module 04 — CPU organization and instruction execution | CPU cycles, instructions, physical cores, hardware threads and basic execution. |
| Module 08 — Operating systems and process management | Processes, software threads, scheduling, context switching, runnable and waiting states. |
| Module 11 — Terminal, shell and Linux fundamentals | Read-only commands and safe use of an authorized terminal. |
| Module 15 — Virtualization, containers and cloud compute foundations | Host, guest, virtual CPUs, resource isolation and allocation. |
| Lesson 01 | Utilization, saturation, latency, successful throughput and measurement scope. |
| Lesson 02 | Seconds, CPU time versus wall time, frequency and units. |
| Lesson 03 | CPU-bound, memory-bound, I/O-bound and network-bound workload hypotheses. |

**Readiness check — attempt before continuing:**

1. What is the difference between a physical core and a software thread?
2. Can a process be alive without executing on a CPU at this instant?
3. Convert 250 ms to seconds.
4. What is the busy fraction of one logical CPU that executes for 3 seconds during a 5-second window?
5. Why does a high CPU percentage not automatically establish a bottleneck?

**Expected reasoning:** a core is hardware, while a software thread represents an execution sequence scheduled by the OS; a process can wait or remain runnable without executing; 250 ms = 0.25 s; 3/5 = 60%; useful progress, competing workloads, waiting and resource entitlement must also be considered. Revisit the relevant earlier lesson if you cannot explain any answer in your own words.

### 1.2 Study method and evidence boundaries

Study the topology diagram first, then the scheduling timeline, then calculate CPU time fractions. Compare those calculations with the Linux load and virtualization examples. Complete the supplied practical activity before reading its answer and solve the independent practice questions afterward.

All fictional CPU records, command output fragments, workload measurements and incident scenarios in this lesson are **SUPPLIED-SYNTHETIC**. Arithmetic derived from them is **CALCULATED**. Conditional performance predictions are **ESTIMATED**. A manufacturer-published value would be a **SPECIFICATION**, not an observed value. Actual readings collected on an authorized device are **OBSERVED** only when their scope, tool, interval and metric definition are known. Missing evidence is **UNKNOWN**, not zero.

The mandatory learning path uses paper, a calculator or an existing private text editor. An optional read-only observation is included in Section 11. No administrative access, software installation, paid cloud resource, stress test, deliberate overload, process termination, affinity change, quota change, power-plan change, firmware modification or thermal experiment is required. Do not reproduce the fictional incidents on a real device. On an unhealthy, shared or managed machine without permission, use the supplied examples only.

## 2. CPU topology: what exactly are we counting?

### 2.1 Processor package, physical core and logical CPU

A processor package is the physical processor assembly installed in a system. It can contain multiple cores, potentially organized into several dies or chiplets. A physical core contains instruction-execution resources. A logical CPU is a scheduling target presented to the operating system. On a processor with simultaneous multithreading (SMT), one core can expose multiple hardware thread contexts as logical CPUs.

A software thread is different: it is an execution sequence belonging to a software process. The operating system decides which available logical CPU should execute it at a particular time. Many software threads can share a logical CPU over time, but one ordinary software thread cannot execute its independent instruction stream simultaneously on two logical CPUs. To exploit more than one logical CPU at the same time, a workload normally needs more than one independently schedulable execution sequence or a different mechanism such as offloading work to an accelerator.

```text
Illustrative processor package — 2 physical cores, 4 logical CPUs

+----------------------------------------------------------+
| Processor package                                        |
|                                                          |
|  +----------------------+   +----------------------+    |
|  | Physical core A      |   | Physical core B      |    |
|  | shared core resources|   | shared core resources|    |
|  | logical CPU 0        |   | logical CPU 2        |    |
|  | logical CPU 1        |   | logical CPU 3        |    |
|  +----------------------+   +----------------------+    |
+----------------------------------------------------------+
             ^                           ^
             | OS scheduler places runnable software threads
             +---------------------------+
```

This is a conceptual topology, not an actual chip layout. Logical CPU numbering need not follow this arrangement on real hardware. Some CPUs expose one hardware thread per physical core; some expose two or more; heterogeneous systems may contain different core types. The number of packages, cores, online logical CPUs and CPUs available to a particular process may differ.

| Quantity | What it identifies | What it does not establish |
|---|---|---|
| Physical package count | Number of processor packages recognized in the relevant system | Total number of execution cores or workload speed |
| Physical core count | Number of hardware cores | Logical CPU count or independent performance of each core |
| Logical CPU count | Number of scheduling targets in the relevant OS view | Dedicated physical cores or equal computational capacity |
| Software thread count | Number of software execution sequences | Number executing at once |
| vCPU count | Virtual processors visible to a guest | Exclusive physical cores, guaranteed execution time or host capacity |
| CPU entitlement | Configured or otherwise applicable CPU-time allocation | Actual delivered instructions, FLOP/s or latency |

### 2.2 What SMT does and why two logical CPUs are not two independent cores

SMT can make better use of a core's execution resources by allowing more than one hardware thread context to be active. For example, when one instruction stream cannot use all execution resources, another may use some of them. But the sibling hardware threads can compete for core resources, caches or memory bandwidth. The benefit varies with workload and processor design; in some cases throughput improvement is small or absent.

Suppose two sibling logical CPUs are each accounted as busy for the entire interval. A time-based dashboard may report 100% for both. This means the two scheduling contexts were busy. It does not establish twice the useful instruction throughput of a single independent physical core.

**Synthetic comparison:** a workload completes 100 records/s with one thread on a core. Two independent software threads on its SMT siblings complete 145 records/s together under matched input and output requirements. The illustrative throughput ratio is 145/100 = 1.45, or 45% higher, not 2×. These values are fictional and do not represent a vendor benchmark or a universal SMT improvement.

### 2.3 Virtual CPU awareness

In a virtual machine, a hypervisor provides virtual processors and schedules their execution on physical-host resources. A guest OS schedules its own software threads on its visible vCPUs. The host may be shared, oversubscribed or subject to different policies. A container generally shares its host OS kernel (or a VM's kernel when running inside a VM), and can have resource controls that constrain its eligible CPUs or execution time.

```text
Virtual-machine example                         Container example

Application software threads                    Application software threads
            |                                               |
        Guest scheduler                              Host/VM scheduler
            |                                               |
        Guest vCPUs                              Eligible logical CPU set
            |                                               |
       Host scheduling                          CPU time policy / quota
            |                                               |
      Physical CPU resources                     Underlying CPU resources
```

These are distinct layers, not interchangeable measurement scopes. A host-level 70% utilization, guest-level 40% utilization and service-level 100% quota-relative usage can all be compatible observations. You must determine the metric's scope before comparing them.

## 3. Scheduling, task states and CPU waiting

### 3.1 The scheduler's role

The scheduler chooses eligible work to run on available logical CPUs. Threads can be preempted, switch out when they block, or become runnable again when the required event occurs. In a multitasking system, scheduling gives different workloads opportunities to progress. The precise scheduling policy depends on the OS, scheduler class and configuration; we do not study scheduler algorithms or tune them in this lesson.

A simple state model is sufficient:

```text
                       selected for execution
           +----------------------------------------+
           |                                        v
        RUNNABLE                                 RUNNING
     (ready to execute)                         (on a CPU)
           ^                                        |
           |           preemption / yield           |
           +----------------------------------------+
           ^                                        |
           | event completes                        | needs a dependency
           |                                        v
           +-------------------------------------- WAITING
                                                 (blocked/sleeping)
```

This diagram separates ready-but-not-running and running for clarity. Some OS state labels group both under one runnable state. In Linux, for example, the `R` state covers running and runnable work. Not every sleeping task is blocked on disk; it may be waiting for a timer, network event, lock or another dependency. Linux uninterruptible sleep (`D`) commonly occurs during I/O-related waits but is not exclusively a physical-disk state.

### 3.2 Runnable contention versus blocked waiting

For a simplified machine with two identical available logical CPUs, four eligible runnable threads cannot all execute simultaneously. Two could execute while the other two wait for a scheduling opportunity. This is CPU runnable contention if all require those resources and the condition persists. In contrast, if two threads are blocked on data and only two are runnable, the machine might be able to execute all runnable work without a CPU queue.

A high count of existing processes does not tell you how many are competing for CPU at a given moment. A runnable count includes work currently executing as well as work ready to run; the number waiting in a ready queue is a different quantity. CPU affinity restrictions, quotas, scheduling priority and competing work also matter.

### 3.3 Worked scheduling timeline

Consider one logical CPU and a request that needs two separate periods of computation plus an external response. This is a fictional 10 ms interval; the durations are nonoverlapping for this request.

```text
Time (ms)   0       2       4               8      10
            |-------|-------|---------------|-------|
Request A   runnable running  blocked        running
CPU slot    B       A        B / idle        A
```

A is runnable but waiting for CPU from 0 to 2 ms, runs from 2 to 4 ms, blocks from 4 to 8 ms, then runs from 8 to 10 ms. Assume the request arrives at 0 and finishes at 10.

- CPU time for A = 2 ms + 2 ms = 4 ms.
- Scheduling wait for A = 2 ms.
- Blocked dependency wait for A = 4 ms.
- Elapsed request latency = 2 + 4 + 4 = 10 ms.
- A's CPU-equivalent usage over the interval = 4/10 = 0.4 logical-CPU equivalents, or 40% on a one-logical-CPU scale.

The remaining six milliseconds are not necessarily idle for the system: another thread may execute. We cannot derive total system CPU utilization from A's time alone. Real multi-threaded requests may overlap work; the simple additive timeline applies here only because the intervals for A do not overlap.

### 3.4 Context switching and why additional workers have costs

When a logical CPU switches from one software thread to another, the OS preserves and restores relevant execution state. This activity consumes resources and may change locality in caches. Additional runnable workers can improve throughput when independent work and spare capacity exist, but too many can increase scheduling overhead, synchronization, memory contention and queueing. A context-switch count by itself does not establish harmful overhead: the type of workload and useful progress determine its significance.

## 4. CPU time accounting and utilization

### 4.1 CPU time is not elapsed time

A CPU-second is one second of accounted execution on one logical CPU. Four logical CPUs available for ten seconds provide a nominal budget of 40 logical-CPU-seconds for a time-based normalization. This is a counting denominator, not a guarantee of 40 seconds of equally powerful physical-core computation.

One process can accumulate more than one CPU-second per wall-second if its software threads execute concurrently. Conversely, a process that waits for storage or a remote API may have low CPU time but high elapsed latency.

In this lesson, **execution-busy time** means time accounted to executing work, including user and kernel execution as defined by the metric. For the simplified examples, interrupt execution is included in the kernel/interrupt total when relevant. Idle, separately accounted I/O-wait and steal are excluded from that execution-busy numerator. Tools may use a different definition, such as non-idle time or a performance-capacity-based metric. Always record which definition is being used.

### 4.2 CPU accounting categories

| Category | Conceptual interpretation | Important limitation |
|---|---|---|
| User (`us`/user) | Time executing ordinary application-level code | May include or exclude specially accounted categories depending on tool. |
| Nice (`ni`) | User execution under a changed scheduling nice value on Linux | It is still execution time, not time spent waiting. |
| System (`sy`/system) | Kernel-mode execution | A high value is not proof of a faulty OS; applications may legitimately require kernel services. |
| Interrupt and soft interrupt (`hi`, `si` in typical Linux top output) | Time handling interrupt-related work | Tool groupings vary; not every platform presents separate categories. |
| Idle (`id`) | Accounted idle time | A particular tool may classify some other states differently. |
| I/O-wait (`wa`) | Linux accounting associated with idle time while I/O-related waits are outstanding | Not execution time of the waiting task, not a direct per-task disk latency, and not a reliable causal measure. |
| Steal (`st`) | Virtualization-related time attributed to involuntary lack of CPU execution opportunity | Depends on virtualization support and accounting; absence or zero does not prove lack of contention. |
| Guest fields | Linux accounting for certain virtual CPU execution contexts | Raw guest and guest_nice fields overlap user and nice accounting; avoid double counting. |

These abbreviations are illustrative Linux labels. The exact output may differ by OS and tool release. A user/system split is not a complete attribution of useful work, and no category alone establishes a performance problem.

### 4.3 Per-logical-CPU utilization

For a fixed observation window and an execution-busy-time definition:

$$
U_i = \frac{B_i}{T}\times100\%
$$

- $U_i$: percentage for logical CPU $i$.
- $B_i$: execution-busy CPU time on that logical CPU, in CPU-seconds.
- $T$: elapsed observation duration, in seconds.

If a logical CPU executes work for 7.5 CPU-seconds during a 10-second window, $U_i=(7.5/10)\times100\%=75\%$.

The ratio measures time occupancy, not the fraction of arithmetic peak, instructions per cycle, clock frequency or memory bandwidth consumed.

### 4.4 Aggregate utilization — required four-CPU example

For $N$ fixed, online logical CPUs in the same scope, each observed for the same elapsed interval:

$$
U_{aggregate}=\frac{\sum_{i=0}^{N-1} B_i}{N\times T}\times100\%
$$

Here $N\times T$ is the total nominal logical-CPU-time denominator. The formula assumes comparable time accounting and a fixed logical CPU count. When CPUs enter or leave the measured set, use actual compatible capacity-time information rather than multiplying an arbitrary count by the whole interval. This simple aggregate treats each logical CPU equally for time accounting, not for computational power.

**SUPPLIED-SYNTHETIC:** four logical CPUs; observation window 10 seconds.

| Logical CPU | Busy CPU-seconds | Available CPU-seconds | Per-CPU execution-busy percentage |
|---|---:|---:|---:|
| CPU0 | 10 | 10 | 100% |
| CPU1 | 2 | 10 | 20% |
| CPU2 | 0 | 10 | 0% |
| CPU3 | 0 | 10 | 0% |
| Total | 12 | 40 | 30% aggregate |

Step 1: calculate total nominal time = $4\times10=40$ CPU-s.

Step 2: sum execution-busy time = $10+2+0+0=12$ CPU-s.

Step 3: calculate the percentage = $12/40\times100\%=30\%$.

Step 4: check using the arithmetic mean of the four equal-window per-CPU percentages: $(100+20+0+0)/4=30\%$.

```text
Execution-busy fraction (%) — one # represents 10 percentage points

CPU0       [##########] 100%
CPU1       [##........]  20%
CPU2       [..........]   0%
CPU3       [..........]   0%
Aggregate  [###.......]  30%
```

A 30% aggregate can hide a fully occupied logical CPU. A slow serial thread is one possible explanation; other threads, affinity restrictions, kernel work or an unrelated background process are alternatives. Check whether the application's critical execution sequence is actually consuming CPU0 or migrating among logical CPUs, and whether its useful progress is limited by CPU service.

### 4.5 Deriving percentages from cumulative accounting counters

Some OS interfaces expose cumulative CPU-time counters rather than percentages. A cumulative value alone is insufficient to know current utilization. Take two compatible samples and calculate deltas.

For an illustrative Linux-style record, suppose the counters are in already-normalized CPU-time units, and `kernel+interrupt` combines nonoverlapping execution categories. Guest subfields have deliberately not been included a second time.

| Accounting category | Start | End | Delta |
|---|---:|---:|---:|
| User including nice | 1000 | 1030 | 30 |
| Kernel + interrupt execution | 500 | 520 | 20 |
| Idle | 3000 | 3040 | 40 |
| I/O-wait | 100 | 110 | 10 |
| Steal | 0 | 0 | 0 |
| Total | 4600 | 4700 | 100 |

Total accounted delta = 100 units. The execution-busy numerator is $30+20=50$ units. Execution-busy percentage is 50%; idle is 40%; I/O-wait is 10%; steal is 0%. The sum is 100% under this partition. A definition based on total minus the separately reported idle field would yield 60%, which is not the same as execution-busy time in this example.

Raw Linux `/proc/stat` CPU time fields are cumulative in platform-defined clock-tick units (the user-visible accounting unit), and the aggregate `cpu` row summarizes the individual CPU records. Do not add the aggregate row to its constituent `cpu0`, `cpu1`, etc. When taking ratios, matching units cancel. Conversion to seconds requires the correct accounting unit; do not assume it equals the CPU's GHz clock. The raw `guest` and `guest_nice` amounts are already represented in user and nice time, so an unqualified sum of every field double counts those amounts. A correct tool can regroup or subtract those overlapping categories before displaying them.

If counter values decrease, reset, wrap or change scope, stop interpreting the affected rate until the semantics are resolved. Linux I/O-wait can even decrease in some circumstances; do not silently clamp it to zero or claim a precise execution time from inconsistent inputs. A zero-duration interval is invalid for a rate.

### 4.6 I/O-wait is not CPU execution on behalf of blocked tasks

If thread A needs a disk read, it may block. The CPU can schedule thread B instead. Thus A can suffer long I/O latency while CPU execution-busy time remains high because B is running, or while it remains low if no other work is runnable. A Linux I/O-wait statistic is a system accounting signal, not a stopwatch attached to A. It cannot establish which device, process or request is delayed, and it can be difficult to attribute on a multicore system.

**Interpretation rule:** investigate I/O-wait alongside blocked work, device and application timings, and memory pressure. Do not multiply a CPU I/O-wait percentage by an application's elapsed time and label the result its disk latency.

## 5. Process and thread CPU percentages

### 5.1 CPU-equivalent usage

A process may have several software threads executing simultaneously. The sum of their accounted CPU times over an interval measures the process's consumption of scheduling time.

$$
E=\frac{C_{process}}{T}
$$

$C_{process}$ is CPU-seconds attributed to the process during the measurement window; $T$ is elapsed seconds; $E$ is the average number of logical-CPU-equivalents of execution time consumed. It need not be an integer. This quantity does not count physically dedicated cores and is not an instruction-throughput measurement.

A per-logical-CPU normalization reports:

$$
U_{one}=E\times100\%
$$

A machine-normalized process metric, under the fixed $N$-logical-CPU time-budget convention, reports:

$$
U_{visible}=\frac{E}{N}\times100\%
$$

### 5.2 Worked example — 200% is possible

**SUPPLIED-SYNTHETIC:** a process accumulates 6 CPU-seconds in 3 elapsed seconds in a four-logical-CPU environment.

Step 1: $E=6/3=2$ logical-CPU-equivalents.

Step 2: $U_{one}=2\times100\%=200\%$.

Step 3: nominal visible CPU time budget = $4\times3=12$ CPU-s.

Step 4: $U_{visible}=6/12\times100\%=50\%$.

The same process usage is accurately represented by either 200% or 50%, depending on the denominator. Neither percentage means that the process violates a physical limit. The two equations are not competing measurements; they normalize the same CPU time differently.

```text
3 seconds of elapsed time; 4 logical CPU slots

CPU0   [===========] 3 CPU-s for process
CPU1   [===========] 3 CPU-s for process
CPU2   [...........] 0 CPU-s for process
CPU3   [...........] 0 CPU-s for process

Process consumed 6 CPU-s out of 12 nominal visible CPU-s.
One possible execution arrangement; threads may migrate in reality.
```

Do not assume CPU2 and CPU3 were idle: the diagram only shows the target process's attributed execution, not other activity.

### 5.3 Thread-level interpretation and migration

Consider a process with a single hot software thread that runs for nearly one second in a one-second interval. On eight visible logical CPUs it consumes approximately $1/8\times100\%=12.5\%$ of the nominal machine-wide logical-CPU time. If the OS migrates the thread among different logical CPUs, no individual per-CPU chart may be continuously at 100%, even though the thread remains close to fully scheduled.

Therefore, examine per-thread CPU time as well as per-CPU measurements when diagnosing serial work. A high process total may also be caused by unrelated worker threads rather than the particular thread that governs user-visible latency. Attribution to the critical workload matters.

## 6. Linux load average, run queues and saturation

### 6.1 What Linux load average measures

Linux load average is a smoothed measure of the number of runnable and uninterruptible tasks over different time scales. It is not a percentage, not a count of physical cores, and not a direct measure of instructions executed. The first three values commonly displayed by `uptime` and `/proc/loadavg` summarize recent load using 1-, 5- and 15-minute exponential smoothing. They are not three exact arithmetic averages of all observations inside discrete rolling windows.

Runnable tasks include executing tasks and tasks ready to execute. Uninterruptible tasks are waiting in a particular kernel state, frequently associated with I/O, but not limited to physical disk I/O. Interruptible sleepers generally do not contribute to this measure. The inclusion of uninterruptible tasks is why high Linux load can coexist with low CPU execution-busy time.

### 6.2 Reading a supplied load-average record

**SUPPLIED-SYNTHETIC — illustrative fragment, not a command run on your computer:**

```text
load average: 6.00, 3.00, 1.50
```

| Field | Meaning | Interpretation in this example |
|---|---|---|
| 6.00 | 1-minute smoothed load | Relatively higher recent demand or blocking |
| 3.00 | 5-minute smoothed load | Intermediate time-scale activity |
| 1.50 | 15-minute smoothed load | Lower longer-term smoothed activity |

A larger short-term than long-term value is consistent with load increasing recently. It does not identify exactly when it increased, prove it is still increasing at this instant, or reveal why. Reverse values may suggest a recent reduction. Compare with current task-state samples and matching workload data.

An illustrative `/proc/loadavg` record could be:

```text
6.00 3.00 1.50 2/180 12345
```

The first three values are the load averages. The `2/180` field describes currently runnable scheduling entities and the total existing scheduling entities, respectively; it is a point observation, not the same measurement as the 1-minute load. The final value is the most recently created process ID reported by the interface. IDs and real machine details are unnecessary for the lesson and should not be shared.

### 6.3 Why comparing load with CPU count is conditional

Suppose Linux reports load 6 on a system with four equally available logical CPUs. If six tasks are persistently runnable and competing for these four CPUs, there can be runnable waiting. Under a simplified instantaneous example, four tasks execute and two wait. But a smoothed load of 6 is not an instantaneous count of six runnable tasks, and it might include uninterruptible sleepers.

```text
Two possible instantaneous task arrangements (not load-average formulas)

A: runnable contention               B: blocked work
   4 tasks executing                    1 task executing
   2 runnable tasks waiting             5 uninterruptible tasks waiting
   0 uninterruptible tasks              3 logical CPUs may be idle

Both have 6 tasks in the relevant load-contributing states.
Their CPU execution demand and possible next checks are different.
```

The load-to-logical-CPU-count ratio $6/4=1.5$ is a conditional descriptive ratio. It is NOT 150% CPU utilization, and does not prove two CPUs' worth of additional capacity is needed. CPU affinity, quota, core types, virtualization and blocking can invalidate a simplistic comparison. Linux load values may also be measured at host scope while a container has a smaller CPU-time budget.

### 6.4 Load, utilization, queue and outcome compared

| Metric | Question answered | What it cannot answer alone |
|---|---|---|
| CPU execution-busy fraction | How much of a defined CPU-time budget was attributed to execution? | Whether the execution is useful or an application is CPU-limited. |
| Linux load average | How much runnable/uninterruptible task activity is reflected over a smoothed time scale? | What fraction is runnable versus blocked now. |
| Runnable count | How many tasks are executing or ready at the sample point, for the tool's scope? | Exact queue waiting time or persistence. |
| Ready queue length | How much ready work is waiting for execution under a stated definition? | Whether the resource is sufficient for business outcomes. |
| Application goodput and latency | How well is the workload delivering required work? | Which internal resource caused a change. |

Saturation in CPU analysis means demand for execution opportunities exceeds available service sufficiently to cause waiting. High utilization can coexist with satisfactory progress and acceptable latency; low aggregate utilization can conceal a constrained execution stream. Use multiple observations rather than a universal utilization or load threshold.

## 7. Effective CPU capacity: quotas, affinity and virtualization

### 7.1 Visible capacity versus available opportunity

A container may see four or more logical CPUs but be allowed only a smaller CPU-time budget. A CPU affinity or eligible CPU set can restrict where tasks run. Scheduling weights can change how competing groups share capacity; a weight is not the same as a hard time quota or a guaranteed reservation. Virtualization can introduce host competition for execution. These constraints are distinct, and more than one can apply.

```text
Visible CPUs:     CPU0   CPU1   CPU2   CPU3
Eligible CPUs:      ^      ^      ^      ^    (example: all four)
CPU-time limit:  aggregate budget equivalent to 2 CPUs

Threads may run on different eligible CPUs over time, even concurrently,
but their total permitted execution over the applicable quota periods
is limited by the configured policy. No particular pair is reserved.
```

### 7.2 CPU entitlement and quota periods

For awareness, Linux control group v2 has a CPU bandwidth limit described by a quota and a period. With a finite quota $Q$ and period $P$ in the same time units, a simplified nominal CPU-time rate is:

$$
E_{quota}=\frac{Q}{P}
$$

For example, a quota of 200,000 microseconds per 100,000-microsecond period represents 2 CPU-time equivalents. The group can use that time across eligible logical CPUs, subject to scheduler policy and other constraints. It is not an assignment of two exclusive cores.

A fictional `cpu.max` value might be `200000 100000`. The first number is the maximum CPU time for the period; the second is the period length. A first field of `max` indicates no finite limit at that group level, not necessarily that all ancestors, host capacity and CPU sets are unrestricted. This awareness-level example assumes ordinary fair-class scheduling, a fixed quota, no burst allowance, matched full periods and no tighter ancestor constraint. Actual behavior depends on configuration and scheduler support. Do not change these files or configure resource controls for this lesson.

For a matched full-period interval $T$, the illustrative nominal quota budget is:

$$
C_{quota}=E_{quota}\times T
$$

And quota-relative utilization of the measured group is:

$$
U_{quota}=\frac{C_{group}}{E_{quota}\times T}\times100\%
$$

If analyzing just one process instead of the whole group, the result represents that process's share of the group budget, not total group utilization. Use the actual group counter to assess the group.

### 7.3 Worked example — same usage, different denominator

Revisit the process that accumulates 6 CPU-seconds in 3 seconds with four visible logical CPUs. Assume it is the only executing workload in a group with a fixed two-CPU-equivalent quota and the interval covers whole quota periods.

- Visible CPU budget = $4\times3=12$ CPU-s.
- Consumed CPU time = 6 CPU-s.
- Visible-normalized process utilization = $6/12\times100\%=50\%$.
- Nominal group quota budget = $2\times3=6$ CPU-s.
- Quota-relative group usage = $6/6\times100\%=100\%$.

```text
CPU-time budgets for the same 3-second interval
(one # represents 1 CPU-second)

Visible budget    [######......] 6 of 12 CPU-s = 50%
Quota budget      [######]       6 of  6 CPU-s = 100%
```

If no other group workload consumes time and assumptions hold, it is consuming its nominal two-CPU budget. This still does not prove its requests were throttled or that a larger quota would improve the application. Check period accounting, runnable wait, application progress and alternatives.

### 7.4 Throttling counters

When eligible work has consumed the permitted CPU-time quota within a period, scheduling of bandwidth-controlled work can be limited until bandwidth is replenished. This can create waiting and latency even when a larger machine appears underutilized.

A supplied report shows 100 quota periods and 80 periods with throttling in a ten-second observation interval (100 ms per period). The fraction of periods with throttling in this fixture is:

$$
\frac{80}{100}\times100\%=80\%
$$

This is a count-based fraction, not a duration measure. It does not mean the group waited for 80% of the elapsed interval, lost 80% of its potential throughput, or ran at 20% utilization. Separate throttling-duration fields have their own scope and semantics; do not treat them as the same statistic. Counter resets, multiple hierarchy levels, measurement window alignment and implementation differences matter.

A zero throttling count does not exclude affinity restrictions, contention, an ancestor constraint not represented by the inspected metric, or CPU performance variation. Use aligned evidence from authorized system owners.

### 7.5 Steal time in a virtual machine

A virtualization-aware guest accounting system may report steal time for intervals during which its virtual CPU was involuntarily deprived of execution opportunity by the hypervisor. If a guest reports high steal alongside degraded performance, host competition is a candidate explanation. However, the accounting depends on platform support and the scope of the measurement. A guest cannot establish the full host's state just from a steal statistic.

If a fictional guest reports 60% execution-busy, 30% idle and 10% steal over the same accounted budget, the categories sum to 100% for this example. The guest is not executing its own work for the 10% accounted as steal. The observation is not proof of which other tenant or host activity caused it. Request aligned host-side evidence through the authorized operator; do not attempt to inspect other tenants or change VM resources.

## 8. Clock frequency, thermal effects and computational capacity

### 8.1 Why busy time and speed are different

Recall from Lesson 02 that frequency measures cycles per second, not completed instructions or useful work per second. CPU utilization measures the amount of accounted execution time relative to a defined time budget. A core can be busy throughout a window at different clock frequencies, and can execute different workloads with different instruction throughput at the same frequency.

For a deliberately idealized comparison, one physical core runs continuously at a fixed 2 GHz in one interval and at a fixed 3 GHz in another. With a constant assumed 1 instruction/cycle in both intervals:

- First ideal instruction rate = $2\times10^9\times1=2\times10^9$ instructions/s.
- Second ideal instruction rate = $3\times10^9\times1=3\times10^9$ instructions/s.
- Ideal instruction-rate ratio = $3/2=1.5$.

Time-based utilization is 100% in both examples. The instruction rates are conditional calculations, not actual hardware measurements. Real workloads can have different IPC, memory behavior, instruction mixes, dependencies and frequency variation. An instruction count also does not necessarily represent the same useful output across different implementations.

### 8.2 Thermal and power influences

Modern CPUs can vary operating frequency and power according to workload, hardware design, firmware, policy and thermal conditions. Boost frequencies may be available only under suitable conditions. A processor can remain busy while performing less useful work per second if effective frequency or other operating conditions change. Heterogeneous cores can also have different performance characteristics, so equal logical CPU time does not necessarily mean equal computation.

Do not conclude that a lower displayed frequency proves thermal throttling. It could be normal idle behavior, dynamic scaling, a different sampling method, a power policy or a change in workload. To support a thermal or power-limit hypothesis, compare matched workload, sustained actual progress, relevant frequency measurements and platform-specific thermal or limit indications. Do not deliberately heat a machine, change cooling settings, alter voltage, disable power controls or run a stress test. Stop optional observation if the device is hot, unstable or unexpectedly slow.

### 8.3 Example: equal utilization, different useful output

**SUPPLIED-SYNTHETIC:** the same application produces identical valid records, on the same fictional CPU under the same declared workload and scope.

| Window | Execution-busy fraction | Valid records/s | Frequency observation |
|---|---:|---:|---|
| A | 95% | 200 | UNKNOWN |
| B | 95% | 150 | UNKNOWN |

Useful throughput falls by $(200-150)/200\times100\%=25\%$. The busy fraction does not change. Possible explanations include frequency/power changes, more expensive execution per record, memory contention or changed scheduling conditions not captured by the example. Frequency evidence is missing, so no thermal cause can be confirmed.

## 9. Cross-platform interpretation and measurement reliability

### 9.1 Linux

Linux exposes CPU and task-state information through kernel interfaces and userspace tools. Common tools include `uptime`, `top` and `vmstat`. Tool versions and display conventions differ.

| Existing tool | Relevant information | Interpretation boundary |
|---|---|---|
| `uptime` or `cat /proc/loadavg` | Linux load averages | Smoothed runnable/uninterruptible activity, not CPU percentage. Scope can differ from a container quota. |
| `top` | CPU categories, processes or threads, tool-specific percentages | Some modes normalize process usage to one logical CPU; other modes divide by total CPU count. Verify display mode. |
| `vmstat 1 3` | Runnable/blocked counts and CPU accounting summaries in three reports on typical procps systems | First rate report normally summarizes time since boot; later reports use the sampling intervals. Process counts can be instantaneous even in the first report. |
| `/proc/stat` | Cumulative time categories and individual CPU records | Deltas required; avoid double counting guest fields; account for counter limitations. |

`top` is interactive; exit with `q`. No commands that signal processes or modify priority, settings or quota are part of this lesson. Linux commands may be absent in a minimal distribution or container, and are not general Windows or macOS commands. No installation is required. Treat the absence of a tool as a limitation and use the synthetic path.

For orientation, the following is a simplified `vmstat`-style fragment, **SUPPLIED-SYNTHETIC**, with unrelated columns intentionally omitted (any separately accounted guest activity is assumed zero in this fixture):

```text
r  b  us sy id wa st
2  0  35 10 55  0  0    (first: cumulative-rate summary since boot)
1  5  20  5 35 40  0    (later: interval-rate summary)
1  4  20  5 40 35  0    (later: interval-rate summary)
```

The two later CPU category rows sum to 100% each. In this simplified display, execution-busy time is 25% in both later windows. The runnable count is low while the blocked count and I/O-wait are elevated. These are clues to investigate blocked progress. They do not prove a storage device is defective or that each blocked task is performing disk I/O. The `r` and `b` columns are point/count information, not percentages, and the first row's CPU rates cannot be treated as another one-second observation.

### 9.2 Windows

Task Manager's Performance > CPU view can show a system-level CPU graph and processor information; display options and labels depend on Windows version. Performance Monitor offers named counters with their own definitions. In particular, `Processor(_Total)\% Processor Time` represents an aggregate across processors for that counter's scope. A process-level `% Processor Time` counter can sum execution across threads and exceed 100% with multiple processors. Task Manager may use a different normalization or performance-related metric, so its numbers need not be identical to those of a particular Performance Monitor counter.

Do not treat Windows processor queue length as the Linux load average. Processor queue metrics and execution counters are separate measurements. Windows and Linux support different accounting categories and sampling interfaces; compare equivalent definitions, populations and intervals rather than similar-looking labels. If a GUI counter is unavailable, retain UNKNOWN and use the supplied data.

### 9.3 macOS

Activity Monitor's CPU view shows aggregate information such as System, User and Idle, along with process-level CPU activity. CPU History provides a history view where available. The exact processor presentation depends on hardware and OS version. Treat process and system percentages as distinct metrics and confirm their normalization before comparing them. Do not assume that macOS provides Linux-specific `wa` or `st` accounting, or that the Linux load interpretation can be copied directly to every Unix-like system.

### 9.4 Cross-platform comparison checklist

Before comparing two displayed values, write down:

| Dimension | Required question |
|---|---|
| Platform and version | Which OS and tool version produced the metric? |
| Scope | Host, VM guest, container, group, process, software thread or logical CPU? |
| Metric definition | Execution time, non-idle time, performance-relative capacity, queue count or smoothed load? |
| Numerator | What activity is counted and what categories overlap? |
| Denominator | One CPU, visible CPU set, eligible CPUs or nominal CPU-time quota? |
| Timing | Point sample, fixed interval, cumulative since boot or smoothed history? |
| Workload | Are input, correctness, demand and application metrics comparable? |
| Missing information | Which fields are UNKNOWN, rather than zero? |

Measurements are observations at a particular time. Repeated readings can provide context, but a tiny number of short observations cannot establish long-term trends or production capacity. Counter accounting and sampling may miss short bursts, and background work can change apparent load. Deeper benchmark methodology is taught in Lesson 11.

## 10. Integrated CPU diagnosis and engineering trade-offs

### 10.1 A systematic interpretation workflow

```text
Observed application symptom (latency, errors, goodput)
    |
    v
Define baseline, workload, scope, time window and metric definition
    |
    v
Compare aggregate, per-CPU and per-thread execution time
    |
    v
Check runnable and blocked activity; inspect allocation context
    |
    v
List CPU hypotheses AND alternative explanations
    |
    v
Choose a safe read-only check that could reject a hypothesis
    |
    v
Report evidence, confidence, unknowns and owner/escalation boundary
```

Begin with the workload's outcome, not a CPU graph. Consider whether it processes the same amount of work and whether results remain correct. If the workload has changed, comparisons must be qualified. Correlating aligned CPU, queue and latency data can prioritize a hypothesis; it is not sufficient by itself to establish a verified cause.

### 10.2 Common observation patterns

| Supplied observation pattern | Candidate explanation | Evidence to seek / possible counterevidence |
|---|---|---|
| One busy logical CPU, low aggregate, one slow execution sequence | Serial CPU-bound phase or affinity limitation | Per-thread CPU time, stage progress, eligible CPU set; if the relevant thread is blocked, weaken CPU hypothesis. |
| High aggregate execution time, sustained runnable waiting, flat goodput as demand grows | CPU execution capacity contention | Attribution to workload, queue waiting, matched correctness, allocation; memory bandwidth or synchronization may coexist. |
| High Linux load, low execution time, blocked tasks and I/O-wait | I/O-related blocking or another uninterruptible wait | Matched device latency, memory-pressure and application-stage data; runnable queue evidence can change prioritization. |
| Low visible-normalized group usage, quota-relative usage near full, repeated throttling | CPU bandwidth constraint | Same-group quota, period counters, queue delay and per-service progress; ensure correct scope and no missing data. |
| Guest latency rises with reported steal time | Host scheduling contention | Authorized host evidence, guest workload and quota context; missing host evidence limits conclusion. |
| High CPU time with satisfactory correct throughput and latency | Productive execution, possibly limited spare headroom | Check actual requirements and demand; no need to optimize merely to lower a graph. |
| Similar utilization but lower correct output | More work per result, frequency, memory contention or other changes | Input/version, stage timings, relevant platform metrics and matched conditions. |

None of these patterns is a universal threshold or a guaranteed diagnosis. The next check should be scoped to the workload, safe and capable of discriminating among alternatives. If a system is already distressed or the necessary observation requires elevated access, stop and escalate rather than making changes.

### 10.3 AI engineering and production examples

**GPU preprocessing:** a GPU inference pipeline receives batches prepared by CPU workers. One serial parser may consume nearly a full logical CPU while aggregate CPU utilization is only 12.5% on an eight-logical-CPU host. A GPU can wait for input. To test that explanation, request matched parser progress, thread CPU time, queue depth and GPU input activity. Do not assume adding a GPU helps; the actual constraint might be elsewhere. GPU metric details are deferred to Lesson 07.

**Backend request handler:** an application receives more requests, and runnable waiting grows. Correct request throughput stops rising while latency and errors increase. CPU contention may be involved, but the engineer must also account for request complexity, concurrency, locking and remote dependencies. More worker threads do not automatically increase useful throughput.

**Data engineering:** an ETL job reads files, transforms records and writes output. High load can reflect uninterruptible waits during storage access even if CPU execution is low. The relevant next check is aligned read/write and transformation stage timings, not a recommendation to buy more cores.

**Virtualized AI service:** a model-serving API runs inside a container with four visible logical CPUs but a one-CPU-equivalent quota. A service can hit its configured CPU-time budget and have a queue even though host CPU usage is modest. The operator needs service-specific CPU accounting and workload evidence before deciding whether a quota change is justified. No quota changes are authorized in this lesson.

### 10.4 Engineering trade-offs and cost

Adding independent physical cores can improve parallel throughput when runnable work and other resources permit it; it may not shorten a serial critical path. SMT can increase utilization of shared execution resources but not in a fixed proportion. More worker threads can incur synchronization and context-switch costs. A higher clock can consume more energy and thermal headroom. CPU quotas can protect other workloads and control cost, but too little entitlement can hurt latency. Unrestricted resource use can harm neighboring services. These are decisions for authorized operators, not actions to practice on a real machine here.

**Synthetic cost comparison:** a fixed, correct workload takes 40 seconds on one hypothetical allocation billed at ₹0.05/s. Another allocation completes the same work in 25 seconds and costs ₹0.10/s. Ignore all other charges for this classroom scenario.

- Baseline cost = $40\times0.05=₹2.00$.
- Candidate cost = $25\times0.10=₹2.50$.
- Elapsed-time speedup = $40/25=1.6\times$.
- Time reduction = $(40-25)/40\times100\%=37.5\%$.
- Cost increase = $(2.50-2.00)/2.00\times100\%=25\%$.

The candidate is faster but more expensive per completed workload under these assumptions. Whether that is acceptable depends on latency, reliability, correctness and economic requirements. These rates and durations are hypothetical, not live prices or evidence that a particular increase in core count achieves this speedup. Detailed parallel speedup models belong to Lesson 10.

## 11. Guided practical activity — interpret supplied CPU evidence

**Purpose:** calculate compatible CPU-time metrics and distinguish serial CPU execution, blocked work and quota-related constraints. This is a lesson-level exercise; it is not the later guided lab or assessed project.

**Required tools:** paper or an existing calculator/private text editor. No network, actual CPU load generation or software installation. The three fictional cases are independent; do not interpret them as one timeline. Each case uses the specified scope and population. All raw data are **SUPPLIED-SYNTHETIC**; calculations are **CALCULATED**. The p95 values are supplied summaries of successful requests; individual latencies are not available to recompute them.

### 11.1 Case A — one hot thread, modest aggregate CPU usage

| Observation | Baseline | Slower window |
|---|---:|---:|
| Observation duration | 10 s | 10 s |
| Visible logical CPUs | 4 | 4 |
| System per-CPU execution-busy seconds (CPU0,1,2,3) | 5, 2, 1, 0 | 10, 2, 0, 0 |
| Target application process CPU time | 4 CPU-s | 10 CPU-s |
| Hottest target software thread CPU time | 4 CPU-s | 10 CPU-s |
| Correct completed records | 1000 | 600 |
| Application p95 latency | 80 ms | 200 ms |
| Disk latency trend | Unchanged | Unchanged |
| Target thread runnable-wait history | UNKNOWN | UNKNOWN |

The fixture declares the same input shape, arrival rate and correctness criteria in both windows; other activities and the exact software path are not fully described. The hottest-thread time equals the target process time, indicating the supplied process CPU time is attributable to that thread. Do not assume identical implementation simply because the workload shape is fixed.

**Tasks:** calculate aggregate and process CPU percentages, process CPU-equivalents, goodput and p95 ratio. Explain why a serial execution constraint is plausible, name a competing explanation, and identify a safe discriminating check.

### 11.2 Case B — high Linux load, low CPU execution

| Observation | Incident sample |
|---|---:|
| Visible logical CPUs | 4 |
| Execution-busy CPU time in 10 s | 10 CPU-s |
| 1-, 5-, 15-minute Linux load averages | 6.0, 4.0, 2.0 |
| Typical sample of runnable tasks (includes executing) | 1 |
| Typical sample of uninterruptible tasks | 5 |
| Linux I/O-wait category (aligned interval) | 40% |
| Application p95 latency | 480 ms |
| Baseline p95 for matched workload | 120 ms |
| Device latency and memory pressure | UNKNOWN |

**Tasks:** calculate aggregate execution-busy fraction and load-to-visible-CPU ratio. Interpret why the load value is not a CPU utilization percentage. Give two possible explanations and a next safe evidence request. Do not assume the point samples exactly reproduce the smoothed averages.

### 11.3 Case C — quota-constrained service

| Observation | Baseline | Incident |
|---|---:|---:|
| Duration | 10 s | 10 s |
| Visible logical CPUs | 4 | 4 |
| Group nominal entitlement | 4 CPU equivalents | 1 CPU equivalent |
| Group CPU time | 20 CPU-s | 10 CPU-s |
| Periods with throttling / observed periods | 0/100 | 80/100 |
| Typical service runnable tasks | 2 | 4 |
| Correct completed requests | 800 | 500 |
| p95 successful request latency | 90 ms | 300 ms |
| Host disk latency | 2 ms | 2 ms |
| Per-service I/O attribution | UNKNOWN | UNKNOWN |

The fictional windows cover whole 100 ms periods and assume fixed fair-class CPU quotas, no burst allowance and no tighter ancestor constraint. Workload and expected outputs are matched. The counts refer to correct completions; arrivals and backlog are not supplied. The host disk metric is context only and does not establish the service's own I/O latency.

**Tasks:** calculate visible-normalized group usage, quota-relative group usage, fraction of periods with throttling, goodput, goodput reduction and p95 ratio. State why adding visible CPUs is not necessarily a solution and what evidence would be needed for a real causal conclusion.

### 11.4 Worked answers — read after your attempt

**Case A**

- Nominal budget per window = $4\times10=40$ CPU-s.
- Baseline aggregate = $(5+2+1+0)/40\times100\%=20\%$; slower aggregate = $12/40\times100\%=30\%$.
- Process CPU-equivalents = $4/10=0.4$ and $10/10=1$; one-CPU-normalized process usage = 40% and 100%; visible-normalized process usage = 10% and 25%.
- Goodput = $1000/10=100$ records/s and $600/10=60$ records/s; reduction = 40%. p95 ratio = $200/80=2.5$.
- The target's one hot thread is consuming a full logical-CPU-equivalent in the slower window, supporting a serial execution constraint hypothesis. An alternative is increased computation per record or busy waiting in the implementation. Unchanged disk latency weakens only some storage explanations and does not rule them out. Request matched per-stage CPU and output progress plus thread attribution or known code-path context from the authorized owner. Runnable-wait evidence is UNKNOWN. Do not claim that a CPU upgrade would necessarily help.

**Case B**

- Aggregate execution-busy time = $10/(4\times10)\times100\%=25\%$.
- Descriptive load/count ratio = $6/4=1.5$; not 150% utilization. Recent load is above longer-time-scale values, consistent with increased recent contributing activity.
- p95 ratio = $480/120=4$; increase = 300%. CPU execution is low; the sampled uninterruptible count and I/O-wait make blocking a stronger candidate than general CPU exhaustion. Possible explanations: slow storage operations or memory-pressure-related paging; another uninterruptible dependency is also possible. Ask an authorized owner for aligned per-device and workload-stage timings plus memory-pressure/paging information. Device and memory evidence are missing. No verified underlying cause.

**Case C**

- Visible budget = 40 CPU-s per window; visible-normalized group usage = 50% and 25%.
- Quota budgets = 40 and 10 CPU-s; quota-relative usage = 50% and 100%.
- Period fractions = 0% and 80%; neither represents throttled duration.
- Goodput = 80 and 50 requests/s; reduction = $(80-50)/80\times100\%=37.5\%$.
- p95 ratio = $300/90\approx3.333\times$; increase approximately 233.33%.
- The incident consumes its nominal quota while runnable count and throttled periods rise. This supports a quota-related CPU scheduling constraint within the supplied scenario. Host disk latency remains unchanged but is not per-service attribution. Additional visible CPUs cannot increase a fixed quota's nominal time budget by themselves. Request the aligned group allocation and throttling records, service-level queue wait, per-stage execution and dependency timings; compare a controlled authorized replay if the responsible owner can provide one. No real change or causal proof is supplied.

```text
Case C: group CPU time as a percentage of the selected denominator
(each # represents 10 percentage points)

                         Baseline          Incident
Visible CPU budget       [#####.....] 50%  [##........] 25%*
Nominal quota budget     [#####.....] 50%  [##########] 100%

*The bar for 25% is rounded down to two whole characters;
 exact numerical value is 25%. The percentages are authoritative.
```

### 11.5 Optional read-only observation on an authorized healthy device

The supplied exercise above is the mandatory learning evidence. This optional route is separate and is not a benchmark, controlled experiment or proof of diagnostic mastery on real infrastructure.

1. Confirm that the device is your own or explicitly authorized, healthy, and not performing sensitive or critical work. If managed or shared, obtain permission; otherwise skip the route.
2. Choose **one** existing OS tool, not every tool. Do not install anything or require administrator permissions.
3. Observe ordinary idle or normal activity for at most 30 seconds; at most three short sessions in total. Do not create a workload. Stop if the machine becomes hot, unstable or unexpectedly slow.
4. Record a timestamp with timezone, device alias, OS/tool and version if known, scope, metric label, interval/point-sample status, and displayed value. Record the visible logical CPU count only if it is safely available.
5. Write one cautious interpretation and one limitation; do not compare local data directly with the fictional cases as if they belong to the same machine.
6. Exit the tool or close the GUI. Save only sanitized values in your approved private notes; do not share raw process lists, user names, host names, IP addresses, paths, customer details or screenshots containing identifiers. No temporary files or configuration changes are needed.

| Platform | Optional method | Safety / interpretation note |
|---|---|---|
| Linux (already available) | `uptime`, `cat /proc/loadavg`, `top` (exit with `q` within the window), or `vmstat 1 3` | Pick one. The first `vmstat` rate summary is since boot; later intervals are different. Tool absence is not a failure of learning. |
| Windows | Open Task Manager, choose Performance > CPU | Read only; do not end tasks, change priority or set affinity. Use the actual displayed metric label; do not assume equivalence to Performance Monitor. |
| macOS | Open Activity Monitor, choose CPU | Read System/User/Idle if shown; do not force quit processes. Tool labels vary by OS version. |

If a command or GUI is not available, do not troubleshoot access or install packages. Use the synthetic route. If a genuine incident, data-loss risk, security issue or resource exhaustion appears, stop and notify the appropriate owner. Do not attempt corrective actions in this lesson.

### 11.6 Evidence record template

```text
Evidence class: SUPPLIED-SYNTHETIC / OBSERVED / CALCULATED / ESTIMATED / UNKNOWN
Case or device alias:
Timestamp and timezone / supplied window:
OS, tool and version (if known):
Scope (host / guest / group / process / logical CPU / thread):
Metric name and definition:
Numerator and denominator / units:
Raw value and observation interval:
Derived calculation (if applicable):
Workload outcome and comparison context:
Candidate explanation:
Competing explanation and falsifier:
Missing evidence and safe next check:
Safety boundary / escalation decision:
```

For the supplied cases, the source is this lesson's fixture; no actual device measurement occurred. If you skip the optional route, record `Not performed — supplied evidence route used`. Never invent observed values.

## 12. Independent practice and common misconceptions

Solve the following exercises without looking at the answers. Use a calculator for arithmetic where necessary, label the denominator and state whether a conclusion is supported or only a hypothesis. All numeric inputs are synthetic unless the question explicitly describes a theoretical model.

### 12.1 Exercises

| # | Question |
|---:|---|
| 1 | A machine has 2 packages, 6 physical cores per package and 2 logical CPUs per core. Assuming every core is online and exposes both contexts, calculate physical and logical CPU counts. Does the count establish actual instruction throughput? |
| 2 | Explain the difference between a hardware thread and a software thread. Why does SMT not guarantee twice the throughput of a physical core? |
| 3 | A request waits to be scheduled for 10 ms, executes for 15 ms, blocks for 50 ms, then executes for 5 ms. Assuming no overlap, calculate CPU time, elapsed latency and request CPU-equivalents over its lifetime. |
| 4 | Four logical CPUs have execution-busy times 8, 6, 2, 0 CPU-s in an 8-second window. Calculate each percentage and aggregate utilization. |
| 5 | Eight visible logical CPUs have one fully occupied logical CPU and the others idle in a 5-second window. Calculate aggregate execution-busy fraction. Does this exclude a serial CPU bottleneck? |
| 6 | A process uses 9 CPU-s over 6 seconds on a six-logical-CPU system. Calculate CPU-equivalents, one-CPU-normalized usage and visible-normalized usage. |
| 7 | In matched cumulative-counter samples, deltas are user 45, kernel+interrupt 15, idle 25, I/O-wait 10 and steal 5. Calculate execution-busy and separately idle, wait and steal percentages. What would `100% - idle` report? |
| 8 | Why is summing every raw `/proc/stat` category, including guest and guest_nice, potentially incorrect? Why does a decreasing counter deserve investigation? |
| 9 | Linux load averages are 12, 7, 3 on eight visible CPUs, execution-busy 25% and I/O-wait elevated. Calculate the short load/count ratio and explain why adding CPUs is not yet justified. |
| 10 | Linux reports a runnable task count of 6 and 4 eligible idle-or-busy CPU slots at a particular instant. Under a simple fully available, identical-slot assumption, what is the minimum number that cannot execute simultaneously? Why is this not the same as load average? |
| 11 | A finite quota is 150,000 μs per 100,000 μs. In a matched 4-second full-period window, a group consumes 5 CPU-s with 4 visible logical CPUs. Calculate nominal entitlement, nominal quota budget, visible-normalized and quota-relative usage. |
| 12 | Of 40 supplied quota periods, 30 contain throttling. Calculate the fraction and explain why it does not give throttled duration. |
| 13 | A guest reports 50% execution-busy, 35% idle and 15% steal, with latency rising. Propose a hypothesis and identify missing evidence. |
| 14 | Two matched windows both show 90% execution-busy. Goodput changes from 250 to 200 records/s. Calculate the change. Can the data establish thermal throttling? |
| 15 | A Linux `vmstat 1 3` session gives three reports. Which CPU-rate rows normally describe the repeated interval, and what caveat applies to the first? |
| 16 | An application's process CPU display reads 180%; another tool reports 45% for the same process over the same interval on four logical CPUs. Explain the possible normalization difference. |
| 17 | One hypothetical allocation completes the same correct work in 60 s at ₹0.04/s; another completes it in 40 s at ₹0.07/s. Compute costs, speedup and time reduction, then explain the trade-off. |
| 18 | A four-logical-CPU VM has a slow request handler, 20% visible-normalized group usage, unknown quota, and a single point observation of high load. Write two hypotheses, two appropriate read-only evidence requests and an escalation boundary. |

### 12.2 Answer guidance

1. Physical cores = $2\times6=12$; logical CPUs = $12\times2=24$. Neither establishes actual instruction throughput, workload scalability or dedicated entitlement.
2. Hardware thread: processor-supported execution context; software thread: OS-scheduled execution sequence. SMT sibling contexts can share execution resources; actual throughput depends on workload and hardware.
3. CPU time = 20 ms. Elapsed latency = 80 ms. Request CPU-equivalents = 20/80 = 0.25, or 25% of one logical CPU's interval. Scheduling wait is 10 ms; blocked wait is 50 ms.
4. Percentages = 100%, 75%, 25%, 0%; aggregate = $16/(4\times8)\times100\%=50\%$.
5. Aggregate = $5/(8\times5)\times100\%=12.5\%$. One critical serial thread could still be limited by its execution opportunity. Check per-thread progress and allocation.
6. CPU-equivalents = 1.5; one-CPU-normalized usage = 150%; visible-normalized usage = $9/(6\times6)\times100\%=25\%$.
7. Total delta = 100; execution-busy = 60%; idle = 25%; I/O-wait = 10%; steal = 5%. `100% - idle` = 75%, which includes the two separately accounted nonexecution categories. Do not conflate the metrics.
8. Linux guest fields are represented in user and nice fields; summing them again double counts. A decrease may indicate reset, accounting behavior or another discontinuity; do not interpret an invalid rate as zero. The I/O-wait category specifically has known accounting limitations.
9. Ratio = 12/8 = 1.5, not utilization. Linux load includes runnable and uninterruptible tasks; investigate task states, I/O and memory-related evidence, workload latency and scope before proposing more CPU resources.
10. At least two of six cannot execute simultaneously on four slots under the simple assumption. The count is a point observation, whereas Linux load average is smoothed and includes uninterruptible tasks as well.
11. Nominal entitlement = 1.5 CPU equivalents; nominal budget = $1.5\times4=6$ CPU-s; visible-normalized usage = $5/16\times100\%=31.25\%$; quota-relative usage = $5/6\times100\%\approx83.33\%$. This assumes whole periods, fixed limits, matched group usage and no tighter constraint.
12. 75% of periods with throttling. Count does not measure the duration or number of threads delayed, nor throughput lost.
13. Host scheduling contention is plausible, not proven. Request authorized matched guest and host execution-opportunity metrics and workload context; quota, other resource delays and missing platform semantics remain possible.
14. Goodput falls 50 records/s or 20%. Equal busy fractions and lower output do not establish why. Request matched frequency, thermal/power-limit indications, input and application-stage evidence.
15. The later two CPU-rate rows are normally interval reports; the first rate summary is since boot (process/memory point data can behave differently). Confirm tool/version semantics.
16. $180\%/4=45\%$. One uses a one-logical-CPU scale, another a four-logical-CPU time-budget scale. Verify both definitions before treating them as equivalent.
17. Costs ₹2.40 and ₹2.80; speedup $60/40=1.5\times$; time reduction $20/60\times100\%\approx33.33\%$. Cost increases ₹0.40 (approximately 16.67%). The faster option may be justified by requirements, not solely by CPU utilization.
18. Example hypotheses: a quota restricts service execution; or an I/O/remote dependency causes blocking. Request same-group entitlement/throttling and per-thread/runnable/blocked or stage-duration data aligned with the request symptom from authorized owners. Do not diagnose from one load observation. Escalate if real service impact, risk, missing authorization or privileged access is required.

### 12.3 Common misconceptions to correct

| Misconception | Correct interpretation |
|---|---|
| A CPU displaying 100% is automatically faulty. | It may be doing productive work; consider outcome, waiting, thermals and requirements. |
| Aggregate 25% means the CPU cannot limit performance. | A serial execution stream, affinity or quota can constrain progress at low aggregate usage. |
| Four logical CPUs equal four independent physical cores. | SMT and heterogeneous topology may change the relationship between scheduling slots and computation. |
| A process reporting 200% is impossible. | A one-CPU-normalized process metric can sum execution across several logical CPUs. |
| Linux load 6 means 6% CPU usage or six busy cores. | It is a smoothed count-related measure of runnable and uninterruptible activity. |
| Load above core count proves CPU exhaustion. | Blocking, metric scope and resource policy can explain the observation. |
| Linux I/O-wait is the application's measured disk latency. | It is a limited CPU accounting category, not per-request attribution. |
| High steal identifies the responsible host workload. | It can support a virtual execution opportunity hypothesis but does not identify a tenant or cause. |
| More vCPUs always provide more dedicated cores. | vCPU count is a guest scheduling view; entitlement and host execution may differ. |
| A quota of two CPUs means two reserved cores. | It is a nominal time limit/rate, not necessarily exclusive hardware placement. |
| 80% of quota periods throttled means 80% of elapsed time lost. | It is a count ratio, not a duration or throughput loss. |
| 100% CPU at two different frequencies means equal work. | Occupancy does not determine computational rate or useful output. |
| CPU percent is identical in all tools. | Scope, denominator, accounting, sampling and performance-relative definitions differ. |
| Adding more workers always improves performance. | Extra workers can compete for CPU and other resources and increase overhead. |
| Missing telemetry means no problem. | Missing telemetry is UNKNOWN; seek evidence or report uncertainty. |

## 13. Mastery verification and revision sheet

### 13.1 Closed-book mastery check

For each item, give a result and explain its interpretation, assumptions or scope. The purpose is to assess understanding rather than memorizing a percentage.

1. Draw a two-physical-core, four-logical-CPU SMT example and distinguish physical cores from software threads. Explain why four logical CPUs are not four independent physical cores.
2. Four logical CPUs are available for ten seconds; busy times are 10, 2, 0 and 0 CPU-s. Calculate all per-CPU values and the aggregate. Describe what the aggregate hides.
3. A process consumes 6 CPU-s in 3 s on four logical CPUs. Calculate CPU-equivalents and both normalizations. If the process is the entire workload of a two-CPU-equivalent group under the lesson's fixed-period assumptions, calculate quota-relative usage.
4. An eight-logical-CPU machine shows 12.5% aggregate utilization and a slow thread consuming one CPU-equivalent. Explain a plausible serial constraint and what evidence would distinguish it from an unrelated busy thread.
5. A four-logical-CPU Linux host reports load 6; another eight-logical-CPU host reports load 12 and high I/O-wait. Explain why neither load establishes a CPU-only bottleneck.
6. Explain why Linux I/O-wait is not a precise per-thread disk timer. Give a safe next check for I/O-related blocking.
7. A group with one CPU-equivalent entitlement consumes 5 CPU-s in a matched 5-second full-period window. It has 4 visible logical CPUs and 35 of 50 periods with throttling. Calculate visible- and quota-relative usage and the throttled-period fraction. Explain the distinction between count and duration.
8. Explain the difference between Linux load average, Windows aggregate Processor Time and the CPU category displays in macOS. State what must be known before comparing two values.
9. A CPU reports 95% execution-busy in two windows, but throughput drops from 120 to 90 correct results/s. Calculate the reduction and give two plausible explanations with missing evidence.
10. You are asked to intentionally overload a shared server to test its CPU saturation. Explain the permitted alternative, evidence label and stop/escalation decision under this lesson's contract.

### 13.2 Mastery answer guide

| Item | Required answer elements |
|---|---|
| 1 | Two physical cores, two logical contexts each; shared resources, variable SMT benefit; software threads scheduled onto logical CPUs. |
| 2 | 100%, 20%, 0%, 0%; 12/40 = 30% aggregate. A fully busy CPU is hidden by aggregation; workload attribution still needed. |
| 3 | 2 CPU-equivalents, 200% on one-CPU scale, 50% on visible scale, 100% on nominal quota scale given assumptions. |
| 4 | Possible serial execution constraint. Inspect target per-thread execution and stage progress, runnable wait and affinity/quota; aggregate cannot establish attribution. |
| 5 | Load includes runnable and uninterruptible work and is smoothed, not utilization. High I/O-wait plus high load makes blocked progress plausible. Need aligned task and workload/resource evidence. |
| 6 | It is an accounting signal with limitations; a blocked task does not execute on a CPU, and other work may execute. Request matched device/application and memory-pressure observations from an authorized owner. |
| 7 | 25% visible (5/20), 100% quota (5/5), 70% of periods (35/50); not percent of time throttled or throughput lost. |
| 8 | Linux load is smoothed task activity; Windows named aggregate Processor Time measures execution-time occupancy as defined by that counter; macOS categories have platform-specific semantics. Compare scope, time window, numerator, denominator and definition. |
| 9 | Reduction (120−90)/120 = 25%. Possible frequency/power variation, altered work per result or memory contention. Need matched workload and supporting data; no cause confirmed. |
| 10 | Do not generate overload or modify a shared system. Use supplied synthetic data or a safe, authorized read-only normal-activity observation. Stop if unauthorized or unsafe; escalate to the responsible owner. |

### 13.3 Lesson-level mastery gate

Suggested self-assessment: answer at least 8 of 10 mastery items correctly on the first attempt, then revisit and correct every missed item. Require correct answers to all ten on the subsequent attempt and correct completion of the three supplied cases. This is a lesson-level practice standard; it does not replace the later module assessment or project rubric.

Hard requirements: distinguish metric scope and denominators; never label synthetic data as observed; do not infer causal certainty without evidence; respect authorization and safety boundaries. A calculation mistake must be corrected with units and reasoning before marking mastery. If you cannot interpret load or CPU entitlement, repeat Sections 6–7 with new supplied numbers. If you cannot distinguish process and machine normalization, repeat Sections 4–5. If the optional observation is not performed, it does not prevent completion of the supplied learning path. Record your learning outcomes, errors, corrections and remaining questions in your existing private learning notes.

### 13.4 Formula and interpretation revision sheet

| Quantity | Formula or interpretation | Units / conditions |
|---|---|---|
| Per-logical-CPU execution-busy fraction | $B_i/T\times100\%$ | Busy CPU-s / elapsed s, same slot/window. |
| Nominal visible CPU time budget | $N\times T$ | CPU-s; fixed observed logical CPU set. |
| Aggregate execution-busy fraction | $\sum B_i/(N\times T)\times100\%$ | Percent; comparable accounting, same scope. |
| CPU-equivalents of process/group execution | $C/T$ | Average logical-CPU-time equivalents, not dedicated cores. |
| One-CPU-normalized usage | $C/T\times100\%$ | Can exceed 100%. |
| Visible-normalized process/group usage | $C/(N\times T)\times100\%$ | Fraction of fixed nominal visible CPU-time budget. |
| Nominal quota-equivalent rate | $Q/P$ | Quota and period in identical units, finite applicable quota. |
| Nominal quota budget | $(Q/P)\times T$ | CPU-s; fixed quota, matched full periods in these exercises. |
| Quota-relative group usage | $C_{group}/[(Q/P)\times T]\times100\%$ | Group scope; consider hierarchy, other restrictions and burst/window effects. |
| Fraction of periods with throttling | $n_{throttled}/n_{periods}\times100\%$ | Count fraction for supplied period definitions; not time stalled. |
| Counter-derived category percentage | $\Delta C_{category}/\Delta C_{total}\times100\%$ | Consistent nonoverlapping categories, valid deltas and positive total. |
| Correct throughput | Correct completed work / elapsed seconds | Work units/s; defined correctness and workload. |
| Latency ratio | Incident latency / baseline latency | Dimensionless; matching percentile and population. |
| Linux load average | Smoothed runnable/uninterruptible task activity | 1-, 5-, 15-minute time scales; not a CPU percentage. |

**Key engineering conclusion:** CPU utilization is not CPU performance, load average is not utilization, and logical CPU count is not guaranteed computational capacity. A trustworthy diagnosis combines defined metric scope, actual execution opportunity, workload outcomes, alternative hypotheses and evidence that can discriminate among them.

### 13.5 Transition to the next lesson

This lesson established CPU utilization, process and logical CPU accounting, load averages, runnable waiting and resource entitlement. The next theoretical lesson, `05-memory-usage-cache-pressure-and-swap-interpretation.md`, examines how memory availability, caches, reclaim, paging and swap influence application progress. CPU load can increase or useful CPU execution can decline during memory-related blocking; the next lesson adds the evidence needed to interpret those patterns.

Advanced scheduler tuning, kernel tracing, hardware performance counters, affinity configuration, changing control-group settings, production remediation and advanced parallel performance analysis remain outside the scope of this lesson. Complete the mastery check and wait for the next learning instruction.
