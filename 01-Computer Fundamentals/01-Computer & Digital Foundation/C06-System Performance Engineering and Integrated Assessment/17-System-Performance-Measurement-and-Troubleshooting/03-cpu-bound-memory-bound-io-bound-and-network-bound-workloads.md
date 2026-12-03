# 03 — CPU-Bound, Memory-Bound, I/O-Bound and Network-Bound Workloads

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `03-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`

## 1. Learning objectives and prerequisite readiness

Imagine that a document-processing application takes 100 milliseconds to process one document. You have the option of buying a faster processor, more RAM, a faster storage device or a better network connection. Which purchase would make the application faster? The answer depends on where its time is spent, what is limiting useful progress, and which outcome you want to improve.

Lesson 01 introduced latency, throughput, capacity, utilization, saturation and goodput. Lesson 02 established the units and calculations needed to measure these quantities. This lesson connects those concepts to the hardware and software components that execute workloads. The objective is to learn to reason about bottlenecks before learning the detailed monitoring metrics in Lessons 04–07.

By the end of this lesson, you should be able to:

- Define a workload, a resource constraint and a performance bottleneck in a specified system and measurement context.
- Trace a task through CPU execution, memory access, storage I/O and network communication.
- Distinguish CPU-bound, memory-bound, storage I/O-bound and network-bound workloads.
- Separate memory capacity pressure, memory bandwidth limitations and memory access latency limitations.
- Explain why a single busy logical CPU can constrain a workload despite low aggregate utilization.
- Recognize GPU computation, host-device transfers, synchronization and external dependencies as additional possible constraints.
- Calculate sequential stage duration, speedup, time reduction and a simple pipeline throughput ceiling.
- Form a provisional diagnosis using multiple observations, counterevidence and a safe next check.
- Explain how an improvement can move a bottleneck and why changes must preserve correctness, reliability and cost constraints.

### 1.1 Prerequisites

| Prior knowledge | Why it matters here |
|---|---|
| Modules 04–05: CPU instruction execution and memory hierarchy | Distinguish instruction processing from waiting for data. |
| Modules 06–07: storage devices, buses and devices | Understand storage requests and transfers between components. |
| Modules 08–10: processes, OS memory management and filesystems | Understand runnable tasks, blocked tasks, cache, paging and file access. |
| Module 13: computer networks | Understand bandwidth, latency and remote communication. |
| Module 15: virtualization and containers | Distinguish visible hardware from effective resource entitlement. |
| Module 16: GPU and AI accelerator architecture | Understand offloading, accelerator memory and input transfers. |
| Lessons 01–02 | Interpret rates, latency, resource time and units consistently. |

**Readiness check:** Explain the difference between RAM and storage; a process that is runnable and one that is waiting; a CPU cycle and an instruction; latency and throughput. Convert 250 ms to seconds and 10 MB/s to Mb/s. Answers: RAM holds currently accessible working data, while persistent storage retains data across normal power cycles; runnable work is eligible for scheduling, whereas waiting work needs an event or dependency; a cycle is a clock interval, not necessarily an instruction; latency measures duration and throughput measures work per time; 0.25 s and 80 Mb/s. Revisit the relevant prerequisite if necessary.

### 1.2 Study method and safety

Draw each workload before calculating its performance. Identify the input, stages, resources, output and possible waiting points. Compare the worked scenarios, predict what evidence would distinguish explanations, complete the guided activity and then solve the independent questions without the answers.

All example workload timings, telemetry, incident descriptions and resource capacities in this lesson are **SUPPLIED-SYNTHETIC**, not actual device measurements. Arithmetic derived from them is **CALCULATED**. Predictions from simplified models are conditional estimates or theoretical bounds, not observed improvements. Missing evidence is **UNKNOWN**, never automatically zero.

Use paper, a calculator or a private local text editor. The entire core lesson is achievable without programming, a GPU, administrator permissions, new software or internet access. Do not create CPU saturation, memory pressure, storage saturation or network congestion on a real device. Do not change configurations, terminate processes, clear caches, contact external endpoints or run benchmarks to reproduce these examples. Follow the module README's evidence and safety contract.

## 2. What is a workload?

A workload is a defined collection of operations that a computing system must perform under specified conditions. It is not just the name of an application. The same application can execute different workloads.

A document-processing workload could mean processing one small text file, processing a thousand scanned images, or processing documents continuously while responding to user requests. The work, resource demand and performance objectives differ.

A useful workload description includes:

| Property | Example |
|---|---|
| Input | One synthetic document of a defined size and format |
| Work | Read, parse, transform and return the document |
| Output contract | Correct parsed result, no missing required fields |
| Demand | One document at a time, or a specified arrival rate |
| Environment | Defined CPU, RAM, storage, network and resource limits |
| Objective | Minimize elapsed time or maximize correct documents/s |
| Measurement boundary | From request arrival to verified completion |
| Conditions | Same input shape, software version, warm/cold state and interval |

A resource is a finite capability used to do work: CPU execution time, RAM space, memory transfer capacity, storage service capacity, network transmission capacity or accelerator execution time. Software workers, connection slots and locks can also limit progress.

Resource demand is the amount of a resource the workload needs. Resource availability is the capability it can actually access. A computer can contain capable hardware while a process receives only a fraction of that capability due to competing work or an imposed limit.

### 2.1 What does “bound” mean?

A workload is described as bound by a resource or mechanism when that constraint dominates the relevant performance outcome under the stated operating conditions. The label is conditional, not a permanent property of the program.

For example, a transformation may be CPU-bound with small cached input and become storage-bound when reading uncached files. The same program may be limited by memory capacity at a larger input size.

A **bottleneck** is the constraint whose limited service or availability restricts useful progress toward the specified objective. For a sequential task, a dominant stage may control much of its elapsed time. For a sustained pipeline, a stage with insufficient service capacity may restrict completion rate. For a concurrent request, the relevant dependency path determines when the result can finish.

Do not confuse the following:

| Term | Meaning |
|---|---|
| Busy resource | A resource currently performing work or servicing requests, as defined by its metric |
| Saturation | Excess demand or waiting for service beyond immediately available capacity |
| Bottleneck | A constraint that limits the selected workload outcome |
| Symptom | Observable problem, such as increasing response latency |
| Hypothesis | Proposed mechanism that might explain the symptom |
| Verified mechanism | Explanation supported by adequate attributed evidence and discriminating comparisons |

A bottleneck need not show 100% utilization. A task may wait repeatedly for short responses, a serial dependency, a lock or an imposed resource limit. A busy resource may be handling unrelated work or may have sufficient capacity to meet the objective. Always ask: **what limits this workload's useful progress?**

## 3. How work flows through a computing system

### 3.1 A simple local task

Start by drawing this conceptual data flow:

```text
Input file on storage
         |
         v
OS / filesystem / storage read
         |
         v
Data in RAM <----> CPU caches <----> CPU execution
         |                               |
         |<------ transformed data ------|
         v
Filesystem / output write
         |
         v
Completed output
```

The CPU executes program instructions. Input and intermediate data are accessed through the memory hierarchy. The OS coordinates access to files and devices. Storage may supply input and receive output. Some reads can be satisfied from the OS page cache rather than the physical device. Actual devices may transfer data directly to memory with OS and device-controller coordination; the diagram is a logical flow rather than a literal bus-by-bus trace.

When a needed read is not ready, a thread may block. The scheduler can execute other runnable work on the CPU. An asynchronous program may instead continue other independent work while a request is outstanding. Either way, elapsed time and CPU execution time are not the same thing.

### 3.2 Extending the task to remote services and accelerators

```text
Local storage / cached input
             |
             v
       CPU preprocessing <----> RAM / cache
             |
             +----> Network ----> Remote service
             |          ^               |
             |          +--- response --+
             v
       Host-to-device transfer
             |
             v
       GPU computation <----> Accelerator memory
             |
             v
       Result transfer / CPU postprocessing
             |
             v
       Correct completed output
```

Every arrow can introduce data movement or waiting. GPU execution cannot begin for a dependent operation until its required inputs are available. Remote calls can wait for transport, remote queues or remote execution. Some stages can overlap if the application permits it. A GPU is not mandatory for every workload, and on systems with shared memory the transfer mechanism may differ from this illustrative discrete-accelerator design.

### 3.3 Queues, dependencies and concurrency

Consider one worker that can process one task at a time. If tasks arrive faster than it can finish them, pending tasks can accumulate. Those tasks wait even if the worker's individual service time remains unchanged. In a finite queue, excess arrivals may instead be rejected or dropped. A queue can also arise during short bursts even if long-run demand is sustainable.

```text
Incoming work --> Waiting queue --> Resource serving work --> Completions
                      |                     |
                      |                     +-- service time
                      +-- waiting time
```

Concurrency means multiple operations are in progress, including waiting operations. Parallel execution means operations actually execute simultaneously. More concurrent requests can keep otherwise idle resources productive, but can also increase queueing, memory demand and contention. A dependency means one operation cannot proceed until another required result becomes available.

## 4. CPU-bound workloads

### 4.1 Definition and internal mechanism

A CPU-bound workload is limited mainly by processor execution capability for the chosen objective, under the current workload and environment. Its important work might include parsing, encoding, arithmetic, compression, or running an algorithm.

The processor fetches and executes instructions, accessing registers, caches and RAM as needed. Execution speed depends on the instruction mix, dependencies, clock frequency, available execution resources, memory stalls and scheduling. A higher clock or more cores does not guarantee proportional speedup.

A serial phase has operations that cannot simply be split across cores at the same time. Adding cores may not improve that phase. Independent tasks or parallelizable phases may benefit from more processing slots, but synchronization and coordination can consume time.

```text
Four logical CPUs, equal observation window (illustrative)
CPU 0   [####################] 100% busy
CPU 1   [                    ]   0%
CPU 2   [                    ]   0%
CPU 3   [                    ]   0%
Aggregate normalized utilization: 25%
```

Suppose a serial workload continuously uses CPU 0 while others remain idle. The aggregate is 25%, yet the serial phase cannot use four execution slots without a design change. The active thread might also spend cycles stalled on memory or execute a busy-wait loop; its CPU occupancy alone does not establish that useful arithmetic is the limit.

### 4.2 Worked calculation: aggregate utilization

**Purpose:** understand why a workload can have a CPU-related constraint without high total CPU usage.

For four equally accounted logical CPU slots over 10 s, the available resource-time denominator is `4 × 10 = 40 CPU-s`. If one slot is busy for 10 s and the other three are idle:

```text
Aggregate utilization = busy CPU-seconds / available CPU-seconds × 100%
                      = 10 CPU-s / 40 CPU-s × 100%
                      = 25%
```

The per-slot busy fraction is `10/10 × 100% = 100%` for CPU 0. These are accounting fractions, not proof that four logical CPUs provide four independent physical cores' worth of performance. The workload may also be constrained by CPU affinity, virtualization or quota. For this example assume no quota and a common observation window.

### 4.3 Evidence and alternatives

| Observation | Interpretation or limitation |
|---|---|
| One relevant worker persistently occupies a logical CPU | A serial execution constraint is plausible. Confirm its useful progress. |
| Runnable work waits for CPU service | Scheduling contention may limit progress. |
| Throughput plateaus despite more demand | A capacity limit is possible; identify which resource. |
| Increasing throttled periods under a quota | Effective CPU entitlement may matter more than visible core count. |
| Thread mostly waiting for disk or remote I/O | Weakens a pure CPU-execution explanation for that thread's elapsed time. |
| High CPU occupancy but slow memory access | Consider a memory latency or bandwidth constraint. |

**Industry examples:** CPU-only data transformations, JSON parsing, image preprocessing, compression and tokenization. These are candidate CPU-bound workloads, not universal classifications. The input and implementation determine the actual limit.

**Trade-off:** Additional cores, a faster processor or a more efficient algorithm may help when CPU execution is genuinely limiting. More threads can also increase memory traffic, scheduling overhead and lock contention. Do not change these settings in this lesson.

## 5. Memory-bound workloads

Memory-bound is an umbrella description. Always state the particular mechanism: capacity pressure, bandwidth limitation or access latency limitation. These require different evidence and different engineering responses.

### 5.1 Memory capacity pressure

Memory capacity describes how much data can be held. The working set is the memory a workload actively needs over a relevant period. If competing working sets exceed the memory the system can effectively provide, the OS may reclaim cached pages, compress memory where supported, or move eligible pages to swap or a page file. Accessing evicted data may require retrieving it again. Severe pressure can cause failures or termination by the operating system.

```text
Healthy condition: active working set fits with usable headroom
    RAM: [working data][reclaimable cache][other / available space]

Pressure condition: active demand exceeds effective available capacity
    RAM: [active and competing pages]
                |
          reclaim / page movement / repeated retrieval
                |
          slower application progress or allocation failure
```

The drawings are conceptual; the categories of available RAM and cache can overlap in actual OS accounting. Low free RAM alone is not proof of pressure. Useful caches consume otherwise idle RAM. Occupied swap alone is also insufficient: the important distinction is whether paging or reclaim is actively affecting the workload.

**Example:** A system has 16 GiB RAM. The supplied OS available-memory estimate is 0.4 GiB and paging activity rises while processing latency increases. That supports a memory pressure hypothesis. By contrast, 0.4 GiB free RAM with 6 GiB available, no notable stalls and normal application latency may be entirely different.

### 5.2 Memory bandwidth limitation

Bandwidth describes how much data can cross a specified memory boundary per second. A program that streams large arrays with little computation per byte may consume substantial memory bandwidth even when the total dataset fits in RAM. CPU or GPU computation can then wait for data delivery.

```text
Memory ---- data transfer at finite bytes/s ----> Processing units
                       ^
                       |
          Potential shared bandwidth constraint
```

**Worked estimate:** Assume a workload must move 4 GB of data across a named memory boundary, and the maximum sustainable bandwidth available to this workload under idealized conditions is 20 GB/s. Use decimal GB consistently.

```text
Minimum transfer time under that ceiling = data volume / bandwidth
                                         = 4 GB / (20 GB/s)
                                         = 0.2 s = 200 ms
```

If the workload actually achieves 10 GB/s for that same traffic, the transfer takes `4/10 = 0.4 s = 400 ms`. These calculations refer to transfer time, not automatically the total program latency. They assume a specified byte count and effective rate. The byte count at the memory boundary may differ from the input size because of caching, repeated access or writes. The model does not claim these rates for real hardware. Lesson 09 formalizes compute versus bandwidth ceilings.

### 5.3 Memory access latency limitation

Memory access latency is the time between requesting data and making the needed result available, using a specified boundary. A workload that must read one location before it knows the next location may be limited by repeated dependent accesses. It may have low aggregate memory bandwidth because it cannot issue enough independent transfers to use the available bandwidth.

```text
Read A --> obtain address of B --> read B --> obtain address of C --> read C
```

For a simplified chain of 1,000 strictly dependent accesses, each with an assumed 100 ns delay and no overlap or other work, the total is `1,000 × 100 ns = 100,000 ns = 100 µs = 0.1 ms`. This is a theoretical example, not a DRAM specification. Real caching, prediction, multiple outstanding requests and computation change the result.

### 5.4 Compare the three memory mechanisms

| Mechanism | Key question | Compatible evidence | Possible alternative |
|---|---|---|---|
| Capacity pressure | Can active data fit in effective memory? | Low available memory, reclaim/page activity, stalls, declining progress | Independent storage delay; unrelated memory consumer |
| Bandwidth | Can enough data cross the named boundary per second? | Attributed traffic near a relevant sustainable limit; sensitivity to traffic reduction | Other execution or transfer overhead |
| Access latency | Can needed data arrive promptly enough for dependent operations? | Long dependent waits, low reuse, limited overlap | Locks, remote calls, other instruction dependencies |

More RAM capacity does not automatically increase memory bandwidth or reduce individual access latency. Greater bandwidth need not resolve a capacity shortage. Improved locality can reduce traffic or access delays, but may require a different algorithm or representation. Cache usage can consume capacity while improving performance. Detailed memory accounting is covered in Lesson 05; advanced hardware counter profiling is outside this lesson.

## 6. Storage I/O-bound workloads

I/O means input/output. It can refer to storage, networks or other devices. In this lesson, **storage I/O-bound** means storage or filesystem-related service/wait limits the objective; network I/O is discussed separately. An I/O-bound label alone is ambiguous.

### 6.1 Internal mechanism

A file read may be satisfied from memory cache or may require storage access. The OS/filesystem and device handle the request, potentially placing it in queues. A write may be accepted in cache before reaching persistent media; application completion and durable persistence are not necessarily the same event. Specify which operation completion matters.

```text
Application read request
        |
        v
Filesystem / page cache ---- cache hit ---> data available
        |
        | cache miss requiring device access
        v
Storage request queue --> device service --> data available
```

Storage capacity (GB or GiB) is different from storage performance. IOPS counts completed I/O operations per second; throughput counts transferred bytes per second; latency is the duration per operation at a stated measurement boundary. Queue depth describes outstanding requests according to the tool's definition. Random and sequential access patterns, request size, read/write mix, parallelism and caching influence service behavior.

### 6.2 Worked calculation: IOPS and throughput

Assume a supplied read-only fixture has 500 completed device reads per second, each 8 KiB, all counted at the same device boundary. `1 KiB = 1,024 bytes`.

```text
Throughput = operation rate × average bytes per operation
           = 500 operations/s × 8 KiB/operation
           = 4,000 KiB/s
           = 4,096,000 B/s
           = 3.90625 MiB/s
```

This is device read throughput, not necessarily application goodput. A task may reread data or fail after reading it. A second workload doing 100 reads/s of 1 MiB each would achieve 100 MiB/s despite fewer operations. The IOPS alone do not rank the two workloads' usefulness or latency.

### 6.3 Evidence and alternatives

If matched demand is accompanied by rising storage request latency, increasing outstanding I/O and application read-stage waits, a storage path constraint is plausible. Check whether the workload's own I/O is responsible, whether requests are served from cache and whether memory pressure produces additional I/O. Device busy time alone is not a reliable percentage of maximum throughput, especially with parallel devices.

A storage device can have plenty of free space and still respond slowly. Conversely, a full filesystem can prevent writes even when read latency is normal. Distinguish a capacity failure from a service performance constraint.

**Applications:** database reads, data ingestion, loading model weights, writing checkpoints and filesystem scanning. **Trade-offs:** larger batches may improve byte throughput but increase per-request delay; more caching may reduce storage reads at the cost of RAM; concurrency can improve parallel-device use until contention or queueing worsens latency. Lesson 06 covers the detailed metrics.

## 7. Network-bound workloads and remote dependencies

### 7.1 What can limit network-related work?

A network-bound workload is limited by communication capability or delay on a network path. Bandwidth, propagation and transmission delay, queueing, loss, retransmission and endpoint handling may all affect observed timing. A remote-dependent workload may instead be constrained by computation, storage, queueing or rate limits in the remote service. Do not assume all remote waiting is a network bottleneck.

```text
Client application --> local network interface --> network path
                                                      |
                                                      v
                                              remote endpoint
                                              queue / execution
                                                      |
Client receives result <------ return path <-----------+
```

A link's nominal bandwidth is not the same as achieved application payload throughput. End-to-end response time includes more than the local link. Round-trip time (RTT) measures a round trip with defined endpoints and method, not necessarily application processing time or equal one-way delays. An interface drop counter describes one accounting scope; it cannot prove an entire path is loss-free.

### 7.2 Worked calculation: transfer time and nominal line fraction

Assume a fictional 100 Mb/s link and a 10 MB payload, using decimal prefixes. Ignoring framing, protocol overhead, competing traffic and response delay, its ideal transfer floor is:

```text
Payload bits = 10 MB × 8 = 80 Mb
Time floor   = 80 Mb / (100 Mb/s) = 0.8 s
```

If achieved payload throughput is instead 5 MB/s, the payload transfer takes `10/5 = 2 s`. The achieved payload rate is `5 × 8 = 40 Mb/s`, or `40/100 × 100% = 40%` of nominal line capacity. This is a payload-to-nominal-rate ratio, not exact wire utilization. Request setup, remote processing and other delays may increase total elapsed time beyond the transfer duration.

### 7.3 Latency-limited communication without high bandwidth use

Imagine ten sequential remote requests. Each sends a tiny input and receives a tiny result. Each takes an assumed 100 ms end to end, and each must finish before the next starts. Ignoring other work, the chain takes `10 × 100 ms = 1,000 ms = 1 s`. The network interface may transfer very few bytes and appear mostly idle. Increasing its nominal bandwidth might have little effect if the main delay is round-trip waiting or remote service processing.

**Evidence:** compare local transfer rates and link errors with aligned per-stage timing, endpoint timings and available transport evidence. If remote stage latency rises while local disk remains normal, communication or a remote dependency is plausible. Ask for attributed information through the responsible owner; do not contact endpoints or run active probes for this lesson.

**Applications:** remote database calls, object storage reads, external APIs, distributed training communication and token-streaming services. **Trade-offs:** concurrency or batching may hide some waits or amortize overhead, but can raise memory demand, upstream queueing, rate-limit failures and tail latency. Lesson 07 will introduce network metric definitions in detail.

## 8. GPU, software and mixed constraints

### 8.1 Accelerator execution versus input starvation

GPU-bound can describe a workload limited by accelerator execution, accelerator memory traffic or other accelerator-specific mechanisms; name the actual candidate constraint. A GPU may wait for CPU preprocessing, storage, host-to-device transfers or a remote input source. GPU busy time, memory occupancy and achieved useful throughput describe different quantities.

A simple synthetic AI inference scenario has a CPU preprocessing stage capable of 20 inputs/s and a GPU stage capable of 60 inputs/s when fed continuously, with one input per stage and all other capacities above 60/s. The ideal pipeline rate cannot exceed 20 inputs/s. A faster GPU alone cannot raise that ceiling while preprocessing remains at 20/s. Low GPU activity could be consistent with input starvation, but actual timings and queue behavior would be needed to diagnose a real system. Low GPU utilization is not by itself a verified waste or hardware fault.

### 8.2 Locks, synchronization and other dependencies

A lock is a coordination mechanism that restricts simultaneous access to shared state. A worker can spend time waiting for a lock held by another worker. A barrier makes workers wait until a required set reaches a synchronization point. A remote service may enforce a request limit; a worker pool may have too few available slots. These constraints can matter even when no single local hardware resource appears saturated.

In distributed training, all-reduce is a collective operation that combines values from participating workers and makes the combined result available to them. Workers may wait for communication or for a slower participant. A visible communication wait may be downstream of a slow worker rather than a network capacity problem. This is conceptual awareness; distributed algorithms and GPU profiling belong to later stages.

### 8.3 Bottlenecks can coexist and move

A memory pressure incident can increase paging I/O, which fills a storage queue, delays input and leaves the GPU waiting. The storage queue is a real constraint on the read path, but the upstream initiating mechanism may be memory pressure. Distinguish intermediate effects from the best-supported upstream cause.

```text
Candidate causal chain (requires evidence at each link)
Working-set demand rises --> memory pressure --> paging I/O increases
                                  |                    |
                                  |                    v
                                  +-----------> storage wait grows
                                                       |
                                                       v
                                           CPU/GPU input is delayed
                                                       |
                                                       v
                                           useful throughput falls
```

The arrows are hypotheses, not proof. A failing storage device could independently create similar I/O delays. More than one resource can be constrained at once, and a different phase or input may shift which resource matters.

## 9. Mathematical performance reasoning

### 9.1 Sequential work: add only nonoverlapping stage durations

**Purpose:** predict the effect of a stage improvement on total task latency in a simplified model.

The roadmap's supplied example is one task with three nonoverlapping stages. No queueing outside the stated stage durations, no other work and no changed output are assumed.

| Stage | Original duration |
|---|---:|
| Storage read | 70 ms |
| CPU computation | 20 ms |
| Network | 10 ms |
| Total | 100 ms |

```text
Baseline timeline (one character ≈ 5 ms)
Disk   DDDDDDDDDDDDDD
CPU                  CCCC
Network                  NN
Total: 100 ms; stages do not overlap.
```

The formula is `T_total = T_disk + T_cpu + T_network`, where every T is elapsed duration in the same unit. Thus `70 + 20 + 10 = 100 ms = 0.1 s`.

Speedup is `S = T_old / T_new` for the same work. Time reduction in percent is `(T_old − T_new) / T_old × 100%`. A speedup factor has no unit.

**Option A: double only the CPU-stage speed.** Assume the entire CPU-stage duration halves without affecting the other stages.

```text
New CPU time = 20 ms / 2 = 10 ms
New total    = 70 + 10 + 10 = 90 ms
Speedup      = 100 / 90 ≈ 1.111×
Reduction    = (100 − 90) / 100 × 100% = 10%
```

**Option B: double only the storage-stage speed.** Assume its full duration halves.

```text
New disk time = 70 ms / 2 = 35 ms
New total     = 35 + 20 + 10 = 65 ms
Speedup       = 100 / 65 ≈ 1.538×
Reduction     = (100 − 65) / 100 × 100% = 35%
```

**Option C: double both stages' speed.** Under the same independent assumptions: `35 + 10 + 10 = 55 ms`, speedup `100/55 ≈ 1.818×`, time reduction 45%.

```text
Modeled elapsed latency (each # = 5 ms)
Baseline     100 ms | ####################
CPU only      90 ms | ##################
Storage only  65 ms | #############
Both          55 ms | ###########
```

The storage option helps more in this model because it addresses a larger fraction of elapsed time. A drive advertised as twice as fast may not halve the full storage-stage duration: queueing, filesystem processing, caching and request mix may change. These are conditional calculations, not a purchase recommendation or measured speedup. Lesson 10 introduces Amdahl's Law formally.

### 9.2 When stages overlap

Do not add two overlapping elapsed durations as if they occur sequentially. Suppose two independent operations start together, one taking 40 ms and the other 60 ms. The result needs both. Under ideal overlap and no other overhead, completion occurs at 60 ms, not 100 ms. If the second operation depends on the first, the duration is 100 ms.

```text
Independent (ideal):       Dependent:
A [----40----]             A [----40----]
B [------60------]                      B [------60------]
  0             60 ms        0                          100 ms
```

This illustrates why measuring stage durations separately does not always identify the total request duration. You must understand dependencies, overlap and queueing.

### 9.3 Concurrent pipeline throughput ceiling

A pipeline permits different tasks to be served at different stages concurrently. Assume three independent stages, one visit per job, stable service capacities, enough buffers to support intended overlap, no shared-resource contention, no errors and no other bottlenecks.

```text
Input --> Stage A --> Stage B --> Stage C --> Completed jobs
           100/s       40/s       80/s
                        ^
              smallest stage capacity
```

The ideal steady-state rate is bounded above by the minimum stage capacity:

```text
Q_max ≤ min(Q_A, Q_B, Q_C)
      = min(100, 40, 80) jobs/s
      = 40 jobs/s
```

The rates are not added: a completed job requires all three stages. Under ideal full feeding and overlap the bound may be attained; actual throughput may be lower.

At 60 arrivals/s and 40 completions/s for 10 s, if no work is rejected, cancelled or otherwise lost, the total outstanding work increases by `(60 − 40) × 10 = 200 jobs`. This includes in-flight as well as queued work. The example assumes these average rates actually persist throughout the interval.

If B improves to 120 jobs/s, the new modeled upper bound is `min(100,120,80) = 80 jobs/s`. The limiting stage moves to C. If C then improves to 160 jobs/s, the bound becomes `min(100,120,160) = 100 jobs/s`. This illustrates shifting bottlenecks. It does not guarantee measured capacity, latency or correctness.

For a purely sequential single worker executing all three stages without overlap, with each stage taking the reciprocal of its stated rate, the theoretical time per job is `1/100 + 1/40 + 1/80 = 0.0475 s`, and the rate is approximately `1/0.0475 = 21.05 jobs/s`. This is a separate model with no concurrency. Do not confuse pipeline stage capacity with per-request latency.

### 9.4 Resource and cost trade-off

Suppose two fictional upgrades achieve the modeled times in §9.1. Option A costs an assumed ₹2,000 and saves 10 ms; Option B costs ₹3,500 and saves 35 ms. In this narrowly defined comparison, A costs `2,000/10 = ₹200 per ms saved` and B costs `3,500/35 = ₹100 per ms saved`. This is merely a hypothetical one-time cost per modeled latency reduction. It ignores deployment, reliability, lifecycle cost, other workloads and actual performance. No real purchase or cloud spend is required. A real decision needs measured representative workloads and approved costs.

## 10. Evidence-based workload classification and engineering trade-offs

### 10.1 Compare candidate bottlenecks

| Candidate | Look for compatible observations | What may weaken the hypothesis |
|---|---|---|
| CPU execution or entitlement | Relevant per-thread CPU use, runnable wait, quota throttling, useful throughput plateau | Relevant threads spend most time waiting for data or a remote result instead |
| Memory capacity pressure | Low available memory, pressure/reclaim or paging trends, associated slowdown | Stable availability and no relevant paging/pressure during symptom |
| Memory bandwidth or latency | Attributed traffic and memory access behavior; matched change reducing traffic/dependencies | Stalls explained mainly by unrelated locks, remote calls or another stage |
| Storage I/O | Read/write stage delays, request latency, queue and attributed I/O | Normal attributed device service while application waits elsewhere |
| Network path | Transport delay, delivery issues, rate or queue constraint in relevant path | Normal relevant path evidence while remote processing wait rises |
| Remote dependency | Slow remote stage with attributed endpoint queue or execution | Normal upstream handling and evidence of local transport or application delay |
| GPU/input pipeline | GPU stage times, input queue, engine activity, memory and transfer evidence | Input is consistently ready and a different stage limits useful completions |
| Software coordination | Lock or dependency wait, worker-slot limitation | Relevant work progresses without that wait; another resource is demonstrably constrained |

These are starting hypotheses, not universal thresholds. Absence of an observation weakens a hypothesis only if the relevant metric was measured correctly at an appropriate scope and interval. A missing counter is not evidence of absence.

### 10.2 A structured investigation method

1. Define the symptom and objective: e.g., correct documents/s fell while request latency increased.
2. Establish workload, measurement scope, interval, input size, version, expected result and baseline.
3. Map the stages and dependencies. Determine which stage delays could affect the chosen outcome.
4. Compare outcome metrics with resource-specific signals: resource usage, excess waiting and errors.
5. Propose a primary hypothesis and at least one plausible alternative. Write what each predicts.
6. Look for supporting and contradictory evidence from aligned observations. At least two compatible signals are a useful starting point, not a proof threshold.
7. Choose a safe discriminating check or a supplied controlled comparison; do not introduce new resource stress.
8. Report a provisional classification, confidence, missing evidence and an authorized next step. Revise if new evidence contradicts it.

An example of a falsifiable prediction: if storage queuing causes the slow read stage, attributed device request wait should increase in the relevant time window. If device request latency remains normal and the read stage waits primarily on an upstream service, the local storage hypothesis becomes less plausible. A prediction must be specific enough to be contradicted.

### 10.3 Why measurement scope matters

Suppose a host has 80% CPU utilization, but the application under investigation is in a container and spends most of its time waiting for network responses. The host utilization may belong to unrelated processes. Conversely, a container may be throttled while the host has idle CPUs. Compare host, process, thread, container, device and application metrics only when their relationships and observation windows are understood.

Linux pressure stall information reports time lost to resource contention according to its defined scope and averaging interval; it is not a percentage of resource capacity consumed. Windows and macOS expose their own CPU, memory, disk and network indicators with different accounting definitions. Disk request latency and queue metrics are tool-specific. Detailed OS and tool interpretation belongs to subsequent lessons; do not map similarly named metrics directly across platforms.

### 10.4 Industry applications and trade-offs

| Workload | Possible limiting mechanism | Engineering question |
|---|---|---|
| ETL pipeline reading and transforming records | Storage reads, CPU transform or memory pressure | Which stage limits correct records/s? Can less data movement help? |
| API service | Worker capacity, serial computation or remote waits | Does adding workers increase goodput without excessive latency or errors? |
| LLM inference service | CPU tokenization, GPU computation, accelerator memory or input transfer | Which stage prevents timely, correct responses? Compare equal model and token workload. |
| Distributed ML training | Input storage, accelerator execution, communication or synchronization | Are workers fed, and which dependency delays the next training step? |
| Developer workstation | Memory pressure, storage waits or competing CPU tasks | Is the slow application affected by the resource that looks busy? |

Batching, caching, compression and concurrency move demand between resources. Compression may reduce bytes transferred while increasing CPU work. Caching can reduce storage and network requests but use RAM and require freshness guarantees. More parallel work may consume more resources and create queueing. Improving speed by silently reducing input size, output quality or durability changes the work; it is not a fair comparison. Preserve correctness, privacy, security and reliability before considering cost or optimization.

## 11. Guided practical activity — Classify supplied workloads

**Purpose:** practice constructing and revising resource-constraint hypotheses. This is a lesson activity, not the module's later guided incident lab or assessed project.

**Materials:** paper or an existing private text editor, calculator, the supplied data below. No actual commands, network requests or workload execution are necessary. All observations are fictional. Do not manufacture them on your computer.

### 11.1 Draw and annotate

Draw the local task flow from §3.1, then add a remote fetch and GPU stage. Label the CPU, RAM, disk, network and GPU. Mark one possible waiting point at every resource. Show where a lock or dependency might prevent progress. Identify which observations would help distinguish each wait. Describe whether your drawing assumes sequential stages or overlap.

### 11.2 Four paper cases

Each case compares a normal reference with a slow observation of the same fictional input type, software and environment. Reported summaries use matching 10-second windows within each case, except that stage timing describes representative completed operations within those windows. The tables do not provide complete per-request traces. CPU figures are normalized to four equally accounted logical slots; no quota is specified unless separately supplied. All other unlisted evidence is UNKNOWN. Do not compare different cases as if they were the same machine or workload.

| Metric | Case A: CPU reference → slow | Case B: memory reference → slow | Case C: storage reference → slow | Case D: remote reference → slow |
|---|---|---|---|---|
| Correct completions / 10 s | 200 → 200 | 200 → 100 | 200 → 120 | 200 → 100 |
| Offered arrivals / 10 s | 200 → 300 | 200 → 200 | 200 → 200 | 200 → 200 |
| Relevant latency, representative ms | 50 → 120 | 50 → 180 | 50 → 160 | 50 → 200 |
| CPU aggregate busy % | 20 → 25 | 45 → 25 | 40 → 25 | 30 → 15 |
| Relevant serial worker / busiest logical CPU | 80% → near 100% | No persistent fully busy slot shown | No persistent fully busy slot shown | Worker spends time waiting remotely |
| Runnable work waiting | Rare → frequent | No notable increase | No notable increase | No notable increase |
| Available RAM / GiB of 16 | 6 → 6 | 6 → 0.3 | 6 → 6 | 6 → 6 |
| Swap-out / MiB/s | 0 → 0 | 0 → 30 | 0 → 0 | 0 → 0 |
| Reclaim/pressure indications | No increase shown | Rise markedly | No increase shown | No increase shown |
| Device mean request latency / ms | 2 → 2 | 2 → 25 | 2 → 35 | 2 → 2 |
| Device outstanding I/O (representative) | No increase shown | Rises | Rises | No increase shown |
| Relevant remote-stage latency / ms | Not applicable | Not applicable | Not applicable | 20 → 160 |
| Measured round-trip time / ms | Not applicable | Not applicable | Not applicable | 15 → 90 |
| Local NIC payload-rate proxy / nominal rate | Not applicable | Not applicable | Not applicable | 5% → 5% |

The completion and arrival counts do not specify failures, cancellations or outstanding work at the beginning and end of each window. Do not infer exact queue size or error rate from these rows. Case A's reference and slow windows deliberately have different offered demand; that is evidence of a plateau under increased input, not an identical-demand comparison. The other cases have equal offered arrival counts. Stage timing samples and aggregate resource observations alone do not prove causal attribution.

**Tasks for each case:**

1. Calculate reference and slow goodput in correct completions/s and the representative latency ratio.
2. Identify a plausible dominant mechanism and at least two observations supporting it.
3. State one alternative explanation and one observation that could contradict your primary hypothesis.
4. Request a safe next observation with metric scope and interval. Specify the responsible owner if unavailable locally.
5. State what cannot yet be concluded; do not recommend a hardware purchase.

### 11.3 Worked interpretation (read after attempting)

| Case | Goodput reference → slow | Latency ratio | Provisional classification |
|---|---|---:|---|
| A | 20 → 20/s | 120/50 = 2.4× | Possible serial CPU execution or CPU entitlement constraint |
| B | 20 → 10/s | 180/50 = 3.6× | Memory capacity pressure with possible secondary storage queueing |
| C | 20 → 12/s | 160/50 = 3.2× | Storage path service or queueing constraint |
| D | 20 → 10/s | 200/50 = 4× | Communication or remote dependency delay; specific network cause unresolved |

**Case A:** near-full relevant slot occupancy, runnable waiting and flat goodput as demand rises support a CPU-related explanation. An alternative is a memory-stalled or spinning thread, lock contention or effective resource limitation. Check attributed per-thread useful progress, wait state and entitlement over the same interval. If the critical thread actually spends most elapsed time blocked waiting on a remote service, reassess the serial CPU hypothesis. A 25% aggregate is not proof of spare usable execution capacity for that thread.

**Case B:** available memory fell to 0.3/16 × 100% = 1.875%; swap-out rose to 30 MiB/s, equivalent to 300 MiB across 10 seconds if that is the interval mean. Reclaim/pressure and storage delays increase together. The candidate upstream memory mechanism may generate extra disk I/O. An independent disk issue remains possible. Check per-process memory/fault activity and attributed storage requests. A repeat of the disk delay with stable memory pressure could weaken the upstream memory explanation. More RAM is not automatically the solution; the working set and other consumers need attribution.

**Case C:** device latency rises from 2 to 35 ms and outstanding I/O rises, while reported memory availability and swap-out are stable. Storage delay is a plausible mechanism; the I/O might belong to another process or a different device from the application's input. Obtain aligned application read-stage and attributed device/operation timings. If the application read is cache-served and its wait occurs elsewhere, revise the hypothesis. No disk failure is established.

**Case D:** remote-stage delay and RTT rise while the local disk is unchanged. Network/path waiting is plausible; endpoint queueing, remote execution or retries could also dominate. Local nominal rate fraction remains 5%, which does not rule out a path latency problem. Obtain aligned client stage/transport timing and remote service timing from authorized owners. If the relevant path is normal but endpoint handling consumes most elapsed time, shift the classification toward the remote dependency. No local NIC replacement is justified by this evidence.

### 11.4 Produce a private evidence record

Use the following template for one case. Preserve original values and distinguish the derived calculation from the interpretation.

```text
Case alias:
Evidence class: SUPPLIED-SYNTHETIC / CALCULATED / UNKNOWN
Window and scope:
Metric name and unit:
Original value(s):
Formula and calculation (if applicable):
Workload outcome:
Primary hypothesis:
Supporting observations:
Alternative explanation:
Disconfirming observation to seek:
Safe next check and owner:
Uncertainty and conclusion:
```

Optional real observation is not required. If you choose to supplement your study, follow the README: use only an existing monitor on an authorized healthy device, ordinary activity, no more than 30 seconds per window and three windows, no induced workload. Keep identifiers and screenshots private, do not change settings or elevate permissions, and stop if abnormal behavior occurs. Record unavailable metrics as UNKNOWN. A single observation does not demonstrate a real bottleneck or validate these fictional cases.

## 12. Independent practice and common misconceptions

Attempt the exercises without looking at the answer key. Include units, assumptions and evidence limits.

### 12.1 Exercises

1. Define a workload, bottleneck and saturation. Explain why the busiest device is not necessarily the bottleneck.
2. A four-slot CPU has busy times of 8, 2, 0 and 0 CPU-s during a 10-second window. Calculate aggregate utilization and each slot's utilization. What remains unknown?
3. A serial task occupies one logical CPU almost continuously, has runnable waiting and shows flat goodput as demand increases. Give a provisional classification and two alternative mechanisms to check.
4. Two systems have 16 GiB RAM. A has 0.2 GiB free, 6 GiB available and no notable paging. B has 0.2 GiB available and sustained page-out plus stalls. Which case supports capacity pressure and why?
5. A workload moves an assumed 6 GB at a sustainable bandwidth ceiling of 30 GB/s. Calculate the ideal transfer-time floor. Why is it not total execution time?
6. A chain of 2,000 strictly dependent reads takes an assumed 50 ns per read with no overlap. Calculate total latency in µs. Could bandwidth use be low despite these waits?
7. A disk completes 250 reads/s averaging 16 KiB. Calculate KiB/s and MiB/s. What else would you need to establish a storage bottleneck?
8. A request transfers 20 MB over a nominal 200 Mb/s link. Calculate the ideal transfer floor; at achieved 8 MB/s payload rate, calculate payload transfer duration. Explain the distinction.
9. A 5-stage sequential task spends 30 ms reading, 20 ms computing, 10 ms writing, 30 ms waiting remotely and 10 ms on final processing. If CPU computation alone becomes twice as fast, calculate new latency, speedup and time reduction.
10. Three independent pipeline stages have capacities 90, 30 and 60 jobs/s. Find the theoretical upper bound. Increase the second stage to 100 jobs/s and find the new bound and limiting stage.
11. At 50 arrivals/s and 30 completions/s for 8 s, assume no cancellations or drops. By how many jobs does outstanding work increase? Why is this not necessarily a queue-length measurement?
12. Two independent operations take 35 ms and 45 ms. Compare their ideal fully overlapping duration with sequential duration.
13. A GPU stage can handle 80 inputs/s, but CPU preprocessing supplies at most 25/s. What is the ideal pipeline throughput ceiling with one visit per stage and no other limits? Would doubling GPU capacity alone raise it?
14. An application gets slower, CPU and disk utilization stay low, and the remote stage takes longer. Give two plausible explanations and a discriminating evidence request. Why is low local utilization insufficient?
15. A disk queue increases at the same time as reclaim activity and swap-out. Draw a candidate causal chain; identify an alternative and a safe next check.
16. A proposed optimization reduces response time by omitting half of the required output. Explain why this cannot be compared as an equivalent-work improvement.

### 12.2 Answer guidance

1. Workload: defined operations with input/output, demand and context; bottleneck: constraint on a chosen performance outcome; saturation: excess demand/waiting. Busy work may be unrelated or sufficient for the objective.
2. Denominator `4 × 10 = 40 CPU-s`; busy total 10 CPU-s, aggregate 25%; slots 80%, 20%, 0%, 0%. Work attribution, capacity limits, contention, progress and waits remain unknown.
3. Possible serial CPU constraint. Check effective entitlement, memory stalls, spin/lock contention and remote or disk waits; use per-thread state and progress rather than aggregate alone.
4. B supports memory pressure because low available memory is accompanied by active paging and stalls. A may have useful reclaimable cache. Neither alone proves a leak.
5. `6/30 = 0.2 s = 200 ms`. Other computation, queues, overlap and real traffic patterns affect elapsed time.
6. `2,000 × 50 ns = 100,000 ns = 100 µs`. Dependent accesses can prevent sufficient concurrent transfers for high bandwidth utilization.
7. `250 × 16 = 4,000 KiB/s = 3.90625 MiB/s`. Need attributed application wait, device latency, queue, workload mix and relevant comparison; capacity and IOPS alone do not prove constraint.
8. `20 MB × 8 = 160 Mb`; `160/200 = 0.8 s` ideal. `20/8 = 2.5 s` at achieved payload rate. Protocol and endpoint/queue delays may increase elapsed time.
9. Original 100 ms, new `30 + 10 + 10 + 30 + 10 = 90 ms`, speedup `100/90 ≈ 1.111×`, reduction 10%. Assumes only stated stage time halves.
10. `min(90,30,60) = 30/s`; then `min(90,100,60) = 60/s`, stage three is the new ideal limit.
11. `(50−30) × 8 = 160 jobs` increase. Outstanding includes in-service work and the initial count is not given.
12. Ideal overlap `max(35,45) = 45 ms`; sequential `35+45 = 80 ms`.
13. `min(25,80) = 25 inputs/s`; doubling the second capacity does not change the modeled limit.
14. Remote endpoint queue/execution versus transport/path delay. Request aligned client stage, transport and upstream processing timings through authorized owners. The local interface may not be bandwidth-limited even when communication is slow.
15. Working-set demand → memory pressure → paging I/O → storage wait → slower application. Alternative: independent device contention. Ask for aligned process paging and device I/O attribution; no deliberate memory pressure.
16. Work and output contract changed. Measure equal required outputs and correctness, or separately document an explicitly accepted quality/performance trade-off.

### 12.3 Misconceptions to avoid

| Misconception | Correct reasoning |
|---|---|
| High CPU use proves CPU-bound. | Check which thread, useful work, waits and alternative mechanisms. |
| Low aggregate CPU proves there is no CPU constraint. | A serial worker or quota can constrain progress. |
| Memory-bound always means insufficient RAM. | Capacity, bandwidth and latency are different mechanisms. |
| Free RAM is the only measure of memory health. | Available memory, pressure and paging activity matter. |
| Fast SSD means no I/O waits. | Request patterns, queues, caching and contention matter. |
| Slow API response means slow internet. | Remote service execution, queues and client behavior may dominate. |
| Low NIC utilization means the network path is fine. | Latency, loss and upstream constraints can exist at low local data rates. |
| Low GPU busy percentage proves a GPU fault. | Input starvation, sampling or small workloads may explain it. |
| Add stage rates to get pipeline throughput. | For one visit per stage, the smallest independent sustainable capacity limits the ideal rate. |
| Add all stage durations to get request latency. | Account for dependencies, overlap and queueing. |
| A measured correlation establishes a cause. | Seek attribution, mechanism, counterevidence and a controlled comparison. |
| A faster resource always improves the application. | It may not be the constraint; other bottlenecks and costs can dominate. |

## 13. Learning outcomes and mastery verification

### 13.1 Closed-book mastery check

1. Describe a CPU-bound, memory capacity-bound, memory bandwidth-bound, memory latency-bound, storage I/O-bound and network-bound workload, with one plausible example of each.
2. Draw a local task flow including CPU, RAM, disk and output; extend it with a remote dependency and GPU. Identify four distinct potential waiting points.
3. A four-logical-CPU system shows 25% aggregate utilization, one slot near 100%, no disk wait and flat throughput despite added demand. Propose a serial CPU constraint rather than a general CPU shortage. Name relevant follow-up observations and explain what would make you revise your hypothesis.
4. The relevant thread in Question 3 is subsequently shown to spend most of its elapsed time waiting for a remote service, while a different background thread keeps a CPU busy. Revise the classification and propose two alternatives for the remote delay.
5. Reproduce the roadmap's 70/20/10 ms sequential example. Calculate the new latency, speedup and time reduction for doubling CPU only and storage only.
6. For the independent pipeline rates 100, 40 and 80 jobs/s, state the ceiling, assumptions and what happens if the middle stage rises to 120/s.
7. Explain the difference between memory pressure causing extra disk I/O and an independent disk problem. State a safe attributed evidence request that would help distinguish them.
8. Explain why low utilization may indicate blocked work, quotas, short bursts or insufficient demand rather than efficiency. Give an example where high utilization is compatible with good service performance.
9. Classify a supplied scenario from §11 using at least two compatible observations, an alternative, a falsifier and a limitation. Label the evidence correctly.
10. Explain why a synthetic calculation or diagnostic exercise does not demonstrate actual hardware performance or authorize a real system change.

**Answer guidance:** Q1–2 use §§3–8. Q3: serial CPU execution is plausible; check per-thread progress, scheduling wait, locks, memory behavior and effective CPU entitlement. Q4: remote dependency or transport delay is now more plausible for the critical thread; background CPU usage was not attributed. Check aligned upstream and client/transport timings. Q5: 90 ms, 1.111×, 10%; 65 ms, 1.538×, 35%. Q6: 40/s, then 80/s; independent stages, one visit per job, sufficient overlap and no other limits. Q7: compare attributed reclaim/paging and disk/application waits under matched conditions; the chain is not yet proven. Q8: high occupancy can accompany satisfactory correct completions and latency; low measured utilization may conceal waits or short peaks. Q9: see §11 after attempting independently. Q10: supplied observations are fictional and model outputs are conditional; no live result or intervention was performed.

### 13.2 Mastery gate and targeted remediation

Suggested lesson-level self-assessment: answer at least 8 of 10 correctly on the first attempt, then correct and independently explain every missed item before moving on. Require all calculations to include units and assumptions, and all classifications to be provisional unless the evidence establishes the mechanism. Safety and evidence integrity are mandatory regardless of score. This is a study checkpoint, not the final module project rubric.

| If you struggle with... | Revisit |
|---|---|
| Metric definitions and units | Lessons 01–02 |
| CPU, RAM and device data flow | §§3–5 and Modules 04–09 |
| CPU versus storage versus remote waiting | §§4, 6–7 |
| GPU input and mixed constraints | §8 |
| Sequential speedup, overlap, pipeline rate | §9, then repeat exercises 9–13 |
| Evidence and counterevidence | §§10–11 |

### 13.3 Revision sheet

| Quantity | Formula / reminder |
|---|---|
| Normalized CPU busy fraction | busy CPU-s / available CPU-s × 100% |
| Transfer rate | data amount / elapsed duration |
| Ideal transfer floor | data amount / assumed achievable ceiling |
| Device byte throughput | completed IOPS × mean bytes per operation |
| Sequential elapsed time | sum of nonoverlapping stage durations |
| Independent, fully overlapping stages | longest duration, assuming simultaneous start and no extra work |
| Speedup | old elapsed time / new elapsed time for equivalent work |
| Time reduction | (old − new) / old × 100% |
| Ideal independent pipeline upper bound | smallest sustainable stage capacity for one visit per stage |
| Change in outstanding jobs | arrivals − completions, assuming no other removals |

Record your examples, evidence labels, incorrect assumptions and remediation in `learning-notes.md` or the private learning workspace. Complete the readiness and mastery checks before advancing. Detailed CPU utilization, load and core-count interpretation is the subject of the next lesson, `04-cpu-utilization-load-and-core-count-interpretation.md`. No actual monitoring, profiling or production intervention is required to finish the core lesson.
