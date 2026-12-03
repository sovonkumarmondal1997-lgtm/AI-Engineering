# 07 — CPU, GPU, Storage and Resource Bottleneck Analysis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`

## 1. Purpose and learning outcomes

Imagine that a data preparation program was completing 99 operations every second yesterday. Today it completes only 64. The CPU is less than half busy on average, the GPU is almost idle and the disk is transferring more data than before. Which component should you upgrade? At this point the correct answer is that you do not have enough evidence to make a purchase or establish a cause. You first need to understand the workload, the definitions of the measurements and the dependencies between the resources.

In this lesson you will apply the system model and inventory from earlier capstone activities to performance reasoning. The objective is not to benchmark hardware, run a stress test, optimize a kernel or build an AI model. It is to connect observable resource behavior to a specific engineering requirement and decide what can safely be concluded. You will use the supplied Project 2 telemetry to practise comparing matched windows and may collect short read-only observations of an authorized machine during ordinary activity. A dedicated GPU is not required.

By the end, you should be able to:

- Distinguish installed capacity, accessible capacity, allocated resources, resource consumption, utilization, contention, saturation and workload performance.
- Explain how CPU scheduling, caches, memory pressure, storage requests, network transfers and GPU activity interact.
- Calculate latency ratios, throughput, error rates, IOPS, bandwidth conversions, memory occupancy and percentage changes with correct units and assumptions.
- Interpret CPU core and logical processor utilization, RAM availability and swap activity, storage latency and throughput, network RTT and goodput, GPU memory occupancy and activity.
- Distinguish theoretical peak rates from measured outcomes and recognize when quotas or virtualization change the relevant denominator.
- Build a five-resource comparison table using a metric dictionary and aligned windows.
- Rank competing bottleneck hypotheses, specify discriminating observations, and communicate uncertainty without asserting an unverified cause.
- Document actual observations separately from supplied cases, calculations and estimates, and explain when to stop an investigation.

Completing this worksheet does not certify live GPU profiling, real incident recovery or Stage 0 mastery. The assessment is about interpretation at foundational depth; live execution skills from other components retain their own evidence requirements.

## 2. Focused prerequisite review

| Upstream module | Recall | Use in this lesson |
|---|---|---|
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, SI and binary prefixes, arithmetic | Normalize rates and capacities |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, registers, instructions, cores, execution | Interpret processor activity and frequency |
| `05-Memory-Architecture-and-Hierarchy/` | Cache, DRAM, locality, bandwidth and latency | Explain waiting for data |
| `06-Storage-Devices-and-Data-Persistence/` | Storage capacity, IOPS, response time and persistence | Distinguish space from I/O performance |
| `08-Operating-Systems-and-Process-Management/` | Threads, scheduling and process states | Interpret runnable versus waiting work |
| `09-Operating-System-Memory-Management/` | Address spaces, paging, reclaim and swap | Interpret pressure and page movement |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Safe commands, shell scope and outputs | Collect read-only evidence |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Links, transport, RTT and application response | Interpret network goodput and delay |
| `14-Computer-Security-Privacy-and-Reliability/` | Authorization, least privilege, privacy and recovery | Constrain observations and redact data |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest distinction and quotas | Interpret effective resource limits |
| `16-GPU-and-AI-Accelerator-Architecture/` | Host/device memory, transfers, precision | Interpret accelerator activity and capacity |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Baselines, repeatability and hypotheses | Structure the investigation |
| `18-Developer-Workstation-and-Programming-Readiness/` | Trusted environment and tools | Avoid unnecessary installation or configuration |

Also bring your inventory from capstone 02, architecture diagrams from 04, exit-status and evidence practices from 05, and network trace from 06. An inventory tells you what is exposed to the environment; it does not tell you how fast a workload runs.

### 2.1 Diagnostic before starting

Answer without notes first. (1) Is 1 MB the same as 1 MiB? (2) Can one busy thread make an eight-logical-CPU system look mostly idle? (3) Is a page fault always a disk operation? (4) Can a disk with substantial free space respond slowly? (5) Does a local HTTP success prove remote Internet performance? (6) Does a GPU with allocated memory necessarily execute kernels? (7) Is a visible virtual CPU count a guaranteed CPU entitlement?

Check your reasoning: no; yes; no; yes; no; no; no. Explain each answer, not just yes/no. If you cannot explain one, revisit the corresponding module in the table and your earlier capstone evidence. No need to repeat every lesson.

## 3. What performance actually means

### 3.1 Start with a workload and an objective

A workload is a defined set of operations performed by a system: for example, reading and transforming 6,000 synthetic records with a particular input format and number of workers. Define input size, offered rate, output correctness, concurrency, software version, environment scope and measurement window before comparing runs. A performance objective states acceptable outcomes under those conditions. It might require a minimum successful throughput, a maximum latency and an error limit. A latency improvement achieved by silently dropping work is not a successful optimization.

| Term | Meaning | Example (SYN) |
|---|---|---|
| Capacity | Amount or maximum service capability under specified conditions | 16 GiB RAM; a link rated 1 Gbit/s |
| Accessible capacity | Resource the current environment can actually address/use, subject to limits | Container with a 4 GiB memory ceiling |
| Allocation | Resource assigned, reserved or requested under a particular mechanism | 6 GiB of device memory allocated |
| Consumption | Amount actually used according to a metric definition | 3 GiB resident memory for a process |
| Utilization | Fraction of a defined capacity or time that is occupied or busy | CPU busy 40% over an interval |
| Contention | Multiple demands compete for a shared resource | Threads waiting for a CPU |
| Saturation | Demand approaches or exceeds effective service capability, creating waiting or constrained progress | I/O queue and rising request delay |
| Bottleneck | Resource or dependency that limits the workload objective in the present conditions | Slow input preparation limits inference rate |
| Performance | Observed speed, work completed and correctness under defined conditions | 99 correct results/s, p95 95 ms |

Capacity and utilization are not interchangeable. A memory pool can be almost full yet have reclaimable pages; a busy processor can be performing useful work without a problematic queue; a slow external dependency can limit throughput while all local resources look lightly used. Bottlenecks depend on workload and objectives and can move after a change.

### 3.2 A simplified processing pipeline

```text
                   System RAM / page cache
                         ^       |
                         |       v
Storage / file read --> CPU preparation --> host/device transfer --> GPU compute
        ^                     |                      |                   |
        |                     v                      v                   v
 Network input          scheduler / caches       interconnect       device memory
        |                                                                |
        +-------------------- output / response <------------------------+

             Each arrow is a possible data or dependency path.
             CPU-only workloads omit the accelerator path entirely.
```

This is a conceptual discrete-GPU workload, not a physical wiring diagram. Data can be cached, overlap between stages or bypass a stage. The CPU may be decoding records, the storage device may be supplying input, the OS may be scheduling threads or reclaiming memory, and the accelerator may be waiting for the next prepared batch. The diagram helps locate questions: which stage waits? For which data? For how long? Is that wait delaying the required output?

A queue is waiting work. If an input stage offers 100 records/s and a subsequent stage can complete only 80 records/s, under a simplified steady no-drop model the backlog grows by 20 records/s. In 10 seconds that is 200 additional records. This is an illustrative calculation, not a recommendation to generate overload. Real systems may apply backpressure, reject requests, time out or vary service rate. Those effects must be counted, not ignored. End-to-end latency can include both service and waiting time.

## 4. Mathematical tools for comparing measurements

Use exact units in your evidence. A byte is eight bits. Decimal kB, MB and GB use powers of 1,000; KiB, MiB and GiB use powers of 1,024. A rate is not a capacity: MiB/s and MiB describe different quantities. Keep intermediate precision, round only the final displayed answer, and label rounding. Do not infer the unit from a tool's abbreviation without checking its definition.

### 4.1 Throughput, successful throughput and error rate

For a measurement window of duration T seconds, N completed operations gives throughput N/T operations/s. Define what counts as completion. If S are successful and F failed, successful throughput is S/T, and the error fraction among completed operations is F/(S+F). Multiply by 100 for percent. Offered operations may differ from completions because of queues or rejected work; choose and state the denominator rather than assuming equality.

**Worked example (CALC):** 600 tasks complete in 30 s. Throughput = 600 / 30 = 20 tasks/s. If 570 were correct, successful throughput is 570/30 = 19 tasks/s, and error fraction is 30/600 = 5%. The original 20 tasks/s alone hides incorrect outcomes.

### 4.2 Latency and percentiles

Latency is elapsed time for a defined operation from specified start to finish. Use ms or s. A request might spend 10 ms receiving service and 40 ms waiting: end-to-end time in this simple sequential example = 50 ms. Overlapped stages do not necessarily add this way.

The arithmetic mean is sum of observed latencies divided by observation count. A percentile describes the distribution rather than the average. For a simple nearest-rank example, sorted latencies (ms) are 10, 11, 12, 13, 14, 15, 16, 17, 18, 100. Rank = ceiling(0.95 × 10) = 10, so p95 is 100 ms by this particular method. Mean = 226/10 = 22.6 ms. Other percentile conventions may interpolate; record the method if known. A mean can conceal slow responses. Never average unrelated p95 values to reconstruct an overall p95; that requires suitable underlying distributions or observations.

### 4.3 Data transfer and link rates

Rate = transferred amount / elapsed time. With decimal units, 200 MB in 4 s gives 50 MB/s. Multiply by 8 bits/byte: 400 Mbit/s. This is the roadmap example. If instead 200 MiB is moved, the result is 50 MiB/s = 419.4304 Mbit/s, because 1 MiB = 1,048,576 bytes. At an achieved constant rate of 50 MB/s, transferring 1 GB of payload would take 1,000/50 = 20 s, ignoring changes in rate and overhead outside the measured payload. If only a link's peak rate is known, the calculation is a lower-bound idealization, not a measured transfer time.

### 4.4 IOPS, request size and response time

IOPS = completed I/O operations / seconds. For uniform operations measured at the same layer and window, bytes/s = IOPS × bytes/operation. If 2,000 reads of 4 KiB complete in 2 s, IOPS = 1,000; transfer rate = 1,000 × 4 KiB/s = 4,000 KiB/s = 3.90625 MiB/s. With 64 KiB per operation at the same IOPS, the hypothetical throughput is 62.5 MiB/s. Real IOPS may change with request size, randomness, concurrency, caching and device characteristics; the second example is conditional arithmetic, not a prediction. An application read may be satisfied by cache or split into multiple device requests, so application operations and disk IOPS differ.

### 4.5 Occupancy, percentage-point change and relative change

For an explicitly defined used amount U and total C in the same units, occupancy = 100 × U/C. A synthetic discrete GPU with 6 GiB used of 8 GiB has 75% reported memory occupancy; it does not establish GPU compute activity. If CPU busy changes from 38% to 46%, the absolute change is +8 percentage points; the relative change is (46−38)/38 × 100 ≈ 21.05%. For successful rate decreasing from 99 to 64 tasks/s, relative change = (64−99)/99 × 100 ≈ −35.35%. A ratio of incident to baseline is 64/99 ≈ 0.6465. If baseline is zero, relative change is undefined; report an absolute change instead. Never invent a percent increase from zero.

### 4.6 Measurement quality

Record metric source and definition, unit, sampling duration, timestamp/timezone, workload and scope. A gauge is a value at a point in time (e.g., available memory); a cumulative counter counts events or bytes over time; a rate derives from changes across intervals. For a counter moving from 8,000,000 bytes to 11,000,000 bytes over 3 s, rate = 1,000,000 B/s = 1 MB/s. A counter reset or wrap invalidates a naive subtraction; record the reset and use a valid interval. An interval average may hide spikes. Two brief snapshots of a changing workload cannot establish a controlled before/after experiment. Missing values are unknown, not zero.

## 5. CPU resource interpretation

A CPU executes instructions in threads that the OS schedules onto available logical processors. A physical core may expose multiple hardware threads, and virtual CPUs are scheduled over host resources. CPU usage is typically calculated from accounting of processor time over an interval; exact definitions differ by tool, including treatment of idle, I/O wait, guest and steal time. Record the definition shown rather than treating every percentage as identical.

### 5.1 Aggregate utilization versus a single-thread limit

Simplified example: eight logical processors have equal accounting intervals of 10 seconds. One is busy for the entire interval and seven are idle. Busy logical-CPU time = 10 CPU-seconds; available accounting time = 8 × 10 = 80 CPU-seconds; aggregate busy percentage = 10/80 × 100 = 12.5%. One serial thread may limit its workload even though total CPU activity is low. This does not imply all cores or SMT threads have identical processing capability. A process-specific percentage may use a single-CPU denominator or a system-wide denominator; values above 100% in some tools can represent multiple busy logical CPUs.

If a machine has eight visible CPUs but the workload has a hypothetical quota of two CPU-equivalents, effective permitted CPU time may be much smaller. Example: a cgroup v2 CPU bandwidth budget of 200,000 microseconds per 100,000 microsecond period corresponds to 2 CPU-equivalents of aggregate runtime for that cgroup in the simplified calculation. CPU affinity, ancestor limits, contention, period behavior and scheduler configuration can further restrict actual execution. Do not edit limits. A quota does not dedicate two physical cores.

### 5.2 Clock frequency and achieved speed

Clock frequency is cycles per second, not instructions per second. Under a simplified model, instructions/s ≈ cycles/s × average instructions/cycle. If a hypothetical processor maintains 2 GHz and 1.5 instructions/cycle on a particular stream, the illustrative rate is 3 billion instructions/s. At the same frequency but 0.5 instructions/cycle, it is 1 billion instructions/s. Instruction mix, cache misses, dependency stalls, architecture, vectorization and power/thermal limits affect achieved performance. An instruction rate is not directly a task rate. Comparing processor GHz alone cannot select the best workstation.

### 5.3 Interpreting possible CPU constraints

| Signal | Possible interpretation | Evidence to request, not an automatic conclusion |
|---|---|---|
| High busy time, stable successful throughput and acceptable latency | Useful work; system currently meets objective | Offered rate, correctness and headroom trend |
| One logical CPU highly busy, aggregate low | Serial work, affinity or one hot thread | Per-thread/per-core activity for authorized workload |
| Low busy, high latency | Waiting on I/O, synchronization, quota or remote dependency | Scheduler waits, resource delays, scoped timings |
| Rising runnable queue and CPU pressure | Work waiting for CPU time | Same-window queue/pressure, entitlement and task latency |
| High frequency changes | Power/temperature policy or changing workload | Supported device-specific thermal/clock observations; no tuning |

CPU utilization is not a measure of how many useful instructions were completed. On Linux, I/O wait accounting is not the percentage of an individual process's time blocked; a runnable queue and pressure measurements describe other aspects of contention. Avoid fixed universal CPU thresholds. The workload target and matched evidence matter.

## 6. Memory resource interpretation

System memory is a finite physical resource shared by programs, the kernel, caches and device allocations. Virtual address space is not physical RAM. Pages may be resident, reclaimed, shared or swapped. Memory bandwidth is the rate of data transfer; memory latency is time to access data. A workload can have sufficient RAM capacity but still wait for memory bandwidth or access latency. Capacity upgrades do not automatically fix locality problems.

### 6.1 Available memory versus application usage

A 16 GiB RAM system reports 2 GiB available. The arithmetic complement is (16−2)/16 × 100 = 87.5%. But that is not evidence of 87.5% application memory usage: the available field is an OS-specific estimate of usable headroom that may include reclaimable cached memory, and kernel/reserved/shared accounting differs. Do not add the RSS of all processes to estimate unique physical memory; shared pages may be counted more than once. Linux `free` available estimates memory available for starting new applications without swapping; it is not simply the completely unused memory field. macOS Memory Pressure combines several memory conditions; Windows displays its own definitions for available, committed and cached memory. Do not force identical semantics across platforms.

### 6.2 Reclaim, page faults and swap

```text
New or growing allocation request
              |
     OS attempts to provide pages
              |
      +-------+--------+
      |                |
Available frames    Limited headroom
      |                |
Continue         reclaim / possible paging / waiting
                       |
           delays or allocation failure possible
```

This simplified diagram omits many OS implementation details. Not all page faults read storage; a mapping may be resolved without disk. Swap usage is an amount, while swap-in/out rates describe movement per time. A nonzero swap allocation can remain from earlier activity even if current paging is quiet. Sustained swapping combined with low availability and delays can support a memory-pressure hypothesis, but attribution to the relevant process and device needs evidence. A system without swap can still be under memory pressure or fail allocations.

### 6.3 Pressure and memory limits

Linux Pressure Stall Information (PSI), when supported, describes time during which tasks are stalled for CPU, memory or I/O resources. `some` concerns periods when at least some tasks are stalled; `full` describes periods with all relevant non-idle tasks stalled, where meaningful for the resource/scope. System-level CPU `full` is not a useful general measure (kernel implementations report zero for compatibility). The avg10, avg60 and avg300 fields are recent-window percentages of stall time; `total` is cumulative stall time in microseconds. These are not memory occupancy, CPU utilization or disk bandwidth. Use supplied values unless the relevant paths are already authorized. Never write to pressure or cgroup control files.

If a cgroup memory limit is 4 GiB and its accounted memory is 3.5 GiB, the simple arithmetic headroom is 0.5 GiB, not a guarantee that another allocation of that size succeeds. Cache reclaim, accounting, overhead and ancestor constraints affect what is possible. Host available RAM is not sufficient to determine a guest's memory headroom.

## 7. Storage resource interpretation

A filesystem reports space for storing files, while a block device or storage service reports I/O activity. They may refer to different layers and scopes. Filesystem free space is not transfer bandwidth, response time, device health or proof of durable backup.

When a read is not served from cache, a request may be sent through filesystem and device layers. It may wait for preceding requests, be serviced by hardware or a virtual storage service, and complete later. An approximate sequential model is response time = queue wait + service time. Actual parallel devices overlap operations and have multiple queues.

| Metric | Unit | What it helps answer | What it cannot establish alone |
|---|---|---|---|
| Filesystem available space | GiB or bytes | Can more data fit in this filesystem? | How quickly it is read or written |
| Throughput | MiB/s or MB/s | Bytes moved per interval | Whether delays meet a target |
| IOPS | operations/s | Frequency of completed I/O | Request size, usefulness or durability |
| Mean I/O latency | ms | Typical delay at the measured layer | Worst-case delay or application latency |
| Queue depth | requests (average or point value) | Outstanding work at that layer | Whether a particular queue size is harmful |
| Device busy-time indicator | % | Time a device is reported active | Maximum throughput for parallel SSDs or arrays |

If storage throughput rises from 40 MiB/s to 90 MiB/s while successful application throughput falls, extra traffic may be paging, retries, temporary files or other work rather than useful output. Do not interpret more bytes moved as automatic improvement. Cache hits can reduce actual device traffic; write-back caches can acknowledge work before permanent persistence, depending on APIs and device behavior. A single storage statistic cannot prove failure or durability.

A Linux `iostat` extended report, when installed and authorized, may show `await` (average request time including queue/service at its measured layer), `aqu-sz` (average outstanding queue length), rates and `%util`. High `%util` is not a universal indicator of exhausted capacity on devices handling parallel I/O. Do not assume units or report semantics are identical to Windows or macOS. The optional read-only observation below does not require installing iostat.

## 8. Network and GPU resource interpretation

### 8.1 Network metrics

Network link bandwidth is the nominal data-carrying rate under specified conditions; achieved throughput is actual transfer rate at a defined layer; goodput is useful application payload delivered per unit time (excluding protocol overhead and retransmitted bytes when so defined). Round-trip time (RTT) is elapsed time for a probe to travel to an endpoint and its reply to return. Application latency can include DNS resolution, connection establishment, TLS negotiation, server queueing and processing, and data transfer. A low RTT to one endpoint does not prove that all application dependencies respond quickly.

If a 100 Mbit/s nominal link delivers useful application payload at 80 Mbit/s, the payload rate is 10 MB/s and the ratio to nominal link speed is 80%. That ratio is not necessarily interface utilization: other traffic and overhead might consume remaining capacity. Do not use an external speed test or large download for this lesson. Use supplied network data or existing authorized monitor rates. Do not capture packets, scan devices or alter proxy/firewall settings.

### 8.2 GPU memory occupancy, activity and achieved computation

A discrete accelerator often receives prepared data from host memory through an interconnect and performs parallel computation using device memory. Integrated or unified-memory architectures differ; do not add shared memory to host RAM as though it were a separate pool. A model may fit in memory but run slowly because data arrives late, kernels are small, computation is inefficient or software selects a CPU fallback. More VRAM can support larger workloads but does not remove all delays.

| Metric | Interpretation |
|---|---|
| Used/total device memory | Capacity occupied according to vendor reporting; includes allocations beyond useful model weights depending on implementation |
| GPU busy/active time | Vendor-defined fraction of a sampling interval with activity; NVIDIA's kernel-active metric does not measure fraction of all arithmetic units occupied |
| Memory activity | Vendor-defined measure of device memory accesses over time; not automatically capacity occupancy or achieved bytes/s |
| Achieved bandwidth | Bytes transferred/s at a specified interface or memory layer |
| Theoretical compute peak | Specification under defined precision and operation counting assumptions |
| Achieved application throughput | Correct examples, tokens or operations/s for the actual workload |

For a synthetic GPU reporting 6/8 GiB memory occupied and 20% kernel-active time, the 75% memory occupancy and 20% activity are both possible. The latter does not prove that 80% of performance remains available. An active-time metric may count time with at least one kernel running; it says little about useful arithmetic per clock or memory stalls inside the kernel. Device reporting may be unavailable or differ with virtual partitioning, driver or OS. Record `not observed` when unsupported.

### 8.3 Host-device transfer and theoretical peak

For an illustrative 2 GB transfer over an achieved 8 GB/s interconnect rate, transfer time = 2/8 = 0.25 s assuming a constant rate and ignoring other delays. If a theoretical accelerator rating is 20 TFLOP/s and a hypothetical workload achieves 5 TFLOP/s under comparable precision and operation counting, achieved/peak = 25%. This does not mean the other 75% is recoverable by optimization or that task throughput will quadruple. Real data transfers and execution may overlap; memory bandwidth, precision, batch size, operation mix, software compatibility and thermal/power conditions affect results. No benchmark was performed for these synthetic examples.

## 9. Safe observation tools and measurement procedure

### 9.1 Authorization and stop conditions

Use only a device and environment you are permitted to inspect. Prefer the supplied case for incident comparisons: there is no need to make your own computer slow. Do not create high CPU load, fill RAM or disks, exhaust VRAM, run large network transfers, install unapproved software, alter firmware, overclock, change quotas, close other people's processes, disable security or access production logs. Use ordinary privileges. If access is denied, a device is managed, the tool is missing, an unexpected warning appears or the system already seems distressed, stop and record the reason. Do not bypass controls. Use only synthetic inputs, and avoid capturing device serials, hostnames, user names, MAC/IP addresses, file paths, customer data or credentials. A read-only tool still exposes information and consumes a small amount of resources.

### 9.2 Platform selection

| Resource | Linux (if already installed) | Windows | macOS |
|---|---|---|---|
| CPU | `vmstat 1 3`, desktop system monitor | Task Manager → Performance → CPU (logical processor graph if available) | Activity Monitor → CPU |
| RAM | `free -h`; `vmstat 1 3` | Task Manager → Performance → Memory | Activity Monitor → Memory and Memory Pressure |
| Storage | `df -h .` for space; optional `iostat -x -y 1 3` for I/O | Settings storage; Task Manager → Performance → Disk | Storage settings; Activity Monitor → Disk; `df -h .` for filesystem space |
| Network | Existing authorized desktop/interface monitor | Task Manager → Performance → relevant interface | Activity Monitor → Network |
| GPU | Vendor's installed supported read-only utility | Task Manager → Performance → GPU if supported | Activity Monitor GPU History if supported; System Information for inventory |

GUI labels and counters vary with OS version and hardware. Windows Task Manager engine graphs and NVIDIA utilization do not necessarily share a definition. macOS shared memory and GPU reporting differ from discrete-device VRAM. Use local help and record the actual field, denominator and time interval. Do not collect broad logs or install an agent solely for this exercise.

### 9.3 Optional Linux read-only commands

Run separately in your authorized lab directory, after confirming availability. These examples inspect the environment, not a workload benchmark. Use the corresponding tool version and its documentation to interpret output.

```sh
free -h
```

Record total, available and swap used/total with exact displayed units. Do not infer per-process usage. The human-readable output rounds values.

```sh
df -h .
```

Record size and available space of the filesystem containing the current directory; redact mount paths. On common GNU implementations `-h` uses powers of 1024; check local implementation. This is not a disk latency measurement.

```sh
vmstat 1 3
```

This produces a bounded series of three reports, with a one-second interval. On typical Linux procps, the initial rate/CPU report is averaged since boot, whereas later rate reports are interval-based; process and memory fields are instantaneous. Exclude the initial rate report from an interval comparison. Check the local unit conventions for swap and block rates. Record only relevant CPU, runnable and swap fields. Do not confuse I/O wait with per-process latency.

Optional, only if already installed and supported:

```sh
iostat -x -y 1 3
```

For sysstat, `-x` requests extended statistics and `-y` omits the initial since-boot report when interval reporting is used. Read local help before executing. Record the relevant device aliases and unit definitions. If unavailable, use supplied storage metrics rather than installing it.

On a supported NVIDIA installation only, a bounded query is:

```sh
nvidia-smi --query-gpu=memory.total,memory.used,utilization.gpu --format=csv
```

Check `nvidia-smi --help-query-gpu` if the fields are not supported; do not change drivers, clocks, power or device modes. The one-time utilization reading reflects the vendor's sample interval, not the entire investigation window. GPU memory may use MiB in the displayed output. Do not substitute zero for N/A or for an absent utility.

### 9.4 Optional live snapshot procedure

1. Bring your capstone 01 authorization charter and capstone 02 inventory. Confirm current OS, scope (host, guest, container or uncertain), tool availability and permission.
2. Define a limited observation objective, e.g. describing normal existing desktop activity for up to 30 seconds. Do not start a new intensive workload. If no live access is appropriate, skip the live observation and proceed to Section 10.
3. Record date/time/timezone, OS and tool versions if already known, workload description, scope and any known quotas. Record the observation start and end and the refresh/interval settings for each field.
4. Choose minimal fields from the platform table. Use the read-only commands or approved GUI. If their windows differ, report those windows separately rather than claim a single simultaneous data set. For an ordinary activity snapshot there may be no comparable baseline or incident; write `not available` rather than manufacture one.
5. Label the observed values OBS, with actual command execution records RUN where relevant. An example or expected value is not an observation. Do not paste complete system output into a public report.
6. Compare what the snapshot supports against its limitations. Close only monitoring windows you opened; bounded commands end normally. No service/configuration changes are part of this lesson.

A sample of ordinary resource behavior can demonstrate interpretation of live metrics, but cannot diagnose a hypothetical incident on your machine or establish the maximum achievable throughput.

## 10. Guided investigation — the supplied five-resource case

### 10.1 Problem statement and acceptance criteria

This case uses the original roadmap's Project 2 packet P2. Every input below is supplied synthetic evidence (SUP), not an actual workstation measurement. This is guided metric interpretation; the later incident report and independent project will address the broader timeline, cause analysis and recovery plan. Do not execute any configuration changes described by this scenario.

A hypothetical data preparation workload processes the same input size at the same offered rate in three consecutive 60-second windows. A worker configuration changes from 2 to 12 before the incident and is restored to 2 in the simulation. The workload objective is:

- At least 90 successful operations/s.
- p95 completed-operation latency at most 120 ms.
- Error rate at most 2% of completed operations.

These thresholds belong to this educational scenario, not universal service requirements. The supplied numbers aggregate a window; they are not individual samples. The supplied latency definition is consistent across windows; its percentile algorithm is not specified. No actual load should be generated to reproduce these values.

### 10.2 Original supplied data (SUP)

| Metric | Unit and scope | Baseline | Incident | Recovery |
|---|---|---:|---:|---:|
| Offered operations | operations/s, workload | 100 | 100 | 100 |
| Successful operations | operations/s, workload | 99 | 64 | 98 |
| Failed operations | operations/s, workload | 1 | 36 | 2 |
| p95 completed-operation latency | ms, workload | 95 | 420 | 110 |
| CPU busy | %, host | 38 | 46 | 39 |
| Available RAM | GiB, host OS estimate | 6.0 | 0.5 | 5.8 |
| Swap-in rate | MiB/s, supplied workstation metric | 0 | 32 | 0 |
| Mean disk I/O latency | ms, supplied storage scope | 3 | 48 | 4 |
| Disk throughput | MiB/s, supplied storage scope | 40 | 90 | 42 |
| Network RTT | ms, supplied endpoint | 18 | 19 | 18 |
| Network payload throughput | Mbit/s, supplied workload metric | 12 | 11 | 12 |
| GPU memory used/total | GiB, synthetic discrete device | 1/8 | 1/8 | 1/8 |
| GPU busy | %, supplied device metric | 4 | 4 | 4 |

All three windows are comparable in duration, offered workload and stated input size. Other properties (hardware quota, other users, disk operation mix, per-process memory, detailed endpoint timing, exact counter aggregation) are unknown unless specified. Do not fill those gaps with plausible-looking numbers.

### 10.3 Attempt the investigation before reading the worked interpretation

1. Create a metric dictionary. For each row record metric meaning, unit, source type, scope, interval and missing definitions. Use the previous sections to distinguish amount, rate, utilization and latency.
2. Compute successful/failed totals and error rate for each window. Check whether offered operations equal completed operations in this specific case.
3. Calculate the latency ratio, successful throughput change, CPU percentage-point change, disk latency ratio, device memory occupancy and at least one memory-related calculation.
4. Mark whether each window meets all three workload requirements. Explain why recovery must satisfy workload behavior, not merely lower CPU or disk activity.
5. Build the five-resource comparison using the same baseline, incident and recovery values. Add interpretations and unknowns. Plot or sketch trends with labels and units; do not use a shared numerical axis for incompatible units.
6. Rank two competing resource hypotheses at minimum; include a third alternative involving the external dependency. For each, list supporting and contradicting/weakening evidence and one safe observation that would discriminate it. Do not assert a confirmed root cause.

### 10.4 Worked calculations (CALC derived from SUP)

**Operation totals.** Multiply each rate by 60 s; the packet assumes consistent window-average rates. Baseline: 99 × 60 = 5,940 successes and 1 × 60 = 60 failures. Incident: 64 × 60 = 3,840 successes and 36 × 60 = 2,160 failures. Recovery: 98 × 60 = 5,880 successes and 2 × 60 = 120 failures. In all three windows 6,000 operations complete, matching the offered count in this supplied case. In a real queueing system those totals need not match.

Error rates = 60/6,000 = 1%, 2,160/6,000 = 36%, and 120/6,000 = 2%, respectively. The incident error rate rises 35 percentage points from baseline. The recovery error rate equals the case's limit, so it passes that criterion but has no margin to spare.

**Latency ratio.** 420 ms / 95 ms = 4.421052… ≈ 4.42. The incident p95 is about 4.42 times the baseline, an increase of (420−95)/95 × 100 ≈ 342.11%. These are different ways of expressing the same change. Recovery p95 = 110 ms, which remains 15 ms above baseline but within the 120 ms target.

**Success rate.** Incident minus baseline = 64−99 = −35 operations/s. Relative drop = 35/99 × 100 ≈ 35.35%. Recovery = 98 operations/s, one below baseline and eight above the minimum target. No claim of identical baseline behavior is warranted.

**CPU.** 46−38 = +8 percentage points, not +8% relative. The host aggregate rose but did not establish a processor limit.

**Memory.** Available RAM falls from 6 to 0.5 GiB, an absolute decline of 5.5 GiB and a relative decline of 5.5/6 × 100 ≈ 91.67%. Total RAM and process usage were not supplied. Swap-in increases from zero to 32 MiB/s; the percentage increase is undefined. Assuming a 60-second average, 32 × 60 = 1,920 MiB of swap-in traffic, not 1,920 MiB of unique pages or proof that all of it belongs to this workload. A page could be moved repeatedly.

**Storage.** Mean I/O latency ratio = 48/3 = 16; absolute increase = 45 ms. Disk transfer rate rises by 50 MiB/s, or 125% relative to the 40 MiB/s baseline. The amount transferred during the incident under the stated average is 90 × 60 = 5,400 MiB. This could include nonproductive traffic. IOPS and request-size distribution are not supplied, so they cannot be calculated uniquely.

**Network.** RTT increases by 1 ms; payload throughput falls by 1 Mbit/s (about 8.33% relative). Those small changes in the supplied summaries provide weaker support for a large path-latency increase than the memory/storage observations, but do not exclude remote application processing or an unsampled network issue.

**GPU.** Reported memory occupancy is 1/8 × 100 = 12.5% in all windows. Activity is 4% throughout. The packet does not show a new GPU capacity or active-time constraint. It also does not prove that GPU execution is optimal or even needed by the data preparation program.

| Requirement | Baseline | Incident | Recovery |
|---|---|---|---|
| Successful rate ≥ 90/s | 99 — met | 64 — not met | 98 — met |
| p95 ≤ 120 ms | 95 — met | 420 — not met | 110 — met |
| Error rate ≤ 2% | 1% — met | 36% — not met | 2% — met |
| All three | Met | Not met | Met in the supplied window |

Recovery in a single supplied window is not proof of sustained performance recovery in a real system. These are calculations on supplied values, not successful real remediation.

### 10.5 Five-resource interpretation worksheet — worked example

All raw values are SUP; changes are CALC. All comparisons refer to the three 60-second windows. The CPU metric is host aggregate; memory is an OS availability estimate and swap rate; storage and network layer attribution are limited to the supplied scope; GPU refers to the synthetic device. For actual evidence, record more precise scope and definition when available.

| Resource | Metric (unit) | Baseline → Incident → Recovery | Incident change | Interpretation | Important unknown |
|---|---|---|---|---|---|
| CPU | Busy (%) | 38 → 46 → 39 | +8 pp | Aggregate increase, not a demonstrated CPU bottleneck | Per-core and per-thread activity, quota, waits |
| Memory | Available (GiB); swap-in (MiB/s) | 6 → 0.5 → 5.8; 0 → 32 → 0 | −5.5 GiB; +32 MiB/s | Consistent with pressure and paging | Per-worker memory, page attribution, reclaim stalls |
| Storage | Mean latency (ms); throughput (MiB/s) | 3 → 48 → 4; 40 → 90 → 42 | +45 ms; +50 MiB/s | More device activity accompanied by slower responses | Queue/service times, operation sizes, paging versus other I/O |
| Network | RTT (ms); payload rate (Mbit/s) | 18 → 19 → 18; 12 → 11 → 12 | +1 ms; −1 Mbit/s | No comparably large shift in the supplied averages | Remote processing, loss, retransmits, timing distribution |
| GPU | Used (GiB of 8); busy (%) | 1 → 1 → 1; 4 → 4 → 4 | No change | Little supplied evidence of a changed GPU bottleneck | Whether workload uses GPU, transfer times, kernel timings |

`pp` means percentage points. Include a workload row in the full report: successful rate 99 → 64 → 98 operations/s, p95 95 → 420 → 110 ms, error rate 1 → 36 → 2%. The resource table explains possibilities; the workload row defines impact.

### 10.6 Annotated trend — separate units, same sequence

```text
SUP values, equal 60-second windows      Baseline | Incident | Recovery
Successful operations/s                    99    |    64    |    98
Available RAM (GiB)                         6.0   |     0.5  |     5.8
Swap-in rate (MiB/s)                         0     |    32    |     0
Disk mean latency (ms)                       3     |    48    |     4
p95 workload latency (ms)                  95    |   420    |   110

Incident: success and RAM availability fall; paging and latency rise.
Recovery: directions reverse, but not every value returns to baseline.
```

This is a sequence of interval summaries, not a high-resolution time series. It does not show the exact moment that one signal changed relative to another within the window. A drawn line between values is illustrative, not proof of continuous change.

### 10.7 Hypothesis ranking and discriminating evidence

A hypothesis is a testable explanation, not an observation. Confidence here is qualitative and refers only to the supplied packet, not a statistical probability.

| Rank | Hypothesis | Supporting evidence | Weakening evidence or limitations | Safe next observation (if authorized or supplied) |
|---:|---|---|---|---|
| 1 | More concurrent workers increased memory demand, causing pressure and paging that contributed to I/O delay | Configuration 2→12, low available RAM, higher swap-in and disk delay; reversal in recovery | No per-worker memory or paging attribution; other changes unverified | Compare per-worker memory, pressure and paging attribution within matched windows; verify config revision |
| 2 | Independent storage delay or other I/O contention slowed the workload | Disk mean latency 16× baseline; higher bytes/s | Reversal alongside memory and worker change suggests a connected mechanism; no queue/service breakdown | Request same-window queue depth, service timing, I/O attribution and storage health evidence from owner |
| 3 | External network/application dependency became slow | Workload latency increases and useful payload rate declines | RTT changes only 1 ms in supplied summary, but server timing and tails absent | Request scoped dependency timing and error evidence; do not scan or alter security controls |

CPU single-thread limitation or a quota can be additional alternatives, not ruled out by 46% host aggregate. GPU memory exhaustion is weakly supported given unchanged reported occupancy; unsupported activity and device-side timings remain unknown. The strongest explanation is a memory-related mechanism contributing to storage delay, not a verified independent hardware failure or a confirmed sole cause.

```text
Worker count increases (SUP)
         |
         | hypothesized: more concurrent memory demand
         v
Lower available RAM + swap-in increases (SUP)
         |
         | hypothesized: paging contributes to storage traffic/wait
         v
Higher disk latency (SUP)
         |
         | hypothesized: delays contribute to workload timeouts
         v
Lower successful throughput + higher p95 and error rate (SUP)
```

The arrows are candidate causal relationships. The supplied recovery reversal and configuration timing make the hypothesis more plausible, but do not isolate every factor. If RAM availability recovered but application latency remained 420 ms, the workload would still fail; examine disk and dependency timing rather than claiming complete recovery. Later component 08 develops the incident report and recovery methodology. Do not enact the hypothetical configuration change on a real system.

## 11. Engineering trade-offs and common mistakes

| Possible engineering choice | Potential benefit | Cost, risk or limitation |
|---|---|---|
| More parallel workers | Greater throughput when independent work and spare resources exist | Memory overhead, scheduling, contention, I/O queueing |
| Larger batches | Better amortization and accelerator activity in some workloads | Higher memory use and waiting time; tail latency may rise |
| More RAM | Less capacity pressure for some workloads | Purchase/power cost; does not fix serial compute or remote delay |
| Faster storage | Lower I/O delay when the workload is storage-limited | Cost, compatibility and unchanged non-storage constraints |
| More VRAM | Larger model or batch fits under assumptions | Does not solve CPU preparation, network or transfer stalls |
| More compute capacity | Greater service rate when compute is limiting | Power, thermal and software support limits; may shift bottleneck |
| Caching/reusing data | Reduce repeat I/O and latency | Memory consumption, stale data and correctness constraints |
| Remote compute | Access to different hardware and scaling options | Transfer overhead, authorization, billing and operational complexity |
| More frequent measurements | Reveal transient spikes | Observation/storage overhead and privacy exposure |

These are conceptual choices for reasoning, not instructions to perform upgrades or tuning. For an AI workload, an apparent GPU bottleneck may actually be an input pipeline delay. For backend applications, an external dependency may dominate response time while local CPU utilization is low. For DevOps and data engineering, a queue and high error rate may matter more than raw resource busy time. Engineering judgment begins with the objective, identifies a limiting mechanism, and compares safe alternatives. A faster stage may expose the next limitation; optimizing one metric in isolation can degrade another.

Common mistakes and corrections:

- Treating available memory as free RAM or its complement as application usage: use the actual OS definition and process/accounting evidence.
- Comparing a GPU's memory-used percentage with its kernel-active percentage: record both separately and distinguish activity from achieved work.
- Calling `df` a disk benchmark: it reports filesystem space, not IOPS or latency.
- Comparing a since-boot average with a one-second incident sample: align windows, or report that comparison is invalid.
- Calling every busy resource saturated: use waiting, latency, achieved work and scope to assess impact.
- Treating low RTT as proof of a fast application: request dependency timing and application-level errors.
- Claiming an upgrade is necessary from synthetic evidence: use the case for reasoning, not a purchasing decision.
- Concluding causal proof from a correlated pair of metrics: seek a safe discriminating observation and acknowledge alternative explanations.

## 12. Independent problem-solving exercises

Complete these before consulting Section 13. They are formative exercises, not the final stage assessment. All inputs are synthetic. Use paper, an existing calculator or approved plain-text editor. No live stress tests are required.

### Exercise A — Units and denominators

A service completes 750 operations in 25 seconds, of which 15 fail. It transfers 150 MB of useful payload in 3 seconds in a separately defined window. A device completes 4,000 I/O requests in 4 seconds, each exactly 8 KiB at the measured layer. Calculate completion and successful rates, error percentage, payload MB/s and Mbit/s, IOPS and MiB/s. Explain why the two different observation windows cannot be combined into a per-operation transfer claim.

### Exercise B — CPU and memory scope

A synthetic guest sees eight logical CPUs. In a 20-second window one CPU is busy throughout, the others idle. The guest workload is limited by a hypothetical cgroup quota of 100,000 microseconds per 100,000 microseconds period. A host has 16 GiB RAM and reports 2 GiB available; the guest's actual memory limit and usage are unknown. Compute aggregate busy percentage under equal-time accounting and the nominal quota in CPU-equivalents. Explain whether a low busy percentage proves more CPU time is available and whether the host's available RAM establishes the guest's headroom. Identify two missing observations.

### Exercise C — Low GPU activity and high data-loader wait

A hypothetical inference workload uses a discrete GPU with 8 GiB reported total memory. Baseline: 4 GiB occupied, GPU activity 70%, data-loader wait 10 ms/batch and 50 successful items/s. Incident: 4 GiB occupied, GPU activity 20%, data-loader wait 80 ms/batch and 25 successful items/s. Measurement definitions and offered load are unchanged. No per-stage transfer timing, CPU core activity or disk measurements are supplied. Compute memory occupancy, percentage-point change in activity, wait ratio and successful rate change. Rank at least two explanations and identify a safe check for each. Explain why buying a larger-memory GPU is not justified and what might change your conclusion. Do not run a model to reproduce the problem.

### Exercise D — Fresh five-resource comparison

All rows below are synthetic 40-second window summaries, same offered rate and workload. A configuration change is reported, but its contents are unknown. The case target is ≥45 successful operations/s, p95 ≤150 ms and error rate ≤5% of completed operations.

| Metric | Baseline | Incident | Recovery candidate |
|---|---:|---:|---:|
| Offered operations/s | 50 | 50 | 50 |
| Successful operations/s | 49 | 30 | 46 |
| Failed operations/s | 1 | 20 | 4 |
| p95 latency (ms) | 100 | 300 | 140 |
| CPU busy (%) | 22 | 25 | 23 |
| Available RAM (GiB) | 5 | 5 | 5 |
| Swap-in (MiB/s) | 0 | 0 | 0 |
| Disk mean latency (ms) | 4 | 4 | 4 |
| Disk throughput (MiB/s) | 20 | 20 | 20 |
| Network RTT (ms) | 20 | 180 | 35 |
| Payload throughput (Mbit/s) | 8 | 4 | 7 |
| GPU used/total (GiB) | 2/8 | 2/8 | 2/8 |
| GPU activity (%) | 5 | 5 | 5 |

Build your own five-resource table including definition, interval, unit, change, interpretation and unknowns. Compute success and failure counts, error rates, p95 ratio, throughput drop, RTT ratio and device memory occupancy. Check all three recovery conditions. Rank two hypotheses and specify what additional evidence would distinguish them. Do not treat this case's thresholds as universal.

### Exercise E — Measurement quality and safety

A colleague compares a Linux since-boot CPU rate report with a two-second Windows screenshot, calls both a matched incident measurement, and proposes disabling a security control and filling disk space to test whether storage is limiting. Write a correction. Explain the difference between unknown and zero, which fields need aligned scope/window, what safe alternatives exist and when to escalate. A separate cumulative counter reads 10,000 bytes and later 2,000 bytes. Can its rate be calculated without knowing whether it reset or wrapped? Explain.

## 13. Practice answer guide

### A — Units

750/25 = 30 completed operations/s. Successful = (750−15)/25 = 29.4/s. Error rate = 15/750 × 100 = 2%. 150/3 = 50 MB/s = 400 Mbit/s. 4,000/4 = 1,000 IOPS; 1,000 × 8 KiB/s = 8,000 KiB/s = 7.8125 MiB/s. The transfer window is not necessarily the operation window; there is no evidence of matching payload attribution, so do not divide the two rates to claim bytes per operation.

### B — Scope

20 busy CPU-seconds divided by 8 × 20 = 160 CPU-seconds gives 12.5%. Nominal quota = 100,000/100,000 = 1 CPU-equivalent, not one dedicated physical core. Aggregate low activity does not establish entitlement or parallel scalability. Request relevant cgroup quota/usage/throttling observations (supplied or already authorized), per-thread/core activity and guest memory accounting. Host availability cannot establish guest allocation headroom. Do not change the quota.

### C — Accelerator waiting

4/8 × 100 = 50% occupancy in both windows. Active time falls by 50 percentage points; wait rises 80/10 = 8×. Successful rate drops from 50 to 25/s, a 50% relative reduction. A plausible first hypothesis is slow CPU-side data preparation or I/O starvation; request per-stage timings and scoped CPU/storage metrics. A second is host/device transfer or synchronization delay; request supplied transfer and waiting timings. Other possibilities include a changed dependency or measurement/scheduling effects. Stable memory occupancy offers no evidence of a new VRAM capacity limit. A verified allocation failure or workload requirement exceeding accessible memory could justify examining memory capacity, but does not automatically justify a purchase.

### D — Recovery candidate

Each window offers and completes 2,000 operations. Successes/failures: baseline 1,960/40, incident 1,200/800, recovery candidate 1,840/160. Error percentages 2%, 40%, 8%. Incident p95 ratio 300/100 = 3; successful rate drop (49−30)/49 ≈ 38.78%; RTT ratio 180/20 = 9. GPU occupancy 2/8 = 25%, unchanged. The candidate achieves 46 successful/s and 140 ms, but 8% errors exceed 5%; full recovery is not established. The network signal is the largest obvious changed resource-related indicator. A network path delay or remote dependency problem is plausible; ask for timing and errors at the relevant dependency boundary and transport observations under authorization. A changed application configuration may alter behavior, retry or timeout policy; request config comparison and scoped timings. No sole root cause is established. CPU busy change is +3 pp; memory/storage/GPU summaries are unchanged, not proof that every related condition is healthy.

### E — Evidence quality

Reject the claimed matched comparison: the tools, operating systems, denominators, sample durations and workload scopes differ. Record the exact metric, scope, start/end times and aggregation definition; compare fresh matched authorized observations or supplied case values. Unknown means missing or unavailable and cannot be substituted with a numeric zero. Do not weaken security, exhaust resources or change real configurations. Use read-only observations, supplied telemetry and bounded investigation. Escalate to the owner for unsafe, inaccessible, potentially compromised or inconclusive real systems. The counter difference is negative; without reset/wrap semantics and valid elapsed time, no meaningful rate can be inferred.

## 14. Evidence documentation and technical review

The primary artifact for this lesson is the completed metric dictionary and five-resource worksheet with calculated rates, an annotated trend, scope and ranked hypotheses. Retain the original supplied packet and keep your own calculation and analysis separately identified. Use the evidence convention established in capstone 01 and the roadmap:

| Label | Meaning in this lesson |
|---|---|
| OBS | Actual observed metric or inventory from an authorized environment |
| RUN | Actual command executed with its outcome/status |
| SUP | Provided diagnostic record; P2 values are synthetic supplied records |
| SYN | Authored artificial scenario |
| CALC | Arithmetic derived from explicitly identified inputs |
| EST | Estimate with assumptions and uncertainty |
| EXP | Predicted result, not observed |
| REF | Specification or tool definition, not proof of achieved performance |
| SIM | Controlled model or simulation, not production measurements |
| REV | Reviewer-confirmed conclusion linked to evidence |

A hypothesis is explicitly marked as such in the analysis, even if its supporting artifacts are OBS or SUP. Do not invent reviewer confirmation. If observed values are unavailable, leave the appropriate field pending and use SUP for the reasoning portion.

### 14.1 Blank metric dictionary and worksheet

| Metric ID | Name / definition | Unit | Scope and tool/version | Window and aggregation | Evidence type | Limitations |
|---|---|---|---|---|---|---|
| M-___ | ___ | ___ | ___ | ___ | ___ | ___ |

| Resource | Metric ID | Baseline / window | Incident / window | Recovery / window | Absolute/relative change | Interpretation | Unknown / next observation |
|---|---|---|---|---|---|---|---|
| CPU | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| Memory | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| Storage | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| Network | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| GPU | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For each value identify its evidence ID; label derived changes CALC and link the inputs. Include workload success, latency and error metrics alongside this table. Use no invented baseline for an ordinary snapshot. Example (not actual execution): E-S01 SUP P2 incident storage mean latency 48 ms, 60-second window; E-C01 CALC E-S01 / supplied baseline 3 ms = 16×. The conclusion is limited to supplied storage-layer latency, not proof of disk failure.

### 14.2 Hypothesis record and short report

| Hypothesis ID | Proposed mechanism | Supporting evidence IDs | Weakening evidence / unknown | Confidence and why | Safe discriminating observation | Status |
|---|---|---|---|---|---|---|
| H-___ | ___ | ___ | ___ | ___ | ___ | Hypothesis / supported / rejected / unresolved |

Your report should identify the problem and workload target; authorization and scope; original data and measurement definitions; calculations and units; five-resource comparison; annotated trend; ranked hypotheses; evidence gaps; safe next observation and stop conditions; and conclusion. If you took optional live snapshots, document exact commands/results in a private workspace with minimized/redacted output and time windows. Do not combine those snapshots with P2 as though they were one experiment. Keep raw evidence private; share only a sanitized copy. Distinguish your own review from an independent review.

## 15. Mastery verification and targeted remediation

Before proceeding, independently complete a fresh worksheet (Exercise D or an instructor-provided variant) and explain Exercise C without consulting the answers. The following is a formative completion checklist for this lesson, not a new numerical stage threshold or substitution for the roadmap's project rubric.

| Criterion | Demonstration required | If incomplete |
|---|---|---|
| Workload definition | State scope, offered load, success criteria, measurement window and assumptions | Revisit component 01 and Module 17; rewrite the objective |
| Metric distinctions | Explain capacity, usage, activity, pressure, latency and throughput with correct denominators | Review Sections 3–8 and invent a new paper example |
| Mathematical accuracy | Correct rate, unit conversion, relative change, ratio and occupancy calculations with units | Revisit Module 02; recalculate a different input set |
| Five-resource reasoning | Include CPU, memory, storage, network and GPU; interpret each without overclaiming | Revisit the corresponding upstream module; complete a fresh table |
| Matched comparison | Compare aligned windows and report unavailable definitions | Review Section 4.6; identify invalid comparisons |
| Bottleneck hypotheses | Rank at least two alternatives; cite supporting and weakening evidence; provide discriminating checks | Revisit Module 17; draw a candidate mechanism and counterexample |
| GPU wait case | Explain low activity with high input wait, and why more VRAM might not help | Revisit Modules 04–06 and 16; compare alternate input-pipeline scenario |
| Safety and evidence integrity | No fabricated values, unsafe tests, unauthorized access or scope confusion | Stop; revisit Module 14 and capstone 01; replace invalid evidence |
| Communication | Produce dictionary, calculations, trend, report, limitations and independent explanation | Revise report and defend a selected conclusion |

Mark each criterion demonstrated, incomplete or pending, with evidence IDs and reasons. A missing GPU is not a barrier to interpreting supplied GPU data, but remains a limitation on live GPU observations. If optional live tools are unavailable, complete the supplied-data route; do not certify live monitoring capability based on it. If you make a safety error, correct the plan before any further live activity. Retest a failed skill using new inputs rather than copying the answer guide. Preserve original and corrected attempts in the separate evidence portfolio.

## 16. Connection to remaining capstone activities

The five-resource worksheet feeds component `08-incident-diagnosis-and-recovery-report.md`, where the focus becomes a structured timeline, competing causes, safe remediation and recovery verification. It also supports Project 1's resource interpretation, Project 2's incident analysis, and Project 3's workload-based capacity planning. Component 09 will verify the Python workspace; component 10 will organize evidence; components 11–13 will assess and determine readiness. A performance worksheet alone does not establish any of those later outcomes.

Keep the distinction between Stage 1 (`02-Linux_Fundamentals/`) and later formal Python and AI engineering studies. Advanced profiling, benchmarks, distributed training, infrastructure sizing, GPU kernel optimization and production incident management are intentionally deferred. The foundational skill is to reason about resource constraints using trustworthy evidence and safe investigation, not to tune every resource.
