# Resource Model: CPU, Memory, Storage, Network, and Accelerators

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC01-Performance-Fundamentals-and-System-Baselines/`  
**Lesson:** 01 — Resource model  
**Level:** Beginner to advanced foundational understanding

## 1. Purpose and learning objectives

A Linux application cannot perform work without resources. A data pipeline needs processing capacity and somewhere to keep its working data; a model-training job also needs a way to supply data to its accelerator. When an application becomes slow, your first responsibility is to understand the work and the resources it depends on, not to run random commands or buy faster hardware.

This lesson develops the mental model used throughout the module. Later lessons teach precise sampling, individual monitoring tools, bottleneck investigation and recovery. Here you learn what the resources are, how they cooperate, what their measurements mean and how to form a testable performance hypothesis.

By the end, you should be able to:

- Draw a workload's path through software, Linux and hardware.
- Distinguish capacity, availability, demand, consumption, utilization, contention, saturation, pressure, latency, throughput, concurrency and errors.
- Explain CPU, memory, storage, network and accelerator constraints independently and in combination.
- Calculate simple resource ratios, transfer rates, IOPS and workload performance with correct units and denominators.
- Collect a small read-only Linux resource inventory and explain its limitations.
- Use the utilization–saturation–errors (USE) method to select evidence.
- Identify plausible bottlenecks, competing hypotheses and safe tests without claiming an unverified cause.
- Connect workload correctness, useful throughput, resource consumption and cost.

### 1.1 Prerequisites and learning sequence

Reuse the knowledge already introduced in `01-Computer & Digital Foundation/`: CPU execution and logical processors; memory hierarchy and virtual memory; persistent storage and filesystems; process management; networking; virtualization; GPU architecture; system measurement. You do not need to implement a neural network, write a device driver or administer a production server.

From the Linux stage, reuse command syntax, exit status and ownership from `01-Linux-Fundamentals-and-Command-Line/`; filesystem and resource-limit concepts from `02-Linux-Filesystem-and-System-Administration/`; structured evidence handling from `03-Linux-Text-and-Data-Processing/`; interface counters and local connectivity from `04-Linux-Networking-and-Remote-Server-Management/`. Follow the admission policies of `00-Stage-1-Overview/`.

**Entry check:** Before continuing, explain the difference between a CPU and RAM, a program and a process, a byte and a bit, a local file and a remote resource, and a physical host and a virtual machine. If any answer is unclear, revisit that prerequisite before interpreting system measurements. Completion of a curriculum file does not demonstrate your own mastery.

Study in this order: mental model → resource vocabulary → resource mechanisms → calculations → controlled observations → diagnostic cases → independent exercise. This lesson introduces concepts that will receive dedicated coverage in subsequent lessons.

## 2. What is a system resource?

A resource is a finite capability or asset needed to carry out a task. Some resources supply a **rate of service**, such as CPU execution time or network transfer capacity; others supply a **quantity**, such as usable RAM or filesystem space. Many have both a quantity and a rate dimension.

Imagine a library with four readers, a limited number of desks, a storage room and a delivery entrance. The readers perform work, desks hold material being used, storage keeps material when nobody is reading it, and the entrance moves material between buildings. More readers cannot help if every reader is waiting for the only delivery entrance. This analogy illustrates dependencies, not literal hardware behavior.

| Resource | What it provides | Example capacity dimensions | Example use |
|---|---|---|---|
| CPU | General-purpose instruction execution | Eligible logical CPUs, CPU time/s, workload-dependent instruction throughput | Parsing CSV, executing a service |
| Main memory (RAM) | Accessible working data and instructions | Bytes, memory bandwidth, access latency | In-memory dataset, active process pages |
| Storage | Persistent data and block/file access | Usable bytes, IOPS, transfer rate, latency | Reading dataset files, storing checkpoints |
| Network | Communication between endpoints | Link rate, packet-processing rate, round-trip delay | Remote API requests, transferring data |
| GPU/accelerator | Specialized operations on supported workloads | Device memory bytes, workload-specific compute and transfer rates | Matrix operations during AI training |

Do not combine these capacities into one score: 8 GiB of memory and 4 CPU equivalents are different quantities. A CPU frequency in GHz is also not an application throughput guarantee.

### 2.1 Resources versus abstractions

Applications normally use logical objects: processes, threads, virtual addresses, files, sockets and accelerator runtime contexts. Linux mediates access to the underlying hardware. A file is not itself a physical disk; a socket is not the network adapter; a thread is not a CPU core.

```text
Application: data processing / API / AI workload
          |
          | library calls, runtime, system calls when needed
          v
Linux: scheduler | virtual memory | filesystem | network stack | drivers
          |              |               |              |          |
          v              v               v              v          v
       CPU cores        RAM          storage         NIC/link   GPU/device
          ^              ^               ^              ^          ^
          +-------------- resource state and completion ----------+
```

This is a conceptual view. Applications also execute instructions directly on the CPU, and hardware such as GPUs and storage controllers can move data via DMA without the CPU individually copying every byte. The exact path depends on hardware, driver, operating system and software. Virtualization can insert additional layers.

## 3. The vocabulary of performance engineering

Use the following words precisely. A metric is a defined measurement of an aspect of the system; it is not a diagnosis.

| Term | Definition | Example |
|---|---|---|
| Capacity | Amount or service capability available under stated assumptions | 8 GiB RAM; sustained entitlement of 2 CPU equivalents |
| Availability | Capacity accessible for a particular purpose at a time | RAM estimated available for new work; eligible CPUs |
| Demand | Work or resources requested by a workload | 120 requests arriving per second |
| Consumption | Resources actually used or charged | 3 CPU-seconds consumed |
| Utilization | Fraction of a defined resource capacity or time used | 75% of a specified CPU-time budget |
| Contention | Tasks competing for a shared resource | Two threads runnable for one CPU |
| Saturation | Excess demand cannot be served immediately, or a resource limit is reached and additional demand must wait, be throttled or rejected | Runnable queue, I/O backlog, denied allocation |
| Pressure | Lost progress due to scarce resources; Linux PSI quantifies particular stall conditions | Memory reclaim stalls |
| Error | A failed operation or abnormal condition recorded by the system | I/O error, failed allocation, dropped packets |
| Latency | Elapsed time for a specified operation from defined start to end | 40 ms per API request |
| Throughput | Completed work per unit time | 500 records/s |
| Concurrency | Work in progress simultaneously, including waiting work if defined at that boundary | 8 outstanding requests |
| Bottleneck | A limiting resource, dependency or stage that constrains the chosen workload outcome under stated conditions | A serial parsing stage limiting ingestion |

A full queue is not necessary for saturation: throttling or rejected operations can hide waiting. Conversely, high utilization need not imply unmet demand. Resource occupancy (e.g., memory bytes occupied divided by capacity) differs from resource activity (e.g., memory read/write bandwidth utilization).

### 3.1 Capacity, entitlement and actual service

Separate four questions:

1. What is physically installed?
2. What does the operating environment expose?
3. What is the workload permitted to use?
4. What does it actually receive under current demand and competition?

For instance, a VM might expose four virtual CPUs even if the host has many more. A container may see eight logical CPUs but have a CPU quota equivalent to two continuously busy CPUs. It may briefly run on several CPUs and then be throttled. Affinity limits where it can run; other workload activity and shared hardware affect the service it receives. A quota is a limit, not a guarantee or reservation.

```text
Physical host
  └─ Guest / container resource view
       └─ Allowed CPUs, memory limit, storage/network permissions
            └─ Actual service under workload + competition
```

Do not use host inventory as the denominator of container-level utilization without verifying the intended scope. The later topology, cgroup and PSI lessons teach how to obtain these details.

### 3.2 Four possible utilization/saturation combinations

| Situation | Illustrative observation | Interpretation |
|---|---|---|
| High use, low waiting | CPU busy 95%, job meets deadline, no sustained runnable backlog | Possibly efficient execution; still watch headroom |
| High use, high waiting | CPU busy 95%, runnable queue persists, response times rise | Investigate CPU contention and demand |
| Low aggregate use, local saturation | One busy CPU on a four-CPU allocation, other CPUs idle | A serial stage or affinity constraint may limit progress |
| Low use, slow work | CPU busy 10%, request waits for a remote response | Investigate dependency latency; do not infer CPU shortage |

All values are **illustrative**, not universal warning thresholds. Application objectives decide whether a measured condition is a problem.

## 4. How each resource works and what can constrain it

### 4.1 CPU: performing computation

A CPU executes machine instructions. A process contains one or more threads; a thread that is ready to run competes for scheduling time. Linux schedules runnable threads onto eligible logical processors. A running thread executes user-space instructions and may enter the kernel for operations such as reading a file. A thread waiting for data may sleep instead of consuming CPU execution time.

```text
Runnable threads -> scheduler -> eligible logical CPU -> instructions execute
       ^                         |
       |                         +-- system call / wait -> blocked or sleeping
       +--------------------------- wakeup when work can continue
```

A core is a physical processing unit; simultaneous multithreading may expose multiple logical CPUs per core. Logical CPUs sharing a core are not necessarily equivalent to separate physical cores in throughput. Different instructions, processor architectures, frequencies, caches, power states and workloads also affect actual performance.

- **Capacity:** CPU time available during a window, subject to eligibility and limits.
- **Consumption:** CPU time charged to the workload, including applicable user and kernel execution.
- **Utilization:** a defined fraction of CPU time or another explicitly defined CPU measure.
- **Saturation:** ready work delayed by insufficient eligible service; a quota can throttle work even when the host has idle CPUs.
- **Errors/constraints:** hardware-reported errors, application failures, quota throttling (throttling is a constraint, not necessarily an error).
- **Candidate observations:** `lscpu` for inventory; later `top`, `mpstat`, `pidstat`, `vmstat`, CPU pressure and cgroup counters for activity.

A CPU-bound parsing operation spends much of its elapsed time computing. A database request can use little CPU because it waits for a response. Low mean CPU activity does not establish that all individual CPUs are idle.

### 4.2 Memory: holding and moving working data

RAM holds active instructions and data, including application pages and operating-system data. CPU registers and caches hold subsets close to execution units. If required data is not in a cache, the processor may fetch it from another cache or memory; memory access costs time and has finite bandwidth.

Each process has a virtual address space. The kernel and processor's address-translation mechanism map accessible virtual pages to physical memory or other backing as appropriate. Pages may be shared, reclaimed, or in some cases moved to swap. The Linux page cache can satisfy file reads from RAM and can hold dirty pages awaiting writeback.

```text
CPU registers <-> CPU caches <-> main memory (RAM)
                                   |
                         file-backed pages / swap
                                   |
                               storage
```

The arrows represent possible data paths, not a mandatory journey for every memory access. Storage and swap are not interchangeable with RAM speed.

Two important memory constraints differ:

| Constraint | What may happen | Candidate evidence |
|---|---|---|
| Capacity pressure | Reclaim, paging, swap activity, allocation failure or OOM events | Available memory, cgroup limits/events, paging rates, memory PSI |
| Bandwidth or access latency | CPUs or accelerators wait for memory accesses even with plenty of free space | Workload scaling, timing, supported memory performance counters (later study) |

Linux often uses otherwise idle RAM for caching. Low `free` memory can coexist with substantial `available` memory. Available memory is an estimate for starting new work without swapping; it is not a guaranteed allocation. Resident process memory can include pages shared with other processes. Do not sum all RSS values and interpret the result as unique physical consumption. Swap occupied is a quantity; swap-in/out activity is a rate.

The memory limit of a container may be far below the host's reported RAM. Check workload-level entitlement before making a sizing decision.

### 4.3 Storage: capacity and I/O service

A file read may be satisfied by the page cache, or it may require Linux to submit requests to a storage device. Storage controllers and devices transfer data and report completion. Writes may enter buffers before becoming durable; an application must use appropriate durability mechanisms for its requirements.

```text
Application -> filesystem -> page cache
                    |              |
                    |     cache miss / writeback (as appropriate)
                    v              v
                block layer / request queue
                           |
                   controller and device
```

A filesystem can reside on several devices, a virtual disk, or a remote storage service. The picture illustrates a common local block-backed path.

Storage performance has independent dimensions:

- **Capacity:** usable filesystem space and, where relevant, inode availability.
- **IOPS:** completed I/O operations per second at a specified layer.
- **Throughput:** bytes transferred per second at that layer.
- **Latency:** time per specified request, including queue time if the metric defines it that way.
- **Saturation:** delayed or queued requests, rising latency and workload slowdown under demand.
- **Errors:** failed operations, timeouts, media errors or filesystem capacity failures.

A drive can have ample free space yet be slow. A full filesystem can reject writes even if its device is not busy. HDD random access involves mechanical delays; SSD/NVMe behavior differs and can support substantial parallelism. Device busy time is not a universal proof that a parallel device has exhausted its service capacity. The later storage monitoring lessons explain the precise metrics.

### 4.4 Network: moving data between endpoints

When an application sends data through a socket, Linux's networking stack and relevant drivers process the data. A physical NIC or virtual interface handles communication. A remote server, intermediate networks and protocols may add delays. Loopback communication stays within the local networking stack; it is not a physical NIC bandwidth test.

```text
Client app -> socket -> Linux network stack -> NIC / virtual interface
                                                       |
                                                 network path
                                                       |
Server app <- socket <- server network stack <- remote interface
```

Distinguish bandwidth (transfer capacity under stated conditions), measured throughput, useful application goodput, and latency. Round-trip time is elapsed time for a round trip as measured by a specific mechanism; it is not automatically the one-way latency. Application response time can include DNS, connection establishment, TLS, queueing, remote computation and transfer.

A 1 Gbit/s link rate does not guarantee 1 Gbit/s of application payload. Protocol overhead, shared links, retransmissions, congestion and endpoint processing affect results.

- Inventory: interface visibility and negotiated link information where supported.
- Activity: interface byte/packet counter deltas over a measured time interval.
- Saturation: queue buildup, drops, increased delay or congestion under load; corroborate with application behavior.
- Errors: interface error/drop counters and application failures, with separate definitions.

A slow network request may be caused by the remote service rather than local bandwidth. Never perform external load testing to investigate this lesson.

### 4.5 GPU and other accelerators: specialized computation

A GPU can execute many suitable computations in parallel. It is not a universally faster CPU. The host typically prepares work, invokes a runtime, and submits accelerator operations through software and driver interfaces. Data may need to move between host RAM and device memory; some systems use shared or unified memory arrangements. Device execution, synchronization and data movement can all constrain progress.

```text
Dataset storage -> host RAM -> CPU preprocessing
                                 |
                     prepared batch in host memory
                                 |
                     host/device transfer or mapping
                                 v
                       GPU memory and compute
                                 |
                    results / synchronization
```

Accelerators include GPUs and other specialized processors. Specific memory architecture, supported operations, driver support and metric semantics vary by vendor and model.

Do not confuse:

| Metric | Meaning |
|---|---|
| Device memory capacity | Addressable/usable device memory reported for the relevant device scope |
| Device memory occupancy | Occupied bytes divided by reported capacity |
| GPU activity | Vendor-defined activity over a sampling window; for many NVIDIA devices this indicates time with kernels executing |
| Device memory activity | Vendor-defined measure related to memory accesses, not memory occupancy |
| Compute throughput | Actual completed operations or application work per unit time at a defined boundary |
| Workload throughput | Useful completed samples, requests or tokens per unit time |

A GPU can hold a model in memory while doing little computation. It may wait for CPU preprocessing, storage, transfers, synchronization, a new request or a workload too small to keep it busy. GPU activity does not directly measure achieved FLOPS, and neither activity nor occupancy proves useful model progress.

For this lesson, GPU analysis may be entirely illustrative. Hardware inventory and monitoring, vendor-specific tools and driver/runtime compatibility are covered in SC08. No GPU installation, reset, driver change or GPU purchase is required.

## 5. Workloads and their resource dependencies

A workload is a defined set of operations, inputs, arrival pattern, concurrency and output requirements. Describe the work before comparing systems.

| Workload | Major stages | Useful outcome | Possible limiting stages |
|---|---|---|---|
| Software build | Read source, parse/compile, link, write artifacts | Correct build completed per elapsed time | Serial compiler phase, CPU, RAM, storage |
| Data ingestion | Read source, parse/validate, transform, write destination | Valid records committed/s | Remote source, parsing, RAM, output storage |
| Backend API | Receive request, validate, query dependency, compute, respond | Correct successful responses/s and latency | DB wait, CPU, connection pool, network |
| ML training | Load, preprocess, transfer, compute update, checkpoint | Samples/s, step time and valid training behavior | Input pipeline, host memory, GPU, synchronization |
| AI inference | Receive request, queue, prepare inputs, execute model, return output | Successful requests/s, response latency, applicable token rates | Arrival queue, model execution, memory, network |

The table does not assert that any of these resource constraints always occurs.

### 5.1 A serial pipeline versus an overlapping pipeline

Consider an **illustrative** data job with three sequential stages:

```text
Read batch (20 ms) -> parse (60 ms) -> write (20 ms)
```

For one batch without overlap, elapsed time is 100 ms. If the batch contains 100 records, throughput is 100 / 0.100 = 1,000 records/s under the stated assumptions.

If parsing improves to 30 ms, total elapsed time is 70 ms. Throughput becomes approximately 1,428.57 records/s. The speedup is 100/70 ≈ 1.43×, not 2× despite the parsing time being halved.

If stages overlap perfectly on independent resources, a steady-state pipeline's ideal batch completion interval is constrained by the slowest stage: initially 60 ms per batch, about 1,666.67 records/s. Initial fill, draining, synchronization and shared resources can reduce this. Individual batch latency is not equal to the completion interval. A single sequential job and a pipeline are not comparable without stating the execution model.

### 5.2 Bottlenecks can migrate

After improving parsing, output writing or input delivery may become limiting. A resource is not permanently a bottleneck; it is limiting a defined workload at a particular time and configuration.

Example: an API service may be network-limited at one location, database-limited for a query-heavy workload, and CPU-limited for a compute-heavy workload. Reassess the whole workload after any change.

## 6. Worked calculations

All numbers in this section are **illustrative inputs** and **calculated results**, not observations from a real host.

### 6.1 Units and conversion

- 1 byte (B) = 8 bits (b).
- 1 MB = 1,000,000 B; 1 MiB = 1,048,576 B.
- 1 GB = 1,000,000,000 B; 1 GiB = 1,073,741,824 B.
- 1 s = 1,000 ms; 1 ms = 1,000 microseconds (µs).
- Network link rates commonly use decimal bit/s.

Keep values in consistent units before calculating ratios.

### 6.2 CPU utilization with a defined capacity

An allocation of four fully available logical CPU equivalents is observed for 2 seconds. Assume all can supply one CPU-second per second.

```text
Capacity = 4 × 2 s = 8 CPU-seconds
Consumed CPU time = 6 CPU-seconds
Utilization = 6 / 8 × 100 = 75%
```

This represents workload CPU-time consumption relative to the stated budget, not a universal Linux CPU busy-time formula. CPU tools use accounting categories and may normalize differently. It does not mean 75% of possible instructions or FLOPS were achieved.

A single thread consuming one CPU-second in one second can appear as 100% in a per-CPU-normalized display; on four equally available CPUs that is 25% of aggregate CPU-time capacity. Both may be correct. If a quota restricts the workload to one CPU equivalent, one CPU-second in one second represents the entire nominal quota, despite more visible CPUs.

### 6.3 Memory availability

Assume usable RAM = 8 GiB and estimated available RAM = 3 GiB.

```text
Available fraction = 3 / 8 × 100 = 37.5%
Estimated unavailable fraction = (8 - 3) / 8 × 100 = 62.5%
```

The remaining 5 GiB is not necessarily application-owned memory. If completely unused RAM is only 0.5 GiB, free fraction = 0.5 / 8 × 100 = 6.25%. These ratios answer different questions. Do not conclude memory exhaustion from either alone.

### 6.4 Storage capacity, IOPS and throughput

A simplified filesystem reports 100 GiB capacity and 75 GiB used, with no reserved capacity assumed.

```text
Occupied fraction = 75 / 100 × 100 = 75%
Remaining capacity = 25 GiB
```

Real filesystem reporting can account for reservations and rounding differently; verify the definition before reproducing a tool's Use% value.

During a 2-second interval, 1,000 storage requests complete, each carrying 4 KiB at the same observation layer.

```text
IOPS = 1,000 / 2 = 500 operations/s
Bytes per request = 4 × 1,024 = 4,096 B
Total = 1,000 × 4,096 = 4,096,000 B
Throughput = 4,096,000 / 2 = 2,048,000 B/s
           = 2.048 MB/s
           = 1.953125 MiB/s
```

The result depends on request size. At the same IOPS, larger requests imply more bytes/s. Application file reads and device completions may differ because of caching, request merging and other layers.

### 6.5 Network counter rate

An interface's received-byte counter changes from 100,000,000 to 112,500,000 over exactly 2 seconds.

```text
Delta = 12,500,000 B
Byte rate = 12,500,000 / 2 = 6,250,000 B/s
Bit rate = 6,250,000 × 8 = 50,000,000 bit/s = 50 Mbit/s
```

If this is a single direction on a 100 Mbit/s link and counter and link-rate definitions are compatible, the ratio is 50%. It is not automatically payload goodput. Do not add receive and transmit rates and divide by a one-direction link rating without explaining duplex semantics.

### 6.6 Accelerator occupancy versus activity

Assume a device reports 8,192 MiB total memory and 4,096 MiB occupied memory.

```text
Memory occupancy = 4,096 / 8,192 × 100 = 50%
```

If separately reported kernel activity is 20%, that does not mean the memory occupancy is 20%, or that 20% of peak compute performance is delivered.

### 6.7 Latency, throughput, concurrency and queueing

Three completed requests take 20, 30 and 100 ms.

```text
Mean latency = (20 + 30 + 100) / 3 = 50 ms
Maximum observed latency = 100 ms
```

The mean conceals the slowest observation. This is a three-request example, not a statistically useful estimate of production tail latency.

If 120 successful requests complete in a 4-second measured window, successful throughput = 120/4 = 30 requests/s. If 120 successes and 5 failures constitute all 125 attempts in a separate fully accounted cohort, error fraction = 5/125 × 100 = 4%. In-flight requests at the end of a window must not silently disappear from accounting.

In a stable system observed over a sufficiently representative interval, Little's law relates mean in-system concurrency L, arrival/completion rate λ and mean time in system W:

```text
L = λ × W
Example: 30 requests/s × 0.2 s = 6 requests on average
```

Use matching workload boundaries and populations. This does not prove that configuring concurrency to six will produce that throughput or latency. If demand persistently exceeds service, queues can grow or work can be rejected.

### 6.8 Cost per useful result

Assume two **hypothetical** compute choices have identical correct outputs and comparable operating conditions:

| Choice | Hourly cost | Successful work per hour | Cost per 1,000 successes |
|---|---:|---:|---:|
| A | ₹100 | 20,000 | ₹5 |
| B | ₹140 | 40,000 | ₹3.50 |

For B: ₹140 / 40,000 × 1,000 = ₹3.50. Relative saving per 1,000 successes versus A = (5 - 3.5)/5 × 100 = 30%. A higher hourly price can be more efficient if useful throughput improves sufficiently. Include actual billing, idle time, storage, network, retries and other costs for a real comparison. These numbers are teaching examples, not current provider prices.

## 7. Monitoring with the USE method

For every resource relevant to the workload, ask about **utilization**, **saturation** and **errors**. Start with the application outcome: correct results, latency, throughput and error rate. Resource observations help explain why that outcome changes.

| Resource | Utilization/occupancy example | Saturation/pressure example | Error or failure evidence | Later tool |
|---|---|---|---|---|
| CPU | Time busy by CPU or workload | Runnable delay, throttled periods, CPU PSI | Relevant hardware or workload errors | `mpstat`, `pidstat`, `vmstat` |
| Memory | Available or charged bytes relative to defined capacity | Reclaim stalls, paging, memory PSI | Allocation failures, OOM events | `free`, `vmstat`, cgroup metrics |
| Storage | Device busy time; separately filesystem occupancy | Queue delay, I/O PSI, unmet demand | I/O failures, capacity errors | `iostat`, `lsof`, kernel logs |
| Network | Interface byte rates relative to known link service | Queue buildup, congestion, drops with context | Interface errors, application connectivity failures | `ip -s link`, network diagnostics |
| GPU | Vendor activity; separately device memory occupancy | Waiting compute/transfer work, memory constraints | Device or allocation failures | Vendor read-only metrics |

The example indicators are not exhaustive and may not be exposed in every environment. An error counter can be cumulative and historical; a change during the incident is usually more useful than a raw total. Drops are not always hardware errors. A queue may exist during healthy operation. CPU load average is not CPU utilization, and PSI describes defined stall conditions rather than ordinary busy percentages.

### 7.1 Workload-first diagnostic workflow

```text
Define workload, correctness and performance objective
              |
Compare with an equivalent baseline
              |
Identify candidate constrained stages / resources
              |
Collect time-aligned outcome + resource evidence
              |
Develop at least two testable hypotheses
              |
Can a bounded, authorized test discriminate between them?
         /                                           \
       no                                             yes
       |                                               |
Document uncertainty / escalate              Change one workload variable
                                                       |
                                          Verify outcome and correctness
                                                       |
                                         Revise hypothesis or report finding
```

A baseline is a reference measurement of a defined workload and environment. An idle baseline describes background activity; an active baseline describes normal work. Neither is a universal health threshold. Lesson 02 develops reproducible measurement methods.

Example: an ETL job slows from 500 to 250 records/s. It has low GPU activity, but the job may not use a GPU at all. If CPU load and storage queue are both elevated, collect per-process CPU and matched storage measurements before attributing the slowdown. Form competing hypotheses such as CPU parsing saturation, a delayed storage read, and a changed input size. Test only an admitted small workload with one changed variable. If evidence is insufficient, say so.

## 8. Guided Linux observations

### 8.1 Safety and admission

Prefer a disposable local Linux VM with a non-root account, owner approval, sufficient resource headroom and access to its recovery console. Read-only commands may also be performed on an explicitly admitted private Linux environment, including WSL 2 or a container, with visibility limitations. Never use a shared machine simply because you can log in.

This lesson does not require privilege escalation, package installation, system setting changes, hardware manipulation, raw-device access, tracing, load testing, remote connections or any paid service. Use a known local private directory, not a network mount or important data location. Do not gather other users' information or publish hostnames, identifiers, network addresses or raw hardware inventories. Stop on permission errors, unexpected delay, unknown scope or owner resource-budget breach. Record unsupported metrics as unavailable, not zero.

Start in a dedicated Bash shell. Check `id -u` and `pwd -P`; do not run as UID 0. Check command availability with `command -v`; if absent, use the supplied illustrative examples. Consult the installed `man` pages for the exact utility versions.

### 8.2 Read-only inventory and snapshots

Run each line separately after admission, in a shell without automatic exit on a nonzero command status (use a fresh ordinary interactive Bash shell). After a command, use `printf 'exit=%s\n' "$?"` immediately to record its status. Zero indicates successful command execution, not that the resource is healthy.

```bash
date -u +%FT%TZ
lscpu
free -b
df -Pk .
df -Pi .
ip -s link show lo
```

| Command | Syntax and important fields | Interpretation and limit |
|---|---|---|
| `date -u +%FT%TZ` | UTC date/time in an ISO-style format, seconds resolution | Labels observations; wall time may jump; use monotonic elapsed measurement for precise rates |
| `lscpu` | Architecture, CPU(s), core/thread/socket counts if available | Inventory, not measured CPU utilization or guaranteed entitlement |
| `free -b` | `-b` requests byte units; total, free, available, swap | Snapshot; available is an estimate; installed utility version affects columns |
| `df -Pk .` | `-P` portable format, `-k` 1024-byte units, `.` filesystem containing current directory | Filesystem space, not device IOPS or exact physical device capacity |
| `df -Pi .` | `-i` inode report, `-P` portable format where supported | Inode accounting; some filesystems do not provide meaningful fixed limits |
| `ip -s link show lo` | `-s` statistics, `show` read-only, `lo` loopback interface | Cumulative RX/TX bytes, packets and applicable errors/drops; not physical NIC link capacity |

Only `show` is intended here, not `ip link set`, `add` or `delete`. Do not use `sudo` to overcome denied access.

**Illustrative excerpts** (not actual command output):

```text
lscpu: CPU(s): 4
free -b: total 8589934592   available 3221225472
df -Pk .: 1K-blocks 104857600   Used 78643200   Available 26214400
ip -s link show lo: RX bytes 12500000   TX bytes 12500000
```

The memory ratio is 37.5%. The simplified filesystem ratio is 75%; the sample describes 100 GiB total under the given assumptions. The loopback byte counts do not tell you how much traffic occurred in the last second. A single cumulative reading cannot establish a rate.

### 8.3 Record and interpret

Record the environment class (VM/native/WSL/container), timestamp, commands and versions, exit status, scope, relevant values, units and evidence label. Store private raw observations only within the admitted workspace; report sanitized fields. For each resource, write one thing you know and one thing you do not know yet.

| Resource | Value/unit | Evidence label | What it establishes | What it does not establish |
|---|---|---|---|---|
| CPU | Your value | OBSERVED or PENDING | Visible inventory | CPU demand or entitlement |
| RAM | Your value | OBSERVED or PENDING | Reported capacity/availability | Workload-specific pressure |
| Storage | Your value | OBSERVED or PENDING | Filesystem accounting | Storage speed |
| Loopback | Your value | OBSERVED or PENDING | Cumulative local interface activity | External network performance |
| GPU | Not queried in this exercise | PENDING | No claim | Presence, compatibility, throughput |

No GPU monitoring is required to pass the conceptual portion. In a VM, the topology may be virtual; in a container, system snapshots and cgroup limits may describe different scopes. Record such uncertainty instead of making a physical inventory claim.

### 8.4 Observe compute versus waiting

**Optional live demonstration, only in an admitted disposable VM** with owner-approved CPU/memory headroom. Use one foreground command at a time; no stress utilities or competing workloads. Fixed tiny work, no network, no file writes. Confirm Bash, `sha256sum`, `sleep` and `timeout` are present. Stop if prerequisites fail. The commands are intentionally short and may be too fast for useful timing resolution.

```bash
# Bash reserved word time; -p requests real/user/sys seconds.
time -p timeout 5s bash -o pipefail -c 'printf "%s" "synthetic" | sha256sum'
printf 'exit=%s\n' "$?"

time -p timeout 5s sleep 0.2
printf 'exit=%s\n' "$?"
```

`printf` supplies a fixed nine-byte ASCII string; `sha256sum` computes its digest. Compare the digest with `b3cc0475bb78a5026098858e9889acf666d31062d513d303314eca31d36e72f2`; identical output confirms this fixed input was processed as expected, not general workload correctness. The timeout provides an outer time bound for ordinary responsive processes; it is not an absolute guarantee for uninterruptible kernel waits. `sleep` requests a short delay, during which the thread normally does not continuously compute. Both commands should finish by themselves, normally status 0; status 124 indicates the GNU timeout expired (with its ordinary options). Other nonzero statuses require investigation. Do not rerun a failed command repeatedly.

- `real`: elapsed seconds, including waits.
- `user`: CPU seconds executing in user mode.
- `sys`: CPU seconds in kernel mode.

Timing includes the wrapper and startup costs. The hashing input is too small for a credible CPU benchmark; the goal is to contrast computational work and intentional waiting conceptually. You may observe rounded zero CPU time in both commands. Do not claim that the timing proved a CPU-bound job, or that `sleep` models physical storage I/O. If safe, repeat each at most three times with identical inputs and compare outcomes; do not enlarge the workload to force a visible difference. A suitable fallback is the following **simulated** timing table:

| Workload | Elapsed | User CPU | Kernel CPU |
|---|---:|---:|---:|
| Compute-like task | 1.00 s | 0.90 s | 0.05 s |
| Wait-like task | 1.00 s | 0.01 s | 0.01 s |

For the first, 0.95 CPU-s / 1.00 s = 0.95 CPU equivalents on average. For the second, 0.02 CPU-s / 1.00 s = 0.02 CPU equivalents. These results do not identify which external dependency caused waiting. In concurrent work, aggregate CPU time can exceed elapsed time.

**Cleanup:** both commands run in the foreground and should finish; no files or background jobs are intentionally created. Verify the shell returned normally and no owned test job remains before leaving. If a command does not terminate as expected, stop the exercise and use the admitted VM recovery process rather than signaling arbitrary processes.

## 9. Evidence and diagnosis: worked scenarios

### Case A — An apparently underused CPU

**Simulated:** Four eligible logical CPUs have activity values 100%, 0%, 0%, 0% during the same window. Output is slower than expected.

**Reasoning:** The average of these equally weighted percentages is 25%. A serial computation could be limiting throughput, but affinity or scheduling constraints are competing explanations.

**Next evidence:** per-thread CPU observations, eligible CPU list, quota and workload progress. A small, equivalent workload variation that reduces computation while preserving correctness could help discriminate. Do not assume adding more CPUs helps.

### Case B — Low free memory

**Simulated:** RAM total 8 GiB, free 0.4 GiB, available 3 GiB, swap occupied 0.5 GiB; no aligned paging or pressure data.

**Reasoning:** The system may be using RAM effectively for caches, or the workload may still have local memory limits. No memory crisis or leak is established.

**Next evidence:** workload memory limits, aligned available memory trend, paging and pressure indicators, and application performance. Do not clear cache or force swap to test the hypothesis.

### Case C — Slow input to an accelerator

**Simulated:** GPU memory occupancy 75%, activity 20%, samples/s falls, CPU preprocessing or storage timing not yet measured.

**Reasoning:** Possible causes include delayed batches, synchronization, workload size or a changed model execution pattern. Device memory occupancy does not distinguish them.

**Next evidence:** stage timing, input availability, CPU and storage activity, device activity aligned with step time. Analyze the simulated data rather than creating a GPU load. Verify equal useful output and comparable work before claiming improvement.

### Case D — A slow API despite idle local resources

**Simulated:** A request takes 800 ms, CPU activity is low, and network bytes/s is low. Remote processing time is unknown.

**Reasoning:** A small number of slow requests need not consume much bandwidth. Dependency latency, connection waits or server queueing may dominate.

**Next evidence:** matched request identifiers, bounded local/mock service timing, dependency timing if authorized. A faster network link is not yet justified.

## 10. Engineering relevance and trade-offs

| Discipline | How the resource model transfers |
|---|---|
| Software engineering | Choose data structures and algorithms with attention to processing and memory cost; verify outputs |
| Data engineering | Size workers and distinguish storage throughput, parsing, memory and remote destination constraints |
| DevOps, SRE and platform engineering | Diagnose host/service symptoms, interpret resource headroom, separate capacity limits from workload demand |
| Machine learning, MLOps and AI infrastructure | Correlate input pipeline and accelerator activity with training or serving outcomes |
| Generative AI and AI agents | Measure end-to-end task outcomes, waiting on models/tools and resource cost per successful task |
| Backend, distributed systems and full-stack AI | Understand that user-visible latency crosses client, network, server, database and model-service boundaries |
| Cloud and solution architecture | Select appropriate resources and managed services using measured requirements, security and cost |

High resource use can lower unit cost, but leaving no headroom can increase queueing and failure risk. Caching may reduce storage or network traffic but consume memory. Larger batches may improve throughput but increase waiting latency and memory footprint. Increased concurrency can hide waiting until another resource becomes saturated. More frequent monitoring can reveal short events but adds overhead and evidence storage. Hardware and cloud capacity decisions must balance correctness, reliability, security, cost and performance.

This lesson does not prescribe production thresholds, kernel tuning, advanced benchmarking, distributed training, CUDA programming, inference-engine optimization, or automatic remediation. Those belong to later lessons or roadmaps.

## 11. Common mistakes

| Mistake | Correct approach |
|---|---|
| Add CPU, RAM and disk percentages to compute overall health | Use separate dimensions and outcome measures |
| Treat GHz, logical CPU count or GPU model as achieved application speed | Measure useful work under the stated resource limits |
| Treat high CPU utilization as a failure | Check latency, throughput, errors, queues and headroom |
| Treat low aggregate CPU utilization as proof of no CPU bottleneck | Check per-core/thread activity and quota |
| Equate low free RAM with memory exhaustion | Inspect available memory, limits, paging, pressure and progress |
| Equate disk space with disk speed | Measure capacity and I/O service separately |
| Equate IOPS with bytes/s without request size | Specify layer, request sizes and units |
| Treat a network counter as a rate | Calculate a reset-aware difference over actual elapsed time |
| Treat GPU occupancy as compute activity | Separate memory, activity and useful throughput |
| Treat correlation as causation | Form competing hypotheses and select a discriminating test |
| Treat missing metrics as zero | Mark unavailable or blocked, identify a safe alternative |
| Report command success as workload health | Independently verify correct output and performance |
| Compare unequal workloads | Match inputs, configuration, output correctness, scope and timing |

## 12. Independent practice and mastery gate

Do these without looking at the worked solutions above. No complete answers are provided for the independent tasks.

### 12.1 Concept and arithmetic

1. A service receives 90 requests/s but can complete only 70/s under a fixed workload. Explain possible effects on waiting, rejection and observed latency. State what additional evidence you need.
2. Six eligible CPU equivalents are available for four seconds; a job consumes 9 CPU-seconds. Calculate its share of that CPU-time budget. Explain why this is not necessarily host CPU utilization.
3. A machine has 16 GiB total, 2 GiB free and 7 GiB available. Calculate both fractions; explain what each means.
4. A storage device completes 600 requests of 8 KiB each during three seconds. Compute IOPS and MiB/s, with units.
5. An interface receives 9,000,000 bytes during three seconds. Compute the bit rate in decimal Mbit/s.
6. A GPU reports 12,288 MiB occupied of 16,384 MiB total and 15% activity. Explain both values and give two hypotheses for low activity.
7. A serial pipeline has stages of 20, 80 and 50 ms. Predict the ideal serial speedup when the middle stage drops to 40 ms. Explain what changes if stages overlap.
8. Explain why a workload that uses more resources can nevertheless have lower cost per successful result.

### 12.2 Independent diagnostic investigation

Choose a simulated workload or a private admitted tiny workload. Draw its resource flow. Specify a success metric, demand, environment and limits. Identify two candidate bottlenecks, one utilization indicator, one saturation indicator and one error indicator for each relevant resource. Propose a test that distinguishes the two hypotheses while maintaining workload correctness. Identify how measurement scope, timing, overhead or unavailable metrics could invalidate your conclusion.

If you have no admitted Linux environment, analyze a **SIMULATED** case from §9 with a new workload variation; report live operation pending. Do not create intentional pressure or exhaustion to make the exercise more dramatic.

### 12.3 Submission template

```text
Workload and expected correct output:
Environment and authorized scope:
Input / configuration / concurrency:
Observation window and timestamp:
Commands, versions and exit statuses (if executed):
Resource | metric | unit | scope | value | evidence class:
Application outcome:
Hypothesis A / evidence for and against:
Hypothesis B / evidence for and against:
Discriminating test and safe stopping condition:
Result or reason not executed:
Correctness verification / cleanup:
Remaining uncertainty:
```

Use evidence classes consistently: OBSERVED for actual admitted execution; DOCUMENTED for described behavior; ILLUSTRATIVE for invented examples; SIMULATED for synthetic cases; RECORDED only for provenance-known historical evidence; CALCULATED for arithmetic; ESTIMATED for planning; HYPOTHESIS for testable explanations; VERIFIED FINDING only for a supported scoped conclusion with a discriminating test; PENDING/BLOCKED when a required observation was not completed.

### 12.4 Mastery criteria

Before moving forward, demonstrate that you can:

- Explain the five resource types and draw a correct dependency path.
- Distinguish the principal performance terms and explicitly name each denominator and scope.
- Correctly calculate the independent arithmetic examples and explain your reasoning.
- Interpret the guided inventory without inferring health or physical capacity from unsupported information.
- Explain two competing hypotheses and a safe discriminating observation for an unfamiliar workload.
- Distinguish observed, simulated and calculated evidence; demonstrate safe cleanup if live work was performed.
- Explain why high use does not guarantee poor performance and low use does not guarantee efficiency.

If any conceptual criterion is unmet, revisit the relevant section and retry an independent example. If the practical environment is not available, mark the live component pending, complete the conceptual work and return to live verification when admitted. The module's later completion and capstone gates remain separate; do not mark them passed from this lesson.

## 13. Summary and next lesson

Resources provide the capacity needed to execute and move work. Linux mediates access, and the scope visible to a workload may differ from physical inventory. Measure useful outcomes alongside resource utilization, saturation and errors. A bottleneck is a hypothesis until matched measurements and a discriminating test support it. Report uncertainty and preserve correctness and safety.

Next: [02-measurement-baselines-units-sampling-and-observer-overhead.md](02-measurement-baselines-units-sampling-and-observer-overhead.md). It develops repeatable baselines, measurement units, counter deltas, sampling and observer overhead in detail. Later topics include load/pressure (03), CPU topology (08), memory (10), device statistics (15), cgroups (24), GPU monitoring (29–33), bottleneck diagnosis (34), ML training and inference (42–43), and incident investigation (45–46). These are scheduled curriculum files, not a claim that their lesson bodies already exist.
