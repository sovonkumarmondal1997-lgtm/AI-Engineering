# Lesson 01 — CPU versus GPU Design Goals: Latency and Throughput

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `01-cpu-versus-gpu-design-goals-latency-and-throughput.md`  
**Level:** Foundational computer architecture  
**Suggested study time:** 75–90 minutes, plus remediation if needed

## 1. Purpose and learning objectives

In earlier computer architecture lessons, you learned how a processor executes instructions, performs arithmetic, accesses memory and produces results. This lesson builds on that foundation by asking an engineering question: why might two processors execute the same computational problem very differently?

A Central Processing Unit (CPU) is a general-purpose processor. A Graphics Processing Unit (GPU) is a processor whose architecture is particularly suited to executing large amounts of parallel computation. GPUs originated in graphics processing, but programmable GPUs also accelerate scientific computing, numerical analysis and artificial intelligence.

The central idea is that CPUs and GPUs have different design priorities. A CPU commonly emphasizes fast execution of individual instruction streams and flexible control. A GPU commonly emphasizes high aggregate processing rates across many independent pieces of work. These are tendencies, not absolute rules or guarantees of performance.

By the end of this lesson, you should be able to:

- Explain CPU and GPU roles and the architectural reasons for their different design goals.
- Distinguish latency, throughput, clock frequency, serial work and parallel work.
- Explain how CPU caches, branch prediction and out-of-order execution reduce delays, and how GPUs can hide delays by scheduling other ready work.
- Distinguish task parallelism from data parallelism and identify dependencies that constrain parallel execution.
- Trace a CPU-only computation and a CPU-plus-GPU computation, including dispatch, data movement and result readiness.
- Calculate throughput, end-to-end execution time, speedup and a simple idealized speedup limit.
- Explain why core counts, clock speeds and theoretical peak rates are insufficient to select hardware.
- Identify suitable candidate workloads for CPUs and GPUs, including their roles in AI training and inference.
- Make a conditional, evidence-based hardware placement recommendation without performing a benchmark or purchasing hardware.

### 1.1 Prerequisite knowledge

| Earlier module | Knowledge to recall | Why it matters here |
|---|---|---|
| 01 — Computer Systems and Digital Literacy | Hardware, software, CPU, GPU, RAM and storage | Identify which components perform work |
| 02 — Number Systems and Digital Data Representation | Arithmetic, units and ratios | Calculate rates and compare execution times |
| 03 — Digital Logic and Computer Building Blocks | Arithmetic logic unit (ALU) and logic operations | Understand execution resources |
| 04 — CPU Organization and Instruction Execution | Instructions, cores, registers, pipelines and control flow | Understand CPU and GPU execution priorities |
| 05 — Memory Architecture and Hierarchy | Caches, locality, latency and bandwidth | Understand why waiting for data matters |

Module 07's device interface concepts are helpful for interpreting the host/device connection; no bus calculations are required here. Complete the orientation in `README.md` and start the journal in `learning-notes.md`. No Python, CUDA, formal linear algebra, machine learning course or dedicated GPU is required.

**Readiness check:** Before continuing, answer these four questions: What is an instruction? What does an ALU do? Why might a cache reduce memory access delays? How many seconds are 100 milliseconds?

Self-check: an instruction specifies a processor operation; an ALU performs arithmetic and logic; a cache can serve reused data or instructions closer to execution resources; 100 ms = 0.1 s. If any answer is unclear, revisit the corresponding earlier module.

## 2. Begin with a computational problem

Imagine a store that needs to add a fixed delivery charge of ₹5 to each of eight synthetic prices. Each addition uses only its own input and the delivery charge.

| Item | Original price (₹) | Operation | Result (₹) |
|---:|---:|---|---:|
| 0 | 10 | 10 + 5 | 15 |
| 1 | 20 | 20 + 5 | 25 |
| 2 | 30 | 30 + 5 | 35 |
| 3 | 40 | 40 + 5 | 45 |
| 4 | 50 | 50 + 5 | 55 |
| 5 | 60 | 60 + 5 | 65 |
| 6 | 70 | 70 + 5 | 75 |
| 7 | 80 | 80 + 5 | 85 |

The **problem** is to calculate eight new prices. The **algorithm** specifies that each original price must have five added to it. The **processor** is the hardware that executes the required instructions. The **results** are the eight new prices.

A CPU can solve this problem. A GPU can also be used for an appropriate implementation. The mathematical result should be the same in this integer example, but the way work is scheduled and the time required can differ.

### 2.1 Serial execution

Serial (or sequential) execution means that the selected operations are performed one after another. In a simplified serial algorithm, a single worker processes all eight items in order.

```text
Item 0 -> Item 1 -> Item 2 -> Item 3 -> Item 4 -> Item 5 -> Item 6 -> Item 7
```

This is a description of an execution schedule, not a claim that a CPU must always execute every operation serially. A CPU may execute independent instructions concurrently, use multiple cores, or operate on several data elements with vector instructions.

### 2.2 Parallel execution

Parallel execution means that independent pieces of computation actually execute at the same time on available hardware resources. Suppose four imaginary workers each handle one addition per time slot.

```text
                 Time slot 1       Time slot 2
Worker A         Item 0: 15        Item 4: 55
Worker B         Item 1: 25        Item 5: 65
Worker C         Item 2: 35        Item 6: 75
Worker D         Item 3: 45        Item 7: 85
```

If each addition takes one arbitrary time unit, the serial schedule takes eight units and the ideal four-worker schedule takes two units. The same eight results are produced.

If preparing and distributing the work costs another three time units, the four-worker schedule takes five units overall. Its end-to-end speedup is 8 / 5 = 1.6, not 4.

All of these times are **SIM — synthetic teaching values**, not actual CPU or GPU instruction times. The workers are conceptual processing resources, not a literal mapping to physical GPU cores or threads.

### 2.3 Independence and dependencies

Not every computation can be divided into independent work.

Consider this sequence:

```text
A = 2 + 3       -> 5
B = A * 4       -> 20
C = B - 1       -> 19
```

The second operation needs A, and the third needs B. In this straightforward algorithm the dependency chain constrains when each operation can begin. More processing units do not remove these dependencies. A different algorithm may expose parallel work for some problems, but adding hardware alone cannot prove that such an algorithm exists.

Contrast the previous price example: item 7 does not require the result for item 0. The operations can be assigned to different workers without changing the intended result.

A **data dependency** exists when an operation needs a value produced by another operation. A **control dependency** occurs when the next operation depends on a decision, such as an if/else condition. Both matter when determining whether work can be safely executed in parallel.

### 2.4 Concurrency, parallelism and two forms of parallel work

Concurrency means multiple tasks are in progress during overlapping periods; they may take turns on one resource. Parallelism requires actual simultaneous execution. A system can support concurrency without parallel execution at a particular instant.

| Form | Meaning | Example |
|---|---|---|
| Data parallelism | Perform the same or similar operation on separate data elements | Add five to each of eight prices |
| Task parallelism | Execute distinct independent tasks concurrently on separate resources | Resize an image while reading a separate input file |
| Instruction-level parallelism | Execute independent instructions within an instruction stream with overlapping or simultaneous hardware work | A CPU calculates two independent expressions |

These forms may coexist. CPUs and GPUs both exploit parallelism, but they emphasize different execution organizations. Lesson 03 develops scalar, vector, SIMD and SIMT execution models; lesson 04 introduces GPU execution groups in detail.

## 3. What are latency and throughput?

### 3.1 Latency: how long one operation takes

Latency is the elapsed time between a defined starting event and a defined finishing event. In a service, request latency might mean the time from submitting one request until its complete response is available.

```text
Request submitted                          Result available
       |-------------------------------------------|
       t_start                                     t_end

Latency = t_end - t_start
```

The measurement boundary matters. An arithmetic instruction's latency, a device computation's duration, and an application's response latency are different quantities. Always identify what starts and ends the interval.

Common time units:

| Unit | Relationship to one second |
|---|---:|
| Second (s) | 1 |
| Millisecond (ms) | 1/1,000 |
| Microsecond (µs) | 1/1,000,000 |
| Nanosecond (ns) | 1/1,000,000,000 |

Example (SIM): a request starts at 20 ms and completes at 75 ms. Its latency is 75 − 20 = 55 ms, or 0.055 seconds.

Lower latency is often important when a person is waiting for a response, when control decisions depend on previous results or when a system has a strict response deadline.

### 3.2 Throughput: how much work completes per unit time

Throughput measures completed work divided by elapsed time. Its units depend on the work being counted: items/s, images/s, requests/s or tokens/s, for example.

```text
Throughput = number of completed work units / elapsed time in seconds
```

Example (SIM): 240 images complete in 120 ms.

1. Convert 120 ms to seconds: 120 / 1,000 = 0.12 s.
2. Divide the completed images by elapsed time: 240 / 0.12 = 2,000 images/s.
3. Check the result: 2,000 images/s × 0.12 s = 240 images.

This is an average rate during the specified observation window. It does not establish that the same rate can be maintained indefinitely or that every image has the same latency.

### 3.3 Why latency and throughput are not interchangeable

Suppose an imaginary processor can start four independent requests simultaneously. Each request requires 100 ms and all four complete together. Each request's latency is 100 ms, but throughput during that window is 4 / 0.1 = 40 requests/s.

The reciprocal of throughput is 1 / 40 s = 25 ms per completed request on average over that window. **It is not the actual 100 ms latency of an individual request.** Only under restricted assumptions, such as a continuously busy single worker processing one request at a time with no additional gaps, can reciprocal throughput coincide with average service time.

```text
Time (ms)      0                                100
Request A      [=================================] Done
Request B      [=================================] Done
Request C      [=================================] Done
Request D      [=================================] Done
```

Compare two synthetic systems receiving four requests simultaneously:

| Metric | System S: one worker, 40 ms each | System P: four workers, 100 ms each |
|---|---:|---:|
| Completion times from arrival | 40, 80, 120, 160 ms | 100, 100, 100, 100 ms |
| First response latency | 40 ms | 100 ms |
| Last response latency | 160 ms | 100 ms |
| Mean response latency | 100 ms | 100 ms |
| Total batch completion time | 160 ms | 100 ms |
| Throughput over complete batch | 25 requests/s | 40 requests/s |

System S gives the first response faster. System P finishes all requests sooner. The average response latencies happen to be equal in this example. There is no universal winner without an objective, arrival pattern and workload.

### 3.4 Clock frequency, cores and performance

Clock frequency is the rate of clock cycles in a clocked circuit. A frequency of 2 GHz means two billion cycles per second; a cycle lasts 0.5 ns at that frequency. This is not a statement that two billion instructions, additions or model predictions finish every second.

Instructions can require multiple cycles, several instructions can overlap or issue in one cycle, and execution resources can wait for data. Actual clocks can also vary with power, temperature and workload. Different processors may do different amounts of useful work per cycle.

A core is a hardware execution organization, but its meaning depends on architecture. A CPU core commonly contains instruction-control machinery and several types of execution resources. A marketed GPU arithmetic core or lane is not an entire equivalent CPU core. GPU execution organization is covered in lesson 04.

Therefore, dividing GPU core count by CPU core count, or comparing GHz alone, cannot establish application speedup. Peak arithmetic throughput is a capability under specified conditions, not a measurement of an actual application.

## 4. CPU architecture and latency-oriented execution

### 4.1 Why CPUs emphasize flexible control

A CPU executes general-purpose instruction streams and supports a wide variety of workloads: operating systems, browser logic, file handling, application control, data transformations and numerical calculations.

Many such workloads have irregular control flow, dependencies or unpredictable data access. A processor that can efficiently locate instructions and data, make control decisions and complete short chains of dependent work is valuable even if the workload cannot expose thousands of independent operations.

Modern high-performance CPU cores often include several mechanisms for reducing exposed delays. Not every CPU implements all of these mechanisms; small embedded cores can use much simpler designs.

### 4.2 Conceptual CPU architecture

```text
                    CPU package (simplified)
       +------------------------------------------------+
       | Core 0                       Other CPU cores   |
       | +--------------------------+  +-------------+  |
       | | Fetch / decode           |  | Own control |  |
       | | Branch prediction        |  | and compute |  |
       | | Scheduling / execution   |  +-------------+  |
       | | ALUs / vector / load-store|                  |
       | | Registers and local cache |                  |
       | +--------------------------+                   |
       |       Shared cache / memory interface          |
       +------------------------+-----------------------+
                                |
                            System RAM
```

The boxes show logical responsibilities, not actual silicon area, universal cache organization or a specific processor's physical layout. Real CPU packages vary in core types, shared caches, memory controllers and execution pipelines.

| Component or mechanism | Responsibility |
|---|---|
| Instruction fetch and decode | Obtain instructions and interpret the operations they request |
| Registers | Hold immediate operands, intermediate values and architectural state |
| Arithmetic logic units and other execution units | Perform arithmetic, logic, vector operations and other supported work |
| Load/store resources | Carry out data access operations |
| Pipeline | Overlap suitable stages of instruction processing |
| Cache | Retain useful data or instructions close to execution resources |
| Branch prediction | Anticipate a likely next instruction path |
| Out-of-order execution (where implemented) | Schedule ready independent work without waiting unnecessarily for earlier stalled instructions |

### 4.3 Recall the instruction execution process

For a simple conceptual operation such as adding two values, a processor must obtain the instructions, identify operands, perform the operation and make the result available to later work. Operand data may already be in registers or need to be fetched through the memory hierarchy.

```text
Fetch -> Decode -> Obtain operands -> Execute -> Make result available
```

This is a conceptual sequence. Real pipelines overlap stages, and some processors divide instructions into internal operations. Do not infer that each stage always lasts one cycle.

A pipeline can increase the number of instructions completed in an interval even when it does not reduce the latency of one particular instruction. That is an example of throughput improvement within a CPU.

### 4.4 Caches: reduce the delay of accessing reused data

Consider an application repeatedly reading a small lookup table. If the needed entries are in a nearby cache, the processor may avoid a slower memory access. This reduces exposed memory-access delay and may reduce traffic to deeper memory levels.

A cache miss means that the required data is not found in the checked cache level; the processor may need to access another cache level or system memory. Caches have finite capacity. Irregular access patterns or large working sets may limit their benefit.

Cache lookup does not make memory access instant, and GPU architectures also have caches. The relative size, sharing and organization of caches differ across designs.

### 4.5 Branch prediction: anticipate control flow

A branch changes which instructions execute next. For example, a parser might decide whether the next character is a digit or a separator.

```text
Read character
      |
Is it a digit?
   /       \
 Yes        No
  |          |
Accumulate   Handle separator
```

Some CPUs predict which path will be needed and begin processing instructions on that path before the outcome is known. A correct prediction can avoid waiting. If the prediction is wrong, incorrect speculative work is discarded and the correct path must be processed. The program must still produce architecturally correct results.

Prediction accuracy and cost depend on workload and processor design. This is one reason that branch-heavy workloads cannot be evaluated by arithmetic throughput alone.

### 4.6 Out-of-order execution: do ready work while waiting

Consider this simplified set of operations:

```text
Instruction A: Read X from memory
Instruction B: Add 1 to X        (depends on A)
Instruction C: Multiply 3 by 4   (independent of A and B)
```

If A is waiting for memory, B cannot calculate its result. On a CPU supporting out-of-order execution, C may execute while A is waiting, provided the implementation can establish that it is safe to do so. The hardware maintains correct dependencies and architectural results.

This does not make X arrive earlier. It reduces wasted opportunities to do other useful work. It also does not allow the processor to arbitrarily reorder dependent operations or ignore memory-ordering rules.

The CPU's approach combines reducing some delays (for example, cache hits) with overlapping independent work. This costs hardware resources for control, prediction and scheduling. CPUs also support multi-core, vector and other throughput-enhancing execution. Calling CPUs purely serial would be incorrect.

## 5. GPU architecture and throughput-oriented execution

### 5.1 Why GPUs emphasize parallel computation

Graphics workloads often involve many pixels, vertices or other data elements that can be processed with similar arithmetic. Scientific and AI workloads can expose comparable parallel work across arrays, images and numerical tensors (collections of numbers).

A GPU architecture commonly allocates substantial hardware resources to parallel arithmetic and supports many logical threads in flight. A logical thread is a unit of execution with its own computation state; it is not necessarily a dedicated physical arithmetic unit. The device schedules logical work over available execution resources.

GPU control mechanisms and memory systems are not absent. Instead, the design balances control, storage and computation differently to achieve high aggregate work rates for suitable workloads. Actual designs, including graphics-oriented and compute-oriented GPUs, vary.

### 5.2 Conceptual GPU architecture

```text
                    GPU device (simplified)
       +----------------------------------------------+
       | Command processing and work distribution     |
       |                 |                            |
       | +--------------+  +--------------+          |
       | | Compute      |  | Compute      |   ...    |
       | | group A      |  | group B      |          |
       | | Scheduler    |  | Scheduler    |          |
       | | Lanes/units  |  | Lanes/units  |          |
       | | Local state  |  | Local state  |          |
       | +--------------+  +--------------+          |
       |       Cache and memory interfaces            |
       +------------------------+---------------------+
                                |
                    Device-accessible memory
```

In NVIDIA GPUs, Streaming Multiprocessors (SMs) are important groupings of execution resources. AMD GPUs use Compute Units (CUs), among other architecture-specific groupings. They are analogous at a broad conceptual level, not identical structures or comparable core counts.

The labels above do not imply that every GPU has dedicated physical memory or that a compute group has a fixed number of lanes. Lesson 02 distinguishes physical memory arrangements, lesson 04 explains execution group terminology, and lesson 05 develops the memory hierarchy.

### 5.3 Latency hiding: schedule other ready work during waits

Suppose a device is processing many independent groups of logical threads. Group A needs data from memory, so its next operation cannot yet proceed. If group B has ready arithmetic and the scheduler and execution resources permit it, the device can issue work from B rather than leaving all of those resources idle. Other groups may similarly contribute ready work.

```text
Toy scheduler trace (one issue opportunity per slot)

Slot              1       2       3       4
Group A           load    wait    wait    add
Group B           ready   add     done    --
Group C           ready   ready   add     done
Selected issue    A       B       C       A
```

In this illustration, A's data becomes available after slot 3, allowing its dependent addition to issue in slot 4. Real hardware may select eligible work differently or issue multiple operations; this is not a cycle-accurate architecture model. The important principle is that B and C can make progress while A waits.

**Latency hiding does not necessarily reduce the memory access latency experienced by A.** It can raise overall throughput by making productive use of execution resources during A's wait. If there are no eligible groups, dependencies constrain progress, or memory bandwidth is saturated, the device may still stall.

Resident logical work consumes finite hardware state and memory resources. More in-flight work is not automatically better; it can encounter resource limits or competition. Detailed scheduling, warps, wavefronts and occupancy are reserved for lesson 04.

### 5.4 Regular and irregular workloads

A regular workload performs similar operations on many independent data elements. The price example is regular. In an image, changing the brightness of each pixel independently is another example (provided the chosen operation does not need neighboring outputs).

An irregular workload may involve varied decisions, unpredictable memory locations or different amounts of work per item. Consider an imaginary group of four independent records: two require addition, one multiplication, and one rejection. Depending on the GPU programming model and hardware, the different instruction paths may require separate group work or inactive lanes. Lesson 03 explains this more precisely.

Irregular workloads are not automatically unsuitable for a GPU. A sufficiently large workload, suitable representation and well-designed implementation may still benefit. The beginner goal is to recognize what evidence is needed rather than to declare a device universally superior.

## 6. Comparing CPU and GPU design priorities

| Characteristic | Typical general-purpose CPU | Typical parallel-compute GPU |
|---|---|---|
| Design emphasis | Low execution delay for individual instruction streams and flexible control | High aggregate processing rates across many work items |
| Hardware organization | Relatively complex cores with control and multiple execution units | Groups of parallel execution resources and schedulers |
| Parallelism | Multiple cores, overlapping instructions and vector operations | Many logical threads and parallel arithmetic resources |
| Handling waits | Cache, prediction, independent instruction scheduling and other mechanisms | Ready-work scheduling, caches and many in-flight operations |
| Workload strengths | Control-heavy, dependent, small or varied computations; also parallel workloads | Large, regular and parallel computations with suitable data access |
| Limitations | Aggregate parallel arithmetic can be constrained relative to suitable accelerators | Launch and movement overhead, dependencies, irregular work and finite resources |

The table describes typical architectural tendencies. It does not imply that GPUs have no control logic, CPUs have no parallel execution, or every GPU has greater memory bandwidth or computational performance than every CPU. Hardware choice requires workload-specific evidence.

## 7. Host-device execution and overhead

### 7.1 CPU-only path

```text
Start application work
        |
Prepare input in host memory
        |
CPU executes computation
        |
CPU consumes result
        |
End: result available to application
```

The CPU-only path may involve multiple CPU cores, vector operations and memory transfers within the system. It is not necessarily a serial implementation. Its elapsed time includes all the work inside the chosen measurement boundary.

### 7.2 CPU-plus-GPU path

A CPU-based host application commonly prepares inputs and coordinates accelerator work through software layers. The GPU executes submitted device work. For an illustrative discrete GPU with separate device memory, a typical path is:

```text
HOST                                      DEVICE
Application prepares input
        |
Runtime / driver coordinates dispatch -----> Command processing
        |                                          |
Host memory ======== input data transfer =====> Device memory
                                                   |
                                             GPU computation
                                                   |
Host memory <======= required output transfer == Device results
        |
Result ready / application consumes output
```

The diagram separates the control path from data movement. An actual runtime may enqueue copies and computation in different orders as long as their dependencies are respected. Data that is already device-resident may not need to cross the host/device link again; integrated or coherent-memory systems can use different arrangements. Lesson 02 covers physical memory arrangements, lesson 07 covers transfer overhead, and lesson 11 covers the runtime stack.

**Dispatch overhead** is time spent arranging or submitting device work. **Transfer overhead** is time attributable to moving the necessary data. **Synchronization** establishes that required work has completed before dependent work consumes its result. Host software may return from a submission operation before the device has completed it.

Do not confuse dispatch completion with computation completion. A host timer that stops immediately after submission might count only submission time, not time until the result is ready.

### 7.3 A simple end-to-end time model

For a deliberately sequential path with no overlap:

```text
GPU path time = input preparation
              + input transfer
              + dispatch
              + device compute
              + output transfer
              + result processing
              + other waiting (if not already included)
```

Use nonoverlapping intervals to avoid counting the same waiting time twice. Synchronization is not an automatic extra full compute interval: if a wait covers computation already counted, that time must not be added again.

With overlap, some stages can run concurrently, so adding all stage durations can overestimate elapsed time. For this lesson, every timing example explicitly assumes sequential stages unless stated otherwise. Detailed scheduling, profiling and critical-path modeling belong in later lessons.

## 8. Worked calculations: performance interpretation

All numerical timings in this section and the rates and speedups derived solely from them are synthetic (SIM). The calculations are estimates within hypothetical models, not the evidence class EST used for estimates derived from external evidence such as published specifications. They are not measured hardware performance or purchasing guidance.

### 8.1 Roadmap example: 100 independent items

Compare two implementations of an equivalent workload producing 100 correct results. Assume inputs are ready at the start, the result is available at the end, no overlap, and identical work and correctness. Other costs are assumed equal or absent from this teaching example.

| Stage | CPU-only path | CPU-plus-GPU path |
|---|---:|---:|
| Compute | 100 ms | 10 ms |
| Dispatch and transfers | 0 ms of accelerator-specific overhead | 20 ms |
| End-to-end elapsed time | 100 ms | 30 ms |
| Completed items | 100 | 100 |

The zero value excludes accelerator-specific costs, not all CPU instruction or memory overhead; those are already included in the assumed CPU time.

**CPU throughput**

```text
100 ms = 0.100 s
100 items / 0.100 s = 1,000 items/s
```

**GPU-assisted throughput**

```text
10 ms + 20 ms = 30 ms = 0.030 s
100 items / 0.030 s = 3,333.33... items/s
```

**Compute-only ratio**

```text
100 ms / 10 ms = 10×
```

**End-to-end speedup**

```text
Baseline time / alternative time
= 100 / 30
= 3.333...×
```

The alternative implementation completes the full workload about 3.33 times as fast by elapsed-time ratio, not 10 times. The reduction in elapsed time is (100 − 30) / 100 × 100% = 70%.

```text
CPU-only:  [====================] 100 ms
GPU path:  [OOOO][==]              30 ms
             O = dispatch and transfers (20 ms)
             = = computation (10 ms on GPU path)

Each character inside the bars represents 5 ms.
```

The calculation describes aggregate batch throughput over each completion window. It does not establish each item's individual response latency, since item arrival and individual completion events have not been supplied.

### 8.2 Why a small workload can be slower on a GPU

Assume a single small task takes 0.4 ms on a CPU. The GPU computation takes only 0.1 ms, but dispatch and transfers add 0.9 ms sequentially.

```text
CPU-only total = 0.4 ms
GPU path total = 0.1 + 0.9 = 1.0 ms
Speedup (CPU baseline / GPU path) = 0.4 / 1.0 = 0.4×
```

A speedup less than 1 means the alternative is slower. Here the GPU-assisted path takes 1.0 / 0.4 = 2.5 times the CPU-only time. Although the assumed GPU computation is faster, the additional overhead dominates.

For a larger task, computation may be large enough to amortize (spread across many items) the overhead. That does not guarantee acceleration: memory capacity, bandwidth, parallelism and software support may impose different limits.

### 8.3 Estimate a break-even point under simplified assumptions

Imagine two synthetic timing models for N positive whole-number items:

```text
CPU time = 2 × N ms
GPU path time = 12 + 0.5 × N ms
```

The 12 ms term is fixed overhead for this toy model; the 0.5 ms per item represents an assumed average incremental GPU compute time over the modeled range. Actual GPU timings need not scale linearly.

Set both times equal:

```text
2N = 12 + 0.5N
1.5N = 12
N = 8 items
```

| Items | CPU time | GPU path time | Lower elapsed time |
|---:|---:|---:|---|
| 1 | 2 ms | 12.5 ms | CPU |
| 8 | 16 ms | 16 ms | Equal |
| 20 | 40 ms | 22 ms | GPU path |

In this model, the GPU path is faster for N > 8. This threshold belongs only to the specified equations. Real transfer overhead can depend on data size, and GPU computation may scale differently as execution resources fill or memory limits are reached.

### 8.4 Idealized speedup limit from serial work

An application takes 100 ms on a baseline CPU. Of that time, 20 ms belongs to work that cannot be accelerated by the proposed change, and 80 ms belongs to a parallelizable stage. Suppose the latter becomes four times faster, with no extra overhead.

```text
New elapsed time = 20 + 80/4 = 40 ms
End-to-end speedup = 100 / 40 = 2.5×
```

Even if the parallelizable stage took nearly zero time, the 20 ms remaining work would still need to complete. The limiting speedup is 100 / 20 = 5×, assuming unchanged fixed work and no extra overhead.

In general, for a fixed workload, a simple idealized model (Amdahl's law) is:

```text
P = fraction of original elapsed time that can be accelerated
K = speedup factor of that portion (ideal parallel scaling may use K workers)
S = 1 / ((1 - P) + P/K)
```

With P = 0.8 and K = 4, S = 1 / (0.2 + 0.2) = 2.5. If acceleration adds 10 ms of nonoverlapping overhead to the example, the new time is 50 ms and the speedup is only 2×.

This model assumes a fixed amount of work, a specified accelerated fraction and unchanged unaccelerated time. It is not a prediction of actual GPU performance, nor a limit for all possible algorithm changes or larger workloads. Detailed scaling analysis is deferred to module 17.

### 8.5 Batch size: throughput versus response latency

A batch is a collection of inputs processed together. Consider an illustrative serving system that takes 8 ms to process one input or 20 ms to process a batch of eight. Assume all inputs for each batch are available at the start, all results become available together, and the times describe the same service boundary.

| Batch size | Service time | Service throughput over batch |
|---:|---:|---:|
| 1 | 8 ms | 1 / 0.008 = 125 items/s |
| 8 | 20 ms | 8 / 0.020 = 400 items/s |

Batching improves service throughput in this scenario while increasing an individual input's time inside the batch from 8 to 20 ms. If one request additionally waits 15 ms for a batch to fill, its response latency is at least 35 ms (assuming no other delay).

More batching can also increase memory use, and not every input or workload can be batched efficiently. A serving engineer must balance latency targets, throughput requirements, resource capacity and correctness. These values are synthetic and do not predict any particular inference engine.

## 9. Practical applications in AI and engineering

### 9.1 Typical hybrid AI system

Machine learning training means adjusting a model's parameters (learned numerical values). Inference means using the model to produce a result from new input, ordinarily without training updates. Both often involve large collections of arithmetic operations that may benefit from GPUs.

```text
Input files or request
          |
CPU / application: parse, validate, prepare input
          |
Dispatch eligible numerical work
          |
GPU: parallel numerical operations on arrays or tensors
          |
CPU / application: use, format or return result
```

For a language-model application, input preparation may include tokenization (converting text into numerical token identifiers), while device computation may include numerical operations in neural network layers. This is a possible deployment arrangement, not a required architecture. CPUs can run model computations, GPUs can accelerate some preprocessing and other accelerators may be suitable. Particular operators, model sizes, software and memory arrangements determine what actually runs where. Training/inference resource differences are developed in lesson 15.

### 9.2 Workload placement examples

| Workload | Initial candidate | Reason and limitation |
|---|---|---|
| Branching parser for one short record | CPU | Low overhead and flexible control; a large batch or alternate algorithm may expose parallel work |
| Add values independently across 10,000 array elements | GPU candidate | Parallelizable work; CPU vectorization or small transfer/compute ratio can change the result |
| Large image batch with similar pixel operations | GPU candidate | Regular parallel computation; data movement, memory capacity and operator support matter |
| Small tabular prediction with strict response target | CPU candidate | Low setup overhead may matter; a sufficiently large model or batch may favor an accelerator |
| Large dense neural-network training computation | GPU or specialized accelerator candidate | Many numerical operations; software, memory, data supply and model constraints must be checked |
| Application control, file access and request orchestration | CPU candidate | Often irregular, external-I/O-dependent or control-heavy; acceleration may help individual stages |

Candidate does not mean proven best. A workload can be limited by its input/output system instead of CPU or GPU arithmetic. For instance, if data preparation cannot keep up with a GPU, increasing device compute capacity alone may have little effect on the entire pipeline.

### 9.3 Resource, power and cost trade-offs

An accelerator has finite memory, power and thermal limits. Faster arithmetic may require additional memory traffic, data preparation, device allocation or specialized software. An idle or underfed device can waste available compute capacity. Larger batches can occupy more memory and create additional wait time.

A low-power CPU may suit a small workload; a GPU may complete a large workload quickly enough to lower total energy or compute expense. Neither result is guaranteed by processor type. Energy depends on power integrated over time, and cost depends on the resources allocated, their duration and pricing or ownership costs. Actual decisions require comparable useful output, quality, measurements and relevant constraints.

This lesson requires zero incremental spending. No hardware purchase, cloud provisioning, power tuning, driver modification or benchmark is necessary.

## 10. Common mistakes and evidence-first troubleshooting

| Misconception or symptom | Correct interpretation or next reasoning step |
|---|---|
| A GPU is always faster than a CPU | Compare the workload's dependencies, scale, overhead, software support and full result-ready time |
| CPUs only execute one thing at a time | CPUs use multiple cores, instruction overlap, vector operations and other forms of parallelism |
| Every logical GPU thread has its own physical core | Logical work is scheduled onto finite reusable execution resources |
| More clock frequency or cores guarantees speedup | Architectural differences, work per cycle, memory and control patterns matter |
| Throughput is always the reciprocal of request latency | Concurrent or batched work can break that equality; define the boundary and completion events |
| GPU arithmetic completes quickly, but the application is slow | Inspect the assumed or measured preparation, transfer, queuing, dispatch and result-processing stages |
| High GPU activity proves maximum useful arithmetic | Activity is not the same as achieved arithmetic performance or end-to-end efficiency; lesson 16 develops telemetry |
| A GPU is installed, so every AI program uses it | The device, operating system, driver, runtime and application must be compatible; lesson 11 covers these layers |
| Synthetic timing ratios are benchmarks | They illustrate a model; actual performance requires authorized measurements with documented conditions |

### 10.1 A safe diagnostic reasoning flow

Suppose an application is described as slow after adding a GPU. That symptom alone does not establish a cause.

1. Define what is slow: first response, batch completion, aggregate throughput or another metric.
2. Confirm that the comparison uses equivalent work, input sizes, output quality and measurement boundaries.
3. Trace the stages: host preparation, dispatch, movement, device computation, result readiness and downstream work.
4. Identify possible explanations. Small batches may be overhead-dominated; inputs may arrive slowly; the workload may have limited parallelism; or the intended software backend may not be using the device.
5. Identify a discriminating observation to collect later in an authorized environment (for example, a documented stage duration or a validated software compatibility record). Do not treat a hypothesis as a verified cause.
6. Compare alternatives and record uncertainty. Do not change system settings or run resource-intensive tests merely to support a guess.

This is a conceptual troubleshooting framework. No monitoring commands, profiling sessions or compatibility experiments are needed in this lesson.

## 11. Guided practical activity — Compare execution schedules on paper

**Purpose:** Reinforce independent work, latency, throughput and overhead. This is a lesson-level activity, not the formal module lab or project.

**Tools:** Paper and pencil, or an existing calculator and approved plain-text editor. Use synthetic inputs only. If a safe workspace has not been established, use paper. No command-line access, GPU, software installation, administrator privileges or cloud service is needed.

### 11.1 Schedule eight additions

Write the eight input prices from section 2. Compute each result sequentially. Draw a second schedule with four hypothetical workers, two rounds and identical results. Verify each output against the original input.

Assume each addition costs 1 time unit, and four-worker scheduling adds 3 time units. Record serial duration, parallel compute duration, overall parallel duration and end-to-end speedup. Expected results: 8, 2, 5 and 1.6× respectively.

### 11.2 Draw the two system paths

Draw the CPU-only path and the host-plus-device path. Label input, memory, compute, dispatch, transfer and result readiness. Explain why the discrete GPU transfer arrows are not a universal requirement for every physical memory arrangement. Mark the diagram as conceptual rather than a literal system inventory.

### 11.3 Recompute the roadmap timing case

Using the 100-item example, calculate both throughputs and speedup without looking at section 8.1. Draw the timing comparison. Explain why the 10× compute-only ratio is not the 3.33× end-to-end speedup. Record all assumptions and units.

### 11.4 Compare two candidate workloads

Write a short recommendation for a single branching record parser and a large independent arithmetic workload. For each, state the likely candidate, at least one reason it might not win, and what evidence would be needed to verify the recommendation.

### 11.5 Record evidence and results

In `learning-notes.md`, use the lesson 01 record and the session template. Suggested evidence ID: `L01-E01` (add separate identifiers for additional exercises as needed). Record date, route, explanation, own diagram, first calculation attempt, trade-off, correction and mastery status.

| Evidence class | What to record in this activity |
|---|---|
| SIM | Hypothetical work times, worker counts, supplied workload descriptions and calculations based solely on these inputs |
| EST | Not required here; use for estimates based on external evidence such as a published specification, with assumptions stated |
| SPEC | Not required; only use for actual published specifications if encountered later |
| OBS | No live hardware measurement is required or expected |
| UNKNOWN | Actual CPU/GPU execution time, device compatibility and practical performance are not established |

Paper calculations are completed learning activities; they do not demonstrate live GPU execution. Do not record personal identifiers, unrelated logs or system screenshots. Use only minimal authorized evidence. Retain original attempts before checking solutions and do not modify the frozen lesson file to store personal notes.

## 12. Independent practice

Attempt these without viewing the answer key. Show your reasoning and units. Use the same evidence labels as above.

1. Explain a CPU and GPU in your own words. Name one useful architectural mechanism for each, and explain why the devices complement each other.
2. A request starts at 12 ms and ends at 47 ms. Calculate latency in milliseconds and seconds.
3. A CPU completes 120 items in 120 ms. A GPU-assisted path takes 15 ms compute plus 25 ms other sequential work for the same items. Calculate both throughputs and end-to-end speedup. This is also the independent exercise in `learning-notes.md`.
4. Eight independent additions require 1 arbitrary time unit each. Two imaginary workers execute them in parallel, with 2 time units of scheduling overhead. Calculate ideal compute time, total time and speedup relative to serial execution.
5. A baseline takes 200 ms. A 150 ms portion is accelerated by a factor of 5, the remaining 50 ms is unchanged, and 20 ms of overhead is added. Calculate the new total and speedup. What is the ideal no-overhead limit if the accelerated portion approached zero time?
6. A service completes a batch of six requests in 30 ms. All requests arrive together and finish together. Calculate throughput and individual response latency. Is 1 / throughput the response latency?
7. CPU time is 1.5N ms, and the alternative time is 10 + 0.5N ms. Find the modeled break-even count and compare the two paths for 16 items.
8. Draw the dependency chain for A = 4 + 2, B = A × 3, C = B + 7. Contrast it with three independent additions. Explain why adding execution resources is not enough to remove the original dependencies.
9. Explain why a clock frequency of 3 GHz does not prove a processor executes three billion instructions or produces three billion model outputs per second.
10. A team claims that a GPU application is 10× faster after timing only the device compute phase. Identify at least three conditions or missing quantities you would need before accepting an end-to-end claim.

### 12.1 Answer key — consult after your first attempt

1. CPU: general-purpose processing and flexible control, with mechanisms such as caches or branch prediction. GPU: many parallel logical work items and scheduling to use ready work. Both execute arithmetic and support parallelism; placement depends on workload.
2. 47 − 12 = 35 ms = 0.035 s.
3. CPU: 120 / 0.120 = 1,000 items/s. GPU path: 15 + 25 = 40 ms; 120 / 0.040 = 3,000 items/s; speedup = 120 / 40 = 3×.
4. Ideal parallel compute = 8 / 2 = 4 units. Total = 4 + 2 = 6 units. Speedup = 8 / 6 ≈ 1.33×.
5. New time = 50 + 150/5 + 20 = 100 ms. Speedup = 200/100 = 2×. Ideal no-overhead limiting speedup = 200/50 = 4×, with the unchanged-work assumption.
6. Throughput = 6 / 0.030 = 200 requests/s. Each response latency is 30 ms under the stated arrival/completion conditions. Reciprocal throughput is 0.005 s = 5 ms, not 30 ms.
7. 1.5N = 10 + 0.5N, so N = 10. At N = 16: CPU = 24 ms, alternative = 18 ms, speedup = 24/18 ≈ 1.33×. These are toy model estimates.
8. A = 6, B = 18, C = 25; B needs A, C needs B. Independent additions need not wait for each other. More units alone do not eliminate data dependencies in the original chain.
9. 3 GHz describes clock cycles per second. Instruction issue/completion rates depend on architecture, dependencies, memory and stalls; model outputs require many operations and an application execution path.
10. Confirm equivalent inputs and output correctness, same full measurement boundary, input/output transfers, dispatch, completion synchronization, host preparation, queue delay and result-processing costs where applicable. Timing must reflect completed work. More than one valid answer is possible.

## 13. Lesson summary and formula reference

| Concept | Essential idea |
|---|---|
| CPU | General-purpose processor commonly designed for responsive individual instruction streams and flexible control |
| GPU | Processor commonly designed for high aggregate throughput across many parallel work items |
| Serial execution | Work proceeds in sequence |
| Parallel execution | Independent pieces actually execute simultaneously on hardware |
| Latency | Time between a specified start and result-ready event |
| Throughput | Completed work units per elapsed unit of time |
| Latency hiding | Make progress on other ready work while some work waits |
| Overhead | Additional work such as dispatch or transfers needed to coordinate computation |
| Speedup | Baseline elapsed time divided by alternative elapsed time for equivalent work |
| Bottleneck | A constraint that limits progress toward a specified performance objective |

```text
1 second = 1,000 milliseconds
Latency = finish time - start time
Throughput = completed items / elapsed seconds
Speedup = baseline elapsed time / alternative elapsed time
Time reduction (%) = (baseline - alternative) / baseline × 100
Sequential path time = sum of nonoverlapping stage durations
Idealized partial acceleration = 1 / ((1 - P) + P/K)
```

Use the same measurement boundary and equivalent work when comparing rates or elapsed times. Define P and K explicitly when using the final formula. These arithmetic relationships do not turn a synthetic workload into measured performance.

## 14. Mastery verification and progression

Complete the following without notes, then record your result in `learning-notes.md`. These are proposed lesson-level learning checks, not replacements for the module's project, practice questions or weighted mastery assessment.

- [ ] Explain both design goals and at least two relevant internal CPU mechanisms and one GPU latency-hiding mechanism.
- [ ] Draw CPU-only and CPU-plus-GPU paths, including the dispatch and data movement boundaries.
- [ ] Distinguish logical work items from physical execution units and task parallelism from data parallelism.
- [ ] Reproduce the roadmap example: 1,000 items/s, about 3,333 items/s and about 3.33× end-to-end speedup. Explain the 10× compute-only ratio.
- [ ] Solve a new timing example with correct units and an explicit boundary. For self-check, use a batch of 90 items taking 90 ms on the CPU versus 12 ms compute + 18 ms other work (expected: 1,000 items/s, 3,000 items/s, 3× speedup).
- [ ] Explain why a branching single-record parser and 10,000 independent additions have different placement considerations. State at least one condition that could reverse the initial candidate choice.
- [ ] Explain why higher clock frequency, a greater core count or faster device compute alone does not establish end-to-end superiority.
- [ ] Explain the batch-size latency/throughput trade-off and distinguish estimated performance from live measurements.
- [ ] Complete the guided activity and independent practice, correct any misconceptions and record honest evidence classes and remaining gaps.

Mark PASS only when you can reproduce the required calculations and explain these distinctions independently. If a check fails, mark REMEDIATE, revisit the relevant section and solve a different comparable example. If you cannot access a prerequisite, mark the relevant dependency UNKNOWN or BLOCKED as appropriate; the paper-based route does not require an actual GPU. Do not mark learner mastery simply because this file has been read.

| If you struggle with… | Revisit |
|---|---|
| Instructions, execution units or ALU | Earlier modules 03 and 04; sections 2 and 4 |
| Cache or memory delays | Earlier module 05; sections 4.4 and 5.3 |
| Serial versus parallel work | Section 2 and the paper schedule |
| Unit conversions and timing ratios | Sections 3 and 8; independent questions 2–7 |
| Architecture and workload selection | Sections 4–7 and 9 |
| Unsupported performance claims or evidence labels | Sections 10–11 |

### 14.1 Connection to the next lesson

You now have the conceptual tools to explain why CPUs and GPUs have complementary roles. The next lesson examines where the data they process physically resides: integrated GPUs, discrete GPUs and shared system memory. That distinction influences data movement, available capacity, bandwidth and the overhead discussed here.

**Next scheduled file:** `02-integrated-versus-discrete-gpus-and-shared-memory.md`

Complete your own mastery record before advancing. This lesson does not require or establish CUDA/ROCm programming capability, production performance profiling or GPU administration competence.
