# 14 — Cores, Hardware Threads and Simultaneous Multithreading

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Introductory processor topology and thread-level parallelism; master topology arithmetic, resource-sharing reasoning and workload-performance interpretation.

## 1. Introduction and learning objectives

A CPU can accelerate computation in several distinct ways. Lesson 11 showed that a pipeline overlaps processing stages. Lesson 13 showed that a core may exploit independent instructions from one instruction stream. A multicore processor adds execution engines that can work on different instruction streams. Some cores also support simultaneous multithreading (SMT), allowing more than one hardware execution context to use the same core. These mechanisms are complementary, but their performance effects are not interchangeable.

For intuition, imagine four workshops. Each workshop has tools and workbenches. Two workers assigned to the same workshop can use otherwise idle tools, but they cannot both exclusively occupy the same tool at once. Four workshops with two workers each do not become eight workshops. In this analogy the workshop is a physical core, the workers represent hardware contexts, and the tools represent execution resources. Unlike human workers, hardware contexts are processor state and control mechanisms, not independent people or complete CPUs.

After this lesson you should independently be able to:

- Distinguish a CPU package, a physical core, a hardware thread, a logical processor and a software thread.
- Draw homogeneous and mixed processor topologies and calculate enabled logical contexts.
- Explain what state belongs to a hardware execution context and what resources can be shared within a core.
- Explain how SMT can increase utilization, why it may introduce contention and why it does not guarantee a performance gain.
- Distinguish instruction-level parallelism (ILP), thread-level parallelism (TLP) and time-sliced software concurrency.
- Calculate useful-work throughput, throughput improvement and elapsed-time reduction with explicit assumptions.
- Inspect reported processor topology safely or use a supplied synthetic topology, distinguishing observations from predictions.
- Explain why logical processor count alone cannot determine worker counts, service latency or cloud compute capacity.

### 1.1 Readiness check

Attempt without the answer column. Review the linked or named prerequisite if you cannot explain the reasoning.

| Question | Expected answer / revisit |
|---|---|
| What is a CPU and what is a register? | Instruction-executing processor; small state-storage location in the CPU. Review module 01 and lesson 03. |
| What does a pipeline do? | Overlaps stages of different instructions. Review lesson 11. |
| What is ILP? | Parallel execution opportunities among operations within an instruction stream. Review lesson 13. |
| What is a structural hazard? | Simultaneous demand for an unavailable or conflicting hardware resource. Review lesson 11. |
| What is the difference between ISA and microarchitecture? | Architectural contract versus implementation. Review lesson 04. |
| A workload completes 24 tasks in 6 seconds. What is throughput? | 4 tasks/s. Review lesson 10. |

Score 0 = cannot explain or perform; 1 = correct with guidance or incomplete reasoning; 2 = independently correct with reasoning. Correct critical gaps before starting the lesson. Do not use an average to hide a misconception about cores, contexts or resources.

### 1.2 Model and scope

Use the module's RV32I v2.1 register/PC conventions when discussing architectural state. A hardware context can contain architectural state appropriate to its ISA. The module's ordinary Ripes RV32 single-cycle model represents one instruction stream; it is not a model of a multicore SMT system. No SMT capability or timing is inferred from its animation.

All topologies, task rates and scheduling diagrams below are synthetic unless explicitly recorded as observations by the learner. The resource diagrams are explanatory abstractions, not circuit layouts or vendor-specific specifications. Counts use decimal notation and rates have units of tasks/s. Instruction throughput, where discussed, is distinct from useful-task throughput.

Master topology, resource sharing and basic performance reasoning now. OS scheduling and process/thread management follow in module 08; cache hierarchy, coherence and NUMA follow in module 05; capacity and repeatable performance measurement follow in module 17. Virtual compute allocation belongs to later cloud study (roadmap module 15 handoff). Do not implement an SMT core, tune scheduling policies, run stress tests, change BIOS/firmware, disable SMT or modify power settings in this lesson.

## 2. The physical and logical hierarchy

### 2.1 CPU package

A package is a physical processor assembly installed on or connected to a board. A system may have one or more populated processor sockets, and a package can contain multiple dies or chiplets and many cores. A socket is the physical interface/location for a package in socketed designs; not every system has a user-removable socket. Package and core are different counting units.

### 2.2 Physical core

A core is a hardware execution engine that implements an instruction-set architecture. It typically contains instruction-fetch and decoding mechanisms, architectural-state support, arithmetic/logical units, memory-access machinery and control logic. Many modern cores are pipelined and may have several execution units. A core is not the same thing as an ALU: an ALU performs particular operations inside the larger engine.

A multicore processor can execute different instruction streams on its cores. Each core has execution resources, although cores may still share cache levels, memory controllers, interconnects and power or thermal limits. Thus physically separate cores do not imply completely independent performance.

### 2.3 Hardware thread (architectural execution context)

A hardware thread is a processor-supported context for executing an instruction stream. It needs an architectural view of the program counter, registers and other state required by its ISA. In an SMT core, the implementation keeps the states of the supported contexts distinct while allowing them to use shared machinery. Architectural registers need not correspond to a literal dedicated bank of physical storage: an implementation may use renaming and other structures.

RISC-V uses the term *hart* for a hardware thread. The term does not, by itself, specify whether the hart occupies an entire physical core or shares a core. This lesson counts supported or enabled contexts, not internal register-file entries or issue lanes.

### 2.4 Logical processor

A logical processor is a CPU execution context exposed to the operating system as a scheduling target. In an unrestricted bare-metal system the enabled hardware contexts typically correspond to the logical processors presented by the OS. Firmware settings, offline CPUs, virtualization and platform restrictions can alter the exposed count. Logical CPU identifiers are labels, not guaranteed contiguous numbers and not physical-core identifiers.

A software thread is a schedulable execution entity belonging to software; it has its own execution state and uses hardware context while running. Many software threads may exist even when only a few logical processors are available. A software thread need not remain on one hardware context for its lifetime. Scheduling is the OS's responsibility; the exact mechanisms are deferred.

| Term | What it counts | Not equivalent to |
|---|---|---|
| CPU package | Physical processor assemblies | One core |
| Physical core | Hardware execution engines | One ALU or one software thread |
| Hardware thread | Architectural execution contexts | One full core |
| Logical processor | OS-visible scheduling targets | Guaranteed dedicated physical core |
| Software thread | Software execution entities | A permanent hardware context |
| vCPU | Virtual processor allocation | Guaranteed exclusive hardware resources |

### 2.5 Original topology model

```text
Example topology (not a claim about your computer)
CPU package
  core 0:  context 0 + context 1 --> shared execution resources
  core 1:  context 2 + context 3 --> shared execution resources
  core 2:  context 4 + context 5 --> shared execution resources
  core 3:  context 6 + context 7 --> shared execution resources
```

Read each row as one physical core with two distinct execution contexts using that core's machinery. There are four cores and eight enabled contexts. If the platform exposes every context, the OS sees eight logical processors. The plus sign means contexts coexist, not that the hardware duplicates all execution units.

## 3. Counting processor topology

Let `K` be the number of cores included in a specified topology, and `h_i` the number of enabled contexts on core `i`. The total enabled contexts `H` is:

$$H = \sum_{i=1}^{K}h_i$$

If all `K` cores have the same number `h` of enabled contexts, this simplifies to:

$$H = K \times h$$

For identical populated packages, each with `K` enabled cores and `h` enabled contexts per core, `P` packages have `H = P × K × h` enabled contexts. Use that formula only when its uniformity assumptions are valid. The OS-visible count equals `H` only when every counted context is exposed. If all physical cores are counted, a fully disabled core contributes zero enabled contexts. Do not use maximum supported context counts when the question asks about enabled contexts.

### 3.1 Worked example A — homogeneous topology

Given four enabled physical cores and two enabled contexts per core:

1. Core count = 4.
2. Contexts on each core = 2.
3. Total enabled contexts = `4 × 2 = 8`.
4. Assuming full exposure, logical processors = 8.

The answer is not eight physical cores. The difference between contexts and cores is the central distinction of this lesson.

### 3.2 Worked example B — mixed topology

Given four cores with two enabled contexts each and four cores with one enabled context each:

```text
Group A: 4 cores × 2 contexts = 8 contexts
Group B: 4 cores × 1 context  = 4 contexts
Total:   8 cores              = 12 contexts
```

The uniform formula `8 × 2 = 16` would incorrectly assign a second context to group B. The label 'hybrid' may describe cores with different designs; a mixed context count alone does not prove a particular hybrid microarchitecture. This example stipulates both group counts and makes no claim about a particular processor SKU.

### 3.3 Worked example C — multiple packages and exposure

A synthetic system has two packages, each with six enabled cores and two enabled contexts per core. Its total is 12 cores and 24 enabled contexts. If a virtual environment reports only eight logical processors, that report alone does not identify which host cores or sibling contexts support the eight virtual allocations. Do not reinterpret the guest count as host physical topology.

| Topology supplied | Physical cores | Enabled contexts | OS logical processors if fully exposed |
|---|---:|---:|---:|
| 4 cores, 2 contexts each | 4 | 8 | 8 |
| 4 cores, 1 context each | 4 | 4 | 4 |
| 4 two-context + 4 one-context cores | 8 | 12 | 12 |
| 6 cores, 2 contexts each | 6 | 12 | 12 |
| 2 packages, 6 cores each, 2 contexts each | 12 | 24 | 24 |
| 6 two-context + 8 one-context cores | 14 | 20 | 20 |

A ratio such as `12 / 8 = 1.5` is an average number of contexts per core, not a claim that each core literally has one and a half contexts. Likewise a processor count advertised as supported may differ from the count currently available.

## 4. Simultaneous multithreading

SMT is a microarchitectural technique that allows instructions or internal operations from multiple hardware contexts to compete for and use shared execution resources in the same core, potentially within the same clock cycle. Intel Hyper-Threading is one implementation of SMT; SMT is the general technique, not a name for every form of threading or every Intel processor feature. Supported context counts vary by design.

### 4.1 Why SMT exists

A wide or out-of-order core can have idle execution capacity when the current instruction stream has dependencies, a delayed memory access or insufficient independent ready operations. Another independent stream may have ready operations that can use otherwise idle resources. Instead of creating another complete core, SMT adds support for additional execution contexts and policies to arbitrate shared resources.

This improves potential utilization, not the guaranteed speed of a single instruction. Some workloads already saturate the core or its memory bandwidth; an additional context can then increase contention rather than deliver more work.

### 4.2 Conceptual organization

```text
             ONE PHYSICAL CORE
  +-----------------------------------------+
  | Context A            Context B          |
  | PC_A, register view  PC_B, register view|
  |        |                    |           |
  |        +--------+-----------+           |
  |                 v                       |
  |       selection / scheduling             |
  |           |       |       |              |
  |         ALU     other    load/store      |
  |                 units    machinery       |
  |           +-------+-------+              |
  |                   |                     |
  |        shared/partitioned resources      |
  |         (design-dependent)              |
  +-----------------------------------------+
```

The architectural state of A and B remains distinct. The core's machinery must associate operands, operations and results with the correct context. Instruction selection, queues and other structures may be shared, statically partitioned, dynamically allocated or replicated; the drawing does not prescribe a universal design. Depending on implementation, caches and bandwidth may also be shared. Not all state and not all resources are shared.

### 4.3 Step-by-step internal intuition

1. Each active context has its own current instruction stream and architectural view of state.
2. The front end obtains instructions from one or more contexts according to its design and availability.
3. Decode and scheduling logic identify ready work and the resources it needs. Context identity remains associated with that work.
4. Available execution units perform selected operations. Some implementations can issue work from different contexts in one cycle.
5. Results update the correct context's architectural state when permitted; speculative work obeys the architecture's correctness rules.
6. Shared resources are arbitrated according to the implementation. A competing context can consume capacity or create extra waiting.

An instruction can never use another thread's register merely because the two threads share a core. For example, suppose two illustrative RV32I contexts each execute `addi x6,x6,1` and start with different values. If context A's `x6` is 7 and context B's `x6` is 20, the expected results are 8 and 21 respectively. The two `x6` names refer to different architectural states. No general integer flags are involved. This is an architectural reasoning example, not a Ripes SMT fixture. Shared-memory communication, synchronization and memory ordering require further study; separate register state does not imply all memory is private.

### 4.4 Example — unused capacity versus resource contention

Assume a hypothetical core with two issue slots for independent ready operations, one capable of selecting each of the shown operations. For simplicity, ignore front-end limits and retirement and assume both contexts are supported. Counts are selected operations, not necessarily retired instructions.

| Cycle | Ready from A | Ready from B | Selected with A only | Possible selection with A and B |
|---:|---|---|---|---|
| 1 | A1 | B1 | A1 | A1, B1 |
| 2 | none | B2 | none | B2 |
| 3 | A2 | B3 | A2 | A2, B3 |
| 4 | A3 | B4 | A3 | A3, B4 |

In this constructed interval A alone uses three of eight slots; A and B together can use seven of eight. This is a utilization example, not a measurement or proof of a particular throughput increase. If A and B each need the same single available execution unit in cycle 1, they cannot both use that unit simultaneously even though two general issue slots exist. One operation may wait. If a memory bottleneck delays both, neither may have useful ready work. A numerical issue-width limit is not a guaranteed retirement rate.

### 4.5 Common resource-sharing trade-offs

| Potential benefit | Corresponding limitation |
|---|---|
| Fill unused issue or execution capacity | Ready operations must fit actual resource availability |
| Keep a core useful while one stream waits | Both streams can encounter the same bottleneck |
| More schedulable hardware contexts | More context state, arbitration and validation complexity |
| More aggregate work per unit time | Individual task latency or fairness may worsen |
| Potentially more work per package | Power and thermal limits may affect achievable clocks |

SMT is not universally faster or slower. It is workload- and implementation-dependent. Even with SMT disabled or unsupported, a core may still be superscalar and out-of-order. Conversely, SMT is not a synonym for either of those techniques.

## 5. Three levels of concurrency and parallelism

**ILP:** independent operations within one stream proceed concurrently when resources and dependencies allow. Example: two independent ALU operations from the same thread use distinct units.

**TLP:** multiple instruction streams make progress using separate cores or concurrent execution contexts. Example: two independent software workers run on different cores, or two SMT contexts issue operations within the same core.

**Time-sliced concurrency:** one hardware context alternates between software threads over time. Both tasks make progress over an interval but do not gain two independent simultaneous execution contexts from this switching. The time slicing of software threads is a scheduling mechanism, not SMT. A core may still overlap operations belonging to its currently executing stream through ILP.

```text
Abstract scheduling intervals (not clock-accurate)
                   interval 1     interval 2
One context        Thread A       Thread B
Two cores          A on core 0    A on core 0
                   B on core 1    B on core 1
One SMT core       A, B active    A, B active
                   sharing core   sharing core
```

Concurrency means multiple activities can make progress over an interval. Parallel execution means activities execute at the same time. The scheduling illustration indicates available contexts, not that either thread necessarily issues an operation in every cycle.

| Technique | Main unit of parallelism | Extra physical core required? |
|---|---|---|
| Pipelining | Stages of instructions | No |
| Superscalar/OoO | Ready operations within stream(s) | No |
| Multicore | Independent instruction streams | Yes, relative to a one-core baseline |
| SMT | Hardware contexts sharing a core | No |
| Software time slicing | Software threads taking turns | No |

## 6. Performance reasoning: topology is not throughput

Useful-work throughput is the amount of completed work divided by the elapsed time over a specified interval. It is not IPC, clock frequency, hardware-context count or the number of requests accepted but not completed.

For `W` completed comparable tasks in positive time `t` seconds:

$$Q = \frac{W}{t} \quad \text{tasks/s}$$

For comparable baseline and new throughput (`Q_base > 0`):

$$\text{Throughput ratio}=\frac{Q_{new}}{Q_{base}}$$

$$\text{Throughput improvement}=\left(\frac{Q_{new}}{Q_{base}}-1\right)\times100\%$$

Elapsed time for a fixed amount of work and a stipulated constant aggregate rate is `t = W/Q` for `Q > 0`. Real small batches can have startup/drain overhead and discrete completion effects. Individual request latency is the duration from a defined start to a defined finish for that request. A batch elapsed time and an individual request latency are different measurements; neither can be inferred from topology or the aggregate rate alone.

### 6.1 Mandatory worked scenario — four cores and eight contexts

Suppose there are eight independent tasks and four physical cores. Assume the baseline uses one worker per core, all four cores can complete one task per second, and no setup overhead, contention or scheduling gaps occur.

Baseline: `4 cores × 1 task/s per core = 4 tasks/s`. For eight equal one-second tasks processed in two waves of four, elapsed time is two seconds under these assumptions.

Now consider a separate hypothetical observation of aggregate throughput = 5 tasks/s with eight enabled contexts. It is supplied for calculation, **not** a real measured result or a claim about any processor.

- Throughput ratio: `5 / 4 = 1.25×`.
- Improvement: `(5 − 4) / 4 × 100% = 25%`.
- The topology does not justify predicting 8 tasks/s.
- The individual task latency cannot be inferred from either aggregate rate.

For a sufficiently long comparable workload in an ideal constant-rate model, 40 tasks would take `40 / 4 = 10 s` at the baseline rate and `40 / 5 = 8 s` at the new rate. That is a 20% elapsed-time reduction, not 25%. Do not claim an exact 1.6-second makespan for the original eight discrete tasks from the supplied long-run aggregate rate alone.

### 6.2 Counterexample — contention can reduce throughput

A different hypothetical workload reports 4 tasks/s with one context per core and 3 tasks/s with two. The throughput ratio is `3/4 = 0.75×`; improvement is `(0.75 − 1) × 100% = −25%`, i.e. a 25% reduction. Under a constant-rate model for 60 equivalent tasks, time increases from 15 s to 20 s, a 33⅓% increase. This scenario illustrates a possible outcome, not a diagnosis of why any actual workload slowed down.

| Scenario | Baseline tasks/s | New tasks/s | Ratio | Throughput change |
|---|---:|---:|---:|---:|
| Mandatory synthetic scenario | 4 | 5 | 1.25 | +25% |
| Contention counterexample | 4 | 3 | 0.75 | −25% |
| No improvement | 4 | 4 | 1.00 | 0% |
| Additional practice | 12 | 15 | 1.25 | +25% |

A speedup claim requires comparable tasks, input sizes, completed-work definitions and measurement intervals. If the new configuration processes easier tasks or excludes waiting that the baseline includes, a raw ratio may be misleading. If baseline throughput is zero, the percentage improvement formula is undefined. Report the rates and the reason instead of dividing by zero.

### 6.3 Why logical CPU count is not a worker-count prescription

Suppose a model-serving process receives independent requests. More software workers may use extra contexts, but each worker may also allocate memory, invoke a numerical library that launches its own threads or wait on a shared accelerator. Nested parallelism can create more runnable threads than hardware contexts (oversubscription). Oversubscription can add scheduling overhead or resource contention, but may be useful for waiting-heavy work. There is no universal rule that worker count equals physical cores or logical processors. A production decision needs comparable workload measurements and constraints; that work is deferred to later modules.

## 7. Read-only practical activity — inspect reported topology

**Goal:** identify what your OS reports, not change hardware or measure performance. No elevated privileges, installations, network queries or configuration changes are required. Use the existing safe environment and earlier module 01 system-information method. If your OS does not expose a field, write `unknown` with the reason. Do not infer the host's physical hardware from a VM or container.

### 7.1 Choose one appropriate platform

| Platform | Read-only method | What to record |
|---|---|---|
| Windows | Task Manager → Performance → CPU | CPU model as displayed, Cores, Logical processors and Sockets if shown |
| Linux | `lscpu` in an ordinary terminal, if already available | Model name if available, CPU(s), online CPU list, sockets and reported core/thread topology |
| macOS | `sysctl -n hw.physicalcpu` and `sysctl -n hw.logicalcpu` | Reported physical and logical CPU counts; model from About This Mac or System Information |

On Windows, open Task Manager with Ctrl+Shift+Esc and choose CPU under Performance. The exact layout can vary with version. On Linux, if `lscpu` is already available, `lscpu -e=CPU,CORE,SOCKET,ONLINE` may show the individual reported logical CPU-to-core mapping. If a column is unsupported, use plain `lscpu` or record unknown; do not install tools for this activity. Distinguish online from possible/offline CPUs; on virtual machines the mapping can be virtual or inaccurate for the host. On macOS the listed `sysctl` invocations only read values; they do not set parameters. No command should be used with a write option or administrator elevation.

```text
Record only non-sensitive summary fields:
Date / OS and version:
Environment (bare metal / VM / container / unknown):
Processor model as reported (or unknown):
Reported physical cores:
Reported logical processors:
Reported sockets (if available):
Observation source and evidence path:
What the fields support:
What remains unknown:
```

### 7.2 Interpret carefully

1. Record the displayed counts without editing them to match an expected topology.
2. Identify the scope of the report: whole OS, guest, or some restricted environment.
3. If both counts are valid and nonzero for the same scope, compute logical/physical ratio. State that it is an average, not the exact per-core mapping.
4. If logical count exceeds physical count in a trustworthy bare-metal report, it is consistent with multiple contexts on at least some cores. Do not infer a homogeneous SMT configuration or exact hardware throughput from the ratio.
5. Draw the reported mapping only if the report establishes it; otherwise draw a possible topology and label it derived or assumed.
6. Record a screenshot or a transcribed summary in your local notebook if appropriate. Remove unrelated personal information. If inspection is unavailable, record U and use the supplied topology below.

Do not enter BIOS/UEFI, modify SMT or CPU affinity, change power settings, run benchmarks, inspect another person's computer, or upload system identifiers. A read-only exercise is not a performance test.

### 7.3 Synthetic alternative (no access required)

Given a supplied topology with six cores, two enabled contexts on each core and full OS exposure, record core count 6 and logical processor count 12 as supplied/derived information, not observed information. Draw two representative cores and label two contexts per core and their shared machinery. Explain why the rest of the topology follows by repetition under the stated homogeneity assumption. No actual processor model or throughput is supplied; mark both unknown. This satisfies the reasoning part of the activity without claiming live observation.

## 8. Engineering applications and downstream connections

| Application | Relevant reasoning | What to verify later |
|---|---|---|
| Backend request workers | Distinct workers can exploit TLP; waiting and computation differ | Latency distribution, throughput, memory and error rates |
| Data ingestion and transformation | Independent partitions can use cores; shared memory bandwidth can limit scaling | Workload partitioning, I/O, CPU and memory utilization |
| ML preprocessing | Image decoding, tokenization or feature preparation may be CPU-bound | Worker/library parallelism and accelerator feeding rate |
| AI inference orchestration | CPU prepares requests, manages batches and handles responses; accelerator may do model compute | End-to-end latency, batching and bottlenecks |
| Cloud infrastructure | vCPUs are provider-defined virtual allocations; shared or dedicated resources differ | Instance documentation, CPU entitlement and real workload behavior |

A GPU's execution model is not explained by the CPU SMT diagram. Its parallel organization is studied later in module 16. A virtual machine's vCPU may map to a logical processor, be scheduled over physical resources or have provider-specific allocation guarantees. No universal mapping can be assumed. Study scheduler behavior in module 08 and measure capacity in module 17 instead of extrapolating a topology count to requests per second.

## 9. Common misconceptions and troubleshooting

| Misconception | Correction |
|---|---|
| Eight logical processors always mean eight cores. | Four two-context cores can expose eight logical processors. |
| Every core supports exactly two hardware contexts. | Counts differ by implementation and configuration. |
| A core with SMT has twice the execution resources. | Context state is distinct; resources may be shared. |
| SMT and time slicing are identical. | SMT can issue operations from different contexts concurrently; time slicing alternates software tasks. |
| SMT doubles throughput. | Workload readiness and contention determine benefit; it can reduce throughput. |
| A 25% throughput improvement means 25% lower latency. | Equal-work elapsed time falls 20% in the constant-rate example; individual latency remains unknown. |
| A VM's logical CPU count reveals its host core count. | Virtual allocation and host mapping are not established by the guest count. |
| IPC tells how many user requests complete per cycle. | IPC counts architectural instructions, not completed requests. |

When two tools report different counts, compare the scope (host vs guest, online vs supported, exposed vs physical), time and field definitions first. If a field cannot be reconciled from the available evidence, record the discrepancy and mark the underlying mapping unknown rather than guessing. Do not modify the system to force agreement.

## 10. Guided practice and independent exercises

### 10.1 Guided diagram and calculation

Draw two cores, each with two contexts, and label a pair of separate PC/register views and shared execution units inside each core. Compute `2 × 2 = 4` enabled contexts. Ask yourself whether the cores can also share higher-level memory resources (yes, depending on design) and whether four contexts imply four independent full cores (no).

Now do the learning-notes prompt independently: six cores, two contexts per core. Record the topology arithmetic, a counterexample to a guaranteed throughput gain and the downstream links to scheduling and capacity measurement.

### 10.2 Independent questions — attempt before the key

1. Distinguish physical core, hardware thread, logical processor and software thread in your own words.
2. Compute the enabled contexts and fully exposed logical processors for eight cores with one context per core.
3. Compute the counts for six two-context cores and four one-context cores. Why is multiplying all cores by two invalid?
4. Two identical populated packages each contain eight enabled cores with two enabled contexts per core. Compute cores and contexts.
5. A guest reports eight logical processors. Can you establish that the host has eight physical cores? Explain.
6. Draw two SMT contexts sharing an ALU and a load/store unit. Label separate architectural state and a potential conflict.
7. Two separate illustrative RV32I contexts have `x6=0xFFFFFFFF` and `x6=0x00000007`. Each executes `addi x6,x6,1`. Predict their separate new values and explain why the names do not alias.
8. Classify: independent arithmetic operations from one instruction stream, two workers on separate cores, and two software threads alternating on one context. Which is ILP, TLP and time-sliced concurrency?
9. A synthetic task rate changes from 8 tasks/s to 10 tasks/s. Find ratio, percentage improvement and elapsed times for 80 tasks in a constant-rate model.
10. A rate changes from 10 to 8 tasks/s. Find percentage throughput change and time increase for 80 tasks under the same model.
11. Baseline throughput is zero; new throughput is 2 tasks/s. Is percentage improvement defined? What can you report instead?
12. A tool reports six physical cores and ten logical processors in a restricted environment. Compute the reported ratio, state what is not established, and explain why a worker count cannot be selected from this alone.

### 10.3 Answer key

| # | Expected reasoning |
|---:|---|
| 1 | Core = engine; hardware thread = execution context; logical processor = exposed scheduling target; software thread = schedulable software entity. |
| 2 | 8 cores, 8 contexts, 8 logical processors with full exposure. |
| 3 | 10 cores; `6×2+4×1=16` contexts; uniform two-context assumption would give an incorrect 20. |
| 4 | `2×8=16` cores; `16×2=32` contexts. |
| 5 | No. Guest allocations and their host mappings may differ from physical topology. |
| 6 | Two independent PC/register views feed shared machinery. Two operations needing one single-use ALU may conflict. |
| 7 | A = `0x00000000`, B = `0x00000008`. Arithmetic wraps modulo 2^32 and state is context-specific. |
| 8 | ILP; multicore TLP; time-sliced concurrency respectively. |
| 9 | `10/8=1.25×`, +25%; 10 s and 8 s, 20% less elapsed time. |
| 10 | −20% throughput; 8 s becomes 10 s, a 25% increase. |
| 11 | Undefined ratio because baseline is zero; report both rates and +2 tasks/s absolute difference. |
| 12 | `10/6=5/3≈1.667` average reported logical processors per reported core; exact mapping, host topology and workload capacity unknown. |

## 11. Mastery assessment — fresh tasks

Complete on paper without the worked examples. For each task score 0/1/2 using the module scale; score 2 only for correct independent reasoning and calculation. These tasks supplement rather than replace the module's final mastery gate.

**M1 — homogeneous and mixed counts.** A synthetic machine has 5 cores with 2 enabled contexts each and 3 with 1 each. Compute cores, contexts and logical processors under full exposure. Contrast with eight homogeneous two-context cores.

**M2 — resources vs contexts.** Draw one physical core with two hardware contexts. Show distinct PC/register views and shared execution resources. Explain both (a) how one stream may use otherwise idle capacity and (b) why simultaneous demand for a single execution unit may delay work. Explain why two contexts are not two cores.

**M3 — forms of parallelism.** Explain the difference between ILP, TLP across cores, SMT within a core and time-sliced software concurrency. Give one example of each; distinguish software thread count from hardware context count.

**M4 — performance and evidence.** A hypothetical configuration completes 60 tasks in 12 s, while another completes 60 comparable tasks in 10 s under the same measurement boundary. Find rates, ratio, improvement and elapsed-time reduction. State why neither core count nor individual latency is established. Record the scenario as derived from supplied values, not as an observation of your computer. Explain how you would record an unavailable topology field.

### 11.1 Mastery answer key (open after attempting)

| Task | Criteria for score 2 |
|---|---|
| M1 | 8 cores, `5×2+3=13` contexts, 13 logical processors if fully exposed; homogeneous case 16 contexts. |
| M2 | Correct distinct context state, shared/possibly partitioned resources, ready work and contention; no doubled-core claim. |
| M3 | All four mechanisms correctly distinguished with examples and no one-to-one software/hardware assumption. |
| M4 | Rates 5 and 6 tasks/s; 1.2×, +20%; `(12−10)/12=1/6≈16.67%` elapsed-time reduction; latency and physical topology not inferred; U with reason for unavailable field. |

### 11.2 Remediation and completion

- If topology arithmetic is wrong, list contexts core by core, sum them, and solve a different mixed topology (e.g. 3 two-context + 5 one-context cores = 8 cores, 11 contexts).
- If state and resources are confused, redraw the core and explain separate architectural register names versus shared physical machinery.
- If ILP/TLP/time slicing are confused, classify fresh examples and explain what can execute simultaneously.
- If performance percentages are wrong, return to lesson 10 and use a fixed workload, explicit baseline, units and two separate formulas for throughput and elapsed-time reduction.
- If you claimed a synthetic value was observed, correct the evidence record and repeat the evidence-classification task. Safety and evidence integrity are independent vetoes.

All four mastery tasks must reach 2 independently. Complete the notebook entry and either the safe inspection or the synthetic alternative. Record any unresolved field as U with reason; live inspection is optional and its absence does not block the paper learning gate. Do not record the learner as complete until the learner has demonstrated the competencies.

## 12. Learning notebook and handoff

Open [learning-notes.md](learning-notes.md), section 5.14. Write your own definition, annotated topology, six-core calculation, counterexample, independent answer and correction/retest. Use the module's evidence labels: S (supplied), D (derived), O (actually observed with context and evidence) and U (unknown with reason). Distinguish a technical fact from a teaching-model assumption and an engineering recommendation. If no observation was attempted, mark U or N/A as appropriate, not O. A supplied answer key is not personal competency evidence.

**Key takeaways:** A core is an engine, a hardware thread a context, and a logical processor an exposed scheduling target. SMT allows contexts to use shared resources, but does not create additional full cores. Sum the actual enabled contexts across cores; do not assume homogeneity or full platform exposure. ILP concerns independent instructions within a stream; TLP involves multiple streams; time slicing is not simultaneous execution of different contexts. Workload throughput and latency need valid measurement, not extrapolation from a topology label.

Previous lesson: [13 — Superscalar and Out-of-Order Execution Intuition](13-superscalar-and-out-of-order-execution-intuition.md).

Next lesson after mastery: [15 — x86-64, Arm64 and RISC-V: RISC/CISC Intuition](15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md). The next lesson compares ISA families, not their logical CPU counts. Follow the [module README](README.md) for the planned learning order.
